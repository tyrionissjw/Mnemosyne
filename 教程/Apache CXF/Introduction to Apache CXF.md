---
title: "Introduction to Apache CXF"
source: "5b15e4aca22ae0ca.txt"
author: ""
tags:
  - Java/WebService
  - JAX-WS
  - SOAP
  - JAXB
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 911
---

# Introduction to Apache CXF

> [!abstract] 全文主线
> 一篇 Apache CXF 入门文，按"是什么 → 引依赖 → 定义端点 → 自定义适配器 → 部署"展开：
> **① `1.` CXF 是 JAX-WS 框架**；提供 **WSDL ↔ Java 转换**、**XML 消息操作**、**JAX-RS 支持**、**与 Spring 集成** → **② `2.` Maven 依赖**（jar 里 `META-INF/services/javax.xml.ws.spi.Provider` 指向 `org.apache.cxf.jaxws.spi.ProviderImpl`；**不用 servlet 容器**发布时需另加依赖）→ **③ `3.` Web Service Endpoint**（`endpointInterface` 指定抽象契约接口；默认用 **JAXB** 数据绑定，但 **JAXB 不支持 Map**、**不支持 interface**，需 `@XmlJavaTypeAdapter`）→ **④ `4.` Custom Adapters**（`4.1` 接口适配器；`4.2` Map 适配器）→ **⑤ `5.` Deployment**（`5.1` 用 **JAX-WS API** 部署，CXF 自动生成并发布 WSDL，访问 `http://localhost:8080/baeldung?wsdl`）。
> 一句话记忆：**CXF = JAX-WS 实现 + JAXB 数据绑定；JAXB 搞不定 Map 与 interface，就得写 `XmlAdapter`；最后用 `Endpoint.publish()` 发布，WSDL 自动生成。**

> [!info] 原文结构说明
> 语料保留了编号 `1 / 2 / 3 / 4 / 4.1 / 4.2 / 5 / 5.1` 与要点文字，**示例代码在抽取中丢失**。
> 本笔记**逐节展开、不合并编号**；代码按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的类名、文件名、URL 原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | **JAX-WS 框架**；WSDL↔Java、XML 消息、**JAX-RS**、**Spring 集成** |
| 2 | Maven Dependencies | SPI 文件 `javax.xml.ws.spi.Provider` → `ProviderImpl`；非 servlet 发布需另加依赖 |
| 3 | Web Service Endpoint | `endpointInterface` 指定契约接口；**JAXB 不支持 Map / interface** |
| 4 | Custom Adapters | 用 `XmlAdapter` 补 JAXB 的能力缺口 |
| 4.1 | Interface Adapter | `Student` 是接口 → 自定义 adapter |
| 4.2 | Map Adapter | `StudentMap` ↔ `Map<Integer, Student>` |
| 5 | Deployment | 用 **JAX-WS API** 部署 |
| 5.1 | Server Definition | CXF 自动生成发布 WSDL；访问 `http://localhost:8080/baeldung?wsdl` |

---

### 1 概述

> [!note] 原文要点（原样保留，逐条）
> ① **CXF 是一个 JAX-WS 框架。**
> ② **CXF 提供了转换 WSDL 和 Java 类的能力，操作 XML 消息的能力，支持 JAX-RS 规范，以及和 Spring framework 集成。**

| 能力 | 原文表述 |
|---|---|
| 定位 | **JAX-WS 框架**（Java API for XML Web Services —— **SOAP** WebService 的标准） |
| 能力 ① | **转换 WSDL 和 Java 类的能力**（WSDL ↔ Java 双向生成） |
| 能力 ② | **操作 XML 消息的能力** |
| 能力 ③ | **支持 JAX-RS 规范**（即 CXF **同时支持 SOAP 与 REST**） |
| 能力 ④ | **和 Spring framework 集成** |

