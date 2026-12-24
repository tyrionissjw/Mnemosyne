---
title: "Commons-JXPath 用 XPath 查询对象图"
source: "Commons-JXPath.txt"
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
source_chars: 4116
---

# Commons-JXPath 用 XPath 查询对象图

> [!abstract] 主线
> **Apache Commons JXPath** 把 **XPath 表达式**应用到普通 Java 对象图上：把嵌套 Bean 的属性当成 XML 嵌套元素来导航。核心 API 是 `[[JXPathContext]]`，`getValue(xpath)` 取单值、`iterate(xpath)` 返回满足条件的 `Iterator`。一句话记忆：**`a/b/c` ≡ `getA().getB().getC()`；`[predicate]` 过滤、`..` 回父、`(n)`/`.[n]` 取索引、`$var` 引用变量**。

---

## 正文

### 12.2 通过 JXPath 查询对象图

> [!abstract] 对象图即 XML
> JXPath 对待嵌套 Bean 的属性**如同它们是 XML 中嵌套的元素**。表达式 `a/b/c` 等价于 `getA().getB().getC()`。

```java
// Bean 结构：League{ List<Team> teams } → Team{ Person coach; List<Person> players }
//           Person{ String firstName }
League league = new League();
Team team = new Team();
league.getTeams().add(team);
team.setCoach(new Person("Coach Bob"));
team.getPlayers().add(new Person("Player Charlie"));
team.getPlayers().add(new Person("Player Ted"));
team.getPlayers().add(new Person("Player Bart"));

JXPathContext context = JXPathContext.newContext(league);
String xpath = "teams/players[firstName='Player Ted']/../coach/firstName";
Object value = context.getValue(xpath);
System.out.println(value);   // Coach Bob
```

> [!note] 关键语法
> - `newContext(root)`：以对象图根为上下文；
> - `getValue(xpath)`：把 XPath 当参数，取嵌套属性；
> - `players[firstName='Player Ted']`：谓词过滤；`..`：回退到父节点（Team），再取 `coach/firstName`；
> - 表达式值为 `"."` 时表示**获取当前节点**（即 league 本身）。

### 12.3 从集合中搜索简单对象（Predicates）

> [!abstract] 集合过滤
> 用 XPath **谓词（Predicates）** 筛选集合；`iterate()` 返回满足条件的 `Iterator`，`getValue()` 只返回第一个。

```java
List people = new ArrayList();
people.add(new Person("Ahmad", "Russell", 28));
people.add(new Person("Tom", "Russell", 35));
people.add(new Person("Ahmad", "Abuzayedeh", 33));

JXPathContext context = JXPathContext.newContext(people);
Iterator iter = context.iterate(".[@age>30]");     // 年龄 >30 的全部
while (iter.hasNext()) { Person p = (Person) iter.next(); /* Tom Russell 35; Ahmad Abuzayedeh 33 */ }

Person p = (Person) context.getValue(".[2]");        // 索引取第 3 个（0-based? 此处取第 3 元素）→ Tom Russell 35
```

> [!warning] 易错点：属性既可作元素也可作属性
> JXPath 里 Bean 的 property **既可当元素也可当属性**，所以 `.[@age>30]` 与 `.[age>30]` 返回相同结果。用 `.[n]` 的前提是集合**基于索引**（List / 数组），如 `league/teams[14]/players[3]`。

> [!note] iterate vs getValue
> `iterate()` 返回**所有**满足条件的节点；`getValue()` 只返回**第一个**。

### 12.4 将 XPath 应用到复杂对象图（变量 + Map）

> [!abstract] 变量与 Map 导航
> 用 `context.getVariables().declareVariable(name, value)` 声明变量，表达式中以 `$name` 引用；Map 类型属性可用 `components/He` 直接按键访问。

```java
context.getVariables().declareVariable("moonName", "Deimos");
Iterator iterator = context.iterate("./moons[. = $moonName]/../name");   // 引用变量 $moonName
while (iterator.hasNext()) { String name = (String) iterator.next(); }
```

> [!info] Map 键访问
> 若 `components` 是 Map，`components/He[.>2]` 等价于 `getComponents().get("He") > 2`：
> ```java
> iterator = context.iterate("./atmosphere/components/He[.>2]/../../..");
> ```

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. JXPath 把什么类比成什么来导航？
> 2. 表达式 a/b/c 等价于哪串 getter 调用？
> 3. JXPathContext 如何创建？getValue 取什么？
> 4. 示例 xpath "teams/players[firstName='Player Ted']/../coach/firstName" 为何返回 Coach Bob？
> 5. 表达式 "." 表示什么？
> 6. iterate 与 getValue 在返回结果上的区别？
> 7. ".[@age>30]" 与 ".[age>30]" 为何等价？
> 8. ".[2]" 的前提是什么？语义是？
> 9. 如何声明并在表达式里引用变量？
> 10. Map 类型属性在 JXPath 里如何按键访问？

## 相关笔记

- **Apache Commons JXPath**
- **Apache Commons**
- **JXPathContext**
- **XPath**
- **谓词 Predicate**
- **JavaBean**
- **对象图**
- **iterate**
- **getValue**
- **变量声明**
- **Map**
- **XML 导航**
