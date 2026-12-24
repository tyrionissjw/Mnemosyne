---
title: "Introduction to Gradle"
source: "5cad11ecd8fb292a.txt"
author: ""
tags:
  - Java/构建工具
  - Gradle
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 351
---

# Introduction to Gradle

> [!abstract] 全文主线
> 一篇入门短文，讲 Gradle 的**最小骨架**：**① 它是什么**（Groovy-based 的 Java 构建管理系统）→ **② 构建块 Project 与 Task**（构建 = 若干 Project，Project = 若干 Task；Task 可打包 jar/war/zip，也可编译、发布 archive）→ **③ Task 的两个操作**：`2.1` 基于其他 Task 组合（`dependsOn`）与 `2.2` 给 Task 添加行为（`doFirst` / `doLast`）。
> 一句话记忆：**Gradle 的世界里只有两个东西——Project（容器）和 Task（工作单元），其余全是它俩的组合与扩展。**

> [!info] 原文结构说明
> 语料保留到 `2.2. Adding Behavior to a Task` 为止，**2.2 及以下的具体代码与后续章节（插件、依赖管理、多模块等）在抽取中丢失**。
> 本笔记保留原文编号 `1 / 2 / 2.1 / 2.2`，缺失内容不臆造；语料外但复习必需的部分统一放进文末「补充」小节并用 `> [!note] 补充` 标注。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | Groovy-based 的构建管理系统，用于构建 Java 工程 |
| 2 | Building Blocks – Projects and Tasks | 构建由 Project 组成，Project 由 Task 组成；可产出 jar/war/zip |
| 2.1 | Tasks | 用 `dependsOn` 让 Task 基于其他 Task |
| 2.2 | Adding Behavior to a Task | 给已有/自定义 Task 追加动作 |
| 补充 A | 最小 build.gradle 与命令速查 | `gradle -q hello` 等 |
| 补充 B | Gradle vs Maven | 选型对比 |
| 补充 C | 生命周期与常见坑 | 配置期 / 执行期 |

---

### 1 概述

| 概念 | 要点 |
|---|---|
| Gradle 是什么 | **构建管理系统（build management system）**，用于**构建 Java 工程** |
| 实现语言 | **Groovy-based**（构建脚本用 Groovy DSL 编写；现代版本另有 Kotlin DSL `build.gradle.kts`） |
| 核心产物 | 可装配（assemble）出 **jar、war 或 zip** 文件 |
| 与 Ant/Maven 的关系 | 吸收 Ant 的**灵活 Task**与 Maven 的**约定优于配置 + 依赖管理**，用 DSL 表达 |

> [!note] 核心考点（原文原话）
> **"Gradle 是一个 Groovy-based 构建管理系统，用于构建 Java 工程。"**
> 得分点两个：① **Groovy-based**（脚本语言基础）；② **构建管理系统**（不是编译器的替代品，它调度编译、测试、打包、发布）。

> [!tip] 复习建议
> 把 Gradle 想成"**可编程的构建 DAG**"：构建脚本不是 XML 配置，而是一段**真的会执行的程序**。
> 因此 `println`、`if`、循环、自定义方法在 `build.gradle` 里都能用——这是它相对 Maven 最本质的差别，也是"2.2 给 Task 加行为"能成立的前提。

> [!warning] 易错点：Gradle ≠ Groovy 专属
> 说 Gradle 是 "Groovy-based" 是指**其 DSL 与运行时基于 Groovy（JVM）**，不是只能构建 Groovy 项目。构建 Java / Kotlin / Scala / Android 都可以。
> 另外，**Gradle 本身需要 JVM 运行**，装 Gradle 前先确认 JDK。

---

### 2 Building Blocks – Projects and Tasks

> [!note] 原文要点（原样保留）
> ① 在 Gradle 中，**构建由一个或多个项目（project）组成，每个项目由一个或多个任务（task）组成**。Gradle 可装配一个 **jar、war 或者 zip** 文件。
> ② 一个 task 可以包含**编译类、创建并且发布 java/web archive**。

#### 2.0 两层结构（把原文 ①② 拆开记）

