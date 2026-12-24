---
title: "Commons-CLI 命令行解析"
source: "Commons-CLI.txt"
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
source_chars: 5294
---

# Commons-CLI 命令行解析

> [!abstract] 主线
> **Apache Commons CLI** 用于**解析命令行参数并输出帮助信息**。核心是四件套：`[[Options]]`（声明选项）→ `[[CommandLineParser]]`（解析 `String[]`）→ `[[CommandLine]]`（取值）→ `[[HelpFormatter]]`（打印用法）。互斥选项用 `[[OptionGroup]]` 组合。一句话记忆：**addOption 声明 → parse 解析 → hasOption/getOptionValue 取值 → HelpFormatter 出帮助**，比手写 `StringTokenizer` 简单得多。

---

## 正文

### 1. Commons CLI 定位

> [!note] 核心要点
> Commons CLI 用于**解析命令行参数**并提供**格式化的帮助信息**输出。

### 7.2 解析一个简单的命令行

> [!abstract] 基础流程
> `new Options()` 声明选项 → `BasicParser` 解析 `args` → `parser.parse(options, args)` 返回 `CommandLine` → 用 `hasOption` / `getOptionValue` 取值。

```java
CommandLineParser parser = new BasicParser();
Options options = new Options();
options.addOption("h", "help", false, "打印帮助信息");
options.addOption("v", "verbose", false, "打印Verbose信息");
options.addOption("f", "file", true, "保存程序输出");   // true=该选项后带参数
CommandLine cl = parser.parse(options, args);

if (cl.hasOption("h")) { System.out.println("Help Message"); System.exit(0); }
if (cl.hasOption("v")) { boolean verbose = true; }
if (cl.hasOption("f")) { String file = cl.getOptionValue("f"); }   // java xxx -f c:/test → "c:/test"
```

> [!note] addOption 参数含义
> `addOption(short, long, hasArg, description)`：
> - 第 1 参：简写（如 `h`）；第 2 参：全称（如 `help`）；
> - 第 3 参（布尔）：**选项后是否带参数**，`true` 表示带参（如 `-f c:/test`）；
> - 第 4 参：给用户看的描述；
> - 调用时可**混用简写与全称**（`-h` 与 `--help` 等价）。

> [!info] 等价写法（显式 Option 对象）
> `addOption` 内部自动生成 `Option`；也可显式构造：
> ```java
> Option helpOption = new Option("h", "Prints this usage information");
> helpOption.setLongOpt("help");
> options.addOption(helpOption);
> ```

### 7.3 解析复杂的命令行（互斥选项）

> [!abstract] OptionGroup 互斥
> 把**互相排斥**的 Option 放进 `[[OptionGroup]]`，用 `addOptionGroup()` 加入 Options。例：`-f <file> | -m <email>` 二者只能选一，同时指定抛 `[[AlreadySelectedException]]`。

```java
OptionGroup group = new OptionGroup();
group.addOption(OptionBuilder.hasArg(true).withArgName("file").withLongOpt("file").create('f'));
group.addOption(OptionBuilder.hasArg(true).withArgName("email").withLongOpt("email").create('m'));
options.addOptionGroup(group);
CommandLine commandLine = parser.parse(options, args);
// 调用 java xxx -f test.txt -m smtp.xxx → 抛 AlreadySelectedException
```

> [!note] OptionBuilder 链式构造
> `OptionBuilder.hasArg(true).isRequired(true).create('b')`：`hasArg` 表带参、`withArgName` 表参数名、`withLongOpt` 表全称、`isRequired` 表必填。
> ```java
> Option option = OptionBuilder.hasArg(true).isRequired(true).create('b');
> ```

> [!warning] 易错点：互斥要放进同一 OptionGroup
> 不互斥的可并列写 `addOption`；**只有放进同一个 OptionGroup 才会强制互斥**，否则 `-f` 与 `-m` 同时出现不会被拦截。

### 7.4 打印有用的信息（HelpFormatter）

> [!abstract] 帮助输出
> 把 `Options` 交给 `[[HelpFormatter]]`，`printHelp(USAGE, HEADER, options, FOOTER)` 输出格式化用法；解析异常或 `-h` 时调用。

```java
private static final String USAGE  = "[-h] [-v] [-f <file> | -m <email>]";
private static final String HEADER = "SomeApp - A fancy and expensive program, Copyright 2010 Blah.";
private static final String FOOTER = "For more instructions, see our website at: http://www.blah123.org";

private static void printUsage(Options options) {
    HelpFormatter helpFormatter = new HelpFormatter();
    helpFormatter.setWidth(80);
    helpFormatter.printHelp(USAGE, HEADER, options, FOOTER);
}
```

> [!info] 输出示例
> ```
> usage: [-h] [-v] [-f <file> | -m <email>]
> SomeApp - A fancy and expensive program, Copyright 2010 Blah.
>  -f,--file <file>
>  -h,--help            Print this usage information
>  -m,--email <email>
>  -v,--verbose         Print out VERBOSE information
> For more instructions, see our website at: http://www.blah123.org
> ```
> `printHelp` 的第三个参数 `options` 会被**逐行打印**出每个 Option 的简写、全称、描述。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Commons CLI 四个核心类各是什么作用？
> 2. addOption 的四个参数分别含义？第三个布尔参数决定什么？
> 3. 简写与全称能否混用（如 -h 与 --help）？
> 4. hasOption 与 getOptionValue 的区别？
> 5. 如何创建互斥选项？同时指定两个互斥选项抛什么异常？
> 6. OptionBuilder 的 hasArg / withArgName / withLongOpt / isRequired 各表什么？
> 7. HelpFormatter.printHelp 的四个参数？
> 8. setWidth 的作用？
> 9. BasicParser 与 CommandLineParser 的关系？
> 10. 解析失败应在什么时机调用 printUsage？

## 相关笔记

- **Apache Commons CLI**
- **Apache Commons**
- **Options**
- **CommandLineParser**
- **BasicParser**
- **CommandLine**
- **OptionGroup**
- **OptionBuilder**
- **HelpFormatter**
- **AlreadySelectedException**
- **ParseException**
- **命令行解析**
- **命令行参数**
