---
title: "Spring 补充篇（Spring Data / 事务 / RestTemplate / Test 常见错误）"
source: "7dd06956166ca98c.txt"
author: ""
tags:
  - 后端开发
  - Java
  - Spring
  - Spring Data
  - 事务
  - RestTemplate
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 19798
---

# Spring 补充篇（Spring Data / 事务 / RestTemplate / Test 常见错误）

> [!abstract] 全文主线
> 一门「**Spring 常见错误排查**」课程的**补充篇**，5 个一级主题、**12 个案例**，全部采用 **「案例现象 → 案例解析（追源码）→ 问题修正 → 重点回顾」** 的四段式结构：
> **1 Spring Data 常见错误**（案例 1 读与取的一致性 / 案例 2 默认值 / 案例 3 冗余 Session）→ **2 Spring 事务常见错误（上）**（案例 1 unchecked 异常与回滚 / 案例 2 private 方法加事务）→ **3 Spring 事务常见错误（下）**（案例 1 嵌套事务回滚 / 案例 2 多数据源切换）→ **4 Spring RestTemplate 常见错误**（案例 1 `MultiValueMap` / 案例 2 URL 特殊字符 / 案例 3 多次 URL Encode）→ **5 Spring Test 常见错误**（案例 1 资源文件扫描不到 / 案例 2 Mock 导致 Context 重建）。
>
> 一句话总纲：**这些错误都不是"报错"，而是"看起来一切正常但结果不对"——根因几乎都在 Spring 的"约定与默认值"：序列化器要一致、默认一致性级别不合适、`@Transactional` 只认 `RuntimeException`/`Error` 且只代理 public 方法、默认传播 `REQUIRED` 会让内层异常把外层标记 rollback-only、表单提交必须是 `MultiValueMap`、URL 里的 `#` 是 Fragment、`@MockBean` 会破坏 Context 缓存。**

> [!warning] 语料说明与原文笔误（照实标注）
> - 语料为**讲义文本**：所有**代码、截图、调用栈图均未随文本抽取**，本笔记只记录原文给出的**结论、类名、方法名、参数值**；涉及代码处标注「原文代码未抽取」。
> - **Cassandra 一致性级别拼写错误**：原文一处写 **`LOCAL_QURAM`**、另一处写 **`LOCAL_QUARM`**，正确应为 **`LOCAL_QUORUM`**。两处都错，本笔记统一标注。
> - **Spring Data 案例 3「问题修正」第 2 点写的是「使用 Spring Data **Redis** 会创建两个 Session」，但整个案例讲的是 **Spring Data Cassandra**（`CqlSessionFactoryBean`）** ⇒ **原文把 Redis 写成了 Cassandra 的反面，属笔误**。
> - **Spring Data 案例 3「问题修正」第 1 点与第 2 点开头重复了同一句话**（"这里我们将原来的方法名 session 改成 cassandraSession…"），属原文编辑重复，照实标注。
> - 案例编号不连续处（如 "Spring Data 案例 3" 下有两个"2、"）均按原文保留结构，不重新编号。

---

## 1 Spring Data 常见错误

> [!tip] 本章定位
> 三个案例，一条主线：**Spring Data 帮你做了很多"默认值"和"自动创建"，但它们未必符合你的场景**。

### 1.1 案例 1：注意读与取的一致性

> [!note] 现象
> - 使用 Spring Data [[Redis]] 时，**项目升级过程中发现存储后的数据有读取不到的情况**，另外还会出现**解析出错**的情况。
> - 案例中**同时使用了两种 Template：`RedisTemplate` 和 `StringRedisTemplate`**。**用后者存一个数据后，用前者取不到对应的数据。**

#### 案例解析

**① 前提：数据不能直接存取到 Redis**

> **我们不可能直接将数据存取到 Redis 中**（毕竟一些数据是对象型，例如 `String`，甚至是自定义对象）⇒ **需要在存取前对数据进行序列化/反序列化操作。**

**② key 的序列化入口：`AbstractOperations#rawKey`**

- 当带着 key 去存取数据时，**会执行 `AbstractOperations#rawKey`**，使得存储 key-value 到 Redis、或从 Redis 读取数据之前，**对 key 进行序列化**。
- **假设存在 `keySerializer`，则利用它将 key 序列化。**

| Template | key 序列化器 | 实现 |
|---|---|---|
| **`StringRedisTemplate`** | **`StringRedisSerializer`**（原文表述：对于 `StringRedisSerializer` 来说，它指定的其实是 `StringRedisSerializer`） | 字符串序列化 |
| **`RedisTemplate`** | **JDK 序列化** | 最终调用 JDK 的序列化方法 |

> **关键结论**：**你可以直接将 `"mykey"` 这个字符串分别用上面提到的两种序列化器进行序列化，你会发现它们的结果确实不同。这也就解释了为什么它们不能读取到 `"mykey"` 设置的 `"myvalue"`。**

**③ 序列化器是怎么被指定的**

- 以 `StringRedisSerializer` 为例：**查看它的构造器 —— 在构造器中，它直接指定了 `KeySerializer` 为 `RedisSerializer.string()`。**
- **`RedisSerializer.string()` 最终返回的实例**（原文给出，未抽取代码）。

> [!warning] 易错点
> **同一个 key 用不同序列化器写和读 ⇒ 在 Redis 里是两个不同的 key ⇒ 读不到、或读到后反序列化报错。**
> 本质是 **"写路径与读路径的序列化契约必须一致"**，与 [[Netty]] 里"一次解码器/二次解码器顺序"一样，属于**编解码契约**类问题。

#### 案例修正

> **要解决这个问题非常简单：检查自己所有的数据操作是否使用了相同的 `RedisTemplate`；即使相同，也要检查所指定的各种 `Serializer` 是否完全一致，否则就会出现各式各样的错误。**

### 1.2 案例 2：默认值的错误

> [!note] 现象
> - **在一个依赖 **Cassandra** 的项目中，写入数据之后不能立马读到写入的数据。**
> - **这种错误并没有任何报错，一切都是正常的，只是读取不到数据而已。**

#### 案例解析

**① 默认配置的来源**