| 层级 | 定义 | 数量关系 |
|---|---|---|
| **构建（Build）** | 一次完整的构建过程 | 由**一个或多个 Project** 组成 |
| **项目（Project）** | 一个可构建的单元（对应一个模块/目录，含一个 `build.gradle`） | 由**一个或多个 Task** 组成 |
| **任务（Task）** | 最小的**工作单元**（编译、拷贝、打包、发布……） | 构建里真正干活的东西 |

**Task 能干什么**（原文 ② 的两个方向）：

| 方向 | 具体动作 |
|---|---|
| 编译 | 编译类（compile classes） |
| 归档与分发 | 创建（create）并且发布（publish）**java/web archive** |

**产物类型**（原文 ① 明确列举）：

| 产物 | 说明 |
|---|---|
| **jar** | Java 归档（普通库 / 可执行 jar） |
| **war** | Web 应用归档（Java Web / Servlet 容器部署） |
| **zip** | 任意分发包（Gradle 的 `Zip` task 可自由组装目录结构） |

#### 2.0.1 第一个可运行的例子（原文语境还原）

原文提到：**"如果使用 `gradle –q hello` 从 `build.gradle` 所在相同路径下执行下面的命令，会看到控制台的输出"**。

```groovy
// build.gradle
task hello {
    doLast {
        println 'Hello, Gradle!'
    }
}
```

```bash
# 必须在 build.gradle 所在的同一目录下执行
gradle -q hello
# 控制台输出：Hello, Gradle!
```

| 要素 | 说明 |
|---|---|
| 执行位置 | **必须与 `build.gradle` 处在同一路径**（否则 Gradle 找不到该 task 所属的工程） |
| `-q`（quiet） | **安静模式**：只打印 task 自身输出（上面的 `println`），屏蔽 Gradle 的进度条、耗时等噪音日志。排障时去掉 `-q` |
| 输出来源 | 控制台看到的内容来自 `doLast { println ... }`，**不是** Gradle 自动打印的 |

> [!warning] 易错点
> ① 在别的目录执行 `gradle -q hello` 会报 `Task 'hello' not found in root project`。
> ② 新版本 Gradle 推荐用 `tasks.register('hello') { ... }` 惰性注册，但仍兼容 `task hello {}` 写法。
> ③ 若把 `println` 写在 `task hello { }` 的**配置块里而不是 `doLast` 里**，它会在**配置阶段**就打印——即使你执行的是别的 task。这是初学者最常见的困惑，见「补充 C」。

---

### 2.1 Tasks

> [!note] 原文要点（原样保留）
> **可以创建基于其他 task 的 task，通过 `dependsOn: xxx`**。

```groovy
task hello {
    doLast {
        println 'Hello'
    }
}

task intro(dependsOn: hello) {
    doLast {
        println 'Nice to meet you'
    }
}
```

```bash
gradle -q intro
# 输出：
# Hello          <- hello 先执行（因为 intro 依赖它）
# Nice to meet you
```

| 要点 | 说明 |
|---|---|
| 语法 | `task 新任务名(dependsOn: 已有任务)` —— **圆括号 + 冒号**的 Groovy 具名参数写法 |
| 多个依赖 | `dependsOn: [taskA, taskB]`（用列表）；或分开写 `dependsOn taskA, taskB` |
| 执行顺序 | 依赖的 task **先执行**；被依赖者只执行**一次**（DAG 去重） |
| 本质 | `dependsOn` 声明的是**依赖关系**，不是"调用"——Gradle 依此构建**有向无环图（DAG）**并拓扑排序 |

> [!note] 核心考点
> `dependsOn` 只保证**"被依赖者一定先跑完"**，**不保证**没有依赖关系的两个 task 之间的相对顺序。
> 需要严格控制先后时应继续使用 `dependsOn` 或 `mustRunAfter` / `shouldRunAfter`，不要依赖声明顺序。

> [!warning] 易错点：循环依赖
> `A dependsOn B` 且 `B dependsOn A` → Gradle 报 **Circular dependency** 错误。Gradle 要求依赖图**无环**。

---

### 2.2 Adding Behavior to a Task

> [!info] 说明
> 原文 `2.2. Adding Behavior to a Task` 只有标题，**示例代码在抽取中丢失**。以下为该标题下标准内容的复习还原，属补充性质。

