---
title: "Introduction to Dagger 2"
source: "90a82d57c64043b6.txt"
author: ""
tags:
  - Java/依赖注入
  - 编译期代码生成
  - JSR-330
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 801
---

# Introduction to Dagger 2

> [!abstract] 全文主线
> 一篇 Dagger 2 入门文，讲清四件事：
> **① `1.` 它是轻量级的 DI 框架** → **② `2.` DI 框架的两种实现路线**（**运行时基于反射**（如 Spring）vs **编译时基于代码生成**（Dagger））→ **③ `3.` 构建配置**（引入 **Dagger compiler**，在 `target/generated-sources/annotations` 下生成代码）→ **④ `4.` Implementation**（`4.1` Module、`4.2` Component、`4.3` Client Code）。
> 一句话记忆：**Dagger 2 = JSR-330 注解 + 编译期生成注入器；`@Module` 提供依赖，`@Component` 生成注入器，运行时零反射。**

> [!info] 原文结构说明
> 语料保留了全部编号（`1 / 2 / 3 / 4 / 4.1 / 4.2 / 4.3`）与要点文字，**示例代码在抽取中丢失**。
> 本笔记**逐节展开、不合并编号**；代码按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论（尤其"Dagger 不支持在 private 域上注解""Dagger 不允许 unscoped 组件引用 scoped 绑定"）原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | 轻量级 DI 框架 |
| 2 | Dependency Injection | 运行时反射（Spring）vs **编译时代码生成**（Dagger） |
| 3 | Maven/Gradle Configuration | include the Dagger compiler → 生成代码到 `target/generated-sources/annotations` |
| 4 | Implementation | 用 JSR-330 的 `@Inject`；**private 字段不支持** |
| 4.1 | Module | `@Module` + `@Provides`；类似 Spring `@Service`/`@Bean` |
| 4.2 | Component | `@Component(modules=...)` 接口；类似 Spring `@Lookup` |
| 4.3 | Client Code | `mvn compile` 生成代码后使用 |

---

### 1 概述

> [!note] 原文要点（原样保留）
> **Dagger 2 是轻量级 DI 框架。**

| 要素 | 说明 |
|---|---|
| 性质 | **DI（Dependency Injection，依赖注入）框架** |
| 特点 | **轻量级（lightweight）** |
| 出处 | 由 **Square** 首创（Dagger 1），**Google** 接手重写为 **Dagger 2**；**Android 开发事实标准 DI 方案** |

**"轻量"体现在哪**（补充）：

| 维度 | 表现 |
|---|---|
| 运行时依赖极小 | 只有 `dagger` 运行时库（几十 KB），**无反射、无字节码增强** |
| 启动开销 | **零**（依赖关系在编译期就确定了，运行时只是 `new` 对象） |
| 无容器 | 没有 Spring 那样的 ApplicationContext 与 Bean 生命周期管理 |
| 错误暴露 | **编译期**（依赖缺失直接编译失败，而非启动报错） |

> [!tip] 复习建议
> 理解 Dagger 2 的关键一句话：**它不是"运行时查找依赖"，而是"编译期生成 `new` 对象的代码"。**
> 你写的 `@Inject` 最终会变成 `DaggerMyComponent.create().inject(this)` 这样的**生成类调用**。

---

### 2 Dependency Injection

> [!note] 原文要点（原样保留）
> **DI 框架实现的不同：在运行时还是编译时。**
> **运行时 DI 框架基于反射，易用但是性能不高，类似 Spring。**
> **编译时 DI 框架基于代码生成技术，即所有重量级操作在编译时执行，但是它在运行时更快。**

| 维度 | **运行时 DI**（如 Spring） | **编译时 DI**（Dagger 2） |
|---|---|---|
| 依据 | 原文：**基于反射** | 原文：**基于代码生成技术** |
| 重量级操作发生时机 | **运行时** | **编译时**（原文："所有重量级操作在编译时执行"） |
| 运行时性能 | **性能不高**（原文） | **更快**（原文） |
| 易用性 | **易用**（原文） | 需要理解生成机制，学习曲线陡 |
| 错误发现 | 运行时（启动失败 / 使用期 NPE） | **编译期**（依赖图不完整直接编译不过） |
| 动态性 | 强（可运行时替换 bean、条件装配、热更新） | 弱（依赖图**编译期固定**） |
| 典型代表 | **Spring**、Guice、CDI | **Dagger 2**、Micronaut(部分) |

> [!note] 核心考点
> 两条路线的本质权衡：**反射换来灵活性，代码生成换来性能与确定性**。
> Dagger 2 之所以被 Android 选中，正是因为移动端**启动时间与内存敏感**，无法承受反射扫描与运行时容器。

