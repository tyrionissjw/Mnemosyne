---
title: "第12章 Spring 框架"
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
pages: "227-237"
status: 精读完成
rating: 重点复习
source_chars: 14724
---

# 第12章 Spring 框架

> [!abstract] 全章主线
> 本章只有三节，但三节指向的是**同一个根问题**：Kotlin 的语言默认（类默认 `final`、属性默认不可变、属性必须初始化）与 [[Spring框架]] 的运行机制（[[代理模式]] 需要继承、[[JPA]] 需要无参构造器与可变字段、[[依赖注入]] 需要先构造再填充字段）**正面冲突**。
> 三节的破解方式也高度一致——**不改代码去迁就框架，而是加一个 [[Kotlin]] 编译器插件，让编译器替你把字节码改成框架想要的样子**：
> 1. **12.1 `kotlin-spring` 插件** —— 解决「类默认 closed」：把带 Spring 注解的类自动变 `open`，让 Spring 能生成代理子类；
> 2. **12.2 `kotlin-jpa` 插件** —— 解决「`data class` 没有无参构造器且不可变」：合成无参构造器（只能反射调用），同时建议实体改用 `var` 普通类；
> 3. **12.3 构造器注入 + `lateinit var` + 可空类型** —— 解决「[[依赖注入]] 与 Kotlin 初始化规则」：单构造器自动装配、字段注入用 `lateinit var`、可选依赖用可空类型表达 `required = false`。
>
> **一句话记忆**：Kotlin 的 `final` / `val` / 非空初始化是**编译期约束**，Spring 的代理 / 反射是**运行期行为**；编译器插件（[[编译器插件]] all-open / no-arg）就是两者之间的翻译层。

> [!tip] 复习路线建议
> - 先默画 **Spring 为什么必须能继承你的类**（[[代理模式]] 的 UML + 事务代理的时序），再记插件名，否则 `kotlin-spring` 只是个死记的字符串。
> - 三个插件的**层级关系**必须分清：`all-open` → `kotlin-spring`；`no-arg` → `kotlin-jpa`。前者是通用机制，后者是 Spring/JPA 的预配置。
> - 本章示例的版本坐标要留个印象：**Spring Boot `2.1.8.RELEASE`、Kotlin `1.2.71`、`jvmTarget = "1.8"`、`sourceCompatibility = Java 11`**——这是 2019 年前后的组合，现在版本已完全不同，但插件名与机制未变。

---

## 本章结构概览

| 小节 | 标题 | 页码 | 核心问题 |
|---|---|---|---|
| 12.1 | Opening Spring-Managed Bean Classes for Extension | p227 | Spring 要继承你的类生成代理，可 Kotlin 类默认是 `final` |
| 12.2 | Persisting Kotlin Data Classes | p231 | `data class` 没有无参构造器、且不可变，JPA 用不了 |
| 12.3 | Injecting Dependencies | p234 | 怎么装配 bean？必需/可选依赖怎么表达？ |

---

## 正文

### 12.1 用 kotlin-spring 插件 / open 打开 Spring 管理的 Bean 类（p227）

#### 12.1.1 本章背景：Spring 负责什么（p227）

| 维度 | 说明 |
|---|---|
| 框架定位 | [[Spring框架]] 是 Java 世界最流行的开源框架之一，管的全是**项目基础设施**（infrastructure） |
| 开发者写什么 | 写包含业务逻辑的 **bean** |
| Spring 提供什么 | 基于你提供的**元数据（metadata）**，提供 security、transactions、resource pooling 等服务 |
| 对 JVM 其他语言的态度 | 一向友好：至少从 **2.5 版本**起就支持 [Groovy]；最近几个版本又加入了 **Kotlin 专属能力** |

> [!note] 核心考点
> Spring 的服务（安全、事务、资源池）**不是你调用的**，而是由框架基于元数据**附加**到你代码上的。这个"附加"的实现手段就是**代理**，于是引出 12.1 的全部冲突。

