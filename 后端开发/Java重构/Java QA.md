---
title: "Java QA"
source: "corpus/2a0fb03808cc3153.txt"
tags:
  - 后端开发/Java
  - Java基础
  - IO/NIO
  - 序列化
  - Socket
  - JDBC
  - Oracle
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 46437
---

# Java QA

> [!abstract] 本篇覆盖什么
> 一份 **60 问的 Java 实战问答合集**（原书编号 1–60），内容横跨 **JDK 与编译 → 文件/目录 IO → [[NIO]]/编码/加密/压缩 → 对象[[序列化]] → **Socket**/**UDP**/URL 网络编程 → 字符串/日期/系统 → [[JDBC]] 与 Oracle 性能优化**。
> 全篇按「**问题 → 做法 → 代码 → 坑**」三层展开，**原书编号一律保留、不折叠任何小节**，并对原文中大量**代码笔误与自相矛盾之处显式标注**（见 0.2 / 0.3）。
> 复习优先级：① Q50 **绑定变量**（Oracle 性能核心）；② Q30 [[序列化]]的 `StreamCorruptedException`；③ Q52–Q55 [[JDBC]] 游标与批处理；④ Q39/Q40 **断点续传**与多线程下载。

> [!info] 章节索引
> | 部分 | 主题 | 编号 | 核心记忆点 |
> |---|---|---|---|
> | 一 | JDK 与编译 | Q1–Q4 | 两个 JRE 的分工、`javac -d`、javadoc 标签、可执行 jar 的 manifest |
> | 二 | 文件与目录 | Q5–Q15 | `length()`、`createTempFile`、递归遍历、缓冲流必须 `flush/close` |
> | 三 | NIO/编码/加密/压缩 | Q16–Q27 | `Charset` 三件套、`FileLock`、DES、ZIP、**Properties** 的 **ISO-8859-1** |
> | 四 | 对象序列化 | Q28–Q32 | `Serializable` vs `Externalizable`、`transient/static`、一对一流对应 |
> | 五 | 网络编程 | Q32–Q40 | **Socket** 中文、**UDP** 多播 D 类地址、`RANGE` **断点续传** |
> | 六 | 字符串/日期/系统 | Q41–Q48 | 转义、进制转换、`SimpleDateFormat` 模式字母、`Runtime.exec` |
> | 七 | JDBC 与 Oracle | Q49–Q60 | 4 种驱动、**绑定变量**、thin vs oci、可滚动可更新 `[[ResultSet]]`、批处理、**BLOB**/**CLOB** |

> [!warning] 0.1 语料结构说明
> 原书编号**存在跳号与重复**，本笔记一律按原文保留：
> - **缺失编号：18、19、20、21、23**（从 Q17 直接跳到 Q22）。
> - **重复编号：32 出现两次**（第一次是「如何利用 `Externalizable` 接口定制序列化过程」，第二次是「如何利用 Socket 传输中文字符」）。本笔记分别记为 **Q32** 与 **Q32′（原书第二个 32）**。
> - 原书 Q49 标题写「四种」但正文列到第 5 条；Q50 内含「1/2/3」三个子块。

> [!warning] 0.2 原文笔误总表（本笔记在各节内再分别标注一次）
> | 原文 | 正确 |
> |---|---|
> | `Java Runtime Enviroment` | `Java Runtime Environment` |
> | `javac -d Hello.java` | `-d` 后必须跟目录，应为 `javac -d . Hello.java` |
> | `@parameter` | `@param` |
> | `Main-class:` | `Main-Class:`（manifest 键名大小写敏感） |
> | `jar -cvfm hello.jar myfest *.*` | 前文建的文件叫 `mytest`，此处写成 `myfest` |
> | `fl` 数组 vs `fi[i]` | 应为 `fl[i]` |
> | `FileInputStream("d:\xx.jepg")` | 单个 `\` 是非法转义，应为 `"d:\\xx.jpeg"`；`.jepg` 亦为笔误 |
> | `oldPath.endWith(...)` | `endsWith` |
> | `int maxxx = 0` / `maxx += size` | 变量名不一致 |
> | `BuffererdReader` | `BufferedReader` |
> | `IOS-8859-1` | `ISO-8859-1` |
> | `charAry.lenth` | `length` |
> | `resize(..., int hight)` | `height` |
> | `isAlphaPrmultiplied` | `isAlphaPremultiplied` |
> | `NotSerializableExcpetion` | `NotSerializableException` |
> | `oos.wirteObject` / `ObjectOoutputStream` | `writeObject` / `ObjectOutputStream` |
> | `public MyPerson implements Externalizable` | 缺 `class` 关键字 |
> | `protected Stirng hostIp` | `String` |
> | `fileNameToGET` / `fileNameToGet` | 同一变量两种写法 |
> | `java.sum.com` | `java.sun.com` |
> | `DonwLoad` / `DownLoad` / `donw.zip` / `down.zip` | 命名前后不一致 |
> | `e.printStatckTrace()` | `printStackTrace()` |
> | `Porcess` | `Process` |
> | `firsst()` / `TYPE_SCROLL_INSITIVE` / `ResultType.` | `first()` / `TYPE_SCROLL_INSENSITIVE` / `ResultSet.` |
> | `preparedStatemet` / `ps.setString(12, 8000)` | `prepareStatement` / `setInt(2, 8000)` |
> | `java:oracle:oci@test` | `jdbc:oracle:oci:@test` |
> | `orcale` / `分许SQL` / `边为22` | `oracle` / `分析 SQL` / `变为 22` |

> [!question] 0.3 阅读本篇时的三个自问
> 1. 「这段代码在 JDK 8 / 11 / 17 上还能跑吗？」（本篇大量示例是 **JDK 1.6/1.7 时代**写法，如 `Security.addProvider(new com.sun.crypto.provider.SunJCE())`、`createTempFile` 的 3 字符前缀、`Cipher.getInstance("DES")`）
> 2. 「原文代码有没有编译不过的地方？」（有，且不少，已在各节 `[!warning]` 中标出）
> 3. 「这是当时的最佳实践还是权宜之计？」（如 Q50 的 `cursor_sharing=force` 原书自己就说了「不是最终解决方法」）

## 目录

- 一、JDK 与编译基础（Q1–Q4）
- 二、文件与目录操作（Q5–Q15）
- 三、NIO、编码、文件锁、加密、压缩（Q16–Q27）
- 四、对象序列化（Q28–Q32）
- 五、网络编程（Q32′–Q40）
- 六、字符串、日期、系统属性与命令执行（Q41–Q48）
- 七、JDBC 与 Oracle（Q49–Q60）
- 复习检查清单
- 相关笔记

## 一、JDK 与编译基础（Q1–Q4）

### Q1 为何在 JDK 安装目录中有两个 JRE？

> 假设 JDK 安装在 `D:\TEST\JDK1.6.0` 目录下，那么默认安装后，会有两个 JRE 目录。

#### Q1.1 ① 两个 JRE 的分工

| JRE | 路径 | 用途 |
|---|---|---|
| **第 1 个** | **`D:\TEST\JDK1.6.0\jre`** | **用于为 JDK 自带的工具提供运行环境**，如 `javac.exe`、`jar.exe` 等，这些工具的代码都放在 **`JAVA_HOME\lib\tools.jar`** 中 |
| **第 2 个** | **`D:\TEST\jre1.6.0_01`** | **用于为开发者编写的代码提供运行环境** |

#### Q1.2 ② 理论 vs 实际

- **理论上，两个 JRE 都能作为开发时 Java 程序的运行环境**；
- **但是 JDK 自带的工具只能使用第 1 个目录下的 JRE**。

#### Q1.3 ③ 控制台执行 `java.exe` 时，操作系统寻找 JRE 的顺序

| 顺序 | 查找位置 |
|---|---|
| **a** | **先查找当前目录有没有 JRE** |
| **b** | **再查找父目录有没有 JRE** |
| **c** | **接着在环境变量 PATH 指定的路径中查找 JRE** |
| **d** | **注册表 `HKEY_LOCAL_MACHINE\SOFTWARE\JavaSoft\Java Runtime Environment\` 查看 `CurrentVersion` 的键值指向哪个 JRE** |

> [!warning] 原文笔误
> 原文写作 `Java Runtime Enviroment`（缺 n），正确为 **`Java Runtime Environment`**。

#### Q1.4 ④ 为什么不会造成版本混乱

- **最常用的是在 PATH 路径环境中查找 JRE 环境**。
- **一般情况下，每一种 Java 软件运行前都通过在批处理文件里临时设置 PATH 值，然后把自己使用的 JRE 路径放到 PATH 路径前面**，所以**肯定会使用自带的 JRE，不会造成版本混乱**。

#### Q1.5 ⑤ JRE 的基础类库与 ClassLoader 查找规则

- **JRE 自带的基础类库主要在 `JRE\lib\rt.jar` 文件中**。
- 程序运行时，**JRE 由 `ClassLoader` 负责查找和加载程序引用到的基础类库和其他类库**：
  - **基础类库**：`ClassLoader` **会自动到 `rt.jar` 中加载**，因为 **OS 通过 PATH 查找 JRE 从而定位 `rt.jar` 的位置**；
  - **其他类库**：`ClassLoader` **通过 CLASSPATH 指定的路径中搜索**，**按照先来先到的原则，放在 ClassPath 前面的类库优先被搜到**。

> [!note] JDK 9 之后的变化（原文未涉及，补充标注）
> JDK 9 引入 **模块化（JPMS）** 后，`rt.jar` 与 `tools.jar` **均已不存在**，基础类库改为 **`jimage` 格式的模块化运行时映像**（`modules` 文件）；JDK 11 起也**不再单独提供 JRE**。
> 因此 Q1 描述的是 **JDK 1.6–1.8 时代**的目录结构。

### Q2 编译 Java 源文件（带包路径）

- 如果 `Hello.java` 在 `D:\test` 中，但 `Hello.java` 中加入了包路径：`package myjava.first`。
- 此时通过 CMD 进入 `D:\TEST`，通过命令 **`javac -d Hello.java`** 编译后，**会自动在 `D:\test\myjava\first\` 路径（该路径自动生成）下生成 `Hello.class`**。

> [!warning] 原文笔误（重要）
> **`javac -d Hello.java` 缺少 `-d` 的目标目录参数**，实际命令应为：
> ```bash
> javac -d . Hello.java      # 或  javac -d D:\test Hello.java
> ```
> `-d` 的含义是「**把生成的 `.class` 按包结构放到指定目录**」，不写目录参数会报错。
> 结论（原文要点）本身是对的：**`-d` 会自动按 `package` 创建 `myjava\first\` 子目录**。

### Q3 如何将程序中的文档注释提取出来生成说明文档？

#### Q3.1 ① 注释形式

**首先，必须使用这种注释形式 `/** .. */`，其中的内容可以被解释为说明文档。**

#### Q3.2 ② JavaDoc 特殊标记

**使用 JavaDoc 特殊标志生成文档。JavaDoc 不但能对一个 Java 源文件生成开发文档，而且能对目录和包生成交叉链接的 HTML 格式的类说明文档。**

| 标记 | 含义（原文） |
|---|---|
| `@author` | 作者信息 |
| `@version` | 版本信息 |
| `@parameter` | 标示参数名以及其意义 |
| `@since` | 标示参数名以及其意义 |
| `@return` | 标志返回值 |
| `@throws` | 标志异常类及抛出条件 |
| `@deprecated` | 标志过时的 |
| `@see` | 交叉参考 |

> [!warning] 原文两处不准确
> 1. **`@parameter` 应为 `@param`**（javadoc 标准标签是 `@param`，且格式为 `@param 参数名 说明`）。
> 2. **`@since` 的说明写错了**：原文写「标示参数名以及其意义」（与 `@param` 重复）。`@since` 的正确含义是「**标明这个 API / 特性是从哪个版本开始引入的**」，如 `@since 1.8`。

#### Q3.3 ③ 生成命令

**`javadoc xxx.java` 即可生成 HTML 格式文档。**

#### Q3.4 ④ javadoc 从哪些内容中提取注释信息

javadoc 生成的 API 文档，主要从以下几个内容提取 javadoc 注释信息：

- **包**
- **public 类和接口**
- **public 方法和 protected 方法**
- **public 属性和 protected 属性**

> [!note] 为什么没有 private？
> javadoc 默认只提取 **public / protected**——因为 API 文档是给**使用方**看的，`private` 属于实现细节。需要看私有成员时用 `-private` 参数。

### Q4 怎么制作双击鼠标就运行的 jar 文件？

#### Q4.1 ① 准备 manifest 文件

**在将 class 打包成 jar 前，先在运行打包命令的目录下建立一个文件 `mytest`（文件名随意，但不能有后缀）**，在文件中输入以下信息：

```
Main-class: demo.com.cn.U
```

> [!warning] 两个硬性格式要求（原文强调）+ 一个笔误
> 1. **冒号和 `demo.com.cn.U` 之间一定要有空格**；
> 2. **文件必须以空行结束**（否则最后一行会被忽略）。
> 3. **原文写作 `Main-class:`，manifest 的键名实际区分大小写，标准写法是 `Main-Class:`。**

#### Q4.2 ② 打包命令

```bash
jar -cvfm hello.jar myfest *.*
```

**生成的 jar 文件就可以双击直接运行。**

> [!warning] 原文笔误
> 前文建立的文件名为 **`mytest`**，此处命令中却写成了 **`myfest`**（t/f 颠倒）。二者必须是同一个文件。

#### Q4.3 ③ 用 bat 脚本调用

**可以写一个 bat 脚本调该 jar，脚本内容为 `java -jar hello.jar`。**

> [!info] 参数含义速记
> `jar -cvfm` = **c**reate + **v**erbose + 指定 **f**ile（jar 名）+ 指定 **m**anifest 文件。
> 顺序必须是 **`-cvfm <jar名> <manifest文件> <要打包的文件>`**，写错顺序会把 manifest 当成 class 打进去。

## 二、文件与目录操作（Q5–Q15）

### Q5 如何判断文件是否为空？

1. **在 `File` 类中，包含一个 `length()` 方法，用于返回文件大小。**
2. **如果文件不存在或文件为空，`length()` 返回 0。**

```java
// 判断文件是否存在，存在是否为空
if (file.exists() && file.length() == 0) { ... }
```

> [!warning] 坑：`length()` 对「目录」的返回值未定义
> `File.length()` **只对文件有意义**；对目录返回值**未指定**（通常为 0 或某个平台相关值）。
> 所以**必须先 `isFile()` 或用 `exists()` 明确语义**。另外 `length()` 返回的是 **long 字节数**，超过 2GB 也不会溢出（不像早期 `int` 的 API）。

### Q6 如何实现文件的创建、删除和移动？

#### Q6.1 文件创建

- **使用 `File` 类中的 `createNewFile()` 和 `createTempFile()` 方法，可以实现创建文件的功能。**

**`public boolean createNewFile()`**：
- **如果指定的文件不存在并成功创建文件，返回 `true`**；
- **如果指定文件已存在，返回 `false`**。

**`public static File createTempFile(...)`**（**重载两次**）：

```java
public static File createTempFile(String prefix, String suffix) throws IOException
public static File createTempFile(String prefix, String suffix, File directory) throws IOException
```

| 参数 | 说明 |
|---|---|
| **`prefix`** | **用于指定生成文件名的前缀，必须至少是 3 个字符长** |
| **`suffix`** | **用于指定生成文件名的后缀字符串，可能是 `null`，在这种情况下，将使用后缀 `".tmp"`** |
| **`directory`** | **用于指定将创建的文件所在的目录，如果使用默认临时文件目录，则该参数为 `null`**（此时等同于 `createTempFile(String prefix, String suffix)`） |

```java
File f = new File("F:\\b.txt");
// 如果 b.txt 不存在，则新建
if (!f.exists()) {
    f.createNewFile();
}
// 在 D 盘下创建一个名为 tmp.log 的文件
File.createTempFile("tmp", "log", new File("d:\\"));
```

> [!warning] 两个坑
> 1. **创建时必须保证父目录（`d:\`）存在，否则文件创建异常**——`createNewFile()` **不会自动创建父目录**，要先 `mkdirs()`。
> 2. **`prefix` 少于 3 个字符会抛 `IllegalArgumentException`**（原文明确要求「至少 3 个字符长」）。

#### Q6.2 文件删除

- **使用 `File` 类中的 `public boolean delete()` 方法，可以实现删除文件的功能。**
  - **它用于删除此抽象路径名表示的文件或目录**；
  - **如果此路径名表示一个目录，则此目录必须为空才能删除**；
  - **当且仅当删除成功时，返回 `true`，否则返回 `false`**。
  - **注：删除前该文件上打开的 I/O 流必须关闭，否则无法删除。**
- **`File` 类还提供了 `deleteOnExit()` 方法，用于在 Java 虚拟机退出的时候请求删除对象所指定的文件。**
  - **注：删除前该文件上打开的 I/O 流必须关闭，否则无法删除。**

> [!warning] `deleteOnExit()` 的两个风险（高频）
> 1. **只在 JVM 正常退出时生效**——`kill -9`、崩溃、断电都不会删，临时文件会**永久残留**。
> 2. **它把所有待删路径缓存在一个 `Set` 里，长期运行的服务会内存泄漏**（典型：长时间运行的 Web 容器不断 `deleteOnExit`）。
> 生产环境请改用 **`Files.delete()` / `Files.deleteIfExists()`**（NIO.2），或自己用 `try-finally` 删除。

#### Q6.3 文件移动

- **`File` 使用 `public boolean renameTo(File dest)` 方法，可实现文件的重命名和移动功能。**

> [!warning] `renameTo` 不可靠（原文未提，补充标注）
> `renameTo()` **跨平台行为不一致**（同一分区通常是原子重命名，**跨分区/跨文件系统会失败且只返回 false，不抛异常**）。
> JDK 7+ 请用 **`Files.move(src, dst, StandardCopyOption.REPLACE_EXISTING)`**（NIO.2），失败会抛明确异常。

#### Q6.4 通用前置检查

**在文件创建、删除和移动前应该使用 `exists()` 方法检测文件或路径是否存在**：
- 例如，在**创建文件操作**中，应首先检测文件是否存在，**如果不存在再创建一个新文件**；
- 另外，**如果文件所在路径不存在，创建文件时也会发生异常**。

### Q7 如何遍历目录中所有的文件

**使用 `File` 类的 `public File[] listFiles()` 方法获取文件夹中的文件和子文件信息**：
- **如果目录为空，则数组也为空**；
- **如果抽象路径名不表示一个目录，或者发生 I/O 异常，则返回 `null`**。

```java
public void fileList(File file) {
    if (file.isFile()) {
        // 如果是文件，输出名字
        file.getName();
    } else if (file.isDirectory()) {
        // 如果是文件夹，输出目录
        file.getName();
        // 获取目录中的子文件以及目录信息
        File[] fl = file.listFiles();
        for (int i = 0; i < fl.length; i++)
            // 递归
            fileList(fl[i]);
    }
}
```

> [!warning] 三个隐患（原文代码）
> 1. **原文写作 `fileList(fi[i])`，应为 `fl[i]`**（l/i 颠倒，编译不过）。
> 2. **`listFiles()` 可能返回 `null`**（非目录或 I/O 异常），**直接 `fl.length` 会 NPE**——必须先判空。
> 3. **递归遍历深目录可能 `StackOverflowError`**；JDK 7+ 推荐 **`Files.walk()` / `Files.find()`**（返回 Stream，惰性、可 `try-with-resources` 关闭）。

### Q8 如何获取文件夹大小

① **遍历目录中所有文件相加**：

```java
long size = 0;
public void getDirSize(File file) {
    if (file.isFile()) {
        size += file.length();
    } else if (file.isDirectory()) {
        File[] fl = file.listFiles();
        for (int i = 0; i < fl.length; i++) {
            getDirSize(fl[i]);
        }
    }
}
```

> [!warning] 用成员变量 `size` 累加的线程安全问题
> 原文把 `size` 作为**成员变量**——**多线程并发调用会互相污染**。应改为**局部变量 + 返回值**：
> ```java
> public long getDirSize(File file) {
>     long size = 0;
>     if (file.isFile()) return file.length();
>     File[] fl = file.listFiles();
>     if (fl != null) for (File f : fl) size += getDirSize(f);
>     return size;
> }
> ```
> 另：符号链接循环会导致**无限递归**（Java 默认不跟随符号链接做环检测）。

### Q9 读、写文件

#### Q9.1 ① 读文件

**原始字节流**：

```java
FileInputStream fs = new FileInputStream("d:\\xx.jpeg");
BufferedInputStream bis = new BufferedInputStream(fs);
byte[] contents = new byte[1024];
int byteRead = 0;
while ((byteRead = bis.read(contents)) != -1) {
    // 处理 contents[0 .. byteRead-1]
}
```

> [!warning] 原文笔误 + 用法坑
> - 原文写作 `new FileInputStream("d:\xx.jepg")`：**单个 `\` 是非法转义（`\x` 不是合法转义序列），编译不过**；且 `.jepg` 应为 `.jpeg`。
> - **`read(byte[])` 返回的是本次实际读到的字节数**，循环体内**必须只处理前 `byteRead` 个字节**（原文循环体为空，未体现这点），否则最后一次会重复处理上一次的残留数据——这是字节流最经典的错误。

**纯文本**：

```java
FileReader f = new FileReader("d:\\xx.txt");
BufferedReader br = new BufferedReader(f);
String tmp = null;
while ((tmp = br.readLine()) != null) {
    // 处理 tmp
}
```

#### Q9.2 ② 写文件（类似）

**原始字节流**：

```java
FileOutputStream fos = new FileOutputStream("d:\\xx.jpeg");
BufferedOutputStream bos = new BufferedOutputStream(fos);
bos.write(new byte[20]);
```

**纯文本**：

```java
FileWriter fw = new FileWriter("d:\\xx.txt");
BufferedWriter bw = new BufferedWriter(fw);
PrintWriter pw = new PrintWriter(bw);
pw.println("aa");
```

> [!info] 四个流的分工
> | 类 | 作用 |
> |---|---|
> | `FileOutputStream` / `FileInputStream` | **节点流**，真正碰磁盘 |
> | `BufferedOutputStream` / `BufferedInputStream` | **缓冲流**，减少系统调用 |
> | `FileWriter` / `FileReader` | **字符流**，按平台默认编码（见 Q17 的乱码陷阱） |
> | `PrintWriter` | **打印流**，提供 `println` 等便捷方法（**注意：默认不自动 flush**） |

### Q10 追加写

① **`FileOutputStream` 和 `FileWriter` 都提供了带 `boolean` 参数的构造函数**：

```java
new FileOutputStream("d:\\a.txt", true);   // true = 追加
new FileWriter("d:\\a.txt", true);         // true = 追加
```

> [!note] 默认值是「覆盖」
> 不带 `boolean` 参数时**默认是覆盖（append = false）**——即每次打开都会把文件**清空**。
> 「日志写一天，第二天只剩最后一条」多半就是这里漏了 `true`。

### Q11 文件、文件夹复制

#### Q11.1 ① 文件复制

```java
void copy(String oldPath, String newPath) {
    int byteread = 0;
    File oldFile = new File(oldPath);
    if (oldFile.exists()) {
        InputStream inStream = new FileInputStream(oldPath);
        FileOutputStream fos = new FileOutputStream(newPath);
        byte[] buffer = new byte[1024];
        while ((byteread = inStream.read(buffer)) != -1) {
            fos.write(buffer, 0, byteread);
        }
    }
}
```

#### Q11.2 ② 文件夹复制

```java
void copyFolder(String oldPath, String newPath) {
    (new File(newPath)).mkdirs();         // 如果文件夹不存在则建立新文件夹
    File a = new File(oldPath);
    String[] file = a.list();             // 返回文件夹下没有相对路径表示的子文件夹或文件
    File temp = null;
    for (int i = 0; i < file.length; i++) {
        if (oldPath.endsWith(File.separator)) {
            temp = new File(oldPath + file[i]);
        } else {
            temp = new File(oldPath + File.separator + file[i]);
        }
        if (temp.isFile()) {
            FileInputStream input = new FileInputStream(temp);
            FileOutputStream output = new FileOutputStream(newPath + "/" + (temp.getName()).toString());
            byte[] b = new byte[1024 * 5];
            int len;
            while ((len = input.read(b)) != -1)
                output.write(b, 0, len);
            output.flush();
            output.close();
            input.close();
        }
        if (temp.isDirectory()) {
            copyFolder(oldPath + "/" + file[i], newPath + "/" + file[i]);
        }
    }
}
```

> [!warning] 原文笔误与三个真实缺陷
> 1. **原文写作 `oldPath.endWith(File.separator)`，应为 `endsWith`**（少 s，编译不过）。
> 2. **流没有用 `try-with-resources`**——中途抛异常会**泄漏文件句柄**。
> 3. **`a.list()` 可能返回 `null`**（非目录或 I/O 错误）→ `file.length` NPE。
> 4. **混用 `File.separator` 与硬编码 `"/"`**——Windows 下 `newPath + "/" + ...` 虽然通常也能工作，但**不严谨**。
> JDK 7+ 正确做法：**`Files.copy(src, dst, StandardCopyOption.REPLACE_EXISTING)`**，目录递归用 **`Files.walkFileTree()`**。

### Q12 在任意位置读写（`RandomAccessFile`）

① **`RandomAccessFile` 类同时实现了 `DataInput` 和 `DataOutput` 接口，因此它既可以读也可以写文件。**
- **该类通过一个文件指针来指定读写的位置，默认该指针处于文件开始处。**
- **该文件指针可以通过 `getFilePointer()` 方法读取，并通过 `seek()` 方法设置控制指针位置，实现在文件的任何位置读取或写入数据。**

#### Q12.1 ② 构造函数

```java
public RandomAccessFile(File file, String mode) throws FileNotFoundException
public RandomAccessFile(String file, String mode) throws FileNotFoundException
```

| mode | 含义（原文） |
|---|---|
| **`r`** | **只读方式打开，调用任何 `write` 方法报错** |
| **`rw`** | **读取和写入，如果文件尚不存在，则尝试创建该文件** |
| **`rws`** | **打开以便读取和写入，它要求对文件的内容或元数据的每个更新都同步写入到基础存储设备** |
| **`rwd`** | **打开以便读取和写入，它要求对文件的内容的每个更新都同步写入到基础存储设备** |

**后两种模式便于减少 I/O 操作数量。**

> [!warning] 原文这句话说反了（重要）
> 原文说「**后两种模式便于减少 I/O 操作数量**」——**恰恰相反**：`rws`/`rwd` 要求**每次更新都同步落盘**，会**显著增加** I/O 操作数量（这是它们的代价），换来的是**崩溃时数据不丢**。
> 正确理解：
> | mode | 同步内容 | 代价 |
> |---|---|---|
> | `rw` | 仅写入 OS 缓存 | 最快，掉电可能丢 |
> | `rwd` | **文件内容**每次更新同步到存储设备 | 较慢 |
> | `rws` | **文件内容 + 元数据**（如文件长度）每次更新同步 | 最慢 |

#### Q12.2 ③ 示例

```java
RandomAccessFile rf = new RandomAccessFile("c:\\a.txt", "rw");
rf.seek(rf.length());      // 定位到指定位置，以字节为单位（此处=追加到末尾）
rf.writeByte('a');
rf.seek(0);
(char) rf.read();
rf.close();
```

> [!note] 典型用途
> **断点续传、多线程下载、日志尾部追加、大文件随机访问**（见 Q40 多线程下载正是用 `RandomAccessFile.seek()` 定位写入）。

### Q13 使用 Buffered 缓冲流写文件，为什么内容没有写入？

1. **`OutputStream` 和 `Writer` 输出流中，都提供了 `flush()` 和 `close()` 方法。**
2. **在使用缓冲区流写文件时，消息先写入缓冲区，如果不显式调用 `flush()` 和 `close()` 方法，则无法将缓冲区中的信息输出到目标文件中，因此文件为空。**
3. **调用 `close()` 方法时，默认执行 `flush()`。**

> [!warning] 最高频的 IO 错误
> 「程序跑完，文件是空的」——**99% 是忘了 `close()`**（`close()` 会隐式 `flush()`）。
> 正确写法永远是 **`try-with-resources`**：
> ```java
> try (BufferedWriter bw = new BufferedWriter(new FileWriter("a.txt"))) {
>     bw.write("...");
> }   // 自动 close → 自动 flush
> ```
> 另：`PrintWriter` 只有构造时传了 **`autoFlush=true`** 才会在 `println` 后自动 flush，否则同样需要 `close()`。

### Q14 如何实现文件的分割与合并

① **多线程下载、断点续传等功能都要用到文件的分割与合并，`RandomAccessFile` 可以实现文件的分割与合并。**

#### Q14.1 ② 文件分割

```java
public void cut(String fileName, String filterFolder, int size) throws Exception {
    size = size * 1024;
    int maxx = 0;
    // 如果输出目录不存在则创建
    File outFolder = new File(filterFolder);
    if (!outFolder.exists())
        outFolder.mkdirs();
    File inFile = new File(fileName);
    int fileLength = (int) inFile.length();   // 取得文件大小
    int value;                                 // 取得要分割个数
    RandomAccessFile inn = new RandomAccessFile(inFile, "r");
    value = fileLength / size;
    int i = 0;
    // 根据要分割的数目输出文件
    for (int j = 0; j < value; j++) {
        File outFile = new File(filterFolder + File.separator + inFile.getName() + j + "tmp");
        RandomAccessFile outt = new RandomAccessFile(outFile, "rw");
        maxx += size;
        for (; i < maxx; i++) {
            outt.write(inn.read());
        }
        outt.close();
    }
    // 剩余不足一块的部分
    File outFile = new File(filterFolder + File.separator + inFile.getName() + value + "tmp");
    RandomAccessFile outt = new RandomAccessFile(outFile, "rw");
    for (; i < fileLength; i++)
        outt.write(inn.read());
    outt.close();
    inn.close();
}
```

> [!warning] 原文代码的四处问题（重要）
> 1. **`int maxxx = 0` 声明，循环里却用 `maxx += size`**——变量名不一致，编译不过（本笔记统一为 `maxx`）。
> 2. **最后一个分片的文件名用了循环变量 `j`**，而 `j` 是 `for` 语句内的局部变量，**循环外不可见，编译不过**。本笔记按语义改为 `value`（即分片序号）。
> 3. **逐字节 `inn.read()` + `outt.write()`**：`read()` 返回 `int`（0~255），EOF 返回 -1；**每次一个字节的方法调用，性能极差**（大文件会慢到不可用）。应改为**字节数组批量读写**。
> 4. **`(int) inFile.length()` 强转**：**超过 2GB 的文件会溢出成负数**，导致分割逻辑错乱。应使用 `long`。

#### Q14.2 ③ 文件合并

```java
public void unit(String fileName, String filterFolder, final String filterName) throws Exception {
    File[] tt;
    File inFile = new File(filterFolder);   // 在当前目录下的文件
    File outFile = new File(fileName);      // 取得输出名
    RandomAccessFile out = new RandomAccessFile(outFile, "rw");
    // 取得符合条件的文件
    tt = inFile.listFiles(new FilenameFilter() {
        public boolean accept(File dir, String name) {
            String rr = new File(name).toString();
            return rr.endsWith(filterName);
        }
    });
    // 合并
    for (int i = 0; i < tt.length; i++) {
        RandomAccessFile inn = new RandomAccessFile(tt[i], "r");
        int c;
        while ((c = inn.read()) != -1)
            out.write(c);            // 原文写作 outt.write(c)
    }
}
```

> [!warning] 原文笔误与两个严重缺陷
> 1. **原文写作 `outt.write(c)`，但方法内只定义了 `out`，没有 `outt`**——编译不过。本笔记改为 `out.write(c)`。
> 2. **合并顺序依赖 `listFiles()` 的返回顺序——这是未定义的！** 文件名形如 `xxx0tmp`、`xxx1tmp`、`xxx2tmp`…，**字典序排序时 `10tmp` 会排在 `2tmp` 前面**，导致**文件内容错乱**。
>    **必须按分片序号显式排序**（或文件名补零，如 `xxx000tmp`）。
> 3. **同样存在逐字节读写的性能问题**与**未关闭流**的问题。

> [!question] 自测
> 文件分割/合并在什么场景下必须自己实现，而不是直接调 `Files.copy`？
> 答：**需要按字节区间精确控制、需要断点续传、需要多线程并发写同一文件**时（配合 `RandomAccessFile.seek()`），`Files.copy` 做不到。

### Q15 如何使用 NIO 读写文件

#### Q15.1 ① 读操作

```java
public static String fileReader(File fileName) {
    String fileContent = null;
    FileInputStream fis = new FileInputStream(fileName);
    // 得到文件通道
    FileChannel fc = fis.getChannel();
    // 创建 ByteBuffer 缓冲区，大小可根据实际情况指定
    ByteBuffer bb = ByteBuffer.allocate(10000);
    fc.read(bb);
    bb.flip();
    fileContent = new String(bb.array());
    return fileContent;
}
```

#### Q15.2 ② 写操作

```java
public static String fileWriter(File fileName, String s) {
    String fileContent = null;
    FileOutputStream fos = new FileOutputStream(fileName);
    FileChannel fc = fos.getChannel();
    byte[] bts = s.getBytes();
    ByteBuffer bb = ByteBuffer.allocate(bts.length);
    bb.put(bts);
    bb.flip();
    fc.write(bb);
    return fileContent;
}
```

#### Q15.3 ③ 文件复制

```java
public static void copy(String srcFile, String destFile) {
    ByteBuffer bb = ByteBuffer.allocate(10000);
    FileChannel in = new FileInputStream(srcFile).getChannel();
    FileChannel out = new FileOutputStream(destFile).getChannel();
    int len = -1;
    while ((len = in.read(bb)) != -1) {
        // 在 write 前，重置 position 和 limit
        bb.flip();
        // 从 position 位置写到 limit 位置
        out.write(bb);
        // 初始化 position\limit\capacity 位置，为下一次循环做准备
        bb.clear();
    }
}
```

> [!abstract] `ByteBuffer` 三指针与 `flip()`/`clear()`（NIO 核心）
> | 操作 | position | limit | capacity | 用途 |
> |---|---|---|---|---|
> | **初始 `allocate(n)`** | 0 | n | n | 可写 n 字节 |
> | **`put()` / `read()`** | 前移到已写末尾 | 不变 | n | **写模式** |
> | **`flip()`** | **置 0** | **置为原 position** | n | **切换到读模式** |
> | **`get()` / `write()`** | 前移 | 不变 | n | **读模式** |
> | **`clear()`** | 置 0 | 置为 capacity | n | **切回写模式**（**不擦除数据**） |
>
> **口诀：`flip()` 之后才能读，`clear()` 之后才能写。**

> [!warning] 三个常见错误
> 1. **`flip()` 之后忘了 `clear()`** → 第二次 `read` 时 limit=0，**读不到任何数据，死循环退出或一直返回 0**。
> 2. **`new String(bb.array())` 忽略了有效长度**——`array()` 返回的是**整个底层数组**（10000 字节），未读满时尾部会有一堆 `\u0000`。正确写法：
>    ```java
>    fileContent = new String(bb.array(), 0, bb.limit());   // 或 StandardCharsets.UTF_8
>    ```
> 3. **`fc.read(bb)` 只读一次**——**文件大于 10000 字节时会截断**！必须像「文件复制」那样循环读。
>
> 另：JDK 7+ 有更简单的方式：`Files.readAllBytes()` / `Files.write()` / `Files.copy()`；超大文件用 **`FileChannel.transferTo()`/`transferFrom()`**（零拷贝，见 [[importNew2]] 的 NIO 部分）。

## 三、NIO、编码、文件锁、加密、压缩（Q16–Q27）

> [!warning] 原文缺号
> 原书**没有 18、19、20、21、23**，从 Q17 直接跳到 Q22。本笔记按原文保留编号，**不补写、不编造**。

### Q16 字符编码和解码

① **在 NIO 中，提供了字符集、编码和解码相关的 API，放在 `java.nio.charset` 包中：**

| 类 | 作用 |
|---|---|
| **`Charset`** | **字符集，用于描述字符和字节之间的命名映射关系** |
| **`CharsetDecoder`** | **解码器，用于实现将字节解码为字符** |
| **`CharsetEncoder`** | **编码器，用于实现将字符编码为字节** |

```java
Charset cs = Charset.forName("UTF-8");
CharsetEncoder enc = cs.newEncoder();
CharsetDecoder dec = cs.newDecoder();
```

> [!note] 记忆方向
> **编码（Encoder）= 字符 → 字节**（写出）；**解码（Decoder）= 字节 → 字符**（读入）。
> 编码/解码**不一致**就是乱码的唯一根因（见 Q17、Q32′）。

### Q17 如何解决 `FileReader` 读文件乱码问题

1. **一般如果文件包含中文，为避免乱码，都会使用 `FileReader` 类读文件。但在有些情况下，`FileReader` 同样产生乱码。**
2. **如果文件保存的时候使用的是 UTF-8，而中文操作系统使用 `FileReader` 读取就会乱码，因为中文操作系统平台的默认字符集为 GBK，而 `FileReader` 使用操作系统的编码读取文件。**

> [!warning] 这是最关键的一条
> **`FileReader` / `FileWriter` 无法指定字符集**，永远使用**平台默认编码**——这就是为什么「在我机器上是好的，到服务器就乱码」。
> **生产代码一律禁用 `FileReader`/`FileWriter`。**

3. **上述问题解决方法，放弃使用 `FileReader`：**

```java
FileInputStream fis = new FileInputStream("d:\\tt.txt");
InputStreamReader isr = new InputStreamReader(fis, "UTF-8");
BufferedReader br = new BufferedReader(isr);
...
```

> [!warning] 原文笔误
> 原文写作 **`BuffererdReader`**（多了 er），正确为 **`BufferedReader`**。
> 另外 `new InputStreamReader(fis, "UTF-8")` 在 JDK 8 会抛 `UnsupportedEncodingException`，JDK 8+ 更推荐 **`StandardCharsets.UTF_8`**（常量，无需捕获异常，也不会拼错字符串）。

### Q22 如何实现文件锁定功能

> [!warning] 原文缺号提示
> 此处直接从 Q17 跳到 **Q22**（18–21 在原书中不存在）。

#### Q22.1 ① 两种方式

**两种方式：`RandomAccessFile` 和 `FileChannel`。**

#### Q22.2 ② `RandomAccessFile` 实现锁定

**指定访问模式：`new RandomAccessFile(file, "rws");`**
- **`rw` 代表读写，`s` 代表同步，就是锁。**

> [!warning] 原文概念错误（重要）
> **`rws` 中的 `s` 是「同步落盘」（synchronous），不是「锁」（lock）。**
> 见 Q12 的 mode 表：`rws` = 内容 + 元数据同步写入存储设备；`rwd` = 仅内容同步。
> **`RandomAccessFile` 本身根本不提供文件锁 API**——真正的锁只有 **`FileChannel.lock()` / `tryLock()`**（见 Q22.3）。
> 如果要「独占写」，正确做法是**获取 `FileLock`**，而不是靠 `rws` 模式。

#### Q22.3 ③ `FileChannel` 实现锁定

```java
RandomAccessFile raf = new RandomAccessFile(file, "rw");
FileChannel fc = raf.getChannel();
// 尝试获取文件锁，如果其他用户在使用将返回 null
FileLock fl = fc.tryLock();
if (fl.isValid()) {
    ...
    fl.release();        // 释放文件锁
} else {
    // 其他用户正在执行写入操作
}
```

**也可使用 `FileChannel` 的 `lock()` 方法，`lock()` 是一个阻塞方法，只有获取锁后才能继续执行后面代码。**

> [!info] `lock()` vs `tryLock()` vs 共享锁
> | 方法 | 阻塞 | 拿不到时 |
> |---|---|---|
> | **`lock()`** | ✅ 阻塞 | 一直等到拿到锁 |
> | **`tryLock()`** | ❌ 非阻塞 | **返回 `null`** |
> | **`lock(pos, size, shared)`** | ✅ | 可锁定**文件的某个区域**，`shared=true` 为共享锁（读锁） |
>
> **重要限制（原文未提，必须知道）**：
> 1. `FileLock` 是 **JVM 进程级（ advisory，建议性）锁**——**同一 JVM 内的多个线程不会互斥**，只对**其他进程**有效。
> 2. 在**多数 Unix 系统上**，`FileLock` 是**建议性**的，不配合的进程可以无视它。
> 3. **NFS 等网络文件系统上行为不可靠**。
> 4. 用完**必须 `release()`**，最好放在 `try-finally`。

### Q24 文件加密、解密

① **使用 DES 算法，加密密钥和解密密钥相同（对称加密）。**

```java
public class MySecurity {
    private static String strDefaultKey = "hnztzwm";
    private Cipher encryptCipher = null;
    private Cipher decryptCipher = null;

