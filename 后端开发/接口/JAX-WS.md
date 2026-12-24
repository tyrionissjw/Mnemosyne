---
title: JAX-WS（Java API for XML Web Services）
source: 'JAX-WS.pdf'
author: ""
tags:
  - 后端开发
  - 接口
  - JAX-WS
  - WebService
  - SOAP
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 69093
---

# JAX-WS（Java API for XML Web Services）

> [!abstract] 全文主线
> 本篇是「Web Service / SOAP 体系 + [[JAX-WS]] 编程模型」的整合复习笔记，主线是一条**从抽象契约到具体报文再到 Java 实现**的链路：
> 1. **[[WebService]] 三角色三操作**：服务提供者 / 请求者 / 中介者，发布（UDDI）、查找（UDDI+**WSDL**）、绑定（WSDL+**SOAP**）——绑定是最终发生交互的一步。
> 2. **WSDL 契约语法**：`definitions → types / import / message / portType（接口）→ binding / service（实现）`，WHAT / HOW / WHERE 三层语义；`style=document|rpc` × `use=literal|encoded` 四种组合决定 SOAP 报文长什么样，**工程默认 document/literal wrapped**。
> 3. **SOAP 报文结构**：`Envelope → (Header) → Body → (Fault)`，`role` / `mustUnderstand` / `encodingStyle` 三个通用属性控制节点处理行为。
> 4. **[[JAX-WS]] 编程模型**：SEI + `@WebService` / `@WebMethod` / `@WebParam` / `@WebResult` / `@SOAPBinding` / `@RequestWrapper` / `@ResponseWrapper` / `@WebFault` / `@HandlerChain`；三种开发方式（WSDL to Java → `wsimport`；Java to WSDL → `wsgen`；Start from Java and WSDL → `@WebService(wsdlLocation=...)`）。
> 5. **Handler链 与上下文**：`LogicalHandler`（Payload 级）优先于 `SOAPHandler`（整条 SOAP 消息），进出站路径 `H1→H2→H3→H4→Endpoint→H4→H3→H2→H1`，`handleMessage` / `handleFault` 返回值决定链是否继续。
> 6. **异步调用**：`enableAsyncMapping` 自定义绑定 + `wsimport -b`，生成 `Response<T>`（轮询）与 `Future<?>(AsyncHandler<T>)`（回调）两套方法。
> 7. **SAAJ 底层操作**：`SOAPConnection / SOAPMessage / SOAPPart / SOAPEnvelope / SOAPBody / AttachmentPart`，可手工拼装报文、读写传输头、挂附件。
> 8. **二进制传输**：Base64 内嵌 vs **MTOM**/XOP 外挂，后者用 `xop:Include` 引用 MIME part，避免 33% 膨胀。
> 9. **契约优先 落地（**Spring-WS**）**：先写 XSD/WSDL 契约，再写 Endpoint + `MessageDispatcherServlet`，一个契约多版本共存靠 namespace 区分。

> [!warning] 原文编号体系说明（读前必看）
> 本语料由多份讲义拼接而成，**编号体系本身是混乱的**，笔记一律保留原文编号不擅自修正：
> - 开头是 `17.1 Web Service简介`，下一节却跳到 `14.1.2 Web Service平台概述`（应为 `17.1.2`）。
> - `14.4` 出现**两次**：先是 `14.4 XML和WSDL`，后面又有 `14.4 使用SAAJ`。
> - `14.4.3` 出现两次（`types元素`、`binding元素`）、`14.4.4` 出现两次（`import元素`、`service元素`）。
> - `14.3 XML和SOAP协议` 排在 `14.4 XML和WSDL` 之后，逻辑顺序倒置。
> - 末尾二进制传输一节编号为 `3.4.3 采用MTOM方式传输二进制数据`，与前后 `14.x` 完全不同源。
> 笔记中重复编号用「（WSDL 篇）/（SAAJ 篇）」等括注区分，**这是笔记加的区分标记，不是原文内容**。

---

## 目录概览

| 部分 | 原文编号 | 主题 |
|---|---|---|
| 一 | 17.1 / 17.1.1 / 14.1.2 / 14.1.2.2 | Web Service 简介与平台概述 |
| 二 | 14.4 / 14.4.1 ~ 14.4.6 | XML 和 **WSDL** 契约语法 |
| 三 | （无编号，标题「JAX-WS实战开发」） | [[JAX-WS]] 注解、wsimport/wsgen、Handler 链、异步调用 |
| 四 | 14.3 / 14.1.2.1 / 14.3.1 ~ 14.3.4 | XML 和 **SOAP** 协议 |
| 五 | 14.4 / 14.4.1 ~ 14.4.5（SAAJ 篇） | 使用 **SAAJ** 手工操作 SOAP |
| 六 | 14.4.5.1 / 3.4.3 | 二进制数据传输：Base64 vs **MTOM** |
| 七 | 17.2 / 17.2.1 ~ 17.2.3 / 17.3 / 17.3.1 ~ 17.3.5 | **Spring-WS** 与 **契约优先** 开发 |

---

## 一、Web Service 基础（17.1）

### 17.1 Web Service简介

> [!note] 核心定义
> Web Service 是**建立可操作的分布式应用程序的技术平台**：它提供一系列标准，定义应用程序如何在 Web 上进行互操作。关键点——**可以用不同的语言、在不同的 OS 上编写 Web Service 应用**。

| 要点 | 内容 |
|---|---|
| 本质 | 一个「技术平台 + 标准集合」，不是某个具体框架 |
| 目的 | 定义跨语言/跨 OS 的互操作规范 |
| 语言/OS | 无关（Java 写的服务可以被 .NET、Python 调用） |

### 17.1.1 Web Service相关概念

> [!note] 核心考点：三角色 + 三操作
> [[WebService]] 体系结构描述了**三个角色**与**三个操作**：

| 角色 | 说明 |
|---|---|
| 服务提供者（Service Provider） | 实现服务，并在服务中介处注册、发布服务 |
| 服务请求者（Service Requester） | 通过查找中介发现并定位服务，然后绑定并调用 |
| 服务中介者（Service Broker） | 提供 UDDI 注册表，供发布与查找 |

| 操作 | 使用规范 |
|---|---|
| 发布（Publish） | UDDI（Universal Description, Discovery and Integration：统一描述、发现和集成） |
| 查找（Find） | UDDI + **WSDL**（Web Service Description Language） |
| 绑定（Bind） | **WSDL** + **SOAP**（Simple Object Access Protocol：简单对象访问协议） |

> [!warning] 易错点：三个操作中**绑定（Bind）最重要**
> 绑定代表服务的**最终使用**，也是最终交互真正发生的地方。发布与查找只是「找到」，绑定才是「用上」。

**典型开发流程（原文步骤）**

1. 开发人员登录服务中介者提供的、带 UDDI 搜索引擎的 Web 界面；
2. 在 UDDI 注册表中查找所需的 Web Service；
3. 通过 UDDI 注册表里的链接，找到该 Web Service 的调用细节（具体调用采用 **WSDL** 描述）；
4. 在自己的应用程序中**根据 WSDL 的描述**开发 Web Service 客户端调用程序；
5. 开发出的应用即可通过 **SOAP** 调用指定的 Web Service。

> [!tip] 复习要点
> 如果 Web Service **仅在企业内部使用**，服务调用者完全可以通过其他途径（直接给 URL、邮件、内部文档）获取 WSDL，**无须服务发布中介**——UDDI 是可选的，WSDL+SOAP 是必需的。

> [!info] 建议复习原书图表：Web Service 体系结构（三角色三操作）
> 核心结论：**UDDI 只服务于「发布/查找」两个阶段，真正的跨系统调用靠 WSDL 描述契约 + SOAP 承载报文**；因此去掉 UDDI 不影响 Web Service 可用性。

### 14.1.2 Web Service平台概述

> [!note] 平台 = 一组协议栈
> 本节只给出概要，WSDL 与 SOAP 分别在 `14.1.2.2` 与 `14.1.2.1` 展开（**注意原文顺序反了**，先讲 WSDL 后讲 SOAP）。

### 14.1.2.2 WSDL（Web Service描述语言）

> [!note] 核心考点：WSDL 的三段语义 WHAT / HOW / WHERE
> **WSDL** 使用 XML 描述 Web Service，包含如下 3 个部分：

| 语义 | 含义 | 对应元素 |
|---|---|---|
| **WHAT** | 定义 Web Service 所提供的**操作** | `<types/>`、`<message/>`、`<portType/>` |
| **HOW** | 定义**如何访问**：数据格式详情 + 访问操作的必要协议 | `<binding>` |
| **WHERE** | 定义 Web Service **位于何处**（端点地址） | `<service/>` |

> [!tip] 记忆法
> **WHAT（做什么）→ HOW（怎么调）→ WHERE（去哪调）**，正好对应 WSDL 文档的书写顺序 `types/message/portType → binding → service`。

---

## 二、XML 和 WSDL（14.4 · WSDL 篇）

> [!abstract] 本篇主线
> **WSDL** 文档 = **服务与消费者之间的契约**。契约提供服务端点、操作、操作所需数据类型等关键信息，还明确描述**消息交换模式（MEP）**与**服务基本调用方式**。本节按「完整示例 → 逐个元素拆解」的顺序展开。

### 14.4 XML和WSDL

> [!note] 核心定义
> 一个 WSDL 文档就是一个**服务和消费者之间沟通的契约**。这个契约提供诸如**服务端点**、**操作**以及**对这些操作所需的数据类型**等关键信息；服务契约还用来明确和描述服务中的**消息交换模式**、**服务基本调用方式**。

### 14.4.1 WSDL基本语法

> [!note] 核心考点：规范与实现分离
> WSDL 模型充分运用了**「规范和实现分离」**的原则，把 Web Service 的**服务接口**和**服务实现**分成两个部分定义：

| 部分 | 组成元素 | 作用 | WSDL 2.0 改名 |
|---|---|---|---|
| **第一部分：服务接口** | `<message>` + `<portType>` | `<message>` 定义操作交互方式；`<portType>` 内含任意数量 `<operation>`，每个 `<operation>` 代表一个允许远程调用的操作（即方法） | `<portType>` → `<interface>` |
| **第二部分：服务实现** | `<binding>` + `<service>` | `<binding>` 用特定通信协议 / 数据编码模型 / 底层协议，把服务接口定义**映射到具体实现**；`<service>` 含一系列 `<port>`，把**绑定机制 + 访问协议 + 端点地址**结合在一起 | `<port>` → `<endpoint>` |

> [!tip] 复习要点
> 「接口部分」是**抽象的、可复用**的（同一个 portType 可以绑 SOAP/HTTP，也可以绑 MIME/SMTP）；「实现部分」是**具体的、跟部署走**的。这正是 WSDL 能跨平台互操作的根本原因。

#### 完整 WSDL 示例（原文原样保留）

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<wsdl:definitions
    targetNamespace="http://com.liuxiang.xfireDemo/HelloService"
    xmlns:tns="http://com.liuxiang.xfireDemo/HelloService"
    xmlns:wsdlsoap="http://schemas.xmlsoap.org/wsdl/soap/"
    xmlns:soap12="http://www.w3.org/2003/05/soap-envelope"
    xmlns:xsd="http://www.w3.org/2001/XMLSchema"
    xmlns:soapenc11="http://schemas.xmlsoap.org/soap/encoding/"
    xmlns:soapenc12="http://www.w3.org/2003/05/soap-encoding"
    xmlns:soap11="http://schemas.xmlsoap.org/soap/envelope/"
    xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/">
    <wsdl:types>
        <xsd:schema xmlns:xsd="http://www.w3.org/2001/XMLSchema"
            attributeFormDefault="qualified" elementFormDefault="qualified"
            targetNamespace="http://com.liuxiang.xfireDemo/HelloService">
            <xsd:element name="sayHello">
                <xsd:complexType>
                    <xsd:sequence>
                        <xsd:element maxOccurs="1" minOccurs="1" name="name" nillable="true" type="xsd:string" />
                    </xsd:sequence>
                </xsd:complexType>
            </xsd:element>
            <xsd:element name="sayHelloResponse">
                <xsd:complexType>
                    <xsd:sequence>
                        <xsd:element maxOccurs="1" minOccurs="1"
                            name="out" nillable="true" type="xsd:string" />
                    </xsd:sequence>
                </xsd:complexType>
            </xsd:element>
        </xsd:schema>
    </wsdl:types>
    <wsdl:message name="sayHelloResponse">
        <wsdl:part name="parameters" element="tns:sayHelloResponse" />
    </wsdl:message>
    <wsdl:message name="sayHelloRequest">
        <wsdl:part name="parameters" element="tns:sayHello" />
    </wsdl:message>
    <wsdl:portType name="HelloServicePortType">
        <wsdl:operation name="sayHello">
            <wsdl:input name="sayHelloRequest" message="tns:sayHelloRequest" />
            <wsdl:output name="sayHelloResponse" message="tns:sayHelloResponse" />
        </wsdl:operation>
    </wsdl:portType>
    <wsdl:binding name="HelloServiceHttpBinding" type="tns:HelloServicePortType">
        <wsdlsoap:binding style="document" transport="http://schemas.xmlsoap.org/soap/http" />
        <wsdl:operation name="sayHello">
            <wsdlsoap:operation soapAction="" />
            <wsdl:input name="sayHelloRequest">
                <wsdlsoap:body use="literal" />
            </wsdl:input>
            <wsdl:output name="sayHelloResponse">
                <wsdlsoap:body use="literal" />
            </wsdl:output>
        </wsdl:operation>
    </wsdl:binding>
    <wsdl:service name="HelloService">
        <wsdl:port name="HelloServiceHttpPort" binding="tns:HelloServiceHttpBinding">
            <wsdlsoap:addresslocation="http://localhost:8080/xfire/services/HelloService" />
        </wsdl:port>
    </wsdl:service>
</wsdl:definitions>
```

> [!warning] 原文笔误（显式标注，不替它圆）
> 上面示例中 `<wsdlsoap:addresslocation="..." />` 是**连写的笔误**，正确写法应为 `<wsdlsoap:address location="..."/>`（属性名 `location`，中间有空格）。另外该示例的地址是 `http://localhost:8080/xfire/services/HelloService`，说明此 WSDL 是 **XFire** 生成的，与标题 [[JAX-WS]] 并非同一实现。

### 14.4.2 definitions元素

> [!note] 核心考点
> **所有的 WSDL 文档的根元素均是 `<definitions>`**。该元素封装整个文档，同时通过其 `name` 提供一个 WSDL 文档。

> [!question] 自测
> `definitions` 元素除了提供命名空间，还有其他作用吗？——**没有**，除了提供一个命名空间外该元素没有其他作用。

### 14.4.3 types元素（WSDL 篇）

| 要点 | 内容 |
|---|---|
| 类型系统 | WSDL 采用 **XSD 内置类型**作为其基本类型系统 |
| 作用 | `types` 是一个**容器**，用于定义 XSD 内置类型中**没有描述的各种数据类型**（自定义复杂类型） |
| 与 message 的关系 | 声明消息部分（part）的有效负载时，message 定义**引用** `types` 中定义的数据类型和元素 |

**示例中定义的两个元素：**

| 元素 | 结构 | 用途 |
|---|---|---|
| `sayHello` | complexType，仅含一个 `name`（`xsd:string`，`minOccurs=1 maxOccurs=1 nillable=true`） | 描述操作的**参数传入**部分 |
| `sayHelloResponse` | complexType，仅含一个 `out`（`xsd:string`，同上约束） | 描述操作的**返回值**部分 |

> [!tip] 关键机制
> 这正是 **document/literal wrapped** 风格：请求/响应各自定义成一个**包装元素**（wrapper element），元素名 = 操作名（`sayHello` / `sayHelloResponse`），内部 `sequence` 里放参数。[[JAX-WS]] 的 `@RequestWrapper` / `@ResponseWrapper` 就是控制这两个元素的（见第三部分）。

### 14.4.4 import元素（WSDL 篇）

> [!note] 核心考点
> `import` 元素使得可以在**当前的 WSDL 文档中**使用**其他 WSDL 文档中**指定命名空间里的定义元素。示例中没有使用 import。通常在希望**模块化 WSDL 文档**时非常有效。

**格式（原文原样保留）**

```xml
<wsdl:import namespace="http://xxx.xxx.xxx/xxx/xxx" location="http://xxx.xxx.xxx/xxx/xxx.wsdl"/>
```

| 属性 | 是否必须 | 约束 |
|---|---|---|
| `namespace` | **必须有** | 值必须与**正导入的** WSDL 文档中声明的 `targetNamespace` 相匹配 |
| `location` | **必须有** | 必须指向一个**实际的** WSDL 文档，并且该文档**不能为空** |

> [!warning] 易错点
> 两个属性都是**强制**的；`namespace` 必须与被导入文档的 `targetNamespace` **严格相等**，否则导入无效。

### 14.4.5 message元素

> [!note] 核心考点
> `message` 元素描述了 Web 服务**使用消息的有效负载**。它可以描述：
> - 输出消息的有效负载；
> - 接受消息的有效负载；
> - 还可以描述 **SOAP 文件头**和**错误 detail 元素**的内容。

**定义方式取决于使用 RPC 样式还是 document 样式的消息传递。**

**① document 样式（本文示例采用）**

```xml
<wsdl:message name="sayHelloResponse">
    <wsdl:part name="parameters" element="tns:sayHelloResponse" />
</wsdl:message>
<wsdl:message name="sayHelloRequest">
    <wsdl:part name="parameters" element="tns:sayHello" />
</wsdl:message>
```

| message | 含义 |
|---|---|
| `sayHelloRequest` | `sayHello` 操作的**请求**消息格式，由 1 个消息片断组成，名字 `parameters`，元素是前面 `types` 中定义的 |
| `sayHelloResponse` | `sayHello` 操作的**响应**消息格式，同上 |

> [!note] 关键结论：document 与 RPC 在数据定义上的根本区别
> - 基于 **document** 样式的 WSDL：每个 `<message>` 的 `<part>` **指向一个 Schema 元素的声明**（用 `element=` 属性）。
> - 基于 **RPC** 样式的 WSDL：每个 `<message>` 的 `<part>` **指向 Schema 类型的定义**（用 `type=` 属性）。
>
> ② **如果采用 RPC 样式的消息传递，只需要将 document 样式例子中的属性名 `element` 修改为 `type` 即可。**

**④ 两种样式数据类型定义对比（原文原样保留）**

Schema 定义：

```xml
<s:element name="getQuote">
	<s:complexType>
		<s:sequence>
			<s:element minOccurs="0" maxOccurs="1" name="symbol" type="s:string"/>
		</s:sequence>
   </s:complexType>
</s:element>
```

基于**文档**的表示：

```xml
<message name="getQuoteSoapIn">
      <part name="parameters" element="s:getQuote"/>
</message>
```

基于 **RPC** 的表示：

```xml
<message name="getQuoteSoapIn">
      <part name="symbol" type="s:string"/>
</message>
```

> [!info] 建议复习原书图表：document vs RPC 的 message 定义对比
> 核心结论：**document 样式的 part 只有 1 个 `parameters`，引用一个整体元素；RPC 样式的 part 是「一个参数一个 part」，直接引用内置/简单类型**——这决定了 SOAP Body 里会不会出现方法名包装元素。

### 14.4.6 portType元素

> [!note] 核心考点
> - `<portType/>` 描述一个 Web Service **所有可以被调用的操作**及与之相关的消息，可以理解为**一个函数库**；
> - 每个 `<portType/>` 可包含多个 `<operation/>` 子元素，每个 `<operation/>` 定义一个允许被远程调用的操作，可以理解为**一个函数**；
> - `operation` 元素使用**一个或多个 message 类型**来定义其输入和输出的有效负载。
> - `<portType/>` 在 **WSDL 2.0 中被改名为 `<interface/>`**。

**③ 4 种操作类型（消息交换模式 MEP）**

| 类型 | 定义 | `operation` 可包含的子元素 |
|---|---|---|
| **one-way** | 此操作只接受一条消息，但**不会发送任何响应** | `<wsdl:input/>` |
| **request-response** | 接收一条消息，并**返回一条响应消息** | `<wsdl:input/>`、`<wsdl:output/>`、`<wsdl:fault/>` |
| **solicit-response** | **发送**一条消息，并**等待接收**一条响应消息 | `<wsdl:output/>`、`<wsdl:input/>`、`<wsdl:fault/>` |
| **notification** | 只**发送**一条消息，但**不会等待响应** | `<wsdl:output/>` |

> [!warning] 易错点：one-way 与 notification 的区别
> 两者都不等响应，但方向相反：**one-way 是「收」（只有 input）**，**notification 是「发」（只有 output）**。solicit-response 是服务**主动发**并等回应，与 request-response 的 input/output 顺序相反。

**④ `<operation/>` 内部 `<input/>` / `<output/>` 必须指定 `message` 属性**，其值必须是前面定义的 `<message/>` 元素的 `name` 属性值。

request-response 示例（原文原样保留）：

```xml
<!-- 定义的message元素 -->
<wsdl:message name="sayHiToUserResponse">
	<wsdl:part element="tns:sayHiToUserResponse" name="parameters"></wsdl:part>
</wsdl:message>
<wsdl:message name="sayHiToUser">
	<wsdl:part element="tns:sayHiToUser" name="parameters"></wsdl:part>
</wsdl:message>
<!-- 定义portType元素，这是一个requeest-response操作 -->
<wsdl:portType name="HelloWord">
	<!-- 定义operation元素 -->
	<wsdl:operation name="sayHiToUser">
		<wsdl:input message="tns:sayHiToUser" name="sayHiToUser"></wsdl:input>
		<wsdl:output message="tns:sayHiToUserResponse" name="sayHiToUserResponse"></wsdl:input>
	</wsdl:operation>
</wsdl:portType>
```

