---
title: "Introduction to Immutables"
source: "30be2e6dd77e06d3.txt"
author: ""
tags:
  - Java/不可变对象
  - 注解处理器
  - 代码生成
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 1181
---

# Introduction to Immutables

> [!abstract] 全文主线
> 一篇 Immutables 库入门文，按"是什么 → 引依赖 → 核心用法 → 附加工具注解"展开：
> **① `1.` 由**注解 + 注解处理器**组成，用于**生成和处理序列化、定制化的不可变对象** → **② `2.` Maven 依赖**（**`provided` scope**，运行期不需要）→ **③ `3.` Immutables**（从 **Interface / Class / Annotation** 等抽象类型生成不可变对象；`@Value.Immutable` → 生成 **`ImmutableX`**；**IDE 需启用 annotation processing**；`3.1` 抽象类/接口用法：生成 `toString/hashCode/equals` 与 **`Builder`**，两种创建方式（builder / `copyOf`），**修改用 `withX` 返回新对象**）→ **④ `4.` Additional Utilities**（`4.1` `@Value.Parameter` 生成 `of()`；`4.2` `@Value.Default` 默认值；`4.3` `@Value.Auxiliary` 排除出 equals/hashCode/toString；`4.4` `@Value.Immutable(prehash = true)` 缓存 hashCode）。
> 一句话记忆：**写一个抽象类型（接口/抽象类）→ `@Value.Immutable` → 编译期生成 `ImmutableX`（含 Builder、equals/hashCode/toString、`copyOf`、`withX`）。**

> [!info] 原文结构说明
> 语料保留了全部编号（`1 / 2 / 3 / 3.1 / 4 / 4.1 / 4.2 / 4.3 / 4.4`）与要点文字，**示例代码在抽取中丢失**。
> 本笔记**逐节展开、不合并编号**；代码按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论（`provided` scope、`ImmutableX` 命名、`withX` 语义、`prehash`）原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | **注解 + 注解处理器**，生成序列化/定制化的**不可变对象** |
| 2 | Maven Dependencies | **`provided` scope**（运行期不需要） |
| 3 | Immutables | 从 Interface/Class/Annotation 生成不可变对象 |
| 3.1 | With Abstract Classes and Interfaces | 生成 `ImmutableX` + `Builder`；`copyOf`；`withX` |
| 4 | Additional Utilities | 四个增强注解 |
| 4.1 | `@Value.Parameter` | 生成 `of(...)` 构造工厂 |
| 4.2 | `@Value.Default` | 非 abstract getter 上声明**默认值** |
| 4.3 | `@Value.Auxiliary` | 在 `equals`/`hashCode`/`toString` 中被**忽略** |
| 4.4 | `@Value.Immutable(prehash = true)` | 构造时**预计算并缓存 hashCode** |

---

### 1 概述

> [!note] 原文要点（原样保留）
> **Immutables 类库由注解和注解处理器组成，用于生成和处理序列化和定制化不可变对象。**

| 要素 | 说明 |
|---|---|
| 组成 ① | **注解**（`@Value.Immutable` 等） |
| 组成 ② | **注解处理器（annotation processor）** |
| 目的 | **生成**和**处理**——**序列化**的、**定制化**的**不可变对象（immutable objects）** |

> [!note] 核心考点：它是一个"编译期代码生成"库
> 与 Lombok 思路相近（都用注解处理器），但目标不同：
> | 库 | 做法 | 目标 |
> |---|---|---|
> | **Immutables** | 你写**抽象类型**（接口/抽象类），**生成一个新类** `ImmutableX` | **不可变对象** |
> | Lombok | **就地修改**已有类的字节码/源码（`@Data`、`@Builder`） | 消除样板代码 |
> | Dagger 2 | 生成注入器 | DI（见 **Dagger 2**） |
> | MapStruct | 生成映射实现 | 对象映射（见 **Dozer**） |
>
> 关键差异：**Immutables 生成一个"新类"让你用，不改动你写的那个抽象类型**。

**为什么要不可变对象**（补充）：

| 好处 | 说明 |
|---|---|
| **线程安全** | 无状态变更，天然可并发共享，无需同步 |
| 无副作用 | 不会被意外修改，推理简单 |
| 可安全作 Map key | hashCode 稳定 |
| 缓存友好 | 可放心缓存/复用 |
| 与函数式风格契合 | 变换 = 产生新对象 |