    // 获取密钥
    public Key getKey(byte[] arrBTmp) throws Exception {
        byte[] arrB = new byte[8];
        for (int i = 0; i < arrBTmp.length && i < arrB.length; i++) {
            arrB[i] = arrBTmp[i];
        }
        // 生成密钥
        Key key = new SecretKeySpec(arrB, "DES");
        return key;
    }

    public MySecurity() throws Exception {
        this(strDefaultKey);
    }

    public MySecurity(String strKey) throws Exception {
        // JDK1.7
        Security.addProvider(new com.sun.crypto.provider.SunJCE());
        Key key = getKey(strKey.getBytes());
        encryptCipher = Cipher.getInstance("DES");
        encryptCipher.init(Cipher.ENCRYPT_MODE, key);
        decryptCipher = Cipher.getInstance("DES");
        decryptCipher.init(Cipher.DECRYPT_MODE, key);
    }

    public byte[] encyptStr() throws Exception {
        String str = "年后";
        return encryptCipher.doFinal(str.getBytes());
    }

    public String decyptStr(byte[] b) throws Exception {
        return new String(decryptCipher.doFinal(b));
    }

    public static void main(String[] args) throws Exception {
        MySecurity ms = new MySecurity();
        byte[] b = ms.encyptStr();
        System.out.println(ms.decyptStr(b));
    }
}
```

> [!warning] 这段代码放到今天有 5 个问题（必须知道）
> 1. **DES 已不安全**（56 位有效密钥，1999 年即可暴力破解）。**必须用 `AES`**（`Cipher.getInstance("AES/CBC/PKCS5Padding")`）。
> 2. **`Cipher.getInstance("DES")` 没写模式与填充**——会使用**提供商默认值**（通常是 `DES/ECB/PKCS5Padding`），**跨平台/跨 JDK 可能不一致**。应**显式写全**。
> 3. **`Security.addProvider(new com.sun.crypto.provider.SunJCE())`**：JDK 8 起 SunJCE **已默认注册**，且 `com.sun.*` 是**内部 API**，模块化后会编译告警/失败。这一行可以删掉。
> 4. **密钥硬编码在源码里**（`strDefaultKey = "hnztzwm"`）——生产环境等于没加密。应从 KMS / 环境变量 / 配置文件（且配置本身加密）读取。
> 5. **`str.getBytes()` 不指定字符集** → 跨平台编码不一致（呼应 Q17）；`new String(...)` 同理。
> 6. 原文方法名 `encyptStr` / `decyptStr` 拼写为 **encypt/decypt**（缺 r），与 `encrypt/decrypt` 不一致。
>
> **ECB 模式的额外警告**：相同明文块 → 相同密文块，**会泄露数据模式**（经典「ECB 企鹅图」问题）。**永远不要用 ECB**。

### Q25 如何实现对文件和目录的压缩、解压缩

① **Java 支持的压缩格式有 zip、gzip 和 jar 等。下面介绍 zip 格式的压缩和解压缩：**
- **压缩时可以使用 `ZipEntry` 和 `ZipOutputStream` 类**；
- **解压缩时可以使用 `ZipEntry` 和 `ZipInputStream` 类。**

#### Q25.1 文件压缩

```java
public static void zip(String[] files, String destZip) throws IOException {
    FileOutputStream fos = new FileOutputStream(destZip);
    BufferedOutputStream bos = new BufferedOutputStream(fos);
    ZipOutputStream zos = new ZipOutputStream(bos);
    // 循环读文件压缩
    for (int i = 0; i < files.length; i++) {
        String file = files[i];
        FileInputStream fis = new FileInputStream(file);
        BufferedInputStream bis = new BufferedInputStream(fis);
        // 获取文件名，创建条目并添加到 zip 中
        File f = new File(file);
        ZipEntry zl = new ZipEntry(f.getName());
        zos.putNextEntry(zl);
        // 读取文件中的字节信息，压入条目
        int tmp = -1;
        while ((tmp = bis.read()) != -1)
            zos.write(tmp);
        zos.closeEntry();
        bis.close();
        fis.close();
    }
    zos.close();
    bos.close();
    fos.close();
}
```

#### Q25.2 文件解压缩

```java
public static void unzip(String zipFile, String destpath) throws IOException {
    FileInputStream fis = new FileInputStream("c:\\a.zip");
    ZipInputStream zis = new ZipInputStream(fis);
    ZipEntry zl = null;
    while ((zl = zis.getNextEntry()) != null) {
        if (zl.isDirectory()) {                       // 原文写作 zl.isDirectory() != null
            File f = new File("c:\\" + zl.getName());
            f.mkdirs();
        } else {
            String file = zl.getName();
            FileOutputStream fos = new FileOutputStream(destpath + file);
            int tmp = -1;
            while ((tmp = zis.read()) != -1)
                fos.write(tmp);
        }
    }
}
```

> [!warning] 原文笔误
> 原文写作 **`if (zl.isDirectory() != null)`**——`isDirectory()` 返回 **`boolean`**，**不能与 `null` 比较，编译不过**。本笔记改为 `if (zl.isDirectory())`。

#### Q25.3 目录压缩

**采用递归方式遍历压缩目录中的文件以及子目录中文件：**

```java
public void zip(String zipFileName, String inputFile) throws Exception {
    File file = new File(inputFile);                  // 原文写作 inputFikle
    ZipOutputStream out = new ZipOutputStream(new FileOutputStream(zipFileName));
    zip(out, file, "");
    out.close();
}

