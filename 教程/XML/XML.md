---
type: review-note
tags:
  - XML
  - JAXB
  - XPath
  - XStream
  - XMLUnit
  - 复习笔记
rating: 4
source_chars: 5186
status: 精读完成
---

# XML 综合笔记：JAXB / XPath / JiBX / XMLUnit 2 / XStream

> [!abstract] 主线
> 本笔记合并 **6 篇 XML 主题教程**（由 5 个 `MEMBER` 语料组成，其中 XPath 语料另含一篇 JiBX），覆盖 [[XML]] 处理的**五种典型需求**：
> ① **JAXB**——Java 官方的 **XML 绑定**标准，用注解把 Java 类与 XML 元素/属性互映射，`Marshaller` 写、`Unmarshaller` 读，配 `XmlAdapter` 处理复杂类型，配 Maven 插件做 **XSD ⇄ Java 类**双向生成；
> ② **XPath**——W3C 标准的**导航表达式**，在 DOM 树上定位节点；
> ③ **JiBX**——以**绑定定义 + 字节码增强**实现 XML⇄Java，性能见长、映射与类解耦；
> ④ **XMLUnit 2**——**测试**用的 XML 比较库，判定 identical / similar / different，支持节点匹配器、差异评估器与 XSD 校验；
> ⑤ **XStream**——极简的**对象序列化库**（`toXML` / `fromXML`），用 alias、converter、隐式集合做定制，分"对象→XML"与"XML→对象"两篇。
>
> 一句话记忆：**JAXB/XStream 管互转，XPath 管定位，XMLUnit 管断言，JiBX 管性能。**

> [!info] 语料与编号说明
> - 本笔记由 5 个 `MEMBER` 语料合并而成，其中「Intro to XPath with Java」语料内部另含一篇 **《Introduction to JiBX》**，故全篇共 **6 篇原文**。
> - 原文为**纯文本抽取**（无 `<<<PAGE n>>>` 页码标记），因此**不标注页码**。
> - 原文编号存在**跳跃与缺节**（JAXB 缺 2、两个 XStream 篇均缺 1），本笔记**原样保留跳跃编号**并在对应位置给出 `> [!warning] 原文编号跳跃` 说明。

## 本文导航

| 篇 | 主题 | 核心考点 | 关键类型 |
|---|---|---|---|
| 篇一 | Guide to JAXB | 注解绑定、编组/解组、XSD 生成 | `Marshaller` `Unmarshaller` `XmlAdapter` `@XmlJavaTypeAdapter` XJC / Schemagen |
| 篇二 | Intro to XPath with Java | DOM 树上执行表达式 | `DocumentBuilderFactory` `XPath` `XPathExpression` `NodeList` |
| 篇三 | Introduction to JiBX | 绑定定义 + 字节码增强 | `BindGen` `CodeGen` `JiBX2Wsdl` binding definition |
| 篇四 | Introduction To XMLUnit 2.x | XML 断言与比较 | `Diff` `Input` `DefaultNodeMatcher` `ElementSelectors` `DifferenceEvaluator` `Validator` |
| 篇五 | XStream：对象 → XML | 输出定制 | `XStream` alias、converter、隐式集合、属性字段 |
| 篇六 | XStream：XML → 对象 | 反序列化定制 | `fromXML`、alias、隐式集合、忽略未知字段 |

---

# 篇一 Guide to JAXB

> [!abstract] 篇一主线
> **JAXB（Java Architecture for XML Binding）提供了一个快速的方式去在 Java class 和 XML 之间转换**，它使用注解将 XML 元素和属性映射到 Java 类的变量中。配套 Maven 插件把工作委派给 JDK 自带的 **XJC** 与 **Schemagen** 两个工具。

## 1. 概述

- **JAXB (Java Architecture for XML Binding)。它提供了一个快速的方式去在 Java class 和 XML 之间转换。**
- **它使用注解将 XML 元素和属性映射到 Java 类的变量中。**
- **JAXB 的 Maven 插件将大部分工作委派给 JDK 的工具 XJC 和 Schemagen。**

> [!info] 两个 JDK 工具的分工
> | 工具 | 方向 | 输入 → 输出 |
> |---|---|---|
> | **XJC** | **XSD → Java** | XML Schema → Java 类（见 7.1） |
> | **Schemagen** | **Java → XSD** | Java 类 → XML Schema（见 7.2） |

> [!warning] 原文编号跳跃
> 原文 `1.` 之后直接是 `3.`，**缺第 2 节**。本笔记保留原编号。

> [!note] 补充 · 版本提示
> JAXB 曾是 JDK 的一部分（JDK 6~10，`javax.xml.bind`）。**自 JDK 11 起从 JDK 中移除**，需显式引入 `jakarta.xml.bind-api`（或 `javax.xml.bind:jaxb-api`）与实现（如 Glassfish JAXB RI）。这是升级 JDK 时最常见的 `ClassNotFoundException: javax.xml.bind.JAXBContext` 来源。

## 3. JAXB Annotations

- JAXB 通过**注解**完成映射（语料本节的注解清单在抽取中丢失）。

> [!note] 补充 · 常用注解速查表（语料仅给本节标题）
> | 注解 | 作用 |
> |---|---|
> | `@XmlRootElement` | 声明该类的实例作为 **XML 根元素** |
> | `@XmlElement` | 字段/属性映射为 **XML 元素** |
> | `@XmlAttribute` | 字段/属性映射为 **XML 属性** |
> | `@XmlTransient` | 该字段**不参与**映射 |
> | `@XmlAccessorType(XmlAccessType.FIELD)` | 指定按**字段**而非 getter 访问 |
> | `@XmlJavaTypeAdapter` | 挂一个自定义 `XmlAdapter`（见第 6 节） |
> | `@XmlElementWrapper` | 为集合包一层父元素 |
> | `@XmlType(propOrder={...})` | 指定元素**顺序** |

> [!warning] 原文信息缺失标注
> 本节的具体注解列表与示例代码在语料抽取中丢失，上表为标准 JAXB 注解的**补充**汇总，用于复习定位。

## 4. Marshalling

- **默认，JAXB 用 UTF-8 去生成 XML。**
- **默认，生成的 XML 不带空格和换行。**
- **因此使用 `mar.setProperty(Marshaller.JAXB_FORMATTED_OUTPUT, Boolean.TRUE);` 去优化格式。**

```java
mar.setProperty(Marshaller.JAXB_FORMATTED_OUTPUT, Boolean.TRUE);
```

> [!info] 两个默认值（考点）
> | 项 | 默认值 | 可改方式 |
> |---|---|---|
> | 字符编码 | **UTF-8** | `Marshaller.JAXB_ENCODING` |
> | 输出格式 | **无空格和换行**（紧凑单行） | `Marshaller.JAXB_FORMATTED_OUTPUT = true` |

> [!note] 补充 · 编组流程
> ```java
> JAXBContext ctx = JAXBContext.newInstance(Person.class);
> Marshaller mar = ctx.createMarshaller();
> mar.setProperty(Marshaller.JAXB_FORMATTED_OUTPUT, Boolean.TRUE);
> mar.marshal(person, System.out);
> ```
> 上例为按语料描述还原的**结构示意**（原文代码块丢失）。

