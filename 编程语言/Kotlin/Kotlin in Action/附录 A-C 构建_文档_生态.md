---
title: "附录 A-C 构建、文档与生态"
source: "Kotlin in Action (2nd Edition) (Good Converted) (Sebastian Aigner, Roman Elizarov etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "Sebastian Aigner, Roman Elizarov"
book: "Kotlin in Action 2nd"
tags:
  - 编程语言
  - Kotlin
  - 复习笔记
date: 2026-10-03
type: review-note
pages: "595-606"
status: 精读完成
rating: 核心必复习
source_chars: 20259
---

# 附录 A-C 构建、文档与生态

> [!abstract] 本附录主线
> 三个附录分别回答「**代码怎么构建 → 怎么留下文档 → 生态里有什么现成的轮子**」：
> 1. **附录 A 构建 Kotlin 项目** —— 首选 [[Gradle]]（Kotlin DSL），脚本看四块：`plugins` / `repositories` / `dependencies` / `kotlin { jvmToolchain }`；`kapt` 用于兼容 Java 注解处理器，Kotlin 原生框架则走 [[KSP]]；[[Maven]] 用 `kotlin-archetype-jvm`  archetype，**混编 Java/Kotlin 时必须让 Kotlin 插件先跑**。
> 2. **附录 B 文档** —— [[KDoc]] 语法 = `/** ... */` + **Markdown 方言** + `@tag`；引用声明用**方括号** `[a]`，自定义链接文字用**两对方括号** `[标签][全限定名]`。
> 3. **附录 C 生态** —— 按用途分类的第三方库清单：测试、覆盖率、基准、DI、服务端、序列化、数据库、并发、UI。
>
> **一句话记忆**：构建靠 Gradle Kotlin DSL，反射/协程要**显式加依赖**，注解处理 Kotlin 侧用 KSP、Java 侧用 kapt，文档用 KDoc，轮子直接查附录 C 的分类清单。

> [!tip] 复习建议
> - 附录 A 只记「**一份最小可用 `build.gradle.kts` 模板**」+「**哪些能力需要额外加依赖**」（反射 `kotlin("reflect")`、协程 `kotlinx-coroutines-core`、测试 `kotlin("test")`）。
> - 附录 B 只记 **9 个常用 tag** 的名字与用途，其余查文档。
> - 附录 C 当成**选型速查表**：先定位类别，再对比 2-3 个候选库的定位差异。

---

## 本附录结构概览

| 编号 | 主题 | 页码 | 核心问题 |
|---|---|---|---|
| A | Building Kotlin projects | p595 | Kotlin 代码怎么用 Gradle/Maven 构建？ |
| A·Gradle | 用 Gradle 构建 | p595-598 | 标准 `build.gradle.kts` 长什么样？ |
| A·注解处理 | 使用注解处理的项目 | p597-598 | KSP 与 kapt 怎么选、怎么配？ |
| A·Maven | 用 Maven 构建 | p598-599 | Maven 手动接入的三步是什么？ |
| B | Documenting Kotlin code | p600 | KDoc 怎么写？文档怎么生成？ |
| B·注释 | 编写 Kotlin 文档注释 | p600-601 | KDoc 语法与 tag 有哪些？ |
| C | 生态清单 | p602-606 | 各类需求有哪些成熟库？ |

---

## appendix A. Building Kotlin projects（p595）

> [!abstract] 附录 A 主线
> 本附录讲解如何用 **[[Gradle]]** 与 **[[Maven]]**（Kotlin 项目最常用的两个构建系统）构建 Kotlin 代码。

---

### Building Kotlin projects with Gradle（p595）

> [!note] 定位：Gradle 是 Kotlin 项目的**事实标准**
> 构建 Kotlin 项目的**推荐**系统是 Gradle。它已成为 Kotlin 项目**事实上（de facto）的标准**构建系统。优势来自：
>
> | 优势 | 机制 |
> |---|---|
> | 灵活的项目模型 | flexible project model |
> | 出色的构建性能 | 得益于**增量构建（incremental builds）**、**长驻构建进程（Gradle daemon）**及其他高级技术 |

