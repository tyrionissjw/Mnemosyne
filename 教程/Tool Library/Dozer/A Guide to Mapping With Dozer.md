---
title: "A Guide to Mapping With Dozer"
source: "a7ee609a92fe5943.txt"
author: ""
tags:
  - Java/对象映射
  - Bean映射
  - 工具类库
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 877
---

# A Guide to Mapping With Dozer

> [!abstract] 全文主线
> 一篇 Dozer 对象映射指南，从"是什么"一路讲到四种定制方式：
> **① `1.` Java Bean 到 Java Bean 的 mapper**，**递归**逐属性拷贝，支持**自动类型转换**与 **XML 定制** → **② `2.` 简单示例**（**必须有默认构造函数**，因为 Dozer 用**反射**；全局 mapper；两种 map 方式）→ **③ `3.` Maven 配置** → **④ `4.` 类型转换示例** → **⑤ `5.` XML 定制映射**（属性名不同时；同名属性无需重复指定；放 classpath；多个 xml；不在 classpath 时的加载）→ **⑥ `6.` wildcard**（默认 `true` 全映射；`false` 只映射显式定义的）→ **⑦ `7.` 注解定制**（`@Mapping`，**双向**）→ **⑧ `8.` API 定制**（也是双向；默认未定义的同名属性自动映射；可排除属性）→ **⑨ `9.` 自定义转换器**。
> 一句话记忆：**Dozer 的核心是"同名自动映射 + 自动类型转换"，差异部分用 XML / 注解 / API / Converter 四种方式补；映射关系是双向的。**

> [!info] 原文结构说明
> 语料保留了全部编号（`1 / 2 / 3 / 4 / 5 / 6 / 7 / 8 / 9`）与要点文字，**示例代码与 XML 在抽取中丢失**。
> 本笔记**逐节展开、不合并编号**；代码按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论（需要默认构造函数、反射、wildcard 默认 true、双向）原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | Bean→Bean mapper；**递归**逐属性拷贝；支持**自动类型转换**与 XML 定制 |
| 2 | Simple Example | 需**默认构造函数**（反射）；全局 mapper；两种 map 方式 |
| 3 | Maven Setup | 引入 `dozer-core` |
| 4 | Data Conversion Example | 类型不同时**自动转换** |
| 5 | Basic Custom Mappings Via XML | 属性名不同用 XML；同名不用写；放 classpath；可多个；不在 classpath 时指定加载 |
| 6 | Wildcards and Further XML Customization | `wildcard=true`（默认）全映射；`false` 只映射显式定义 |
| 7 | Custom Mapping Via Annotations | `@Mapping` 加在 source 的 **getter** 上；**双向** |
| 8 | Custom API Mapping | API 定义，同样**双向**；可排除属性 |
| 9 | Custom Converters | 自定义类型转换器 |

---

### 1 概述

> [!note] 原文要点（原样保留，逐条）
> **Dozer 是一个 Java Bean 到 Java Bean 的 mapper，它递归拷贝数据从一个对象到另一个，一个属性接另一个属性。**
> **它不仅支持 Java bean 属性之间的映射，也支持自动类型转换。**
> **它也支持通过 xml 定制化转换。**

| 要素 | 说明 |
|---|---|
| 定位 | **Java Bean 到 Java Bean 的 mapper** |
| 拷贝方式 | **递归（recursively）**拷贝数据，**一个属性接一个属性** |
| 能力 ① | **Java bean 属性之间的映射** |
| 能力 ② | **自动类型转换（automatic type conversion）** |
| 能力 ③ | **通过 XML 定制化转换** |

**"递归"是什么意思**（展开）：

| 层次 | 行为 |
|---|---|
| 简单属性 | `String` → `String` 直接拷贝 |
| 类型不同 | 自动转换（如 `String "123"` → `int 123`） |
| **复杂属性（嵌套对象）** | **递归**进入嵌套对象，继续逐属性映射（而不是整体赋值或忽略） |
| 集合 | 逐元素映射（元素类型不同也会递归转换） |

