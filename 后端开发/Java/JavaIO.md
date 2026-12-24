---
title: Java IO 字节流体系与装饰器（InputStream/OutputStream 全家桶）
source: 34de7f0369eb28ca.txt
tags:
  - 后端开发
  - Java
  - JavaIO
  - 字节流
  - 装饰器
  - 压缩与JAR
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 60174
---

# Java IO 字节流体系与装饰器（InputStream / OutputStream 全家桶）

> [!abstract] 主线索
> 一篇围绕 **java.io 字节流**展开的 API 手册：**第 1 章**讲 `IOException` 的无处不在与 `System.out/in/err`、`Console`；**第 2、3 章**分别拆 `OutputStream`（`write`/`flush`/`close`）与 `InputStream`（`read`/`available`/`skip`/`mark`-`reset`）的骨架方法；**第 4 章**是文件流 `FileInputStream` / `FileOutputStream`；**第 6 章**是本篇的**结构核心——Filter 流（装饰器）**：`Buffered*`、`PushbackInputStream`；**第 7 章** `PrintStream` 的 print vs write、`printf`/`Formatter`；**第 9 章**内存流（Sequence / ByteArray / Piped）；**第 10 章**压缩流（Deflater/Inflater → DeflaterOutputStream/InflaterInputStream → GZIP → Zip）；**第 11 章** JAR（Manifest/Attributes、JarFile/JarEntry、JarURLConnection、Pack200）。
> 一句话贯穿：**字节流只有两条根（`InputStream` / `OutputStream`），其余绝大多数类都是"包一层"——用 `FilterInputStream`/`FilterOutputStream` 做装饰器，在不改变上层调用方式的前提下叠加缓冲、回推、压缩、格式化等能力。**

> [!note] 覆盖范围与缺失说明
> 本笔记覆盖语料中**实际存在的全部章节**：1.6、1.7（1.7.1–1.7.5）、第 2 章（2.1–2.4、2.4.1）、第 3 章（3.1–3.6）、第 4 章（4.1、4.2）、第 6 章（6.1、6.3、6.4）、第 7 章（7.1、7.4、7.5）、第 9 章（9.1–9.3）、第 10 章（10.1–10.3）、第 11 章（11.1–11.12）。
>
> **语料中确实没有的内容（非本笔记省略）**：
> - **1.1–1.5**：语料从 **1.6「无所不在的 IOException」** 开始，第 1 章前半部分缺失。
> - **第 5 章整章缺失**（4.2 之后直接到 6.1）。
> - **6.2 缺失**（6.1 Filter 流之后直接是 6.3 缓冲流）。
> - **7.2、7.3 缺失**（7.1 之后直接是 7.4 printf）。
> - **第 8 章整章缺失**（7.5 之后直接是第 9 章）。
> - **第 12 章及之后全部缺失**：加密流、对象序列化、Buffer/Channel/NIO、文件系统与文件对话框、字符集、**Reader/Writer 字符流**、`java.text` 格式化 I/O 等在语料中**均无正文**。
>
> **重要提醒**：本语料**只讲字节流，几乎不涉及字符流**。`Reader`/`Writer`、`InputStreamReader`/`OutputStreamWriter`、字符集编码转换在语料中**没有出现**，只有 7.5 `Formatter` 与 9.2 `ByteArrayOutputStream.toString(String encoding)` 两处顺带提到字符集。复习字符流需另找资料。

> [!warning] 原文笔误/异常标注（显式标注，不静默修正）
> 1. `Sytem.out`、`Sytem.err` —— 应为 **`System.out` / `System.err`**（1.7 标题与正文）。
> 2. **`17.3 System.in`** —— 编号错误，应为 **1.7.3**（夹在 1.7.2 与 1.7.4 之间）。
> 3. 第 2 章开头写「`OutputStream` 声明 **3 个方法**向流写入字节」，随后却列出 **5 个**方法（`write(int)`/`write(byte[])`/`write(byte[],int,int)`/`flush`/`close`）。
> 4. 抽象方法签名原文写作 `public abstract void write(byte b)`，实际 JDK 签名是 **`public abstract void write(int b) throws IOException`**；后文 6.1、`NullOutputStream` 示例里又写成了 `write(int b)`，前后不一致。
> 5. 3.1 把有符号 byte 转无符号整数写作 `int i = (b > 0) ? b : 255 + b;` —— **该式有误**（`b = -1` 时得到 254，正确应为 255）。正确写法是 **`b & 0xFF`** 或 `256 + b`。
> 6. 3.2、6.1 中多次出现 `read(byte b)`、`read(byte b)来填充字节数组` —— 实际方法名为 **`read()`**。
> 7. `rest方法`（3.6）、`BufferdedInputStream`（3.6）—— 应为 **`reset()`** / **`BufferedInputStream`**。
> 8. `操做系统`（2.3）—— 应为「操作系统」。
> 9. `java.uitl.Formatter`（7.5）—— 应为 **`java.util.Formatter`**。
> 10. `f.exstis()`（10.3 Unzipper 示例）—— 应为 **`f.exists()`**（该示例代码因此无法编译）。
> 11. `ZipFile.DELETE`（10.3）—— 应为 **`ZipFile.OPEN_DELETE`**。
> 12. `defalte`（10.3 首句 "Gzip和defalte"）—— 应为 **deflate**。
> 13. 10.2.2 小节标题写作 **`InflateInputStream`** —— 应为 **`InflaterInputStream`**（正文与类定义均写作 Inflater…）。
> 14. `Pack200.Unpackaer`（11.11）—— 应为 **`Pack200.Unpacker`**。
> 15. 7.1 内条目编号从「3、」直接跳到「7、」（缺 4/5/6）。
> 16. **4.2 小节标题为英文 `Writing Files`**，而 4.1 为「读取文件」——原文语言不统一，本笔记照录。
> 17. `java5`、`Java5` 混用（10.3、11.11）——统一记作 Java 5。
> 18. 语料末段（约 1693 行之后至文件结束）为**大量空行**，无内容。

---

## 目录

- 第 1 章 IOException 与 System.out/in/err、Console
- 第 2 章 OutputStream
- 第 3 章 InputStream
- 归纳：字节流的分类与装饰器（**本篇结构核心**）
- 第 4 章 文件流
- 第 6 章 Filter 流（装饰器）
- 第 7 章 PrintStream 与格式化
- 第 9 章 内存中的流
- 第 10 章 压缩流
- 第 11 章 JAR 文件

---

## 第 1 章 IOException 与 System 流、Console

### 1.6 无所不在的 IOException

- 大部分 IO 方法都抛出受检异常 `IOException`；**只有 `PrintWriter` 和 `PrintStream` 例外**。
- 原因：如果抛出异常，对 `System.out.println()` 来说很不方便，因此 `print()` 和 `println()` **在内部捕获异常**。
- 想手动检查 `print()` / `println()` 是否出错，用：

```java
public boolean checkError()
```

> [!warning] 易错点
> `checkError()` **只能表示是否出现异常，不能得到具体的异常是什么**。

### 1.7 System.out、System.in 和 System.err

- **控制台**是 `System.out` 和 `System.err` 默认的输出地，是 `System.in` 默认的输入源。

#### 1.7.1 System.out

- 是 `System` 的一个 `static` 变量，是 **`PrintStream`** 的一个实例，`PrintStream` 是 `java.io.OutputStream` 的子类。
- 可以发送 `byte` 类型数据到控制台，控制台把它们解释为字符串：

```java
byte[] hello = {72, 101, 108, 108, 111, 32, 87, 111, 114, 108, 100, 33, 10, 13};
System.out.write(hello);   // 输出 "Hello World"
```

#### 1.7.2 System.err

- 也是 `System` 的 `static` 变量，`PrintStream` 实例，`OutputStream` 子类。
- 常用于 `try/catch` 块中：

```java
try {
    ...
} catch (Exception ex) {
    System.err.println(ex);
}
// 输出：java.io.FileNotFoundException: ttt (系统找不到指定的文件。)
```

对比 `ex.printStackTrace()` 的输出（多了调用栈）：

```
java.io.FileNotFoundException: ttt (系统找不到指定的文件。)
        at java.io.FileInputStream.open(Native Method)
        at java.io.FileInputStream.<init>(FileInputStream.java:120)
        at java.io.FileInputStream.<init>(FileInputStream.java:79)
        at Test.main(Test.java:5)
```

#### 1.7.3 System.in（原文编号误写为 17.3）

- 也是 `System` 的 `static` 变量，是 **`java.io.BufferedInputStream`** 的一个实例，`InputStream` 的子类。
- 正因为使用 `BufferedInputStream`，**输入被缓存起来** → 用户输入时，这些输入的字节**不可用**（需回车/缓冲刷新后才可读到）。
- 用户使用系统默认字符集输入，`System.in` 读取时把数据转成字节。输入 `Hello World!` 时按顺序读到的字节是：

```
72, 101, 108, 108, 111, 32, 87, 111, 114, 108, 100, 33, 10, 13
```

#### 1.7.4 重定向 System.out、System.in 和 System.err

**方式一：运行 Java 时用 shell 重定向**

```bash
java Test < in.txt > out.txt
```

> [!note]
> `in.txt` 与 `out.txt` 需与 `Test.class` 在同一目录。

```java
import java.io.*;
import java.util.*;
public class Test {
    public static void main(String[] args) {
        Scanner s = new Scanner(System.in);
        String str = s.nextLine();
        // System.out 均会被重定向，因此下面两句在控制台没有输出
        System.out.println("get InputFrom file:" + str);
        System.out.println("redirect out:" + str);
    }
}
```

假设 `in.txt` 中是 `1234567890`，则 `out.txt` 中被写入：

```
get InputFrom file:1234567890
redirect out:1234567890
```

**方式二：程序运行中重定向**，用 `System` 的 `static` 方法：

```java
public static void setIn(InputStream in)
public static void setOut(PrintStream out)
public static void setErr(PrintStream err)
```

```java
System.setIn(new FileInputStream("yankees99.tab"));
System.setOut(new PrintStream(new FileOutputStream("yankees99.out")));
```

#### 1.7.5 Console 类（JDK 6）

- 更简便地用于输入输出，**是单例类**：

```java
Console console = System.console();
```

> [!warning] 易错点
> 如果在电话或者 Web 浏览器端**没有 console 的设备上，返回 `null`** → 必须判空。

| 方法 | 说明 |
| --- | --- |
| `public String readLine()` | 读取控制台输入，有 I/O 错误时抛 `IOError` |
| `public String readLine(String prompt, Object... formatting)` | 带提示符读取 |
| `public char[] readPassword()` | 读密码，**返回 `char[]` 而不是 `String`，且输入时不回显** |
| `public char[] readPassword(String prompt, Object... formatting)` | 带提示符读密码 |
| `public Console format(String format, Object... arguments)` | 输出（与 `printf` **没有区别**） |
| `public Console printf(String format, Object... arguments)` | 输出 |
| `public PrintWriter writer()` | 获取关联的 `PrintWriter` |
| `public Reader reader()` | 获取关联的 `Reader` |

```java
String str = console.readLine("This is %s", "input?: ");
// 控制台显示：This is input?:   用户在冒号后输入
```

- Console 对象**缓存所有输出数据直到一个 line break 出现**；可以在出现 line break 前强制写入屏幕：

```java
console.flush();
console.close();
```

---

## 第 2 章 OutputStream

`java.io.OutputStream` 是**抽象类**，声明的方法（原文称"3 个方法向流写入字节"，实际列出 5 个）：

```java
public abstract void write(int b) throws IOException;                    // 原文写作 write(byte b)
public void write(byte[] b) throws IOException;
public void write(byte[] data, int offset, int length) throws IOException;
public void flush() throws IOException;
public void close() throws IOException;
```

- 子类必须提供抽象方法 `write(int b)` 的实现；它们**也可能覆盖其他 4 个非抽象方法**——例如 `FileOutputStream` 可能使用本地调用覆盖全部 5 个方法。
- 默认实现关系（**性能要点**）：
  - `write(byte[] data, int offset, int length)` 的默认实现仅仅是**循环调用 `write(int b)`**；**大部分子类会覆盖它以提升性能**。
  - `write(byte[] b)` 的默认实现仅仅是调用 `write(data, 0, data.length)`；因此**只要三参版本被合理实现，一参数组版本的性能也随之提升**。