private void zip(ZipOutputStream out, File f, String base) throws Exception {
    if (f.isDirectory()) {
        File[] fl = f.listFiles();
        // 对于目录不需要进行 write 方法
        out.putNextEntry(new ZipEntry(base + "/"));
        base = base.length() == 0 ? "" + base + "/" : base + "/";
        for (int i = 0; i < fl.length; i++) {
            zip(out, fl[i], base + fl[i].getName());
        }
    } else {
        out.putNextEntry(new ZipEntry(base));
        FileInputStream in = new FileInputStream(f);
        int b;
        while ((b = in.read()) != -1)
            out.write(b);
        in.close();
    }
}
```

> [!warning] 原文两处笔误 + 一个逻辑问题
> 1. **`new File(inputFikle)`** —— 应为 **`inputFile`**（k/l 颠倒，编译不过）。
> 2. **`ZipOutputStream` 变量名不一致**：`zip(out, file, "")` 与 `out.close()` 用的是 `out`，但方法签名与声明中写的是 `zos`，本笔记统一为 `out`。
> 3. **`base = base.length() == 0 ? "" + base + "/" : base + "/"`**：三元表达式**两个分支结果相同**（`"" + base + "/"` 等价于 `base + "/"`），属冗余写法，按原文保留并标注。
> 4. **逐字节 `read()`/`write()`** 性能极差（同 Q14），应改为缓冲区批量读写。

#### Q25.4 目录解压缩

```java
public void unzip(String zipFileName, String outputDirectory) {
    ZipInputStream in = new ZipInputStream(new FileInputStream(zipFileName));
    ZipEntry z;
    while ((z = in.getNextEntry()) != null) {
        if (z.isDirectory()) {
            String name = z.getName();
            name = name.substring(0, name.length() - 1);
            File f = new File(outputDirectory + File.separator + name);
            f.mkdir();
        } else {
            File f = new File(outputDirectory + File.separator + z.getName());
            f.createNewFile();
            FileOutputStream out = new FileOutputStream(f);
            int b;
            while ((b = in.read()) != -1)
                out.write(b);
            out.close();
        }
    }
    in.close();
}
```

> [!warning] Zip Slip 安全漏洞（原文完全没有提及，但极其重要）
> 上面这段代码**直接用 `z.getName()` 拼输出路径**——如果 zip 中包含 `../../etc/passwd` 这类条目，**解压时会写到目标目录之外**，这就是著名的 **Zip Slip（CVE 众多）**。
> 正确做法：**校验归一化后的路径必须仍在目标目录内**：
> ```java
> Path destDir = Paths.get(outputDirectory).toRealPath();
> Path target  = destDir.resolve(z.getName()).normalize();
> if (!target.startsWith(destDir)) throw new IOException("Zip entry outside target: " + z.getName());
> ```
> 另：父目录可能不存在，应先 `f.getParentFile().mkdirs()`（原文只 `createNewFile()`，父目录缺失会失败）。

### Q26 如何读写 properties 文件

#### Q26.1 读

```java
public void read(String fileName) {
    Properties props = new Properties();
    try {
        props.load(this.getClass().getClassLoader().getResourceAsStream(fileName));
        Enumeration en = props.propertyNames();
        while (en.hasMoreElements()) {
            String key = (String) en.nextElement();
            String value = props.getProperty(key);
        }
    } catch (Exception e) {
        e.printStackTrace();
        return;                 // 原文写作 return null（方法声明为 void，编译不过）
    }
}
```

> [!warning] 原文笔误
> 方法声明为 **`void`**，但 catch 块里写了 **`return null`**——编译不过。本笔记改为 `return`。

#### Q26.2 写

```java
public void write(String fileName, String key, String value) {
    Properties props = new Properties();
    String path = this.getClass().getClassLoader().getResource("").getPath().substring(1);
    path = path + fileName;
    try {
        OutputStream fos = new FileOutputStream(path);
        props.setProperty(key, value);      // 原文写作 prop.setProperty
        props.store(fos, "comments");       // 原文写作 prop.store
    } catch (IOException e) {
        e.printStackTrace();
    }
}
```

> [!warning] 原文笔误 + 两个真实问题
> 1. **变量名不一致**：声明的是 `props`，使用时写成 **`prop`**（编译不过）。
> 2. **`store()` 会覆盖整个文件，且不保留原有注释与顺序**——`Properties` 基于 `Hashtable`，**`store()` 输出顺序是无序的**（还会写入时间戳）。
> 3. **用 `getResource("").getPath().substring(1)` 拼路径**：**在 jar 包中运行时 `getResource("")` 可能返回 null**，且 `getPath()` 未处理 URL 编码（路径含中文/空格会出错）。

#### Q26.3 中文乱码的成因与解决

**由于 `Properties` 类读取 property 文件使用的是 ISO-8859-1 编码，中文在读写时就会发生乱码。**

- **使用 JDK 的 `native2ascii` 将中文字符编码，就不会乱码。**
- **读取前先将 key 编码为 ISO-8859-1 传入 `props.getProperty(key)` 中，再将得到的值编码为需要的编码：**

```java
value = new String(value.getBytes("ISO-8859-1"), "UTF-8");
```

**写入前将要写入的字符串编码，再写入：**

```java
public String convert(String s) {
    String unicode = "";
    char[] charAry = new char[s.length()];
    for (int i = 0; i < charAry.length; i++) {       // 原文写作 charAry.lenth
        charAry[i] = (char) s.charAt(i);
        if (Character.isLetter(charAry[i]) && charAry[i] > 255)
            unicode += "\\u" + Integer.toString(charAry[i], 16);
        else
            unicode += charAry[i];
    }
    return unicode;                                   // 原文方法没有 return 语句
}
```

> [!warning] 原文笔误
> 1. **`charAry.lenth`** → 应为 **`charAry.length`**。
> 2. **`convert(String s)` 方法体结尾没有 `return` 语句**，编译不过。
> 3. 原文写作 **`IOS-8859-1`**，正确为 **`ISO-8859-1`**（字母顺序不同）。

> [!note] JDK 9 之后的变化（补充标注）
> **JDK 9 起 `Properties.load(Reader)` / `store(Writer)` 支持 UTF-8**，默认 `properties` 文件也改为 **UTF-8** 读取（可通过 `sun.jnu.encoding` 等系统属性控制）。
> **JDK 9+ 不再需要 `native2ascii`**，`native2ascii` 工具也**已在 JDK 9 中被移除**。

### Q27 生成缩略图

1. **首先将图片信息读取到 `BufferedImage` 对象中，接着构造缩略图 `BufferedImage` 对象，最后将缩略图输出。`ImageIO` 类提供了 `read()` 和 `write()` 方法，用于读写图片中的信息。**

2. 示例：

```java
public static void saveImageAsJpg(String fromFileStr, String saveToFileStr, int width, int height) {
    BufferedImage srcImage;
    String imgType = "JPEG";
    if (fromFileStr.toLowerCase().endsWith(".png")) {
        imgType = "PNG";
    }
    File saveFile = new File(saveToFileStr);
    File fromFile = new File(fromFileStr);
    srcImage = ImageIO.read(fromFile);
    srcImage = resize(srcImage, width, height);      // 原文写作 hight
    ImageIO.write(srcImage, imgType, saveFile);
}

