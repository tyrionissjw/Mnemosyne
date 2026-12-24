---
title: "第1章 安装与运行 Kotlin"
source: "Kotlin Cookbook A Problem-Focused Approach (Ken Kousen) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "Ken Kousen"
book: "Kotlin Cookbook"
tags:
  - 编程语言
  - Kotlin
  - 实战技巧
  - 复习笔记
date: 2026-10-03
type: review-note
pages: "16-39"
status: 精读完成
rating: 重点复习
source_chars: 27643
---

# 第1章 安装与运行 Kotlin

> [!abstract] 全章主线
> 本章是**环境搭建章**，10 个配方覆盖从「零安装」到「可发布产物」的完整链路：
> **在线试跑（1.1）→ 本地安装（1.2）→ 命令行编译运行（1.3）→ 交互式 REPL（1.4）→ 脚本执行（1.5）→ 原生镜像（1.6）→ 构建工具集成（1.7 Groovy DSL / 1.8 Kotlin DSL / 1.9 Gradle 构建 / 1.10 Maven）**。
> 一句话概括：**Kotlin 的「运行」有 4 条路径**（REPL、脚本 `.kts`、`HelloKt.class` + [[JVM]]、原生二进制），**「构建」有 2 套 DSL**（Groovy / Kotlin）加 1 套 [[Maven]]；GraalVM 把「秒级 JVM 启动」压到「毫秒级」。

> [!tip] 章节定位与复习建议
> - 本章**不是核心语法章**，但其中的命令与配置是后面所有配方的地基，**建议按「命令速查表」的方式记忆**。
> - 必须记住的 5 条命令：`kotlin -version`、`kotlinc-jvm hello.kt`、`kotlin HelloKt`、`kotlinc -script x.kts`、`native-image -jar hello.jar`。
> - 必须记住的 3 个文件名约定：`hello.kt` → `HelloKt.class`（**文件名首字母大写 + 追加 `Kt`**）、`build.gradle` vs `build.gradle.kts`、`settings.gradle.kts`。
> - 注意本书成书时的版本锁：**Kotlin 1.3.50**、Gradle 5.0+、GraalVM CE 19.2.0.1、Android Gradle Plugin 3.5.0 —— 复习时要意识到这些数字已过时，但**写法骨架仍然有效**。

## 本章结构概览

| 配方 | 标题 | 页码 | 关键产物 / 命令 |
|---|---|---|---|
| 1.1 | Running Kotlin Without a Local Compiler | p16-18 | Kotlin Playground（浏览器沙箱） |
| 1.2 | Installing Kotlin Locally | p18-21 | GitHub ZIP / [[SDKMAN]] / Homebrew / MacPorts / Snapcraft / Scoop |
| 1.3 | Compiling and Running Kotlin from the Command Line | p21-23 | `kotlinc-jvm` → `HelloKt.class` → `kotlin HelloKt` |
| 1.4 | Using the Kotlin REPL | p23-24 | `kotlinc`（无参数）→ `>>>` 交互提示符 |
| 1.5 | Executing a Kotlin Script | p24-25 | `*.kts` + `kotlinc -script` |
| 1.6 | Building a Standalone Application Using GraalVM | p26-29 | `native-image -jar hello.jar` → `./hello` |
| 1.7 | Adding the Kotlin Plug-in for Gradle (Groovy Syntax) | p29-33 | `build.gradle`：`id "org.jetbrains.kotlin.jvm" version "1.3.50"` |
| 1.8 | Adding the Kotlin Plug-in for Gradle (Kotlin Syntax) | p33-35 | `build.gradle.kts`：`kotlin("jvm") version "1.3.50"` |
| 1.9 | Using Gradle to Build Kotlin Projects | p35-37 | `implementation(kotlin("stdlib"))` + `gradle build -m` |
| 1.10 | Using Maven with Kotlin | p37-39 | `kotlin-maven-plugin` + `compile` / `test-compile` goal |

## 1.1 Running Kotlin Without a Local Compiler（p16-18）

> [!abstract] 本节主线
> **不想装编译器 / 机器不支持（例如 Chromebook）** 时，用浏览器里的 **Kotlin Playground**（在线沙箱）。

### Problem / Solution

| 项 | 内容 |
|---|---|
| Problem | 想试用 Kotlin 但不想本地安装，或运行在一台不支持安装的机器上 |
| Solution | 使用 **Kotlin Playground**，一个用于探索 Kotlin 的在线沙箱 |

### Discussion：Playground 的能力清单

| 能力 | 说明 |
|---|---|
| 编译器版本 | 可访问**最新版**编译器 |
| 编辑器 | Web 编辑器，无需本地安装即可写代码 |
| 运行 | 输入代码 → 点 **Play 按钮** 执行 |
| Settings（齿轮图标） | ① 切换 Kotlin 版本；② 选择运行平台：**JVM / JS / Canvas / JUnit**；③ 添加程序参数（program arguments） |
| Examples 区 | 按主题组织的大量示例程序，可在浏览器内嵌代码块中直接执行 |
| Kotlin Koans | 专属练习区，一系列熟悉语言的练习题 |