---

### 2 Maven Dependencies

> [!note] 原文要点（原样保留）
> **依赖不需要在运行时提供，因此 scope 是 `provided`。**

```xml
<!-- 补充：Maven 依赖 -->
<dependency>
    <groupId>org.immutables</groupId>
    <artifactId>value</artifactId>
    <version>2.10.1</version>
    <scope>provided</scope>       <!-- ① 原文：不需要在运行时提供 -->
</dependency>
```

| 要素 | 说明 |
|---|---|
| groupId | **`org.immutables`** |
| artifactId | **`value`** |
| **scope** | **`provided`**（编译期需要，运行期不需要） |

> [!note] 核心考点：为什么是 `provided`
> 因为 **代码在编译期就已生成完毕**——生成的 `ImmutablePerson` 是**普通的 Java 类**，运行期**不依赖** Immutables 库本身（除了少量可选注解与工具类）。
> 这与 Dagger 2（`dagger-compiler` 是 `provided`）同理：**注解处理器只在编译时工作**。

> [!warning] 易错点
> ① 若使用了 Immutables 的**运行期工具**（如 `org.immutables.value.Value.Style` 之外的某些功能，或 Gson/Jackson 集成模块），可能需要 `compile` scope——**按实际使用情况判断**。
> ② 忘了加依赖 → 注解不识别，**不生成**任何类，代码里引用 `ImmutablePerson` 报"找不到符号"。
> ③ 生成目录 `target/generated-sources` 需被 IDE 识别为源码根（见 3.1）。

---

### 3 Immutables

> [!note] 原文要点（原样保留，逐条）
> ① **该库用于从一些抽象类型如：Interface、Class、Annotation 生成不可变对象。**
> ② **`@Value.Immutable` 生成的不可变类的名称是：`ImmutableX`，X 是原类名称。**
> ③ **由于需要使用 annotation processing，因此在 IDE 中需要启用它。**

| 要点 | 说明 |
|---|---|
| ① 输入 | **抽象类型**：**Interface、Class（抽象类）、Annotation** |
| ② 输出命名 | **`ImmutableX`**（`X` = 原类/接口名） |
| ③ 前置条件 | **在 IDE 中需要启用 annotation processing** |

> [!note] 核心考点：命名规则
> | 原类型 | 生成的不可变类 |
> |---|---|
> | `Person` | **`ImmutablePerson`** |
> | `Order` | **`ImmutableOrder`** |
> | `Config` | **`ImmutableConfig`** |
>
> 前缀 **`Immutable`** 是固定的（可通过 `@Value.Style` 定制，见补充）。

**如何在 IDE 启用 annotation processing**（补充，原文只提"需要启用"）：

| IDE | 操作 |
|---|---|
| **IntelliJ IDEA** | `Settings → Build, Execution, Deployment → Compiler → Annotation Processors` → 勾选 **Enable annotation processing** |
| Eclipse | `Project Properties → Java Compiler → Annotation Processing` → 启用 |
| Maven/Gradle | 命令行构建**默认启用**（无需配置） |

> [!warning] 易错点
> **IDE 里报"找不到 ImmutablePerson"，但 `mvn compile` 能过** —— 99% 是 IDE 未启用 annotation processing，或未把 `target/generated-sources` 标记为源码根。

#### 3.1 Using @Value.Immutable With Abstract Classes and Interfaces

> [!note] 原文要点（原样保留，逐条）
> **使用 `@Value.Immutable` 注解抽象类。**
> **在 annotation processing 完成后，可以看到一个新生成的类 `ImmutablePerson` 位于 `target/generated-sources`。**
> **生成的类包含 `toString`、`hashCode`、`equals`，以及一个 step builder 类 `ImmutablePerson.Builder`。**
> **两种方式生成一个 `ImmutablePerson`：`setp builder` 或者 static 方法 `ImmutablePerson.copyOf`，它可以从一个现有的 `ImmutablePerson` 创建一个新的。**
> **生成的不可变类意味着无法修改其属性值，如果想修改一个已经存在的不可变类，使用 `withX` 方法，它不修改原类，而是创建一个新的类包含修改的属性值。**