#### 12.1.2 问题与目标（p227）

- **Problem**：Spring 需要通过**继承你的类**来生成代理，但 Kotlin 的类默认是 **closed**（在 Java 语义里就是 `final`）。
- **Solution**：在构建文件里加上 **Spring plug-in for Kotlin**（`kotlin-spring`），它会自动把需要被 Spring 管理的类**打开（open）以供继承**。

#### 12.1.3 为什么必须 open：代理模式（p228）

> [!info] 建议复习原书图表：第 228 页 - 图 12-1（UML diagram of the Proxy design pattern）
> 核心结论：**代理（proxy）与真实主体（real subject）必须「实现同一个接口」或「继承同一个类」**，二者才能在调用方眼里可互换；请求先被代理拦截 → 代理施加服务 → 转发给真实主体，**响应也可以被代理再次拦截**。
> 换句话说：代理之所以能"无侵入地"给你加事务，前提是它能在类型上**冒充**你——继承是其中一条路径，而这条路径被 Kotlin 的 `final` 默认堵死了。

- Spring 施加服务的完整链路（事务代理为例，务必能复述）：

| 步骤 | 代理做的事 |
|---|---|
| 1 | 拦截一次方法调用 |
| 2 | **开启事务** |
| 3 | 调用真实主体的该方法 |
| 4 | 根据方法内部发生的情况，决定 **commit** 或 **rollback** |
| 5 | 必要时再拦截响应做后续处理 |

- **关键点**：Spring 在**启动过程（start-up process）**中生成代理。如果真实主体是一个**类**，Spring 就需要 **extend 这个类**。

> [!warning] 易错点
> Kotlin 默认是**静态绑定（statically bound）**：除非用 `open` 关键字把类/方法标记为可扩展，否则**既不能 override 方法，甚至不能继承类**。
> 这与 Java 默认相反——Java 类默认可继承，Kotlin 类默认 `final`。很多"Spring + Kotlin 报 `BeanNotOfRequiredTypeException` / 事务不生效"的坑，根子都在这一条。

#### 12.1.4 两层插件：all-open → kotlin-spring（p229）

| 插件 | 作用 | 是否需要自己配注解 |
|---|---|---|
| **all-open** | 把「带指定注解的类」变成 `open`，**无需**在类和其函数上显式写 `open` | 需要自己声明用哪些注解 |
| **kotlin-spring** | 在 all-open 之上，为 Spring **预置**好注解清单 | 不需要，开箱即用 |

- 用法一致：把插件写进 **Gradle 或 Maven** 构建文件即可。

#### 12.1.5 示例 12-1：build.gradle.kts（Kotlin DSL，由 Spring Initializr 生成）（p229）

```kotlin
import org.jetbrains.kotlin.gradle.tasks.KotlinCompile

plugins {
    id("org.springframework.boot") version "2.1.8.RELEASE"
    id("io.spring.dependency-management") version "1.0.8.RELEASE"
    kotlin("jvm") version "1.2.71"
    kotlin("plugin.spring") version "1.2.71"
}

group = "com.mycompany"
version = "1.0"
java.sourceCompatibility = JavaVersion.VERSION_11

repositories {
    mavenCentral()
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter")
    implementation("org.jetbrains.kotlin:kotlin-reflect")
    implementation("org.jetbrains.kotlin:kotlin-stdlib-jdk8")
    testImplementation("org.springframework.boot:spring-boot-starter-test")
}

tasks.withType<KotlinCompile> {
    kotlinOptions {
        freeCompilerArgs = listOf("-Xjsr305=strict")
        jvmTarget = "1.8"
    }
}
```

