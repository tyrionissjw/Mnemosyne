---
title: "Creating a SOAP Web Service with Spring"
source: "699698f6e3c68ba3.txt"
author: ""
tags:
  - Java/WebService
  - SOAP
  - Spring Boot
  - 契约优先
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 1180
---

# Creating a SOAP Web Service with Spring

> [!abstract] 全文主线
> 一篇"用 Spring Boot 建 SOAP Web Service"的实操文，严格走**契约优先（Contract-First）**路线：
> **③ `3.` 两种开发模式**（**Contract-Last**：先 Java 后 WSDL；**Contract-First**：先 WSDL/XSD 后 Java —— **Spring-WS 只支持后者**）→ **④ `4.` 搭建工程**（`4.1` 依赖 → `4.2` **XSD 定义 domain** → `4.3` 用 **`jaxb2-maven-plugin`（XJC）生成 Java 类** → `4.4` Endpoint → `4.5` 配置 Bean：`@EnableWs`、`MessageDispatcherServlet`、`setTransformWsdlLocations(true)`、`DefaultWsdl11Definition`）→ **⑤ `5.` 测试**（`5.1` `mvn spring-boot:run`，访问 **`http://localhost:8080/ws/countries.wsdl`**）。
> 一句话记忆：**Spring-WS 只走契约优先：先写 XSD → XJC 生成 Java → 写 Endpoint → `DefaultWsdl11Definition` 把 XSD 导出成 WSDL。**

> [!info] 原文结构说明
> 语料保留了编号 `3 / 4 / 4.1 / 4.2 / 4.3 / 4.4 / 4.5 / 5 / 5.1`（**`1`、`2` 缺失**，疑为抽取丢失）与要点文字，**代码与 XSD 在抽取中丢失**。
> 本笔记**如实保留原编号、不擅自补 `1`/`2`**；缺失内容按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论（Spring-WS 只支持 Contract-First、`setTransformWsdlLocations` 的作用、WSDL 文件名来自 `@Bean(name=...)`）原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 3 | Contract-First Development Style | 两种模式；**Spring-WS 只支持 Contract-First** |
| 4 | Setting Up the Spring Boot Project | 五步搭建 |
| 4.1 | Maven Dependencies | `spring-ws-core` + `wsdl4j` |
| 4.2 | The XSD File | **先定义 domain（XSD）**，Spring-WS 再导出为 WSDL |
| 4.3 | Generate the Domain Java Classes | **`jaxb2-maven-plugin`（XJC）**，`mvn compile` |
| 4.4 | Add the SOAP Web Service Endpoint | 接收并处理所有请求 |
| 4.5 | The SOAP Web Service Configuration Beans | `@EnableWs` + `MessageDispatcherServlet` + `DefaultWsdl11Definition` |
| 5 | Testing the SOAP Project | `mvn spring-boot:run` |
| 5.1 | Build and Run the Project | 访问 `http://localhost:8080/ws/countries.wsdl` |

---

### 3 Contract-First Development Style

> [!note] 原文要点（原样保留）
> **两种模式：Contract-Last 和 Contract-First。前者首先写 java code，然后生成 WSDL 从这些 java 类。后者先编写 WSDL，然后生成 java 类。Spring-WS 只支持后者。**

| 模式 | 顺序 | 说明 |
|---|---|---|
| **Contract-Last（契约在后）** | **先写 Java code → 再从这些 Java 类生成 WSDL** | 代码驱动（如 JAX-WS 的 `@WebService` 方式，见 [[Apache CXF]]） |
| **Contract-First（契约优先）** | **先编写 WSDL → 再生成 Java 类** | 契约驱动 |
| **Spring-WS 的选择** | **只支持 Contract-First** | 原文明确 |

**为什么 Spring-WS 只支持 Contract-First**（补充，这是理解全文的关键）：

| 理由 | 说明 |
|---|---|
| **契约稳定性** | WSDL/XSD 是**对外承诺**；先定契约可防止 Java 类改个字段名就破坏所有客户端 |
| **跨语言** | XSD 是**语言中立**的类型系统；从 Java 生成的 XSD 常带有 Java 特有的怪味道（如 `List` 语义） |
| **XSD 表达力更强** | 可以精确定义约束（`minOccurs`、`maxOccurs`、`pattern`、`enumeration`），Java 生成的 XSD 往往表达不出 |
| **版本演进** | 契约优先便于做向后兼容的版本管理 |
| **避免实现泄漏** | Contract-Last 会把 Java 的 getter/setter、集合类型等**实现细节**泄漏进契约 |

