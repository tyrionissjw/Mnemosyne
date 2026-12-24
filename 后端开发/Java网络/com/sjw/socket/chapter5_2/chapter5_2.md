---
title: "chapter5_2：Java NIO Buffer 详解（Buffer.java + Buffer1.java）"
source: "954b2ba082359261.txt; 8e02a21daa2bf95b.txt"
author: ""
tags:
  - 后端开发
  - Java
  - NIO
  - Buffer
  - Socket
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 15613
---

# chapter5_2：Java NIO Buffer 详解（Buffer.java + Buffer1.java）

> [!abstract] 全文主线
> 本目录（包 `com.sjw.socket.chapter5_2`）下两个源文件，是一份 **[[JavaNIO]] Buffer 的双视角讲义**，两篇互补、编号体系不同（**不要混用**）：
> - **`Buffer.java`**（8642 字符）——以**注释讲义**形式系统讲解 `java.nio.ByteBuffer`，编号 **5.4.1 ~ 5.4.7**：索引 → 创建 → 存取 → `clear/flip/rewind` → `compact()` → 透视（`duplicate/slice/asReadOnlyBuffer`）→ 字符编码。
> - **`Buffer1.java`**（6971 字符）——以「**使用 NIO 提升性能**」开篇，编号 **3.3.1 ~ 3.3.5**：Buffer 与 **Channel** 的分工 → Buffer 三参数（写模式/读模式）→ Buffer 相关操作（创建/重置清空/读写/mark/复制/分片/只读/**内存映射**/**散射与聚集**）→ **直接内存（DirectBuffer）**。
>
> 一句话总纲：**Buffer 是定长连续内存块，是 NIO 读写的中转地；Channel 是双向通道、是源头或目的地；应用程序不能直接读写 Channel，必须通过 Buffer。**

> [!note] 为什么要 NIO（Buffer1.java 开篇三条）
> 1. 软件中 **I/O 速度比内存慢**，提升 I/O 速度有助于提升系统整体性能。
> 2. Java 标准 I/O 是 `InputStream` / `OutputStream`，**以字节为单位**处理数据。
> 3. **NIO（New I/O）** 五个特点：
>    - ① 为**所有原始类型**提供 Buffer 缓存支持；
>    - ② 用 **`java.nio.charset.Charset`** 作为字符集编码解决方案；
>    - ③ 增加 **Channel（通道）** 对象，作为新的原始 I/O 抽象；
>    - ④ 支持**锁和内存映射文件**的文件访问接口；
>    - ⑤ 提供基于 **Selector 的异步网络 I/O**。
>
> **NIO 以块（Block）为单位处理数据**（区别于流的字节单位）。最重要的两个组件：**Buffer（缓冲）** 与 **Channel（通道）**。

> [!warning] 语料与原文的几处问题（照实标注，勿照抄）
> - `Buffer1.java` 编号**从 3.3.3 直接跳到 3.3.5**，**3.3.4 缺失**，原文未给出标题与内容，不补写。
> - `Buffer1.java` 中 `public ByteBuffer slipe()` 是 **`slice()` 的笔误**；`GathringByteChannel` 是 **`GatheringByteChannel` 的笔误**。
> - `Buffer.java` 中 `isReadyOnly()` 是 **`isReadOnly()` 的笔误**；示例里 `buf.hasRemaning()` / `hasRemaing()` 均为 **`hasRemaining()` 的笔误**；`netwokrChannel` 是 **`networkChannel` 的笔误**。
> - `Buffer.java` 的 `main()` 方法与上面 5.4.x 的讲义**无直接关系**（是 `SocketChannel` 非阻塞连接的实验代码），讲义主体全在类注释里。
> - 两份讲义对「Buffer 参数」的口径略有差异：`Buffer.java` 讲 **4 个索引**（含 `mark`），`Buffer1.java` 讲 **3 个参数**（position / capacity / limit）—— 因后者把 mark 放在「标志缓冲区」单独讲，非矛盾。

---

## 第一篇 Buffer.java —— ByteBuffer 系统讲义（5.4.x）

> [!tip] 本篇定位
> 讲 `ByteBuffer` 的**内部状态机**：4 个索引怎么动、创建方式的区别、`put/get` 相对与绝对两组 API、`clear/flip/rewind/compact` 的语义、`duplicate/slice/asReadOnlyBuffer` 的共享语义、以及字符集编解码。

### 5.4.0 Buffer 的本质（类注释开篇）

- 在 NIO 中，**数据的读写始终与缓冲区相关联**。
- 缓冲区是一个**列表**，所有元素都是**基本数据类型**，**定长、不能扩展容量**。
- `ByteBuffer` 是最常用的缓冲区，原因有二：
  1. 它提供**读写其他数据类型**的方法；
  2. **信道的读写方法只接收 `ByteBuffer`**。

> [!note] 关键结论
> 「定长」是 Buffer 的第一性原理 —— 所以原文强调：**如果发现刚创建的缓冲区太小，唯一选择就是重新创建一个大小合适的缓冲区**。

### 5.4.1 Buffer 索引

缓冲区读写时通过**内部状态**跟踪当前位置与有效可读数据的结束位置，为此维护指向其元素的 **4 个索引**：