public static BufferedImage resize(BufferedImage source, int targetW, int targetH) {
    int type = source.getType();
    BufferedImage target = null;
    double sx = (double) targetW / source.getWidth();
    double sy = (double) targetH / source.getHeight();
    // 等比例缩放
    if (sx > sy) {
        sx = sy;
        targetW = (int) (sx * source.getWidth());
    } else {
        sy = sx;
        targetH = (int) (sy * source.getHeight());
    }
    if (type == BufferedImage.TYPE_CUSTOM) {
        ColorModel cm = source.getColorModel();
        WritableRaster raster = cm.createCompatibleWritableRaster(targetW, targetH);
        boolean b = cm.isAlphaPremultiplied();       // 原文写作 isAlphaPrmultiplied
        target = new BufferedImage(cm, raster, b, null);
    } else {
        target = new BufferedImage(targetW, targetH, type);
        Graphics2D g = target.createGraphics();
        g.setRenderingHint(RenderingHints.KEY_RENDERING, RenderingHints.VALUE_RENDER_QUALITY);
        g.drawRenderedImage(source, AffineTransform.getScaleInstance(sx, sy));
        g.dispose();
        return target;                                // 注意：return 在 else 分支内（见下方警告）
    }
    return target;                                    // 原文此处缺失
}
```

> [!warning] 原文三个问题
> 1. **参数名 `hight`** → 应为 **`height`**。
> 2. **`isAlphaPrmultiplied`** → 应为 **`isAlphaPremultiplied`**（缺 e）。
> 3. **`resize()` 方法在 `TYPE_CUSTOM` 分支结束后没有 `return`**——原文只在 `else` 分支里 `return target`，**`TYPE_CUSTOM` 分支执行完会走到方法末尾却没有 return，编译不过**。本笔记补上末尾 `return target`（这是最小修改，语义不变）。
>
> 另：`Graphics2D` 用完必须 **`dispose()`**（原文已做 ✅）；`ImageIO.write` 返回 boolean，**应检查返回值判断该格式是否有 writer**。

## 四、对象序列化（Q28–Q32）

### Q28 对象序列化和对象反序列化

① **序列化是一种用来处理对象流的机制，所谓对象流就是将对象的内容进行流化。对象的序列化和反序列化就是将对象写入字节流和从字节流中读取对象的过程。**

#### Q28.1 ② 序列化的使用场景

| 场景 | 说明 |
|---|---|
| **a** | **持久化对象到文件** |
| **b** | **实现分布式对象**，例如 **RMI 要利用对象序列化运行远程主机上的服务**，与在本地上运行对象时相同 |
| **c** | **通过序列化对象在网络中传递对象** |
| **d** | **通过序列化在进程间传递对象** |

### Q29 实现序列化的方法

① **两种方式：实现 `Serializable` 和实现 `Externalizable` 接口。一般使用前者，因为 `Externalizable` 接口不是标记接口，需要实现两个方法：**

```java
void writeExternal(ObjectOutput out) throws IOException;
void readExternal(ObjectInput in) throws IOException, ClassNotFoundException;
```

② **`String` 类和 `Date` 类都实现了序列化 `Serializable` 接口**，向文件中写入序列化对象：

```java
FileOutputStream fos = new FileOutputStream("d://a.txt");
ObjectOutputStream oos = new ObjectOutputStream(fos);
// 写入前该类必须实现序列化接口，否则抛出 NotSerializableException
oos.writeObject("today");
oos.writeObject(new Date());          // 原文写作 oos.wirteObject
oos.flush();
```

读入序列化对象：

```java
FileInputStream fis = new FileInputStream("d://a.txt");
ObjectInputStream ois = new ObjectInputStream(fis);
String today = (String) ois.readObject();
Date date = (Date) ois.readObject();
```

> [!warning] 原文笔误
> 1. **`oos.wirteObject`** → 应为 **`oos.writeObject`**（i/r 颠倒）。
> 2. **`NotSerializableExcpetion`** → 应为 **`NotSerializableException`**。
> 3. 原文中的 readObject 未处理 `ClassNotFoundException`（实际必须捕获或声明抛出）。
> 另：写入顺序与读取顺序**必须严格一致**（见 Q30）。

### Q30 序列化读取时出现 `StreamCorruptedException` 异常

① **`ObjectInputStream` 读取对象时发生 `StreamCorruptedException` 是「流中的控制信息不一致」异常：当从对象中读取的控制信息与内部一致性检查相冲突，抛出此异常。**

**当通过 `ObjectOutputStream` 向一个文件中多次以追加的方式写入对象，使用 `ObjectInputStream` 读取这些对象时会产生 `StreamCorruptedException`。**

**错误写法**（原文示例）：

```java
for (int i = 0; i < 2; i++) {
    FileOutputStream fos = new FileOutputStream("d://a.txt");
    ObjectOutputStream oos = new ObjectOutputStream(fos);
    oos.writeObject(new Person());
    oos.close();
}
// 读取
FileInputStream fis = new FileInputStream("d://a.txt");
ObjectInputStream ois = new ObjectInputStream(fis);
Person p  = (Person) ois.readObject();
Person p1 = (Person) ois.readObject();    // ← 这里抛 StreamCorruptedException
```

② **上述原因是使用缺省的序列化机制，该机制在实现时要求 `ObjectOutputStream` 对象和 `ObjectInputStream` 对象必须一一对应**，即**一个 `ObjectOutputStream` 对象输出的对象要使用一个 `ObjectInputStream` 对象读入**。
- **上述代码使用两个不同 `ObjectOutputStream` 对象向文件写入，该文件将包含两个不同的标识头。**
- **当使用 `ObjectInputStream` 对象读文件时，只能与第一个 `ObjectOutputStream` 对象的标识头对应，第二个抛出异常。**

**正确写法**：

```java
FileOutputStream fos = new FileOutputStream("d://a.txt");
ObjectOutputStream oos = new ObjectOutputStream(fos);
for (int i = 0; i < 2; i++) {
    oos.writeObject(new Person());
}
// 读取
FileInputStream fis = new FileInputStream("d://a.txt");
ObjectInputStream ois = new ObjectInputStream(fis);
Person p  = (Person) ois.readObject();
Person p1 = (Person) ois.readObject();
```

> [!abstract] 核心结论（高频）
> **`ObjectOutputStream` 与 `ObjectInputStream` 必须一一对应：一个输出流 = 一个流头（stream header）+ 若干对象。**
> - **一个 `ObjectOutputStream` 写多次 → 一个 `ObjectInputStream` 读多次 ✅**
> - **多个 `ObjectOutputStream` 追加写同一文件 → 多个流头 → 读取第二个时抛 `StreamCorruptedException` ❌**
>
> 追加写对象的变通方案：**自定义协议**（先写长度再写字节），或每次读取时**新建 `ObjectInputStream`** 并记住上次读取位置（复杂，不推荐）。
>
> 原文笔误：正文中多次出现 **`ObjectOoutputStream`**（多一个 O），应为 **`ObjectOutputStream`**。

### Q31 对象中哪些成员参与序列化、哪些不参与？

#### Q31.1 ① 参与序列化

- **属性，包括基本数据类型、数组以及其他对象的引用**
- **类名**

#### Q31.2 ② 不能被序列化

- **方法**
- **有 `static` 修饰的属性**
- **有 `transient` 修饰的属性**

#### Q31.3 ③ 深复制语义

**序列化时，会递归将对象层次写入字节流，即深复制（复制对象本身以及引用对象的本身）。**

> [!warning] 三个必须记住的点
> 1. **`static` 字段不属于对象状态**，属于类，所以**不参与序列化**。反序列化后 `static` 字段是**当前 JVM 中该类的当前值**，不是序列化时的值——这是一个经典陷阱。
> 2. **`transient` 字段反序列化后为默认值**（`null` / `0` / `false`）。需要自定义恢复逻辑时用 `readObject()`（见 [[importNew]] 的 Java 序列化 5 件事）。
> 3. **深复制意味着：引用的对象也必须 `Serializable`**，否则抛 `NotSerializableException`（而且**整个引用链上任意一个不满足都会失败**）。
>
> 补充（原文未提）：**`serialVersionUID` 不一致会抛 `InvalidClassException`**；父类不可序列化时，子类序列化会要求父类有**无参构造器**。详见 [[importNew]]。

### Q32 如何利用 `Externalizable` 接口定制序列化过程

#### Q32.1 ① 接口定义

```java
public interface Externalizable extends Serializable {
    void writeExternal(ObjectOutput out) throws IOException;
    void readExternal(ObjectInput in) throws IOException, ClassNotFoundException;
}
```

**当从外部文件读取使用该接口实现的序列化对象时，该接口会调用该类的不带有任何参数的默认构造器来构造对象**，因此**使用接口实现序列化时如果自定义了构造器，则必须同时提供一个不带参数的构造器，否则序列化过程出错**。

> [!warning] 与 `Serializable` 的关键差异（高频）
> | 维度 | `Serializable` | `Externalizable` |
> |---|---|---|
> | 是否标记接口 | ✅ 是（无方法） | ❌ 不是（**必须实现 2 个方法**） |
> | 构造对象方式 | **绕过构造器**（不走无参构造） | **必须调用无参构造器** |
> | 是否需要无参构造 | ❌ 不需要 | ✅ **必须有 public 无参构造** |
> | 序列化哪些字段 | **自动全部非 static/transient 字段** | **完全由你手写决定** |
> | 性能/体积 | 较大（含类元信息） | **更小更快** |
>
> 原文笔误：`writeExternal` 的异常声明原文写作 `throws IOException`，而接口定义中包含 `IOException` 与 `ClassNotFoundException`——**实现类可以只声明 `IOException`（更窄），这是合法的**，但 `readExternal` 内 `in.readObject()` 抛出的 `ClassNotFoundException` 必须被处理，原文未处理。

#### Q32.2 ② 示例

```java
public class MyPerson implements Externalizable {     // 原文写作 public MyPerson implements（缺 class）
    private String name;
    private int age;
    private double salary;

    public MyPerson() {                                // 必须提供无参构造器
    }

    public MyPerson(String name, int age, double salary) { ... }

    @Override
    public void readExternal(ObjectInput in) throws IOException {
        name = (String) in.readObject();
        age = in.readInt();
        salary = in.readDouble();
    }

    @Override
    public void writeExternal(ObjectOutput out) throws IOException {
        out.writeObject(name);
        out.writeInt(age);
        out.writeDouble(salary);
    }
}
```

> [!warning] 原文笔误
> **`public MyPerson implements Externalizable`** —— **缺少 `class` 关键字**，编译不过。
>
> **顺序契约**：`writeExternal` 与 `readExternal` 的**读写顺序必须完全一致**（先 name 后 age 后 salary），否则读出的数据错位——这与 Q29 的「写入/读取顺序一致」是同一条规则。

## 五、网络编程（Q32′–Q40）

> [!warning] 编号说明
> 本部分起始的 **Q32′ 是原书第二个编号为 32 的条目**（「如何利用 Socket 传输中文字符」），为与第四部分的 Q32（`Externalizable`）区分，本笔记记为 **Q32′**。

### Q32′ 如何利用 Socket 传输中文字符

1. **由于发送编码和接收编码不一致导致中文传输乱码，如果不指定编码类型，将采用默认的 ISO-8859-1。接收方在接收时，与发送编码一致才能正确获取中文。**

> [!note] 乱码的唯一根因（呼应 Q16/Q17）
> **发送端用什么字符集编码，接收端就必须用同一个字符集解码。** 不指定时走平台/API 默认（此处原文称默认 ISO-8859-1），中文必然乱码。

#### Q32′.1 方法一：使用 `DataOutputStream` 的 `writeUTF`

```java
// 发送信息
public static void clientStart(String ip, int port) {
    Socket s = new Socket(ip, port);
    DataOutputStream dos = new DataOutputStream(new BufferedOutputStream(s.getOutputStream()));
    dos.writeUTF("你好");
    dos.flush();
}
// 接收
public static void clientServer(int port) {
    ServerSocket ss = new ServerSocket(port);
    Socket s = ss.accept();
    DataInputStream dis = new DataInputStream(new BufferedInputStream(s.getInputStream()));
    String msg = dis.readUTF();
}
```

#### Q32′.2 方法二：使用 Writer 字符流发送信息

```java
// 发送信息
public static void clientStart(String ip, int port) {
    Socket s = new Socket(ip, port);
    OutputStreamWriter osw = new OutputStreamWriter(s.getOutputStream(), "UTF-8");
    PrintWriter pw = new PrintWriter(osw, true);       // true = autoFlush
    pw.println("你好");
}
// 接收
public static void clientServer(int port) {
    ServerSocket ss = new ServerSocket(port);
    Socket s = ss.accept();
    InputStreamReader isr = new InputStreamReader(s.getInputStream(), "utf-8");
    BufferedReader br = new BufferedReader(isr);
    String msg = br.readLine();
}
```

> [!warning] 两个方法各自的坑
> | 方法 | 限制 |
> |---|---|
> | **`writeUTF`** | 使用**改良 UTF-8**，**最大只能写 65535 字节**；**必须配对 `readUTF`**（对方若用普通流读会解析失败） |
> | **`Writer` + `println`** | **依赖换行符**作为消息边界；`PrintWriter` **必须 `autoFlush=true` 或显式 `flush()`**，否则数据留在缓冲区不发送（呼应 Q13） |
>
> **本质**：TCP 是**字节流**，**没有消息边界**。真实项目必须自己定义协议：**① 定长；② 分隔符（换行/特殊字符）；③ 长度前缀（最常用：`4 字节长度 + 正文`）**。

### Q33 利用 Socket 传递对象信息

#### Q33.1 ① 客户端

**将 Socket 的输出流用 `ObjectOutputStream` 封装，使用 `ObjectOutputStream` 的 `writeObject()` 发送对象：**

```java
Socket s = new Socket(ip, port);
ObjectOutputStream oos = new ObjectOutputStream(s.getOutputStream());
oos.writeObject(new Person());
oos.flush();
```

#### Q33.2 ② 服务端

**将 Socket 的输入流用 `ObjectInputStream` 封装，使用 `ObjectInputStream` 的 `readObject()` 接收对象：**

```java
ServerSocket ss = new ServerSocket(port);
Socket s = ss.accept();
ObjectInputStream ois = new ObjectInputStream(s.getInputStream());
Person p = (Person) ois.readObject();
```

> [!warning] 三个坑（结合 Q28–Q31）
> 1. **`Person` 必须实现 `Serializable`**，且**整个引用链**都要可序列化，否则 `NotSerializableException`。
> 2. **两端 `serialVersionUID` 必须一致**，否则 `InvalidClassException`。
> 3. **长连接下不要反复 `new ObjectOutputStream`**——**每条连接只需创建一次**并复用（呼应 Q30 的「流头」问题：每次 new 都会写一个新的流头）。
> 4. **安全提醒**：反序列化不可信数据是**严重安全漏洞**（Java 反序列化 RCE 的根源）。**永远不要对来自网络的字节流直接 `readObject()`**，应使用 JSON/Protobuf 等显式数据格式。

### Q34 如何利用 Socket 实现文件传输

#### Q34.1 ① 客户端：连接服务器，读取服务器发送的文件

```java
public class RemoteFileClient {
    protected String hostIp;                   // 原文写作 Stirng hostIp
    protected String hostPort;
    protected BufferedReader socketReader;
    protected PrintWriter socketWriter;

    public RemoteFileClient(String aHost, String aPort) { ... }

    public void setUpConnection() {
        try {
            Socket client = new Socket(hostIp, Integer.parseInt(hostPort));
            socketReader = new BufferedReader(new InputStreamReader(client.getInputStream()));
            socketWriter = new PrintWriter(new OutputStreamWriter(client.getOutputStream()));
        } catch (IOException e) { ... }
    }

    // 读取文件信息，以字符串形式返回
    public String getFile(String fileNameToGet) {
        StringBuffer fileLines = new StringBuffer();
        try {
            socketWriter.println(fileNameToGet);
            socketWriter.flush();
            String line = null;
            while ((line = socketReader.readLine()) != null)
                fileLines.append(line + " ");
        } catch (IOException e) { ... }
        return fileLines.toString();
    }

    public static void main(String[] args) {   // 原文写作 main(String[] args)，缺 public static
        RemoteFileClient remoteFileClient = new RemoteFileClient("127.0.0.1", "999");
        remoteFileClient.setUpConnection();
        String fileContents = remoteFileClient.getFile("test");
    }
}
```

#### Q34.2 ② 服务端实现

```java
public class RemoteFileServer {
    public void acceptConnections() {
        try {
            ServerSocket server = new ServerSocket(999);
            Socket incomingConnection = null;
            while (true) {
                incomingConnection = server.accept();
                handleConnection(incomingConnection);
            }
        } catch (IOException e) { ... }
    }

    public void handleConnection(Socket incomingConnection) {
        try {
            OutputStream outputSocket = incomingConnection.getOutputStream();
            InputStream inputSocket = incomingConnection.getInputStream();
            ...
        } catch (Exception e) { }
    }
}
```

> [!warning] 原文笔误与设计缺陷
> 1. **`protected Stirng hostIp`** → 应为 **`String`**（i/r 颠倒）。
> 2. **形参名 `fileNameToGET`，方法体里用 `fileNameToGet`** —— 大小写不一致，编译不过。
> 3. **`main(String[] args)` 缺 `public static`** —— 不是合法的 main 方法。
> 4. **`hostPort` 是 String 但 `new Socket(hostIp, hostPort)` 需要 int** —— 需 `Integer.parseInt`。
> 5. **协议缺陷（最严重）**：`while ((line = socketReader.readLine()) != null)` —— **服务端不关闭连接，客户端就会一直阻塞在 `readLine()`**，永远等不到 `null`。
>    **必须引入边界**：先发**文件长度**，或发完后**关闭输出流**（`socket.shutdownOutput()`）。
> 6. **`handleConnection` 在主线程里串行执行** —— 第二个客户端必须等第一个结束。真实服务器应**每个连接起一个线程/交给线程池**（参 [[ApacheMina]]）。
> 7. **用字符流传输二进制文件（图片/zip）会损坏数据**——必须用**字节流**。

### Q35 利用 UDP Socket 实现 IP 多点传送

#### Q35.1 ① 什么是 IP 多点传送

**IP 多点传送针对点到点的传送和广播传送两种方式，它是指在一定的组内对其成员进行的广播。组中某个成员发出信息，组中的其他成员都能收到。**

#### Q35.2 ② 适用场景

**IP 多点传送特别适合于高带宽的应用**，例如：
- **在网络上发送视频和音频**
- **网络聊天以及网上会议**
- **分布式数据存储**
- **联机事务交易**

#### Q35.3 ③ IP 多点传送原理

**a. 地址范围**
- **某些范围的 IP 地址被单独留出支持此功能。这些 IP 地址是 D 类地址，其地址最高 4 位是 `1110`，即 IP 地址的范围在 `224.0.0.0` 和 `239.255.255.255` 之间。**
- **它们中的每一个 IP 地址可以被引用作为一个多点传送组**，任何以该 IP 地址编址的 IP 报文将被该组中的其他所有计算机接收。
- **组中的成员是动态并随时间而改变的。**

**b. 成员管理协议**
- **对于 IP 多点传送，网间网组管理协议（IGMP）用于管理多点传送组中的成员。**
- **支持多点传送的路由可以使用该协议决定本地的计算机能够加入某个组**，一个多点传送路由可以决定是否转发一个多点传送报文。

**c. TTL 参数**
- **影响多点传送报文的一个重要参数是 time-to-live（TTL）。**
- **TTL 用于描述发送者希望传送的消息能通过多少不同的网络。**
- **当报文被路由器转发，报文中的 TTL 将减一；当 TTL 为 0 时，报文将不再向前发送。**

#### Q35.4 ④ UDP 与 TCP 的分块差异

- **TCP 通信无须将传送的数据分块**；
- **创建一个基于 UDP 的网络通信程序，必须创建一套方法，在运行时刻分割数据。**
- **如果在传送期间，任何含有 IP 报文的一个数据块丢失，都会造成整个 UDP 数据包的丢失。**

#### Q35.5 ⑤ 示例

**接收者**：

```java
public class MultiCastReceiver {
    private static final int DATAGRAM_BYTES = 1024;
    private int mulcastPort;
    private InetAddress mulcastIP;
    private MulticastSocket mulcastSocket;
    private boolean keepReceiving = true;