> [!note] 核心考点（必背）
> **Spring-WS 只支持 Contract-First。** 这与 JAX-WS/CXF 的"注解 Java 类 → 自动生成 WSDL"**完全相反**——
> 用 Spring-WS 时，**没有** `@WebService` 注解去生成 WSDL，而是**先有 XSD，再由框架导出 WSDL**（见 4.5）。

> [!warning] 易错点
> 习惯了 CXF/JAX-WS 的开发者初次用 Spring-WS 常问"我的 WSDL 在哪生成"——答案是：**你不写 WSDL，你写 XSD，`DefaultWsdl11Definition` 帮你导出 WSDL**（4.5）。
> 另外 Spring-WS **不使用** `@WebService` 注解，用的是 `@Endpoint` + `@PayloadRoot`（4.4）。

---

### 4 Setting Up the Spring Boot Project

> [!tip] 本节定位
> 五步：**加依赖（4.1）→ 写 XSD（4.2）→ 生成 Java（4.3）→ 写 Endpoint（4.4）→ 配置 Bean（4.5）**。

#### 4.1 Maven Dependencies

```xml
<!-- 补充：Spring-WS 依赖 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web-services</artifactId>
</dependency>
<!-- WSDL 导出必需（DefaultWsdl11Definition 依赖 wsdl4j） -->
<dependency>
    <groupId>wsdl4j</groupId>
    <artifactId>wsdl4j</artifactId>
</dependency>
```

| artifactId | 用途 |
|---|---|
| **`spring-boot-starter-web-services`** | Spring Boot 的 Spring-WS starter（含 `spring-ws-core`） |
| **`wsdl4j`** | **导出 WSDL 需要**（`DefaultWsdl11Definition` 依赖它） |

```xml
<!-- 补充：4.3 需要的 JAXB 代码生成插件 -->
<plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>jaxb2-maven-plugin</artifactId>
    <version>3.1.0</version>
    <executions>
        <execution>
            <id>xjc</id>
            <goals><goal>xjc</goal></goals>
        </execution>
    </executions>
    <configuration>
        <sources>
            <source>src/main/resources/countries.xsd</source>
        </sources>
        <outputDirectory>${project.basedir}/target/generated-sources/jaxb</outputDirectory>
        <packageName>com.example.ws.generated</packageName>
        <clearOutputDir>false</clearOutputDir>
    </configuration>
</plugin>
```

> [!warning] 易错点
> **忘了 `wsdl4j` 依赖** → 启动时报 `ClassNotFoundException: javax.wsdl.Definition`，WSDL 无法导出。这是 Spring-WS 项目的经典首发错误。

#### 4.2 The XSD File

> [!note] 原文要点（原样保留，逐条）
> **contract-first 需要首先创建一个 domain，使用 XSD 来定义，之后 Spring-WS 会将该 XSD 导出为 WSDL。**
> **在该文件中，可以看到 `getCountryRequest` web service 请求定义，它接收一个 string 类型参数。**

```xml
<!-- 补充：src/main/resources/countries.xsd -->
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
           xmlns:tns="http://example.com/ws/countries"
           targetNamespace="http://example.com/ws/countries"
           elementFormDefault="qualified">

    <!-- ① 请求：getCountryRequest，接收一个 string 类型参数（name） -->
    <xs:element name="getCountryRequest">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="name" type="xs:string"/>
            </xs:sequence>
        </xs:complexType>
    </xs:element>

    <!-- ② 响应 -->
    <xs:element name="getCountryResponse">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="country" type="tns:country"/>
            </xs:sequence>
        </xs:complexType>
    </xs:element>

    <!-- ③ domain 类型定义 -->
    <xs:complexType name="country">
        <xs:sequence>
            <xs:element name="name" type="xs:string"/>
            <xs:element name="population" type="xs:int"/>
            <xs:element name="capital" type="xs:string"/>
            <xs:element name="currency" type="tns:currency"/>
        </xs:sequence>
    </xs:complexType>

    <xs:simpleType name="currency">
        <xs:restriction base="xs:string">
            <xs:enumeration value="GBP"/>
            <xs:enumeration value="EUR"/>
            <xs:enumeration value="PLN"/>
        </xs:restriction>
    </xs:simpleType>
</xs:schema>
```

