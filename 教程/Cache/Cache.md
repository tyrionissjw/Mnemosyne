---
title: "Java 缓存：Spring Cache / KeyGenerator / Ehcache / JCache"
source: "fc191d0fba9824dd.txt; 4ed0905cd875ac08.txt; 0f2af5af72126f16.txt"
author: ""
tags:
  - Java/缓存
  - Spring/Cache
  - Ehcache
  - JCache
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 2789
---

# Java 缓存：Spring Cache / KeyGenerator / Ehcache / JCache

> [!abstract] 全篇主线
> 本合集覆盖内存/应用级缓存的**四个层面**，从"怎么用"到"底层实现"自顶向下：
>
> | 成员文档 | 层面 | 内容 |
> |---|---|---|
> | **A Guide To Caching in Spring** | 使用层 | `@EnableCaching`、`@Cacheable` / `@CacheEvict` / `@CachePut` / `@Caching` / `@CacheConfig`、条件缓存 |
> | **Spring Cache – Creating a Custom KeyGenerator** | 关键环节 | `KeyGenerator` 默认实现的坑 + 自定义方式 |
> | **Introduction To Ehcache** | 实现层 | **Ehcache** 的配置、作为 Spring 缓存提供者 |
> | **Introduction to JCache** | 标准层 | **JSR 107**（**JCache**）标准 API |
>
> 一句话：**Spring Cache 是抽象（一组注解），Ehcache / JCache 是它的具体实现或标准**。前者决定"怎么声明缓存行为"，后者决定"数据真正存在哪、怎么过期"。

> [!warning] 语料说明
> 四篇均为纯文本大纲，**所有代码块（Maven 坐标、Java 配置、XML 配置）在抽取中丢失**。
> 凡为便于复习补出的坐标 / 代码 / API，统一置于 `> [!note] 补充` 块中，不与原文混淆。

> [!warning] 原文编号异常（原样保留）
> - 第一篇：**缺第 1 节**（从 `2. Enable Caching` 开始）。
> - 第二篇：**缺第 1 节**（从 `2. KeyGenerator` 开始）。
> - 第一篇 2. 节出现拼写 "**ache-Manager**"（应为 cache-manager）、"SpringEL" 等，保留原文。

> [!tip] 复习建议
> 三个最容易记混的点，务必区分：
> 1. **`@Cacheable`**（先查缓存，没有才执行） vs **`@CachePut`**（总是执行，然后把结果写进缓存）；
> 2. **`condition`**（看**入参**，决定要不要缓存） vs **`unless`**（看**返回值**，决定要不要缓存）；
> 3. **默认 `KeyGenerator` 只看参数** → 同参数个数的不同方法会**互相串key**。

## 目录概览

| 编号 | 小节 | 所属文档 |
|---|---|---|
| 2 | Enable Caching | Caching in Spring |
| 3.1-3.5 | `@Cacheable` / `@CacheEvict` / `@CachePut` / `@Caching` / `@CacheConfig` | Caching in Spring |
| 4.1-4.2 | Condition Parameter / Unless Parameter | Caching in Spring |
| 5 | Declarative XML-based Caching | Caching in Spring |
| 2 | KeyGenerator（缺 1） | Custom KeyGenerator |
| 3 | Custom KeyGenerator | Custom KeyGenerator |
| （后续） | Introduction To Ehcache | Ehcache |
| （后续） | Introduction to JCache | JCache |

---

## 第一篇 A Guide To Caching in Spring

### 2. Enable Caching（本篇缺第 1 节）

原文要点：

1. **通过 `@EnableCaching` 注解在任意 class**（通常是 `@Configuration` 类）。
2. **也可通过 XML 启用 Cache**；**使用 XML 更灵活**，**可以指定自己的 `Cache-Manager`、`Cache-Resolver`、`Error-Handler`**（原文写作 `ache-Manager`，笔误）。

> [!warning] 原文笔误标注
> "自己的 **ache-Manager**" 应为 **Cache-Manager**。保留原文写法。

> [!note] 核心考点：两种启用方式 + XML 的三项可定制
> ```java
> @Configuration
> @EnableCaching                     // ① 注解方式：加在任意配置类上
> public class AppConfig { }
> ```
> ```xml
> <!-- ② XML 方式 -->
> <cache:annotation-driven
>       cache-manager="myCacheManager"     <!-- 指定自己的 CacheManager -->
>       cache-resolver="myCacheResolver"   <!-- 指定自己的 CacheResolver -->
>       error-handler="myErrorHandler"/>   <!-- 指定自己的 ErrorHandler -->
> ```
> | 可定制项 | 作用 |
> |---|---|
> | **`CacheManager`** | 管理多个 Cache 实例（决定底层用什么存储） |
> | **`CacheResolver`** | **运行时决定用哪个 Cache**（比静态指定 cache name 更灵活） |
> | **`ErrorHandler`** | 缓存操作（如 Redis 宕机）抛异常时的处理策略，**决定要不要吞掉异常让业务继续** |
>
> ⇒ 原文说"**XML 更灵活**"，指的就是能直接指定这三个扩展点；注解方式要达到同样效果需实现 `CachingConfigurer`。

### 3. Use Caching With Annotations

#### 3.1 @Cacheable

原文要点：