```java
// 补充：① 用 @Value.Immutable 注解抽象类（或接口）
import org.immutables.value.Value;

@Value.Immutable
public abstract class Person {
    public abstract String getName();
    public abstract int getAge();
    public abstract List<String> getTags();
}
```

```java
// 补充：② 生成位置
// target/generated-sources/annotations/.../ImmutablePerson.java
```

```java
// 补充：③ 创建方式一 —— Builder（原文所说 "setp builder"，应为 step builder / setter builder）
ImmutablePerson person = ImmutablePerson.builder()
        .name("Alice")
        .age(30)
        .addTags("admin", "dev")        // 集合属性用 addX
        .build();

// 补充：④ 创建方式二 —— 静态方法 copyOf（从现有对象创建新的）
ImmutablePerson copy = ImmutablePerson.copyOf(person);
```

**逐条对照原文要点**：

| 原文要点 | 说明 |
|---|---|
| 使用 `@Value.Immutable` 注解抽象类 | 见上 ① |
| 生成 `ImmutablePerson` 在 **`target/generated-sources`** | 见上 ② |
| 生成类包含 **`toString`、`hashCode`、`equals`** | 自动生成，**值语义**（按属性比较，不是引用比较） |
| 生成 **step builder 类 `ImmutablePerson.Builder`** | `ImmutablePerson.builder()` |
| **两种创建方式** | **builder** 与 **`ImmutablePerson.copyOf(...)`** |
| **`copyOf` 的作用** | **从一个现有的 `ImmutablePerson` 创建一个新的** |
| **不可变的含义** | **无法修改其属性值** |
| **如何"修改"** | **使用 `withX` 方法** |
| **`withX` 的语义** | **不修改原类，而是创建一个新的类，包含修改的属性值** |

```java
// 补充：⑤ 用 withX "修改" —— 返回新对象，原对象不变
ImmutablePerson older = person.withAge(31);

System.out.println(person.getAge());   // 30 ← 原对象未变
System.out.println(older.getAge());    // 31 ← 新对象
```

> [!note] 核心考点：`withX` 是"修改"的唯一方式
> | 操作 | 结果 |
> |---|---|
> | `person.setAge(31)` | ❌ **不存在**（没有 setter，这就是不可变） |
> | `person.withAge(31)` | ✅ **返回一个新的 `ImmutablePerson`**，原对象**完全不变** |
>
> 记忆法：**不可变对象没有 setter，只有 `withX`——with 返回新对象。**

**集合属性的特殊处理**（补充）：

| 写法 | 说明 |
|---|---|
| `addTags("a", "b")` / `addAllTags(list)` | Builder 上逐个/批量添加 |
| `withTags(Iterable)` | 整体替换 |
| 生成的集合 | **不可变集合**（返回的是 `ImmutableList` 等，调用 `add` 会抛异常） |

> [!warning] 易错点
> ① 抽象类的**抽象方法必须是无参的 getter**（`getName()`），带参方法不会被当作属性。
> ② 属性名由 getter 推导：`getName()` → 属性 `name` → Builder 方法 `.name(...)`、`withName(...)`。
> ③ 生成的集合**不可变**——`person.getTags().add("x")` 会抛 `UnsupportedOperationException`。

---

### 4 Additional Utilities

> [!tip] 本节定位
> 四个增强注解，解决"构造便利、默认值、排除字段、性能优化"四类需求。

#### 4.1 The @Value.Parameter Annotation

> [!note] 原文要点（原样保留）
> **`@Value.Parameter` 可以用于指定的成员变量，用于生成 `of` 构造函数。**

```java
// 补充：@Value.Parameter 生成 of(...) 工厂方法
@Value.Immutable
public abstract class Point {
    @Value.Parameter
    public abstract int getX();

    @Value.Parameter
    public abstract int getY();
}

// 使用：生成一个 of 构造函数（静态工厂）
ImmutablePoint p = ImmutablePoint.of(1, 2);     // 参数顺序 = 声明顺序
```

| 要点 | 说明 |
|---|---|
| 标注位置 | **指定的成员变量**（本文语境即其抽象 getter） |
| 作用 | **生成 `of` 构造函数**（静态工厂方法 `of(...)`） |
| 参数顺序 | 按**声明顺序** |
| 用途 | 必填属性少时，**一行创建**比 builder 更简洁 |