> [!warning] 易错点
> "性能不高"是**相对**的：Spring 的反射开销主要发生在**启动扫描**与**代理调用**上，稳态运行时的差距通常没那么大。
> 真正的决定性差异往往是**编译期错误检查**——Dagger 能在敲代码时就告诉你"这个依赖没提供"。

---

### 3 Maven/Gradle Configuration

> [!note] 原文要点（原样保留）
> **include the Dagger compiler，会在 `target/generated-sources/annotations` 下生成代码。**

```xml
<!-- 补充：Maven 配置 -->
<dependencies>
    <!-- ① 运行时库（注解与少量运行时类型） -->
    <dependency>
        <groupId>com.google.dagger</groupId>
        <artifactId>dagger</artifactId>
        <version>2.51.1</version>
    </dependency>
    <!-- ② 编译器（注解处理器）—— 原文强调"include the Dagger compiler" -->
    <dependency>
        <groupId>com.google.dagger</groupId>
        <artifactId>dagger-compiler</artifactId>
        <version>2.51.1</version>
        <scope>provided</scope>       <!-- 编译期使用，不打包 -->
    </dependency>
</dependencies>
```

```groovy
// 补充：Gradle 配置（Android/Kotlin 常见写法）
dependencies {
    implementation 'com.google.dagger:dagger:2.51.1'
    annotationProcessor 'com.google.dagger:dagger-compiler:2.51.1'
}
// Kotlin 项目用 kapt 替代 annotationProcessor
```

| 要素 | 说明 |
|---|---|
| **必须引入的部分** | **Dagger compiler**（原文明确点名） |
| 为什么 | 它是**注解处理器**，负责**生成注入器代码**；不带它，编译不报错但**拿不到生成的 `DaggerXxx` 类** |
| 生成位置 | **`target/generated-sources/annotations`**（Maven 约定目录） |
| 触发时机 | `mvn compile` 时由 `javac` 调起注解处理器 |

> [!warning] 易错点
> ① 只加 `dagger` 不加 `dagger-compiler` → **编译通过但代码里找不到 `DaggerMyComponent`**（最常见错误）。
> ② 反之，只加 compiler 不加运行时库 → 注解（`dagger` 提供）找不到，编译失败。
> ③ 两者**版本必须一致**。
> ④ IDE 里看不到生成类 → 需把 `target/generated-sources/annotations` **标记为 Generated Sources Root**（IntelliJ 通常自动做）。

---

### 4 Implementation

> [!note] 原文要点（原样保留，逐条）
> **Dagger 使用 JSR-330 标准，可使用 `@Inject` 注解。**
> **Dagger 不支持在 private 域上进行注解。**

| 要点 | 说明 |
|---|---|
| 标准 | **JSR-330**（Java 依赖注入标准，`javax.inject` 包） |
| 注解 | 可使用 **`@Inject`** |
| **限制** | **Dagger 不支持在 private 域（field）上进行注解** |

> [!warning] 易错点（原文明确点名，必考）
> **`private` 字段上的 `@Inject` 不会被 Dagger 处理。**
> 原因：Dagger 生成的代码是**普通的 Java 赋值语句**（`target.field = value;`），**无法从外部访问 private 字段**；它不像 Spring 那样用**反射 + `setAccessible(true)`** 强行写入。
> 对策：把字段声明为**包级可见（package-private，即不写修饰符）或 `public`**。这是 Dagger 代码里到处是"不加修饰符的字段"的原因。

> [!note] 核心考点：Dagger 的三件套
> | 组件 | 注解 | 职责 |
> |---|---|---|
> | **依赖提供方** | `@Module` + `@Provides` | **提供和构建依赖的对象** |
> | **注入器** | `@Component` | **接口**，由 Dagger 生成实现类，负责把依赖注入到目标 |
> | **注入点** | `@Inject` | 标记"这里需要注入"（构造器 / 字段 / 方法） |
>
> 原文表述：**"为了实现上面的注入，需要创建一个 module 用于提供和构建依赖的对象，和一个 component 是一个接口用于生成注入器。"**

#### 4.1 Module

> [!note] 原文要点（原样保留，逐条）
> **需要对一个类注解 `@Module`。声明该类可以使依赖对容器可用，类似 Spring `@Service`、`@Controller`。**
> **`@Provides` 表示可创建依赖，它类似 Spring `@Bean`；同时，可配置依赖的 scope，比如 `@Singleton`。**