| 索引 | 含义 | 读取方法 | 设置方法 |
|---|---|---|---|
| **capacity** | 缓冲区元素的总数（**不可修改**） | `int capacity()` | — |
| **position** | 下一个要读写的元素（**从 0 开始**） | `int position()` | `Buffer position(int newPosition)` |
| **limit** | **第一个不可读写**的元素 | `int limit()` | `Buffer limit(int newLimit)` |
| **mark** | 选定的 position 的**前一个位置**，或 0 | — | `Buffer mark()` / `Buffer reset()` |

- **position 与 limit 之间的距离** = 可读 / 可存入的字节数，由两个方法计算：
  - `boolean hasRemaining()`
  - `int remaining()`

**不变式（必须背）**

$$0 \le mark \le position \le limit \le capacity$$

- `mark` **"记录"了一个将来可返回的位置**；`reset()` 将 position 还原成上次调用 `mark()` 时的 position 值。

> [!warning] 易错点
> - `limit` 的语义是「**第一个不可读写**的元素」，即 **开区间右端点**（下标从 0 起时，可读范围为 `[position, limit)`）。把它当成「最后一个可读元素」就会差一个字节。
> - 4 个索引的**不等式链**是硬约束：`limit(newLimit)` 若大于 `capacity` 或小于 `position` 会抛 `IllegalArgumentException`；`position(newPosition)` 越界同理。

### 5.4.2 创建 Buffer

通常用**分配空间**或**包装一个现有基本类型数组**来创建缓冲区。所有新创建的缓冲区都**没有定义 mark**。

> [!warning] 易错点
> 在调用 `mark()` 之前，**任何试图用 `reset()` 设置 position 的操作都会抛出 `InvalidMarkException`**。（JDK 实际类名为 `InvalidMarkException`。）

**四种创建方式的初始状态**

| 创建方式 | Capacity | Position | Limit |
|---|---|---|---|
| `allocate(int capacity)` | `capacity` | 0 | `capacity` |
| `allocateDirect(int capacity)` | `capacity` | 0 | `capacity` |
| `wrap(byte[] array)` | `array.length` | 0 | `array.length` |
| `wrap(byte[] array, int offset, int length)` | `array.length` | `offset` | `offset + length` |

**后援数组（backing array）语义**

- `wrap()` 只是简单创建一个**指向被包装数组的引用**的缓冲区，该数组称为**后援数组**。**对后援数组的任何修改都会改变缓冲区的数据，反之亦然**（双向可见）。
- `wrap()` 指定 `offset` 和 `length` 时：缓冲区以**整个数组**为后援数组，但把 position / limit 初始化为 `offset` / `offset+length`。**偏移量之前和长度之后的元素仍然可通过缓冲区访问**（因为后援数组是完整的）。
- `allocate` 与 `wrap` 的**唯一区别**：前者**自己创建后援数组**。调用 **`arrayOffset()`** 可获得 allocate 创建的后援数组的第一个元素在后援数组中的偏移量。

**直接缓冲区（Direct Buffer）**

```java
ByteBuffer byteBufDirect = ByteBuffer.allocateDirect(BUFFSIZE);
```

- 为什么需要：JVM 分配的后援数组，**操作系统通常不能用它直接做 I/O**；OS 必须用自己的缓冲区做 I/O，再把结果**复制**到后援数组 —— **这些复制过程耗资源**。
- 解法：直接缓冲区让 Java 从**平台能够直接进行 I/O 操作的空间**中分配后援存储，**省略数据复制**。
- 底层 I/O 通常在**字节层**操作，因此**只能为 `ByteBuffer` 分配直接缓冲区**。

> [!note] 直接缓冲区的三条约束（核心考点）
> 1. 用 **`isDirect()`** 查看是否为直接缓冲区。**`allocateDirect` 不保证成功**（有的平台/JVM 不支持），**分配完必须用 `isDirect()` 检查**。
> 2. 直接缓冲区**没有数组**：在其上调用 **`array()` 或 `arrayOffset()` 会抛 `UnsupportedOperationException`**。
> 3. **分配和销毁直接缓冲区通常比非直接缓冲区消耗更多系统资源**（因为它在 JVM 之外，管理需与 OS 交互）。⇒ **只有在需要长时间用于大量 I/O 操作时**才分配直接缓冲区。

### 5.4.3 储存和接收数据

- 作为数据"容器"，缓冲区**既可输入也可输出**（这一点与流不同 —— **流只能单向传递数据**）。**`put()` 写，`get()` 读**。
- **信道的 `read()` 隐式调用给定缓冲区的 `put`，`write()` 隐式调用 `get`。**

> [!warning] 原文此处与常理相反（显式标注）
> 原文写的是「信道的 **read()** 方法隐式调用给定缓冲区的 **get**，**write** 隐式调用 **put**」。按 JDK 实际语义：
> - `channel.read(buf)` = 把**通道数据写入缓冲区** ⇒ 内部用的是 **`put`**；
> - `channel.write(buf)` = **从缓冲区读出**数据写入通道 ⇒ 内部用的是 **`get`**。
>
> 即原文把 `read/put`、`write/get` 的对应关系写反了。背诵请以 **「read ⇒ put（进缓冲区），write ⇒ get（出缓冲区）」** 为准，并记住这是原文笔误。