> [!note] 核心考点
> Dozer 的三个能力中，**"自动类型转换"** 与 **"递归"** 是它相对手工 `BeanUtils.copyProperties` 的主要优势——后者不处理嵌套对象与类型转换。

> [!tip] 典型场景
> **DTO / Entity 互转**：Controller 层用 DTO，持久层用 Entity，中间用 Dozer 转换——避免手写几十行 `setXxx(getXxx())`。

---

### 2 Simple Example

> [!note] 原文要点（原样保留，逐条）
> **源和目标 Java Bean，需要保证包含默认的构造函数，因为 Dozer 使用反射。**
> **创建一个全局的 mapper。**
> **进行 map。**
> **另一种方式进行 map。**

#### ① Bean 的前提条件

> [!warning] 易错点（原文明确，必考）
> **源和目标 Java Bean 都必须包含默认的构造函数（无参构造）。**
> **原因：Dozer 使用反射**——它需要 `Class.newInstance()`（或反射调用无参构造）来创建目标对象；没有无参构造就**无法实例化目标**，直接抛异常。

```java
// 补充：源与目标 Bean（都必须有无参构造）
public class Source {
    private String name;
    private int age;
    public Source() {}                 // ← 必须有
    // getters / setters
}

public class Dest {
    private String name;
    private int age;
    public Dest() {}                   // ← 必须有
    // getters / setters
}
```

#### ② 创建全局 mapper

```java
// 补充：创建一个全局的 mapper
DozerBeanMapper mapper = new DozerBeanMapper();
// 现代写法：Mapper mapper = DozerBeanMapperBuilder.buildDefault();
```

> [!note] 核心考点
> **`DozerBeanMapper` 是线程安全的，且构建成本高**（要解析映射配置）→ **应作为全局单例复用**，不要每次转换都 new。

#### ③ 进行 map（方式一）

```java
// 补充：方式一 —— 先 new 目标对象，再 map 进去
Dest dest = new Dest();
mapper.map(source, dest);        // 把 source 的数据映射到已存在的 dest
```

#### ④ 另一种方式进行 map（方式二）

```java
// 补充：方式二 —— 由 Dozer 直接创建并返回目标对象
Dest dest = mapper.map(source, Dest.class);   // 目标对象由 Dozer 反射创建
```

| 方式 | 写法 | 适用场景 |
|---|---|---|
| 方式一 | `mapper.map(source, destObject)` | 目标对象**已存在**（如要更新已有实体） |
| 方式二 | **`mapper.map(source, Dest.class)`** | 需要**新建**目标对象（最常见） |

> [!warning] 易错点
> 方式二依赖**无参构造**——没有它就抛异常（回到 ① 的前提）。
> 另外：方式一**只覆盖**有对应属性的字段，目标对象原有的其他字段**保持不变**（适合做"部分更新"）。

---

### 3 Maven Setup

> [!info] 说明
> 原文仅有 `3. Maven Setup` 标题（依赖文本丢失）。以下为复习用补全。

> [!note] 补充：Maven 坐标
> ```xml
> <dependency>
>     <groupId>net.sf.dozer</groupId>
>     <artifactId>dozer</artifactId>
>     <version>5.5.1</version>
> </dependency>
> ```
> 较新版本（Dozer 6.x）坐标为：
> ```xml
> <dependency>
>     <groupId>com.github.dozermapper</groupId>
>     <artifactId>dozer-core</artifactId>
>     <version>6.5.0</version>
> </dependency>
> ```
> | 版本 | groupId | 说明 |
> |---|---|---|
> | 5.x | `net.sf.dozer` | 老坐标（SourceForge 时代） |
> | **6.x** | **`com.github.dozermapper`** | 迁移到 GitHub 后的新坐标，`artifactId` 变为 `dozer-core` |