### 2.1 向流中写入字节

```java
public abstract void write(int b) throws IOException;
```

- 向流中写入一个**无符号字节（0~255）**；如果传递一个大于 255 的数字，将用它**减去 256** 再传递（即取低 8 位）。
- `System.out.write(25)`：向控制台写入一个整数，控制台会把它翻译成 **ASCII 字符**，而不是显示数字。
  > [!note] 关键理解
  > 这个特性是**控制台的**，不是 `OutputStream` 或其子类的。`write()` 方法仅仅发送一个特别的字节形式到指定输出流，**字节如何翻译取决于连接到的流的另一端**。

### 2.2 写入字节数组

```java
public void write(byte[] data) throws IOException
public void write(byte[] data, int offset, int length) throws IOException
```

- 一般情况下**用大块数据写入比一个一个字节写入快**。
- 但**不要写入过多字节以免影响性能**的经验值：
  - 向**文件**写：一般一次写 **1024 bytes**
  - 向**网络**写：一般使用 **128 bytes**

### 2.3 关闭输出流

- 关闭输出流用于让 OS **释放流涉及的资源**；例如操作系统不允许同时打开数百个文件，只有关闭输出流才能释放文件句柄。
- `System.out` 作为 `PrintStream` 是特殊的流：**一旦调用 `System.out.close()`，就不能再向其写入字节**；调用后**不会抛出异常，但不会有输出出现在控制台**。
- **不是所有输出流都需要关闭**：`ByteArrayOutputStream` 就不需要关闭，它的 `close()` 方法**实现为空**。
- 可关闭接口：

```java
public interface Closeable {
    void close() throws IOException;
}
```

### 2.4 刷新输出流

- `flush()` **不会去刷新操作系统或硬件的缓存**。
- 如果只是对输出流使用一小段时间，**不必要强制刷新**——因为当流 `close()` 时或程序正常退出会**自动刷新**。
- 当**程序异常退出**时，缓存可能没有被刷新 → 除非每次 `write` 后显式调用 `flush()`。
- `System.out`、`System.err` 和一些其他 `PrintStream` 流会在调用 `println()` 或当每一个字符串后出现一个 `\n` 后**自动刷新缓存**；也可以在 `PrintStream` 构造函数中指定自动刷新。

#### 2.4.1 可刷新接口

```java
public interface Flushable {
    void flush() throws IOException;
}
```

### 2.4.2 用 NullOutputStream 屏蔽 System.out（提高性能）

语料给出的技巧：自定义一个"黑洞"输出流，再 `setOut` / `setErr` 重定向，即可屏蔽程序中所有 `System.out` / `System.err`。

```java
import java.io.*;
public class NullOutputStream extends OutputStream {
  private boolean closed = false;

  public void write(int b) throws IOException {
    if (closed) throw new IOException("Write to closed stream");
  }

  public void write(byte[] data, int offset, int length) throws IOException {
    if (data == null) throw new NullPointerException("data is null");
    if (closed) throw new IOException("Write to closed stream");
  }

  public void close() {
    closed = true;
  }
}
```

```java
OutputStream out = new NullOutputStream();
PrintStream ps = new PrintStream(out);
System.setOut(ps);
System.setErr(ps);
```

> [!tip] 为什么这样能提速
> `NullOutputStream` 的 `write` 方法**不输出任何东西**，相当于屏蔽了 `System.out` 与 `System.err` 的 I/O 开销。

---

## 第 3 章 InputStream

### 3.1 read() 方法

```java
public abstract int read() throws IOException
```

- 读取**一个无符号字节**数据，并返回**无符号字节的整数形式**，范围 **0~255**。
- ① 因为 `read()` 是 `abstract`，所以 **`InputStream` 是抽象类**。
- ② 尽管读的是字节，**返回的是 `int`**。想拿到原始字节需强转 `(byte) System.in.read();`，但这样得到的是**有符号字节（-128~127）**，而不是 `read()` 本身返回的无符号字节（0~255）。

> [!warning] 原文此处给出的转换式有误
> 原文写作：
> ```java
> int i = (b > 0) ? b : 255 + b;
> ```
> 该式**不正确**：`b = -1` 时得到 `254`，而正确结果是 `255`。把有符号 byte 还原为无符号整数的正确写法是 **`i = b & 0xFF;`**（或 `256 + b`）。

- 通过 `read()` 返回是否为 **-1** 判断是否到达流的结尾：

```java
int datum = System.in.read();
if (datum == -1) break;
```

### 3.2 从流中读取块数据

```java
public int read(byte[] data) throws IOException
public int read(byte[] data, int offset, int length) throws IOException
```

- 所有输入流子类都重载了这两个方法。
- ⚠️ **这些方法都不能保证一定读取参数中字节数组大小的字节数**，因此**返回值是实际读取的字节数**，或流的末尾标志 **-1**。
- `InputStream` 中这两个方法的默认实现**仅仅调用 `read()` 来填充字节数组** → 读 10 字节需要调用 10 次 `read()`；但**大部分子类都使用更有效率的方法（包括本地方法）覆盖**。

**标准的完整读取循环**（必须掌握）：

```java
try {
  byte[] b = new byte[100];
  int offset = 0;
  while (offset < b.length) {
    int byteread = System.in.read(b, offset, b.length - offset);
    if (byteread == -1) break;
    offset += byteread;
  }
} catch (IOException ex) {
  System.err.println("Couldn't read from System.in!");
}
```

> [!question] 复习自问
> 为什么循环里要用 `b.length - offset` 而不是 `b.length`？——因为 `read` 不保证填满，必须把已读部分跳过，否则可能越界或覆盖。

### 3.3 计算可用的字节数

```java
public int available() throws IOException
```

- 告诉有多少字节可以**直接读取而不需要阻塞等待**。
- ⚠️ **并不一定准确**：有的流返回的字节数少于它可以读取的非阻塞字节数。
- 如果没有可读取的字节，返回 **0**。

```java
try {
  byte[] b = new byte[100];
  int offset = 0;
  while (offset < b.length) {
    int a = System.in.available();
    int bytesRead = System.in.read(b, offset, a);
    if (bytesRead == -1) break; // end of stream
    offset += bytesRead;
  }
} catch (IOException ex) {
  System.err.println("Couldn't read from System.in!");
}
```

### 3.4 越过字节

```java
public long skip(long bytesToSkip) throws IOException
```

- 返回值是**实际越过的字节数**，可能**少于** `bytesToSkip`；如果到达流的末尾，返回 **-1**。
- `skip` 一般比「读取再丢弃字节」的方式**快**。

```java
try {
    long bytesSkipped = 0;
    long bytesToSkip = 0;
    while (bytesSkipped < bytesToSkip) {
        long n = in.skip(bytesToSkip - bytesSkipped);
        if (n == -1) break;
        bytesSkipped += n;
    }
} catch (IOException ex) {}
```

### 3.5 关闭输入流

```java
public void close() throws IOException
```

- 用于释放系统本地资源，如**文件句柄、网络端口**等。一旦关闭，就不能再读取，否则抛出 `IOException`。
- ⚠️ **`System.in` 不必关闭。**

### 3.6 标记和复位

用处：读取一些字节并标记后**重新读取**它们。例如检查文件中 `{`、`}` 的匹配情况——读到 `}` 后再回到标记处重新读 `{`。

```java
public void mark(int readLimit)
public void reset() throws IOException
public boolean markSupported()
```

| 方法 | 说明 |
| --- | --- |
| `markSupported()` | 返回 `true` 表示流**有标记复位功能**。若不支持，`reset()` 抛异常，`mark()` 什么也不做 |
| `mark(int readLimit)` | 对流的**当前位置**做标记。**只能标记一次**，第二次标记覆盖前一次 |
| `reset()` | 只要流**没有读取超过 `readLimit` 字节**的数据，就可以回到 `mark` 标记的位置 |

> [!warning] 易错点
> **只有两个流支持标记**：**`BufferedInputStream`**（`System.in` 的类型）和 **`ByteArrayInputStream`**。其他的流**通过 `BufferedInputStream` 包装后也支持**（这正是装饰器的价值之一）。

---

## 归纳：字节流的分类与装饰器（结构核心）

> [!note] 说明
> 语料并未给出一张"分类总表"，但所有类都在下面这棵树里。本表是按语料中出现的类**归纳**而成，不涉及语料之外的类。

### 按"角色"分类

| 角色 | 说明 | 语料中出现的类 |
| --- | --- | --- |
| **根节点（抽象基类）** | 定义骨架方法，子类实现 | `InputStream`、`OutputStream` |
| **节点流 / 数据源流** | 直接连到真实数据源或目的地 | `FileInputStream`、`FileOutputStream`、`ByteArrayInputStream`、`ByteArrayOutputStream`、`PipedInputStream`、`PipedOutputStream` |
| **装饰器基类** | 持有一个已存在的流，把所有方法**委托**给它 | `FilterInputStream`、`FilterOutputStream` |
| **具体装饰器** | 在委托基础上叠加能力 | `BufferedInputStream`、`BufferedOutputStream`、`PushbackInputStream`、`PrintStream`、`DeflaterOutputStream`、`InflaterInputStream`、`ZipOutputStream`、`ZipInputStream`、`JarOutputStream`、`JarInputStream` |
| **组合流** | 把多个流串成一个 | `SequenceInputStream` |

### 装饰器（Filter 流）的本质

```java
protected FilterInputStream(InputStream in)
protected FilterOutputStream(OutputStream out)
```

- 构造函数是 **`protected`** → **只有 Filter 流的子类可以创建 Filter 流**，每一种子类实现一个特殊操作。
- 委托实现（以 `skip` 为例）：

```java
public long skip(long n) throws IOException {
  in.skip(n);
}
```

`FilterInputStream` 中继承/覆盖超类的方法：

```java
public int     read() throws IOException
public int     read(byte[] data) throws IOException
public int     read(byte[] data, int offset, int length) throws IOException
public long    skip(long n) throws IOException
public int     available() throws IOException
public void    close() throws IOException
public void    mark(int readlimit)
public void    reset() throws IOException
public boolean markSupported()
```

`FilterOutputStream` 中继承/覆盖超类的方法：

```java
public void write(int b) throws IOException
public void write(byte[] data) throws IOException
public void write(byte[] data, int offset, int length) throws IOException
public void flush() throws IOException
public void close() throws IOException
```

> [!info] 建议复习原书图表
> 语料未提供类继承关系图。复习时建议自己画一遍 `InputStream` / `OutputStream` 两棵继承树，把"节点流 vs 装饰器"标成两种颜色。

> [!question] 复习自问
> 为什么说 Filter 流是装饰器而不是"普通子类"？——因为它**持有一个同类型的流对象**（构造参数 `in`/`out`）并把方法**委托**给它，从而可以在**不改变上层调用方式**的前提下叠加能力，且可以**任意嵌套**（如 `new BufferedInputStream(new FileInputStream(f))`）。

### 装饰器的三层典型嵌套

```java
// 裸节点流（每次 read 都是一次系统调用）
InputStream raw = new FileInputStream("data.bin");
// 加缓冲（一次读一大块，支持 mark/reset）
InputStream buffered = new BufferedInputStream(raw, 8192);
// 加回推能力（unread）
PushbackInputStream pushback = new PushbackInputStream(buffered, 16);
```

压缩方向同理（见第 10 章）：

```java
OutputStream out = new GZIPOutputStream(new BufferedOutputStream(new FileOutputStream("a.gz")));
```

---

## 第 4 章 文件流

### 4.1 读取文件

`FileInputStream` 是 `InputStream` 的子类，拥有 `read()`、`available()` 等大部分方法。

```java
public FileInputStream(String fileName) throws FileNotFoundException
public FileInputStream(File file) throws FileNotFoundException
public FileInputStream(FileDescriptor fdObj)
```

```java
try {
  FileInputStream fis = new FileInputStream("README.TXT");
  for (int n = fis.read(); n != -1; n = fis.read()) {
    System.out.write(n);
  }
} catch (IOException ex) {
  System.err.println(ex);
}
```