> [!tip] 性能提醒
> `JAXBContext` 的创建**开销很大**（要扫描类与注解），而 `Marshaller` 本身**不是线程安全的**。标准做法：**`JAXBContext` 全局复用一个**，`Marshaller` 每次新建（或放在 `ThreadLocal` 里）。

## 5. Un-marshalling

- 解组：把 XML 读回 Java 对象（与第 4 节的编组互为逆过程）。

> [!note] 补充
> ```java
> Unmarshaller um = ctx.createUnmarshaller();
> Person p = (Person) um.unmarshal(new File("person.xml"));
> ```
> 同样是 `JAXBContext` 复用、`Unmarshaller` 不共享。

> [!warning] 目标类要求
> 被解组的类需要**有可访问的默认构造**（与 FastJson 等绑定库同理），且根元素名与 `@XmlRootElement` 匹配，否则解组失败。

## 6. Complex Data Types

- **使用 `XmlAdapter` 去创建一个自定义的 Adapter，解决一些复杂类型无法直接映射的问题。**
- **`@XmlJavaTypeAdapter` 注解使用一个自定义的 Adapter 去…**
- **下面的 Adapter 是将 `Date` 转换为 `String`。**

> [!note] 补充 · 用法示意（原文代码块丢失，按描述还原）
> ```java
> public class DateAdapter extends XmlAdapter<String, Date> {
>     private static final String PATTERN = "yyyy-MM-dd";
>     @Override public Date unmarshal(String v) throws Exception {
>         return new SimpleDateFormat(PATTERN).parse(v);
>     }
>     @Override public String marshal(Date v) throws Exception {
>         return new SimpleDateFormat(PATTERN).format(v);
>     }
> }
>
> @XmlJavaTypeAdapter(DateAdapter.class)
> private Date birthday;
> ```

> [!warning] 原文笔误标注
> 原文"下面的 **Adatper** 是将 Date 转换为 String"中的 `Adatper` 应为 `Adapter`。

> [!tip] 泛型方向别搞反
> `XmlAdapter<ValueType, BoundType>`：**第一个**是 XML 侧类型（如 `String`），**第二个**是 Java 侧类型（如 `Date`）。
> - `marshal(BoundType)`：Java → XML
> - `unmarshal(ValueType)`：XML → Java
> 记法：**"marshal 吃 Java 的，吐 XML 的"**。

> [!warning] 线程安全坑
> `SimpleDateFormat` **不是线程安全的**。生产代码里不要把它作为 Adapter 的静态共享实例，应使用 `DateTimeFormatter` 或每次新建。

## 7. JAXB-2 Maven Plugin

### 7.1. Generating a Java Class from XSD

- **JAXB-2 Maven plugin 使用 JDK 工具 XJC 从 XSD 去生成 java 类。**
- **默认，XSD 文件在 `src/main/xsd`，可通过 `xjbSource` 修改。**
- **另外，类生成位置默认在 `target/generated-resources/jaxb`，可通过 `outputDirectory` 元素修改。**
- **`clearOutputDir` 表示 `outputDirectory` 路径下文件不会被覆盖。**
- **另外，需要定义一个全局 JAXB 绑定去覆盖默认绑定规则。**
- **覆盖将 `dateTime` 类型转换到 `java.util.Calendar` 的规则**

> [!info] 插件默认路径与覆盖方式
> | 配置项 | 默认值 | 修改方式 |
> |---|---|---|
> | XSD 源目录 | **`src/main/xsd`** | `xjbSource` |
> | 生成类输出目录 | **`target/generated-resources/jaxb`** | `outputDirectory` |
> | 输出目录清理 | 由 `clearOutputDir` 控制（true = 清空） | `clearOutputDir` |

> [!warning] `clearOutputDir` 语义（原文表述需留意）
> 原文写"`clearOutputDir` 表示 `outputDirectory` 路径下文件**不会**被覆盖"。按插件语义，`clearOutputDir=true` 是**先清空**输出目录再生成（避免残留旧文件）。复习时抓住要点：**想保证输出目录干净就开启它**。

> [!note] 补充 · 全局绑定定制示例意图
> XSD 的 `xs:dateTime` 默认绑定到 `javax.xml.datatype.XMLGregorianCalendar`（原文写作 `java.util.Calendar`）。通过 `.xjb` 全局绑定文件可以改成 `java.util.Date` 等更好用的类型：
> ```xml
> <jaxb:globalBindings>
>     <jaxb:javaType name="java.util.Date" xmlType="xs:dateTime"
>                    parseMethod="..." printMethod="..."/>
> </jaxb:globalBindings>
> ```
> 上例为依据语料"覆盖 dateTime 转换规则"一句还原的**结构示意**。

> [!tip] 为什么一定要覆盖
> `XMLGregorianCalendar` 用起来非常别扭（不可变、API 冗长）。几乎每个用 XJC 的项目都会**第一时间为 dateTime 配一个 `javaType` 覆盖**。

### 7.2. Generating XSD Schema from Java

- **可使用 JDK 提供的另一个工具 Schemagen，去通过 Java 类生成 XSD。**

> [!info] 双向生成对照
> | 方向 | 工具 | 典型场景 |
> |---|---|---|
> | XSD → Java | **XJC**（7.1） | 契约优先（contract-first）：先定接口契约再生成代码 |
> | Java → XSD | **Schemagen**（7.2） | 代码优先（code-first）：先有类再导出契约给外部 |

> [!question] 自测
> 1. JAXB 默认用什么编码生成 XML？默认输出带缩进吗？怎么开？
> 2. `XmlAdapter<ValueType, BoundType>` 两个泛型各代表哪一侧？
> 3. `marshal()` 与 `unmarshal()` 各自的方向？
> 4. XJC 与 Schemagen 的方向分别是什么？XSD 与生成类的默认路径？

---

# 篇二 Intro to XPath with Java

> [!abstract] 篇二主线
> **XPath 是一个 W3C 推荐的标准语法，它是一组用于导航 XML 文档的表达式。** 三步走：建 DOM 树 → 建 `XPath` 对象 → 编译并执行表达式取内容。

## 1. 概述

- **XPath 是一个 W3C 推荐的标准语法。**
- **它是一组用于导航 XML 文档的表达式。**

> [!note] 补充 · 定位
> XPath 是 **W3C 标准**，被 **XSLT**、**XPointer**、XML Schema、以及本文的 **XMLUnit** 广泛使用。Java 侧由 `javax.xml.xpath` 包提供（JDK 内置，无需额外依赖）。

## 2. A Simple XPath Parser

- **首先使用 `DocumentBuilderFactory` 去生成 `DocumentBuilder`，然后就通过 `DocumentBuilder` 去生成一个 DOM 树。**
- **然后生成一个 `XPath` 对象去解析。**
- **最后（6-7 line）通过访问表达式并在文档中执行它们，以从中提取我们需要的内容。**

> [!note] 补充 · 三步骨架（原文代码块丢失，按描述还原）
> ```java
> // 1. 建 DOM 树
> DocumentBuilderFactory dbf = DocumentBuilderFactory.newInstance();
> Document doc = dbf.newDocumentBuilder().parse(new File("data.xml"));
>
> // 2. 建 XPath 对象
> XPath xpath = XPathFactory.newInstance().newXPath();
>
> // 3. 编译并执行表达式
> XPathExpression expr = xpath.compile("//Tutorial/title");
> NodeList nodes = (NodeList) expr.evaluate(doc, XPathConstants.NODESET);
> ```