> [!info] 建议复习原书图表：第 17 页 - 图 1-1（Kotlin Playground 主页）
> 核心结论：Playground 的**主界面 = 代码区 + Play 按钮 + Settings 齿轮**；Settings 里能切平台（JVM/JS/Canvas/JUnit）这一事实，说明**同一个 Playground 就能验证多平台行为**。
> 该页为扫描图，语料未见图注文字细节。

> [!info] 建议复习原书图表：第 18 页 - 图 1-2（Playground 的 Examples 区）
> 核心结论：Examples 按主题组织、可直接在浏览器内执行，其中含 "Hello world" 示例页；Koans 练习在 IntelliJ IDEA / Android Studio 中可通过 **EduTools 插件**加载。

> [!note] 关键 NOTE（原文）
> **As of Kotlin 1.3, the Kotlin function main can be defined without parameters.**
> → 即 `fun main() { ... }` 无需写 `args: Array<String>`。这是后面所有 `main` 示例都无参的原因。

> [!tip] 复习动作
> Koans 是上手 Kotlin 语法最快的练习集；用 IntelliJ / Android Studio 时搜 **EduTools 插件** 即可离线做。

---

## 1.2 Installing Kotlin Locally（p18-21）

> [!abstract] 本节主线
> 想在本地命令提示符执行 Kotlin → **手动安装（GitHub 下载 ZIP）** 或 **用包管理器**。

### Solution 两步

1. 从 GitHub 手动安装；
2. 或使用操作系统可用的包管理器之一。

### 手动安装（p19）

- 参考页：http://kotlinlang.org/docs/tutorials/command-line.html
- 该页给出 **Kotlin 当前 release 的 GitHub 仓库链接**，提供 **Linux / macOS / Windows / 源码发行版** 的 ZIP 文件。
- 操作步骤：**解压发行版 → 把其 `bin` 子目录加入 PATH**。

### 包管理器对照表（p19-21）

| 包管理器 | 平台 | 安装命令 | 备注 |
|---|---|---|---|
| [[SDKMAN]]! | Unix-based shell（原设计） | 见下 | 最流行；计划支持其它平台；**可维护多版本** |
| Homebrew | macOS | — | 支持 Kotlin |
| MacPorts | macOS | — | 支持 Kotlin |
| Snapcraft | Linux | — | 支持 Kotlin |
| **Scoop** | Windows | `scoop install kotlin` | 需 **PowerShell 5+** 与 **.NET Framework 4.5+** |

#### SDKMAN! 三步走

```bash
# ① 用 curl 安装 SDKMAN!
> curl -s https://get.sdkman.io | bash

# ② 安装 Kotlin（默认最新版）
> sdk install kotlin

# ③ 查看可用版本
> sdk list kotlin

# ④ 切换/使用指定版本（必要时会自动安装）
> sdk use kotlin 1.3.50
```

> [!note] 目录约定
> 默认安装到 `~/.sdkman/candidates/kotlin`，并带一个名为 **current** 的链接指向当前选中版本。
> `sdk install kotlin` 默认装最新版；`sdk use kotlin 1.3.50` 会在必要时安装 1.3.50 并**在当前 shell 中生效**。

> [!note] 原文 NOTE
> **IntelliJ IDEA 或 Android Studio 既可以使用下载好的版本，也可以各自独立维护自己的版本。**

#### Scoop（Windows）细节

```powershell
> scoop install kotlin
```

- 会安装脚本 **`kotlin.bat`、`kotlinc.bat`、`kotlin-js.bat`、`kotlin-jvm.bat`**，并全部加入 PATH。
- 还有一个**实验性**安装器 **`kotlin-native`**，装的是 Windows 原生编译器：包含 **Kotlin 编译器的 LLVM 后端**、一份 runtime 实现、以及基于 **LLVM toolchain** 的原生代码生成能力。

### 验证安装（p21）

```bash
> kotlin -version
Kotlin version 1.3.50-release-112 (JRE 13+33)
```

> [!tip] 记忆点
> `kotlin -version` 输出同时包含 **Kotlin 版本** 与 **运行它的 JRE 版本**（上例为 `JRE 13+33`）—— 排错时先看这两行。

> [!warning] 版本时效性
> 本书示例为 **1.3.50**。今天（2026 年）实际版本早已不同；**命令形式不变，版本号要换成实际值**。

---

## 1.3 Compiling and Running Kotlin from the Command Line（p21-23）

> [!abstract] 本节主线
> **Kotlin SDK for JVM 提供两个命令**：`kotlinc-jvm`（编译，类比 `javac`）与 `kotlin`（执行，类比 `java`）。

| 用途 | 命令 | Java 类比 |
|---|---|---|
| 编译 | `kotlinc-jvm` | `javac` |
| 执行 | `kotlin` | `java` |
| 编译到 JS | `kotlinc-js` | — |
| 通用别名 | `kotlinc`（**是 `kotlinc-jvm` 的别名**） | — |

> [!note] 原文 NOTE
> Kotlin 安装里还有一个 `kotlinc-js` 脚本用于编译成 JavaScript；**本书假定使用 JVM 版本**；基础脚本 `kotlinc` 是 `kotlinc-jvm` 的别名。

### Example 1-1：`hello.kt`

```kotlin
fun main() {
    println("Hello, Kotlin!")
}
```

### Example 1-2：编译并执行