- ① 通过上述构造函数创建的 `FileInputStream`，会从**当前工作目录**（`System.getProperty("user.dir")`，即运行 Java 的目录）查找文件。可以传递以工作目录为依据的**绝对路径**（`/aaa/a`）或**相对路径**（`aaa/a`）。

**用 `File` 对象创建多层目录文件的小技巧**：

```java
File root  = new File("/");
File dir   = new File(root, "etc");
File child = new File(dir, "hosts");
```

> [!warning] 跨平台注意
> `"/"` 在非 Linux 上可能不适用，应改为：

```java
File[] roots = File.listRoots();
File dir     = new File(roots[0], "etc");
File child   = new File(dir, "hosts");
FileInputStream fis = new FileInputStream(child);
```

- 当读取的文件**不存在**时，构造函数抛出 `FileNotFoundException`。
- 当一个 **applet** 试图创建 `FileInputStream` 时，会抛出**运行时异常 `SecurityException`**。
- **对同一个文件可以有多个 `FileInputStream`**。

#### FileDescriptor

`FileInputStream` 有一个在其父类 `InputStream` 中**未声明**的方法：

```java
public final FileDescriptor getFD() throws IOException
```

```java
public final class FileDescriptor extends Object
```

- 该类实例用作与**基础机器有关的某种结构的不透明句柄**，该结构表示**开放文件、开放套接字或者字节的另一个源或接收者**。
- 一般通过 `FileInputStream` / `FileOutputStream` 的 `getFD()` 获取。

`FileDescriptor` 的方法：

```java
// 测试此文件描述符对象是否有效
public native boolean valid()

/*
 用于强制将系统缓存写入底层硬件。sync 只影响此 FileDescriptor 的缓冲区下游。
 如果正通过应用程序（例如通过一个 BufferedOutputStream 对象）实现内存缓冲，
 那么必须在数据受 sync 影响之前将这些缓冲区刷新，并转到 FileDescriptor 中
 （例如通过调用 OutputStream.flush）。
*/
public native void sync() throws SyncFailedException
```

> [!warning] 易错点
> `sync()` **只保证"该 FileDescriptor 下游"的落盘**。如果上面还套了 `BufferedOutputStream`，**必须先 `flush()`**，否则数据仍留在应用缓冲区里。

### 4.2 Writing Files（原文标题为英文）

`java.io.FileOutputStream` 是 `java.io.OutputStream` 的子类，拥有 `write()`、`flush()`、`close()` 等通用方法。

```java
public FileOutputStream(String filename) throws IOException
public FileOutputStream(File file) throws IOException
public FileOutputStream(FileDescriptor fd)
```

- 如果文件**不存在**，构造函数就会**创建它**；
- 如果文件**已存在**，文件中的内容会被**覆盖**。
- 追加模式：

```java
public FileOutputStream(String name, boolean append) throws IOException
```

- Java 都在**当前工作目录**（`System.getProperty("user.dir")`）查找文件；要写到别处需使用全路径或相对路径。

---

## 第 6 章 Filter 流

### 6.1 Filter 流

- `FilterInputStream` 和 `FilterOutputStream` 是 `InputStream` 和 `OutputStream` 的子类，用于**修改和操作一个已存在的流对象**。
- 构造函数为 `protected` → 只有其子类可以创建（见上文"归纳：装饰器"）。

### 6.3 Buffered Stream（缓冲流）

- `BufferedInputStream` 把数据读入一个缓存（**内部的字节数组**）；读取时是从缓存移除数据，**缓存读完后缓存被重新填充**。
- `BufferedOutputStream` 在内部字节数组中先存储数据，**缓存满后刷新**，把数据写入指定流。

```java
public BufferedInputStream(InputStream in)
public BufferedInputStream(InputStream in, int size)
public BufferedOutputStream(OutputStream out)
public BufferedOutputStream(OutputStream out, int size)
```

> [!warning] 使用 `BufferedOutputStream` 时最后**必须刷新流**

```java
while (true) {
      int datum = bin.read();
      if (datum == -1) break;
      bout.write(datum);
}
bout.flush();
```

#### BufferedInputStream 的内部字段（protected，子类可继承访问）

| 字段 | 含义 |
| --- | --- |
| `protected byte[] buf` | 缓存 |
| `protected int count` | 缓冲区中**有效字节的大小**，比缓冲区中最后一个有效字节的索引大 1 |
| `protected int pos` | 缓冲区**当前位置**，即将从 `buf` 中读取的下一个字符的索引 |
| `protected int markpos` | 最后一次调用 `mark` 方法时 `pos` 字段的值 |
| `protected int marklimit` | 调用 `mark` 后，在后续调用 `reset` 失败之前所允许的**最大提前读取量** |

- **标记失效规则**：只要 `pos` 与 `markpos` 之差超过 `marklimit`，就可以**通过将 `markpos` 设置为 -1 来删除该标记**。
- `BufferedInputStream` **只是覆盖或继承了 `InputStream` 的方法，没有添加任何新方法**；**支持 `mark` 和 `reset`**。
- `BufferedOutputStream` **只是覆盖或继承了 `OutputStream` 方法，没有添加任何新方法**。

### 6.4 PushbackInputStream

- 继承 `FilterInputStream`，提供**将数据插入到输入流前端**的能力：

```java
PushbackInputStream in = new PushbackInputStream(System.in, 5);
in.unread(0);
in.unread(1);
in.unread(2);
System.out.println(in.read());   // 2
System.out.println(in.read());   // 1
System.out.println(in.read());   // 0
```

> [!note] 输出顺序
> `unread` 是**后进先出**（栈式）回推，所以读出顺序是 **2、1、0**。

- **默认缓存只有 1 字节**，即 `unread` 只能传入 1 字节参数，否则抛异常；可通过构造函数改变缓存大小：

```java
public PushbackInputStream(InputStream in)
public PushbackInputStream(InputStream in, int size)
```

- ⚠️ **`PushbackInputStream` 的 `markSupported()` 返回 `false`**，即**不支持 `mark` 和 `reset`**。
- **这个类的意义在于回滚已经读取的内容**：

```java
int readNumber(PushbackInputStream is) {
  int ch = -1;
  while ((ch = is.read()) >= 0 && isNumber(ch));
  if (ch >= 0)
    // 读取多了一个字符，需要将这个 ch 塞回流中，让其它程序正确地读取
    is.unread(ch);
}
```

这样在调用 `readNumber` 后再 `read` 就是刚才被 `unread` 的字符。

---

## 第 7 章 PrintStream 与格式化

### 7.1 Print Vs Write

- 使用 `PrintStream` 而不是 `OutputStream` 的一个原因是可以使用 `print()` 和 `println()` 方法：这些方法把传入的参数**转换为一个 String**，然后把 String **转换为特定编码的字节**再写入指定流。`PrintStream` **继承自 `FilterOutputStream`**。

**对比：write 写的是纯二进制**

```java
FileOutputStream out = new FileOutputStream("numbers.dat");
for (int i = 0; i <= 127; i++) out.write(i);
```

- 文件 `numbers.dat` 包含 **128 字节**：第一个字节为 0，第二个为 1，以此类推。
- 它是**纯二进制数据**；用编辑器打开时其中一些会被解释为 ASCII 字符，但那只是**偶然的**——它们仅仅是字节，大部分不可打印。

```java
PrintStream out = new PrintStream(new FileOutputStream("numbers.dat"));
for (int i = 0; i <= 127; i++) out.print(i);
```

- `PrintStream` **不会**写入纯二进制数据；它把每个 int 转换为**等价的 ASCII 字符串**再写入。例如遇到 `int 20` 时，它**不是写入 byte 20，而是先写字符 `2` 再写字符 `0`**。

#### print / println 的重载

```java
public void print(boolean b)
public void print(char c)
public void print(int i)
public void print(long l)
public void print(float f)
public void print(double d)
public void print(char[] s)
public void print(String s)
public void print(Object o)
```

- 内部实现：对于**基本类型**用 `String.valueOf()` 转换；对于 **Object 类型**调用其 `toString()`。

#### 换行符与自动刷新

- `println()` 会在字符后加入行分隔符，**不同 OS 不同**：

| OS | 换行符 |
| --- | --- |
| unix | `\n` |
| mac | `\r` |
| windows | `\r\n` |

- 通过 `System.getProperty("line.separator")` 可以得到 OS 使用的换行符。

> [!warning] HTTP 场景易错点
> 对于 **HTTP 请求，报头后面需要加 `\r\n`**，这里**不是指换行符**——`\r\n` 是**固定的**，对任何 OS 都必须这样。因此要用 **`out.print("\r\n")`** 而**不能用 `out.println()`**（后者在不同 OS 上可能打印不同的换行符）。

- 如果 `PrintStream` 构造函数的**第二个参数为 `true`**，表示可以**自动刷新缓冲区**。刷新条件是每次调用 `println()`、`print("\n")`、`print("\r\n")`。
  - ⚠️ **调用 `print("\r")` 不会让缓冲区自动刷新。**

#### PrintStream 的异常处理

- **所有的 `PrintStream` 类型都不需要 try-finally 关闭流，也不需要 try-catch 捕获异常**。
- 原因：当遇到 IO 异常时，`PrintStream` 内部把一个标志位置为 `true`，然后用 **`checkError()`** 检查：

```java
public boolean checkError()
```

- 子类中可以使用：

```java
protected void setError()    // 将流的错误状态置为 true
protected void clearError()  // 清理错误状态
```

> [!warning] 易错点
> 当错误状态被设置为 `true` 时，**所有的写入操作都将静默地失败**。

### 7.4 printf()

```java
public PrintStream printf(String format, Object... args)
```

```java
System.out.printf("There are %f centimeters in %f inches.", 2.54 * inches, inches);
```

- 如果格式化参数 `format` 比后面的 `args` **多** → 运行时错误 **`MissingFormatArgumentException`**；
- 如果 `args` 比 `format` **多** → **忽略多余的 args**。

**常用转换符**：

| 转换符 | 含义 |
| --- | --- |
| `%f` | 格式化为浮点小数 |
| `%d` | 格式化为整数 |
| `%x` | 十六进制数（**字母小写**） |
| `%X` | 十六进制数（**字母大写**） |

> [!warning] 类型错误
> 对 `double` 类型参数使用 `%x`，会抛出运行时异常 **`IllegalFormatConversionException`**。

**精度与宽度**：

```java
System.out.printf("There are %.3f centimeters in %.2f feet.", 2.54 * feet, feet);
// %.3f：小数点后保留 3 位（四舍五入）

System.out.printf("%11.3f", -2234.54);
// %11.3f：总共保留 11 个字符（含小数位、小数点、整数位、正负号）
// -2234.54 格式化为 -2234.540 共 9 位，因此前面补两个空格：
//   -2234.540
```

### 7.5 Formatter

```java
public PrintStream format(String format, Object... args)
```

- `format()` 与 `printf()` **功能一样**。
- 为什么有两个方法？因为 **`format()` 方法使用 `java.util.Formatter` 实现**（原文笔误 `java.uitl.Formatter`）。
- `Formatter` 类不仅能把格式化字符串输出到控制台，也可以写入**一个 String、文件、输出流**——把需要写入的对象传入 `Formatter` 的构造函数即可：

```java
Formatter formatter = new Formatter("angles.txt");
formatter.format("%5.1f %5.1f %5.1f\n", degrees, radians, grads);
// 格式化字符串会写入文件
```

#### Formatter 的构造函数

```java
/*
 如果当前工作目录没有该文件，尝试创建，如果创建失败，抛出 FileNotFoundException。
 如果文件存在，则其中内容被覆盖。
*/
public Formatter(String fileName) throws FileNotFoundException
public Formatter(File file) throws FileNotFoundException

/*
 Appendable 接口表示字符可以 append 的情况。StringBuffer 和 StringBuilder 都继承该接口。
*/
public Formatter(Appendable out)
public Formatter(PrintStream out)
public Formatter(OutputStream out)

/*
 对于默认构造函数，可以使用 out() 方法把格式化的字符串写入一个 Appendable：
     Formatter formatter = new Formatter();
     formatter.format("%5.1f %5.1f %5.1f\n", degrees, radians, grads);
     Appendable a = formatter.out();
 更一般的做法是使用 formatter.toString()
*/
public Formatter()
public Appendable out() throws FormatterClosedException
```