#### 构建脚本语言：Kotlin DSL（p595）

| 选项 | 说明 |
|---|---|
| **Kotlin**（`build.gradle.kts`） | Gradle 已选择 Kotlin 语法作为**新构建脚本项目的默认与推荐方式**；本书也用它 |
| Groovy | 同样支持 |

> [!tip] 用 Kotlin DSL 的附带好处
> 你的**构建配置**与**实际应用**用**同一种语言**写成 —— 构建脚本也能享受 IDE 补全，且不需要在两套语法间切换。

#### 建项目的最快方式（p595）

IntelliJ IDEA **内建的项目向导**（见图 A.1）：
- 菜单路径：`File > New... > Project`
- 或在欢迎界面点 **New Project** 按钮

> [!info] 建议复习原书图表：第 596 页 - 图 A.1
> 核心结论：IntelliJ IDEA 的**新建项目向导**能一站式配好带 Kotlin 支持的 Gradle 项目——**不需要手写 `build.gradle.kts` 骨架**。

#### 标准 Gradle 构建脚本（p596-597）

```kotlin
plugins {
    kotlin("jvm") version "YOUR_KOTLIN_VERSION"    ❶
    application
}

group = "org.example"
version = "1.0-SNAPSHOT"

repositories {
    mavenCentral()
}

dependencies {                                     ❷
    testImplementation(kotlin("test"))             ❸
}

tasks.test {
    useJUnitPlatform()
}

kotlin {
    jvmToolchain(20)
}

application {
    mainClass.set("MainKt")
}
❶ Applies the Kotlin Gradle plug-in and specifies the Kotlin version
❷ The Kotlin standard library is implicitly added; there is no need to specify it here.
❸ Adds the Kotlin test library as a dependency
```

| 块 / 行 | 作用 |
|---|---|
| `❶ kotlin("jvm") version "YOUR_KOTLIN_VERSION"` | 应用 **Kotlin Gradle 插件**并**指定 Kotlin 版本** |
| `application` | 应用 application 插件（生成可运行应用，配合下方 `mainClass`） |
| `group` / `version` | 坐标：`org.example` / `1.0-SNAPSHOT` |
| `repositories { mavenCentral() }` | 依赖仓库 |
| `❷ dependencies` | **Kotlin 标准库被隐式加入**，这里**无需**声明 |
| `❸ testImplementation(kotlin("test"))` | 加入 **Kotlin 测试库**依赖 |
| `tasks.test { useJUnitPlatform() }` | 测试任务使用 **JUnit Platform** |
| `kotlin { jvmToolchain(20) }` | 指定 **JVM 工具链版本 20** |
| `application { mainClass.set("MainKt") }` | 指定主类 |

#### 默认源码目录约定（p597）

| 用途 | 目录 |
|---|---|
| Kotlin **生产**源码 | `src/main/kotlin` |
| Kotlin 与 Java **生产**源码（混放） | `src/main/java` |
| Kotlin **测试**源码 | `src/test/kotlin` |
| Java **测试**源码 | `src/test/java` |

> [!tip] 迁移建议
> 在**既有项目**里引入 Kotlin 时，**使用单一源码目录**（如统一放 `src/main/java`）可以**降低把 Java 文件转成 Kotlin 时的阻力（friction）**。

#### 需要显式添加的依赖（p597-598）

| 用到的能力 | 要加的依赖 | 备注 |
|---|---|---|
| **Kotlin 反射**（第 12 章） | `implementation(kotlin("reflect"))` | 加在 `dependencies` 段 |
| **Kotlin 协程**（本书第三部分） | `implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.7.3")` | 版本号示例为 **1.7.3** |
| 目标平台含 **Android** | 额外加 `implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")` | 同上版本 |
| 查最新版 | `https://github.com/Kotlin/kotlinx.coroutines` | 以文档为准 |

> [!warning] 易错点：协程与反射都不在标准库里
> 标准库是**隐式**加入的（❷ 原文明确说明），但 **kotlin-reflect** 与 **kotlinx-coroutines** 必须**自己写 `implementation(...)`**，忘了会直接编译失败。