> [!warning] 易错点
> ① `of()` 只包含**被 `@Value.Parameter` 标注**的属性——未标注的仍需通过 builder 设置。
> ② 参数**顺序由声明顺序决定**，属性多时容易传错且编译期可能因同类型而**不报错**（如两个 `int`）。

#### 4.2 The @Value.Default Annotation

> [!note] 原文要点（原样保留）
> **`@Value.Default` 注解在一个非 abstract 的 getter 方法上，用于表示该成员变量的默认值。如果在 `setp builder` 中没有提供该成员变量的初始化，就会用这个默认值。**

```java
// 补充：@Value.Default 提供默认值
@Value.Immutable
public abstract class Config {
    public abstract String getHost();

    @Value.Default                     // ① 注解在【非 abstract】的 getter 方法上
    public int getPort() {             // ② 方法必须有实现（非 abstract）→ 返回值即默认值
        return 8080;
    }

    @Value.Default
    public boolean isDebug() {
        return false;
    }
}

// 使用
ImmutableConfig c = ImmutableConfig.builder().host("localhost").build();
c.getPort();     // 8080  ← ③ builder 未提供 → 用默认值
c.isDebug();     // false
```

| 要点 | 说明 |
|---|---|
| 标注位置 | **一个非 abstract 的 getter 方法上**（原文明确——**方法必须有实现**） |
| 含义 | **表示该成员变量的默认值** |
| 生效条件 | **如果在 builder 中没有提供该成员变量的初始化，就会用这个默认值** |
| 默认值的来源 | 该**非抽象方法的返回值** |

> [!warning] 易错点
> **`@Value.Default` 必须配一个"有方法体的 getter"**——写成 `public abstract int getPort();` 加 `@Value.Default` 会编译失败（abstract 方法无法返回值）。
> 这是它与 `@Value.Parameter`（标在 abstract getter 上）的**关键差别**。

#### 4.3 The @Value.Auxiliary Annotation

> [!note] 原文要点（原样保留）
> **`@Value.Auxiliary` 用于注解一个成员变量的抽象 getter 方法，表示该变量在 `equals`、`hashCode` 和 `toString` 中被忽略。**

```java
// 补充：@Value.Auxiliary 排除出 equals/hashCode/toString
@Value.Immutable
public abstract class User {
    public abstract String getId();
    public abstract String getName();

    @Value.Auxiliary                   // 标在【抽象】getter 上
    public abstract String getRemark();   // 该属性被忽略
}

ImmutableUser u1 = ImmutableUser.builder().id("1").name("A").remark("x").build();
ImmutableUser u2 = ImmutableUser.builder().id("1").name("A").remark("y").build();

u1.equals(u2);               // true  ← remark 不参与比较
u1.hashCode() == u2.hashCode();  // true
u1.toString();               // 不含 remark
```

| 要点 | 说明 |
|---|---|
| 标注位置 | **一个成员变量的抽象 getter 方法**（原文明确是 **abstract**） |
| 效果 | **该变量在 `equals`、`hashCode` 和 `toString` 中被忽略** |
| 属性本身 | **仍然存在**、仍可 getter 读取 |

> [!note] 核心考点
> `@Value.Auxiliary` 用于**"有值但不参与身份"**的属性：如备注、缓存字段、显示用的派生数据。
> 典型收益：避免派生字段导致 `equals` 结果不符预期，或避免大字段拖慢 `hashCode`。

> [!warning] 易错点
> 被 `@Value.Auxiliary` 标记的属性**仍参与 `Builder` 与 `withX`**，只是不参与那三个方法——别以为它"被移除"了。
> 另外，两个对象只有 auxiliary 属性不同时 `equals` 返回 **true**——这在 Map/Set 里可能导致"看起来不同的对象被去重"。

#### 4.4 The @Value.Immutable(prehash = true) Annotation

> [!note] 原文要点（原样保留）
> **由于 `@Value.Immutable` 让类不可变，因此它的 `hashCode` 就不可以变。使用 `prehash = true`，可将 `hashCode` 在构造函数中计算好后缓存起来。**

```java
// 补充：prehash 缓存 hashCode
@Value.Immutable(prehash = true)
public abstract class BigValue {
    public abstract String getName();
    public abstract List<String> getItems();   // 可能是大集合
}
```

