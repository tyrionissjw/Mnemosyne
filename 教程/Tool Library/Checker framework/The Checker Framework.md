---
title: "The Checker Framework"
source: "357918e346161d67.txt"
author: ""
tags:
  - Java/静态分析
  - 类型系统
  - 编译期检查
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 597
---

# The Checker Framework – Pluggable Type Systems for Java

> [!abstract] 全文主线
> 一篇讲 **Checker Framework（可插拔类型系统）** 的入门文：
> **① 先讲怎么接进 Maven**（`2. Maven`：加依赖 + 用 `maven-compiler-plugin` 的 `annotationProcessor` 列出要启用的 checker）→
> **② 再给三个实战场景**：`3.` 用 Nullness Checker **避免 `NullPointerException`**、`4.` 用 `@Fenum` 把**散落常量当枚举用**、`5.` 用 Regex Checker **校验正则表达式合法性**。
> 一句话记忆：**Checker Framework = 在 Java 类型系统上"插拔"新的语义；错误在编译期暴露，而不是运行期崩溃。**

> [!info] 原文结构说明
> 语料保留到 `5. Regular Expressions` 的"编译时"（警告输出）为止，**各节的完整代码示例与警告原文在抽取中丢失**。
> 本笔记保留原文编号 `2 / 3 / 4 / 5`，缺失代码按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注，原文明确写出的结论原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 2 | Maven | 加依赖 + `annotationProcessor` 列出要启用的 checker |
| 3 | Avoiding NullPointerExceptions | `@NonNull` / `@Nullable` 让可能的 NPE 在编译期报警 |
| 4 | Proper Use of Constants as Enumerations | `@Fenum` 把分散常量聚成一个"假枚举"并约束传参 |
| 5 | Regular Expressions | Regex Checker 校验正则语法（如"至少一个捕获组"） |
| 补充 A | 依赖坐标与处理器清单 | 各 checker 的 processor 全名 |
| 补充 B | 常用 checker 一览 | Nullness / Regex / Fenum / Interning / Units … |
| 补充 C | 与同类工具对比 | Checker / ErrorProne / SpotBugs / IDE 检查 |

---

### 2 Maven

> [!note] 原文要点（原样保留）
> **前两个依赖项包含 checker 框架的代码，而后者是 Java 8 类的自定义版本，其中所有类型都由 checker 框架的开发人员正确注释。**
> **使用 Maven plugin 将 checker framework 作为一个可插拔的类型系统，`annotationProcessor` 列出了所有想用于代码检查的 checker。**

#### 2.1 三个依赖分别是什么

| 顺序 | 依赖 | 作用（原文表述） |
|---|---|---|
| 前两个 | `checker-qual`、`checker`（即 `checker-qual` + `checker`） | **包含 checker 框架的代码** |
| 后者（第三个） | **`jdk8`** | **Java 8 类的自定义版本**，其中**所有类型都由 checker 框架的开发人员正确注释** |

> [!note] 核心考点：为什么需要第三个依赖 `jdk8`
> JDK 自带的类库**没有** checker 需要的类型注解（如 `@Nullable`），checker 无法对 JDK API 做精确判断。
> 于是 Checker Framework 发布了**"已手工标注好的 JDK 8 类库"**（artifact `jdk8`），用它**替代**标准 JDK 参与编译，从而让 `String.split()` 这类 JDK 方法的空值、正则等语义可被检查。
> 这也是为什么它叫 **annotated JDK**——**不是 JDK 本身，而是一份"带注解的 JDK 副本"**。

```xml
<!-- 补充：标准依赖坐标 -->
<dependencies>
    <!-- ① 类型注解限定符（@Nullable / @NonNull / @Regex ...） -->
    <dependency>
        <groupId>org.checkerframework</groupId>
        <artifactId>checker-qual</artifactId>
        <version>3.45.0</version>
    </dependency>
    <!-- ② checker 框架本体（含各 checker 的 processor） -->
    <dependency>
        <groupId>org.checkerframework</groupId>
        <artifactId>checker</artifactId>
        <version>3.45.0</version>
    </dependency>
    <!-- ③ 带注解的 JDK（原文所说"Java 8 类的自定义版本"） -->
    <dependency>
        <groupId>org.checkerframework</groupId>
        <artifactId>jdk8</artifactId>
        <version>3.45.0</version>
    </dependency>
</dependencies>
```

#### 2.2 用 maven-compiler-plugin 装配（可插拔的关键）