- **当我们什么都不配置、直接使用 Spring Data Cassandra 操作时，实际依赖了 Cassandra driver 内部的配置文件**（原文给出目录，未抽取）。
- 该配置文件里**有很多默认配置，其中一项很重要的配置是 `Consistency`，在 driver 中默认为 `LOCAL_ONE`。**
- ⇒ **执行读写操作时都会使用 `LOCAL_ONE`。**

**② 为什么 `LOCAL_ONE` 会读不到（Cassandra 的一致性原理，核心考点）**

> **Cassandra 使用的一个核心原则：R（读）+ W（写）> N**，即**读和写的节点数之和需要大于备份数**。

**原文给出的推演（必背）**

- 假设数据**备份 3 份**，分别存储在 **A、B、C** 三个节点。
- **常见搭配：R 和 W 的一致性都是 `LOCAL_QUORUM`**（原文写作 `LOCAL_QURAM`，拼写错误）⇒ **可以保证及时读到写入的数据**。
- **若读写都用 `LOCAL_ONE`**：**用户写入一个节点 A 就返回了；但用户 B 立马读的节点是 C，由于是 `LOCAL_ONE`，读完 C 就立即返回** ⇒ **出现数据读取落空的情况。**

| 配置 | 结果 |
|---|---|
| R = W = **`LOCAL_QUORUM`** | **能及时读到已写入的数据** |
| R = W = **`LOCAL_ONE`**（默认） | **写入 A 即返回，读 C 也立即返回 ⇒ 可能读空** |

> [!warning] 语料截断
> 原文在此处追问「**为什么 Cassandra driver 默认是使用 `LOCAL_ONE` 呢？单机**」——**句子在"单机"处被截断，后续解释缺失**，不补写。

#### 案例修正

> **修改默认值，还是以 consistency 为例：将一致性级别从 `LOCAL_ONE` 改成了 `LOCAL_QUORUM`**（原文写作 `LOCAL_QUARM`，拼写错误），**更符合实际产品部署和应用情况**。

### 1.3 案例 3：冗余的 Session

> [!note] 现象
> - 使用 Spring Data Cassandra 操作 Cassandra 时，**发现内存占用异常**：
> - **Spring Data Cassandra 在连接 Cassandra 之后会获取 Cassandra 的 Metadata 信息，这个内存占用量比较大（因为存储了数据的 Token Range 等信息）**。
> - 案例中**占用 40M 以上已经不少了，但问题是为什么有 4 个占用 40 多 M？难道不是只建立一个连接么？**

#### 案例解析

**① 先用小实验证明「方法覆盖」的 Bean 去重机制**

- 定义 `MyService` 类，**构造时输出它的名称信息**。
- 定义**两个 Configuration 类，且是继承关系**（父 `BaseConfig`、子 `Config`），**子类的 `service()` 实现覆盖了父类对应的方法**。
- **为了让程序启动，不能将 `BaseConfig` 和 `Config` 都放到 Application 的扫描范围**（原文给出目录结构，未抽取）。
- **结果：只有一个 `MyService` 的 Bean 产生。**

> [!note] 结论 1（核心考点）
> **如果子类标识 Bean 的方法正好覆盖了对应的父类方法，那么只能利用子类的方法产生一个 Bean。**
> ⇒ 这是 Spring 的 **「@Bean 方法覆盖（CGLIB 方法去重）」** 机制：**子类 `@Bean` 方法与父类同名同签 ⇒ 只生成一个 Bean**。

**② 反例：方法名不一致 ⇒ Bean 翻倍**

- 假设**在子类实现时没意识到父类方法的存在**，定义成了**不同的方法名** ⇒ **再次运行，你会发现有 2 个 `MyService` 的 Bean 产生。**

**③ 回到 Cassandra 案例**

- **`CassandraConfig` 继承于 `AbstractSessionConfiguration`，它已经定义了一个 `CqlSessionFactoryBean`。**
- **比较两段 `CqlSessionFactoryBean` 的定义方法，你会发现它们的方法名是不同的：**

| 定义位置 | 方法名 |
|---|---|
| 父类 `AbstractSessionConfiguration` | **`cassandraSession()`** |
| 子类 `CassandraConfig` | **`session()`** |

⇒ **方法名不同 ⇒ 没有触发覆盖 ⇒ 生成了两个 Session ⇒ Metadata 各占一份 ⇒ 内存翻倍。**

#### 案例修正

**修正 1**

> **我们只要几秒钟就能解决这个问题：把原始案例代码中原来的方法名 `session` 改成 `cassandraSession`。**

**修正 2（解释为什么是"四倍"而不是"两倍"）**

> [!warning] 原文重复与笔误（照实标注）
> - 「问题修正」的**第 1 点与第 2 点开头是同一句话**（"这里我们将原来的方法名 session 改成 cassandraSession。不过你可能会有一个疑问，这里不就是翻倍了么？但也不至于四倍啊。"），**原文重复了一遍**。
> - 第 2 点接着说：**"实际上，这是因为使用 Spring Data Redis 会创建两个 Session，它们都会获取 metadata"** —— **但本案例通篇讲的是 Spring Data Cassandra（`CqlSessionFactoryBean`）**，此处"Redis"应为"Cassandra"，**属原文笔误**。
>
> **真正的原因（按原文给出的代码位置）**：**`CqlSessionFactoryBean#afterPropertiesSet`** 中创建了两个 Session —— **代码中的 `systemSession` 和 `session` 即为上文提及的两个 Session**。
> ⇒ **2 个重复定义的 Session × 每个 Session 内部 2 个（systemSession + session）= 4 份 Metadata ≈ 4 × 40M。**

#### 重点回顾（Spring Data 三条）

| # | 要点 |
|---|---|
| 1 | **一定要注意一致性**，例如**读写的序列化方法需要一致** |
| 2 | **一定要重新检查所有的默认配置是什么，是否符合当前需求** —— 例如 **Spring Data Cassandra 中默认的一致性级别在大多情况下都不适合** |
| 3 | **如果自定义自己的 Session，一定要避免冗余的 Session 产生** |

---

## 2 Spring 事务常见错误（上）

