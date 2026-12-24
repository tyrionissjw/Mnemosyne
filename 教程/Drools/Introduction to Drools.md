---
title: "Drools 入门与 Excel 规则表"
source: "903ee468557b443d.txt"
author: ""
tags:
  - Java/规则引擎
  - Java/BRMS
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 1673
---

# Drools 入门与 Excel 规则表

> [!abstract] 全篇主线
> 本文件覆盖 [[Drools]] 的两篇入门文档，主线是**"规则引擎怎么用起来"**的完整链路：
>
> | 成员文档 | 内容 |
> |---|---|
> | **Introduction to Drools** | BRMS 概念 → `.drl` 规则文件 → 用 `KieFileSystem` / `KieContainer` / `KieSession` 三件套跑起来 |
> | **Drools Using Rules from Excel Files** | 把规则放到 **Excel 决策表**里管理，并用 `KieServices → KieFileSystem → KieBuilder → KieRepository → KieContainer → KieSession` 六步流水线执行 |
>
> 一句话定位：Drools 是一个 **Business Rule Management System（BRMS）**，它提供**规则引擎**——**接收事实（facts），按规则（rules）处理，产生输出**；**把业务逻辑集中化，使得引入变更快速且廉价**。

> [!warning] 语料说明
> 两篇均为纯文本大纲，**所有代码块（`.drl` 内容、Java 配置、Excel 结构）在抽取中丢失**。
> 凡为便于复习补出的坐标 / 代码 / API，统一置于 `> [!note] 补充` 块中，不与原文混淆。

> [!warning] 原文编号异常（原样保留）
> - 第一篇：正文开头先有一段**无编号的概述段**，然后**从 `2. Maven Dependencies` 开始，缺第 1 节**。
> - 第二篇：编号 `1,2,3(3.1/3.2),4(4.1-4.6),5,...,7` —— **缺少第 6 节**（5 之后直接到 7. Troubleshooting）。

> [!tip] 复习建议
> Drools 的对象名字都以 **`Kie`** 开头（Knowledge Is Everything），一共 7 个核心对象：`KieServices` / `KieFileSystem` / `KieBuilder` / `KieRepository` / `KieModule` / `KieContainer` / `KieSession`。
> **背下它们的流水线顺序**：`KieServices`（总工厂）→ `KieFileSystem`（虚拟文件系统，放规则）→ `KieBuilder`（编译构建）→ `KieModule`（jar 产物）→ `KieRepository`（自动注册）→ `KieContainer`（容器）→ `KieSession`（运行时，插 facts、触发规则）。

## 目录概览

### 第一篇：Introduction to Drools

| 编号 | 小节 |
|---|---|
| — | 概述段（无编号） |
| 2 | Maven Dependencies |
| 3 | Drools Basics |
| 4 / 4.1-4.3 | Java Configuration：`KieFileSystem` / `KieContainer` / `KieSession` |
| 5 / 5.1 | Implementing Rules：`.drl` 文件 |

### 第二篇：Drools Using Rules from Excel Files

| 编号 | 小节 |
|---|---|
| 1 | 概述 |
| 2 | Maven Dependencies |
| 3 / 3.1-3.2 | Defining Rules in Excel：Excel 文件 / `Customer` 类 |
| 4 / 4.1-4.6 | Creating Drools Rule Engine Instance（六步） |
| 5 | Executing the Rules |
| 7（缺 6） | Troubleshooting |

---

## 第一篇 Introduction to Drools

### 概述（原文本段无编号）

- **[[Drools]] 是 Business Rule Management System（BRMS，业务规则管理系统）**。
- 它**提供了一个规则引擎**：该引擎**处理事实（facts），并作为"规则和事实处理"的结果生成输出**。
- **业务逻辑的集中化使得快速而廉价地引入变更成为可能**。

