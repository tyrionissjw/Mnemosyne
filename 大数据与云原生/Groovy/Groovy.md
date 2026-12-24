---
title: "Groovy"
source: "第1章 起步.txt; 第2章 Groovy初始.txt"
author: ""
tags:
  - 大数据与云原生/Groovy
  - Groovy/入门
  - JVM语言
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 1716
---

# Groovy（第1章 起步 · 第2章 Groovy初始）

> [!abstract] 全组合集主线
> 本合集由 **2 个成员**合并而成，**一个都不能少**：
>
> | 序号 | 成员 | 字符数 | 主题 |
> |---|---|---|---|
> | 一 | **第1章 起步** | 688 | 环境搭建与四种运行方式：安装、GVM 多版本管理、`groovysh`、`groovyConsole`、命令行 `groovy` |
> | 二 | **第2章 Groovy初始** | 1028 | 语言初识：语法特性与代码示例 |
>
> 一句话主线：**先把 Groovy 跑起来（第1章），再看看它长什么样（第2章）**。

> [!tip] 复习建议
> 第1章的**四条命令必须能手敲**：`groovysh`、`groovyConsole.bat`、`groovy 文件名`、`groovy -e "…"`。
> 第1章所有命令/示例均为原文原样保留，**建议逐个动手跑一遍**。

---

## 目录概览

| 编号 | 章节 / 主题 | 页码 |
|---|---|---|
| 一 | 第1章 起步 | 无页码（txt 源） |
| 1.1 | 安装 Groovy | — |
| 1.2 | 管理多个版本的 Groovy（GVM） | — |
| 1.3 | 使用 groovysh | — |
| 1.4 | 使用 GroovyConsole | — |
| 1.5 | 命令行中运行 Groovy | — |
| 二 | 第2章 Groovy初始 | 无页码（txt 源） |

---

## 第一部分 第1章 起步

> [!tip] 本部分定位
> **环境章**。回答一个问题：**Groovy 怎么装、怎么跑**。
> 四/五条路径：装好（1.1）→ 管版本（1.2）→ 交互式 shell（1.3）→ GUI 控制台（1.4）→ 命令行跑脚本（1.5）。

### 1.1 安装 Groovy

> [!note] 核心考点（原文原话）
> **1、设置 `Groovy_HOME`，将 `Groovy_HOME\bin` 加入到 PATH。**

| 步骤 | 操作 |
|---|---|
| 1 | 设置环境变量 **`Groovy_HOME`** |
| 2 | 把 **`Groovy_HOME\bin`** 加入 **PATH** |

```bash
# 两个环境变量（Windows 语义示意）
Groovy_HOME = <Groovy 安装目录>
PATH        = %PATH%;%Groovy_HOME%\bin
```

> [!warning] 易错点
> 加到 PATH 的是 **`Groovy_HOME\bin`**（bin 子目录），**不是 `Groovy_HOME` 本身**。
> 直接把安装根目录加进 PATH，敲 `groovy` 会提示"不是内部或外部命令"。

> [!info] 变量名拼写
> 原文写作 **`Groovy_HOME`**（首字母大写、其余小写）。实际环境变量名通常不区分大小写，但**配的时候建议和原文保持一致**。

### 1.2 管理多个版本的 Groovy

> [!note] 核心考点：GVM 是什么（原文原话）
> **1、GVM（Groovy environment maanger）可以用于管理 Groovy 语言的版本以及相关库和工具。**

| 要素 | 说明 |
|---|---|
| 全称（原文） | **GVM（Groovy environment maanger）** |
| 作用 | 管理 **Groovy 语言的版本**以及**相关库和工具** |
| 平台支持 | **支持 Linux**；**Windows 需要使用 cygwin** |

> [!warning] 原文拼写提示（原样保留，不修正）
> 原文把 manager 写作 **"maanger"**，把 Windows 写作 **"winodows"**。本笔记原样保留，考点以术语本义为准：**GVM = Groovy enVironment Manager**。

> [!note] 三条常用命令（原文原话，务必背）