```bash
> kotlinc-jvm hello.kt

> ls
hello.kt HelloKt.class

> kotlin HelloKt
Hello, Kotlin!
```

| 步骤 | 命令 | 说明 |
|---|---|---|
| 1 | `kotlinc-jvm hello.kt` | 编译源文件 |
| 2 | `kotlin HelloKt` | 执行生成的 class 文件 |

> [!note] 核心考点：两个必背结论
> 1. **Kotlin 不生成 Java 源码，它不是 transpiler** —— 它直接生成可被 [[JVM]] 解释执行的[[字节码]]。
> 2. **生成的 class 名 = 文件名首字母大写 + 追加 `Kt`**：`hello.kt` → `HelloKt.class`。**这个命名可以用注解控制**（原文："This can be controlled with annotations."，指 `@JvmName`）。

### Example 1-3：生成自包含可执行 JAR

```bash
> kotlinc-jvm hello.kt -include-runtime -d hello.jar

> java -jar hello.jar
Hello, Kotlin!
```

| 参数 / 情形 | 结果 |
|---|---|
| 加 `-include-runtime` + `-d hello.jar` | 产出**自包含 JAR**，可直接 `java -jar` 运行 |
| 不加 `-include-runtime` | 产出的 JAR **需要 classpath 上有 Kotlin runtime 才能执行** |

> [!warning] 易错点
> `kotlinc` **不带任何参数**会启动**交互式 Kotlin REPL**（见 1.4）—— 想编译时忘了加文件名，会掉进 REPL。

---

## 1.4 Using the Kotlin REPL（p23-24）

> [!abstract] 本节主线
> 想要交互式 shell → 在命令行**单独输入 `kotlinc`**（无参数）进入 **REPL（read-eval-print loop）**。

### Example 1-4：REPL 会话

```
▶ kotlinc
Welcome to Kotlin version 1.3.50 (JRE 11.0.4+11)
Type :help for help, :quit for quit
>>> println("Hello, World!")
Hello, World!
>>> var name = "Dolly"
>>> println("Hello, $name!")
Hello, Dolly!

>>> :help
Available commands:
:help                   show this help
:quit                   exit the interpreter
:dump bytecode          dump classes to terminal
:load <file>            load script from specified file

>>> :quit
```

### REPL 内置命令表

| 命令 | 作用 |
|---|---|
| `:help` | 显示帮助 |
| `:quit` | 退出解释器 |
| `:dump bytecode` | 把类以字节码形式 dump 到终端 |
| `:load <file>` | 从指定文件加载脚本 |

> [!note] 核心考点
> 注意 REPL 会话里的**两处版本信息**：`Kotlin version 1.3.50` 与 `JRE 11.0.4+11`；以及 `var name = "Dolly"` **不回显值**，只有表达式求值才会打印结果。

> [!tip] 原文 TIP
> Kotlin REPL 在 **Android Studio 与 IntelliJ IDEA** 中也可用：菜单 **Tools → Kotlin → Kotlin REPL**。

> [!note] 适用场景（原文列举三条）
> 1. 不想启动完整 IDE，只想快速求值表达式；
> 2. 不想创建整个项目 / IDE 文件集合；
> 3. 想给别的开发者做个**快速 demo**，或**手边没有惯用的 IDE**。

---

## 1.5 Executing a Kotlin Script（p24-25）

> [!abstract] 本节主线
> 用 Kotlin 写脚本 → 文件后缀 **`.kts`** → 用 **`kotlinc -script`** 执行。
> **脚本里直接写可执行代码**，等价于「原本写在类的 `main` 方法里的代码」。

### Example 1-5：`southpole.kts`

```kotlin
import java.time.*

val instant = Instant.now()
val southPole = instant.atZone(ZoneId.of("Antarctica/South_Pole"))
val dst = southPole.zone.rules.isDaylightSavings(instant)
println("It is ${southPole.toLocalTime()} (UTC${southPole.offset})
        at the South Pole")
println("The South Pole ${if (dst) "is" else "is not"} on Daylight Savings Time")
```

```bash
> kotlinc -script southpole.kts
It is 10:42:56.056729 (UTC+13:00) at the South Pole
The South Pole is on Daylight Savings Time
```

| 关键 API | 来源 | 作用 |
|---|---|---|
| `Instant.now()` | [[java.time]]（Java 8 引入） | 当前时刻 |
| `instant.atZone(ZoneId.of("Antarctica/South_Pole"))` | `java.time` | 转成南极时区时间 |
| `southPole.zone.rules.isDaylightSavings(instant)` | `java.time` | 是否处于夏令时 |
| `southPole.toLocalTime()` / `southPole.offset` | `java.time` | 本地时间与 UTC 偏移 |

> [!note] 核心考点
> 脚本 = **顶层可执行代码**，不需要类、不需要 `main`。
> `$name` / `${expr}` 是 **字符串模板**（上例中 `${southPole.toLocalTime()}`、`${if (dst) "is" else "is not"}` —— **`if` 是表达式，可直接放进模板**）。
> 原文结论：**Kotlin 可以在 JVM 上当作脚本语言使用**。

---

## 1.6 Building a Standalone Application Using GraalVM（p26-29）

> [!abstract] 本节主线
> 想要**无任何额外依赖、可直接命令行运行**的应用 → 用 **GraalVM 编译器 + `native-image` 工具**。