**相对位置 vs 绝对位置**

| 类别 | 语义 | API |
|---|---|---|
| **相对位置** | 基于当前 position 值，从"下一个"位置读/存，然后根据数据量给 position **增加适当的值** | `byte get()`、`ByteBuffer get(byte[] dst)`、`ByteBuffer get(byte[] dst, int offset, int length)`、`ByteBuffer put(byte b)`、`ByteBuffer put(byte[] src)`、`ByteBuffer put(byte[] src, int offset, int length)`、`ByteBuffer put(ByteBuffer src)` |
| **绝对位置** | 读写**不改变 position** | `byte get(int index)`、`ByteBuffer put(int index, byte b)` |

- 相对位置操作时，若导致 position 超出 limit 限制：
  - `get()` 抛 **`BufferUnderflowException`**
  - `put()` 抛 **`BufferOverflowException`**

**多字节基本数据类型**

```
<Type> get<Type>()
<Type> get<Type>(int index)
ByteBuffer put<Type>(<Type> value)
ByteBuffer put<Type>(int index, <Type> value)
```

- `put` 时按 Type 的长度增加 position：**`short` 加 2，`int` 加 4**（`long` 加 8、`double` 加 8、`char` 加 2、`float` 加 4 同理）。
- 若因此导致 position 超出 limit：**抛下溢/上溢异常，但 position 的值不变**。

> [!note] 链式调用
> 所有 `put` 都**返回 `ByteBuffer` —— 实际上就是调用它们的那个 `ByteBuffer` 自身**，因此可链式调用：
> ```java
> myBuffer.putInt(1).putInt(2)
> ```

> [!info] 字节序（原文隐含考点，见 `Buffer.java` 被注释的 main 代码）
> 类里 `import java.nio.ByteOrder`，注释代码中有 `//buffer.order(ByteOrder.LITTLE_ENDIAN);`。多字节类型（`getShort/getInt`）写入时受**字节序**影响，默认值是 **BIG_ENDIAN**；跨平台协议要显式 `order()`。

### 5.4.4 准备 Buffer：clear()、flip() 和 rewind()

使用缓冲区进行输入输出前，**必须确定 position、limit 都已设置为正确的值**（`read/get` 操作本身也会改变 position）。

| 方法 | 用途 | 调用后 Position | 调用后 Limit | Mark |
|---|---|---|---|---|
| `ByteBuffer clear()` | 准备好从 **`put` 或信道 `read`** 接收新数据 | **0** | **capacity** | 未定义 |
| `ByteBuffer flip()` | 准备好**数据传出**（`write()` / `get()`） | **0** | **原 position** | 未定义 |
| `ByteBuffer rewind()` | 准备好**重写/重读**（`rewrite()` / `get()`） | **0** | **unchanged（不变）** | 未定义 |

**`rewind()` 的典型场景 —— 同一份数据发两遍（网络 + 日志）**

```java
while (buf.hasRemaining())   // 写所有数据到网络上
    networkChannel.write(buf);
buffer.rewind();             // 回到开头，limit 不变
while (buf.hasRemaining())
    loggerChannel.write(buf);
```

> [!note] 三者的本质区别（核心考点）
> - `clear()`：**limit = capacity** ⇒ **丢掉了"哪些数据有效"的信息**，所以只用于**重新写入前**。
> - `flip()`：**limit = 当前 position** ⇒ 把「已写入的字节数」变成「可读上限」，是**写→读的开关**。
> - `rewind()`：**limit 不动** ⇒ 只是把 position 拨回 0，**重读同一批有效数据**。

> [!warning] 易错点（最高频）
> - **写完不 `flip()` 直接 `get()`/`write()` ⇒ 读到的是 position..capacity 之间的垃圾/零字节**（因为 limit 还是 capacity）。这是 NIO 新手第一大坑。
> - `clear()` **不清空数据**（只是重置索引，数据还在，会被后续写入覆盖），名字有误导性。

### 5.4.5 压缩 Buffer 中的数据：compact()

- `compact()` 把 **position 与 limit 之间的数据复制到缓冲区开始位置**，为后续 `put()` / `read()` 让出空间。
- 调用后：**position = 复制的数据长度**（即剩余数据的末尾），**limit = capacity**，**mark 变为未定义**。

**为什么需要它（原文给出的完整推理）**

1. **`write()` 的非阻塞调用只会写出其能够发送的数据**，不会阻塞等待全部发完 ⇒ **write() 不一定把缓冲区所有元素都发出去**。
2. 此时若直接 `read()` 往里读新数据，简单做法是先手工设 `position = limit`、`limit = capacity`，读完新数据再在 write 前还原这些值。
3. **问题**：这样做**最终会把缓冲区耗尽**，因为第一次已 write 出去的数据所占空间用不上了。
4. **`compact()` 就是解决这个问题的**：在 `write()` 完成之后、添加新数据的 `read()` 之前调用，把所有"剩余"数据**移到缓冲区开头**，从而**释放最大空间**存放新数据。

```java
while (channel.read(buf) != -1) {
    channel.flip();
    channel.write(buf);
    buf.compact();
}
while (buf.hasRemaining())
    channel.write(buf);
```