> [!note] 逐行批注（原文以注释编号形式给出，此处还原为表格）
> | 构建文件位置 | 注释含义 |
> |---|---|
> | `kotlin("jvm") version "1.2.71"` | 给项目加上 **Kotlin JVM 插件** |
> | `kotlin("plugin.spring") version "1.2.71"` | **需要 Kotlin Spring 插件** |
> | `implementation("org.jetbrains.kotlin:kotlin-reflect")` | 项目源码用 Kotlin 编写时**必需**（[[反射]] 支持） |
> | `freeCompilerArgs = listOf("-Xjsr305=strict")` | 支持 **JSR-305** 相关的 [[可空性]]注解，开启严格模式 |

#### 12.1.6 kotlin-spring 自动 open 的注解清单（p230）

```kotlin
@Component
@Async
@Transactional
@Cacheable
@SpringBootTest
```

- **`@Component` 的放大效应**：它被用于多个 Spring **组合注解（composed annotations）**中——`@Configuration`、`@Controller` 与 `@RestController`、`@Service`、`@Repository`。因此：

> [!note] 关键结论
> 凡是被上述任一注解标注的**被 Spring 管理的 bean**，都会**自动 open**。这通常已经覆盖你全部的需求，不必再手写 `open`。

- **超出清单怎么办**：仍然可以**同时**再加 `all-open` 插件并自己声明注解；但原文明确指出 ——「that's typically not necessary」（一般没必要）。

> [!info] Maven 用户
> 想看使用了同一插件的 Maven 构建，用 **Initializr 生成一个 Maven 项目**即可，**概念完全相同**。

> [!tip] 关联
> `kotlin-jpa` 插件见本章 12.2（原文 "See Also" 指向 Recipe 12.2）。

---

### 12.2 持久化 Kotlin data class（无参构造器、kotlin-jpa 插件）（p231）

#### 12.2.1 问题与目标（p231）

- **Problem**：你想把 **Java Persistence API（JPA）** 用在 Kotlin `[[data class]]` 上。
- **Solution**：在构建文件里加上 **`kotlin-jpa` 插件**。

#### 12.2.2 为什么 data class 不合规：两个问题（p231）

```kotlin
data class Person(val name: String,
    val dob: LocalDate)
```

| # | JPA 视角的问题 | 具体解释 |
|---|---|---|
| 1 | **需要默认（无参）构造器** | JPA 要求实体有无参构造器；除非你给**所有**属性都写了默认值，否则这个 `data class` **没有**无参构造器 |
| 2 | **不可变对象** | 用 `val` 属性定义的 `data class` 产出的是**不可变对象**，而 JPA **天生不适应不可变对象** |

> [!warning] 易错点：`val` + 主构造器 ≠ 无参构造器
> 只有**全部属性都有默认值**时，Kotlin 才会额外生成一个无参构造器。示例中的 `Person(val name: String, val dob: LocalDate)` 两个属性都没默认值 → 无从生成 → JPA 反射实例化失败。

#### 12.2.3 第一层解法：两个插件的层级（p231）

| 插件 | 能力 | 使用成本 |
|---|---|---|
| **no-arg** | 让你选择哪些类应被赋予无参构造器，并让你**自定义触发注解** | 要自己定义注解清单 |
| **kotlin-jpa** | **构建在 no-arg 之上**，自动为 Kotlin 实体配置默认构造器 | 开箱即用 |

#### 12.2.4 示例 12-3：在示例 12-1 基础上追加 JPA 配置（p231-232）

```kotlin
plugins {
    // ... as before ...
    kotlin("plugin.jpa") version "1.2.71"
}

// ... other settings as before ...

dependencies {
    // ... other dependencies from previous recipe ...
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    implementation("com.fasterxml.jackson.module:jackson-module-kotlin")
}
```

> [!note] `jackson-module-kotlin` 不是必需的
> 原书 NOTE 明确：该依赖**对实体本身没有必要**，它的作用是借助 **Jackson 2** 库把 Kotlin 类**序列化成 JSON 以及反序列化回来**。