### 什么是 GraalVM

| 特性 | 说明 |
|---|---|
| 定位 | 高性能虚拟机，提供**跨语言运行时** |
| 可写语言 | JVM 系语言（Java、Kotlin） |
| 可集成语言 | JavaScript、Ruby、Python、R 等 |
| 关键能力 | 把代码**编译成原生可执行文件（native executable）** |

### 安装 GraalVM（p26）

```bash
> sdk install java 19.2.0.1-grl
> java -version
openjdk version "1.8.0_222"
OpenJDK Runtime Environment (build 1.8.0_222-20190711112007.graal.jdk8u-src...
OpenJDK 64-Bit GraalVM CE 19.2.0.1 (build 25.222-b08-jvmci-19.2-b02, mixed
mode)

> gu install native-image
// installs native image component
```

| 命令 | 作用 |
|---|---|
| `sdk install java 19.2.0.1-grl` | 用 [[SDKMAN]] 安装 GraalVM **Community Edition** 19.2.0.1 |
| `gu install native-image` | 安装 `native-image` 组件（`gu` = GraalVM Updater） |

> [!note] 版本细节
> 上例 GraalVM CE 19.2.0.1 的底层是 **OpenJDK 1.8.0_222**（`build 25.222-b08-jvmci-19.2-b02, mixed mode`），即 **JDK 8 系 + JVMCI**。

### 三步生成原生可执行文件（p27-29）

```bash
# ① 常规编译（对照用）
> kotlinc-jvm hello.kt  // generates HelloKt.class
> kotlin HelloKt
Hello, World!

# ② 带 runtime 打成 jar
> kotlinc-jvm hello.kt -include-runtime -d hello.jar

# ③ 生成原生镜像（Example 1-6）
> native-image -jar hello.jar
```

对应的 `hello.kt`：

```kotlin
fun main() {
    println("Hello, World!")
}
```

> [!warning] 系统依赖（引自官方文档，原文 NOTE）
> **native-image 的编译依赖本地工具链**，请确保系统上有：
> **`glibc-devel`、`zlib-devel`（C 库与 zlib 的头文件）和 `gcc`**。

### Example 1-6 输出：native-image 构建阶段耗时

```
> native-image -jar hello.jar
Build on Server(pid: 61247, port: 49590)*
[hello:61247]    classlist:   1,497.63 ms
[hello:61247]        (cap):   2,225.47 ms
[hello:61247]        setup:   3,451.98 ms
[hello:61247]   (typeflow):   2,163.16 ms
[hello:61247]    (objects):   1,793.53 ms
[hello:61247]   (features):     215.90 ms
[hello:61247]     analysis:   4,247.68 ms
[hello:61247]     (clinit):     107.96 ms
[hello:61247]     universe:     399.58 ms
[hello:61247]      (parse):     329.84 ms
[hello:61247]     (inline):     753.12 ms
[hello:61247]    (compile):   3,426.14 ms
[hello:61247]      compile:   4,807.54 ms
[hello:61247]        image:     306.96 ms
[hello:61247]        write:     180.22 ms
[hello:61247]      [total]:  15,246.88 ms
```

| 阶段 | 耗时（ms） |
|---|---|
| classlist | 1,497.63 |
| (cap) | 2,225.47 |
| setup | 3,451.98 |
| (typeflow) | 2,163.16 |
| (objects) | 1,793.53 |
| (features) | 215.90 |
| **analysis** | **4,247.68** |
| (clinit) | 107.96 |
| universe | 399.58 |
| (parse) | 329.84 |
| (inline) | 753.12 |
| (compile) | 3,426.14 |
| **compile** | **4,807.54** |
| image | 306.96 |
| write | 180.22 |
| **[total]** | **15,246.88** |

> [!note] 读这张耗时表的结论
> 最大头是 **compile（4,807.54 ms）** 与 **analysis（4,247.68 ms）**，合计约占 `[total]` 15,246.88 ms 的 **59%**；
> 构建是**在 Server 上进行的**（`Build on Server(pid: 61247, port: 49590)`）—— native-image 会起一个后台构建服务进程。

```bash
# 运行产物（Mac / Unix）
> ./hello
Hello, World!
```

### 三种运行方式 + 体积 / 速度对比（p28-29）

| 方式 | 命令序列 | 产物体积 | 启动耗时（Example 1-7） |
|---|---|---|---|
| ① 字节码 + `kotlin` | `kotlinc-jvm` → `kotlin HelloKt` | **HelloKt.class 约 700 bytes** | `0.13s user 0.05s system 112% cpu 0.157 total` |
| ② 含 runtime 的 JAR + `java` | `-include-runtime -d hello.jar` → `java -jar hello.jar` | **hello.jar 约 1.2 MB** | `0.08s user 0.02s system 99% cpu 0.106 total` |
| ③ [[GraalVM]] 原生镜像 | `native-image -jar hello.jar` → `./hello` | **约 2.1 MB** | `0.00s user 0.00s system 59% cpu 0.008 total` |

> [!note] 核心结论（原文用词：literally an order of magnitude faster）
> **JAR 比直接 `kotlin` 稍快；原生镜像快整整一个数量级**。本例中原生镜像只需 **约 8 毫秒**（`0.008 total`）。
> 体积与速度的取舍：**700 B（最慢）→ 1.2 MB（中等）→ 2.1 MB（最快）**。