> [!tip] 本章定位
> 先讲事务的两种配置方式，再用两个案例讲 `@Transactional` 的**两个静默失效**：**异常类型不对**、**方法不是 public**。

### 2.0 事务的两种配置方式

1. **使用 XML 进行模糊匹配，绑定事务管理**；
2. **使用注解** —— **可以对每个需要进行事务处理的方法单独配置，只需添加 `@Transactional`，并在注解内添加属性配置。**
   - **Spring 在初始化时，会通过扫描拦截对事务的方法进行增强。**
   - **如果目标方法存在事务，Spring 就会创建一个 Bean 对应的代理（Proxy）对象，并进行相关的事务处理操作。**

**示例工程的三部分配置（原文描述）**

| 配置 | 内容 |
|---|---|
| **`jdbc.properties`** | 配置数据连接信息 |
| **JDBC 配置类** | 从 `jdbc.properties` 加载配置项，创建 **`JdbcTemplate`、`DataSource`、`TransactionManager`** 相关的 Bean |
| **应用配置类** | 通过注解配置**数据源、MyBatis Mapper 扫描路径以及事务** |

### 2.1 案例 1：unchecked 异常与事务回滚

> [!note] 现象（最经典的坑）
> - 学生管理功能：`Student` 类 + 对应 Mapper + 数据库表 Schema + 业务类 `StudentService`（含 `saveStudent`）。**执行保存，一切正常。**
> - 为了测试事务会不会回滚，**写了逻辑：如果发现用户名是"小明"，就直接抛出异常，触发事务回滚。**
> - **执行结果：异常确实被抛出来了，但数据库里插入了一条新的记录 —— 回滚没有如期而至。**

#### 案例解析

**① 调用栈中的关键类**

- 从 debug 的调用栈中看到 **`CglibAopProxy`** —— **事务本质上也是一种特殊的切面，在创建过程中被 `CglibAopProxy` 代理**。
- **事务处理的拦截器是 `TransactionInterceptor`，它支撑着整个事务功能的架构。**

**② `TransactionInterceptor` 的继承关系与入口**

- **`TransactionInterceptor` 继承类 `TransactionAspectSupport`，实现了接口 `MethodInterceptor`。**
- **当执行代理类的目标方法时，会触发 `invoke()`。**
- **当它 catch 到异常时，会调用 `completeTransactionAfterThrowing` 方法做进一步处理。**

**③ 回滚的关键判断：`rollbackOn()`（两层，核心考点）**

**第一层：`RuleBasedTransactionAttribute` 自身的 `rollbackOn()`**

- **当在 `@Transactional` 中配置了 `rollbackFor`，这个方法就会用捕获到的异常和 `rollbackFor` 中配置的异常做比较。**
- **如果捕获到的异常是 `rollbackFor` 配置的异常或其子类，就会直接 rollback。**
- 本案例中：**由于在事务注解中没有加任何规则，这段逻辑找不到规则（即 `winner == null`），进而走到下一步。**

**第二层：父类 `DefaultTransactionAttribute` 的 `rollbackOn()`**

- **如果没有在 `@Transactional` 中配置 rollback 属性，或是捕获到的异常与所配置异常的类型不一致，就会继续调用父类的 `rollbackOn()`。**
- **在父类的 `rollbackOn()` 中：只有在异常类型为 `RuntimeException` 或者 `Error` 的时候才会返回 `true`**，此时触发 `completeTransactionAfterThrowing` 中的 rollback 操作，事务被回滚。

> [!note] 真相（必背）
> **Spring 处理事务时，如果没有在 `@Transactional` 中配置 rollback 属性，那么只有捕获到 `RuntimeException` 或 `Error` 时才会触发回滚。**
> 本案例抛出的是 **`Exception`（checked）**，又没有指定匹配的回滚规则 ⇒ **不回滚**。

#### 问题修正

**修正一（改异常类型）**

> **Spring 在处理事务过程中，并不会对 `Exception` 进行回滚，而会对 `RuntimeException` 或者 `Error` 进行回滚。**
> **把抛出的异常类型改成 `RuntimeException` 即可** —— 再执行，异常正常抛出，**数据库里不会有新数据产生**。

> [!warning] 原文的保留意见
> **"这种修改方法看起来不够优美，毕竟我们的异常有时候是固定死不能随意修改的。"**

**修正二（推荐：加 `rollbackFor`）**

> **在 `@Transactional` 的 `rollbackFor` 中加入需要支持的异常类型（这里是 `Exception`）就可以匹配上抛出的异常，进而在异常抛出时进行回滚。**

| 修正方式 | 做法 | 评价 |
|---|---|---|
| 一 | 抛 `RuntimeException` | 简单但**不优美**，异常类型有时不能改 |
| **二** | **`@Transactional(rollbackFor = Exception.class)`** | **推荐** |

### 2.2 案例 2：试图给 private 方法添加事务

> [!note] 现象
> - 重构：把 `Student` 的实例创建和保存逻辑拆到两个方法中分别进行，**把 `@Transactional` 加在了保存数据库的方法上（private 方法）**。
> - **异常正常抛出，事务却没有回滚。**

#### 案例解析

**调用链（核心考点）**

```
Bean 初始化完成
  → AbstractAutoProxyCreator#postProcessAfterInitialization   // 开始尝试代理
    → AopUtils#canApply                                        // 判断该切面能否应用到方法
      → methodMatcher.matches(method, targetClass)
        → AbstractFallbackTransactionAttributeSource#getTransactionAttribute
          → computeTransactionAttribute
```

**关键判断（`computeTransactionAttribute` 中）**

```java
allowPublicMethodsOnly() && !Modifier.isPublic(method.getModifiers())
```

> **当这个判断结果为 `true` 时返回 `null`，也就意味着这个方法不会被代理，从而导致事务注解不生效。**

**条件 1：`allowPublicMethodsOnly()`**

- **`publicMethodsOnly` 属性通过 `AnnotationTransactionAttributeSource` 的构造方法初始化，默认为 `true`。**

**条件 2：`Modifier.isPublic()`**

- 根据 `method.getModifiers()` 获取修饰符 —— **`java.lang.reflect.Modifier` 的静态属性：`PUBLIC: 1`，`PRIVATE: 2`，`PROTECTED: 4`**。
- **这里做了一个位运算，只有当传入的方法修饰符是 public 类型时才返回 true。**