> [!warning] 易错点
> groupId 在 6.x 时**整体变更**（`net.sf.dozer` → `com.github.dozermapper`），照抄老教程的 5.x 坐标在新项目中找不到依赖。
> 另：Dozer 依赖 **SLF4J**，需保证 logging 后端存在，否则启动有警告。

---

### 4 Data Conversion Example

> [!note] 原文要点（原样保留）
> **如果映射的 java bean 属性类型不同，可以自动执行类型转换。**
> **映射**（代码在抽取中丢失）

```java
// 补充：属性类型不同的自动转换
public class Source {
    private String age = "30";       // String
    private String price = "19.99";  // String
}

public class Dest {
    private int age;                 // int
    private double price;            // double
}

// 映射：Dozer 自动把 "30" 转成 30，"19.99" 转成 19.99
Dest dest = mapper.map(source, Dest.class);
```

| 源类型 | 目标类型 | 是否自动 |
|---|---|---|
| `String "30"` | `int 30` | ✅ |
| `String "19.99"` | `double` | ✅ |
| `int` | `String` | ✅ |
| `String "2020-01-01"` | `Date` | ✅（有内置日期转换器，格式可配） |
| `String` | `BigDecimal` | ✅ |
| 枚举 | `String` / 反向 | ✅ |
| 自定义类型互转 | — | ❌ 需 **Custom Converter**（见第 9 节） |

> [!note] 核心考点
> **自动类型转换**建立在"目标属性能被 Dozer 内置转换器处理"的前提上。
> 转换失败时（如 `"abc"` → `int`）会抛 `MappingException`——**不会静默置 0**，这点是好的（错误早暴露）。

> [!warning] 易错点
> **日期格式**是转换失败的重灾区：源字符串格式与 Dozer 默认格式不符会抛异常。需要在 XML/配置里指定 `date-format`，或写自定义 Converter。

---

### 5 Basic Custom Mappings Via XML

> [!note] 原文要点（原样保留，逐条）
> **假设 java bean 之间的属性名不同，此时使用在 XML 中的定制映射。**
> **`dozer_mapping.xml`：**
> **属性名相同的不需要在 xml 中再次指定，如 `age`。将该 xml 放在 classpath 上。**
> **运行。**
> **Dozer 可接收许多定制 xml，决定何时使用。**
> **假设 xml 不在 classpath 上，也可以如下加载。**

```xml
<!-- 补充：dozer_mapping.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<mappings xmlns="http://dozer.sourceforge.net"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://dozer.sourceforge.net
          http://dozer.sourceforge.net/schema/beanmapping.xsd">

    <mapping>
        <class-a>com.example.Source</class-a>
        <class-b>com.example.Dest</class-b>

        <!-- 属性名不同 → 显式指定 -->
        <field>
            <a>fullName</a>          <!-- source 的属性 -->
            <b>name</b>              <!-- dest 的属性 -->
        </field>

        <!-- 属性名相同（如 age）→ 不需要在 xml 中再次指定 -->
    </mapping>
</mappings>
```

| 要点 | 说明 |
|---|---|
| 何时用 XML | **Java bean 之间的属性名不同时** |
| 文件 | **`dozer_mapping.xml`** |
| 同名属性 | **不需要在 xml 中再次指定**（原文举例：`age`） |
| 放置位置 | **放在 classpath 上**（Dozer 会自动发现 `dozer_mapping.xml`） |
| 多个文件 | **Dozer 可接收许多定制 xml**，由配置**决定何时使用** |
| 不在 classpath 时 | **也可以如下加载**（见下） |

**多种加载方式**：

```java
// 补充：① XML 在 classpath 上 —— Dozer 自动加载（默认约定文件名）
Mapper mapper = DozerBeanMapperBuilder.buildDefault();

// 补充：② 显式指定 classpath 中的多个 xml
Mapper mapper = DozerBeanMapperBuilder.create()
        .withMappingFiles("dozer_mapping.xml", "another_mapping.xml")
        .build();

// 补充：③ xml 不在 classpath 上 —— 用 InputStream / 文件路径加载
Mapper mapper = DozerBeanMapperBuilder.create()
        .withMappingFiles("file:/opt/config/dozer_mapping.xml")
        .build();
```