> [!tip] 原文 TIP
> Gradle 用户可用 GraalVM 插件 **`gradle-graal`**，它会给构建添加一个 `native-image` task（以及其它 task）。

> [!warning] 复习提醒
> `gradle-graal` 是本书成书时的第三方插件；如今官方方案是 **GraalVM Native Image 官方 Gradle/Maven 插件**（`org.graalvm.buildtools.native`）。笔记保留原文插件名，实操请核对当前生态。

---

## 1.7 Adding the Kotlin Plug-in for Gradle (Groovy Syntax)（p29-33）

> [!abstract] 本节主线
> 用 **Groovy DSL** 给 [[Gradle]] 构建添加 Kotlin 依赖与插件：`org.jetbrains.kotlin.jvm`（JetBrains 提供，已注册在 Gradle 插件仓库）。

> [!note] 原文 NOTE
> 本节用 Groovy DSL；**下一节（1.8）** 演示 Kotlin DSL。

### Example 1-8：`plugins` 块（现代写法，写在项目根目录 `build.gradle`）

```groovy
plugins {
    id "org.jetbrains.kotlin.jvm" version "1.3.50"
}
```

### Example 1-9：旧写法（`buildscript` + `plugins`）

```groovy
buildscript {
    repositories {
        mavenCentral()
    }
    dependencies {
        classpath 'org.jetbrains.kotlin:kotlin-gradle-plugin:1.3.50'
    }
}

plugins {
    id "org.jetbrains.kotlin.jvm" version "1.3.50"
}
```

| 对比项 | `plugins` 块（Example 1-8） | 旧 `buildscript` 写法（Example 1-9） |
|---|---|---|
| 是否需要声明插件来源 | **不需要**（已注册在 Gradle 插件仓库的插件都如此） | **需要**（`repositories { mavenCentral() }`） |
| 是否需要 `apply` 语句 | **不需要**（`plugins` 块会**自动 apply**） | 需要 |
| classpath 依赖 | 无需手写 | 需写 `classpath 'org.jetbrains.kotlin:kotlin-gradle-plugin:1.3.50'` |

> [!note] 关键考点
> - **`version` 值同时代表插件版本与 Kotlin 版本**（原文："The version value represents both the plug-in version and the Kotlin version."）。
> - **Groovy DSL 同时支持单引号与双引号字符串**：做插值时才必须用双引号；上例无需插值，所以单引号也可以（与 Kotlin 一致）。

### `settings.gradle` 的作用（p31）

| 项 | 说明 |
|---|---|
| 是否必需 | **推荐但非必需** |
| 处理时机 | Gradle 的 **initialization phase**（Gradle 决定哪些 project 构建文件需要被分析时） |
| 多项目构建中的作用 | 指明根目录下哪些子目录本身也是 Gradle 项目 |
| 多项目能力 | 子项目间**共享 settings 与依赖**、**一个子项目依赖另一个**、**并行处理子项目构建** |

### 源码目录约定（p31）

- Kotlin 源码**可以与 Java 源码混在同一个文件夹**；
- 也可以分别放 `src/main/java` 与 `src/main/kotlin`。

### Android projects（p31-33）

> [!note] 差异点
> Android 项目在 Gradle 中是**多项目构建**，通常有**两个 `build.gradle`**：根目录一个，默认名为 `app` 的子目录一个。

#### Example 1-10：顶层 `build.gradle`（只含 Kotlin 插件信息，Groovy DSL）

```groovy
buildscript {
    ext.kotlin_version = '1.3.50'
    repositories {
        google()
        jcenter()

    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.5.0'
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"
    }
}

// ... more tasks, unrelated to the plug-in ...
```

> [!note] 注意插值
> 这里 `ext.kotlin_version = '1.3.50'` 用单引号定义，使用时写在**双引号**里：`"org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"` —— 因为要插值。

#### Example 1-11：`app` 目录的 `build.gradle`（apply 插件）

```groovy
apply plugin: 'com.android.application'
apply plugin: 'kotlin-android'
apply plugin: 'kotlin-android-extensions'
android {
    // ... android information ...
}
dependencies {
    implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk8:$kotlin_version"
    // ... other unrelated dependencies ...
}
```

| 行 | 作用（原文标注） |
|---|---|
| `apply plugin: 'kotlin-android'` | 应用 **Kotlin for Android 插件** |
| `apply plugin: 'kotlin-android-extensions'` | 应用 **Android Kotlin extensions**（可按 ID 直接访问 Android widget） |
| `implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk8:$kotlin_version"` | [[标准库]]依赖，**可选 JDK 8 或 JDK 7** |

> [!note] 核心考点
> Android 的 Kotlin 插件**在 `buildscript` 段声明，在 `app/build.gradle` 里 apply**；
> 下载的插件**同时包含 Android extensions**，可以按 ID 直接访问控件；
> **插件可生成 JDK 7 或 JDK 8 的字节码** —— 改依赖里的 `jdk` 值即可切换（`kotlin-stdlib-jdk7` / `kotlin-stdlib-jdk8`）。