| 要点 | 说明 |
|---|---|
| 顺序（原文） | **contract-first 需要首先创建一个 domain，使用 XSD 来定义**；**之后 Spring-WS 会将该 XSD 导出为 WSDL** |
| 本文示例元素 | **`getCountryRequest`** —— web service 请求定义，**接收一个 string 类型参数** |
| XSD 的角色 | **定义 domain（数据类型与消息结构）** |

> [!note] 核心考点
> XSD 中**每个顶层 `<xs:element>` 就是一个 SOAP 消息**。
> 命名惯例：`xxxRequest` / `xxxResponse` 成对出现。Spring-WS 用 **`@PayloadRoot(localPart = "getCountryRequest")`** 按元素名路由（见 4.4）。

#### 4.3 Generate the Domain Java Classes

> [!note] 原文要点（原样保留，逐条）
> **在 build 期间，使用 `jaxb2-maven-plugin` 插件去通过 XSD 生成 java 类。插件使用 XJC tool 作为 code 生成引擎，XJC tool 编译 XSD 将其转换为带有注解的 java 类。**
> **使用如下命令：`mvn compile`。**

| 要素 | 说明 |
|---|---|
| 时机 | **在 build 期间** |
| 插件 | **`jaxb2-maven-plugin`** |
| 生成引擎 | **`XJC` tool**（原文明确"插件使用 XJC tool 作为 code 生成引擎"） |
| XJC 的作用 | **编译 XSD，将其转换为带有注解的 java 类** |
| 命令 | **`mvn compile`** |

```bash
# 补充：生成 Java 类
mvn compile
# 产出在 target/generated-sources/jaxb（由插件配置指定）
```

```java
// 补充：XJC 生成的类（带 JAXB 注解）
@XmlRootElement(name = "getCountryRequest")
@XmlAccessorType(XmlAccessType.FIELD)
public class GetCountryRequest {
    @XmlElement(required = true)
    protected String name;
    public String getName() { return name; }
    public void setName(String value) { this.name = value; }
}

@XmlAccessorType(XmlAccessType.FIELD)
public class Country {
    protected String name;
    protected int population;
    protected String capital;
    protected Currency currency;
    // getters / setters
}
```

> [!note] 核心考点
> **XJC = XML to Java Compiler**，是 JAXB 提供的代码生成工具。
> 它把 XSD 的 `complexType` → Java 类、`element` → 字段，并打上 `@XmlRootElement` / `@XmlElement` 等 **JAXB 注解**。
> 生成出来的类就是**领域模型（domain）**，Endpoint 直接用它们收发消息。

> [!warning] 易错点
> ① 生成目录（`target/generated-sources/jaxb`）需被加入源路径——多数 IDE 会自动识别；若手工构建报"找不到类"，检查插件的 `outputDirectory` 配置。
> ② 改了 XSD 后**必须重新 `mvn compile`**（或 `mvn clean compile`），否则用的还是旧类。
> ③ 生成的代码**不要手工修改**（下次生成会覆盖）——需要扩展请用继承或切面。

#### 4.4 Add the SOAP Web Service Endpoint

> [!note] 原文要点（原样保留）
> **SOAP web service endpoint 类会接收并处理所有请求。**

```java
// 补充：Endpoint
import org.springframework.ws.server.endpoint.annotation.*;

@Endpoint                                                  // ① 声明为 SOAP 端点
public class CountryEndpoint {

    private static final String NAMESPACE_URI = "http://example.com/ws/countries";

    @PayloadRoot(namespace = NAMESPACE_URI, localPart = "getCountryRequest")   // ② 按消息根元素路由
    @ResponsePayload                                        // ③ 返回值作为响应
    public GetCountryResponse getCountry(@RequestPayload GetCountryRequest request) {
        String name = request.getName();                    // ④ 取出请求参数（string 类型）

        GetCountryResponse response = new GetCountryResponse();
        Country country = new Country();
        country.setName(name);
        country.setPopulation(67_000_000);
        country.setCapital("Paris");
        country.setCurrency(Currency.EUR);
        response.setCountry(country);

        return response;
    }
}
```