> [!note] 核心考点
> **同名属性自动映射，只有"不一样"的部分才需要写 XML**——这是 Dozer "约定优于配置"的体现，也是配置量小的原因。

> [!warning] 易错点
> ① XML 里 `<class-a>` / `<class-b>` 必须写**全限定类名**，写错则映射不生效（**不报错**，最难排查）。
> ② 自定义 XML 文件名若不是默认的 `dozer_mapping.xml`，**必须**显式 `withMappingFiles(...)` 指定。
> ③ 同名属性**写了也没坏处**，但会让 XML 冗余；不同名属性**漏写**则静默不映射。

---

### 6 Wildcards and Further XML Customization

> [!note] 原文要点（原样保留）
> **默认 wildcard 是 `true`，会映射所有的域。当 wildcard 是 `false` 时，只会映射显式定义的域。此时 `age` 就不会被映射。**

| `wildcard` 值 | 行为 | 例子（原文） |
|---|---|---|
| **`true`（默认）** | **会映射所有的域**（field） | 未显式声明的 `age` **也会**被映射 |
| **`false`** | **只会映射显式定义的域** | 未显式声明的 `age` **就不会被映射** |

```xml
<!-- 补充：关闭 wildcard -->
<mapping wildcard="false">     <!-- 只映射显式定义的 field -->
    <class-a>com.example.Source</class-a>
    <class-b>com.example.Dest</class-b>
    <field>
        <a>fullName</a>
        <b>name</b>
    </field>
    <!-- age 未声明 → 不会被映射 -->
</mapping>
```

| 场景 | 用法 |
|---|---|
| 大多数情况 | **保持 `true`**（默认）：同名自动映射，省事 |
| **只想映射白名单字段** | 设 `wildcard="false"`，逐个列出 `<field>` |
| 部分排除 | 保持 `true` + 用 `<field-exclude>` 排除 |

```xml
<!-- 补充：排除字段 -->
<mapping>
    <class-a>com.example.Source</class-a>
    <class-b>com.example.Dest</class-b>
    <field-exclude>
        <a>password</a>
        <b>password</b>
    </field-exclude>
</mapping>
```

> [!warning] 易错点（原文特别强调）
> 设为 `wildcard="false"` 后，**所有未显式声明的字段都不再映射**——包括你以为"同名应该会映射"的 `age`（原文明确点名）。
> 这在"安全起见只映射白名单"的诉求下是对的，但**很容易误伤**——改完务必验证所有目标字段。

---

### 7 Custom Mapping Via Annotations

> [!note] 原文要点（原样保留，逐条）
> **在 source java bean 的 getter 方法上加入 `@Mapping` 属性，其中值是需要映射的 destination java bean 的属性。**
> **由于 Dozer 映射是双向关系，定义 a 到 b 的映射，那么也可以进行 b 到 a 的映射。**

```java
// 补充：在 source bean 的 getter 上加 @Mapping
public class Source {

    private String fullName;

    @Mapping("name")                    // ① 加在 getter 上；值 = 目标 bean 的属性名
    public String getFullName() {
        return fullName;
    }
}

public class Dest {
    private String name;                // ② 目标属性
}
```

| 要点 | 说明 |
|---|---|
| 注解 | **`@Mapping`** |
| 标注位置 | **source java bean 的 getter 方法上**（原文明确） |
| 注解值 | **需要映射的 destination java bean 的属性名** |
| **双向性** | **Dozer 映射是双向关系**：定义 a→b，**也可以进行 b→a 的映射**（原文明确） |

