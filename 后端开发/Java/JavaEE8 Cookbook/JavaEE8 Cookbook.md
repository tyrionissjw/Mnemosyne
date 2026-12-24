---
title: "JavaEE8 Cookbook"
source: "corpus/9186c804348cd11e.txt; corpus/beef2950c932f4a0.txt"
tags:
  - 后端开发/Java
  - JavaEE8
  - CDI
  - JAX-RS
  - JSON-B
  - BeanValidation
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 45597
---

# JavaEE8 Cookbook

> [!abstract] 本篇覆盖什么
> 这是一本「Java EE 8 Cookbook」的精读合集，源文件为第 1 章（新特性总览：**Bean Validation** 2.0 / **CDI** 2.0 / **JAX-RS** 2.1 / **SSE** / **JSON-P** 1.1 / **JSON-B** / FastJSON / **Jackson** / [[Servlet]] 4.0 / Security API）与第 2 章（服务端开发）两段语料。
> 全篇按「规范定位 → 依赖坐标 → 注解与 API → 运行机制 → 坑」三层展开，所有章节编号与原书一致，**不做任何小节折叠**。
> 复习重点排序：① **JAX-RS** 2.1 的 13 步请求流程与 4 过滤器 / 2 拦截器；② **CDI** 2.0 的可移植扩展（Portable Extension）启动事件链；③ **Jackson** [[序列化]]/反序列化注解矩阵；④ Java EE 8 Security API 的三种认证机制。

> [!info] 图表与章节索引（先看这张表再进正文）
> | 章节 | 主题 | 关键 API / 注解 | 易错点 |
> |---|---|---|---|
> | 1.1 | Bean Validation 2.0 | `@NotBlank` `@Email` `@PositiveOrZero` `ValueExtractor` `@ExtractedValue` `@UnwrapByDefault` | 容器元素校验作用于元素而非容器本身 |
> | 1.2 | CDI 2.0 | `@Inject` `@Default` `@Alternative` `@Named` `@Produces` `@Qualifier` `@Observes` `@ObservesAsync` `@Priority` | `beans.xml` 缺失会导致容器启动失败 |
> | 1.3 | JAX-RS 2.1 | `@Path` `@QueryParam` `@PathParam` `@BeanParam` `@Produces` `@Consumes` `@NameBinding` `DynamicFeature` | 415 / 406 / 204 的触发条件 |
> | 1.4 | SSE | `Sse` `SseBroadcaster` `SseEventSink` `SseEventSource` | 广播与 sink 注册顺序 |
> | 1.5 | JSON-P 1.1 | `Json.createReader` `JsonObjectBuilder` `JsonArrayBuilder` `JsonWriterFactory` JSON Pointer | `JsonStructure` 与流式 API 的选择 |
> | 1.6 | JSON-B | `Jsonb` `JsonbConfig` `JsonbAdapter` Yasson / Johnzon | 默认映射依赖 getter/setter |
> | 1.7 | FastJSON | `JSON.toJSONString` `JSON.parseObject` `@JSONField` `ContextValueFilter` | 无默认构造函数抛 `JSONException` |
> | 1.8 | Jackson | `ObjectMapper` `readTree` `SerializationFeature` 20+ 注解 | `FAIL_ON_UNKNOWN_PROPERTIES` |
> | 1.9 | Servlet 4.0 | `PushBuilder` HTTP/2 Server Push | 客户端不支持时 `PushBuilder` 为 null |
> | 1.10 | Security API | `HttpAuthenticationMechanism` `SecurityContext` `@RolesAllowed` `@RunAs` `@PermitAll` | 自定义机制须回调容器 |

> [!warning] 语料形态说明（重要）
> 本篇两段语料在抽取时**丢失了绝大多数代码块的正文**，仅保留了标题、编号与文字性描述（原书中 `①创建…②运行…` 这类步骤条目对应的代码片段基本为空）。
> 因此本笔记中所有**具体的类名、方法签名、注解属性、依赖坐标、HTTP 状态码、配置项**均严格取自语料原文；凡语料只给出描述而缺代码的环节，均以 `> [!warning] 语料缺失` 显式标注，**不做代码编造**。
> 另：原书目录编号存在跳号（如 1.1 的「5. Programmatic Validation」下无 5.3/5.4，方法约束小节从 2.5 直接跳到 2.7），已按原文保留并标注。
> 原文笔误亦原样标注：`ExcpetionMapper`（应为 `ExceptionMapper`）、`CientErrorException`（应为 `ClientErrorException`）、`ClientReuqestFilter`（应为 `ClientRequestFilter`）、`ContextResovler`（应为 `ContextResolver`）、`@RunsAs`（应为 `@RunAs`）、`@JsonPropery`（应为 `@JsonProperty`）、`JsonStrcucture`（应为 `JsonStructure`）、`@ConsistentDateParameter`（与 `@ConsistentDateParameters` 混用）、`AfterDeployementValidation`（应为 `AfterDeploymentValidation`）、`validattion`（应为 `validation`）、`@Defaultand`（`@Default and` 空格丢失）。

## 目录

- 第 1 章　Java EE 8 新功能
  - 1.1 Bean Validation 2.0
  - 1.2 CDI 2.0
  - 1.3 JAX-RS 2.1
  - 1.4 SSE（Server-Sent Events）
  - 1.5 JSON-P 1.1
  - 1.6 JSON-B
  - 1.7 FastJSON
  - 1.8 Jackson
  - 1.9 Servlet 4.0
  - 1.10 Security API
- 第 2 章　服务端开发
- 复习检查清单
- 相关笔记

## 第 1 章　Java EE 8 新功能

> [!note] 本章定位
> 第 1 章是「新功能清单」性质：每一节都是「**规范 → 依赖 → 注解/API → 运行机制**」的短平快配方（Cookbook 的 How to do it / How it works 结构）。
> 复习时不要逐字背，而是抓三件事：**它解决什么问题**、**必要的配置文件/目录位置**、**最容易踩的坑**。

### 1.1 Bean Validation 2.0

> 可用于 **Java SE 和 Java EE**（不是 Java EE 专有，这点常被误记）。

#### 1.1.1 Java Bean Validation Basics

##### 1.1.1.1 概述

- **JSR 380 = Bean Validation 2.0**
- Java Bean Validation 是「处理用户输入验证」的**标准**（JSR 规范，不是某个框架的私货）。

##### 1.1.1.2 JSR 380

- JSR 380 是一个用于 bean 验证的 **Java API 规范**，它是 Java SE 和 Java EE 的一部分。
- **必须在 Java 8 以上使用**（Bean Validation 2.0 大量依赖 Java 8 的 `Optional`、`LocalDate`、类型注解等新特性）。

##### 1.1.1.3 Dependencies

> [!warning] 三个依赖缺一不可，少第三个会在**运行时**才报错
> 1. **Validation API**：`validation-api`，包含标准校验 API（`javax.validation.*`）。
> 2. **Validation API 参考实现（RI）**：`Hibernate Validator`，是 `validation-api` 的实现。
> 3. **Expression Language 依赖**：JSR 380 支持**变量插值（variable interpolation）**，允许在 `message` 中存在表达式（如 `${validatedValue}`）。这种方式需要额外的 EL jar 包支持，**否则运行时会报错**。
>
> 原文未给出具体 groupId/artifactId 版本号，此处不做版本号编造；`javax.validation` 与 `hibernate-validator`、EL 实现三者必须同时到位。

##### 1.1.1.4 Using Validation Annotations

- 下面所有的校验都是 **JSR 标准校验**（即 `javax.validation.constraints` 包下的注解）。
- 一些注解有**额外的属性**，但是 **`message` 属性是一个通用属性**，它用于当校验失败时的消息。
- 校验注解也可以用于**集合的元素**中：此时，任何加入到该 list 中的元素都会被校验。
- 也支持 **Java 8 的 `Optional`**。

##### 1.1.1.5 Programmatic Validation

手动（编程式）校验 Bean 的步骤：

1. 为了校验 Bean，首先必须有一个 `Validator` 实例，它从 `ValidatorFactory` 构建。
2. 使用 `Validator` 的 `validate(XXX)` 方法校验，其参数是 Bean，**返回值是一组（Set）校验结果**（`ConstraintViolation`）。
3. 通过 `ConstraintViolation` 上的方法（`getMessage()`）得到校验消息。

```java
ValidatorFactory factory = Validation.buildDefaultValidatorFactory();
Validator validator = factory.getValidator();
Set<ConstraintViolation<Customer>> violations = validator.validate(customer);
for (ConstraintViolation<Customer> v : violations) {
    System.out.println(v.getPropertyPath() + " " + v.getMessage());
}
```

> [!note] 骨架说明：语料只描述了「从 `ValidatorFactory` 构建 `Validator`、`validate()` 返回一组结果、从结果取消息」，上面代码是按该描述还原的最小骨架，非原文逐字代码。

#### 1.1.2 Validating Container Elements with Bean Validation 2.0

##### 1.1.2.1 Collection Elements

- 可以把 validation 注解加入到 `java.util.Iterable`、`java.util.List` 和 `java.util.Map` 的**元素**上。
- Eg：`List<@NotBlank String>` 表示 **List 元素不能为空**。
  - 该注解作用于**元素**，而**不是整个 List**；
  - **如果 List 为空，则不会进行校验**（没有元素可校验）。
- 可以为 `Map` 的 **key 和 value 都**加上注解：`Map<@NotBlank String, @Valid Profile>`。

##### 1.1.2.2 Optional Values

- 将 Validation 约束注解用于 `Optional`：`Optional<@Min(18) Integer> age`。
- 假设 `age < 18`，会产生错误。
- **假设 age 为空（`Optional.empty()`），`Optional` 值不会被校验**（容器为空 → 无值可取 → 跳过）。

##### 1.1.2.3 Custom Container Elements

> [!abstract] 场景
> 假设有一个 `Profile` 类，我们想将其加入到 `Customer` 类中，并注解上 `@NotBlank` 表示其变量 `companyName` 不能为空。
> 此时需要使用一个 **value extractor** 去决定：校验逻辑作用在 `Profile` 的 `companyName` 上，而**不是 `Profile` 本身**。

实现三要素：

1. `ProfileValueExtractor` **实现 `ValueExtractor`** 并且覆盖 `extractValue()` 方法（原文写作 `extractValue()`，实际 SPI 方法签名为 `extractValues(Target target, ValueReceiver receiver)`）。
2. 通过 **`@ExtractedValue`** 注解声明需要 extract 的值的类型。
3. 通过 **`@UnwrapByDefault`** 注解表明：校验应该应用于**被 unwrapped 的值**，而不是 container 本身。

```java
public class ProfileValueExtractor
        implements ValueExtractor<Profile> {          // 容器类型
    @Override
    public void extractValues(Profile originalValue, ValueReceiver receiver) {
        receiver.value(null, originalValue.getCompanyName());
    }
}
```

**SPI 注入（最后一步，也最容易漏）**：在 `META-INF/services` 下加入一个文件，文件**名称**为：

```
javax.validation.valueextraction.ValueExtractor
```

文件**内容**为 `ProfileValueExtractor` 的全限定类名。之后即可测试。

> [!warning] 坑
> ① `@UnwrapByDefault` 一旦加上，是**全局**语义：这个容器类型在所有位置都默认被拆包校验，想保留容器本身校验要配合显式写法。
> ② `META-INF/services` 的文件名必须与 SPI 接口全限定名**逐字一致**，写错不会报错，只会「校验静默不生效」。

#### 1.1.3 Method Constraints with Bean Validation 2.0

##### 1.1.3.1 概述

定义**方法级别**的校验（参数约束、跨参数约束、返回值约束）。

##### 1.1.3.2 Declaration of Method Constraints

###### 1.1.3.2.1 Single Parameter Constraints

可以直接在**方法参数前**加入校验注解：

```java
public Reservation createReservation(@NotNull @Future LocalDate begin) { ... }
```

###### 1.1.3.2.2 Using Cross-Parameter Constraints

- 有些情况下，可能需要**一次校验多个参数**。比如两个参数值，其中一个不能大于另一个。
- 此时可使用自定义的 **cross-parameter 校验**，它定义在**方法或者类**上。
- Eg：假设有一个方法 `createReservation()`，其参数是两个日期类型，需要保证 **begin 是在未来**，并且 **end 是在 begin 之后**。

###### 1.1.3.2.3 Creating Cross-Parameter Constraints

为了实现 `@ConsistentDateParameters` 校验，需要定义一个 `@ConsistentDateParameters` 注解：

- 该注解有**三个必输属性**（原文未展开属性名，通常即 message / groups / payload，此处不做编造）。

定义 validator：

- `isValid()` 做实际的校验逻辑。
- 在类上的注解 **`@SupportedValidationTarget(ValidationTarget.PARAMETERS)` 是必须的**。
  - 原因：虽然 `@ConsistentDateParameters` 注解是用于**方法上**，但实际上它是用于对**方法参数**进行校验，因此需要使用以上注解说明「校验目标是 PARAMETERS」。

> [!warning] 原文笔误
> 语料中该注解名交替出现 `@ConsistentDateParameters` 与 `@ConsistentDateParameter`（少一个 s），本笔记统一按 `@ConsistentDateParameters` 记录。

###### 1.1.3.2.4 Return Value Constraints

有些时候需要校验一个**方法返回值**。Eg：使用**内置 constraint** 直接标注在方法上。

###### 1.1.3.2.5 Return Value Custom Constraints

使用自定义校验定义复杂校验逻辑。为了实现 `@ValidReservation`：
1. 首先定义它的**注解定义**；
2. 定义 **Validator 类**。

##### 1.1.3.3 Cascaded Validation

- 可以使用 **`@Valid`** 注解校验两个相关联的对象。
- Eg：某个类有一个 `Customer` 类型属性，用 `@Valid` 注解表示**校验 `Customer` 中所有属性**（级联下去）。
- 也可使用到**参数**和**返回值**上。

##### 1.1.3.4 Validating Method Constraints

###### 1.1.3.4.1 Automatic Validation With Spring

Spring 提供了和 Hibernate Validator 的集成：

1. **由于 Spring 的校验基于 AOP**，因此校验**只能用于方法而不是构造函数**。
2. 首先，使用 **`@Validated`** 注解 Bean，表示该 Bean 需要被校验。
3. 其次，提供一个 **`MethodValidationPostProcessor`** Bean。
4. 如果校验不通过，容器会抛出 **`javax.validation.ConstraintViolationException`**。

> [!warning] 坑：AOP 代理的两条硬限制
> - **不能校验构造函数**——Spring 的方法校验是通过代理实现的，构造器不经过代理。
> - **同类内部方法自调用不会触发校验**（代理失效），这与 `@Transactional`、`@Cacheable` 是同一个坑，参见 [[Spring Web]]。

#### 1.1.4 How to do it / How it works（配方收尾）

**How to do it**
1. 创建一个 Bean，带有依赖（校验）注解。
2. 创建 Test 类去验证。

**How it works**
| 注解 | 语义 |
|---|---|
| `@NotBlank` | 保证值不是 `null` 或者空字符串（**它会在做校验前 trim 字符串**，所以 `"   "` 也失败） |
| `@Email` | 保证是一个有效的 Email 格式 |
| `@NotEmpty` | 保证 list **至少有一个元素** |
| `@PositiveOrZero` | 保证数字 **大于等于 0** |

1. 初始化 validator（从 `ValidatorFactory`）。
2. 使用 `validator.validate(bean)` 认证，遍历返回的 `Set<ConstraintViolation>`。

规范地址：<http://beanvalidation.org/2.0/spec/>

> [!question] 自测
> `@NotBlank`、`@NotEmpty`、`@NotNull` 三者作用域分别是什么？为什么 `@NotBlank` 只能用于 `CharSequence`，而 `@NotEmpty` 还能用于 `Collection`/`Map`/数组？
> 提示：看上面的 trim 语义与「至少有一个元素」语义。

### 1.2 CDI 2.0

> 也可以用于 **Java SE**（不依赖 Java EE 容器，用 Weld 即可）。

#### 1.2.1 An Introduction to CDI (Contexts and Dependency Injection) in Java

##### 1.2.1.1 概述

CDI（Contexts and Dependency Injection）是一个 **dependency injection 框架**，它允许我们：
- 通过**特定领域的生命周期上下文**来管理**有状态组件**的生命周期；
- 并以**类型安全**的方式将组件（服务）**注入到客户机对象**中。

##### 1.2.1.2 DYDI（Do-it-Yourself Dependency Injection）

- 可以**不用任何框架**去实现 DI，通过**工厂 / 创建者**将依赖关系传入类。
- 以上方式有很多**模板代码**，可通过 CDI 消除。

##### 1.2.1.3 A Simple Example

通过 CDI 只需要：通过一些简单的**注解装饰服务类**，并且在客户端类中定义相关的**注入点**。

###### 1.2.1.3.1 The `beans.xml` File

> [!warning] 头号坑
> 需要将 **`beans.xml` 放入 `src/main/resources/META-INF/`**。
> **即使该文件没有定义任何 DI，也必须放在该目录，否则 CDI 无法运行**（会直接报错/不扫描）。

###### 1.2.1.3.2 The Service Classes

服务接口实现类（定义服务接口 + 实现类）。

###### 1.2.1.3.3 The Client Class

通过 **`@Inject`** 在**构造函数**中注入，也可对**某个变量**注入（field injection）或者 **setter 方法**注入（setter injection）。

###### 1.2.1.3.4 Building the `ImageFileProcessor` Object Graph with Weld

- 我们**不使用任何 Java EE server** 去使用 CDI，而是使用 **Weld** 作为 DI 容器，它基于 **Java SE**。
- **但是上述代码会报错**，因为**不知道哪个 `ImageFileEditor` 的子类型需要被注入**（多个实现 → 歧义）。

###### 1.2.1.3.5 The `@Default` and `@Alternative` Annotations

为了解决该（歧义）问题：
- 使用 **`@Default`** 注解注释一个接口的实现类。
- **`@Alternative`** 表示被注释的类**不会被 CDI 当做接口实现类**；CDI 会寻找 `@Default`（**默认会注解在每个类上**）注解的类，即 `PngFileEditor` 作为实现类。

> [!note] 关键记忆点
> `@Default` **默认隐式存在于每个 bean 上**，所以「什么都不加」等价于「`@Default`」。
> 一旦某个实现类加了 `@Alternative`，它就退出候选，除非在 `beans.xml` 中显式启用。

##### 1.2.1.4 Field Injection

对于 `@Default` 和 `@Alternative` 之间的关系**仍然适用于 field injection**。

##### 1.2.1.5 Setter Injection

同上，注入点改到 setter 方法上。

##### 1.2.1.6 The `@Named` Annotation

通过**绑定一个有意义的名称**去实现（供 EL 表达式如 JSF 页面按名字引用）。

##### 1.2.1.7 The `@Produces` Annotation

- `@Produces` 允许我们实现**工厂类**，用于创建**完全初始化的服务类**。
- Eg：假设有如下 `ImageFileProcessor` 类，它依赖于 `TimeLogger` 类，有一个 `TimeLoggerFactory` 类。
- 当我们需要 `ImageFileProcessor` 实例时，CDI **自动寻找 xxxFactory 类**，并且找到其中注解 **`@Produces`** 的方法去生成 xxx 类。

##### 1.2.1.8 `@Qualifier` 注解

它用于**指定注入哪个 bean**（解决同接口多实现的歧义）。

标准配方（原文 ①~⑦）：
1. 用 `@Qualifier` 注解**自定义一个 annotation**。
2. 创建一个**接口**代表 user profile。
3. admin user profile 的实现。
4. operator user profile 的实现。
5. 创建一个 **REST endpoint** 注入上述对象。
   - 下面的代码告诉 CDI 怎么注入一个 `UserProfile` 对象：**`@Inject` + `@Profile(ProfileType.ADMIN)`** 会告诉 CDI 注入 Admin profile。
6. 上述 REST endpoint 的方法。
7. **异步事件**：`@Observes` 和 `@ObservesAsync` 表示如果发送事件到 `User` 对象，那么下面两个 `sendxxx` 方法会被调用。
8. 创建页面。

> [!note] 自定义 qualifier 的最小形态
> ```java
> @Qualifier
> @Retention(RUNTIME)
> @Target({METHOD, FIELD, PARAMETER, TYPE})
> public @interface Profile {
>     ProfileType value();
> }
> ```
> 注入点写作 `@Inject @Profile(ProfileType.ADMIN) UserProfile profile;`——**自定义 qualifier 必须有成员（非 `@Qualifier` 本身）才能区分**，只有 `@Qualifier` 而无成员时无法做区分。

#### 1.2.2 CDI Portable Extension and Flyway

##### 1.2.2.1 What is a CDI Portable Extension?

CDI portable extension 是一种机制，通过它我们可以在 **CDI 容器上实现其他功能**：
- 在 CDI 容器启动时，CDI 容器**扫描类路径**，并创建关于**发现的类的元数据**。
- 在扫描阶段，CDI 容器会**发射一些初始化事件**，可以被 Extension 监听。
- A CDI Portable extension 会**监听这些事件**，并且**更改和加入一些信息到元数据**。

##### 1.2.2.2 Maven Dependencies

- CDI API
- CDI Container 实现（如 Weld SE）

> [!note] 另见下节 Pom：如下依赖是 **CDI SE**，它**无需一个 Java EE Server**。

##### 1.2.2.3 Running Flyway In a Non-CDI Environment

创建一个 **Flyway 实例需要数据源实例**（`DataSource`）——这就是后面要把 DataSource 注入容器的动机。

##### 1.2.2.4 CDI Container Initialization Events

当应用启动，CDI 容器：
1. 首先**加载并实例化所有 CDI portable extensions**；
2. 然后，在每个扩展中，**搜索并注册初始化事件的观察者方法**（如果有的话）；
3. 然后，执行后续引导步骤。

> CDI portable extension 的意义就是：**监听这些事件，并检查 discovered bean 的元数据，更改这些元数据**。

##### 1.2.2.5 Writing the CDI Portable Extension

###### 1.2.2.5.1 Implementing the SPI Provider