> [!note] 核心考点：CXF 是"双栈"框架
> 多数框架只做一端：RESTEasy / Jersey 只做 **JAX-RS**，Axis / JAX-WS RI 只做 **JAX-WS**。
> **CXF 两头都做**——这既是它的最大卖点，也是它的定位："**企业服务总线风格**"的一站式 Web 服务框架。
> 与 **Spring 集成**则是它能在企业项目里普及的关键。

**CXF 的两条技术线**：

| 技术线 | 规范 | 消息格式 | 本文涉及 |
|---|---|---|---|
| **JAX-WS** | JSR 224 | **SOAP / XML** | ✅ 全文主线 |
| **JAX-RS** | JSR 370 | REST / JSON | ✅ 第 1 节提及 |

> [!tip] 复习建议
> 把 CXF 与 RESTEasy 对照记：**RESTEasy = JAX-RS 实现**（本文第 1 节说 CXF 也支持 JAX-RS，二者在这条线上是竞争关系）；
> **CXF 的独门是 JAX-WS（SOAP）**——本文从第 3 节起讲的全是 SOAP 那套（WSDL、`endpointInterface`、JAXB）。

---

### 2 Maven Dependencies

> [!note] 原文要点（原样保留，逐条）
> **在这个 jar 包中有一个 `META-INF/services` 目录，其中有文件 `javax.xml.ws.spi.Provider`，文件内容为 `org.apache.cxf.jaxws.spi.ProviderImpl`，表示是 Provider 的实现。**
> **在下面的例子中，由于不使用 servlet 容器去发布 webservice，因此加入另一个 dependency。**

#### ① SPI 机制（原文明确说明）

| 要素 | 值 |
|---|---|
| 目录 | **`META-INF/services`**（jar 包内） |
| 文件名 | **`javax.xml.ws.spi.Provider`** |
| 文件内容 | **`org.apache.cxf.jaxws.spi.ProviderImpl`** |
| 含义 | **表示（该类）是 Provider 的实现** |

> [!note] 核心考点：为什么这个 SPI 文件如此重要
> **JAX-WS 是一套 API（接口），运行时需要一个实现（Provider）。**
> JDK 通过 **Java SPI（ServiceLoader）** 在 classpath 里找 `META-INF/services/javax.xml.ws.spi.Provider` 来确定用哪个实现。
> CXF 在自己的 jar 里放了这个文件，指向 `ProviderImpl` → **只要引入 CXF 依赖，`Endpoint.publish()` 就会用 CXF 而不是 JDK 自带的 JAX-WS RI**。
> 这就是**"引入依赖即切换实现"**的 SPI 魔法（与 **Bootique** 的 `BQModuleProvider` 是同一机制）。

#### ② 非 servlet 容器发布需另加依赖

> [!note] 原文要点
> **在下面的例子中，由于不使用 servlet 容器去发布 webservice，因此加入另一个 dependency。**

```xml
<!-- 补充：CXF 核心依赖 -->
<dependency>
    <groupId>org.apache.cxf</groupId>
    <artifactId>cxf-rt-frontend-jaxws</artifactId>
    <version>4.0.5</version>
</dependency>

<!-- ② 不使用 servlet 容器发布（内嵌 Jetty）时需要额外添加 -->
<dependency>
    <groupId>org.apache.cxf</groupId>
    <artifactId>cxf-rt-transports-http-jetty</artifactId>
    <version>4.0.5</version>
</dependency>
```

| 场景 | 需要的传输依赖 |
|---|---|
| 部署到 **Servlet 容器**（Tomcat 等） | `cxf-rt-transports-http`（用容器自身的 HTTP） |
| **不使用 servlet 容器**（本文示例，`Endpoint.publish()` 内嵌发布） | **`cxf-rt-transports-http-jetty`**（内嵌 Jetty 提供 HTTP） |

> [!warning] 易错点
> ① 用 `Endpoint.publish()` 却**只引了 `cxf-rt-frontend-jaxws`** → 报 **"Cannot find any registered HttpDestinationFactory"** 一类错误。必须补传输层依赖。
> ② 反之，部署到 Tomcat 时**不要**引 jetty 传输（会多启一个内嵌 Jetty，端口冲突）。
> ③ 各 `cxf-rt-*` 的**版本必须一致**。

