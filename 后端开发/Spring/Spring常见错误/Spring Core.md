---
title: Spring Core
source: "f43886a457120957.txt"
author: ""
tags:
  - 后端开发
  - Java
  - Spring
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 36938
---

# Spring Core

> [!abstract] 全文主线
> 本篇是一份「Spring 常见错误」排错型笔记，覆盖 **Bean 定义 → 依赖注入 → 生命周期 → AOP → 事件** 五条主线，全部以「现象 → 源码级原因 → 修正」三段式展开：
> 1. **Bean 定义**：`@SpringBootApplication` 隐式携带 `@ComponentScan`，默认只扫 `declaringClass` 所在包；显式指定 `basePackages` 会**丢掉**默认包。Bean 显式定义构造器后，Spring 会按构造器参数去容器找 Bean（找不到就装配失败；集合类型会 fallback 成空集合）。单例 Bean 里 `@Autowired` 一个 `@Scope(prototype)` Bean，属性**只会装配一次**从而被"固定"。
> 2. **依赖注入**：`@Autowired` 多候选时按 `@Primary → @Priority → 属性名严格匹配` 决策，都失败且 `required=true` 就报 `NoUniqueBeanDefinitionException`；`@Qualifier` 走精确匹配；默认 Bean 名由 `AnnotationBeanNameGenerator#buildDefaultBeanName` + `Introspector.decapitalize` 生成（**前两个字母都大写则原样保留**，如 `SQLiteDataService`）；内部类默认名带 `OuterClass.InnerClass` 的 `.`；`@Value` 的占位符**不止查 application.properties**，而是按 `PropertySources` 顺序查（含 `systemEnvironment`、`systemProperties`）；集合注入的「收集方式」与「直接装配方式」互斥。
> 3. **生命周期**：`doCreateBean` 的顺序是 `createBeanInstance → populateBean → initializeBean`，因此构造器里用 `@Autowired` 字段必然 NPE；`@Bean` 默认 `destroyMethod = INFER_METHOD`，会自动把 `close`/`shutdown` 注册为销毁回调，而 `@Component` 不会。
> 4. **AOP**：本质是动态代理；`this.xxx()` 走的是原始对象故无增强；CGLIB 代理用 `Objenesis`（`ReflectionFactory.newConstructorForSerialization`）实例化，**成员变量不初始化**；Advisor 顺序 = 增强类型固定序 `Around → Before → After → AfterReturning → AfterThrowing`，同类型再按**方法名 ASCII** 排序。
> 5. **事件**：三组件（Event / Multicaster / Listener）；Spring Boot 启动走 `refresh()` 而非 `start()`，故 `ContextStartedEvent` **不会**抛出；`ApplicationEnvironmentPreparedEvent` 属于 `initialMulticaster` 体系，需 `spring.factories` 注册；监听器串行执行，一个抛异常后面全挂，可用 `ErrorHandler` 或 `Executor` 线程池解决。

> [!warning] 语料形态说明（务必先读）
> 本语料是课程讲稿转写，**绝大多数代码块、日志输出与调试截图在语料中被剥离**，正文只保留"具体定义如下 / 参考下面代码 / 如图所示"这类引导语。本笔记的做法是：
> - 凡语料**明确点名**的类名、方法名、注解、属性名、优先级顺序、调用链，均原样保留并可复核；
> - 凡语料说"代码如下"但**代码确实缺失**的位置，统一用 `> [!warning] 语料缺失` 标注，**不补造代码**；
> - 极少数用代码块形式复现的调用链/配置片段，均来自语料文字中明确给出的字符串（如 `basePackages = "com.spring.puzzle.class1.example1.controller"`），并在附近注明来源。

---

## 一、Spring Bean 定义常见错误

> [!note] 本组三个案例的共同根因
> 都是"**Spring 的隐式规则**"与"**写 Java 代码的直觉**"不一致：扫描范围有默认值、构造器参数会被自动装配、单例属性只装配一次。

### 1.1 隐式扫描不到 Bean 的定义

**现象**：原本 `HelloWorldController` 与 `Application` 同在 `application` 包下，`@RestController` 正常生效；重构时把 Controller 挪到独立的 `controller` 包，**代码一行没改，Web 应用却失效**——找不到 `HelloWorldController` 这个 Bean。

#### 1.1.1 案例解析

关键点在于 `Application.java` 上的 `@SpringBootApplication`：它继承（组合）了一批注解，其中**开启组件扫描**的那一个就是 `@ComponentScan`。

- `@ComponentScan` 的扫描位置由 **`basePackages` 属性**指定；
- 本案例中 `basePackages` **没有指定**，默认为空 `{ }`；
- 为空时，扫描包 = **`declaringClass` 所在的包**，本案例中 `declaringClass` 就是 `Application.class`，因此只扫 `com.spring.puzzle.class1.example1.application`。

调用链（语义层面）：

```
@ComponentScan.basePackages == {}
        ↓
扫描包 = declaringClass 所在包 = Application.class 所在包
        ↓
controller 包（独立新建）不在扫描范围内 → HelloWorldController 不被注册
```

#### 1.1.2 问题修正

修正方式一：显式配置 `@ComponentScan`，额外把新包加进去。

```java
// 语料给出的显式配置形态（包名取自原文案例）
@ComponentScan(basePackages = "com.spring.puzzle.class1.example1.controller")
```

> [!warning] 这里的坑：顾此失彼
> 原文明确提醒：**显式指定后，默认的扫描范围（即 `com.spring.puzzle.class1.example1.application`）就不会被添加进去了**。所以正确写法要把**两个包都列上**，或改用 `@ComponentScans`（复数）一次列多个 `@ComponentScan`。

| 写法 | 扫描范围 | 风险 |
| --- | --- | --- |
| 不写（依赖 `@SpringBootApplication` 默认） | `Application.class` 所在包 | 新增其它包下的组件扫不到 |
| `@ComponentScan(basePackages = "…controller")` | 仅 controller 包 | **application 包被丢弃**，原 Bean 全丢 |
| `@ComponentScans({ @ComponentScan(…application), @ComponentScan(…controller) })` | 两个包都要 | 推荐，显式且完整 |

> [!note] 教训
> 原文总结："如果对源码缺乏了解，很容易会顾此失彼。以 ComponentScan 为例，原有的代码扫描了默认包而忽略了其它包；而一旦显式指定其它包，原来的默认扫描包就被忽略了。"

### 1.2 定义的 Bean 缺少隐式依赖

**场景**：`ServiceImpl` 标记 `@Service` 成为 Bean，并且**显式定义了一个构造器** `ServiceImpl(String serviceName)`。

```java
@Service
public class ServiceImpl {
    private String serviceName;
    public ServiceImpl(String serviceName) { this.serviceName = serviceName; }
}
```

> [!warning] 语料缺失
> 原文此处给出了完整类定义与报错堆栈，语料中代码与异常文本均被剥离；上面代码为按原文文字描述（`@Service` + 显式构造器 `ServiceImpl(String serviceName)`）还原的最小形态。

#### 1.2.1 案例解析

创建 Bean 的入口是 `AbstractAutowireCapableBeanFactory#createBeanInstance`，两大步骤：

| 步骤 | 方法 | 作用 |
| --- | --- | --- |
| ① 寻找构造器 | `determineConstructorsFromBeanPostProcessors` | 由 `SmartInstantiationAwareBeanPostProcessor` 推断候选构造器 |
| ② 反射创建实例 | `ConstructorResolver#autowireConstructor` | 带着构造器 + 参数去反射 `newInstance` |

第 ② 步还需要知道**构造器参数的值**，参数数组的构建走 `createArgumentArray`，其最终实现是**从 `BeanFactory` 中取 Bean**：

```
ConstructorResolver#autowireConstructor
    → createArgumentArray(...)
        → resolveAutowiredArgument(...)   // 最终落到 BeanFactory 取 Bean
```

本案例中 `String serviceName` 在容器里找不到对应 Bean，于是抛出装配失败异常。

#### 1.2.2 问题修正

> [!note] Spring 的隐式规则（必须背下来）
> "我们定义一个类为 Bean，如果再显式定义了构造器，那么这个 Bean 在构建时，**会自动根据构造器参数定义寻找对应的 Bean**，然后反射创建出这个 Bean。"

修正方式：直接提供一个可被装配给构造器参数的 Bean（例如显式定义一个 `String` 类型的 Bean）。

> [!warning] 后续陷阱：两个构造器时无法确定调用哪个
> 原文接着举了一个"看似可以运行"的改法：再增加一个构造器（如无参 + 带参并存）。用非 Spring 的思维看没问题，但 Spring 内部是**反射构建**：
> - 两个构造器都可以调用时，Spring **无从选择**；
> - 于是退而尝试调用**默认构造器**，而默认构造器并不存在 → 出错。
>
> 推论：定义 Bean 时**不要留多个"等价可用"的构造器**，或显式用 `@Autowired` 标注要用的那一个。

> [!note] 思维方式的纠正
> 原文强调："不要总想着定义的 Bean 也可以在非 Spring 场合直接用 `new` 关键字显式使用，这种思路是不可取的。"

#### 1.2.3 案例解析 2：构造器参数是集合类型时不会报错

把构造器参数从 `String` 改成 `List`，**程序不报错，而是输出 `[]`**。

原因定位在 `ConstructorResolver#resolveAutowiredArgument`：