> [!warning] 易错点
> 原文明确警告：**复制数据是非常消耗系统资源的操作，慎用！** `compact()` 是典型的「**部分写（partial write）**」补救手段，只在非阻塞 `write` 真的没发完时才用。

### 5.4.6 Buffer 透视：duplicate()、slice() 等

**透视（view）** = 创建一个与给定缓冲区**共享内容**的新缓冲区：新缓冲区**有自己的状态变量**（position / limit / mark），但**与原始缓冲区共享同一个后援存储空间**，任何一方的修改都会反映到另一方。

#### duplicate()

- 创建的透视，其 position 等属性**初始化为原始缓冲区的索引值**，但**之后相互独立**。
- 对原始缓冲区和任何副本的修改**在所有副本都可见**。
- 典型用途：**网络发送 + 写日志并行**（比 5.4.4 的 `rewind()` 方案更好，因为两者**独立 position**）：

```java
ByteBuffer logBuffer = netBuffer.duplicate();
while (netBuffer.hasRemaining())
    netChannel.write(netBuffer);
while (logBuffer.hasRemaining())
    logChannel.write(logBuffer);
```

> [!note] 关键结论
> 用 `duplicate()` 就可以把「发送到网络」与「写入日志」放在**不同线程中并行**（各自推进自己的 position，互不干扰）。

#### slice()

- 创建一个共享**原始缓冲区子序列**的新缓冲区。
- 新缓冲区的 **position 为 0**，**limit 和 capacity 都等于原缓冲区 `limit - position`**（原剩余字节数）。
- 新缓冲区数组的 **offset 被设置为原缓冲区的 position 值**；但**在新缓冲区上调用 `array()` 仍然返回整个数组**。

#### 视图缓冲区（asXxxBuffer）

- Channel 读写**只接受 `ByteBuffer`**，但可能需要按其他基本类型解释数据 ⇒ `ByteBuffer` 可创建**"视图缓冲区"**（如 `asShortBuffer()` → `ShortBuffer`），把内容解释成其他基本类型。
- 视图缓冲区与原始缓冲区**共享同一后援存储**。
- 因视图操作的是**多字节元素**，新缓冲区的 **capacity 和 limit = 剩余总字节数 ÷ 该类型元素的字节数**。

```java
short[] shortArray = new short[length];
// buf 是来自 channel 的 ByteBuffer
ShortBuffer sbuf = buf.asShortBuffer();
sbuf.get(shortArray);
```

#### asReadOnlyBuffer()

- 功能与 `duplicate()` 相似，**但任何会修改新缓冲区内容的方法都抛 `ReadOnlyBufferException`**。
- 会抛异常的包括：**`put()`、`compact()`、`array()`、`arrayOffset()`**。
- **对非只读（原始）缓冲区的修改会共享反映到该只读缓冲区上** —— 它不是快照。
- 用 **`isReadOnly()`** 检查是否只读（原文写作 `isReadyOnly()`，为笔误）。
- **若原缓冲区是只读的，对其调用 `duplicate()` 和 `slice()` 也会创建新的只读缓冲区。**

### 5.4.7 字符编码

NIO 缓冲区的另一用途是**在各种字符集之间转换**，用到 **`java.nio.charset.CharsetEncoder`** 和 **`java.nio.charset.CharsetDecoder`**。

**便捷写法（低效）**

```java
Charset charSet = Charset.forName("US-ASCII");
CharsetEncoder encoder = charset.newEncoder();
ByteBuffer buffer = encoder.encode(CharBuffer.wrap("Hi mom"));

CharsetDecoder decoder = charset.newDecoder();
CharBuffer cBuf = decoder.decode(buffer);
```

> [!warning] 易错点
> 原文明确指出：**上面的编码和解码工作效率低，因为每次调用 `encode`/`decode` 都会创建一个新的缓冲区。**

**增量（常见）写法**

```java
// 新创建的编码器上调用 reset 不是必须的；它用来设置编码器内部状态，以便能够再次编码
encoder.reset();

// 将给定 CharBuffer 转换为字节序列并写入给定 buffer
// - 缓冲区太小 → 返回 CoderResult.OVERFLOW
// - 输入被完全接收且编码器还准备对更多数据编码 → 返回值等于 CoderResult.UNDERFLOW
if (encoder.encode(CharBuffer.wrap("Hi "), buffer, false) == CoderResult.OVERFLOW) {
    // 处理缓冲区过小的情况
}
// 到达数据结尾时，最后一个参数设为 true
if (encoder.encode(CharBuffer.wrap("mom"), buffer, true) == CoderResult.OVERFLOW) {
    // ...
}
// 将任何缓存的编码数据推送到缓冲区
encoder.flush(buffer);
```

**三参数 `encode(in, out, endOfInput)` 语义**

| 参数 | 含义 |
|---|---|
| 第 1 参 `CharBuffer` | 输入的字符序列 |
| 第 2 参 `ByteBuffer` | 输出的目标字节缓冲区 |
| 第 3 参 `boolean endOfInput` | **是否到达输入数据的结尾**；到达结尾时置 `true` |