1. **最简单的方式让方法启用 cache，是使用 `@Cacheable` 注解**，**其中参数是存储数据的 cache 的名称**。
2. **下面方法会在调用前先检查 cache address，如果没有缓存，那么会调用该方法并将结果加入缓存**。
3. **也支持多个 cache**：**这种情况下，任何一个缓存中有数据就会直接返回，不会调用方法**。
4. **同时可以为其指定 key**：**`key` 属性用于指定 Spring 缓存方法返回结果时对应的 key**；**该属性支持 SpringEL 表达式**。
5. 示例：**缓存的 key 为参数 `id` 的值**。
6. **如果不指定 key，其默认生成策略是**：
   - **如果方法没有参数，则使用 `0` 作为 key**；
   - **如果只有一个参数，则使用该参数作为 key**；
   - **如果参数多于一个，则使用所有参数的 `hashCode` 作为 key**。

> [!note] 核心考点一：执行语义（必背）
> ```
> 调用方法 → 先按 key 查 cache
>   ├── 命中 → 直接返回值（方法体根本不执行）
>   └── 未命中 → 执行方法体 → 返回值写入 cache → 返回
> ```
> ```java
> @Cacheable("address")                  // ① 单一 cache
> public String getAddress(long id) { ... }
>
> @Cacheable({"address", "directory"})   // ② 多个 cache：任一个命中即返回
> public String getAddress(long id) { ... }
>
> @Cacheable(value = "address", key = "#id")   // ③ 用 SpEL 指定 key
> public String getAddress(long id) { ... }
> ```
> **多 cache 的语义很容易记错**：**"任何一个缓存中有数据就会直接返回"**——即多个 cache 之间是**或**关系，且**会同时在所有 cache 中写入**。

> [!note] 核心考点二：默认 key 生成策略三条（背下来）
> | 参数个数 | 默认 key |
> |---|---|
> | **0 个** | **`0`** |
> | **1 个** | **该参数本身** |
> | **>1 个** | **所有参数的 hashCode**（即 `new SimpleKey(params).hashCode()`） |
>
> SpEL 常用写法：
> | 写法 | 含义 |
> |---|---|
> | `#id` | 引用名为 id 的方法参数 |
> | `#p0` / `#a0` | 按位置引用第 1 个参数 |
> | `#root.targetClass` / `#root.methodName` | 目标类 / 方法名 |
> | `#result` | **仅在 `unless` / `@CachePut` 等场景可用**，代表返回值 |

> [!warning] 易错点（高频故障）
> - **同一个类内部方法自调用 `@Cacheable` 方法，缓存不生效**——Spring Cache 基于 **AOP** 代理，自调用不经过代理。
> - 对**返回 null / Optional.empty** 的结果要谨慎：不同 provider 行为不一致，可能把空值也缓存进去。
> - 忘记给不同业务用不同 cache name，会导致**不同方法的返回值互相污染**（详见第二篇 KeyGenerator 部分）。

#### 3.2 @CacheEvict

原文要点：

1. **我们不想把不经常使用的数据缓存，否则缓存会变得非常大**；**`@CacheEvict` 用于声明去移除一部分缓存，以便让新数据可以被加载进缓存**。
2. **`allEntries = true` 会清除该缓存所有数据**。
3. **清除缓存 first 中 key 为 `cacheKey` 的数据，`cacheKey` 是方法参数值**。
4. **也可通过注入 `CacheManager` 并调用 `clear` / `evict` 方法去移除缓存数据**：
   - **`clear` 方法会清除该缓存下所有缓存 entries**；
   - **`evict` 方法会基于该缓存的 key 移除数据**。
5. **移除系统所有缓存**。
6. **自动移除**（原文提及，内容缺失）。

> [!note] 核心考点：三种清除粒度
> ```java
> @CacheEvict(value = "first", key = "#cacheKey")   // ① 按 key 清除单条
> public void update(String cacheKey) { ... }
>
> @CacheEvict(value = "first", allEntries = true)   // ② 清空整个名为 first 的缓存
> public void reload() { ... }
> ```
> ```java
> @Autowired CacheManager cacheManager;             // ③ 编程式
> cacheManager.getCache("first").clear();           //    清该 cache 下全部 entries
> cacheManager.getCache("first").evict("key1");     //    按 key 移除单条
> ```
> | 动作 | 效果 |
> |---|---|
> | `@CacheEvict(key=...)` | 删一条 |
> | `@CacheEvict(allEntries=true)` | **清空该 cache** |
> | `cacheManager.getCache(x).clear()` | 清空该 cache（等价于 allEntries） |
> | `cacheManager.getCache(x).evict(key)` | 删一条（等价于指定 key） |
> | 遍历所有 cache 再 clear | **移除系统所有缓存** |
>
> **为什么必须清理：** 原文第一句就是动机——**不常用数据滞留会让缓存无限膨胀**；同时脏数据不清除会导致读到旧值。

> [!warning] 易错点
> `@CacheEvict` 默认在**方法成功返回之后**执行清除（`beforeInvocation = false`）。**如果方法抛异常，缓存不会被清除**——期望"无论如何都删"时要显式设 **`beforeInvocation = true`**。

#### 3.3 @CachePut

- **该注解用于将数据放入缓存**；**下面方法会执行，并将结果放入缓存 address**。