- 构建集合类型的构造参数时，如果找不到合适的 Bean，**不是直接报错，而是尝试 fallback**；
- fallback 语句创建一个**空集合**作为构造参数传入；
- 最终 `serviceNames` 被设置为一个空的 `List`，所以输出 `[]`。

| 构造器参数类型 | 容器里找不到对应 Bean 时的行为 |
| --- | --- |
| 普通类型（如 `String`） | 直接抛出装配失败异常 |
| 集合类型（如 `List<String>`） | **fallback**：创建一个空集合注入，不报错 |

> [!warning] 排错提示
> 集合类型构造参数"静默变空"是很难发现的 bug：没有异常、没有日志，只是数据为空。看到构造器注入的集合为 `[]` 时，先怀疑**根本没找到候选 Bean**。

### 1.3 原型 Bean 被固定

**场景**：`ServiceImpl` 标记为原型（`SCOPE_PROTOTYPE`），在 `HelloWorldController` 中用 `@Autowired` 注入：

```java
@RestController
public class HelloWorldController {
    @Autowired
    private ServiceImpl serviceImpl;
    // ... 多次访问 http://localhost:8080/hi
}
```

**现象**：不管访问多少次 `http://localhost:8080/hi`，结果**始终不变**——原型没生效。

#### 1.3.1 案例解析

装配链路：

```
HelloWorldController 创建
  → 构造器反射出实例
  → AbstractAutowireCapableBeanFactory#populateBean   // 填充属性
      → AutowiredAnnotationBeanPostProcessor
          → DefaultListableBeanFactory#findAutowireCandidates   // 找出 ServiceImpl 类型的 Bean
              → 反射设置到 field: serviceImpl
```

关键点：这个 field 的赋值**只发生一次**（发生在 `HelloWorldController` 这个**单例** Bean 创建时），之后就被固定下来了，**不会因为 `ServiceImpl` 标记了 `SCOPE_PROTOTYPE` 而改变**。

> [!warning] 一句话结论
> "当一个**单例**的 Bean，使用 `@Autowired` 注解标记其属性时，你一定要注意**这个属性值会被固定下来**。"

#### 1.3.2 问题修正

修正思路：不要把它固定在属性上，**每次使用时重新获取一次**。两种修正方式：

**方式一：自动注入 `ApplicationContext`**

```java
@RestController
public class HelloWorldController {
    @Autowired
    private ApplicationContext applicationContext;

    public ServiceImpl getServiceImpl() {
        return applicationContext.getBean(ServiceImpl.class);  // 每次调用重新获取
    }
}
```

**方式二：使用 `@Lookup` 注解**

```java
@RestController
public class HelloWorldController {
    @Lookup
    public ServiceImpl getServiceImpl() {
        return null;   // 实现内容不重要，见下方解析
    }
}
```

`@Lookup` 生效机制：

- 方法调用最终**不会走进** `return null` 这条语句；
- 而是走 `CglibSubclassingInstantiationStrategy.LookupOverrideMethodInterceptor`，其拦截方法为 `LookupOverrideMethodInterceptor#intercept`；
- 在拦截器中**通过 `BeanFactory` 获取 Bean**（每次都新取一个原型实例）。

原文验证实验：在 `getServiceImpl()` 里加一行日志输出，运行后**没有日志输出**，证明方法体确实没被执行。

| 修正方式 | 机制 | 侵入性 |
| --- | --- | --- |
| 注入 `ApplicationContext` + `getBean` | 显式查容器 | 代码里出现 Spring API |
| `@Lookup` 标注方法 | CGLIB 生成子类，覆写方法，`LookupOverrideMethodInterceptor` 拦截后从 `BeanFactory` 取 Bean | 方法体可留空，对业务代码零侵入 |

> [!note] `@Lookup` 生效前提
> 被标注的类会被 CGLIB 子类化（策略类 `CglibSubclassingInstantiationStrategy`），因此类与方法不能被 `final` 修饰（这是 CGLIB 的通用约束）。

---

## 二、Spring Bean 依赖注入常见错误（上）

### 2.1 案例 1：过多赠予，无所适从

**场景**：学籍管理系统，`DataService` 接口 + `OracleDataService` 实现；后来为降本新增 `CassandraDataService` 实现。

**现象**：**新增实现后程序直接无法启动**（新增前一切正常）。

#### 2.1.1 案例解析

一个 Bean 被构建的核心两步：

| 步骤 | 方法 | 本案例中的对应动作 |
| --- | --- | --- |
| ① 构造 | `AbstractAutowireCapableBeanFactory#createBeanInstance` | 构造器反射出 `StudentController` 实例 |
| ② 填充 | `AbstractAutowireCapableBeanFactory#populateBean` | 设置 `@Autowired` 标记的 `dataService` 属性 |

> [!warning] 原文笔误
> 原文此处写作 `AbstractAutowireCapableBeanFactory#populate`，实际方法名为 **`populateBean`**。

第 ② 步"填充"的关键是执行各种 `BeanPostProcessor`。因为 `StudentController` 含有 `@Autowired` 成员，所以用到 **`AutowiredAnnotationBeanPostProcessor`**，其装配过程细分为：

1. **寻找出所有需要依赖注入的字段和方法** —— `AutowiredAnnotationBeanPostProcessor#postProcessProperties`；
2. **根据依赖信息寻找依赖并完成注入** —— 字段注入走 `AutowiredFieldElement#inject`。

报错发生在第 2 步的"寻找依赖"环节，具体在 `DefaultListableBeanFactory#doResolveDependency`。

**按 `DataService` 类型找依赖时找到 2 个候选**（`CassandraDataService` 与 `OracleDataService`）。当**同时满足以下两个条件**时抛出本案例错误：

**条件 1：`determineAutowireCandidate` 选不出优先级最高的依赖**

`DefaultListableBeanFactory#determineAutowireCandidate` 的决策顺序：

| 优先级 | 依据 |
| --- | --- |
| 1 | `@Primary`（被标记的候选者优先级最高） |
| 2 | `@Priority` |
| 3 | **Bean 名字与属性名的严格匹配** |
| — | 以上都没有、名字也不精确匹配 → 返回 `null`（无法决策） |

**条件 2：`@Autowired` 的 `required` 保持默认 `true`，且属性类型不是"可容纳多个 Bean"的类型**

可容纳多个的类型指数组、`Map`、集合等，判定方法为 `DefaultListableBeanFactory#indicatesMultipleBeans`。

> [!note] 结论
> 案例中既没有 `@Primary`/`@Priority`，属性名也没精确匹配，且 `dataService` 是单值非集合类型 → **两个条件同时成立 → 报错**。

#### 2.1.2 问题修正

思路：**打破上述两个条件中的任何一个**（让候选项具有优先级，或压根不用选择）。

> [!warning] 不是每种打破方式都符合业务
> 原文特别提醒：用 `@Primary` 让某一个候选者胜出，虽然能消除报错，但**不一定符合业务需求**——比如业务上就是需要两种数据库都能用，而不是顾此失彼。

推荐修法：**让属性名与 Bean 名字精确匹配**（利用条件 1 的第 3 条规则）。

```java
// 需要 Oracle 时
@Autowired
private DataService oracleDataService;      // 属性名 = Bean 名 oracleDataService

// 需要 Cassandra 时
@Autowired
private DataService cassandraDataService;   // 属性名 = Bean 名 cassandraDataService
```

| 修法 | 做法 | 适用 |
| --- | --- | --- |
| `@Primary` | 在某个实现上标 `@Primary` | 只有一个"默认"实现，其它都是特例 |
| `@Qualifier` | 显式指定 Bean 名 | 明确点名要哪一个（见案例 2） |
| 属性名 = Bean 名 | 改字段名 | 多实现并存、按业务各取所需 |
| 改成集合注入 | `List<DataService>` 全收 | 需要全部实现 |

### 2.2 案例 2：显式引用 Bean 时首字母忽略大小写

用 `@Qualifier` 显式指定即可精确匹配到一个 Bean，**压根不会进入后面的优先级决策过程**：

```java
@Autowired
@Qualifier("cassandraDataService")
private DataService dataService;
```

#### 2.2.1 现象：首字母大小写两个"矛盾"的结论

- 把 `@Qualifier("CassandraDataService")`（首字母大写）写进去 → **报错**，于是得出结论："Bean 名若未显式指明，就应该是类名，不过首字母应该小写。"
- 但新增一个 `SQLiteDataService` 实现后，按此经验用首字母小写的 `sqliteDataService` 去引用 → **依然报错**；改成 `SQLiteDataService`（原样）→ **反而通过**。

> [!warning] 原文矛盾/表述不清
> 原文在描述 `SQLiteDataService` 时，前后分别出现"我们很容易使用下面的代码来引用这个实现（报错）"与"如果改成 `SQLiteDataService`，则运行通过了"。结合后文的源码解析，正确的完整结论只有一个：**默认名由 `Introspector#decapitalize` 生成，只有当类名前两个字母都大写时才原样保留**。切勿把"首字母一定小写"当成普适规则。

#### 2.2.2 案例解析

1. 因名称问题找不到 Bean 时，直接抛出 **`NoSuchBeanDefinitionException`**。
2. Spring Boot 启动会自动扫描 Package，找出直接或间接标记了 `@Component` 的类（`CassandraDataService`、`SQLiteDataService` 标了 `@Repository`，而 `@Repository` 本身被 `@Component` 标记，属**间接标记**），生成 `BeanDefinition`，组装成 `BeanDefinitionHolder` 返回上层。
3. `BeanNameGenerator#generateBeanName` 有两种实现；注解标记的 Bean 走 **`AnnotationBeanNameGenerator#generateBeanName`**：