> [!info] 三步流程
> | 步 | 类型 | 产物 |
> |---|---|---|
> | ① | `DocumentBuilderFactory` → `DocumentBuilder` | **DOM 树**（`Document`） |
> | ② | `XPathFactory` → `XPath` | 表达式求值器 |
> | ③ | `xpath.compile(expr)` + `evaluate(doc, 返回类型)` | `NodeList` / `String` / `Number` … |

> [!warning] 返回类型常量必须显式指定
> `evaluate` 的第二个参数是**返回类型常量**（`XPathConstants.NODESET` / `STRING` / `NUMBER` / `BOOLEAN` / `NODE`）。**不指定就默认是 `STRING`**，取节点集合时忘了传 `NODESET` 是经典错误。

## 3. Lets Start

### 3.1. Retrieve a Basic List of Elements

- **上述代码可以获取包含在根元素中的 `tutorial` 元素的列表。**
- **或者通过表达式 `//Tutorial` 去获取，但是这个表达式会获取所有 tutorial 元素，无论这些元素在文档的哪个位置。**
- **返回的 `NodeList` 通过指定 `NODESET` 作为编译指令。**
- **`NodeList` 是一个有序集合。**

> [!warning] `/Tutorial` vs `//Tutorial`（高频考点）
> | 表达式 | 含义 | 范围 |
> |---|---|---|
> | `/Tutorial` | 从**根**开始，匹配根下的直接子元素 | 仅一层 |
> | `//Tutorial` | **任意深度**的 `Tutorial` | 全文档 |
>
> `//` 是"后代轴"的简写，方便但**更慢**（要遍历全树），且容易**意外匹配到不该匹配的位置**。

> [!tip] NodeList 有序
> `NodeList` 是**有序**集合，遍历顺序 = **文档顺序**。这一点与 `JSONObject` 的无序形成鲜明对比（参见 [[JSON]] 笔记）。

### 3.2. Retrieving an Specific Node by its ID

- 按 **ID** 精确定位节点。

> [!note] 补充
> ```java
> xpath.compile("//Tutorial[@id='3']").evaluate(doc, XPathConstants.NODE);
> ```
> `@id` 表示取**属性**；`[@id='3']` 是**谓词**（predicate），用于筛选。

### 3.3. Retrieving Nodes by a Specific Tag Name

- **查找所有包含子元素 `<title>` 并且该子元素的 text 是 `name` 的 `<tutorial>` 元素。**

> [!note] 补充 · 表达式形态
> ```
> //tutorial[title='name']
> ```
> 语义：`//tutorial` 选出所有 tutorial，再用谓词 `[title='name']` 过滤——**子元素 `title` 的文本等于 `name`**。

> [!info] 谓词（predicate）速记
> | 写法 | 含义 |
> |---|---|
> | `[1]` | 第一个（**1-based**，与 Java 的 0-based 不同！） |
> | `[last()]` | 最后一个 |
> | `[@id='3']` | 属性 `id` 等于 3 |
> | `[title='name']` | 子元素 `title` 文本等于 name |
> | `[price>10]` | 子元素 `price` 大于 10 |

> [!warning] XPath 索引是 1-based
> XPath 的位置索引从 **1** 开始（`//tutorial[1]` 是第一个），而 `NodeList.item(i)` 从 **0** 开始。两者混用时极易差一位。

### 3.4. Manipulating Data in Expressions

- **由于 XML 中 date 的格式是 `dd/mm/yyyy`，但是我们想通过 `ddmmyyyy` 去查找它，因此可转换格式通过 `translate`。**

> [!note] 补充 · `translate()` 函数
> ```
> translate(string, from, to)
> ```
> 把 `string` 中出现在 `from` 里的字符，逐个替换为 `to` 中**对应位置**的字符；`to` 中**没有对应字符**的则被**删除**。
>
> 本篇用法：`translate(date, '/', '')` → 把 `25/12/2026` 变成 `25122026`，即可与 `ddmmyyyy` 形式的查询值比较。

> [!tip] 价值
> XPath 内置函数（`translate`、`substring`、`contains`、`string-length`、`normalize-space` …）让你**不用改 XML 数据**就能在**查询侧**完成格式归一。这是"数据脏但查询要准"时的低成本解法。

> [!question] 自测
> 1. XPath 解析的三步是什么？
> 2. `/Tutorial` 与 `//Tutorial` 的区别？
> 3. XPath 位置索引从几开始？与 `NodeList.item()` 是否一致？
> 4. `translate()` 三个参数各是什么含义？本篇用它解决什么问题？

---

# 篇三 Introduction to JiBX

> [!abstract] 篇三主线
> **JiBX 是一种将 XML 数据绑定到 Java 对象的工具**，相比 **JAXB** 等工具提供**可靠的性能**；它**使用绑定定义将 Java 结构与 XML 表示解耦**，因此两者可以独立演化。核心是 **绑定定义文档** + **字节码增强**。

## 1. 概述

- **JiBX 是一种将 XML 数据绑定到 Java 对象的工具。**
- **与其他常用工具（如 JAXB）相比，它提供了可靠的性能。**
- **与其他 Java XML 工具相比，JiBX 也非常灵活。**
- **它使用绑定定义将 Java 结构与 XML 表示解耦，从而可以独立地更改每个 Java 结构。**

> [!tip] 与 JAXB 的本质差异
> | 维度 | JAXB | JiBX |
> |---|---|---|
> | 映射定义 | **注解**（写在 Java 类上） | **绑定定义文档**（独立 XML 文件） |
> | 性能 | 反射为主 | **字节码增强**，性能好 |
> | 解耦 | 类与映射**耦合** | 类与映射**解耦**，可独立改 |
> | 代价 | 零构建步骤 | 需要**编译期增强**步骤 |

## 2. Components of JiBX

### 2.1. Binding Definition Document

- **JiBX 绑定编译器将一个或多个绑定定义与实际的类文件一起作为输入。**
- **它通过将绑定定义添加到类文件中，将绑定定义编译成 Java 字节码。**
- **一旦类文件通过这个已编译的绑定定义代码得到增强，它们就可以使用 jibx 运行时了。**

> [!info] 关键机制（本篇核心）
> ```
> 绑定定义(XML)  +  编译好的 .class
>        │
>        ▼   JiBX 绑定编译器
> .class 被"增强"（织入 marshal/unmarshal 字节码）
>        │
>        ▼
>   jibx 运行时可直接读写 XML
> ```
> **"增强"是编译后、运行前的一个构建步骤**——这是 JiBX 性能的来源（避免运行时反射），也是它额外的构建复杂度来源。

> [!warning] 构建顺序
> 增强必须发生在 **`.class` 生成之后、打包之前**。若构建流程里漏了这一步，运行时会报"类未被增强"的错误。

### 2.2. Tools

- **有 3 个主要 tool：**

> [!info] 三个工具对照
> | 工具 | 方向 | 作用 |
> |---|---|---|
> | **BindGen** | **Java → XML** | 从 Java 代码生成**绑定定义**和匹配的 **schema 定义** |
> | **CodeGen** | **XML → Java** | 从 XML schema 生成 **java code** 和**绑定定义** |
> | **JiBX2Wsdl** | Java → WSDL | 从 java 代码定义绑定定义并匹配一个 **WSDL** |