**⑤ one-way 操作示例（只有 input）**

```xml
<wsdl:portType name="HelloWord">
	<!-- 定义operation元素 -->
	<wsdl:operation name="sayHiToUser">
		<wsdl:input message="tns:sayHiToUser" name="sayHiToUser"></wsdl:input>
	</wsdl:operation>
</wsdl:portType>
```

> [!warning] 原文笔误（显式标注）
> 上例中 `<wsdl:output ...></wsdl:input>` **结束标签写成了 `</wsdl:input>`**，应为 `</wsdl:output>`；另 `requeest-response` 拼写多了一个 `e`。笔记保留原文，复习时按正确写法理解。

### 14.4.3 binding元素（WSDL 篇 · 编号与 types 重复）

> [!note] 核心考点
> `<binding/>` 元素用于定义一个**抽象 portType** 与某个**具体的网络传输协议或消息传输协议**之间的绑定。例如既可以把 `<portType/>` 定义的 Web Service 与 SOAP/HTTP 绑定，也可以与 MIME/SMTP 绑定。

| 属性 | 含义 | 约束 |
|---|---|---|
| `name` | 指定 `<binding/>` 元素的名称 | — |
| `type` | 指定为哪个 `<portType/>` 定义的 Web Service 进行绑定 | **必须等于**前面定义的 `<portType/>` 的 `name` 属性值 |

**② SOAP 绑定扩展**

- `<binding/>` 内部**只有 `<operation/>` 是固定**的，用于完成各操作与具体实现之间的绑定；
- 这种绑定通常采用 **SOAP 绑定扩展**，位于命名空间 `http://schemas.xmlsoap.org/wsdl/soap` 下；
- 该命名空间主要定义 **4 个元素**（分布在 `wsdl:binding` 或 `wsdl:operation` 元素中使用）：

| 元素 | 位置 | 作用 |
|---|---|---|
| `soap:address` | 作为 `<service/>` 的 `<port/>` 子元素使用 | 为 Web Service 指定**具体网络地址** |
| `soap:binding` | `wsdl:binding` 内 | 指定底层传输协议（`transport` 属性）和**通信风格**（`style` 属性） |
| `soap:operation` | `wsdl:operation` 内 | 为操作提供详细信息，通常指定该操作的 **SOAP Action 头** |
| `soap:body` | `wsdl:input/output` 内 | 指定 SOAP 消息在 `<body/>` 里以怎样的形式表现（`use` 属性） |

**SOAP 提供的两种常用通信风格（`style`）：**

| 风格 | 说明 |
|---|---|
| **面向 rpc 的远程调用** | 传输中的 XML 描述的更多是**有关远程方法的信息** |
| **面向消息的 document 风格** | XML 是**一份完整的自包含的业务文档** |

**两种模型对比（原文要点重构成表）**

| 维度 | RPC 模型 | Document 模型 |
|---|---|---|
| XML 语义 | 描述**远程方法**的信息 | 一份**完整自包含的业务文档** |
| 服务端处理 | 直接映射到方法调用 | 先**预处理**（如词汇翻译与映射），再构造返回消息；往往是**多个对象协同完成一个事务**后返回 |
| 工具支持 | **有**大量自动化工具，远程方法调用很容易完成 | **缺少**一系列工具支持，需要开发者手工完成 |
| XML 能力利用 | XML 仅用于描述方法信息 | 可充分利用 XML 的功能**描述和验证**一份业务文档 |
| 耦合度 | 客户与 Service 提供者**紧密相连**，方法一变客户端就要改，**不符合低耦合** | 客户与提供者之间**不再需要紧密约定**，灵活得多 |
| 异步 | 不友好 | 业务数据自包含，**更利于异步处理** |

> [!note] 结论：推荐使用 **Document** 方式
> 原文给出三条理由：① 可用 XML 描述和验证业务文档；② 客户端与提供者低耦合、方法变更不必改客户端；③ 业务数据自包含，利于异步处理。

**`soap:body` 的 `use` 属性两种表现形式：**

| 取值 | 含义 |
|---|---|
| `use="literal"` | 直接的**文本**方式 |
| `use="encoded"` | **SOAP 编码**方式 |

**④ binding 示例（原文原样保留）**

```xml
<wsdl:binding name="HelloWorldSOAPBinding" type="tns:HelloWorld">
	<!-- 使用HTTP，document通信 -->
	<soap:binding style="document" transport="http://schemas.xmlsoap.org/soap/http"></soap:binding>
	<!-- 每个<wsdl:operation.../>对应<portType.../>下的<wsdl:operation.../>
	<wsdl:operation>
		<soap:operation soapAction="" style="document"></soap:operation>
		<wsdl:input name="sayHiToUser">
			<soap:body use="literal"></soap:body>
		</wsdl:input>
		<wsdl:output name="sayHiToUserResponse">
			<soap:body use="literal"></soap:body>
		</wsdl:output>		
	</wsdl:operation>
	<wsdl:operation>
		..
	</wsdl:operaion>
	...
</wsdl:binding>
```

> [!warning] 原文笔误（显式标注）
> 上例注释行 `<!-- 每个<wsdl:operation.../>对应...` **注释没有闭合**（缺 `-->`），且 `<wsdl:operaion>` 拼写错误（应为 `operation`）。笔记保留原文。

**④（原文第二个「4、」）style / use 的 4 种组合**

- 绑定样式属性 **`style`**：值可以是 `rpc` 和 `document`，**`document` 是默认值**；
- 属性 **`use`**：值可以是 `literal` 和 `encoded`，**默认 `literal`**；
- 两个属性会有 **4 种组合**，但在目前基于 SOAP 的 Web 服务中，**只有两组会经常出现：`document/literal` 和 `rpc/literal`**。

> [!warning] 易错点：style 与 use 各自管什么（这是最高频的辨析题）
> - **`style` 的值 `rpc` / `document` 和编程模式无关**，它只用于表示**如何将 WSDL binding 元素翻译成 SOAP 消息**。
> - **`use` 的值 `literal` / `encoded` 仅意味着 wsdl-soap 的映射**（即报文里是否带类型编码信息）。

#### 6、四种组合逐一对比（以 `public void myMethod(int x, float y);` 为例）

> [!info] 建议复习原书图表：四种 style/use 组合的 WSDL 与 SOAP 报文对照
> 核心结论：**只有 document/literal（尤其是 wrapped 形式）既能用 Schema 完整校验 SOAP Body、又不带冗余类型编码**；RPC 系无法校验 Body（因为 `<myMethod>` 包装元素未定义在 schema 中），encoded 系会塞入 `xsi:type` 导致膨胀。

**① RPC/encoded**

WSDL：

```xml
<message name="myMethodRequest">
    <part name="x" type="xsd:int"/>
    <part name="y" type="xsd:float"/>
</message>
<message name="empty"/>

<portType name="PT">
    <operation name="myMethod">
        <input message="myMethodRequest"/>
        <output message="empty"/>
    </operation>
</portType>
<!-- 其中的style和use属性分别定义为rpc和encoded -->
<binding .../>
```

SOAP message：

```xml
<soap:envelope>
    <soap:body>
        <myMethod>
            <x xsi:type="xsd:int">5</x>
            <y xsi:type="xsd:float">5.0</y>
        </myMethod>
    </soap:body>
</soap:envelope>
```

| 优点 | 缺点 |
|---|---|
| WSDL 易懂；**方法名称 `myMethod` 出现在 SOAP 消息中**，接收者可根据消息找到方法名 | SOAP 编码信息（如 `xsi:type="xsd:int"`）**过多导致效率降低**；**不能很好地校验 SOAP message**，因为只有 `<x>5</x>` / `<y>5.0</y>` 两行在 schema 中定义，`soap:body` 的其余部分没有在 WSDL 中定义 |

**② RPC/literal**

WSDL（与 RPC/encoded 相同，只是 binding 的 `use` 为 `literal`）：

```xml
<message name="myMethodRequest">
    <part name="x" type="xsd:int"/>
    <part name="y" type="xsd:float"/>
</message>
<message name="empty"/>

<portType name="PT">
    <operation name="myMethod">
        <input message="myMethodRequest"/>
        <output message="empty"/>
    </operation>
</portType>
```

SOAP 请求消息：

```xml
<soap:envelope>
    <soap:body>
        <myMethod>
            <x>5</x>
            <y>5.0</y>
        </myMethod>
    </soap:body>
</soap:envelope>
```

| 优点 | 缺点 |
|---|---|
| WSDL 易懂；方法名出现在消息中；**除去了 SOAP 类型信息** | 仍**不能很好校验 SOAP message**（`<myMethod>` 包装元素不在 schema 中定义） |

**③ Document/encoded：该模式不适用**

> [!warning] 反直觉结论
> 原文直接给出：**Document/encoded 不适用**。四种组合里这一组被工程实践淘汰。

**④ Document/literal 非包装（bare）类型**

WSDL：

```xml
<types>
    <schema>
        <element name="xElement" type="xsd:int"/>
        <element name="yElement" type="xsd:float"/>
    </schema>
</types>

<message name="myMethodRequest">
    <part name="x" element="xElement"/>
    <part name="y" element="yElement"/>
</message>
<message name="empty"/>

<portType name="PT">
    <operation name="myMethod">
        <input message="myMethodRequest"/>
        <output message="empty"/>
    </operation>
</portType>
```

SOAP 请求消息：

```xml
<soap:envelope>
    <soap:body>
        <xElement>5</xElement>
        <yElement>5.0</yElement>
    </soap:body>
</soap:envelope>
```

| 优点 | 缺点 |
|---|---|
| 除去 SOAP 类型信息；**可以校验 SOAP message**（`soap:body` 中的信息都定义在 schema 中） | WSDL 复杂；**方法名称在 SOAP 消息中消失** |

**⑤ Document/literal 包装（wrapped）类型**

WSDL：

```xml
<types>
    <schema>
        <element name="myMethod">
            <complexType>
                <sequence>
                    <element name="x" type="xsd:int"/>
                    <element name="y" type="xsd:float"/>
                </sequence>
            </complexType>
        </element>
        <element name="myMethodResponse">
            <complexType/>
        </element>
    </schema>
</types>
<message name="myMethodRequest">
    <part name="parameters" element="myMethod"/>
</message>
<message name="empty">
    <part name="parameters" element="myMethodResponse"/>
</message>

<portType name="PT">
    <operation name="myMethod">
        <input message="myMethodRequest"/>
        <output message="empty"/>
    </operation>
</portType>
```

SOAP 请求消息：

```xml
<soap:envelope>
    <soap:body>
        <myMethod>
            <x>5</x>
            <y>5.0</y>
        </myMethod>
    </soap:body>
</soap:envelope>
```

> [!warning] 高频易错点：Document/literal wrapped 与 RPC/literal 的报文「看起来一样，语义不同」
> - RPC/literal 中 `<myMethod>` 的元素名称 = **WSDL 中 operation 的名称**；
> - Document/literal 中 `<myMethod>` 的元素名称 = `<part name="parameters" element="myMethod"/>` 中 **`element` 属性引用的 type 名称**，只不过它恰好和 operation 名称一样。

**④ Document/literal 包装类型的 4 个判定特征（原文原样列出）**

| 编号 | 特征 |
|---|---|
| a | `operation` 下的 `input message` 引用的 message 元素（`myMethodRequest`），**只有一个 `part` 子元素** |
| b | `part` 元素是一个 **`element`** |
| c | `types` 中定义的 `element` 的 `name` 和 `operation` 的 `name` **一致** |
| d | `element` 元素的 `complexType` 子元素**没有属性** |

| 优点 | 缺点 |
|---|---|
| SOAP 消息**没有类型信息**；SOAP 消息**可以校验**；**方法名称在 SOAP 消息中** | WSDL **过于复杂** |

#### 总结：四种组合的选型规则

> [!note] 核心选型结论（必背）
> 1. **一般情况使用 Document/literal 包装类型。**
> 2. 用 **Document/literal 非包装类型** 的场景：**方法重载**时。
> 3. 用 **RPC/literal** 的场景：存在**方法名不同但参数相同**的方法时。
> 4. 用 **RPC/encoded** 的场景：数据存在**树形（图）结构 / 共享引用**时。

**② 为什么重载时不能用 Document/literal 包装类型？**

```java
public void myMethod(int x, float y);
public void myMethod(int x);
```

因为 Document/literal 包装类型**要求 `types` 中定义 `element` 的 `name` 和 `operation` 的 `name` 一致**，而 XML 中**不能有两个名称相同的 element**（重载的两个方法会要求两个同名 element），所以不能用。

**③ 为什么参数相同、方法名不同时要用 RPC/literal？**

```java
public void myMethod(int x, float y);
public void myMethod(int x);
public void someOtherMethod(int x, float y);
```

Document/literal 非包装类型的 SOAP 消息里**没有方法名称**，服务端收到 `<xElement>5</xElement><yElement>5.0</yElement>` 后**无法判断调用的是 `myMethod(int,float)` 还是 `someOtherMethod(int,float)`**。此时只能使用 **RPC/literal**（报文里带方法名）。

**④ 为什么树形/共享引用结构要用 RPC/encoded？**

树形结构定义：

```xml
<complexType name="Node">
    <sequence>
        <element name="name" type="xsd:string"/>
        <element name="left" type="Node" xsd:nillable="true"/>
        <element name="right" type="Node" xsd:nillable="true"/>
    </sequence>
</complexType>
```

可能出现的数据（A 的两个子节点都指向 B）：

```text
	+-----------+
	|	 A		|
	|			|
	|左		  右|
    +-----------+
	↓		   ↓
	↓		   ↓
	↓		   ↓
	+-----------+
	|	 B		|
	|			|
	|左		  右|
	+-----------+
```

| 编码方式 | 报文 | 结果 |
|---|---|---|
| **RPC/encoded** | `<A><name>A</name><left href="12345"/><right href="12345"/></A>` + `<B id="12345"><name>B</name><left xsi:nil="true"/><right xsi:nil="true"/></B>` | 用 `href`/`id` **引用同一个节点**，无重复 |
| **RPC/literal** | `<A><name>A</name><left>...B 的完整内容...</left><right>...B 的完整内容...</right></A>` | **有重复数据出现**（B 被内联两次） |

> [!warning] 易错点
> encoded 的优点是支持**对象图引用（href/id）**，代价是报文里带 `xsi:type` 等编码信息、体积膨胀且不可 Schema 校验。**只有确实存在共享引用/循环引用时才值得用**。

#### 7、利用 WSDL 文档的 XML 模式校验 SOAP 消息

> [!note] 核心结论
> ① 在接受 SOAP 消息后，**Document 绑定样式**的 SOAP 消息可以利用关联的 **XML 模式进行自我校验**；而 **RPC 模式无法校验**。

Java 校验代码（原文原样保留，用 `javax.xml.validation`）：

```java
try {
	final String schema_uri = XMLConstants.W3C_XML_SCHEMA_NS_URI;
	SchemaFactory factory = SchemaFactory.newInstance(schema_uri);
	Schema schema = factory.newSchema(new StreamSource(args[1]));
	Validator val = schema.newValidator();
	val.validate(new StreamSource(args[0]));
} catch(Exception e) {
	return;
}
```

> [!tip] 复习要点
> `args[0]` = 待校验的 SOAP/XML 文档，`args[1]` = Schema 文件；`XMLConstants.W3C_XML_SCHEMA_NS_URI` 即 `http://www.w3.org/2001/XMLSchema`。这段代码是「document 可校验」这一结论的**代码级证据**。

### 14.4.4 service元素（WSDL 篇 · 编号与 import 重复）

> [!note] 核心考点
> 1. `<service/>` 元素用于为 Web Service 提供的**访问入口**指定详细的**部署细节**。由于每个 `<service/>` 可以定义**多个服务访问入口**，因此 `<service/>` 可以包含多个 `<port/>` 子元素，每个 `<port/>` 定义一个服务访问入口。
> 2. `<port/>` 子元素需要指定两个属性：

| 属性 | 含义 | 约束 |
|---|---|---|
| `name` | 指定 `<port/>` 元素的名称 | — |
| `binding` | 指定为哪个 `<binding/>` 定义的绑定指定服务访问入口 | **必须等于**前面定义的 `<binding/>` 的 `name` 属性值 |

**③ 示例（原文原样保留）**

```xml
<!-- service可以包含多个port元素 -->
<wsdl:service name="HelloWorld">
	<!-- 与之前定义的<binding>的name属性相同 -->
	<wsdl:port binding="tns:HelloWorldSOAPBinding" name="HelloWorldImplPort">
		<soap:address location="http://localhost:8888/cxf-spring/yeeku-services/HelloWorld"></soap:address>
	</wsdl:port>
</wsdl:service>
```

> [!tip] 记忆链条（WSDL 引用完整性）
> `portType.name` ← `binding.type`；`binding.name` ← `port.binding`；`message.name` ← `input/output.message`。**四条引用链必须全部对得上**，WSDL 才合法。
> 另注：此例地址 `http://localhost:8888/cxf-spring/...` 是 **Apache CXF + Spring** 的部署形态，可作为 CXF 与 JAX-WS 关系的旁证。

---

## 三、JAX-WS 实战开发

> [!abstract] 本篇主线
> 原文标题「JAX-WS实战开发」，**无章节编号**（语料里此处缺失编号，如实标注）。本篇是全文的**Java 侧核心**：先用 `wsimport` / `wsgen` 打通 WSDL↔Java 的双向生成，再用一组 JSR-181（Web Services Metadata）注解精确控制生成的 WSDL，最后覆盖有状态服务、发布、客户端调用、异步调用、自定义绑定、端口覆盖。

> [!tip] 复习建议
> 本篇的注解表是**最高频考点**：每个注解「放在 SEI 还是实现类」「默认值是什么」「映射到 WSDL 的哪个元素」三件事必须一起记。

### 3.0 三种 JAX-WS 开发方式

> [!note] 核心考点：三种方法使用 JAX-WS 开发应用程序

| 方式 | 做法 | 工具 | 特点 |
|---|---|---|---|
| **WSDL to Java** | 指向一个 WSDL，生成可移植的 Web 服务工件 | `wsimport` | **契约优先**，先有契约后有代码 |
| **Java to WSDL** | 以 Java 源文件形式创建 **SEI（Service Endpoint Interface）**，用它作为输入生成 WSDL 和其他必需的可移植工件 | `wsgen` | 代码优先 |
| **Start from Java and WSDL** | 编写 Java 类，让 `wsgen` 创建 WSDL 和模式；**在本地保存生成的工件，按需修改**，再通过 `@WebService` 的 `wsdlLocation` 属性把服务实现指向它们 | `wsgen` + `@WebService(wsdlLocation=...)` | 灵巧的工作方式：既便捷又有控制力；**代价是必须保持类与模式和 WSDL 的同步** |

> [!question] 自测
> 三种方式里哪一种「可以最大化便捷性和控制力」，代价是什么？——**Start from Java and WSDL**；代价是必须手工保持 Java 类与 schema/WSDL 同步。

### 3.1 从命令行调用Web服务（wsimport）

> [!note] 核心结论
> 通过 Java 提供的 **`wsimport`** 工具可以很容易完成 **SOAP 协议的 Web 服务客户端生成**工作。

**操作步骤**

1. 先启动服务发布端（原文示例为 `TimeServerPublisher`）；
2. 在 `D:/` 下执行如下命令（原文原样保留）：

```bash
wsimport [-verbose] -keep  -p  client [(-extension) (-d gen)] http://localhost:9876/ts?wsdl
```

**参数详解（必背）**

| 参数 | 含义 | 备注 |
|---|---|---|
| `-keep` | 指示是否**保留编译后的 .java 源文件** | 不加则只留 `.class` |
| `-p client` | 指定生成的 **Java 包名称**，此处为 `client` | 包名称可以是任何符合 Java 命名规则的名称，生成代码自动加入 `package client;` |
| `-extension` | 表示 **WSDL 文档中包括了 SOAP 1.2 绑定** | 可选 |
| `-d gen` | 把生成的 `.java` 和 `.class` 放到**执行 wsimport 命令所在目录下的子目录 `gen`** 中 | 可选 |
| `-verbose` | 执行命令时**显示正在执行的内容** | 可选 |
| `-b a.xml` | 指定**自定义绑定文件**（异步映射等），多个用多个 `-b` | 见 3.13 |
| `-XadditionalHeaders` | 把 WSDL 中 binding 定义的 header **生成到方法签名里**作为额外参数 | 见 `@WebParam` header |

> [!warning] 易错点：`-p` 为什么「比较重要」？
> `wsimport` 命令产生的 `TimeServer.class` **与服务端点接口（SEI）同名**。如果不指定包名，`wsimport` **默认使用服务实现的包名称**作为客户端代码包名称（原文示例为 `ch01.ts`）——这会导致**编译好的 SEI 文件被 wsimport 生成的文件覆盖**。用 `-p` 指定独立包即可避免覆盖。

**⑦ 本地 WSDL 的写法（原文原样保留）**

```bash
wsimport -keep -p client ts.wsdl
```

> [!info] 补充
> 执行后会在 `D:/client` 目录下产生**两个源代码**和对应的编译 class 文件。

### 3.2 Java to WSDL 方法——注解

> [!warning] 最高频考点：注解放在哪里？
> 原文明确：**这些注解除了 `@WebService` 可以放在实现类，其余都放在接口类（SEI）才能生效。**
> 例外：`@WebService` 的 `endpointInterface` 属性是用于**实现类**的（指定 SEI 全名），`portName` **不允许在 SEI 上定义**。