| 注解 | 作用 |
|---|---|
| **`@Endpoint`** | 标记该类为 **SOAP web service endpoint**（**接收并处理所有请求**） |
| **`@PayloadRoot(namespace, localPart)`** | **按 SOAP 消息体的根元素路由**到此方法（`localPart` 对应 XSD 里的元素名） |
| `@RequestPayload` | 方法参数 ← 请求消息体（反序列化） |
| `@ResponsePayload` | 返回值 → 响应消息体（序列化） |

> [!note] 核心考点
> Spring-WS 的路由靠 **`@PayloadRoot` 的 `localPart`** —— 它必须与 **XSD 中定义的请求元素名完全一致**（本文是 `getCountryRequest`）。
> 这就是**契约优先的闭环**：XSD 定义元素名 → 生成 Java 类 → Endpoint 用同一名字路由。

> [!warning] 易错点
> ① **`namespace` 写错**（与 XSD 的 `targetNamespace` 不一致）→ 请求路由不到方法，返回 **SOAP Fault: no endpoint mapping**。这是最高频错误。
> ② 忘了 `@ResponsePayload` → 响应体为空。
> ③ Endpoint 类**必须被 Spring 扫描到**（加 `@Component` 或在配置类里 `@Bean`），否则不注册。

#### 4.5 The SOAP Web Service Configuration Beans

> [!note] 原文要点（原样保留，逐条）
> **创建一个类去配置 Spring `MessageDispatcher`，这个 servlet；它也可以通过 xml 配置，在 spring boot 中通过代码配置。**
> **`@EnableWs` 表示在该 Spring Boot 应用中启用 Soap Web Service 功能。**
> **创建 `MessageDispatcherServlet`，`setTransformWsdlLocations(true)` 会转换 WSDL 中 `soap:address` 的 URL 属性，将其转换为真实地址，否则只能使用本地地址访问。**
> **最后，创建一个 `DefaultWsdl11Definition`，它用于导出一个 WSDL 1.1 使用 XSD。生成的 WSDL 文件名就是 `@Bean(name="countries")` 中 `countries`。**

```java
// 补充：配置类
import org.springframework.ws.config.annotation.EnableWs;
import org.springframework.ws.transport.http.MessageDispatcherServlet;
import org.springframework.ws.wsdl.wsdl11.DefaultWsdl11Definition;
import org.springframework.xml.xsd.SimpleXsdSchema;

@EnableWs                                   // ② 启用 SOAP Web Service 功能
@Configuration
public class WebServiceConfig {

    // ③ 创建 MessageDispatcherServlet
    @Bean
    public ServletRegistrationBean<MessageDispatcherServlet> messageDispatcherServlet(
            ApplicationContext context) {
        MessageDispatcherServlet servlet = new MessageDispatcherServlet();
        servlet.setApplicationContext(context);
        servlet.setTransformWsdlLocations(true);   // ★ 转换 WSDL 中 soap:address 的 URL 为真实地址
        return new ServletRegistrationBean<>(servlet, "/ws/*");
    }

    // ④ 创建 DefaultWsdl11Definition，用 XSD 导出 WSDL 1.1
    @Bean(name = "countries")                // ★ WSDL 文件名 = countries → countries.wsdl
    public DefaultWsdl11Definition defaultWsdl11Definition(XsdSchema countriesSchema) {
        DefaultWsdl11Definition definition = new DefaultWsdl11Definition();
        definition.setPortTypeName("CountriesPort");
        definition.setLocationUri("/ws");
        definition.setTargetNamespace("http://example.com/ws/countries");
        definition.setSchema(countriesSchema);
        return definition;
    }

    @Bean
    public XsdSchema countriesSchema() {
        return new SimpleXsdSchema(new ClassPathResource("countries.xsd"));
    }
}
```

**逐条对照原文要点**：