> [!tip] 对照 JAXB 记忆
> | 方向 | JAXB | JiBX |
> |---|---|---|
> | Schema → Java | XJC | **CodeGen** |
> | Java → Schema | Schemagen | **BindGen** |
> | Java → WSDL | （无） | **JiBX2Wsdl** |

## 3. Maven Configuration

### 3.1. Dependencies

- 引入 JiBX 运行时依赖（语料代码块在抽取中丢失）。

> [!warning] 原文信息缺失标注
> 本节依赖坐标未保留，不复原。

### 3.2. Plugins

- **为了通过 java code 生成绑定和 schema 定义，需要在 `pom.xml` 配置 `maven-jibx-plugin`。**
- **下面的配置是通过 schema 定义去生成 java code**（对应 CodeGen 方向）。

> [!note] 补充 · 两个插件目标
> | 目标 | 对应工具 | 用途 |
> |---|---|---|
> | `bindgen` | BindGen | 从 Java 生成绑定定义 + schema |
> | `codegen` | CodeGen | 从 schema 生成 Java + 绑定定义 |
>
> 此外还需 `bind`（执行字节码增强）目标，通常绑定在 `process-classes` 阶段。以上为依据语料"配置 maven-jibx-plugin"与三个工具的补充。

## 4. Binding Definitions

- **绑定定义是 JiBX 的核心。它指定了 XML 和 Java 对象之间的映射。**

### 4.1. Structure Mapping

- **Structure 映射让 XML 结构看起来像对象结构。**

> [!note] 补充
> `<structure>` 是绑定定义里最基本的映射单元：把一个 Java 对象（或其一组字段）映射到 XML 的一个结构（元素）。"看起来像对象结构"即 XML 的嵌套层次与 Java 的包含关系保持一致。

### 4.2. Collection and Array mappings

- **一种方式去映射集合。**

> [!note] 补充
> 集合/数组在绑定定义里通过 `<collection>` 声明，需要指定**元素类型**与**是否包一层父元素**。这与 XStream 的"隐式集合"（篇五第 6 节）是同一个问题的两种解法。

### 4.3. Advanced Mappings

- **Abstract mapping 可以代表多个相同类型的变量**（下面例子是 `Phone` 类型）。
- **可以定义 `extends`，用于从基础 mapping 扩展。**

> [!info] 两个高级特性
> | 特性 | 作用 |
> |---|---|
> | **abstract mapping** | 定义一个**可复用的映射模板**，多处引用（如 `Phone` 出现多次时只定义一次） |
> | **extends** | 从基础 mapping **继承并扩展**，类似类的继承 |

> [!tip] 价值
> `abstract mapping` + `extends` 让绑定定义具备**复用与继承**能力，避免大段复制粘贴。这是"绑定定义文档"作为**独立文件**相较注解的一个优势。

> [!question] 自测
> 1. JiBX 与 JAXB 在映射定义方式上的根本差异？
> 2. "字节码增强"发生在什么阶段？带来的收益与代价各是什么？
> 3. BindGen / CodeGen / JiBX2Wsdl 各自的生成方向？
> 4. abstract mapping 与 extends 各自解决什么？

---

# 篇四 Introduction To XMLUnit 2.x

> [!abstract] 篇四主线
> **XMLUnit 用于校验 XML 的内容**，当我们**确切知道 XML 应该包含什么**时特别有用，主要用于**单元测试**。核心是三件事：**比较**（`Diff` / `identical` / `similar` / `different`）、**输入**（`Input` 从各种来源取 XML）、**定制**（`DefaultNodeMatcher` + `ElementSelectors` 决定节点怎么配对，`DifferenceEvaluator` 决定差异算不算问题），外加 **XSD 校验**（`Validator`）。

## 1. 概述

- **它用于校验 XML 的内容。**
- **当我们确切知道 XML 应该包含什么时，它特别有用。**
- **因此，我们将主要在单元测试中使用 xml unit 来验证我们所拥有的是有效的 XML，它包含某些信息或者符合某种样式的文档。**

> [!tip] 一句话定位
> XMLUnit = **XML 版的 assert 库**。它的典型用法是"期望 XML（control）"与"实际 XML（test）"对比，用在返回 XML 的接口测试、生成文件的测试里。

## 2. XMLUnit Maven Setup

- 引入 XMLUnit 依赖（语料代码块在抽取中丢失）。

> [!warning] 原文信息缺失标注
> 本节依赖坐标未保留，不复原。

> [!note] 补充
> XMLUnit 2.x 的 Maven artifact 为 `org.xmlunit:xmlunit-core`（比较核心）与 `org.xmlunit:xmlunit-matchers`（Hamcrest 匹配器，测试用）。2.x 与 1.x 包名不同（`org.xmlunit` vs `org.custommonkey.xmlunit`），升级时要改 import。

## 3. Comparing XML

### 3.1. Simple Difference Examples

- **假设有两个 XML，当文档中节点的内容和顺序完全相同时，它们被认为是相同的。**
- **可以如下测试他们是否相同**（原文代码块丢失）。
- **下面的 xml 顺序不同，因此 test 会失败。**

> [!warning] 最严格的判定：**顺序敏感**
> 默认比较认为"内容与**顺序**都相同"才算相同（identical）。因此**仅仅交换了两个元素的顺序，测试就会失败**。这是初用 XMLUnit 时最常遇到的"明明内容一样却红了"。

> [!note] 补充 · 两级严格度
> | 判定 | 语义 | 顺序敏感 |
> |---|---|---|
> | **identical** | 完全一致（含顺序、空白等） | **是** |
> | **similar** | 内容一致，**顺序**可不同 | 否 |
>
> 想要"顺序不同也算通过"，就要改用 `similar` 判定（通常配合 `DefaultNodeMatcher` + `ElementSelectors.byName` 使用，见第 5 节）。

### 3.2. Detailed Difference Example

- **为了效率，在发现第一处不相同时，就会停止查找。**
- **为了查找两个 XML 所有不同的地方，可使用 `Diff` 对象。**
- **如果需要 Diff 引擎在发现第一处不同时就停止比较，需要使用 `ComparisonController`。**

> [!info] 两种比较模式
> | 目标 | 用法 | 代价 |
> |---|---|---|
> | 只想知道"是否相同"（**快速失败**） | 走 `ComparisonController`，发现第一处不同即停 | 快 |
> | 想列出**所有**差异 | 用 `Diff` 对象，遍历 `getDifferences()` | 慢（要全量比较） |

> [!tip] 实践建议
> 写断言时用**快速失败**（只要红/绿）；**排查问题**时用 `Diff` 列出全部差异——一次性看到所有不一致，比"改一处跑一次"高效得多。

## 4. Input Sources

- **可使用 `Input` 对象从不同源获取 XML 内容。**
- **下面从一个位于项目根目录的 XML 文件**（原文代码块丢失）。
- **从 Stream 获取。**
- **也可使用 `Input.from(Object)` 去处理任何有效的源。**

> [!info] 输入源清单
> | 来源 | 写法 |
> |---|---|
> | 文件（项目根目录） | `Input.fromFile("...")` |
> | 流 | `Input.fromStream(...)` |
> | 字符串 | `Input.fromString(...)` |
> | **任意有效源** | **`Input.from(Object)`**（万能入口） |