#### 1、`@WebService`

> [!note] 核心定义
> `@WebService` 是 `javax.jws.WebService` 接口的定义，说明该接口是作为服务来使用的。

| 属性 | 映射到 WSDL | 默认值 | 必选 |
|---|---|---|---|
| `name` | `<wsdl:portType>` 元素 | 服务实现类的**非限定名称 + `PortType`** | 可选 |
| `targetNamespace` | 生成 WSDL 的 `definitions` 元素的 `targetNamespace` 属性 | 服务实现类**所在包的名称** | 可选 |
| `serviceName` | `<wsdl:service>` 元素 | 服务实现类的名称 + 字符串 **`Service`** | 可选 |
| `portName` | `<service>` 的 `<port>` 子元素的 `name` 属性 | 实现类名称 + **`Port`** | 可选（**SEI 不允许定义**） |
| `wsdlLocation` | 预定义 WSDL 文件的相对或绝对 URL | — | 可选 |
| `endpointInterface` | 指定实现类中 **SEI 的全名** | — | 仅用于实现类（**SEI 不允许定义**） |

**① `name` 的影响**
`name` 属性改变会影响通过 `wsimport` 生成的客户端代理类（标有 `@WebServiceClient`）的**端口名称**——即客户端代理类中标注 `@WebEndpoint` 的方法名称。若未指定，默认值为**服务端标注 `@WebService` 的类的类名**。

**② `targetNamespace` 的影响**
当通过 `wsimport` 生成客户端类时，**`targetNamespace` 值的倒序就是生成的客户端类的包名**。
> [!tip] 记忆：`targetNamespace` 是 URI 形式（如 `http://ns.soacookbook.com`），倒序后 `com.soacookbook.ns` 正好是 Java 包名——这就是 JAX-WS 包命名的来源。

**③ `serviceName` 的影响（影响三个地方）**

| 编号 | 受影响处 |
|---|---|
| a | `@WebServiceClient` 注解的 `name` 属性 |
| b | 客户端**服务类的类名称** |
| c | 客户端服务类中自动生成的**一个字段的字段名称** |

假设 `serviceName` 是 `Test`，生成的客户端代理类（原文原样保留）：

```java
@WebServiceClient(name="Test", //a
	targetNamespace="http://ns.soacookbook.com")
public class Test //b  extends Service {
	private final static URL TEST_WSDL_LOCATION //c;
}
```

**④ `portName` 的影响**

```xml
<wsdl:service name="Test">
 <wsdl:port name="haha"  binding="tns:hahaBinding">
...
```

> [!warning] 易错点
> `portName` 改变的是**所生成服务类返回服务实现存根的方法的名称**；**在接口（SEI）中，它没有任何效果**。
> 且 `portName` **覆盖** `@WebService` 的 `name` 属性对 `@WebEndpoint` 的 `name` 属性的影响。

假设 `portName` 是 `haha`，`wsimport` 创建的客户端代理类（原文原样保留）：

```java
public class Test extends Service {
	@WebEndpoint(name="haha")
	public CatalogService gethaha() {...}
}
```

**⑤ `wsdlLocation`**
如果指定此特性，则**当 Java 文件与 WSDL 文件中的端口类型和绑定不一致时，`jwsc` Ant 任务不生成 WSDL 文件，并且会返回错误**。

**⑥ `endpointInterface`**
此属性**仅用于当服务属性是一个实现类时**。除了使用 `@WebService` 注释 SEI，**还必须使用 `@WebService` 注释服务实现类**；给实现类加注释时，开发者**只需指定 `endpointInterface` 属性**设置 SEI 全名。

#### 2、`@WebMethod`

> [!note] 核心定义
> 放在 **SEI 方法**上，提供通常在 `wsdl:operation` 元素描述相关的操作方法。

| 属性 | 映射到 WSDL | 默认值 |
|---|---|---|
| `operationName` | `<wsdl:operation>` 元素和 `<wsdl:message>` 的 `name` 属性 | 该方法的名称 |
| `action` | 由方法生成的 `soap:operation` 元素内 **`soapAction`** 属性值 | **空字符串** |
| `exclude` | 明确排除某个 public 方法成为服务操作 | `false` |

> [!warning] 易错点：`@WebMethod` 的「全有或全无」规则
> ② `@WebMethod` 明确地将一个方法指定为服务操作。**如果对一个方法使用了该注解，其他方法都必须使用**，否则其他方法会**被排除在 WSDL 的生成之外**。
> - 一个都不指定 → `@WebService` 类中的 **public 方法自动成为服务操作**；
> - 要排除某个 public 方法 → 用 `@WebMethod(exclude=true)`。

#### 3、`@Oneway`

> [!note] 核心定义
> 指定该方法**只具有输入参数，但不返回值**。此批注**必须只与 `@WebMethod` 批注一起使用**，**没有任何特性**。

> [!warning] 三条非法用法（原文明确）
> 对以下三类方法使用 `@Oneway` 是**错误的**：
> 1. 返回的内容**不是 `void`**；
> 2. 采用 **Holder 类**作为输入参数；
> 3. **抛出 checked 异常**。

```java
@WebMethod()
@Oneway()
public void helloWorld(String input) {
...
}
```

> [!tip] 与 WSDL 的对应
> `@Oneway` 对应的正是 WSDL `portType` 的 **one-way 操作类型**（只有 `<wsdl:input/>`，见 14.4.6）。

#### 4、`@RequestWrapper`

> [!note] 核心定义
> 放在 **SEI 方法**上。`@RequestWrapper` 指定**实现包装 Bean 的 Java 类**——请求的方法参数（由远程调用发送的请求消息中包含的参数）。还可用于**运行时请求消息编组（marshal）/解组（unmarshal）**过程中指定元素的名称和命名空间。

| 属性 | 含义 | 默认值 | 必选 |
|---|---|---|---|
| `localName` | 请求消息 XML 表示形式的**包装元素的本地名称** | 方法名或 `@WebMethod` 的 `operationName` 属性值 | 可选 |
| `targetNamespace` | XML 包装元素定义下的**命名空间** | SEI 的目标命名空间 | 可选 |
| `className` | 实现包装元素的 **Java 类全名** | — | **必须** |

#### 5、`@ResponseWrapper`

> [!note] 核心定义
> 放在 **SEI 方法**上，指定**实现包装 Bean 的 Java 类**——响应的方法参数。还可用于运行时**响应消息**编组/解组过程中指定元素的名称和命名空间。属性表与 `@RequestWrapper` 完全一致（`localName` / `targetNamespace` / `className`，`className` 必须）。

**示例（原文原样保留）**

```java
@RequestWrapper(targetNamespace="http://demo.iona.com/types", className="java.lang.String")
@RequestWrapper(targetNamespace="http://demo.iona.com/types", className="org.eric.demo.Quote")
public Quote getQuote(String ticker);
```

> [!warning] 原文笔误（显式标注）
> 上面示例**两个都是 `@RequestWrapper`**，第二个按语义应为 `@ResponseWrapper`（响应包装）。笔记保留原文写法，复习时按 `@ResponseWrapper` 理解。

> [!info] 与 WSDL 的对应
> 这两个注解控制的正是 **document/literal wrapped** 风格里 `types` 中那对 `xxx` / `xxxResponse` 包装元素（见 14.4.3 types 元素）。若把 `parameterStyle` 设为 `BARE`，则不再生成包装元素，这两个注解也就失效。

#### 6、`@WebFault`

> [!note] 核心定义
> 用来**映射 Java 异常到 `wsdl:fault` 元素**。此信息用于把异常**编组（marshal）到一个代理**，该代理可以由服务的创建者和消费者共同处理。

| 属性 | 含义 | 默认值 | 必选 |
|---|---|---|---|
| `name` | 异常元素的**本地名称** | — | **必须** |
| `targetNamespace` | 异常故障元素定义下的命名空间 | SEI 的目标命名空间 | 可选 |
| `faultName` | 实现异常的 **Java 类全名** | — | 可选 |

> [!tip] 复习要点
> `@WebFault` 是 [[JAX-WS]] 异常映射的**唯一官方入口**：Java 的 checked/unchecked 异常 → WSDL `<wsdl:fault>` → SOAP `<Fault>` 元素（见 14.3.4）。没有 `@WebFault` 的异常会被包装成通用 SOAP Fault，客户端无法按类型 catch。

#### 7、`@WebParam`

> [!note] 核心定义
> 放在 **SEI 自定义方法参数**上。

| 属性 | 含义 | 默认值 | 必选 |
|---|---|---|---|
| `name` | WSDL 文件中参数的名称 | `argN`，**N 从 0 开始** | **必选** |
| `targetNamespace` | 该参数的 XML 名称空间 | 该 Web Service 的 `targetNamespace` | 可选 |
| `mode` | 参数的**流方向** | `WebParam.Mode.IN` | 可选 |
| `header` | 若为 `true`，参数**从消息头而不是消息正文获取** | `false` | 可选 |

**`name` 的映射差异（必背）**

| 样式 | `name` 映射到 |
|---|---|
| **RPC 样式** | 表示该参数的 `<wsdl:part>` 元素的 `name` 属性 |
| **document 样式** | 表示该参数的 `<wsdl:part>` 元素的 `paramter` 属性（**原文拼写如此，标准写法为 `parameter`**） |

**`mode` 的有效值**

| 值 | 说明 |
|---|---|
| `WebParam.Mode.IN` | 输入（默认） |
| `WebParam.Mode.OUT` | 输出 |
| `WebParam.Mode.INOUT` | 输入输出 |

> [!warning] 易错点：OUT / INOUT 的两个硬约束
> 1. 如果指定 `Mode.OUT` 或 `Mode.INOUT`，**该参数的数据类型必须为 `Holder` 或 `Holder` 的扩展**；
> 2. `Mode.OUT` 和 `Mode.INOUT` **仅对 RPC 样式的 Web Service，或映射到头（header）的参数**受支持。

**为什么需要 Holder？**
因为 `INOUT` / `OUT` 参数都表示**传递引用**，而 **Java 中是传值调用**，因此使用 `Holder` 接口实现「传递引用调用」。有一些内置 Holder，如 `IntegerWrapperHolder` 等；也可以自定义 Holder。

**自定义 Holder 示例（为 `BeanTest` 这个 Bean 定义 Holder，原文原样保留）**

```java
public  class BeanTestHolder implements javax.xml.rpc.holders.Holder {
    public BeanTest value;
    public BeanTestHolder(){

    }

    public BeanTestHolder(BeanTest beanTest){
        value=beanTest;
    }
}
```

##### 向 SOAP 请求添加头（`header=true` 的两种做法）

> [!note] 核心场景
> 根据调用的 WSDL 结构，创建一个 **`Holder<T>`** 来把头作为消息参数添加。

**场景 A：头只在 `<binding>` 中声明（不在 `portType` 中）**

WSDL（原文原样保留）：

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
     <soap:binding style="document"  transport="http://schemas.xmlsoap.org/soap/http"/>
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

| 步骤 | 说明 |
|---|---|
| a | 从 `<binding>` 可见操作 `execute` 接收单个参数 `aRequest` 返回 `aResponse`；绑定还指定随 SOAP 消息传递的单个头 `usernameHeader`。**该头没有在 portType 中指定，而是出现在操作定义中**——意味着它**不是服务抽象合同的一部分**。因此 `wsimport` 创建 SEI 时**不会生成任何内容来说明该头**，方法签名为 `public String execute(String arg0)` |
| b | 给 `wsimport` 加入选项 **`-XadditionalHeaders`**，方法签名变为 `public String execute(String arg0, String additionalHeader);` |

**场景 B：WSDL 已把头定义为 message 的 part（用 `Holder<T>`）**

WSDL（原文原样保留）：

```xml
<message name="verify">
    <part name="parameters" element="tns:verify"></part>
    <part name="username" element="tns:username"></part>
    <part name="password" element="tns:password"></part>
</message>

<portType name="EmailCheck">
    <operation name="verify" parameterOrder="parameters username password">
		<input message="tns:verify"></input>
		<output message="tns:verifyResponse"></output>
    </operation>
</portType>

<binding name="EmailCheckPortBinding" type="tns:EmailCheck">
<soap:binding transport="http://schemas.xmlsoap.org/soap/http"  style="document"></soap:binding>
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

| 步骤 | 说明 |
|---|---|
| c | 通过在 `<binding>` 中使用 `<soap:header>` 元素，该 WSDL **允许头作为方法参数传递**，把用户名和密码作为信封中 SOAP `<header>` 元素的子元素添加 |
| d | `<portType>` 的 `verify` 操作指定了 **`parameterOrder` 属性**，给出方法常规参数与 Holder 的顺序：`parameters` 最先，然后 `username`，最后 `password` |
| e | 生成的方法签名与客户端调用见下 |

生成的方法签名（原文原样保留）：

```java
public String verify(
    @WebParam(mode=WebParam.Mode.IN,name="email")String email, 
    @WebParam(mode=WebParam.Mode.INOUT, header=true,name="username") Holder<String> username,
    @WebParam(mode=WebParam.Mode.INOUT, header=true,name="password") Holder<String> password
)
```

客户端调用（原文原样保留）：

```java
...
Holder<String> username = new Holder<String>();
username.value = "ebn";
Holder<String> password = new Holder<String>();
password.value = "sec1";
String response = port.verfify(params, username, password);
```

> [!warning] 原文笔误（显式标注）
> 客户端调用写的是 `port.verfify(...)`，方法名拼写与 WSDL 的 `verify` 不一致（多一个 `f`）。另 `<soap:address location="...">` 未自闭合，且 `</soap:address>` 位置错乱。笔记保留原文。

#### 5、`@WebResult`（原文编号「5」，与 `@RequestWrapper` 段重复）

> [!note] 核心定义
> 放在 **SEI 定义的方法**上，自定义 Web Service **操作返回值**和生成的 WSDL 文件对应元素之间的映射。

| 属性 | 含义 | 默认值 | 必选 |
|---|---|---|---|
| `name` | WSDL 文件中参数的名称 | 返回值 | 可选 |
| `targetNamespace` | 返回值的 XML 名称空间 | 该 Web Service 的 `targetNamespace` | 可选 |
| `header` | 若为 `true`，则**从消息头而不是消息正文获取** | `false` | 可选 |

> [!note] `name` 的映射差异
> - **RPC 样式**：`name` 映射到表示返回值的 `<wsdl:part>` 元素；
> - **document 样式**：该 `<wsdl:part>` 元素的 **`name` 属性为 `result`**（这是 JAX-WS 的固定约定）。

#### 6、`@HandlerChain`（原文编号「6」，与 `@ResponseWrapper` 段重复）

> [!note] 核心定义
> 将 Web Service 与**包含处理程序链配置的外部文件**相关联。配置包括：链中处理程序的列表、它们的**执行顺序**、**初始化参数**等。

| 属性 | 含义 | 必选 |
|---|---|---|
| `file` | 处理程序链配置文件的**相对或绝对 URL**（相对 URL 相对于 JWS 文件位置） | **必选** |
| `name` | 希望与该 Web Service 关联的处理程序链的**名称**（位于 `file` 指向的配置文件中） | **必选** |

**① 何时用 `@HandlerChain` 而不用 `@SOAPMessageHandlers`？**

| 场景 | 选择 |
|---|---|
| a. 希望**多个 Web Service 共享同一个配置** | `@HandlerChain` |
| b. 处理程序链**包括用于多个传输的处理程序** | `@HandlerChain` |
| c. 希望能够**更改处理程序链配置，且不重新编译**实现它的 JWS 文件 | `@HandlerChain` |

**④ JAX-WS 下的两个 Handler 接口**

| 接口 | 处理对象 |
|---|---|
| `LogicalHandler` | 处理的是 **Message Payload**（消息负载，与协议无关的逻辑消息） |
| `SOAPHandler` | 处理的是**整个 SOAP 消息**（含 Envelope/Header） |

**⑤ Handler 链的执行顺序（必背）**

> [!note] 核心结论：像 Servlet Filter 一样
> 依次声明 `H1, H2, H3, H4`：
> - **进站（inbound）**：依次通过 `H1 → H2 → H3 → H4`，然后到 Endpoint；
> - **出站（outbound）**：依次通过 `H4 → H3 → H2 → H1`；
> - **整个消息路径**：`H1 → H2 → H3 → H4 → Endpoint → H4 → H3 → H2 → H1`。

> [!warning] 易错点：LogicalHandler 优先
> 如果同时声明了 `LogicalHandler` 和 `SOAPHandler`，**`LogicalHandler` 要优先于 `SOAPHandler`（LogicalHandler 将提前执行）**。

**每个 Handler 都有两个方法，返回值语义（必背）**

| 阶段 | 条件 | 行为 |
|---|---|---|
| Endpoint **执行之前** | `handleMessage` 返回 **false** | **不再向后执行**，返回 message |
| Endpoint **执行之前** | `handleMessage` **抛出异常** | 后面的 handler 执行 `handleFault`；`handleFault` 返回 **true** → 继续执行后面的 `handleFault`；返回 **false** → **不再执行后面的 handler，直接返回 FaultMessage** |
| Endpoint **执行完毕以后** | `handleMessage` 返回 **false** | **message 方向调头**，继续执行后面的 Handler |
| Endpoint **执行完毕以后** | `handleMessage` **抛出异常** | 后面的 handler 执行 `handleFault`；`handleFault` 返回 true → 继续；返回 false → 不再执行后面的 handler，直接返回 FaultMessage |

> [!note] 正常流程
> 对于正常的 message，经过 handler chain 的时候，会**依次调用每个 handler 的 `handleMessage` 方法**。

**使用示例（原文原样保留）**

```java
@WebService (...)
@HandlerChain(file="HandlerConfig.xml", name="SimpleChain")
public class HandlerChainImpl {
...
}
```

`HandlerConfig.xml`（原文原样保留）：

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<javaee:handler-chains 
     xmlns:javaee="http://java.sun.com/xml/ns/javaee" 
     xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <javaee:handler-chain>
    <javaee:handler>
      <javaee:handler-class>com.mycompany.library.SimpleChain</javaee:handler-class>
    </javaee:handler>
    <javaee:handler>
      <javaee:handler-class>com.mycompany.library.LoggerHandler</javaee:handler-class>
    </javaee:handler>
  </javaee:handler-chain>
</javaee:handler-chains>
```

> [!question] 自测
> 声明顺序为 `SimpleChain` 在前、`LoggerHandler` 在后，一次成功调用的完整路径是什么？
> ——`SimpleChain → LoggerHandler → Endpoint → LoggerHandler → SimpleChain`。

> [!info] 建议复习原书图表：Handler Chain 进出站路径图
> 核心结论：**Handler 是「栈式」而非「线性」的**，声明顺序决定入栈顺序，出栈必然逆序；`handleMessage` 返回 false 在入站=短路拒绝、在出站=提前掉头返回。

#### 7、`@SOAPBinding`

> [!note] 核心定义
> 指定 Web Service 到 **SOAP 消息协议**的映射。如果服务使用 SOAP 绑定，可以用该注释指定绑定属性，**这些属性可直接映射到 WSDL 协议中**，指定一个服务属性。

> [!warning] 作用域与覆盖规则
> - 该注释可以在 **SEI 或 SEI 的任何一个方法**上指定；
> - **方法上的注释会覆盖类上的注释**。

**② 默认值**：如果 `@SOAPBinding` 没有指定，服务一般使用 **doc/literal** 的 SOAP 绑定。

**③ 示例（原文原样保留）**

```java
@SOAPBinding(style=SOAPBinding.Style.DOCUMENT,
                          use=SOAPBinding.Use.LITERAL,
                          parameterStyle=SOAPBinding.ParameterStyle.WRAPPED)
```

| 属性 | 取值 | 说明 |
|---|---|---|
| `style` | `SOAPBinding.Style.DOCUMENT`（**默认**）、`SOAPBinding.Style.RPC` | 指定 **SOAP 消息的样式** |
| `use` | `SOAPBinding.Use.LITERAL`、`SOAPBinding.Use.ENCODED` | 指定 SOAP 消息中的**数据如何被传输** |
| `parameterStyle` | `SOAPBinding.ParameterStyle.WRAPPED`、`SOAPBinding.ParameterStyle.BARE` | 指定 WSDL 协议消息的**方法参数如何映射到 SOAP 消息体** |

> [!warning] 参数约束（原文明确）
> - **只有**将 `style` 设为 `DOCUMENT`、`use` 设为 `LITERAL` 的情况下，才能指定 `WRAPPED`；
> - **如果设置成 RPC 样式，必须使用 `WRAPPED`**。

> [!tip] 与 WSDL 的对应
> `@SOAPBinding` 的三个属性正好对应 WSDL 里 `soap:binding` 的 `style`、`soap:body` 的 `use`，以及是否生成包装元素（见 14.4.3 binding 元素四种组合）。

#### 8、`@SOAPMessageHandler`

> [!note] 核心定义
> 指定 `@SOAPMessageHandler` 数组中的某个特定 **SOAP 消息处理程序**。该批注包括：处理程序的**类名**、**初始化参数**、该处理程序处理的 **SOAP 头的列表**等特性。

| 属性 | 含义 | 默认值 | 必选 |
|---|---|---|---|
| `name` | SOAP 消息处理程序的名称 | 实现 `Handler` 接口（或扩展 `GenericHandler` 抽象类）的**类的名称** | 可选 |
| `className` | 处理程序类的名称 | — | **必选** |
| `initParams` | 初始化期间传递到该处理程序类的**名称/值对数组** | — | 可选 |
| `roles` | 该处理程序实现的 **SOAP 角色的列表** | — | 可选 |
| `headers` | 该处理程序处理的 **SOAP 头的列表**；此数组中每个元素都包含一个定义该处理程序所处理头元素的 **QName** | — | 可选 |