---

### 3 Web Service Endpoint

> [!note] 原文要点（原样保留，逐条）
> **`endpointInterface` 指定一个定义了 webservice 抽象契约的接口。**
> **契约接口。默认 CXF 使用 JAXB 去实现数据绑定，但是由于 JAXB 不支持绑定 map，因此需自定义实现一个 Map 到 java 类的绑定实现 `@XmlJavaTypeAdapter(StudentAdapter.class)`。由于 JAXB 也不支持 interface 的绑定，因此也需要定义 Student 类的 adapter。**

#### ① `endpointInterface` 与契约接口

```java
// 补充：契约接口（抽象契约）
@WebService
public interface StudentService {
    Student getStudent(int id);
    Map<Integer, Student> getAll();
}
```

```java
// 补充：实现类 —— 用 endpointInterface 指向契约接口
@WebService(endpointInterface = "com.example.StudentService")    // ① 指定抽象契约接口
public class StudentServiceImpl implements StudentService {
    @Override
    public Student getStudent(int id) { ... }
    @Override
    public Map<Integer, Student> getAll() { ... }
}
```

| 要素 | 说明 |
|---|---|
| `endpointInterface` | **指定一个定义了 webservice 抽象契约的接口** |
| 作用 | 把 **WSDL 的生成依据**从实现类切换到接口，使契约与实现分离 |
| 好处 | WSDL 只描述接口方法；实现类里的额外方法不会进 WSDL |

#### ② JAXB 的两个能力缺口（本节核心）

> [!warning] 易错点（原文明确点名的两个 JAXB 限制，必考）
> **默认 CXF 使用 JAXB 实现数据绑定，但：**
> 1. **JAXB 不支持绑定 `Map`** → 需自定义**实现 Map 到 Java 类的绑定**：`@XmlJavaTypeAdapter(StudentAdapter.class)`
> 2. **JAXB 也不支持 interface 的绑定** → 因此**也需要定义 `Student` 类的 adapter**

| JAXB 支持 | JAXB 不支持 |
|---|---|
| 普通 POJO（有无参构造） | **`Map`** |
| 基本类型 / 包装类型 / `String` | **interface（接口类型）** |
| `List` / 数组 | 无无参构造的类 |
| 其他 JAXB 注解标注的类 | 泛型擦除后的复杂结构 |

```java
// 补充：在需要的地方标注适配器
@WebService
public interface StudentService {

    @XmlJavaTypeAdapter(StudentAdapter.class)      // ① interface → 具体类
    Student getStudent(int id);

    @XmlJavaTypeAdapter(StudentMapAdapter.class)   // ② Map → Java 类
    Map<Integer, Student> getAll();
}
```

> [!note] 核心考点
> JAXB 的数据绑定本质是 **XML ↔ Java 对象的映射**。
> 它处理不了 `Map`（XML 没有"键值对集合"的原生表达）和 **interface**（XML 反序列化时不知道该 new 哪个实现类）。
> 解法统一：**写一个 `XmlAdapter`，在"XML 友好类型"和"Java 类型"之间做双向转换**，用 `@XmlJavaTypeAdapter` 挂上去。

---

### 4 Custom Adapters

> [!note] 原文要点（原样保留）
> **以下使用了 adapter 去支持绑定一个 java 接口和 map。**

| 目标 | Adapter | 转换方向 |
|---|---|---|
| 4.1 | **Interface Adapter** | `Student`（接口） ↔ `StudentImpl`（具体类） |
| 4.2 | **Map Adapter** | `StudentMap` ↔ `Map<Integer, Student>` |

#### 4.1 Interface Adapter