> [!note] 结论（必背）
> **综合两个条件：只有当加了事务注解的方法被声明为 `public` 时，才会被 Spring 处理。**

#### 问题修正

1. **把修饰符从 `private` 改成 `public`。**
2. **额外补充（同样重要）**：

> **调用这个加了事务注解的方法，必须是调用被 Spring AOP 代理过的方法 —— 不能通过类的内部调用或者通过 `this` 的方式调用。**
> 案例中的 `StudentService` **含有一个自动装配（`@Autowired`）了自身（`StudentService`）的实例**，用来完成代理方法的调用。

> [!warning] 易错点（两个独立的失效原因）
> | 失效原因 | 表现 | 修法 |
> |---|---|---|
> | **方法不是 public** | `computeTransactionAttribute` 返回 null，压根不生成代理 | 改成 `public` |
> | **类内部自调用（`this.xxx()`）** | 绕过了代理对象 | **注入自身代理** / 走 AopContext / 拆到另一个 Bean |

---

## 3 Spring 事务常见错误（下）

> [!tip] 本章定位
> 两个更进阶的坑：**嵌套事务的 rollback-only**、**多数据源路由**。

### 3.1 案例 1：嵌套事务回滚错误

> [!note] 现象（需求与预期）
> - 扩展功能：学生注册完成后，**登记一门英语必修课，并更新这门课的登记学生数**。
> - 新增两张表：
>   - **课程表 `course`**：记录课程名称和注册的学生数（初始化：`id = 1`，`course_name = "英语"`，`number = 0`）；
>   - **学生选课表 `student_course`**：记录 `student` 与 `course` 的**多对多关联**。
> - 新增业务类 **`CourseService`**（含 `regCourse()`），**并加了事务注解**。
> - **`StudentService.saveStudent()` 中调用 `regCourse()`；为了避免注册课程异常导致学生信息无法保存，在外层 catch 了注册课程抛出的异常。**
> - **预期：注册课程出错时只回滚注册课程部分，学生信息依然正常保存。**

**实际结果**

- 控制台出现：**`Transaction rolled back because it has been marked as rollback-only`**
- **最终结果：学生和选课的信息都被回滚了 —— 不符合预期。**

#### 案例解析

**① 事务结构（伪代码层面的理解）**

> **整个业务包含了 2 层事务：外层 `saveStudent()` 的事务和内层 `regCourse()` 的事务。**

**② 传播属性 `propagation`（7 种，核心考点）**

| 传播行为 | 说明 |
|---|---|
| **`REQUIRED`（默认）** | **如果本来有事务，则加入该事务；如果没有事务，则创建新的事务** |
| `SUPPORTS` | （原文未展开） |
| `MANDATORY` | （原文未展开） |
| `REQUIRES_NEW` | **新建独立事务** |
| `NOT_SUPPORTED` | （原文未展开） |
| `NEVER` | （原文未展开） |
| `NESTED` | （原文未展开） |

**③ 事务处理核心：`TransactionAspectSupport#invokeWithinTransaction()`**

**整个方法完成事务的一整套处理逻辑：**

1. **检查是否需要创建事务；**
2. **调用具体的业务方法进行处理；**
3. **提交事务；**
4. **处理异常。**

> **格外注意：当前案例是两个事务嵌套的场景，外层 `doSaveStudent()` 和内层 `regCourse()` 每个事务都会调用到这个方法 ⇒ 这个方法会被调用两次。**

**④ 内层事务的异常处理**

- 捕获异常 ⇒ 调用 **`TransactionAspectSupport#completeTransactionAfterThrowing()`** ⇒ 异常类型检查通过 ⇒ 执行 **`TransactionManager#rollback()`**。
- **`rollback()` 在 `AbstractPlatformTransactionManager` 中实现，继续调用 `processRollback()`。**

**`processRollback()` 区分三种情况：**

| 情况 | 判断 |
|---|---|
| 1 | **是否有保存点** |
| 2 | **是否为一个新的事务** |
| 3 | **是否处于一个更大的事务中** |

- 本案例用的是**默认 `REQUIRED` ⇒ 嵌套事务并没有开启新事务 ⇒ 当前事务处于一个更大的事务中 ⇒ 走到情况 3**。
- **情况 3 中有两个判断条件决定是否"仅回滚（rollback-only）"：**

> **满足任何一个都会执行 `doSetRollbackOnly()`。**
> - **`isLocalRollbackOnly`** 在当前情况下是 **false**；
> - 所以是否设置为仅回滚由 **`isGlobalRollbackOnParticipationFailure()`** 决定 —— **其默认值为 `true`，即是否回滚交由外层事务统一决定**。
>
> **显然这里的条件得到满足，从而执行 `doSetRollbackOnly`** ⇒ 最终调用到 **`DataSourceTransactionObject#setRollbackOnly()`**。

**⑤ 外层事务的处理**

- **外层事务中我们自己的代码捕获了内层抛出的异常 ⇒ 异常不会继续往上抛 ⇒ 最后在 `TransactionAspectSupport#invokeWithinTransaction()` 的 `commitTransactionAfterReturning()` 中处理 ⇒ 执行 commit。**
- **在 `AbstractPlatformTransactionManager#commit()` 中：当满足 `shouldCommitOnGlobalRollbackOnly()` 和 `defStatus.isGlobalRollbackOnly()`，就会回滚，否则继续提交事务。**
  - **`shouldCommitOnGlobalRollbackOnly()`**：**如果发现事务被标记了全局回滚，并且在发生全局回滚的情况下判断是否应该提交事务 —— 默认实现返回 `false`**。
  - **`isGlobalRollbackOnly()`** ⇒ 最终进入 **`DataSourceTransactionObject#isRollbackOnly()`**。
- **`isRollbackOnly()` 和 `setRollbackOnly()` 这两个方法的执行本质都是对 `ConnectionHolder` 中 `rollbackOnly` 属性标志位的存取，而 `ConnectionHolder` 存在于 `DefaultTransactionStatus` 类实例的 `transaction` 属性之中。**