> [!note] 补充：给 Task 添加行为的三种写法

**写法 1：定义时直接给行为（`doLast` / `doFirst`）**

```groovy
task hello {
    doFirst { println '先做的事' }   // 插到动作列表头部
    doLast  { println '后做的事' }   // 追加到动作列表尾部
}
```

**写法 2：给已存在的 task 追加行为**

```groovy
task hello {
    doLast { println 'Hello' }
}

// 事后继续往同一个 task 上挂动作
hello.doFirst { println 'I run first' }
hello.doLast  { println 'I run last' }
```

```bash
gradle -q hello
# I run first
# Hello
# I run last
```

**写法 3：用 `tasks.register` / `tasks.named`（现代推荐）**

```groovy
tasks.register('hello') {
    doLast { println 'Hello' }
}
tasks.named('hello') {
    doFirst { println 'prepended later' }
}
```

| API | 作用 | 执行时机 |
|---|---|---|
| `doLast { }` | 把动作**追加**到 task 动作列表末尾 | 执行期 |
| `doFirst { }` | 把动作**插到**动作列表最前面 | 执行期 |
| `<<`（旧写法） | 等价于 `doLast`，**Gradle 5+ 已废弃** | — |
| 闭包直接写在 `task x { }` 内 | **配置**该 task，不是动作 | 配置期 |

> [!warning] 易错点（本节最高频错误）
> **配置代码 vs 动作代码的混淆**：
> ```groovy
> task hello {
>     println 'A'      // ❌ 配置期执行：跑任何 task 都会打印
>     doLast { println 'B' }  // ✅ 执行期：只有跑 hello 才打印
> }
> ```
> 把 `println` / 读文件 / 解析配置这类"准备工作"放进 `doLast`，可显著提升配置阶段速度；反过来把不该在配置期做的事写在配置块里，会导致**每次构建都执行**（拖慢所有 task）。

> [!question] 自测
> 1. `doFirst` 和 `doLast` 的执行顺序是什么？若一个 task 同时有多个 `doLast`，顺序如何？
> 2. 为什么 `gradle -q build` 也会打印出你写在 `task x { println }` 里的那行？

---

### 补充 A 最小 build.gradle 与命令速查

> [!note] 补充
> 语料未覆盖完整的脚本骨架与命令集，此处为复习用结构化补全。

**A.1 最小可用脚本**

```groovy
plugins {
    id 'java'                 // 提供 compileJava / test / jar 等内置 task
}

repositories {
    mavenCentral()
}

dependencies {
    implementation 'com.google.guava:guava:32.1.2-jre'
    testImplementation 'junit:junit:4.13.2'
}
```

**A.2 命令速查**

| 命令 | 作用 |
|---|---|
| `gradle -q <task>` | 安静模式执行指定 task |
| `gradle tasks` | 列出当前工程所有可执行的 task |
| `gradle tasks --all` | 含各 task 的依赖细节 |
| `gradle build` | 编译 + 测试 + 打包（聚合 task） |
| `gradle clean` | 删除 `build/` 目录 |
| `gradle assemble` | **只装配**（jar/war/zip），跑测试之外的打包动作 |
| `gradle check` | 只跑校验（test、静态检查） |
| `gradle -x test build` | 执行 build 但**排除** test |
| `gradle --dry-run build` | 只打印将要执行的 task 顺序，不真跑 |
| `gradle help --task <name>` | 查看某个 task 的说明与选项 |

**A.3 常用命令行选项**

| 选项 | 含义 |
|---|---|
| `-q` / `--quiet` | 只输出 task 自身输出（原文使用的选项） |
| `-i` / `--info` | 输出更多信息 |
| `-d` / `--debug` | 调试级日志 |
| `-x` | 排除某个 task |
| `--dry-run` | 空跑，看执行计划 |
| `--refresh-dependencies` | 强制刷新依赖缓存 |
| `--offline` | 离线构建 |

---

### 补充 B Gradle vs Maven

> [!note] 补充
> 语料未涉及对比，此表用于选型复习。