一个 CDI portable extension 是一个 **`javax.enterprise.inject.spi.Extension`** 的 **SPI 提供者**。

1. 首先，提供一个 `Extension` 的实现。
2. 之后，在文件名 **`META-INF/services/javax.enterprise.inject.spi.Extension`** 中加入该实现类的全限定名。
3. 作为一个 SPI，这个 `Extension` **在 container bootstrap 之前加载**，因此，可以注册 CDI bootstrap 事件上的观察者方法。

###### 1.2.2.5.2 Defining Observer Methods of Initialization Events

下面方法都定义在 `FlywayExtension` 中，我们让 **`Flyway` 类对 CDI container 已知**——在扫描进程开启之前，在 `registerFlywayType()` 中实现它。在这里我们增加了一些关于 Flyway 的元数据，这样做就导致**好像 Flyway 对象已经被 Container 扫描过一样**。

- 监听 **`ProcessAnnotatedType`** 事件去让 `Flyway` 作为一个 CDI 管理的 Bean。
- 接下来，需要让 **`DataSource` 对于 Injection 可用**，将 DataSource 注入 Container。使用 **`AfterBeanDiscovery`** 事件。需要 **`javax.annotation.sql.DataSourceDefinition`** 提供 DataSource 的属性。
  - 可以通过如下方式注解**任意一个被管理的 bean**，该注解有上面需要的 `DataSourceDefinition`。
- 为了获取 `DataSourceDefinition` 中的属性，通过 **`@WithAnnotation`** 监听 `ProcessAnnotatedType` 事件。
- 最后监听 **`AfterDeploymentValidation`** 事件，从 CDI container 中得到 Flyway bean 并调用其 **`migrate()`** 方法。
- Main 方法（Java SE 下用 Weld 启动容器）。

> [!info] 事件顺序记忆链
> `ProcessAnnotatedType`（改类型元数据 / 让第三方类变成 bean）
> → `AfterBeanDiscovery`（向容器**追加** bean，如 DataSource）
> → `AfterDeploymentValidation`（容器就绪，**真正执行业务动作**，如 `flyway.migrate()`）
>
> 这条链是 CDI 扩展的骨架，面试与实现自定义 starter 都绕不开。

> [!warning] 原文笔误
> 语料写作 `AfterDeployementValidation`（多了个 e），正确名为 `AfterDeploymentValidation`。

#### 1.2.3 有序观察者（CDI 2.0 新特性）

> [!info] CDI 2.0 新特性：**有序观察者（ordered observers）**

**How to do it**
1. 创建一个**事件**用于被监听。
2. 创建**观察者**以及一个**服务器**用于触发事件，这个服务器**管理事件和观察者**。
   - `thisEventBefore()` 方法创建了一个观察者。
3. 在 **`META-INF` 下加入 `beans.xml`**，否则会报错。
4. 一旦运行代码，可以看到事件被触发。

**How it works**
| 注解 | 作用 |
|---|---|
| `@Observes` | 该注解告诉服务器它需要**监视 `MyEvent` 事件** |
| `@Priority` | 该注解提示服务器**按照顺序**触发 observer 去运行，其参数是**整数，数值越小优先级越高** |

> [!note] 与 `@ObservesAsync` 的关系
> `@Observes` 是同步观察者，`@ObservesAsync` 是异步观察者（CDI 2.0 引入，配合 `Event.fireAsync()`）。
> 异步观察者**不保证顺序**——`@Priority` 的「有序」语义只对同步观察者链有意义，这是使用异步事件时最容易踩的坑。

### 1.3 JAX-RS 2.1

#### 1.3.1 快速实现

##### 1.3.1.1 资源

使用了 JAX-RS 标准中定义的 **`@Path`** 注解来声明名为 `myresource` 的**资源路径**。该类只有一个处理 HTTP 协议的 **GET** 方法的 `getIt()` 方法：
- 没有输入参数；
- 输出是一个 `String` 类型；
- 传输格式是字符串类型（`MediaType.TEXT_PLAIN`）。

##### 1.3.1.2 入口类

`Main` 类定义了 HTTP 服务器的路径 `BASE_URI`，即 `http://localhost:8080/myapp/`。在其构造中**映射了源代码中资源所在的包名**：

```java
new ResourceConfig().packages("com.example")
```

这意味着：
- 服务器启动时会**自动扫描该包下的所有类**；
- 根据该包中所含类的 REST 资源路径的注解，**在内存中做好映射**。

> [!note] Grizzly
> 该服务**自带了 HTTP 服务器的实现**，本例使用的服务器是 **Grizzly**。Grizzly 是 **Jersey 提供的集成测试中默认的内嵌测试服务器**。有了 Grizzly，我们就可以在**不启动额外 Servlet 容器服务器**的情况下测试 REST 服务。

##### 1.3.1.3 测试

- **`WebTarget`** 是 JAX-RS 2.0 的**客户端资源定位类**。
- 在 `@Before` 中，实例化一个 `Client`，最后将服务器的资源地址作为参数传给客户端实例，获取到客户端资源定位类实例 `target`。
- `testGetIt()` 方法用于测试 GET 方法：使用资源定位类 `WebTarget` 实例 `target` 向 `myresource` 资源发出 get 请求。

#### 1.3.2 REST 服务类型

##### 1.3.2.0 基本概念

1. 在 REST 服务中，**资源类是接收 REST 请求并完成响应的核心类**，而资源类是由 REST 服务的「**提供者（Provider）**」来调度的。这一概念类似其他框架中自定义的 Servlet 类，该类会将请求分派给指定的 Controller/Action 类来处理。在 JAX-RS 2.0 中定义了 **`Application`** 以及 **`Servlet`**。
2. `Application` 类在 JAX-RS 2.0 标准中定义为 **`javax.ws.rs.core.Application`**，相当于 JAX-RS 2.0 服务的**入口**。作为应用的入口，`Application` 需要知道具体的资源文件，这里可以通过**包扫描**或**直接指定类文件**的方式获得。**如果 REST 服务没有自定义 Application 的子类，容器将默认生成一个 `javax.ws.rs.core.Application` 类**。
3. 根据 JAX-RS 2.0 规范上文中对 REST 服务场景的定义，将 REST 服务分为 **4 种类型**。

##### 1.3.2.1 REST 服务类型一

> **无 Application 子类 + 无 Servlet 子类**

1. 容器会查找 Servlet 的子类来做入口，**如果 Servlet 的子类也不存在，则 REST 服务类型为类型一**。
2. 为 REST 服务**动态生成一个名为 `javax.ws.rs.core.Application` 的 Servlet 实例**，并**自动探测匹配资源**。与此同时，需要根据 Servlet 的不同版本，在 `web.xml` 定义 REST 请求处理的 Servlet 为这个动态生成的 Servlet，并定义该 Servlet 对资源路径的匹配。
3. **Servlet 2 的 `web.xml` 配置**：Servlet 的定义包含 `servlet-name` 和 `servlet-class`，其**初始化参数需要显示给出要加载的资源类所在的包名**。
   - 可以看出 Servlet 2 的支持包 **`jersey-container-servlet-core` 不具备自动扫描资源类的功能**。
4. **Servlet 3 的 `web.xml` 配置**：相对于 Servlet 2 而言，在 Servlet 3 中，**Servlet 的定义可以只包含 `servlet-name`**。
   - Jersey 的 Servlet 3 的容器支持包是 **`jersey-container-servlet`**。

> [!warning] 类型一的最大坑
> 类型一是「全靠容器猜」的类型，Servlet 2 下必须**手工列出资源类包名**，漏一个就 404，而且没有任何告警。

##### 1.3.2.2 REST 服务类型二

> **无 Application 子类 + 有 Servlet 子类**

1. 基于 Servlet 3 容器，定义了 Servlet 子类 `AirServlet`，该类继承自 **`org.glassfish.jersey.servlet.ServletContainer`** 类，这是 **Jersey 2 中 Servlet 的基类**，继承自 `HttpServlet`。
2. **在自定义 Servlet 3.x 子类的场景下，`web.xml` 可以省略**。

##### 1.3.2.3 REST 服务类型三

> **有 Application 子类 + 使用了 `@ApplicationPath` 注解**

1. `AirApplication` 类**覆盖了 `getClasses()` 方法**，注册了资源类 `MyResource`，这样在服务启动后，`MyResource` 类提供的资源路径将被映射到内存，以便请求处理时匹配相关的资源类和方法。
2. 基于 **Servlet 2** 的 REST 服务**需要定义 `web.xml`（但内容可以是「空的」，即只有 `web-app` 的基本定义）**。
3. `AirResourceConfig` 类继承自 `Application` 的子类 **`ResourceConfig`** 类；`AirResourceConfig` 类**在构造子中提供了扫描包的全名**，这样在服务启动后，`"com.example"` 包内资源类所提供的资源路径将被映射到内存。

##### 1.3.2.4 REST 服务类型四

> **有 Application 子类 + 没有 `@ApplicationPath` 注解**

1. 基于 Servlet 2 和 Servlet 3 的例子中**代码与上述一致**，唯一的不同是类没有 `@ApplicationPath("/webapi/*")` 注解。
2. 因此，**需要在 `web.xml` 中配置 Servlet 和映射资源路径**。

> [!info] 四类型速查表
> | 类型 | Application 子类 | Servlet 子类 | `@ApplicationPath` | 是否需要 `web.xml` |
> |---|---|---|---|---|
> | 一 | 无 | 无 | — | 需要（Servlet2 要列包名，Servlet3 只写 name） |
> | 二 | 无 | 有 | — | **可省略**（Servlet 3） |
> | 三 | 有 | — | **有** | Servlet2 需要（可空壳） |
> | 四 | 有 | — | **无** | 需要（配置 Servlet + 映射路径） |

#### 1.3.3 GET 方法

1. GET 方法是**幂等性**的，因为读取同一资源，总是得到相同数据。同时也是**安全**的，因为读取不会改变资源。
2. 虽然 GET 方法是安全和幂等的，但**不意味着任何一个定义为处理 GET 请求的方法都是幂等和安全的**，设计不良的 API 可能破坏这一点。
3. **命名反例**：假设有一个同步信息的 API，**不要命名为以 `sync` 作为前缀**。
   - 因为 `sync` 是**非名称（动词性）的含义**，它属于 **RPC 风格的命名**：动词、自定义方法名称。
   - 这样命名后，资源名称**从一个主语变成宾语**，从 **ROA（面向资源的架构）** 角度上看，面向的不再是资源，而是要执行的动作。
   - 因此，对于 GET，**标准的命名方式**应该是：
     - **单数的同步操作以资源名称命名**；
     - **批量的同步操作以资源名称的复数命名**。
   - 如同步设备信息的 API 应该命名为 **`device`**。

> [!question] 自测
> 「幂等但不安全」「安全且幂等」「既不幂等也不安全」分别对应 GET / PUT / DELETE / POST 中的哪些？为什么「创建操作通常应设计为 POST 而不是 PUT」？（见下节）

#### 1.3.4 PUT 方法

1. REST 使用 **PUT 更新或添加资源**。
2. PUT 方法是**幂等性**的：即多次插入或者更新同一份数据，在服务器端对资源所产生的改变是相同的。
   **PUT 方法是不安全的**——**有写动作的 HTTP 方法都不安全**。
3. **创建操作通常每次得到的结果不同**，因为服务器端的业务层逻辑通常要求数据的主键字段：
   - 要么来自于业务平台**自增一个逻辑值**；
   - 要么来自**数据库的自增主键**。
   因此相同的数据每次提交到服务器，都会为数据添加一个新的主键值，即**创建一个主键值不同的新资源**。所以**创建操作通常应该设计为 POST 方法**。
4. **唯有一种场景可以使用 PUT 方法设计 API**：即客户端在发起创建请求时，在同一份数据中**总可以提供唯一的主键值**，服务器不会对其修改，这样的创建请求**确保了幂等性**，不应该再使用 POST 方法。

> [!note] PUT vs POST 一句话判据
> 「**客户端能否决定最终资源 URI（主键）**」——能 → PUT；不能（服务端生成 ID）→ POST。

#### 1.3.5 DELETE 方法

1. DELETE 方法是**等幂**的：即多次删除同一份数据（通常请求中传递的参数是数据的主键），在服务端产生的改变是相同的。
2. 执行删除资源的方法，其**返回值可以定义为 `void`**，即该方法没有返回值。
   - 之所以这样定义：因为**删除的前提是对该资源的信息已经充分了解，没有必要再将其从服务器上传回来**。

#### 1.3.6 REST 资源定位

##### 1.3.6.1 `@QueryParam` 注解

1. 定义**查询参数**。
2. 分页查询例子：资源地址 `/query-resource/yijings?start=24&size=10`

##### 1.3.6.2 `@PathParam` 注解

1. 该注解定义**路径参数**：每个参数对应一个**子资源**。

| 接口描述 | 资源地址 |
|---|---|
| 基本路径参数 | `/path-resource/Eric` |
| 结合查询参数 | `/path-resource/Eric?hometown=Bune Aries` |
| 带有标点符号的资源路径 | `/path-resource/199-1999`、`/path-resource/01,2012-12,2014` |
| 子资源变长的资源路径 | `/path-resource/Asia/China/northeast/liaoning/shenyang/huanggu` |
| 矩阵参数形式 | `/path-resource/q/restful;program=java;type=web`、`/path-resource/q2/restful;program=java;type=web` |

2. 如果请求 URI **能匹配正则路径 `@Path`**，则将 `@Path` 中的路径参数的值，**赋给 `@PathParam` 标注的方法参数作为入参**。
3. `@Path` 注解定义了资源路径。@Path 接收一个 **`value` 参数**来解析资源路径地址。该参数除了 `books` 这种**静态定义**的方式外，也可以使用**动态变量**的方式，其格式为：

```
{ 参数名称 : 正则表达式 }
```

4. **路径配合查询**：资源地址 `/path-resource/Eric?hometwon=Buenos`，REST 容器会将该请求匹配到上述方法，其中 `Eric` 是路径变量 `user` 的值，`Buenos` 作为查询变量 `hometwon` 的值。
5. **路径区间**：路径区间使资源类的**一个方法可以支持更广泛的资源地址**的请求。假设有如下资源地址列表：

```
/path-resource/Asia/China/northeast/liaoning/shenyang/huanggu
/path-resource/China/northeast/liaoning/shenyang/tiexi
/path-resource/China/shenyang/huanggu
```

上述资源地址中含有**固定子资源**（`shenyang`）和**动态子资源**两部分。对于动态匹配**变长的子资源地址**，**路径区间类型的参数结合正则表达式**发挥很大作用。

> [!warning] 正则里的坑
> 路径区间正则（如 `@Path("{var: .+}")`）**贪婪匹配**会吞掉后续固定段，需要把固定子资源（`shenyang`）放在正则之外的路径模板里，或者用非贪婪/受限字符集。
> 另外原文示例中 `hometown=Bune Aries`（应该是 `Buenos Aires`）与 `hometwon`（应为 `hometown`）都是拼写笔误，原样记录。

##### 1.3.6.3 `@FormParam` 注解

1. 该注解用来定义**表单参数**，相应的 REST 方法处理请求的实体媒体类型为：

```
Content-Type: application/x-www-form-urlencoded
```

2. **`@Encoded`** 用以标识**禁用自动解码**。
   - 上述测试结果是 `feuyuex:%E5%8C...:上海`，其中 `%E5%8C...` 是「北京」的编码值；
   - 当对 `newPasword`（原文拼写，应为 `newPassword`）使用 `@Encoded` 注解时，REST 方法得到的参数值**就不会被解码**。

##### 1.3.6.4 `@BeanParam` 注解

1. 它用于**自定义参数组合**：该注解使得 REST 方法可以使用**简洁的参数形式**完成**复杂的接口设计**。
2. 和查询参数匹配，即可**合并为一个 BeanParam**（把一堆 `@QueryParam`/`@PathParam`/`@HeaderParam` 收拢进一个 POJO）。

##### 1.3.6.5 `@CookieParam` 注解

`@CookieParam` 用以**匹配 Cookie 中的键值对**。

##### 1.3.6.6 `@Context` 注解

`@Context` 用于**解析上下文参数**。JAX-RS 2.0 中有**多种元素**可以通过 `@Context` 注解作为上下文参数使用（`UriInfo`、`HttpHeaders`、`Request`、`SecurityContext`、`Providers`、`ServletContext` 等）。

#### 1.3.7 REST 传输格式

通常 REST 接口会以 **XML 和 JSON** 作为主要的传输格式，也支持其他格式。

1. Jersey 支持 **Java 所有的基本类型**，还支持与之相关的**引用类型**。
2. **字节**类型。
3. **文件类型**：文件类型的请求，默认使用的媒体类型 **`Content-Type: text/html`**。
4. **`InputStream`** 类型。

> [!warning] 文件类型默认 `text/html`
> 这是一个非常反直觉的默认值——文件上传场景如果不显式声明 `@Consumes(MediaType.MULTIPART_FORM_DATA)`，Jersey 会按 `text/html` 处理，导致 415 或乱码。

#### 1.3.8 REST 响应处理

1. REST 响应处理结果应包括：**响应头中 HTTP 状态码**、**响应实体中媒体参数类型和返回值类型**，以及**异常情况处理**。
2. JAX-RS 2.0 支持 **4 种返回类型**的响应，分别是：**无返回类型**、**返回 `Response` 类实例**、**返回 `GenericEntity` 类实例**和**返回自定义类实例**。

##### 1.3.8.1 返回类型

| 返回类型 | 响应实体 | HTTP 状态码 |
|---|---|---|
| **`void`** | **响应实体为空** | **204** |
| **`Response`** | `Response` 类的 `entity()` 方法定义的实体类实例 | 内容为空 → **204**；否则 → **200 OK** |
| **`GenericEntity`** | 构造一个统一的实体实例并返回：**实体实例作为第一个参数，该实体实例类型作为第二个参数** | 由容器决定（通常 200） |
| **自定义类型** | JDK 中的类（eg：`File`、`String`）都可以作为返回值类型，更常用的是返回自定义的 **POJO** 类型 | 200 |

> [!note] 为什么需要 `GenericEntity`
> Java **泛型擦除**会让 `List<Book>` 在运行时只剩 `List`，`MessageBodyWriter` 找不到精确类型；`GenericEntity<List<Book>>` 把**类型信息显式携带**过去，就是这个第二参数的用途。

##### 1.3.8.2 处理异常

1. JAX-RS 2.0 规定的 REST 式的 Web 服务的**基本异常类型为运行时异常 `WebApplicationException`**。该类包含 **3 个子类**：

| 子类 | HTTP 状态码 |
|---|---|
| **`RedirectionException`** | **3xx** 重定向类 |
| **`ClientErrorException`** | **4xx** 请求错误类（原文写作 `CientErrorException`，缺 l，属原文笔误） |
| **`ServerErrorException`** | **5xx** 服务器错误类 |

2. **自定义相关业务异常类**（继承上述三者之一，即可带出对应状态码）。
3. **`ExceptionMapper`**：通过**实现 `ExceptionMapper` 接口**并使用 **`@Provider`** 注解将其定义为一个 Provider，可以实现**通用的异常的面向切面处理**，而非针对某一个资源方法的异常处理。

> [!warning] 原文笔误
> 语料中出现 `ExcpetionMapper`（e/p 颠倒），正确拼写为 `ExceptionMapper`；`CientErrorException` 正确拼写为 `ClientErrorException`。

#### 1.3.9 REST 内容协商

##### 1.3.9.1 `@Produces` 注解

1. 用于定义方法的**响应实体的数据类型**。可以定义一个或多个，同时可以为每种类型定义**质量因素（quality factor）**，它的取值范围是 **从 0~1 的小数**。**如果不定义质量因素，那么默认为 1**。
2. `getJaxbBook()` 和 `getJsonBook()` 是**同等质量因素、资源地址相同**的两个 GET 方法，一个定义响应实体格式为 XML、另一个定义响应实体格式为 JSON。那么对同一个资源，该如何选择处理方法呢？

| 请求 Accept | 选择结果 |
|---|---|
| 明确定义可接受的数据类型为两者之一 | 处理方法应该是**定义相应数据类型的那个方法** |
| 两种都定义了 | 处理方法应该是**质量因素高的** |
| 两者都定义了但质量因素**相等**，或**没有定义 Accept** | **XML 方法优先选择** |

3. 例子：XML 的质量因素为 **0.5**，JSON 为 **0.9**（→ JSON 优先）。

> [!note] 「XML 优先」是 JAX-RS 的 tie-break 规则
> 这不是 Jersey 的私货，而是规范在质量因素相同时的裁决顺序。实际项目中若要强制 JSON 优先，就别依赖默认，显式给 XML 更低的质量因素。

##### 1.3.9.2 `@Consumes` 注解

1. `@Consumes` 的数据类型的定义**只用于 JAX-RS 2.0 匹配的请求处理的方法**，**不做内容协商使用**。
2. **如果匹配不到，那么服务器会返回 HTTP 状态码 415**（Unsupported Media Type）。

> [!warning] 415 vs 406 不要混
> - **406 Not Acceptable**：`@Produces` 无法满足请求的 `Accept`（响应侧协商失败）。
> - **415 Unsupported Media Type**：`@Consumes` 无法匹配请求的 `Content-Type`（请求侧匹配失败）。
> 两者都不是「业务异常」，排查时先看注解再看 Provider 注册。

#### 1.3.10 REST 过滤器和拦截器

##### 1.3.10.1 Providers

1. **`javax.ws.rs.ext.Providers`** 是 JAX-RS 2.0 定义的一组**辅助接口**，其实现类用于辅助 REST 框架完成**过滤和读写拦截**等功能。
   - 使用注解 **`@Provider`** 来标注这些实现类，可以被 JAX-RS 2.0 的运行时**自动探测、加载**。
   - `Providers` 实例可以通过 **`@Context`** 注解被**依赖注入**到其他实例中。