```
AnnotationBeanNameGenerator#generateBeanName
  ├─ 显式指定了名称？ → 用显式名称
  └─ 否则 → buildDefaultBeanName(...)
                ├─ ClassUtils#getShortName   // 取简短类名（内部类情形见案例 3）
                └─ Introspector#decapitalize // 首字母大小写变换
```

`Introspector#decapitalize` 的规则（原文表述）：

> **如果一个类名是以两个大写字母开头的，则首字母不变；其它情况下默认首字母变成小写。**

因此：

| 类名 | 默认 Bean 名 | 原因 |
| --- | --- | --- |
| `CassandraDataService` | `cassandraDataService` | 只有首字母大写 → 转小写 |
| `SQLiteDataService` | `SQLiteDataService`（**原样**） | `SQ` 两个字母都大写 → 不变更 |
| `OracleDataService` | `oracleDataService` | 同上规则 |

#### 2.2.3 问题修正

1. **引用处纠正首字母大小写**：把 `@Qualifier` 的值改成与默认名一致；
2. **定义处显式指定 Bean 名**：保持引用代码不变，在定义处写 `@Service("CassandraDataService")` / `@Repository("...")`。

> [!note] 原文建议
> "不想纠结于首字母到底是大写还是小写，建议你用**第二种方法**（定义处显式指定）去避免困扰。"

### 2.3 案例 3：引用内部类的 Bean 遗忘类名

**场景**：定义一个**内部类**实现新的 `DataService`：

```java
// 语料形态：原文给出类定义但代码块被剥离，此处按文字描述还原结构
public class StudentController {
    @Repository
    public static class InnerClassDataService implements DataService { ... }
}
```

引用时直接写内部类短名首字母小写（吸取案例 2 教训）：

```java
@Autowired
@Qualifier("innerClassDataService")
private DataService innerClassDataService;
```

**结果仍然报错"找不到 Bean"**。

#### 2.3.1 案例解析

回到 `AnnotationBeanNameGenerator#buildDefaultBeanName`：在最后变换首字母**之前**，有一行是对类名的处理，实现在 **`ClassUtils#getShortName`**。

对内部类：

```
原始类名（示意）:  com.spring.puzzle...StudentController.InnerClassDataService
        ↓ ClassUtils#getShortName
得到的名称（示意）: StudentController.InnerClassDataService      // 带外类名 + 点号
        ↓ Introspector#decapitalize（前两个字母只有一个大写）
最终 Bean 名（示意）: studentController.InnerClassDataService     // 含 "."
```

所以直接用 `innerClassDataService` 当然找不到。

> [!warning] 语料缺失
> 原文此处"经过这个方法的处理后，我们得到的其实是下面这个名称"与"最终获取的 Bean 名称如下"两处**具体字符串在语料中缺失**。上面的 `StudentController.InnerClassDataService` / `studentController.InnerClassDataService` 是按 `ClassUtils#getShortName`（保留 `Outer.Inner` 形态）与 `decapitalize` 规则推出的**推断值**，请以上机验证为准；不变的事实是：**内部类的默认 Bean 名含有 `.`**。

#### 2.3.2 问题修正

按真实 Bean 名引用即可：

```java
@Autowired
@Qualifier("studentController.InnerClassDataService")
private DataService innerClassDataService;
```

#### 2.3.3 案例解析 2：内部类能否用"属性名 = Bean 名"的方式引用？

两种引用方式的对比：

| 方式 | 做法 | 对内部类是否可行 |
| --- | --- | --- |
| ① `@Qualifier("...")` | 显式写 Bean 名 | **可行**（`.` 在字符串里合法） |
| ② 属性名 = Bean 名 | 靠 `DefaultListableBeanFactory#matchesBeanName` 匹配 | **不可行** |

原因：

- 决策谁优先时，最终用属性名匹配的执行在 `DefaultListableBeanFactory#matchesBeanName`，关键实现是一行"**属性名 == Bean 名，或属性名等于某个别名**"的判断；
- 内部类的 Bean **没有被赋予别名**；
- 而 **Java 属性名中不可能含有 `.`**，因此永远匹配不上 `studentController.InnerClassDataService`。

> [!note] 结论
> 内部类若**未显式指定名称或别名**，想靠"属性名与 Bean 名一致"来引用是**行不通**的，只能用 `@Qualifier` 或显式命名。

---

## 三、Spring Bean 依赖注入常见错误（下）

### 3.1 案例 1：`@Value` 没有注入预期的值

**前置认知纠正**：

| 对比项 | `@Autowired` | `@Value` |
| --- | --- | --- |
| 是否必须设置属性值 | 一般不设置 | **必须指定一个字符串值** |
| 只能装配 String？ | — | **不是**。原文明确指出"因 `@Value` 常用于 String 装配而误以为它不能用于非内置对象装配"是**常见误区**；配合转换器（如字符串 → `UUID` 的 `UUIDEditor`）可以装配任意类型 |

#### 3.1.1 现象

`application.properties` 中：

```properties
username=admin
password=pass
```

Bean 中分别引用：

```java
@Value("${username}")
private String username;

@Value("${password}")
private String password;
```

**结果**：`password` 正确返回 `pass`，但 `username` **不是 `admin`，而是运行程序的计算机用户名**。

> [!warning] 语料缺失
> 原文"其中 student 这个 Bean 定义如下"、"典型的方式参考下面的示例"等处的代码块均被剥离。

#### 3.1.2 案例解析

`@Value` 的核心工作流在 `DefaultListableBeanFactory#doResolveDependency`，分三步：

| 步骤 | 动作 | 关键方法 |
| --- | --- | --- |
| ① 寻找 `@Value` | 判断字段是否被 `@Value` 标记 | `QualifierAnnotationAutowireCandidateResolver#findValue` |
| ② 解析 `@Value` 的字符串值 | 结果可能是字符串，也可能是对象，取决于字符串怎么写 | 占位符替换（`PropertySourcesPlaceholderConfigurer`） |
| ③ 类型转化 | 结果与目标类型不匹配时找转换器 | 例如字符串 → `UUID` 由 `UUIDEditor` 完成 |

问题出在**第 ② 步的"替换占位符"**：

- 替换工作由 **`PropertySourcesPlaceholderConfigurer`** 根据 **`PropertySources`** 完成；
- `${username}` 的查找**并不局限于 `application.properties`**；
- 调试可见多个"源"（原文列举了包括 `systemEnvironment`、`systemProperties` 在内的多个源，具体清单在语料中缺失）；
- 查找实现见 `PropertySourcesPropertyResolver#getProperty`：**源存储在 `CopyOnWriteArrayList` 中、启动时被有序固定**，逐个源查找，**在某个源找到就直接返回**；
- 而 `systemEnvironment` 中恰好有一个同名的 `username`（值为机器用户名），且顺序在配置文件之前 → 抢先命中。

> [!warning] 排错要点
> 这是一个"误打误撞"的例子：`systemEnvironment` 里刚好有同名的 `username`。`systemProperties`（JVM `-D` 参数）同样如此。这些系统参数/环境变量数量很多，**只要你的 `@Value` key 与之同名，就会被抢先命中**。

#### 3.1.3 问题修正

修改方式：**避免与环境变量重名**（同时也要避免与系统变量等其它变量冲突），例如把 key 改成带业务前缀的名字：

```properties
# 修正前：username=admin      → 与 systemEnvironment.username 冲突
app.user.name=admin
```

```java
@Value("${app.user.name}")
private String username;
```

> [!note] 通用建议
> 给所有配置 key 加**业务前缀**是性价比最高的规避手段；另外可用 `spring.config` 相关机制或显式指定前缀来降低冲突面。

### 3.2 案例 2：错乱的注入集合

**需求**：把多个 `Student` Bean 收集到一个 `List` 中。

**方式 A —— 收集方式**（依赖 Spring 的"按类型收集"能力）：

```java
@Autowired
private List<Student> students;   // 自动把容器里所有 Student 收集起来
```

**方式 B —— 直接装配方式**（自己定义一个 `List` 类型的 Bean）：

```java
@Bean
public List<Student> students() { ... }   // 语料中具体构造代码缺失
```

**现象**：两种方式**单用都没问题**；一旦**同时存在**，后期以方式 B（直接添加 `List` Bean）加入的 `Student` **都不生效**。

#### 3.2.1 案例解析

**收集方式**的实现在 `DefaultListableBeanFactory#resolveMultipleBeans`，三步：

| 步骤 | 动作 | 关键细节 |
| --- | --- | --- |
| ① 获取集合元素类型 | 目标是 `List<Student>` → 元素类型 `Student` | `resolveMultipleBeans` 内获取 |
| ② 按元素类型找出所有 Bean | `findAutowireCandidates` 之类按类型匹配 | 得到所有 `Student` Bean |
| ③ 按目标类型转化 | 结果以 `java.util.LinkedHashMap.LinkedValues` 形式存储，需转成 `List` | 转化器：**`CollectionToCollectionConverter`** |

**直接方式**就是按 `students` 这个 Bean 名直接找 `List` 类型的 Bean 装配给属性。

**两者共存时的仲裁**在 `DefaultListableBeanFactory#doResolveDependency` 的几行关键代码（语义）：

> **先用收集方式找；只要能找到任何一个对应的 Bean，就直接返回；一个都没找到时，才回退到直接装配方式。**