> [!tip] 对比记忆
> `@SOAPMessageHandler` 是**写在 Java 源码里**的内联声明（改配置要重新编译）；`@HandlerChain` 指向**外部 XML 文件**（可热改、可共享）。这就是 ⑥ 里三条选型规则的由来。

#### 9、提供有状态的服务——`WebServiceContext`

> [!note] 核心机制
> ① `WebServiceContext` **类似 Web 容器的 `ServletContext`**，用来**保持状态**。可以用 **`@Resource` 将其注入**，然后用它存储来自**同一客户端的所有请求**的相关数据。
> ② 使用 **HTTP 作为传输层**时，可以把一个 `WebServiceContext` 对象声明为 `Resource`，用它获取 **`HttpSession` 对象**。但**它不适用于 HTTP 之外的传输**。

> [!warning] 易错点：@Resource 拼写
> 原文写作「可以用 `@Resouce` 将其注入」——**正确注解名是 `@Resource`**（`javax.annotation.Resource`）。笔记保留原文写法，复习时按 `@Resource` 记。

**③ JAX-WS 参考实现的简化方案**：可以使用一个简单的注解 **`@HttpSessionScope`**，它封装了上面的解决方案，因此编码较少。

**服务端代码（原文原样保留）**

```java
@WebService
public class CounterContextWS {
    @Resource
    private WebServiceContext wsContext;
    
    public int getCounter() {
        MessageContext mc = wsContext.getMessageContext();
        HttpSession session = (HttpServletRequest)mc.
            get(MessageContext.Servlet_REQUEST)).getSession();
        Integer count = (Integer)session.getAttribute("count");
        if (count == null)
            count = 0;
        count++;
        session.setAttribute("count", count);
        return count;
    }
}
```

**JSP 客户端部分代码（原文原样保留）**

```java
CounterContextWS port = null;
if (session.isNew()) {
    CounterContextWSService service = new CounterContextWSService();
    port = service.getCounterContextWSPort();
    session.setAttribute("port", port);
    ((BindingProvider)port).getRequestContext().
        put(BindingProvider.SESSION_MAINTAIN_PROPERTY,true);         
}
port = (CounterContextWS)session.getAttribute("port");
int result = port.getCounter();
```

> [!note] 关键 API
> - `wsContext.getMessageContext()` → `MessageContext`；
> - `mc.get(MessageContext.Servlet_REQUEST)` → `HttpServletRequest`（原文常量名写作 `Servlet_REQUEST`）；
> - 客户端必须设置 **`BindingProvider.SESSION_MAINTAIN_PROPERTY = true`** 才能维持会话（等价于让 JAX-WS 发送 cookie）。

> [!warning] 原文代码笔误（显式标注）
> `(HttpServletRequest)mc.get(MessageContext.Servlet_REQUEST)).getSession()` 中**多了一个右括号** `)`。另 `MessageContext` 常量在标准 API 中为 `MessageContext.SERVLET_REQUEST`（全大写），原文写作 `Servlet_REQUEST`。

#### 9、发布 WebService（原文编号「9」重复）

> [!note] 核心机制
> 用 `javax.xml.ws.Endpoint.publish(String address, Object implementor)` 即可**一行发布**一个 Web Service，无须 Web 容器。

```java
@WebService(name = "CalcuatorPort", 
serviceName = "CalcuatorService", 
targetNamespace = "http://superbiz.org/wsdl", 
endpointInterface = "com.sjw.ws.demo.CalculatorWs")
public class Calculator {
	public int sum(int add1, int add2) {
		return add1 + add2;
	}

	public int multiply(int mul1, int mul2) {
		return mul1 * mul2;
	}
	
	public static void main(String[] args) {
		Calculator server = new Calculator();
		Endpoint endpoint = Endpoint.publish(
				"http://localhost:8091/wisequotes", server);
	}
}
```

| 注解属性 | 值 | 效果 |
|---|---|---|
| `name` | `CalcuatorPort` | `portType` 名称 |
| `serviceName` | `CalcuatorService` | `service` 名称 |
| `targetNamespace` | `http://superbiz.org/wsdl` | 契约命名空间，客户端包名由其倒序决定 |
| `endpointInterface` | `com.sjw.ws.demo.CalculatorWs` | 指向 SEI 全名（**仅实现类可用**） |

> [!tip] 复习要点
> `Endpoint.publish` 是 **JDK 内置轻量级发布**（基于 `com.sun.net.httpserver`），适合演示与单元集成；生产部署到 Servlet 容器时走 `sun-jaxws.xml` + `web.xml`（**本语料未涉及这两个描述符，如实标注为原文缺失**）。

#### 10、客户端调用的两种方法

**① 使用 `wsimport` 生成客户端后调用（原文原样保留）**

```java
public static void main(String[] args) {
	CalcuatorService service1 = new CalcuatorService();
	CalculatorWs port = service1.getCalcuatorPortPort();
	port.sum(1, 2);
	
}
```

**② 使用 `Service` 生成代理调用（此时客户端需要有服务端的类）（原文原样保留）**

```java
public void test() throws Exception {
	Service calculatorService = Service.create(
			new URL("http://localhost:8091/wisequotes?wsdl"),
			new QName("http://superbiz.org/wsdl", "CalculatorService"));

	CalculatorWs calculator = calculatorService.getPort(CalculatorWs.class);
	calculator.sum(4, 6)；
}
```

| 方法 | 前提 | 特点 |
|---|---|---|
| ① wsimport 生成 | 只需 WSDL（可远程 URL） | 生成完整客户端工件，**无须共享服务端类** |
| ② `Service.create` | **客户端需要有服务端的 SEI 类** | 动态创建，靠 `QName(namespaceURI, localPart)` 定位 service |

> [!warning] 原文笔误（显式标注）
> ① 中 `CalcuatorService` / `CalcuatorPort` 是 `Calculator` 的拼写错误（少了 `l`），但**必须与服务端注解保持一致**才不会出错；② 中 `QName` 用的是 `CalculatorService`（正确拼写），而服务端注解写的是 `CalcuatorService`——**原文此处自相矛盾**，实际运行时会导致找不到 service。另 `calculator.sum(4, 6)；` 用的是**中文分号** `；`。

#### 11、对 JAX-WS 客户端实现异步调用

> [!note] 核心结论（必背）
> ① 在 WSDL 中，向服务端添加 **`<enableAsyncMapping>` 自定义绑定**，然后使用 SEI 提供的某种 `invokeAsync` 方法。异步 Web 服务客户端可以通过**两种方式**构建：**回调**或**轮询**。

> [!warning] 最高频易错点
> ② **在试图使用异步调用之前，需要在 WSDL 中修改 binding 元素**，否则**调用看起来成功，实际仍然是同步，调用仍然会阻塞**。

**两种异步方式对比**

| 方式 | 客户端行为 |
|---|---|
| **轮询（polling）** | 客户端会**阻塞**，**重复检查**响应 |
| **回调（callback）** | 调用时客户端必须将一个 **`AsyncHandler<T>`** 传给 Web 服务操作，获得响应时将**填充给处理程序对象**，应用程序线程可以**同时继续其他业务** |

##### ④ 启用方法

在一个 `xxx.xml` 中声明异步绑定内容，然后在 `wsimport` 生成客户端时指向该绑定（原文原样保留）：

```xml
<bindings
    xmlns:xsd="http://www.w3.org/2001/XMLSchema"
    xmlns:wsdl="http://schemas.xmlsoap.org/wsdl/"
    wsdlLocaption="http://localhost:8080/soaCookbookWS/SoaCookbookService?wsdl"
    xmlns="http://java.sun.com/xml/ns/jaxws">
    <bindings node="wsdl:definitions">
        <enableAsyncMapping>true</enableAsyncMapping>
    </bindings>
</bindings>
```

> [!warning] 原文笔误（显式标注）
> 属性名写作 **`wsdlLocaption`**，正确应为 **`wsdlLocation`**。笔记保留原文。

生成命令（原文原样保留）：

```bash
wsimport -b a.xml
```

多个异步绑定则使用多个 `-b` 选项：

```bash
wsimport -b a.xml  -b b.xml
```

##### ⑤ 使用异步轮询

| 步骤 | 说明 |
|---|---|
| a | 使用上面的异步绑定后，生成的 SEI 中轮询方法返回 **`Response<T>`**，而不是像常规方法一样返回 `T` |
| b | `javax.xml.ws.Response<T>` 是**封装了常规返回类型的标准 JAX-WS 类**，它**扩展了 `Future<T>`** |
| c | 客户端调用代码如下 |

```java
MyService service = new MyService();
CatalogService cs = service.getMyPort();
Response<Book> rep = cs.getBookAsync("12345");
while (!rep.isDone()) {
    System.out.println("Wating...");
    Thread.sleep(1000);
}
Book book = rep.get();
System.out.println("book async: "+book);
System.out.println("book sync: "+cs.getBook("12345"));
```

**d. 客户端的存根 Service（`CatalogService`）会生成三个方法（原文原样保留）：**

```java
public Response<Book> getBookAsync(String isbn) //异步
public Future<?> getBookAsync(String isbn,AsyncHandler<Book> asyncHandler) //异步
public Book getBook(String isbn) //同步
```

> [!note] 行为对比（⑤）
> 如果服务端 Service **睡眠了一段时间**：
> - 异步调用 → 进入**循环等待**（`while(!rep.isDone())`，每 1 秒打印 `Wating...`）；
> - 同步调用 `cs.getBook("12345")` → 客户端**卡死和服务端一样的时间**后才得到结果。

##### ⑥ 使用异步回调

| 步骤 | 说明 |
|---|---|
| a | 使用 `public Future<?> getBookAsync(String isbn,AsyncHandler<Book> asyncHandler)` 方法；需编写**继承接口 `AsyncHandler`** 的回调处理程序，该接口**只有一个方法 `handleResponse(Response<Book> in)`** |
| b | 见下方约束 |
| c | 客户端调用代码 |
| d | 若服务端睡眠一段时间，异步调用会进入循环；**当 `task.isDone()` 完成，`MyHandler` 的 `handleResponse` 方法自动执行** |

> [!warning] 回调程序的三条硬约束（原文明确）
> 回调程序**不应该是 EJB 或 Servlet**，也**不能指定事务环境**。意味着：虽然可以在该接口的方法中**创建 `UserTransaction`**，但**无法将它传播给其他资源**，**在方法退出前必须提交或回滚事务**。

```java
public MyHandler implements AsyncHandler<Book> {
    private Book book;
    @Overrided
    public void handleResponse(Response<Book> in) {
        book = in.get();
    }
    
    public Book get() {
        return book;
    }
}
```

```java
MyService service = new MyService();
CatalogService cs = service.getMyPort();
MyHandler handler = new MyHandler();
Future<?> task = cs.getBookAsync("1234", handler);
while(!task.isDone()) {
    System.out.println("Wating...");
    Thread.sleep(1000);
}
```

> [!warning] 原文笔误（显式标注）
> ① `public MyHandler implements AsyncHandler<Book>` **缺少 `class` 关键字**；② `@Overrided` 应为 **`@Override`**。笔记保留原文。

##### ⑦ Dispatch 的异步方法

> [!note] 核心结论
> 对于上述 2 种异步方法，如果使用的是 **SAAJ**，那么 **`Dispatch<T>`** 有对应的这两种异步方法（原文原样保留）：

```java
Response<T> invokeAsync(T msg)
Future<?> invokeAsync(T msg, AsyncHandler<T> handler)
```

#### 12、自定义绑定（JAX-WS Customization）

> [!note] 核心概念
> ① 对于自定义绑定，可以使用**外部绑定文档**或 **WSDL 中直接嵌入元素**的形式。无论哪种情况，这些元素都定义在命名空间 **`http://java.sun.com/xml/ns/jaxws`** 中，并通常有一个前缀 **JAX-WS**；元素 **`JAX-WS:bindings`** 用于**包含所有其他绑定声明**。

**② 使用外部绑定文件**（原文原样保留）

```xml
<jaxws:bindings wsdlLocation="http://ns.soacookbook.com/Calculator.wsdl">
    <jaxws:packageName="com.soacookbook.calc">
      <jaxws:javadoc>
		The 'add' operations in this package will be available asynchronously.
      </jaxws:javadoc>
    </jaxws:packageName>
    <jaxws:bindings node="wsdl:operation[@name='add']">
      <jaxws:enableAsyncMapping>true</jaxws:enableAsyncMapping>
    </jaxws:bindings>
<jaxws:bindings>
```

| 元素/属性 | 作用 |
|---|---|
| `wsdlLocation` | 指定适合的 WSDL 位置 |
| `jaxws:packageName` | 定制生成的 **Java 包名** |
| `jaxws:javadoc` | 为生成的包添加 **JavaDoc** |
| `jaxws:bindings node="XPath"` | `node` 属性**允许对目标 WSDL 中 XPath 表达式指定的元素应用绑定机制** |
| `jaxws:enableAsyncMapping` | 为指定操作**生成异步方法** |

> [!warning] 原文 XML 错误（显式标注）
> 上例中 `<jaxws:packageName="com.soacookbook.calc">` 把值写成了**元素名的一部分**（应为 `<jaxws:package name="com.soacookbook.calc">` 或 `<jaxws:packageName>com.soacookbook.calc</jaxws:packageName>`），且最外层 `<jaxws:bindings>` **未闭合**（缺少 `/`）。笔记保留原文。

**③ 使用内嵌元素**（原文原样保留）

```xml
<wsdl:definitions targetNamespace="..." 
  xmlns:jaxws="http:java.sun.com/xml/ns/jaxws">
  <wsdl:portType name="CalculatorWS">
    <wsdl:operation name="add">
        <wsdl:input message="tns:add"></input>
        <wsdl:output message="tns:addResponse"></output>
    </wsdl:operation>
    <jaxws:bindings>
        <jaxws:enableAsyncMapping>true</jaxws:enableAsyncMapping>
    <jaxws:bindings>
  </wsdl:portType>
</wsdl:definitions>
```

> [!note] 内嵌 vs 外部的两条区别
> - **不要**在 `jaxws:bindings` 中指定 **WSDL 位置**，因为任何定制**只适用于当前 WSDL**；
> - **不允许使用 XPath 表达式**指定定制声明适用的节点。

> [!warning] 原文笔误（显式标注）
> 命名空间写作 `http:java.sun.com/xml/ns/jaxws`——**少了两个斜杠**，正确为 `http://java.sun.com/xml/ns/jaxws`。另内层 `<jaxws:bindings>` 结束标签缺少 `/`。

#### 13、覆盖客户端代理类的端口信息

> [!note] 核心机制
> ① 当生成 WSDL 服务代理时，**端口 + 地址被硬编码到类中**。可以使用 `javax.xml.ws.BindingProvider` 接口中的**常数**来覆盖客户端将接触的**端点位置**。

```java
MyService service = new MyService();
CatalogService port = service.getMyPort();
((BindingProvider)port).getRequestContext().put(BindingProvider.ENDPOINT_ADDRESS_PROPERTY,
"http://localhost:9999/myservice?wsdl");
Book book port.getBook("1234");
```

| 常量 | 作用 |
|---|---|
| `BindingProvider.ENDPOINT_ADDRESS_PROPERTY` | 覆盖**端点地址** |
| `BindingProvider.SESSION_MAINTAIN_PROPERTY` | 维持 HTTP **会话**（见 3.2 有状态服务） |

> [!note] ② 价值
> 这种方式可以让客户端**动态指定不同策略、不同版本的 WSDL**。

> [!warning] 原文笔误（显式标注）
> 最后一行 `Book book port.getBook("1234");` **缺少赋值号 `=`**，应为 `Book book = port.getBook("1234");`。

---

## 四、XML 和 SOAP 协议（14.3）

> [!abstract] 本篇主线
> **SOAP** 是真正**在线上跑的报文格式**。本篇回答三个问题：SOAP 是什么（14.1.2.1）、报文长什么样（14.3.1）、`Header` / `Body` / `Fault` 三元素各自承载什么（14.3.2 ~ 14.3.4）。

> [!warning] 原文顺序倒置
> 原文把 `14.3 XML和SOAP协议` 放在 `14.4 XML和WSDL` 之后，且 SOAP 概述的编号 `14.1.2.1` 比 WSDL 概述 `14.1.2.2` 还小。笔记保留原文编号，阅读顺序按笔记重排。

### 14.3 XML和SOAP协议

（本节原文仅有标题，作为 SOAP 部分的总起，无正文段落。）

### 14.1.2.1 SOAP（简单对象访问协议）

> [!note] 核心定义
> **SOAP** 是一种**具有扩展性的 XML 消息协议**。SOAP 允许一个应用向另一个应用发送 XML 消息。

**SOAP 的关键特性**

| 特性 | 说明 |
|---|---|
| 只定义两件事 | **消息结构** + **消息处理协议** |
| 与传输协议独立 | 能通过 **HTTP、JMS 或 SMTP** 协议传输；**大多采用 HTTP 传输** |

**SOAP 包括 4 个方面（必背）**

| 编号 | 方面 | 内容 |
|---|---|---|
| ① | **SOAP 封装结构** | 定义一个框架，描述消息中的**内容是什么、是谁发送的、谁应当接受并处理它、以及如何处理** |
| ② | **SOAP 编码规则** | 定义一种**序列化机制**，用于表示应用程序需要使用的数据类型的实例 |
| ③ | **SOAP RPC 表示** | 定了一个协定，用于表示**远程过程调用和应答** |
| ④ | **SOAP 绑定** | 定义 SOAP 使用**哪种协议交换信息**。使用 **HTTP / TCP / UDP** 协议都可以 |

### 14.3.1 SOAP基本语法

> [!note] 核心考点：SOAP 消息的 3 个主要元素

| 元素 | 是否必须 | 作用 |
|---|---|---|
| `<Envelope/>` | **必须**（根元素） | SOAP 消息对应的 XML 文档以该元素作为根元素；还有**可选的 SOAP 附件** |
| `<Header/>` | 可选 | 包含 SOAP 消息的**头信息** |
| `<Body/>` | **必须** | 包含**所有的调用和响应信息** |

> [!note] 命名空间
> 上面所有元素都位于 SOAP 所定义的命名空间中：**`http://www.w3.org/2003/05/soap-envelop`**

> [!warning] 原文笔误（显式标注）
> 该命名空间原文写作 **`soap-envelop`**（缺尾字母 `e`），标准 SOAP 1.2 命名空间是 `http://www.w3.org/2003/05/soap-envelope`。**全篇多处示例都用 `soap-envelop`，笔记一律保留原文**。

> [!note] ③ 交换模式
> 从发送者到接收者，SOAP 消息传输是**单向**的。因此，**SOAP 消息的基本交换模式是单向的**（复杂的请求-响应由两个单向消息组合而成）。

### 14.3.2 Header元素

> [!note] 核心定义
> 1. `<Header/>` 是**可选**元素，用于定义 SOAP 头信息，主要用于传递**程序的专用信息**（比如**认证、支付**等）。
> 2. **如果 Header 元素被提供，它必须是 `<Envelope/>` 元素的第一个子元素。**

**② 示例（原文原样保留）**

```xml
<?xml version='1.0' ?>
<env:Envelope xmlns:env="http://www.w3.org/2003/05/soap-envelop"
	evn:encodingStyle="http://www.w3.org/2003/05/soap-encoding">
<env:Header>
	<crazyit:price xmlns:m="http://www.crazyit.org/crazyit/" env:mustUnderstand="true">
		99.00
	</crazyit:price>
</env:Header>
...
</env:Envelope>
```

> [!note] `mustUnderstand="true"` 的含义
> 表明该子元素（`<price/>`）的值**必须得到处理**。

> [!warning] 原文笔误（显式标注）
> `evn:encodingStyle` 前缀拼写错误（应为 `env:`）；`xmlns:m=` 声明的前缀是 `m`，但元素用的是 `crazyit:` 前缀（下一段的同款示例里已改为 `xmlns:crazyit=`）。笔记保留原文。

**③ SOAP 在默认命名空间中定义的 3 个属性**

> [!note] 核心结论
> SOAP 定义了 **3 个属性**（即**所有 SOAP 标签都有这 3 个属性**）：**`role`**、**`mustUnderstand`**、**`encodingStyle`**。这些属性**指定容器应该如何处理 SOAP 消息**。

#### 4、`role` 属性

**① SOAP 节点与消息路径**

| 术语 | 定义 |
|---|---|
| **SOAP 节点** | 可以发送和接收 SOAP 消息的**软件代理** |
| **原始发送节点** | **启动消息传递**的 SOAP 节点 |
| **最终接收节点** | **使用和处理** SOAP 消息的**最后一个**节点 |
| **中介节点** | 位于原始发送节点和最终接收节点之间的**任意节点** |
| **消息路径** | 消息经过的**所有中介节点和最终接收节点**的统称 |

> [!note] 关键约束
> - 消息中介**只对报头做检查**，而**不应该对 SOAP 报体做任何操作**；
> - 这说明 **SOAP 报头只包括一些适合于最终接收者和中介的元数据信息**（例如：报头包括一个发送者作为凭证的**数字签名**信息）；
> - **中介节点既是 SOAP 消息的接收者，也是发送者**，主要用于实现**分布式处理**。

**③ 为什么需要 role？**
并非 SOAP 消息的所有部分均打算传送到最终接收点，**某个部分也许只希望传送给消息路径上的一个或多个中介节点**。因此使用 `role` 属性来**把 `<Header/>` 元素寻址到一个或多个特定的节点**。