| 目的 | 命令 |
|---|---|
| **查看已安装的语言版本** | **`gvm list groovy`** |
| **下载并安装指定版本** | **`gvm install groovy 2.1.1`** |
| **切换版本** | **`gvm use groovy 2.2.1`** |

```bash
gvm list groovy              # 通过 gvm list groovy 可以看到已安装的语言版本
gvm install groovy 2.1.1     # 想使用特定版本可使用 gvm install groovy 2.1.1 命令，可下载并安装
gvm use groovy 2.2.1         # 切换版本
```

> [!note] 关键解析
> - `list` → **看**有哪些版本；
> - `install` → **装**（原文示例版本 **2.1.1**）；
> - `use` → **切**（原文示例版本 **2.2.1**）。
> 三个动词对应三个动作，**建议一起记**。

> [!warning] 易错点：Windows 用户
> 原文明确：**GVM 支持 Linux；Windows 需要使用 cygwin**。
> 也就是说**原生 Windows 命令行不能直接跑 GVM**，得先装 cygwin 之类的 POSIX 环境。

### 1.3 使用 groovysh

> [!note] 核心考点（原文原话）
> **1、`groovysh` 可以用于输入 groovy 代码。**

```bash
> groovysh
groovy:000 > Math.sqrt(16)
====>4.0
```

| 要素 | 说明 |
|---|---|
| 启动命令 | **`groovysh`** |
| 用途 | **输入 groovy 代码**（交互式 REPL） |
| 提示符 | **`groovy:000 >`** |
| 输出前缀 | **`====>`** |
| 示例 | 输入 `Math.sqrt(16)` → 输出 **`4.0`** |

> [!note] 三条使用要点（原文原话）

| # | 要点 |
|---|---|
| 2 | **如果输入多行代码，在每行后加一个分号。`groovy:` 后面的数字表示已经积累的代码行数** |
| 3 | **支持 Tab 键进行提示** |
| 4 | **`exit` 退出** |

> [!warning] 易错点：多行输入必须加**分号**
> groovysh 里**单行**代码回车即执行；**多行**代码要在**每行末尾加 `;`**，否则它会一直等着你继续输入。
> 判断自己是不是卡在多行模式：看提示符 **`groovy:000`** 里的数字——它会**随积累行数递增**（`000` → `001` → `002`…）。**数字不动 = 还在等第一行；数字一直涨 = 你掉进多行模式了。**

> [!note] 关键结论：`4.0` 而不是 `4`
> 示例输出是 **`4.0`**（浮点数），因为 `Math.sqrt()` 返回 `double`。
> 这也顺带体现了 Groovy 的特性：**直接用 Java 的 `Math` 类**，说明它与 [[Java]] 无缝互操作。

### 1.4 使用 GroovyConsole

> [!note] 核心考点（原文原话）
> **1、Windows 中使用 `groovyConsole.bat`，可以弹出 GUI 工具台进行交互。**

| 要素 | 说明 |
|---|---|
| 平台 | **Windows** |
| 启动文件 | **`groovyConsole.bat`** |
| 效果 | **弹出 GUI 工具台进行交互** |

> [!warning] 易错点：`.bat` 后缀说明这是 Windows 专用
> 原文特意写明 `groovyConsole.bat`，说明它是 **Windows 批处理脚本**；Linux/Mac 下对应的是同名无后缀脚本（原文未提及）。
> 这也是本章唯一一条**明确限定 Windows** 的操作。

### 1.5 命令行中运行 Groovy

> [!note] 核心考点：两种方式

**方式一：跑脚本文件**

> [!note] 原文原话
> **1、`groovy xxx`（`xxx` 是以 `.groovy` 结尾的文件名）**

```bash
> cat Hello.groovy
println "Hello!"
> groovy Hello
Hello!
```

| 要素 | 说明 |
|---|---|
| 脚本文件 | **`Hello.groovy`** |
| 文件内容 | **`println "Hello!"`** |
| 执行命令 | **`groovy Hello`** —— **不带 `.groovy` 后缀** |
| 输出 | **`Hello!`** |