> [!note] 核心考点：三句话拆开看
> | 关键句 | 含义 |
> |---|---|
> | **BRMS** | 不止是引擎，还包括规则的**存储、版本、管理、部署**能力 |
> | **处理 facts 并按 rules 产出输出** | 引擎的**数据流模型**：外面把数据对象（facts）`insert` 进工作内存，引擎做**模式匹配**（RETE 算法），命中就执行 RHS 动作 |
> | **集中化 → 变更快且廉价** | 这是**使用规则引擎的唯一正当理由**：把频繁变动的业务策略从 Java 代码里剥离出来，改规则不必重新编译部署应用 |
>
> 反问（用于判断是否该用 Drools）：**如果规则很少变、且开发者自己就在维护这套逻辑，那么把它写成 Java `if/else` 反而更简单**——引入规则引擎是有成本的。

### 2. Maven Dependencies

> [!warning] 原文此处缺失
> 只有标题，**坐标丢失**，不做伪造。

> [!note] 补充：坐标（复习用）
> ```xml
> <dependency>
>     <groupId>org.drools</groupId>
>     <artifactId>drools-core</artifactId>
>     <version>7.74.1.Final</version>
> </dependency>
> <dependency>
>     <groupId>org.drools</groupId>
>     <artifactId>drools-compiler</artifactId>
>     <version>7.74.1.Final</version>
> </dependency>
> ```
> 第二篇用到 **Excel 决策表**，还需 `drools-decisiontables`（见第二篇 2. 节补充）。

### 3. Drools Basics

- 原文在此列出**一些概念**（概念清单随语料抽取丢失，未保留具体条目）。

> [!note] 补充：必备概念词汇表（复习锚点，供对照回忆）
> | 概念 | 含义 |
> |---|---|
> | **Fact（事实）** | 插入工作内存的**普通 Java 对象**（POJO），是规则的输入数据 |
> | **Rule（规则）** | `when`（LHS，条件）… `then`（RHS，动作） |
> | **Working Memory（工作内存）** | 存放 facts 的地方，引擎在此做匹配 |
> | **KieBase** | **规则知识的集合**（编译后的规则库） |
> | **KieSession** | **运行时会话**，与工作内存交互（`insert` / `fireAllRules`） |
> | **Agenda（议程）** | 存放"条件已满足、等待执行"的规则实例（Activation） |
> | **`.drl`** | Drools Rule Language 的**规则文件后缀** |
> | **决策表（Decision Table）** | Excel/CSV 形式表达的规则，见第二篇 |
>
> 执行流程（箭头方向必须记住）：**`insert(fact)` → 模式匹配 → Agenda 收集匹配到的规则 → `fireAllRules()` → 依次执行 RHS → 可能产生新的 fact（触发下一轮）**。

### 4. Java Configuration

原文要点：**为了在给定数据上触发 rule，需要实例化框架提供的类**，其中**包含有关 rule 文件位置和 facts 的信息**。

#### 4.1 KieFileSystem

- **首先，需要设置 `KieFileSystem` bean**。
- **它是框架提供的一个内存文件系统**。
- 以下代码**提供容器去定义 Drools 资源**，例如 **rule 文件、decision table 等**。

> [!note] 核心结论
> `KieFileSystem` = **虚拟/内存文件系统**：你不用真的把 `.drl` 放在磁盘某个路径再让引擎去找，而是**用代码把规则内容写进这个内存 FS 的指定路径**（通常必须以 `src/main/resources/` 开头，后跟包名）。
> 它装载的资源类型包括：**规则文件（`.drl`）、决策表（Excel）、以及其它 Drools 资源**。

> [!note] 补充：典型写法
> ```java
> KieServices ks = KieServices.Factory.get();
> KieFileSystem kfs = ks.newKieFileSystem();
> kfs.write("src/main/resources/rules/applicant.drl", drlContent);  // 字符串形式的规则内容
> ```

#### 4.2 KieContainer