---

### Building projects that use annotation processing（p597）

> [!abstract] 本节主线
> 有些 Kotlin 框架依赖**符号处理（symbol processing）**在编译期**内省并生成代码**。这类项目用 **[[KSP]]（Kotlin Symbol Processing API）**；如果你用的是**做注解处理的 Java 框架**，则用 **[[kapt]]**。

#### 走 KSP 的框架（p597-598）

| 框架 | 主页 |
|---|---|
| **koin** | `https://insert-koin.io/` |
| **kotlin-inject** | `https://github.com/evant/kotlin-inject` |
| **Ktorfit** | `https://foso.github.io/Ktorfit/` |

- 添加 KSP 支持：按 KSP 项目页的安装说明操作 → `https://github.com/google/ksp`

#### 走 kapt 的情形（p598）

> [!note] kapt 定位
> **`kapt` 是 Kotlin 注解处理工具，与 Java 库向后兼容（backward compatible with Java libraries）**。它需要在构建脚本里启用 —— 在 `plugins` 块加这一行：

```kotlin
kotlin("kapt") version "YOUR_KOTLIN_VERSION"
```

**依赖配置写法（以 Dagger 为例）**：

```kotlin
dependencies {
    implementation("com.google.dagger:dagger:2.46.1")
    kapt("com.google.dagger:dagger-compiler:2.46.1")
}
```

| 场景 | 配置名 |
|---|---|
| 主源码的注解处理 | `kapt(...)` |
| `androidTest` 源码 | `kaptAndroidTest(...)` |
| `test` 源码 | `kaptTest(...)` |

> [!warning] 迁移易错点：kapt 与 apt 不能并存
> 如果你有一个**已使用注解处理的 Java 项目**并正在引入 Kotlin，**必须移除已有的 `apt` 工具配置**。
> 原因：**kapt 同时处理 Java 和 Kotlin 类**，留着两个独立的注解处理工具是**冗余的**。

---

### Building Kotlin projects with Maven（p598）

> [!abstract] 本节主线
> Kotlin 同样支持 [[Maven]]。最快方式：使用 **`org.jetbrains.kotlin:kotlin-archetype-jvm`** archetype 创建 Kotlin Maven 项目；对**既有 Maven 项目**，在 Kotlin IntelliJ IDEA 插件里选 **`Tools > Kotlin > Configure Kotlin in Project`**。

#### 手动为 Kotlin 项目加 Maven 支持：三步（p598-599）

1. **添加 Kotlin 标准库依赖**（group ID `org.jetbrains.kotlin`，artifact ID **`kotlin-stdlib`**）；
2. **添加 Kotlin Maven 插件**（group ID `org.jetbrains.kotlin`，artifact ID **`kotlin-maven-plugin`**），并**配置其在 `compile` 与 `test-compile` 阶段执行**；
3. **配置源码目录**（如果你希望把 Kotlin 代码放在与 Java 源码**分离的 source root**）。

> [!note] 原文未给完整 pom.xml（因篇幅）
> 完整示例见在线文档：`https://kotlinlang.org/docs/maven.html`。

> [!warning] 必背考点：混合 Java/Kotlin 项目里 Kotlin 插件必须**先**跑
> 在混合 Java/Kotlin 项目中，需要配置 **Kotlin 插件运行在 Java 插件之前**。原因：
> - **Kotlin 插件能解析 Java 源码**；
> - 而 **Java 插件只能读 `.class` 文件**；
> - 因此 **Kotlin 文件必须先被编译成 `.class`**，Java 插件才能跑。
>
> 配置示例见：`http://mng.bz/v8Op`

---

## appendix B. Documenting Kotlin code（p600）

> [!abstract] 附录 B 主线
> 本附录覆盖两件事：**为 Kotlin 代码写文档注释**，以及**为 Kotlin 模块生成 API 文档**。

---

### Writing Kotlin documentation comments（p600）