| 返回值 | 含义 |
|---|---|
| `CoderResult.OVERFLOW` | **缓冲区（输出）太小**，装不下 |
| `CoderResult.UNDERFLOW` | 输入数据被**完全接收**，且编码器还准备对更多数据编码 |

> [!note] 关键结论
> `flush(buffer)` 必须调 —— 它把编码器内部**缓存的编码数据**推送到输出缓冲区；漏掉会丢尾部字符（尤其是多字节字符集的状态字节）。

### 5.4.8 Buffer.java 的 main()：非阻塞连接实验

```java
public class Buffer {
    public static void main(String[] args) throws IOException {
        /*
        ByteBuffer buffer = ByteBuffer.allocate(4);
        buffer.putShort((short)1);
        //buffer.order(ByteOrder.LITTLE_ENDIAN);
        buffer.putShort((short)1);
        buffer.clear();
        System.out.println(buffer.getShort());
        System.out.println(buffer.getShort());
        System.out.println(buffer.getShort());
        */

        //SocketChannel clntChan = SocketChannel.open(new InetSocketAddress("192.168.1.105", 1111));
        SocketChannel clntChan = SocketChannel.open();
        clntChan.configureBlocking(false);
        clntChan.connect(new InetSocketAddress("192.168.1.101", 21));
        clntChan.configureBlocking(true);
        System.out.println(clntChan.isConnected());
        System.out.println(clntChan.finishConnect());
    }
}
```

**这段代码演示的机制**

| 步骤 | API | 说明 |
|---|---|---|
| 1 | `SocketChannel.open()` | 打开通道（**不带参** = 先不连接） |
| 2 | `configureBlocking(false)` | 切到**非阻塞模式** |
| 3 | `connect(new InetSocketAddress("192.168.1.101", 21))` | 非阻塞 connect —— **立即返回**，连接可能在后台进行 |
| 4 | `configureBlocking(true)` | 再切回**阻塞模式** |
| 5 | `isConnected()` | 查询连接是否已建立 |
| 6 | `finishConnect()` | **完成**连接过程；在阻塞模式下会**一直阻塞到连接完成** |

> [!note] 关键结论
> 非阻塞 `connect()` 之后必须调用 **`finishConnect()`** 才能真正完成连接；**切回阻塞模式后**调用 `finishConnect()` 会阻塞至完成 —— 这是「先异步发起、后同步等待」的常用技巧。目标端口 **21** 是 **FTP** 的控制端口。

> [!warning] 易错点
> 被注释掉的那段代码里：`ByteBuffer.allocate(4)` 装 2 个 `short`（共 4 字节）刚好；但 `clear()` 之后连读 3 次 `getShort()`，**第 3 次必然抛 `BufferUnderflowException`**（只剩 4 字节 = 2 个 short）。这段代码只能作为反面/异常演示，不能正常运行完。

---

## 第二篇 Buffer1.java —— NIO 高性能与 Buffer 操作（3.3.x）

> [!tip] 本篇定位
> 从「**为什么用 NIO**」讲起，落到 Buffer/Channel 分工、三参数模型、十余个常用操作（含**内存映射**与**散射聚集**），最后讲 **DirectBuffer 与 `-XX:MaxDirectMemorySize`**。

### 3.3.1 NIO 的 Buffer 类和 Channel

- **`Buffer` 是一个抽象类**，JDK 为**每一种 Java 原生类型**（原文写"原声类型"，为笔误）都创建了一个 Buffer。
- 除 `ByteBuffer` 外，其他每种 Buffer **操作完全一样**，唯一区别是对应的数据类型。因为 **`ByteBuffer` 用于绝大多数 I/O 操作的接口**，所以它有**特殊方法**。

**Channel 与 Buffer 的分工（核心考点）**

| 维度 | Buffer | Channel |
|---|---|---|
| 本质 | **一块连续的内存块**，NIO 读写的**中转地** | 缓冲数据的**源头或目的地**，访问缓冲的**接口** |
| 方向 | 容器本身可进可出 | **双向通道，既可读也可写**（`Stream` 是**单向**的） |
| 访问方式 | 应用程序直接操作 | **应用程序不能直接对 Channel 读写，必须通过 Buffer** |

> [!note] 关键结论
> 读一个 Channel 的标准顺序：**先把数据读入 Buffer，再从 Buffer 读取**；写反之。

**读文件的例子**

```java
// 首先打开文件，取得文件 Channel
FileInputStream fin = new FileInputStream(new File("d:\\temp_buffer.tmp"));
FileChannel fc = fin.getChannel();
// 要从文件 Channel 中读取数据，必须使用 Buffer
ByteBuffer byteBuffer = ByteBuffer.allocate(1024);
fc.read(byteBuffer);
// 此时文件内容已在 ByteBuffer 中，可以关闭通道，并准备读取 ByteBuffer
fc.close();
byteBuffer.flip();
```

**用 NIO 复制文件的完整例子（经典模板）**

```java
FileInputStream fis = new FileInputStream(resource);
FileOutputStream fos = new FileOutputStream(destination);
FileChannel readChannel = fis.getChannel();
FileChannel writeChannel = fos.getChannel();
ByteBuffer buffer = ByteBuffer.allocate(1024);
while (true) {
    buffer.clear();
    int len = readChannel.read(buffer);
    if (len == -1)
        break;
    buffer.flip();
    writeChannel.write(buffer);
}
readChannel.close();
writeChannel.close();
```