> [!note] 核心考点：`@Cacheable` vs `@CachePut`（必背对照）
> | 注解 | 是否先查缓存 | 方法体是否执行 | 是否写入缓存 |
> |---|---|---|---|
> | **`@Cacheable`** | **是**（命中则跳过） | 可能不执行 | 是（未命中时写入） |
> | **`@CachePut`** | **否** | **总是执行** | **总是写入（覆盖）** |
>
> ```java
> @CachePut(value = "address", key = "#id")
> public String updateAddress(long id, String addr) { ... }   // 一定执行，并把新值刷进缓存
> ```
> **典型用法**：`@CachePut` 用于**更新/保存**类操作——"我刚改了数据，请顺便把缓存也更新成最新的"，避免下次还读到旧值。

> [!warning] 易错点
> 在同一个方法上同时用 `@Cacheable` 和 `@CachePut`（同 key）会让"先查"的语义失效；更新场景应只用 `@CachePut`，或搭配 `@CacheEvict`。

#### 3.4 @Caching

原文要点：

1. **不支持在一个方法上面使用多个相同类型注解**（Java 不允许重复注解），**下面代码编译错误**（代码块丢失）。
2. **可使用 `@Caching` 将它们封装即可**。

> [!note] 核心结论：为什么需要 `@Caching`
> ```java
> // ❌ 编译错误：同一个 @CacheEvict 不能使用两次
> @CacheEvict(value = "first", key = "#a")
> @CacheEvict(value = "second", key = "#b")
> public void clearBoth(...) { }
>
> // ✅ 用 @Caching 作为容器封装
> @Caching(evict = {
>         @CacheEvict(value = "first",  key = "#a"),
>         @CacheEvict(value = "second", key = "#b")
> })
> public void clearBoth(...) { }
> ```
> `@Caching` 的三个属性：`cacheable = {}` / `put = {}` / `evict = {}`，分别容纳 `@Cacheable` / `@CachePut` / `@CacheEvict` 数组。

#### 3.5 @CacheConfig

原文要点：

1. **在类上面统一通过 `@CacheConfig` 声明一些通用属性**，**方法上就不用重复声明**。
2. **下面代码在类上面通过 `@CacheConfig` 注解声明缓存名称**，**下面方法上的注解就无需再声明**（代码块丢失）。

> [!note] 核心结论
> ```java
> @CacheConfig(cacheNames = "address")          // 类级：统一的 cache 名
> public class AddressService {
>     @Cacheable                                // 方法级：无需再写 value/cacheNames
>     public String get(long id) { ... }
>     @CachePut(key = "#id")                    // 同样继承 "address"
>     public String update(long id) { ... }
> }
> ```
> **收益**：消除每个方法重复写相同 cache 名的噪音；也便于统一调整缓存名。
> 它是**类级别的共享配置**，方法级别的同名属性**仍然可以覆盖**它。

### 4. Conditional Caching

#### 4.1 Condition Parameter

- **只有满足 `condition` 条件，才会把结果缓存**（判断所使用的**数据是输入参数**）。

> [!note] 核心考点
> ```java
> @Cacheable(value = "address", condition = "#id > 10")   // 只对 id>10 启用缓存
> public String getAddress(long id) { ... }
> ```
> **`condition` 的数据来源 = 输入参数**（所以这里只能用 `#id`、`#p0` 等参数引用，**不能**用 `#result`）。

#### 4.2 Unless Parameter

- **只有方法返回值满足 `unless` 中所添加的条件时，才会把结果缓存**（原文表述为"less... 才会"，准确含义是：**`unless` 条件成立时【不】缓存**）。
- **`condition` 和 `unless` 可用于所有缓存注解**。

> [!note] 核心考点：`condition` vs `unless`（必背）
> | 属性 | 判断依据 | 语义 | 可用变量 |
> |---|---|---|---|
> | **`condition`** | **入参** | **条件成立 → 才缓存** | `#paramName`、`#p0`（**不能用 `#result`**） |
> | **`unless`** | **返回值** | **条件成立 → 【不】缓存**（否决） | **`#result`** 与入参均可 |
>
> ```java
> @Cacheable(value = "address", unless = "#result == null")   // 返回 null 时不缓存
> public String find(long id) { ... }
> ```
> **记忆法**：`condition` 是"准入"（看入参），`unless` 是"排除"（看返回值）。两者**都能用在所有缓存注解上**。

> [!warning] 易错点
> 在 `condition` 里写 `#result` 是无效/报错的——因为它是在**方法执行前**判定的，那时还没有返回值。**判断返回值要用 `unless`。**

### 5. Declarative XML-based Caching

> [!warning] 原文此处缺失
> 只有标题，无正文。

> [!note] 补充：XML 声明式缓存（复习用）
> ```xml
> <cache:advice id="cacheAdvice">
>     <cache:caching cache="address">
>         <cache:cacheable method="getAddress" key="#id"/>
>         <cache:cache-put  method="updateAddress" key="#id"/>
>         <cache:cache-evict method="reload" all-entries="true"/>
>     </cache:caching>
> </cache:advice>
> <aop:config>
>     <aop:advisor advice-ref="cacheAdvice" pointcut="execution(* com.example.*Service.*(..))"/>
> </aop:config>
> ```
> 与注解方式的差别：**缓存行为与业务代码彻底解耦**（不用改 Java 源码就能配），适合无法修改源码或需要集中治理的场景；代价是配置冗长、易与方法名重构脱节。

---

## 第二篇 Spring Cache – Creating a Custom KeyGenerator

