---
title: "Commons-Configuration 配置访问"
source: "Commons-Configuration.txt"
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
source_chars: 4495
---

# Commons-Configuration 配置访问

> [!abstract] 主线
> **Apache Commons Configuration** 用**统一对象接口**访问多种配置源：properties 文件、XML 文件、JNDI 资源、JDBC DataSource。本文覆盖三种用法：**PropertiesConfiguration**（类型化读 properties）、**XMLConfiguration**（XPath 式导航 XML）、**ConfigurationFactory** + 组合配置（多层 properties 按优先级覆盖）。一句话记忆：**`getXxx(key)` 拿到的是强类型值，XML 用「点号走层级、`(n)` 取索引、`[@attr]` 取属性」**。

---

## 正文

### 1. Commons-Configuration 定位

> [!note] 核心要点
> 提供对 **properties / XML / JNDI / JDBC DataSource** 等配置源的访问，统一为 `Configuration` 对象，避免直接按 `String` 读原始文本。

### 7.6 Properties 配置文件

> [!abstract] 类型化读取
> `PropertiesConfiguration` 加载 `.properties` 并提供 `getFloat` / `getList` / `getBoolean` 等**强类型**访问，而非原始字符串。

```java
Configuration config = new PropertiesConfiguration("test.properties");
float speed = config.getFloat("speed");
List names = config.getList("names");
boolean correct = config.getBoolean("correct");
// 输出：23.332 [Bob, Gautam, Jarret, Stefan] false
```

### 7.7 使用 XML 配置文件

> [!abstract] XML 导航语法
> `XMLConfiguration` 加载 XML 资源（以 classpath 为根）；层级用**点号**连接，列表项用 **`(n)`** 索引，属性用 **`[@attr]`**。

```java
Configuration config = new XMLConfiguration("sjw/demo/config/global.xml");
List startCriteria = config.getList("start-criteria.criteria");          // [Temperature Above -10 Celsius, Fuel tank is not empty]
String firstCriteria = config.getString("start-criteria.criteria(0)");   // Temperature Above -10 Celsius
String firstCriteriaType = config.getString("start-criteria.criteria(0)[@type]"); // critical
int horsepower = config.getInt("horsepower");                            // 42
```

> [!note] 关键语法
> - 子元素与父元素用 **`.`** 连接（如 `start-criteria.criteria`）；
> - 属性用 **`[@属性名]`** 访问；
> - 多个同名子元素用 **`(索引)`** 指定，如 `criteria(0)`。
> - 也可用 `File` 对象而非 classpath 字符串构造。

### 7.8 使用组合配置（多层覆盖）

> [!abstract] 组合配置总览
> 用一个 `configuration.xml` 列出多个 properties，交给 `[[ConfigurationFactory]]`，返回的 `Configuration` 会按**多层覆盖**取值：全局默认 → 本地覆盖 → 用户覆盖。

三个源文件（global / local / user）：

```properties
# global.properties
threads.max=50
threads.min=2
timeout=15.52
interactive=true
color=red
speed=50
name=Default User
# local.properties（覆盖 global）
threads.max=30
speed=55
# user.properties（覆盖 local）
threads.min=1
color=black
speed=5000
name=Sean
```

```xml
<!-- configuration.xml -->
<configuration>
    <properties fileName="user.properties"/>
    <properties fileName="local.properties"/>
    <properties fileName="global.properties"/>
</configuration>
```

```java
ConfigurationFactory factory = new ConfigurationFactory();
URL configURL = CompositeConfigurationTest.class.getResource("configuration.xml");
factory.setConfigurationURL(configURL);
Configuration config = factory.getConfiguration();
System.out.println("Timeout: " + config.getFloat("timeout"));   // 15.52（来自 global）
System.out.println("Max Threads: " + config.getString("threads.max")); // 30（来自 local）
System.out.println("Name: " + config.getString("name"));        // Sean（来自 user）
System.out.println("Speed: " + config.getInt("speed"));         // 5000（来自 user）
```

> [!warning] 易错点：组合配置的优先级方向
> 本例实测生效值：**user 覆盖 local 覆盖 global**（configuration.xml 中声明顺序 user → local → global）。即**靠前声明的配置优先级更高**，靠后的作为缺失时的回退。不要想当然以为「后声明覆盖前声明」——此处以示例实测为准。
> 另：`factory.getConfiguration()` 返回的组合 `Configuration` **无法得知某 key 具体来自哪个文件**，调用方只拿到最终值。

> [!info] 混合 xml + properties
> `configuration.xml` 可混用多种源，按声明顺序回退：
> ```xml
> <configuration>
>     <properties fileName="test.properties"/>
>     <dom4j fileName="test.xml"/>
> </configuration>
> ```
> 先查 `test.properties`，查不到再查 `test.xml`。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Commons Configuration 支持哪些配置源？
> 2. PropertiesConfiguration 相比直接读文本文件的好处？
> 3. getFloat / getList / getBoolean 各返回什么类型？
> 4. XMLConfiguration 中「点号 / (n) / [@attr]」各表示什么？
> 5. 写一句取 XML 第一个 criteria 的 type 属性的代码。
> 6. 组合配置用哪两个类串起来？
> 7. 本例 user/local/global 三层最终 speed、name、threads.max 各取哪个文件的值？
> 8. 组合配置里谁优先级更高——先声明还是后声明？
> 9. 组合 Configuration 能否知道某 key 来自哪个文件？
> 10. configuration.xml 能否混用 properties 与 xml？查找顺序是？

## 相关笔记

- **Apache Commons Configuration**
- **Apache Commons**
- **PropertiesConfiguration**
- **XMLConfiguration**
- **ConfigurationFactory**
- **Configuration**
- **组合配置**
- **CompositeConfiguration**
- **JNDI**
- **JDBC DataSource**
- **properties 文件**
- **XPath**
- **类型化读取**