- **接下来，需要设置 `KieContainer`**。
- **`KieContainer` 是一个占位符，对应于某个特定 `KieModule` 中所有的 `KieBases`**。
- **`KieBuilder` 中的 `buildAll()` 方法创建所有资源并将其附加到 `KieBase`**；**只有当它找到并能校验所有 rule 时才执行成功**。

> [!note] 核心考点：`buildAll()` 就是"编译 + 校验"
> | 步骤 | 动作 | 失败后果 |
> |---|---|---|
> | `KieBuilder.buildAll()` | 读取 `KieFileSystem` 里的全部资源，**编译**并挂到 `KieBase` 上 | 有语法错误/引用不到的类 → **构建失败**（返回错误结果，需要检查 `getResults().getMessages()`） |
>
> **"只有当它找到并能校验所有 rule 时才执行成功"**——这意味着：**必须先 build 成功，再谈执行**。排查规则不生效时，**第一步永远是检查 build 结果**，而不是怀疑 `KieSession`。

#### 4.3 KieSession

- **Rule 被执行需要通过打开 `KieSession`**。
- **`KieSession` 可从 `KieContainer` 获取**。

> [!note] 核心结论
> ```java
> KieSession session = kieContainer.newKieSession();  // 从容器拿到运行时会话
> session.insert(applicant);                          // 插入 fact
> session.insert(suggestedRole);
> session.fireAllRules();                             // 触发所有匹配规则
> session.dispose();                                  // 用完必须释放
> ```
> `KieSession` 是**有状态的运行时会话**：它保存工作内存中的 facts。**用完一定 `dispose()`**，否则泄漏。

### 5. Implementing Rules

- **上述步骤已经完成了准备，现在可以创建 rule**（原文随后给出 rule 内容，抽取丢失）。
- **验证**（原文给出验证规则触发的代码，丢失）。
- 原文列出**一些 Drools 的关键字**（清单丢失）。

#### 5.1 Drools Rule File (.drl)

原文要点：

1. **Rule 包含一个 `when-then` 结构**。
2. **`when` 列出需要检查的条件**。
3. **`then` 表示当条件满足时需要执行的动作**。
4. **这个 rule 可以被触发，通过插入 `Applicant` 和 `SuggestedRole` 数据到 `KieSession`**。

> [!note] 核心考点：`.drl` 的骨架（必背）
> ```
> package com.example.rules;                 // ① package（必须）
>
> import com.example.Applicant;              // ② import 用到的类
>
> rule "Suggest Manager Role"                // ③ 规则名（唯一）
> when                                       // ④ LHS：条件
>     $a : Applicant( age > 30, experience > 5 )
> then                                       // ⑤ RHS：动作
>     $a.setRole("MANAGER");
> end                                        // ⑥ 必须有 end
> ```
> **触发方式**（原文所写）：把 `Applicant` 和 `SuggestedRole` **两个 fact 插入同一个 `KieSession`**，然后 `fireAllRules()`——规则的 `when` 会同时对工作内存里的这两种类型做匹配。

> [!note] 补充：常用关键字（原文"一些 Drools 的关键字"）
> | 关键字 | 用途 |
> |---|---|
> | `package` / `import` | 包名与导入，语法近似 Java |
> | `rule ... end` | 定义一条规则（必须 `end` 收尾） |
> | `when`（LHS）/ `then`（RHS） | 条件 / 动作 |
> | `insert` / `update` / `delete`(retract) | RHS 中对工作内存增删改 fact |
> | `salience` | **优先级**，数值越大越先执行 |
> | `no-loop` | 防止 RHS 修改 fact 后**再次触发自己**造成死循环 |
> | `agenda-group` | 分组执行 |
> | `global` | 声明全局变量（如服务、日志），**不参与模式匹配** |
> | `$a : Type(...)` | **变量绑定**，在 RHS 中引用匹配到的对象 |