因此本案例中"收集方式"总能找到 `Student` Bean，永远命中，**方式 B 定义的 `students` 这个 `List` Bean 永远不会生效**。

#### 3.2.2 问题修正

**二选一，绝不混用**：

```java
// 修法一：只用直接装配方式
@Autowired
private List<Student> students;   // 由名为 students 的 List Bean 提供

// 修法二：只用收集方式
@Autowired
private List<Student> students;   // 由容器中所有 Student Bean 收集而来
```

> [!warning] 原文结论
> "在对于同一个集合对象的注入上，混合多种注入方式是不可取的，这样除了错乱，别无所得。"

| 注入集合的方式 | 数据来源 | 能否与另一种共存 |
| --- | --- | --- |
| 收集方式 | 按元素类型扫描全部 Bean + `CollectionToCollectionConverter` 转化 | **不能**（优先命中） |
| 直接装配方式 | 按属性名/Bean 名找一个 `List` Bean | 仅在收集方式"一个都没找到"时才生效 |

#### 3.2.3 案例解析 2：集合注入的排序

收集结果是可排序集合（`List`）时，排序发生在 `DefaultListableBeanFactory#resolveMultipleBeans` 中（案例解析时被省略的非关键代码）。

排序执行链：

```
resolveMultipleBeans(...)
  → OrderComparator#doCompare(...)
      → AnnotationAwareOrderComparator#findOrder(...)   // 获取 order 值（优先级）
```

`findOrder` 有两种取值方式：

| 来源 | 方法 |
| --- | --- |
| `@Order` 注解 | `AnnotationAwareOrderComparator#findOrderFromAnnotation` |
| `Ordered` 接口的实现方法 | `OrderComparator#findOrder` |

**修法（不能改类继承关系时）**：在 Bean 类上加 `@Order` 调整顺序。

```java
@Order(1)   // 值越小越靠前
@Component
public class Student1 implements Student { ... }
```

> [!note] 补充认知
> 除 `List` 外，注入 `Map` 时 key 为 Bean 名、value 为 Bean 实例（语料未展开，此处仅作提示，不作为原文结论）。

---

## 四、Spring Bean 生命周期常见错误

### 4.1 案例 1：构造器内抛空指针异常

**场景**：宿舍管理系统，`LightMgrService` 管理 `LightService`，希望在 `LightMgrService` 初始化时自动调用 `LightService#check()` 检查所有宿舍灯电路。

```java
@Service
public class LightMgrService {
    @Autowired
    private LightService lightService;

    public LightMgrService() {
        lightService.check();     // 期望打印 "check all lights"
    }
}
```

**结果**：`NullPointerException`。

> [!warning] 原文笔误
> 原文此处写作"通过 **`@Autoware`** 注入的成员变量"，正确写法为 **`@Autowired`**。

#### 4.1.1 案例解析

Spring 启动时序分三部分：

| 部分 | 内容 | 与本案例的关系 |
| --- | --- | --- |
| 第一部分 | 把必要的系统类（尤其是 Bean 后置处理器）注册进容器，包括 **`CommonAnnotationBeanPostProcessor`** | 说明该处理器何时被加载 |
| 第二部分 | 把这些后置处理器实例化并注册到容器 | 同上 |
| 第三部分 | 实例化所有用户定制类，调用后置处理器完成装配、初始化等 | **本案例问题所在** |

第三部分：初始化单例类的一般过程

```
getBean() → doGetBean() → getSingleton()
        ↓ Bean 不存在
createBean() → doCreateBean()
```

`doCreateBean()` 的三个关键步骤（按顺序）：

| 顺序 | 方法 | 功能 |
| --- | --- | --- |
| 1 | `createBeanInstance` | **实例化** Bean（调用构造器） |
| 2 | `populateBean` | **注入** Bean 依赖（装配 `@Autowired` 字段） |
| 3 | `initializeBean` | **初始化** Bean（如执行 `@PostConstruct` 标记的方法） |

继续往下追 `createBeanInstance`：

```
DefaultListableBeanFactory#instantiateBean()
  → SimpleInstantiationStrategy#instantiate()
      → BeanUtils#instantiateClass()
          → ctor.newInstance()        // 默认构造器在此被调用
```

**这是 Spring 也无法控制的**：默认构造器在类实例化阶段就被自动调用了，而负责自动装配的 `populateBean` **还没执行**，此时 `lightService` 仍是 `null` → NPE 理所当然。

> [!note] 拓展知识点（原文明确给出）
> 1. 很多必要的系统类（尤其是 Bean 后置处理器，如 `CommonAnnotationBeanPostProcessor`、`AutowiredAnnotationBeanPostProcessor`）都是被 Spring **统一加载和管理**的，在 Spring 中扮演极重要角色；
> 2. 通过 Bean 后置处理器，Spring 能在不同场景调用不同后置处理器——例如后面修正方案中用到的 `@PostConstruct`，其处理逻辑就在 **`CommonAnnotationBeanPostProcessor`**（继承自 `InitDestroyAnnotationBeanPostProcessor`）中。

#### 4.1.2 问题修正

**修法一（推荐 / 最佳实践）：构造器参数隐式注入**

```java
@Service
public class LightMgrService {
    private LightService lightService;

    public LightMgrService(LightService lightService) {   // 构造器参数会被自动注入
        this.lightService = lightService;
        lightService.check();
    }
}
```

> [!note] 为什么这是最佳实践
> 构造器参数注入发生在 `createBeanInstance` 阶段（即构造器执行**之前**就已就绪），因此从根上规避了"构造器内字段为 null"的问题。

**修法二：`@PostConstruct`**

在 `populateBean` 之后，Spring 会调用 `initializeBean`，其中两个关键方法：

| 方法 | 处理的初始化方案 |
| --- | --- |
| `applyBeanPostProcessorsBeforeInitialization` | `@PostConstruct` 注解 |
| `invokeInitMethods` | `InitializingBean` 接口 |

```java
@PostConstruct
public void init() {
    lightService.check();
}
```

**修法三：实现 `InitializingBean`**

```java
@Override
public void afterPropertiesSet() {
    lightService.check();
}
```

| 初始化方案 | 触发点 | 是否推荐（本案例） |
| --- | --- | --- |
| 构造器参数注入 | `createBeanInstance` 之前已就绪 | **推荐（最佳实践）** |
| `@PostConstruct` | `applyBeanPostProcessorsBeforeInitialization` | 可用 |
| `InitializingBean#afterPropertiesSet` | `invokeInitMethods` | 可用，但与 Spring API 耦合 |

原文评价：后两种"针对本案例而言并不是最优的"，但在一些场景下各有所长。

### 4.2 案例 2：意外触发 shutdown 方法

**场景**：`LightService` 有一个 `shutdown()` 方法负责关灯。

- 原先：`LightService` 用 `@Service` 注入容器 → 宿舍管理系统重启时，**灯不会被关闭**；
- 改成：新建 `@Configuration` 类 `BeanConfiguration`，用 `@Bean` 方法创建 `LightService` → **一重启，所有灯被意外关闭**，控制台打印 `shutting down all lights`。

> [!warning] 原文编号问题
> 本小节开头直接以"2、"起编（缺失"1、"），且紧随其后的下一段又重复编号"2、"，属于原文编号笔误。

#### 4.2.1 案例解析

调试结论：

> **只有通过 `@Bean` 注解注册到容器的对象，才会在容器关闭时自动调用 `shutdown` 方法**；用 `@Component`（`@Service` 也是一种 `@Component`）注入的类，`shutdown` **不会**被自动执行。

`@Bean` 方法注册的 Bean，若用户**不设置 `destroyMethod` 属性**，其值为 **`AbstractBeanDefinition.INFER_METHOD`**。此时 Spring 会检查原始类中是否有名为 **`shutdown` 或 `close`** 的方法：有则记录下来，容器销毁时自动执行；没有则什么也不发生。

调用链（从上到下）：

```
DisposableBeanAdapter#inferDestroyMethodIfNecessary    // 推断 destroy 方法名
        ↑
registerDisposableBean(new DisposableBeanAdapter(...))
        ↑
registerDisposableBeanIfNecessary
        ↑
doCreateBean
```

`inferDestroyMethodIfNecessary` 的逻辑（与 `@Bean` 注解中 `destroyMethod` 的注释完全一致）：

> `destroyMethodName == INFER_METHOD` 且当前类**未实现 `DisposableBean` 接口**时：
> 1. 先查找类的 **`close`** 方法；
> 2. 找不到 →（在抛出异常后）继续查找 **`shutdown`** 方法；
> 3. 找到则返回其方法名（`close` 或 `shutdown`）。

销毁阶段：

```
registerDisposableBean(...)
  → DisposableBeanAdapter 实例（其 destroyMethodName 记录用哪种 destroy 方法）
      → 存入 DefaultSingletonBeanRegistry#disposableBeans
          → AnnotationConfigApplicationContext#close() 被调用（容器销毁）
              → DefaultSingletonBeanRegistry#destroySingleton
                  → 遍历 disposableBeans，逐一调用 close / shutdown
```

本案例最终调用到 `LightService#shutdown`，把所有的灯关闭了。

> [!note] `doCreateBean` 的四项职责（原文小结）
> 1. Bean 实例的创建；
> 2. Bean 对象依赖的注入；
> 3. 定制类初始化方法的回调；
> 4. **Disposable 方法的注册**。
>
> 正如原文所说：`doCreateBean` "管理了 Bean 的整个生命周期中几乎所有的关键节点，直接负责了 Bean 对象的生老病死"。