2. 该接口的 **4 个方法**，分别用于获取：**`MessageBodyReader`**、**`MessageBodyWriter`**、**`ExceptionMapper`** 和 **`ContextResolver`** 实例。
3. Jersey 之所以可以支持那么多**表述类型**（即响应实体的传输格式），是因为其底层实体 Providers 具备的对不同格式的处理能力。Jersey 内部提供了非常丰富的 `MessageBodyReader` 接口和 `MessageBodyWriter` 接口实现类，用于处理不同格式的表述，比如**字节、XML、文件和流**等。

##### 1.3.10.2 `MessageBodyReader`

1. 该接口实现类被业务系统启动有**两种方式**：
   - 一种是使用注解 **`@Provider`** 定义实现类，业务系统在启动时**自动探测并加载**；
   - 另一种是**通过编码注册到 `Application` 类或其子类**中，业务系统在启动时，加载 `Application` 类或其子类时一并加载。
2. 消息体读处理器接口 **`MessageBodyReader<T>`** 用于将**传输流转换为 Java 类型的对象**（反序列化）。`MessageBodyReader` 接口定义了一个泛型，接口的实体类为这个泛型定义了一个具体类型，**该类型即是该实现类所支持的转换类型**。
3. **`isReadable()`** 用来判断是否支持将当前请求的数据类型反序列化。

##### 1.3.10.3 `MessageBodyWriter`

消息体写处理器接口 **`MessageBodyWriter<T>`** 用于将 **Java 类型的对象转换为流**，是**序列化过程**。

##### 1.3.10.4 `MessageBodyWorkers`

- 实体读写接口（`MessageBodyReader` 和 `MessageBodyWriter`）的实现类非常多，**选择哪个实现类作为当前请求的读写处理器的算法**非常重要。
- **`MessageBodyWorkers`** 用于实现该功能，其实现类可以通过 **`@Context`** 依赖注入到使用 `MessageBodyWorkers` 的类中。
- **`MessageBodyFactory`** 是 `MessageBodyWorkers` 接口的实现类。

##### 1.3.10.5 上下文 Providers（`ContextResolver`）

**`ContextResolver<T>`** 接口即是用于给**资源类和其他 Provider 提供上下文信息**的接口。它定义了一个 **`getContext()`**，输入参数是**表述对象的类型**，输出是**上下文泛型**。

> [!warning] 原文笔误
> 语料写作 `ContextResovler`（o/v 颠倒），正确拼写为 `ContextResolver`。典型用途：为 `ObjectMapper` / `JAXBContext` 提供按类型的自定义实例。

##### 1.3.10.6 REST 请求流程

在 REST 请求处理的扩展点上，除了有**实体处理的 Provider 接口**，以及**上下文处理和异常处理**，还有两种面向切面编程中非常重要的 Provider：**过滤器和拦截器**。

请求流程存在 **3 种角色**：**用户**、**REST 客户端**和 **REST 服务器**。

> [!abstract] 13 步请求流程（本节是全章最重要的记忆点）
> | # | 侧 | 扩展点 | 动作 |
> |---|---|---|---|
> | ① | 客户端 | `ClientRequestFilter.filter()` | 用户提交请求数据，客户端接收请求，**第一个扩展点** |
> | ② | 客户端 | `WriterInterceptor.aroundWriteTo()` | 拦截**客户端序列化**操作 |
> | ③ | 客户端 | `MessageBodyWriter` | 执行序列化，流程**从客户端过渡到服务器端** |
> | ④ | 服务端 | `ContainerRequestFilter.filter()` | 服务器接收请求，**第三个扩展点**（前置/后置见下） |
> | ⑤ | 服务端 | `ContainerRequestFilter.filter()` | 服务器**根据请求匹配资源方法**，匹配到后进入**第四个扩展点**（后置请求过滤器） |
> | ⑥ | 服务端 | `ReaderInterceptor.aroundReadFrom()` | 拦截**服务器端反序列化**操作 |
> | ⑦ | 服务端 | `MessageBodyReader` | 完成反序列化，**服务器执行匹配的资源方法** |
> | ⑧ | 服务端 | `ContainerResponseFilter.filter()` | 资源处理完毕后进入**第 6 个扩展点** |
> | ⑨ | 服务端 | `WriterInterceptor.aroundWriteTo()` | 第 7 个扩展点 |
> | ⑩ | 服务端 | `MessageBodyWriter` | 执行序列化，流程**返回到客户端一侧** |
> | ⑪ | 客户端 | `ClientResponseFilter.filter()` | 客户端接收响应，第 8 个扩展点 |
> | ⑫ | 客户端 | `ReaderInterceptor.aroundReadFrom()` | 用户执行 `response.readEntity()` 时进入第 9 个扩展点 |
> | ⑬ | 客户端 | `MessageBodyReader` | 执行反序列化，将 Java 类对象**最终作为 `readEntity()` 返回值** |

> [!note] 一句话记忆
> **客户端 3 步（请求过滤→写拦截→写）+ 服务端 7 步（前置/后置请求过滤→读拦截→读→执行→响应过滤→写拦截→写）+ 客户端 3 步（响应过滤→读拦截→读）。**
> 拦截器**总是紧贴着 MessageBody 读写器**，过滤器在外层。

> [!warning] 原文笔误
> 语料中第一处写作 `ClientReuqestFilter`（u/q 颠倒），正确拼写为 `ClientRequestFilter`。

##### 1.3.10.7 REST 过滤器

上述 **4 种过滤器**扩展点接口，**按请求处理流程的先后顺序**为：

```
ClientRequestFilter  →  ContainerRequestFilter  →  ContainerResponseFilter  →  ClientResponseFilter
```

###### 1.3.10.7.1 `ClientRequestFilter`

- 定义的过滤方法 **`filter()`** 包含**一个输入参数**，是客户端请求的上下文类 **`ClientRequestContext`**。
- 从该上下文可以获取信息，包括：
  - 获取请求方法 **`context.getMethod()`**
  - 获取请求资源地址 **`context.getUri()`**
  - 获取请求头信息 **`context.getHeaders()`**

###### 1.3.10.7.2 `ContainerRequestFilter`

1. 服务器请求过滤接口（`ContainerRequestFilter`）的实现类可以定义为**预处理**和**后处理**：
   - **默认情况下，采用后处理方式**：即先执行容器接收请求操作，当服务器接收并处理请求后，流程才进入过滤器实现类的 `filter()` 方法。
   - **预处理**是在**服务器处理接收到的请求之前**就执行过滤。如果需要实现一个预处理的过滤器实现类，需要在类名上定义注解 **`@PreMatching`**。
2. 服务器请求过滤器定义的过滤方法 `filter()` 包含**一个输入参数**，即容器请求上下文类 **`ContainerRequestContext`**。
3. 可以在过滤器类上加入 **`@Priority(Priorities.AUTHENTICATION)`** 来定义该类，**明确了该过滤器具有最高优先级**。同时，以注解的文字告诉开发者，需要将其放在**过滤器链的第一个位置**。

> [!question] 为什么认证过滤器必须 `@PreMatching`？
> 因为默认的后处理 `ContainerRequestFilter` **在资源方法匹配之后**才执行——如果请求连资源都没匹配上（比如路径不存在），过滤器根本不会跑，鉴权就会被绕过。鉴权、日志、CORS 这类「必须先于匹配」的过滤器要加 `@PreMatching`。

###### 1.3.10.7.3 `ContainerResponseFilter`

定义的过滤方法 `filter()` 包含**两个参数**：
- 一个是容器请求上下文类 **`ContainerRequestContext`**
- 另一个是容器响应上下文类 **`ContainerResponseContext`**

###### 1.3.10.7.4 `ClientResponseFilter`

定义的过滤方法 `filter()` 包含**两个输入参数**：
- 一个是客户端请求的上下文类 **`ClientRequestContext`**
- 另一个是客户端响应的上下文类 **`ClientResponseContext`**

##### 1.3.10.8 REST 拦截器

1. 拦截器和过滤器的**相同之处**在于都是一种请求-响应模型中**用做切面处理的 Provider**。
2. **不同之处**：
   - 除了功能上的差异（**一个用于过滤消息，另一个用于拦截消息**）之外；
   - **形式上也不同**：拦截器**通常读写成对**，而且**没有服务端和客户端区别**（`ReaderInterceptor`/`WriterInterceptor` 两侧共用同一接口）。

###### 1.3.10.8.1 `ReaderInterceptor`

读拦截器接口定义的拦截方法 **`aroundReadFrom()`**，该方法包含**一个输入参数**，即读拦截器的上下文接口 **`ReaderInterceptorContext`**，从中可获取**头信息、输入流**以及父接口 `InterceptorContext` 提供的**媒体类型**等上下文信息。

###### 1.3.10.8.2 `WriterInterceptor`

定义的拦截方法是 **`aroundWriteTo()`**，该方法包含**一个输入参数**，即写拦截器的上下文接口 **`WriterInterceptorContext`**，从中可获取**头信息、输出流**以及父接口 `InterceptorContext` 提供的**媒体类型**等上下文信息。

##### 1.3.10.9 绑定机制

1. **默认情况下，过滤器和拦截器都是全局绑定的**，下列之一的过滤器或拦截器是**全局有效**的：
   - ① **通过手动注册到 `Application` 或 `Configuration`**；
   - ② **注解为 `@Provider`，被自动探测**。

###### 1.3.10.9.1 名称绑定注解

1. 过滤器和拦截器可以使用**特定的注解来指定其作用范围**，这种特定的注解称为**名称绑定（name binding）**。
   - 使用 **`@NameBinding`** 注解可以定义一个**运行时的自定义注解**，该注解用于定义**类级别名和类的方法名称**。
   - 自定义注解使用了 `@NameBinding`，**在运行时该注解将解析为一个名称绑定的注解**。
2. **绑定 Provider**：在定义 `@AirLog` 后，即可在 Provider 中使用注解。
3. **绑定方法**：在**资源方法级别**使用自定义注解 `@AirLog`，来实现在资源类的**指定方法上**启用 `AirNameBindingFilter` 过滤器。
   - **只有使用注解 `@AirLog` 定义的方法，才会在请求流程中启用相应的 Provider**。

```java
@NameBinding
@Retention(RUNTIME)
@Target({TYPE, METHOD})
public @interface AirLog {}
```

> [!warning] 名称绑定的三个落点都要有
> ① 自定义注解上要有 `@NameBinding`；② Provider（过滤器/拦截器）类上要打该注解；③ 资源类或资源方法上也要打该注解。
> **少任何一处都是静默失效**——Provider 要么全局生效（漏了第 ③ 步且 Provider 上也没打），要么完全不生效。

###### 1.3.10.9.2 动态绑定

1. **动态绑定无须新增注解**，而使用**编码的方式**，实现动态特征接口 **`javax.ws.rs.container.DynamicFeature`**，定义**扩展点方法的名称、请求方法类型**等匹配信息。
2. **在运行期间，一旦 Provider 匹配当前处理类或方法，则 Provider 方法即被触发**。
3. 定义 Provider 和 `DynamicFeature`。

> [!info] 名称绑定 vs 动态绑定
> | 维度 | 名称绑定 `@NameBinding` | 动态绑定 `DynamicFeature` |
> |---|---|---|
> | 形态 | **声明式**，新增一个自定义注解 | **编程式**，实现 `DynamicFeature.configure(ResourceInfo, FeatureContext)` |
> | 决策依据 | 注解是否出现在类/方法上 | `ResourceInfo` 的**方法名、注解、请求方法类型（GET/POST…）** |
> | 适合场景 | 固定的横切切面（日志、审计） | 需要按**方法签名/HTTP 方法**动态决定的场景 |

#### 1.3.11 Rest 客户端

1. 在 JAX-RS 2.0 中**标准化了客户端 API**，对其进行了**可插拔的扩展**。客户端 API 通过 HTTP 请求 Web 资源，其设计宗旨是使客户端 API **符合统一接口和 REST 架构风格**。
2. REST 客户端主要包括 **3 个接口**：
   - **`javax.ws.rs.client.Client`**
   - **`javax.ws.rs.client.WebTarget`**
   - **`javax.ws.rs.client.Invocation`**

##### 1.3.11.1 `Client` 接口

1. `Client` 接口是 REST 客户端**基本接口**，用于和 REST 服务器通信。
2. `Client` 被定义为一种**重量级的对象**：其内部要管理客户端通信底层实现所需的**各种对象**，比如**连接器、解析器**等。
   - 因此，**不推荐在应用中产生大量的 `Client` 实例**。
   - 并且**该接口要求其实例要有关闭连接的保障，否则会造成内存泄露**（`client.close()`）。
3. Jersey 对 JAX-RS 2.0 的 `Client` 接口的实现类是 **`JerseyClient`**。
   - 创建一个 `Client` 实例是通过 **`ClientBuilder`** 构造的，通常使用 **`ClientConfig`** 实例作为参数。
   - 在传入 `ClientConfig` 前，通常会**注册相关的 Provider 和 Feature**，也可以设定**自定义属性**，但这些都是**可选**的。
   - 最简单的形式是没有参数的构造。

##### 1.3.11.2 `WebTarget` 接口

1. 该接口是为 REST 客户端实现**资源定位**的接口。通过 `WebTarget`，可以定义请求资源的**具体地址、查询参数和媒体类型**等。
2. Jersey 对 JAX-RS 2.0 的 `WebTarget` 接口实现类是 **`JerseyWebTarget`**。
3. `WebTarget` 接口所采用的**方法链模式是一个不变模式（immutable pattern）**。

> [!warning] 不变模式的坑
> ```java
> WebTarget t = client.target(BASE_URI);
> t.path("books");        // ❌ 返回值被丢弃，t 本身没变
> t = t.path("books");    // ✅ 必须接收返回值
> ```
> 这与 `String` 的行为一致，是 JAX-RS 客户端最常见的低级错误。

##### 1.3.11.3 `Invocation` 接口

1. 该接口是在**完成资源定位配置后**，向 REST 服务**发起请求**的接口。
2. 请求包括**异步和同步**两种方式，由 `Invocation` 内部的 **`Builder`** 接口定义，`Builder` 接口继承了同步接口 **`SyncInvoker`**。
3. **`SyncInvoker` 定义了标准的 HTTP 请求方法**（`get()` / `post()` / `put()` / `delete()` …）。
4. Jersey 对 JAX-RS 2.0 的 `Invocation` 接口实现类是 **`JerseyInvocation`**。

### 1.4 SSE（Server-Sent Events）

> **SSE 是一个 HTML5 创建出的规范**，用于定义了**服务器推送技术**的标准规范。

#### 1.4.1 Pom / How to do it（基础配方）

**How to do it**
1. 创建一个 **server**。
2. 创建一个 **JAX-RS endpoint** 作为资源。
3. 创建一个**客户端类去消费事件**。

#### 1.4.2 Building server-side events with JAX-RS

##### 1.4.2.1 Pom / How to do it

1. 首先创建一个 **REST 端点**去管理将要使用的 server-side 事件；为了使用 REST，需要做相应配置（`@Path` + `ResourceConfig` 扫描）。
2. 我们有一个 **Bean 去管理 JSF UI**（服务端事件通常由一个后台动作触发，再由该 Bean 广播）。

##### 1.4.2.2 How it works

**1、`ServerSentService`**
- ① 创建一个 `Event` 放入 **`HashMap` POOL**，这个 `Event` 是将要发送到客户端的事件。
- ② 将 `Event` **关联到一个 URL** 上。

**2、该类的 `register()` 方法**
- 该方法将 event 发送到客户端，**`@Produces` 表示响应类型为 `SERVER_SENT_EVENTS`**（即 `MediaType.SERVER_SENT_EVENTS`）。
- **`event.getSseBroadcaster().register(sseEventSink);`** 表示把该事件的 broadcaster **注册到 `SseEventSink`**。
- **`SseEventSink` 是一个队列，被 J2EE（容器）管理**。

**3、`UserEvent` 类**
- 构造方法中 **`this.sseBroadcaster = sse.newBroadcaster();`** —— 上面类中用到的 **`SseBroadcaster`** 类就是通过 **`sse.newBroadcaster()`** 构建的（`sse` 为注入的 `Sse` 上下文对象）。
- 在该类的 **`run()`** 方法中：
  ```java
  sseBroadcaster.broadcast(
      sse.newEventBuilder()
         .name("register")
         .data(String.class, "Text from event " + id)
         .build());
  ```
  可以**广播事件**，这个 message 就是会发送到客户端的内容。

> [!info] SSE 三件套
> | 类型 | 作用 | 获取方式 |
> |---|---|---|
> | **`Sse`** | 入口工厂，注入得到（`@Context Sse sse`） | 容器注入 |
> | **`SseBroadcaster`** | **广播器**，一对多推送；`register(SseEventSink)` 订阅，`broadcast(OutboundSseEvent)` 推送 | `sse.newBroadcaster()` |
> | **`SseEventSink`** | **单个客户端连接的事件队列**，由容器管理 | 资源方法参数注入 |
> | **`OutboundSseEvent`** | 事件对象：`name` / `data` / `id` / `comment` / `reconnectDelay` | `sse.newEventBuilder()...build()` |

> [!warning] 广播前必须 register
> 只 `broadcast()` 而没有把客户端的 `SseEventSink` `register()` 进 broadcaster，客户端**永远收不到**事件——这是 SSE 最典型的「代码跑通但没数据」问题。
> 另外：语料此处写的是「`SseEventSink` 被 J2EE 管理」，实际由 **JAX-RS 运行时（Jersey）** 管理。

### 1.5 JSON-P 1.1

> **JSON-P（JSON Pointer / JSON Processing）是 Java 处理 JSON 的 API**，通过它可以**创建、转换、解析、查询** Json 字符串或对象。

> [!note] 两个「JSON-P」不要混
> 语料把 **JSON Processing（JSR 374，javax.json）** 与 **JSON Pointer（RFC 6901 指针表达式）** 混在同一节里讲。
> - `javax.json` 的 **`Json` / `JsonObject` / `JsonArray` / `JsonReader`** 属于 JSON Processing；
> - 本节末尾的 **JSON Pointer** 是「**一个 String，用于定义 JSON 文档中一个指定的值**」的定位语法（如 `/pets/2/name`）。

#### 1.5.1 访问数据

1. 为了从**文件**访问 JSON 数据，需要**读取并解析它成为一个 `JsonStructure`**，通过 **`Json.createReader()`** 实现。
2. 从上述 **`JsonStructure`** 上获取 JSON 数据；从一个 **list** 中获取某个元素值。
3. **检查是否 json key 存在**（`JsonObject.containsKey(...)`）。

```java
try (JsonReader reader = Json.createReader(new FileInputStream("pets.json"))) {
    JsonStructure structure = reader.read();     // JsonObject 或 JsonArray
}
```

#### 1.5.2 新增数据

向 JSON 对象加入新的值（`JsonObjectBuilder.add(k, v)`）。

#### 1.5.3 更新数据

（原文仅列标题，未给出具体代码。）

> [!warning] 语料缺失
> 「更新数据」小节原文**只有标题，没有步骤与代码**。注意 `JsonObject` 是**只读**的，实际做法是用 `Json.createObjectBuilder(existingObject)` 拷贝后改值再重建。

#### 1.5.4 删除数据

（原文仅列标题。）

> [!warning] 语料缺失
> 「删除数据」小节原文**只有标题**。JSON-P 的 `JsonObject` 本身不可变，删除需要 `Json.createObjectBuilder(orig).remove("key").build()`。

#### 1.5.5 显示 JSON 所有内容

（遍历 `JsonObject.entrySet()` / `JsonArray` 并打印。）

#### 1.5.6 序列化一个对象到 JSON 字符串

1. 需要创建一个 **`JsonObjectBuilder`** 实例，并且**加入要序列化的 POJO 的属性**。
2. 之后将对象写入 `String`（`JsonWriter` / `StringWriter`）。

#### 1.5.7 序列化一个数组对象到 JSON 字符串

对于**数组 / list** 类型，需要使用 **`JsonArrayBuilder`** 的帮助将它们 **`add` 到 `JsonObjectBuilder`**。

#### 1.5.8 输出格式化 JSON

- 使用 **`JsonWriterFactory`** 代替直接 **`Json.createWriter()`**，前者**可指定一些配置关于输出**（如 `JsonGenerator.PRETTY_PRINTING`）。
- 上述代码**优化输出的 JSON 格式**（美化缩进）。

```java
Map<String, Object> cfg = Collections.singletonMap(JsonGenerator.PRETTY_PRINTING, true);
JsonWriterFactory factory = Json.createWriterFactory(cfg);
```

#### 1.5.9 反序列化 JSON 到一个对象

之后通过 **`JsonObject` 的 `getString()`** 方法获取属性值（`getInt()` / `getJsonObject()` / `getJsonArray()` 同理）。

#### 1.5.10 查询 JSON 中某个 key 或 value

目标：查询**第三个 pet 的 name**。

**方式 1：使用 Object 模型 API 查询**
- 使用 **`get*()`** 方法去查询；
- **`getJsonArray()`** 得到数组 `pets`；
- 之后 **`getJsonObject(2)`** 得到数组元素。

**方式 2：使用流式方式查询 JSON 字符串**（`JsonParser`，事件驱动，适合大文件）。

> [!warning] 原文矛盾（下标说法不一致）
> 原文标题写「查询**第三个** pet 的 name」，但正文描述 `getJsonObject(2)` 时又说「得到数组**第二个**元素」。
> 由于 `JsonArray` **下标从 0 开始**，`getJsonObject(2)` 取到的确实是**第三个**元素——**正文的「第二个」是原文笔误**，标题是对的。

#### 1.5.11 Pom / How to do it / How it works

**How to do it**：① 准备 JSON；② 读取 json 并打印；③ 看结果。

**How it works**
1. **JSON Pointer 就是一个 String**，用于定义 JSON 文档中**一个指定的值**。
2. **如果没有它，要遍历所有 JSON 消息**并且找到对应的值（即 O(n) 手工遍历 vs 一条指针表达式直达）。

> [!note] JSON Pointer 表达式速记
> `/pets/2/name`：`pets` 数组 → 第 3 个元素（下标 2）→ `name` 字段。
> 数组下标必须是数字，`-` 表示数组末尾。