> [!tip] `Input` 的价值
> `Input` 把"XML 从哪来"**统一抽象**掉了，比较逻辑不用关心底层是文件还是流。写测试时优先用 `Input.from(Object)` 这种宽松入口。

## 5. Comparing Specific Nodes

### ① 默认匹配器的坑

- **对于相似的 XML 的比较，需要一些定制。**
- **下面的两个 XML 期望的结果是它们是相似的，但是实际上会报错。**
- **原因是使用了 XMLUnit 中的 `DefaultNodeMatcher` and `ElementSelector`。**

> [!info] 匹配机制拆解（本篇最重要的原理）
> | 角色 | 职责 |
> |---|---|
> | **`DefaultNodeMatcher`** | 在 XML 比较阶段使用：它在 **controlXML 的节点上循环**，决定 **testXML 中哪个节点**与当前 control 节点配对比较 |
> | **`ElementSelector`** | `DefaultNodeMatcher` 用它来**决定怎么匹配节点** |

- **上述代码失败是因为 XMLUnit 使用深度优先方式去遍历 XML 并通过基于文档顺序去匹配节点，因此 `<init>` 匹配上了 `<Boolean>`。**

> [!warning] 失败根因（原文明确）
> 默认行为是：**深度优先遍历 + 按文档顺序配对**。于是两个结构不同但元素数量相同的 XML 会被"**按位置强配**"——`<init>` 被拿去和 `<Boolean>` 比，自然不相似。**这不是 bug，而是默认匹配策略的必然后果。**

### ② 用自定义 NodeMatcher 修正

- **修改代码如下：当需要对一个节点比较时，使用自定义的 `DefaultNodeMatcher`，它通过 `ElementSelectors.byName` 去使用节点名称匹配节点。**

> [!note] 补充
> ```java
> Diff diff = DiffBuilder.compare(control)
>         .withTest(test)
>         .withNodeMatcher(new DefaultNodeMatcher(ElementSelectors.byName))
>         .build();
> ```

> [!tip] 从"按位置"到"按名字"
> | 匹配策略 | 依据 | 适用 |
> |---|---|---|
> | 默认（文档顺序） | **位置/顺序** | 严格 identical 比较 |
> | `ElementSelectors.byName` | **元素名** | 顺序可变的 similar 比较 |
>
> `ElementSelectors` 还提供 `byNameAndText`、`byNameAndAttributes` 等组合选择器，可逐层指定匹配依据。

## 6. Custom DifferenceEvaluator

### ① DifferenceEvaluator 的作用

- **`DifferenceEvaluator` 用于确定比较结果，它用于决定两个 XML 是 identical, similar or different。**
- **假设如下两个 XML**（原文示例丢失）。
- **它们被认为是不同的，因为 `attr` 属性值不同。**

> [!info] 三档结论
> | 结论 | 含义 |
> |---|---|
> | **IDENTICAL** | 完全一致 |
> | **SIMILAR** | 有差异但可接受（顺序、可忽略属性） |
> | **DIFFERENT** | 有实质差异 → 断言失败 |

### ② 忽略指定差异

- **如果不在乎 `attr`，可通过修改 `DifferenceEvaluator` 去忽略它。**
- **之后使用该定制的 `DifferenceEvaluator`。**

> [!note] 补充 · 用法示意
> ```java
> DifferenceEvaluator evaluator = (comparison, outcome) -> {
>     if (comparison.getType() == ComparisonType.ATTR_NAME_LOOKUP
>             || "attr".equals(comparison.getControlDetails().getTarget().getNodeName())) {
>         return ComparisonResult.SIMILAR;   // 降级为"可接受的差异"
>     }
>     return outcome;
> };
> Diff diff = DiffBuilder.compare(control).withTest(test)
>         .withDifferenceEvaluator(evaluator)
>         .build();
> ```

> [!tip] 三种定制手段的分工（本篇骨架）
> | 定制点 | 解决什么 | 本篇章节 |
> |---|---|---|
> | `ComparisonController` | **要不要提前停** | 3.2 |
> | `DefaultNodeMatcher` + `ElementSelectors` | **节点怎么配对** | 5 |
> | `DifferenceEvaluator` | **差异算不算问题** | 6 |
>
> 记忆：**先配对，再判定；要不要早停是效率开关。**

## 7. Validation

### ① 创建 Validator

- 创建 `Validator`（基于 XSD/DTD 的**结构校验**）。

> [!note] 补充
> ```java
> Validator validator = Validator.forLanguage(Languages.W3C_XML_SCHEMA_NS_URI)
>         .fromInput(Input.fromFile("schema.xsd"));
> ```

### ② 校验

- 执行校验。

> [!note] 补充
> ```java
> ValidationResult result = validator.validateInstance(Input.from(xml));
> assertTrue(result.isValid());
> ```

> [!warning] 两种"校验"别混
> | 类型 | 本篇位置 | 比什么 |
> |---|---|---|
> | **XML 对比** | 3 / 5 / 6 | 两份 XML **互相**比 |
> | **Schema 校验** | 7 | 一份 XML **对照 XSD** 比 |
>
> 前者答"**跟预期一样吗**"，后者答"**合不合法**"。

## 8. XPath

- XMLUnit 支持用 **XPath** 定位后比较（见篇二的 **XPath** 表达式）。

> [!note] 补充
> ```java
> Diff diff = DiffBuilder.compare(control).withTest(test)
>         .withComparisonController(ComparisonControllers.Default)
>         .build();
> // 或用 XPath 先抽取节点再比较
> ```
> 语料本节仅给出标题"XPath"，未展开；上例为补充示意。

> [!warning] 原文信息缺失标注
> 篇四第 8 节（XPath）**只有标题，无正文**，不复原内容。

> [!question] 自测
> 1. XMLUnit 默认的"相同"判定是否顺序敏感？想忽略顺序该怎么做？
> 2. 想要"快速失败"与"列出全部差异"分别用什么？
> 3. `DefaultNodeMatcher` 与 `ElementSelector` 各自负责什么？默认失败的根因是什么？
> 4. `ElementSelectors.byName` 改变了什么？
> 5. `DifferenceEvaluator` 的三档结论是什么？
> 6. 第 7 节的 Validator 与前面的比较，性质上有何不同？

---

# 篇五 XStream User Guide: Converting Objects to XML

> [!abstract] 篇五主线
> XStream 是一个极简的"对象 ⇄ XML"库：本篇讲**对象 → XML** 方向的定制手段——**alias**（类别名 / 字段别名 / 默认别名）、**隐式集合**、**converter**（改默认 / 自定义 / 单值）、**忽略字段**、**把字段变成属性**，以及并发注意事项。

> [!warning] 原文编号跳跃
> 原文**直接从 `2.` 开始，缺第 1 节**（推测为 Overview/Introduction）。本笔记保留原编号。

## 2. Features

- **使用 XStream 的优势：**

> [!info] 四大优势（原文条目）
> | 优势 | 说明 |
> |---|---|
> | **产生非常干净的 XML** | 输出简洁、无冗余命名空间 |
> | **定制 XML 输出格式** | alias / converter / 属性 / 忽略字段（本篇主题） |
> | **XStream 是线程安全的** | 但有前提，见第 10 节 |
> | **异常处理中提供非常清晰的错误消息** | 排错友好 |

## 3. Project Setup

- 引入 XStream 依赖（语料代码块在抽取中丢失）。