> [!note] 原文要点
> 使用 **Maven plugin** 把 checker framework 作为**一个可插拔的类型系统**接入；
> **`annotationProcessor` 列出了所有想用于代码检查的 checker**。

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.13.0</version>
            <configuration>
                <source>1.8</source>
                <target>1.8</target>
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.checkerframework</groupId>
                        <artifactId>checker</artifactId>
                        <version>3.45.0</version>
                    </path>
                </annotationProcessorPaths>
                <annotationProcessors>
                    <!-- 列出所有想用于代码检查的 checker -->
                    <annotationProcessor>
                        org.checkerframework.checker.nullness.NullnessChecker
                    </annotationProcessor>
                    <annotationProcessor>
                        org.checkerframework.checker.regex.RegexChecker
                    </annotationProcessor>
                </annotationProcessors>
                <compilerArgs>
                    <arg>-Xbootclasspath/p:${org.checkerframework:jdk8:jar}</arg>
                </compilerArgs>
            </configuration>
        </plugin>
    </plugins>
</build>
```

**"可插拔（pluggable）"到底插在哪**：

| 环节 | 机制 |
|---|---|
| 挂载点 | Java 的 **注解处理器（annotation processing / JSR 269）** 机制 |
| 触发时机 | **`javac` 编译期**（不是运行期、不是独立 lint 阶段） |
| 开关方式 | 在 `annotationProcessors` 里**列出要启用的 checker 全限定类名**——列入即插上，删掉即拔下 |
| 生效范围 | 编译到哪就检查到哪；**不启用就零开销** |

> [!note] 核心结论
> **"插拔"的单位是 checker（一个个 processor），不是框架整体。** 想检查空指针就列 `NullnessChecker`，想检查正则就列 `RegexChecker`，可以同时列多个。

> [!warning] 易错点
> ① 用 `-Xbootclasspath/p` 指向 `jdk8` jar（即"带注解的 JDK"）才能对 JDK API 生效；忘了这步，checker 仍在跑但**对 JDK 方法的判断会降级**。
> ② `annotationProcessors` 一旦显式列出，就会**覆盖**默认的注解处理器发现机制——项目里其他注解处理器（如 Lombok、MapStruct）**必须一并列出**，否则它们会静默失效。
> ③ Checker Framework 会显著**拉长编译时间**，生产构建常放到独立 profile 里按需开启。

---

### 3 Avoiding NullPointerExceptions

> [!note] 原文要点（原样保留）
> **第一个场景：checker 框架用于指出 code 中可能出现 `NullPointerException`。**
> **下面代码声明 `@NonNull` 在函数 `countArgs` 中，但是 `main()` 方法的参数却可以是 `null` 因为注解 `@Nullable`。**
> **当编译代码时，如下警告信息：**（警告原文在抽取中丢失）

#### 3.1 场景复现

```java
// 补充：还原原文描述的示例
public class NullnessExample {

    // 形参声明为 @NonNull：这里不接受 null
    static int countArgs(@NonNull String arg) {
        return arg.split("\\s+").length;
    }