### 1.6 JSON-B

> 它用于**转换 Java 对象到一个 JSON 字符串，或者从一个 JSON 字符串转换为 Java 对象**。
> 它定义了一个**默认的映射算法**去转换 Java 对象到 JSON 字符串，也**可以定制该算法**。
> 有了 JSON-B，**Java EE 有了一组可以和 JSON 工作的 API**（如 JSON-P、JSON API 等），**无需第三方框架支持**。

#### 1.6.1 官方实现

| 实现 | 说明 |
|---|---|
| **Eclipse Yasson** | JSON-B 的**参考实现（RI）** |
| **Apache Johnzon** | 另一个官方实现 |

#### 1.6.2 序列化和反序列化

1. Eg：一个 POJO → 序列化后 JSON（附注解解释）。
2. 使用 **`JsonBuilder.toJson()`** 方法**从 POJO 生成 JSON**。
3. 使用 **`JsonBuilder.fromJson()`** **从 JSON 生成 POJO**。
4. 也**可以序列化和反序列化 POJO 列表**。

> [!warning] 类名可疑（原文笔误）
> 语料通篇写作 **`JsonBuilder.toJson()` / `JsonBuilder.fromJson()`**，但 JSON-B 的标准入口类是 **`javax.json.bind.Jsonb`**（`JsonbBuilder.create()` 得到实例，方法为 `toJson(obj)` / `fromJson(str, Class)`）。
> 本笔记**保留原文写法并在此标注**：实际编码请用 `Jsonb jsonb = JsonbBuilder.create();`。

#### 1.6.3 定制 `JsonbConfig`

1. **`JsonbConfig`** 用于**自定义映射**。
2. 使用 **`LOWER_CASE_WITH_UNDERSCORES`** 策略将生成的 JSON 属性**转换为小写**（驼峰 → 下划线小写，如 `userName` → `user_name`）。
3. 使用 **`REVERSE`** 策略，生成的**属性顺序和 POJO 中顺序相反**。

```java
JsonbConfig config = new JsonbConfig()
        .withPropertyNamingStrategy(PropertyNamingStrategy.LOWER_CASE_WITH_UNDERSCORES)
        .withPropertyOrderStrategy(PropertyOrderStrategy.REVERSE);
Jsonb jsonb = JsonbBuilder.create(config);
```

#### 1.6.4 使用 Adapter 定制 Mapping

当 **`JsonbConfig` 不足够进行定制化**时，可使用 **`JsonbAdapter`** 接口，它定义如下方法（`adaptToJson` / `adaptFromJson`）——用于**任意类型 ↔ JSON 类型**的双向定制转换。

#### 1.6.5 Pom / How to do it / How it works

**How to do it**：① 创建一个模型类；② 序列化。

**How it works**：上述类**没有 JSONB 注解**，它**使用 setter/getter 作为转换依据**。

> [!question] 自测
> JSON-B 默认用 getter/setter 做映射。如果一个字段**只有 getter 没有 setter**，会发生什么？如何只暴露部分字段？（提示：`@JsonbTransient` / `@JsonbVisibility`）

### 1.7 FastJSON

#### 1.7.1 序列化 Java 对象到 JSON

可使用 **`JSON.toJSONString()`** 去将一个 Java 对象转换为 JSON 字符串。

#### 1.7.2 定制转换后格式

- 参数 **`format`** 适用于定制 **date 类型转换格式**。
- **默认，FastJSON 会序列化所有的 Bean 属性**；通过 **`serialize=false`** 忽略特定属性；**`ordinal`** 指定序列化后属性的顺序。

```java
JSON.toJSONString(obj, "yyyy-MM-dd");           // format：定制日期格式
@JSONField(serialize = false) private String pwd;   // 忽略该属性
@JSONField(ordinal = 1)      private String name;   // 指定顺序
```

#### 1.7.3 将 Java 对象转换为数组形式

（原文仅列标题，未给代码。）

> [!warning] 语料缺失
> 「将 Java 对象转换为数组形式」小节原文**只有标题，无代码与说明**。

#### 1.7.4 创建 `JSONObject`

（构造 `JSONObject` 并 `put` 键值。）

#### 1.7.5 反序列化 Json 字符串到 Java 对象

- 使用 **`JSON.parseObject()`** 将 JSON 字符串转换为 Java Bean。
- **需要对 Java Bean 定义一个默认的构造函数**，否则转换抛出 **`com.alibaba.fastjson.JSONException`** 异常。
- 通过 **`@JSONField` 中定义 `deserialize=false`** 可忽略某个字段。

> [!warning] 两个硬坑
> ① **必须有无参构造函数**，否则直接 `JSONException`——这是 FastJSON 反序列化失败最常见的原因（Lombok 的 `@Builder` 单独使用会吃掉无参构造，务必同时加 `@NoArgsConstructor`）。
> ② `serialize=false` 管**出**（序列化），`deserialize=false` 管**入**（反序列化），二者**互不影响**，密码类字段常常要**同时**关掉。

#### 1.7.6 使用 `ContextValueFilter` 定制转换

- **隐藏 `DATE OF BIRTH` 字段的值**：转换为 JSON 时使用**固定值 `NOT TO DISCLOSE`**。
- 当字段值是 **`John`** 时，将其**转换为大写**。

> [!note] `ContextValueFilter` 的定位
> 它比 `@JSONField` 更灵活——能拿到**字段名、字段值、上下文对象**，做**脱敏 / 条件改写**，适合统一的敏感字段处理；代价是对所有序列化生效，有一定性能开销。

### 1.8 Jackson

#### 1.8.1 序列化和反序列化

1. 解析 JSON 有以下 **三种形式**：
   - ① **数据绑定**（POJO ↔ JSON）
   - ② **树模型**（`JsonNode`）
   - ③ **流式 API**（`JsonParser` / `JsonGenerator`）
2. **Jackson 支持前两种**（数据绑定 + 树模型；语料未展开第三种流式 API）。

> [!note] 三种形式怎么选
> | 形式 | 入口 API | 适合场景 |
> |---|---|---|
> | 数据绑定 | `ObjectMapper.readValue/writeValue` | 结构固定、有 POJO |
> | 树模型 | `ObjectMapper.readTree` → `JsonNode` | 结构不固定 / 只需取少量字段 |
> | 流式 | `JsonParser` / `JsonGenerator` | 超大 JSON、极致性能 |

#### 1.8.2 XML 序列化和反序列化

1. **pom**：引入 `jackson-dataformat-xml`。
2. **序列化**：序列化到文件（`XmlMapper.writeValue(File, obj)`）。
3. **反序列化**：从文件反序列化。
4. **使用注解进行映射**：为了能将上述 XML 中的 `X` 映射到变量 `x`，需要 **`@JsonProperty`** 注解。
5. 对于 XML，**直接使用树形结构更加灵活**。该 `JsonNode` 有 **3 个子节点**；反序列化为 JSON。

> [!warning] XML 的固有难题
> XML 没有「数组」概念，重复元素无法区分是数组还是单值；Jackson XML 常用 `@JacksonXmlElementWrapper(useWrapping = false)` 控制包装元素。语料未展开这部分，仅提到 `@JsonProperty` 做名称映射。

#### 1.8.3 JSON 序列化和反序列化

会加入相应 jar 包（`jackson-databind` 等）。

##### 1.8.3.1 使用 `ObjectMapper` 序列化到文件

`mapper.writeValue(new File("car.json"), car);`

##### 1.8.3.2 使用 `ObjectMapper` 序列化为 json 字符串或字节

- 字符串：`mapper.writeValueAsString(obj)`
- 字节：`mapper.writeValueAsBytes(obj)`

##### 1.8.3.3 反序列化

`Car car = mapper.readValue(json, Car.class);`

##### 1.8.3.4 JSON to Jackson `JsonNode`

- 可通过 **`readTree()`** 将一个 JSON 字符串转换为 **`JsonNode`**。
- 上例中，`mapper.readTree()` 可分析为：它使用 **`JsonParser`** 去解析 `jsonString`。

##### 1.8.3.5 从 JSON 数组反序列化为 Java `List`

`mapper.readValue(jsonArray, new TypeReference<List<Car>>() {})` —— 泛型擦除必须借 `TypeReference` 或 `JavaType`。

##### 1.8.3.6 从 JSON 反序列化为 Java `Map`

同理用 `TypeReference<Map<String, Object>>`。

##### 1.8.3.7 配置序列化和反序列化特性

- 对于如下 JSON，如果转换为 `Car`，**会抛出异常**，因为 **JSON 有 `Car` 没有的新属性**。通过如下方式忽略新属性：
  ```java
  mapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
  ```
- 用于定义 **null 值是否可用于基本属性**：**如果为 `true`，遇到 `null` 则会抛出异常**（`FAIL_ON_NULL_FOR_PRIMITIVES`）。
- 定义是否允许**序列化/反序列化枚举类型**（`READ_ENUMS_USING_TO_STRING` / `WRITE_ENUMS_USING_TO_STRING`）。

> [!warning] 最常配的三个 Feature
> | Feature | 归属 | 作用 |
> |---|---|---|
> | `DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES` | 反序列化 | 默认 **true**（遇未知字段抛异常），对接第三方接口几乎必关 |
> | `DeserializationFeature.FAIL_ON_NULL_FOR_PRIMITIVES` | 反序列化 | 默认 false；置 true 后 JSON 显式 `null` 映射到 `int` 会抛异常 |
> | `SerializationFeature.WRAP_ROOT_VALUE` | 序列化 | 外层加 root wrapper，配合 `@JsonRootName` 使用 |

##### 1.8.3.8 创建自定义序列化和反序列化

自定义序列化/反序列化，当 **JSON 和 POJO 结构不匹配时**（继承 `JsonSerializer<T>` / `JsonDeserializer<T>`，配合 `@JsonSerialize` / `@JsonDeserialize`）。

##### 1.8.3.9 处理 Date Format

默认会将 `Date` 类型序列化为**自从 1970/1/1 的 epoch**（毫秒时间戳），而非可读日期。

```java
@JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd HH:mm:ss")
private Date createdAt;
```

#### 1.8.4 Jackson 注解

##### 1.8.4.1 序列化注解

###### 1.8.4.1.1 `@JsonAnyGetter`

**`@JsonAnyGetter` 用于将 `Map` 作为一个标准属性**（把 `Map` 的键值「摊平」成同级 JSON 属性）。

###### 1.8.4.1.2 `@JsonGetter`

**`@JsonGetter` 用于将某个特定的方法指定为 getter 方法**（方法名不符合 `getXxx` 约定时使用）。

###### 1.8.4.1.3 `@JsonPropertyOrder`

用于指定**序列化的属性的顺序**。

###### 1.8.4.1.4 `@JsonRawValue`

它用于**按原样序列化属性**（值被当作**已序列化的 JSON 片段**直接输出，不再加引号和转义）。

###### 1.8.4.1.5 `@JsonValue`

**`@JsonValue` 用在一个方法上**，该方法应用于**序列化整个实例**。将 `@JsonValue` 注解到 `getName` 上，表示**任何此类型的 entity 被通过 `getName` 去序列化**。

###### 1.8.4.1.6 `@JsonRootName`

1. `@JsonRootName` 用于当 **wrapping 启用时**，它指定 **root wrapper 的名称**。
   - Wrap 意味着**不是**将 `User` 对象序列化为 `{...}`，而是序列化为 `{"user": {...}}`。
2. `@JsonRootName` 的 **`value`** 表示 wrapper 的实体名；**默认情况下 wrapper 的名称应该是类名**。
3. 使用 **`mapper.enable(SerializationFeature.WRAP_ROOT_VALUE)`** 启用 wrapper。

###### 1.8.4.1.7 `@JsonSerialize`

它用于声明**使用一个定制化的 serializer**（`using = MySerializer.class`）。

###### 1.8.4.1.8 `@JsonIgnoreProperties`

用于在 **class 级别**声明需要被序列化**忽略的属性**（`@JsonIgnoreProperties({"id", "password"})`；常加 `ignoreUnknown = true`）。

###### 1.8.4.1.9 `@JsonIgnore`

在 **field 级别**去忽略序列化一个属性。

###### 1.8.4.1.10 `@JsonIgnoreType`

表示将**注解的类型的所有属性**序列化忽略（按类型批量忽略，如忽略某个 `Metadata` 类型）。

###### 1.8.4.1.11 `@JsonInclude`

它用于**排除属性为空 / null / 默认值的情况**（`Include.NON_NULL` / `NON_EMPTY` / `NON_DEFAULT`）。
- 该注解**也可用于字段**。
- 另外，可对 **`ObjectMapper`** 进行配置（`setSerializationInclusion`），使其**对所有序列化的 POJO 生效**。

###### 1.8.4.1.12 Jackson 的多态类型

（原文仅标注「反序列化」——即多态子类型的反序列化处理，对应 `@JsonTypeInfo` / `@JsonSubTypes`。）

> [!warning] 语料缺失
> 「Jackson 的多态类型」小节原文**只有一个「反序列化」标注，未给出注解名与示例**。实际实现依赖 `@JsonTypeInfo(use = Id.NAME, include = As.PROPERTY, property = "type")` + `@JsonSubTypes({@Type(value = Dog.class, name = "dog")})`。

##### 1.8.4.2 反序列化注解

###### 1.8.4.2.1 `@JsonCreator`

用于**优化构造函数当进行反序列化时**。
- 假设如下 JSON 中只有 `theName` 属性，而 POJO 中**没有 `theName` 属性，只有 `name` 属性**，那么需要使用 **`@JsonCreator` 和 `@JsonProperty`**（原文写作 `@JsonPropery`，缺 t，属笔误）配合：

```java
@JsonCreator
public Person(@JsonProperty("theName") String name) { this.name = name; }
```

###### 1.8.4.2.2 `@JacksonInject`

它用于声明一个 POJO 属性，它的值**从 injection（注入）得到而不是 JSON 数据**。

###### 1.8.4.2.3 `@JsonAnySetter`

用于将 `Map` 作为一个标准属性，**反序列化时会将 JSON 属性放入 `Map`**（兜底接收未知字段）。

###### 1.8.4.2.4 `@JsonSetter`

它用于**当需要读取 JSON 数据时，但是目标 POJO 类没有精确匹配数据**（指定方法为 setter）。

###### 1.8.4.2.5 `@JsonDeserialize`

用于声明一个**定制化的 deserializer**（`using = MyDeserializer.class`）。

##### 1.8.4.3 Jackson 通用注解

###### 1.8.4.3.1 `@JsonProperty`

1. 用于**声明 JSON 中 property 名称**，当去序列化/反序列化一个 POJO **其 getter/setter 不是标准的命名方式**时，使用该注解。

###### 1.8.4.3.2 `@JsonFormat`

它用于**指定一个格式当序列化一个 Date/Time 类型**（见 1.8.3.9）。

###### 1.8.4.3.3 `@JsonUnwrapped`

定义那些在序列化和反序列化中**需要被 unwrap（拆包）的值**。
- **如果不加该注解**，会有 `Name:{}` **包裹后两个属性**（即嵌套一层）。

###### 1.8.4.3.4 `@JsonView`

它用于指示将在其中包含属性以进行序列化/反序列化的**视图**（同一 POJO 多种输出形态，如「公开视图 / 管理视图」）。

###### 1.8.4.3.5 `@JsonManagedReference` / `@JsonBackReference`

`@JsonManagedReference` 和 `@JsonBackReference` 用于处理**父/子关系和循环引用**（前者正常序列化，后者被忽略，从而打破无限递归）。

###### 1.8.4.3.6 `@JsonFilter`

**指定一个 filter 用于序列化**；例子：**除了 `name` 外排除所有其他属性**（配合 `SimpleFilterProvider` 动态过滤）。

> [!info] Jackson 注解速查表（按「出 / 入 / 通用」分组）
> | 类别 | 注解 |
> |---|---|
> | **序列化（出）** | `@JsonAnyGetter` `@JsonGetter` `@JsonPropertyOrder` `@JsonRawValue` `@JsonValue` `@JsonRootName` `@JsonSerialize` `@JsonIgnoreProperties` `@JsonIgnore` `@JsonIgnoreType` `@JsonInclude` |
> | **反序列化（入）** | `@JsonCreator` `@JacksonInject` `@JsonAnySetter` `@JsonSetter` `@JsonDeserialize` |
> | **通用** | `@JsonProperty` `@JsonFormat` `@JsonUnwrapped` `@JsonView` `@JsonManagedReference` `@JsonBackReference` `@JsonFilter` |

> [!question] 自测
> ① `@JsonIgnore`（field 级）与 `@JsonIgnoreProperties`（class 级）能否互换？什么场景必须用后者？
> ② 双向关联的父子对象若不处理会怎样？（`StackOverflowError`——无限递归）
> ③ `@JsonValue` 与 `@JsonRootName` 作用的粒度差异？（前者替换**整个实例**的输出，后者只在 **wrapper** 启用时加一层壳）

### 1.9 Servlet 4.0

1. Servlet 4.0 增加了 **HTTP/2.0** 以及其支持的 **Server 端推送（Server Push）**的技术。Server 端推送可用于 **web 页面加载图片**。
2. **为了使用该特性，必须找到支持 HTTP/2 和 Servlet 4.0 API 的容器**。
3. 在 **HTTP 1.0** 中，页面发送**单独的请求**去服务端寻找类似 **CSS、image** 文件等资源去做渲染。
   在 **HTTP 2.0** 中，服务端可以**提前推送这些资源**去**避免额外的请求**，并**减少服务端的 load**。

#### 1.9.1 Pom

（引入 Servlet 4.0 API + 支持 HTTP/2 的容器，如 Tomcat 9+ / Jetty 9.3+。）

#### 1.9.2 How to do it

1. **创建一个 servlet**：
   - **如果 client 端不支持 HTTP/2，那么 `PushBuilder` 就会为 `null`。**
2. 运行并访问相应 URL。
3. **同样可以创建一个过滤器**去针对**每个 request** 创建 `pushBuilder`。
4. `pushBuilder` 构建的 path 可以用在 **jsp** 中。

```java
PushBuilder pushBuilder = request.newPushBuilder();
if (pushBuilder != null) {                 // 必须判空！
    pushBuilder.path("images/logo.png").push();
}
```

#### 1.9.3 How it works

1. **`PushBuilder` 会在 client 端请求 img src 之前发送图片到 client 端**，也就是说，**浏览器无需一个单独的请求**对图片的渲染。
2. 对**单个图片**请求可能没有太多区别，但是如果**成百上千个图片**请求，可**明显提高性能**。
   - **但是缺点是：数百个请求会增加带宽**（在 `PushBuilder` 下）。

> [!warning] 三个必须记住的坑
> ① **`request.newPushBuilder()` 可能返回 `null`**（客户端/连接不支持 HTTP/2），**使用前必须判空**，否则 NPE。
> ② 推送是「服务端一厢情愿」——**客户端可能已经有缓存**，会造成**带宽浪费**。生产环境应结合缓存协商（如 `If-None-Match` / Cache-Digest）再决定推送。
> ③ 推送的资源必须满足**同源且可缓存**约束，且 Servlet 4.0 的 Push 只在 **HTTP/2 连接**上生效。

### 1.10 Security API

#### 1.10.1 Securing Java EE with Spring Security

##### 1.10.1.1 Pom / Security Configuration

1. 需要为存在的 Java EE 应用搭建 **security 配置**。
2. 在 **`configure` 方法**中，创建一个 **`AuthenticationManager`**；为了简单，该例子使用了**内存验证**（in-memory authentication）。
3. 接下来，通过 **`SecurityWebApplicationInitializer`** 集成 security 到已经存在的系统中，该类**确保 `SpringSecurityConfig` 在应用启动的时候加载**。
4. 以上就是一个**基本的 Spring security 实现**：**Spring 会要求校验所有的请求和路由**通过该 security config。

> [!note] 两个关键类
> `SecurityWebApplicationInitializer`（注册 Spring Security 的过滤器链到 Servlet 容器）
> `AuthenticationManager`（认证入口，示例用内存用户，生产应换成 `DaoAuthenticationProvider` + `PasswordEncoder`）

##### 1.10.1.2 Configuring Security Rules

通过覆盖 **`WebSecurityConfigurerAdapter` 的 `configure(HttpSecurity http)`** 方法，可定制化 Spring Security。

###### 1.10.1.2.1 Custom Login Page

如下代码定制化登录页面，否则 **Spring 默认使用 `/login` 作为登录页面**。

###### 1.10.1.2.2 Custom Landing Page

- 一旦登录成功，**Spring Security 会转向应用的根目录**；通过如下代码**覆盖转向的目录**（`defaultSuccessUrl`）。
- 类似，也可指定**登录失败转向页面**（`failureUrl`）。

##### 1.10.1.3 Authorization

- 可以通过**角色**限制对 URL 的访问。以下代码，如果是**非 ADMIN 角色访问 `/home/admin*`**，会被**拒绝**。
- 也可在 **JSP 页面**上做类似事情，需要加入 **spring security 的 tag**（taglib）。

##### 1.10.1.4 Spring Security XML Configuration

1. 首先，需要创建 **`security.xml` 在 `web/WEB-INF/spring` 目录下**。
2. **定义 authentication manager 和 authentication provider**。
3. 通过如下方式为 **password 加密**（`<password-encoder>` / `bcrypt`）。
4. **加入 security rule 以及控制访问**：
   - **`auto-config='true'`** 可以启动一些**默认配置**；对如下例子来说，**`/login` 和 `/logout` 会是用于 user 登录和登出的 URL**；
   - **`<form-login default-target-url="/secure.jsp" />`** 表明会使用 **form login**，并且设置 **`/secure.jsp` 作为登录成功的 URL**。
5. 将 **`security.xml`** 集成到 **`web.xml`**（`ContextLoaderListener` + `contextConfigLocation`）。

> [!warning] `auto-config='true'` 是双刃剑
> 它会顺带开启 `form-login`、`basic-auth`、`logout`、`remember-me` 等一堆默认配置。
> 生产环境**不要依赖它**——你以为只配了 form login，实际 basic auth 也开着。`auto-config='true'` 只适合快速 Demo。

