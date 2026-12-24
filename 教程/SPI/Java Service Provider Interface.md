---
title: "Java Service Provider Interface（SPI）"
source: "79eeb5fa6d4a0c8f.txt"
author: ""
tags:
  - Java/核心机制
  - Java/SPI
  - 插件化架构
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 1852
---

# Java Service Provider Interface（SPI）

> [!abstract] 全文主线
> 一篇 **SPI**（Service Provider Interface）机制教程，主线是**"概念 → 四个术语 → 生态实例 → 动手写一个三模块项目"**：
> **Java 6 引入的"发现并加载某个接口的给定实现"的机制 → `Service` / `SPI` / `Service Provider` / `ServiceLoader` 四件套 → JDK 里的内建 SPI → 汇率查询示例（api / impl / app 三工程）**。
> 一句话定位：SPI 是 Java 官方的**插件（plug-in）装载机制**——接口在一个 jar，实现在另一个 jar，**运行时靠配置文件被发现，编译期完全解耦**。

> [!warning] 语料说明
> 语料为纯文本大纲，**除 4.4 的两条 `java` 命令与 `mvn clean package` 外，其余代码块（Maven 坐标、接口定义、`ServiceLoader` 使用代码）在抽取中丢失**。
> 凡为便于复习补出的代码 / API，统一置于 `> [!note] 补充` 块中，不与原文混淆。

> [!warning] 原文疑似笔误（原样保留）
> 4.1 中提到"调用 `ServiceLoader` 实例的 **`interface()` 方法**遍历所有实现"——实际应是 **`iterator()`**（见该节说明）。

> [!tip] 复习建议
> 三个必须闭眼写出来的东西：**① provider 配置文件的路径与命名（`META-INF/services/<SPI全限定名>`）；② 文件内容（实现类的全限定名）；③ `ServiceLoader.load(Xxx.class)` 的惰性+缓存语义**。这是面试与实际排查类加载问题的最高价值点。

## 目录概览

| 编号 | 小节 | 关键词 |
|---|---|---|
| 1 | 概述 | Java 6、发现并加载实现 |
| 2 / 2.1-2.4 | Terms and Definitions | Service / SPI / Service Provider / ServiceLoader |
| 3 | SPI Samples in Java Ecosystem | JDK 内建 SPI |
| 4 / 4.1-4.4 | Showcase：外汇汇率应用 | api / impl / app 三工程、`-cp`、`-Djava.ext.dirs` |

---

## 1. 概述

- **Java 6 引入了一个"发现（discover）和加载（load）一个给定接口的实现"的方法：Service Provider Interface（SPI）**。

> [!note] 核心结论
> SPI 解决的问题是经典的**编译期解耦**：
> - 调用方**只依赖接口**（api 模块），不依赖任何实现；
> - 提供方（厂商/插件）**独立打 jar**，运行时才被发现；
> - 增加/删除一种实现，**不需要修改调用方代码，也不需要重新编译它**。
>
> 对比：**API（Application Programming Interface）是"你要怎么调用我"；SPI 是"你要怎么扩展我"**——两者方向相反，常被放在一起比较。

## 2. Terms and Definitions of Java SPI

- **SPI 定义了四个主要组件**（2.1 - 2.4）。

### 2.1 Service

- **一组众所周知的编程接口和类，提供对某些特定应用程序功能或特性的访问**。

> [!note] 关键结论
> `Service` = **能力本身的 API 描述**（一组 interface / class），是调用方真正要用的东西。它解决"这个能力长什么样"。

### 2.2 Service Provider Interface

- **一个接口或抽象类，作为 Service 的代理（proxy）或者 endpoint（端点）**。
- **如果 Service 是一个接口，那么它与 Service Provider 接口相同**。

> [!note] 核心考点：Service 与 SPI 的关系容易混淆
> | 情况 | 说明 |
> |---|---|
> | Service 本身是**接口** | **Service == SPI**（同一个接口既对外提供服务，也作为扩展点） |
> | Service 是**一组类和接口的集合** | SPI 是其中一个**专门用作扩展点的接口/抽象类**，充当 Service 的**代理或端点** |
>
> 一句话：**SPI 是"给实现方去实现的那部分"，Service 是"给调用方去用的那部分"**，在简单情况下两者重合。

### 2.3 Service Provider

- **一个 SPI 的特定实现**。
- **它包含一个或多个具体类，实现或扩展 Service 类型**。
- **Service Provider 通过定义在 resource 目录 `META-INF/services` 下的一个 provider 配置文件进行配置**：
  - **文件名是 SPI 的全（限定）名**；
  - **它的内容是 SPI 实现的全（限定）名**。