**`role` 属性值与节点类型的对应（必背表）**

| 节点类型 | `none` | `next` | `unltimateReceiver` |
|---|---|---|---|
| **原始发送节点** | 不适用 | 不适用 | 不适用 |
| **中介节点** | 不 | **是** | 不 |
| **最终接收节点** | 不 | 不 | **是** |

> [!note] 默认值
> `role` 属性的默认值为：**`unltimateReceiver`**（**原文拼写如此**，标准写法为 `ultimateReceiver` / `http://www.w3.org/2003/05/soap-envelope/role/ultimateReceiver`，笔记保留原文）。

**示例（原文原样保留）**

```xml
<?xml version='1.0' ?>
<env:Envelope xmlns:env="http://www.w3.org/2003/05/soap-envelop"
	env:encodingStyle="http://www.w3.org/2003/05/soap-encoding">
<env:Header>
	<crazyit:price xmlns:crazyit="http://www.crazyit.org/crazyit/" 
		env:role="http://www.w3.org/2003/05/soap-envelop/role/next" // role的值为next
		env:mustUnderstand="true">
		99.00
	</crazyit:price>
</env:Header>
```

> [!tip] 记忆法
> `next` = 「交给路径上的**下一个**节点处理」（中介节点命中）；`ultimateReceiver` = 「只有**最终接收者**才处理」；`none` = 「**谁都不**处理」（连中介和终点都不处理）。

#### 5、`mustUnderstand`

> [!note] 核心定义
> 用于指出**在该 Header block 未被认出**的情况下，该节点**是否可以忽略** Header block。

| Header block 类型 | 条件 |
|---|---|
| **必需 Header block** | 带有 `mustUnderstand="true"` |
| **可选 Header block** | 带有 `mustUnderstand="false"` 或**未指定** `mustUnderstand` 属性 |

> [!warning] 易错点
> 「必需」的含义是：**接收节点若不认识这个头，必须返回 Fault，不能当作没看见直接忽略**。这是 SOAP 头实现「认证/事务」等强制性语义的基础。

### 14.3.3 Body元素

> [!note] 核心定义
> 1. `<Body/>` 包含**实际的 SOAP 消息**。`<Body/>` 元素里**可以包含任何合法的子元素**，用于包含实际需要传递的 SOAP 消息。

**示例（原文原样保留）**

```xml
<?xml version='1.0' ?>
<env:Envelope xmlns:env="http://www.w3.org/2003/05/soap-envelop"
	evn:encodingStyle="http://www.w3.org/2003/05/soap-encoding">
<env:Body>
	<crazyit:getPrice xmlns:crazyit="http://www.crazyit.org/crazyit/">
		<crazyit:book>java</crazyit:book>
	</crazyit:getPrice>
</env:Body>
</env:Envelope>
```

> [!note] 关键结论
> 上面 SOAP 请求希望获取 **java 书籍的价格**。**`<getPrice>` 和 `<book>` 子元素都不是 SOAP 标准的一部分**，是**应用程序专有**的。

> [!tip] 复习要点
> 这正是 **SOAP** 与 **WSDL** 的分工：**SOAP 只规定 `Envelope/Header/Body/Fault` 四个骨架元素**，Body 里装什么由 WSDL 的 schema（types）决定——这也解释了为什么 document 样式能用 schema 校验 Body，而 RPC 样式不行。

### 14.3.4 Fault元素

> [!note] 核心考点：Fault 的 5 个子元素
> 1. `<Fault/>` 元素处理 SOAP 消息**内部的错误和状态信息**，来自 SOAP 消息的错误将被保存在 `<Fault/>` 元素之内。

| 子元素 | 保存内容 |
|---|---|
| `<Code/>` | 保存**识别错误的错误代码** |
| `<Reason/>` | 保存**可供人阅读**的引发错误的原因 |
| `<Node/>` | 保存**消息路径上引发该错误的 SOAP 节点** |
| `<Role/>` | 保存引发该错误的 SOAP 节点在消息路径上**所扮演的角色** |
| `<Detail/>` | 保存该错误、**应用程序特定**的错误信息 |

> [!tip] 与 JAX-WS 的对应
> `<Detail/>` 就是 `@WebFault` 映射的目标，`<Code/>`/`<Reason/>` 由 JAX-WS 运行时自动填充；Java 侧的 `SOAPFaultException` 最终序列化成这个 `<Fault/>`（见 14.4.3 的 Handler 章节，`handleFault` 返回 false 时直接返回 FaultMessage）。

---

## 五、使用 SAAJ（14.4 · SAAJ 篇）

> [!abstract] 本篇主线
> **SAAJ**（SOAP with Attachments API for Java）是**绕过 wsimport/wsdl2java，手工拼装 SOAP 报文**的底层 API。本篇按「是什么 → 包和类 → QName → 16 种操作 → MessageContext」展开。

> [!warning] 原文编号冲突
> 本节的 `14.4` 与前面「14.4 XML和WSDL」**完全重号**，属于不同来源的讲义拼接。笔记保留原号，用「（SAAJ 篇）」区分。

### 14.4 使用SAAJ

> [!note] 核心定义与定位
> 1. **SAAJ = SOAP with Attachments API for Java**，用于创建能够与**基于 SOAP 的 Web 服务**进行通信的**客户端**。
> 2. SAAJ 用**编程的方法手工创建信封以及内容**，但**代码会很长**，而且调用 Web 服务时**需要对必须处理的请求和响应的内容结构有深入的理解**。
> 3. **使用 SAAJ 意味着不使用 `wsimport` 和 `wsdl2java` 之类的工具**，这些工具适用于 [[JAX-WS]]。

### 14.4.1 SAAJ包和类

> [!note] 核心考点
> 1. **JDK 5 后就包含了 SAAJ API**，所有的类都放在 **`javax.xml.soap`** 以及其子包中。
> 2. **`SOAPMessage` 类是所有 SOAP 类的根**。创建完它后，就可以创建消息的信封、创建 `SOAPPart` 对象（它包含信封）；由于**信封封装头和主体**，因此可以从信封调用 API 获取头和主体。SAAJ API **使用大量工厂**。

**标准创建序列（原文原样保留，必背）**

```java
MessageFactory mf = MessageFactory.newInstance();
SOAPMessage message = mf.createMessage();
SOAPPart soapPart = message.getSOAPPart();
SOAPEnvelope env = soapPart.getEnvelope();
SOAPBody body = env.getBody();
SOAPHeader header = env.getHeader();
```

> [!tip] 层级链记忆
> `SOAPMessage → SOAPPart → SOAPEnvelope → (SOAPHeader / SOAPBody) → SOAPElement`
> 对应 XML：`Message → Part → Envelope → (Header / Body) → 子元素`

> [!note] 3、`SOAPElement` 接口
> 在 SAAJ 中，SOAP 规范描述的对象（**信封、主体、头、错误**等）**都实现了 `SOAPElement` 接口**。该接口提供基本方法处理对象内容：
> - 获取**元信息**（命名空间、编码样式）；
> - 操作 **XML 树数据**：添加属性、添加子元素、获得内容的文本值。

### 14.4.2 创建带有限定名称的SOAP元素

> [!note] 核心考点：`QName`
> 1. 使用 **`javax.xml.namespace.QName`（Java 5 新增）**，它代表一种**限定名称**，允许定义**命名空间 URI、前缀和本地名称**，它们是**不可变类**。

**示例（原文原样保留）**

```java
QName bodyName = new QName("http://example.com", "getQuote", "e");
```

| 组成部分 | 值 | 作用 |
|---|---|---|
| **名称空间 URI** | `http://example.com` | 作用**类似 Java 包**，划分两组不同元素之间的**逻辑界限**；允许**同名但不同属性的多个元素包含同一本地部件**，它们不会冲突 |
| **本地部件** | `getQuote` | 元素名 |
| **前缀** | `e` | 是命名空间的**一种快捷方式** |

**生成的 XML 元素**

```xml
<e:getQuto xmlns:e="http://example.com"/>
```

**只使用命名空间和本地部件的 `QName`（则创建后没有 `e`）**

```java
QName bodyName = new QName("http://example.com", "getQuote");
```

```xml
<getQuto xmlns="http://example.com"/>
```

> [!warning] 易错点
> ③ **`QName` 的 `equals` 和 `hashCode` 方法不使用前缀**——两个 `QName` 只要 namespaceURI 与 localPart 相同就相等，前缀不同不影响比较。

> [!warning] 原文笔误（显式标注）
> 生成的 XML 示例写作 `<e:getQuto ...>` / `<getQuto ...>`，元素名是 **`getQuto`**（少了 `e`），与 `QName` 的本地部件 `getQuote` 不一致。另包名写作 `javax.xml.namspace`（缺 `e`），正确为 `javax.xml.namespace`。

### 14.4.3 SOAP的各种操作

> [!note] 核心说明
> 1. 使用 **`javax.xml.ws.soap.SOAPMessage`** 类来构建**信封、任何头、主体和任何附加**。它是 **JDK 6 内置 SAAJ 1.3 API** 的一部分。

> [!warning] 原文笔误（显式标注）
> 标准 SAAJ 的 `SOAPMessage` 完整类名是 **`javax.xml.soap.SOAPMessage`**，原文写作 `javax.xml.ws.soap.SOAPMessage`。笔记保留原文。

#### 2~3、SOAP 1.1 消息文本与生成代码

**② SOAP 1.1 消息文本（原文原样保留）**

```xml
<SOAP-ENV:Envelope xlmns:SOAP-ENV="http://Schemas.xmlsoap.org/soap/envelope/">
	<SOAP-ENV:Header/>
	<SOAP-ENV:Body>
		<isbn xmlns="http://ns.soacookbook.com/catelog">12345</isbn>
	</SOAP-ENV:Body/>
<SOAP-ENV:Envelope/>
```

> [!warning] 原文笔误（显式标注）
> 上面 XML 中：① `xlmns` 应为 **`xmlns`**；② `<SOAP-ENV:Body/>`、` <SOAP-ENV:Envelope/>` 的**结束标签错误地写成自闭合形式**（应为 `</SOAP-ENV:Body>`、`</SOAP-ENV:Envelope>`）；③ 命名空间大小写 `http://Schemas.xmlsoap.org/...` 与标准 `http://schemas.xmlsoap.org/soap/envelope/` 不符。

**③ 生成这段消息的代码（原文原样保留）**

```java
URL wsdl = new URL("http://localhost/CatalogService/Catalog?wsdl");
String ns = "http://ns.soacookbook.com/catelog";
// 创建Service名称
String svcName = "CatalogService";
QName svcQName = new QName(ns, svcName);
// 得到一个代理包装，此时服务端的WebService必须启动，否则该语句报无法连接
Service service = Service.create(wsdl, svcQName);
// 创建端口名称
String portName = "CatalogPort";
QName portQName = new QName(ns, portName);
// 创建本地动态服务代理
Dispatch<SOAPMessage> dispatch = service.createDispatch(portQName, SOAPMessage.class, Service.Mode.MESSAGE);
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
// 将元素加入body
body.addBodyElement(isbnQName).setValue("12345");
/**
     将SOAP相应写出到输出流，比如控制台或某个文件
     使用SOAPMessage.writeTo方法
     这是一种简单的测试、调试方法，防止通过SAAJ创建SOAP信封
     时忘记声明头或命名空间之类的。
**/
soapMsg.writeTo(System.out);
// 调用本地动态服务代理，并且通过代理自动调用web服务端，返回结果是web服务端的响应
SOAPMessage response = dispatch.invoke(soapMsg);
/**   
    当调用extractContentAsDocument()时，JAX-WS将创建一个新的DOM节点，删除SOAPElement部件，
    将SOAP主体作为文档元素添加到新的DOM节点。
**/   
Document doc = response.getSOAPBody().extractContentAsDocument();
NodeList isbnNodes = (NodeList)doc.getElementByTagName("lastName");
String value = isbnNodes.item(0).getTextContent();
response.writeTo(System.out);
```

| 步骤 | API | 说明 |
|---|---|---|
| 1 | `Service.create(wsdl, svcQName)` | 得到代理包装；**此时服务端的 WebService 必须启动，否则该语句报无法连接** |
| 2 | `service.createDispatch(portQName, SOAPMessage.class, Service.Mode.MESSAGE)` | 创建**本地动态服务代理** |
| 3 | `MessageFactory.newInstance().createMessage()` | 创建 SOAP 消息 |
| 4 | `message.getSOAPPart().getEnvelope().getBody()` | 拿到 Body |
| 5 | `body.addBodyElement(isbnQName).setValue("12345")` | 创建元素并加入 body |
| 6 | `soapMsg.writeTo(System.out)` | **调试利器**：把 SOAP 写出到输出流，防止忘记声明头或命名空间 |
| 7 | `dispatch.invoke(soapMsg)` | 通过代理自动调用 web 服务端，返回响应 |
| 8 | `response.getSOAPBody().extractContentAsDocument()` | JAX-WS 创建**新的 DOM 节点**，删除 `SOAPElement` 部件，把 SOAP 主体作为**文档元素**添加到新 DOM |

> [!warning] 原文笔误（显式标注）
> ① 创建消息用 `soapMsg`，但下一行却用 `message.getSOAPPart()`（**变量名不一致**）；② 查询标签用的是 `"lastName"`，而请求里放的是 `isbn`（**语义对不上**）；③ 原文编号从 3 直接跳到 **5**（缺 4）。

#### 5、使用原始 XML 源和 DOM 创建 WS 客户端

```java
/**
使用Source和Service.Mode.PAYLOAD作为参数，在 PAYLOAD 模式中，客户端应用
程序仅处理 <soap:Body> 元素的内容(消息负载)
而在Service.Mode.MESSAGE 模式下，客户端应用程序直接处理特定于协议的消息结构。
客户端负责提供 SOAP 信封和消息负载，需要处理整个消息
**/
Dispatch<javax.xml.transform.Source> dispatch = 
	service.createDispatch(portQName, Source.class, Service.Mode.PAYLOAD);
// 该数据作为soap:body
String payload = "<i:isbn xmlns:i="http://ns.soacookbook.com/catalog'">12345</i:isbn>";
StreamSource request = new StreamSource(new StringReader(payload));
// 得到响应
Source bookResponse = dispatch.invoke(request);
DOMResult dom = new DOMResult();
Transformer trans = TransformerFactory.newInstnace().newTransformer();
trans.transform(bookResponse, dom);
//解析DOM
...
```

> [!note] 核心考点：`Service.Mode.MESSAGE` vs `Service.Mode.PAYLOAD`（必背对比）

| 模式 | 客户端职责 | 处理范围 |
|---|---|---|
| **`Service.Mode.MESSAGE`** | 客户端**负责提供 SOAP 信封和消息负载** | **直接处理特定于协议的消息结构**，要处理**整个消息** |
| **`Service.Mode.PAYLOAD`** | 客户端只提供 `<soap:Body>` 的内容 | **仅处理 `<soap:Body>` 元素的内容（消息负载）** |

> [!warning] 原文笔误（显式标注）
> `String payload = "<i:isbn xmlns:i="http://ns.soacookbook.com/catalog'">12345</i:isbn>";` —— **Java 字符串里的引号未转义**，且开头是 `"` 结尾却是 `'`。另 `TransformerFactory.newInstnace()` 拼写错误（应为 `newInstance()`）。

#### 6、SAAJ适合的场合

> [!note] 核心结论
> 当使用 SAAJ 时，需要知道 **WSDL 位置**以及**服务名称和端口**，并且需要了解 **XML 结构**。
> **一般不使用这种底层的 API 进行 WebService 开发**，**除非已经拥有了 XML 格式的数据**——此时 SAAJ 极为合适。

> [!tip] 选型判断
> 已有 XML/报文，只想直接把它发出去 → SAAJ / `Dispatch<Source>`；有 WSDL 想获得类型安全 → `wsimport` 生成 SEI。

#### 7、添加MIME头

> [!note] 核心场景
> 希望在消息的 **HTTP 传输包**上添加**友好的 MIME 头**（**不是 SOAP 头**）。

```java
MessageFactory factory  = MessageFactory.newInstance();
SOAPMessage message = factory.createMessage();
message.getMimeHeaders().addHeader("x-Powered-By", "Duff");
```

> [!warning] 易错点
> `getMimeHeaders()` 加的是 **HTTP 层的 MIME 头**；加 **SOAP 头**要用 `env.getHeader().addHeaderElement(...)`（见第 12 条）。两者层级不同，别混。

#### 8、添加命名空间声明

```java
...
SOAPEnvelope env = msg.getSOAPPart().getEnvelope();
// 向信封添加命名空间
env.addNamespaceDeclaration("e", "http://example.com/nyMs");
// 使用新的命名空间，在试图使用前必须先声明，否则报错。
SOAPBody body = msg.getSOAPPart().getEnvelope().getBody();
QName bodyName = env.createQName("Quote", "e");
SOAPBodyElement q = body.addBodyElement(bodyName);
..
```

**生成的消息**

```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV="..." xmlns:e="http://example.com/nyMs">
<SOAP-ENV:Header/>
<SOAP-ENV:Body>
<e:Quote/>
...
```

> [!warning] 硬规则
> **在试图使用前必须先声明命名空间，否则报错。**

#### 9、指定SOAPAction MIME头

> [!note] 核心考点
> ① 指定 **SOAPAction MIME 头**来调用**必须具有该头**的 Web 服务。
> ② **SOAPAction HTTP request header** 被用来**标识 SOAP HTTP 请求的目的地**，其值是个 **URI 地址**。
> ③ SOAPAction header 的内容可以被用在服务端，诸如：**防火墙适当地过滤基于 HTTP 的 SOAP 请求消息**等场景——**只需要检查 SOAPAction 就可以确定消息指定的需要访问的方法**。
> ④ **一般情况下，SOAP 消息指明了要去执行服务端的方法，此时不需要 SOAPAction。当利用底层协议如 HTTP 的 Post 发送消息时，SOAP 消息并没有显式地指定要调用的服务方法名，此时需要使用 SOAPAction。**

```java
....
dispatch.getRequestContext().put(Dispatch.SOAPACTION_USE_PROPERTY,"1");(1表示true)
dispatch.getRequestContext().put(Dispatch.SOAPACTION_URI_PROPERTY,"http://www.ss.net/GetQuote");
....
```

**上面的代码在 HTTP 请求中生成如下头：**

```text
SOAPAction: "http://www.ss.net/GetQuote"
```

> [!note] 两个常量
> - `Dispatch.SOAPACTION_USE_PROPERTY`：置为 `"1"`（**1 表示 true**）——**启用** SOAPAction；
> - `Dispatch.SOAPACTION_URI_PROPERTY`：SOAPAction 的 **URI 值**。

#### 10、向元素添加属性

```java
...
QName bodyName = new QName("http://example.com", "getQuote", "e");
SOAPBodyElement bodyEl = body.addBodyElement(bodyName);
QName name = new QName("ticker");
SOAPElement ticker = bodyEl.addChildElement(name);
ticker.addTextNode("Java");
/**
    当为属性创建QName时，不需要为其指定命名空间，因为它将从其完备的父级
    属性继承。
**/
QName attributeName = new QName("countryCode");
tricker.addAttribute(attributeName, "US")
...
```

**生成的消息**

```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV="..."
xmlns:e="http://example.com/nyMs">
<SOAP-ENV:Header/>
<SOAP-ENV:Body>
<e:getQuote xmlns:e="http//example.com">
	<ticker countryCode="US">Java</ticker>
</e:getQuote>
</SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

> [!note] 关键规则
> **当为属性创建 `QName` 时，不需要为其指定命名空间**，因为它将从其**完备的父级**属性继承。

> [!warning] 原文笔误（显式标注）
> `tricker.addAttribute(...)` 变量名拼写错误（前面是 `ticker`）；生成的 XML 里 `xmlns:e="http//example.com"` 少了冒号（应为 `http://`）；信封声明的是 `nyMs` 而元素处写的是 `example.com`，**两处命名空间不一致**。

#### 11、从SOAP消息去掉头

> [!note] 两个动机
> 1. 可以不使用信封头部分，**减轻传输的负载**；
> 2. 或者已经对 SOAP 消息进行了处理，**希望将消息转发给下一个处理程序**。

```java
SOAPHeader header = env.getHeader();
header.detachNode();
```

**获得 SOAP 信封，仅包含信封和主体**

```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV="...">
<SOAP-ENV:Body>
...
```

#### 12、向SOAP请求添加头

> [!note] 核心说明
> ① **头用于存储 SOA 中有关消息交换的所有数据样式的一种主流方法**。当需要使用某些种类的操作时，可以按照该规范定义许多 SOAP 头，包括 **`mustUnderstand`、`role` 和 `relay`**。

```java
...
SOAPEnvelope env = msg.getSOAPPart().getEnvelope();
SOAPHeader header = env.getHeader();
// 可以为头添加多个元素
QName passwordQname = new QName(NS, "passwordHeader");
SOAPHeaderElement headerElement = header.addHeaderElement(passwordQname);
headerElement.addTextNode("s3cr3t");
```

> [!tip] 与 JAX-WS 注解的对应
> SAAJ 手工加头 ↔ JAX-WS 里用 `@WebParam(header=true)` + `Holder<T>`（见 3.2 `@WebParam`）；SAAJ 的 `mustUnderstand`/`role` ↔ 14.3.2 的 Header 属性。

#### 13、访问所有SOAP头元素

> [!note] 在创建完成 `SOAPMessage` 后调用如下方法（原文原样保留）