#### 1.10.2 Java EE 8 Security API

> **Java EE 8 Security API 的三个核心**：
> 1. **HTTP Authentication Mechanism**（`HttpAuthenticationMechanism`）
> 2. **Identity Store**（`IdentityStore`，语料未在「三个核心」标题下展开条目，见下方说明）
> 3. **Security Context**（`SecurityContext`）

> [!warning] 语料缺失
> 原文「JavaEE8 Security API 的三个核心：」之后**只展开了 `HTTP Authentication Mechanism` 一节**，`Identity Store` 与 `Security Context` 两段在本段语料中**没有正文**（仅在下文的 custom form 示例中出现了 `SecurityContext.authenticate()` 的用法）。

##### 1.10.2.1 HTTP Authentication Mechanism

1. **Java EE 8 之前，需要在 `web.xml` 配置认证机制**。
2. **Java EE 8 security API 提供了一个安全认证接口 `HttpAuthenticationMechanism`，只需要提供它的实现即可**。
3. **Web 容器已经提供了三种默认实现**：
   - **Basic HTTP authentication**
   - **Form-based authentication**
   - **Custom form-based authentication**
   通过以下三种方式使用：

###### 1.10.2.1.1 Basic HTTP Authentication

1. 可以将其**注解到一个 servlet 上**（`@BasicAuthenticationMechanismDefinition`）。
2. 使用如下方式，**服务端要求客户端发送认证信息通过响应头**（`WWW-Authenticate`）。
3. **客户端收到响应头后，会通过 `Authorization` 请求报头发送用户名和密码，通过 `:` 分割，并且知道使用 Base64 加密**。**浏览器会弹出对话框让用户输入**。

> [!note] Basic 的本质
> `Authorization: Basic base64(username:password)`——**Base64 是编码不是加密**，所以 Basic 认证**必须跑在 HTTPS 上**，否则等同于明文传密码。

###### 1.10.2.1.2 Form-based HTTP Authentication

1. 可将其**注解到 Servlet 上**（`@FormAuthenticationMechanismDefinition`）。
2. **`loginPage` 和 `errorPage` 指定登录和认证错误的转向页面**。
3. 之后**服务端会将含有表单页面的 login page 发送给客户端**。

###### 1.10.2.1.3 Custom Form-based HTTP Authentication

1. **不像 form-based 的认证机制，这里会使用 `SecurityContext.authenticate()` 进行后台校验**（程序式触发认证，而不是容器自动接管）。
2. 同时**客户端会将信息通过 `login.xhtml` 发送给上面的 `LoginBean` 的 `login()` 方法**。

##### 1.10.2.2 Custom Authentication Mechanism

1. **`HttpAuthenticationMechanism` 接口提供三个方法**，最重要的是 **`validateRequest()`**；**其他两个默认实现适用于大多数情况**（`secureResponse()` / `cleanSubject()`）。
2. **在校验后，实现要通知 container**（通过 `AuthenticationStatus` 返回值：`SUCCESS` / `SEND_CONTINUE` / `SEND_FAILURE`）。

> [!info] `HttpAuthenticationMechanism` 三方法语义
> | 方法 | 时机 | 说明 |
> |---|---|---|
> | `validateRequest(request, response, httpMessageContext)` | **每次请求** | 核心：读凭证 → 调 `IdentityStore` → 返回状态通知容器 |
> | `secureResponse(...)` | 响应前 | 补充安全响应头 / 完成握手 |
> | `cleanSubject(...)` | 请求结束 | 清理主体状态 |
>
> 自定义机制时通常**只实现 `validateRequest()`**，另两个用默认实现即可。

#### 1.10.3 Pom / How to do it（角色与权限部分）

**How to do it**
1. 首先创建一个 **user 实体**。
2. 创建一个**类去存储角色**（role 枚举/值对象）。
3. 创建一个 **stateful bean** 去管理用户操作。
4. **对每个 role 创建一个 executor**。
5. 创建**测试类**：
   - ① 测试 `asAdmin()`
   - ② 测试 `asOperator`
   - ③ 测试 `asAnonymous`

**三个注解（原文第 6 条）**
**`@RolesAllowed`、`@RunAs`（原文写作 `@RunsAs`，多一个 s，属笔误）、`@PermitAll`** 这三个注解定义了：
- 每个 role **可以做什么**；
- 以及**如果用户使用一个错误的 role 去执行操作会发生什么**（抛 `EJBAccessException` / 拒绝访问）。

> [!info] 三个权限注解对照
> | 注解 | 语义 |
> |---|---|
> | `@RolesAllowed({"ADMIN", "OPERATOR"})` | **白名单**：列出的角色才可访问 |
> | `@PermitAll` | **完全放开**（包括未登录的匿名调用者） |
> | `@DenyAll` | 完全拒绝（语料未列出，但与之配对存在） |
> | `@RunAs("ADMIN")` | **身份切换**：以指定角色**继续调用下游** EJB/Bean（不改变当前调用者的登录身份，只影响被调用方看到的角色） |

> [!warning] `@RunAs` 最易被误用
> `@RunAs` **不是**「要求调用者必须是 ADMIN」，而是「**我这段逻辑以 ADMIN 的身份去调用别人**」——它是一个**提权传播**机制，用错会造成越权。

## 第 2 章　服务端开发

> [!note] 本章定位
> 第 2 章是「服务端开发配方」：**Servlet 生命周期 → JPA 全栈（注解/缓存/状态/关联/JPQL/Join/事务/锁）→ 认证 → 连接池 → JMS 异步**。
> 篇幅最大、最值得反复看的是 **2.2 JPA Basic**：`@GeneratedValue` 四种策略、一级/二级缓存、`merge` 四分支、`@JoinColumn` vs `mappedBy`、N+1 与 `EntityGraph`、乐观锁五种 `LockModeType`。
> **警告**：语料中出现了**两个同名 H1「Using servlet for request and response management」**（见 2.1 与 2.3），内容不同（前者讲 `@PostConstruct`/`init`/`destroy`/`doGet`，后者讲 `loadOnStartup`/`@WebInitParam`/异步 Servlet）。本笔记**按原文顺序分别保留为 2.1 与 2.3，不做合并**。

### 2.1 Using servlet for request and response management（一）

#### 2.1.1 Pom

（引入 `javax.servlet-api`。）

#### 2.1.2 How to do it

1. **创建一个 user 实体**。
2. **创建 servlet**。
   - **`@PostConstruct`** 表示**一旦 servlet 创建就调用 `instantiateUser` 方法**，它**在默认构造方法后执行**。
3. **覆盖 `init` 和 `destroy` 方法**，在 **`destroy` 方法中不要持有任何引用防止内存泄露**。
4. **实现 `doGet` 和 `doPost`**。
5. **在 web 页面上调用 servlet**。

> [!warning] `destroy()` 里的内存泄漏陷阱
> Servlet 实例由容器管理，**容器销毁 servlet 时如果 servlet 里还持有静态集合、线程、Timer 的引用，这些对象不会被 GC**——典型的 Web 应用 ClassLoader 泄漏源。
> `destroy()` 中必须：清空集合引用、停止自建线程、注销监听器。

> [!info] Servlet 初始化三阶段的顺序
> ```
> 构造方法  →  @PostConstruct  →  init(ServletConfig)  →  service/doGet/doPost  →  destroy()
> ```
> `@PostConstruct` 在**依赖注入完成之后、`init()` 之前**执行，因此它比 `init()` 更适合做业务初始化。

### 2.2 JPA Basic

1. **JPA 的宗旨是为 POJO 提供持久化标准规范**。由此可见，经过这几年的实践探索，**能够脱离容器独立运行，方便开发和测试**的理念已经深入人心。
2. **Hibernate 3.2+、TopLink 10.1.3 以及 OpenJPA 都提供了 JPA 的实现**。

#### 2.2.1 JPA 包括以下 3 方面的技术

| 方面 | 说明 |
|---|---|
| **ORM 映射元数据** | JPA 支持 **XML 和 JDK 5.0 注解**两种元数据的形式，元数据描述**对象和表之间的映射关系**，框架据此将实体对象持久化到数据库表中 |
| **API** | 用来**操作实体对象，执行 CRUD 操作**，框架在后台替代我们完成所有的事情，开发者从繁琐的 JDBC 和 SQL 代码中解脱出来 |
| **查询语言** | 这是持久化操作中很重要的一个方面，通过**面向对象而非面向数据库**的查询语言查询数据，**避免程序的 SQL 语句紧密耦合**（即 JPQL） |

#### 2.2.2 JPA 开发环境

##### 2.2.2.1 ① Maven 依赖

（引入 JPA API + 具体实现，如 Hibernate。）

##### 2.2.2.2 ② `persistence.xml` 文件

在 **classpath 下创建 `META-INF` 文件夹**，将 **`persistence.xml`** 放入其中，配置 `persistence-unit`。

- **`<exclude-unlisted-classes>`**：声明**是否扫描 jar 文件中标注了 `@Entity` 的类**加入到上下文；**若不扫描则设为 false**。

##### 2.2.2.3 ③ 一些其他配置：`hibernate.hbm2ddl.auto`

| 取值 | 行为 |
|---|---|
| **`create`** | 在启动的时候**先删除被管理的实体对应的表**，然后再创建 JPA 管理的实体类对应的表 |
| **`create-drop`** | 和 `create` 一致，**只是在关闭系统之前会删除** JPA 管理的所有的表 |
| **`update`** | 在启动的时候**检查实体类和表结构是否有变化**，如果有，执行**更新表结构**相关的 SQL。如果**添加一个属性**，JPA 可以帮我们在表中**添加对应的列**；如果**删除一个属性**，JPA **不会**帮我们去表中删除对应的列；如果**修改一个属性（类型）**，JPA **不会**帮我们去表中删除对应的列 |
| **`validate`** | 在启动的时候检查实体类和表结构是否有变化，**如果有，启动失败，抛出异常** |

##### 2.2.2.4 ④ 上述配置如何应用（分环境策略）

| 环境 | 推荐取值 | 理由 |
|---|---|---|
| **开发阶段** | **`create`** 或 **`create-drop`** | 可以快速地创建对应的表结构 |
| **测试阶段** | **`update`** | **不要使用 `create`/`create-drop`**，因为这样会将我们辛苦录入的测试数据删除；实体类修改时更新表结构即可 |
| **生产环境** | **`validate`** | 这样可以在**启动阶段发现表结构相关的问题**；至于表结构的修改，**交给 DBA 去完成** |

> [!warning] 生产环境红线
> 生产用 `update` 是重大事故源：JPA 只会加列、**不会删列也不会改列类型**，导致实体与表结构**悄悄不一致**；而 `create`/`create-drop` 在生产上是**删库**。生产一律 `validate` + 人工 DDL 评审。

#### 2.2.3 基于 JPA 的 CRUD

##### 2.2.3.1 4.1 注解

###### 2.2.3.1.1 `@GeneratedValue`

主键生成策略：

| `strategy` | 说明 |
|---|---|
| **`GenerationType.AUTO`** | 把主键生成策略**交给 JPA 厂商（Persistence Provider）**，由它根据具体的数据库选择合适的策略，可以是 **Table/Sequence/Identity** 中的一种。假如数据库是 **Oracle，则选择 Sequence**。**如果不做特别指定，默认是使用这种方式**生成主键 |
| **`GenerationType.IDENTITY`** | 多数数据库支持 IDENTITY，**数据库会在新行插入时自动给 ID 赋值**，这也叫做 **ID 自增长列**，比如 MySQL 中可以在创建表时声明 `AUTO_INCREMENT`。**该策略在 Oracle 数据库中不支持** |
| **`GenerationType.TABLE`** | 有时候为了**不依赖于数据库的具体实现**，在不同数据库之间更好的移植，可以在数据库中**新建序列表**来生成主键。序列表一般包含两个字段：**第一个字段引用不同的关系表，第二个字段是该关系表的最大序号**。这样，**只需要一张序列就可以用于多张表的主键生成**。如果不指定表生成器，JPA 厂商会使用默认的表，比如 **Hibernate 在 Oracle 数据库上会默认使用表 `hibernate_sequence`**。**这种方式虽然通用性最好（所有关系型数据库都支持），但是由于不能充分利用具体数据库的特性，建议不要优先使用**。如果要使用该 strategy，还需要 **`@TableGenerator`** 进行配合使用 |
| **`GenerationType.SEQUENCE`** | **Oracle 不支持 ID 自增长列而是使用序列的机制**生成主键 ID，对此，可以选用序列作为主键生成策略：如果不指定序列生成器的名称，则使用厂商提供的默认序列生成器，比如 **Hibernate 默认提供的序列名称为 `hibernate_sequence`** |

> [!warning] `IDENTITY` 与批量插入互斥（见 2.2.3.8）
> 如果实体使用 `GenerationType.IDENTITY` 作为主键生成器，**Hibernate 会禁用批量插入**——因为必须先拿到数据库生成的 ID 才能写入一级缓存，无法攒批。这是「批量插入配了 `batch_size` 却没效果」的头号原因。

###### 2.2.3.1.2 `@Column`

使用该注解可以对**属性和列**进行相关映射：
- **可以贴在字段上，也可贴在 getter 方法上，但是必须是统一的**，**不能一部分在字段上，一部分在 getter 方法上**。

| 属性 | 含义 |
|---|---|
| **`name`** | 列名；通常属性名和列名一致的时候不需要指定，**默认使用属性名作为列名** |
| **`unique`** | 唯一性约束 |
| **`nullable`** | 非空约束 |
| **`insertable`** | `false` 表示在生成 **insert** 语句的时候**不插入这一列**的值 |
| **`updatable`** | `false` 表示在生成 **update** 语句的时候**不更新这一列**的值 |
| **`length`** | 指定该列的长度 |
| **`columnDefinition`** | **自定义列的类型**，默认是 JPA 根据属性的类型自动生成（原文写作 `columnDefination`，属笔误） |
| **`precision`** | 在使用 **decimal** 类型的时候指定**总长度** |
| **`scale`** | 在使用 **decimal** 类型的时候指定**小数位数** |

###### 2.2.3.1.3 `@Temporal`

指定**日期类型的属性对应的列的类型**（`date` / `datetime` / `timestamp`），对应 `TemporalType.DATE / TIME / TIMESTAMP`。

###### 2.2.3.1.4 `@Transient`

用于某字段，表示**无需进行持久化映射**（该字段不对应任何列）。

###### 2.2.3.1.5 `@Basic`

- 一个**基本类型**会直接映射到数据的一个列上。这些基本类型包括：**Java primitives 及其 wrapper classes、`String`、`java.math.BigInteger` 和 `java.math.BigDecimal`、各种 date-time 类、枚举，以及任何其他实现了 `java.io.Serializable` 的类型**。
- `@Basic` 表示这个域**说明它是一个基本类型并且 Hibernate 应该对它们使用标准映射**。
- **`@Basic` 是默认 Entity 类的属性的默认注解**。即普通字段未加 `@Column` 注解，也会将其属性作为一个数据库的对应表的字段。
- `@Basic` 有两个属性：
  - **`optional`**：布尔值，表示**被注解的域是否可以为 null**，默认为 **`true`**。
  - **`fetch`**：表示为 **lazily** 加载还是 **eagerly** 加载，默认是 **`EAGER`**（原文写作 `EGAER`，属笔误）。**Lazy 加载适用于一个大型的 `Serializable` 对象**。

> [!note] `@Basic` vs `@Column` 的分工（原文强调）
> - **`@Basic` 的所有属性都适用于 JPA 实体类**，而 **`@Column` 的所有属性都用于数据库列**。
> - **`@Basic` 的 `optional`** 定义一个**实体域是否可以为 null**；而 **`@Column` 的 `nullable`** 定义**对应的数据库列是否为 null**。
>
> 一句话：`optional` 管**对象层**，`nullable` 管**表结构层**，两者都要写才既约束 Java 侧又生成 `NOT NULL`。

###### 2.2.3.1.6 `@Embedded` And `@Embeddable`

- **`@Embeddable`**：该属性表明该 Entity **会被嵌入到别的实体类**。（**如果不加该注解**，直接将该类作为另一个 entity 类的域，那么在生成 sql 的时候，**那个域的类型就是 `tinyblob` 类似类型**——这是最典型的踩坑现象。）
- **`@Embedded`**：该注解用于**嵌入一个 embed 实体类**（标注在使用方的字段上）。

###### 2.2.3.1.7 `@AttributeOverrides` and `@AttributeOverride`

可使用 `@AttributeOverrides` / `@AttributeOverride` **覆盖 embedded 实体类型的列属性**。下面表示 `firstName` 映射到 `contact_first_name`：

```java
@Embedded
@AttributeOverrides({
    @AttributeOverride(name = "firstName", column = @Column(name = "contact_first_name"))
})
private Contact contact;
```

> [!warning] 原文笔误
> 本节标题与正文交替出现 `@AttibuteOverride`（少一个 t），正确拼写为 `@AttributeOverride`。

###### 2.2.3.1.8 `@Size` / `@Length` / `@Column(length=value)`

| 注解 | 归属 | 作用 |
|---|---|---|
| **`@Size`** | **Java 标准（原文标注为 JSR-330，实为 Bean Validation 的 JSR 303/380，见 1.1）** | 用于**校验属性长度**；**它独立于 JPA** |
| **`@Length`** | **Hibernate 规范** | 是 Hibernate 规范下的 `@Size` |
| **`@Column(length=value)`** | JPA | 表示生成的表的列的 **varchar 长度**（示例中为 3）。**但是该注解不提供校验** |

- 可以**将 `@Column` 和 `@Size` 一起**指定：**数据库列对应的属性 + 校验**。

> [!warning] 只写 `@Column(length=3)` 不会截断也不会报错
> 它只影响 **DDL**；插入超长字符串时是否报错取决于数据库（MySQL 非严格模式会**静默截断**）。要拦住超长输入，**必须同时加 `@Size`**。

###### 2.2.3.1.9 `@SqlResultSetMapping`

> 假设数据库有两张表，**`SCHEDULE_DAYS` 通过 `employeeId` 关联到 `Employee` 表**。

- `@SqlResultSetMapping` 用于**实体类上**。
- 该注解有 **3 种成员类型**：**`ColumnResult`**、**`ConstructorResult`**、**`EntityResult`**。

**`ColumnResult`**
- 映射的字段**不是实体结果类型的字段**，称为**标量结果类型（scalar result）**；借助 `@ColumnResult` 注解定义映射字段。
- 很多时候**不需要实体的全部字段，只需要部分字段**，可以使用 `@ColumnResult` 进行字段映射。
- **注解 `@ColumnResult` 的 `name` 元素的值为列名**。
- 注：**可包含多个 `@ColumnResult`**，如：
  ```java
  columns = {@ColumnResult(name = "employeeId"), @ColumnResult(name = "employeeName")}
  ```
  此时 **`employeeId` 和 `employeeName` 就必须在 sql 中体现**。
- 测试：**当多个 `@ColumnResult` 时，返回 `List<Object[]>`，`Object[]` 中是多个列**。

**`ConstructorResult`**
- 它**映射到一个对象**。
- 使用 `@ConstructorResult`（原文写作 `@ConstructResult`，少 or，属笔误），需要指定 **`targetClass`** 以及 **`columns`**。
- **如果 sql 查询的 column 顺序和之上定义不一致，会报错**。使用 **`*`** 表示 table 列定义的顺序。

> [!warning] 语料重复
> 原文中 `ConstructorResult` 段落（含「它映射到一个对象 / 使用 @ConstructResult / 顺序不一致会报错 / 测试」）**完整重复了两遍**，本笔记合并为一段并在此标注。
> 另：`Entity Mapping` 下的 `Single Entity` / `Multiple Entities` 两个子项**原文只有标题无内容**。

###### 2.2.3.1.10 实体类默认值

1. **设置默认列值的第一种方法是直接将其设置为实体属性值**：
   ```java
   private Integer count = 0;
   ```
   - **这种方式有一个缺点：当我们查看创建表的 SQL 时，没有任何默认值**。
   - 因此**如果将实体类中默认值属性设置为 `null`，不会报错**。
2. **为了在建表 SQL 中使用默认值，可以使用 `@Column` 的属性 `columnDefinition`**：
   ```java
   @Column(columnDefinition = "int default 0")
   private Integer count;
   ```
   - Create table sql 中会带上 `default 0`。
   - **上述方式无法通过设置某个属性为 `null` 然后去 save**（会写入真正的 NULL 或触发非空约束）。

##### 2.2.3.2 4.2 创建 `EntityManager`

###### 2.2.3.2.1 `EntityManagerFactory`

- JPA 通过加载 **`META-INF/persistence.xml`** 文件中配置的 **`persistence-unit`** 创建 `EntityManagerFactory` 对象。
- 该对象**相当于一个连接池对象**，用来创建 `EntityManager`。
- 它是**线程安全的**，**多线程可以共用同一个 `EntityManagerFactory`**。
- **创建该对象需要消耗较多的资源**，所以**通常一个项目只需要创建一个 `EntityManagerFactory` 对象**。

###### 2.2.3.2.2 `EntityManager`

- **相当于一个连接对象**。
- 该对象**线程不安全**，所以，**每次对数据库的访问应该创建一个新的 `EntityManager` 对象**。

> [!warning] 一句话对照
> | 对象 | 类比 | 线程安全 | 数量 |
> |---|---|---|---|
> | `EntityManagerFactory` | **连接池** | ✅ 安全 | 全应用 **1 个** |
> | `EntityManager` | **连接** | ❌ 不安全 | 每次访问 **新建** |
>
> 把 `EntityManager` 做成 Spring 单例 Bean 是经典错误——会导致一级缓存串数据。Spring 的 `@PersistenceContext` 注入的是**共享事务的代理**，不是普通单例。

##### 2.2.3.3 4.3 一级缓存和二级缓存

###### 2.2.3.3.1 一级缓存