#### 字符集与本地化

- 当不是向控制台或 String 写入格式化数据时，大部分都需要指定字符集：

```java
public Formatter(String fileName, String characterSet) throws FileNotFoundException
public Formatter(File file, String characterSet) throws FileNotFoundException
public Formatter(OutputStream out, String characterSet)
```

- **字符集和本地化不一样**：本地化是指一些书写的习惯，比如在法国 `0.1` 经常表示为 `0,1`。`Formatter` 也支持本地化：

```java
public Formatter(String fileName, String characterSet, Locale locale) throws FileNotFoundException
public Formatter(File file, String characterSet, Locale locale) throws FileNotFoundException
public Formatter(OutputStream out, String characterSet, Locale locale)
public Formatter(Appendable out, Locale locale)
public Formatter(Locale locale)   // 用于向字符串写入时本地化
```

- 写入时改变本地化：

```java
public Formatter format(Locale locale, String format, Object... args)
```

- 和 `PrintStream` 一样，**`Formatter` 也不需要关闭**，它使用下面方法检查是否出现 IO 错误：

```java
public IOException ioException()
```

---

## 第 9 章 内存中的流

### 9.1 SequenceInputStream

- 使用一个特定的顺序**连接多个输入流**，顺序读取每个流的所有字节。**继承自 `InputStream`**（不是 Filter 流）。

```java
public class SequenceInputStream extends InputStream
public SequenceInputStream(Enumeration e)
public SequenceInputStream(InputStream in1, InputStream in2)
```

- 第一个构造函数中的 `Enumeration` 里面**必须都是输入流**，否则当读取到非输入流时抛出 **`ClassCastException`**。
- 第二个构造函数先读取 `in1`，再读取 `in2`；`in1` 和 `in2` **也可以是 `SequenceInputStream`**（可嵌套拼接）。

```java
public static void main(String[] args) throws IOException {
    Vector theStreams = new Vector();
    for (int i = 0; i < args.length; i++) {
       FileInputStream fin = new FileInputStream(args[i]);
       theStreams.addElement(fin);
    }
    InputStream in = new SequenceInputStream(theStreams.elements());
    for (int i = in.read(); i != -1; i = in.read()) {
      System.out.write(i);
    }
}
```

### 9.2 ByteArray 流

#### ByteArrayInputStream

```java
public class ByteArrayInputStream extends InputStream
public ByteArrayInputStream(byte[] buffer)
public ByteArrayInputStream(byte[] buffer, int offset, int length)
```

- 使用 `InputStream` 的方法**从字节数组中读取数据**；实现了 `read()`、`available()`、`close()`、`mark()`、`reset()`，**支持 `mark()` 方法**。

#### ByteArrayOutputStream

```java
public class ByteArrayOutputStream extends OutputStream
public ByteArrayOutputStream()
public ByteArrayOutputStream(int size)
```

- 使用 `OutputStream` 的方法**向字节数组写入数据**。
- **无参构造方法默认使用 32 字节**在内部创建一个缓冲数组。无论哪个构造方法，**缓冲数组在数据过多时都会自动扩充**。

| 方法 | 说明 |
| --- | --- |
| `public byte[] toByteArray()` | 返回写入的字节数组 |
| `public String toString()` | 把写入的字节转换成 String（**平台默认字符集**） |
| `public String toString(String encoding) throws UnsupportedEncodingException` | 用**指定字符集**转换 |
| `public void writeTo(OutputStream out) throws IOException` | 把内部缓冲区字节数组**快速写入其他的流** |

> [!note]
> 前文 2.3 已提到：`ByteArrayOutputStream` **不需要关闭**，其 `close()` 实现为空。

### 9.3 PipedStream 用于线程间通信

```java
public class PipedInputStream  extends InputStream
public class PipedOutputStream extends OutputStream
```

- 提供一个简便的方式**将一个线程中的数据移动到另一个线程中**。

```java
public PipedInputStream()
public PipedInputStream(PipedOutputStream source) throws IOException

public PipedOutputStream(PipedInputStream sink) throws IOException
public PipedOutputStream()
```

**三种配对构造方式**：

```java
// A
PipedOutputStream pout = new PipedOutputStream();
PipedInputStream  pin  = new PipedInputStream(pout);

// B
PipedInputStream  pin  = new PipedInputStream();
PipedOutputStream pout = new PipedOutputStream(pin);

// C
PipedInputStream  pin  = new PipedInputStream();
PipedOutputStream pout = new PipedOutputStream();
pin.connect(pout);
```

> [!note] 实践要点
> 这两行代码**可能位于不同的方法或者不同的类中**，必须有某种机制把 `pout` 引用传递给 `pin` 所在类；或者把它们在一个线程中先构造好，再分别传递到不同的线程。

- 它们都实现通用方法 `read()`、`write()`、`flush()`、`close()`、`available()`。
- ⚠️ **`PipedInputStream` 不支持 `mark()`** —— 可以将其包装在 `BufferedInputStream` 中就可以支持 `mark()`。

#### PipedInputStream 的内部实现

| 成员 | 说明 |
| --- | --- |
| `protected static final int PIPE_SIZE` | buffer 的大小，**不会自动增长** |
| `protected byte[] buffer` | 内部缓存，用 `PIPE_SIZE` 初始化 |
| `protected void receive(int b) throws IOException` | 当客户端调用 `PipedOutputStream.write()` 写入字节时，`write()` 会调用其关联的 `PipedInputStream` 的 `receive()`，把数据存到 `buffer` 中 |
| `protected int in` | 调用 `receive()` 时，向 buffer 写数据的起始位置 |
| `protected int out` | 从 buffer 读取数据时的起始位置 |

**生产者 / 消费者示例**：

```java
public class Producer extends Thread {
    private PipedOutputStream pos;
    public Producer(PipedOutputStream pos) { this.pos = pos; }
    @Override
    public void run() {
        super.run();
        try {
            pos.write("Hello".getBytes());
        } catch (IOException e) { e.printStackTrace(); }
    }
}

public class Consumer extends Thread {
    private PipedInputStream pis;
    public Consumer(PipedInputStream pis) { this.pis = pis; }
    @Override
    public void run() {
        super.run();
        byte[] b = new byte[100];
        try {
            int len = pis.read(b);
            System.out.println(new String(b, 0, len));
            pis.close();
        } catch (IOException e) { e.printStackTrace(); }
    }
}

public class PipedStreamTest {
    public static void main(String[] args) {
        PipedOutputStream pos = new PipedOutputStream();
        PipedInputStream pis = new PipedInputStream();
        try {
            pos.connect(pis);           // 连接管道
            new Producer(pos).start();  // 启动线程
            new Consumer(pis).start();  // 启动线程
        } catch (IOException e) { e.printStackTrace(); }
    }
}
```

---

## 第 10 章 压缩流

> [!note]
> 这些流都在 **`java.util.zip`** 包中，可以用于读写 **jar 文件**或展示 **PNG 图片**（PNG 格式本身是压缩后的）。

### 10.1 压缩和解压

- `java.util.zip.Deflater` 和 `java.util.zip.Inflater` 为其他所有类提供压缩和解压服务。
- 这两个类支持多种格式，如 **zlib、deflate、gzip**，这些格式都**基于 LZ77 算法**。

#### 10.1.1 压缩数据（9 个步骤）

1. 创建一个 `Deflater` 对象
2. 选择压缩策略（可选）
3. 设置压缩级别（可选）
4. 预置字典（可选）
5. 设置输入
6. 循环压缩数据直到 `needsInput()` 返回 `true`
7. 如果还有数据，返回到步骤 5 提供额外的需要压缩数据，否则到下一步
8. 完成压缩
9. 如果有更多的流数据需要被压缩，重置 `Deflater` 对象

##### 10.1.1.1 创建 Deflater 对象

```java
public Deflater(int level, boolean useGzip)
public Deflater(int level)
public Deflater()
```

- `level` 是 **0-9**，9 表示最大压缩率。越大的压缩率意味着**更少的输出和更长的压缩时间**。

| 常量 | 值 | 说明 |
| --- | --- | --- |
| `Deflater.NO_COMPRESSION` | `0` | **如果需要把已压缩数据（GIF、JPEG、PNG 等图片）再次压缩进 archive，使用此项**——因为它们已有自身的压缩算法，再次压缩可能反而使文件增大 |
| `Deflater.BEST_SPEED` | `1` | 最快 |
| `Deflater.BEST_COMPRESSION` | `9` | 最高压缩率 |
| `Deflater.DEFAULT_COMPRESSION` | `-1` | 默认压缩率 |

- 如果 `useGzip` 为 `true`，表示使用 **gzip** 压缩格式，否则使用 **zlib** 压缩格式。这两个格式本质上一致，**除了 zlib 需要一些额外的头和校验信息**。

##### 10.1.1.2 选择策略

```java
Deflater.FILTERED
Deflater.HUFFMAN_ONLY
Deflater.DEFAULT_STRATEGY
```

```java
public void setStrategy(int strategy)
```

> [!warning]
> 如果使用一个无法识别的策略名称作为参数，该方法抛出 **`IllegalArgumentException`**。不设置则使用默认策略。

##### 10.1.1.3 设置压缩级别

```java
public void setLevel(int level)
```

##### 10.1.1.4 设置字典

```java
public void setDictionary(byte[] data)
public void setDictionary(byte[] data, int offset, int length)
```

##### 10.1.1.5 设置输入数据

```java
public void setInput(byte[] input)
public void setInput(byte[] input, int offset, int length)
```

##### 10.1.1.6 重复压缩数据直到 needsInput() 返回 true

```java
public int deflate(byte[] output)
public int deflate(byte[] output, int offset, int length)
```

- 参数存储压缩后的数据，**返回值表示实际写入的压缩后数据为多少**。
- 如果 `deflate()` 返回 **0**，那么调用 `needsInput()` 查看是否有更多未压缩的数据需要被压缩；如果有，需要重新调用 `setInput()` 填充未压缩数据缓存，之后继续重复压缩。

##### 10.1.1.7 完成压缩

- 当 input 数据耗尽，调用 `finish()` 表示再不会有输入数据需要进行压缩。
- `public boolean finished()` 返回 `true` 当到达了压缩数据的尾部——即**所有在 input 缓存中的数据被压缩时**返回 `true`。
- 调用 `finish()` 后，**再循环调用 `deflate()` 直到 `finished()` 返回 `true`**。

##### 10.1.1.8 重置压缩器

```java
public void reset()   // 重置压缩器
public void end()     // 丢弃未压缩数据，释放资源
```

##### 10.1.1.9 完整例子：DirectDeflater

```java
public class DirectDeflater {
  public final static String DEFLATE_SUFFIX = ".dfl";
  public static void main(String[] args) throws IOException {
    Deflater def = new Deflater();
    byte[] input = new byte[1024];
    byte[] output = new byte[1024];
    for (int i = 0; i < args.length; i++) {
        FileInputStream fin = new FileInputStream(args[i]);
        FileOutputStream fout = new FileOutputStream(args[i] + DEFLATE_SUFFIX);
        while (true) {
          int numRead = fin.read(input);
          if (numRead == -1) {          // end of stream
            def.finish();               // Deflate any data that remains in the input buffer.
            while (!def.finished()) {
              int numCompressedBytes = def.deflate(output, 0, output.length);
              if (numCompressedBytes > 0) {
                fout.write(output, 0, numCompressedBytes);
              }
            }
            break;
          } else {                      // Deflate the input.
            def.setInput(input, 0, numRead);
            while (!def.needsInput()) {
              int numCompressedBytes = def.deflate(output, 0, output.length);
              if (numCompressedBytes > 0) {
                fout.write(output, 0, numCompressedBytes);
              }
            }
          }
        }
        fin.close();
        fout.flush();
        fout.close();
        def.reset();
    }
  }
}
```

##### 10.1.1.10 检查 Deflater 的状态

```java
public int getAdler()      // 返回未压缩数据的 ADLER-32 值
public int getTotalIn()    // 返回到目前为止输入未压缩字节的总数（即传递给 setInput() 的未压缩数据）
public int getTotalOut()   // 返回到目前为止输出压缩字节的总数
```