#### 4.2.2 问题修正

两种方式：

1. **避免在 Java 类中定义带有特殊意义动词的方法**（别叫 `close` / `shutdown`）；
2. 若一定要定义，则**把 `@Bean` 的 `destroyMethod` 属性设置为空**：

```java
@Bean(destroyMethod = "")
public LightService lightService() {
    return new LightService();
}
```

**为什么 `@Service` 方式的 `shutdown` 不执行？**

因为添加 `DisposableBeanAdapter` 是有条件的，关键判断在 `requiresDestruction`，最终落到 `DisposableBeanAdapter#hasDestroyMethod`：

| Bean 产生方式 | `destroyMethodName` 取值 | 是否注册 `DisposableBeanAdapter` |
| --- | --- | --- |
| `@Service` / `@Component` | **`null`** | 否（前提：也未实现 `AutoCloseable` / `DisposableBean`） |
| `@Bean`（不写 `destroyMethod`） | `AbstractBeanDefinition.INFER_METHOD` | 是（若推断出 `close`/`shutdown`） |
| `@Bean(destroyMethod = "")` | 空 | 否 |

#### 4.2.3 案例解析 2：实现 `Closeable` 接口时会被调用吗？

坚持用 `@Service` 注入，同时让 `LightService` 实现 `Closeable` 接口 → **接口方法 `close()` 会在 Spring 容器销毁时自动执行**（只要该 Bean 是**单例**）。

`DisposableBeanAdapter#inferDestroyMethodIfNecessary` 中，有两种情况会取到当前 Bean 类的 `close()`：

| 情况 | 条件 |
| --- | --- |
| ① | 使用 `@Bean` 且 `destroyMethod` 为默认 `INFER_METHOD` |
| ② | **当前类实现了 `AutoCloseable` 接口**（则一定会取此类的 `close()`） |

> [!warning] 原文笔误
> 原文把接口写作 **`Closable`**，Java 标准接口名为 **`Closeable`**（及其父接口 **`AutoCloseable`**）。后文源码解析处用的是 `AutoCloseable`，可据此确认。

### 4.3 重点回顾

1. **`DefaultListableBeanFactory` 类是 Spring Bean 的灵魂**，其核心 `doCreateBean` 掌控了：Bean 实例的创建、Bean 对象依赖的注入、定制类初始化方法的回调、Disposable 方法的注册等**全部关键节点**。
2. **后置处理器是 Spring 中最优雅的设计之一**：很多功能注解的处理都借助后置处理器完成。本组案例中，Bean 对象的"补充"初始化动作是在 **`CommonAnnotationBeanPostProcessor`**（继承自 `InitDestroyAnnotationBeanPostProcessor`）中完成的。

---

## 五、Spring AOP 常见错误（上）

> [!note] 本质
> 我们之所以能无感知地在容器对象方法前后任意添加代码片段，是因为 Spring 在**运行期**把切面代码逻辑动态"织入"到容器对象方法内 —— 所以 **AOP 本质上就是一个代理模式（动态代理）**。

### 5.1 案例 1：this 调用的当前类方法无法被拦截

**场景**：`ElectricService#charge()` 内部用 `this.pay()` 调用支付方法（`pay()` 休眠 1 秒模拟耗时）；用 `@Around` 增强 `pay()` 以统计耗时。

**现象**：访问接口后，**耗时统计的切面没有执行**。日志显示只有 `charge()` 本身的记录。

> [!warning] 语料缺失
> 原文此处给出了 `ElectricService`、`@Around` 切面类、Controller 的代码与输出日志，语料中均被剥离。

#### 5.1.1 案例解析

调试对比：

| 引用来源 | 对象形态 | 是否被增强 |
| --- | --- | --- |
| Controller 中 `@Autowired` 注入的 `ElectricService` | **被 Spring 增强过的 Bean**（代理对象） | 是 |
| `ElectricService` 内部 `this` | **普通的 `ElectricService` 对象** | **否** |

**基础铺垫：Spring AOP 的实现**

| 代理方式 | 能力 | 限制 |
| --- | --- | --- |
| **JDK 动态代理** | 只能对**实现了接口**的类生成代理 | 不能针对普通类 |
| **CGLIB** | 对**类**实现代理：生成指定类的**子类**，覆盖其中的方法 | 不能代理 `final` 类/方法 |

**如何使用 Spring AOP**

- Spring Boot：一般只要添加 **AOP 相关依赖**即可直接使用（语料未给出具体 GAV 坐标）；
- 非 Spring Boot：除添加依赖外，常配合 **`@EnableAspectJAutoProxy`** 开启。该注解通过 `@Import` 引入 **`AspectJAutoProxyRegistrar`**，它由实现 **`ImportBeanDefinitionRegistrar`** 接口方法来完成 AOP 相关 Bean 的准备工作。

**创建代理对象的过程**

- 时机：**创建 Bean 的时候**；
- 关键工作由 **`AnnotationAwareAspectJAutoProxyCreator`** 完成 —— 它本质上是一种 **`BeanPostProcessor`**；
- 执行位置：完成原始 Bean 构建后的**初始化 Bean（`initializeBean`）**过程中；
- 方法入口：`AnnotationAwareAspectJAutoProxyCreator#postProcessAfterInitialization`；
- 关键方法 **`wrapIfNecessary`**：需要 AOP 时把原始 Bean **wrap 成代理对象**返回；
- `wrapIfNecessary` 内第 6 行的 **`createProxy`** 是创建代理的关键：先创建**代理工厂**，把**通知器（advisors）**、被代理对象等信息加入工厂，最后通过工厂获取代理对象。

> [!note] 结论
> 从 Spring 容器中获取到的对象**都是代理对象**，所以具备 AOP 功能；而 `this` 引用到的只是**普通对象**，自然无法实现 AOP。

#### 5.1.2 问题修正

只有引用**被动态代理创建出来的对象**，才会被增强。两种获取方式：

**方式一：`@Autowired` 自己引用自己**

```java
@Service
public class ElectricService {
    @Autowired
    private ElectricService self;    // 注入的是代理对象

    public void charge() {
        self.pay();                  // 走代理 → 增强生效
    }
}
```

**方式二：从 `AopContext` 获取当前 Proxy**

`AopContext` 的核心是**用一个 `ThreadLocal` 把 Proxy 与线程绑定**，从而随时取出当前线程绑定的 Proxy。

```java
public void charge() {
    ((ElectricService) AopContext.currentProxy()).pay();
}
```

> [!warning] 使用 `AopContext` 的前提
> 必须在 `@EnableAspectJAutoProxy` 中加 **`exposeProxy = true`**（表示将代理对象放入 `ThreadLocal`），否则调用 `AopContext.currentProxy()` 会**直接报错**。

```java
@EnableAspectJAutoProxy(exposeProxy = true)
```

| 修法 | 优点 | 注意 |
| --- | --- | --- |
| `@Autowired` 自注入 | 无需额外配置 | 引入了自引用字段 |
| `AopContext.currentProxy()` | 不需要新增字段 | 必须开 `exposeProxy = true`，依赖 `ThreadLocal`，有轻微性能与可读性代价 |

### 5.2 案例 2：直接访问被拦截类的属性抛空指针异常

**场景**：`User`（含付款编号）、`AdminUserService`（含管理员 `User`，付款编号 `202101166` 与 `login()` 方法）；`ElectricService#charge()` 需要管理员登录并用其编号结算。

**变化**：为审计需要，新增 AOP 配置类给 `AdminUserService` 加切面 → 不但**没有日志**，而且访问 `adminUser` 属性时直接 **NPE**。

调试发现：加入 AOP 后拿到的是代理对象，而其属性 **`adminUser` 确实为 `null`**。

> [!warning] 语料缺失
> 原文此处 `User`、`AdminUserService`、`ElectricService`、AOP 配置类的代码与输出日志，语料中均被剥离。

#### 5.2.1 案例解析

1. 普通对象 vs 代理对象：

| 形态 | 类名表现 |
| --- | --- |
| 普通对象 | `AdminUserService` |
| 被 AOP 增强 | `AdminUserService$$EnhancerBySpringCGLIB$$xxxx` |

2. 这个类实际上是 **`AdminUserService` 的一个子类**，会 **overwrite 所有 public 和 protected 方法**，并在内部把调用**委托给原始的 `AdminUserService` 实例**。
3. CGLIB 中 AOP 的实现基于 **`org.springframework.cglib.proxy`** 包中的 **`Enhancer`** 与 **`MethodInterceptor`** 两个接口。
4. 三步概括：
   1. 定义自定义 `MethodInterceptor` 负责委托方法执行；
   2. 创建 `Enhancer` 并设置 `Callback` 为上述 `MethodInterceptor`；
   3. `enhancer.create()` 创建代理。
5. Spring 实现源码路径：
   - 得到 Advisors 后，通过 **`ProxyFactory.getProxy`** 获取代理对象；
   - 以 CGLIB 的实现类 **`CglibAopProxy`** 为例，最终执行到其子类 **`ObjenesisCglibAopProxy`** 的 **`createProxyClassAndInstance()`**；
   - Spring 会**默认尝试使用 objenesis 方式实例化对象**，失败才回退常规方式；
   - objenesis 方式最终使用 JDK 的 **`ReflectionFactory.newConstructorForSerialization()`** 完成代理对象实例化 —— **这种方式创建出来的对象不会初始化类成员变量**。