| 原文要点 | 对应代码 / 说明 |
|---|---|
| 创建一个类去配置 `MessageDispatcher` 这个 servlet | 上面的 `WebServiceConfig` |
| 它也可以通过 xml 配置，**在 spring boot 中通过代码配置** | 用 `@Configuration` + `@Bean`（Boot 惯例） |
| **`@EnableWs`** | **在该 Spring Boot 应用中启用 Soap Web Service 功能** |
| 创建 `MessageDispatcherServlet` | `new MessageDispatcherServlet()` + `ServletRegistrationBean` |
| **`setTransformWsdlLocations(true)`** | **转换 WSDL 中 `soap:address` 的 URL 属性，将其转换为真实地址**；**否则只能使用本地地址访问** |
| 创建 **`DefaultWsdl11Definition`** | **用于导出一个 WSDL 1.1，使用 XSD** |
| **WSDL 文件名** | **就是 `@Bean(name="countries")` 中的 `countries`** |

> [!note] 核心考点 1：`setTransformWsdlLocations(true)` 为什么重要
> 默认导出的 WSDL 里，`<soap:address location="...">` 写的是**本地地址**（如 `http://localhost:8080/ws`）。
> 部署到生产后，客户端拿到的仍是 localhost → **无法访问**。
> 开启该开关后，Spring-WS 会把 location **改写为当前请求的真实地址**（域名/IP）。
> | 设置 | WSDL 中的地址 | 后果 |
> |---|---|---|
> | `false`（默认） | 本地地址 | **只能本地访问** |
> | **`true`** | **真实地址** | **外部可访问** |

> [!note] 核心考点 2：WSDL 文件名从哪来
> **`@Bean(name = "countries")`** → WSDL 文件名 = **`countries.wsdl`**。
> 配合 servlet 映射 `/ws/*`，最终访问路径 = **`/ws/countries.wsdl`**（见 5.1）。
> 即：**Bean 名决定文件名**，改 Bean 名就改 URL。

> [!warning] 易错点
> ① 忘了 `@EnableWs` → 端点不注册，请求全部 404。
> ② 忘了 `setTransformWsdlLocations(true)` → **本地能跑，部署后客户端连不上**（最隐蔽的坑）。
> ③ `SimpleXsdSchema` 的资源路径写错 → 启动时报 "schema not found"。
> ④ servlet 映射（`/ws/*`）与 `setLocationUri("/ws")` 要一致，否则 WSDL 里的地址与实际不符。

---

### 5 Testing the SOAP Project

> [!tip] 本节定位
> 跑起来，拿到 WSDL，用 SOAP 客户端调用验证。

#### 5.1 Build and Run the Project

> [!note] 原文要点（原样保留，逐条）
> **使用命令：`mvn spring-boot:run`。**
> **访问 WSDL：`http://localhost:8080/ws/countries.wsdl`。**

```bash
# 补充：① 启动
mvn spring-boot:run

# ② 访问 WSDL
# http://localhost:8080/ws/countries.wsdl
```

```bash
# 补充：用 curl 发一个 SOAP 请求验证
curl -X POST http://localhost:8080/ws \
  -H 'Content-Type: text/xml' \
  -d '<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                        xmlns:gs="http://example.com/ws/countries">
        <soapenv:Header/>
        <soapenv:Body>
           <gs:getCountryRequest>
              <gs:name>France</gs:name>
           </gs:getCountryRequest>
        </soapenv:Body>
      </soapenv:Envelope>'
```

**URL 拆解**（原文给出的访问地址）：

| 片段 | 来源 |
|---|---|
| `http://localhost:8080` | Spring Boot 默认端口 |
| `/ws` | `ServletRegistrationBean` 的映射路径 |
| **`countries.wsdl`** | **`@Bean(name = "countries")` 的 Bean 名 + `.wsdl`** |

> [!note] 核心考点
> 这个 URL 串起了 4.5 的两个配置点：**servlet 映射路径** × **Bean 名**。
> 改任一个都会改变 WSDL 的访问地址——排查"WSDL 404"时就查这两处。

> [!warning] 易错点
> ① 访问 `/ws/countries.wsdl` 返回 404 → 依次检查：`@EnableWs` 有没有、`@Bean(name=...)` 叫什么、servlet 映射是不是 `/ws/*`、XSD 路径对不对。
> ② 用浏览器打开 WSDL 看到的是 XML 文本，属正常（**不是错误页**）。
> ③ SOAP 请求的 **namespace** 必须与 XSD 的 `targetNamespace` 一致，否则返回 SOAP Fault。