> [!tip] 本篇定位
> 解决 3.1 留下的隐患：**默认 key 只看方法参数**，因此不同方法之间可能互相串 key。

### 2. KeyGenerator（本篇缺第 1 节）

原文要点：

1. **`KeyGenerator` 用于给 cache 中每个数据生成一个 key 便于查询**，即 `@Cacheable(value="xxx", key="xxx")` 中的 key。
2. **默认实现是 `SimpleKeyGenerator`**，**它使用方法参数去生成 key**。
3. **这意味着：如果两个方法有相同的 cache name 并且相同的参数个数/类型，可能会有冲突，导致执行第二个方法时命中第一个方法的缓存**。

> [!note] 核心考点（必须理解，这是自定义 KeyGenerator 的唯一原因）
> ```java
> @Cacheable("books")
> public Book findBook(long id) { ... }        // key = SimpleKey(1001L)
>
> @Cacheable("books")
> public Author findAuthor(long id) { ... }    // key = SimpleKey(1001L) ← 撞车！
> ```
> | 条件 | 后果 |
> |---|---|
> | 相同 cache name | 同一个 Map/region |
> | + 相同参数个数与类型 | `SimpleKey` **内容完全相同** |
> | ⇒ | **调用第二个方法时会命中第一个方法的缓存**（返回错误类型，通常抛 `ClassCastException`） |
>
> **根因**：`SimpleKeyGenerator` **不把方法名/类名纳入 key**。这与 3.1 描述的默认策略（1 个参数就直接用该参数）完全一致——它是**基于参数**而非**基于方法签名**的。

> [!warning] 易错点
> 这类冲突在**开发阶段往往不暴露**（参数值不同），只在"恰好同样的参数值"时才爆炸，属于典型的**偶发、难复现**故障。防范办法：不同业务用不同 cache name，或自定义 KeyGenerator。

### 3. Custom KeyGenerator

原文要点：

1. **需要实现 `KeyGenerator` 接口中的方法**（代码块丢失）。
2. **一个实现例子**（代码块丢失）。
3. **两种使用方式**：
   - **第一种：在 `ApplicationConfig` 中声明一个 bean**；**如果要定制 `KeyGenerator`，`ApplicationConfig` 类还需要扩展 `CachingConfigurerSupport`**。
   - **第二种：仅在某个方法中使用**（代码块丢失）。

> [!note] 补充：实现 + 两种用法
> ```java
> public class MyKeyGenerator implements KeyGenerator {
>     @Override
>     public Object generate(Object target, Method method, Object... params) {
>         return method.getName() + "_" + Arrays.deepHashCode(params);   // 纳入方法名！
>     }
> }
> ```
> **用法一（全局生效）**：
> ```java
> @Configuration
> @EnableCaching
> public class ApplicationConfig extends CachingConfigurerSupport {     // ① 必须继承
>     @Override
>     public KeyGenerator keyGenerator() {
>         return new MyKeyGenerator();                                  // ② 覆盖默认 keyGenerator
>     }
> }
> ```
> **用法二（单个/局部生效）**：
> ```java
> @Cacheable(value = "books", keyGenerator = "myKeyGenerator")          // 引用 bean 名
> public Book findBook(long id) { ... }
> ```
>
> **关键 API**：`generate(Object target, Method method, Object... params)` —— 注意它**同时拿到了 `target` 与 `method`**，正是这两个参数让我们能把"类名 + 方法名"写进 key，从根本上避免 2. 节的冲突。

> [!note] 关键结论：两种方式的取舍
> | 方式 | 生效范围 | 需要 `CachingConfigurerSupport`？ |
> |---|---|---|
> | ① 声明 bean + 继承 `CachingConfigurerSupport` | **全局默认**，所有未显式指定的地方 | **必须**（原文明确要求） |
> | ② 在 `@Cacheable(keyGenerator="xxx")` 里引用 | **仅该方法** | 不需要 |
>
> **为什么全局方式要继承 `CachingConfigurerSupport`？** 因为 Spring 是通过 `CachingConfigurer` 这个回调接口来获取"默认 KeyGenerator"的——不继承并覆盖 `keyGenerator()`，你声明的那个 bean **只是个普通 bean，不会被用作默认值**。

---

## 第三篇 Introduction To Ehcache

> [!tip] 本篇定位
> 从"抽象"下沉到"实现"：**Ehcache** 是纯 Java 的开源缓存库，可作为 Spring Cache 的底层 provider。
> 本篇讲三件事：**怎么配（Java API / XML）、怎么落盘（Disk Persistence）、怎么过期（Expiry）**。

> [!warning] 原文编号异常（原样保留）
> 本篇编号序列为 **`2, 3(3.1/3.2), 5(5.1/5.2)`** —— **缺第 1 节、缺第 4 节**（3 之后直接到 5），不做重排。

### 2. Maven Dependencies

> [!warning] 原文此处缺失
> 只有标题，**坐标丢失**，不做伪造。

> [!note] 补充：坐标（复习用）
> ```xml
> <dependency>
>     <groupId>org.ehcache</groupId>
>     <artifactId>ehcache</artifactId>
>     <version>3.10.8</version>
> </dependency>
> ```
> 若在 Spring 里作为 CacheManager，Spring Boot 可加 `spring-boot-starter-cache` + 上述 ehcache（`spring.cache.type=ehcache` 并指定 `ehcache.xml`）。

### 3. Cache Configuration