> [!note] 核心考点：双向（bi-directional）
> 只需在**一侧**声明映射关系，Dozer **自动支持反向**。
> 因此 `Source.fullName ↔ Dest.name` 这一种声明，同时满足：
> - `mapper.map(source, Dest.class)` → `dest.name = source.fullName`
> - `mapper.map(dest, Source.class)` → `source.fullName = dest.name`

> [!warning] 易错点
> ① `@Mapping` 必须加在 **getter** 上（原文明确）；加在**字段**上不生效。
> ② 只有**属性名不同**时才需要 `@Mapping`——同名属性自动映射。
> ③ 注解方式与 XML 方式**可共存**；同时定义时以 XML 优先（XML 覆盖注解）。

---

### 8 Custom API Mapping

> [!note] 原文要点（原样保留，逐条）
> **API 定义映射，API 定义映射也是双向的。**
> **默认，对于没定义的属性，认为其属性名相同会自动映射。**
> **将其传递给 `DozerBeanMapper` 对象。**
> **排除某些属性。**

```java
// 补充：用 API 定义映射
BeanMappingBuilder builder = new BeanMappingBuilder() {
    @Override
    protected void configure() {
        mapping(Source.class, Dest.class)
                .fields("fullName", "name");          // ① 属性名不同的映射
    }
};

// ② 将其传递给 DozerBeanMapper
Mapper mapper = DozerBeanMapperBuilder.create()
        .withMappingBuilder(builder)
        .build();
```

| 要点 | 说明 |
|---|---|
| 定义方式 | **`BeanMappingBuilder`** 的 `configure()` 里用 `mapping(A, B).fields("a", "b")` |
| 双向 | **API 定义映射也是双向的**（原文明确） |
| 未定义属性 | **默认认为其属性名相同，会自动映射**（原文明确） |
| 装配 | **将其传递给 `DozerBeanMapper` 对象**（`withMappingBuilder(...)`） |
| 排除 | **排除某些属性**（见下） |

```java
// 补充：排除某些属性
mapping(Source.class, Dest.class)
        .exclude("password")            // 排除该属性，不参与映射
        .fields("fullName", "name");
```

| 三种定制方式对比 | XML（5） | 注解（7） | API（8） |
|---|---|---|---|
| 定义位置 | 独立 XML 文件 | source 的 **getter** 上 | Java 代码 |
| 与代码耦合 | 低（改配置不改代码） | **高**（污染源 Bean） | 中 |
| 双向 | ✅ | ✅ | ✅ |
| 未定义属性 | 同名自动映射 | 同名自动映射 | **同名自动映射**（原文明确） |
| 适用 | 复杂映射、需热改 | 简单差异 | 程序化/动态构造 |

> [!note] 核心考点
> 三种方式**语义完全等价**（都双向、都默认同名自动），差别只在**定义位置与维护方式**。
> 选择依据：想**不侵入领域类** → XML 或 API；映射简单且源类可控 → 注解。

> [!warning] 易错点
> API 方式与 XML 混用时**优先级**：XML > 注解/API（XML 可覆盖）。排查"映射不生效"时要先看是否有 XML 覆盖。

---

### 9 Custom Converters

> [!note] 原文要点（原样保留）
> **Custom Converters**（自定义转换器；内容在抽取中丢失）

```java
// 补充：自定义类型转换器
public class MyConverter implements CustomConverter {     // 实现 Dozer 的 CustomConverter

    @Override
    public Object convert(Object existingDestinationFieldValue,
                          Object sourceFieldValue,
                          Class<?> destinationClass,
                          Class<?> sourceClass) {
        if (sourceFieldValue == null) {
            return null;
        }
        if (sourceFieldValue instanceof String) {
            return MyEnum.valueOf((String) sourceFieldValue);   // 自定义转换逻辑
        }
        return null;
    }
}
```

```xml
<!-- 补充：在 XML 中指定使用自定义转换器 -->
<field>
    <a>status</a>
    <b>status</b>
    <converter>com.example.MyConverter</converter>   <!-- 通过 custom-converter 指定 -->
</field>
```