> [!note] 原文要点（原样保留，逐条）
> **`Student` 也是一个接口，由于 CXF 不能处理接口绑定，因此它也指定 `@XmlJavaTypeAdapter`。**
> **`Student` 的 Adapter 定义如下，必须实现 `XmlAdapter`。它的 `marshal` 方法将一个绑定类型 `Student` 转换到值类型 `StudentImpl`。**

| 要点 | 说明 |
|---|---|
| 问题 | **`Student` 也是一个接口，CXF 不能处理接口绑定** |
| 解法 | **它也指定 `@XmlJavaTypeAdapter`** |
| 必须实现 | **`XmlAdapter`** |
| **`marshal` 方法** | **将一个绑定类型 `Student` 转换到值类型 `StudentImpl`** |

```java
// 补充：接口的 XmlAdapter
public class StudentAdapter extends XmlAdapter<StudentImpl, Student> {
    //                                    ↑值类型(Bound)      ↑绑定类型(Value)

    @Override
    public StudentImpl marshal(Student v) {          // marshal: Java → XML 方向
        return (StudentImpl) v;                      // 绑定类型 Student → 值类型 StudentImpl
    }

    @Override
    public Student unmarshal(StudentImpl v) {        // unmarshal: XML → Java 方向
        return v;
    }
}
```

**`XmlAdapter<BoundType, ValueType>` 的两个泛型**（这是最容易搞混的地方）：

| 泛型位置 | 名称 | 含义 |
|---|---|---|
| 第 1 个 `BoundType` | **绑定类型** | **Java 侧**的类型（业务代码用的，如接口 `Student`） |
| 第 2 个 `ValueType` | **值类型** | **XML 侧**能表达的类型（JAXB 能处理的类，如 `StudentImpl`） |

| 方法 | 方向 | 原文表述 |
|---|---|---|
| **`marshal(BoundType)` → `ValueType`** | **Java → XML**（序列化） | **将一个绑定类型 `Student` 转换到值类型 `StudentImpl`** |
| `unmarshal(ValueType)` → `BoundType` | **XML → Java**（反序列化） | 反向转换 |

> [!note] 核心考点
> 记忆法：**marshal = 送出去（对象 → XML 友好类型）**；**unmarshal = 收进来（XML 友好类型 → 对象）**。
> 泛型顺序是 **`<XML友好类型, Java业务类型>`** —— 与直觉相反，`XmlAdapter<StudentImpl, Student>` 里**前者才是 JAXB 能处理的那个**。

> [!warning] 易错点
> ① 两个泛型**写反**是最常见错误：会导致 ClassCastException 或 JAXB 报"无法绑定"。
> ② Adapter 类**必须有无参构造**（JAXB 会反射实例化）。
> ③ `marshal` 里的强转若类型不匹配会抛异常——确保运行时确实是 `StudentImpl`。

#### 4.2 Map Adapter

> [!note] 原文要点（原样保留）
> **`StudentMap` 和 `Map<Integer, Student>` 互相转换。**

```java
// 补充：Map 适配器
// ① XML 友好的中间类：把 Map 摊成 Entry 列表
public class StudentMap {
    public static class Entry {
        public int key;
        @XmlJavaTypeAdapter(StudentAdapter.class)
        public Student value;
    }
    public List<Entry> entries = new ArrayList<>();
}

// ② Adapter：StudentMap <-> Map<Integer, Student>
public class StudentMapAdapter extends XmlAdapter<StudentMap, Map<Integer, Student>> {

    @Override
    public StudentMap marshal(Map<Integer, Student> map) {     // Java Map → XML 友好类型
        StudentMap sm = new StudentMap();
        if (map != null) {
            for (Map.Entry<Integer, Student> e : map.entrySet()) {
                StudentMap.Entry entry = new StudentMap.Entry();
                entry.key = e.getKey();
                entry.value = e.getValue();
                sm.entries.add(entry);
            }
        }
        return sm;
    }

    @Override
    public Map<Integer, Student> unmarshal(StudentMap sm) {    // XML 友好类型 → Java Map
        Map<Integer, Student> map = new LinkedHashMap<>();
        if (sm != null && sm.entries != null) {
            for (StudentMap.Entry e : sm.entries) {
                map.put(e.key, e.value);
            }
        }
        return map;
    }
}
```