> [!warning] 易错点：命令里**不写后缀**
> 文件名是 `Hello.groovy`，但命令是 **`groovy Hello`**。
> 原文括号里说的是"**`xxx` 是以 `.groovy` 结尾的文件名**"，而示例给的却是 **`groovy Hello`**（无后缀）——**两种写法原文都出现了**，本笔记如实保留两者。
> 实践上：**写 `groovy Hello` 或 `groovy Hello.groovy` 通常都能跑**，但**照抄原文示例时用 `groovy Hello`**。

**方式二：`-e` 直接执行语句**

> [!note] 原文原话
> **2、要在命令行中直接尝试一些语句，请使用 `-e` 选项。**

```bash
groovy -e "println 'hello'"     # 输出 "hello"
```

| 要素 | 说明 |
|---|---|
| 选项 | **`-e`** |
| 用途 | **在命令行中直接尝试一些语句** |
| 示例 | `groovy -e "println 'hello'"` → 输出 `hello` |

> [!warning] 易错点：引号嵌套
> `-e` 后面用**双引号**包住整段代码，代码**内部用单引号**（`println 'hello'`）。
> 反过来写（外层单引号、内层双引号）在部分 shell 下会把字符串吃掉。**照原文的双引号在外、单引号在内**最稳。
> 顺带注意：1.5 方式一里用的是 `println "Hello!"`（双引号），方式二用的是 `println 'hello'`（单引号）——**Groovy 两种引号都能表示字符串**。

> [!info] 四种运行方式横向对比

| 方式 | 命令 | 适用场景 |
|---|---|---|
| 交互式 shell | **`groovysh`** | 边写边试、看 prompt 数字 |
| GUI 控制台 | **`groovyConsole.bat`** | Windows 下可视化交互 |
| 跑脚本文件 | **`groovy Hello`** | 正式脚本 |
| 单行 `-e` | **`groovy -e "println 'hello'"`** | 快速验证一句话 |

---

## 第二部分 第2章 Groovy初始

> [!tip] 本部分定位
> **语言初识章**。核心手法只有一种：**同一段 Java 代码，用 Groovy 一步步简化**，用对比把 Groovy 的特性逼出来。
> 两个小节：2.1.1（Hello Groovy：自动导入 / println / Range for）→ 2.1.2（循环的四种写法）。

### 2.1 从 Java 到 Groovy

> [!abstract] 本节主线
> 拿一个 `Greetings` 小程序做**四次变形**：**Java 版 → Groovy 版（去掉类）→ Groovy 版（`println` + Range）**，顺带引出**自动导入**规则，最后展开**循环的多种写法**。

#### 2.1.1 Hello. Groovy

> [!note] 核心考点：第 1 步 —— Java 写法的代码（原文原样保留）
> **1、首先从 java 编写代码，将其保存为 `Greetings.groovy` 文件中。**

```groovy
public class Greetings {
	public static void main(String[] args) {
		for (int i=0 ; i<3 ; i++) {
			System.out.print("ho ");
		}
		
		System.out.println("Merry Groovy!");
	}
}
```

| 要点 | 说明 |
|---|---|
| 文件名 | **`Greetings.groovy`** |
| 类名 | `Greetings` |
| 循环 | 传统 `for (int i=0 ; i<3 ; i++)` |
| 输出 | 先 3 次 `"ho "`，再 `"Merry Groovy!"` |

> [!warning] 易错点：这段代码是**纯 Java**，却存成了 `.groovy`
> 原文的关键示范就在这里：**Groovy 是 Java 的超集**——**把合法 Java 代码原封不动存成 `.groovy` 也能跑**。
> 这意味着迁移成本极低：**不用一次性重写，可以逐段 Groovy 化**。

> [!note] 核心考点：第 2 步 —— 自动导入（原文原话）
> **2、编写 Groovy 时，不需要导入常用的包；Groovy 自动导入 `java.lang`、`java.util`、`java.io`、`java.net`；也会导入 `java.math.BigDecimal` 和 `java.math.BigInteger` 两个类。**