**⑥ 串联起来（必背）**

> **外层事务是否回滚的关键，最终取决于 `DataSourceTransactionObject#isRollbackOnly()`，而该方法的返回值正是我们在内层异常时设置的。**
> ⇒ **最终外层事务也被回滚**，控制台打印 **"Transaction rolled back because it has been marked as rollback-only"**。

**流程小结**

```
内层 regCourse() 抛异常
  → completeTransactionAfterThrowing → processRollback
  → REQUIRED ⇒ 无新事务 ⇒ isGlobalRollbackOnParticipationFailure()=true
  → doSetRollbackOnly() → DataSourceTransactionObject#setRollbackOnly()
外层 saveStudent() catch 掉异常 → commitTransactionAfterReturning → commit
  → isGlobalRollbackOnly() = true ⇒ 回滚（而非提交）
  → 报错 "Transaction rolled back because it has been marked as rollback-only"
```

#### 问题修正

**做法：把传播属性改成 `REQUIRES_NEW`。**

**原理解释（两条）**

| # | 解释 |
|---|---|
| **①** | **当子事务声明为 `Propagation.REQUIRES_NEW` 时，在 `TransactionAspectSupport#invokeWithinTransaction()` 中调用 `createTransactionIfNecessary()` 就会创建一个新的事务，独立于外层事务。** |
| **②** | **在 `AbstractPlatformTransactionManager#processRollback()` 进行 rollback 处理时，因为 `status.isNewTransaction()` 会因它处于新事务中而返回 `true`，所以它走入另一个分支，执行 `doRollback()` —— 让这个子事务单独回滚，不影响主事务。** |

> [!warning] 易错点
> **在 `REQUIRED` 下，内层的"回滚"其实只是打了个 rollback-only 标记**，**真正的回滚发生在外层 commit 时**。所以「内层 catch 掉异常就以为没事了」是错的 —— **只要内层抛过异常并触发了回滚判断，外层一定被标记**。

### 3.2 案例 2：多数据源间切换之谜

> [!note] 需求
> - **每个学生注册时，需要发一张校园卡，并给卡里充入 50 元。**
> - **校园卡管理系统是第三方系统，使用另一套数据库 ⇒ 需要在一个事务中同时操作两个数据库。**
> - 第三方的 **`Card` 表**、对应的 **`Card` 对象**、**Mapper 接口**（含 `saveCard` 的 insert 语句）、**Card 业务类**（实现卡与学生 ID 关联 + 充入 50 元）。

#### 案例解析

**① 核心类：`AbstractRoutingDataSource`**

> **在 Spring 里有这样一个抽象类 `AbstractRoutingDataSource`，这个类相当于 `DataSource` 的路由中介，在运行时根据某种 key 值来动态切换到所需的 `DataSource` 上。通过实现这个类就可以实现动态数据源切换。**

**三个关键属性（必背）**

| 属性 | 含义 |
|---|---|
| **`targetDataSources`** | **保存了 key 和数据库连接的映射关系** |
| **`defaultTargetDataSource`** | **标识默认的连接** |
| **`resolvedDataSources`** | **存储数据库标识和数据源的映射关系** |

**初始化时机**

- **`AbstractRoutingDataSource` 实现了 `InitializingBean` 接口，并覆写了 `afterPropertiesSet()`。**
- **该方法会在初始化 Bean 的时候执行，将多个 `DataSource` 初始化到 `resolvedDataSources`。**
- **`targetDataSources` 属性存储了将要切换的多数据源 Bean 信息。**

**获取连接的调用链**

```
getConnection()
  → determineTargetDataSource()      // 动态切换数据源的核心
      → determineCurrentLookupKey()  // 抽象方法，需子类实现
```

- **`determineTargetDataSource()` 是整个部分的核心** —— **有多少个数据源，就存多少个数据源在 `targetDataSources` 中**；**`targetDataSources` 是一个 `Map` 类型的属性，key 表示每个数据源的名字，value 对应每个 `DataSource`。**
- **选择哪个数据源由 `determineCurrentLookupKey()` 决定** —— **此方法是抽象方法，需要继承 `AbstractRoutingDataSource` 来重写**。
  - **该方法返回一个 key，该 key 是 Bean 中的 `beanName`，并赋值给 `lookupKey`；**
  - **由此 key 可以通过 `resolvedDataSources` 属性获取对应的 `DataSource` 值，从而达到数据源切换的效果。**

#### 问题修正

**步骤 1：自定义路由数据源**

- **创建一个 `MyDataSource` 类，继承 `AbstractRoutingDataSource`，并覆写 `determineCurrentLookupKey()`。**

**步骤 2：修改 `JdbcConfig`**

- **新写一个 `dataSource`，将原来的 `dataSource` 改成 `dataSourceCore`；**
- **将新定义的 `dataSourceCore` 和 `dataSourceCard` 放进一个 `Map`，对应的 key 分别是 `core` 和 `card`；**
- **并把该 Map 赋值给 `setTargetDataSources`。**

**步骤 3：用注解 + AOP 触发切换**

- **定义新注解 `@DataSource`，可直接加在 Service 上，实现数据库切换。**
- **`setDataSource` 方法何时执行？用 Spring AOP 来设置：把配置的数据源类型都设置成注解标签，Service 层中在切换数据源的方法上加上注解标签，就会调用相应的方法切换数据源。**

> [!warning] 最高频易错点：`@Order(1)`
> **写一个 Spring AOP 对相应服务方法拦截完成数据源切换。特别要注意：这里要加上一个 `@Order(1)` 标记它的初始化顺序。**
> **这个 Order 值一定要比事务的 AOP 切面的值小，这样可以获得更高的优先级，否则自动切换数据源将会失效。**
>
> 原因：**事务切面先执行 ⇒ `DataSourceTransactionManager.doBegin()` 已经按旧数据源拿到 Connection 并绑定 ⇒ 之后再切数据源也没用了。**

**步骤 4：业务落地**

- **实现 Card 的发卡逻辑，在方法前声明切换数据库**；**并在 `saveStudent()` 里调用发卡逻辑**。
- **执行：一切正常，两个库的数据都可以正常保存。**

**步骤 5：调用栈回看**