> [!warning] 反直觉：合成的无参构造器你调不到
> no-arg 编译器插件添加的是一个 **synthetic（合成）默认构造器**——它**不能在 Java 或 Kotlin 代码中被调用**，**只有 Spring 可以通过 [[反射]] 调用它**。
> 所以别指望在业务代码里 `Person()` 一把；这个构造器只为框架存在。

#### 12.2.5 kotlin-jpa 自动处理的注解（p232）

```kotlin
@Entity
@Embeddable
@MappedSuperclass
```

#### 12.2.6 第二层解法：放弃 data class，改用 var 普通类（p232-233）

- **JPA 不愿意用不可变类做实体**，因此 **Spring 团队建议**：想当实体用的 Kotlin 类应该是**普通类（而不是 data class）**，属性用 `var`，以便字段值可被修改。

**示例 12-4：映射到数据库表的 Kotlin 类（p233）**

```kotlin
@Entity
class Article(
    var title: String,
    var headline: String,
    var content: String,
    @ManyToOne var author: User,
    var slug: String = title.toSlug(),
    var addedAt: LocalDateTime = LocalDateTime.now(),
    @Id @GeneratedValue var id: Long? = null)

@Entity
class User(
    var login: String,
    var firstname: String,
    var lastname: String,
    var description: String? = null,
    @Id @GeneratedValue var id: Long? = null)
```

> [!note] 三个值得背下来的细节
> 1. **主键可空**：`@Id @GeneratedValue var id: Long? = null` —— 连生成的主键字段都写成**可空**是有意为之（见下）。
> 2. **Hibernate 术语**：主键（此处由 `@Id` 标注）为 **null** 表示该实例处于 **transient 状态**，即数据库表中**没有与之对应的行**。这发生在两种时机：① 刚 `new` 出来还没保存；② 数据库里的行已被删除、但实例仍在内存中。
> 3. **`@GeneratedValue`** 表示**主键值由数据库自己提供**。

> [!warning] Kotlin 开发者的不适感（原文明确承认）
> 大量使用 `var`、且**失去自动生成的 `toString` / `equals` / `hashCode`**，对 Kotlin 开发者来说"feels uncomfortable"。
> 但原文立场很明确：**这种方式与 JPA 的期待更兼容**。
> **例外**：如果你用的是基于 **Spring Data 的其他 API**，例如 **Spring Data MongoDB** 或 **Spring Data JDBC**，**可以放心使用 data class**。→ 这是本节最实用的一条决策依据。

---

### 12.3 依赖注入（构造器注入、@Autowired 与 lateinit）（p234）

#### 12.3.1 问题与目标（p234）

- **Problem**：你想通过 [[依赖注入]] 把 bean **自动装配（autowire）**在一起，并且**声明哪些 bean 是必需的、哪些不是**。
- **Solution**：
  - Kotlin 支持**构造器注入（constructor injection）**；
  - 若必须做**字段注入**，使用 **`lateinit var`** 结构；
  - 用**可空类型（nullable types）**声明**可选 bean**。

#### 12.3.2 依赖注入的一句话本质（p234）

> [!abstract] 去神秘化
> 「依赖注入」听起来比实际复杂得多。本质只有一句：**你在一个类里放一个指向另一个类型的引用，Spring 负责找到并提供该类型的实例**。
> 你要做的只是**声明依赖**，**不是**自己 `new`。

#### 12.3.3 构造器注入优先（p234）

| 规则 | 说明 |
|---|---|
| Spring 的偏好 | 只要可能，就优先用**构造器注入** |
| Kotlin 写法 | 可以把 `@Autowired` **直接加在构造器参数上** |
| 最省事的写法 | 如果类**只有一个构造器**，**连 `@Autowired` 都不需要** —— 该单构造器的**全部参数会被自动装配** |