> [!warning] 易错点
> - RHS 里修改了 fact 但**没调 `update($a)`**，引擎**感知不到变化**，后续规则不会重新匹配（除非本来就该触发）。
> - 忘了 `no-loop` 且 RHS 又 `update` 了自身 → **无限循环**，`fireAllRules()` 不返回。
> - 规则写好了却完全不触发：先查 **`buildAll()` 是否成功**、再看 **fact 是否真的被 `insert`**、最后才看 `when` 条件。

---

## 第二篇 Drools Using Rules from Excel Files

> [!tip] 本篇定位
> 解决同一个问题的**另一种规则载体**：把规则从 `.drl` 挪到 **Excel 决策表**里，让**不懂代码的业务人员**也能维护规则。
> 执行链路比第一篇更完整，给出了**六步流水线**（4.1-4.6）。

### 1. 概述

- **Drools 还支持在 Excel spreadsheet 中管理 business rule**。

> [!note] 关键结论
> **决策表（Decision Table）**的价值：一行 Excel = 一条（或一组）规则；列 = 条件/动作。
> 业务人员改 Excel 即可改行为，**不需要理解 `.drl` 语法、也不需要开发者介入**——这正是 BRMS 的核心卖点。
> 底层机制见第 7 节：**Drools 会把决策表转换成 DRL** 再执行。

### 2. Maven Dependencies

> [!warning] 原文此处缺失
> 只有标题，**坐标丢失**，不做伪造。

> [!note] 补充：Excel 决策表需要的依赖
> ```xml
> <dependency>
>     <groupId>org.drools</groupId>
>     <artifactId>drools-decisiontables</artifactId>
>     <version>7.74.1.Final</version>
> </dependency>
> ```
> 它负责把 `.xls/.xlsx` **编译成 DRL**（同时依赖底层解析 Excel 的库，如 poi）。**只加 drools-core/compiler 是不够的** —— 这是最容易漏的一环。

### 3. Defining Rules in Excel

- 原文在此给出要定义的 rule 示例（内容丢失）。

#### 3.1 The Excel File

- 原文列出**一些关键字**（决策表头部关键字，清单丢失）。

> [!note] 补充：决策表头部关键区域（必背结构）
> | 区域 | 关键字 | 作用 |
> |---|---|---|
> | **规则集** | `RuleSet` | 包名（对应 DRL 的 `package`） |
> | **导入** | `Import` | 需要 import 的类 |
> | **变量定义** | `Variables` | 声明工作内存中要用的变量绑定 |
> | **条件** | `CONDITION` | 每一列一个条件（LHS） |
> | **动作** | `ACTION` | 每一列一个动作（RHS） |
> | **规则名/序号** | `RuleTable` + 起始行列 | 标记规则表格开始位置 |
>
> **典型布局**：左上角 `RuleSet / Import / Variables` 区，往下是 `RuleTable xxx` 起始标记，再往下表格第一行是 `CONDITION` / `ACTION` 声明行、第二行是对象与约束模板、第三行起每行为一条规则。
> 单元格留空 = 该条件**不参与**匹配（即忽略该列条件）。

> [!warning] 易错点
> - 决策表必须有 **`RuleTable` 起始标记**，否则 Drools 找不到规则区域的起点，会"编译成功但零规则"。
> - `Import` 不全会表现为**编译期找不到类名**；建议在 7. 节打印转换后的 DRL 来定位。

#### 3.2 The Customer Class

- **使用一个 `Customer` 类，用于输入参数和存储结果**。

> [!note] 核心结论
> 决策表里的 `CONDITION` 针对的是 **`Customer`** 的字段；而 **结果也写回同一个对象的字段**（"存储结果"）。
> 因此 Java 侧只需要：`session.insert(customer); session.fireAllRules();`，再从 `customer` 里读结果字段。
> 这与第一篇同时插入 `Applicant` + `SuggestedRole` 形成对照：**一个承载输入、一个承载输出**（第二种写法）。

### 4. Creating Drools Rule Engine Instance