- 在 **`EntityManager` 中存在一个缓存区域，称之为一级缓存**。
- 如果在**同一个 `EntityManager` 中查询相同 OID 的数据，会使用缓存数据**。
- 在**事务提交 / 关闭 `EntityManager` 之后，一级缓存会清空**，所以在**不同的 `EntityManager` 中使用不同的一级缓存**。
- 一级缓存也可以**手动清除**缓存数据：
  - **`detach`**：清除一级缓存中**指定的对象**
  - **`clear`**：清除一级缓存中的**所有的缓存数据**

###### 2.2.3.3.2 二级缓存

- 由于**一级缓存的缓存能力是非常有限的**，因为我们不会经常在一个 `EntityManager` 中查询相同的数据。因此引入**二级缓存**：它是**跨越持久化上下文**的，是**真正意义上的全局应用缓存**，**即使关闭 `EntityManager`，缓存依然存在**。
- **如果二级缓存激活，JPA 会先从一级缓存中寻找实体，未找到再从二级缓存中寻找。**
- **当二级缓存有效时，就不能依靠事务来保护并发的数据，而是依靠锁策略**，如在确认修改后，**需要手工处理乐观锁失败**等。
- **注意：二级缓存只能缓存通过 `EntityManager` 的 `find` 或 `getReference` 查询到的实体，以及通过实体的 getter 方法获取到的关联实体；而不能缓存通过 JPQL 查询获得的数据。**

**二级缓存配置**：需要加入相应包（如 `hibernate-ehcache`）；**Ehcache 配置文件使用默认即可**；然后启用二级缓存。

**优缺点**：
- 二级缓存通常用来**提高性能**；
- 同时，使用二级缓存**可能会导致提取到「陈旧」数据**，也会**出现并发写的问题**。
- 所以**二级缓存最好是用在经常读、比较少更新**的情况，而**不应该对重要数据使用二级缓存**。

> [!warning] 最容易误解的一条
> **JPQL 查询结果不进二级缓存**（只有 `find`/`getReference` 和关联导航才进）。所以「配了二级缓存，JPQL 还是很慢」是预期行为，不是配置错了。

##### 2.2.3.4 4.4 JPA 的 CRUD

（`persist` / `find` / `merge` / `remove` 四类操作，具体见 2.2.3.5 与 2.2.3.6。）

> [!warning] 原文缺失
> 语料在「4.3 一级缓存和二级缓存」下挂了一个 `<<<H4|JPA的CRUD>>>` 标题，但**该小节没有正文**；且编号从 **4.3 直接跳到 4.5**（无 4.4）。本笔记按原文保留编号，不做补写。

##### 2.2.3.5 4.5 `find` & `getReference`

1. JPA 中，根据主键查询数据可以使用下面两个方法完成：

```java
<T> T find(Class<T> type, Object oid);
<T> T getReference(Class<T> type, Object oid);
```

2. **相同点**：都是**根据主键查询指定类型的数据**。
3. **不同点**：
   - **`getReference` 方法是在真实使用该对象的时候才会发送查询的 sql 语句**（返回的是**代理对象**，延迟加载）。
   - **`find` 方法查询到的结果，如果查询到了对应的数据，返回查询到的结果即可，反之，返回 `null`，所以可以使用 `if null` 判断是否有数据**。
   - **`getReference` 方法查询到的结果，无论是否查询到了数据，结果都不会是 `null`，所以不能使用 `if null` 判断是否有对应的数据**。如果**在表中没有对应的数据，抛出异常**（`EntityNotFoundException`）。

> [!warning] 判断存在性只能用 `find`
> ```java
> if (em.getReference(User.class, id) != null) { ... }   // ❌ 永远是 true
> if (em.find(User.class, id) != null) { ... }           // ✅
> ```
> `getReference` 只适合「**我确定它存在，且只想拿引用做外键关联**」的场景（如 `order.setUser(em.getReference(User.class, userId))`——可以避免一次多余查询）。

##### 2.2.3.6 4.6 `merge` 方法

> [!abstract] `merge` 的四分支决策表（高频考点）
> | Case | 传入对象有 id？ | EM 缓存中有？ | 数据库中有？ | `merge` 行为 |
> |---|---|---|---|---|
> | **Case 1** | ❌ 无 | — | — | 返回一个**新对象（有 id）**，并对这个新对象执行 **insert** |
> | **Case 2** | ✅ 有 | ❌ 无 | ❌ 无 | 返回一个**新对象**，并执行 **insert**。**新对象的 id 是数据库中这条记录的 id（如自增 id），而不是我们自己传入的 id**（其实和情况 1 的结果一样） |
> | **Case 3** | ✅ 有 | ❌ 无 | ✅ 有 | 从数据库中查询对应记录，生成新对象，**将传入对象复制到新对象**，最后执行 **update**。简单来说，就是**更新操作** |
> | **Case 4** | ✅ 有 | ✅ 有 | — | JPA 把传入的对象**赋值到 EM 缓存中的对象**，然后对**缓存中的对象执行 update**（和情况 3 的结果一样） |

> [!warning] `merge` 的头号坑：返回值才是托管对象
> `em.merge(detached)` **不会把 `detached` 变成托管状态**，而是返回一个**新的托管对象**。
> 后续再改 `detached` 的属性**不会**同步到数据库——必须**使用 `merge` 的返回值**。
> ```java
> User managed = em.merge(user);   // ✅ 后续改 managed
> em.merge(user); user.setName("x");  // ❌ user 仍是游离态，改动丢失
> ```

##### 2.2.3.7 4.7 批量插入和更新

1. 假设如下 entity。
2. **Tracing SQL Queries**（开启 SQL 日志观察批量是否生效）。
3. **Default Behaviour**：**Hibernate 默认不使用 batch**。如下代码（插入 10 条）**产生 10 条 insert**。
   - 需要通过改变 `EntityManager` 的配置 **`hibernate.jdbc.batch_size`**，将其设置为一个**正整数**。
   - 在 **Spring Boot JPA** 中，可使用 **`spring.jpa.properties.hibernate.jdbc.batch_size=5`** 设置。

**4. Batch Insert for Single Table**

- **4.1 Batch Insert without Explicit Flush**：**Batch 有可能导致内存溢出**，因为**所有的数据都会缓存到一级缓存中**。
- **4.2 Batch Insert with Explicit Flush**：为了减少内存压力，可以调用 **`EntityManager.flush()`** 和 **`EntityManager.clear()`**。
  - **前者让 Hibernate 将 sql 发送到数据库，后者从内存中清除数据**。

```java
for (int i = 0; i < 100_000; i++) {
    em.persist(newEntity(i));
    if (i % 50 == 0) { em.flush(); em.clear(); }   // 每 50 条刷一次并清空一级缓存
}
```

**6. Batch Update**

- 为了批量更新，需要配置 **`hibernate.order_updates`** 和 **`hibernate.jdbc.batch_versioned_data`** 属性。

**`@Id` Generation Strategy**

- **如果实体使用 `GenerationType.IDENTITY` 作为主键生成器，那么 Hibernate 会禁用批量**（呼应 2.2.3.1.1）。

> [!warning] 批量三件套
> ① `hibernate.jdbc.batch_size=50`（或 Spring Boot 的 `spring.jpa.properties.hibernate.jdbc.batch_size`）；
> ② 定期 `flush()` + `clear()`，否则**一级缓存撑爆内存**；
> ③ **主键策略不能用 `IDENTITY`**——否则批量被静默禁用。
> 另外原文编号从 4 直接跳到 6（**无 5**），按原文保留。

#### 2.2.4 5. JPA 对象状态

> JPA 中的实体对象拥有**四种状态**：**瞬时（new/transient）**、**托管（managed）**、**游离（detached）**、**删除（removed）**。

##### 2.2.4.1 ① 瞬时状态

瞬时状态的实体就是一个**普通的 java 对象**，和**持久化上下文无关联**，**数据库中也没有数据与之对应**。

##### 2.2.4.2 ② 托管状态

- 使用 `EntityManager` 进行 **`find`** 或者 **`persist`** 操作返回的对象即处于**托管状态**，此时该对象**已经处于持久化上下文中**，因此**任何对于该实体的更新都会同步到数据库中**。

**原理（脏检查 / 快照机制）**：
> JPA 向**一级缓存**放入数据时，**同时复制一份数据放入快照**中；
> 当使用 **`commit()`** 方法提交事务时，同时会**清理一级缓存**，这时会使用**主键字段的值判断**一级缓存中的对象和快照中的对象**是否一致**：
> - 如果两个对象中的属性**发生变化**，则**执行 update 语句**，将缓存的内容同步到数据库，并**更新快照**；
> - 如果**一致**，则**不执行 update 语句**。
>
> **快照的作用就是确保一级缓存中的数据和数据库中的数据一致。**

##### 2.2.4.3 ③ 游离状态

当**事务提交后**，处于托管状态的对象就转变为了**游离状态**。此时该对象**已经不处于持久化上下文中**，因此**任何对于该对象的修改都不会同步到数据库中**。

##### 2.2.4.4 ④ 删除状态

当调用 `EntityManager` 对实体进行 **`remove`（原文写作 delete）** 后，该实体对象就处于**删除状态**。**其本质也就是一个瞬时状态的对象**。

**Eg（原文示例的结论）**：
> **我们并没有调用 `merge` 方法去更新 `User` 对象，为什么会发送 update 语句呢？**
> 根据上面的生命周期显示，**对象在托管状态下，进行的任何修改会同步持久化**（脏检查自动触发 update）。

> [!info] 四状态转换图（文字版）
> ```
> new/瞬时 --persist()--> 托管 --commit()/close()--> 游离
>                          |                            |
>                          |--remove()--> 删除           |--merge()--> 托管
> 游离/瞬时 <---------------------- GC --------------------------------
> ```
> 关键：**游离 → 托管 只能靠 `merge()`；托管态的自动 update 靠「快照比对」，不需要显式调用任何 save 方法。**

> [!question] 自测
> 为什么「查询 → 改属性 → 不调用任何 save」也能更新数据库？如果要避免这种隐式 update，该怎么做？
> 提示：快照比对；只读场景用 `em.detach()` / `clear()`，或把事务设为只读。

#### 2.2.5 6. 对象关系

##### 2.2.5.1 6.1 多对一关联关系

1. 两个实体类 **`User` 和 `Order`**，**一个 `User` 可以有多个 `Order`，一个 `Order` 只能有一个 `User`**。使用 **`@ManyToOne`** 注解映射多对一关联关系（`Order` 类部分定义）。
2. **测试（插入）**：插入 `user` 后会返回 id（也就是关联的列），然后 `order` 使用该值作为主键（外键）。
3. **如果插入顺序颠倒，先插入 order，再插入 user**：
   - `order` 的 `USER_ID` 字段会**先为空**，在插入 `user` 之后，**再进行 `update order` 表的操作**。
   - 因此，在**多对一映射关系**的情况下，**建议先插入「一」的对象（user），再插入「多」的对象（order）**，减少 sql 语句可以提高效率。
4. **关联关系的查询**：**查询 order 会自动查询 user**。
   - 在 **`@ManyToOne` 注解后面加上 `fetch` 属性**来修改加载策略。
   - **使用懒加载，你会发现 JPA 先单表查询 `Order`，然后打印 order 信息；然后要打印 user 时，它才又执行了一次查询语句去查询 user**。也就是，**如果你没有使用到 user，它就不会查询 user**。
5. **删除**。
6. **更新**。

> [!note] `@ManyToOne` 的默认 fetch 是 `EAGER`
> 这与 `@OneToMany` 默认 `LAZY` 正好相反。所以多对一关系**必须显式检查 fetch**，否则查询一个订单列表会顺带拉出 N 个用户（N+1 问题的另一半）。

> [!warning] 原文笔误
> 本节出现了**两个「③」**（插入顺序 ③ 与关联关系查询 ③），编号重复，按原文保留。

##### 2.2.5.2 6.2 一对多关联关系

1. `User` 类部分定义：其中 **`@JoinColumn` 是其关联的表 `Order` 的字段**。
2. **插入**：**无论如何调换插入顺序，结果都一样，和 `@ManyToOne` 不一样**。
3. **查询**。
4. **删除**：
   - **这样删除在多对一的时候会抛出外键约束异常，但是一对多可以**。
   - 上述方法删除后，其 **`Order` 字段的 `USER_ID` 置为空，但是数据仍然存在**。
   - **这种方式不是我们想要的**，可使用 **`cascade` 属性**改为**级联删除**（`CascadeType.REMOVE` / `orphanRemoval = true`）。

> [!warning] 删除行为的本质差异
> | 场景 | 删除「一」方时的行为 |
> |---|---|
> | **多对一**（从 Order 侧删） | 直接删 Order，**无外键冲突** |
> | **一对多**（从 User 侧删） | 默认先 `UPDATE order SET user_id = NULL`，**再删 User**——这就是「置空残留」的来源 |
> | **一对多 + `cascade = REMOVE`** | 级联删除子表记录 |
> | **`orphanRemoval = true`** | 从集合中移除即删除该行（父子强绑定） |

##### 2.2.5.3 6.3 双向一对多关联关系

1. 对于 `user` 类有（`@OneToMany` + 集合）；对于 `customer`（原文如此，应为 order）类有（`@ManyToOne`）。
2. **插入**：**既要把 user 放到 order 中，也要把 order 加到 user 中**（双向都要设，否则外键可能为空）。
   - **此时会有两次 `update order` 类的 `user_id` 的 SQL 执行**；如果先插入 user，再插入 order，会有**四次 update**。
   - 要怎么解决执行多余的 update 语句呢？在这种一对多的情况下，我们可以**指明由「一」的一方来维护关联关系**（原文表述如此，实际是交给**多的一方**维护，见下方修正说明）：在 `User` 实体类中。
   - **使用了 `mappedBy` 之后，就不能使用 `@JoinColumn` 注解，否则抛异常**。
   - **再次执行插入操作，一个 update 都不存在了**。

> [!warning] 原文自相矛盾（重要）
> 本节 ② 处写的是「**要使用 `mappedBy` 指明由『多』的一方（`Order`）中的 `user` 来维护关联关系**」，而 ① 处写的是「**指明由『一』的一方来维护关联关系**」。
> **正确结论是后者（②）**：`mappedBy` 用在「一」方的 `@OneToMany` 上，**把维护权交给「多」方（拥有外键的一方）**，这样才不会产生多余的 `update`。
> 本笔记保留两处原文并在此标注：**以 ② 为准**。

3. **在一对多和多对一的情况下，插入操作要先插入「一」的对象，再插入「多」的对象**，这样可以减少 sql 语句。如果是双向的，**要使用 `mappedBy` 指明由「多」的一方（`Order`）中的 `user` 来维护关联关系**。
4. **查询**：
   - **会抛出异常**，这是因为我的 **`User` 类和 `Order` 类都重写了 `toString()` 方法**。
   - **打印一个对象其实就是调用它的 `toString()` 方法。而 `User` 中有 `orders`，`Order` 中有 `user`，互相调来调去，导致无限死循环下去，因此出现了栈溢出的异常**（`StackOverflowError`）。

> [!warning] 双向关联的 `toString` 死循环
> 这是**双向关系最常见的运行时崩溃**：`toString()` / `hashCode()` / `equals()` / **JSON 序列化**只要同时包含双向两端就会无限递归。
> 修法：① `toString` 只包含一端；② JSON 侧用 `@JsonManagedReference` / `@JsonBackReference`（见 1.8.4.3.5）；③ 用 DTO 切断关联。

##### 2.2.5.4 6.4 双向一对一关联关系

> 一个部门有一个经理，一个经理管一个部门。

1. `Department` 类：不但在 `manager` 属性上设置了 **`@OneToOne`** 注解，同时也加入了 **`@JoinColumn`** 去配置 `Department` 表中的外键列 **`manager_id`**。
2. 在另一个实体类 `Manager` 上**没有 `@JoinColumn`**——**该注解只配置在拥有外键的实体的属性上**。
3. **插入**：**先插入不维护关系的一方（即没有外键的一方），即 `manager`**。
4. **查询**：
   - **查询维护关联关系的一方（有外键的一方），执行了两次 SQL**，既查询了 `department`，也查询了 `manager`。
   - 但我们此时只想要 `department`，不想要 `manager`。**可以用 `fetch` 更改为懒加载策略**。
   - **查询不维护关联关系的一方（没有外键的一方）**：**运行发现，查询 `manager` 时，一定会去查 `department`，即使使用 `fetch` 改为懒加载策略，结果也是一样的。**

> [!warning] 一对一「懒加载失效」陷阱
> 被关联方（**没有外键**的一方，`Manager`）**无法延迟加载**——因为要先查 `department` 表才知道 `manager_id`，JPA 无法在不查询的情况下构造代理。
> 表现为：**`@OneToOne(fetch = LAZY)` 在被控方无效**，仍发出两条 SQL。
> 解决：① 改成 `@ManyToOne`（唯一能真正 LAZY 的）；② 字节码增强（`hibernate.bytecode.provider = bytebuddy`）；③ 用 `@MapsId` 共享主键（见下）。

5. **假设另一种关系，使用 `address` 的主键列 `user_id` 同时作为关联 `users` 表的外键**：
   - 使用 **`@MapsId`** 在 `Address` 实体上的 `user_id` 列上，表示**使用 `user_id` 列同时作为 `address` 的主键和外键**。
6. **Using a Join Table**：
   - 假设 `Employee` 和 `Workstation` 这种 OneToOne 关系是**可选的**，即有时候 `Employee` 不必关联一个 `Workstation`。
   - 那么在种情况下，**上述几种方式有可能导致外键列为 `null`**。
   - 但是**用如下方式（join table），就不会出现 `null` 的情况**（`@JoinTable`）。

##### 2.2.5.5 6.5 双向多对多

1. 假设两方都和对方多个实例相关，则是**双向多对多**。例如，**学生和课程**。
2. 在 DB 中，可使用如下结构维护多对多关系：**`Course_like` 被称为 join table**，在其中**外键的组合将是其复合主键**。
3. **实体定义**。
4. **在 owner side 定义关联关系**，这里在 `Student` 中定义：
   - **`joinColumns`** 属性联系 **owner side** 的关系；
   - **`inverseJoinColumn`** 表示**另一个 side**。
   - 在 **target side，只需要提供关联的 owner side 上的属性名即可**（即 `mappedBy`）。

```java
// owner side
@ManyToMany
@JoinTable(name = "course_like",
           joinColumns = @JoinColumn(name = "student_id"),
           inverseJoinColumns = @JoinColumn(name = "course_id"))
private Set<Course> likedCourses;

// target side
@ManyToMany(mappedBy = "likedCourses")
private Set<Student> likes;
```

##### 2.2.5.6 6.6 `@JoinColumn` 和 `mappedBy` 的区别

1. 在一个**双向关系**中，通常需要定义如下两部分：
   - **自身：the owning side**
   - **反向参考：inverse or the referencing side**
2. 假设如下实体关系，**one-to-many，`employee_id` 是外键**。
3. 在一个 **One-to-Many / Many-to-One 关系中，owning side 总是被定义在多（'Many'）的关系的一边**，它**总是定义在拥有外键的一边**。
   - **Owning side 就是用 `@JoinColumn` 来定义**，因此 `Email` 实体的定义如下：
   - **`@JoinColumn(name = "employee_id")`** 表示 **`Email` 实体有一个名称为 `employee_id` 的外键，引用主键属性值是 `id` 的 `Employee` 实体**。
4. 除了定义 owning side，还需要定义 **inverse or the referencing side**，它用于**映射到 owning side**：
   - 使用 **`@OneToMany` 的 `mappedBy` 属性**定义 inverse side；
   - **`mappedBy` 的值是在 owning side 的关联映射属性的名称**（即 `Employee employee` 这个字段名）。

> [!info] 判定口诀
> | 概念 | 谁 | 注解 | 是否产生外键/中间表 |
> |---|---|---|---|
> | **owning side** | 拥有外键的一方（**多的一方**） | **`@JoinColumn`** / `@JoinTable` | ✅ 是 |
> | **inverse side** | 被映射的一方（**一的一方**） | **`mappedBy`** | ❌ 否（不维护） |
>
> **反例后果**：两边都写 `@JoinColumn` → 生成**两个外键列**，`mappedBy` 与 `@JoinColumn` **同时写在同一处 → 抛异常**。
> **只写 `mappedBy` 一侧而不写 owning side** → 数据库中**根本没有外键列**，「关系没生效」的经典原因。

#### 2.2.6 JPQL

##### 2.2.6.1 7.1 `Query` 接口

| 方法 | 说明 |
|---|---|
| **`int executeUpdate()`** | 用于执行 **update 或 delete** 语句 |
| **`List getResultList()`** | 用于执行 **select** 语句并**返回结果集实体列表** |
| **`Object getSingleResult()`** | 用于执行**只返回单个结果实体**的 select 语句 |
| **`Query setFirstResult(int startPosition)`** | 用于设置**从哪个实体记录开始**返回查询结果 |
| **`Query setMaxResults(int maxResult)`** | 用于设置**返回结果实体的最大数**。**与 `setFirstResult` 结合使用可实现分页查询** |
| **`Query setFlushMode(FlushModeType flushMode)`** | 设置查询对象的 Flush 模式。参数可以取 2 个枚举值：**`FlushModeType.AUTO` 为自动更新数据库记录**；**`FlushModeType.COMMIT` 为直到提交事务时才更新数据库记录** |
| **`setHint(String hintName, Object value)`** | 设置与查询对象相关的**特定供应商参数或提示信息**。参数名及其取值需要参考特定 JPA 实现库提供商的文档。**如果第二个参数无效将抛出 `IllegalArgumentException` 异常** |
| **`setParameter(int position, Object value)`** | 为查询语句的**指定位置参数**赋值。`position` 指定参数序号，`value` 为赋给参数的值 |
| **`setParameter(int position, Date d, TemporalType type)`** | 为查询语句的指定位置参数赋 `Date` 值。`temporalType` 取 `TemporalType` 的枚举常量，包括 **`DATE`、`TIME` 及 `TIMESTAMP`** 三个，用于将 Java 的 `Date` 型值临时转换为数据库支持的日期时间类型（`java.sql.Date`、`java.sql.Time` 及 `java.sql.Timestamp`） |
| **`setParameter(int position, Calendar c, TemporalType type)`** | 为查询语句的指定位置参数赋 `Calendar` 值。`position` 指定参数序号，`value` 为赋给参数的值，`temporalType` 的含义及取舍同前 |
| **`setParameter(String name, Object value)`** | 为查询语句的**指定名称参数**赋值 |
| **`setParameter(String name, Date d, TemporalType type)`** | 为查询语句的指定名称参数赋 `Date` 值。用法同前 |
| **`setParameter(String name, Calendar c, TemporalType type)`** | 为查询语句的指定名称参数设置 `Calendar` 值。`name` 为参数名，其它同前。**该方法调用时如果参数位置或参数名不正确，或者所赋的参数值类型不匹配，将抛出 `IllegalArgumentException` 异常** |