> [!note] KDoc 三要素
> 1. 以 **`/**`** 开头（`KDoc` 注释）；
> 2. 用 **以 `@` 开头的 tag** 来记录声明的特定部分（类似你熟悉的 Javadoc）；
> 3. 注释正文用 **Markdown 的一种方言**（`https://daringfireball.net/projects/markdown`）书写。
>
> 此外，KDoc 还支持若干**附加约定**来引用文档元素（例如**函数参数**），让写注释更省事。

#### Listing B.1 最简单的 KDoc 注释（p600）

```kotlin
/**
 * Calculates the sum of two numbers, [a] and [b]
 */
fun sum(a: Int, b: Int) = a + b
```

#### 引用声明的语法（p600）

| 情形 | 写法 |
|---|---|
| 一般引用（如引用被注释函数的参数） | 用**方括号**把名字括起来：`[a]`、`[b]`；也可用来引用**其他声明** |
| 该声明**已在本文件 import** | **直接用名字**即可 |
| 未 import | 用**全限定名**（fully qualified name） |
| 需要**自定义链接文字** | 用**两对方括号**：**标签放第一对，声明名放第二对** → `[an example] [com.mycompany.SomethingTest.simple]` |

#### Listing B.2 带 tag 的复杂示例（p600-601）

```kotlin
/**
 * Performs a complicated operation.
 *
 * @param remote If true, executes operation remotely       ❶
 * @return The result of executing the operation            ❷
 * @throws IOException if remote connnection fails          ❸
 */
fun somethingComplicated(remote: Boolean): ComplicatedResult { /* ... */ }

❶ Documents a parameter
❷ Documents the return value
❸ Documents a possible exception
```

> [!warning] 原文笔误标注
> 上例 `❸ @throws IOException if remote connnection fails` 中 **`connnection` 多了一个 `n`**（原文 OCR/排版笔误），正确拼写应为 `connection`。代码按原文原样保留，此处仅作标注。

#### KDoc 支持的 tag 清单（p601）

| Tag | 用途 |
|---|---|
| `@param parameterName` / `@param[parameterName]` | 记录函数的**值参数**，或泛型构造的**类型参数** |
| `@return` | 记录函数的**返回值** |
| `@constructor` | 记录类的**主构造函数** |
| `@receiver` | 记录**扩展函数或扩展属性的接收者（receiver）** |
| `@property propertyName` | 记录在**主构造函数中声明**的类的属性 |
| `@throws ClassName` / `@exception ClassName` | 记录函数**可能抛出的异常**；tag 的值是**要包含的方法的全限定名** |
| `@see otherSymbol` | 在文档的 **“See Also”** 块中加入对另一个类/函数的引用 |
| `@author` | 指定**作者** |
| `@since` | 指定该被文档元素**被引入的版本** |
| `@suppress` | 把该声明**从生成的文档中排除** |

> [!note] 完整 tag 列表
> 见 `https://kotlinlang.org/docs/kotlin-doc.html`（原文说「KDoc supports the following tags, among others」——**上表并未穷尽**）。

---

### From Javadoc to KDoc（p601）

> [!abstract] 本节主线
> 除了**语法差异**（KDoc 用 **Markdown**，Javadoc 用 **HTML**），从 Javadoc 转过来还有若干**值得指出的特性**。

#### Javadoc 中不被 KDoc 支持的 tag（p601-602）

| Javadoc tag | KDoc 中的对应 |
|---|---|
| `@deprecated` | 被 `@Deprecated` **注解**取代 |
| `@inheritdoc` | **不支持** —— 因为在 Kotlin 中，文档注释**总是被重写（overriding）声明自动继承** |
| `@code`、`@literal`、`@link` | 被**相应的 Markdown 格式**取代 |

> [!tip] Kotlin 团队推荐的文档风格（重要）
> **优先**在文档注释的**正文文字里**直接说明函数的参数与返回值（如 **Listing B.1** 所示）。
> **只有**当某个参数或返回值**语义复杂、需要与正文明确分开**时，才推荐使用 tag 写法（如 **Listing B.2**）。

---

### Rendered documentation in IntelliJ IDEA and Android Studio（p602）