| 实例化方式 | 是否初始化类成员变量 |
| --- | --- |
| 常规构造器反射（`new` / `ctor.newInstance()`） | **会** |
| 常规方式（CGLIB 回退路径） | **会** |
| `ReflectionFactory.newConstructorForSerialization().newInstance()`（objenesis） | **不会** ← 本案例根因 |

#### 5.2.2 问题修正

**修法一（推荐）：通过方法间接取属性**

在 `AdminUserService` 中加 `getUser()` 方法，在 `ElectricService` 中改用 `getUser()` 获取：

```java
User user = adminUserService.getUser();   // 而不是 adminUserService.adminUser
```

**为什么方法能拿到属性？**

- 创建代理类后会调用 **`setCallbacks`** 设置拦截后需要注入的代码；
- callbacks 中存在服务于 AOP 的 **`DynamicAdvisedInterceptor`**（其接口是 `MethodInterceptor`，是 callback 的子接口），它实现了 `intercept()`；
- 代理类方法被调用时被 Spring 拦截进入 `intercept()`，在此方法中**获取被代理的原始对象**；
- **原始对象中类属性是被实例化过且存在的** → 因此可以通过方法拦截拿到被代理对象实例的属性。

**修法二：改启动参数**

```properties
spring.objenesis.ignore=true
```

设置后再调试，`adminUser` **已经不为 null**（即改用会初始化成员变量的实例化路径）。

#### 5.2.3 重点回顾

1. 使用 AOP 就是让 Spring 自动创建一个 Proxy，使调用者能无感知地调用指定方法；Spring 在运行期动态织入其它逻辑 —— **AOP 本质上就是一个动态代理**。
2. **只有访问代理对象的方法才能获得 AOP 功能**，通过 `this` 引用无法正确使用 AOP。在不改变代码结构的前提下，可用 **`@Autowired` 自注入**或 **`AopContext.currentProxy()`** 获取代理对象。
3. **一般不能直接从代理类中拿被代理类的属性** —— 除非显式设置 **`spring.objenesis.ignore` 为 true**，否则代理类的属性不会被初始化；应通过**在被代理类中增加方法**来间接获取其属性。

---

## 六、Spring AOP 常见错误（下）

### 6.1 案例 1：错乱混合不同类型的增强

**场景**：`ElectricService#charge()`，切面类 `AopConfig` 中已有 `@Before` 增强做权限校验（打印日志 + 模拟占用 1 秒）。后来为做性能统计，在同一 `AopConfig` 中又加了一个 `@Around` 增强。

**现象**：日志显示 `charge()` 执行时间**超过 1 秒**，而业务方法本身只打印一行日志不可能这么久 —— 原来**性能统计把权限校验的时间也算进去了**。

> [!warning] 语料缺失
> 原文"代码更改后如下"、"执行后得到日志如下"、"ElectricService 类代码更改如下"、"切面代码更改如下"等处的代码块与日志在语料中均被剥离。

#### 6.1.1 案例解析

- 单例类创建：`getBean() → doGetBean() → getSingleton()`，不存在则 `createBean() → doCreateBean()`；
- 使用 AOP 时 `doCreateBean()` 最终返回**代理对象**；
- 代理创建过程中，**`advisors`（增强方法对象）的顺序决定了多个增强谁先执行**；
- `advisors` 由 **`specificInterceptors`** 构建，而 `specificInterceptors` 由 **`AbstractAdvisorAutoProxyCreator#getAdvicesAndAdvisorsForBean`** 构建：根据 `beanClass`、`beanName` 等信息，结合所有候选 advisors，最终找出**匹配（Eligible）** 的 Advisor（因为拦截点可能配了多个，未必都被当前方法命中）；
- 匹配逻辑见 **`AbstractAdvisorAutoProxyCreator#findEligibleAdvisors`**。

**Advisors 顺序由两点决定：**

1. **`candidateAdvisors` 的顺序** —— 本案例的关键；
2. **`sortAdvisors` 进行的排序**。

`candidateAdvisors` 的顺序在 **`@Aspect` 标记的 `AopConfig` 这个 Bean 构建时**就决定了：初始化过程中会**排序自己配置的 Advisors 并把结果存入缓存**，后续 Bean 创建代理时直接取出这份排好序的候选。

排序最终执行的关键代码位于 **`ReflectiveAspectJAdvisorFactory#getAdvisorMethods`**，重点是第 9 行：

```java
methods.sort(METHOD_COMPARATOR);
```

`METHOD_COMPARATOR` 是 `ReflectiveAspectJAdvisorFactory` 类中的**静态代码块**定义的，本质上是一个**连续比较器**，由两个比较器通过 **`thenComparing()`** 连接而成：

| 顺序 | 比较器 | 作用 |
| --- | --- | --- |
| 1 | **`adviceKindComparator`** | 按**增强注解类型**排序 |
| 2 | **`methodNameComparator`** | 按**方法名**排序（见案例 2） |

**`adviceKindComparator` 详解**（`ConvertingComparator`：先转化再比较）：

- 构造函数第 1 参数：**基准比较器**，赋给 `this.comparator`；
- 构造函数第 2 参数：**lambda 回调**，用来把参数转化为基准比较器需要的类型，赋给 `this.converter`；
- `compare` 中先调用 `this.converter` 转化，再交给基准比较器比较。

转化逻辑很直接：**返回传入方法上标记的增强注解**（`Pointcut`、`Around`、`Before`、`After`、`AfterReturning`、`AfterThrowing`）。

基准比较器本质上是 **`InstanceComparator`** 类：

- 构造参数把 `instanceOrder` 赋给成员变量；
- `compare` 是典型 Comparator，按 `i1`、`i2` **升序**排列，即 `getOrder()` 返回值**越小越靠前**；
- `getOrder()` 返回"当前增强注解在 `this.instanceOrder` 中的序列值"。

结合构造参数传入的顺序，最终排序结果：

```
Around.class → Before.class → After.class → AfterReturning.class → AfterThrowing.class
```

> [!note] 答案
> 同一个切面中，**不同类型增强的调用顺序**依次为：
> **`Around` → `Before` → `After` → `AfterReturning` → `AfterThrowing`**
> 排序越靠前，优先级越高（越"外层"）。

这解释了本案例：`@Around` 的优先级**高于** `@Before`，所以性能统计（Around）把权限校验（Before）的时间**包在里面**了。

#### 6.1.2 问题修正

思路（不允许拆分类的前提下）：

1. 把 `ElectricService.charge()` 的业务逻辑**全部移动到 `doCharge()`**，在 `charge()` 中调用 `doCharge()`；
2. **性能统计只拦截 `doCharge()`**；
3. **权限校验增强保持不变**，依然拦截 `charge()`。

```java
// 语义示意（原文代码块缺失，按原文三步修正思路整理）
public void charge() {
    doCharge();          // Around 统计 doCharge
}
public void doCharge() { /* 原业务逻辑 */ }
```

> [!warning] 注意
> `charge()` 内部调用 `doCharge()` 时，若直接 `this.doCharge()` 又会触发**案例 1 的 `this` 失效问题**；正确做法是让性能统计拦截的是**外部可感知的调用路径**，或配合 `AopContext`/自注入使用（原文未就此展开，此处为提示）。

### 6.2 案例 2：错乱混合同类型增强

**场景**：`ElectricService` 只有 `charge()`；切面类 `AspectService` 中有**两个 `@Before` 增强**：

| 方法 | 目的 |
| --- | --- |
| `logBeforeMethod()` | 调用前打印日志，方便后期统计调用次数 |
| `validateAuthority()` | 调用前做权限验证，不符合则**直接抛出异常** |

**预期**：鉴权失败 → `charge()` 不被调用 → `logBeforeMethod()` 的日志**也不应输出**。

**实际**：鉴权失败、异常抛出、`charge()` 未执行，但 **`logBeforeMethod()` 的日志被输出了** → 后期调用数据统计严重失真。

> [!warning] 原文笔误
> 原文在描述这两个 Before 增强时，多处写作"在 **`run()`** 执行之前"、"**`run()`** 的调用日志"，但本案例的业务方法名是 **`charge()`**（`ElectricService` 仅包含 `charge()`）。应统一读作 `charge()`。

#### 6.2.1 案例解析

回到 `METHOD_COMPARATOR` 的**第二个比较器 `methodNameComparator`**（第一个比较器已在案例 1 看完）：

- 任意两个比较器都可以通过内置的 **`thenComparing()`** 连接形成**连续比较器**，按连接顺序依次比较；
- `methodNameComparator` **依然是 `ConvertingComparator`**，只不过**传递了方法名作为参数**；
- 其内部用 **`ComparableComparator`** 实例（实现极简单）；
- 最终调用的是 **`String` 类自身的 `compareTo()`**。

排序规则：

> 1. 两个方法名**长度相同** → 依次比较每一个字母的 **ASCII 码**，ASCII 码**越小越靠前**；
> 2. 长度不同、且**短的方法名字符串是长的子集** → **短的靠前**。

本案例：`logBeforeMethod` vs `validateAuthority`，首字母 `l` < `v` → `logBeforeMethod()` 先执行 → 即使鉴权失败也已经打了日志。

#### 6.2.2 问题修正

> [!note] 核心结论
> 在同一个切面配置类中，针对同一个方法存在多个**同类型**增强时，其执行顺序**仅和当前增强方法的名称有关**，**而不是由谁的代码在先、谁的代码在后来决定**。

