---
title: "Commons-Logging 与 Log4J 配置"
source: "Commons-log.txt"
author: ""
tags:
  - 后端开发
  - Java
  - 工具类
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 6041
---

# Commons-Logging 与 Log4J 配置

> [!abstract] 主线
> **Commons Logging** 是一个**日志门面（抽象层）**，用来整合第三方日志实现（**Log4J**、**JDK Logging**），让可重用类库在**运行时**才决定用哪个具体框架。配套讲清 **Log4J** 的两种配置方式（properties / XML）。一句话记忆：**Commons Logging 只定义 `Log` 接口，真实实现按「属性 → Log4J → JDK → SimpleLog」四级优先级在运行时选定**。

---

## 正文

### 1. Commons Logging 定位

> [!note] 核心要点
> Commons Logging 用于**整合第三方 logging 包**（如 Log4J 与 JDK 自带 log 包），把日志 API 收敛到 `org.apache.commons.logging.Log` 接口，运行时再决定具体实现。

### 7.10 使用抽象 Logging 接口

> [!abstract] 门面用法
> `LogFactory.getLog(name)` 返回 `Log` 接口实现；用 `isXxxEnabled()` 守卫后再打对应级别日志，避免无谓拼接。

```java
Log log = LogFactory.getLog("sjw.demo.log.LoggingTest");
if (log.isTraceEnabled()) log.trace("This is a trace message");
if (log.isDebugEnabled()) log.debug("This is a debug message");
log.info("This is an informational message");
log.warn("This is a warning");
log.error("This is an error");
log.fatal("This is fatal");
```

> [!note] 关键结论
> `LogFactory.getLog(xxx)` 返回的具体实现**取决于运行时的日志框架**——若类路径有 Log4J，则返回 `Log4JLogger` 对象。Commons Logging 通过**类路径上的配置文件和 jar 包**定位实现。

### 7.11 指定一个 Logging 实现

> [!abstract] 实现选择优先级（四级）
> Commons Logging 按以下顺序确定实现：
> 1. **a.** 检查系统属性 `org.apache.commons.logging.Log`，若设置则用之；
> 2. **b.** 检查类路径上是否有 **Log4J**，有则用 Log4J；
> 3. **c.** 检查是否有 **JDK 内置日志**，有则用 JDK；
> 4. **d.** 最后回退到 **SimpleLog**。

```java
System.setProperty("org.apache.commons.logging.Log",
                   "org.apache.commons.logging.impl.Log4JLogger");   // 显式指定 Log4J
// 指定 JDK 内置：org.apache.commons.logging.impl.Jdk14Logger
// 二者皆无且属性未设：使用 SimpleLog
```

> [!warning] 易错点：默认优先 Log4J
> 若未设置 `org.apache.commons.logging.Log` 且类路径有 Log4J，则**默认用 Log4J**；Log4J 与 JDK 都不可用时才落到 SimpleLog——不是按字母顺序，是按上面的优先级。

### Log4J 简介

> [!note] 核心概念
> Log4J 是高度可配置的日志框架，提供**层次化日志记录器**、可变日志目的地、日志格式。关键三件套：
> - **Logger**：代表继承层级中的某个级别（如 `com.discursive.Blah` 是 `com.discursive` 的子级）；
> - **Appender**：控制日志**输出到哪**（控制台 / 文件等）；
> - **Layout**：定义日志**格式**。

### 7.13 用属性文件配置 Log4J

> [!abstract] properties 配置总览
> 用 `PropertyConfigurator.configure(URL)` 从类路径读 `log4j.properties`；`rootCategory` 设全局级别与 Appender，`log4j.logger.<包>` 可覆盖子包级别。

```properties
log4j.rootCategory=WARN, STDOUT, FILE
log4j.logger.sjw.demo.log=DEBUG
log4j.appender.STDOUT=org.apache.log4j.ConsoleAppender
log4j.appender.STDOUT.layout=org.apache.log4j.PatternLayout
log4j.appender.STDOUT.layout.ConversionPattern=%5p (%F:%L) %m%n
log4j.appender.FILE=org.apache.log4j.RollingFileAppender
log4j.appender.FILE.File=output.log
log4j.appender.FILE.MaxFileSize=2000KB
log4j.appender.FILE.MaxBackupIndex=5
log4j.appender.FILE.layout=org.apache.log4j.PatternLayout
log4j.appender.FILE.layout.ConversionPattern=%d %-5p %c - %m%n
```

```java
URL log4Jresource = BasicConfigurationTest.class.getResource("log4j.properties");
PropertyConfigurator.configure(log4Jresource);
Logger log = Logger.getLogger("sjw.demo.log");
log.info("log msg"); log.error("error msg");
```

> [!note] 关键机制
> - `rootCategory=WARN`：全局级别 WARN，应用自身 `sjw.demo.log` 覆盖为 **DEBUG**；
> - `RollingFileAppender`：写 `output.log`，达 **MaxFileSize=2000KB** 后重命名为 `output.log.1` 并新建；`MaxBackupIndex=5` 表示最多 5 个备份（`output.log.1 … output.log.5`）；
> - **级别从低到高：DEBUG < INFO < WARN < ERROR < FATAL**；低于 root 级别的消息不会发到 Appender。

> [!tip] 实用配置策略
> 只关心自己代码的 debug：给 `rootCategory` 配**较高**级别（如 WARN），给自己的应用包配 **DEBUG** 覆盖（如 `log4j.logger.sjw.demo.log=DEBUG`），避免被框架噪声淹没。

### 7.14 用 XML 配置 Log4J

> [!note] 核心要点
> 改用 `DOMConfigurator.configure(URL)` 读取 `log4j.xml`：

```java
URL log4Jresource = XMLConfig.class.getResource("log4j.xml");
DOMConfigurator.configure(log4Jresource);
Logger log = Logger.getLogger("sjw.demo.log");
```

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Commons Logging 解决什么问题（门面定位）？
> 2. LogFactory.getLog 返回的实现由什么决定？
> 3. Commons Logging 选择实现的四级优先级顺序？
> 4. 显式指定 Log4J / JDK / 回退 SimpleLog 分别怎么设？
> 5. Log4J 三件套 Logger / Appender / Layout 各管什么？
> 6. PropertyConfigurator 与 DOMConfigurator 分别读什么格式？
> 7. rootCategory=WARN,STDOUT,FILE 中 WARN 与后两项各表示什么？
> 8. RollingFileAppender 的 MaxFileSize / MaxBackupIndex 含义？
> 9. Log4J 五级从低到高顺序？低于 root 级别的消息去哪了？
> 10. 如何只让自己的包输出 DEBUG 而框架保持 WARN？
> 11. isDebugEnabled 守卫的作用？

## 相关笔记

- **Commons Logging**
- **Apache Commons**
- **Log4J**
- **JDK Logging**
- **Log 接口**
- **LogFactory**
- **SimpleLog**
- **日志门面**
- **Appender**
- **Layout**
- **Logger**
- **PropertyConfigurator**
- **DOMConfigurator**
- **RollingFileAppender**
- **日志级别**