> [!tip] 原文 TIP（原样转述）
> 「If you have only a single constructor in a Spring-managed bean, Spring will inject all the arguments automatically.」
> 这是 Kotlin + Spring 里**最省代码的写法**：主构造器直接写 `val` 属性即可，既完成注入又完成不可变属性声明。

#### 12.3.4 示例 12-5：四种装配方式（p235）

```kotlin
@RestController
class GreetingController(val service: GreetingService) { /* ... */ }

@RestController
class GreetingController(@Autowired val service: GreetingService) { /* ... */ }

@RestController
class GreetingController @Autowired constructor(val service: GreetingService) {
    // ... (normal 4-space indent)
}

@RestController
class GreetingController {
    @Autowired
    lateinit var service: GreetingService
    // ... rest of class ...
}
```

| 选项 | 原文命名 | 写法要点 | 什么时候用 |
|---|---|---|---|
| **Option 1** | Class with a single constructor | 直接声明依赖，**单构造器的属性会被自动装配** | **首选**；最简洁 |
| **Option 2** | Explicit autowiring | 显式写 `@Autowired`，效果与 1 相同 | 但**显式声明后，即使你后来加了次级构造器，注入依然有效** |
| **Option 3** | Autowiring constructor call | `@Autowired` 放在 `constructor` 上 | 原文定位：**主要在有多个依赖要注入时使用**，是一种简化写法 |
| **Option 4** | Field injection | `@Autowired lateinit var` | **不被推荐（not preferred）**，但有时有用 |

> [!warning] 易错点：为什么字段注入必须配 `lateinit var`
> - `val` 属性**在声明时就必须有值**，无法"稍后由框架填进来" → 所以 `lateinit` 关键字**只能与 `var` 搭配**。
> - 代价：`var` 属性**按定义可以在之后任意时刻被修改**，这往往不是你想要的。
> - 原文结论：这正是（诸多原因之一）**构造器注入更受偏好**的原因。

#### 12.3.5 可选依赖：用可空类型表达「非必需」（p235-236）

- 规则：**如果某个类的属性不是必需的，就把它声明为可空**。Kotlin 会把这理解为**可选（optional）**。

**示例 12-6：带可选参数的控制器函数（p236）**

```kotlin
@GetMapping("/hello")
fun greetUser(@RequestParam name: String?) =
    Greeting(service.sayHello(name?: "World")) else Greeting()
```

> [!warning] 原文代码存疑（不替原文圆过去）
> 该代码片段在语料中呈现为 `= Greeting(service.sayHello(name?: "World")) else Greeting()`：**等号表达式体（expression body）与 `else` 分支在语法上不可能同时成立**——`else` 只属于 `if` 表达式。
> 推断原文此处缺失了类似 `if (name != null) ... else Greeting()` 的结构，**语料如此，如实标注，不做补写**。
> 可确定的结论只有一条：**把参数声明为 `String?`（而非 `String`），Kotlin 即认为该参数非必需**。

#### 12.3.6 JUnit 5 带来的两个新能力（p236-237）

| # | JUnit 5 提供、而 JUnit 4 没有的能力 |
|---|---|
| 1 | 测试类可以有**非默认构造器（nondefault constructor）** |
| 2 | 可以把测试类的**生命周期设为"每类一个实例"**，而**不是每个测试方法重新实例化一次** |

**示例 12-7：在 JUnit 5 中通过构造器参数注入依赖（p236）**

```kotlin
@DataJpaTest
class RepositoriesTests @Autowired constructor(
    val entityManager: TestEntityManager,
    val userRepository: UserRepository,
    val articleRepository: ArticleRepository) {

    // ... tests go here ...
}

// Another test, using the Spring RestTemplate class
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class IntegrationTests(@Autowired val restTemplate: TestRestTemplate) {
    // ... tests go here ...
}
```