> [!tip] 本节是全篇**最重要的一节**：六步流水线，顺序不能乱。

#### 4.1 KieServices

- **`KieServices` 提供所有 Kie 组件的创建和运行时**，它**包含多个工厂、服务和工具方法**。
- 示例：**创建一个 `KieServices`**；**使用 `KieServices` 去创建 `KieFileSystem`、`KieBuilder` 和 `KieContainer` 的实例**。

> [!note] 核心结论
> **`KieServices` 是总工厂/入口**：`KieFileSystem`、`KieBuilder`、`KieContainer` 都由它产出，**不要 `new`**。
> ```java
> KieServices ks = KieServices.Factory.get();     // 单例入口
> ```
> 它同时提供**运行时**（runtime）相关能力；一处获取，全程复用。

#### 4.2 KieFileSystem

- **它是一个虚拟的文件系统**。
- 示例：**将 rule spreadsheet 添加进去**。

> [!note] 补充
> ```java
> KieFileSystem kfs = ks.newKieFileSystem();
> Resource dt = ks.getResources()
>                 .newFileSystemResource(excelFile);   // ① Excel 决策表作为资源
> kfs.write(dt);                                       // ② 写进虚拟文件系统
> ```
> 与第一篇的 4.1 呼应：**同一机制**，只是这里写入的是 Excel 决策表而非 `.drl` 字符串。

#### 4.3 KieBuilder

- **通过将 `KieFileSystem` 传递给 `KieBuilder` 来构建其内容**。
- **如果 build 成功，它会创建一个 `KieModule`（一个包含 `kmodule.xml` 的 maven jar）**。

> [!note] 核心考点
> ```java
> KieBuilder kb = ks.newKieBuilder(kfs);
> kb.buildAll();                       // 把所有资源（含 Excel→DRL 转换）编译进 KieBase
> if (kb.getResults().hasMessages(Message.Level.ERROR)) {
>     throw new RuntimeException("规则编译错误: " + kb.getResults().getMessages());
> }
> ```
> **产物是 `KieModule`**：一个**带有 `kmodule.xml` 的 jar 结构**（`kmodule.xml` 描述 KieBase / KieSession 的配置）。
> 这是理解 Drools 结构的枢纽：**KieModule ⊃ KieBase ⊃（会话）KieSession**。

#### 4.4 KieRepository

- **框架自动将 `KieModule` 加入到 `KieRepository`**。

> [!note] 关键结论
> **这一步是自动的，不需要写代码**。作用是把构建好的模块放到**仓库**里，供后续按 `ReleaseId` 查找、创建容器。
> 复习时需要知道它的存在即可——它是 4.5 能用 `ReleaseId` 创建容器的前提。

#### 4.5 KieContainer

- **使用 `KieModule` 的 `ReleaseId` 创建一个 `KieContainer`**。

> [!note] 补充
> ```java
> ReleaseId rid = ks.newReleaseId("com.example", "drools-rules", "1.0.0");
> KieContainer kc = ks.newKieContainer(rid);
> ```
> `ReleaseId` 就是标准的 **groupId:artifactId:version** 三元组（Maven 坐标概念）。
> **`KieContainer` 是某个 `KieModule` 里所有 `KieBase` 的占位符**（见第一篇 4.2，两篇定义一致）。

#### 4.6 KieSession

- **从 `KieContainer` 获取 `KieSession`**。
- **我们的系统与 `KieSession` 交互**，它**用于存储和处理运行时数据**。

> [!note] 核心结论
> ```java
> KieSession session = kc.newKieSession();   // 或使用 kmodule.xml 里定义的具体 session 名
> ```
> **`KieSession` 是应用层唯一需要打交道的对象**：所有 facts 往里 `insert`，规则由它 `fire`，结果也从它里面的对象读出。

### 5. Executing the Rules

- **提供输入数据并且触发 rule**（原代码块丢失）。