> [!note] 渲染视图（Rendered View）
> 除了为 KDoc 注释中的符号提供**语法高亮**与**导航**，IntelliJ IDEA 与 Android Studio 还提供**渲染视图选项**：
> 1. 把光标悬停在 KDoc 注释**旁的行号附近**；
> 2. 选择 **Toggle Rendered View** 选项。
>
> 效果：注释外观变为**变宽字体（variable-width font）**，并**就地渲染引用与超链接**。

> [!tip] 什么时候最好用
> 浏览**库的源码**或**其他只读代码**时特别方便 —— 它让**文档与实现之间的区分更加明显**。

---

### Generating API documentation（p602）

> [!abstract] 本节主线
> Kotlin 的文档生成工具叫 **[[Dokka]]**（`https://github.com/Kotlin/dokka`）。

#### Dokka 的能力（p602）

| 能力 | 说明 |
|---|---|
| **跨语言支持** | 与 Kotlin 一样，**完全支持** Java/Kotlin 混合项目 |
| **同时读懂两种注释** | 能读 **Java 代码里的 Javadoc 注释**与 **Kotlin 代码里的 KDoc 注释** |
| **统一输出** | 生成覆盖**整个模块 API** 的文档，**无论其中每个类用什么语言写成** |
| **多种输出格式** | 包括**普通 HTML** 与 **Javadoc 风格 HTML**（后者对所有声明使用 **Java 语法**，展示**如何从 Java 访问这些 API**） |

#### 运行方式与最小配置（p602-603）

| 运行方式 | 说明 |
|---|---|
| 命令行 | 可作为**独立工具**运行 |
| Gradle / Maven 构建脚本 | 可作为构建的一部分 |
| **推荐方式** | **把 Dokka 插件加到你模块的 Gradle 构建脚本** |

> [!note] 版本对齐
> Dokka 的**版本方案遵循 Kotlin 的版本方案**（versioning follows the Kotlin versioning scheme）。

```kotlin
plugins {
    id("org.jetbrains.dokka") version "YOUR_KOTLIN_VERSION"
}
```

> [!info] 进阶配置
> 如何按支持的格式生成文档、如何指定额外的生成选项，见 Dokka 文档：`https://kotlinlang.org/docs/dokka-introduction.html`。该文档也说明了如何把 Dokka 作为**独立工具**运行或**集成进 Maven 构建脚本**。

---

## appendix C. The Kotlin ecosystem（p604）

> [!abstract] 附录 C 主线
> 多年来 Kotlin 培育了广泛的**库、框架与工具**生态。本附录给出一些**指引（pointers）**帮你探索这个生态。
>
> **重要提醒（两句）**：
> 1. 生态**持续演进与扩张**，**书不是**提供「始终最新的可用库视图」的理想媒介 —— **在线资源更合适**：GitHub 的 Kotlin topic 页 `https://github.com/topics/kotlin`，以及社区维护的清单 **“Kotlin is Awesome”** `https://kotlin.link/`。
> 2. Kotlin 与**整个 Java 库生态完全兼容**：找不到合适的 Kotlin 库时，**挑一个 Java 库完全没问题**；有些 Java 库甚至提供 **Kotlin 专属扩展**，给出更干净、更地道的 API。

### 生态大类总览（p604）

| # | 类别 | 本笔记对应小节 |
|---|---|---|
| 1 | **Testing** 测试 | 见下 |
| 2 | **Code coverage** 代码覆盖率 | 见下 |
| 3 | **Benchmarking** 基准测试 | 见下 |
| 4 | **Documentation** 文档 | 见下（= 附录 B 的 Dokka） |
| 5 | **Dependency injection** 依赖注入 | 见下 |
| 6 | **Networked applications** 网络应用 | 见下 |
| 7 | **Serialization** 序列化 | 见下 |
| 8 | **Database access** 数据库访问 | 见下 |
| 9 | **Concurrent programming** 并发编程 | 见下 |
| 10 | **User interface development** UI 开发 | 见下 |

---

### Testing（p604）