#### 10.1.2 解压数据（7 个步骤）

`Inflater` 包含方法用于解压 **zip、gzip、zlib** 格式的数据块；这些数据可能是用 `Deflater` 生成的，也可能是其他程序如 **winzip** 生成的。

1. 创建一个 `Inflater` 对象
2. 用待解压数据作为参数，调用 `setInput`
3. 调用 `needsDictionary()` 决定是否需要一个字典
4. 如果需要，调用 `getAdler()` 获取一个 Adler-32 校验字典，然后调用 `setDictionary()` 设置字典数据
5. 重复调用 `inflate()` 解压数据直到 `inflate()` 返回 0
6. 如果 `needsInput()` 返回 `true`，转至第 2 步
7. `finished()` 方法返回 `true`；如果需要解压更多数据，`reset()` 这个 `Inflater` 对象

##### 10.1.2.1 创建 Inflater

```java
public Inflater(boolean zipped)   // true：待解压数据是 zip 或 gzip 格式；否则认为是 zlib 格式
public Inflater()
```

##### 10.1.2.2 ~ 10.1.2.6

```java
public void setInput(byte[] input)
public void setInput(byte[] input, int offset, int length)

public boolean needsDictionary()          // 返回 true 表示需要字典
public int getAdler()                     // 获取需要的字典的校验和大小

public void setDictionary(byte[] dictionary)
public void setDictionary(byte[] dictionary, int offset, int length)

public int inflate(byte[] output) throws DataFormatException
public int inflate(byte[] output, int offset, int length) throws DataFormatException

public boolean finished()
public boolean needsInput()               // 输入缓冲区中有没有剩余数据，有则返回 true
public void reset()                       // 用同一个 Inflater 解压更多数据
public void end()                         // 关闭解压缩器并放弃所有未处理的输入
```

- `inflate()` 的参数用于存储解压后数据，**返回值表示实际写入的解压后数据为多少**。
- 如果返回 **0**，调用 `needsInput()` 判断输入缓冲区中是否有剩余数据，然后继续调用 `inflate()` 重复解压。
- 如果已到达压缩数据流的结尾，则 `finished()` 返回 `true`。
- ⚠️ **`inflate()` 遇到无效的数据会抛出 `DataFormatException`。**

##### 10.1.2.7 完整例子：DirectInflater

```java
public class DirectInflater {
  public static void main(String[] args) {
    Inflater inf = new Inflater();
    byte[] input = new byte[1024];
    byte[] output = new byte[1024];
    for (int i = 0; i < args.length; i++) {
      try {
        if (!args[i].endsWith(DirectDeflater.DEFLATE_SUFFIX)) {
          System.err.println(args[i] + " does not look like a deflated file");
          continue;
        }
        FileInputStream fin = new FileInputStream(args[i]);
        FileOutputStream fout = new FileOutputStream(
          args[i].substring(0, args[i].length() - DirectDeflater.DEFLATE_SUFFIX.length()));
        while (true) {
          int numRead = fin.read(input);
          if (numRead != -1) {
            inf.setInput(input, 0, numRead);
          }
          int numDecompressed = 0;
          while ((numDecompressed = inf.inflate(output, 0, output.length)) != 0) {
            fout.write(output, 0, numDecompressed);
          }
          // At this point inflate() has returned 0. Let's find out why.
          if (inf.finished()) {                 // all done
            break;
          } else if (inf.needsDictionary()) {   // We don't handle dictionaries.
            System.err.println("Dictionary required! bailing...");
            break;
          } else if (inf.needsInput()) {
            continue;
          }
        }
        fin.close();
        fout.flush();
        fout.close();
        inf.reset();
      } catch (IOException ex) {
        System.err.println(ex);
      } catch (DataFormatException ex) {
        System.err.println(args[i] + " appears to be corrupt");
        System.err.println(ex);
      }
    }
  }
}
```

### 10.2 压缩和解压流

> [!note] 为什么要流式封装
> `Inflater` 和 `Deflater` 是**底层的**，需要先使用流读取 byte 数据，再把数据传送给这两个对象进行压缩/解压。如果能使用流式对象**直接读取并同时压缩或解压**就很方便——`java.util.zip.DeflaterOutputStream` 和 `java.util.zip.InflaterInputStream` 就拥有这样的功能；而 `GZIPInputStream` 和 `GZIPOutputStream` 做同样的事情，**除了只支持 gzip 格式**。

#### 10.2.1 DeflaterOutputStream

```java
public class DeflaterOutputStream extends FilterOutputStream
```

- 它是一个 **filter 流**，在写入指定流之前压缩数据。
- 两个 `protected` 域：`protected Deflater def` 与 `protected byte[] buf`——`def` 用于压缩数据，**压缩后的数据存储在 `buf` 中**。

```java
public DeflaterOutputStream(OutputStream out, Deflater def, int bufferLength)  // buf 默认 512
public DeflaterOutputStream(OutputStream out, Deflater def)
public DeflaterOutputStream(OutputStream out)
```

| 方法 | 说明 |
| --- | --- |
| `finish()` | 结束向指定流中写入压缩数据，**但不关闭指定流** |
| `close()` | 结束向指定流中写入压缩数据，**并且关闭指定流** |

```java
public class FileDeflater {
  public final static String DEFLATE_SUFFIX = ".dfl";
  public static void main(String[] args) {
    for (int i = 0; i < args.length; i++) {
      try {
        FileInputStream fin = new FileInputStream(args[i]);
        FileOutputStream fout = new FileOutputStream(args[i] + DEFLATE_SUFFIX);
        DeflaterOutputStream dos = new DeflaterOutputStream(fout);
        for (int c = fin.read(); c != -1; c = fin.read()) {
            dos.write(c);
        }
        dos.close();
        fin.close();
      } catch (IOException ex) {
        System.err.println(ex);
      }
    }
  }
}
```

> [!tip] 权衡
> 这段代码比之前的 `Deflater` 代码简单，尽管做同样的事情。但**直接使用 `Deflater` 可以更好地控制压缩策略、算法、压缩率等属性**；想让 `DeflaterOutputStream` 也拥有这样的控制能力，使用它的三参构造函数 `DeflaterOutputStream(OutputStream out, Deflater def, int bufferLength)`。

#### 10.2.2 InflaterInputStream（原文标题误写为 InflateInputStream）

```java
public class InflaterInputStream extends FilterInputStream
```

- 从指定流中读入数据并解压。
- 三个 `protected` 域：`Inflater inf`、`byte[] buf`、`int len`——用 `inf` 解压数据，解压后的数据存储在 `buf` 中，`len` 表示 `buf` 中存储的解压数据大小。

```java
public InflaterInputStream(InputStream in, Inflater inf, int bufferLength)
public InflaterInputStream(InputStream in, Inflater inf)
public InflaterInputStream(InputStream in)
```

```java
public int  read() throws IOException
public int  read(byte[] data, int offset, int length) throws IOException
public long skip(long n) throws IOException
```

> [!warning] 易错点
> 这些方法的**返回值计算的是读取的"未压缩"的数据大小，而不是压缩后数据大小**。
> 当压缩数据格式不正确时，`read` 会抛出 **`ZipException`** 异常。

```java
public class FileInflater {
  public static void main(String[] args) {
    for (int i = 0; i < args.length; i++) {
      if (args[i].toLowerCase().endsWith(FileDeflater.DEFLATE_SUFFIX)) {
        try {
          FileInputStream fin = new FileInputStream(args[i]);
          InflaterInputStream iis = new InflaterInputStream(fin);
          FileOutputStream fout = new FileOutputStream(args[i].substring(0, args[i].length() - 4));
          for (int c = iis.read(); c != -1; c = iis.read()) {
            fout.write(c);
          }
          fout.close();
        } catch (IOException ex) {
          System.err.println(ex);
        }
      } else {
        System.err.println(args[i] + " does not appear to be a deflated file.");
      }
    }
  }
}
```

#### 10.2.3 GZIPOutputStream

```java
public class GZIPOutputStream extends DeflaterOutputStream

public GZIPOutputStream(OutputStream out) throws IOException            // 默认缓存 512 字节
public GZIPOutputStream(OutputStream out, int size) throws IOException

public void finish() throws IOException   // 将压缩数据写入输出流，无需关闭底层流
public void close()  throws IOException   // 将压缩数据写入输出流，关闭底层流
```

```java
public class GZipper {
  public final static String GZIP_SUFFIX = ".gz";
  public static void main(String[] args) {
    for (int i = 0; i < args.length; i++) {
      try {
        InputStream fin = new FileInputStream(args[i]);
        OutputStream fout = new FileOutputStream(args[i] + GZIP_SUFFIX);
        GZIPOutputStream gzout = new GZIPOutputStream(fout);
        for (int c = fin.read(); c != -1; c = fin.read()) {
          gzout.write(c);
        }
        gzout.close();
      } catch (IOException ex) {
        System.err.println(ex);
      }
    }
  }
}
```

#### 10.2.4 GZIPInputStream

```java
public class GZIPInputStream extends InflaterInputStream

public GZIPInputStream(InputStream in) throws IOException
public GZIPInputStream(InputStream in, int bufferLength) throws IOException

public int read(byte[] data, int offset, int length) throws IOException
public void close() throws IOException
```

> [!warning]
> **`mark()` 和 `reset()` 不支持。**

```java
public class GUnzipper {
  public static void main(String[] args) {
    for (int i = 0; i < args.length; i++) {
      if (args[i].toLowerCase().endsWith(GZipper.GZIP_SUFFIX)) {
        try {
          FileInputStream fin = new FileInputStream(args[i]);
          GZIPInputStream gzin = new GZIPInputStream(fin);
          FileOutputStream fout = new FileOutputStream(args[i].substring(0, args[i].length() - 3));
          for (int c = gzin.read(); c != -1; c = gzin.read()) {
            fout.write(c);
          }
          fout.close();
        } catch (IOException ex) { System.err.println(ex); }
      } else {
        System.err.println(args[i] + " does not appear to be a gzipped file.");
      }
    }
  }
}
```

### 10.3 Zip 文件

- **Gzip 和 deflate 都是压缩格式**，而 **Zip 不仅是压缩格式也是归档格式**——意味着一个 ZIP 文件可以包含**多个**未压缩文件，并且有这些文件的**名称、权限、创建修改时间**等信息。
- `java.util.zip.ZipFile` 代表一个 ZIP 格式的文件；`java.util.zip.ZipEntry` 代表存储在一个归档中的单独文件。

```java
public class ZipFile  extends Object implements ZipConstants
public class ZipEntry extends Object implements ZipConstants
```

- `ZipConstants` 是一个**包访问权限**的接口，定义一些在 zip 文件中包含特殊信息的位置。

```java
public ZipFile(String filename) throws ZipException, IOException
public ZipFile(File file) throws ZipException, IOException
public ZipFile(File file, int mode) throws IOException
```

- `mode` 可选择 **`ZipFile.OPEN_READ`** 和 **`ZipFile.OPEN_DELETE`**。

> [!warning] 原文笔误
> 原文写作「`ZipFile.DELETE` 表示在打开文件后和关闭文件前，文件被自动删除」——实际常量名是 **`ZipFile.OPEN_DELETE`**。效果：在打开文件后和关闭文件前文件被自动删除，**但在程序退出前仍然可以读取 zip 文件中的数据**。

- **`ZipException` 是 `IOException` 的子类**，表示 zip 文件不是有效的 zip 格式。
- 成功打开 zip 文件后，可通过 `public Enumeration entries()` 返回其中的文件列表，`Enumeration` 中包含的是 `ZipEntry`。（Java 5 起为 `Enumeration<? extends ZipEntry> entries()`）

```java
public class ZipLister {
  public static void main(String[] args) throws IOException {
    ZipFile zf = new ZipFile(args[0]);
    Enumeration e = zf.entries();
    while (e.hasMoreElements()) {
      System.out.println(e.nextElement());
    }
  }
}
```

- 获取单独的一个 `ZipEntry`：`public ZipEntry getEntry(String name)`，`name` 表示**文件路径 + 文件名称**：