> [!note] 关键结论（背下来）
> 文件复制的 **4 步循环**：`clear()` → `read(buffer)`（判 `-1` 退出）→ `flip()` → `write(buffer)`。**`clear()` 在 read 之前，`flip()` 在 write 之前**，顺序不能反。

### 3.3.2 Buffer 的基本原理

Buffer 的 **3 个重要参数**：**位置（position）、容量（capacity）、上限（limit）**。

| 参数 | **写模式** | **读模式** |
|---|---|---|
| **位置 position** | 当前缓冲区的位置，**将从 position 的下一个位置写数据** | 当前缓冲区的位置，**将从此位置后读取数据** |
| **容量 capacity** | 缓冲区总容量上限 | 缓冲区总容量上限 |
| **上限 limit** | 缓冲区实际的上限，**总是小于等于容量**，通常情况下和容量相等 | 代表**可读取的总容量**，和**上次写入的数据量**相等 |

> [!note] 核心考点
> 同一组参数在**写/读两种模式下语义不同**：
> - 写模式：`limit == capacity`（能写多少）。
> - 读模式：`limit == 上次写入的数据量`（有效数据边界）。
> ⇒ **`flip()` 就是把 limit 从"容量"改成"已写数据量"的那一步。**

### 3.3.3 Buffer 的相关操作

##### 3.3.3.1 Buffer 创建

两种方式：**用静态 `allocate()` 从堆中分配**，或**从既有数组创建**。

```java
// 从堆中分配
ByteBuffer buffer = ByteBuffer.allocate(1024);
// 从既有数组创建
byte[] array = new byte[1024];
ByteBuffer buffer = ByteBuffer.wrap(array);
```

##### 3.3.3.2 重置和清空缓冲区

```java
public final Buffer rewind()
public final Buffer clear()
public final Buffer flip()
```

> [!note] 关键结论
> **这里的"重置"是重置 Buffer 对象的各个标志位，并不清空 Buffer 的内容。**

| 方法 | 行为 | 用途 |
|---|---|---|
| `rewind()` | position 置 0，**清除标志位** | 为**提取 Buffer 的有效数据**做准备 |
| `clear()` | position 置 0，**limit 设为 capacity**，清除标志位 | 由于**清空了 limit**，**无法得知哪些数据真实有效** ⇒ 用于**为重新写 Buffer 做准备** |
| `flip()` | **先把 limit 设为 position**，**再把 position 清 0**，清除标志位 | **读写转换**；防止读模式读到应用程序根本没有操作过的区域 |

```java
out.write(buf);   // 从 Buffer 读取数据写入 Channel
buf.rewind();     // 回滚 Buffer
buf.get(array);   // 将 Buffer 的有效数据复制到数组中

buf.clear();      // 为读入数据到 Buffer 做准备
in.read(buf);     // 从通道读入数据

buf.put(magic);   // 将 magic 数组写入 Buffer
in.read(buf);     // 从通道读入给定信息，存放到 Buffer
buf.flip();       // 将 Buffer 从写状态转为读状态
out.write(buf);   // 将 magic 和 in 通道中读入的信息写到 out 通道
```

##### 3.3.3.3 读写缓冲区

| API | 行为 |
|---|---|
| `get()` | 返回**当前 position** 上的数据，**position 后移一位** |
| `get(byte[] dst)` | 读取当前 Buffer 的数据到 `dst`，**移动 position** |
| `get(int index)` | 读取给定 index 索引上的数据，**不改变 position** |
| `put(byte b)` | 当前位置写入给定数据，**position 后移一位** |
| `put(int index, byte b)` | 把数据 b 写入 Buffer 的 index 位置（**绝对写**） |
| `put(byte[] src)` | 将给定数据写入当前 buffer |

##### 3.3.3.4 标志缓冲区（mark / reset）

> [!note] 核心考点
> 标志（mark）就像**书签**：处理过程中随时记录当前位置，**在任意时刻回到这个位置**，加快数据处理流程。

```java
public final Buffer mark()
public final Buffer reset()

ByteBuffer b = ByteBuffer.allocate(15);
for (int i = 0; i < 10; i++)
    b.put((byte) i);
b.flip();
for (int i = 0; i < b.limit(); i++) {
    println(b.get());
    if (i == 4)
        b.mark();    // 在第 4 个位置 mark
}
b.reset();           // 回到第 4 个位置，并处理后续数据
while (b.hasRemaining())
    println(b.get());
```

**输出**

```
01234(mark at 4)56789
reset to mark
56789
```

**逐步解析**（这段是理解 mark 语义的关键）

1. `allocate(15)`：capacity = 15。
2. 写入 10 个 byte（0~9）⇒ position = 10。
3. `flip()` ⇒ limit = 10，position = 0。
4. 循环 `i = 0..9` 共 10 次 `get()`，打印 `0123456789`；**当 `i == 4` 时（即刚读完下标 4 的元素后）调用 `mark()`** ⇒ mark 记录 **position = 5**。
5. 循环结束后 position = 10 = limit，`hasRemaining()` 为 false。
6. `reset()` ⇒ position 回到 **5**。
7. 再 `while (hasRemaining())` ⇒ 打印 **`56789`**（下标 5~9）。