- **Ehcache 有两种配置方法**：
  1. **通过 POJO，利用 Ehcache Java API 配置**；
  2. **通过 XML**。

> [!note] 核心结论：两种方式等价，取舍在"要不要重新编译"
> | 方式 | 载体 | 特点 |
> |---|---|---|
> | **Java API / POJO** | Java 代码（Builder 风格） | 类型安全、IDE 可跳转；改配置要重编译 |
> | **XML** | `ehcache.xml` | 运维可改、按环境切换无需重编译 |

#### 3.1 Java Configuration

原文要点：

1. **首先定义 Ehcache `CacheManager` 对象，通过 `CacheManagerBuilder.newCacheManagerBuilder().build()`**。
2. **在使用 cache 前，需要通过 `init()` 方法初始化 cache manager**。
3. **这个 cache 仅仅是将 integer key 映射为 integer value**（由配置第 13-15 行定义，代码块丢失）。
4. **通过 `CacheManager` 的 `getCache()` 方法获取对应 cache**。

> [!note] 补充：完整骨架（严格对应原文的三步）
> ```java
> CacheManager cacheManager = CacheManagerBuilder.newCacheManagerBuilder()   // ① builder
>         .withCache("preConfigured",                                        //    定义 cache
>                 CacheConfigurationBuilder.newCacheConfigurationBuilder(
>                         Integer.class, Integer.class,                      //    key/value 都是 Integer
>                         ResourcePoolsBuilder.heap(100)))                   //    堆内 100 条
>         .build();
> cacheManager.init();                                                       // ② 必须 init
>
> Cache<Integer, Integer> preConfigured =                                    // ③ 按名取 cache
>         cacheManager.getCache("preConfigured", Integer.class, Integer.class);
> ```
> | 要点 | 说明 |
> |---|---|
> | **`CacheManagerBuilder.newCacheManagerBuilder().build()`** | 构造 `CacheManager` 的**唯一推荐入口**（Builder 模式） |
> | **`cacheManager.init()`** | **必须显式调用**，否则 cache 不可用（这是最容易漏的一步） |
> | **`CacheConfigurationBuilder.newCacheConfigurationBuilder(K, V, pools)`** | 指定 **key/value 类型**（本例都是 `Integer`）+ 资源池大小 |
> | **`cacheManager.getCache(name, K, V)`** | 按名字 + 泛型类型取出 cache（类型不匹配会报错） |
> | 结束使用 | `cacheManager.close()` 释放资源 |

> [!warning] 易错点
> - **忘了 `init()`** → 后续 `getCache()` 得到 null 或抛异常；这是 Ehcache 3.x 相对 2.x 的常见迁移坑。
> - `getCache()` 的**泛型必须和配置时的 K/V 一致**，否则抛 `IllegalArgumentException`。

#### 3.2 XML Configuration

> [!warning] 原文此处缺失
> 只有标题，**XML 片段丢失**，不做伪造。

> [!note] 补充：与 3.1 等价的 XML
> ```xml
> <config xmlns="http://www.ehcache.org/v3">
>     <cache alias="preConfigured">
>         <key-type>java.lang.Integer</key-type>
>         <value-type>java.lang.Integer</value-type>
>         <heap unit="entries">100</heap>
>     </cache>
> </config>
> ```
> ```java
> CacheManager cacheManager = CacheManagerBuilder.newCacheManager(
>         new XmlConfiguration(getClass().getResource("/ehcache.xml")));
> cacheManager.init();
> ```
> 对比 3.1：**Java API 里的 `CacheConfigurationBuilder` ↔ XML 里的 `<cache>` 节点**，两者的概念一一对应（key-type / value-type / heap）。

### 5. Other Ehcache Configuration Options（本篇缺第 4 节）

#### 5.1 Disk Persistence

原文要点：

1. **如果有许多值需要存储在 cache 上，我们可以存储一部分到硬盘上**。
2. **使用 `PersistentCacheManager` 而不是 `CacheManager`**（原文写为"使用 PersistentCacheManager 而不是 CacheManager 去"，末尾缺字）。
3. **允许 10 个元素存储在内存，之后会在硬盘分配 10MB 去存储**。

> [!note] 核心考点：分层存储（tiering）
> ```java
> PersistentCacheManager persistentCacheManager =
>         CacheManagerBuilder.newCacheManagerBuilder()
>             .with(CacheManagerBuilder.persistence("/path/to/data"))      // ① 落地目录
>             .withCache("persistentCache",
>                 CacheConfigurationBuilder.newCacheConfigurationBuilder(
>                         Integer.class, String.class,
>                         ResourcePoolsBuilder.newResourcePoolsBuilder()
>                                 .heap(10, EntryUnit.ENTRIES)             // ② 内存 10 条
>                                 .disk(10, MemoryUnit.MB)))               // ③ 磁盘 10 MB
>             .build(true);                                                // build(true) = init
> ```
> | 层 | 容量 | 单位 | 特点 |
> |---|---|---|---|
> | **heap（堆内存）** | **10**（元素个数） | `EntryUnit.ENTRIES` | 最快，但受 GC 与 `-Xmx` 限制 |
> | **disk（磁盘）** | **10 MB** | `MemoryUnit.MB` | 慢得多，但容量大、**可跨进程重启持久化** |
>
> **两条硬规则**：
> 1. 想用磁盘层，**必须用 `PersistentCacheManager`**（普通 `CacheManager` 没有磁盘层）；
> 2. 必须调用 `CacheManagerBuilder.persistence(目录)` 指定**数据落地路径**。
>
> **注意**：Ehcache 3 的磁盘层是 **offheap/disk tier**，数据需**序列化**才能落盘。