```java
ZipEntry ze = zf.getEntry("java/io/ObjectInputValidation.class");
```

- 获取 `ZipEntry` 的内容：`public InputStream getInputStream(ZipEntry ze) throws IOException`

```java
public class Unzipper {
  public static void main(String[] args) throws IOException {
    ZipFile zf = new ZipFile(args[0]);
    Enumeration e = zf.entries();
    while (e.hasMoreElements()) {
      ZipEntry ze = (ZipEntry) e.nextElement();
      System.out.println("Unzipping " + ze.getName());
      if (ze.isDirectory()) {
        File f = new File(ze.getName());
        if (!f.exists()) {          // 原文写作 f.exstis()，无法编译
            f.mkdir();
            continue;
        }
      }
      FileOutputStream fout = new FileOutputStream(ze.getName());
      InputStream in = zf.getInputStream(ze);
      for (int c = in.read(); c != -1; c = in.read()) {
        fout.write(c);
      }
      in.close();
      fout.close();
    }
  }
}
```

#### 10.3.1 Zip Entries

```java
public ZipEntry(String name)     // name 表示 Entry 在归档 Zip 文件中的位置
public ZipEntry(ZipEntry e)      // 拷贝名称、注释、修改时间等信息，但不拷贝实际数据
```

> [!warning]
> `name` **不能为空**，否则抛出空指针异常；同时也需要**小于 65536 字节**。

| 方法 | 含义 |
| --- | --- |
| `public String getName()` | name 是 **path + filename** |
| `public long getTime()` | entry 被修改的时间 |
| `public long getSize()` | **解压后**文件实际大小 |
| `public long getCompressedSize()` | **压缩后**文件大小 |
| `public long getCrc()` | 是否包含 CRC 校验，**不包含返回 -1** |
| `public int getMethod()` | 文件是否被压缩：**-1 表示没有压缩，8 表示使用 deflation 格式压缩**，-1 表示未知格式压缩 |
| `public byte[] getExtra()` | 每个压缩项的额外数据 |
| `public String getComment()` | 注释 |
| `public boolean isDirectory()` | 是否为一个目录 |

- 上述方法也有对应的 `set` 方法，但**大多数情况让 `ZipEntry` 对象自动计算这些值即可**。

> [!question] 复习自问
> 原文对 `getMethod()` 的描述把 "-1" 同时说成"没有压缩"和"未知格式压缩"，**存在自相矛盾**（按惯例 `STORED=0`、`DEFLATED=8`，-1 表示未设置/未知）。此处照录原文并标注矛盾，实际使用请以 `ZipEntry.STORED` / `ZipEntry.DEFLATED` 常量判断。

#### 10.3.2 ZipOutputStream

```java
public class ZipOutputStream extends DeflaterOutputStream implements ZipConstants
```

- Java 支持两种 Zip 格式，**未压缩的**和**压缩的**，分别用 **`ZipOutputStream.STORED`** 和 **`ZipOutputStream.DEFLATED`** 表示。
- 压缩文件使用 `Deflater` 对象压缩；未压缩的文件**只是将源文件拷贝到归档中，不进行任何压缩**——这种格式适合一些**已经被压缩过的文件**（如 gif 等）。

**写入 ZipOutputStream 的 8 个步骤**：

```java
// ① 通过一个指定的流（一般为文件输出流）创建 ZipOutputStream
public ZipOutputStream(OutputStream out)

// ② 给 zip file 设置注释（可选）
public void setComment(String comment)
//  eg: zout.setComment("Archive created by Zipper 1.0");

// ③ 设置默认压缩率和方法（可选）
public void setMethod(int method)   // 不设置默认为 ZipOutputStream.DEFLATED
public void setLevel(int level)     // 默认为 Deflater.DEFAULT_COMPRESSION

// ④ 创建 ZipEntry 并加入归档文件
public void putNextEntry(ZipEntry ze) throws IOException

// ⑤ 将数据写入 ZipEntry
public void write(byte[] data, int offset, int length) throws IOException

// ⑥ 关闭 ZipEntry
public void closeEntry() throws IOException

// ⑦ 完成 ZipOutputStream（写入尾信息）
public void finish() throws IOException

// ⑧ 关闭 ZipOutputStream
public void close() throws IOException
```

要点：

- 每个 `ZipEntry` **在写入数据前必须打开**，在写入下一个 `ZipEntry` 前必须关闭；`putNextEntry()` 用于打开一个 `ZipEntry`。
- **如果上一个 `ZipEntry` 仍然打开，调用 `putNextEntry()` 后会自动关闭。**
- `closeEntry()` 一般不必显式调用——`putNextEntry()` 或 `ZipOutputStream` 结束会**自动关闭当前 `ZipEntry`**。
- 由于 Zip 文件包含**头信息和尾信息**，**`finish()` 用于写入尾信息**。调用 `finish()` 后不能再写入其他数据；已写入 `ZipOutputStream` 的数据会自动写入底层流，因此**调用 `finish()` 不意味着关闭底层流**。
- `close()` = 调用 `finish()` **并关闭底层流**。
- `setMethod()` 与 `setLevel()` 可以在 `ZipOutputStream` 结束前**任何时候重新调用**，为**之后的** `ZipEntry` 设定压缩方法与压缩率。

```java
public class Zipper {
  public static void main(String[] args) throws IOException {
    String outputFile = args[0];
    int level = 9;              // Default to maximum compression
    int start = 1;
    if (args[0].equals("-d")) {
      try {
        level = Integer.parseInt(args[1]);
        outputFile = args[2];
        start = 3;
      } catch (Exception ex) {
        System.out.println("Usage: java Zipper [-d level] name.zip file1 file2...");
        return;
      }
    }
    FileOutputStream fout = new FileOutputStream(outputFile);
    ZipOutputStream zout = new ZipOutputStream(fout);
    zout.setLevel(level);
    for (int i = start; i < args.length; i++) {
      ZipEntry ze = new ZipEntry(args[i]);
      FileInputStream fin = new FileInputStream(args[i]);
      try {
        System.out.println("Compressing " + args[i]);
        zout.putNextEntry(ze);
        for (int c = fin.read(); c != -1; c = fin.read()) {
          zout.write(c);
        }
      } finally {
        fin.close();
      }
    }
    zout.close();
  }
}
```

#### 10.3.3 ZipInputStream

```java
public ZipInputStream(InputStream in)

public ZipEntry getNextEntry() throws IOException          // 打开归档中的一个 ZipEntry
public int read(byte[] data, int offset, int length) throws IOException
public long skip(long n) throws IOException
public void closeEntry() throws IOException                // 可选
public void close() throws IOException
```

- `ZipInputStream` **根据 `ZipEntry` 在文件中的顺序读取它们**；没必要读取每一个 entry，可以打开后直接关闭，读取下一个直到找到需要的。
- ⚠️ **`ZipInputStream` 不支持 `mark` 和 `reset`。**
- 显式 `closeEntry()` 不是必须的——**当前 `ZipEntry` 会在调用 `getNextEntry()` 后隐式关闭**。
- 如同所有的 `FilterInputStream` 一样，**关闭 `ZipInputStream` 也意味着关闭底层的流**。

```java
public class Unzipper2 {
  public static void main(String[] args) throws IOException {
    for (int i = 0; i < args.length; i++) {
      FileInputStream fin = new FileInputStream(args[i]);
      ZipInputStream zin = new ZipInputStream(fin);
      ZipEntry ze = null;
      while ((ze = zin.getNextEntry()) != null) {
        System.out.println("Unzipping " + ze.getName());
        FileOutputStream fout = new FileOutputStream(ze.getName());
        for (int c = zin.read(); c != -1; c = zin.read()) {
          fout.write(c);
        }
        zin.closeEntry();
        fout.close();
      }
      zin.close();
    }
  }
}
```

---

## 第 11 章 JAR 文件

- **jar 文件的格式类似 Zip**，不过 jar 文件包含一些**额外的元数据**。当使用 zip 工具查看 JAR 文件时，会发现这些元数据**以文件的形式**出现在 jar 包中。
- 为了 Java 能使用 jar 文件，**jar 文件在 classpath 中以目录的形式被对待**——尽管 OS 的文件系统把 jar 看成一个文件，但**在 Java 中 jar 文件被看成一个目录**。
- 可以将 jar 文件放到 **`jre/lib/ext`** 或 **`jre/lib/endorsed`** 目录，所有的类都可以自动加载它们。

### 11.1 元数据：Manifest 文件和签名

- Manifest 文件列出了 jar 文件中的内容，一般命名为 **`xxx.MF`** 并存储在 **jar 文件的顶级目录**中。
- 存储元数据的目录和文件一般不出现在非归档的文件集合中，它是在**归档的过程中被加入**的。
- 一个 Manifest 文件**必须包含**：

```
Manifest-Version: 1.0
```

- Manifest 文件**不会为 jar 中每个文件设置元数据**，一般只设置一些需要的：

```
Name: com/elharo/awt/Filmstrip.class
Java-Bean: true
Last-modified: 09-07-2005
Depends-On: com/elharo/io/StreamCopier.class
Brad: Majors
Digest-Algorithms: MD5
MD5-Digest: XD4578YEEIK9MGX54RFGT7UJUI9810
```

> [!note]
> key-value 是通过 **`:` + 空格** 隔开的。

### 11.2 jar 工具

```bash
jar cvmf javaio.mf javaio.jar com     # 打包：把 com 目录及其子目录和文件打成 javaio.jar，并添加 javaio.mf 元数据
jar xf javaio.jar                     # 解压
```

- `cvmf` 的含义：**(c)reate (v)erbose with (m)anifest (f)ile**；解压用 `xvf`：**(ex)tract (v)erbose (f)ile**。
- 也可以使用其他的 zip 工具创建和解压 jar 文件，但在创建时需要**手动向其中添加 `META-INF/Manifest.mf` 目录和文件**。

### 11.3 java.util.jar 包

- 这个包中所有的类都是**从 `java.util.zip` 包中的类继承而来**，甚至可以直接使用 `java.util.zip` 包中的 I/O 流读取 jar 文件，**不需要**使用 `java.util.jar` 包中的流；使用这个包只是在**创建 Manifest 以及其中内容时更简单**。

### 11.4 JarFile

```java
public class JarFile extends ZipFile

public JarFile(String filename) throws IOException
public JarFile(String filename, boolean verify) throws IOException
public JarFile(String filename, boolean verify, int mode) throws IOException
public JarFile(File file) throws IOException
public JarFile(File file, boolean verify) throws IOException
```

- `verify` 用于**签名的 jar 文件**：`true` 表示签名器会校验文件内容，`false` 不会，**默认为 `true`**；如果校验不匹配抛出 `IOException`。
- `mode` 表示是 `ZipFile.OPEN_READ` 还是 `ZipFile.OPEN_DELETE`；**jar 文件不能打开写入**。

```java
public ZipEntry getEntry(String name)
public Enumeration entries()
public InputStream getInputStream(ZipEntry ze) throws IOException
public JarEntry getJarEntry(String name)
public Manifest getManifest() throws IOException
```

- 前三个方法的使用同 `ZipFile`；`getJarEntry()` 返回的 `JarEntry` 是 `ZipEntry` 的子类；`getManifest()` 返回的 `Manifest` 对象用于读取 Manifest 文件中的条目。

### 11.5 JarEntry

```java
public class JarEntry extends ZipEntry

public JarEntry(String filename)
public JarEntry(ZipEntry entry)
public JarEntry(JarEntry entry)
```

- **继承了 `ZipEntry` 的所有方法并且没有覆盖**，同时提供两个新方法：

```java
public Attributes getAttributes() throws IOException   // 返回 Manifest 中对这个条目的描述（name/value 键值对的 map）
public Certificate[] getCertificates()
```

- 示例：若 `a.jar` 的目录结构是

```
META-INF
    |-------MANIFEST.MF
org
  |----hsqldb
        |---....
hsqlServlet.class
```

且 `MANIFEST.MF` 中有

```
Name: hsqlServlet.class
Java-Bean: true
Last-modified: 09-07-2005
Brad: Majors
Digest-Algorithms: MD5
MD5-Digest: XD4578YEEIK9MGX54RFGT7UJUI9810
```