> [!warning] 易错点
> `mark()` 记录的是**调用时刻的 position**，本例中是「读完第 4 个元素之后」的 position = 5，所以 reset 后输出的是 `56789` 而不是 `456789`。**别把 `i == 4` 误读成"记录下标 4"**。

##### 3.3.3.5 复制缓冲区（duplicate）

- `public ByteBuffer duplicate()` **生成一个完全一样的缓冲区**。
- 新缓冲区与原缓冲区**共享相同的内存数据**，**对任意一方的改动都相互可见**，**但两者独立维护各自的 position、limit 和 mark** ⇒ 为**多方处理数据**提供可能。

##### 3.3.3.6 缓冲区分片（slice）

- `public ByteBuffer slice()`（原文写作 `slipe()`，笔误）：将缓冲区分片，**创建子缓冲区**，**子缓冲区和父缓冲区共享数据**，有助于**系统模块化**。

##### 3.3.3.7 只读缓冲区（asReadOnlyBuffer）

- `public ByteBuffer asReadOnlyBuffer()`：得到一个与当前缓冲区一致、**共享内存数据**的**只读**缓冲区。
- 用途：**数据安全**，保证数据不被修改。
- 因为**共享内存**，**对原始缓冲区的修改会反映到只读缓冲区上** ⇒ **它并不是快照**（快照是某一时刻的静态副本，只读视图是动态的）。

##### 3.3.3.8 文件映射到内存（MappedByteBuffer）

> [!note] 核心考点
> NIO 提供将**文件映射到内存**的 I/O 操作，**比基于流的 I/O 快很多**。

```java
FileInputStream fis = new FileInputStream(resource);
FileChannel fc = fis.getChannel();
MappedByteBuffer mbb = fc.map(FileChannel.MapMode.READ_WRITE, 0, 1024);
```

- 以上代码将文件的**前 1024 个字节**映射到内存。
- **`MappedByteBuffer` 是 `ByteBuffer` 的子类。**
- 映射后可直接改文件、把内容写到磁盘：

```java
mbb.put(0, (byte) 98);
```

| `fc.map(...)` 参数 | 含义 |
|---|---|
| 第 1 参 `MapMode` | 映射模式，示例用 **`READ_WRITE`**（可读写） |
| 第 2 参 `0` | 起始位置 |
| 第 3 参 `1024` | 映射长度（字节） |

##### 3.3.3.9 处理结构化数据：散射（Scattering）与聚集（Gathering）

- **散射** = 把数据**读入一组 Buffer**；**聚集** = 相反（把一组 Buffer 写出）。
- 由 **`ScatteringByteChannel`** 和 **`GatheringByteChannel`** 两个接口提供（原文写 `GathringByteChannel`，为笔误）。

```java
// ScatteringByteChannel 主要方法
public long read(ByteBuffer[] dsts) throws IOException;
public long read(ByteBuffer[] dsts, int offset, int length) throws IOException;

// GatheringByteChannel 主要方法
public long write(ByteBuffer[] srcs) throws IOException;
public long write(ByteBuffer[] srcs, int offset, int length) throws IOException;
```

**散射读的填充规则（核心考点）**

> 通道**依次填充每个缓冲区**。**填满一个缓冲区后，就填下一个**。**缓冲区数组就像"一个大的缓冲区"**。

**应用场合**

- 对**有固定格式的文件**读写：已知文件具体结构时，构造若干个**大小恰好符合文件各段结构**的 Buffer，用**散射读一次**把内容读到各对应 Buffer。
- 要**构造固定格式的文件**：先构造好大小合适的 Buffer，用**聚集写**快速创建文件。
- **`DatagramChannel`、`FileChannel` 和 `SocketChannel` 都实现了这两个接口。**

**完整示例：文件格式为「书名 + 作者」**

```java
ByteBuffer bookBuf = ByteBuffer.wrap("think in java".getBytes("utf-8"));
ByteBuffer autBuf = ByteBuffer.wrap("Lee".getBytes("utf-8"));
booklen = bookBuf.limit();
authlen = autBuf.limit();
ByteBuffer[] bufs = new ByteBuffer[]{bookBuf, autBuf};
File file = new File(PATH);
if (!file.exists())
    file.createNewFile();
FileOutputStream fos = new FileOutputStream(file);
FileChannel fc = fos.getChannel();
fc.write(bufs);        // 聚集写
fos.close();

// 散射读
ByteBuffer b1 = ByteBuffer.allocate(booklen);
ByteBuffer b2 = ByteBuffer.allocate(authlen);
ByteBuffer[] bufs = new ByteBuffer[]{b1, b2};
fc.read(bufs);
String bookname = new String(bufs[0].array(), "utf-8");
String authname = new String(bufs[1].array(), "utf-8");
```