> [!warning] 易错点
> - 磁盘层要求 value 可被序列化（否则运行时报序列化错误）；
> - 磁盘容量单位大写成 GB 而 heap 用 entries，**单位写错会导致容量天差地别**；
> - 多进程共用同一 persistence 目录会**锁冲突**。

#### 5.2 Data Expiry

- **为缓存设计过期时间，通过 `withExpire`**（原文写为 "withExpire"，实际 API 为 **`withExpiry`**，属笔误）。

> [!warning] 原文笔误标注
> 原文写作 **`withExpire`**，Ehcache 3 的实际方法名是 **`withExpiry`**（对应策略接口 `ExpiryPolicy`）。保留原文写法并说明。

> [!note] 补充：过期策略三种
> ```java
> CacheConfigurationBuilder.newCacheConfigurationBuilder(
>         Integer.class, String.class, ResourcePoolsBuilder.heap(100))
>     .withExpiry(ExpiryPolicyBuilder.timeToLiveExpiration(Duration.ofSeconds(20)));  // TTL = 20s
> ```
> | 策略 | Builder 方法 | 语义 |
> |---|---|---|
> | **TTL（Time To Live）** | `timeToLiveExpiration(duration)` | **自创建起**超过该时长即过期 |
> | **TTI（Time To Idle）** | `timeToIdleExpiration(duration)` | **最后一次访问后**闲置超过该时长即过期 |
> | **不过期** | `noExpiration()` | 永不过期（受容量淘汰约束） |
>
> ⇒ 与第 3 节的配置链路串联就是：`CacheConfigurationBuilder ... .withExpiry(...)`，**过期策略是 cache 配置的一部分**，与 heap/disk 容量并列。

> [!note] 补充：与 Spring Cache 的衔接
> Spring Cache 只提供 `@Cacheable` 那层抽象，**过期/容量/持久化统统由 provider 配置决定**（即本篇内容）。
> 因此"我想让某个缓存 5 分钟失效"这句话，**不能**在 Spring 注解里实现，必须在 `ehcache.xml`（或 Java 配置）里配 TTL——**这是把抽象与实现分清的最典型例子**。

---

## 第四篇 Introduction to JCache

> [!tip] 本篇定位
> 回到"标准"层：**JCache = JSR 107**（Java Temporary Caching API），它是**缓存领域的官方标准 API**。
> 关系类比：JCache 之于缓存，就像 [[JDBC]] 之于数据库、**CDI** 之于依赖注入——**定义接口 + Late binding 到实现**。
> 本篇编号完整度：`2,3,4(4.1),5,6,7,8`（**缺第 1 节**，原文如此）。

### 2. Maven Dependencies

原文两点：

1. **JCache API**（`javax.cache:cache-api`）。
2. **API 实现**（需要额外引入一个 JCache 实现）。

> [!note] 补充：坐标（复习用）
> ```xml
> <!-- ① JCache API（标准接口）——编译期依赖 -->
> <dependency>
>     <groupId>javax.cache</groupId>
>     <artifactId>cache-api</artifactId>
>     <version>1.1.1</version>
> </dependency>
> <!-- ② 一个具体实现（实现才是运行期干活的） -->
> <dependency>
>     <groupId>org.ehcache</groupId>
>     <artifactId>ehcache</artifactId>
>     <version>3.10.8</version>
> </dependency>
> ```
> 这里与第三篇 **Ehcache** 直接连通：**Ehcache 3 是 JCache 的一个实现**。同样可作为实现的还有 Hazelcast、Caffeine(jcache)、Infinispan 等。

> [!note] 核心考点
> 必须引**两个**依赖：**API（接口）+ Implementation（实现）**。少了实现，运行时抛"找不到 provider"；少了 API，编译不了。这正是 **SPI** 式结构的又一次出现。

### 3. JCache Implementations

原文要点：

1. **JCache 可以有不同的实现**（清单丢失）。
2. **不推荐在生产环境使用第一个，因为有并发 bug**（原文所指实现不明，但结论明确）。

> [!note] 核心结论
> JCache 是**多实现**的标准，但**实现质量参差**：原文明确警告**第一个实现（可能是参考实现 RI）不建议在生产使用，存在并发缺陷**。
> ⇒ 选型原则：**标准带来可移植性，但不保证所有实现都生产可用**；选型时要看实现的成熟度、并发强度与社区活跃度。
> 典型可选实现：Ehcache、Hazelcast、Infinispan、Caffeine。

### 4. Main Components

#### 4.1 Cache

- **`Cache` 接口方法**（方法清单丢失）。