    public void receiver(String ip, String port) throws Exception {
        DatagramPacket mulcastPacket;     // 用于接收的 UDP 数据包
        byte[] mulcastBuffer;             // 用于接收的字节数组
        InetAddress fromIP;               // 发送方的 IP 地址
        int fromPort;                     // 发送方的端口
        String mulcastMsg;
        // 设置接收消息的 Socket
        mulcastIP = InetAddress.getByName(ip);
        mulcastPort = Integer.parseInt(port);
        mulcastSocket = new MulticastSocket(mulcastPort);
        mulcastSocket.setNetworkInterface(
            NetworkInterface.getByInetAddress(InetAddress.getByName("10.196.14.172")));
        // 将 IP 加入 Socket 转发组
        mulcastSocket.joinGroup(mulcastIP);
        while (keepReceiving) {
            // 创建一个数据包
            mulcastBuffer = new byte[DATAGRAM_BYTES];
            mulcastPacket = new DatagramPacket(mulcastBuffer, mulcastBuffer.length);
            // 接收数据包
            mulcastSocket.receive(mulcastPacket);
            fromIP = mulcastPacket.getAddress();
            fromPort = mulcastPacket.getPort();
            mulcastMsg = new String(mulcastPacket.getData());
            System.out.println(">>>>>>>>" + mulcastMsg);
        }
        // 退出 Socket 转发组
        mulcastSocket.leaveGroup(mulcastIP);
        mulcastSocket.close();
    }

    public void stop() { if (keepReceiving) keepReceiving = false; }

    public static void main(String[] args) {
        MultiCastReceiver cast = new MultiCastReceiver();
        try {
            cast.receiver("224.1.1.1", "12345");      // ← 224 是合法 D 类地址
        } catch (Exception e) { e.printStackTrace(); }
    }
}
```

**发送者**：

```java
public class MultiCastSender {
    private static final byte TTL = 1;
    private static final int DATAGRAM_BYTES = 1024;
    private int mulcastPort;
    private InetAddress mulcastIP;
    private MulticastSocket mulcastSocket;

    public void send(String ip, String port) throws Exception {
        DatagramPacket mulcastPacket;   // 用于发送的 UDP 数据包
        byte[] mulcastBuffer;           // 数据包使用的字节数组
        byte[] lineData;                // 存放键盘输入的内容
        int sendLength;
        // 创建 MulticastSocket 多点广播对象
        mulcastIP = InetAddress.getByName(ip);
        mulcastPort = Integer.parseInt(port);
        mulcastSocket = new MulticastSocket();
        mulcastSocket.setNetworkInterface(
            NetworkInterface.getByInetAddress(InetAddress.getByName("10.196.14.172")));
        String nextLine = null;         // 读取键盘输入的字符串
        BufferedReader input = new BufferedReader(new InputStreamReader(System.in));
        while ((nextLine = input.readLine()) != null) {
            mulcastBuffer = new byte[DATAGRAM_BYTES];
            // 如果读取的键盘信息长度大于缓冲区，将发送大小设置为数据包的字节大小
            if (nextLine.length() > mulcastBuffer.length) {
                sendLength = mulcastBuffer.length;
            } else {
                sendLength = nextLine.length();
            }
            lineData = nextLine.getBytes();
            for (int i = 0; i < sendLength; i++) {
                mulcastBuffer[i] = lineData[i];
            }
            mulcastPacket = new DatagramPacket(mulcastBuffer, mulcastBuffer.length, mulcastIP, mulcastPort);
            mulcastSocket.send(mulcastPacket);
        }
        mulcastSocket.close();
    }

    public static void main(String[] args) {
        MultiCastSender cast = new MultiCastSender();
        try {
            cast.send("244.1.1.1", "12345");          // ← 见下方警告：244 不是 D 类地址！
        } catch (Exception e) { e.printStackTrace(); }
    }
}
```

**启动多个接收者和 1 个发送者，当发送者发送信息时，多个接收者都能接受到信息。**

> [!warning] 原文重大笔误（必须记住）
> **发送端 `main` 里写的是 `"244.1.1.1"`，而接收端写的是 `"224.1.1.1"`！**
> **`244.x.x.x` 不属于 D 类组播地址**（D 类是 `224.0.0.0` ~ `239.255.255.255`，最高 4 位 `1110`），**`244` 是 E 类保留地址**，发送会失败或不可达。
> **正确写法：两端都用 `224.1.1.1`。**

> [!warning] 其他四个问题
> 1. **`private static final byte TTL = 1;` 声明了但从未使用**——应调用 `mulcastSocket.setTimeToLive(TTL)`，否则用默认值（通常 1）。
> 2. **IP 地址 `10.196.14.172` 硬编码**——换机器就跑不了；应根据实际网卡选择，或删掉 `setNetworkInterface`。
> 3. **`new String(mulcastPacket.getData())`** —— 使用了整个 1024 字节缓冲区（含未使用的 0 字节），且**未指定字符集**（呼应 Q17）。正确：`new String(packet.getData(), packet.getOffset(), packet.getLength(), StandardCharsets.UTF_8)`。
> 4. **`sendLength` 用 `nextLine.length()`（字符数）而非 `lineData.length`（字节数）** —— **中文字符一个字占 3 字节（UTF-8），`length()` 是字符数**，会导致**截断或数组越界**。这是一个真实的中文 bug。
> 5. 原文写作 **`接受到`**，应为 **`接收到`**。

### Q36 如何获取 Internet 资源的大小

① **使用 `URL` 和 `URLConnection` 类。通过 `URLConnection` 通过几步创建一个到 URL 的连接：**

| 步骤 | 内容 |
|---|---|
| **a** | **通过在 URL 上调用 `openConnection()` 方法创建连接对象** |
| **b** | **设置操作参数和一般请求属性** |
| **c** | **使用 `connect()` 方法建立到远程对象的实际连接** |
| **d** | **远程对象变为可用。远程对象的头字段和内容变为可访问** |

② 示例：

```java
URL url = new URL("http://gpxy.com/live/UploadFile/xxx.mp3");
URLConnection conn = url.openConnection();
conn.connect();
// 显示资源大小，单位字节
conn.getContentLength();
// 显示资源内容类型
conn.getContentType();
// 显示资源的内容编码
conn.getContentEncoding();
```

> [!warning] `getContentLength()` 的两个陷阱
> 1. 返回类型是 **`int`** —— **超过 2GB 的资源会返回 -1 或溢出**。JDK 7+ 用 **`getContentLengthLong()`**（返回 `long`）。
> 2. **服务器使用 `Transfer-Encoding: chunked` 或压缩时，往往返回 -1**（长度未知）。
> 3. 原文 `getContentLength()` 返回的是**响应头 `Content-Length`**，不是实际下载字节数（启用 gzip 时二者不同）。
>
> 另：用完应 **`conn.disconnect()`**（或至少关闭 InputStream）；**必须设置超时**（`setConnectTimeout` / `setReadTimeout`），否则可能永久阻塞——见 [[importNew1]] 的 JDBC 超时讨论。

### Q37 实现 Internet 上资源的下载

```java
URL url = new URL("http://gpxy.com/live/UploadFile/xxx.mp3");
URLConnection conn = url.openConnection();
conn.connect();
InputStream is = conn.getInputStream();
...
```

> [!note] 最小可用下载骨架（补充标注）
> ```java
> try (InputStream is = conn.getInputStream();
>      FileOutputStream fos = new FileOutputStream(dest)) {
>     byte[] buf = new byte[8192];
>     int n;
>     while ((n = is.read(buf)) != -1) fos.write(buf, 0, n);
> }
> ```
> JDK 9+ 可直接用 **`InputStream.transferTo(OutputStream)`**；生产环境用 **Apache HttpClient / OkHttp**。

### Q38 URL 如何通过 proxy 代理访问 Internet 资源

① **对于在局域网内发布的 Java 程序，由于其没有直接连接到 Internet 网络上，因此不能直接用 `java.net.URL` 访问网络上的资源。这种情况下，需要为 `java.net.URL` 指定代理服务器。**

```java
String sURL = "http://java.sun.com";           // 原文写作 java.sum.com
// 获取系统属性集合
Properties props = new Properties();
// 设置代理服务器地址
props.put("http.proxyHost", "172.16.0.10");
// 设置代理服务器端口
props.put("http.proxyPort", "11080");
URL url = new URL(sURL);
URLConnection conn = url.openConnection();
conn.connect();
conn.getContentLength();
InputStream is = conn.getInputStream();
```

> [!warning] 三处笔误 + 一个真实缺陷
> 1. **`java.sum.com`** → 应为 **`java.sun.com`**（u/n 颠倒）。
> 2. **原文创建了局部 `Properties props` 并 `put`，但从未把它设回系统属性**——**这段代码其实不会生效**！
>    正确做法是 **`System.setProperty("http.proxyHost", "172.16.0.10")`**，或用 `System.setProperties(props)`，或在启动时加 JVM 参数 **`-Dhttp.proxyHost=... -Dhttp.proxyPort=...`**。
> 3. **`http.proxyPort` 的值应为数字字符串**（`"11080"` ✅ 原文正确，不要写成 int）。
> 4. **HTTPS 资源要用 `https.proxyHost` / `https.proxyPort`**（原文只给了 http）。
> 5. JDK 9+ 更推荐 **`Proxy` 对象**：`url.openConnection(new Proxy(Proxy.Type.HTTP, new InetSocketAddress(host, port)))`，**只对这一次连接生效**，不污染全局。

### Q39 断点续传

#### Q39.1 ① 原理

- **在使用 `URL` 类访问 Internet 资源时，首先需要向 Internet 资源服务器发送一个访问请求，然后服务器根据请求信息将资源信息返回。请求和响应的格式都是基于 HTTP 协议的，可以在请求和响应时设置一些参数。**
- **假设服务器域名为 `www.qus.com`，文件名为 `down.zip`，那么可以在访问 `down.zip` 的请求头时加入参数 `RANGE`，该参数用于指定访问资源的字节区间：**
  - **`"RANGE: bytes=10000-20000"`** 告诉服务器将目标资源中 **10000~20000 字节**的内容返回；
  - **`"RANGE: bytes=10000-"`** 将目标资源中**从 10000 字节开始到资源结束位置**的内容返回。
- **断点续传的原理就是在每次发送请求时，将上次断点的位置通过 `RANGE` 参数设定，实现资源的继续访问。**

#### Q39.2 ② 示例

```java
public class DownLoad {
    private long start = 0;
    private long end = 0;

    public DownLoad(long start, long end) { ... }
    public DownLoad(long start) { ... }

    public void down() {
        try {
            URL url = new URL("http://xxx/download.zip");
            URLConnection conn = url.openConnection();
            conn.setRequestProperty("User-Agent", "NetFox");
            String sProperty = "bytes=" + start + "-";
            if (end > 0) {
                sProperty = "bytes=" + start + "-" + end;
            }
            // 设置请求参数
            conn.setRequestProperty("RANGE", sProperty);
            conn.connect();
            InputStream is = conn.getInputStream();
            // 以追加方式写文件
            FileOutputStream fos = new FileOutputStream("d:\\" + url.getFile().getName(), true);
            byte[] buf = new byte[1024];
            int size = -1;
            while ((size = is.read(buf)) != -1)
                fos.write(buf, 0, size);
            fos.close();
            is.close();
            conn.disconnect();
        } catch (Exception e) {
            e.printStackTrace();                  // 原文写作 e.printStatckTrace()
        }
    }
}
```

**测试代码**：

```java
public static void main(String[] args) {
    // 只能串行运行
    DonwLoad d1 = new DownLoad(1000, 2000);        // 原文写作 DonwLoad（o/w 颠倒）
    d1.down();
    DonwLoad d2 = new DownLoad(2000);
    d2.down();
}
```

> [!warning] 原文笔误与语义修正
> 1. **`e.printStatckTrace()`** → **`printStackTrace()`**（c/k 颠倒）。
> 2. **类名三处不一致**：类定义 `DownLoad`，测试代码里写 **`DonwLoad`**，原文文件名又出现 **`donw.zip`** / **`down.zip`**。本笔记统一为 `DownLoad`。
> 3. **`RANGE` 的规范写法是 `Range`**（HTTP 头不区分大小写，但规范写法是 `Range`，服务器都接受）。
> 4. **追加写的重大缺陷**：`new FileOutputStream(path, true)` **只能追加到文件末尾**。若 `start` 不是当前文件实际长度（例如想从中间重写一段），**追加会错位**。
>    **正确做法：像 Q40 那样用 `RandomAccessFile.seek(start)` 精确定位写入。**
> 5. **服务端必须支持 Range**：响应码是 **206 Partial Content** 才是成功；**不支持的服务器返回 200 并回传整个文件**（此时追加会直接损坏文件）。
>    **必须检查 `getResponseCode()`**。

> [!info] 断点续传的正确流程
> 1. 读本地已下载文件长度 `downloaded`；
> 2. 请求 `Range: bytes=downloaded-`；
> 3. **校验响应码是否为 206**（不是则退化为全量下载）；
> 4. 用 `RandomAccessFile.seek(downloaded)` 写入；
> 5. 失败时**记录当前长度**，下次从第 5 步的起点继续。

### Q40 如何实现 Internet 资源的多线程下载

#### Q40.1 ① `DownThread` 类（下载线程）

**该类是一个下载线程，该线程在启动时需要下载文件的 URL、下载起始点和下载结束点等参数。下载过程中利用 `RandomAccessFile` 类将下载的内容写入目标文件，通过 `RandomAccessFile` 类的 `seek` 方法指定写入目标文件的起始位置。**

```java
public class DownThread implements Runnable {
    String url = "";
    File file;
    long startPosition;
    long endPosition;

    public DownThread(String url, File file, long start, long end) { ... }

    public void run() {
        try {
            URL downUrl = new URL(url);
            HttpURLConnection conn = (HttpURLConnection) downUrl.openConnection();
            conn.setRequestProperty("User-Agent", "Net Fox");
            String sProperty = "bytes=" + startPosition + "-";
            if (endPosition > 0) {
                sProperty = "bytes=" + startPosition + "-" + endPosition;
            }
            conn.setRequestProperty("RANGE", sProperty);
            RandomAccessFile dst = new RandomAccessFile(file, "rw");
            // 从 startPosition 字节开始写入信息
            dst.seek(startPosition);
            // 读取 URL 定位的文件信息
            InputStream is = conn.getInputStream();        // 原文写作 connection.getInputStream()
            BufferedInputStream bis = new BufferedInputStream(is);
            byte[] buf = new byte[1024];
            long size = -1;
            while ((size = bis.read(buf)) > 0)
                dst.write(buf, 0, (int) size);
            ...
        } catch (Exception e) { }
    }
}
```

#### Q40.2 ② `MultiDownload` 类（分片与启动）

**主要功能是获取下载文件的大小，并根据指定的线程数量计算出每个文件下载的起始点和结束，然后创建并启动线程。**

```java
public class MultiDownload {
    public void downProcess(String url, String dest, int threadNum) throws Exception {
        long fileSize = getFileLength(url);
        // 计算每个线程需要下载多少字节
        long byteCount = fileSize / threadNum + 1;
        File file = new File(dest);                    // 原文写作 new File(dst)
        int i = 0;
        while (i < threadNum) {
            // 计算每个线程需要下载文件的起始点和结束点
            final long startPosition = byteCount * i;
            final long endPosition   = byteCount * (i + 1);
            // 启动一个线程
            if (i == threadNum - 1) {
                DownThread t = new DownThread(url, file, startPosition, 0);   // 最后一个线程下载到结尾
                t.start();
            } else {
                DownThread t = new DownThread(url, file, startPosition, endPosition);
                t.start();
            }
            i++;
        }
    }

    public long getFileLength(String url) throws Exception {
        URL downloadURL = new URL(url);                // 原文写作 downladURL
        HttpURLConnection con = (HttpURLConnection) downloadURL.openConnection();
        long size = -1;
        int stateCode = con.getResponseCode();
        if (stateCode == 200) {
            size = con.getContentLength();             // 原文写作 conn.getContentLength()
            con.disconnect();                          // 原文写作 conn.disconnect()
        }
        return size;
    }
}
```

> [!warning] 原文四处变量名不一致（均会编译失败）
> 1. **`connection.getInputStream()`** —— 方法内定义的是 `conn`，没有 `connection`。
> 2. **`new File(dst)`** —— 方法参数名是 `dest`，没有 `dst`。
> 3. **`conn.getContentLength()` / `conn.disconnect()`** —— 变量声明为 `con`，不是 `conn`。
> 4. **`downladURL`** —— 拼写少一个 o（虽不影响编译，但与后面 `downloadURL.openConnection()` 不一致）。
> 另：`main` 方法在原文中是空实现。

> [!warning] 三个设计层面的坑（比笔误更重要）
> 1. **`while ((size = bis.read(buf)) > 0)`** —— 用 `> 0` 判断，**`read` 返回 0 时会退出循环**（虽然对网络流一般不会返回 0，但**规范写法是 `!= -1`**）。
> 2. **未校验 `Range` 响应码**：线程请求 Range 后服务器应返回 **206**；**若返回 200（不支持断点），所有线程都会下载完整文件并写到各自位置，结果文件彻底损坏**。
> 3. **`byteCount = fileSize / threadNum + 1`** —— **分片边界重叠/遗漏风险**：最后一个线程的 `end` 传 0 表示「到结尾」，但**中间线程的 `endPosition` 是闭区间还是开区间必须与 `Range` 语义对齐**（HTTP `Range: bytes=start-end` 是**闭区间**）。若按闭区间切分，`start(i+1)` 应为 `end(i)+1`，否则会重复下载 1 字节。
> 4. **`RandomAccessFile` 多线程并发写同一文件的不同区间是安全的**（各自独立的文件指针），但**必须先预分配文件大小**（`setLength(fileSize)`），否则多线程 `seek` 到超出当前长度的位置写会**使文件产生空洞**。
>
> **这也是为什么 `RandomAccessFile` 是断点续传/多线程下载的标准工具**（呼应 Q12、Q14）。

## 六、字符串、日期、系统属性与命令执行（Q41–Q48）

### Q41 如何使字符串包含 `"` 字符

① **当要初始化的字符串里包含双引号时，如果这样写：**

```java
String s = """;        // 编译错误
```

**则引起编译错误。因为编译时第二个双引号被认为是第一个双引号的结束，所以第三个双引号由于单独出现而不能通过编译。**

**这时需要通过对字符串中包含的双引号进行转义，在 Java 中的转义符是 `\`：**

```java
String s = "I am a \"";     // 原文如此（见下方警告）
```

> [!warning] 原文示例本身不完整
> 原文写作 `String s = "I am a \""` —— 这个字符串**仍未闭合**（结尾的 `"` 被 `\` 转义掉了，后面还缺一个结束引号）。
> **正确写法**：`String s = "I am a \"";` 应写作 **`String s = "I am a \"";`** 的完整形式是：
> ```java
> String s = "I am a \"";   // ❌ 仍缺结束引号
> String s = "I am a \"" + "\"";
> String s = "I am a \"" ;   // 需要再补一个 "
> ```
> 最清晰的写法是：**`String s = "He said \"Hello\" to me";`**
> 规律：**`\"` 表示一个字面量双引号，字符串本身的起止引号另算。**