| 要点 | 说明 |
|---|---|
| 前提 | **类不可变 → `hashCode` 就不会变**（原文逻辑） |
| 做法 | **`prehash = true`** |
| 效果 | **将 `hashCode` 在构造函数中计算好后缓存起来** |
| 收益 | 后续调用 `hashCode()` **直接返回缓存值**，不再重算 |

**性能权衡**：

| 方案 | 构造时 | 每次 `hashCode()` | 适用 |
|---|---|---|---|
| 默认（`prehash=false`） | 不计算 | **每次重算** | 对象很少做 key、或属性很少 |
| **`prehash=true`** | **构造时算一次** | **直接返回缓存** | **频繁用作 HashMap/HashSet 的 key** |

> [!note] 核心考点
> 因为不可变对象的 hashCode **恒定不变**，所以"预计算并缓存"是**安全**的——这是不可变性带来的直接优化红利。
> 可变对象不能这样做（改了属性 hashCode 就变了）。

> [!warning] 易错点
> `prehash=true` 会**增加构造开销**（每个对象都要算一次哈希，即使从不用作 key）。
> 因此**只对确实频繁作 key 的类型开启**，否则是净亏损。

> [!question] 自测
> 1. Immutables 由什么组成？生成什么？
> 2. 依赖的 scope 是什么？为什么？
> 3. 可以从哪些抽象类型生成？
> 4. 生成的类名规则？
> 5. IDE 里需要做什么？
> 6. 生成类自动包含哪些方法？
> 7. 创建对象的两种方式？
> 8. **`withX` 的语义？**
> 9. 四个增强注解各自的作用？
> 10. `@Value.Default` 与 `@Value.Parameter` 标注位置有什么差别？
> 11. `prehash` 的收益与代价？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

| 注解 / API | 作用 | 标注位置 |
|---|---|---|
| **`@Value.Immutable`** | 生成 `ImmutableX` | 接口 / 抽象类 / 注解 |
| **`@Value.Immutable(prehash = true)`** | **构造时预计算并缓存 hashCode** | 类型上 |
| **`@Value.Parameter`** | 生成 **`of(...)`** 静态工厂 | **abstract getter** |
| **`@Value.Default`** | 提供**默认值** | **非 abstract（有方法体）的 getter** |
| **`@Value.Auxiliary`** | 在 `equals/hashCode/toString` 中**忽略**该属性 | **abstract getter** |
| `@Value.Style` | 定制生成风格（前缀、后缀、可见性等） | 类型/包 |
| `@Value.Derived` | 派生属性（不进 builder，由其他属性计算） | abstract getter |
| `@Value.NaturalOrder` / `@Value.ReverseOrder` | `Comparable` 排序 | 类型上 |
| `@Value.Lazy` | 惰性计算并缓存的属性 | abstract getter |
| `ImmutableX.builder()` | **Builder 创建** | — |
| `ImmutableX.copyOf(obj)` | **从现有对象创建新对象** | — |
| `ImmutableX.of(...)` | 需要 `@Value.Parameter` | — |
| `obj.withXxx(value)` | **返回修改后的新对象** | — |
| `.addXxx(...)` / `.addAllXxx(...)` | Builder 上添加集合元素 | — |

**生成物清单（以 `Person` 为例）**：

| 生成物 | 说明 |
|---|---|
| `ImmutablePerson` | 不可变实现类 |
| `ImmutablePerson.Builder` | **step builder** |
| `toString()` / `equals()` / `hashCode()` | **值语义** |
| `builder()` / `copyOf()` | 静态工厂 |
| `withXxx(...)` | 每个属性一个 |
| 集合属性 | 返回不可变集合 |

---

### 补充 B 不可变对象的"修改"模型

> [!note] 补充
> 对应 3.1 的 `withX` 语义，这是理解不可变对象的关键。

```mermaid
flowchart LR
    A["person (age=30)"] -->|"withAge(31)"| B["新对象 (age=31)"]
    A -->|"copyOf"| C["副本 (age=30)"]
    A -.->|"仍然有效"| A
```

| 操作 | 是否改变原对象 | 返回值 |
|---|---|---|
| `person.getAge()` | 否 | 值 |
| （无 `setAge`） | — | **不存在** |
| `person.withAge(31)` | **否** | **新对象** |
| `ImmutablePerson.copyOf(person)` | 否 | 同值的新对象 |
| `person.getTags().add(...)` | 否（且**抛异常**：集合不可变） | — |