- **Service Provider 以插件形式进行安装**：**它是一个放在 app classpath、ext classpath、用户定义 classpath 下的 jar 文件**。

> [!note] 核心考点（全文最重要的一条）：配置文件规则
> ```
> src/main/resources/
>   └── META-INF/
>       └── services/
>           └── com.example.ExchangeRateProvider      ← 文件名 = SPI 的完全限定名
>                 com.example.impl.YahooRateProvider  ← 内容 = 实现类的完全限定名（每行一个）
> ```
> | 要素 | 规则 |
> |---|---|
> | **目录** | **`META-INF/services`**（在 resources 下，最终落到 classpath 根） |
> | **文件名** | **SPI 接口的完全限定名**（含包名） |
> | **文件内容** | **实现类的完全限定名**，可以有多行（多个实现），`#` 开头为注释，UTF-8 |
> | **安装方式** | provider 打成一个 **jar**，放到 **application classpath / ext classpath / 自定义 classpath** 即可生效 |
>
> **这就是"插件"的全部成本**：删掉这个 jar 就卸载，加进来就装载，**无须改动主程序**。

> [!warning] 易错点（排查清单）
> 如果 `ServiceLoader` 找不到实现，按顺序查：**① 文件名是不是 SPI 的全限定名（不是实现类的）；② 目录是不是 `META-INF/services`（不是 `META-INF/service`）；③ 内容是不是实现类的全限定名；④ 该 jar 是否真的在 classpath 里；⑤ provider 类是否有**无参构造**（`ServiceLoader` 要求）。**

### 2.4 ServiceLoader

- **用于惰性（lazily）发现和加载 SPI**，**并且将其放入内部缓存中**。

> [!note] 核心考点：两个行为特征
> | 特征 | 含义 | 影响 |
> |---|---|---|
> | **惰性加载** | `ServiceLoader.load(X.class)` **只是扫描配置、并不实例化**；**遍历时才逐个真正 `newInstance()`** | 遍历是惰性的；只要你 break 出来，后面的实现就不会被创建 |
> | **内部缓存** | 加载过的实例会被缓存 | **同一个 `ServiceLoader` 实例多次遍历返回的是相同对象**；想要新实例请重新 `load()`（或调用 `reload()`） |

> [!note] 补充：标准用法
> ```java
> ServiceLoader<ExchangeRateProvider> loader =
>         ServiceLoader.load(ExchangeRateProvider.class);   // ① 此时尚未实例化任何实现
> for (ExchangeRateProvider p : loader) {                   // ② 遍历时才真正加载并实例化
>     // 逐个处理
> }
> ```
> 补充：`reload()` 可清空缓存重新发现；`ServiceLoader` **不是线程安全的**；provider 类必须有 **public 无参构造函数**。

> [!warning] 易错点
> 由于**缓存**的存在：**在一个早已 Load 过的 `ServiceLoader` 上想看到新加入的 provider，必须重新 `load()` 或 `reload()`**。这在热插拔/动态场景下是常见坑。

## 3. SPI Samples in Java Ecosystem

- 原文在此列出 **Java 内置 SPI**（具体清单丢失）。

> [!note] 补充：JDK 与生态中常见的 SPI 场景（复习用，用于识别"这就是 SPI"）
> | SPI 接口 | 所在 | 用途 | 典型 provider |
> |---|---|---|---|
> | **`java.sql.Driver`** | JDBC 4+ | **自动加载驱动** | MySQL / PostgreSQL Driver |
> | `javax.xml.parsers.DocumentBuilderFactory` | JAXP | XML 解析器工厂 | Xerces |
> | `java.nio.file.spi.FileSystemProvider` | NIO.2 | 文件系统 provider（如 zip FS） | JDK 内置 / Jimfs |
> | `java.util.logging` 相关 Handler/Formatter | JUL | 日志扩展 | — |
> | `javax.annotation.processing.Processor` | 编译期 | **注解处理器**（见 [[AutoValue]] / **Lombok**） | 各家 APT |
> | `java.util.spi.LocaleNameProvider` 等 | i18n | 本地化数据 | — |
> | `CharsetProvider` | NIO | 字符集扩展 | — |
> | SLF4J `SLF4JServiceProvider` | 日志 | 日志实现绑定 | Logback / Log4j2 |
>
> **最值得记住的是 JDBC**：写 JDBC 4 之后代码不再需要 `Class.forName("com.mysql.jdbc.Driver")`，正是因为 **`DriverManager` 用 `ServiceLoader` 自动加载了 jar 里 `META-INF/services/java.sql.Driver` 声明的实现**。
> 同类应用参考：**Helidon** 的 `WebServer` 也是 SPI，需要引入 `NettyWebServer` 实现依赖才能运行。