- **在创建了事务以后，会通过 `DataSourceTransactionManager#doBegin()` 获取相应的数据库连接。**
- **这里的 `obtainDataSource().getConnection()` 调用到了 `AbstractRoutingDataSource#getConnection()` —— 与实现的功能顺利会师。**

#### 重点回顾（事务三条）

| # | 要点 |
|---|---|
| 1 | **Spring 事务处理中有一个很重要的属性 `Propagation`，主要用来配置当前需要执行的方法如何使用事务，以及与其他事务之间的关系** |
| 2 | **Spring 默认的传播属性是 `REQUIRED`：在有事务状态下执行；如果当前没有事务，则创建新的事务** |
| 3 | **Spring 事务可以对多个数据源生效 —— 它提供了抽象类 `AbstractRoutingDataSource`，通过实现该抽象类可以实现自定义的数据库切换** |

---

## 4 Spring RestTemplate 常见错误

> [!tip] 本章定位
> 三个案例，全是 **HTTP 客户端的细节坑**：表单类型、URL 特殊字符、重复编码。可与 [[Commons-HttpClient]] 对照复习。

### 4.1 案例 1：参数类型是 MultiValueMap

> [!note] 现象
> - 服务端接口：**接受一个 Form 表单请求，读取表单定义的两个参数 `para1` 和 `para2`，然后作为响应返回。**
> - 客户端：**定义了一个 `Map` 包含 2 个表单参数，使用 `RestTemplate` 的 `postForObject` 提交。**
> - **结果：返回 `400` 错误 —— 缺少 `para1` 表单参数。**

#### 案例解析

**① 抓包看到的真相**

- **用 Wireshark 抓包发现：我们实际上是将定义的表单数据以 JSON 请求体（Body）的形式提交过去的 ⇒ 接口自然取不到任何表单参数。**

**② 为什么会用 JSON 序列化**

- 调用栈显示：**最终使用的是 Jackson 工具对表单进行了序列化。**
- 用到 JSON 的关键调用：**`RestTemplate.HttpEntityRequestCallback#doWithRequest`**。
- 该方法逻辑：**根据当前要提交的 Body 内容，遍历当前支持的所有编解码器，如果找到合适的编解码器，就使用它完成 Body 的转化。**
- **`AbstractJackson2HttpMessageConverter#canWrite`**：**当我们使用的 Body 是一个 `HashMap` 时，是可以完成 JSON 序列化的。**

**③ 为什么表单编解码器不行**

- **`FormHttpMessageConverter#canWrite`：只有当我们发送的 Body 是 `MultiValueMap` 时才能使用表单来提交。**
- **原来使用 `RestTemplate` 提交表单必须是 `MultiValueMap`，而案例定义的是普通的 `HashMap` ⇒ 最终按请求 Body 的方式发送出去。**

| Body 类型 | 选中的 Converter | 实际发送形式 |
|---|---|---|
| **`HashMap`** | **`AbstractJackson2HttpMessageConverter`** | **JSON 请求体** |
| **`MultiValueMap`** | **`FormHttpMessageConverter`** | **表单（application/x-www-form-urlencoded）** |

> [!note] 与 [[Commons-HttpClient]] 的对照
> 11.7 里 `PostMethod` 会**自动**把 `Content-Type` 设为 **`application/x-www-form-urlencoded`**；而 `RestTemplate` **不会替你猜** —— **Body 的 Java 类型决定走哪个 `HttpMessageConverter`**。

#### 问题修正

> **把案例中的 `HashMap` 换成一个 `MultiValueMap` 类型来存储表单数据即可。**

### 4.2 案例 2：当 URL 中含有特殊字符

> [!note] 现象
> - 接口：提供一个带"参数"的 HTTP 接口。
> - **期待输出：`helloworld:1#2`**；**实际输出：`helloworld:1`** —— **服务器并不认为 `#2` 是 `para1` 的内容。**

#### 案例解析

**① 调试发现的真相**

- **调试查看解析后的 URL：`para1` 丢掉的 `#2` 实际是以 `Fragment` 的方式被记录下来了。**

**② URL 的格式定义（必背）**

```
protocol://hostname[:port]/path/[?query]#fragment
```

| 元素 | 定义 |
|---|---|
| **`Query`（查询参数）** | **页面加载请求数据时需要的参数，用 `&` 符号隔开，每个参数的名和值用 `=` 符号隔开** |
| **`Fragment`（锚点）** | **以 `#` 开始，字符串，用于指定网络资源中的片断**。例如一个网页中有多个名词解释，可使用 Fragment 直接定位到某一名词的解释（如定位网页滚动位置） |

**③ 源码层面**

- 解析 URL 的调用栈关键点是 **`UriComponentsBuilder#fromUriString`**。
- **从代码实现中可以看到：Query 和 Fragment 都有所处理，最终它们根据 `URI_PATTERN` 各自找到了相应的值（`1` 和 `2`）** —— **虽然这并不符合我们的原始预期。**

> [!warning] 易错点
> **`#` 在 URL 里是 Fragment 分隔符**，不是普通字符。**把它放进查询参数值里 ⇒ 后面的内容被当成 Fragment，服务端收不到。**

#### 问题修正

1. **改变 URL 的组装方式**（原文给出修正代码，未抽取）—— **最终测试结果符合预期：`helloworld:1#2`。**
2. **`UriComponentsBuilder#fromHttpUrl` 与 `fromUriString` 的区别（核心）：**

> **`fromHttpUrl` 只解析了 Query，并没有去尝试解析 Fragment ⇒ 最终获取到的结果符合预期。**

**两种方式的区别（必背结论）**

| 方法 | 是否解析 Fragment | 结果 |
|---|---|---|
| **`UriComponentsBuilder#fromUriString`** | **解析**（Query + Fragment 都解析） | `#2` 被当成 Fragment ⇒ **丢失** |
| **`UriComponentsBuilder#fromHttpUrl`** | **不解析 Fragment** | `#2` 留在参数值里 ⇒ **符合预期** |

> [!note] 关键结论
> **当 URL 中含有特殊字符时，一定要注意 URL 的组装方式，尤其要区别 `fromUriString` 与 `fromHttpUrl` 这两种方式。**