> [!note] 补充：执行三步
> ```java
> Customer customer = new Customer(...);   // ① 输入数据（3.2 的 POJO）
> session.insert(customer);                // ② 作为 fact 插入工作内存
> session.fireAllRules();                  // ③ 触发所有匹配规则（结果写回 customer）
> // 读取 customer 里被规则修改的字段即为输出
> session.dispose();                       // ④ 释放
> ```
> **常见疏漏：忘了 `fireAllRules()`** —— fact 插进去了，但没有任何规则执行，看起来"什么都没发生"。

### 7. Troubleshooting（原文缺第 6 节）

原文要点：

1. **Drools 转换 decision table 为 DRL**。
2. **下面代码用于打印和分析 DRL**（代码块丢失）。
3. **`DecisionTableProviderImpl` 是 drools 包中的类**。

> [!note] 核心考点：排错的第一手段——把决策表打印成 DRL
> 因为 **Excel → DRL 是自动转换**，出问题（尤其"结果不符预期但没报错"）时，最有效的办法是**看看它到底生成了什么 DRL**。
> 相关实现类：**`DecisionTableProviderImpl`**（Drools 自带）。
>
> ```java
> // 思路：把 excel 资源交给 provider 转成 DRL 字符串后输出
> String drl = new DecisionTableProviderImpl().loadFromResource(resource);
> System.out.println(drl);
> ```
> 打印出来的内容应当能与第二篇第 3.1 节的 **`RuleSet / Import / CONDITION / ACTION`** 结构一一对应；若**规则条数与预期不符**，问题多半出在 `RuleTable` 起始标记或空白单元格的语义上。

> [!warning] 易错点
> 若 `drools-decisiontables` 依赖没加，运行时会**找不到 `DecisionTableProviderImpl` / 无法识别 `.xls` 资源**；这类错误常表现为空指针或"No such resource type"，而不是明确的"缺少依赖"。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> **概念与模型**
> 1. Drools 属于什么系统？BRMS 的含义？
> 2. 规则引擎的输入与输出分别是什么？（facts 输入 → 依规则处理 → 输出结果）
> 3. 为什么要把业务逻辑集中到规则引擎里？
> 4. Fact 是什么？Rule 的基本结构是什么？（`when` 条件 → `then` 动作）
>
> **第一篇：`.drl` 与三件套**
> 5. 想触发规则需要实例化哪些类？它们各自携带什么信息？
> 6. `KieFileSystem` 是什么？能放哪些资源？
> 7. `KieContainer` 是哪个对象的占位符？
> 8. `KieBuilder.buildAll()` 什么时候算成功？
> 9. `KieSession` 从哪来？如何触发规则（示意过程）？
> 10. `.drl` 文件里 `when` / `then` 各代表什么？
> 11. 示例中的规则靠插入什么数据来触发？
>
> **第二篇：Excel 决策表**
> 12. Drools 支持用什么来管理业务规则？这种形式叫什么？
> 13. Excel 决策表里 `RuleSet` / `Import` / `CONDITION` / `ACTION` 各是什么？
> 14. `Customer` 类承担什么双重身份？
> 15. `KieServices` 的作用是什么？它产出哪些对象？
> 16. `KieBuilder` 构建成功的产物叫什么？它包含哪个配置文件？
> 17. `KieModule` 是被谁、如何加入 `KieRepository` 的？
> 18. 用什么来创建 `KieContainer`？`ReleaseId` 是什么？
> 19. `KieSession` 在架构中扮演什么角色？
> 20. 执行规则的三个动作是什么？
> 21. 决策表会被转换成什么？排错时用什么类打印？

## 相关笔记

- [[Drools]]
- **规则引擎**
- **BRMS**
- **决策表**
- **RETE算法**
- [[Maven]]
- **Excel**
- **业务逻辑**
- **KieSession**
- **KieContainer**
- **KieRepository**
- [[Java]]