## 4. Showcase: a Currency Exchange Rates Application

- 示例：**搭建一个外汇汇率的应用**，**需要三个项目**：**`exchange-rate-api`**、**`exchange-rate-impl`**、**`exchange-rate-app`**。
- **`exchange-rate-api` 包含 Service、SPI、ServiceLoader**。

> [!note] 核心结论：三工程的职责划分（这是理解 SPI 项目布局的标准范式）
> | 工程 | 依赖谁 | 内容 | 角色 |
> |---|---|---|---|
> | **`exchange-rate-api`** | **不依赖任何工程** | **Service + SPI + ServiceLoader 封装** | **接口/契约方** |
> | **`exchange-rate-impl`** | 依赖 **api** | **SPI 的具体实现 + `META-INF/services` 配置** | **Provider（插件）** |
> | **`exchange-rate-app`** | 依赖 **api**（**不依赖 impl**） | main 应用，面向接口编程 | **调用方** |
>
> **关键：app 与 impl 之间没有编译期依赖**——impl 只是在运行时被放到 classpath 上才会被 `ServiceLoader` 发现。这正是 SPI 的价值所在。

### 4.1 Building our API

原文要点（在 `exchange-rate-api` 工程内）：

1. **创建 Maven 工程 `exchange-rate-api`**。
2. **创建 Model**（领域模型，代码丢失）。
3. **定义 Service**。
4. **创建一个 SPI**。
5. **创建一个 `ExchangeRate.java` 用于封装 `ServiceLoader`**。
6. 在 **`providers(String xx)`** 方法中：
   - **首先调用 `ServiceLoader` 的静态工厂 `load()` 方法去获取 `ServiceLoader` 实例**；
   - **其次，调用 `ServiceLoader` 实例的 `interface()` 方法遍历所有可用的 `ExchangeRateProvider` 这个 SPI 的实现**；
   - **最后，获取我们需要的实现**。

> [!note] 核心结论：把 `ServiceLoader` 的使用封装成一个构造器/工厂类
> ```java
> public final class ExchangeRate {
>     private final ExchangeRateProvider provider;
>
>     private ExchangeRate(ExchangeRateProvider provider) {
>         this.provider = provider;
>     }
>
>     public static ExchangeRate instance(String baseCurrency) {   // 对外入口
>         return new ExchangeRate(providers(baseCurrency));
>     }
>
>     private static ExchangeRateProvider providers(String baseCurrency) {
>         // ① 静态工厂方法获取 ServiceLoader
>         ServiceLoader<ExchangeRateProvider> loader =
>                 ServiceLoader.load(ExchangeRateProvider.class);
>         // ② 遍历 SPI 的所有可用实现
>         for (ExchangeRateProvider provider : loader) {
>             if (provider.getBaseCurrency().equalsIgnoreCase(baseCurrency)) {
>                 return provider;           // ③ 取我们需要的那一个
>             }
>         }
>         throw new IllegalStateException("No provider for " + baseCurrency);
>     }
> }
> ```
> **设计要点**：API 模块**自己封装 `ServiceLoader`**，调用方完全不必知道 SPI 的存在——它只 `ExchangeRate.instance("USD")` 拿到对象即可。这是把 SPI 用得优雅的关键。

> [!warning] 原文疑似笔误标注
> 原文写的是"调用 `ServiceLoader` 实例的 **`interface()` 方法**遍历"，实际并不存在该方法，应为 **`iterator()`**（通过 `for-each` 隐式调用）或 `stream()`。保留原文写法，此处说明。

### 4.2 Building the Service Provider

原文要点（在 `exchange-rate-impl` 工程内）：

1. **实现 Service Provider 的实现**，**加入对 `exchange-rate-api` 工程的依赖**。
2. **在 `META-INF/services` 下，创建一个和 `ExchangeRateProvider`（SPI）名称相同的文件**。
3. **在该文件中放入 `ExchangeRateProvider`（SPI）实现（的全限定名）**。

> [!note] 补充：目录与内容
> ```
> exchange-rate-impl/src/main/resources/
>   └── META-INF/services/com.baeldung.rate.spi.ExchangeRateProvider
> ```
> ```
> com.baeldung.rate.impl.YahooExchangeRateProvider
> ```
> ```java
> public class YahooExchangeRateProvider implements ExchangeRateProvider {
>     @Override public String getBaseCurrency() { return "USD"; }
>     @Override public Quote getQuote(String target) { ... }
> }
> ```
> 呼应 2.3 的规则：**文件名 = SPI 全限定名**（不是实现类的），**内容 = 实现类全限定名**。