| 要点 | 说明 |
|---|---|
| 转换双方 | **`StudentMap` ↔ `Map<Integer, Student>`（互相转换）** |
| 中间类 `StudentMap` | 把 Map 摊成 **`List<Entry>`**，每个 `Entry` 有 `key` + `value` —— XML 能表达 |
| 泛型顺序 | `XmlAdapter<StudentMap, Map<...>>`（值类型在前，绑定类型在后） |

> [!note] 核心结论：Map 适配的通用套路
> **Map 不能绑定 → 把它摊成"键值对的列表"**。
> 这个模式对任何 `Map<K,V>` 都适用：定义 `XxxMap { List<Entry> }`，Entry 含 `key`/`value`，Adapter 负责双向搬运。

> [!warning] 易错点
> ① `StudentMap` 里若 `value` 类型仍是接口 `Student`，**还要再套一层 `StudentAdapter`**（原文 4.1 与 4.2 的组合使用）——**适配器可以嵌套**。
> ② 用 `HashMap` 接收会**丢失顺序**；需要保序用 `LinkedHashMap`（SOAP 场景常常要求顺序稳定）。
> ③ 空 Map 与 null 要分别处理，否则 `unmarshal` 时 NPE。

---

### 5 Deployment

> [!tip] 本节定位
> 把前面定义的端点**发布成一个可访问的 Web Service**。

#### 5.1 Server Definition

> [!note] 原文要点（原样保留，逐条）
> **JAX-WS API 进行部署，CXF 框架会负责生成和发布 WSDL。通过访问 `http://localhost:8080/baeldung?wsdl`。**

```java
// 补充：用 JAX-WS API 部署
import javax.xml.ws.Endpoint;

public class Server {
    public static void main(String[] args) {
        StudentService impl = new StudentServiceImpl();

        // ① 用 JAX-WS API 发布（CXF 作为 Provider 在背后干活）
        Endpoint.publish("http://localhost:8080/baeldung", impl);

        System.out.println("Service published at http://localhost:8080/baeldung?wsdl");
    }
}
```

| 要点 | 说明 |
|---|---|
| 部署方式 | **JAX-WS API**（`Endpoint.publish(url, implementor)`） |
| CXF 的职责 | **负责生成和发布 WSDL** |
| WSDL 地址 | **`http://localhost:8080/baeldung?wsdl`** |

**URL 拆解**：

| 片段 | 含义 |
|---|---|
| `http://localhost:8080` | 主机 + 端口（内嵌 Jetty 监听） |
| `/baeldung` | 服务路径 |
| **`?wsdl`** | **查询参数，请求 WSDL 描述文件** |

> [!note] 核心考点
> **发布后 WSDL 是自动生成的**——CXF 根据 `@WebService`（及 `endpointInterface` 指向的接口）反射出方法签名，再结合 JAXB 的类型映射生成 XML Schema 与 WSDL。
> 客户端（无论什么语言）拿到 `?wsdl` 就能生成调用代码。这就是 **SOAP 的"契约优先/自描述"**特性。
> 也因此：**`@XmlJavaTypeAdapter` 写错会直接体现在生成的 WSDL/XSD 上**（类型变成中间类而非 Map）。

> [!warning] 易错点
> ① 端口 **8080 被占用** → `publish` 抛 `BindException`。换端口或停掉占用者。
> ② `Endpoint.publish` 是**阻塞**的（内嵌服务器线程），main 结束时若没有其他非守护线程，服务可能随 JVM 退出——实际 CXF/Jetty 会保持非守护线程，但显式保持主线程存活更稳妥。
> ③ 访问 `?wsdl` 返回 404 → 检查 URL 是否与 `publish` 的地址**完全一致**（含路径大小写）。