    public static void main(String[] args) {
        // args 来自命令行 / 外部，声明为 @Nullable → 可以为 null
        @Nullable String s = (args.length > 0) ? args[0] : null;
        System.out.println(countArgs(s));   // ❌ 编译期报错
    }
}
```

| 角色 | 注解 | 含义 |
|---|---|---|
| `countArgs` 的形参 | **`@NonNull`** | 该位置**不允许** null |
| `main` 中的变量 | **`@Nullable`** | 该值**可能**为 null |
| 冲突点 | 把 `@Nullable` 的值传给 `@NonNull` 的形参 | **类型限定符不兼容** |

#### 3.2 编译期输出什么

> [!note] 补充：典型编译错误形态
> ```
> [ERROR] .../NullnessExample.java:[13,36] error: [argument.type.incompatible]
>   incompatible types in argument.
>   found   : @Nullable String
>   required: @NonNull String
> ```
> 错误键 `argument.type.incompatible` 是 Nullness Checker 的**标准错误码**，含义：**实参的限定符（`@Nullable`）比形参要求的（`@NonNull`）更宽松**。

| 要素 | 说明 |
|---|---|
| 报错时机 | **编译期**（`mvn compile` 阶段即失败） |
| 报错层级 | 由 `javac` 的注解处理器报出，**等同于编译错误**，可选配成警告 |
| 修复方式 | ① 加 null 判断后收窄为 `@NonNull`；② 修改形参为 `@Nullable`；③ 加 `@SuppressWarnings("nullness")` |

> [!note] 核心考点
> **`NullPointerException` 从"运行期崩溃"提前到"编译期报错"**——这是 Nullness Checker 的全部价值。
> 它并不改变 Java 语法，只是在类型系统上**多挂了一层限定符**（`@Nullable` / `@NonNull`），由 checker 做**限定符子类型**的兼容性推导。

> [!warning] 易错点
> ① `@Nullable` / `@NonNull` 有**多个同名不同包**的实现（`javax.annotation`、`org.jetbrains.annotations`、`org.checkerframework.checker.nullness.qual`）。**必须用 checker 自带的 `org.checkerframework.checker.nullness.qual.*`，否则 checker 认不出来、静默失效。**
> ② 默认限定符取决于是否使用了 `@AnnotatedFor` 与 `-Anomsgtext` 等配置；老代码接入时**默认视为未标注**，误报/漏报都可能出现，需要逐步标注。
> ③ 字段的空值性在构造器结束时检查——构造器里可以先为 null，但**构造器结束时必须为 `@NonNull`**。

---

### 4 Proper Use of Constants as Enumerations

> [!note] 原文要点（原样保留）
> **可使用 `@Fenum` 注解将所有分散的常量组成在一起当做一个 Enum。**
> **当方法只能接受 planet 枚举值时，可如下注解。**
> **假设如此调用，checker 框架会有警告信息。**（示例与警告原文在抽取中丢失）

#### 4.1 问题与解法

| 问题 | 解法 |
|---|---|
| 遗留代码里散落着一堆 `public static final String/int` 常量，**语义上是一个枚举但类型上不是** | 用 **`@Fenum`（Fake Enum，假枚举）** 把它们**归成一组**，当作枚举来用 |
| 好处 | **不改动现有常量定义**（避免大范围重构），就能获得**类型安全的传参约束** |

```java
// 补充：还原示例
// ① 定义一组"假枚举"限定符
@Fenum("Planet")                       // 把所有带此注解的常量归为 Planet 组
public @interface Planet {}

// ② 把散落的常量标注成 Planet 组成员
public class Planets {
    public static final @Fenum("Planet") String MERCURY = "Mercury";
    public static final @Fenum("Planet") String VENUS   = "Venus";
    public static final @Fenum("Planet") String EARTH   = "Earth";
}

// ③ 方法只接受 Planet 组的枚举值
void describe(@Fenum("Planet") String planet) { ... }

// ④ 调用
describe(Planets.EARTH);      // ✅ OK
describe("Mars");             // ❌ 编译期警告/错误：不是 Planet 组成员
```

| 要素 | 说明 |
|---|---|
| 注解 | `@Fenum("组名")` |
| 标注位置 | 常量的**类型**上（`static final @Fenum("Planet") String X`） |
| 约束生效处 | 方法**形参**上标 `@Fenum("Planet")` → 只接受同组常量 |
| 违规后果 | 传字面量或其他组的常量 → **checker 给出警告信息**（原文明确） |

> [!note] 核心考点
> `@Fenum` 的价值是**"零改动的枚举化"**：老代码不能把 `String` 常量改成真 `enum`（会破坏 API、序列化、switch），但又要防止传错值——`@Fenum` 正好补这个位。
> 与真 `enum` 的区别：**`@Fenum` 只在编译期由 checker 约束，运行期仍是普通 `String`/`int`**。

> [!warning] 易错点
> ① `@Fenum` 的**组名字符串必须完全一致**（含大小写），拼错就变成另一组，约束静默失效。
> ② 它是**编译期约束**，通过反射传入的任意字符串**不会被拦截**。
> ③ 需要在 `annotationProcessors` 中启用 **`FenumChecker`**（`org.checkerframework.checker.fenum.FenumChecker`）才会检查。

---

### 5 Regular Expressions

> [!note] 原文要点（原样保留）
> **假设有个 string 变量用于存储正则表达式，并且至少有一个匹配的组（at least one matching group）。**
> **上面代码一个明显的错误，因为分配给 `FIND_NUMBERS` 变量的正则不匹配任何组。**
> **编译时**（会给出相应信息；原文后续在抽取中丢失）

#### 5.1 场景复现

```java
// 补充：还原示例
public class RegexExample {

    // 期望：这个正则至少有一个捕获组
    private static final @Regex(groups = 1) String FIND_NUMBERS = "\\d+";   // ❌ 没有捕获组