```java
// 补充：Module 的标准写法
import dagger.Module;
import dagger.Provides;
import javax.inject.Singleton;

@Module                                   // ① 声明：本类使依赖对容器可用
public class VehiclesModule {

    @Provides                             // ② 表示该方法可创建依赖
    @Singleton                            // ③ 可配置 scope
    Engine provideEngine() {
        return new Engine();
    }

    @Provides
    Wheels provideWheels() {
        return new Wheels();
    }
}
```

| 注解 | 作用 | Spring 类比（原文给出） |
|---|---|---|
| **`@Module`** | 标注类：使其中的依赖**对容器可用** | 类似 **`@Service`、`@Controller`** |
| **`@Provides`** | 标注方法：**该方法可以创建依赖** | 类似 **`@Bean`** |
| **`@Singleton`** 等 scope | 配置依赖的作用域 | 类似 `@Scope` / `@Singleton` |

> [!note] 核心考点
> `@Module` 是**容器（工厂类）**，`@Provides` 是**工厂方法**。
> 一个 `@Provides` 方法的**返回值类型**就是它"能提供什么"，**参数**就是它"需要什么"（Dagger 会去别处找这些参数）——依赖图由此连接。

> [!warning] 易错点
> ① `@Provides` 方法**必须是非 private、非 static**（static 有特殊语义，需配合 `@Component` 的静态提供）。
> ② `@Module` 类本身**不需要** `@Inject` 字段，它是纯工厂。
> ③ `@Singleton` 来自 **`javax.inject`**（JSR-330），不是 Spring 的 `org.springframework.stereotype`——导错包 scope 不生效。

#### 4.2 Component

> [!note] 原文要点（原样保留，逐条）
> **这个类用于生成 `Car` 类并且注入上面定义的依赖 `VehiclesModule`。**
> **为了生成 `Car` 类，需要定义一个方法其返回值为 `Car`，并且在方法所在接口上注入 `@Component`，它类似 Spring 的 `@Lookup`。**
> **`@Component` 的参数 `modules` 表明 `Car` 的依赖是 `VehiclesModule`。**
> **同样，该接口被注解为 `@Singleton`，因为 Dagger 不允许 unscoped 组件引用 scoped 绑定。**

```java
// 补充：Component 的标准写法
import dagger.Component;
import javax.inject.Singleton;

@Singleton                                     // ④ scope：与 Module 中的 @Singleton 匹配
@Component(modules = { VehiclesModule.class })  // ①② 声明依赖来自哪些 Module
public interface VehiclesComponent {

    Car buildCar();                            // ③ 返回值类型为 Car → 用于"生成 Car"

    void inject(Car car);                      // 或：把依赖注入到已有实例
}
```

| 要素 | 原文表述 | 说明 |
|---|---|---|
| 用途 | **用于生成 `Car` 类并注入 `VehiclesModule` 定义的依赖** | Component = 注入器 |
| 形态 | **接口**（原文："方法所在接口"） | Dagger 为其生成实现类 `DaggerVehiclesComponent` |
| 生成方式 | **定义一个返回值类型为 `Car` 的方法** | 该方法的**返回类型**即"要造什么" |
| 注解 | **`@Component`** | 类似 Spring 的 **`@Lookup`**（原文类比） |
| `modules` 参数 | **`@Component(modules = ...)` 表明 `Car` 的依赖是 `VehiclesModule`** | 列出依赖来源 |
| scope | **该接口也被注解为 `@Singleton`** | 原因见下 |

> [!note] 核心考点（原文明确给出的规则）
> **"Dagger 不允许 unscoped 组件引用 scoped 绑定。"**
> 含义：如果 Module 里有 `@Singleton` 绑定（scoped binding），那么**引用它的 Component 也必须标注同一个 scope**（`@Singleton`）。
> 否则编译报错，典型信息：`...Component (unscoped) may not reference scoped bindings`。
> 记忆法：**scoped 的绑定必须挂在 scoped 的组件上**——否则"单例"的生命周期无从定义。

> [!warning] 易错点
> ① Component 必须是 **interface**（或 abstract class），**不能是普通类**。
> ② Component 里的方法若用于注入已有实例（`void inject(Car car)`），参数类型**必须是确切类型**，传父类/子类会编译失败（Dagger 不做多态推断）。
> ③ 忘了在 `modules` 里列出某个 Module → 编译期报"该依赖没有提供方"。

#### 4.3 Client Code

> [!note] 原文要点（原样保留）
> **使用 `mvn compile` 可以生成代码。**