```java
private static void showHeaders(SOAPMessage message)  {
	SOAPHeader header = message.getSOAPHeader();
	Iterator<SOAPHeaderElement> allHeaders = header.examineAllHeaderElements();
	while (allHeaders.hasNext()) {
		SOAPHeaderElement headerElement = allHeaders.next();
		QName headerName = headerElement.getElementQName();
		...
	}
}
```

#### 14、向传出的SOAP消息添加附件

> [!note] 核心考点：附件的 4 种内容类型
> ① 设置附件时，可以使用以下**四种**内容类型：**`String`、`Stream`、`javax.xml.transform.Source`、`javax.activation.DataHandler`**

**② 设置字符串形式附件时（原文原样保留）**

```java
AttachmentPart attachment = message.createAttachmentPart();
String data = "Some attachement data";
attachment.setContent(data, "text/plain");
attachment.setContentID("my-data");
message.addAttachmentPart(attachment);
```

**③ 设置二进制数据，如 PDF、XML 源等（原文原样保留）**

```java
URL url = new URL("http://java.sun.com/a.gif");
DataHandler dataHandler = new DataHandler(url);
AttachmentPart att = msg.createAttachmentPart(dataHandler);
msg.addAttachmentPart(att);
```

> [!note] `DataHandler` 的价值
> `DataHandler` 提供**一致的接口**来处理**各种格式、不同来源**的数据。它**自动检测**传递给它的 **MIME 类型对象**。当使用 URL 时，它在内部创建一个 **`URLDataSource` 对象**，该类实现 `DataSource` 接口，可以**通过输入和输出流访问数据**。

> [!warning] 原文笔误（显式标注）
> 四种类型中写作 `javax.activation.DataHnadler`（`Handler` 拼成 `Hnadler`），正确为 `javax.activation.DataHandler`。

#### 15、访问传入的附件数据

```java
Iterator<AttachmentPart> it = msg.getAttachments();
while (it.hasNext()) {
	AttachementPart attachement = it.next();
	String id = attachment.getContentId();
	if ("clientVersion".equals(id)) {
		String type = attachment.getContentType();
		if("text/plain".equals(type)) {
			Object content = attachment.getContent();
			System.out.println(content);
		}
	}
}
```

> [!tip] 访问套路
> `getAttachments()` 迭代 → 用 **`getContentId()`** 定位目标附件 → 用 **`getContentType()`** 判断类型 → 再 `getContent()` 取值。

> [!warning] 原文笔误（显式标注）
> 声明处写 `AttachementPart attachement`（拼写错误且**变量名与后面使用的 `attachment` 不一致**），正确为 `AttachmentPart attachment`。

#### 16、在没有WSDL的情况下连接到SAAJ端点

> [!note] 核心场景
> 某个服务**不具有某个定义的 WSDL**，就必须使用 **SOAP 连接**——它允许将 SOAP 消息发送给 **URL 末尾的资源**，这**适用于任何场合（包括有 WSDL 的场合）**。

```java
SOAPMessage request = MessageFactory.newInstance().createMessage();
// add data to request SOAP Mesage here

// create connection
SOAPConnectionFactory scf = SOAPConnectionFactory.newInstance();
SOAPConnection connection = scf.createConnection();
// 创建代表远程资源(Servlet)的URL对象
URL endpoint = new URL("http://localhost/SAAJProvider/SAAJProviderServlet");
SOAPMessage response = connection.call(request, endpoint);
//需要关闭连接
connction.close();
```

**② 服务端 Servlet 侧（`SAAJProviderServlet`）**
- 该 servlet 在 **`web.xml` 中注册**；
- 使用 `MessageFactory` 创建响应 SOAP 消息 `SOAPMessage` 对象：

```java
factory = MessageFactory.newInstance();
SOAPMessage r = factory.createMessage(getMimeHeaders(request), request.getInputStream());
```

- 获取 servlet 的输出流 `OutputStream os = response.getOutputStream();`，将 SOAPMessage 写入输出流：`SOAPMessage.writeTo(os);`

> [!warning] 原文笔误（显式标注）
> 关闭连接处写作 `connction.close()`（变量名 `connection` 拼成了 `connction`）。

### 14.4.4 MessageContext和传输头

> [!note] 核心考点：`MessageContext` 及其两个子类
> 1. **JWS 服务层和传输层的交互**：使用 **`MessageContext`** 类型，其中子类 **`SOAPMessageContext`** 和 **`LogicalMessageContext`** 是两个参数类型。

| 层面 | `MessageContext` 的可见性 |
|---|---|
| **带有 `@WebService` 注解的应用程序级别** | 通常将底层的 `MessageContext` 认为是**基础设施中透明部分** |
| **Handler 层面** | `MessageContext` 作为**回调参数暴露**，这样 Handler 可以访问各自 SOAP 消息和这些消息所包括的单元 |

**③ 在应用层面对传输消息的访问（服务端，原文原样保留）**

```java
@WebService
@HandlerChain(file="handler-chain.xml")
public class Echo {
	@Resource
	WebServiceContext ws_ctx;
	
	@WebMethod
	public String echo(String from_client) {
		MessageContext ctx = ws_ctx.getMessageContext();
		Map req_headers = (Map)ctx.get(MessageContext.HTTP_REQUEST_HEADERS);
		MapDump.dump_map((Map)ctx, "");
		String response = from_client;
		return response;
	}
	
	class MapDump {
		public static void dump_map(Map map, String indent) {
			Set keys = map.keySet();
			for (Object key : keys) {
				if (map.get(key) instanceof Map) 
					dump_map((Map)map.get(key), indent+=“ ”);
			}			
		}
	}
}
```

**② 客户端（原文原样保留）**

```java
class EchoClient {
	public void f() {
		EchoService service = new EchoService();
		Echo port = service.getEchoPort();
		// 将port转型为BindingProvider，这样可以通过BindingProvider得到上下文对象引用
		Map<String, Object> req_ctx = ((BindingProvider)port).getRequestContext();
		// 设置URI地址(设置WSDL特有的特性)
		req_ctx.put(BindingProvider.ENDPOINT_ADDRESS_PROPERTY, "http://localhost:9090//echo");
		// 设置SOAPACTION(设置WSDL特有的特性)
		req_ctx.put(BindingProvider.SOAPACTION_URI_PROPERTY, "echo");
		Map<String, List<String>> my_headers = new HashMap<String, List<String>>();
		my_headers.put("Accept-Encoding", Collections.singletonList("gzip"));
		my_headers.put("Greeting", Collections.singletonList("Hi"));
		// 将额外的键/值对插入HTTP请求中(设置HTTP有关的属性)
		req_ctx.put(MessageContext.HTTP_REQUEST_HEADERS, my_header);
		// 尽管echo服务只调用了一次，但是这以后每次调用产生的HTTP请求均包括上面加入的头信息
		String response = port.echo("aaa");
		// 是Response的HTTP头信息
		Map<String, Object> res_ctx = ((BindingProvider)port).getResponseContext();
		Object response_code = res_ctx.get(MessageContext.HTTP_RESPONSE_CODE);
	}
}
```

**客户端 Request/Response 上下文属性分类（必背）**

| 分类 | 属性 | 说明 |
|---|---|---|
| **WSDL 特有的特性** | `BindingProvider.ENDPOINT_ADDRESS_PROPERTY` | 设置 URI 地址 |
| **WSDL 特有的特性** | `BindingProvider.SOAPACTION_URI_PROPERTY` | 设置 SOAPAction |
| **HTTP 有关的属性** | `MessageContext.HTTP_REQUEST_HEADERS` | 将额外的键/值对**插入 HTTP 请求**；值类型是 `Map<String, List<String>>` |
| **HTTP 有关的属性** | `MessageContext.HTTP_RESPONSE_CODE` | 从 **ResponseContext** 读取 HTTP 响应码 |

> [!warning] 关键行为（易错）
> **尽管 echo 服务只调用了一次，但是这以后每次调用产生的 HTTP 请求均包括上面加入的头信息**——即 `RequestContext` 上的设置是**对整个 port 代理持久生效**的，不是一次性。

> [!warning] 原文笔误（显式标注）
> `req_ctx.put(MessageContext.HTTP_REQUEST_HEADERS, my_header);` 变量名应为 `my_headers`；`MapDump` 里用了**中文引号** `“ ”`；`"http://localhost:9090//echo"` 有**双斜杠**。

### 14.4.5 Web服务与二进制数据传输

> [!note] 核心考点：两种方式
> 1. **两种方式**，但**第一种方式引起效率问题**。

| 方式 | 做法 | 代价 / 优点 |
|---|---|---|
| ① **编码内嵌** | 二进制数据通过某种模式编码，比如使用 **Base64 编码规范**，然后作为 **SOAP 消息体中的单元**进行传送。例如：返回图片的 web 服务操作可以简单返回一个 `Image` 对象，后台进行 **Base64 编码**对 `Image` 对象包装的 **byte 格式数据进行包装**，作为 SOAP 消息体传输 | **Base64 编码或类似编码格式会导致发送单元相比编码前的二进制数据，在内容上多了三分之一** |
| ② **附件外挂** | 二进制数据可以作为 SOAP 消息的**一个或多个附件**的方式发送。SOAP 消息可以拥有附件，附件的数据内容可以是**任何定义的 MIME 类型**，包括 `audio/x-wav`、`video/mpeg` 等 | **通常采用第二种方式，减少数据量膨胀** |

> [!note] **JAXB** 的 MIME ↔ Java 映射（必背）
> **JAXB 提供了 MIME 类型和 Java 类型之间必须的映射**：
> - MIME 类型 **`image/*`** 对应 Java **`Image`** 类型；
> - **剩下其他多媒体类型**对应 **`DataHandler`**。

> [!warning] 易错点：② 的不利方面
> 方式 ② 的不利方面是**接收者必须处理未经过处理的 byte 数据**，比如将这些 byte 数据**再转换为图像或声音类型**。

---

## 六、二进制数据传输实战（14.4.5.1 / 3.4.3）

> [!abstract] 本篇主线
> 同一个 `SkiImageService`（滑雪图片服务）用**三种编码方案**演进一遍：
> `byte[]`（Base64 裸传）→ `Image`（靠 `xmime:expectedContentTypes` 提示 **JAXB**）→ `DataHandler`（**MTOM** 优化）。
> 核心结论：**MTOM 把二进制从 SOAP Body 里「搬」到 MIME 附件，避免 Base64 的 33% 膨胀**。

### 14.4.5.1 对二进制数据进行Base64编码

**服务端实现（原文原样保留）**

```java
@WebService(serviceName="SkiImageService")
@HandlerChain(file="handler-chain.xml")
public class SkiImageService {
	private static final String[] names= {"nordic.jpg", "tele.jpg", 	"alpine.jpg"}
	private Map<String, String> photos;
	private String default_key;
	
	@WebMethond
	public Image getImage(String name) {
		return createImage(name);
	}
	
	@WebMethond
	public List<Image> getImage() {
		return createImageList();
	}	
	
	public SkiImageService() {
		photos = new HashMap<String, String>();
		photos.put("nordic", "nordic.jpg");
		photos.put("tele", "tele.jpg");
		photos.put("alpine", "alpine.jpg");
		default_key= "nordic";
	}
	
	private Image createImage(String name) {
		// 根据名称读取image文件，返回读取的字节数组
		byte[] bytes = getRawBytes(name);
		ByteArrayInputStream in = new ByteArrayInputStream(bytes);
		Iterator iterators = ImageIO.getImageReadersByFormatName("jpeg");
		ImageReader iterator = (ImageReader)iterators.next();
		try {
			ImageInputStream iis = ImageIO.createImageInputStream(in);
			iterator.setInput(iis, true);
			return iterator.read(0);
		} catch(IOException e) {
			return null;
		}
	}
	
	private List<Image> createImageList() {
		List<Image> list = new ArrayList<Image>();
		Set<String> key_set = photos.keySet();
		for (String key: key_set) {
			Image image = createImage(key);
			if (image != null)
				list.add(image);
		}
		return list;
	}
}
```

> [!note] 服务绑定样式
> 服务**绑定样式为 `document`，编码格式为 `literal`**（即 document/literal）。

**② WSDL 中 XSD 的两个片段（原文原样保留）**

```xml
<xs:complexType name="getImagesResponse">
	<xs:sequence>
		<xs:element name="return" type="xs:base64Binary" minOccurs="0" maxOccurs="unbounded">
		</xs:element>		
	</xs:sequence>
</xs:complexType>
```

> [!warning] 原文笔误（显式标注，多处）
> ① `@WebMethond` 应为 **`@WebMethod`**；② `private static final String[] names= {...}` **缺少分号**；③ 两个方法都叫 `getImage`（后者应为 `getImages`，因为客户端调用的是 `port.getImages()`）；④ `getRawBytes(name)` 方法**在类中未定义**（原文缺失）；⑤ `createImage(key)` 传的是 map 的 key（`nordic`），而 `getRawBytes` 期望的是文件名（`nordic.jpg`）——**原文逻辑不自洽，如实标注**。

**3、客户端代码（原文原样保留）**

```java
SkiImageService_Service service = new SkiImageService_Service();
SkiImageService port = service.getSkiImageServicePort();
byte[] image = port.getImage("nordic");
List<byte[]> images = port.getImages();
```

> [!note] 关键结论
> **字节数组是经过 `base64Binary` 类型编码的**——即客户端拿到的 `byte[]` 是解码后的原始字节。

**修改 WSDL 和对应的 XSD（原文原样保留）**

```xml
<xs:complexType name="getImagesResponse">
	<xs:sequence>
		<xs:element name="return" type="xs:base64Binary" minOccurs="0" maxOccurs="unbounded"
		xmime:expectedContentTypes="image/jpeg"
		xmlns:xmime="http://..">
		</xs:element>		
	</xs:sequence>
</xs:complexType>
```

> [!note] 核心机制（必背）
> 属性 **`expectedContentTypes` 设置为 `image/jpeg`**，那么 **`wsimport` 生成的代理端服务操作 `getImage` 和 `getImages` 会返回 Java 类型的 `Image` 和 `List<Image>`**；**否则**（如上面的客户端代码）**返回 `byte[]`**。

> [!tip] 记忆
> `xmime:expectedContentTypes` 是给 **JAXB** 的**类型提示**：告诉它「这段 base64Binary 实际是 JPEG」，从而映射到 `java.awt.Image` 而不是 `byte[]`。这正是 14.4.5 里「MIME 类型 `image/*` 对应 Java `Image` 类型」这条映射规则的落地点。

> [!warning] 原文缺失
> `xmlns:xmime="http://.."` 命名空间 URI **原文写成省略形式 `http://..`**，实际应为 `http://www.w3.org/2005/05/xmlmime`。

**4、对上面的 `SkiImageService` 的 `@WebService` 修改为（原文原样保留）**

```java
@WebService(serviceName="SkiImageService" wsdlLocation="ch03/image/ski.wsdl")
```

> [!warning] 原文笔误（显式标注）
> 两个属性之间**缺少逗号**，正确为 `@WebService(serviceName="SkiImageService", wsdlLocation="ch03/image/ski.wsdl")`。

**然后修改为 WSDL，更新 XSD（原文原样保留）**

```xml
<types>
	<xsd:schema>
		<xsd:import namespace="http://image.ch03" schemaLocation="ski.xsd"/>
	</xsd:schema>
</types>
```

> [!tip] 这一步的意义
> 这正是 **Start from Java and WSDL** 方式（见 3.0）：用 `wsdlLocation` 把实现指向**手工维护的 WSDL**，从而可以自己加 `xmime:expectedContentTypes` 这类 `wsgen` 不会自动生成的定制。代价是**必须手工保持类与 WSDL 同步**。

**5、执行 wsimport 命令（原文原样保留）**

```bash
wsimport -keep -p skiC2 ch03/image/ski.wsdl
```

**6、客户端重新修改为（原文原样保留）**

```java
SkiImageService_Service service = new SkiImageService_Service();
SkiImageService port = service.getSkiImageServicePort();
Image inmage = port.getImage("telemk");
```

> [!warning] 原文笔误（显式标注）
> 变量名 `inmage` 拼写错误（应为 `image`）；参数 `"telemk"` 与服务端 `photos` 里的 key（`nordic`/`tele`/`alpine`）**对不上**，且末尾多了 `mk`。

### 3.4.3 采用MTOM方式传输二进制数据

> [!note] 核心定义
> **0、**MTOM** 代表 Message Transmission Optimization Mechanism（消息传输优化机制）。**

> [!warning] 原文编号异常
> 本节编号为 `3.4.3`，与全文 `14.x` / `17.x` 体系**完全不同源**（应为另一份讲义），笔记保留原号。

#### 1、切换 MIME 类型

> [!note] 核心改动
> 将上面的属性 **`expectedContentTypes` 修改为：`application/octet-stream`**——**MIME 子类型 `application/octet-stream` 获得最佳性能**。

#### 2、在 SkiImageService 中启用 MTOM（注解方式）

```java
@WebService(serviceName="SkiImageService")
@BindingType(value=SOAPBinding.SOAP11HTTP_MTOM_BINDING)
@HandlerChain(file="handler-chain.xml")
public class SkiImageService {
    @WebMethod
    public DataHandler getImage(
        @WebParam(name = "arg0", targetNamespace = "")
        String arg0);
    
    @WebMethod
    public Image getImage1(
        @WebParam(name = "arg0", targetNamespace = "")
        String arg0);
        
    @WebMethod
    public byte[] getImage2(
        @WebParam(name = "arg0", targetNamespace = "")
        String arg0);
        
}
```

> [!note] 三种返回值都可以 MTOM 传输
> ① **`@BindingType` 是默认属性，加入只是为了强调。**

```java
 // for SOAP version 1.1
 @BindingType(value = SOAPBinding.SOAP11HTTP_MTOM_BINDING)
 // for SOAP version 1.2
 @BindingType(value = SOAPBinding.SOAP12HTTP_MTOM_BINDING)
```

| 注解 | 用途 |
|---|---|
| `@BindingType(value = SOAPBinding.SOAP11HTTP_MTOM_BINDING)` | SOAP 1.1 + MTOM |
| `@BindingType(value = SOAPBinding.SOAP12HTTP_MTOM_BINDING)` | SOAP 1.2 + MTOM |
| `@MTOM` | **也可以使用 `@MTOM` 表示启用 MTOM 传输方式** |

> [!note] ② 关键结论
> **三种方法（它们的返回值不同：`DataHandler` / `Image` / `byte[]`）都可以进行 MTOM 传输**，**只要启用了** MTOM。

**③ 返回值是 `DataHandler` 类型在 `wsimport` 生成的 `GetImagerResponse` 中得到体现（原文原样保留）：**

```java
@XmlElement(name="return")
@XmlMimeType("application/octet-stream")
protected DataHandler _return;
```

> [!note] **JAXB** 注解对（必背）
> - **`@XmlElement(name="return")`**：控制生成的 XML 元素名；
> - **`@XmlMimeType("application/octet-stream")`**：声明该字段的 **MIME 类型**，是 MTOM 优化的依据；
> - 字段类型 **`DataHandler`**：非 `image/*` 的多媒体类型一律映射到 `DataHandler`（呼应 14.4.5）。

> [!info] 补充（原文未展开，如实标注）
> 原文只出现 `@XmlElement` / `@XmlMimeType` 两个 **JAXB** 注解，**未涉及 `@XmlType`、`@XmlRootElement`、`@XmlAccessorType` 等**，笔记不代为补充。

#### 3、创建 EndPoint（编程方式启用 MTOM）

```java
Endpoint endpoint = Endpoint.create(new SkiImageService());
SOAPBinding binding = (SOAPBinding)endpoint.getBinding();
binding.setMTOMEnabled(true);
endpoint.publish("..");
```

> [!warning] 关键顺序（易错）
> **MTOM 针对二进制数据传输的优化在 Handler 之后执行**——即 Handler 看到的**仍是未优化的原始消息**，优化发生在链尾、真正写出之前。

#### 4、修改客户端

```java
...main(String[] args) {
	SkiImageService_Service service = new SkiImageService_Service();
	SkiImageService port = service.getSkiImageServicePort();	
	
	DataHandler image = port.getImage("nordic");
	List<DataHandler> images = port.getImages();
	dump(image);
	for (DataHandler hd: images)
		dump(hd);
}
private static void dump(DataHandler dh) {
	dh.getContentType();
	dh.getContent();
}
```

> [!note] 取值方式
> 使用 **`dh.getContent()`** 得到 web 服务发送的**经过优化的 byte 数据流构建对象类型**，再使用**服务提供的 `createImage` 方法**构建 `Image` 对象。

#### 5、客户端也要发送大量二进制数据时启用 MTOM

```java
SkiImageService port = service.getSkiImageServicePort();	
BindingProvider bp = (BindingProvider)port;
SOAPBinding binding = (SOAPBinding)bp.getBinding();
binding.setMTOMEnable(true);
```

> [!warning] 原文笔误（显式标注）
> 此处方法名写作 **`setMTOMEnable`**（无 `d`），而服务端 3、中写作 **`setMTOMEnabled`**（有 `d`）。**标准 API 为 `setMTOMEnabled(boolean)`**，笔记保留原文两处不一致的写法。

#### 6、启用客户端 MTOM 的另一种方式：`MTOMFeature`

```java
①SkiImageService port = service.getSkiImageServicePort(new MTOMFeature());	
```