**② 注意：在 JPQL 中，如果是查询结果是对象，那么 `from` 关键字后面跟类名；如果查询结果是一个字段，那么要使用表名。**

例如（`User` 类对应 `t_user` 表）：
- 查询**对象**：`from User where id = ?`
- 查询**某个字段**：`select u.NAME from t_user where u.ID = ?`

> [!warning] 「类名 vs 表名」是 JPQL 最容易写错的一点
> - `from User where ...` —— **`User` 是实体类名（区分大小写），不是表名**。
> - 查单个字段时原文示例用了**表名 + 大写列名**（`t_user` / `u.NAME`）——这是**原生 SQL 风格**，严格来说应写作 `select u.name from User u where u.id = ?1`。
> 本笔记按原文记录，并提示：**写 JPQL 一律用实体名和属性名，别用表名列名**，否则就是 native query 了。

##### 2.2.6.2 7.2 `createQuery`

默认情况下，**如果只查询部分属性，则返回 `Object[]` 类型的结果，或者 `Object[]` 类型的 `List`**；**如果希望返回的是对象，可以这样写**（在 JPQL 中使用**构造器表达式**）：

```java
em.createQuery("select new com.example.UserDTO(u.id, u.name) from User u", UserDTO.class)
```

##### 2.2.6.3 7.3 `createNamedQuery`

适用于**实体类前使用 `@NamedQuery` 标记的查询语句**。

```java
@NamedQuery(name = "User.findByName", query = "select u from User u where u.name = :name")
```

##### 2.2.6.4 7.4 `createNativeQuery`

适用于**本地 SQL**。

- **Native Query 返回的是一个 `List<Object[]>` 或者 `List<Object>`**：**前者是对应多个列，后者是一个列**。
- 可以用如下方法转换 `query.getResultList()` 的具体类型。
- **另一种转换类型的方式是使用 `@SqlResultSetMapping`**，它用于**实体类上的注解**，表示**如何将实体类上的属性和结果集映射**（见 2.2.3.1.9）。
- 如下方法执行查询；测试。

##### 2.2.6.5 7.5 JPA Criteria

1. **Spring Data repository 很简单**，定义类似如下接口就可实现查询。但**如果查询条件增长，方法会越来越多，希望能动态组装条件**。
2. 有几种方式：**JPA Criteria**、**Spring Data JPA Specification**、**Spring Data JPA Query DSL**。
3. 这里介绍 **JPA Criteria**。

**这个代码的问题是**：
- ① 由于**每次要先建立 `CriteriaBuilder`、`CriteriaQuery`、`Root`**，所以导致**查询条件的重用和扩展性不是很好**。
- ② **程序可读性一般，并不能一目了然知道程序在干嘛**。

##### 2.2.6.6 7.6 Spring Data JPA Specifications

由 7.5 可知，**JPA Criteria 并不能很好解决扩展性问题，会有各种模板代码**。此时使用 **Spring Data JPA Specifications**。

1. **User Entity**
2. **Filter Using Specification**：创建一个 **`UserSpecification` 实现了 `Specification` 接口**，该接口是 **Spring JPA Data 中用于构建查询的接口**。该类包含基本的查询约束条件。
3. **The `UserRepository`**：**`JpaSpecificationExecutor`** 用于**构建复杂查询**，它的方法的参数基本都是 `Specification` 类型。
4. **Test the Search Queries**：**`where` / `and` 用于联合 Specifications**。
5. **Combine Specifications**：自定义 **`UserSpecificationsBuilder`** 去创建**链式 API** 用于联合 `Specification`。

```java
public interface UserRepository
        extends JpaRepository<User, Long>, JpaSpecificationExecutor<User> {}

// 组合
repository.findAll(where(hasName("tom")).and(hasAgeGreaterThan(18)));
```

##### 2.2.6.7 7.7 Spring Data JPA and Querydsl

1. 在 7.6 中实现 Specifications 还是有些复杂，因此使用 **Spring Data JPA and Querydsl**。一个叫 **Querydsl** 的开源项目也提供了类似的解决方案，但是实现有所不同，**提供了更友好的 API**，而且**不仅支持 JPA，还支持 hibernate、JDO、Lucene、JDBC 甚至是原始集合的查询**。
2. **Querydsl Configuration**。
3. 在 **Spring 环境**下，我们可以通过**两种风格**来使用 QueryDSL：
   - ① 一种是使用 **`JPAQueryFactory`** 的**原生 QueryDSL 风格**；
   - ② 另一种是基于 Spring Data 提供的 **`QueryDslPredicateExecutor<T>`** 的 **Spring-data 风格**。
   - **使用 `QueryDslPredicateExecutor<T>` 可以简化一些代码，使得查询更加优雅**；而 **`JPAQueryFactory` 的优势则体现在其功能的强大**，**支持更复杂的查询业务**，**甚至可以用来进行更新和删除操作**。

**4. `JPAQueryFactory`**
- ① **装配**（注入 `EntityManager`，构造 `new JPAQueryFactory(em)`）。
- ② **对实体类执行 maven annotation process 插件**，会生成 **`Qxxx`（xxx 为实体类名）的类**，之后的操作基于 `Qxxx` 执行。
- ③ **更新 / 删除**。
- ④ **查询**：`select()` 和 `fetch()` 的几种常用写法；`where` 子句查询条件的几种常用写法。
- 如果你觉得上面的写法不够优雅，我们可以使用 QueryDSL 提供的 **`BooleanBuilder`** 来进行查询条件管理；使用 `BooleanBuilder`，更复杂的查询关系。
- **多表查询**、**使用子查询**、**排序**。

**5. `QueryDslPredicateExecutor`**
- ① 我们通常使用 **Repository 来继承 `QueryDslPredicateExecutor<T>` 接口**，通过注入 Repository 来使用。
- 简单查询。
- **`QueryDslPredicateExecutor<T>` 接口提供了 `findOne()`、`findAll()`、`count()`、`exists()` 四个方法来支持查询**。
- **`findAll`** 是从数据库中查出匹配的所有数据，提供了以下几个重载方法：

| 重载 | 说明 |
|---|---|
| **`findAll(Predicate predicate)`** | **不带排序** |
| **`findAll(OrderSpecifier<?>... orders)`** | **只带 QueryDSL 提供的 `OrderSpecifier` 方式实现排序而不带查询条件** |
| **`findAll(Predicate predicate, OrderSpecifier<?>... orders)`** | **既有条件又有排序** |
| **`findAll(Predicate predicate, Sort sort)`** | 条件 + Spring 的 `Sort` |

> [!info] 动态查询三方案选型
> | 方案 | 优点 | 缺点 | 适合 |
> |---|---|---|---|
> | **JPA Criteria** | 标准 API，无额外依赖 | 模板代码多，**可读性差**（原文明确批评） | 不想引第三方库 |
> | **Specification** | 与 Spring Data 无缝，**可组合**（`and`/`or`/`where`） | 复杂查询仍啰嗦 | **大多数项目的默认选择** |
> | **Querydsl** | **编译期类型安全**（生成 `Qxxx`），支持更新/删除/子查询 | 需要 **APT 生成 Q 类**，引入额外依赖 | 复杂动态查询、报表 |

#### 2.2.7 8. JPA Join Types

##### 2.2.7.1 2. Sample Data Model

（`Employee` / `Department` / `Phone` 等示例模型。）

##### 2.2.7.2 3. Inner Joins

###### 2.2.7.2.1 3.1 Implicit Inner Join with Single-Valued Association Navigation

由于 **`Employee` 和 `Department` 有一个 `@ManyToOne` 的关系**，因此**查询 `Employee` 中的 `Department` 会隐式有一个 `employee` 表和 `department` 表的 inner join**。

###### 2.2.7.2.2 3.2 Explicit Inner Join with Single-Valued Association

Sql 语句中有 `join`，**和上述隐式的结果一样**。

**那么什么时候需要显示的 join？**
- 首先，**JPA 只有在指定路径表达式的时候才会创建一个隐式 inner join**，如 **`select e.department from Employee e`**；
- 而如果是这样 **`select d from Employee ...`**，那么**此时使用显示 inner join**。

###### 2.2.7.2.3 3.3 Explicit Inner Join with Collection-Valued Associations

由于 **`Employee` 和 `Phones` 是 `@OneToMany` 关系**，即 `Phones` 在 `Employee` 中**是集合**：
- **类型必须是集合，如果换成 `Phone.class`，就会报错**。因为**隐式 join 使用的路径表达式不支持集合**。
- 因此可以使用**显示的 inner join**。

##### 2.2.7.3 4. Outer Join

**JPA 不支持隐式的 Right join**（原文写作 `Righter join`，属笔误）。

##### 2.2.7.4 5. Joins in the WHERE Clause

- **5.1 With a Condition**
- **5.2 Without a Condition（Cartesian Product）**：**笛卡尔积**

##### 2.2.7.5 7. Fetch Joins

以下两个 query 的区别：

| JPQL | 结果 |
|---|---|
| **`From Department d JOIN d.employee e`** | **前者只是返回 `Department` 实体** |
| **`From Department d JOIN FETCH d.employee e`** | **后者会返回 `Department` 和相关的 `Employee`** |

这是因为在 **`@OneToMany` 这个 mapping 上设置了 `FetchType.EAGER`（默认值）**，**使用 `join fetch` 会返回 `Department` 相关联的实体**。

> [!warning] 原文笔误 & 语义澄清
> - 原文写作 `Righter join`，正确为 **Right join**。
> - 原文说 `@OneToMany` 默认 `FetchType.EAGER`——**这与 JPA 规范相反**：规范中 `@OneToMany` 默认 **LAZY**，`@ManyToOne` 默认 EAGER。
> 本笔记保留原文表述并在此标注：**以 JPA 规范为准（`@OneToMany` 默认 LAZY）**，示例之所以「只返回 Department」正是因为懒加载未触发，加 `JOIN FETCH` 才一次性拉出关联集合。

> [!question] 自测
> `JOIN` 与 `JOIN FETCH` 的核心区别是什么？为什么 `JOIN FETCH` 能解决 N+1？它有什么副作用？（提示：结果集行数膨胀，与 `setMaxResults` 分页冲突 → 分页 + fetch join 会导致内存分页 / 结果截断）

#### 2.2.8 9. `TransactionRequiredException`

1. **该异常出现在当尝试执行一个修改数据库的操作但是没有设置事务时**。
2. **正确做法，将数据库操作包含在事务中**。如果在 **Spring Boot 环境**中，可以通过 **`@Transactional`** 实现。
3. **Transaction Support in Spring**
   - ① 如果**需要更细粒度的事务控制**，可使用 Spring 的 **`TransactionTemplate`**。**它允许继续执行的代码之前立刻触发事务**。
   - ② 假设如下方法并且给该方法加入 `@Transactional`，**由于是一个事务，可能导致在 update 出错但是 `sendEmail()` 仍然执行**（原文表述如此，实际语义是：非事务性副作用已发出，无法随回滚撤销）。
   - ③ 为了避免上述情况，可使用（把邮件等非事务操作移出事务边界 / 事务提交后再发的机制）。

> [!warning] 事务里不要放不可回滚的副作用
> `sendEmail()`、调用第三方接口、写消息队列——这些**不会随事务回滚**。
> 一旦事务失败，就出现「数据库没改但邮件已发」的**不一致**。
> 正解：① 用 `TransactionSynchronizationManager.registerSynchronization` 在 **`afterCommit`** 回调里发；
> ② 或发到**本地消息表 / 事务消息**，由下游消费。参见 [[Spring Web]] 与 [[Spring Batch]] 的事务边界讨论。

#### 2.2.9 10. JPA 效率优化（`EntityGraph`）

##### 2.2.9.1 1. n+1 问题

- 当我们使用 JPA 提供给我们的 **`find`** 方法时，**如果查询出来的对象关联着另外 10 个对象，那么 JPA 将会发送 1+10 次查询**（这个对象本身要查询一次，然后每个关联对象再查询一次）。
- **此时如果有 100 个用户正同时发送请求，这个时候就会产生 1100 次查询**，这将会大大增加服务器的开销，因此我们要避免这个问题。

##### 2.2.9.2 2. Fetch Join

在 JPA 中，我们可以使用 **fetch join** 来获取我们需要加载的关联实体。

| | 说明 |
|---|---|
| **优点** | **它只需要一次查询**就能够获取到我们需要的**所有关联实体** |
| **缺点** | **不够灵活**：**选择不同的关联实体就要重写 JPQL 语句**，或者是用 Criteria API 来封装一个很好的接口；**当一个对象有很多关联实体的时候，要重写很多的 JPQL 语句**。**但如果在实际开发中，关联实体的组合数量较少的情况下是可以用的** |

##### 2.2.9.3 3. `NamedEntityGraph`

1. **它是 JPA 2.1 新特性**，用于**设置懒加载需要加载的关联对象**，并且**支持多层关联**，比如 **`account.getRoles().get(0).getPages()`**，来获取一个账号的某个角色所能访问的页面。
2. Eg，三个实体（`Account` / `Role` / `Page`）。
3. **查询**：当查询如下属性时，**`findOneByUsername` 只执行一次 SQL 语句**。

```java
@NamedEntityGraph(
    name = "Account.pages",
    attributeNodes = {
        @NamedAttributeNode(value = "roles", subgraph = "pages")
    },
    subgraphs = {
        @NamedSubgraph(name = "pages", attributeNodes = @NamedAttributeNode("pages"))
    }
)
@Entity
public class Account { ... }
```

> [!info] N+1 三种解法对比
> | 方案 | 写法位置 | 灵活性 | 副作用 |
> |---|---|---|---|
> | **`JOIN FETCH`** | JPQL 里 | 差（换组合要重写 JPQL） | 行数膨胀，**与分页冲突** |
> | **`@NamedEntityGraph`** | 实体上声明，查询时按名字引用 | 中（预定义若干图） | 仍是 join，行数也会膨胀 |
> | **`@BatchSize` / 批量抓取** | 实体/集合上 | 好 | 变成 `IN (...)` 分批查询，**不膨胀行数**，可与分页共存 |
>
> 生产首选：**`@BatchSize`**（Hibernate）或 `default_batch_fetch_size`，分页查询尤其如此。

#### 2.2.10 11. JPA Attribute Converters

- 假设有实体类（含 `PersonName` 属性）。
- **创建一个 converter 将 `PersonName` 属性转换为数据库对应的列**。
- 需要通过 **`@Converter`** 注解，并且**实现 `AttributeConverter` 接口**（原文写作 `AtrributeConveter`，属笔误）。
- **它将 `PersonName` 的两个属性通过 `,` 拼接为一个字符串**对应数据库的列。

```java
@Converter
public class PersonNameConverter
        implements AttributeConverter<PersonName, String> {
    @Override
    public String convertToDatabaseColumn(PersonName attribute) {
        return attribute == null ? null : attribute.getFirst() + "," + attribute.getLast();
    }
    @Override
    public PersonName convertToEntityAttribute(String dbData) {
        if (dbData == null) return null;
        String[] p = dbData.split(",");
        return new PersonName(p[0], p[1]);
    }
}
```

> [!warning] Converter 的查询代价
> 用「逗号拼接」存一列后，**SQL 层无法按 first/last 单独查询或建索引**，只能全表扫描后过滤。
> 需要检索的字段**不要用 Converter 合并**，改用 `@Embedded`（见 2.2.3.1.6）拆成多列。
> 另：`@Converter(autoApply = true)` 会对该类型**全局生效**，慎用。

#### 2.2.11 12. A Simple Tagging Implementation with JPA

1. **标签（tagging）模式是一个标准设计模式**，用**描述性的关键字**对多项内容进行**标记、分类和组织**。

##### 2.2.11.1 2. Adding Tags

- 在实体类中实现一个**直接的标签：`List<String>`**。使用该类型的域作为标签。
- **`@ElementCollection`** 定义**基本类型或可嵌入类的实例的集合**，它会**创建一个表叫做 `STUDENT_TAGS`** 让我们的 query 更加健壮。**Entity 和该表的关系是 one-to-many**。
- **如果不加 `@ElementCollection` 注解，它会被存储为一个 blob 格式**。

##### 2.2.11.2 3. Building Queries

- **3.1 Searching Tags**：因为 **tags 存储在另一个表中，我们需要和当前实体表做 join**。
- **3.2 Filtering A Query**：和上述 searching tags 相近，它可以**过滤在实体上的 query**。

> [!note] `@ElementCollection` vs `@OneToMany`
> | 维度 | `@ElementCollection` | `@OneToMany` |
> |---|---|---|
> | 元素 | **基本类型 / `@Embeddable`** | **实体** |
> | 元素有无主键 | **无** | 有 |
> | 生命周期 | **随父实体强绑定**（父删子删） | 需 `cascade` / `orphanRemoval` |
> | 单独查询元素 | 不支持（无独立身份） | 支持 |
>
> 标签、电话号码、地址列表这类「值对象集合」用 `@ElementCollection` 最自然。

#### 2.2.12 13. JPA 2.0 锁机制

1. **JPA 在其数据访问引擎中内置了乐观锁实现**。如果**不用考虑外部系统对数据库的更新操作**，利用 JPA 提供的**透明化乐观锁**实现，将大大提升我们的生产力。
   - **JPA 为了保证 Update 过程中对象不会被外界修改，会在 `save` 方法实现中自动为目标对象加上 `WRITE` 锁**。
2. **`@Version` 注解，可以实现乐观锁功能**。
3. **锁模式**：JPA 提供我们**两种不同的乐观锁模式（以及两个别名）**：
   - **`OPTIMISTIC` / `READ`** —— **所有包含版本属性的实体获得乐观读锁**
   - **`OPTIMISTIC_FORCE_INCREMENT` / `WRITE`** —— **与 `OPTIMISTIC` 一样获得锁并自动增加版本属性的值**

   - ① **`OPTIMISTIC` 以及 `READ` 锁，两者是同义词**。但 **JPA 规范建议我们在新应用中使用 `OPTIMISTIC`**。
     - 每当我们请求 `OPTIMISTIC` 模式时，**总是在事务提交时进行版本检查**，这样确保**乐观锁可重复读**的实现。
     - 它确保在下面情况下**任何事务不能提交**：
       - **已经更新或删除但未提交**
       - **已经同时成功地更新或删除**
   - ② **`OPTIMISTIC_INCREMENT`**（即 `OPTIMISTIC_FORCE_INCREMENT`）**和 `WRITE` 也是同义词，但是前者更可取**。
     - `OPTIMISTIC_INCREMENT` **必须满足与 `OPTIMISTIC` 模式相同的条件**。
     - 然而，**它并没有明确规定是否应该立即完成，或者是否应该推迟到提交或刷新**。
     - **总是累加实体版本（即使此时实体并没有改变）并在事务提交时进行版本检查**，这样确保乐观锁可重复读的实现。

4. **JPA 的锁类型（`LockModeType`）**

| 锁类型 | 类别 | 说明 |
|---|---|---|
| **① `LockModeType.OPTIMISTIC`** | 乐观锁定 | **乐观锁定，默认的锁类型** |
| **② `LockModeType.OPTIMISTIC_FORCE_INCREMENT`** | 乐观锁定 | **用另一个实体来锁住对当前实体的引用，就需要使用它**。**提交事务时，即使实体的状态在事务中没有更改，实体的版本列也会递增** |
| **③ `LockModeType.PESSIMISTIC_READ`** | 悲观锁定 | **只要事务读实体，实体管理器就锁定实体，直到事务完成锁才会解开**；当你想使用**重复读语义**查询数据时使用这种锁模式（换句话说就是，**当你想确保数据在连续读期间不被修改**）。**这种锁模式不会阻碍其它事务读取数据** |
| **④ `LockModeType.PESSIMISTIC_WRITE`** | 悲观锁定 | **只要事务更新实体，实体管理器就会锁定实体**；**这种锁模式强制尝试修改实体数据的事务串行化**；**当多个并发更新事务出现更新失败几率较高时使用这种锁模式** |
| **⑤ `LockModeType.PESSIMISTIC_FORCE_INCREMENT`** | 悲观锁定 | **当事务读实体时，实体管理器就锁定实体**；**当事务结束时会增加实体的版本属性，即使实体没有修改** |

> [!abstract] `OPTIMISTIC_FORCE_INCREMENT` 的经典场景（原文 Book / Shelf 例子）
> 假设我们有两个实体「**书（Book）**」和「**书架（Shelf）**」。
> - 我们可以将**书添加到书架中，但是书不持有对其书架的引用**。
> - 我们需要对**所有移动书到其他书架的动作加锁**，以避免**一本书被放在 2 个书架上**。
> - **为了锁住这个动作，光锁住当前的书架实体是不够的**，因为书可能还没有放到某个书架上；**锁住所有书架也不合理**，因为他们在不同的事务中可能都是不同的。
> - **唯一合理的是锁住书实体本身**，即使在我们这个例子中**它并没有发生变化**（因为它并不持有其书架的引用）。
>
> 这就是 `OPTIMISTIC_FORCE_INCREMENT` 存在的意义：**强制递增「未被修改但逻辑上被牵连」的实体的版本号**，从而把并发动作串行化。

5. **使用乐观锁**
   - ① **对拥有版本属性实体，缺省情况下乐观锁是有效的**。
   - ② 也可**显示指定**（`em.find(Book.class, id, LockModeType.OPTIMISTIC_FORCE_INCREMENT)` 或 `@Lock` 注解）。