> [!warning] 原文 NOTE（成书时状态，已过时）
> 写作时**创建 Android 项目时没有 Kotlin DSL 选项**；可以自己写 Kotlin DSL 构建文件，但不常见。
> **Kotlin DSL 将在 Android Studio 4.0 可用**，该版本还将包含对 KTS 文件的完整支持与 Kotlin live templates。

---

## 1.8 Adding the Kotlin Plug-in for Gradle (Kotlin Syntax)（p33-35）

> [!abstract] 本节主线
> **Gradle 5.0 及以上**引入新的 **Kotlin DSL**；`kotlin-gradle-plugin` 同样注册在 Gradle 插件仓库，写法放进 **`build.gradle.kts`**。

### Example 1-12：`plugins` 块（Kotlin DSL）

```kotlin
plugins {
    kotlin("jvm") version "1.3.50"
}
```

### Example 1-13：旧 `buildscript` 语法（Kotlin DSL）

```kotlin
buildscript {
    repositories {
        mavenCentral()
    }
    dependencies {
        classpath(kotlin("gradle-plugin", version = "1.3.50"))
    }
}

plugins {
    kotlin("jvm")
}
```

| 差异 | Groovy DSL | Kotlin DSL |
|---|---|---|
| 插件 id | `id "org.jetbrains.kotlin.jvm" version "1.3.50"` | `kotlin("jvm") version "1.3.50"` |
| classpath 写法 | `classpath 'org.jetbrains.kotlin:kotlin-gradle-plugin:1.3.50'` | `classpath(kotlin("gradle-plugin", version = "1.3.50"))` |
| 字符串引号 | 单/双引号均可 | **必须用双引号** |
| 括号 | 常可省略 | **必须写括号** |
| 赋值 | 用冒号 `:` | **用等号 `=`** |
| 默认文件名 | `build.gradle` / `settings.gradle` | **`build.gradle.kts` / `settings.gradle.kts`** |

> [!note] 三条差异（原文原话）
> 1. **Double quotes are required on any strings.**
> 2. **The parentheses are required in the Kotlin DSL.**
> 3. **Kotlin uses an equals sign (=) to assign values, rather than a colon (:).**

> [!tip] 原文 TIP
> Kotlin DSL 的默认构建文件名：**`settings.gradle.kts`** 与 **`build.gradle.kts`**。

### `settings.gradle.kts` 与源码目录（p35）

- `settings.gradle.kts` **推荐但非必需**，处理于 Gradle 的 **initialization phase**；多项目构建中的作用与 1.7 中 Groovy 版描述完全一致（共享 settings/依赖、子项目互赖、并行处理子项目构建）。
- Kotlin 与 Java 源码**可混放在 `src/main/java` 或 `src/main/kotlin`**；
- 也可以用 Gradle 的 **`sourceSets`** 属性添加自己的源码目录。

> [!warning] 原文笔误（照录并标注）
> Example 1-13 后的正文写 "registered at the Gradle plug-ins **tepository**"（应为 repository）。语料此处疑似 OCR/排版丢字，原文以 repository 理解。

> [!note] See Also
> 同样的流程用 Groovy DSL 见 **Recipe 1.7**；Android 项目细节也在 1.7 里，因为**生成 Android 项目时 Kotlin DSL 当时还不是选项**。

---

## 1.9 Using Gradle to Build Kotlin Projects（p35-37）

> [!abstract] 本节主线
> 1.7/1.8 只是**加插件**；本节是在构建文件里**补上处理 Kotlin 代码所需的依赖** → 在 `dependencies` 块中加入 **Kotlin JDK 依赖（编译期）**。

### Example 1-14：简单 Kotlin 项目的 Kotlin DSL（`build.gradle.kts`）

```kotlin
plugins {
    `java-library`
    kotlin("jvm") version "1.3.50"
}

repositories {
    jcenter()
}

dependencies {
    implementation(kotlin("stdlib"))
}
```

| 行 | 作用（原文标注） |
|---|---|
| `` `java-library` `` | 引入 **Java Library 插件**提供的 task |
| `kotlin("jvm") version "1.3.50"` | 把 Kotlin 插件加入 Gradle |
| `jcenter()` | 依赖从 **jcenter（public Artifactory Bintray repository）**下载 |
| `implementation(kotlin("stdlib"))` | **编译期**加入 Kotlin [[标准库]] |

> [!note] `java-library` 插件带来的 task
> `build`、`compileJava`、`compileTestJava`、`javadoc`、`jar` 等（面向基础 JVM 项目）。

> [!note] 两条 NOTE
> 1. **`plugins` 段必须放在最前面**；其它顶层块（`repositories`、`dependencies` 等）**顺序任意**。
> 2. 老版本 Gradle 用 **compile** 配置而非 **implementation**，效果相同。

### `gradle build --dry-run` 的任务清单（p37）

```bash
> gradle build -m

:compileKotlin SKIPPED
:compileJava SKIPPED
:processResources SKIPPED
:classes SKIPPED
:inspectClassesForKotlinIC SKIPPED
:jar SKIPPED
:assemble SKIPPED
:compileTestKotlin SKIPPED
:compileTestJava SKIPPED
:processTestResources SKIPPED
:testClasses SKIPPED
:test SKIPPED
:check SKIPPED
:build SKIPPED

BUILD SUCCESSFUL in 0s
```