那么表示 `hsqlServlet.class` 的 `JarEntry` 的 `getAttributes()` 就返回这些键值对；**否则返回 `null`**。

### 11.6 Attributes

```java
public class Attributes implements Map, Cloneable

public Attributes()
public Attributes(int size)
public Attributes(Attributes a)
```

- `Attributes` 对象就是 **Manifest 文件中条目的容器**：条目的名称作为 map 的 key，条目的值作为 map 的值。
- 这些构造函数**都是在内部使用**，大部分情况下使用 `JarEntry.getAttributes()` 获取。
- `Attributes` 实现了 `Map` 接口的常用方法。

#### Attributes.Name

- `Attributes` 中的 key 都使用 **`Attributes.Name`** 对象表示，它是 `Attributes` 的**公有内部类**：

```java
public Attributes.Name(String name)
```

- ① string 限制为**大小写字母、数字、下划线、连字符**；如果不属于这几种的字符作为构造函数参数，**会抛出异常**。
- ② `Attributes.Name` 有一些常量用于表示 Manifest 文件中经常出现条目的名称：

```java
Attributes.Name.MANIFEST_VERSION    // "Manifest-Version"
Attributes.Name.CLASS_PATH          // "Class-Path"
Attributes.Name.MAIN_CLASS          // "Main-Class"
...
```

- 三个用于添加和获取值的方法：

```java
public String putValue(String name, String value)
public String getValue(String name)
public String getValue(Attributes.Name name)
```

```java
public class JarLister {
  public static void main(String[] args) throws IOException {
    JarFile jf = new JarFile("aa.jar");
    Enumeration e = jf.entries();
    while (e.hasMoreElements()) {
        JarEntry je = (JarEntry) e.nextElement();
        String name = je.getName();
        Date lastModified = new Date(je.getTime());
        long uncompressedSize = je.getSize();
        long compressedSize = je.getCompressedSize();
        long crc = je.getCrc();
        int method = je.getMethod();
        Attributes a = je.getAttributes();
        if (a != null) {
            Object[] nameValuePairs = a.entrySet().toArray();
            for (int j = 0; j < nameValuePairs.length; j++) {
                System.out.println(nameValuePairs[j]);
            }
        }
    }
  }
}
```

### 11.7 Manifest

```java
public class Manifest extends Object implements Cloneable

public Manifest()
public Manifest(InputStream in) throws IOException
public Manifest(Manifest manifest)
```

- 这三个构造函数**都在内部使用**；一般客户端通过 `JarFile.getManifest()` 获取：

```java
JarFile jf = new JarFile("classes.jar");
Manifest m = jf.getManifest();
```

| 方法 | 说明 |
| --- | --- |
| `public Map<String, Attributes> getEntries()` | 返回 Manifest 中的**所有条目** |
| `public Attributes getMainAttributes()` | 返回 Manifest 中的**主条目** |
| `public Attributes getAttributes(String entryName)` | 返回指定条目名称的 `Attributes`；内部实现 `return (Attributes) getEntries().get(name)` |
| `public void clear()` | 清除所有 entries，使 `Manifest` 对象可以重用 |
| `public void write(OutputStream out) throws IOException` | 将 Manifest 写入指定 `OutputStream`。**调用前必须在 MainAttributes 中设置 `Attributes.Name.MANIFEST_VERSION`** |
| `public void read(InputStream in) throws IOException` | 从指定 `InputStream` 读取 Manifest；读取的条目名称和属性将与当前清单条目**合并** |

### 11.8 JarInputStream

```java
public class JarInputStream extends ZipInputStream

public JarInputStream(InputStream in) throws IOException
public JarInputStream(InputStream in, boolean verify) throws IOException
```

- **默认情况下，JAR 文件中的任何签名都被校验**，如果校验不通过抛出 `IOException`。
- 当 `JarInputStream` 被创建时，**如果 jar 文件中有 Manifest 文件，那么它被存储在 `Manifest` 对象中**，可通过 `public Manifest getManifest()` 获取。
- 读取方法与 `ZipEntry` 相同，**不同之处是这几个方法在执行前会校验签名**：

```java
public ZipEntry getNextEntry() throws IOException
public int read(byte[] data, int offset, int length) throws IOException
public JarEntry getNextJarEntry() throws IOException   // 返回 JarEntry 而不是 ZipEntry
```

```java
FileInputStream fin = new FileInputStream("javaio.jar");
JarInputStream jin = new JarInputStream(fin, false);
Manifest manifest = jin.getManifest();
```

### 11.9 JarOutputStream

```java
public class JarOutputStream extends ZipOutputStream

public JarOutputStream(OutputStream out, Manifest man) throws IOException
public JarOutputStream(OutputStream out) throws IOException

public void putNextEntry(ZipEntry ze) throws IOException   // 放入一个 JarEntry
```

### 11.9.1 完整示例：复制 / 解压 JAR 的四种写法

语料给出了一个 `Util_Jar_Test` 类，包含 4 个方法（代码较长，此处摘录关键片段与**注释中的经验教训**）：

```java
// ① 复制 jar（JarInputStream + JarOutputStream）
JarInputStream jarIn = new JarInputStream(new BufferedInputStream(new FileInputStream(src)));
Manifest manifest = jarIn.getManifest();
JarOutputStream jarOut = (manifest == null)
    ? new JarOutputStream(new BufferedOutputStream(new FileOutputStream(des)))
    : new JarOutputStream(new BufferedOutputStream(new FileOutputStream(des)), manifest);

byte[] bytes = new byte[1024];
while (true) {
    ZipEntry entry = jarIn.getNextJarEntry();   // 重点
    if (entry == null) break;
    jarOut.putNextEntry(entry);
    int len = jarIn.read(bytes, 0, bytes.length);
    while (len != -1) {
        jarOut.write(bytes, 0, len);
        len = jarIn.read(bytes, 0, bytes.length);
    }
}
jarIn.close();
jarOut.finish();
jarOut.close();
```

```java
// ② 复制 jar（JarFile + JarOutputStream）
JarFile jarFile = new JarFile(src);
Enumeration<JarEntry> jarEntrys = jarFile.entries();
JarOutputStream jarOut = new JarOutputStream(new BufferedOutputStream(new FileOutputStream(des)));
while (jarEntrys.hasMoreElements()) {
    JarEntry entryTemp = jarEntrys.nextElement();
    jarOut.putNextEntry(entryTemp);
    BufferedInputStream in = new BufferedInputStream(jarFile.getInputStream(entryTemp));
    int len = in.read(bytes, 0, bytes.length);
    while (len != -1) {
        jarOut.write(bytes, 0, len);
        len = in.read(bytes, 0, bytes.length);
    }
    in.close();
    jarOut.closeEntry();
}
jarOut.finish();
jarOut.close();
jarFile.close();
```

```java
// ③ 解压 jar（JarInputStream）：注意目录条目要 mkdirs
File desTemp = new File(desDir.getAbsoluteFile() + File.separator + entry.getName());
if (entry.isDirectory()) {
    if (!desTemp.exists()) desTemp.mkdirs();
} else {
    BufferedOutputStream out = new BufferedOutputStream(new FileOutputStream(desTemp));
    // ... 复制字节 ...
    out.flush();
    out.close();
}
jarIn.closeEntry();
// 解压 Manifest
Manifest manifest = jarIn.getManifest();
if (manifest != null) {
    File manifestFile = new File(desDir.getAbsoluteFile() + File.separator + JarFile.MANIFEST_NAME);
    if (!manifestFile.getParentFile().exists()) manifestFile.getParentFile().mkdirs();
    BufferedOutputStream out = new BufferedOutputStream(new FileOutputStream(manifestFile));
    manifest.write(out);
    out.close();
}
jarIn.close();
```

> [!warning] 原作者给出的 5 条经验（务必记住）
> ① **`JarInputStream.getNextJarEntry()` 和 `JarOutputStream.putNextEntry()` 中没有包括 `"META-INF/MANIFEST.MF"` 这一项**，因此复制和解压都要**单独处理 Manifest**。
> ② **`JarFile.entries()` 方法包含了全部 Entry，也包括 `"META-INF/MANIFEST.MF"`，但没有 `"META-INF/"` 这一项**，因此在解压的时候**要先检测父目录存不存在**（否则 `FileNotFoundException`）。
> ③ 复制 jar 文件有 3 种方法：
>   **A** 直接用 `BufferedInputStream` + `BufferedOutputStream` 复制；
>   **B** 用 `JarInputStream.getNextJarEntry()` + `JarOutputStream.putNextEntry()`；
>   **C** 用 `JarFile.entries()`，遍历每个 `JarEntry` 的 `InputStream` 写出。
> ④ **解压 jar 推荐使用 `JarFile`**。
> ⑤ 复制的时候，**src 只可以是 jar 文件，但 des 可以是带 zip 或 rar 后缀的文件**。

### 11.10 JarURLConnection

```java
public abstract class JarURLConnection extends URLConnection
```

- 一个简单的方法获取 JAR 文件中的信息：通过 **HTTP 或文件协议**连接访问 Jar 文件。
- 它只有一个**受保护的构造函数**，因此不能直接初始化，而是使用：

```java
URL u = new URL("jar:http://www.oreilly.com/javaio.jar!/com/elharo/io/StreamCopier.class");
URLConnection juc = u.openConnection();
InputStream is = juc.getInputStream();
```

- jar 的 URL 类似 Http 等：**前缀是 `jar:`，之后是协议 `jar:http:` 或者 `jar:file:`，之后是在服务器上 Jar 文件的路径，最后可以指出 jar 文件中的某个具体 entry**。
- 如果不需要指定具体的 entry：

```java
URL u = new URL("jar:file:/hsqldb.jar!");   // 访问整个 jar
```

- 可以转换为 `JarURLConnection` 后使用其特有方法：

| 方法 | 说明 |
| --- | --- |
| `public URL getJarFileURL()` | 返回 Jar 文件的**根 URL**（不含具体 entry）。当 URL 就是 base URL 时返回 **`null`** |
| `public abstract JarFile getJarFile() throws IOException` | 返回这个 URL 表示的**不可变** `JarFile` |
| `public JarEntry getJarEntry() throws IOException` | 返回这个 URL 表示的**不可变** JAR Entry |
| `public Manifest getManifest() throws IOException` | 返回这个 URL 表示的 Jar 文件的 manifest 不可变对象 |
| `public Attributes getAttributes() throws IOException` | 返回 `Attributes`（URL 代表**其中一个 Entry** 时使用） |
| `public Attributes getMainAttributes() throws IOException` | 返回主 `Attributes`（URL 代表**整个 JAR 文件**时使用） |

```java
URL u = new URL("jar:http://www.oreilly.com/javaio.jar!/com/elharo/io/StreamCopier.class");
JarURLConnection juc = (JarURLConnection) u.openConnection();
juc.getJarFileURL();   // → jar:http://www.oreilly.com/javaio.jar
```

### 11.11 Pack200

- **Pack200 用于更好地压缩 Jar 文件**。它重新组织 Jar 文件使其更利于压缩，例如**对 jar 文件中不同类的常量池进行排序和合并**，并**丢弃一些 zip 会保留但对 jar 文件不重要的信息**。
- 当浏览器的请求报头中包含 **`Accept-encoding: pack200-gzip`** 时，服务器可以压缩数据为 **`.pack.gz`** 格式发送给浏览器。Pack200 压缩数据耗费时间，因此这个动作**一般可以提前完成**。

```java
public abstract class Pack200 extends Object

public static Pack200.Packer   newPacker()
public static Pack200.Unpacker newUnpacker()      // 原文笔误 Unpackaer
```

**压缩（pack）**：

```java
public void pack(JarFile in, OutputStream out) throws IOException
public void pack(JarInputStream in, OutputStream out) throws IOException
```

> [!warning]
> **需要手动关闭 `OutputStream`**，`pack` 方法**不会**去关闭。

```java
public class Packer200 {
  public static void main(String[] args) {
    OutputStream out = null;
    try {
      JarFile f = new JarFile(args[0]);
      Pack200.Packer packer = Pack200.newPacker();
      out = new FileOutputStream(args[0] + ".pack");
      packer.pack(f, out);
    } catch (IOException ex) {
      ex.printStackTrace();
    } finally {
      if (out != null) {
        try { out.close(); }
        catch (IOException ex) { System.err.println("Error closing file: " + ex.getMessage()); }
      }
    }
  }
}
```