### 4.3 案例 3：小心多次 URL Encoder

> [!note] 现象
> - **沿用之前的接口，换一种使用方式访问。**
> - **期待结果：`helloworld: 开发测试 001`**；**实际结果不是**（原文给出实际输出，未抽取）。

#### 案例解析

**① 第一次编码：`UriComponentsBuilder#toUriString`**

- 案例中的代码调用 **`UriComponentsBuilder#toUriString`** —— **它最终执行了 URL Encode。**

**② 第二次编码：把 URL 转成 String 再发送请求**

- **当我们把 URL 转化成 String，再通过下面的语句发送请求时，会发现它会再进行一次编码。**

> [!note] 真相
> **按照案例的代码会执行 2 次编码（Encode），所以最终反而获取不到想要的结果了。**

**两次编码的位置**

| 次序 | 位置 |
|---|---|
| 第 1 次 | **`UriComponentsBuilder#toUriString`** |
| 第 2 次 | **把 URL 转成 String 后再由发送请求的那一步编码** |

#### 问题修正

> **说白了，这种修正方式就是避免多次转化而发生多次编码。**

> [!warning] 易错点
> **不要"手工 encode 一次 + 让框架再 encode 一次"**。要么全程交给 `UriComponentsBuilder`（直接传 `URI` 对象），要么自己 encode 后明确告诉框架不要再编码。
> 关联 [[Commons-HttpClient]] 11.4：那里是**手工** `URIUtil.encodeQuery()` 后 `setQueryString()`，属于"只编码一次"的正确做法。

---

## 5 Spring Test 常见错误

> [!tip] 本章定位
> 两个案例：**资源路径在"启动"和"测试"两种环境下加载方式不同**、**`@MockBean` 破坏 Spring Context 缓存导致测试变慢**。

### 5.1 案例 1：资源文件扫描不到

> [!note] 复现步骤与现象
> - 写一个 HelloWorld 版 [[Spring Boot]] 程序：**访问 `http://localhost:8080/hi` 时，接口会打印自动注入的 `HelloWorldService` 类型的 Bean。**
> - **该 Bean 用配置文件方式定义**：定义 `HelloWorldService`；**定义 `spring.xml`，在其中定义 `HelloWorldService` 的 Bean，并把 `spring.xml` 放在 `/src/main/resources` 中**；**定义一个 `Configuration` 引入上述 XML。**
> - **用 `main()` 启动：一切符合预期。**
> - **但写一个测试运行 ⇒ 测试失败（报错：加载不了文件）。**

#### 案例解析

**① 启动程序加载 `spring.xml`**

- 调用栈显示：**最终以 `ClassPathResource` 形式加载。**
- **具体加载实现使用 `ClassPathResource#getInputStream`。**

**② 测试加载 `spring.xml`**

- 调用栈显示：**按 `ServletContextResource` 来加载。**
- **具体实现最终使用 `MockServletContext#getResourceAsStream` 来加载文件。**
- 继续跟踪加载位置相关代码 **`getResourceLocation()`** —— **它会尝试从下面一些位置进行加载**（原文列出目录清单，未抽取）。

**③ 为什么找不到**

> **如果你仔细看这些目录，会发现这些目录都没有 `spring.xml`。**
> **或许你认为源文件 `src/main/resource` 下面不是有一个 `spring.xml` 么？那上述位置中的 `classpath:resources` 不就能加载了么？那你肯定是忽略了一点：**
> **当程序运行起来后，`src/main/resource` 下的文件最终是不带什么 `resource` 的** —— **可以直接查看编译后的目录（本地编译后是 `target\classes` 目录）。**

⇒ **最终在所有目录中都找不到 `spring.xml`，报错位于 `ServletContextResource#getInputStream` 中。**

| 场景 | Resource 类型 | 加载实现 |
|---|---|---|
| **`main()` 启动** | **`ClassPathResource`** | **`ClassPathResource#getInputStream`** |
| **测试运行** | **`ServletContextResource`** | **`MockServletContext#getResourceAsStream`** |

> [!warning] 易错点（核心）
> **`src/main/resources` 编译后直接落到 `target\classes` 根下，路径里不再有 `resources` 这一层。** 所以测试的 `ServletContextResource` 去 `classpath:resources/` 找是找不到的。

#### 问题修正

**方式一：在加载目录上放置 `spring.xml`**

> **就本案例而言，加载目录有很多，修正方式也不少：**
> - **建立一个 `src/main/webapp`，然后把 `spring.xml` 复制一份进去；**
> - **也可以在 `/src/main/resources` 下面再建立一个 `resources` 目录，然后放置进去。**

**方式二：在 `@ImportResource` 使用 classpath 加载方式**

> **一旦按上述方式修正后，你会发现它加载的资源已经不再是 `ServletContextResource`，而是和应用程序一样的 `ClassPathResource` —— 这样自然可以加载到了。**

- 补充：**可以通过 Spring 官方文档了解不同加载方式的区别**（原文给出参考链接，未抽取）。

### 5.2 案例 2：容易出错的 Mock

> [!note] 现象
> - **Spring Test 运行起来非常缓慢 —— 寻根溯源，主要是因为很多测试都启动了 Spring Context。**
> - 复现：**在 Spring Boot 程序中写几个被测试类，然后分别写出对应的测试类；在这些测试类中都使用了 `@MockBean`。**
> - **批量运行测试 ⇒ Spring Context 果然会被运行多次。**

#### 案例解析

**① Context 缓存机制**

- **正常情况下运行一个测试不会重新创建 Spring Context —— 因为 Spring Test 使用了 Context 的缓存以避免重复创建。**
- 缓存逻辑见 **`DefaultCacheAwareContextLoaderDelegate#loadContext`。**

> **缓存的 Key 是 `MergedContextConfiguration`。**
> **所以一个测试要不要启动一个新的 Context，取决于根据这个测试 Class 构建的 `MergedContextConfiguration` 是否相同 —— 而是否相同取决于它的 `hashCode()` 实现。**
>
> **只要上述元素中的任何一个不同，都会导致一个 Context 被重新创建出来。**

**② 本案例的直接原因**