| 分类 | 任务 |
|---|---|
| **Kotlin 插件新增** | `compileKotlin`、`inspectClassesForKotlinIC`、`compileTestKotlin` |
| Java 侧 | `compileJava`、`compileTestJava`、`processResources`、`processTestResources`、`javadoc`/`jar` 等 |
| 生命周期 | `classes`、`testClasses`、`assemble`、`check`、`build` |

> [!note] 核心考点
> `-m` 是 **`--dry-run` 的缩写**：只打印将要执行的 task，**并不真正执行**（全部显示 `SKIPPED`）。
> 去掉 `-m` 即真正构建。
> 记忆锚点：**Kotlin 插件注入的 3 个 task 名**：`compileKotlin` / `inspectClassesForKotlinIC`（IC = **Incremental Compilation** 相关检查）/ `compileTestKotlin`。

---

## 1.10 Using Maven with Kotlin（p37-39）

> [!abstract] 本节主线
> 用 [[Maven]] 编译 Kotlin → **Kotlin Maven 插件 + [[标准库]]依赖**；四步配置：`properties` → `dependencies` → `sourceDirectory` → `plugin executions`。

### 第 1 步：声明 Kotlin 版本属性

```xml
<properties>
    <kotlin.version>1.3.50</kotlin.version>
</properties>
```

### 第 2 步：Example 1-15 —— 添加 Kotlin 标准库依赖

```xml
<dependencies>
    <dependency>
        <groupId>org.jetbrains.kotlin</groupId>
        <artifactId>kotlin-stdlib</artifactId>
        <version>${kotlin.version}</version>
    </dependency>
</dependencies>
```

> [!note] 原文 NOTE：其它可用 artifactId
> | artifactId | 用途 |
> |---|---|
> | `kotlin-stdlib-jdk7` / `kotlin-stdlib-jdk8` | 使用 Java 1.7 / 1.8 的扩展函数 |
> | `kotlin-reflect` | 反射 |
> | `kotlin-test` / `kotlin-test-junit` | 测试 |

### 第 3 步：Example 1-16 —— 指定 Kotlin 源码目录

```xml
<build>
    <sourceDirectory>${project.basedir}/src/main/kotlin</sourceDirectory>
    <testSourceDirectory>${project.basedir}/src/test/kotlin</testSourceDirectory>
</build>
```

| 配置项 | 路径 |
|---|---|
| `sourceDirectory` | `${project.basedir}/src/main/kotlin` |
| `testSourceDirectory` | `${project.basedir}/src/test/kotlin` |

### 第 4 步：Example 1-17 —— 引用 Kotlin 插件并绑定执行

```xml
<build>
    <plugins>
        <plugin>
            <artifactId>kotlin-maven-plugin</artifactId>
            <groupId>org.jetbrains.kotlin</groupId>
            <version>${kotlin.version}</version>

            <executions>
                <execution>
                    <id>compile</id>
                    <goals><goal>compile</goal></goals>
                </execution>

                <execution>
                    <id>test-compile</id>
                    <goals><goal>test-compile</goal></goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

| 元素 | 值 |
|---|---|
| groupId | `org.jetbrains.kotlin` |
| artifactId | `kotlin-maven-plugin` |
| version | `${kotlin.version}` |
| execution① | `id=compile`，goal=`compile` |
| execution② | `id=test-compile`，goal=`test-compile` |

> [!warning] 易错点：混编项目的插件顺序
> 项目同时含 **Kotlin 与 Java 代码时，必须先调用 Kotlin 编译器** →
> **`kotlin-maven-plugin` 必须在 `maven-compiler-plugin` 之前运行**；
> 具体通过 `pom.xml` 中的配置选项保证（原文指向前述文档页，未给出具体 XML）。

> [!warning] 生态时效性
> `jcenter` 已停止服务（本书 1.9 用它作仓库），实操应改用 `mavenCentral()`；`kotlin-stdlib` 的 artifactId 在 Kotlin 1.8+ 也统一为 `kotlin-stdlib`（jdk7/jdk8 变体已合并）。

---

## 命令与配置速查（本章合并复习表）

| 场景 | 命令 / 配置 | 出处 |
|---|---|---|
| 在线试跑 | Kotlin Playground（Play 按钮 / Settings 齿轮：JVM·JS·Canvas·JUnit） | 1.1 |
| 装 SDKMAN! | `curl -s https://get.sdkman.io \| bash` | 1.2 |
| 装 Kotlin（SDKMAN） | `sdk install kotlin` | 1.2 |
| 列版本 | `sdk list kotlin` | 1.2 |
| 切版本 | `sdk use kotlin 1.3.50` | 1.2 |
| Windows 安装 | `scoop install kotlin`（装 `kotlin.bat`/`kotlinc.bat`/`kotlin-js.bat`/`kotlin-jvm.bat`） | 1.2 |
| 验证 | `kotlin -version` → `Kotlin version 1.3.50-release-112 (JRE 13+33)` | 1.2 |
| 编译 | `kotlinc-jvm hello.kt` → `HelloKt.class` | 1.3 |
| 运行 | `kotlin HelloKt` | 1.3 |
| 打可执行 jar | `kotlinc-jvm hello.kt -include-runtime -d hello.jar` → `java -jar hello.jar` | 1.3 |
| REPL | `kotlinc`（无参数）；`:help` `:quit` `:dump bytecode` `:load <file>` | 1.4 |
| 脚本 | `kotlinc -script southpole.kts`（文件后缀 `.kts`） | 1.5 |
| 装 GraalVM | `sdk install java 19.2.0.1-grl`；`gu install native-image` | 1.6 |
| 原生镜像 | `native-image -jar hello.jar` → `./hello` | 1.6 |
| Gradle Groovy 插件 | `id "org.jetbrains.kotlin.jvm" version "1.3.50"` | 1.7 |
| Gradle Kotlin 插件 | `kotlin("jvm") version "1.3.50"` | 1.8 |
| Gradle 依赖 | `implementation(kotlin("stdlib"))` | 1.9 |
| Gradle 试运行 | `gradle build -m`（`--dry-run`） | 1.9 |
| Maven 依赖 | `org.jetbrains.kotlin:kotlin-stdlib:${kotlin.version}` | 1.10 |
| Maven 插件 | `kotlin-maven-plugin` + `compile` / `test-compile` goal | 1.10 |