> [!note] 核心机制（必背）
> - **因为服务类在生成 `getXxxPort()` 时一定也会同时生成一个 `getXxxPort(WebServiceFeature... features)` 方法**，该方法是**参数不同，但返回值一样**，都是**服务存根对象**。
> - **② 其中参数 `WebServiceFeature` 是在运行时启用和禁用各种有用机制的一种标准方式，而 `MTOMFeature` 扩展了 `WebServiceFeature`。**
> - **③ `MTOMFeature` 也可以接受一个可选的整数参数**，表示**附件发送之前二进制数据的阈值或字节数**。**默认阈值是 0。**

| 启用方式 | 代码 | 特点 |
|---|---|---|
| 编程方式 | `((SOAPBinding)bp.getBinding()).setMTOMEnabled(true)` | 需要把 port 转成 `BindingProvider` |
| Feature 方式 | `service.getSkiImageServicePort(new MTOMFeature())` | 一行搞定；可带**阈值**参数（默认 0，即**所有**二进制都走附件） |

> [!question] 自测
> `MTOMFeature` 的阈值参数含义是什么，默认值是多少？
> ——**附件发送之前二进制数据的阈值（字节数）**；**默认 0**，即小于该阈值的才内联、大于的走附件；为 0 表示**全部走附件**。

> [!info] 建议复习原书图表：Base64 内嵌 vs MTOM 附件传输对比
> 核心结论：**Base64 会让报文体积膨胀约 1/3，MTOM 用 XOP（`xop:Include`）把二进制引用到独立 MIME part，Body 里只留一个引用**——代价是接收方拿到的是 `DataHandler`/原始字节，需要自行还原成 `Image`。

---

## 七、Spring-WS 与契约优先（17.2 / 17.3）

> [!abstract] 本篇主线
> **Spring-WS** 是 **契约优先** 的代表实现：**先写 XSD 数据契约 → 自动生成 WSDL → 再写 `@Endpoint` POJO 处理 SOAP 消息**。本篇先讲它是什么、与代码优先的对比、核心 API 体系，再走一遍完整开发流程（定义契约 → 配置端点 → 发布 WSDL → 部署 → 多版本演进）。

> [!tip] 定位
> 前六篇是 [[JAX-WS]]（标准 API、注解驱动、代码与契约可双向生成）；本篇是 **Spring 生态的替代方案**，强调「契约与实现松耦合」——正好可以对照复习。

### 17.2 Spring-WS

> [!note] 核心定义
> **Spring Web Service 是"专注于基于文档驱动（document-driven）"的 Web Service**，并帮助推动**契约优先（contract-first）的 SOAP 服务开发**，允许利用**操作 XML Payloads 的多种方法之一**来创建灵活的 Web Service。

> [!warning] 原文笔误（显式标注）
> 原文写作 **`document-writen`**，按上下文应为 **document-driven（文档驱动）**。笔记保留原文写法。

### 17.2.1 Spring-WS特性

> [!note] 核心考点：契约与实现的松耦合
> **没有强制将服务契约直接连接到一个业务类**，提供**契约和实现之间的松耦合**。

| 特性 | 说明 |
|---|---|
| 报文处理方式自由 | 可以使用**任何方式**（**DOM、SAX**，甚至 XML 映射组件 **XMLBeans、JAXB**）来处理 Web 服务报文请求，并通过**服务端点**调用服务业务逻辑 |
| 默认映射策略 | **默认情况下，Spring 提供基于消息内容的映射** |

> [!tip] 对比记忆
> [[JAX-WS]] 是「**方法**映射」（SOAP 操作 → Java 方法，靠 `@PayloadRoot` 之外的 `portType`）；Spring-WS 默认「**消息内容**映射」（payload 根元素的 `{namespace}localPart` → 方法）。

### 17.2.2 Web Service开发模式

> [!note] 核心考点：两种模式
> **代码优先（Contract Last）**、**契约优先（Contract First）** 两种模式。

#### 代码优先的开发模式

> [!note] 定义与做法
> 1. **代码驱动** Web 服务构建，是通过**相关工具类库（CFX）等直接导出服务类的 Web Service 调用接口**，**绕过编写数据契约（xsd）以及 SOAP 的过程**。
> 2. Spring 通过使用**第三方 SOAP 开源框架（CFX）**，可以将 **Bean 导出为相应的 Web 服务**。

> [!warning] 原文笔误（显式标注）
> 原文两处写作 **CFX**，实指 **Apache CXF**（其名称由 XFire + Celtix 合并而来）。笔记保留原文。

#### 契约优先的开发模式

> [!note] 定义
> 1. **是最佳实践**。**先定义 Web 服务的数据契约**（即服务交互过程中的**数据类型**以及**请求响应消息的数据契约**），**然后**编写相应服务端点的**业务逻辑**。

**2、契约优先的 6 条优点（必背）**

| 编号 | 优点 |
|---|---|
| ① | 能够**提供服务契约多版本** |
| ② | **真正做到跨语言、跨平台** |
| ③ | **提高解析 WSDL 性能** |
| ④ | **解决对象与 XML 映射阻抗问题** |
| ⑤ | **服务契约不受实现接口影响**，实现了服务契约与实现接口的**松耦合** |
| ⑥ | 能够**快速响应业务多变化引发服务契约的变化** |

> [!warning] 原文笔误（显式标注）
> ③ 原文写作「提供解析 WSDL 性能」，按语义应为「**提高**解析 WSDL 性能」。

**两种模式对比（据原文要点整理）**

| 维度 | 代码优先（Contract Last） | 契约优先（Contract First） |
|---|---|---|
| 起点 | 现有业务类 / Bean | XSD 数据契约 |
| 是否写 XSD | **绕过** | **必须** |
| 工具 | CXF 等直接导出 | 由 XSD 自动生成 WSDL（如 `DefaultWsdl11Definition`） |
| 契约与实现耦合 | **紧耦合**（契约由内部接口导出） | **松耦合** |
| 多版本 | 难（改接口会波及所有客户端） | **易**（发布新版本数据契约即可） |
| 评价 | — | **最佳实践** |

### 17.2.3 Spring-WS体系及API

#### 1、`WebServiceMessage`

> [!note] 核心接口
> ① `WebServiceMessage` 是 Spring-WS 中的**核心接口**，代表一个**与具体传输协议无关的 XML 消息**。该接口提供了访问**有效负载（Payload）**消息的方法。

| 方法 | 返回 | 说明 |
|---|---|---|
| `getPayloadSource()` | `javax.xml.transform.Source` | 获取消息中的 **Source** 内容 |
| `getPayloadResult()` | `javax.xml.transform.Result` | 获取消息中的 **Result** 内容 |

> [!note] `Source` / `Result` 与 XML 解析模型的对应（必背表）
> `javax.xml.transform.Source` 及 `javax.xml.transform.Result` 表示 XML 的一组**输入输出接口**，对于不同的 XML 解析模型，都有其相应的实现类：

| Source / Result | 实现类（XML 的输入输出） |
|---|---|
| `javax.xml.transform.dom.DOMSource` | `org.w3c.dom.Node` |
| `javax.xml.transform.dom.DOMResult` | `org.w3c.dom.Node` |
| `javax.xml.transform.sax.SAXSource` | `org.xml.sax.InputSource` 和 `org.xml.sax.XMLReader` |
| `javax.xml.transform.sax.SAXResult` | `org.xml.sax.ContentHandler` |
| `javax.xml.transform.stream.StreamSource` | `java.io.File`、`java.io.InputStream` 或 `java.io.Reader` |
| `javax.xml.transform.stream.StreamResult` | `java.io.File`、`java.io.OutputStream` 或 `java.io.Writer` |

#### 2、`SoapMessage`

> [!note] 核心接口与继承链
> ① `SoapMessage` 也是 Spring-WS 中的另一个核心接口，代表一个**基于 SOAP 协议 XML 的消息**。

```text
WebServiceMessage
    └── MimeMessage          （提供 MIME 操作接口：addAttachment() / getAttachment()）
            └── SoapMessage  （提供 SOAP 操作接口）
```

| 接口 | 提供的方法 |
|---|---|
| `MimeMessage` | 多用途网际邮件扩充协议（**MIME**）操作接口方法，如添加消息附件 `MimeMessage.addAttachment()` 及访问消息附件 `MimeMessage.getAttachment()` |
| `SoapMessage` | SOAP 操作接口方法，如获取 SOAP 头信息 **`SoapMessage.getSoapHeader()`**、获取 SOAP 消息体信息 **`SoapMessage.getSoapBody()`** 及设置消息动作 **`SoapMessage.setSoapAction(String soapAction)`** 等 |

> [!warning] 编程建议（原文明确）
> **如果只是想获取消息中的 `Source`/`Result`，在代码中尽量使用 `WebServiceMessage` 接口，避免与具体的协议（MIME、SOAP）产生依赖。**

> [!tip] 复习要点
> 这条建议与 [[JAX-WS]] 的 `Service.Mode.PAYLOAD` vs `MESSAGE` 是同一个道理：**面向抽象（Payload）编程，减少对协议细节（SOAP/MIME）的耦合**。

#### 3、`SaajSoapMessageFactory`

> [!note] 核心考点
> ① `SaajSoapMessageFactory` 是 Spring-WS 提供的一个**基于 **SAAJ** 的消息工厂类**，它实现自 `WebServiceMessageFactory` 消息工厂接口，**使用带附件的 SOAP API（SAAJ）来创建 `SoapMessage`**。
> - **SAAJ 是在松散耦合软件系统中利用 SOAP 协议实现的基于 XML 消息传递的 API 规范**；
> - **是 Java EE 1.4 规范的一部分**，所以它需要在一些**高级的应用服务器**下才能运行，如 **WebLogic** 等。

**② 实例化（配置一个 Bean 即可，原文原样保留）**

```xml
<bean id="messageFactory" class="org.springframework.ws.soap.saaj.SaajSoapMessageFactory" />
```

> [!warning] 性能缺点（易错）
> ③ **SAAJ 基于文档对象模型（DOM），所以它会把整个 SOAP 消息全部读入到内存中**，对于一些比较大的 SOAP 消息，**会对性能产生一定的负面影响**。
> **如果在对性能要求比较高的场合，推荐使用 `AxiomSoapMessageFactory`。**

#### 4、`AxiomSoapMessageFactory`

> [!note] 核心考点
> ① `AxiomSoapMessageFactory` 是 Spring-WS 提供的另一个**基于 AXIs 的消息工厂类**，它也实现自 `WebServiceMessageFactory`，使用**新一代的 SOAP 引擎（Axis 2）**来创建 `SoapMessage`。

| 概念 | 说明 |
|---|---|
| **AXIOM（AXIs 对象模型）** | 一个 XML 对象模型，设计用于**提高 XML 处理期间的内存使用率和性能**，**基于 Pull 解析** |
| **StAX** | AXIOM 通过 **Streaming API for XML (StAX) Pull 解析器**来控制解析过程，以提供**延迟构建（lazy building）支持** |
| **OM** | AXIOM 也称为 **OM** |

**② 性能调优：`payloadCaching`（必背）**

> [!note] 为了提高 `AxiomSoapMessageFactory` 读取 SOAP 消息的性能，可以把 **`payloadCaching` 属性值设置为 `false`（默认为 `true`）**，让其**直接从 Socket 中读取 SOAP 消息**。

> [!warning] 设置 `payloadCaching=false` 的代价（易错）
> **只能向前读取 SOAP 消息内容，读取过的信息内容无法再次读取**。因此在读取 SOAP 消息内容的过程中，**要防止其他程序去读取 SOAP 消息，如日志记录等**。

**③ 使用 `AxiomSoapMessageFactory`（原文原样保留）**

```xml
<bean id="messageFactory" class="org.springframework.ws.soap.axiom.AxiomSoapMessageFactory">
	<protperty name="payloadCaching" value="false"/>
</ bean >
```

**④ AXIOM 可以通过 `StreamingWebServiceMessage` 读取完整的流消息**，可**直接把消息流设置在响应消息中**，而**不需要写入到一个文档对象模型树或缓冲区**。

> [!warning] 原文笔误（显式标注）
> `<protperty ...>` 应为 **`<property ...>`**；`</ bean >` 应为 **`</bean>`**（含多余空格）。

**两种 MessageFactory 对比**

| 维度 | `SaajSoapMessageFactory` | `AxiomSoapMessageFactory` |
|---|---|---|
| 底层 | **SAAJ**（Java EE 1.4 规范） | **Axis 2 / AXIOM** |
| 解析模型 | **DOM**（整条消息进内存） | **StAX Pull + 延迟构建** |
| 内存/性能 | 大消息有负面影响 | 更优；`payloadCaching=false` 时直接读 Socket |
| 读取限制 | 可反复读取 | `payloadCaching=false` 时**只能向前读，不能重复读** |
| 环境要求 | 需高级应用服务器（如 WebLogic） | — |

#### 5、`MessageContext`

> [!note] 核心定义
> `MessageContext` 由**两个部分组成：请求和响应（request 和 response）**，它代表 **C/S 的一组 Q&A**。也就是说，**每一次请求都会新建这样一个对象来持有当前会话中的一组 Q&A**。

> [!note] 生命周期
> 实际上，在**客户端向服务端发送 SOAP 消息请求时**，所传递的对象（request）**就是一个 `MessageContext` 对象**；**直到服务端点处理这个对象，才会将 response 注入到 `MessageContext` 中**。

> [!warning] 原文笔误（显式标注）
> 原文写作 `requeset`（应为 `request`）、`客户瑞`（应为 `客户端`）。

#### 6、`WebServiceConnection`

> [!note] 核心定义
> `WebServiceConnection` 是 Spring-WS 提供的一个 **Web 服务连接口**，**对不同的传输协议都有相应的实现类**。它表示**客户端向服务端发送一个 Web 服务消息的点到点的连接**，包括**两个动作**：
> 1. **接收**从客户端发来的消息；
> 2. **发送**给客户端响应消息。

> [!note] 各传输协议的实现类（必背表）
> HTTP、**JMS**、**MAIL** 等传输协议对应的实现类：**`HttpUrlConnection`、`HttpServletConnection`、`MailSenderConnection`、`MailReceiverConnection`、`JmsSenderConnection`、`JmsReceiverConnection`**。

| 实现类 | 功能 |
|---|---|
| `HttpUrlConnection` | 用于创建**发送请求**的 Web 服务连接（**客户端**） |
| `HttpServletConnection` | 用于创建**接收请求**的 Web 服务连接（**服务端**） |
| `MailSenderConnection` / `MailReceiverConnection` | MAIL 传输的发送 / 接收 |
| `JmsSenderConnection` / `JmsReceiverConnection` | JMS 传输的发送 / 接收 |

> [!tip] 记忆法
> **每种传输协议都对应一个发送与接收的实现类**；除基于 HTTP 的两个外，**通过名称就能很容易地区分它们的功能**（`Sender` = 发，`Receiver` = 收）。

> [!warning] 原文笔误（显式标注）
> 原文在列举时把 `JmsSenderConnection` 断成了 `JmsSender 、` + `Connection、`（换行截断），笔记按语义合并为 `JmsSenderConnection`。

#### 7、`TransportContext`

> [!note] 核心定义
> **传输协议上下文**，它关联一个 Web 服务连接口 `WebServiceConnection`。可以通过 **`TransportContextHolder`** 拿到**本地线程（ThreadLocal）**的传输协议上下文，从而获得 `WebServiceConnection` 中的一些信息。

**示例：基于 HTTP 传输协议获取 `HttpServletRequest`（原文原样保留）**

```java
…
TransportContext context= TransportContextHolder.getTransportContext();
HttpServletConnection connection = (HttpServletConnection)context.getConnection();
HttpServletRequest request= connection.getHttpServletRequest();
String IPAddress = request.getRemoteAddr();
…
```

> [!tip] 与 JAX-WS 的对照
> Spring-WS 的 `TransportContextHolder.getTransportContext()` ↔ [[JAX-WS]] 的 `@Resource WebServiceContext` + `mc.get(MessageContext.SERVLET_REQUEST)`（见 3.2 有状态服务）。**两者都是「从运行时上下文里掏出 HTTP 层对象」的套路**，且都**只适用于 HTTP 传输**。

---

### 17.3 应用Spring-WS实现Web服务

> [!note] 核心流程（总览）
> 1. 应用 Spring-WS 开发 Web 服务**首先需要编写相应的契约**；
> 2. 与 **Spring MVC 类似**，需要在 **`web.xml` 文件中配置 SOAP 请求信息转发器 `MessageDispatcherServlet`**——它**继承于 `DispatcherServlet`**，主要负责**将 SOAP 请求转发到相应端点进行处理**；
> 3. 接下来编写相应的**服务端点（endpoint）**，处理输入的 SOAP 请求消息——**所谓的端点就是一个使用了 `@Endpoint` 注解的 POJO**。

> [!info] 建议复习原书图表：Spring-WS 请求处理流程（`MessageDispatcherServlet` → Endpoint）
> 核心结论：**Spring-WS 复用了 Spring MVC 的 `DispatcherServlet` 前端控制器模式**，只是把「URL 映射」换成了「SOAP payload 根元素的 `{namespace}localPart` 映射」，因此同一个端点类里可以按 namespace 共存多个版本的方法。

### 17.3.1 定义Web服务契约

> [!note] 核心考点：契约的两层
> 1. **Web 服务契约包括数据契约和服务契约**。契约以**一种独立于具体语言和平台的方式存在**，**采用 XML 进行描述定义**。Spring-WS 通过我们定义的**数据契约**可以**自动生成相应的服务契约（WSDL）**——为此**我们关注的核心是怎样来定义数据契约**。
> 2. **所谓的数据契约，就是用来描述服务交互过程中的数据类型和请求响应消息数据类型结构，采用标准 XSD 进行定义**。

#### 2、由样本 XML 生成 XSD

**样本 XML：查询在一段时间内的精华帖子数（原文原样保留）**

```xml
<getRefinedTopicCountRequest xmlns="http://www.baobaotao.com/ws/server/springws/schema/messages/v1">
	<startDate>2011-02-01</startDate>
	<endDate>2011-02-28</endDate>
</getRefinedTopicCountRequest>
```

**由工具生成的数据契约 XSD（原文原样保留）**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
	targetNamespace="http://www.baobaotao.com/ws/server/springws/schema/messages/v1"
	elementFormDefault="qualified" … >
	<xs:element name="getRefinedTopicCountRequest">
		<xs:complexType>
			<xs:sequence>
				<xs:element ref="v1:startDate"/> ① // 引用定义时间数据类型
				<xs:element ref="v1:endDate"/>
			</xs:sequence>
		</xs:complexType>
	</xs:element>
	<xs:element name="startDate" type="xs:NMTOKEN"/> ②
	<xs:element name="endDate" type="xs:NMTOKEN"/>
	< xs:element name="getRefinedTopicCountResponse" type="int"/> ③
</xs:schema>
```

> [!warning] 自动生成的 XSD 有两个不完美之处（必背）
> 1. **② 处描述的时间数据类型明显不是我们想要的**，需要**手工调整**为目标数据类型：**把 `xs:NMTOKEN` 更改为时间数据类型 `xs:date`**；
> 2. **只为我们生成请求契约定义，没有响应的契约定义**——所以 **③ 处添加一个服务响应的契约定义**。

> [!warning] 原文笔误（显式标注）
> `< xs:element name="getRefinedTopicCountResponse" type="int"/>` ① **标签名 `<` 后有多余空格**；② `type="int"` **缺少 `xs:` 前缀**（应为 `xs:int`）。

#### 3、业务变化 → 发布 V2 数据契约

> [!note] 场景与代码优先的困境
> 模拟业务需求发生变化：现在需要向外提供一个**查询在一段时间内某种类型的论坛帖子数**，这就要求在原有服务契约中**添加一个帖子类型**。

**如果采用传统代码优先模式，通常有两种办法（都不好）：**

| 办法 | 问题 |
|---|---|
| 一、直接更改代码服务接口 | **会导致所有客户端也要随之更改** |
| 二、添加一个服务接口及实现方法 | 这就要求**更改服务接口的方法签名**，因为**同一份服务契约中的操作签名不能相同** |

> [!note] 契约优先的解法
> **基于 Spring-WS 我们不需要为上述问题感到头痛，只需发布一个新版本的数据契约就可以了。**

**V2 数据契约（原文原样保留）**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<schema xmlns="http://www.w3.org/2001/XMLSchema"
targetNamespace="http://www.baobaotao.com/ws/server/springws/schema/messages/v2" ① // 更改命名空间
elementFormDefault="qualified" … >
<element name="getRefinedTopicCountRequest">
	<complexType>
		<sequence>
			<element ref="v1:topicType"/> ② // 添加一个帖子类型
			<element ref="v1:startDate"/>
			<element ref="v1:endDate"/>
		</sequence>
	</complexType>
</element>
<element name="startDate" type="date"/>
<element name="endDate" type="date "/>
<element name=" topicType " type="topicDataType " />
<simpleType name=" topicDataType ">
	<restriction base="string">
		<pattern value="[A-Z] [0-9][0-9][0-9]"/> ③ // 帖子类型的数据类型及编码规则，当前规则表示只能以大写字
																		   // 母开头，后三位是数据，且长度只能为4 位，如"A001"
	</restriction>
</simpleType>
<element name="getRefinedTopicCountResponse" type="int"/>
</schema>
```

| 标记 | 要点 |
|---|---|
| ① | **更改命名空间**为 `.../messages/v2`——这是版本隔离的关键 |
| ② | **添加一个帖子类型** `topicType` |
| ③ | 帖子类型的**数据类型及编码规则**：`pattern value="[A-Z] [0-9][0-9][0-9]"`，表示**只能以大写字母开头，后三位是数字，且长度只能为 4 位**，如 **`A001`** |

> [!note] 操作步骤
> **从原来数据契约版本 V1 复制一份数据契约，重命名为 `BbtForumServiceV2.xsd`。**