> [!warning] 易错点
> - 散射读**按 Buffer 的 `remaining()`（limit - position）依次填满**，所以 `b1`/`b2` 必须**按各段真实长度 `allocate`**，长度配错就会导致字段错位。
> - 原文示例中 `ByteBuffer[] bufs` **被声明了两次**（同名重复声明），实际编译不过；且示例用 `wrap(...)` 后直接取 `limit()` 当长度，可读但略绕。

### 3.3.5 直接访问内存（DirectBuffer）

> [!warning] 编号缺失
> 原文从 **3.3.3 直接跳到 3.3.5**，**3.3.4 缺失**，未给出标题与内容。

- **`DirectBuffer` 继承自 `ByteBuffer`**，但与普通 `ByteBuffer` 不同：
  - 普通 `ByteBuffer`：**仍在 JVM 堆上分配**，**最大内存受堆限制**。
  - `DirectBuffer`：**直接在物理内存中分配，不占用堆**。
- **`DirectBuffer` 更接近底层系统，速度比普通 `ByteBuffer` 更快**。
- 申请方式：**`ByteBuffer.allocateDirect()`**。

> [!note] 核心考点（代价与配置）
> - 虽然**访问速度更快**，但 **创建和销毁的花费比普通 `ByteBuffer` 高**。
> - 用 JVM 参数 **`-XX:MaxDirectMemorySize=10M`** 设定可在（直接）内存中分配的内存为 **10M**。

> [!warning] 易错点
> 直接内存**不受 `-Xmx` 限制**，只受 `-XX:MaxDirectMemorySize` 与物理内存限制；超限时抛 `OutOfMemoryError: Direct buffer memory`。**频繁创建/销毁**直接缓冲区的场景反而比堆内 Buffer 更慢。

---

## 复习检查清单

> [!question] 自测（合上源码能答出来才算过关）
> 1. NIO 相对标准 I/O 的 5 个特点分别是什么？为什么说「I/O 速度比内存慢」是 NIO 的动机？
> 2. Buffer 与 Channel 的分工？为什么说「应用程序不能直接对 Channel 读写」？Channel 与 Stream 的方向性区别？
> 3. Buffer 的 4 个索引是什么？不变式不等式怎么写？`limit` 是"最后一个可读元素"还是"第一个不可读写元素"？
> 4. `allocate / allocateDirect / wrap(array) / wrap(array, offset, length)` 四种创建方式调用后的 capacity / position / limit 各是多少？
> 5. 什么叫**后援数组**？`wrap` 指定 offset/length 后，偏移量之前、长度之后的元素还能不能访问？
> 6. 直接缓冲区为什么能省一次复制？它的 3 条约束（`isDirect()` 检查、`array()` 抛异常、创建销毁成本高）是什么？只能为哪种 Buffer 分配直接缓冲区？
> 7. `channel.read(buf)` 内部用的是 `put` 还是 `get`？原文此处写反了，正确的是什么？
> 8. 相对位置与绝对位置 `get/put` 各有哪些？`putShort` 后 position 加几？越界抛什么异常？position 变不变？
> 9. `clear() / flip() / rewind()` 三者调用后 position、limit、mark 各是什么？分别用于什么场景？
> 10. 文件复制的 4 步循环模板是什么？`clear()` 与 `flip()` 的先后顺序？
> 11. `compact()` 做了什么？调用后 position / limit / mark 是什么？为什么非阻塞 `write()` 之后需要它？原文对它的性能警告是什么？
> 12. `duplicate()` 与 `rewind()` 都能实现"同一份数据发两遍"，区别是什么？为什么 `duplicate()` 能并行？
> 13. `slice()` 产生的新缓冲区 position / limit / capacity 各是多少？`array()` 返回的是整个数组还是子序列？
> 14. `asReadOnlyBuffer()` 上哪些方法会抛 `ReadOnlyBufferException`？它是快照吗？原缓冲区是只读时 `duplicate()`/`slice()` 会得到什么？
> 15. 视图缓冲区 `asShortBuffer()` 的 capacity / limit 如何计算？
> 16. `CharsetEncoder.encode(in, out, endOfInput)` 三个参数的含义？返回 `OVERFLOW` / `UNDERFLOW` 各代表什么？为什么还要调 `flush()`？为什么便捷 `encode(CharBuffer)` 写法低效？
> 17. mark/reset 示例中，`i == 4` 时 mark 记录的 position 是几？reset 后输出什么？
> 18. `MappedByteBuffer` 是怎么得到的？`fc.map` 三参数的含义？它和 `ByteBuffer` 的继承关系？
> 19. 散射与聚集各是哪两个接口？散射读的填充规则是什么？哪些 Channel 实现了它们？
> 20. `DirectBuffer` 与堆内 `ByteBuffer` 的 3 点区别？限制直接内存大小的 JVM 参数怎么写？
> 21. `main()` 里非阻塞 `connect()` 之后为什么还要 `finishConnect()`？切回阻塞模式后调用会怎样？
> 22. 原文哪些地方是笔误？（`slipe`、`GathringByteChannel`、`isReadyOnly`、`hasRemaning`、3.3.4 缺失）

## 相关笔记

- [[chapter5_1]]
- [[JavaNIO]]
- **Buffer**
- **Channel**
- **Selector**
- [[Netty]]
- [[Netty In Action]]
- **ByteBuf**
- **Java 网络编程**