> [!question] 分节自测（配方级）
> 1. 1.1：Playground 的 Settings 齿轮能改哪三样东西？Kotlin 1.3 起 `main` 的写法有什么变化？
> 2. 1.2：手动安装要把哪个目录加入 PATH？Windows 上用哪个包管理器、它有什么前置依赖？
> 3. 1.3：`hello.kt` 编译后生成的 class 叫什么？为什么？Kotlin 是不是 transpiler？
> 4. 1.3：缺 `-include-runtime` 的 JAR 运行需要什么条件？
> 5. 1.4：REPL 的四个内置命令分别做什么？IDE 里从哪里进入？
> 6. 1.5：脚本文件的后缀是什么？执行用什么选项？脚本内容与 `main` 方法里的代码是什么关系？
> 7. 1.6：`native-image` 构建需要哪些系统库？三种运行方式的产物体积分别约多少？
> 8. 1.6：原生镜像相对 `kotlin HelloKt` 快多少（给出三个 `time` 数据）？
> 9. 1.7：`plugins` 块相比旧 `buildscript` 写法省掉了哪两样东西？Android 项目里两个 `build.gradle` 各自做什么？
> 10. 1.8：Kotlin DSL 相对 Groovy DSL 的三条语法差异是什么？默认文件名是什么？
> 11. 1.9：Kotlin 插件给 Gradle 注入了哪三个 task？`-m` 是什么的缩写？
> 12. 1.10：Maven 配置的四步分别是什么？混编项目里插件执行顺序要注意什么？

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 本章 10 个配方的编号与主题，能否按「运行 → 构建」两条线复述一遍？
> 2. Kotlin 的 4 种运行方式（Playground / REPL / 脚本 `.kts` / 编译成 class 或 jar）各自的命令？
> 3. `kotlinc` 与 `kotlinc-jvm` 是什么关系？`kotlinc-js` 是干什么的？
> 4. 为什么 `hello.kt` 编译出的是 `HelloKt.class`？如何改变这个命名（原文说可用什么控制）？
> 5. `-include-runtime` 加与不加，产物的运行条件差在哪里？
> 6. `.kt` 与 `.kts` 两种文件的语义差异是什么？
> 7. GraalVM `native-image` 的构建阶段中，耗时最大的两个阶段是什么？总耗时多少 ms？
> 8. 700 B / 1.2 MB / 2.1 MB 这三个体积分别对应哪种产物？对应的启动时间分别是多少？
> 9. Gradle `plugins` 块的 `version` 值同时决定哪两个版本？
> 10. Groovy DSL 与 Kotlin DSL 在引号、括号、赋值符号上的三条差异？
> 11. Android 项目中 `buildscript` 声明与 `apply plugin` 分别出现在哪个文件？
> 12. `kotlin-stdlib-jdk7` / `kotlin-stdlib-jdk8` / `kotlin-reflect` / `kotlin-test` 各自用途？
> 13. `gradle build -m` 输出里，哪三个 task 是 Kotlin 插件加的？
> 14. Maven 中 `<sourceDirectory>` 与 `<testSourceDirectory>` 的推荐配置值？
> 15. `kotlin-maven-plugin` 的两个 execution id 与对应 goal？
> 16. 为什么混编项目里 `kotlin-maven-plugin` 要先于 `maven-compiler-plugin`？
> 17. 本书锁定的版本：Kotlin / Gradle / GraalVM CE / Android Gradle Plugin 各是多少？今天实操时应如何处理？
> 18. `sdk` 的默认安装目录与 `current` 链接的作用？
> 19. `gu install native-image` 中的 `gu` 是什么工具？
> 20. 三种运行方式中，哪一种「不需要本地任何依赖」？各自适用什么场景？

## 相关笔记

- [[Kotlin]]
- [[JVM]]
- [[字节码]]
- [[Gradle]]
- [[Groovy DSL]]
- [[Kotlin DSL]]
- [[Maven]]
- [[GraalVM]]
- [[REPL]]
- [[SDKMAN]]
- [[Scoop]]
- [[标准库]]
- [[java.time]]
- [[第2章 基础 Kotlin]]
- [[第8章 高效集合处理(Item 49-52)]]