| 维度 | Gradle | Maven |
|---|---|---|
| 脚本形态 | **Groovy / Kotlin DSL**（可编程） | **XML**（声明式，逻辑需靠插件） |
| 灵活性 | 高（可写条件、循环、自定义逻辑） | 低（约定强，扩展靠插件） |
| 性能 | 增量构建 + **Build Cache** + **Daemon** + 并行执行，通常更快 | 增量支持较弱，全量重跑更常见 |
| 学习曲线 | 陡（既要懂构建又要懂 DSL） | 平缓 |
| 可读性/标准化 | 灵活导致各项目写法差异大 | XML 结构统一，易读易比对 |
| 多模块 | `settings.gradle` + `include`，配置注入灵活 | `<modules>` + 父子 POM 继承 |
| 生态 | Android 官方构建工具；Spring 等新项目主流 | 企业级老项目存量巨大 |
| 迁移 | 可直接消费 Maven 仓库依赖 | — |

**选型结论**：新项目 / Android / 需要复杂构建逻辑 → **Gradle**；要求强约定、团队水平参差、老系统维护 → **Maven**。两者可共用同一套 Maven 中央仓库坐标。

---

### 补充 C 生命周期与常见坑

> [!note] 补充
> 理解生命周期是看懂 2.2「添加行为」的关键。

**C.1 三个 phases**

| 阶段 | 做什么 | 典型代码 |
|---|---|---|
| **Initialization** | 解析 `settings.gradle`，确定有哪些 Project | `include ':app', ':core'` |
| **Configuration** | 执行所有 `build.gradle`，**构建 task 图** | `task hello { println 'A' }` 里的 `println` |
| **Execution** | 按 DAG 顺序执行被选中的 task | `doLast { }` 里的代码 |

```mermaid
flowchart LR
    A[Initialization<br/>解析 settings.gradle] --> B[Configuration<br/>执行 build.gradle，建 DAG]
    B --> C[Execution<br/>按拓扑序跑 task]
```

> [!warning] 易错点清单
> 1. **配置期做重活**（读网络、解压、遍历大目录）→ 每次构建都拖慢，即使只跑 `help`。放进 `doLast` 或用 `providers` 惰性求值。
> 2. **`<<` 已废弃**：Gradle 5 移除，老教程里的 `task x << { }` 要改成 `doLast`。
> 3. **`dependsOn` 只定先后，不定"是否执行"**：只有出现在命令行或作为某依赖链环节的 task 才会执行。
> 4. **多项目下 task 名冲突**：用 `:sub:taskName` 这种**限定路径**指定具体模块的 task。
> 5. **daemon 缓存**：改了脚本有时需要 `gradle --stop` 或 `--no-daemon` 排查诡异行为。

> [!info] 记忆锚点
> 建议自己画一张"Build → Project → Task"的三层包含图，以及一张"配置期 vs 执行期"的时间轴。
> 核心结论：**`dependsOn` 决定"什么时候跑"，`doFirst/doLast` 决定"跑什么"**——前者是图的结构，后者是节点的动作。

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. 原文对 Gradle 的一句话定义是什么？"Groovy-based" 指什么？
> 2. 构建、Project、Task 三者的包含关系是什么？
> 3. 原文列举的三种可装配产物是什么？
> 4. 一个 task 能干哪两类事？
> 5. `gradle -q hello` 中的 `-q` 是什么含义？必须在哪个目录执行？
> 6. 如何创建一个依赖其他 task 的 task？写出语法。
> 7. `dependsOn` 声明的是"调用"还是"依赖关系"？它能保证什么、不能保证什么？
> 8. 给已有 task 追加动作用什么 API？`doFirst` 与 `doLast` 的区别？
> 9. 为什么写在 `task x { println }` 里（非 doLast）的语句跑任何 task 都会打印？
> 10. `<<` 写法在新版 Gradle 中如何改写？
> 11. Gradle 构建的三个阶段分别做什么？
> 12. 循环依赖会报什么错？
> 13. 只想看执行计划不想真跑，用什么参数？
> 14. Gradle 相对 Maven 的两个最大优势和一个最大劣势？
> 15. 想排除测试只打包，命令怎么写？

## 相关笔记

- **Gradle**
- [[Maven]]
- **构建工具**
- [[Groovy]]
- **JVM**
- [[持续集成]]
- **依赖管理**
- **多模块工程**
- **有向无环图**
- **增量构建**