> [!question] 自测
> 1. Contract-Last 与 Contract-First 的区别？Spring-WS 支持哪个？
> 2. 为什么 Spring-WS 选择契约优先？
> 3. 必需的 Maven 依赖有哪些？忘了 `wsdl4j` 会怎样？
> 4. XSD 里定义了什么？请求元素叫什么？
> 5. 生成 Java 类用什么插件？引擎叫什么？命令是什么？
> 6. Endpoint 用哪些注解？路由依据是什么？
> 7. `namespace` 写错会怎样？
> 8. `@EnableWs` 的作用？
> 9. **`setTransformWsdlLocations(true)` 的作用？不开会怎样？**
> 10. **WSDL 文件名由什么决定？**
> 11. WSDL 访问地址由哪两处配置拼成？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

| API / 注解 | 作用 |
|---|---|
| **`@EnableWs`** | **在 Spring Boot 应用中启用 SOAP Web Service** |
| `@Endpoint` | 声明 SOAP 端点类 |
| **`@PayloadRoot(namespace, localPart)`** | **按消息根元素路由** |
| `@RequestPayload` / `@ResponsePayload` | 请求体 / 响应体绑定 |
| `MessageDispatcherServlet` | Spring-WS 的前端 servlet（分发 SOAP 请求） |
| **`servlet.setTransformWsdlLocations(true)`** | **把 WSDL 的 `soap:address` 改写为真实地址** |
| **`DefaultWsdl11Definition`** | **用 XSD 导出 WSDL 1.1** |
| `setPortTypeName` / `setLocationUri` / `setTargetNamespace` / `setSchema` | WSDL 定义配置 |
| `SimpleXsdSchema(ClassPathResource)` | 加载 XSD |
| `@Bean(name = "countries")` | **Bean 名 = WSDL 文件名** |
| `ServletRegistrationBean<>(servlet, "/ws/*")` | 注册 servlet 与映射路径 |
| `jaxb2-maven-plugin` + `xjc` goal | **XSD → Java 代码生成** |

**Maven 速记**：

| 类别 | 名称 |
|---|---|
| Starter | `spring-boot-starter-web-services` |
| WSDL 导出 | **`wsdl4j:wsdl4j`** |
| 代码生成插件 | `org.codehaus.mojo:jaxb2-maven-plugin` |
| 运行命令 | **`mvn compile`**（生成类）/ **`mvn spring-boot:run`**（启动） |
| WSDL 地址 | **`http://localhost:8080/ws/countries.wsdl`** |

---

### 补充 B 契约优先的完整数据流

> [!note] 补充
> 把 3 / 4.2 / 4.3 / 4.4 / 4.5 / 5 串成一条完整链路。

```mermaid
flowchart LR
    A["① XSD（countries.xsd）<br/>定义 domain 与 Request/Response"] --> B["② jaxb2-maven-plugin（XJC）<br/>mvn compile"]
    B --> C["③ 生成的 Java 类<br/>GetCountryRequest / Country"]
    A --> D["④ DefaultWsdl11Definition<br/>导出 WSDL 1.1"]
    D --> E["⑤ countries.wsdl<br/>/ws/countries.wsdl"]
    C --> F["⑥ Endpoint（@PayloadRoot 路由）"]
    E --> G["⑦ 客户端读取 WSDL 生成调用代码"]
    G --> H["⑧ SOAP 请求 → MessageDispatcherServlet → Endpoint"]
    H --> F
```

| 阶段 | 产物 | 谁负责 |
|---|---|---|
| 契约 | `countries.xsd` | **开发者手写** |
| 领域类 | `GetCountryRequest` 等 | **XJC 生成** |
| WSDL | `countries.wsdl` | **`DefaultWsdl11Definition` 导出** |
| 端点 | `CountryEndpoint` | 开发者手写 |
| 分发 | `MessageDispatcherServlet` | Spring-WS |

> [!note] 核心结论
> **XSD 是唯一的事实来源（single source of truth）**：领域类由它生成，WSDL 由它导出，端点按它定义的元素名路由。
> 改契约 = 改 XSD → 重新 `mvn compile` → 一切自动同步。这就是契约优先的价值。

---

### 补充 C 与 JAX-WS / CXF 的对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全（与 [[Apache CXF]] 对照）。