### 4.3 Putting it Together

- **创建一个工程 `exchange-rate-app`**，**加入对 `exchange-rate-api` 工程的依赖**。

> [!note] 核心结论
> app 只依赖 api，**用 `ExchangeRate.instance(...)` 获取服务**。运行时要把 impl 的 jar 放到 classpath 上（见 4.4），否则 `providers()` 找不到实现并抛异常。

### 4.4 Running the application

**① 构建所有工程**（原命令保留）：
```bash
mvn clean package
```

**② 不带 provider 运行**（原文命令，原样保留）：
```bash
java -cp ./exchange-rate-api/target/exchange-rate-api-1.0.0-SNAPSHOT.jar:./exchange-rate-app/target/exchange-rate-app-1.0.0-SNAPSHOT.jar com.baeldung.rate.app.MainApp
```

**③ 带 provider（放到 ext 目录）运行**（原文命令，原样保留）：
```bash
java -Djava.ext.dirs=$JAVA_HOME/jre/lib/ext:./exchange-rate-impl/target:./exchange-rate-impl/target/depends -cp ./exchange-rate-api/target/exchange-rate-api-1.0.0-SNAPSHOT.jar:./exchange-rate-app/target/exchange-rate-app-1.0.0-SNAPSHOT.jar com.baeldung.rate.app.MainApp
```

> [!note] 核心考点：两条命令的差别（这是全文最能体现 SPI 机制的地方）
> | 命令 | classpath 里有没有 impl？ | 结果 |
> |---|---|---|
> | **② `-cp` 只含 api + app** | **没有** | **找不到任何 provider**（`ServiceLoader` 遍历为空），应用报"无可用实现" |
> | **③ `-Djava.ext.dirs` 加上 impl/target 与 depends** | **有**（通过 **ext classpath** 装载） | **发现 provider，正常运行** |
>
> 关键点：**`ServiceLoader` 扫描的是 classpath**，而 classpath 的来源包括 **application classpath（`-cp`）、ext classpath（`-Djava.ext.dirs`）、用户自定义 classpath**。这正是 2.3 所说"provider 以 jar 形式安装在 app classpath / ext classpath / 用户自定义 classpath 下"的落地演示。
>
> 命令细节：
> - 路径分隔符在 Windows 上应为 `;`，Linux/macOS 为 `:`（原文用的是 `:`）；
> - `$JAVA_HOME/jre/lib/ext` 是 **JDK 8 及以前**的扩展目录机制，**JDK 9+ 已移除 Extension Mechanism**，本文属于 Java 6-8 时代的写法。

> [!warning] 易错点 / 时代性提醒
> 把 provider 直接放进 JRE 的 `ext` 目录会导致**同一台机器上所有 Java 程序都被影响**（全局污染）；现代做法是**只放在应用 classpath**（如 maven 依赖、`-cp`、容器 classpath）。

> [!question] 自测
> 两条运行命令的差别是什么？为什么第二种能找到实现？（因为 impl 的 jar 通过 ext classpath 进入了可被 `ServiceLoader` 扫描的范围。）

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. SPI 是哪个 Java 版本引入的？解决什么问题？
> 2. SPI 的四个主要组件分别是什么？
> 3. Service 是什么？（一组提供某种功能访问的接口/类）
> 4. 什么情况下 Service 与 SPI 是同一个东西？
> 5. Service Provider 是什么？它如何被配置？
> 6. provider 配置文件放在哪个目录？文件名与内容分别是什么？
> 7. provider 以什么形式安装？可放在哪些 classpath 下？
> 8. `ServiceLoader` 的两个关键行为是什么？（惰性加载 + 缓存）
> 9. `ServiceLoader.load()` 之后实现是否已被实例化？
> 10. 举出至少 2 个 JDK/生态中的 SPI 应用（如 JDBC Driver、注解处理器）。
> 11. 示例应用有几个工程？各自职责是什么？
> 12. `exchange-rate-api` 里包含哪三样东西？
> 13. `providers()` 方法的三步是什么？
> 14. `exchange-rate-app` 是否依赖 `exchange-rate-impl`？为什么？
> 15. 第二条运行命令（不含 impl）会怎样？第三条多了什么参数？
> 16. `-Djava.ext.dirs` 在现代 JDK 中是否仍然推荐？

## 相关笔记

- **SPI**
- **ServiceLoader**
- **类加载机制**
- **插件化架构**
- [[JDBC]]
- **注解处理器**
- **依赖倒置**
- [[Maven]]
- **Helidon**
- **接口与API**
- **Java 6**