> [!info] Java 常用转义符速查
> | 转义 | 含义 |
> |---|---|
> | `\"` | 双引号 |
> | `\'` | 单引号 |
> | `\\` | 反斜杠 |
> | `\n` | 换行 |
> | `\r` | 回车 |
> | `\t` | 制表符 |
> | `\b` | 退格 |
> | `\f` | 换页 |
> | `\uXXXX` | Unicode 字符（如 `\u4f60` = 「你」） |
>
> **另注**：JDK 15+ 有**文本块（Text Block，`"""`）**，可以天然包含双引号，无需转义——这与 Q41 的时代背景完全不同。

### Q42 如何实现十进制和二进制之间的互相转换

#### Q42.1 ① 十进制转换为二进制

**`Integer.toBinaryString(int i)` 方法以二进制无符号整数形式返回一个 int 类型整数参数的字符串序列。如果需要返回数值类型，只需要调用 `Integer` 或 `Double` 类中的 `parseInt()` 或 `parseDouble()` 方法。**

#### Q42.2 ② 二进制转换为十进制

**`Integer.parseInt(String sint, radix)` 返回字符串以指定进制表示的整数形式。**

```java
int i = 111;
String str = Integer.toBinaryString(i);
Integer in = Integer.parseInt(str);
System.out.println("十进制转化为二进制" + in);
int no = Integer.parseInt(str, 2);
System.out.println("二进制转化为十进制" + no);
```

**输出（原文）**：
```
十进制转化为二进制：1111011
二进制转化为十进制：123
```

> [!warning] 原文代码与输出自相矛盾（重要）
> 1. **`int i = 111` 的二进制是 `1101111`，不是 `1111011`**。输出中的 `1111011` 是 **123** 的二进制。原文代码与输出不一致。
> 2. **`Integer.parseInt(str)` 不带 radix，默认按十进制解析**——把 `"1111011"` 解析成**一百一十一万一千零一十一**，而不是把它当二进制。所以「十进制转化为二进制」这行打印的 `in` 其实是**把二进制串当十进制数读出来的值**，语义本身就是错的。
>
> **正确写法**：
> ```java
> int i = 123;
> String bin = Integer.toBinaryString(i);   // "1111011"
> int back  = Integer.parseInt(bin, 2);     // 123  ← 必须传 radix=2
> ```
>
> 同理还有：**`Integer.toHexString()`（十六进制）**、**`Integer.toOctalString()`（八进制）**、**`Integer.parseInt(s, 16)`**；JDK 8+ 还有 **`Integer.parseUnsignedInt(s, 2)`**。

### Q43 如何实现日期格式和字符串之间的转化

① **`DateFormat` 用来实现日期格式和字符串格式之间的转换，但通常情况，对日期格式问题还是运用其子类 `SimpleDateFormat` 中的 `format()` 和 `parse()` 方法完成。**
- **`DateFormat` 主要用于国际化环境**
- **`SimpleDateFormat` 用于本地化环境**

#### Q43.1 ② `format()` 方法

**接受一个 `Date` 参数，将该 `Date` 格式化为指定格式的字符串，并返回。**

```java
Date date = new Date();
SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
String date_format = sdf.format(date);
```

#### Q43.2 ③ 模式字母（完整表）

| 字母 | 含义 | 示例 |
|---|---|---|
| **`G`** | **Era 标志符** | **AD** |
| **`y`** | **年** | **1996（`yyyy`）、96（`yy`）** |
| **`M`** | **月份** | **July、Jul、07** |
| **`w`** | **年中的周数** | **27** |
| **`W`** | **月份中的周数** | **2** |
| **`D`** | **年中的天数** | **198** |
| **`d`** | **月份中的天数** | **10** |
| **`F`** | **月份中的星期** | **2** |
| **`E`** | **星期中的天数** | **Tuesday、Tue** |
| **`a`** | **Am/pm 标记** | **PM** |
| **`H`** | **一天中的小时数（0~23）** | **0** |
| **`k`** | **一天中的小时数（1~24）** | **24** |
| **`K`** | **am/pm 中的小时数（0~11）** | **0** |
| **`h`** | **am/pm 中的小时数（1~12）** | **12** |
| **`m`** | **小时中的分钟数** | **30** |
| **`s`** | **分钟中的秒数** | **55** |
| **`S`** | **毫秒数** | **978** |

> [!warning] 大小写敏感（最高频的日期 bug）
> | 易混对 | 区别 |
> |---|---|
> | **`M`（月）** vs **`m`（分）** | 写反了会出现「分钟变成月份」的离谱结果 |
> | **`H`（0-23）** vs **`h`（1-12）** | **`yyyy-MM-dd hh:mm:ss` 没有 `a` 时，13 点会显示成 01 点** |
> | **`D`（年中天数）** vs **`d`（月中天数）** | 完全不同 |
> | **`y`** vs **`Y`** | `Y` 是 **ISO 星期年（week year）**，跨年周会导致**年份差 1**（经典年终 bug） |
>
> **在格式化字符中，如果需要使用模式字母本身代表的字符，可以使用单引号**，例如：`"yyyy.MM.dd G 'at' HH:mm:ss z"`。

#### Q43.3 ④ `parse()` 方法

```java
String str = "2009.08.08";
SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
Date date = sdf.parse(str);        // 原文写作 sdf.format(str)
```

> [!warning] 原文两处错误
> 1. **`Date date = sdf.format(str);`** —— `format()` 接受 `Date` 返回 `String`，**不能赋给 `Date`**，且此处语义应为 **`sdf.parse(str)`**（编译不过）。
> 2. **格式串 `"yyyy-MM-dd"` 与字符串 `"2009.08.08"` 不匹配**（一个用 `-`，一个用 `.`），即使改成 `parse` 也会抛 `ParseException`。应统一为 `"yyyy.MM.dd"` 或把字符串改成 `"2009-08-08"`。
> 3. **`SimpleDateFormat` 非线程安全！** 多线程共享一个 static 实例会产生错乱数据。正确做法：每次 new，或用 `ThreadLocal`，或 **JDK 8+ 改用 `DateTimeFormatter`（不可变、线程安全）**。

#### Q43.4 ⑤ 另一种 String 到 Date 的转换方式

```java
String str = "2015-04-01";
java.sql.Date date = java.sql.Date.valueOf(str);
System.out.println(date);
```

> [!note] 前提
> **`java.sql.Date.valueOf()` 要求字符串严格是 `yyyy-[m]m-[d]d` 格式**，否则抛 `IllegalArgumentException`。
> 且它返回的是 **`java.sql.Date`**（只有日期，时间部分被截断），不是 `java.util.Date`。

### Q44 如何获取系统当前时间

① **`System.currentTimeMillis()`**：**返回当前时间与 1970 年 1 月 1 日午夜之间的时间差（以毫秒为单位）**。
> 原文写作「事件差」，应为「时间差」。

② **`System.nanoTime()`**：**返回最准确的可用系统计时器的当前值，以毫微秒（纳秒）为单位。**
- **此方法只能用于测量已过的时间，与系统或钟表的其他任何时间概念无关。**
- **返回值表示从某一固定但任意的时间算起的毫微秒数。**
- **通常用于计算代码块执行时间。**

```java
long start1 = System.nanoTime();
...
long end1 = System.nanoTime();
System.out.println(end1 - start1);
```

> [!warning] 两者的根本区别（高频考点）
> | 方法 | 用途 | 能否算「现在几点」 | 受系统时间调整影响 |
> |---|---|---|---|
> | **`currentTimeMillis()`** | **墙钟时间（wall clock）**，用于时间戳 | ✅ | ✅ **NTP 校时/人为改表会导致回退** |
> | **`nanoTime()`** | **单调时间（monotonic）**，只用于**算耗时** | ❌ | ❌ 不受影响 |
>
> **所以：算耗时用 `nanoTime()`，不要用 `currentTimeMillis()` 相减**（后者可能因校时得到负数）。

### Q45 如何获取系统属性

① **`Properties p = System.getProperties();`**

```java
System.getProperty("user.dir");     // 当前工作目录（见 Q47）
System.getProperty("os.name");
System.getProperty("java.version");
```

> [!note] 也可以用 `-D` 传入自定义属性
> `java -Dmy.key=value App` → `System.getProperty("my.key")`。
> **注意**：`System.getProperties()` 在某些受限环境（如 Applet / SecurityManager）下会抛 `SecurityException`。

### Q46 如何读取键盘输入的信息

① **在 `System` 中定义了 3 个静态流类型的属性，分别为 `in`、`out` 和 `err`，通过这些属性可以读取外部设备的输入信息和将信息向外部设备输出。**

#### Q46.1 ② 使用 `BufferedReader` 封装 `System.in`，以行为单位读取字符串信息

```java
InputStream is = System.in;
BufferedReader br = new BufferedReader(new InputStreamReader(is));
String line = "";
while ((line = br.readLine()) != null) {
    ...
}
```

#### Q46.2 ③ 也可以利用 `Scanner` 类完成读取键盘信息

```java
Scanner sc = new Scanner(System.in);
String s = sc.next();
// 将键盘输入的内容自动转换为 int 类型返回，如果转换失败抛出异常
int i = sc.nextInt();
```

**使用 `Scanner` 时，空格字符是 `next()` 方法读取的一个结束标记**：
- **如果键盘输入的字符串被空格分隔，`next()` 只能返回空格字符串前的内容，空格后的内容需要使用下一次 `next()` 方法读取。**
- **此时，可以使用 `BufferedReader`。**

> [!warning] `Scanner` 的「换行符残留」经典陷阱
> ```java
> int age = sc.nextInt();       // 读走数字，但回车符还留在缓冲区
> String name = sc.nextLine();  // 立刻读到那个空回车 → 得到 ""，看起来像"被跳过"
> ```
> **原因**：`nextInt()` 只消费数字，不消费行尾换行符。
> **修法**：① 在 `nextInt()` 后加一次 `sc.nextLine()` 吃掉换行；② 或统一用 `nextLine()` 再自己转型。
> 另：**`Scanner` 比 `BufferedReader` 慢很多**（正则解析开销），大量输入时优先 `BufferedReader`。

### Q47 如何获取当前工程目录

#### Q47.1 ① 获取 class 路径

```java
Thread.currentThread().getContextClassLoader().getResource("");
Test.class.getClassLoader().getResource("");
ClassLoader.getSystemResource("");
Test.class.getResource("/");
```

**得到的路径为**：`file:/classes`

#### Q47.2 ② 获取工程路径

```java
new File("").getAbsolutePath();
System.getProperty("user.dir");
```

**得到的路径为**：`MyApacheCXF_web`

**如果需要获取工程 `src` 目录，可以通过工程路径 + `"/src"` 获取。**

> [!warning] 四种写法的差异（必须分清）
> | 写法 | 基准 | 是否含 `file:` 前缀 |
> |---|---|---|
> | **`Test.class.getResource("/")`** | **classpath 根**（绝对路径，`/` 开头） | ✅ `file:/...` |
> | **`Test.class.getResource("")`** | **与 `Test.class` 同包目录**（相对路径） | ✅ |
> | **`Test.class.getClassLoader().getResource("")`** | **classpath 根** | ✅ |
> | **`System.getProperty("user.dir")`** | **JVM 启动时的工作目录（CWD）** | ❌ 纯路径 |
>
> **关键坑**：`user.dir` **不等于项目根目录**——它取决于**你在哪个目录下执行的 `java` 命令**。打成 jar 或用 IDE/容器启动时，二者常常不同。
> 另：**jar 包内运行时 `getResource("")` 可能返回 null**（目录条目不存在于 jar）。

### Q48 如何使用 Java 执行 CMD 命令

① **使用 `Runtime` 和 `Process` 类**：
- **前者（`Runtime`）使 Java 程序和运行环境相连**；
- **后者（`Process`）用于控制进程并获取相关信息，它提供进程输入、输出、等待进程完成、检查进程的退出状态以及销毁进程的方法的功能。**

```java
Process pr = Runtime.getRuntime().exec("ping www.baidu.com");
BufferedReader br = new BufferedReader(new InputStreamReader(pr.getInputStream()));
String s = "";
while ((s = br.readLine()) != null) {
    System.out.println(s);
}
br.close();
// 等待 Process 对象表示的进程终止
pr.waitFor();
// 标识为 0 表示正常结束
if (pr.exitValue() == 0)
    System.out.println("运行成功！");
```

> [!warning] 原文笔误
> **`Porcess`** → 应为 **`Process`**（o/e 颠倒）。

> [!warning] 这段代码在生产环境会挂死的真正原因（极其重要）
> **`Process` 会为子进程创建三条管道：stdin / stdout / stderr。**
> - 原文**只读了 `getInputStream()`（stdout），没有读 `getErrorStream()`（stderr）**；
> - **当子进程往 stderr 写满管道缓冲区（通常只有几 KB）时，子进程会阻塞等待，而父进程在 `waitFor()` 上等子进程 → 死锁。**
>
> **正确做法**：
> 1. **同时消费 stdout 与 stderr**（各起一个线程，或用 `redirectErrorStream(true)` 合并）；
> 2. **JDK 9+ 用 `ProcessBuilder` + `redirectErrorStream(true)` + `inheritIO()`**；
> 3. **读取后再 `waitFor()`**（原文顺序是对的 ✅）；
> 4. **命令与参数用数组/List 传入**（`new ProcessBuilder("ping", host)`），**不要用单个字符串拼命令**——拼字符串会有**命令注入风险**且 Windows/Linux 解析规则不同。
>
> 另：JDK 8 起推荐 **`ProcessBuilder`**（可设工作目录、环境变量、重定向），`Runtime.exec` 已不推荐。

## 七、JDBC 与 Oracle（Q49–Q60）

### Q49 Java 与数据库连接方式（四种驱动）

> [!warning] 原文小问题
> 标题写「**四种**」，但正文列到了第 5 条（第 5 条是选型建议，不是第 5 种驱动）。本笔记按原文保留。

#### Q49.1 类型 1：JDBC-ODBC 桥 + ODBC driver

- **JDBC-ODBC 桥驱动，该方式将 JDBC 调用转换为 ODBC 调用。**
- **此方式适用于原型系统、没有提供 JDBC 驱动的数据库，如 Access、Txt 等文件。但对于大量数据存取不合适。**
- **在连接时，客户端需要先配置 ODBC 数据源与其他数据库的连接，并且必须已安装 ODBC 驱动。**

#### Q49.2 类型 2：Native-API（本地 API 驱动）

- **本地 API 驱动，该方式将 JDBC 调用转换为对数据库客户端 API 的调用。**
- **它比 JDBC-ODBC 效率高，但客户端需安装数据库厂商提供的客户端和代码库。**

#### Q49.3 类型 3：数据库中间件的纯 Java 驱动（网络协议驱动）

- **网络协议驱动，该方式先将 JDBC 调用转换为 DBMS-independent 网络协议，然后由服务端的中间件转化为具体数据库可以接收的网络协议。**
- **此方式是基于中间件服务器的，因此无需客户端加载任何驱动和代码库，但需配置中间件服务器。**
- **由于多了一个中间层传递数据，因此效率不高。**

#### Q49.4 类型 4：直连的纯 Java 驱动（本地协议驱动）

- **本地协议驱动，将 JDBC 调用直接转换为具体数据库服务器可接收的网络协议。**
- **此方式效率高，但需要下载驱动。**

> [!info] 四种驱动对比表
> | 类型 | 名称 | 纯 Java | 客户端需装东西 | 性能 | 现状 |
> |---|---|---|---|---|---|
> | **1** | **JDBC-ODBC Bridge** | ❌ | ODBC 数据源 + 驱动 | 最差 | **JDK 8 起已被移除** |
> | **2** | **Native-API** | ❌ | 厂商客户端 + 本地库 | 中 | 少见 |
> | **3** | **Network Protocol（中间件）** | ✅ | 无需（但要中间件服务器） | 中 | 少 |
> | **4** | **Native Protocol（thin）** | ✅ | 仅 jar | **最高** | **绝对主流** |

#### Q49.5 选型建议

- **对于 Internet 方面的应用，只能考虑类型 3 和类型 4**；
- **类型 3 适用于需要同时连接多个不同种类的数据库**；
- **类型 4 适合单一数据库的工作组应用**。

### Q50 绑定变量（Oracle 性能核心）

> [!abstract] 本节是全篇最有价值的一节
> 三个子主题：**① 避免动态 SQL；② OLTP 中尽量使用绑定变量；③ 绑定变量与分析（硬解析 vs 软解析）。**

#### Q50.1 ① 避免动态 SQL

1. **动态 SQL 是在执行过程中编译，而普通 SQL 是在执行前就编译好了。如果过程中有大量的动态 SQL，且执行很频繁，可以预计系统将会出现大量重新编译的工作；而普通 SQL 是一次编译多次执行，因此效率很高。**
2. **经常看到两种现象：**
   - **第一种：经常有很多无所谓使用动态 SQL 的地方**，如 `execute immediate 'delete from test'`；**这样的语句由于 test 表名不是变量，完全可以在过程中直接执行 `delete from test` 来代替。**
   - **第二种：很多动态 SQL 可以用改变写法的方式来转换为普通 SQL。** 例如，不知道传进来的是哪列，就必须使用动态 SQL 来判断，但还是有解决方案的。
3. **寻找等价静态语句替换动态 SQL 的机会：**

```sql
-- 动态（原文示例，注意引号本身也有问题：'select ||p_name|| 'from emp...）
execute immediate 'select ||p_name|| 'from emp where empno=:x' into l_value using p_empno;
```

**可以考虑替换为：**

```sql
select decode(upper(p_cname), 'ENAME', ename, 'EMPNO', empno, 'HIRDATE',
              to_char(hiredate, 'yyyyMMdd'))
  into l_value
  from emp
 where emp_no = p_empno;
```

> [!warning] 原文笔误
> 1. 动态 SQL 示例的引号不成对：**`'select ||p_name|| 'from emp where empno=:x'`** —— `||` 拼接应写为 **`'select ' || p_name || ' from emp where empno=:x'`**。
> 2. 替换后的 SQL 里条件写的是 **`emp_no = p_empno`**，而上下文一直用的是 **`empno`**，字段名不一致。
> 3. 原文写作 **`HIRDATE`**，应为 **`HIREDATE`**（emp 表的标准列名）。
>
> **核心思想（值得记住）**：用 **`DECODE`/`CASE` 把「列名的变化」转成「值的变化」**，从而把动态 SQL 变成静态 SQL。

#### Q50.2 ② OLTP 中尽量使用绑定变量

1. **OLAP 不要使用绑定变量。但 OLTP 要**，因为 **OLTP 系统特点是 SQL 执行频繁，并且用时较短**，此时 **shared pool（共享池）重用执行计划、减少硬解析所省下的时间相对就非常可观**。
   - **如果一个查询是 1 秒，使用绑定变量变为 0.8 秒，执行 10W 次，节省 2W 秒。**