**解压（unpack）**：

```java
public void unpack(File in, OutputStream out) throws IOException
public void unpack(InputStream in, OutputStream out) throws IOException
```

- 对于 **Java 5**，在解压 Pack200 时，**`JarFile` 和 `JarInputStream` 可以自动适应 pack200 格式的文件**；对于之前的 Java 版本，可以使用 `unpack` 方法。
- 需要手动关闭 `OutputStream`，`unpack` 方法不会去关闭。

```java
JarOutputStream out = null;
InputStream in = null;
try {
  Pack200.Unpacker unpacker = Pack200.newUnpacker();
  out = new JarOutputStream(new FileOutputStream(outName));
  in  = new FileInputStream(inName);
  if (inName.endsWith(".gz")) in = new GZIPInputStream(in);
  unpacker.unpack(in, out);
} catch (IOException ex) {
  ex.printStackTrace();
} finally {
  // 分别关闭 out 与 in（均需判空 + 二次 try-catch）
}
```

**属性调优**：

```java
Pack200.Packer packer = Pack200.newPacker();
Map properties = packer.properties();
properties.put(Packer.KEEP_FILE_ORDER, Packer.FALSE);
```

### 11.12 读取 jar 文件中的资源

- 对于 jar 文件中的资源，使用 **`ClassLoader`** 读取：

```java
ClassLoader loader = Thread.currentThread().getContextClassLoader();
InputStream raw = loader.getResourceAsStream("nu/xom/characters.dat");
```

- 这种方式适合**多次访问同样的资源**，因为可以从 `URL` 创建不同的 `InputStream` 用于读取：

```java
URL resource = loader.getResource("nu/xom/characters.dat");
InputStream in = resource.openStream();
```

---

## 复习检查清单

1. 哪些类的 IO 方法**不抛** `IOException`？为什么？如何检查它们是否出错？`checkError()` 的局限？
2. `System.out`、`System.err`、`System.in` 各自的**运行时类型**与继承关系？
3. 为什么 `System.in` 输入时"这些输入的字节不可用"？
4. 重定向 System 流的两种方式？程序运行期用哪三个 `static` 方法？
5. `Console` 如何获取？在什么环境下返回 `null`？`readPassword()` 为什么返回 `char[]` 而不是 `String`？`flush()` 的作用？
6. `OutputStream` 的 5 个方法？哪个是抽象的？为什么子类要覆盖三参 `write` 与数组版 `write`？
7. `write(int b)` 写入范围？大于 255 会怎样？"控制台把字节翻译成 ASCII"这一行为属于谁？
8. 一次写入多少字节合适（文件 / 网络）？
9. 关闭输出流的意义？`System.out.close()` 后的行为？哪个流的 `close()` 是空实现？`Closeable` 接口的签名？
10. `flush()` 不刷新什么？什么时候必须显式 `flush()`？`PrintStream` 自动刷新的三个触发条件？`print("\r")` 会不会触发？
11. `read()` 返回什么类型、范围？如何判断流结束？把返回的 int 转回有符号 byte 会发生什么？**原文给出的"转无符号"式子错在哪，正确写法是什么？**
12. 为什么块读取必须循环、而且要用 `b.length - offset`？
13. `available()` 的语义与不可靠之处？`skip()` 的返回值语义与 `-1` 的含义？
14. 哪些流支持 `mark/reset`？`readLimit` 的作用？怎样让不支持的流也支持？
15. 画出字节流的两棵继承树，并标出**节点流 / 装饰器基类 / 具体装饰器 / 组合流**四类。
16. `FilterInputStream/FilterOutputStream` 的构造函数为什么是 `protected`？它们的实现是"委托"吗？
17. 装饰器三层嵌套各举一例（缓冲、回推、压缩）。
18. `FileInputStream` 的三个构造函数？默认从哪个目录找文件？如何取当前工作目录？
19. 创建多层目录 `File` 的跨平台写法？为什么不能直接用 `new File("/")`？
20. 文件不存在抛什么？applet 场景抛什么？同一个文件能否开多个 `FileInputStream`？
21. `FileDescriptor` 是什么？`valid()` 与 `sync()` 各自作用？`sync()` 与上层 `BufferedOutputStream` 的关系（易错点）？
22. `FileOutputStream` 文件不存在/存在时分别怎样？追加用哪个构造函数？
23. 缓冲流的读写机制？`BufferedOutputStream` 最后必须做什么？
24. `BufferedInputStream` 的 5 个 `protected` 字段各自含义？标记何时会失效（`markpos = -1`）？
25. `PushbackInputStream` 默认回推缓存多大？`unread` 是队列还是栈？（输出 2、1、0 的原因）`markSupported()` 返回值？典型用途？
26. `PrintStream` 继承自谁？`print(20)` 与 `write(20)` 写进文件的字节有何不同？`print(Object)` 内部怎么做？
27. 三个 OS 的换行符？HTTP 报头为什么必须 `print("\r\n")` 而不能用 `println()`？
28. `PrintStream` 为什么不要求 try-catch/finally？错误标志置位后写入会怎样？`setError`/`clearError` 的访问级别？
29. `printf` 中 `%f`/`%d`/`%x`/`%X` 的含义？对 double 用 `%x` 抛什么？format 参数多于/少于 args 分别怎样？
30. `%.3f` 与 `%11.3f` 的含义？`-2234.54` 按 `%11.3f` 输出什么？
31. `printf()` 与 `format()` 的关系？`Formatter` 相比 `PrintStream` 多了哪些输出目标？`Appendable` 的两个实现类？
32. `Formatter` 默认构造函数如何取结果（两种方法）？字符集与本地化的区别？如何在写入时改变本地化？`Formatter` 如何检查 IO 错误？
33. `SequenceInputStream` 继承谁？两个构造函数的语义？`Enumeration` 里有非流会抛什么？能否嵌套？
34. `ByteArrayInputStream` 支持 `mark` 吗？`ByteArrayOutputStream` 默认缓冲多大？会不会自动扩容？`toByteArray` / `toString()` / `toString(encoding)` / `writeTo` 各自作用？
35. Piped 流的三种配对方式？`PipedInputStream` 支持 `mark` 吗？如何让它支持？
36. Piped 内部：`PIPE_SIZE` 会不会自动增长？`receive()` 由谁调用、写到哪里？`in`/`out` 分别是什么位置？
37. Deflater/Inflater 支持哪些格式？基于什么算法？
38. 压缩的 9 个步骤？解压的 7 个步骤？
39. `Deflater` 的 4 个压缩级别常量及取值？什么时候该用 `NO_COMPRESSION`？`useGzip=true/false` 的区别？
40. 3 种压缩策略？传非法策略值抛什么？
41. `deflate()` 返回 0 意味着什么？之后该调用什么？`finish()` 与 `finished()` 的配合使用？
42. `getAdler()` / `getTotalIn()` / `getTotalOut()` 各返回什么？
43. `Inflater(boolean zipped)` 参数的含义？`needsDictionary()` 为 true 时该做什么？`inflate()` 遇到无效数据抛什么？
44. `DeflaterOutputStream` 的父类与两个 `protected` 域？`finish()` 与 `close()` 的区别？如何获得对压缩策略的控制？
45. `InflaterInputStream` 的三个 `protected` 域？`read` 返回的大小是压缩前还是压缩后？格式错误抛什么？
46. `GZIPOutputStream` / `GZIPInputStream` 的父类与构造？`GZIPInputStream` 支持 `mark/reset` 吗？
47. Zip 与 Gzip/deflate 的本质区别（压缩格式 vs 归档格式）？`ZipFile` 的三种打开模式（注意 `OPEN_DELETE` 的原文笔误）？`ZipException` 的父类？
48. `ZipEntry` 各 getter 的含义（尤其 `getSize` vs `getCompressedSize`、`getCrc` 为 -1 的含义、`getMethod`）？原文对 `getMethod` 的矛盾如何标注？
49. `ZipOutputStream` 写入的 8 个步骤？`putNextEntry` 的自动关闭行为？`finish()` 与 `close()` 的区别？`STORED` 与 `DEFLATED` 分别适合什么文件？
50. `ZipInputStream` 的读取步骤？是否支持 `mark/reset`？`closeEntry()` 是否必须？关闭 `ZipInputStream` 会连带关闭底层流吗？
51. JAR 与 Zip 的关系？Java 中 jar 被当做什么？放到哪两个目录可自动加载？
52. Manifest 文件的必需项？key-value 的分隔方式？
53. `jar cvmf` / `jar xf` 的字母含义？用 zip 工具创建 jar 时要补什么？
54. `java.util.jar` 与 `java.util.zip` 的关系？能否用 zip 的流读 jar？
55. `JarFile` 的 `verify` 参数默认值与含义？jar 能否打开写入？
56. `JarEntry` 相对 `ZipEntry` 新增的两个方法？`getAttributes()` 何时返回 `null`？
57. `Attributes.Name` 的字符集限制与三个常用常量？
58. `Manifest` 的 `getEntries` / `getMainAttributes` / `getAttributes` 区别？`write()` 之前必须设置什么？
59. `JarInputStream` 创建时 Manifest 会被怎么处理？签名默认校验吗？`getNextJarEntry()` 返回什么类型？
60. 复制/解压 JAR 的 3 种复制方式与推荐做法？**`META-INF/MANIFEST.MF` 在 `JarInputStream` 与 `JarFile` 两种 API 下的差异**？解压为什么推荐 `JarFile`？
61. jar URL 的格式（`jar:` + 协议 + 路径 + `!/` + entry）？`getJarFileURL()` 何时返回 `null`？代表整个 jar 与代表某个 entry 时分别用哪个方法取 `Attributes`？
62. Pack200 的压缩原理（常量池排序合并、丢弃信息）？浏览器 `Accept-encoding` 值？`pack`/`unpack` 是否会自动关闭 `OutputStream`？Java 5 起谁可以自动适应 pack200？
63. 读取 jar 内资源的两种方式（`getResourceAsStream` vs `getResource` + `openStream`）及各自适用场景？
64. 说出本语料**缺失**的章节编号（1.1–1.5、第 5 章、6.2、7.2/7.3、第 8 章、第 12 章之后）以及"本语料几乎不涉及字符流"这一事实。
65. 说出 5 处以上原文笔误及其正确写法。

---

## 相关笔记

- [[JavaNIO]] —— Buffer / Channel / Selector 与零拷贝，是本篇字节流体系的"另一半"，可与 `BufferedInputStream`、`FileInputStream` 对照
- [[NIO]] —— NIO 概览，与本篇的阻塞式字节流形成对比
- [[Commons-IO]] —— Apache Commons 对本篇 API 的封装（`IOUtils`、`FileUtils`），实际项目中大量替代手写循环
- [[URL和URLConnection]] —— 与本篇 11.10 `JarURLConnection` 直接相关
- [[HttpClient]] —— 网络流场景（本篇第 5 章缺失，可在此补"向网络写一次 128 bytes"的经验值背景）
- [[Servlet]] —— Web 容器中的输入输出流，与 `ServletOutputStream` 呼应
- [[Tomcat基本概念]] —— JAR / classpath / `jre/lib/ext` 等类加载路径的实际运行环境
- [[Commons-Net]] —— 网络 I/O 的进一步封装
- [[XMLParser.java]] —— 用本篇的 `FileInputStream`/`BufferedInputStream` 读取 XML 的实际代码
- [[ExcelLoader.java]] —— 文件流读取 Excel 的实际代码
- [[配置文件]] —— 与 11.12 用 `ClassLoader` 读取 jar 内资源相关
- [[异常]] —— `IOException` / `FileNotFoundException` / `DataFormatException` 等受检异常的处理规范
- [[Java编码规范]] —— 与本篇 try-finally 关闭流、`NullOutputStream` 等写法规范呼应
- [[Java Thread]] —— 与 9.3 Piped 流线程间通信直接相关
- [[Java JDBC]] —— 同样"必须关闭资源"的 API，可与本篇 close/flush 规则对照