| 库 | 主页 | 定位 |
|---|---|---|
| **JUnit** / **TestNG** | — | 久经考验的主流框架，**与 Kotlin 配合良好** |
| **Kotest** | `https://github.com/kotest/kotest` | **灵活的**测试框架，支持**多种不同的测试写法布局（layouts）**；本书 **13.4.1** 讨论 [[DSL]] 时已出现过 |
| **MockK** | `https://github.com/mockk/mockk` | 提供 [[DSL]]，用来描述系统中某些部分的**简化实现**——即 **mocking** 技术 |
| **Mockito-Kotlin** | `https://github.com/mockito/mockito-kotlin` | 若你已熟悉 **Mockito**，它提供**辅助函数**让该框架在 Kotlin 里用起来更自然 |

---

### Code coverage（p605）

> [!note] 覆盖率的定义（原文给的定义，可当名词解释记）
> **代码覆盖率**衡量的是：运行自动化测试时**被执行的代码行数**，相对于**程序中总行数**的比例。用途是了解**代码库里到底有多少代码真正被测到了**。

| 库 | 主页 | 作用 |
|---|---|---|
| **Kover** | `https://github.com/Kotlin/kotlinx-kover` | 让你在 Kotlin 项目上使用 **JaCoCo** 之类的**覆盖率代理（coverage agents）**；生成**详细报告** |

Kover 报告能帮你回答三个问题：

1. 有多少行被自动化测试**覆盖**；
2. 代码库中**哪些子系统还需要补充测试**；
3. 哪些部分**已有充足覆盖**。

---

### Benchmarking（p605）

| 库 | 主页 | 作用 |
|---|---|---|
| **kotlinx.benchmark** | `https://github.com/Kotlin/kotlinx-benchmark` | 提供**便捷方式把同一段代码跑很多次**，以详细测试代码性能 |

两个关键特性：

- **自动考虑**可能**扭曲测量结果**的因素，例如 **warm-up 时间**与**可能的运行时优化**；
- 提供**详细的性能报告**。

---

### Documentation（p605）

| 库 | 主页 | 定位 |
|---|---|---|
| **Dokka** | `https://github.com/Kotlin/dokka` | Kotlin 项目**事实上的标准**文档引擎（附录 B 已讲过） |

覆盖范围：**纯 Kotlin** / **Kotlin 与 Java 混合** / 使用 **Kotlin Multiplatform** 的项目；支持**多种输出格式**。

---

### Dependency injection（p605）

> [!note] 两个核心模式（原文措辞）
> **依赖注入（dependency injection）** 与 **控制反转（inversion of control）** 是面向对象系统中使用的**两个核心编程模式**。

| 分类 | 库 | 主页 | 特点 |
|---|---|---|---|
| Kotlin 系 | **Koin** | `https://insert-koin.io/` | 提供 **Kotlin DSL** 配置依赖 |
| Kotlin 系 | **Kodein** | `https://github.com/kosi-libs/Kodein` | 提供 **Kotlin DSL** 配置依赖 |
| Java/通用系 | **Spring**、**Guice**、**Dagger Hilt** | — | 这些依赖注入框架**同样与 Kotlin 配合良好** |

---

### Networked applications: Servers and clients（p605-606）

| 库 | 主页 | 定位与特点 |
|---|---|---|
| **Ktor**（JetBrains） | `https://ktor.io/` | 现代而简洁的框架，用于创建**异步的客户端与服务端**应用；**完全拥抱 Kotlin 语言习惯**，底层并发机制**完全构建在协程之上**；通过**插件系统**可扩展（易与模板、序列化、认证授权、监控等既有库集成） |
| **Ktorfit** | `https://github.com/Foso/Ktorfit` | 用流行范式扩展 Ktor，例如 **Retrofit 风格 API**（`http://square.github.io/retrofit`），在 **Android 开发**中尤为流行 |
| **http4k** | `https://http4k.org/` | 提供**函数式风格**的抽象来处理 HTTP 服务，**既作服务端也作客户端** |
| **Spring** | `https://spring.io/guides/tutorials/spring-boot-kotlin` | **开箱即用**地包含 Kotlin 支持与扩展 |
| **Quarkus** | `https://quarkus.io/guides/kotlin` | 对使用 Kotlin 提供**一等（first-class）支持** |
| **Vert.x** | `https://vertx.io/docs/vertx-core/kotlin/` | 同样提供 Kotlin 一等支持 |