> [!question] 自测
> 1. CXF 的四个能力？它是"双栈"意味着什么？
> 2. SPI 文件名与内容分别是什么？作用？
> 3. 不用 servlet 容器发布时需要额外加哪个依赖？
> 4. `endpointInterface` 的作用？
> 5. **JAXB 不支持绑定哪两种类型？**
> 6. `XmlAdapter` 的两个泛型分别代表什么？顺序如何？
> 7. `marshal` 与 `unmarshal` 的方向？
> 8. Map 适配的通用套路是什么？
> 9. 发布服务的 API 是什么？WSDL 地址怎么拼？
> 10. WSDL 是谁生成的？依据什么？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

| API / 注解 | 作用 |
|---|---|
| `@WebService` | 标记 WebService 接口或实现类 |
| `@WebService(endpointInterface = "...")` | **指定抽象契约接口** |
| `@WebMethod` / `@WebParam` | 方法/参数级别定制（方法名、参数名在 WSDL 中的表现） |
| `@WebResult` | 返回值在 WSDL 中的名字 |
| `Endpoint.publish(url, impl)` | **JAX-WS API 发布服务** |
| `Endpoint.stop()` | 停止发布 |
| `XmlAdapter<Bound, Value>` | **自定义 JAXB 绑定的基类** |
| `marshal(Bound)` / `unmarshal(Value)` | Java→XML / XML→Java |
| `@XmlJavaTypeAdapter(XxxAdapter.class)` | 挂载适配器（可用于字段/getter/参数/包） |
| `@XmlRootElement` / `@XmlElement` / `@XmlAttribute` | JAXB 映射注解 |
| `@XmlTransient` | 排除字段，不进 XML |
| `JaxWsProxyFactoryBean` | CXF 专有：创建客户端代理 |
| `JaxWsServerFactoryBean` | CXF 专有：发布服务（比 `Endpoint` 更可控） |
| `wsdl2java` / `java2ws` | CXF 代码生成工具 |

**常用 `cxf-rt-*` artifact**：

| artifactId | 用途 |
|---|---|
| `cxf-rt-frontend-jaxws` | JAX-WS（SOAP）前端 |
| `cxf-rt-frontend-jaxrs` | JAX-RS（REST）前端 |
| `cxf-rt-transports-http` | HTTP 传输（部署到 Servlet 容器） |
| **`cxf-rt-transports-http-jetty`** | **内嵌 Jetty（不用 servlet 容器时）** |
| `cxf-rt-databinding-jaxb` | JAXB 数据绑定 |
| `cxf-spring-boot-starter-jaxws` | Spring Boot 集成 |

---

### 补充 B JAXB 绑定能力全景

> [!note] 补充
> 对应第 3 节"JAXB 不支持 Map / interface"，此处给出完整的能力边界。

| Java 类型 | JAXB 默认支持 | 备注 |
|---|---|---|
| `String`、基本类型及包装类 | ✅ | |
| `Date` / `Calendar` | ✅ | 有内置适配器，格式需注意 |
| `BigDecimal` / `BigInteger` | ✅ | |
| `List<T>` / 数组 | ✅ | |
| 有**无参构造**的 POJO | ✅ | 无无参构造会失败 |
| 枚举 | ✅ | |
| **`Map<K,V>`** | ❌ | **需自定义 Adapter** |
| **interface / 抽象类** | ❌ | **需自定义 Adapter**（或 `@XmlSeeAlso`） |
| `Set` | ⚠️ 有限 | 常需转成 List |
| 泛型集合（复杂） | ⚠️ | 类型擦除影响，建议包装成具体类 |

**写 Adapter 的三步**：

1. 定义**XML 友好类型**（JAXB 能处理的具体类，如 `StudentImpl`、`StudentMap`）。
2. 继承 `XmlAdapter<XML友好类型, Java业务类型>`，实现 `marshal` / `unmarshal`。
3. 在需要的地方标注 `@XmlJavaTypeAdapter(XxxAdapter.class)`。