> [!warning] 乐观锁失败必须自己处理
> `@Version` 冲突时抛 **`OptimisticLockException`**（Spring 中常包装为 `ObjectOptimisticLockingFailureException`）。
> 开启二级缓存后**不能依赖事务保护并发数据**，**必须手工处理乐观锁失败**（见 2.2.3.3.2 原文提示）——通常是**重试**或**提示用户刷新**。
> 另外：`PESSIMISTIC_*` 依赖数据库 `SELECT ... FOR UPDATE`，**在非事务上下文中调用会抛异常**，且会占用行锁，**长事务会拖垮并发**。

### 2.3 Using servlets for request and response management（二，与 2.1 同名）

> [!warning] 语料重复标题
> 本段 H1 与 2.1 **完全同名**（`Using servlet for request and response management`），但内容不同：2.1 讲 `@PostConstruct`/`init`/`destroy`/`doGet`，本节讲 **`loadOnStartup` / `@WebInitParam` / 异步 Servlet**。本笔记**按原文顺序并列保留，不合并**。

#### 2.3.1 Pom

（引入 `javax.servlet-api`。）

#### 2.3.2 How to do it

1. **启动 servlet**（`@WebServlet(..., loadOnStartup = 1)`）。
2. **带初始化参数的 servlet**（`@WebInitParam`）。
3. **异步 Servlet**（`asyncSupported = true` + `request.startAsync()`）。

> [!warning] 原文编号笔误
> 语料此处出现了**两个「2、」**（`2、带初始化参数的servlet` 与 `2、异步Servlet`），按原文保留。

#### 2.3.3 How it works

1. **使用 load on startup**：当**需要在 server 启动时初始化 servlet**，就需要用到它。
   - 通常情况需要用它**加载一些缓存、启动一个后台线程**等等，即**那些在 server 启动时就需要 servlet 去做、但是不能等到 servlet 真实被调用的时候的事情**。
2. **`loadOnStartup` 用于定义启动顺序**：**如果定义为负数或者没定义，那么就使用默认顺序**（懒加载，首次请求时才初始化）。
3. **`init` 方法会在启动时调用**。
4. **初始化参数**：**`@WebInitParam` 定义**；**`ServletConfig` 方法可获取这些定义的参数**（`getInitParameter(name)`）。
5. **异步 servlet**：
   - **`asyncSupported`** 表示**启用异步**（`@WebServlet(asyncSupported = true)`）。
   - 使用 **`HttpServletRequest` 启动一个新的异步 context**（`request.startAsync()` 得到 `AsyncContext`）。
   - **启动异步处理**（`asyncContext.start(() -> {...})`）。
   - **返回异步响应**（在异步线程里 `asyncContext.getResponse().getWriter()...` 后 `asyncContext.complete()`）。

```java
@WebServlet(urlPatterns = "/async", asyncSupported = true)
public class AsyncServlet extends HttpServlet {
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) {
        AsyncContext ctx = req.startAsync();
        ctx.start(() -> {
            try {
                // ... 耗时操作
                ctx.getResponse().getWriter().write("done");
            } finally {
                ctx.complete();       // 必须 complete，否则请求挂起直到超时
            }
        });
    }
}
```

> [!warning] 异步 Servlet 的三个坑
> ① 忘记 **`asyncSupported = true`** → `startAsync()` 直接抛 `IllegalStateException`。
> ② 忘记 **`ctx.complete()`** → 请求**一直挂起到超时**，连接泄漏。
> ③ 异步线程里**不能再用 `req`/`resp` 的 `getParameter` 之外的大部分容器资源**；且 **Servlet 容器线程池不再被占用**，但**业务线程池要自己限流**，否则只是把压力转移了。

### 2.4 Domain protection with authentication

#### 2.4.1 Pom / How to do it

1. **在 `web.xml` 配置**。
2. **创建一个 servlet 去处理访问**。
3. **创建一个类用于定义认证策略**。
4. 如果使用 **J2EE 服务器**，可用如下 URL 去访问：

```
http://localhost:8080/ch05-authentication/UserAuthenticationServlet?name=user
```

如果将 URL 中 `user` 那么改变（改为其他用户名，则认证结果不同）。

#### 2.4.2 How it works

1. 在 **`web.xml`** 中，下面标签创建**安全约束认证**（`<security-constraint>`）。
2. **定义一个资源**（`<web-resource-collection>` + `<url-pattern>`）。
3. **认证策略**（`<auth-constraint>` / `<login-config>`）。
4. 在 **`UserAuthenticationServlet`** 中，如下注解定义了**这个 servlet 可以使用的角色**（`@ServletSecurity` / `@RolesAllowed`）。
5. **注入相关的 `SecurityContext`**。
6. 下面的代码会让 **J2EE 服务器**去根据**是自定义对接口 `HttpAuthenticationMechanism` 的实现 `CallerOnlyCredential`** 去做身份认证（呼应 1.10.2.2）。
7. **`CallerOnlyCredential` 中检查用户名是否为 `"user"`**：
   - **如果是，授权 `user` 有对 `role1` 和 `role2` 的访问权限**。
8. **一旦认证完成，回到 servlet**。

> [!info] 声明式（web.xml）与程序式（SecurityContext）的分工
> | 层次 | 机制 | 本节体现 |
> |---|---|---|
> | **声明式** | `web.xml` 的 `<security-constraint>` / `<login-config>` / `<auth-constraint>` | 步骤 1~3 |
> | **注解式** | `@ServletSecurity` / `@RolesAllowed` 标在 servlet 上 | 步骤 4 |
> | **程序式** | 注入 `SecurityContext`，调用 `authenticate()` / `isCallerInRole()` | 步骤 5~6 |
> | **自定义机制** | 实现 `HttpAuthenticationMechanism`（`CallerOnlyCredential`） | 步骤 6~7 |
>
> 四层可以叠加：容器先用 `web.xml` 做粗粒度拦截，再用自定义 mechanism 做细粒度判定。

### 2.5 Preparing your application to use a connection pool

#### 2.5.1 Pom / How to do it

1. **在 web server 控制台创建数据库连接池**（如 Tomcat 的 `<Resource>`、Payara/GlassFish 的 JDBC Connection Pool）。
2. **从连接池获取一个连接**（JNDI 查找 `DataSource` → `dataSource.getConnection()`）。

```java
Context ctx = new InitialContext();
DataSource ds = (DataSource) ctx.lookup("java:comp/env/jdbc/myDB");
try (Connection con = ds.getConnection()) { ... }   // close() 是归还，不是关闭
```

> [!warning] 连接池的两个铁律
> ① **`close()` = 归还，不是物理关闭**——所以必须 `try-with-resources`，否则连接泄漏、池被耗尽。
> ② **不要在应用里自建连接**——池由容器管理，应用只做 JNDI 查找，这样容器才能统一做监控、XA 和故障恢复。

### 2.6 Using messaging services for asynchronous communication

#### 2.6.1 Pom / How to do it

1. **创建 JMS 资源**（`ConnectionFactory` + `Destination`/`Queue`，在服务器控制台配置 JNDI 名）。
2. **创建一个 MDB（message driven bean）监听进入队列的 message，它代表 consumer**（`@MessageDriven` + 实现 `MessageListener` 的 `onMessage`）。
3. **Producer**（注入 `@Resource` 的 `ConnectionFactory` 与 `Queue`，用 `JMSContext` 发送消息）。
4. **创建 Servlet 访问 Producer**（HTTP 请求触发消息发送，实现请求与处理的解耦）。

> [!info] 为什么用 JMS / MDB
> | 维度 | 同步调用 | JMS + MDB |
> |---|---|---|
> | 耦合 | 调用方阻塞等待 | **异步解耦**，Producer 发完即返回 |
> | 削峰 | 无 | **队列缓冲**，消费者按自己的能力拉取 |
> | 可靠性 | 失败即失败 | **持久化 + 重试 + 事务会话** |
> | 典型用途 | 实时查询 | 下单后的通知、对账、慢处理 |

> [!warning] 原文编号笔误
> 本节的 `2、` 出现了**两次**（MDB 与 Producer 都标为 2），按原文保留。

## 复习检查清单

> [!tip] 使用方式
> 遮住答案自问自答；答不上来的回到对应小节编号。带 ⭐ 的是**面试/实战高频**。

### Bean Validation 2.0
1. JSR 380 是哪个规范的版本号？它要求 Java 几以上？⭐
2. 三个必需依赖分别是什么？缺少 EL（Expression Language）依赖会出现什么现象（编译期还是运行期）？⭐
3. `message` 属性在所有约束注解中的地位是什么？
4. 约束注解作用在 `List<@NotBlank String>` 上时，校验的是 List 本身还是元素？**List 为空时会校验吗**？⭐
5. `Optional<@Min(18) Integer>` 为空时会被校验吗？
6. 自定义 `ValueExtractor` 的三要素是什么（接口、`@ExtractedValue`、`@UnwrapByDefault` 各自作用）？
7. `ValueExtractor` 的 SPI 文件名与存放路径分别是什么？写错会怎样？
8. 跨参数约束为什么要加 `@SupportedValidationTarget(ValidationTarget.PARAMETERS)`？⭐
9. `@Valid` 级联能用在哪些位置（字段 / 参数 / 返回值）？
10. Spring 集成下方法校验的两个必要条件是什么？校验失败抛什么异常？基于 AOP 带来哪两条限制？⭐
11. `@NotBlank` 与 `@NotEmpty` 的 trim 语义和适用类型差异？

### CDI 2.0
12. `beans.xml` 必须放在哪个目录？空文件是否也需要？缺失会怎样？⭐
13. `@Default` 与 `@Alternative` 如何解决多实现歧义？`@Default` 是否需要显式书写？
14. `@Produces` 解决什么问题？容器如何找到生产方法？
15. 自定义 `@Qualifier` 的最小形态是什么？为什么 qualifier 必须有成员？
16. `@Observes` 与 `@ObservesAsync` 的区别？`@Priority` 的数值大小与优先级关系？
17. CDI Portable Extension 的 SPI 接口全限定名是什么？注册文件路径与文件名？⭐
18. 扩展为什么能在 container bootstrap 之前注册观察者方法？
19. 三个关键生命周期事件 `ProcessAnnotatedType` / `AfterBeanDiscovery` / `AfterDeploymentValidation` 各自用来做什么、先后顺序如何？⭐
20. 如何让第三方类（Flyway）变成 CDI bean？如何让 `DataSource` 可注入（用到哪个注解类）？

### JAX-RS 2.1
21. 4 种 REST 服务类型的判定条件（Application 子类 / Servlet 子类 / `@ApplicationPath`）与 `web.xml` 需求？⭐
22. Servlet 2 与 Servlet 3 在类型一配置上的差异？哪个 Jersey 包不支持自动扫描？
23. `ResourceConfig().packages("com.example")` 做了什么？Grizzly 的定位是什么？
24. GET / PUT / DELETE 的幂等性与安全性？为什么「创建」通常应是 POST 而非 PUT？唯一例外是什么？⭐
25. 为什么不要给 API 起 `syncXxx` 这种 RPC 风格名字？ROA 下应如何命名？
26. `@Path` 动态变量的格式是什么？路径区间正则解决了什么问题？⭐
27. `@FormParam` 对应的 Content-Type 是什么？`@Encoded` 的作用？
28. 4 种返回类型各自对应的 HTTP 状态码？
29. `WebApplicationException` 的 3 个子类及对应状态码？
30. `ExceptionMapper` 配合哪个注解生效？它解决了什么问题？
31. `@Produces` 质量因素取值范围、默认值、相等时谁优先？`@Consumes` 匹配不到返回什么状态码？415 与 406 的区别？⭐
32. `MessageBodyReader` / `MessageBodyWriter` / `MessageBodyWorkers` / `ContextResolver` 各自的职责与注册方式？
33. **13 步请求流程**：能按顺序说出每个扩展点在哪一侧、是什么接口吗？⭐⭐
34. 4 个过滤器的顺序？`ContainerRequestFilter` 默认前处理还是后处理？如何改为前处理？⭐
35. `@Priority(Priorities.AUTHENTICATION)` 的用途？为什么鉴权过滤器必须 `@PreMatching`？
36. 拦截器与过滤器的两个形式差异？`aroundReadFrom` / `aroundWriteTo` 属于哪个接口？
37. 名称绑定（`@NameBinding`）的三个落点？少一处会怎样？动态绑定 `DynamicFeature` 与之区别？⭐
38. `Client` 为什么是重量级对象？不关闭会怎样？`WebTarget` 的方法链是什么模式、有什么坑？⭐

### SSE / JSON / Servlet 4.0
39. SSE 三件套 `Sse` / `SseBroadcaster` / `SseEventSink` 各自作用与获取方式？广播前必须先做什么？⭐
40. JSON-P 中 `Json.createReader()` 得到什么类型？`JsonWriterFactory` 相比 `Json.createWriter()` 的优势？
41. JSON Pointer 是什么？没有它要怎么做？
42. JSON-B 的参考实现叫什么？默认映射依据是什么？`LOWER_CASE_WITH_UNDERSCORES` 与 `REVERSE` 分别做什么？
43. FastJSON 反序列化对构造函数的要求？不满足抛什么异常？`serialize=false` 与 `deserialize=false` 的分工？⭐
44. `ContextValueFilter` 适合什么场景？
45. Jackson 解析 JSON 的三种形式？`readTree` 内部用什么解析？
46. 三个最常配置的 Feature 及其默认值？`FAIL_ON_UNKNOWN_PROPERTIES` 默认是什么？⭐
47. Jackson 序列化注解 / 反序列化注解 / 通用注解各有哪些（能默写出这张表）？⭐
48. `@JsonValue` 与 `@JsonRootName` 的粒度差异？`@JsonRootName` 要配合什么 Feature？
49. `@JsonManagedReference` / `@JsonBackReference` 解决什么问题？不加会怎样？
50. Servlet 4.0 的 `PushBuilder` 何时为 `null`？Server Push 的优缺点？

### Security API
51. Spring Security 的三个关键类/配置点？`auto-config='true'` 的风险？⭐
52. `SecurityWebApplicationInitializer` 的作用？
53. Java EE 8 Security API 的三个核心是什么？`HttpAuthenticationMechanism` 的三个方法哪个最重要？⭐
54. Basic 认证的 `Authorization` 头格式？为什么必须 HTTPS？
55. Form-based 与 Custom Form-based 认证的核心差别（谁触发校验）？
56. `@RolesAllowed` / `@PermitAll` / `@RunAs` 的语义？`@RunAs` 的最常见误用是什么？⭐

### JPA（第 2 章）
57. JPA 的 3 方面技术是什么？哪些框架提供了实现？
58. `hibernate.hbm2ddl.auto` 四个取值的行为？开发 / 测试 / 生产各应配什么？⭐
59. `@GeneratedValue` 四种策略的适用场景？`IDENTITY` 在 Oracle 上如何？它与批量插入的关系？⭐
60. `@Column` 可以贴在哪？为什么不能一部分贴字段一部分贴 getter？`insertable=false` / `updatable=false` 的作用？
61. `@Basic` 的 `optional` 与 `@Column` 的 `nullable` 区别？`@Basic` 默认 fetch 是什么？
62. 不加 `@Embeddable` 就把类当字段会怎样？
63. `@Column(length=3)` 会做校验吗？要拦住超长输入怎么办？
64. `@SqlResultSetMapping` 的 3 种成员类型？多个 `@ColumnResult` 时返回什么类型？`ConstructorResult` 对列顺序的要求？
65. `EntityManagerFactory` 与 `EntityManager` 的线程安全性与数量建议？⭐
66. 一级缓存何时清空？`detach` 与 `clear` 的区别？
67. **二级缓存能缓存 JPQL 的结果吗**？开启二级缓存后并发保护要靠什么？⭐
68. `find` 与 `getReference` 的相同点与不同点？判断存在性用哪个？⭐
69. **`merge` 的四个分支**（有无 id / 缓存有无 / 数据库有无）？merge 的返回值意味着什么坑？⭐⭐
70. 批量插入的三件套配置？为什么 `IDENTITY` 会禁用批量？为什么要定期 `flush()` + `clear()`？⭐
71. JPA 四种对象状态及转换？**托管态为什么「不调用 save 也会 update」**（快照机制）？⭐
72. 多对一为什么建议先插「一」再插「多」？`@ManyToOne` 的默认 fetch 是什么？
73. 双向一对多为什么要用 `mappedBy`？用了 `mappedBy` 还能用 `@JoinColumn` 吗？多余 update 如何消除？⭐
74. 双向关系 `toString()` 为什么会栈溢出？三种修法？
75. 双向一对一中，**哪一方无法真正懒加载**？为什么？三种解法？
76. `@MapsId` 解决什么问题？可选一对一为什么用 join table？
77. **owning side 与 inverse side 的判定规则**？`mappedBy` 的值是什么？⭐
78. JPQL 中 `from` 后面跟类名还是表名？
79. `Query.setFirstResult` + `setMaxResults` 的作用？`FlushModeType` 两个枚举的语义？
80. 动态查询三方案（Criteria / Specification / Querydsl）各自的优缺点？⭐
81. 隐式 inner join 何时产生？集合关联能用隐式 join 吗？JPA 支持隐式 right join 吗？
82. **`JOIN` 与 `JOIN FETCH` 的区别**？fetch join 与分页的冲突？⭐
83. `TransactionRequiredException` 的成因与修法？**为什么事务里不能发邮件**？⭐
84. **什么是 N+1**？三种解法（fetch join / EntityGraph / BatchSize）的取舍？⭐
85. `@ElementCollection` 与 `@OneToMany` 的取舍？不加该注解会怎样？
86. JPA 2.0 五种 `LockModeType` 的语义？`@Version` 的作用？`OPTIMISTIC_FORCE_INCREMENT` 的 Book/Shelf 场景？⭐
87. 乐观锁失败会抛什么异常？开启二级缓存后为什么必须手工处理？

### Servlet / 连接池 / JMS
88. Servlet 初始化顺序（构造方法 → `@PostConstruct` → `init` → service → `destroy`）？`destroy()` 中为什么要清空引用？⭐
89. `loadOnStartup` 负数或未定义意味着什么？`@WebInitParam` 的参数用什么对象读取？
90. 异步 Servlet 的三个坑（`asyncSupported`、`complete()`、线程池）？⭐
91. 声明式 / 注解式 / 程序式 / 自定义 mechanism 四层认证如何叠加？
92. 连接池的 `close()` 语义是什么？为什么必须用 `try-with-resources`？⭐
93. MDB 在异步通信中扮演什么角色？相比同步调用的收益？

## 相关笔记

- [[Spring Batch]] —— 批处理中的事务边界与 Chunk 提交，与本篇 2.2.8 的事务讨论互补
- [[Spring Web]] —— Spring MVC / Web 常见错误，与 1.1.3.4（`@Validated` AOP 限制）、1.10.1（Spring Security）直接相关
- [[ApacheMina]] —— 另一条 IO 通信路线（NIO 框架），对比本篇 1.4 SSE / 2.6 JMS 的异步通信
- [[Java QA]] —— Java 基础问答，本篇 JPA 与 Servlet 部分的前置知识
- [[importNew]] —— Java 性能与 JVM 基础，理解本篇一级/二级缓存的内存影响
- [[importNew1]] —— JDBC / 类加载 / NIO 等基础，是本篇 JPA（2.2）、连接池（2.5）的底层
- [[importNew2]] —— 并发与锁（volatile / 锁竞争 / 死锁检测），与 2.2.12 的乐观锁/悲观锁对照
- [[JavaEE8 Cookbook]] —— 本篇自身（Java EE 8 全谱：Bean Validation / CDI / JAX-RS / JSON / Security / JPA）
- **JAX-RS** —— 本篇 1.3：13 步请求流程、4 过滤器与 2 拦截器
- **CDI** —— 本篇 1.2：@Inject/@Produces/@Observes 与可移植扩展
- **Bean Validation** —— 本篇 1.1：容器元素校验与 ValueExtractor
- **Jackson** —— 本篇 1.8：ObjectMapper 与 20+ 注解矩阵
- [[Servlet]] —— 本篇 1.9：Servlet 4.0 与 HTTP/2 Server Push
- [[JPA]] —— 本篇 2.2：实体映射、一级/二级缓存与锁
- [[JMS]] —— 本篇 2.6：消息驱动 Bean 与异步通信
- [[JSON]] —— 本篇 1.5-1.7：JSON-P / JSON-B / FastJSON 的对照
- **SSE** —— 本篇 1.4：SseBroadcaster 与 SseEventSink
- [[序列化]] —— 本篇 1.6-1.8 的 JSON 绑定与反序列化

> [!note] 延伸主题（本 vault 尚未独立成篇，可后续补充）
> `JPA 二级缓存实战配置`、`Querydsl 与 Specification 迁移对照`、`JAX-RS 过滤器链调试技巧`、`Java EE 8 → Jakarta EE 9 的包名迁移（javax.* → jakarta.*）`。

> [!warning] 全篇遗留问题清单（原文未解答，需另行查证）
> 1. Bean Validation 三个依赖的**具体 Maven 坐标与版本**（原文未给出）。
> 2. Jackson **多态类型**处理的具体注解（`@JsonTypeInfo` / `@JsonSubTypes`）原文只写了「反序列化」三字。
> 3. JPA「4.4 JPA 的 CRUD」小节**有标题无正文**。
> 4. `@SqlResultSetMapping` 的 `EntityResult`（Single / Multiple Entities）**只有标题**。
> 5. 批量插入原文编号**缺 5**（从 4 直接到 6）。
> 6. Java EE 8 Security API「三个核心」中，**Identity Store 与 Security Context 两段正文缺失**。
> 7. 所有 `Pom` 小节在语料中**均无实际依赖内容**。
> 8. 语料中所有 Java 代码块在抽取时**基本丢失**，本笔记中的代码骨架均按原文文字描述还原，已在对应小节标注，不可当作原书逐字代码引用。