| 类型 | 自动导入的内容 |
|---|---|
| **包** | **`java.lang`**、**`java.util`**、**`java.io`**、**`java.net`** |
| **类** | **`java.math.BigDecimal`**、**`java.math.BigInteger`** |

> [!note] 记忆锚点
> 四个包：**lang / util / io / net**；两个类：**BigDecimal / BigInteger**。
> 这解释了为什么上面那段 Java 代码里 `System`（属于 `java.lang`）**不需要 import**。

> [!note] 核心考点：第 3 步 —— Groovy 改写（去掉类和 main）
> **3、上述代码用 groovy 改写：**

```groovy
for (int i=0 ; i<3 ; i++) {
	System.out.print("ho ");
}

System.out.println("Merry Groovy!");
```

| 去掉了什么 | 说明 |
|---|---|
| `public class Greetings { }` | **脚本不需要类声明** |
| `public static void main(String[] args)` | **不需要 main 方法** |

> [!warning] 易错点：去掉类 ≠ 没有类
> Groovy 脚本**编译后仍然会生成一个类**（脚本类名默认与文件名相同），只是**你不用手写**。
> 这也是为什么 2.1.1 里文件名 `Greetings.groovy` 与类名 `Greetings` 能对上。

> [!note] 核心考点：第 4 步 —— 进一步简化（`println` + Range）
> **4、甚至可以更进一步，Groovy 能够理解 `println()`，它已经被加入到 `java.lang.Object` 中，它还使用一种以 Range 对象的、更为轻量的 for 循环。**

```groovy
for (i in 0..2) { print 'ho '}
println 'Merry Groovy!'
```

| 简化点 | 说明 |
|---|---|
| **`println()`** | **已被加入到 `java.lang.Object` 中** —— 所以**任何对象上都能直接调**，不必写 `System.out.println` |
| **Range for 循环** | 使用**以 Range 对象**为基础的、**更为轻量**的 for 循环，即 **`0..2`** |

> [!note] 关键结论：三个必须记住的事实
> 1. **`println` 被加进了 `java.lang.Object`**——这是"任何地方都能直接 `println`"的根源。
> 2. **`0..2` 是一个 Range（区间）对象**，不是语法糖而已——它是**真实的对象**。
> 3. 对比三次变形的**代码量**：Java 版 9 行 → Groovy 版 5 行 → 最终版 **2 行**。

> [!info] 简化路径一览
> | 版本 | 代码行数 | 关键变化 |
> |---|---|---|
> | Java 版 | 9 行（含类与 main） | 基准 |
> | Groovy 改写 | 5 行 | 去掉类与 main |
> | 最终版 | **2 行** | `println` + `0..2` Range |
>
> **核心结论：Groovy 的简化不是靠删功能，而是靠"把样板代码变成默认行为"（自动导入、脚本类、Object.println、Range）。**

#### 2.1.2 实现循环的方式

> [!note] 核心考点（原文原话）
> **1、Groovy 没有限制使用传统循环，还有很多优雅的迭代方式。**

| 立场 | 说明 |
|---|---|
| 传统循环（Java 的 `for`） | **没有被限制**，照样能用 |
| 其他方式 | **还有很多优雅的迭代方式**（下面四种） |

> [!tip] 四种迭代方式速查

| 方式 | 示例 | 输出 | 特点 |
|---|---|---|---|
| 传统 `for` | `for (int i=0 ; i<3 ; i++)` | — | Java 风格，可用 |
| Range `for-in` | `for (i in 0..2)` | — | 轻量 |
| **`upto()`** | `0.upto(2) { print "$it" }` | `0 1 2` | **Integer 上的实例方法**，接收**闭包** |
| **`times()`** | `3.times {print "$it "}` | `0 1 2` | **范围从 0 开始**时的简写 |
| **`step()`** | `0.step(10, 2) {print "$it "}` | `0 2 4 6 8` | **跳过一些值**（带步长） |

##### ① `upto()`