> [!question] 为什么 OLAP 反而**不要**绑定变量？
> 因为 **OLAP 查询执行时间长、执行次数少**，解析开销占比极低；而**绑定变量会让优化器看不到具体的取值**，可能选错执行计划（**绑定变量窥探 / bind peeking 问题**）。OLAP 更需要「**根据具体值生成最优计划**」。

2. **不使用绑定变量的情况（原文示例）：**

```sql
declare
  type rc is ref cursor;
  l_cursor rc;
begin
  for i in 1..500 loop
      open l_cursor for
          'select x from t where x=' || to_char(i);
  end loop;
  close l_cursor;
end;
```

**使用的情况：**

```sql
open l_cursor for
    'select x from t where x=:x' using i;
```

3. **为什么会这样？**
   - **因为 SQL 语句在 shared pool 池中解析是比较复杂的，将会完成逻辑优化、物理优化、生成计划等动作。解析用时占 SQL 总用时很大比例。**
   - **使用绑定变量，文本内容大体一致、仅变量不一致的 SQL 语句被共享池认定是同一 SQL，可以重用游标，避免解析开销。**
   - **在 `V$SQL` 中可以查到类似 SQL 如 `select x from t where x = 1;` `select x from t where t=2` 的 `executions` 字段值都是 1，表示各自执行一次。**
   - **而在 `v$sql` 中只看到一条 `select x from t where x=:x` 的语句，`executions` 字段为 5000，表示执行了 5000 次，从而证明使用绑定变量可以一次解析，多次执行。**

   > [!warning] 原文笔误
   > 示例中第二条写成了 **`where t=2`**（应为 `where x=2`）；「executions」原文有处写作 `execution`。另：500 次循环与 5000 次执行的数字在原文中并存，按原文保留。

4. **不使用绑定变量给系统带来灾难性影响**：
   - **如果系统中存在大量该类语句，或该类语句循环次数很大，那整个 shared pool 共享池将被这些语句占满**；
   - **而普通的访问该语句、或者正确使用绑定变量的语句，将被挤出 shared pool**；
   - **最终导致每个 Oracle 的连接都使用硬解析，从而严重影响性能。**

> [!abstract] 一句话总结
> | | 硬解析 | 软解析 | 软软解析 |
> |---|---|---|---|
> | 触发 | 新 SQL 文本 | 文本相同但游标未复用 | 游标在 PGA 中缓存 |
> | 代价 | **最高**（语法/语义/逻辑优化/物理优化/生成计划） | 中（在共享池找到并确认可用） | 最低 |
> | 绑定变量解决的是 | ✅ 把 N 条 SQL 变 1 条 → **消除硬解析** | 部分 | 部分 |

#### Q50.3 ③ 绑定变量与分析（软解析也要避免）

1. **如果没有绑定变量，可能要花 90% 的时间执行分析查询，而不是运行它们。** 这不仅耗费大量 CPU，**而且在相当长时间内锁定了一部分数据库缓存**，分析查询的人越多，等待关闭缓存的时间越长，**系统慢慢趋向于停止**。

2. 原文示例：

```sql
for i in 1..1000
loop
    l_number := dbms_random.random;
    execute immediate 'insert into t values (' || l_number || ',' || l_number ...);
end loop;
```

**当同时有两个 session 运行该程序时，会看到等待事件有：**

| 等待事件 | 含义 |
|---|---|
| **`SQL*Net message from client`** | **服务器正在等待客户端给它发送信息**，本例子中客户端为 SQL*PLUS。**在大多数情况下，这个等待时间可以被忽略**；SQL*PLUS 在测试期间应该不断为服务器提供要运行的 SQL 语句，**如果这个数很大，则意味着客户端出现了问题，即客户端出现瓶颈，不能够快速向数据库提出问题** |
| **`latch free`** | **它表示对 SQL 共享区的一个锁存器，它的时间会不断增大，随着用户的增多**，**因为共享区一次只有一个用户能进行修改，其他用户需要等待** |

3. **如何解决 `latch free` 占用时间长的情况？—— 使用绑定变量：**

```sql
execute immediate 'insert into t values (:x1, :x2, ..)' using l_number, l_number, ..;
```

4. **上面代码虽然避免了硬解析，仍然经历了软分析**，因为**每次循环都必须在共享池中找到 insert 语句，并确认能否使用它**。

**③中的语句等价于：**

```
loop
    parse
    bind
    execute
    close
end loop;
```

**更好的做法是：**

```
parse
loop
    bind
    execute
end loop;
close;
```

**更好的做法是：使用 PL/SQL 中的静态 SQL，或者使用 `DBMS_SQL` 并在程序中完成动态的 SQL。**

**当使用 PL/SQL 中的静态 SQL 时：**

```sql
for i in 1..1000
loop
    l_number := dbms_random.random;
    insert into t values (l_number ..);
end loop;
```

- **PL/SQL 会缓存游标，这是 PL/SQL 的优点之一。**
- **如果 insert 是在过程中的话，使用过程的会话对其进行一次软分析。**
- **在匿名块中每个块将对其进行一次软分析，发现 `latch free` 在多用户下占用时间更短。**

5. **因此，使用绑定变量避免硬解析对于性能改善有很大作用，避免查询软分析同样重要**（**软分析不需要分析 SQL，只需要在共享区找到 SQL 并确定是否能使用**）。

> [!warning] 原文笔误
> 原文写作「**避免查询软分析同样重要**」后又解释「软分析不需要**分许** SQL」——「分许」应为「**分析**」。

#### Q50.4 ⑥ `cursor_sharing` 特性（及其副作用）

- **`cursor_sharing` 特性，它导致数据库在分析之前使用绑定变量重写查询。**
- **这不是最终解决方法**：`cursor_sharing=force` 设定后，**可能会提高性能，但是仍然不是最快的**；**只有避免了软分析，才能百分百避免等待**；**游标共享不能解决该问题，它只避免硬解析。**

**⑦ `cursor_sharing` 的一些副作用：**

1. **它会删除 SQL 中所有的字符串和数字常数，优化器能够利用的信息更少，导致不同的查询方案，将数字删掉后对索引的选择会有影响。**

   例如：
   ```sql
   select * from emp where name = 'KING'
   ```
   **重写后成为：**
   ```sql
   select * from emp where name = :SYS_B_0
   ```
   - **假设 `name` 有索引，它显示的 explain 可能还是和重写前一样**，因为 `:SYS_B_0` 被当做字符串；
   - **但实际上的 consistent gets 会不同，可能会变大**，导致我们认为这种使用索引的执行计划是没有优化的；
   - **`tkprof` 会发现正确的执行计划。**

2. **查询得到的列长度将改变**：**本来返回的是一个 `varchar2(5)` 的列，但使用后可能会返回 `varchar2(30)` 的列**；**数据的尺寸不变，只是应用程序被告知有一个 30 字节的列**。

   例如：
   ```sql
   select substr(object_name, 1, 5) c1, 55 c2 from ..
   ```
   **使用绑定变量替换后：**
   ```sql
   select substr(object_name, :SYS_B_0, :SYS_B_1) c1, :SYS_B_3 c2, :SYS_B_4 c3 from ..
   ```
   - **对于 `c1`，数据库不再知道返回的最大长度是 5，而返回 `object_name` 的最大长度**；
   - **第二列的长度从 2 变为 22**，因为**数据库不再知道返回的是 55，只知道返回一个数，数值的最大长度是 22 字节**。

> [!warning] 原文笔误
> 原文写作「第二列的长度从 2 **边为** 22」——「边为」应为「**变为**」。

> [!abstract] Q50 总结（原文原话，值得背诵）
> **在应用程序中使用绑定变量不能保证伸缩性，但是不使用，一定得到相反的结果。**

### Q51 连接 Oracle 数据库时 thin 和 oci 方式有什么不同

① **访问 Oracle 数据时，可以使用 thin 和 oci 方式连接。**

**thin 方式连接字符串格式为：**

```
jdbc:oracle:thin:@<主机名或ip>:1521:<数据库SID名>
```

**实例：**

```
jdbc:oracle:thin:@127.0.0.1:1521:test
```

**② oci 方式的连接字符串格式：**

```
java:oracle:oci@<本地服务名>
```

**示例：**

```
java:oracle:oci@test
```

**thin 和 oci 属于两种不同的连接类型**：
- **thin 属于网络协议驱动（对应 Q49 的类型 4），只要有驱动包就可以直接通过网络访问数据库。**
- **oci 是本地 API 驱动（对应 Q49 的类型 2），需要在客户端安装 Oracle 的客户端软件，并注册一个本地服务名。**
- **理论上 oci 性能高于 thin。**

> [!warning] 原文笔误（重要）
> 1. **oci 的连接串写作 `java:oracle:oci@test`** —— **前缀写成了 `java:`，应为 `jdbc:`**；且**缺少 `@` 前的冒号**。
>    标准格式为：**`jdbc:oracle:oci:@<本地服务名>`**（如 `jdbc:oracle:oci:@test`）或 **`jdbc:oracle:oci:@//host:port/service_name`**。
> 2. 原文「**可以适用** thin 和 oci 方式」——「适用」应为「**使用**」。
>
> 补充：Oracle 推荐的现代格式是 **service_name** 形式：
> `jdbc:oracle:thin:@//host:1521/service_name`（**SID 方式已逐步废弃**，RAC/多租户环境下必须用 service_name）。
> 另：JDBC 驱动类名在 JDK 6+ 已无需 `Class.forName`（SPI 自动发现），老代码里的 `oracle.jdbc.driver.OracleDriver` 也已被 `oracle.jdbc.OracleDriver` 取代。

### Q52 如何获取 `ResultSet` 记录数量

① **在已获取的 `ResultSet` 下，可使用该对象的 `last()` 和 `getRow()` 方法取得记录数量。**
- **`last()` 方法用于将 `ResultSet` 指针指向最后一条记录**；
- **`getRow()` 方法用于返回当前指针所在的位置。**

② **`ResultSet` 默认情况下，只能使用 `next()` 方法向前逐渐移动指针，不支持 `last()`、`first()` 等方法。如果要使用，由 `Connection` 生成 `Statement` 时要指定参数：**

```java
Statement stmt = conn.createStatement(游标类型, 记录更新权限);
```

**游标类型有以下几种：**

| 常量 | 含义 |
|---|---|
| **`ResultSet.TYPE_FORWARD_ONLY`** | **指针只可以向前移动** |
| **`ResultSet.TYPE_SCROLL_INSENSITIVE`** | **指针可以滚动，但是不受其他用户对数据库更改的影响** |
| **`ResultSet.TYPE_SCROLL_SENSITIVE`** | **指针可以滚动，当其他用户更改数据库时这个记录也会改变** |

**记录更新权限参数有以下几种：**

| 常量 | 含义 |
|---|---|
| **`ResultSet.CONCUR_READ_ONLY`** | **只读** |
| **`ResultSet.CONCUR_UPDATABLE`** | **可更新** |

③ **获取 `ResultSet` 记录数量的代码：**

```java
int count = 0;
Statement stmt = conn.createStatement(
        ResultSet.TYPE_SCROLL_INSENSITIVE, ResultSet.CONCUR_READ_ONLY);
ResultSet rs = stmt.executeQuery("select * from dept");
if (rs.last()) {
    count = rs.getRow();
}
```

**使用上述方法，在数据量很大时会出现内存溢出异常，不推荐使用。可以使用 SQL 统计函数获取符合查询条件的记录数量：**

```java
int count = 0;
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery("select count(*) from dept");
if (rs.next()) {
    count = rs.getInt(1);        // 原文写作 rs.getInt()（缺列索引）
}
```

> [!warning] 原文两处笔误 + 一个性能铁律
> 1. **`firsst()`** → `first()`（多一个 s）。
> 2. **`ResultSet.TYPE_SCROLL_INSITIVE`** → `TYPE_SCROLL_INSENSITIVE`（少 EN）。
> 3. **`rs.getInt()` 缺少列索引**（应为 `getInt(1)` 或 `getInt("cnt")`），编译不过。
> 4. **性能铁律**：**永远用 `SELECT COUNT(*)` 而不是 `rs.last()`**。
>    `last()` 要求**可滚动游标**，驱动通常会**把整个结果集缓存到客户端内存**——百万行直接 OOM（原文已指出这点）。

### Q53 如何获取 `ResultSet` 中 n~m 位置区间的记录

① **使用 `absolute()` 方法将指针定位到参数指定位置：**

```java
Statement stmt = conn.createStatement(
        ResultSet.TYPE_SCROLL_INSENSITIVE, ResultSet.CONCUR_READ_ONLY);   // 原文写作 ResultType.
ResultSet rs = stmt.executeQuery("select count(*) from dept");            // 见下方警告
for (int i = begin; i < end; i++) {
    // 定位指针，如果超出结果集范围则失败退出
    if (!rs.absolute(i)) {
        break;
    }
    rs.getString(1);
}
```

> [!warning] 原文两处笔误 + 一个设计问题
> 1. **`ResultType.TYPE_SCROLL_INSENSITIVE`** → 应为 **`ResultSet.`**（原文把 `ResultSet` 写成了 `ResultType`）。
> 2. **SQL 写的是 `select count(*)`** —— 这**只返回一行一列**（计数），**拿它做分页/取区间毫无意义**。应为 `select * from dept`。
> 3. **`rs.absolute(i)` 是 1-based**（第 1 行 = 1），循环从 `begin` 开始时要注意下标语义。
>
> **更重要的生产建议（原文未提供）**：
> **用 JDBC 游标做分页会把全量数据拉到客户端再丢弃**，是极大的浪费。
> **正确做法**：
> | 数据库 | 分页写法 |
> |---|---|
> | MySQL | `LIMIT offset, size` |
> | Oracle（旧） | 三层嵌套 `ROWNUM`（`SELECT * FROM (SELECT a.*, ROWNUM rn FROM (...) a WHERE ROWNUM <= end) WHERE rn > begin`） |
> | Oracle 12c+ | **`OFFSET n ROWS FETCH NEXT m ROWS ONLY`**（ANSI 标准） |
> **深分页**还要考虑「**上一页最大 ID + 条件**」的游标式分页（keyset pagination）。

### Q54 如何利用 `ResultSet` 更新数据库

1. **默认 `Statement` 对象获取的 `ResultSet` 是只读的。需要设置为可更新、可滚动。**
2. **基于 `ResultSet` 更新时有两种方法。**

#### Q54.1 ① 更新当前行中的值

**向前或向后移动指针，将其置于绝对位置或相对于当前行的位置，然后使用 `updateRow()` 方法更新到数据库表中：**

```java
Statement stmt = conn.createStatement(
        ResultSet.TYPE_SCROLL_INSENSITIVE, ResultSet.CONCUR_UPDATABLE);
ResultSet rs = stmt.executeQuery("select * from dept");
rs.absolute(5);                    // 将指针定位到第 5 行记录
rs.updateString("NAME", "AS");     // 更新 "name" 字段的值
rs.updateRow();                    // 将 ResultSet 中的数据更新到数据库
rs.close();
stmt.close();
```

#### Q54.2 ② 将列值插入到插入行中

**`ResultSet` 具有一个与其关联的特殊行，该行用作构建要插入的行的暂存区域。以下代码将指针移动到插入行，构建一个 3 列的行，并使用方法 `insertRow()` 将其插入到 `ResultSet` 对象和数据库表中：**

```java
Statement stmt = conn.createStatement(
        ResultSet.TYPE_SCROLL_INSENSITIVE, ResultSet.CONCUR_UPDATABLE);
ResultSet rs = stmt.executeQuery("select * from dept");
rs.moveToInsertRow();            // 将指针移动到插入行
rs.updateString(1, "ax");        // 设置第一个字段的值
rs.updateInt(2, 35);
rs.updateBoolean(3, true);
rs.insertRow();                  // 将数据插入数据库和 ResultSet 对象中
rs.moveToCurrentRow();           // 将指针移动到原来的位置
```

> [!info] 可更新 `ResultSet` 的 5 个 API
> | 方法 | 作用 |
> |---|---|
> | **`absolute(n)`** | 定位到第 n 行（1-based） |
> | **`updateXxx(col, val)`** | 修改当前行的某列（**只在内存**） |
> | **`updateRow()`** | **提交**当前行的修改到数据库 |
> | **`moveToInsertRow()` / `insertRow()` / `moveToCurrentRow()`** | 插入暂存行三步曲 |
> | **`deleteRow()`** | 删除当前行 |
>
> **注意**：`updateRow()` **必须在 `updateXxx()` 之后、移动指针之前调用**，否则改动丢失。
>
> **实践建议（原文未提）**：**可更新 `ResultSet` 在实际项目中几乎不用**——语义晦涩、行为依赖驱动实现、性能差。**UPDATE/INSERT 语句才是正道**。

### Q55 如何使用 JDBC 批处理操作

① **JDBC 提供了批处理操作，它可以将一些相关的 SQL 操作封装在一起，然后发送给数据库批量执行，从而提高程序效率。**

② **`Statement` 和 `PreparedStatement` 都支持批量**：
- **使用 `addBatch()` 方法向处理中追加 SQL 操作语句**
- **然后使用 `executeBatch()` 执行批处理 SQL**

```java
// Statement 批处理
Statement stmt = conn.createStatement();
stmt.addBatch("insert into emp values (800,'tom',3000,10)");
stmt.addBatch("update emp set ename='rose' where empno=801");
stmt.addBatch("delete emp where empno=802");
stmt.executeBatch();
```

```java
// PreparedStatement 批处理
PreparedStatement ps = conn.prepareStatement("delete demp where ename=?");
ps.setString(1, "clark");
ps.addBatch();
ps.setString(1, "night");
ps.addBatch();
ps.executeBatch();
```

> [!warning] 三个必知要点
> 1. **`executeBatch()` 返回 `int[]`**：每个元素是该语句的影响行数；**可能返回 `Statement.SUCCESS_NO_INFO`（-2）或 `EXECUTE_FAILED`（-3）**，**不要假设都是正数**。
> 2. **必须关闭自动提交或显式 `commit()`**：`conn.setAutoCommit(false)` … `conn.commit()`，否则批处理可能被隐式逐条提交，**完全没有性能收益**。
> 3. **批太大反而慢 / 撑爆内存**：通常 **每批 500~1000 条执行一次**并 `clearBatch()`。
> 4. **MySQL 需要 `rewriteBatchedStatements=true`** 参数才会真正改写为多值 INSERT，否则只是减少了网络往返。
> 5. 原文示例里表名写作 **`demp`**（应为 `dept`/`emp`），属笔误。
> 6. 另见 [[importNew1]] 中 `PreparedStatement` 的 IN 子句限制与批量 SELECT 的 4 种方案。