> [!warning] 原文信息缺失标注
> 本节依赖坐标未保留，不复原。

> [!note] 补充
> XStream 的 Maven artifact 为 `com.thoughtworks.xstream:xstream`。若使用 `XppDriver`（默认驱动），还需 `xpp3` 依赖；用 `DomDriver` / `StaxDriver` 则可省掉它。

## 4. Basic Usage

- **`XStream` 类是一个 Façade API。**
- **它可以被多线程使用，除非在使用注释处理时。**

> [!tip] 门面（Façade）
> 一切操作都从 `XStream` 一个入口出发：`toXML(obj)` / `fromXML(xml)` / `alias(...)` / `registerConverter(...)`。学习成本极低，这是 XStream 相对 **JAXB** 的最大吸引力。

### 4.1. Drivers

- **许多驱动可以被使用：`DomDriver`, `StaxDriver`, `XppDriver` 等。**
- **这些驱动程序具有不同的性能和资源使用特性。**
- **默认使用 XPP3 driver，可更改。**

> [!info] 驱动对照
> | 驱动 | 底层 | 特点 |
> |---|---|---|
> | **XPP3**（默认） | XML Pull Parser | **性能最好**，需额外依赖 |
> | `DomDriver` | DOM | 零额外依赖（JDK 自带），内存占用高 |
> | `StaxDriver` | StAX（JDK 6+） | 流式，平衡选择 |

> [!note] 补充
> ```java
> XStream xstream = new XStream(new DomDriver());   // 换驱动
> ```

> [!warning] 安全提醒
> XStream 历史上反序列化相关的安全公告较多（默认允许反序列化任意类型会形成 RCE 风险）。**生产环境务必通过 `XStream#allowTypesByWildcard(...)` 等方式设置安全白名单**，不要反序列化不可信输入。

### 4.2. Generating XML

- 生成 XML：`xstream.toXML(obj)`（原文代码块在抽取中丢失）。

> [!note] 补充
> ```java
> XStream xstream = new XStream();
> String xml = xstream.toXML(customer);
> ```
> 默认输出的元素名是**类的全限定名**（这正是要用 alias 的原因，见第 5 节）。

## 5. Aliases

- **Alias 是我们希望用于元素的名称，而不是使用默认名称。**

### 5.1. Class Aliases

- **Alias 既可通过编程方式设置，也可通过注解方式设置。**
- **在 `Customer` 类上加入（注解）。**
- **之后需要配置使用注解。**
- **或者使用编程方式设置。**
- 转换为 XML 的结果（原文输出示例在抽取中丢失）。

> [!info] 两种方式对照
> | 方式 | 写法 | 前提 |
> |---|---|---|
> | **注解** | 类上加 `@XStreamAlias("customer")` | **必须调用 `xstream.processAnnotations(Customer.class)`**（或 `autodetectAnnotations(true)`） |
> | **编程** | `xstream.alias("customer", Customer.class)` | 无需额外配置 |

> [!warning] 最容易漏的一步
> 加了 `@XStreamAlias` 却**没调用 `processAnnotations`**，注解**完全不生效**——这是 XStream 新手最常见的"alias 没起作用"原因。

### 5.2. Field Aliases

- **可以为 Field 增加 alias 通过使用同样注解。**
- **或者使用编程方式。**
- **第三个参数是需要使用 alias 的属性名称。**
- 转换的 xml 为（原文输出示例丢失）。

> [!note] 补充
> ```java
> xstream.aliasField("fn", Customer.class, "firstName");
> //        别名 ──┘        所属类 ──┘       字段名 ──┘
> ```

> [!info] 三参数记忆
> `aliasField(别名, 类, 字段名)` —— **第三个参数是"原来的字段名"**，不是新名。顺序记错会直接报错或静默无效。

### 5.3. Default Aliases

- **有一些默认的 class 级别的 alias 已经提前注册。**

> [!note] 补充
> XStream 为常用类型（`String`、`Integer`、`Date`、`List`、`Map` …）预注册了简短别名，因此这些类型出现在 XML 中时不会带全限定包名。需要完整列表时可直接遍历 `xstream.getMapper()` 或查看官方文档。语料未列具体条目，不复原。

## 6. Collections

- **假设需要忽略父元素 `<contactDetailsList>` 只保留子元素 `<ContactDetails>`，需要做如下改动。**

> [!note] 补充 · 隐式集合（implicit collection）
> ```java
> xstream.addImplicitCollection(Customer.class, "contactDetailsList");
> ```
> 效果：输出中**不再有**包裹用的 `<contactDetailsList>`，其子元素 `<ContactDetails>` **直接平铺**在父元素下。

> [!tip] 有包裹 vs 隐式
> | 形态 | XML | 配置 |
> |---|---|---|
> | 默认（有包裹元素） | `<contactDetailsList><ContactDetails/>...</contactDetailsList>` | 无 |
> | **隐式集合** | `<ContactDetails/>...`（平铺） | `addImplicitCollection(...)` |
>
> 与 JiBX 的 collection mapping（篇三 4.2）是同一问题的两种解法。

## 7. Converters

- **XStream 使用一组默认 converter 去提供数据到 XML 和 XML 到数据之间的转换策略。**
- **可修改默认 converter 或者注册一个自己的 converter。**

### 7.1. Modifying an Existing Converter

- **假设对象 `<dob>` 中日期格式不满意，可修改为日期提供的默认的 Converter。**

> [!note] 补充
> ```java
> xstream.registerConverter(new DateConverter("yyyy-MM-dd", new String[0]));
> ```
> 即：**用一个新的日期 Converter 覆盖默认的日期 Converter**，从而统一 `<dob>` 的输出格式。

### 7.2. Custom Converters

- **可创建一个自定义 Converters 完成同样事情。**
- **也可实现 `SingleValueConverter` 接口，用于将对象转换为字符串。**

> [!info] 两种自定义 Converter
> | 接口 | 适用 | 输出形态 |
> |---|---|---|
> | **`Converter`** | 完整控制：可产出**带子元素/属性**的结构 | `<obj><a>..</a></obj>` |
> | **`SingleValueConverter`** | 只需把对象变成**一个字符串** | `<obj>字符串</obj>` |

> [!tip] 选型
> 只要"变成一段文本"（如 `Money` → `"12.34 USD"`）用 **`SingleValueConverter`**，代码量小得多；需要复杂结构才上完整的 `Converter`。

## 8. Omitting Fields

- **可以通过注解忽略 field。**
- **或通过编程方式。**
- **生成的 xml 中没有 `firstName`。**

> [!note] 补充
> ```java
> // 注解方式
> @XStreamOmitField
> private String firstName;
>
> // 编程方式
> xstream.omitField(Customer.class, "firstName");
> ```

> [!info] 与 JAXB 对照
> | 库 | 忽略字段的写法 |
> |---|---|
> | XStream | `@XStreamOmitField` / `omitField(...)` |
> | JAXB | `@XmlTransient` |
> | FastJson | `@JSONField(serialize = false)` |

## 9. Attribute Fields

- **可以将 Field 作为一个元素的属性而不是直接作为元素本身。**

> [!note] 补充
> ```java
> xstream.useAttributeFor(Customer.class, "contactType");
> // 输出：<customer contactType="..."> 而不是 <contactType>...</contactType>
> ```