> [!note] 核心考点（原文原话，本节最详细的一段）
> **2、`upto()`，它是 groovy 向 `java.lang.Integer` 类中添加的一个便于使用的实例方法，用于迭代。**

```groovy
0.upto(2) { print "$it" }
// 输出：0 1 2
```

| 要素 | 说明 |
|---|---|
| 它是什么 | Groovy **向 `java.lang.Integer` 类中添加的一个实例方法** |
| 用途 | **用于迭代** |
| 调用者 | **`0` 就是一个 Integer 实例** |
| 参数 | **接收一个闭包（closure）作为参数** |
| 输出 | **`0 1 2`** |

> [!note] 关键解析：`it` 是什么（原文原话，必背）
> **`$it` 代表循环的索引值。`upto()` 接收一个闭包作为参数，如果闭包只有一个参数，在 Groovy 中则可以使用默认的名字 `it` 来表示该参数。在 `it` 前加 `$` 让 `print()` 方法打印该变量的值，而不是 `it` 两个字符。**

| 概念 | 说明 |
|---|---|
| **`it`** | 闭包**只有一个参数**时的**默认参数名** |
| **`$it`** | 在 `it` 前加 **`$`** → **取值**（字符串插值），打印的是**变量的值** |
| 不加 `$` | 打印的是**字面量 `it` 两个字符** |

> [!warning] 易错点：`it` vs `$it`
> - 写 `print "it"` → 输出 `it`
> - 写 `print "$it"` → 输出 `0`、`1`、`2`……
> 这个 **`$`** 是 Groovy 的 **GString 字符串插值**标记，**必须在双引号里才生效**。
> 顺带注意 2.1.1 最终版里用的是**单引号**（`print 'ho '`）——**单引号是普通 String，不插值**。

> [!warning] 易错点：`upto` 是"加"到 Integer 上的
> 原文强调 `upto()` 是 Groovy **向 `java.lang.Integer` 类中添加的**方法——Java 的 `Integer` **本来没有这个方法**。
> 这类"给已有 JDK 类打补丁"的手法在 Groovy 里叫 **GDK 方法增强**（原文未使用该术语）。**`0` 能直接 `.upto()`，靠的就是它。**

##### ② `times()`

> [!note] 核心考点（原文原话）
> **3、如果范围从 0 开始，也可使用 `times()`。**

```groovy
3.times {print "$it "}
// 输出：0 1 2
```

| 要素 | 说明 |
|---|---|
| 前提 | **范围从 0 开始**时才适用 |
| 语义 | **`3.times`** = 执行 3 次 |
| 索引范围 | **`0 1 2`**（从 0 到 n-1） |

> [!note] 关键解析：`upto` 与 `times` 的等价关系
> **`0.upto(2)` ≡ `3.times`** —— 都是"**跑 3 次，索引 0/1/2**"。
> 区别：`upto` 要写**上界**（2），`times` 要写**次数**（3）。**`times` 天然从 0 开始**，所以当起点不是 0 时**只能用 `upto` 或 `step`**。

##### ③ `step()`

> [!note] 核心考点（原文原话）
> **4、循环时跳过一些值 `step()`。**

```groovy
0.step(10, 2) {print "$it "}
// 输出：0 2 4 6 8
```

| 要素 | 说明 |
|---|---|
| 用途 | **循环时跳过一些值**（按步长跳） |
| 参数 1 | **`10`** —— 上界（**不含**，输出最大到 8） |
| 参数 2 | **`2`** —— 步长 |
| 输出 | **`0 2 4 6 8`** |

> [!warning] 易错点：上界是**开区间**
> `0.step(10, 2)` 输出 **`0 2 4 6 8`**，**不含 10**。
> 这与 `0..2`（Range，**闭区间**，含 2）的语义不同——**`upto(2)` 含 2，`step(10,2)` 不含 10**。复习时别混。

> [!info] 三个方法的分工记忆
> 一句话概括：**`upto` 管"从 a 到 b"，`times` 管"重复 n 次"，`step` 管"按步长跳"**。
> 核心结论：**它们全都接收闭包，闭包单参数时统一叫 `it`**——这个约定是 Groovy 迭代 API 一致性的来源。