**何时需要自定义 Converter**：

| 场景 | 内置能否处理 |
|---|---|
| `String` ↔ 基本类型 / 包装类型 | ✅ 内置 |
| `String` ↔ `Date`（格式匹配） | ✅ 内置 |
| 枚举 ↔ `String` | ✅ 内置 |
| **自定义类型互转**（如 `Money` ↔ `BigDecimal`） | ❌ 需 Custom Converter |
| **特殊日期格式** | ❌ 需 Custom Converter |
| **需要业务规则**（如脱敏、编码转换） | ❌ 需 Custom Converter |

```java
// 补充：也可全局注册转换器（按类型对）
Mapper mapper = DozerBeanMapperBuilder.create()
        .withCustomConverter(new MyConverter())
        .build();
```

> [!warning] 易错点
> ① `convert()` 返回 `null` 表示"**不处理，交给 Dozer 默认逻辑**"——不要以为返回 null 就是置空。
> ② Converter 是**无状态**的，会被并发调用，**不能**在里面存可变状态。
> ③ 全局注册的 Converter 会对**所有**匹配类型生效，可能误伤其他映射——优先在 `<field>` 级别指定。

> [!question] 自测
> 1. Dozer 的三个能力？
> 2. 为什么 Bean 必须有默认构造函数？
> 3. 两种 map 方式的区别？
> 4. mapper 应该每次 new 吗？
> 5. `wildcard` 默认是什么？设成 `false` 会怎样？
> 6. `@Mapping` 加在哪里？值是什么？
> 7. "双向"是什么意思？
> 8. API 方式对未定义属性的默认行为？
> 9. 三种定制方式的取舍？
> 10. 什么时候必须写 Custom Converter？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

| API / 注解 | 作用 |
|---|---|
| `new DozerBeanMapper()` | 创建 mapper（老写法） |
| `DozerBeanMapperBuilder.buildDefault()` | 创建默认 mapper（推荐） |
| `DozerBeanMapperBuilder.create()...build()` | 定制 mapper |
| `.withMappingFiles("a.xml", "b.xml")` | 指定映射 XML（可多个） |
| `.withMappingBuilder(BeanMappingBuilder)` | API 方式定制 |
| `.withCustomConverter(...)` | 注册自定义转换器 |
| `mapper.map(source, DestClass.class)` | **创建新目标对象**并映射 |
| `mapper.map(source, destObject)` | 映射进**已存在**的对象 |
| `@Mapping("targetField")` | 注解方式（加在 source 的 **getter** 上） |
| `BeanMappingBuilder#mapping(A,B).fields(a,b)` | API 方式定义字段映射 |
| `.exclude("field")` | 排除字段 |
| `CustomConverter#convert(...)` | 自定义转换 |

**XML 元素速查**：

| 元素 | 作用 |
|---|---|
| `<mapping>` | 一对类的映射；`wildcard` 属性 |
| `<class-a>` / `<class-b>` | 源/目标全限定类名 |
| `<field>` + `<a>` / `<b>` | 字段级映射 |
| `<field-exclude>` | 排除字段 |
| `<converter>` / `custom-converter` | 指定转换器 |
| `date-format` | 日期格式 |

---

### 补充 B 映射决策流程

> [!note] 补充
> 把"何时用哪种定制方式"固化成流程。

```mermaid
flowchart TD
    A["开始映射"] --> B{"属性名相同？"}
    B -->|是| C["自动映射（无需配置）"]
    B -->|否| D{"需要配置化/热改？"}
    D -->|是| E["XML 定制（第 5 节）"]
    D -->|否| F{"源类可控？"}
    F -->|是| G["@Mapping 注解（第 7 节）"]
    F -->|否| H["API 定制（第 8 节）"]
    C --> I{"类型不兼容？"}
    E --> I
    G --> I
    H --> I
    I -->|是| J["自动类型转换（第 4 节）"]
    J --> K{"转换失败/需业务规则？"}
    K -->|是| L["Custom Converter（第 9 节）"]
```