> [!tip] 选型记忆
> **纯 Kotlin / 协程原生 → Ktor**（Android 上想用 Retrofit 风格 → **Ktorfit**）；**函数式 HTTP → http4k**；**企业级既有栈 → Spring / Quarkus / Vert.x**（三者均有官方 Kotlin 支持）。

---

### Serialization（p606）

> [!note] 上下文
> 第 12 章你已经**自己搭过一个 JSON 序列化库**；但**生产应用**里通常应使用**成熟且经过优化的库**。

| 库 | 主页 | 定位 |
|---|---|---|
| **Kotlin Serialization** | `https://github.com/Kotlin/kotlinx.serialization` | JetBrains 开发；提供**编译器插件**生成**高性能**的序列化/反序列化代码 |
| **Moshi** | `https://github.com/square/moshi/` | **社区维护**；提供 JSON 的解析与编码功能，API 干净 |

Kotlin Serialization 支持的格式：**不止 JSON**，还包括 **Protobuf**、**CBOR** 以及**额外的社区贡献格式**。

---

### Database access（p606）

| 库 | 主页 | 定位 |
|---|---|---|
| **Exposed** | `https://github.com/jetbrains/Exposed` | **JetBrains 自己做的**；一个 **SQL 生成框架**（本书中讨论过几次） |
| **SQLDelight** | `https://github.com/cashapp/sqldelight` | **把 ORM 的典型思路反过来**：**从 SQL 查询生成类型安全的 Kotlin API** |
| **Hibernate** | `https://hibernate.org/` | 传统 **Java 选项** |
| **jOOQ** | `https://www.jooq.org/` | 传统 **Java 选项** |

> [!note] 思路对比（复习要点）
> - **Exposed**：用 Kotlin DSL **生成 SQL**（代码 → SQL）；
> - **SQLDelight**：**反过来** —— 从 **SQL 语句**生成**类型安全的 Kotlin API**（SQL → 代码）；
> - **Hibernate / jOOQ**：沿用 Java 生态的成熟方案。

---

### Concurrent programming（p606）

| 库 | 主页 | 定位 |
|---|---|---|
| **kotlinx.coroutines** | `https://github.com/Kotlin/kotlinx.coroutines` | Kotlin 并发的**主要支撑库**（本书第三部分的主角） |
| **AtomicFU**（`kotlinx.atomicfu`） | — | 提供**原子引用与原子操作**；API 设计**符合 Kotlin 习惯**；还适用于 Kotlin 的**非 JVM 目标平台**（那里可能没有 Java 基本类型） |
| **kotlinx.collections.immutable** | `https://github.com/Kotlin/kotlinx.collections.immutable` | 提供**不可变持久化集合**——`Collection` 接口的一种**不同实现**：可以创建不可变集合的**修改后副本**，而**无需承担分配一个完整新集合的性能代价** |
| **Turbine** | `https://github.com/cashapp/turbine` | [[Flow]] 的**测试库**；提供便捷函数来测试基于流的 API 的行为，**自动**为**单个或多个流**调用你的验证代码 |

> [!tip]  immutable collections 的适用场景
> 这些集合是**通用**的，但在**并发编程**场景下**尤其出彩（shine especially）**——不可变 + 结构共享，天然免锁。

---

### User interface development（p606）

| 库 | 主页 | 定位 |
|---|---|---|
| **Compose Multiplatform** | `https://jb.gg/compose` | JetBrains 出品；**现代声明式 UI 框架**，基于 Google 的 **Jetpack Compose** |

能力：