---

## 未纳入源文件

> [!info] 同一原始目录 `Big Data&Cloud\Groovy\` 下只有 2 个文件，**均已纳入本合集**，无遗漏
> - `第1章 起步.txt` ✅ 已纳入（第一部分）
> - `第2章 Groovy初始.txt` ✅ 已纳入（第二部分）
>
> 说明：原目录**不存在第 3 章及以后**的源文件，因此本合集**没有缺章**。若后续需要复习 Groovy 更深入的内容（闭包、元编程、Builder、Groovy SQL 等），需自行补充其他资料。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. 安装 Groovy 要配哪两个东西？（**`Groovy_HOME`**；把 **`Groovy_HOME\bin`** 加入 **PATH**）
> 2. 加到 PATH 的是哪个目录？（**`bin` 子目录**，不是安装根目录）
> 3. GVM 全称是什么？管什么？（**Groovy environment maanger**；管理 Groovy 版本及相关库和工具）
> 4. GVM 支持哪些平台？Windows 怎么办？（**支持 Linux；Windows 需要使用 cygwin**）
> 5. 查看已安装版本的命令？（**`gvm list groovy`**）
> 6. 安装指定版本的命令（原文示例版本）？（**`gvm install groovy 2.1.1`**）
> 7. 切换版本的命令（原文示例版本）？（**`gvm use groovy 2.2.1`**）
> 8. 进入交互式 shell 的命令？（**`groovysh`**）
> 9. groovysh 的提示符长什么样？里面的数字表示什么？（**`groovy:000 >`**；**已积累的代码行数**）
> 10. groovysh 里输入多行代码要注意什么？（**每行后加一个分号**）
> 11. groovysh 支持什么键做提示？（**Tab 键**）
> 12. 怎么退出 groovysh？（**`exit`**）
> 13. Windows 下启动 GUI 控制台用哪个文件？（**`groovyConsole.bat`**）
> 14. 跑脚本文件的命令怎么写？（**`groovy Hello`**，文件是 `Hello.groovy`）
> 15. 命令行直接跑一句话用哪个选项？（**`-e`**，如 `groovy -e "println 'hello'"`）
> 16. `-e` 示例里引号怎么嵌套？（**外层双引号、内层单引号**）
> 17. Groovy 自动导入哪 4 个包？（**`java.lang`、`java.util`、`java.io`、`java.net`**）
> 18. 还自动导入哪 2 个类？（**`java.math.BigDecimal`、`java.math.BigInteger`**）
> 19. 为什么 Groovy 里能直接 `println`？（**`println()` 已被加入到 `java.lang.Object` 中**）
> 20. `0..2` 是什么？（**Range 对象**）
> 21. `upto()` 是被添加到哪个类上的？（**`java.lang.Integer`**）
> 22. `0.upto(2) { print "$it" }` 输出什么？（**`0 1 2`**）
> 23. 闭包只有一个参数时默认叫什么？（**`it`**）
> 24. `it` 和 `$it` 的区别？（**`$it` 是取值插值，`it` 是字面两个字符**）
> 25. `3.times {print "$it "}` 输出什么？适用前提？（**`0 1 2`；范围从 0 开始**）
> 26. `0.step(10, 2)` 输出什么？含不含上界？（**`0 2 4 6 8`；不含 10**）
> 27. Groovy 有没有禁用传统 for 循环？（**没有限制**，照样能用）
> 28. `Hello.groovy` 里的内容是什么？（**`println "Hello!"`**）
> 29. `groovysh` 里 `Math.sqrt(16)` 的输出是什么？（**`====>4.0`**）
> 30. 本合集两个成员各多少字符？（**688 / 1028**）

## 相关笔记

- [[Groovy]]
- **JVM语言**
- [[Java]]
- **GVM**
- **groovysh**
- **GroovyConsole**
- **闭包**
- **Range**
- **GString**
- **字符串插值**
- **自动导入**
- **GDK**
- **upto**
- **times**
- **step**