    public static void main(String[] args) {
        Pattern p = Pattern.compile(FIND_NUMBERS);
        Matcher m = p.matcher("abc 123");
        if (m.matches()) {
            System.out.println(m.group(1));   // 运行期会抛 IndexOutOfBoundsException
        }
    }
}
```

| 要素 | 说明 |
|---|---|
| 声明意图 | 变量用于存**正则表达式**，且**至少有一个匹配的组** → `@Regex(groups = 1)` |
| 实际赋值 | `"\\d+"` —— 匹配数字，**但没有任何捕获组** |
| 矛盾 | 声明"至少 1 个组" vs 实际"0 个组" |
| 后果 | 原来说法：这是**一个明显的错误**，`FIND_NUMBERS` **不匹配任何组** |
| 暴露时机 | **编译时**（checker 报出） |

> [!note] 补充：典型编译错误形态
> ```
> [ERROR] RegexExample.java:[6,60] error: [regex.invalid]
>   Invalid regular expression: expected 1 groups but the regular expression has 0 groups.
> ```
> 错误键 `regex.invalid`，含义：**`@Regex(groups = n)` 声明的组数与正则实际的捕获组数不符**。

**正确写法**（对照）：

```java
private static final @Regex(groups = 1) String FIND_NUMBERS = "(\\d+)";   // ✅ 有 1 个捕获组
private static final @Regex(groups = 2) String NAME_AGE     = "(\\w+):(\\d+)";
private static final @Regex String SIMPLE                   = "\\d+";     // ✅ 不限组数
```

| `@Regex` 参数 | 含义 |
|---|---|
| 无参 `@Regex` | 该字符串是**合法的正则表达式**（语法正确即可） |
| `groups = n` | 合法，**且恰好/至少包含 n 个捕获组**（原文场景用 `groups = 1`） |
| `@RegexBottom` | 非法正则的类型（内部底类型） |
| `@PolyRegex` | 多态：调用方的正则限定符传给被调用方 |

> [!warning] 易错点
> ① `@Regex` **只做静态检查**：正则来自配置文件、用户输入、字符串拼接时，checker **无从判断**，不会报错也不要指望它拦。
> ② 捕获组计数只数 **`( )` 捕获组**，非捕获组 `(?:...)` 不计入——写正则时别算错。
> ③ 需启用 **`RegexChecker`**（`org.checkerframework.checker.regex.RegexChecker`）。

> [!question] 自测
> 1. `@Regex(groups = 1)` 声明了什么？`"\\d+"` 为什么违例？
> 2. 为什么需要 `jdk8` 这个依赖？
> 3. `annotationProcessors` 里列出 checker 意味着什么？不列会怎样？
> 4. `@Fenum` 解决什么问题？它与真 `enum` 的差别？

---

### 补充 A 依赖坐标与 processor 全名清单

> [!note] 补充
> 语料未给出完整坐标与 processor 名，此处为复习用补全。

**A.1 Maven 坐标**

| artifactId | 用途 |
|---|---|
| `checker-qual` | 所有类型注解**限定符**（`@Nullable`、`@NonNull`、`@Regex`、`@Fenum`、`@Interned` …）。**编译期与运行期都可能需要，通常 `compile` scope** |
| `checker` | 框架本体 + 各 checker 的 **processor 实现** |
| `jdk8` | **带注解的 JDK 8 类库副本**（原文所说"Java 8 类的自定义版本"） |

> [!warning] 版本一致性
> 三个 artifact 的 **version 必须完全一致**，否则限定符与 processor 之间 ABI 不匹配，可能报奇怪的 `NoSuchMethodError` 或注解不识别。

**A.2 常用 processor 全限定名（填进 `annotationProcessors`）**

| Checker | processor 全限定名 | 检查什么 |
|---|---|---|
| Nullness | `org.checkerframework.checker.nullness.NullnessChecker` | 空指针（本文第 3 节） |
| Regex | `org.checkerframework.checker.regex.RegexChecker` | 正则表达式（本文第 5 节） |
| Fenum | `org.checkerframework.checker.fenum.FenumChecker` | 假枚举（本文第 4 节） |
| Interning | `org.checkerframework.checker.interning.InterningChecker` | `==` 比较应用 `equals` |
| Lock / GuardedBy | `...lock.LockChecker` | 锁的持有与并发访问 |
| Index | `...index.IndexChecker` | 数组/集合下标越界 |
| Units | `...units.UnitsChecker` | 单位（m / kg / s）一致性 |
| Tainting | `...tainting.TaintingChecker` | 污点传播（安全） |
| Signature | `...signature.SignatureFormatter`（组合用） | 方法签名字符串格式 |

---

### 补充 B 常用 checker 一览

> [!note] 补充
> 结构化补全，便于按需选 checker。

| Checker | 类型限定符 | 一句话 | 本文是否覆盖 |
|---|---|---|---|
| **Nullness** | `@Nullable` / `@NonNull` | 消除 `NullPointerException` | ✅ 第 3 节 |
| **Regex** | `@Regex(groups=n)` | 校验正则语法与捕获组数 | ✅ 第 5 节 |
| **Fenum** | `@Fenum("name")` | 散落常量当枚举用 | ✅ 第 4 节 |
| Interning | `@Interned` | 引用相等 vs 值相等 | 补充 |
| Lock | `@GuardedBy` | 锁保护检查 | 补充 |
| Index | `@IndexFor` / `@LTLengthOf` | 下标越界 | 补充 |
| Units | `@m` / `@kg` / `@s` | 物理量纲一致性 | 补充 |
| Tainting | `@Tainted` / `@Untainted` | 不可信数据传播 | 补充 |
| Format String | `@FormatMethod` | `String.format` 参数匹配 | 补充 |
| I18n | `@Localized` | 本地化字符串检查 | 补充 |
| Resource Leak | — | 资源未关闭 | 补充 |

---

### 补充 C 与同类工具对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 工具 | 检查时机 | 机制 | 强项 | 弱项 |
|---|---|---|---|---|
| **Checker Framework** | **编译期（javac 注解处理器）** | 可插拔**类型系统** + 类型限定符 | 检查**最深**、可证明性强（空值、正则、锁、单位） | 需手写注解，接入成本高，编译变慢 |
| Error Prone | 编译期 | Google 的 javac 插件，模式匹配 | 无需注解、开箱即用，含大量 bug pattern | 不做跨方法的类型推导，深度有限 |
| SpotBugs / FindBugs | 字节码**静态分析**（编译后） | 字节码模式匹配 | 无需源码注解，跑得快，可扫老代码 | 有**误报**，无法证明"不可能发生" |
| IDE 检查（IntelliJ Inspection） | 编辑期 | 内置数据流分析 | 反馈最快，零配置 | 不进 CI，标准不统一 |
| NullAway（Uber） | 编译期（Error Prone 插件） | 轻量空值检查 | **专注 NPE、性能开销小**、渐进接入 | 只做空值，覆盖面窄 |

**选型结论**：

1. 只想要"少写点 NPE" → **NullAway** 或 IDE 检查（成本最低）。
2. 想要**强保证**且愿意投入标注 → **Checker Framework**（唯一能证明"这里不可能 NPE"的工具）。
3. 老项目无注解、想立刻扫出问题 → **SpotBugs**。
4. 新项目想零配置防坑 → **Error Prone**。
5. 四者可**叠加**：CI 里 Error Prone + SpotBugs + Checker（按需 profile）。

> [!info] 记忆锚点
> 建议自己画一张"三种错误发现时机"的时间轴：**编辑期（IDE）→ 编译期（Checker / Error Prone）→ 编译后（SpotBugs）→ 运行期（崩溃）**。
> 核心结论：**错误发现得越早，修复成本越低；Checker Framework 把一整类运行期崩溃（NPE、正则越界、单位错误）搬到了编译期。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. Checker Framework 的"可插拔"具体插在 Java 的什么机制上？
> 2. 三个 Maven 依赖分别是什么？第三个（`jdk8`）为什么必须存在？
> 3. 启用某个 checker 的具体配置项叫什么？填什么内容？
> 4. 显式配置 `annotationProcessors` 会带来什么副作用？
> 5. 第 3 节的冲突是什么？`@NonNull` 与 `@Nullable` 分别标在哪？
> 6. Nullness Checker 报出的错误码是什么？含义？
> 7. 为什么 `@Nullable` 注解的包名很关键？
> 8. `@Fenum` 解决什么问题？为什么叫"假枚举"？
> 9. `@Fenum` 与真 `enum` 在运行期的区别？
> 10. `@Regex(groups = 1)` 的含义是什么？`"\\d+"` 为何违例？
> 11. `@Regex` 能拦住运行时从配置文件读入的非法正则吗？
> 12. 非捕获组 `(?:...)` 计入 `groups` 吗？
> 13. 三个 artifact 的版本为什么要一致？
> 14. Checker Framework 与 SpotBugs 的根本区别是什么？
> 15. 编译变慢怎么在生产构建里规避？

## 相关笔记

- **静态分析**
- **注解处理器**
- **类型系统**
- **空指针异常**
- **正则表达式**
- **枚举**
- [[Maven]]
- **编译期检查**
- **ErrorProne**
- **SpotBugs**
- **JSR305**