> [!warning] 易错点
> 在**包级别**标注 `@XmlJavaTypeAdapter`（`package-info.java` + `@XmlJavaTypeAdapters`）可对该包**所有**该类型生效，避免逐字段重复标注——但容易"误伤"，建议显式标注。

---

### 补充 C SOAP/CXF 与 REST 的对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 维度 | **SOAP（JAX-WS / CXF）** | REST（JAX-RS / JSON） |
|---|---|---|
| 消息格式 | **XML（SOAP Envelope）** | JSON（主流）/ XML |
| 契约 | **WSDL**（强契约、机器可读） | OpenAPI/Swagger（可选，弱约束） |
| 传输 | HTTP（也可 JMS、SMTP） | HTTP |
| 类型系统 | **XSD**（强类型、可校验） | JSON Schema（弱） |
| 自动生成客户端 | ✅ **极强**（`wsdl2java` 可生成任意语言） | 一般（需 OpenAPI 生成器） |
| 复杂度 | **高**（XML 冗长、WS-* 规范族庞大） | 低 |
| 性能 | 较低（XML 解析开销、报文大） | 较高 |
| 适用场景 | **企业内部系统集成、金融/电信、强契约场景** | 互联网 API、前后端、微服务 |

**选型结论**：

1. **新建系统** → 优先 **REST/JSON**（或 gRPC）。
2. **对接遗留企业系统**（银行、运营商、政府平台，对方只给 WSDL） → **必须用 SOAP/CXF**。
3. **需要强契约 + 自动生成客户端 + 事务/安全（WS-Security）** → **SOAP 仍有价值**。
4. 既要 SOAP 又要 REST → **CXF**（双栈，本文第 1 节的能力 ③）。

> [!warning] CXF 的现实价值
> 虽然 SOAP 已不是新项目的首选，但**存量巨大**。
> 掌握 CXF 的核心场景是：**给你一个 WSDL，生成客户端并调通**——反向的"契约优先"。

> [!info] 记忆锚点
> 建议自己画一张"CXF 发布链路图"：
> `引入依赖（SPI 切换到 CXF 的 ProviderImpl）→ @WebService 接口 + 实现类（endpointInterface）→ JAXB 绑定（Map/interface 需 XmlAdapter）→ Endpoint.publish(url) → CXF 自动生成 WSDL → 访问 url?wsdl`。
> 核心结论：**CXF 的一切复杂点几乎都集中在 JAXB 数据绑定上——Map 与 interface 是 JAXB 的两大盲区，绕过它们的唯一手段就是 `XmlAdapter`。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. CXF 是什么框架？它的四个能力？
> 2. "双栈"指什么？与 RESTEasy 的关系？
> 3. SPI 文件的完整路径与内容？这个机制解决了什么问题？
> 4. 不用 servlet 容器发布时要加哪个依赖？为什么？
> 5. 部署到 Tomcat 时应该引哪个传输依赖？
> 6. `endpointInterface` 的作用与好处？
> 7. **JAXB 不支持绑定哪两种类型？**
> 8. `XmlAdapter<Bound, Value>` 两个泛型的含义与顺序？
> 9. `marshal` 的方向？`unmarshal` 呢？
> 10. Adapter 类有什么构造要求？
> 11. Map 适配的通用套路（中间类如何设计）？
> 12. 适配器能否嵌套使用？举本文的例子。
> 13. 发布服务用什么 API？参数是什么？
> 14. **WSDL 的 URL 怎么拼？由谁生成？**
> 15. 发布时端口被占用会怎样？
> 16. SOAP 相对 REST 的优劣？什么场景还该用 SOAP？
> 17. 生成客户端的 CXF 工具叫什么？

## 相关笔记

- [[Apache CXF]]
- [[JAX-WS]]
- **SOAP**
- **WSDL**
- **JAXB**
- **XmlAdapter**
- **JAX-RS**
- [[WebService]]
- **Java SPI**
- **ServiceLoader**
- **Endpoint**
- **契约优先**