> [!note] 补充：`Cache<K,V>` 核心 API（对照 Spring 的 `@Cacheable` 语义来看）
> | 方法 | 语义 | 对应 Spring 概念 |
> |---|---|---|
> | `get(K)` / `getAll(Set<K>)` | 取单个/批量 | `@Cacheable` 的查询动作 |
> | `put(K,V)` | 写入（**条件**版本见下） | `@CachePut` |
> | `getAndPut(K,V)` | 写入并返回旧值 | — |
> | `remove(K)` / `removeAll()` | 删除单条 / 清空 | `@CacheEvict`（`key` / `allEntries`） |
> | `containsKey(K)` | 是否存在 | — |
> | `putIfAbsent(K,V)` / `replace(K,V)` / `remove(K,V)` | **原子条件操作**（CAS 语义） | Spring 注解无法表达，只能编程式用 |
> | `getAndRemove` / `getAndReplace` | 原子读改写 | — |
> | `invoke(K, EntryProcessor)` | 原子地对单条 entry 执行处理器（见第 6 节） | — |
> | `iterator()` / `clear()` | 遍历 / 清空 | — |
>
> **关键差异**：JCache 提供 **`putIfAbsent` / `replace` 等 CAS 语义的原子操作**，这是抽象层（Spring 注解）覆盖不到的能力。

### 5. Creating a Cache

原文三个组件：

1. **`CacheManager`**：**用于创建、配置和关闭 Cache 对象**。
2. **`CacheProvider`**：**允许创建和管理 `CacheManager` 的生命周期**。
3. **`Configuration`**：**用于配置 Cache**；**它有一个实现 `MutableConfiguration`**。

> [!note] 核心考点：三层对象 + 创建顺序
> ```
> Caching.getCachingProvider()        ← ① CacheProvider（启动/管理 CacheManager 生命周期）
>     └── provider.getCacheManager()  ← ② CacheManager（创建、配置、关闭 Cache）
>             └── manager.createCache(name, config)   ← ③ Cache
> ```
> ```java
> CachingProvider provider   = Caching.getCachingProvider();          // ① SPI 发现 provider
> CacheManager cacheManager  = provider.getCacheManager();
> MutableConfiguration<Long, String> config =
>         new MutableConfiguration<Long, String>()
>                 .setTypes(Long.class, String.class)                 // 泛型类型
>                 .setExpiryPolicyFactory(CreatedExpiryPolicy.factoryOf(Duration.ONE_MINUTE))  // 过期
>                 .setStoreByValue(false);                            // 按引用还是按值存
> Cache<Long, String> cache = cacheManager.createCache("simpleCache", config);  // ② 建 cache
> ```
> | 组件 | 职责 | 类比 |
> |---|---|---|
> | **`CachingProvider`** | 创建与管理 **`CacheManager` 的生命周期** | 驱动层（SPI 入口） |
> | **`CacheManager`** | **创建、配置、关闭 `Cache`** | Spring 的 `CacheManager` |
> | **`Configuration`**（`MutableConfiguration`） | **缓存的配置载体**（类型、过期策略、read-through 等） | Ehcache 的 `CacheConfiguration` |

> [!warning] 易错点
> 用**已存在的名字**再次 `createCache` 会抛 `CacheException`（"cache already exists"）；应先 `getCache(name)` 判空或用 try-catch。
> 另：`MutableConfiguration` 若不 `setTypes(...)`，运行时会按 `Object` 处理，容易在取用时 `ClassCastException`。

### 6. EntryProcessor

原文要点：

1. **`EntryProcessor` 用于自动修改 Cache 的内容，当通过 `get()` 获取 cache value 时**；
2. **需要继承 `EntryProcessor` 接口**（代码块丢失）。
3. **使用**（代码块丢失）。

> [!warning] 原文口径澄清
> 严格说，JCache 的用法是 **`cache.invoke(key, entryProcessor)`**（而不是"通过 `get()` 获取时自动修改"）。`invoke` 会**原子地**对每个 entry 执行处理器。

> [!note] 补充：EntryProcessor 的写法与价值
> ```java
> Cache.Entry<Long, String> entry = null;  // 由容器注入
>
> public class IncrementProcessor implements EntryProcessor<Long, Integer, Integer> {
>     @Override
>     public Integer process(MutableEntry<Long, Integer> entry, Object... args) {
>         Integer old = entry.getValue();
>         entry.setValue(old == null ? 1 : old + 1);   // 在服务端/ entry 上直接改
>         return entry.getValue();
>     }
> }
> // 使用
> Integer newValue = cache.invoke(1L, new IncrementProcessor());
> ```
> **为什么需要它？**（这是本节的核心价值）
> 普通 `get()` → 改 → `put()` 是**非原子的**，并发下会丢更新。
> `EntryProcessor` 把"读改写"搬到 **entry 本地执行**（在分布式缓存里甚至是**就近/服务端本地**），从而：
> - **避免网络往返**（不需要把值取到本地再写回）；
> - **保证原子性**（配合 entry 级锁）；
> - 与 4.1 的 `replace` / `putIfAbsent` 一样，属于"CAS 之上的更高级抽象"。

### 7. Event Listeners

原文要点：

1. **有 4 种 event 可以被监听**；**如果要监听某个，需要实现对应接口**。
2. **对应接口如：`CacheEntryCreatedListener`、`CacheEntryUpdatedListener`**（其余两个清单丢失）。
3. **Test**（测试代码丢失）。