调整方法名即可：

```java
// 把 validateAuthority() 改名为 checkAuthority()
// 排序比较的其实是字符 'l' 与字符 'c'，'c' < 'l'
// → checkAuthority() 排前，先鉴权；鉴权失败则不再打印日志
```

| 改名前后 | 参与比较的字符 | 结果 |
| --- | --- | --- |
| `logBeforeMethod` vs `validateAuthority` | `l` vs `v` | 日志方法**先**执行（错误顺序） |
| `logBeforeMethod` vs `checkAuthority` | `l` vs `c` | 鉴权方法**先**执行（正确顺序） |

### 6.3 案例解析 2：更优美的修法 —— 拆分切面 + `@Order`

原文评价前两个案例的修正方案"改动很小，但是都还不够优美"。更优雅的方式：

> 把"未达到执行顺序预期"的增强方法**移动到一个独立的切面类**，不同的切面类之间使用 **`@Order`** 修饰。
> **`@Order` 的 value 值越低，执行优先级越高。**

```java
@Order(1)   // 优先级高 → 先执行（如鉴权）
@Aspect
public class AuthorityAspect { ... }

@Order(2)   // 优先级低 → 后执行（如日志）
@Aspect
public class LogAspect { ... }
```

修改后，授权失败时就不会再打印 "step into ->" 相关日志。

| 控制执行顺序的手段 | 作用范围 |
| --- | --- |
| 增强类型固定序（`Around→Before→After→AfterReturning→AfterThrowing`） | **同一切面内**、不同类型增强 |
| 方法名 ASCII 排序 | **同一切面内**、同类型增强 |
| **`@Order`（不同切面类之间）** | **跨切面类** |

### 6.4 重点回顾

1. 同一个切面配置中，若存在**多个不同类型**的增强，执行优先级按增强类型的**特定顺序**排列：
   **`Around` → `Before` → `After` → `AfterReturning` → `AfterThrowing`**。
2. 同一个切面配置中，若存在**多个相同类型**的增强，执行优先级按**该增强的方法名排序**：依次比较方法名的每一个字母，直到发现第一个不相同且 **ASCII 码较小**的字母。

---

## 七、Spring 事件常见错误

> [!note] 三大组件
> Spring 事件包含以下三大组件（缺一不可，但**命名不见得完全贴合关键字**）：
>
> | 组件 | 作用 | 典型实现 |
> | --- | --- | --- |
> | **事件（Event）** | 区分和定义不同事件 | `ApplicationEvent`、`AutoConfigurationImportEvent`，均继承 `java.util.EventObject` |
> | **事件广播器（Multicaster）** | 负责**发布**事件 | 发布 `ApplicationEvent` 的 `ApplicationEventMulticaster` |
> | **事件监听器（Listener）** | 负责**监听和处理**广播器发出的事件 | `ApplicationListener`（继承 JDK 的 `EventListener`），处理 `ApplicationEventMulticaster` 发布的 `ApplicationEvent` |
>
> 反例提示：发布 `AutoConfigurationImportEvent` 的广播器**就不含 Multicaster 字样**，它的发布由 **`AutoConfigurationImportSelector`** 完成。

### 7.1 案例 1：试图处理并不会抛出的事件

**场景**：定义监听器 `MyContextStartedEventListener` 试图拦截 **`ContextStartedEvent`**，期待启动时打印拦截日志。

**现象**：启动 Spring Boot 后，**并不会拦截到这个事件**。

> [!warning] 语料缺失
> 原文给出的监听器代码与"期待的日志"文本在语料中被剥离。

#### 7.1.1 案例解析

错误根源：**"不假思索地认为一个框架只要定义了一个事件，那么一定会抛出来"**。

- `ContextStartedEvent` 确实是 Spring 内置定义的事件；
- 但在 Spring Boot 中，这个事件的抛出**只发生在一处**：**`AbstractApplicationContext#start`**；
- 只有该方法被调用才会抛出 `ContextStartedEvent`；
- 而 Spring Boot 启动围绕 Context 只做了两件关键工作：**创建 Context** 和 **Refresh Context**；
- 启动最终调用的是 **`AbstractApplicationContext#refresh`**，**不是 `start`** → 事件不抛出 → 自然监听不到。

#### 7.1.2 问题修正

**情形 A：误读了 `ContextStartedEvent`（只是想在启动时拦一个启动事件）**

把监听的事件类型改成**真正会发生的事件**即可：

```java
// 监听 ContextRefreshedEvent 而非 ContextStartedEvent
// ContextRefreshedEvent 的抛出在 AbstractApplicationContext#finishRefresh，
// 它本身正好是 Refresh 操作中的一步
```

**情形 B：就是想处理 `ContextStartedEvent`**

那就必须**真的去调用 `AbstractApplicationContext#start()`**：随便找一处 `@Autowired` 一个 `AbstractApplicationContext`，直接调用其 `start()`，事件就会抛出。

**`start()` 到底有什么用？**

- `start()` 是 **`org.springframework.context.Lifecycle`** 定义的方法；
- 在 Spring Boot 的默认实现中，它去**执行所有 `Lifecycle` Bean 的启动方法**（可对照 `DefaultLifecycleProcessor#startBeans` 验证）；
- 自定义一个 `Lifecycle` Bean 后，只要执行了 `AbstractApplicationContext#start()`，就会输出该 Bean 定义的行为（例如打印 `LifeCycle start` 日志）。

| 方法 | 作用 | 何时有价值 |
| --- | --- | --- |
| `refresh()` | **初始化和加载所有需要管理的 Bean** | 启动时必走 |
| `start()` | 执行所有 **`Lifecycle` Bean** 的启动方法 | **只有存在 `Lifecycle` Bean 时才被调用的价值** |

自定义 `Lifecycle` Bean 的典型用途：**实现运行中的启停**。

> [!note] 启示
> "当一个事件拦截不了时，我们第一个要查的是：**拦截的事件类型对不对，执行的代码能不能抛出它**。"

### 7.2 案例 2：监听事件的体系不对

**场景**：定义 `MyApplicationEnvironmentPreparedEventListener` 试图处理 **`ApplicationEnvironmentPreparedEvent`**。

排查第一步（吸取案例 1 经验）：这个事件会抛出吗？**会**。

- 该事件在 Spring 中由 **`EventPublishingRunListener#environmentPrepared`** 抛出；
- 该方法在 Spring 启动时**一定**经由 **`SpringApplication#prepareEnvironment`** 被调用。

**但真正运行程序，监听器依然不执行**。

> [!warning] 语料缺失
> 原文给出的监听器代码、期待日志、调试截图在语料中被剥离。

#### 7.2.1 案例解析

根因：**监听的体系不一致**。

**`ApplicationEnvironmentPreparedEvent` 的两大组件：**

| 组件 | 归属 |
| --- | --- |
| **广播器** | `EventPublishingRunListener` 的 **`initialMulticaster`** |
| **监听器** | 同样位于 `EventPublishingRunListener` 中获取；实际存储在 **`SpringApplication#listeners`** |

Spring Boot 构建时使用特定方法去寻找这些监听器，最终候选者由 **`SpringFactoriesLoader#loadSpringFactories`** 加载 —— 即读取 **`META-INF/spring.factories`** 中的定义。

调试 `SpringApplication#listeners` 可发现：**其中并没有我们自定义的 `MyApplicationEnvironmentPreparedEventListener`**。

**我们自定义的监听器走的是另外一套体系：**

| 组件 | 归属 |
| --- | --- |
| **广播器** | `AbstractApplicationContext#applicationEventMulticaster` |
| **监听器** | 由 `META-INF/spring.factories` 中加载的监听器 + **扫描到的 `ApplicationListener` 类型的 Bean** 共同组成 |

**结论**：我们定义的监听器**并不能**监听到 `initialMulticaster` 广播出的 `ApplicationEnvironmentPreparedEvent`。

#### 7.2.2 问题修正

把自定义监听器注册到 **`initialMulticaster` 广播体系**中，两种方式：

**方式一：构建 Spring Boot 时手工添加**

```java
new SpringApplicationBuilder(Application.class)
        .listeners(new MyApplicationEnvironmentPreparedEventListener())
        .run(args);
```

**方式二：使用 `META-INF/spring.factories`**（在 `/src/main/resources` 下新建 `META-INF` 目录与 `spring.factories` 文件）

```properties
org.springframework.context.ApplicationListener=\
com.example.MyApplicationEnvironmentPreparedEventListener
```

> [!note] 原文推荐
> "很明显**第二种方式要优于第一种**，至少完全用**原生的方式**去解决，而不是手工实例化一个 `MyApplicationEnvironmentPreparedEventListener`。"

| 事件体系 | 广播器 | 监听器来源 | 典型事件 |
| --- | --- | --- | --- |
| SpringApplication 启动期体系 | `EventPublishingRunListener#initialMulticaster` | `SpringApplication#listeners`（由 `spring.factories` 加载） | `ApplicationEnvironmentPreparedEvent` 等 |
| ApplicationContext 体系 | `AbstractApplicationContext#applicationEventMulticaster` | `spring.factories` + 扫描到的 `ApplicationListener` Bean | `ApplicationEvent` 体系（含 `ContextRefreshedEvent` 等） |

### 7.3 案例 3：部分事件监听器失效

**场景**：自定义一个事件 + 两个监听器。监听器 `MyFirstEventListener` **优先级稍高**，且执行过程中有 **50% 的概率抛出异常**；用一个 Controller 触发事件发送：