> [!note] 核心结论
> **配置量最小化的路径**：同名 → 什么都不写；不同名 → 写一行；类型不兼容 → 靠自动转换；再不行 → 写 Converter。

---

### 补充 C 与同类映射库对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 库 | 机制 | 性能 | 特点 |
|---|---|---|---|
| **Dozer** | **反射**（运行期） | 较慢 | 配置灵活（XML/注解/API）、支持递归与自动转换；**简单易用** |
| MapStruct | **编译期代码生成** | **最快**（无反射） | 类型安全、编译期报错、IDE 可跳转；需写接口 |
| ModelMapper | 反射 + 约定匹配 | 中等 | **零配置**的"智能匹配"，但匹配结果有时不可控 |
| Orika | 字节码生成 | 快 | 介于两者之间 |
| JMapper | 编译期/运行期 | 快 | 注解驱动 |
| `BeanUtils.copyProperties` | 反射 | 中等 | 仅同名同类型，**不支持类型转换与递归** |
| Selma | 编译期 | 快 | 类似 MapStruct |

**选型结论**：

1. **新项目首选 MapStruct** —— 编译期生成、无反射、类型安全、性能好；**编译期就能发现字段不匹配**。
2. 需要**运行时动态映射**（映射关系来自配置/数据库） → **Dozer**（XML 可热加载是它的优势）。
3. 只想零配置快速搞定 → **ModelMapper**（但要注意匹配准确性）。
4. Dozer 的现实定位：**老项目存量较多**；新项目一般被 MapStruct 取代。

> [!warning] Dozer 的两大固有代价
> 1. **反射导致性能偏低**：高频调用场景（如大批量数据转换）会成为瓶颈。
> 2. **错误只能在运行期发现**：字段改名、类型不兼容都要等跑起来才知道——与 MapStruct 的"编译期报错"形成对比。

> [!info] 记忆锚点
> 建议自己画一张"Dozer 四种定制方式 + 双向性"的图：
> `同名 → 自动`；`不同名 → XML / @Mapping(加在 getter) / API(mapping().fields())`；`类型不兼容 → 自动转换 → Custom Converter`。全部**双向**。
> 核心结论：**Dozer 默认 wildcard=true（全映射），且映射关系双向；真正的配置只写"差异部分"。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. Dozer 是什么？"递归"体现在哪？
> 2. 三个能力分别是什么？
> 3. **为什么源和目标 Bean 都必须有无参构造函数？**
> 4. 两种 `map()` 方式的区别与适用场景？
> 5. mapper 能否每次新建？为什么？
> 6. 5.x 与 6.x 的 Maven groupId 分别是什么？
> 7. 自动类型转换覆盖哪些情况？举三个。
> 8. 转换失败会静默置默认值吗？
> 9. XML 定制时，同名属性还需要写吗？
> 10. XML 默认文件名是什么？放在哪？
> 11. 多个 XML 如何指定？不在 classpath 上如何加载？
> 12. **`wildcard` 默认值？设为 `false` 时 `age` 会怎样？**
> 13. `@Mapping` 加在什么位置？值代表什么？
> 14. **"双向"的含义？**
> 15. API 方式用什么类？未定义属性的默认行为？
> 16. 三种定制方式的优先级？
> 17. 什么时候必须写 Custom Converter？
> 18. `convert()` 返回 `null` 的含义？
> 19. Dozer 与 MapStruct 的核心差别？新项目选谁？

## 相关笔记

- **Dozer**
- **对象映射**
- **DTO**
- **反射**
- **类型转换**
- **MapStruct**
- **ModelMapper**
- **JavaBean**
- **XML配置**
- **注解处理器**
- [[Maven]]
- **CustomConverter**

