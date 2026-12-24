---
type: review-note
tags:
  - JSON
  - FastJson
  - JSONSchema
  - JSON-B
  - JavaEE
  - 复习笔记
rating: 4
source_chars: 5129
status: 精读完成
---

# JSON 综合笔记：FastJson / JSON Schema / JSON-Java / JSON-B / JSON-P / JSON Pointer

> [!abstract] 主线
> 本笔记合并 **6 篇 JSON 主题教程**，覆盖处理 [[JSON]] 的**六种不同层次的能力**：
> ① **FastJson**——阿里出品的 [[序列化]]/**反序列化** 库，`JSON.toJSONString()` / `JSON.parseObject()` 一把梭，配 `@JSONField`、过滤器（`ContextValueFilter` / `NameFilter`）做精细控制；
> ② **JSON Schema**——用**声明式 JSON 文档**描述并校验另一份 JSON 的结构与取值约束；
> ③ **JSON-Java（org.json）**——最朴素的 **JSON 对象模型**库，`JSONObject` / `JSONArray` 手动拼装与读取，附带 CDL / Cookie / HTTP 转换小工具；
> ④ **JSON-B（**JSR 367**）**——Java EE 8 的**对象绑定标准**，对标 Jackson/Gson，实现有 Yasson 与 Johnzon；
> ⑤ **JSON-P（**JSR 353**）**——Java EE 7 的**处理标准**，走"构建器 + 解析器"路线，分**对象模型 API** 与**流式 API**；
> ⑥ **JSON Pointer**——在 JSON 文档里**导航与增删改查**的标准寻址语法（RFC 6901）。
>
> 一句话记忆：**库（FastJson / org.json）解决"能不能转"，标准（JSON-B / JSON-P）解决"换实现不用改代码"，Schema 解决"对不对"，Pointer 解决"在哪儿"。**

> [!info] 语料与编号说明
> - 本笔记由 6 个 `MEMBER` 语料合并而成，全篇共 **6 篇原文**，每一篇的编号**独立**（不从 1 重新编排，也不跨篇连续）。
> - 原文为**纯文本抽取**（无 `<<<PAGE n>>>` 页码标记），因此**不标注页码**。
> - 原文编号存在**跳跃**（篇三缺 1、6；篇六缺 3），本笔记**原样保留跳跃编号**并在对应位置给出 `> [!warning] 原文编号跳跃` 说明。

## 本文导航

| 篇 | 主题 | 核心考点 | 关键类型 |
|---|---|---|---|
| 篇一 | A Guide to FastJson | 转换 / 定制 / 过滤器 | `JSON` `@JSONField` `ContextValueFilter` `NameFilter` `SerializeConfig` |
| 篇二 | JSON Schema in Java | 声明式校验 | `$schema` `type` `exclusiveMinimum` `ValidationException` |
| 篇三 | JSON-Java（org.json） | 对象模型手动拼装 | `JSONObject` `JSONArray` `CDL` `Cookie` `HTTP` |
| 篇四 | JSON Binding API（JSR 367） | 标准对象绑定 | `Jsonb` `JsonBuilder` `JsonbConfig` `JsonbAdapter` |
| 篇五 | JSON Processing EE 7（JSR 353） | 构建器 + 流式解析 | `JsonObjectBuilder` `JsonArrayBuilder` `JsonWriterFactory` `JsonParser` |
| 篇六 | JSON Pointer | 寻址与增删改 | `JsonPointer` `JsonStructure` `Json.createReader()` |

---

# 篇一 A Guide to FastJson

> [!abstract] 篇一主线
> **FastJson 用于 Java 对象和 JSON 互相转换。** 全篇沿"配置 → 对象转 JSON（定制格式 / 忽略属性 / 排序 / 转数组）→ 手工造 JSON 对象 → JSON 转对象 → 两种过滤器定制"展开。

## 1. 概述

- **用于 Java 对象和 JSON 互相转换。**

> [!note] 补充 · 库定位
> FastJson 是阿里巴巴开源的 Java JSON 库，主打**高性能**与**零依赖**。与 **Jackson** / **Gson** 处于同一生态位，差异主要在：API 更"静态工具类"化（`JSON.toJSONString(...)` 一把梭）、注解用 `@JSONField`、并提供 `ContextValueFilter` / `NameFilter` 这类**转换期过滤器**。

## 2. Maven Configuration

- 引入 FastJson 依赖（语料的依赖代码块在抽取中丢失）。

> [!warning] 原文信息缺失标注
> 原文"Maven Configuration"小节的 `<dependency>` 代码块**未在语料中保留**，本笔记不复原坐标版本（避免编造）。

> [!note] 补充 · 使用提醒
> FastJson 历史上出现过多次反序列化相关的安全公告，生产使用务必**锁定到已修复的版本**，并避免用 `JSON.parseObject(json, Class)` 处理不可信输入开启 `autoType` 特性。

## 3. Convert Java Objects to JSON Format

- **可使用 `JSON.toJSONString()` 去将一个 Java 对象转换为 JSON 字符串。**

```java
String json = JSON.toJSONString(person);
```

### ① 可定制转换后 JSON 字符串格式等

- **参数 `format` 适用于定制 date 类型转换格式。**

> [!note] 补充 · 用法示意
> ```java
> JSON.toJSONString(person);                       // 默认
> JSON.toJSONStringWithDateFormat(person, "yyyy-MM-dd"); // 定制日期格式
> // 或在 @JSONField 上写 format = "yyyy-MM-dd"
> ```
> 语料只点名"参数 format 定制 date 类型转换格式"，未给具体调用形态；上例为补充。

- **默认，FASTJSON 会序列化所有的 Bean 属性。**
- **通过 `serialize=false` 忽略特定属性。**

```java
@JSONField(serialize = false)
private String secret;   // 该属性不参与序列化
```

- **`Ordinal` 指定序列化后属性的顺序。**

```java
@JSONField(ordinal = 1)
private String name;
@JSONField(ordinal = 2)
private int age;
```

> [!tip] 三条定制手段对比
> | 手段 | 作用 | 写法 |
> |---|---|---|
> | `format` | 定制**日期**格式 | `@JSONField(format="yyyy-MM-dd")` |
> | `serialize=false` | **忽略**某属性（不输出） | `@JSONField(serialize=false)` |
> | `ordinal` | 控制**属性顺序** | `@JSONField(ordinal=1)` |

- 输出（原文在此给出转换结果示例）。

### ③ FASTJSON 也支持将 Bean 的属性转换为数组的形式

- 即：Java Bean 序列化后可以不是 `{...}` 对象，而是 `[...]` **数组**形式。

> [!note] 补充
> 这通常通过 `@JSONType(orders = {...})` 或在特定序列化器下输出为数组实现；语料仅给出"支持将 Bean 的属性转换为数组的形式"这一句，未给示例，故不复原代码。

> [!warning] 原文编号说明
> 篇一第 3 节下的子条目编号为 **① → ③**，**缺 ②**，且第 5 节下为 ① → ②。本笔记保留原编号形态。

## 4. Create JSON Objects

- 手工创建 JSON 对象（不经由 Java Bean，直接构造 JSON 结构）。

> [!note] 补充
> `JSONObject` / `JSONArray` 是 FastJson 自带的 JSON 对象模型，可 `put` / `get` 手动组装：
> ```java
> JSONObject obj = new JSONObject();
> obj.put("name", "John");
> obj.put("age", 30);
> ```
> 语料本节无展开内容，上例为补充。

## 5. Parse JSON Strings into Java Objects

### ① 使用 `JSON.parseObject()` 将 JSON 字符串转换为 Java Bean

```java
Person p = JSON.parseObject(jsonString, Person.class);
```

- **需要对 Java Bean 定义一个默认的构造函数，否则转换抛出 `com.alibaba.fastjson.JSONException` 异常。**

> [!warning] 硬约束（原文明确）
> **必须有默认（无参）构造函数**。反射实例化时找不到无参构造就会抛 `com.alibaba.fastjson.JSONException`。这是"为什么我的 Bean 反序列化失败"最常见的答案。

### ② 通过 `@JSONField` 中定义 `deserialize=false` 可忽略某个字段

```java
@JSONField(deserialize = false)
private String ignoredOnRead;   // 反序列化时忽略该字段
```

> [!tip] `serialize` vs `deserialize`
> | 属性 | 方向 | 含义 |
> |---|---|---|
> | `serialize=false` | Java → JSON | **不输出**该字段 |
> | `deserialize=false` | JSON → Java | **不读入**该字段 |
>
> 两者可组合：只想"输出但不读入"（如计算字段）就只关 `deserialize`；只想"读入但不输出"（如密码）就只关 `serialize`。

## 6. Configure JSON Conversion Using ContextValueFilter

- **更强大的自定义转换过程使用 `ContextValueFilter` 对象。**

- **隐藏 DATE OF BIRTH 字段的值，转换为 JSON 时使用固定值 `NOT TO DISCLOSE`。**
- **当字段值是 `John`，将其转换为大写。**

> [!note] 补充 · 语义说明（语料示例代码在抽取中丢失）
> `ContextValueFilter` 的回调能同时拿到 **字段名、字段值、以及所属的 Bean 上下文**，因此可以写出"按值改值"的逻辑：
> ```java
> ContextValueFilter filter = (context, object, name, value) -> {
>     if ("DATE OF BIRTH".equals(name)) return "NOT TO DISCLOSE"; // 脱敏
>     if ("John".equals(value))         return "JOHN";            // 转大写
>     return value;
> };
> JSON.toJSONString(person, filter);
> ```
> 上例为依据语料两句话还原的**结构示意**。

> [!tip] 与普通 Filter 的区别
> `ContextValueFilter` 的"Context"体现在能拿到 **`BeanContext`**（字段所属的类、注解等），因此可以做"凡是标注了 `@Sensitive` 的字段一律脱敏"这类**跨 Bean 通用规则**，而不必在每个字段上写 `serialize=false`。

## 7. Using NameFilter and SerializeConfig

### ① 修改转换后 JSON 中的字段名称

- **假设需要修改转换后的 JSON 中字段名称，但是由于没有 Java Bean 的代码，不能直接修改 Java Bean 字段名。因此，使用 `NameFilter`。**
- **将字段名之间空格替换为连字符 `_`。**
- **使用 `SerializeConfig` 配置 `NameFilter`。**

> [!note] 补充 · 用法示意
> ```java
> NameFilter nameFilter = (object, name, value) -> name.replace(" ", "_");
> SerializeConfig config = new SerializeConfig();
> config.addFilter(Person.class, nameFilter);   // 按类注册
> JSON.toJSONString(person, config);
> ```
> 上例为按语料描述还原的**结构示意**（原文代码块丢失）。

> [!tip] 三种过滤器选型
> | 过滤器 | 能改什么 | 何时用 |
> |---|---|---|
> | `ContextValueFilter` | 改**值**（可看上下文） | 脱敏、格式化、按值转换 |
> | `NameFilter` | 改**键名** | 第三方 Bean 不可改源码，但要换字段名 |
> | `SerializeConfig` | **承载**过滤器的注册容器 | 把上述过滤器按类挂上去 |

> [!warning] 别把 NameFilter 当 rename 工具滥用
> `NameFilter` 是在**序列化出口**改名字，不改变 Java 侧。若同时存在 `@JSONField(name=...)`，两者叠加会让字段名难以预测，建议**统一在一个地方**定义命名策略。

> [!question] 自测
> 1. Java Bean 缺少无参构造时，`JSON.parseObject` 会抛什么异常？
> 2. `serialize=false` 与 `deserialize=false` 分别管哪个方向？
> 3. 想对第三方 Bean 的字段名做替换但不改源码，用哪个组件？
> 4. `ContextValueFilter` 相比普通值过滤器多了什么能力？

---

# 篇二 Introduction to JSON Schema in Java

> [!abstract] 篇二主线
> **JSON Schema 是一种声明式的语言，去校验 JSON 对象的格式和结构。** 由三部分组成（Core / Validation / Hyper-Schema），用 `json-schema` 库执行校验，不通过时抛 `ValidationException`。

## 1. 概述

- **JSON Schema 是一种声明式的语言，去校验 JSON 对象的格式和结构。**
- **JSON Schema 由三部分组成：**

> [!info] 三部分构成（原文条目）
> | 组成 | 职责 |
> |---|---|
> | **JSON Schema Core** | **schema 的术语定义**（关键字本身的语义） |
> | **JSON Schema Validation** | **指定有效的方法去定义校验规则**（`type` / `minimum` / `required` 等约束关键字） |
> | **JSON Schema Hyper-Schema** | **另一种 JSON Schema 规范**（描述超媒体/链接关系） |

> [!tip] 类比记忆
> **Core = 语法，Validation = 约束，Hyper-Schema = 链接。** 日常做接口校验时只用到前两者。

## 2. Defining a JSON Schema

- **如下是一个 JSON 对象和其对应的 Schema**（原文代码块在抽取中丢失）。
- **JSON Schema 也是一个 JSON 文档，文档必须是一个对象。**
- **`$schema` 声明这个 schema 是由 draft v4 版本。**
- **`title` 和 `description` 是描述性的。**
- **`type` 定义第一个对 JSON 对象的约束**，如下表示它必须是一个 JSON Object。
- **每个属性都可定义 `type` 类型。**
- **对于数字类型，默认有一个 `minimum` 约束，因此下面使用 `exclusiveMinimum` 去除该约束。**

> [!note] 补充 · 结构示意（原文代码块丢失，按描述还原）
> ```json
> {
>   "$schema": "http://json-schema.org/draft-04/schema#",
>   "title": "Product",
>   "description": "A product from catalog",
>   "type": "object",
>   "properties": {
>     "id":    { "type": "number", "exclusiveMinimum": 0 },
>     "name":  { "type": "string" },
>     "price": { "type": "number", "exclusiveMinimum": 0 }
>   },
>   "required": ["id", "name", "price"]
> }
> ```

> [!warning] `minimum` vs `exclusiveMinimum`（本篇核心考点）
> | 关键字 | 语义 | 例子 |
> |---|---|---|
> | `minimum` | 值 **≥** 该下界（下界**本身合法**） | `minimum: 0` 则 `price = 0` 合法 |
> | `exclusiveMinimum` | 值 **>** 该下界（下界**本身非法**） | `exclusiveMinimum: 0` 则 `price = 0` 非法 |
>
> 原文特意说明：**数字类型默认自带 `minimum` 约束**，若想排除边界值本身，需要用 `exclusiveMinimum` 覆盖掉它。

> [!tip] Schema 的三类关键字
> | 类别 | 关键字举例 | 作用 |
> |---|---|---|
> | 元信息 | `$schema` `title` `description` | 声明版本、可读性描述 |
> | 类型约束 | `type`（`object` / `number` / `string` / `array` …） | 规定节点类型 |
> | 取值约束 | `minimum` `exclusiveMinimum` `maximum` `required` | 规定取值范围与必填 |

## 3. Validation with JSON Schema

- **`json-schema` library 完成校验。**
- **代码抛出异常 `ValidationException`，表示 `price` 不符合 schema 约束。**

> [!note] 补充 · 校验流程示意（原文代码块丢失）
> ```java
> JSONObject rawSchema = new JSONObject(new JSONTokener(schemaSource));
> JSONObject subject    = new JSONObject(new JSONTokener(dataSource));
> Schema schema = SchemaLoader.load(rawSchema);
> schema.validate(subject);   // 不满足约束时抛 ValidationException
> ```

> [!warning] 异常处理
> 校验失败是**抛异常**（`ValidationException`）而非返回 boolean。业务代码里要 `try/catch` 并把异常信息转成可读的错误列表，不能直接吞掉——否则用户只会看到一个泛化的"参数错误"。

> [!tip] 与其他校验手段对比
> | 手段 | 校验对象 | 适用层 |
> |---|---|---|
> | **JSON Schema** | 任意 JSON 文档 | 接口入参、配置文件、跨语言契约 |
> | **Bean Validation**（JSR 380） | Java Bean 上的注解 | 应用层，与框架集成好 |
> | 手写 if | 任意 | 逻辑复杂但难以复用 |

> [!question] 自测
> 1. JSON Schema 的三部分分别管什么？
> 2. `$schema` 在原文示例中声明的是哪个 draft 版本？
> 3. `minimum` 与 `exclusiveMinimum` 的边界差异？
> 4. 校验不通过时库的行为是什么（返回值还是异常）？

---

# 篇三 Introduction to JSON-Java (org.json)

> [!abstract] 篇三主线
> **JSON-Java 也被称为 `org.json`**，提供 API 用来**解析和操作 JSON**，并且能在 **JSON、XML、HTTP 头、Cookies、逗号隔开的文本**之间互相转换。核心是两个类：无序键值对的 `JSONObject` 与有序值的 `JSONArray`，外加 `CDL` / `Cookie` / `HTTP` 三个转换工具。

> [!warning] 原文编号跳跃
> 原文**直接从 `2.` 开始，缺第 1 节**；且 `5.3` 之后直接跳到 `7.`，**缺第 6 节**。本笔记保留原编号。

## 2. Pre-Requisite

- 引入 `org.json` 依赖（语料的依赖代码块在抽取中丢失）。

> [!warning] 原文信息缺失标注
> 本节示例代码块未保留，不复原坐标。

> [!note] 补充
> 该库无需任何第三方依赖即可使用；注意与 **Android 内置的 `org.json`** 同名，Android 平台通常**不需要**额外引入。

## 3. JSON in Java [package org.json]

- **JSON-Java 也被称为 `org.json`，提供 API 用来解析和操作 JSON。**
- **该库也可在 JSON、XML、HTTP 头、Cookies、逗号隔开的文本之间互相转换。**
- **对象包括：**（原文列举的包内主要类型如下）

> [!info] 主要类型清单
> | 类型 | 定位 | 本篇章节 |
> |---|---|---|
> | `JSONObject` | 无序 key-value 集合 | 4 |
> | `JSONArray` | 有序值集合 | 5 |
> | `CDL` | Comma Delimited List 转换 | 7 |
> | `Cookie` | Cookie 字符串转换 | 8 |
> | `HTTP` | HTTP 头转换 | 9 |
> | `JSONException` | 包内**统一**异常 | 10 |
> | `JSONTokener` | 从流/字符串读取 JSON 的扫描器 | 贯穿 |

> [!tip] 一句话定位
> `org.json` 是**最"裸"的 JSON 对象模型**：没有注解、没有 POJO 绑定，`put` / `get` / `opt` 手动操作。适合**结构不固定**或**只需拼一小段 JSON** 的场景；结构固定、量大的场景应选 **Jackson** / **Gson** / JSON-B。

## 4. JSONObject

- **`JSONObject` 就是一组无序 key-value 键值对集合。**
- **key 是唯一字符串，不能为空。**
- **value 可以是任意类型**，比如 `Boolean`、`Number`、`String`、`JSONArray`、或 `JSONObject.NULL` object。
- **`JSONObject` 可以用括在大括号内的字符串来表示，其中键和值由冒号分隔，对由逗号分隔。**
- **多种方法构建 `JSONObject`。**

> [!warning] 关键特性：无序
> `JSONObject` 是**无序**集合——不要依赖 `keys()` 的返回顺序与插入顺序一致。需要保序用 `JSONArray`，或改用保留顺序的实现。

> [!note] 补充 · `JSONObject.NULL` 的意义
> JSON 有 `null` 字面量，而 Java 的 `null` 无法作为 Map 的"值存在但为空"。`JSONObject.NULL` 就是**专门表示 JSON null 的哨兵对象**，用来区分"键不存在"与"键存在但值为 null"。

- **支持如下方法**（原文列举了 `JSONObject` 的常用方法）。

> [!note] 补充 · 常用方法速查表
> | 方法族 | 代表 | 键不存在时 |
> |---|---|---|
> | `get*()` | `getString(key)` `getInt(key)` `getJSONObject(key)` | **抛 `JSONException`** |
> | `opt*()` | `optString(key)` `optInt(key, default)` | **返回默认值**（不抛异常） |
> | `put()` | `put(key, value)` | 写入/覆盖 |
> | `has()` / `isNull()` | `has(key)` | 判断存在性 |
> | `remove()` | `remove(key)` | 删除键 |

> [!tip] get vs opt（本篇最高频考点）
> **`get` 严格、`opt` 宽容**：`getString` 在键不存在时抛异常，`optString` 返回空字符串或指定默认值。读**不确定**的字段一律用 `opt*`。

### 4.1. Creating JSON Directly from JSONObject

- **`JSONObject` 的 API 类似 `Map`。**

> [!note] 补充
> ```java
> JSONObject jo = new JSONObject();
> jo.put("name", "John");
> jo.put("age", 30);
> ```

### 4.2. Creating JSON from Map

- 从 `Map` 构造 `JSONObject`：Map 的键即 JSON 的键。

> [!note] 补充
> ```java
> Map<String, Object> map = new HashMap<>();
> map.put("name", "John");
> JSONObject jo = new JSONObject(map);
> ```

### 4.3. Creating JSONObject from JSON String

- 从 JSON 字符串构造。
- **字符串必须是一个有效 JSON，否则报错。**

> [!warning] 硬约束
> 传入**非法 JSON 字符串**会抛 `JSONException`（见第 10 节：包内所有错误都抛该异常）。因此解析外部传入的字符串前要么 `try/catch`，要么先用 `JSONObject` 的构造校验。

### 4.4. Serialize Java Object to JSON

- **使用 POJO 的 getter 方法去创建一个 `JSONObject`。**

> [!note] 补充
> ```java
> JSONObject jo = new JSONObject(pojo);   // 反射调用 getter 逐个 put
> ```
> 只有**有 getter 的属性**才会进入 JSON，`private` 字段没有 getter 会被忽略。这与字段级反射的库（如 **Gson**）不同，是 `org.json` 的一个隐含规则。

## 5. JSONArray

- **它是一个有序的值集合，类似 `Vector`。**
- **值的类型可以是 `Number`、`String`、`Boolean`、`JSONArray`、`JSONObject`、或 `JSONObject.NULL` object。**
- **它由一个用方括号括起来的字符串表示，由一组用逗号分隔的值组成。**
- **可接收字符串作为构造函数参数。**

> [!tip] JSONObject vs JSONArray
> | 维度 | `JSONObject` | `JSONArray` |
> |---|---|---|
> | 语义 | 无序 key-value | **有序**值序列 |
> | 定界符 | `{ }` | `[ ]` |
> | 分隔符 | `key:value`，对之间 `,` | 值之间 `,` |
> | 类比 | `Map` | `Vector` / `List` |
> | 键约束 | key 唯一且非空 | 无 key，按索引访问 |

### 5.1. Creating JSONArray

> [!note] 补充
> ```java
> JSONArray ja = new JSONArray();
> ja.put("one").put("two");       // 或 ja.put(0, "one")
> ```

### 5.2. Creating JSONArray Directly from JSON String

> [!note] 补充
> ```java
> JSONArray ja = new JSONArray("[1, 2, 3]");
> ```

### 5.3. Creating JSONArray Directly from a Collection or an Array

- **从集合或者数组创建 `JSONArray`。**

> [!note] 补充
> ```java
> JSONArray ja = new JSONArray(Arrays.asList("a", "b"));  // 从 Collection
> JSONArray ja2 = new JSONArray(new int[]{1, 2, 3});      // 从数组
> ```

## 7. CDL

> [!warning] 原文编号跳跃
> `5.3` 之后直接是 `7.`，**缺第 6 节**。本笔记保留原编号 `7.`。

- **`CDL`（Comma Delimited List）将逗号分隔字符串转换为 `JSONArray`。**

> [!tip] 定位
> `CDL` 是 org.json 自带的**迷你 CSV 工具**：处理简单的逗号分隔文本与 `JSONArray` 互转。复杂 CSV（引号转义、内嵌逗号）应使用专门的 CSV 库。

### 7.1. Producing JSONArray Directly from Comma Delimited Text

- **静态方法 `rowToJSONArray()`。**

> [!note] 补充
> ```java
> JSONArray ja = CDL.rowToJSONArray(new JSONTokener("a,b,c")); // ["a","b","c"]
> ```

### 7.2. Producing Comma Delimited Text from JSONArray

- **从 JSON 转换为逗号分隔字符串。**

> [!note] 补充
> ```java
> String csv = CDL.rowToString(jsonArray);   // ["a","b"] -> "a,b"
> ```

### 7.3. Producing JSONArray of JSONObjects Using Comma Delimited Text

- **为了产生一个带有 `JSONObject` 的 `JSONArray`，使用一个字符串带有列头和数据部分。**
- **列头和数据部分都是由 `\r` 或 `\n` 分隔。**
- 也可如下实现（原文给出了另一种写法，代码块在抽取中丢失）。

> [!note] 补充 · 输入格式示意
> ```
> name,age          <- 列头行
> John,30           <- 数据行（行之间用 \r 或 \n 分隔）
> Jane,25
> ```
> 输出：`[{"name":"John","age":30},{"name":"Jane","age":25}]`
> 即：**第一行为列名，其余每行映射成一个 `JSONObject`**。上示意为依据语料描述还原。

> [!warning] 原文信息缺失标注
> 本篇 7.3 提到的"也可如下实现"的第二种写法**代码在抽取中丢失**，不复原。

## 8. Cookie

### 8.1. Converting a Cookie String into a JSONObject

> [!note] 补充
> ```java
> JSONObject jo = Cookie.toJSONObject("name=John; expires=...; path=/");
> ```

### 8.2. Converting a JSONObject into Cookie String

> [!note] 补充
> ```java
> String cookie = Cookie.toString(jsonObject);
> ```

> [!tip] 用途
> `Cookie` 类处理的是 **HTTP Cookie 字符串**（`k=v; k2=v2` 形式）与 `JSONObject` 的互转。注意它只做**语法转换**，不做 Cookie 的属性合法性校验（如 `Secure` / `HttpOnly`）。

## 9. HTTP

### 9.1. Converting JSONObject to HTTP Header

> [!note] 补充
> ```java
> String header = HTTP.toString(jsonObject);   // {"a":1,"b":2} -> "a: 1\r\nb: 2"
> ```

### 9.2. Converting HTTP Header String Back to JSONObject

> [!note] 补充
> ```java
> JSONObject jo = HTTP.toJSONObject("a: 1\r\nb: 2");
> ```

> [!warning] 别误会
> 这里的 `HTTP` 类**不是 HTTP 客户端**，只做 **HTTP 头字符串 ⇄ JSONObject** 的格式化转换。发请求请用 HttpClient 等专用库。

## 10. JSONException

- **所有这个包里的 API 遇到的错误都抛出该异常。**

> [!tip] 统一异常的价值
> `org.json` 用一个 `JSONException` 覆盖全部错误（非法 JSON、键不存在、类型不匹配…），**catch 一处即可**，但也意味着**无法从异常类型上区分错误种类**——要区分只能靠异常消息，这是它的一个设计取舍。

## 11. Get a Value by Key in a JSONArray

- **假设有 JSON**（原文示例 JSON 在抽取中丢失）。
- **获取该 Json 中所有 `name` 属性的值。**
- **遍历 JSON，并获取每个 JSON 数组中的 `JSONObject`，然后使用 `optString(key)` 获取对应的值。**
- **`optString()` 和 `getString()` 区别是：前者对应的 key 中的值不存在的时候返回一个空字符串或者返回你指定的默认值，但是 `getString` 方法会出现空指针异常的错误。**

> [!note] 补充 · 遍历示意（原文代码块丢失，按描述还原）
> ```java
> JSONArray ja = new JSONArray(jsonString);
> for (int i = 0; i < ja.length(); i++) {
>     JSONObject jo = ja.getJSONObject(i);
>     String name = jo.optString("name", "");   // 键不存在 -> "" 而非抛异常
> }
> ```

> [!warning] 原文表述修正
> 原文说 `getString` "会出现**空指针异常**的错误"，更准确的说法是：`org.json` 的 `getString(key)` 在**键不存在**时抛的是 **`JSONException`**（不是 `NullPointerException`）。复习时记住结论即可：**键不确定时用 `optString`，别用 `getString`**。

> [!question] 自测
> 1. `JSONObject` 与 `JSONArray` 在有序性、定界符上的差别？
> 2. `get*()` 与 `opt*()` 的核心区别？读不确定字段该用哪个？
> 3. `CDL` 处理什么？带列头的逗号文本会转成什么结构？
> 4. `Cookie` / `HTTP` 两个工具类各自负责什么转换？
> 5. 包内所有错误统一抛什么异常？

---

# 篇四 Introduction to the JSON Binding API (JSR 367) in Java

> [!abstract] 篇四主线
> 在 JSON-B 之前，大家总是使用 **Jackson** 和 **Gson** 处理 JSON 数据。**Java EE 7 引入了 JSR 353（JSON-P）处理 JSON，Java EE 8 进一步给出标准的 **JSON-B**（JSR 367：Java API for JSON Binding）**，官方实现是 **Eclipse Yasson（RI）**与 **Apache Johnzon**。本篇讲依赖、两种实现、以及三种定制手段（注解 / `JsonbConfig` / `JsonbAdapter`）。

## 1. 概述

- **之前，总是使用 Jackson 和 Gson 处理 JSON 数据。**
- **Java EE 7 引入了 API 去处理 JSON 数据：JSR 353: Java API for JSON Processing。**
- **JEE 8 有一个标准的 API（JSR 367: Java API for JSON Binding，JSON-B）。**
- **它的官方实现是 Eclipse Yasson (RI) 和 Apache Johnzon。**

> [!info] 三代标准对照
> | 标准 | 版本 | 定位 | 编程风格 |
> |---|---|---|---|
> | **JSR 353（JSON-P）** | Java EE 7 | JSON **处理** | 构建器 / 流式解析（见篇五） |
> | **JSR 367（JSON-B）** | Java EE 8 | JSON **绑定** | POJO ⇄ JSON（对标 Jackson/Gson） |
> | （无） | — | 第三方库 | Jackson / Gson / FastJson |

> [!tip] JSON-P 与 JSON-B 的分工
> **JSON-P 管"低层构造与解析"，JSON-B 管"高层对象映射"。** 二者不是替代关系：JSON-B 解决"把 POJO 变成 JSON"，JSON-P 解决"手工搭一个 JSON 树 / 流式读一个大文件"。

## 2. JSON-B API

### 2.1. Maven Dependency

- 引入 JSON-B 的 API 依赖（语料代码块在抽取中丢失）。

> [!warning] 原文信息缺失标注
> 本节的 `<dependency>` 代码块未保留，不复原坐标。

> [!note] 补充 · 依赖策略（与篇五 Java EE 8 Security API 同构）
> - **用容器自带实现**：只加 **API** 依赖，scope 设为 `provided`；
> - **显式指定实现**：先加 **API 规范**依赖，再加 **Yasson 或 Johnzon** 之一。

## 3. Using Eclipse Yasson

### 3.1. Maven Dependency

- **使用 Eclipse Yasson**（Yasson 是 JSON-B 的**参考实现 RI**）。

> [!note] 补充
> 引入 Yasson 时，它通常会**传递依赖** JSON-B API 与 JSON-P 实现，因此多数情况下无需再单独声明 API。语料未给坐标字符串，不复原。

## 4. Using Apache Johnzon

### 4.1. Maven Dependency

- **使用 Apache Johnzon**（另一个 JSON-B 实现，Apache 系，常与 TomEE 搭配）。

> [!tip] Yasson vs Johnzon
> | 实现 | 身份 | 常见搭配 |
> |---|---|---|
> | **Eclipse Yasson** | JSON-B 的 **RI（参考实现）** | 通用 / WildFly 等 |
> | **Apache Johnzon** | 独立实现 | TomEE / Apache 生态 |
>
> 二者**实现同一套 JSR 367 接口**，业务代码只面向 `javax.json.bind` 编程即可切换——这正是"标准"的价值。

## 5. API Features

- **API 提供了定制序列化和反序列化的注解。**
- 序列化后的 JSON（原文示例输出在抽取中丢失）。
- **The annotations used here are:**（原文列举了用到的注解）

> [!note] 补充 · JSON-B 常用注解清单（语料标题下条目在抽取中丢失）
> | 注解 | 作用 |
> |---|---|
> | `@JsonbTransient` | 该属性**不参与**序列化/反序列化 |
> | `@JsonbProperty("x")` | 指定 JSON 中的**属性名** |
> | `@JsonbDateFormat("yyyy-MM-dd")` | 定制**日期格式** |
> | `@JsonbNumberFormat("#0.00")` | 定制**数字格式** |
> | `@JsonbVisibility(...)` | 控制**可见性策略**（字段 vs getter） |
> | `@JsonbNillable` | 允许输出 `null` |
> | `@JsonbPropertyOrder({...})` | 控制**属性顺序** |

### 5.1. Serialization and Deserialization

- **使用 `JsonBuilder.toJson()` 方法从 POJO 生成 JSON。**
- **使用 `JsonBuilder.fromJson()` 从 JSON 生成 POJO。**
- **也可以序列化和反序列化 POJO 列表。**

> [!warning] 原文类名标注
> 原文写作 `JsonBuilder.toJson()` / `JsonBuilder.fromJson()`。JSR 367 规范中的**绑定入口接口名为 `Jsonb`**（`javax.json.bind.Jsonb`），`JsonBuilder` 是 JSON-P 中用于**构建 JSON 结构**的工厂类。复习时按"**绑定入口 = `Jsonb`**"理解，原文此处类名存疑。

> [!note] 补充 · 用法示意
> ```java
> Jsonb jsonb = JsonbBuilder.create();
> String json = jsonb.toJson(person);                 // POJO -> JSON
> Person p    = jsonb.fromJson(json, Person.class);   // JSON -> POJO
> List<Person> list = jsonb.fromJson(jsonArray,
>         new ArrayList<Person>(){}.getClass().getGenericSuperclass()); // 列表反序列化
> ```
> 上例为按语料描述还原的**结构示意**（原文代码块丢失）。

> [!tip] 列表反序列化的坑
> Java 泛型**类型擦除**导致 `fromJson(json, List.class)` 无法知道元素是 `Person`。必须用 **`Type`（通常是 `new TypeToken<List<Person>>(){}.getType()` 或泛型超类技巧）**把元素类型带进去，否则会反序列化成 `Map` 的集合。

### 5.2. Custom Mapping with JsonbConfig

- **`JsonbConfig` 用于定制映射过程。**
- **使用 `LOWER_CASE_WITH_UNDERSCORES` 策略将生成的 JSON 属性转换为小写。**
- **使用 `REVERSE` 策略，生成的属性顺序和 POJO 中顺序相反。**

> [!note] 补充 · 用法示意
> ```java
> JsonbConfig config = new JsonbConfig()
>         .withPropertyNamingStrategy(PropertyNamingStrategy.LOWER_CASE_WITH_UNDERSCORES)
>         .withPropertyOrderStrategy(PropertyOrderStrategy.REVERSE);
> Jsonb jsonb = JsonbBuilder.create(config);
> ```

> [!info] 两个策略对照
> | 策略类别 | 取值 | 效果 |
> |---|---|---|
> | 命名策略 | `LOWER_CASE_WITH_UNDERSCORES` | `firstName` → `first_name`（小写 + 下划线） |
> | 顺序策略 | `REVERSE` | JSON 属性顺序 = POJO 声明顺序的**逆序** |

> [!tip] 为什么要有命名策略
> 后端 Java 用驼峰、前端/外部 API 常用下划线是常态。**用命名策略统一转换**，比在每个字段上写 `@JsonbProperty` 更省事、更不易漏。

### 5.3. Custom Mapping with Adapters

- **当 `JsonbConfig` 不足够进行定制化时，可使用 `JsonbAdapter` 接口。**
- **它定义如下方法**（原文方法清单在抽取中丢失）。

> [!note] 补充 · 接口形态
> ```java
> public interface JsonbAdapter<Original, Adapted> {
>     Adapted adaptToJson(Original obj) throws Exception;   // Java -> JSON 前的适配
>     Original adaptFromJson(Adapted obj) throws Exception; // JSON -> Java 后的适配
> }
> ```

> [!tip] 三级定制的选型阶梯
> | 层级 | 手段 | 适用 |
> |---|---|---|
> | 1 | **注解**（`@JsonbProperty` / `@JsonbDateFormat` …） | 单个类的局部差异 |
> | 2 | **`JsonbConfig`**（命名 / 顺序 / 空值策略） | **全局**一致规则 |
> | 3 | **`JsonbAdapter`** | 类型级**彻底改写**映射（如把 `Money` 变成 `"12.34 USD"` 字符串） |
>
> **能用下一层解决的不要用上一层**：注解能解决就别上 Adapter，否则映射逻辑会散落各处难以追踪。

> [!question] 自测
> 1. JSR 353 与 JSR 367 分别是什么、各自解决什么？
> 2. JSON-B 的两个官方实现是哪两个？谁是 RI？
> 3. `LOWER_CASE_WITH_UNDERSCORES` 与 `REVERSE` 分别影响什么？
> 4. 什么情况下该从 `JsonbConfig` 升级到 `JsonbAdapter`？

---

# 篇五 JSON Processing in Java EE 7

> [!abstract] 篇五主线
> **使用 `javax.json` 中的类处理 JSON。** 与 JSON-B 的"对象绑定"不同，JSON-P 是**手工构建 + 解析**：写用 `JsonObjectBuilder` / `JsonArrayBuilder`，读用 `JsonObject#get*()`（**对象模型 API**）或 `JsonParser`（**流式 API**）。

## 1. 概述

- **使用 `javax.json` 中的类处理 JSON。**

> [!note] 补充
> 这就是 **JSR 353（Java API for JSON Processing）**，Java EE 7 引入。包名为 `javax.json`，核心工厂是 `Json`（`Json.createObjectBuilder()`、`Json.createReader()`、`Json.createParser()` 等入口）。

## 2. Writing an Object to JSON String

- **需要创建一个 `JsonObjectBuilder` 实例，并且加入要序列化的 POJO 的属性。**
- **之后将对象写入 String。**

> [!note] 补充 · 流程示意（原文代码块丢失，按描述还原）
> ```java
> JsonObject jo = Json.createObjectBuilder()
>         .add("name", person.getName())
>         .add("age",  person.getAge())
>         .build();
>
> StringWriter sw = new StringWriter();
> Json.createWriter(sw).writeObject(jo);
> String json = sw.toString();
> ```

> [!tip] 与 JSON-B 的差别（关键）
> JSON-P **没有自动映射**：POJO 的每个属性都要**手写 `add()`**。麻烦，但换来的是**完全可控**——想输出什么就 `add` 什么，无需改 POJO、无需注解。

### 2.1. Using JsonArrayBuilder to Build Arrays

- **对于数组 / list 类型，需要使用 `JsonArrayBuilder` 的帮助将它们 `add` 到 `JsonObjectBuilder`。**

> [!note] 补充
> ```java
> JsonArrayBuilder pets = Json.createArrayBuilder()
>         .add(Json.createObjectBuilder().add("name", "Cat"));
>
> JsonObject jo = Json.createObjectBuilder()
>         .add("owner", "John")
>         .add("pets", pets)      // 嵌套数组
>         .build();
> ```

> [!warning] 必须先 build
> `JsonArrayBuilder` 是**构建器**，要 `.build()` 成 `JsonArray` 后才能被 `add` 进去（虽然 `add(JsonArrayBuilder)` 有重载，但混用两种形态容易出错，建议统一先 build）。

### 2.2. Formatting the Output with PRETTY_PRINTING

- **使用 `JsonWriterFactory` 代替直接 `Json.createWriter()`，前者可指定一些配置关于输出。**
- **上述代码优化输出的 JSON 格式。**

> [!note] 补充
> ```java
> Map<String, Object> cfg = new HashMap<>();
> cfg.put(JsonGenerator.PRETTY_PRINTING, true);
> JsonWriterFactory factory = Json.createWriterFactory(cfg);
> factory.createWriter(sw).writeObject(jo);   // 带缩进换行的可读输出
> ```

> [!info] 两条输出路径
> | 路径 | 能否配置 | 输出 |
> |---|---|---|
> | `Json.createWriter(...)` | 否 | 紧凑单行 JSON |
> | `JsonWriterFactory` + `PRETTY_PRINTING` | **是** | 缩进换行的**可读** JSON |

> [!tip] 何时用 PRETTY_PRINTING
> 调试、日志、配置文件输出用 pretty；**网络传输与存储一律用紧凑格式**（省带宽、省空间）。

## 3. Building a Java Object From a String

- **会将 JSON 字符串转换为 `JsonObject`。**
- **之后通过 `JsonObject` 的 `getString()` 方法获取属性值。**

> [!note] 补充
> ```java
> JsonReader reader = Json.createReader(new StringReader(jsonString));
> JsonObject jo = reader.readObject();
> String name = jo.getString("name");
> ```

### 3.1. Using JsonArray to Get List Values

- 用 `JsonArray` 取值（对应写入侧的 `JsonArrayBuilder`）。

> [!note] 补充
> ```java
> JsonArray pets = jo.getJsonArray("pets");
> ```
> 注意 JSON-P 的 `getString(key)` 在键不存在时抛异常，与篇三 `org.json` 的 `opt*()` 不同——**JSON-P 没有 `opt` 系列**，取值前建议先 `containsKey()`。

## 4. Querying for Values

- **Eg：查询第三个 pet 的 name。**

### 4.1. Querying Using Object Model API

- **使用 `get*()` 方法去查询。**
- **`getJsonArray()` 得到数组 `pets`，之后 `getJsonObject(2)` 得到数组第二个元素。**

> [!warning] 原文索引表述不一致（需注意）
> 原文标题说"查询**第三个** pet"，但正文写 `getJsonObject(2)` 得到"数组**第二个**元素"。**`JsonArray` 是 0-based 索引**，因此索引 `2` 取到的是**第三个**元素。正文的"第二个"为表述笔误，复习时按 **索引 2 = 第三个元素** 理解。

> [!note] 补充
> ```java
> JsonArray pets = jo.getJsonArray("pets");
> String name = pets.getJsonObject(2).getString("name");  // 第三个 pet
> ```

### 4.2. Querying Using Streaming API

- **使用 `JsonParser` 去通过流式方式查询 JSON 字符串。**

> [!note] 补充 · 两种 API 对比
> | 维度 | 对象模型 API（4.1） | 流式 API（4.2） |
> |---|---|---|
> | 入口 | `Json.createReader(...).readObject()` | `Json.createParser(...)` |
> | 内存 | 整棵树**全部**载入内存 | **逐个事件**推进，不建树 |
> | 访问 | 可随机、可回看 | **单向前进**，过了就没了 |
> | 适用 | 小/中等文档、需要多次查询 | **超大**文档、只需扫一遍 |
> | 类比 | DOM | SAX / StAX |

> [!tip] 选型
> 文档能放进内存且要多次取值 → **对象模型**；文档很大（几十 MB）或只需抽一个字段 → **流式**。这与 XML 世界里 DOM vs SAX 的取舍完全一致（参见 [[XML]] 笔记中的 **XPath** 与流式解析）。

> [!question] 自测
> 1. JSON-P 写 JSON 的两条输出路径有何区别？`PRETTY_PRINTING` 怎么开？
> 2. 嵌套数组要用哪个 Builder？
> 3. 对象模型 API 与流式 API 在内存、访问方式上的差别？
> 4. 原文"查询第三个 pet"与 `getJsonObject(2)` 的索引关系怎么理解？

---

# 篇六 Overview of JSON Pointer

> [!abstract] 篇六主线
> **JSON Pointer 用于导航和从 JSON 数据获取信息。** 它用一串以 `/` 分隔的 token 组成"路径"，在 JSON 文档中**定位、判断存在性、增、改、删、以及整体输出**。

> [!warning] 原文编号跳跃
> 原文 `2.` 之后直接是 `4.`，**缺第 3 节**。本笔记保留原编号。

## 1. 概述

- **JSON Pointer 用于导航和从 JSON 数据获取信息。**

> [!note] 补充 · 定位
> JSON Pointer 是 **RFC 6901** 定义的标准寻址语法，形如 `/users/0/name`。
> | 片段 | 含义 |
> |---|---|
> | `""`（空串） | 整个文档 |
> | `/name` | 根对象的 `name` 键 |
> | `/users/0` | `users` 数组的**第 0 个**元素（0-based） |
> | `/a/b/c` | 逐层下钻 |
>
> 与 XML 世界对照：JSON Pointer ≈ **XPath 的简化子集**（只支持"按名/按索引逐层下钻"，不支持谓词、通配符、轴）。

## 2. Dependency Setup

- 引入 JSON-P 相关依赖（`javax.json`，语料代码块在抽取中丢失）。

> [!warning] 原文信息缺失标注
> 本节依赖代码块未保留，不复原坐标。

> [!note] 补充
> JSON Pointer 的 API 位于 **JSON-P（JSR 353）** 包内（`javax.json.JsonPointer`），因此依赖与篇五同源。

## 4. Accessing Data

- Eg（原文示例在抽取中丢失）。
- **为了从文件访问 JSON 数据，需要读取并解析它成为一个 `JsonStructure`，通过 `Json.createReader()` 实现。**

> [!note] 补充
> ```java
> JsonReader reader = Json.createReader(new FileInputStream("data.json"));
> JsonStructure structure = reader.read();     // read() 返回 JsonStructure
> ```
> 注意这里是 `read()`（返回 `JsonStructure`），而**不是** `readObject()`（返回 `JsonObject`）——因为后续 `JsonPointer` 的操作对象是 `JsonStructure`。

### 4.1. Fetch Data from the File

- **为了获取数据，创建一个 `JsonPointer`。**
- **从一个 list 中获取某个元素值。**

> [!note] 补充
> ```java
> JsonPointer pointer = Json.createPointer("/users/0/name");
> JsonValue value = pointer.getValue(structure);
> ```
> 数组用**数字索引**，如 `/users/0` 取第一个元素。

### 4.2. Check if a Key is Present in the File

- 判断某个键是否存在。

> [!note] 补充
> ```java
> boolean exists = pointer.containsValue(structure);
> ```
> 语义：该 Pointer 指向的位置**是否有值**。相比"取了再判 null"，用它更明确、也不会因路径不存在而抛异常。

### 4.3. Insert New Key-Value

- **向 JSON 对象加入新的值。**

> [!note] 补充
> ```java
> JsonStructure updated = pointer.add(structure, Json.createValue("new"));
> ```

> [!warning] 不可变语义
> JSON-P 的 `JsonObject` / `JsonArray` 是**不可变**的：`add` / `replace` / `remove` 都**返回新的 `JsonStructure`**，原对象不变。因此必须**接收返回值**，否则修改"丢失"——这是本篇最容易踩的坑。

### 4.4. Update a Key-Value

> [!note] 补充
> ```java
> JsonStructure updated = pointer.replace(structure, Json.createValue("changed"));
> ```

### 4.5. Remove a Key

> [!note] 补充
> ```java
> JsonStructure updated = pointer.remove(structure);
> ```

> [!info] 增改删三兄弟
> | 操作 | 方法 | 返回 |
> |---|---|---|
> | 增 | `add(target, value)` | 新的 `JsonStructure` |
> | 改 | `replace(target, value)` | 新的 `JsonStructure` |
> | 删 | `remove(target)` | 新的 `JsonStructure` |
> | 查 | `getValue(target)` | `JsonValue` |
> | 判存在 | `containsValue(target)` | `boolean` |

### 4.6. Show the Full Content of the File

- 输出整个 JSON 文档内容。

> [!note] 补充
> ```java
> StringWriter sw = new StringWriter();
> Json.createWriter(sw).write(structure);
> System.out.println(sw.toString());
> ```
> 需要可读格式时改用 `JsonWriterFactory` + `PRETTY_PRINTING`（见篇五 2.2）。

> [!warning] 原文信息缺失标注
> 篇六各小节的**示例代码与示例 JSON 在语料抽取中丢失**，上述代码为按语料描述还原的**结构示意**，已统一标注为补充。

> [!question] 自测
> 1. 从文件读成 `JsonStructure` 用的是 `read()` 还是 `readObject()`？
> 2. JSON Pointer 数组索引是从 0 还是 1 开始？
> 3. `add` / `replace` / `remove` 的返回值该怎么处理？为什么？
> 4. 判断键存在应该用哪个方法？

---

## 核心 API 速查表（跨篇汇总）

> [!note] 补充（汇总自本笔记 6 篇内容，便于横向复习）
> | 篇 | 场景 | 调用 |
> |---|---|---|
> | FastJson | Java → JSON | `JSON.toJSONString(obj)` |
> | FastJson | JSON → Java | `JSON.parseObject(json, Xxx.class)`（**必须有无参构造**） |
> | FastJson | 忽略输出 | `@JSONField(serialize = false)` |
> | FastJson | 忽略读入 | `@JSONField(deserialize = false)` |
> | FastJson | 日期格式 / 顺序 | `@JSONField(format=...)` / `@JSONField(ordinal=n)` |
> | FastJson | 改值 / 改键名 | `ContextValueFilter` / `NameFilter` + `SerializeConfig` |
> | Schema | 声明版本 / 类型 / 边界 | `$schema` / `type` / `minimum` / `exclusiveMinimum` |
> | Schema | 执行校验 | `SchemaLoader.load(schema).validate(subject)` → 失败抛 `ValidationException` |
> | org.json | 对象 / 数组 | `JSONObject`（无序）/ `JSONArray`（有序） |
> | org.json | 安全取值 | `optString(key, default)`（键缺失不抛异常） |
> | org.json | CSV 转换 | `CDL.rowToJSONArray()` / `CDL.rowToString()` |
> | org.json | 头 / Cookie 转换 | `HTTP.toJSONObject()` / `Cookie.toJSONObject()` |
> | JSON-B | 绑定入口 | `Jsonb`（`JsonbBuilder.create(config)`） |
> | JSON-B | 全局定制 | `JsonbConfig`：`LOWER_CASE_WITH_UNDERSCORES` / `REVERSE` |
> | JSON-B | 类型级定制 | `JsonbAdapter#adaptToJson` / `adaptFromJson` |
> | JSON-P | 写 | `JsonObjectBuilder` / `JsonArrayBuilder` / `JsonWriterFactory` |
> | JSON-P | 读（对象模型） | `Json.createReader(...).readObject()` + `getString/getJsonArray` |
> | JSON-P | 读（流式） | `Json.createParser(...)` |
> | Pointer | 构建 / 取 / 判 / 增 / 改 / 删 | `Json.createPointer(path)` + `getValue/containsValue/add/replace/remove` |

## 与同类方案对比

> [!note] 补充（用于建立知识坐标）
> | 维度 | FastJson | org.json | JSON-B | JSON-P |
> |---|---|---|---|---|
> | 定位 | 第三方高性能库 | 轻量对象模型 | **标准绑定**（EE 8） | **标准处理**（EE 7） |
> | POJO 映射 | 自动 | 仅靠 getter 反射 | **自动（核心能力）** | **无**（手工 add） |
> | 换实现成本 | 高（绑死 API） | 高 | **低（面向标准）** | **低（面向标准）** |
> | 定制手段 | 注解 + 过滤器 | 基本无 | 注解 + Config + Adapter | 构建器全手动 |
> | 适合 | 追求性能、已有生态 | 小工具、结构不定 | 企业应用主力 | 手工构造 / 流式大文件 |

> [!tip] 一句话选型
> - 只要"能转" → **FastJson**；
> - 结构不定的小片段 → **org.json**；
> - 企业项目、要可替换实现 → **JSON-B**；
> - 手工搭 JSON 或流式读大文件 → **JSON-P**；
> - 要校验别人给的 JSON → **JSON Schema**；
> - 要在 JSON 里定位并修改 → **JSON Pointer**。

## 复习检查清单

> [!tip] 自检清单
> - [ ] 能说出本笔记 6 篇各自解决 JSON 的哪一层问题
> - [ ] 知道 FastJson 反序列化要求 Java Bean 有**无参构造**，否则抛 `JSONException`
> - [ ] 能区分 `@JSONField` 的 `serialize=false` 与 `deserialize=false`
> - [ ] 知道 `ContextValueFilter`（改值）与 `NameFilter`（改键名）的分工
> - [ ] 知道 `SerializeConfig` 是过滤器的注册容器
> - [ ] 能列出 JSON Schema 的三个组成部分
> - [ ] 能区分 `minimum` 与 `exclusiveMinimum` 的边界差异
> - [ ] 知道 Schema 校验失败的行为是**抛 `ValidationException`**
> - [ ] 能区分 `JSONObject`（无序、`{}`）与 `JSONArray`（有序、`[]`）
> - [ ] 知道 `get*()` 抛异常、`opt*()` 返回默认值，读不确定字段用 `opt`
> - [ ] 知道 `CDL` / `Cookie` / `HTTP` 三个工具类各自转换什么
> - [ ] 知道 org.json 包内所有错误统一抛 `JSONException`
> - [ ] 能说出 JSR 353（JSON-P）与 JSR 367（JSON-B）的版本与分工
> - [ ] 知道 JSON-B 的两个官方实现及哪个是 RI
> - [ ] 知道 `LOWER_CASE_WITH_UNDERSCORES`（命名）与 `REVERSE`（顺序）的作用
> - [ ] 知道 `JsonbConfig` 不够时升级到 `JsonbAdapter`
> - [ ] 知道 JSON-P 写 JSON 的两条路径及 `PRETTY_PRINTING` 的开启方式
> - [ ] 能区分 JSON-P 的对象模型 API 与流式 API（内存 / 访问方式）
> - [ ] 知道 `JsonArray` 是 **0-based**，`getJsonObject(2)` 是第三个元素
> - [ ] 知道 JSON Pointer 从文件读入用 `read()` 得到 `JsonStructure`
> - [ ] 知道 `add` / `replace` / `remove` **返回新对象**（不可变语义）必须接收返回值

> [!warning] 本篇原文编号异常总表（保留未改）
> | 篇 | 异常 | 处理 |
> |---|---|---|
> | 篇一 | 第 3 节子条目 ① → ③，**缺 ②** | 保留原编号 |
> | 篇三 | 从 `2.` 开始，**缺第 1 节** | 保留并标注 |
> | 篇三 | `5.3` 后直接 `7.`，**缺第 6 节** | 保留并标注 |
> | 篇六 | `2.` 后直接 `4.`，**缺第 3 节** | 保留并标注 |
> | 篇二 / 篇四 / 篇五 | 编号完整 | 正常 |

> [!warning] 本篇原文存疑点总表（原样保留并在正文标注）
> | 位置 | 原文 | 说明 |
> |---|---|---|
> | 篇三 11 节 | "`getString` 方法会出现**空指针异常**" | org.json 键缺失时抛的是 `JSONException`；结论仍是"用 `optString`" |
> | 篇四 5.1 | `JsonBuilder.toJson()` / `fromJson()` | JSR 367 绑定入口规范名为 **`Jsonb`** |
> | 篇五 4.1 | 标题"第三个 pet" vs 正文"第二个元素" | `getJsonObject(2)` 是 **0-based 第三个** |

> [!warning] 语料抽取缺失标注
> 篇一 2（Maven 坐标）、篇二 2/3（Schema 与校验代码）、篇三 2（依赖代码）、篇三 7.3（第二种写法）、篇四 2.1/3.1/4.1（依赖坐标）、篇五 2/2.1/2.2/3/3.1/4.1/4.2（示例代码）、篇六 2/4（依赖与示例）——以上**代码块在语料抽取中丢失**，本笔记只按描述给出**补充示意图**并统一标注，不作原文复原。

## 相关笔记

- [[XML]] —— 与 JSON 并列的另一大数据交换格式，含 **XPath** 寻址
- [[Java Bean Validation]] —— 与 JSON Schema 互补的 Bean 级校验
- [[javaee7]] —— JSON-P / JSON-B 所属的 Java EE 容器生态
- [[Java Service Provider Interface]] —— JSON-B 实现（Yasson / Johnzon）的发现机制
- [[REST API]] —— JSON 最主要的应用场景
- **Apache Velocity** —— 另一种"模板 + 数据"的输出方式
- [[Cache]] —— 高频 JSON 转换结果可缓存以降开销