### Q56 如何向表中插入特殊字符

① **使用 `Statement` 执行 SQL 操作时，需要以「字符串 + 变量」的形式拼写 SQL 语句。如果变量中包含一些特殊字符，例如 `"'"``、","` 或 `"where"` 等，引起 SQL 格式错误。**

② **此时使用 `PreparedStatement` 将 SQL 语句和参数值分开：**

```java
String sql = "update emp set ename=? where empno=?";
PreparedStatement ps = conn.prepareStatement(sql);       // 原文写作 preparedStatemet
ps.setString(1, "tom', zhang");
ps.setInt(2, 8000);                                      // 原文写作 ps.setString(12, 8000)
```

> [!warning] 原文两处笔误（第二处很离谱）
> 1. **`conn.preparedStatemet(sql)`** → 应为 **`prepareStatement`**（缺 a）。
> 2. **`ps.setString(12, 8000)`** → 应为 **`ps.setInt(2, 8000)`**：
>    - **列索引是 12，但 SQL 只有 2 个占位符** → 抛异常；
>    - **参数是数字 8000，却用了 `setString`** → 类型不匹配。

> [!abstract] 本节真正要记住的事：**SQL 注入**
> 用 `Statement` 拼字符串不仅会「格式错」，更会被**注入**：
> ```java
> String name = "' OR '1'='1";
> // SELECT * FROM user WHERE name = '' OR '1'='1'   → 全表泄露
> ```
> **`PreparedStatement` 的两大收益**：① **预编译，杜绝语法破坏与注入**；② **可复用执行计划，性能好**（呼应 Q50 的「一次解析多次执行」思想）。
> **注意**：`PreparedStatement` **只能参数化「值」**，**不能参数化表名/列名/ORDER BY 方向**——那些仍需白名单校验后拼接。

### Q57 如何使用 BLOB 类型字段存取图片

① **使用 `PreparedStatement` 类，通过 `setBinaryStream()` 方法：**

```java
FileInputStream fis = new FileInputStream(new File("xxx.jpeg"));
PreparedStatement ps = conn.prepareStatement("insert into images values(?,?,?)");
ps.setBinaryStream(3, fis, (int) fis.length());
```

② **获取 Blob 字段：**

```java
ResultSet rs = stmt.executeQuery("select * from images where name='b.jpeg'");
if (rs.next()) {
    InputStream is = rs.getBinaryStream(3);
    ...
}
```

**另外，也可以使用 `setBlob()` 和 `getBlob()`。**

> [!warning] 三个要点
> 1. **`setBinaryStream(idx, is, long length)`** 的 length 参数：原文用 `(int)fis.length()` —— **超过 2GB 的文件会溢出**，JDK 7+ 应用 **`long` 重载版本**。
> 2. **流用完必须关闭**；`getBinaryStream()` 返回的流**在 `ResultSet` 移动/关闭后失效**，需要立即消费或拷贝到字节数组。
> 3. **BLOB 会撑大数据库**：生产环境常见做法是**数据库只存路径，文件存对象存储（S3/OSS）**。

### Q58 如何使用 CLOB 类型字段存取字符文件

① **使用 `PreparedStatement` 类，通过 `setAsciiStream()` 方法：**

```java
FileInputStream fis = new FileInputStream(new File("xxx.txt"));
PreparedStatement ps = conn.prepareStatement("insert into images values(?,?,?)");
ps.setAsciiStream(3, fis, (int) fis.length());
```

② **获取（原文标题写「获取 Blob 字段」，见下方警告）：**

```java
ResultSet rs = stmt.executeQuery("select * from images where name='b.jpeg'");
if (rs.next()) {
    InputStream is = rs.getAsciiStream(3);
    BufferedReader br = new BufferedReader(new InputStreamReader(is));
    ...
}
```

**另外，也可以使用 `setClob()` 和 `getClob()`。**

> [!warning] 原文三处不一致
> 1. **本节标题是 CLOB，但 ② 的小标题写作「获取 Blob 字段」** —— 应为「获取 **CLOB** 字段」。
> 2. **查询条件用的是 `name='b.jpeg'`（图片名）**，与本节「字符文件」的主题不一致，应为 `.txt`。
> 3. **`setAsciiStream` 只适用于 ASCII**；**含中文必须用 `setCharacterStream()`**（或 `setClob`），否则中文会被截断成乱码（呼应 Q17 的编码问题）。
> 4. **`new InputStreamReader(is)` 未指定字符集** → 用平台默认编码，同样有乱码风险。

### Q59 如何获取数据表的结构信息

① **使用 `DatabaseMetaData` 数据库元信息：**

```java
DatabaseMetaData dmd = conn.getMetaData();
// 数据库名称
dmd.getDatabaseProductName();
// 数据库版本
dmd.getDatabaseProductVersion();
// 数据库用户名
dmd.getUserName();
```

② **使用 `ResultSet` 的 `getMetaData()` 获取包含数据表元数据信息对象 `ResultSetMetaData`：**

```java
ResultSetMetaData rsmd = rs.getMetaData();
// 获取表名称
rsmd.getTableName(1);        // 原文写作 getTableName()
// 获取字段个数
rsmd.getColumnCount();
// 获取字段名称
rsmd.getColumnName(1);       // 原文写作 getColumnName()
// 获取字段的 SQL 类型
rsmd.getColumnType(1);       // 原文写作 getColumnType()
```

> [!warning] 原文笔误
> **`getTableName()` 与 `getColumnName()` / `getColumnType()` 都需要列索引参数（1-based）**；原文都写成了无参形式，编译不过。
> 只有 **`getColumnCount()` 是无参的**。
>
> 常用补充：`getColumnTypeName(i)`（类型名）、`getColumnDisplaySize(i)`、`isNullable(i)`、`isAutoIncrement(i)`、`getPrecision(i)` / `getScale(i)`。

### Q60 如何获取数据库表中所有表名

① **`DatabaseMetaData` 的 `getTables()` 方法可以获取数据库中所有的表名。**

```java
ResultSet getTables(String catalog, String schemaPattern, String tableNamePattern, String[] types)
```

| 参数 | 含义 |
|---|---|
| **`catalog`** | **类别名称。该参数为 `""` 时检索没有类别的描述；为 `null` 时表示不充当过滤条件** |
| **`schemaPattern`** | **模式名称。该参数为 `""` 时检索没有模式的描述；为 `null` 时表示不充当过滤条件** |
| **`tableNamePattern`** | **表名称。该参数为 `%` 时表示检索所有表** |
| **`types`** | **表类型的列表。该参数为 `null` 时表示返回所有类型** |

**返回的结果每一行都是一个表描述。**

```java
conn = DriverManager.getConnection(
        "jdbc:oracle:thin:@192.168.139.130:1521:wind", "PDM9", "PDM9");
String[] types = {"TABLE"};
rs = conn.getMetaData().getTables(null, null, "%", types);
while (rs.next()) {
    // 获取表名
    System.out.println(rs.getString(3));      // 第 3 列 = TABLE_NAME
}
```

> [!info] 结果集列顺序（标准）
> | 列号 | 名称 |
> |---|---|
> | 1 | `TABLE_CAT` |
> | 2 | `TABLE_SCHEM` |
> | **3** | **`TABLE_NAME`** ← 表名 |
> | 4 | `TABLE_TYPE`（TABLE / VIEW / SYNONYM / …） |
> | 5 | `REMARKS`（注释） |
>
> **`types` 常用值**：`"TABLE"`、`"VIEW"`、`"SYSTEM TABLE"`、`"SYNONYM"`、`"ALIAS"`。
> **Oracle 注意**：不加 `types` 过滤会把 **`BIN$...` 回收站对象**也列出来；**MySQL** 的 `catalog` 对应数据库名、`schemaPattern` 也常填库名。

> [!note] 收尾提示
> 原书在 Q60 之后**没有总结章节**，语料到此结束（文末为空白行）。

## 复习检查清单

> [!tip] 使用方式
> 遮住答案自问自答；答不上来回到对应 Q 编号。带 ⭐ 的是面试/实战高频。

### JDK 与编译（Q1–Q4）
1. JDK 目录下两个 JRE 分别给谁用？`tools.jar` 在哪儿？⭐
2. 执行 `java.exe` 时 OS 按什么顺序找 JRE（4 步）？
3. 为什么不会版本混乱（批处理临时改 PATH）？
4. 基础类库与其他类库的查找路径差异（`rt.jar` vs CLASSPATH）？CLASSPATH 的优先级原则？
5. 带 `package` 的类用 `javac -d` 编译会生成什么目录结构？`-d` 后面必须跟什么？⭐
6. javadoc 从哪些成员提取注释？为什么不含 private？
7. `@param` / `@since` 各自的真实含义？（原文把 `@since` 写错了）
8. 可执行 jar 的 manifest 文件两个格式要求？键名正确写法？
9. `jar -cvfm` 四个参数分别是什么、顺序如何？

### 文件与目录（Q5–Q15）
10. 判断文件为空的正确写法？`length()` 对目录的行为？
11. `createNewFile()` 的返回值语义？`createTempFile` 的 prefix 长度要求与 suffix 默认值？
12. `delete()` 删目录的前提？删除前必须做什么？`deleteOnExit()` 的两个风险？⭐
13. `renameTo()` 为什么不可靠？替代方案？
14. `listFiles()` 什么时候返回 `null`？遍历代码要防什么？
15. 递归遍历的两个隐患（栈溢出 / 符号链接环）？
16. 原始字节流读文件时，`read(byte[])` 的返回值必须怎么用？⭐
17. 追加写靠哪个构造参数？默认是什么？
18. **为什么缓冲流写文件后是空的**？`close()` 与 `flush()` 的关系？⭐
19. `RandomAccessFile` 的四种 mode 分别同步什么？`rws`/`rwd` 到底是增加还是减少 I/O？⭐
20. 文件分割代码里「逐字节读写」和「`(int)length()`」的问题？
21. 文件合并时**分片顺序**为什么不能依赖 `listFiles()`？
22. NIO `ByteBuffer` 的 `flip()` / `clear()` 分别在做什么？三指针怎么变？⭐
23. `new String(bb.array())` 有什么问题？正确写法？

### NIO/编码/加密/压缩（Q16–Q27）
24. `Charset` / `CharsetEncoder` / `CharsetDecoder` 各自职责？编码/解码方向？
25. **`FileReader` 为什么会乱码？为什么不该用它**？正确写法？⭐
26. 文件锁的正确 API 是哪些？`rws` 是锁吗？`lock()` 与 `tryLock()` 的区别？`FileLock` 的作用范围限制？⭐
27. DES 示例的 5 个现代问题（算法/模式/内部 API/硬编码密钥/字符集）？
28. 为什么不能用 ECB 模式？
29. ZIP 压缩/解压的四个类？`putNextEntry` / `closeEntry` 的配对？
30. **Zip Slip 是什么？如何防御**？⭐
31. `Properties` 为什么中文乱码？JDK 9 之后的变化？
32. 缩略图生成的两步 + `ImageIO` 的两个方法？`Graphics2D` 用完要做什么？
33. `resize()` 等比例缩放的分支逻辑（`sx > sy` 时改谁）？

### 序列化（Q28–Q32）
34. 序列化的 4 个使用场景？
35. `Serializable` 与 `Externalizable` 的五点差异（标记接口/构造器/字段控制/性能）？⭐
36. `String` 和 `Date` 是否可序列化？
37. **`StreamCorruptedException` 的成因与正确写法**？⭐⭐
38. 哪些成员参与序列化、哪些不参与？`static` 反序列化后的值是什么？
39. 序列化是深复制意味着什么约束？
40. `Externalizable` 为什么必须有无参构造器？读写顺序契约？

### 网络编程（Q32′–Q40）
41. Socket 传中文乱码的根因？两种正确做法各有什么限制？⭐
42. `writeUTF` 的长度上限？为什么必须配对 `readUTF`？
43. TCP 无消息边界 → 三种自定义协议方案？
44. Socket 传对象的三个前提（`Serializable`/`serialVersionUID`/不要用多个流）？反序列化安全风险？⭐
45. 文件传输代码里 `while(readLine() != null)` 为什么会永久阻塞？如何定义边界？
46. **D 类组播地址的范围**？原文发送端写 `244.1.1.1` 有什么问题？⭐
47. TTL 的含义与递减规则？UDP 分块丢失的后果？
48. `getContentLength()` 的两个陷阱？替代方法？
49. 代理设置的正确方式（为什么原文的 `Properties` 写法不生效）？
50. **断点续传的原理（Range 头的两种写法）**？响应码应该是多少？⭐
51. 为什么追加写（`FileOutputStream(path, true)`）不适合断点续传？
52. 多线程下载为什么用 `RandomAccessFile.seek()`？四个设计坑（响应码/区间闭开/预分配/read 判断）？⭐

### 字符串/日期/系统（Q41–Q48）
53. 字符串里放双引号怎么写？Java 转义符有哪些？文本块（JDK 15+）？
54. 十进制↔二进制的 API？**`parseInt` 不加 radix 会怎样**？原文代码与输出的矛盾？
55. `SimpleDateFormat` 的模式字母：`M` vs `m`、`H` vs `h`、`y` vs `Y`？⭐
56. `SimpleDateFormat` 的线程安全性？JDK 8 的替代？
57. `currentTimeMillis()` 与 `nanoTime()` 的本质区别（墙钟 vs 单调）？⭐
58. `Scanner.next()` 的空格问题？`nextInt()` 后 `nextLine()` 被跳过的成因与修法？⭐
59. 四种获取路径写法的差异？`user.dir` 的真实含义？
60. **用 `Runtime.exec` 为什么会死锁**？正确做法（消费 stderr / `ProcessBuilder` / 参数数组）？⭐

### JDBC 与 Oracle（Q49–Q60）
61. 四种 JDBC 驱动的名称、是否纯 Java、客户端依赖、性能排序？现在主流是哪种？⭐
62. **为什么 OLTP 要用绑定变量、OLAP 不要用**？⭐
63. 硬解析 / 软解析 / 软软解析的代价与触发条件？
64. 不用绑定变量会导致什么灾难（shared pool 被占满）？
65. `latch free` 等待事件说明什么？`SQL*Net message from client` 很大说明什么？
66. 如何连「避免软分析」都做到（静态 SQL / PL/SQL 游标缓存）？
67. **`cursor_sharing=force` 为什么不是最终解？它的两个副作用**？⭐
68. Oracle thin vs oci 的格式、驱动类型、客户端依赖、性能？
69. `ResultSet` 的三种游标类型与两种并发类型？
70. 为什么**不要用 `rs.last()` 取行数**？正确做法？⭐
71. 分页的正确做法（数据库侧 SQL）？深分页的 keyset 方案？
72. 可更新 `ResultSet` 的五个 API？为什么实际项目不用？
73. `addBatch()` / `executeBatch()` 的三个要点（返回值/自动提交/批大小）？
74. **`PreparedStatement` 的两大收益**？它不能参数化什么？⭐
75. BLOB / CLOB 存取的 API？`setAsciiStream` 对中文有什么问题？
76. `DatabaseMetaData` 与 `ResultSetMetaData` 各自能拿到什么？哪些方法需要列索引？
77. `getTables()` 四个参数的含义？结果集第 3 列是什么？Oracle 下的注意事项？

## 相关笔记

- [[importNew]] —— Java 序列化 5 件事（`serialVersionUID`/`writeReplace`/`readResolve`）、异常日志、JVM GC，是本篇 Q28–Q32 的延伸
- [[importNew1]] —— JDBC 超时层级、`PreparedStatement` 的 IN 子句限制、批量 SELECT 4 种方案、类加载器，与本篇 Q49–Q60 直接互补
- [[importNew2]] —— NIO（`WatchService`/`Selector`/`MappedByteBuffer`/`transferTo`）、并发与锁，是本篇 Q15/Q22 的进阶
- [[ApacheMina]] —— NIO 网络框架，与本篇 Q32′–Q40 的原生 Socket/UDP 编程对照
- [[Spring Web]] —— Spring MVC 的 HTTP 处理流程，可对照理解本篇网络部分的底层
- [[Spring Batch]] —— 批处理与 Chunk 事务，与本篇 Q55 的 JDBC 批处理呼应
- [[JavaEE8 Cookbook]] —— JPA 全栈（一级/二级缓存、锁、N+1），是本篇 JDBC 的上层抽象
- [[Java QA]] —— 本篇自身（Java 实战 60 问）
- [[Serialization]] —— 本篇 Q28–Q32 的序列化专题
- [[JavaNIO]] —— 本篇 Q15/Q22 的 NIO 读写与文件锁
- [[JavaIO]] —— 本篇 Q5–Q15 的文件与目录 IO
- [[Java JDBC]] —— 本篇 Q49–Q60 的 JDBC 与 Oracle 性能优化
- [[Oracle（1）]] —— 本篇 Q50 绑定变量与 shared pool 的数据库侧背景
- **Socket**
- **UDP**
- **断点续传**
- **PreparedStatement**

> [!warning] 全篇遗留问题清单（原文缺失/未解答，需另行查证）
> 1. **原书缺失编号 18、19、20、21、23**——内容未知，本笔记不做补写。
> 2. **编号 32 重复两次**，已在正文中分别标注为 Q32 与 Q32′。
> 3. Q12 关于「`rws`/`rwd` 便于减少 I/O 操作数量」的说法**与事实相反**，已在正文标注。
> 4. Q22 把 「`rws` 的 `s`」解释为「锁」，**概念错误**，已在正文标注正确含义（真正的锁是 `FileChannel.lock()`）。
> 5. Q41 的转义示例**字符串本身未闭合**，已在正文标注。
> 6. Q42 的代码（`int i=111`）与输出（1111011 / 123）**自相矛盾**，已在正文标注。
> 7. Q43 的 `parse` 示例**写成了 `format`** 且格式串与字符串不匹配，已在正文标注。
> 8. Q38 的代理设置代码**创建了 `Properties` 却从未写回系统属性**，实际不生效，已在正文标注。
> 9. Q35 发送端组播地址 **`244.1.1.1` 不是 D 类地址**，已在正文标注。
> 10. Q40 的 `DownThread` / `MultiDownload` 存在**多处变量名不一致导致无法编译**，已在正文逐条标注。
> 11. Q50 中 `cursor_sharing` 的 `V$SQL` 示例数字（500 / 5000）并存，按原文保留。
> 12. 本篇所有代码均为 **JDK 1.6/1.7 时代**写法，现代 JDK 下需要相应调整（已在各节 `[!note]`/`[!warning]` 中标注关键变化点）。