> [!note] 关键结论：用了构造器注入，就不需要 `lateinit var`
> - **`RepositoriesTests`**（`@DataJpaTest`）：注入的是**用户自己创建的类**（`TestEntityManager`、`UserRepository`、`ArticleRepository`）。
> - **`IntegrationTests`**（`@SpringBootTest(webEnvironment = RANDOM_PORT)`）：在**随机端口**上启动测试服务器并部署 Web 应用，然后使用 **`TestRestTemplate`**（已被配置好正确端口）发起 REST 请求，例如 `getForObject` 或 `getForEntity`。
> - 注意第二个例子用的是 **Option 2 写法**（参数上直接 `@Autowired`），同样不需要 `lateinit`。

#### 12.3.7 三种注入/声明方式横向对比（本节汇总）

| 场景 | 写法 | Kotlin 侧代价 | 原文态度 |
|---|---|---|---|
| 必需依赖 | 构造器 `val` 参数（单构造器可省 `@Autowired`） | 无，属性还能保持 `val` 不可变 | **首选** |
| 必需依赖（多依赖/多加构造器） | `@Autowired constructor(...)` 或参数上 `@Autowired` | 无 | 推荐 |
| 必需依赖（只能用字段） | `@Autowired lateinit var` | 必须是 `var`，且可被后续修改 | 不推荐但可用 |
| 可选依赖 | 声明为**可空类型** `T?` | 使用时需处理 null | 表达 `required = false` 的 Kotlin 方式 |

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Spring 为什么「必须能继承你的类」？请用事务代理的 5 个步骤复述一遍。
> 2. Kotlin 类默认是什么绑定？`open` 关键字解决的是什么？为什么 Java 里没这个问题？
> 3. `all-open` 与 `kotlin-spring` 是什么关系？各自要不要自己声明注解清单？
> 4. `kotlin-spring` 预置了哪 5 个注解？`@Component` 又覆盖了哪些组合注解？
> 5. 示例 12-1 里 `kotlin-reflect` 是必需的吗？`-Xjsr305=strict` 管的是什么？
> 6. 为什么 `data class Person(val name: String, val dob: LocalDate)` 对 JPA 不合规？请说出两个原因。
> 7. `no-arg` 与 `kotlin-jpa` 是什么关系？`kotlin-jpa` 自动处理哪 3 个注解？
> 8. no-arg 合成的无参构造器，能在 Java / Kotlin 业务代码里直接调用吗？为什么？
> 9. Spring 团队对 JPA 实体的建议是什么（data class vs 普通类、`val` vs `var`）？理由是什么？
> 10. 什么情况下你**可以**继续用 data class 做持久化？
> 11. Hibernate 里主键为 null 代表什么状态？哪两种时机会出现？`@GeneratedValue` 又表示什么？
> 12. 单构造器的 Spring bean 还需要写 `@Autowired` 吗？为什么？
> 13. 示例 12-5 的四种写法分别叫什么？为什么 Option 4 是 "not preferred"？
> 14. `lateinit` 为什么只能配 `var`，不能配 `val`？
> 15. Kotlin 里如何表达「这个依赖是可选的」？对应 Spring 的哪个语义？
> 16. JUnit 5 相比 JUnit 4 多了哪两个与本章相关的能力？它们如何让你摆脱 `lateinit var`？
> 17. `@SpringBootTest(webEnvironment = RANDOM_PORT)` + `TestRestTemplate` 的组合解决了什么问题？
> 18. 示例 12-6 的代码在语料中存在什么语法矛盾？你能确定的结论是哪一条？

## 相关笔记

- [[Kotlin]]
- [[Spring框架]]
- [[Spring Boot]]
- [[依赖注入]]
- [[代理模式]]
- [[JPA]]
- [[Hibernate]]
- [[data class]]
- [[可空类型]]
- [[lateinit]]
- [[反射]]
- [[编译器插件]]
- [[Gradle]]
- [[Maven]]
- [[JUnit5]]
- [[Kotlin Cookbook]]