- 用强调**可复用 UI 组件**的 **Kotlin DSL** 在 **JVM 上开发漂亮的桌面应用**；
- 构建**共享的移动端 UI**，可运行在 **Android、iOS 及其他平台**。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 为什么 Gradle 是 Kotlin 项目的推荐构建系统？它靠哪两项机制获得出色构建性能？
> 2. Gradle 构建脚本可以用哪两种语言？本书用哪种、为什么？
> 3. 用 IntelliJ IDEA 新建 Kotlin Gradle 项目的两条入口路径是什么？
> 4. 标准 `build.gradle.kts` 里 `kotlin("jvm") version "..."` 这一行做什么？`❷` 那条注释说明了什么（标准库要不要写）？
> 5. `kotlin { jvmToolchain(20) }` 指定的是什么？`tasks.test { useJUnitPlatform() }` 又是什么？
> 6. 默认 Kotlin 生产/测试源码目录分别是哪四个？
> 7. 用到反射、协程（JVM / Android）时分别要加哪三条依赖？协程示例版本号是多少？
> 8. 哪些框架走 KSP？KSP 的项目页在哪？
> 9. kapt 的定位是什么（与 Java 库的关系）？启用它要在 `plugins` 块加哪一行？
> 10. `kapt` / `kaptAndroidTest` / `kaptTest` 三个配置分别对应哪些源码集？
> 11. 把 Kotlin 引入一个已用 apt 的 Java 项目时，必须做什么？为什么两个工具并存是冗余的？
> 12. Maven 接入 Kotlin 的**三步**分别是什么？`kotlin-stdlib` / `kotlin-maven-plugin` 的 group ID 是什么？插件要在哪两个阶段执行？
> 13. 混合 Java/Kotlin 的 Maven 项目里，为什么 Kotlin 插件必须**先于** Java 插件运行？
> 14. KDoc 注释以什么开头？正文用什么语法？引用一个声明用什么符号？
> 15. 想给 KDoc 链接指定自定义文字，语法是什么？举个原文例子。
> 16. `@constructor` / `@receiver` / `@property` / `@since` / `@suppress` 各自记录什么？
> 17. `@throws` 的 tag 值应该写什么（是否要全限定名）？
> 18. Javadoc 的 `@deprecated` / `@inheritdoc` / `@code @literal @link` 在 KDoc 里分别怎么处理？`@inheritdoc` 为什么不需要？
> 19. Kotlin 团队推荐的「参数与返回值」文档风格是什么？什么时候才该用 tag？
> 20. 在 IntelliJ IDEA / Android Studio 里怎么打开 KDoc 的渲染视图？它有什么用？
> 21. Dokka 能读哪两种注释？支持哪两类 HTML 输出？Javadoc 风格 HTML 的目的是什么？
> 22. Dokka 的版本号跟谁对齐？最小 Gradle 配置怎么写？
> 23. 附录 C 的十大类目分别是什么？请默写出全部十个。
> 24. 测试类目里 Kotest / MockK / Mockito-Kotlin 各自的定位是什么？
> 25. 覆盖率的定义是什么？Kover 的作用是什么？它的报告能回答哪三个问题？
> 26. kotlinx.benchmark 自动处理了哪两个会扭曲测量的因素？
> 27. DI 类目里哪两个是「提供 Kotlin DSL」的？哪些 Java 系框架也能用？
> 28. Ktor 的底层并发机制是什么？Ktorfit 给它加了什么范式？http4k 的风格是什么？
> 29. Kotlin Serialization 靠什么（编译器插件？）实现高性能？它支持哪些格式？
> 30. Exposed 与 SQLDelight 的方向有什么本质区别（代码→SQL 还是 SQL→代码）？
> 31. AtomicFU、kotlinx.collections.immutable、Turbine 各自解决什么问题？不可变集合为什么在并发场景下尤其出彩？
> 32. Compose Multiplatform 基于什么？能覆盖哪些平台？

## 相关笔记

- [[Kotlin]]
- [[Gradle]]
- [[Maven]]
- [[KSP]]
- [[kapt]]
- [[KDoc]]
- [[Dokka]]
- [[DSL]]
- [[协程]]
- [[Flow]]
- [[反射]]
- [[Kotlin in Action 2nd]]
- [[第12章 注解、反射与序列化]]
- [[第13章 DSL 构建]]
- [[第18章 错误处理与测试]]