| 维度 | **Spring-WS（本文）** | **JAX-WS / CXF** |
|---|---|---|
| 开发模式 | **只支持 Contract-First** | **两者皆可**（通常 Contract-Last） |
| 契约来源 | **手写 XSD** → 导出 WSDL | 注解 Java 类 → 生成 WSDL |
| 端点注解 | `@Endpoint` + `@PayloadRoot` | `@WebService` + `@WebMethod` |
| WSDL 生成 | **`DefaultWsdl11Definition`（显式配置）** | **框架自动** |
| 代码生成 | XJC（XSD → Java） | `wsdl2java`（WSDL → Java，客户端） |
| 传输 | Servlet（`MessageDispatcherServlet`） | `Endpoint.publish()` / Servlet |
| 安全 | Spring Security / `XwsSecurityInterceptor` | WS-Security（CXF 内置支持强） |
| 定位 | **轻量、Spring 原生、契约优先** | 功能全面、双栈（SOAP+REST） |

**选型结论**：

1. **新建 SOAP 服务、Spring 技术栈、重视契约** → **Spring-WS**（本文方案）。
2. **已有一份 WSDL（要对接别人）** → 用 CXF 的 `wsdl2java` 生成客户端（**消费方**场景）。
3. 需要 **WS-Security、WS-ReliableMessaging 等 WS-* 规范** → **CXF / Metro**（Spring-WS 支持较弱）。
4. **既要 SOAP 又要 REST** → **CXF**。

> [!warning] 易错点汇总
> 1. **忘了 `wsdl4j`** → 启动报 `ClassNotFoundException`。← 首发错误
> 2. **忘了 `@EnableWs`** → 端点不注册，全部 404。
> 3. **忘了 `setTransformWsdlLocations(true)`** → 本地 OK、**部署后客户端连不上**。← 最隐蔽
> 4. **`@PayloadRoot` 的 namespace 与 XSD 的 targetNamespace 不一致** → no endpoint mapping。← 最高频
> 5. **改了 XSD 没重新 `mvn compile`** → 用的是旧类。
> 6. **手工修改 XJC 生成的代码** → 下次生成被覆盖。
> 7. **Bean 名与访问 URL 不匹配** → WSDL 404。

> [!info] 记忆锚点
> 建议自己画一张"Spring-WS 五件套图"：
> `XSD（契约）→ XJC 生成 Java → @Endpoint + @PayloadRoot 处理 → @EnableWs + MessageDispatcherServlet 分发 → DefaultWsdl11Definition 导出 WSDL（Bean 名 = 文件名）`。
> 核心结论：**Spring-WS 的一切都围绕 XSD 展开；WSDL 是"导出"出来的而非"生成"出来的，文件名来自 `@Bean` 名——这两点是它与 JAX-WS 最大的认知差异。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. Contract-Last 与 Contract-First 的定义？
> 2. **Spring-WS 支持哪种？为什么？**
> 3. 契约优先的三个好处？
> 4. 必需的 Maven 依赖？`wsdl4j` 的作用？
> 5. XSD 定义什么？本文的请求元素名是什么？
> 6. 生成 Java 类的插件与引擎分别叫什么？命令是什么？
> 7. XJC 把 XSD 的什么变成什么？
> 8. 生成的代码能手工改吗？为什么？
> 9. Endpoint 的四个注解分别是什么？
> 10. `@PayloadRoot` 的 `localPart` 对应 XSD 里的什么？
> 11. namespace 写错会怎样？
> 12. `@EnableWs` 的作用？
> 13. **`setTransformWsdlLocations(true)` 解决了什么问题？不开的后果？**
> 14. **`DefaultWsdl11Definition` 的作用？WSDL 文件名由什么决定？**
> 15. servlet 映射路径如何配置？
> 16. 启动命令？WSDL 访问地址？
> 17. WSDL 404 时该查哪四处？
> 18. Spring-WS 与 CXF 的核心差异？
> 19. 什么场景该用 Spring-WS，什么场景该用 CXF？

## 相关笔记

- **Spring-WS**
- **SOAP**
- **WSDL**
- **XSD**
- **契约优先**
- **JAXB**
- **XJC**
- [[Spring Boot]]
- [[Apache CXF]]
- [[JAX-WS]]
- **MessageDispatcherServlet**
- **代码生成**