- **为什么会创建新 Context 而不是复用？根源在于两个测试的 `contextCustomizers` 这个元素不同**（可调试对比）。

| 测试类 | MergedContextConfiguration |
|---|---|
| **`ServiceOneTests`** | （示例，未抽取） |
| **`ServiceTwoTests`** | （示例，未抽取） |

> **两者 `MergedContextConfiguration`（即 Context Cache 的 Key）的 `ContextCustomizer` 不同 ⇒ Context 没有共享。**

**③ `ContextCustomizer` 是怎么被创建的**

- **运行一个测试（`testClass`）时，会使用 `MockitoContextCustomizerFactory#createContextCustomizer` 创建一个 `ContextCustomizer`。**
- **创建过程由 `DefinitionsParser` 解析这个测试 Class**：**如果该 Class 中包含 `@MockBean` 或 `@SpyBean` 标记，则将对应标记转化为 `MockDefinition`，最终添加到 `ContextCustomizer` 中**（解析过程参考 **`DefinitionsParser#parse`**）。

> [!note] 根本原因（必背）
> **Spring Context 重新创建的根本原因在于使用了 `@MockBean` 且（不同测试间）不同 ⇒ 构建的 `MergedContextConfiguration` 不同 ⇒ 作为 Cache 的 Key 不同 ⇒ Context 不能被复用 ⇒ 被重新创建。**

#### 问题修正

> **其实这种缓慢是使用 `@MockBean` 带来的一个正常现象。**

| 提速方案 | 做法 |
|---|---|
| 一 | **尝试使用 Mockito 去手工实现类似的功能**（不用 `@MockBean`） |
| **二** | **把相关的 `MockBean` 都定义到一个地方去** —— **重新运行测试，你会发现 Context 只会被创建一次** |

> [!warning] 易错点
> **`@MockBean` 会让 Spring Context 缓存失效**（因为它进 `MergedContextConfiguration` 的 `contextCustomizers`，参与 Cache Key 的 `hashCode`）。测试类越多、Mock 组合越不同 ⇒ **Context 重建次数越多 ⇒ 测试越慢**。

---

## 复习检查清单

> [!question] 自测（合上讲义能答出来才算过关）
> 1. 为什么 `StringRedisTemplate` 存的数据 `RedisTemplate` 取不到？key 序列化走的哪个方法？两者的 key 序列化器分别是什么？
> 2. Spring Data 的三条"重点回顾"是什么？
> 3. Spring Data Cassandra 默认的一致性级别是什么？Cassandra 的 R + W > N 原则是什么？为什么 `LOCAL_ONE` 会读空？改成什么？
> 4. 为什么会出现 4 份 40M 的 Metadata？（两个因素相乘）
> 5. 子类 `@Bean` 方法覆盖父类同名方法时会怎样？方法名不同会怎样？
> 6. `CqlSessionFactoryBean#afterPropertiesSet` 里创建了哪两个 Session？
> 7. Spring 事务的两种配置方式？`TransactionInterceptor` 继承什么、实现什么接口？
> 8. `rollbackOn()` 的两层判断分别是什么？`DefaultTransactionAttribute#rollbackOn` 认哪两种异常类型？
> 9. 抛 checked `Exception` 时怎么让事务回滚（两种方式）？哪种更推荐、为什么？
> 10. 为什么 private 方法上的 `@Transactional` 不生效？（两个条件：`publicMethodsOnly` 默认值、`Modifier.isPublic`；`PUBLIC/PRIVATE/PROTECTED` 的常量值）
> 11. 除了 private，还有什么情况会让事务注解失效（自调用）？怎么解决？
> 12. `propagation` 有哪 7 种？默认是什么、含义是什么？
> 13. 嵌套事务中 `processRollback()` 区分哪三种情况？`REQUIRED` 下走哪种？`isGlobalRollbackOnParticipationFailure()` 默认值是什么、含义是什么？
> 14. "Transaction rolled back because it has been marked as rollback-only" 是怎么产生的（完整链路）？
> 15. `rollbackOnly` 标志位存在哪里（`ConnectionHolder`？哪个类的哪个属性）？
> 16. 嵌套事务想让内层独立回滚，传播属性改成什么？为什么（`isNewTransaction()` 返回 true）？
> 17. `AbstractRoutingDataSource` 的三个关键属性？`afterPropertiesSet()` 做什么？`determineCurrentLookupKey()` 返回什么、怎么用？
> 18. 数据源切换 AOP 为什么要加 `@Order(1)`？不加会怎样？
> 19. `DataSourceTransactionManager#doBegin()` 什么时候拿到连接（为什么必须在切数据源之后）？
> 20. 用 `RestTemplate` 提交表单，为什么 `HashMap` 会变成 JSON？`FormHttpMessageConverter#canWrite` 要求什么类型？
> 21. URL 格式定义中 Query 与 Fragment 分别是什么？`#` 之后的 `#2` 为什么丢了？
> 22. `UriComponentsBuilder#fromUriString` 与 `fromHttpUrl` 的区别？
> 23. 多次 URL Encode 是怎么发生的（两次分别在哪）？怎么避免？
> 24. 为什么 `main()` 能加载 `spring.xml` 而测试加载不到？两种 Resource 类型分别是什么？
> 25. 编译后 `src/main/resources` 下的文件落在哪里？为什么 `classpath:resources` 找不到？
> 26. 测试加载不到资源文件的两种修正方式？
> 27. Spring Test 的 Context 缓存 Key 是什么？`hashCode` 由哪些元素决定？
> 28. 为什么 `@MockBean` 会导致 Context 重建（`MockitoContextCustomizerFactory`、`DefinitionsParser`、`contextCustomizers`）？
> 29. 测试提速的两种方案？
> 30. 本讲标注的原文笔误有哪些（`LOCAL_QURAM`/`LOCAL_QUARM`、"Spring Data Redis" 应为 Cassandra、问题修正第 1/2 点重复）？

## 相关笔记

- **Spring**
- [[Spring Boot]]
- [[Redis]]
- **Cassandra**
- [[MyBatis]]
- [[Commons-HttpClient]]
- [[Servlet]]
- **JMX**
- **Java并发**