> [!tip] 元素 vs 属性
> | 形态 | 写法 | 适用 |
> |---|---|---|
> | **元素** | `<contactType>X</contactType>` | 默认 |
> | **属性** | `<customer contactType="X">` | `useAttributeFor(...)` |
>
> 一般经验：**数据用元素，元数据（id、type、version）用属性**。

## 10. Concurrency

- **`XStream` 是线程安全的。**
- **但如果使用注解方式，最好对每个线程使用单独的 `XStream` 实例。**

> [!warning] 本篇最容易被忽略的一条
> 第 2 节说"线程安全"，第 10 节补了**前提条件**：**用了注解（annotation）处理时，建议每线程一个实例**。因为注解处理涉及对 `XStream` 内部映射状态的修改，并发处理会产生竞态。
> 结论：**全局单例只在"不用注解"时安全；用了注解就 `ThreadLocal` 或每次新建。**

> [!question] 自测
> 1. XStream 默认使用哪个 driver？换驱动有什么意义？
> 2. 注解式 alias 需要额外做什么配置才生效？
> 3. `aliasField` 的第三个参数是什么？
> 4. 隐式集合解决什么问题？
> 5. `Converter` 与 `SingleValueConverter` 如何选？
> 6. 用了注解后线程安全方面要注意什么？

---

# 篇六 XStream User Guide: Converting XML to Objects

> [!abstract] 篇六主线
> 反序列化方向：**XML → 对象**。核心仍是 `alias` 对齐（类名 / 字段名与 XML 元素名不一致时必须显式配置），外加**隐式集合**、**忽略未知字段**、**属性字段**三处定制。

> [!warning] 原文编号跳跃
> 原文**直接从 `2.` 开始，缺第 1 节**。本笔记保留原编号。

## 2. Deserialize an Object from XML

- **假设有如下 XML**（原文示例丢失）。
- **需要将其转换为如下 Bean**（原文示例丢失）。
- **XML 可以以任何形式输入，如文件、输入流、Reader、字符串等。**

> [!info] 输入形态不限
> | 来源 | 说明 |
> |---|---|
> | 文件 | `new File(...)` |
> | 输入流 | `InputStream` |
> | Reader | `Reader` |
> | 字符串 | `String` |
>
> `fromXML(...)` 对这些来源**一视同仁**——这与篇四 XMLUnit 用 `Input` 统一输入源是同一个设计思路。

> [!note] 补充
> ```java
> XStream xstream = new XStream();
> Customer c = (Customer) xstream.fromXML(xml);
> ```

## 3. Aliases

- **上述 XML 中元素都有全名，因此 XStream 无需配置即可转换为 `Customer`。**
- **但是 XML 有时候会使用一些别名，此时需要额外配置。**

> [!tip] 关键判断
> **XML 元素名 = 类的全限定名**时，XStream **零配置**即可反序列化；一旦 XML 用了**别名**，就必须在反序列化前 `alias` 上，否则报 `UnknownFieldException` / `CannotResolveClassException`。

### 3.1. Class Aliases

- 类级别别名（与篇五 5.1 同配置，方向相反）。

> [!note] 补充
> ```java
> xstream.alias("customer", Customer.class);
> Customer c = (Customer) xstream.fromXML(xml);
> ```

### 3.2. Field Aliases

- **假设 XML 为**（原文示例丢失）。
- **需要定义 `<fn>` 元素对应 `Cusomter` 中哪个变量。**

> [!warning] 原文笔误标注
> 原文中的 `Cusomter` 应为 `Customer`（本篇多处出现该拼写，一并标注）。

> [!note] 补充
> ```java
> xstream.aliasField("fn", Customer.class, "firstName"); // XML 的 <fn> -> Java 的 firstName
> ```

> [!warning] 方向别搞反
> `aliasField(别名, 类, 字段名)` 中：
> - **第一个参数 = XML 里的名字**（`fn`）；
> - **第三个参数 = Java 里的字段名**（`firstName`）。
> 序列化与反序列化用的是**同一份配置**，因此**不需要**为两个方向各配一遍。

## 4. Implicit Collections

- **希望将 `<ContactDetails>` 元素 load 到 `List<ContactDetails>` 列表中。**

> [!note] 补充
> ```java
> xstream.addImplicitCollection(Customer.class, "contactDetailsList");
> ```
> 与篇五第 6 节**同一份配置**：序列化时"去掉包裹元素"，反序列化时"把平铺的同名元素收集进 List"。

> [!tip] 对称之美
> XStream 的 alias / 隐式集合配置是**双向对称**的：一份配置同时服务 `toXML` 与 `fromXML`。这是它相对"注解分散在各处"的方案的一个便利之处。

## 5. Ignore Fields

- **如果直接反序列化该 XML，会抛出 `UnknownFieldException` 异常。**
- **因为对应的 `Customer` 中没有 `fullName` 属性。**
- **为了忽略没有和元素 `<fullName>` 对应的变量导致的异常，使用…**

> [!note] 补充
> ```java
> xstream.ignoreUnknownElements();              // 忽略所有未知元素
> // 或只忽略指定元素
> xstream.ignoreUnknownElements("fullName");
> ```

> [!warning] 原文笔误标注
> 原文"忽略没有和元素 `<fullName>` 对应的**变量**导致的异常"——实际是 **XML 中的元素在 Java 类中找不到对应字段**（方向是 XML → Java 找不着），表述应为"元素"。

> [!tip] 兼容性实践
> **对外接口演进时强烈建议开启 `ignoreUnknownElements()`**：对方新增了字段，老版本的服务不至于直接抛异常。这是 XML/JSON 反序列化**向后兼容**的标准做法。

## 6. Attribute Fields

- **希望反序列化 `contactType` 属性到 `Customer` 类的一个变量。**

> [!note] 补充
> ```java
> xstream.useAttributeFor(Customer.class, "contactType");
> xstream.aliasAttribute(Customer.class, "contactType", "type"); // 可选：属性名再映射一次
> ```
> 与篇五第 9 节**同一份配置**：告诉 XStream 这个字段在 XML 中是**属性**形态。

> [!question] 自测
> 1. 什么情况下 XStream 可以**零配置**反序列化？
> 2. `aliasField` 三个参数在反序列化方向分别代表什么？
> 3. 遇到 `UnknownFieldException` 该怎么处理？为什么要这么做？
> 4. 隐式集合与属性字段的配置，序列化和反序列化需要各配一遍吗？

---

## 核心 API 速查表（跨篇汇总）