```
GET http://localhost:8080/publishEvent
```

**现象**：`MySecondEventListener` **有一半的概率接收不到任何事件**。

> [!warning] 语料缺失
> 原文给出的自定义事件、两个监听器、Controller 的代码均被剥离；且原文只说"优先级稍高"，**未说明优先级是如何设置的**（`@Order` 还是 `Ordered`），无法从语料确认。

#### 7.3.1 案例解析

处理器是**顺序执行**的：**一个监听器执行抛出异常，后续监听器就得不到执行机会**。

广播一个事件的执行方法：**`SimpleApplicationEventMulticaster#multicastEvent(ApplicationEvent)`**

```
multicastEvent(event)
  → getApplicationListeners(event)   // 按 Event 类型等获取有执行资格的所有监听器
  → 按顺序逐个 invokeListener(listener, event)
      → ApplicationListener#onApplicationEvent
```

本案例中没有设置任何 **`org.springframework.util.ErrorHandler`**，也没有绑定任何 **`Executor`** 执行任务，因此：

> **最终事件的执行由同一个线程按顺序完成，任何一个报错，都会导致后续监听器执行不了。**

#### 7.3.2 问题修正

**方案一：确保监听器的执行不会抛出异常**

在每个监听器内部自行 try-catch 兜住异常，保证不相互影响。

**方案二：使用 `org.springframework.util.ErrorHandler`**

设置一个 `ErrorHandler` 去处理异常，从而保证后续事件监听器不受影响：

```java
// 语义示意（原文代码块缺失）
SimpleApplicationEventMulticaster multicaster = ...;
multicaster.setErrorHandler(LOG_AND_SUPPRESS_ERROR_HANDLER);   // 记录日志并吞掉异常
```

| 方案 | 优点 | 缺点 |
| --- | --- | --- |
| 每个监听器自己 try-catch | 简单直接 | 需要在**每个**监听器里重复相似代码 |
| 设置 `ErrorHandler` | **集中处理**，无需在每个监听器里重复兜异常代码 | 需拿到 `SimpleApplicationEventMulticaster` 并设置 |

#### 7.3.3 案例解析 2：把事件处理异步化

默认情况下事件执行**在事件发布者使用的线程中** —— 日志佐证：发布与执行都是 **`nio-8080-exec-1`** 线程。

当事件较多、希望更快或希望**异步化不影响主线程**时，**引入线程池即可**。`SimpleApplicationEventMulticaster#multicastEvent` 中对事件处理**可以绑定一个 `Executor` 去执行**；绑定方式与绑定 `ErrorHandler` 类似：

```java
// 语义示意（原文代码块缺失）：取出 SimpleApplicationEventMulticaster 后直接 set
SimpleApplicationEventMulticaster multicaster = ...;
multicaster.setTaskExecutor(executor);   // 绑定线程池
```

修改后日志显示：发布线程为 **`nio-8080-exec-1`**，处理线程为 **`pool-1-thread-3`** —— 发布与处理分属不同线程。

| 维度 | 默认 | 绑定 `Executor` 后 |
| --- | --- | --- |
| 执行线程 | 事件发布者线程（如 `nio-8080-exec-1`） | 线程池线程（如 `pool-1-thread-3`） |
| 监听器之间影响 | 串行，一个异常后面全挂 | 仍需配合 `ErrorHandler` 兜底 |
| 主线程是否阻塞 | 阻塞 | 不阻塞 |

> [!warning] 异步化不等于免疫异常
> 异步化解决的是**线程模型/吞吐**问题；"一个监听器抛异常影响后续监听器"是**串行执行模型**的问题，要靠 `ErrorHandler` 或自行 try-catch 解决。两者需配合使用。

### 7.4 重点回顾

抛开 Spring 框架，设计一个通用的事件处理框架，常犯的三种错误，正好对应本节三个案例：

1. **误读事件本身含义**（案例 1：`ContextStartedEvent` 根本不会抛）；
2. **监听错了事件的传播系统**（案例 2：`initialMulticaster` vs `applicationEventMulticaster`）；
3. **事件处理之间互相影响**，导致部分事件处理无法完成（案例 3：串行 + 无 `ErrorHandler`）。

> [!note] 额外收获：SPI 思想
> Spring 事件监听器的加载使用了 **SPI** 方式，直接从配置文件 **`META-INF/spring.factories`** 中加载（`SpringFactoriesLoader#loadSpringFactories`）。这种思想在 Java 生态被广泛使用 —— 例如 **Dubbo** 就使用**增强版的 SPI** 来配置编解码器。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. `@SpringBootApplication` 为什么能开启组件扫描？`basePackages` 为空时扫描哪些包？显式指定后原来的默认包还在吗？如何同时保留？
> 2. 一个 Bean 显式定义了构造器（如 `ServiceImpl(String)`），Spring 怎样得到构造参数？找不到时一定报错吗？集合类型参数会怎样？
> 3. 类里同时存在两个"都可调用"的构造器时，Spring 会怎么做？结果是什么？
> 4. 单例 Bean 中 `@Autowired` 一个 prototype Bean，为什么 prototype 失效？用哪两种方式修正？`@Lookup` 的实现机制（哪个拦截器、为什么方法体不重要）？
> 5. `@Autowired` 多候选时报什么错？触发的两个必要条件是什么？`determineAutowireCandidate` 的三级优先级是什么？`indicatesMultipleBeans` 管什么？
> 6. 默认 Bean 名是怎么生成的？`AnnotationBeanNameGenerator#buildDefaultBeanName` 两步是什么？`Introspector#decapitalize` 对 `SQLiteDataService` 和 `CassandraDataService` 分别产生什么名字？
> 7. 内部类的默认 Bean 名有什么特点？为什么"属性名 = Bean 名"的方式对内部类行不通（涉及哪个方法、别名的有无、属性名能否含 `.`）？
> 8. `@Value` 的三步工作流是什么？占位符替换由谁完成、查哪些源、查找顺序如何？为什么 `${username}` 会取到机器用户名？如何规避？
> 9. 集合注入的"收集方式"与"直接装配方式"各自的实现是什么？共存时谁优先？转化器叫什么？
> 10. 集合注入的排序由谁完成？order 值的两个来源是什么？不能改继承关系时怎么调顺序？
> 11. `doCreateBean` 的三个关键步骤及顺序是什么？为什么构造器里用 `@Autowired` 字段必 NPE？
> 12. 构造器参数注入为什么是最佳实践？`@PostConstruct` 与 `InitializingBean` 分别由 `initializeBean` 中哪两个方法处理？处理 `@PostConstruct` 的后置处理器叫什么？
> 13. `@Bean` 不写 `destroyMethod` 时默认值是什么？会推断哪些方法名？推断顺序是什么？完整的注册/销毁调用链是什么？
> 14. 为什么 `@Service` 类的 `shutdown` 不会被执行？除了 `@Bean(destroyMethod="")`，还有什么情况 `close()` 会被调用？
> 15. JDK 动态代理与 CGLIB 的区别？创建代理的关键类、时机、入口方法分别是什么？`wrapIfNecessary` / `createProxy` 做了什么？
> 16. 为什么 `this.xxx()` 没有 AOP 增强？两种修正方式及 `AopContext` 的前提配置项是什么？
> 17. 为什么 CGLIB 代理对象的属性是 null？objenesis 用哪个 JDK API 实例化？三种实例化方式中哪种不初始化成员变量？`spring.objenesis.ignore` 的作用？
> 18. 为什么通过 `getUser()` 方法能拿到代理对象背后的属性？涉及哪个 callback / 拦截器？
> 19. 同一切面内不同类型增强的执行顺序是什么？（完整背出五个）它由哪个比较器、哪个类决定？`candidateAdvisors` 的顺序在什么时候确定？
> 20. 同一切面内同类型增强的顺序由什么决定？具体比较规则（长度相同 / 子集情况）？
> 21. 跨切面类如何控制顺序？注解是什么？value 大小与优先级的关系？
> 22. Spring 事件三大组件是什么？各举一个实现/继承关系。举出一个"命名不贴合关键字"的反例。
> 23. Spring Boot 启动时 `refresh()` 与 `start()` 的区别？`ContextStartedEvent` 在哪个方法里抛出？想监听启动完成应改听什么事件？`Lifecycle` Bean 有什么用？
> 24. `ApplicationEnvironmentPreparedEvent` 属于哪套体系？由谁抛出、谁广播、监听器存在哪里？如何让它被自定义监听器监听到（两种方式，哪种更好）？
> 25. 多个监听器串行执行时一个抛异常会怎样？广播方法叫什么？两种修正方案各是什么？如何把事件处理异步化（设置什么、效果是什么）？
> 26. `META-INF/spring.factories` 由哪个类加载？这种 SPI 思想还在哪些框架中被使用？

## 相关笔记

- **Spring**
- [[Spring Boot]]
- **ComponentScan**
- **@Autowired**
- **@Qualifier**
- **@Primary**
- **@Value**
- **@Order**
- **@Lookup**
- **@PostConstruct**
- **InitializingBean**
- **DisposableBean**
- **BeanPostProcessor**
- **DefaultListableBeanFactory**
- **ApplicationContext**
- **AOP**
- **动态代理**
- **JDK动态代理**
- **CGLIB**
- **ApplicationEvent**
- **监听器**
- **线程池**
- **ErrorHandler**
- **spring.factories**
- **SPI**