> [!warning] 原文笔误 / 矛盾（显式标注）
> ① V2 里 `<element ref="v1:topicType"/>` 用的是 **`v1:` 前缀**，但 targetNamespace 已改为 **v2**（应为 `v2:`）；同理 `startDate`/`endDate` 的 ref 也写 `v1:`。**原文自相矛盾**。
> ② `type="date "` 与 `name=" topicType "` / `type="topicDataType "` / `name=" topicDataType "` **含多余空格**（XML 属性值里的空格是有意义的，会导致引用不上）。
> ③ 正则 `[A-Z] [0-9][0-9][0-9]` **中间有空格**，实际应为 `[A-Z][0-9][0-9][0-9]` 才能匹配 `A001`。
> ④ V1 用 `xs:` 前缀且 `elementFormDefault="qualified"`，V2 改用无前缀默认命名空间——**前后风格不一致**。

### 17.3.2 创建并配置服务端点

> [!note] 核心优势（①）
> Spring-WS 的服务端点**秉承了 Spring MVC 中基于注解控制器的简洁、灵活的风格**，可以**在一个端点中编写多个处理 SOAP 消息请求方法**，为**一个端点处理多版本的数据契约**创造了条件；而且通过这个服务端点还可以做到**服务契约与内部服务接口之间的一种松耦合关系**。

#### 2、在 `web.xml` 中配置 `MessageDispatcherServlet`

**配置片段（原文原样保留）**

```xml
<servlet>
…
<servlet-name>spring-ws</servlet-name>
	<servlet-class>
		org.springframework.ws.transport.http.MessageDispatcherServlet ① //负责SOAP请求信息的颁发处理Servlet
	</servlet-class>
<servlet-mapping>
	<servlet-name>spring-ws</servlet-name> ② //在这个URI下开放Web Service 服务
	<url-pattern>/service/* </url-pattern>
</servlet-mapping>
<servlet-mapping>
	<servlet-name>spring-ws</servlet-name> ③ //配置获取相应的服务契约请求映射
	<url-pattern>*.wsdl</url-pattern>
</servlet-mapping>
…
<servlet>
```

| 标记 | 说明 |
|---|---|
| ① | `MessageDispatcherServlet`：**负责 SOAP 请求信息的转发处理 Servlet**，继承于 `DispatcherServlet` |
| ② | 在 **`/service/*`** 这个 URI 下**开放 Web Service 服务** |
| ③ | 配置**获取相应的服务契约请求映射**：`*.wsdl` |

> [!warning] 原文笔误（显式标注）
> 片段结尾 `…<servlet>` 应为 **`</servlet>`**（缺少闭合斜杠）。

#### 3、编写端点与处理方法

> [!note] 核心定义
> 在 Spring-WS 中，要编写相应的端点来处理输入的 SOAP 消息。**一个端点就是一个使用了 `@Endpoint` 注解的 POJO。**
> 本例中编写了 **`BbtForumEndpoint.java`** 端点类，负责接收处理相应的服务请求，并在该端点类里编写一个 **`getRefinedTopicCount`** 方法来处理查询在指定时间段内的精华帖子数。

> [!note] 注解模型
> **在 Spring-WS 2.0 之后，Spring-WS 为我们提供一个非常灵活处理映射请求的注解模型**，只要**打上几个简单的注解**，就能把一个普通的方法赋予处理 SOAP 消息请求响应的能力。

**`getRefinedTopicCount` 方法（原文原样保留）**

```java
/**
	用它就可以指定哪种类型的消息该方法能够处理,
	其中的localPart 指定有效负载根元素本地名称，也就是在上文数据契约中定义的请求元素
	<xs:element name="getRefinedTopicCountRequest">的名称，namespace 指定了有效负载
	根元素的命名空间的全称，要与上文数据契约中定义的目标命名空间targetNamespace一致
**/
@PayloadRoot(localPart = "getRefinedTopicCountRequest", namespace =MES_NS_V1) 
/**
	配置了命名空间的相关信息
**/
@Namespace(prefix = "m", uri = MES_NS_V1) 
/**
	配置了当前方法的返回响应信息的格式
**/
@ResponsePayload ③
public Element getRefinedTopicCount(
	@XPathParam("//m:startDate") String startDate,  // 配置了 SOAP 请求信息与当前方法的参数绑定机制，其中@XPathParam 采用 XPath 表达式将相应的请求元素绑定到当前参数中。	
	@XPathParam("//m:endDate") String endDate
	) throws Exception {
	/**
		把请求日期转换为本地的日期格式
	**/
	LocalDate localStartDate = new LocalDate(startDate); 
	LocalDate localEndDate = new LocalDate(endDate);
	/**
		我们通过内部的服务接口，获取指定时间段内的精华帖子数，这与传统的开发模式有
		很大的不同，在基于代码优先的模式中，我们直接将内部这个服务接口导出为相应的
		服务契约，这就造成了我们内部的服务接口与服务契约的紧耦合。
	**/
	int topicCount = bbtForumService.getRefinedTopicCount(localStartDate, localEndDate); 
	DocumentBuilder documentBuilder = documentBuilderFactory.newDocumentBuilder();
	Document document = documentBuilder.newDocument();
	/**
		通过标准w3c 创建SOAP 响应的信息，创建过程很简单，首先通过文档构建
		器创建一个新的文档，然后根据在契约文档中定义的命名空间及响应远程名称，为当前文
		档创建一个新的元素，最后设置相应的响应值(如实例中的topicCount)，就完成了服务响
		应信息的创建工作。
	**/
	Element response = document.createElementNS(MES_NS_V1, "getRefinedTopicCountResponse");
	response.setTextContent(Integer.toString(topicCount));
	return response;
}
```

**Spring-WS 端点注解速查（必背）**

| 注解 | 作用 |
|---|---|
| `@Endpoint` | 标注在**类**上，声明这是一个服务端点（**POJO**） |
| `@PayloadRoot(localPart=..., namespace=...)` | 指定**该方法能处理哪种消息**；`localPart` = **有效负载根元素的本地名称**（即数据契约中定义的请求元素名）；`namespace` = **有效负载根元素的命名空间全称**，必须与数据契约的 `targetNamespace` **一致** |
| `@Namespace(prefix=..., uri=...)` | 配置**命名空间**的相关信息（供 XPath 参数使用前缀） |
| `@ResponsePayload` | 配置**当前方法的返回响应信息的格式** |
| `@XPathParam("//m:xxx")` | 配置 **SOAP 请求信息与当前方法参数的绑定机制**，采用 **XPath 表达式**将相应的请求元素绑定到当前参数 |

> [!note] 手工构造 SOAP 响应的三步（原文明确）
> 通过**标准 W3C** 创建 SOAP 响应信息，创建过程很简单：
> 1. 首先通过**文档构建器**创建一个新的文档；
> 2. 然后根据**在契约文档中定义的命名空间及响应元素名称**，为当前文档**创建一个新的元素**；
> 3. 最后**设置相应的响应值**（如实例中的 `topicCount`），就完成了服务响应信息的创建工作。

> [!note] 关键设计点（原文强调）
> **我们通过内部的服务接口获取精华帖子数，这与传统的开发模式有很大的不同**：在基于**代码优先**的模式中，我们**直接将内部这个服务接口导出为相应的服务契约**，这就造成了**我们内部的服务接口与服务契约的紧耦合**。

### 17.3.3 发布WSDL文件

> [!note] 前置条件
> 到此，我们已经完成了**数据契约的定义**、**服务请求到服务端点的映射配置**及**服务端点编写**，离完成创建 Web 服务只剩一步，那就是**创建服务契约，即对外发布 WSDL 文件**。

**两种方式**

| 方式 | 说明 |
|---|---|
| 一、**手工创建** WSDL 文件 | 手写 |
| 二、通过 **`DynamicWsdl11Definition` Bean 动态创建** WSDL 文件 | **本实例采用动态创建方式** |

> [!note] 动态创建机制
> 只需在 **Web 应用程序上下文中声明一个 `DefaultWsdl11Definition` Bean** 即可，**Spring 消息转发器（`MessageDispatcherServlet`）通过 `WsdlDefinition` 接口会自动找到我们定义的 Wsdl**。

**配置示例（原文原样保留）**

```xml
<!-- Spring-WS 2.0之后的定义方法 -->
<bean id=" BbtForumService " class="org.springframework.ws.wsdl.wsdl11.DefaultWsdl11Definition"> 
<!-- 直接配置一个数据契约的模式加载器，有下面两种实现： -->
<!-- CommonsXsdSchemaCollection用于加载多个数据契约的模式文件； -->
<!-- <property name="schemaCollection" >
		<bean id="forumSchemaCollection" class="org.springframework. xml.xsd.commons.CommonsXsdSchemaCollection">
			<property name="xsds">
				<list>
					<value>/resources/v1/forum_messages.xsd</value> ②
				</list>
			</property>
			<property name="inline" value="true"/>
		</bean>
</property>-->

<!-- SimpleXsdSchema 用于加载单个数据契约的模式文件 -->
<property name="schema">
	<bean class="org.springframework.xml.xsd.SimpleXsdSchema"> ③
		<property name="xsd" value="/resources/v1/forum_messages.xsd" />
	</bean>
</property>
<!-- portTypeName用于指定WSDL 端口类型 -->
<property name="portTypeName" value=" BbtForumServicePortType"/>
<!-- locationUri 用于指定Web 服务的URI 地址-->
<property name="locationUri" value="http://localhost:8080/baobaotao/service"/>
<property name="targetNamespace" value="http://www.baobaotao.com/ws/springws/server/definitions"/>
</bean>
```

| 属性 / 实现类 | 说明 |
|---|---|
| `CommonsXsdSchemaCollection` | 用于加载**多个**数据契约的模式文件（配合 `xsds` 列表 + `inline` 属性） |
| `SimpleXsdSchema` | 用于加载**单个**数据契约的模式文件（配合 `xsd` 属性） |
| `portTypeName` | 用于指定 **WSDL 端口类型**（对应 `<wsdl:portType>`） |
| `locationUri` | 用于指定 **Web 服务的 URI 地址**（对应 `soap:address` 的 `location`） |
| `targetNamespace` | 生成 WSDL 的**目标命名空间** |

> [!tip] 与 WSDL 元素的对应（呼应第二部分）
> `portTypeName` → `<wsdl:portType>`；`locationUri` → `<soap:address location=...>`；`targetNamespace` → `<wsdl:definitions targetNamespace=...>`。**契约优先只是把「手写 WSDL」换成「由 XSD + 这几个属性推导 WSDL」**。

> [!warning] 原文笔误（显式标注）
> `<bean id=" BbtForumService " ...>`、`value=" BbtForumServicePortType"` **属性值前后有多余空格**；`org.springframework. xml.xsd.commons.CommonsXsdSchemaCollection` **包名中 `springframework.` 后有空格**。

### 17.3.4 部署Web服务

> [!note] 部署方式（Tomcat 5.5，免打 WAR）
> 1. 创建一个 **Tomcat 配置文件 `baobaotao.xml`**，并编写一行映射配置（**使用 Tomcat 5.5**）——**这种方式无须将 Web 应用打包成 WAR，方便开发测试**：

```xml
<Context path="/baobaotao" docBase="D:/masterSpring/chapter19/webapp"/>
```

2. 将 **`baobaotao.xml` 放置到 `<TOMCAT_HOME>/conf/Catalina/localhost` 目录下**；
3. 启动 Tomcat 服务；
4. 键入 **`http://localhost:8080/baobaotao/service/BbtForumService.wsdl`**，用户将可以看到 **`BbtForumService` 对应的 WSDL**。

> [!question] 自测
> WSDL 的访问 URL 是怎么拼出来的？
> ——`http://localhost:8080` + Context path `/baobaotao` + `MessageDispatcherServlet` 的 `/service/*` 映射 + WSDL Bean 的 id `BbtForumService` + `.wsdl`（由 `*.wsdl` 映射捕获）。

### 17.3.5 多版本的数据契约

> [!note] 核心思想（①）
> Spring-WS 倡导**基于文档驱动来构建 Web 服务**，其主要目的之一是**为了让我们的 Web 服务适应多变的业务需求**。
> - **传统的开发模式**是通过**暴露内部的服务接口**来导出相应的 Web 服务，导致**服务接口与服务契约紧耦合**，这样就**很难快速响应多变的业务需求**；
> - **Spring-WS 的解决方案**：**服务契约不再由内部服务接口导出，而是根据我们定义的数据契约来导出**，数据契约来源于**我们实际的业务需求**。因此可以**清晰、明确地表示我们实际的业务**；
> - **如果业务需求发生变化，只要根据当前的数据契约，发布一个新版本的数据契约即可**——**不但保证了原有服务接口的稳定，还保证了新服务能及时响应**。

#### 2、新增 V2 端点处理方法

> [!note] 关键优势（必背）
> 有了 `BbtForumServiceV2.xsd` 这个新的数据契约，需要编写服务端点的处理方法。**利用 Spring-WS 创建一个新端点的处理方法很简单——无须创建一个新的端点类，只需在原来的端点类中新增一个处理方法即可。**

```java
/**
	加入帖子类型
	新增版本端点处理方法的方法签名"getRefinedTopicCount"及SOAP 消息的端口
	名称"getRefinedTopicCountRequest"都保持不变，Spring-WS 将根据请求SOAP
	消息中的端口指定命名空间映射到相应端点方法进行处理
**/
@PayloadRoot(localPart = "getRefinedTopicCountRequest", namespace = MES_NS_V2)
@Namespace(prefix = "m", uri = MES_NS_V2)
@ResponsePayload
public GetRefinedTopicCountResponse getRefinedTopicCount(
	@XPathParam("//m:topicType") String topicType,
	@XPathParam("//m:startDate") String startDate,
	@XPathParam("//m:endDate") String endDate)throws Exception {
	LocalDate localStartDate = new LocalDate(startDate.substring(0,10));
	LocalDate localEndDate = new LocalDate(endDate.substring(0,10));
	int topicCount = bbtForumService.getRefinedTopicCount(topicType, localStartDate, localEndDate);
	// 使用JAXB 创建SOAP 响应消息封送对象
	GetRefinedTopicCountResponse response = new GetRefinedTopicCountResponse();
	response.setResult(topicCount); ①
	return response;
}
```

| 关键设计 | 说明 |
|---|---|
| **方法名不变** | 仍是 `getRefinedTopicCount` |
| **payload 根元素名不变** | 仍是 `getRefinedTopicCountRequest` |
| **命名空间变了** | `@PayloadRoot(namespace = MES_NS_V2)`、XSD 的 `targetNamespace` 改为 `.../v2` |
| **映射依据** | **Spring-WS 将根据请求 SOAP 消息中的端口指定命名空间映射到相应端点方法进行处理** |
| **响应构造** | ① 处使用 **JAXB 创建 SOAP 响应消息封送对象**（V1 用的是 W3C DOM 手工构造） |

**由于使用 JAXB 创建 SOAP 响应，需要在 Spring 配置文件中做如下配置（原文原样保留）：**

```xml
<bean class="org.springframework.ws.server.endpoint.adapter.DefaultMethodEndpointAdapter"/>
```

> [!note] Spring OXM 的可替换性
> **当消息复杂时，Spring OXM 可以简化大量工作**。Spring-WS 对 Spring OXM 中的**数据绑定组件是透明的**，因此可以任意选用熟悉的一种数据绑定组件，如 **XStream、Castor、XMLBeans、JAXB** 等。

> [!info] 建议复习原书图表：Spring-WS 多版本契约共存示意
> 核心结论：**同一个端点类内，靠 `@PayloadRoot` 的 `namespace` 区分 V1/V2 方法**——方法名和 payload 根元素名都可以不变，**版本隔离靠命名空间而非方法重载**，这正是契约优先能「保证原有服务接口稳定」的技术根据。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Web Service 的**三个角色**和**三个操作**分别是什么？三个操作各用什么规范？其中**哪一个最重要，为什么**？
> 2. WSDL 的 **WHAT / HOW / WHERE** 分别对应哪些元素？「服务接口」和「服务实现」各由哪两个元素组成？在 **WSDL 2.0** 里分别改名叫什么？
> 3. `portType` 的 **4 种操作类型**（one-way / request-response / solicit-response / notification）各允许包含哪些子元素？**one-way 与 notification 的区别**是什么？
> 4. `binding` 的 `style`（rpc/document）与 `use`（literal/encoded）**各自管什么**？4 种组合里**常用的是哪两种**、**哪一种不适用**？
> 5. **Document/literal wrapped** 的 4 个判定特征是什么？它与 RPC/literal 的 SOAP 报文「看起来一样，语义不同」**差别在哪**？
> 6. **重载方法**时为什么不能用 document/literal wrapped？**参数相同、方法名不同**时为什么只能用 RPC/literal？**树形共享引用**时为什么要用 RPC/encoded？
> 7. 为什么 **document 样式的 SOAP 可以用 Schema 校验、RPC 不行**？写出那段 `SchemaFactory` / `Validator` 校验代码的关键行。
> 8. `import` 元素的两个必须属性是什么？`namespace` 的值必须满足什么约束？
> 9. `@WebService` 的 `name` / `targetNamespace` / `serviceName` / `portName` 各映射到 WSDL 的哪个元素？**默认值**分别是什么？`targetNamespace` 如何决定 `wsimport` 生成的客户端包名？
> 10. `wsimport` 的 `-keep` / `-p` / `-extension` / `-d` / `-verbose` / `-b` / `-XadditionalHeaders` 各是什么含义？**为什么 `-p` 比较重要**？
> 11. JAX-WS 有哪**三种开发方式**？「Start from Java and WSDL」的优势与代价分别是什么？
> 12. `@WebMethod` 的「**全有或全无**」规则是什么？如何排除一个 public 方法？
> 13. `@Oneway` 的**三条非法用法**是什么？`@WebParam` 的 `mode=OUT/INOUT` 有哪**两条硬约束**？为什么需要 `Holder`？
> 14. `@WebFault` 的作用与三个属性？`@RequestWrapper` / `@ResponseWrapper` 的 `className` 是否必填？
> 15. `@SOAPBinding` 的 `style` / `use` / `parameterStyle` 取值与约束？**什么情况下才能指定 `WRAPPED`**？RPC 样式下必须用什么？
> 16. **Handler 链的执行顺序**：声明 H1~H4 时完整路径是什么？`LogicalHandler` 与 `SOAPHandler` 谁优先？`handleMessage` 返回 false 在 **Endpoint 执行前**和**执行后**分别意味着什么？
> 17. `@HandlerChain` 与 `@SOAPMessageHandler` 如何选型？给出**三条**用 `@HandlerChain` 的理由。
> 18. SOAP 消息的**必须/可选**元素有哪些？**3 个通用属性**是什么？`role` 的 `none` / `next` / `ultimateReceiver` 分别命中哪类节点？**默认值**是什么？
> 19. `mustUnderstand="true"` 的 Header block 叫什么？接收方不认识它时必须怎么做？
> 20. `<Fault/>` 的**5 个子元素**各保存什么？
> 21. `Service.Mode.MESSAGE` 与 `Service.Mode.PAYLOAD` 的区别？`Dispatch` 的两个异步方法签名是什么？
> 22. 客户端**异步调用**有哪两种方式？启用异步需要在 WSDL 里加什么？**不加会怎样**？`Response<T>` 与 `Future<T>` 的关系？`AsyncHandler` 的回调程序有哪**三条硬约束**？
> 23. 二进制传输的两种方式及代价？**Base64 会膨胀多少**？**JAXB** 的 MIME→Java 映射规则是什么？
> 24. `xmime:expectedContentTypes="image/jpeg"` 的作用是什么？设为 `application/octet-stream` 又是为了什么？
> 25. 启用 **MTOM** 有哪几种方式（注解 / 编程 / Feature）？`MTOMFeature` 的**阈值默认值**是多少？**MTOM 优化发生在 Handler 之前还是之后**？
> 26. **SAAJ** 的创建序列（6 行）？`QName` 的 `equals`/`hashCode` **是否考虑前缀**？
> 27. 添加 **MIME 头**与添加 **SOAP 头**分别用什么 API？`SOAPACTION_USE_PROPERTY` / `SOAPACTION_URI_PROPERTY` 的作用？
> 28. `BindingProvider.ENDPOINT_ADDRESS_PROPERTY` / `SOAPACTION_URI_PROPERTY` / `MessageContext.HTTP_REQUEST_HEADERS` / `HTTP_RESPONSE_CODE` 各属于「WSDL 特有特性」还是「HTTP 有关属性」？设置在 `RequestContext` 上**是否只对一次调用生效**？
> 29. **契约优先** 相比代码优先的 **6 条优点**？代码优先时「业务变化」会陷入哪两种困境？
> 30. Spring-WS 的两个 MessageFactory（`SaajSoapMessageFactory` / `AxiomSoapMessageFactory`）在**解析模型、性能、读取限制**上的差别？`payloadCaching=false` 的代价是什么？
> 31. Spring-WS 端点的 5 个注解（`@Endpoint` / `@PayloadRoot` / `@Namespace` / `@ResponsePayload` / `@XPathParam`）各做什么？
> 32. Spring-WS **多版本契约**是怎么做到「不新增端点类」的？靠什么区分版本？

## 相关笔记

- [[JAX-WS]]
- [[WebService]]
- **SOAP**
- **WSDL**
- **JAXB**
- **SAAJ**
- **MTOM**
- **Handler链**
- **契约优先**
- **Spring-WS**
- [[WebService]]
- **UDDI**
- **MessageContext**
- **Endpoint**
- **异步调用**