> [!note] 补充：四种事件 × 对应接口
> | 事件 | 监听器接口 |
> |---|---|
> | **条目创建** | **`CacheEntryCreatedListener`** |
> | **条目更新** | **`CacheEntryUpdatedListener`** |
> | **条目删除** | `CacheEntryRemovedListener` |
> | **条目过期** | `CacheEntryExpiredListener` |
>
> ```java
> public class MyListener implements CacheEntryCreatedListener<Long, String>,
>                                    CacheEntryUpdatedListener<Long, String> {
>     @Override public void onCreated(Iterable<CacheEntryEvent<?,?>> events) { ... }
>     @Override public void onUpdated(Iterable<CacheEntryEvent<?,?>> events) { ... }
> }
> // 注册
> MutableCacheEntryListenerConfiguration<Long, String> conf =
>         new MutableCacheEntryListenerConfiguration<>(
>                 FactoryBuilder.factoryOf(MyListener.class), null, true, true);
> cache.registerCacheEntryListener(conf);
> ```
> **用途**：缓存变更审计、本地二级索引维护、统计/告警。
> **注意**：监听器回调是**成批的 Iterables**，且**可以同步/异步注册**；同步监听器抛异常会影响写操作。

> [!warning] 易错点
> 监听器回调里**不要做重 IO 或再次调用同一个 cache**（可能递归触发事件）；另外**过期事件的触发时机依赖实现的过期扫描策略**，通常不是精确的到点即发。

### 8. CacheLoader

- **用于从真实的存储中读取数据，然后在 Cache 中使用**（即 **read-through** 读穿模式）。
- **应用**（代码块丢失）。

> [!note] 核心结论：read-through（读穿）
> ```java
> public class MyCacheLoader implements CacheLoader<Long, String> {
>     @Override public String load(Long key) {          // ① 单个加载
>         return slowDao.findById(key);
>     }
>     @Override public Map<Long, String> loadAll(Iterable<? extends Long> keys) { ... }  // ② 批量
> }
> ```
> ```java
> MutableConfiguration<Long, String> config =
>         new MutableConfiguration<Long, String>()
>                 .setReadThrough(true)                                  // 开启读穿
>                 .setCacheLoaderFactory(FactoryBuilder.factoryOf(MyCacheLoader.class));
> ```
> | 模式 | 缓存未命中时 |
> |---|---|
> | **普通（cache-aside）** | 应用自己查 DB → `put` 进缓存 → 返回 |
> | **read-through（本篇）** | **CacheLoader 自动去真实存储加载**，应用无感知 |
>
> **收益**：业务代码只剩 `cache.get(key)`，加载逻辑与失效逻辑被收拢到一处；**避免"每个调用点都写一遍查库"**。
> **注意**：这里的关键是"从真实存储读"，即缓存作为 DB 的前置代理；与之对应的 **write-through** 需要 `CacheWriter`（本篇未展开）。

> [!question] 自测
> Spring 的 `@Cacheable` 与 JCache 的 read-through 差别在哪？（前者是**AOP 层面的方法结果缓存**，由 Spring 调用业务方法；后者是**缓存自身在 miss 时去加载**，由 CacheLoader 回调完成，业务代码甚至不知道缓存存在。）

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> **Spring Cache 抽象层**
> 1. 启用缓存有哪两种方式？XML 方式能额外指定哪三项？
> 2. `@Cacheable` 的执行语义是什么？（先查缓存，命中则跳过方法体）
> 3. 指定多个 cache 时命中规则是什么？（任一命中即返回）
> 4. 不指定 key 时的三条默认策略分别是什么？
> 5. `@CacheEvict` 的 `allEntries=true` 含义？编程式清除的两个方法分别是什么？
> 6. `clear()` 与 `evict(key)` 的区别？
> 7. `@Cacheable` 与 `@CachePut` 的核心区别是什么？
> 8. 为什么需要 `@Caching`？
> 9. `@CacheConfig` 解决什么问题？
> 10. `condition` 与 `unless` 分别依据什么判断？分别能否使用 `#result`？
>
> **KeyGenerator**
> 11. 默认 `KeyGenerator` 是什么？它依据什么生成 key？
> 12. 什么情况下会发生 key 冲突？后果是什么？
> 13. 自定义 `KeyGenerator` 要实现哪个方法？它的三个参数分别是什么？
> 14. 让自定义 KeyGenerator 全局生效需要做什么？（声明 bean + 继承 `CachingConfigurerSupport`）
> 15. 只在单个方法上生效要怎么指定？
>
> **Ehcache**
> 16. Ehcache 有哪两种配置方式？
> 17. 创建 `CacheManager` 的 builder 入口怎么写？使用前必须调用什么方法？
> 18. 如何按名获取一个 cache？
> 19. 想落盘必须用哪个 Manager？如何在配置里分配内存 10 条 + 磁盘 10MB？
> 20. 过期策略有哪几种？builder 方法分别是什么？
>
> **JCache**
> 21. JCache 对应哪个 JSR？为什么要同时引"API + 实现"两个依赖？
> 22. 原文对某个实现的态度是什么？为什么？
> 23. `CachingProvider` / `CacheManager` / `Configuration` 三者职责分别是什么？
> 24. `Cache` 接口里哪些方法提供了原子 CAS 语义？
> 25. `EntryProcessor` 解决什么问题？它比"get→改→put"强在哪？
> 26. 四种可监听事件及其对应接口分别是什么？
> 27. `CacheLoader` 实现的是哪种缓存模式？它带来的最大好处是什么？

## 相关笔记

- [[缓存]]
- **Spring Cache**
- **Ehcache**
- **JCache**
- **JSR 107**
- **AOP**
- **过期策略**
- [[序列化]]
- **SPI**
- **缓存穿透**
- **并发控制**
- [[Maven]]