```java
// 补充：客户端使用生成的代码
public class Main {
    public static void main(String[] args) {
        // ① 拿到生成的 Component 实现（类名 = Dagger + 接口名）
        VehiclesComponent component = DaggerVehiclesComponent.create();

        // ② 用 Component 生成 Car（对应 4.2 里 buildCar() 方法）
        Car car = component.buildCar();

        // ③ 或者注入到已有实例
        Car another = new Car();
        component.inject(another);
    }
}
```

| 步骤 | 说明 |
|---|---|
| ① **生成代码** | **`mvn compile`** 触发注解处理器（原文要点）→ 产出 `DaggerVehiclesComponent` |
| ② 获取注入器 | `DaggerVehiclesComponent.create()`（或用 `builder()` 传入 Module 实例） |
| ③ 取对象 / 注入 | `component.buildCar()` / `component.inject(target)` |

```bash
# 补充：完整构建流程
mvn compile      # 生成 DaggerXxxComponent 到 target/generated-sources/annotations
mvn package
```

> [!note] 核心考点：生成类的命名规则
> **接口 `VehiclesComponent` → 生成类 `DaggerVehiclesComponent`**（前缀 `Dagger`）。
> 这是 Dagger 的固定约定，找生成代码时按这个规律搜。

> [!warning] 易错点
> ① 没跑 `mvn compile` 就去引用 `DaggerVehiclesComponent` → IDE 报"找不到符号"。**先编译一次**。
> ② 每次改了 `@Module`/`@Component` 都要**重新编译**（注解处理器要重新跑）；IDE 的增量编译有时会漏，可执行 `mvn clean compile`。
> ③ `create()` 只在 **Module 都有无参构造**时可用；Module 需要带参构造时用 `builder().vehiclesModule(new VehiclesModule(...)).build()`。

> [!question] 自测
> 1. 运行时 DI 与编译时 DI 的核心差别？各自的代表框架？
> 2. 必须引入哪个依赖才能生成代码？生成到哪？
> 3. Dagger 用哪个 JSR 标准？`@Inject` 能标在 private 字段上吗？为什么？
> 4. `@Module` 与 `@Provides` 分别类比 Spring 的什么？
> 5. Component 是什么形态？如何指定依赖来源？
> 6. 为什么 Component 也要标 `@Singleton`？
> 7. 生成类的命名规则是什么？
> 8. 客户端如何触发代码生成？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

| 注解 / API | 包 | 作用 |
|---|---|---|
| `@Inject` | `javax.inject` | 标记注入点（构造器 / 字段 / 方法） |
| `@Module` | `dagger` | 声明依赖提供容器 |
| `@Provides` | `dagger` | 声明工厂方法 |
| `@Component(modules={...})` | `dagger` | 声明注入器接口 |
| `@Component.Builder` | `dagger` | 自定义 Component 构建器（Module 需传参时用） |
| `@Singleton` | `javax.inject` | scope：单例 |
| `@Scope`（自定义） | `javax.inject` | 自定义作用域（如 `@ActivityScope`） |
| `@Named("x")` | `javax.inject` | 同类型多实现的**限定符** |
| `@Qualifier`（自定义） | `javax.inject` | 自定义限定符（比 `@Named` 类型安全） |
| `@Subcomponent` | `dagger` | 子组件（继承父组件依赖，Android 常用） |
| `@Binds` | `dagger` | 把实现类绑定到接口（比 `@Provides` 更高效） |
| `@BindsInstance` | `dagger` | 把外部实例（如 Context）绑进依赖图 |
| `@IntoSet` / `@IntoMap` | `dagger.multibindings` | 多绑定到集合 / Map |
| `Lazy<T>` | `dagger` | 惰性注入（首次 `get()` 才创建） |
| `Provider<T>` | `javax.inject` | 每次 `get()` 得到**新实例** |
| `DaggerXxxComponent.create()` | 生成 | 创建注入器 |
| `DaggerXxxComponent.builder()...build()` | 生成 | 带参构建 |

> [!warning] 常见编译错误速查
> | 错误信息（大意） | 原因 | 对策 |
> |---|---|---|
> | `DaggerXxxComponent cannot be found` | 没引 `dagger-compiler` 或未 `mvn compile` | 加 compiler 依赖并重新编译 |
> | `@Inject fields may not be private` | **private 字段**（原文明示不支持） | 改为包级可见或 public |
> | `may not reference scoped bindings` | unscoped 组件引用了 scoped 绑定 | 给 Component 加同 scope 注解 |
> | `... is bound multiple times` | 同类型多个 `@Provides` 且无限定符 | 加 `@Named` / 自定义 `@Qualifier` |
> | `Missing binding for X` | 依赖图里没人提供 X | 补 `@Provides` 或给 X 加 `@Inject` 构造器 |