> [!note] 补充（汇总自本笔记 6 篇内容，便于横向复习）
> | 篇 | 场景 | 调用 |
> |---|---|---|
> | JAXB | Java → XML | `Marshaller#marshal`；格式化用 `Marshaller.JAXB_FORMATTED_OUTPUT` |
> | JAXB | XML → Java | `Unmarshaller#unmarshal` |
> | JAXB | 复杂类型 | `XmlAdapter<XmlType, JavaType>` + `@XmlJavaTypeAdapter` |
> | JAXB | 生成 | XJC（XSD→Java）/ Schemagen（Java→XSD） |
> | XPath | 解析 | `DocumentBuilderFactory` → `XPathFactory` → `compile()` + `evaluate(doc, XPathConstants.NODESET)` |
> | XPath | 表达式 | `/a`（根下）、`//a`（全文档）、`[@id='1']`（谓词属性）、`[title='x']`（谓词子元素）、`translate(s,from,to)` |
> | JiBX | 工具 | `BindGen`（Java→schema）、`CodeGen`（schema→Java）、`JiBX2Wsdl`（Java→WSDL） |
> | JiBX | 机制 | 绑定定义 + **字节码增强**（编译后、打包前） |
> | XMLUnit | 比较 | `DiffBuilder.compare(control).withTest(test)` |
> | XMLUnit | 输入 | `Input.fromFile/fromStream/fromString/from(Object)` |
> | XMLUnit | 节点配对 | `new DefaultNodeMatcher(ElementSelectors.byName)` |
> | XMLUnit | 差异判定 | `DifferenceEvaluator` → `IDENTICAL / SIMILAR / DIFFERENT` |
> | XMLUnit | 早停 | `ComparisonController` |
> | XMLUnit | 校验 | `Validator` + `validateInstance` |
> | XStream | 出入 | `xstream.toXML(obj)` / `xstream.fromXML(xml)` |
> | XStream | 别名 | `alias(name, Class)` / `aliasField(别名, 类, 字段名)` / `@XStreamAlias` + `processAnnotations` |
> | XStream | 集合 | `addImplicitCollection(类, 字段名)` |
> | XStream | 转换 | `registerConverter(...)` / `SingleValueConverter` |
> | XStream | 忽略/属性 | `omitField` / `@XStreamOmitField`；`useAttributeFor` |
> | XStream | 兼容 | `ignoreUnknownElements()` |

## 与同类方案对比

> [!note] 补充（用于建立知识坐标）
> | 维度 | JAXB | XStream | JiBX | org.json / XMLUnit |
> |---|---|---|---|---|
> | 定位 | **官方标准**绑定 | 极简第三方绑定 | **高性能**绑定 | 手工模型 / 测试断言 |
> | 映射定义 | **注解** | 注解 + 编程 API | **独立绑定定义文档** | 无（手工） |
> | 性能 | 中（反射） | 中 | **高（字节码增强）** | — |
> | 学习成本 | 中高 | **低**（Façade） | 高（多一个构建步骤） | 低 |
> | 与类耦合 | 耦合 | 耦合 | **解耦** | 不映射 |
> | 适用 | 企业/契约优先 | 快速、内部数据 | 性能敏感 | 结构不定 / 测试 |

> [!tip] 一句话选型
> - 要**标准 + 契约（XSD）** → **JAXB**；
> - 要**快、简单、输出干净** → **XStream**；
> - 要**极致性能 + 映射解耦** → **JiBX**；
> - 只是**在 XML 里找东西** → **XPath**；
> - 只是**测试里断言 XML** → **XMLUnit 2**。

## 复习检查清单

> [!tip] 自检清单
> - [ ] 能说出本笔记 6 篇各自解决 XML 的哪类问题
> - [ ] 知道 JAXB 默认编码是 UTF-8、默认输出无缩进，格式化属性怎么写
> - [ ] 知道 `XmlAdapter<ValueType, BoundType>` 两个泛型分别对应哪一侧
> - [ ] 能区分 XJC（XSD→Java）与 Schemagen（Java→XSD）
> - [ ] 知道 XJC 默认的 XSD 目录与生成类输出目录
> - [ ] 知道 XPath 解析三步：`DocumentBuilderFactory` → `XPath` → `compile` + `evaluate`
> - [ ] 能区分 `/Tutorial` 与 `//Tutorial`
> - [ ] 知道 XPath 位置索引是 **1-based**，与 `NodeList.item()` 不同
> - [ ] 知道 `translate(s, from, to)` 的三个参数含义
> - [ ] 知道 JiBX 用**绑定定义**解耦类与 XML，靠**字节码增强**提升性能
> - [ ] 能说出 BindGen / CodeGen / JiBX2Wsdl 的方向
> - [ ] 知道 XMLUnit 默认相同判定**顺序敏感**
> - [ ] 知道"快速失败"与"列出全部差异"分别用什么
> - [ ] 理解 `DefaultNodeMatcher` + `ElementSelector` 默认失败的根因（按文档顺序强配）
> - [ ] 知道 `ElementSelectors.byName` 的作用
> - [ ] 知道 `DifferenceEvaluator` 的三档结论
> - [ ] 能区分 XMLUnit 的"XML 互相比"与"对照 XSD 校验"
> - [ ] 知道 XStream 默认 driver 是 XPP3，可换 DomDriver/StaxDriver
> - [ ] 知道注解式 alias 必须调用 `processAnnotations` 才生效
> - [ ] 知道 `aliasField(别名, 类, 字段名)` 三个参数的含义
> - [ ] 知道隐式集合 `addImplicitCollection` 的作用（去掉包裹元素）
> - [ ] 能区分 `Converter` 与 `SingleValueConverter`
> - [ ] 知道 XStream 用了注解后线程安全的前提（每线程一个实例）
> - [ ] 知道反序列化遇 `UnknownFieldException` 用什么方法解决、为什么值得开

> [!warning] 本篇原文编号异常总表（保留未改）
> | 篇 | 异常 | 处理 |
> |---|---|---|
> | 篇一 JAXB | `1.` 后直接 `3.`，**缺第 2 节** | 保留并标注 |
> | 篇二 XPath | 编号完整（1 → 3.4） | 正常 |
> | 篇三 JiBX | 编号完整（1 → 4.3） | 正常 |
> | 篇四 XMLUnit | 编号完整（1 → 8），但第 8 节仅有标题 | 标注内容缺失 |
> | 篇五 XStream→XML | 从 `2.` 开始，**缺第 1 节** | 保留并标注 |
> | 篇六 XStream XML→对象 | 从 `2.` 开始，**缺第 1 节** | 保留并标注 |

> [!warning] 本篇原文笔误总表（原样保留并在正文标注）
> 篇一 "**Adatper**"（Adapter）；篇六多处 "**Cusomter**"（Customer）；篇六"忽略没有和元素对应的**变量**"（应为"元素"）。

> [!warning] 语料抽取缺失标注
> 篇一 3（注解清单与代码）、4、5、6（Adapter 代码）、7.1（全局绑定示例）；篇二 2、3.1、3.2、3.3、3.4（示例代码与 XML）；篇三 3.1、3.2、4.1、4.2、4.3（配置与绑定定义示例）；篇四 2、3.1、3.2、4、5、6、7、8（依赖、代码、示例 XML）；篇五 3、4.2、5.1、5.2、5.3、6、7.1、7.2、8、9（依赖与示例代码）；篇六 2、3、3.1、3.2、4、5、6（示例 XML 与 Bean）——以上**代码块/示例在语料抽取中丢失**，本笔记只按描述给出**补充示意图**并统一标注，不作原文复原。

## 相关笔记

- [[JSON]] —— 与 XML 并列的数据交换格式，含 JSON Pointer 寻址
- [[javaee7]] —— JAXB / JSON-P / JSON-B 所属的 Java EE 容器生态
- [[A Guide to JUnit 5]] —— XMLUnit 2 的主要使用场景（单元测试）
- [[Java Bean Validation]] —— 与 XSD 校验互补的 Bean 级校验
- [[Apache POI]] —— 另一类"XML 底层"格式（OOXML）的处理
- [[ASM]] —— JiBX 字节码增强所依赖的同类技术
- [[REST API]] —— XML 与 JSON 的主要应用层