> [!note] 核心结论
> **"修改"不可变对象 = 创建一个"除该属性外完全相同"的新对象。**
> 因为内部可共享未变字段（`withX` 通常复用引用），开销远小于深拷贝。

> [!warning] 易错点
> `withX` 返回的是**新对象**——**必须接收返回值**：
> ```java
> person.withAge(31);          // ❌ 返回值被丢弃，person 没变
> person = person.withAge(31); // ✅ 正确（注意字段不能是 final 时才可重新赋值）
> ```
> 这是从可变对象思维转过来时最常犯的错误。

---

### 补充 C 与同类方案对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 方案 | 机制 | 是否生成新类 | 特点 |
|---|---|---|---|
| **Immutables** | **注解处理器**（编译期生成） | ✅ **生成 `ImmutableX`** | 功能最全（Builder、copyOf、with、集合、JSON 集成） |
| Lombok `@Value` / `@Builder` | 注解处理器（**就地修改 AST**） | ❌ 改原类 | 简洁，但**侵入字节码**、IDE 需插件、调试不便 |
| Java `record`（JDK 16+） | **语言原生** | ❌ 原类即不可变 | **零依赖**；但**没有 Builder**（需自己写或用 `@Builder`）、集合不自动不可变化 |
| AutoValue（Google） | 注解处理器 | ✅ 生成 `AutoValue_X` | 与 Immutables 最接近，功能略少 |
| Guava `ImmutableList` 等 | 库类型 | — | 只提供不可变**集合**，不是对象生成器 |
| 手写 `final` 类 | 人工 | — | 最可控，样板代码最多 |

**选型结论**：

1. **JDK 16+ 新项目、需求简单** → **`record`**（零依赖，语言原生）。
2. 需要 **Builder、默认值、集合不可变化、JSON 集成** → **Immutables**（功能最全）。
3. 想要最少代码、接受字节码侵入 → **Lombok**。
4. 已在用 Google 生态 → **AutoValue**。

> [!warning] Immutables 的固有代价
> 1. **需要 IDE 启用 annotation processing**（原文明示）—— 否则 IDE 里满屏红。
> 2. **生成代码不可见地进入构建**：调试时看到的是生成类，堆栈可能不直观。
> 3. **抽象类型 + 生成类**两层结构，心智负担高于 `record`。
> 4. 编译时间变长（注解处理器开销）。

> [!info] 记忆锚点
> 建议自己画一张"Immutables 生成关系图"：
> `抽象类型 Person（abstract getters）--@Value.Immutable--> ImmutablePerson（Builder / copyOf / withX / equals-hashCode-toString / 不可变集合）`。
> 核心结论：**Immutables 的价值是把"不可变对象"从手工样板变成编译期自动生成；记住三件事——生成类叫 `ImmutableX`、修改用 `withX`（返回新对象）、依赖 scope 是 `provided`。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. Immutables 由哪两部分组成？生成什么？
> 2. 依赖的 scope 是什么？为什么？
> 3. 可以从哪些抽象类型生成不可变对象？
> 4. 生成的类名规则是什么？
> 5. **IDE 中必须做什么设置？不做会怎样？**
> 6. 生成的类自动包含哪三个方法？它们的语义是什么？
> 7. 生成类位于哪个目录？
> 8. 创建对象的两种方式分别是什么？`copyOf` 的作用？
> 9. 不可变意味着什么？**"修改"用什么方法？语义是什么？**
> 10. `withX` 返回值被丢弃会怎样？
> 11. 集合属性是普通 List 还是不可变集合？
> 12. `@Value.Parameter` 的作用与标注位置？
> 13. **`@Value.Default` 的标注位置有什么特殊要求？为什么？**
> 14. `@Value.Auxiliary` 的效果？属性本身还在吗？
> 15. **`prehash=true` 的原理、收益与代价？为什么不可变才能这么做？**
> 16. 四个增强注解分别解决什么需求？
> 17. Immutables 与 Lombok / `record` 如何选型？
> 18. 使用 Immutables 的四个代价？

## 相关笔记

- **不可变对象**
- **注解处理器**
- **代码生成**
- **Immutables**
- **Builder模式**
- **值对象**
- **Java record**
- **Lombok**
- [[AutoValue]]
- **线程安全**
- **equals与hashCode**
- [[Maven]]