---

### 补充 B 依赖注入的三种方式

> [!note] 补充
> 语料未展开，此处补全，便于理解 `@Inject` 的三种落点。

| 方式 | 写法 | 特点 |
|---|---|---|
| **构造器注入**（推荐） | `@Inject public Car(Engine engine) {...}` | 依赖不可变、便于单测；Dagger 自动生成 `Car_Factory` |
| **字段注入** | `@Inject Engine engine;`（**非 private**） | 适用于无法控制构造器的场景（如 Activity） |
| **方法注入** | `@Inject void setEngine(Engine e) {...}` | 较少用 |

```java
// 补充：构造器注入（Dagger 最推荐）
public class Car {
    private final Engine engine;          // final 也可以：因为是构造器注入

    @Inject
    public Car(Engine engine) {           // @Inject 在构造器上
        this.engine = engine;
    }
}
```

> [!note] 核心结论
> **构造器注入**让 `Car` 的创建完全由 Dagger 掌握，字段可以是 `final`；
> **字段注入**因为要"从外部赋值"，所以**字段不能 private、也不能 final**——这正是原文那条限制的由来。

---

### 补充 C 与同类 DI 框架对比

> [!note] 补充
> 语料只对比了"运行时 vs 编译时"，此处补全到具体框架。

| 框架 | 时机 | 机制 | 生态/场景 |
|---|---|---|---|
| **Dagger 2** | **编译期** | **代码生成**（JavaPoet），JSR-330 | **Android 首选**；服务端也可用 |
| Spring | 运行时 | **反射** + 字节码增强 | **服务端绝对主流** |
| Guice | 运行时 | 反射 | 轻量、Google 服务端 |
| CDI（Weld / OpenWebBeans） | 运行时 | 反射 + 代理 | Java EE / Jakarta EE 规范 |
| Micronaut | **编译期** | 注解处理器生成 bean 定义 | 云原生、低内存、原生镜像 |
| Quarkus（Arc） | **编译期** | 编译期生成元数据 | 云原生、GraalVM |

**选型结论**：

1. **Android / 极致启动性能 / 编译期就要发现错误** → **Dagger 2**。
2. 服务端、要生态与动态性（条件装配、AOP、配置刷新）→ **Spring**。
3. 云原生 + 原生镜像 → **Micronaut / Quarkus**。

> [!warning] Dagger 的现实短板
> **样板代码多**（每个注入点都要写 Module/Component）、**错误信息晦涩**（生成代码报错难定位）、**动态能力弱**（无法运行时替换实现）。
> 这些是"编译期 DI"的固有代价，选型时要一并考虑。

> [!info] 记忆锚点
> 建议自己画一张"Dagger 依赖图"：
> `@Module(VehiclesModule) --@Provides--> Engine/Wheels` → `@Component(VehiclesComponent)` → 生成 `DaggerVehiclesComponent` → `buildCar()` → `Car(Engine)`。
> 核心结论：**Dagger 在编译期把这张图翻译成一串 `new` 与赋值语句，运行时不查表、不反射——这就是它"快"的全部秘密。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. Dagger 2 的定位？由谁维护？主要用在什么场景？
> 2. 运行时 DI 与编译时 DI 的差别？各自的代表框架？
> 3. "所有重量级操作在编译时执行"具体指什么？
> 4. 必须引入哪个 artifact 才能生成代码？生成到哪里？
> 5. 只引 `dagger` 不引 `dagger-compiler` 会怎样？
> 6. Dagger 遵循哪个 JSR 标准？
> 7. **为什么 `@Inject` 不能标在 private 字段上？**
> 8. `@Module` 类比 Spring 的什么？`@Provides` 呢？`@Component` 呢？
> 9. Component 必须是类还是接口？如何声明依赖来源？
> 10. **为什么 unscoped 组件不能引用 scoped 绑定？**
> 11. 生成类的命名规则是什么？
> 12. 如何触发代码生成？
> 13. `create()` 与 `builder()` 的适用差别？
> 14. 构造器注入相对字段注入的优势？
> 15. 同类型多个实现如何区分？
> 16. `Provider<T>` 与 `Lazy<T>` 的区别？
> 17. Dagger 相对 Spring 的三个优势与三个劣势？

## 相关笔记

- **Dagger 2**
- [[依赖注入]]
- **JSR-330**
- **注解处理器**
- **代码生成**
- **反射**
- **控制反转**
- **Spring Framework**
- **Android开发**
- **单例作用域**
- [[Maven]]
- **Gradle**

