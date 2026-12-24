---
title: "chapter3_1：整数编码与消息成帧"
source: "9bb66da2300bdf27.txt; 592175e98264c95a.txt; 735704cf57acca0b.txt; 0a8ad68bbdb2dc28.txt"
author: ""
tags:
  - 后端开发
  - Java网络编程
  - 消息成帧
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 8897
---

# chapter3_1：整数编码与消息成帧

> [!abstract] 主线
> 本章先用 `BruteForceCoding` 解释整数、**字节序**、**字符编码**和位图，再以 `Framer` 抽象 TCP **消息成帧**，比较分隔符法 `DelimFramer` 与长度前缀法 `LengthFramer`。核心认识是：TCP 只提供连续字节流，字段如何编码、消息在哪里结束，都必须由应用层协议精确定义。

## 目录概览

1. `BruteForceCoding.java`：基本类型的大端编码、解码与位操作。
2. `DelimFramer.java`：以分隔符界定消息。
3. `Framer.java`：统一的成帧接口。
4. `LengthFramer.java`：以固定宽度长度字段界定消息。

## 1 BruteForceCoding.java：手工整数编码

### 3.1.1 信息编码

**应用层协议**通常把一条消息定义为字段序列，并规定每个字段的位宽、顺序和解释方式。TCP/UDP API 传递的是字节；一个 `int` 为 32 位，若按常规完整编码应使用 4 字节。

| 数值 `0x12345678` | 第 1 字节 | 第 2 字节 | 第 3 字节 | 第 4 字节 |
|---|---|---|---|---|
| big-endian | `12` | `34` | `56` | `78` |
| little-endian | `78` | `56` | `34` | `12` |

> [!note] 协议必须固定字节序
> 多字节整数若不约定**大端序**或**小端序**，同一组字节会被双方解释成不同数值。Java `DataOutputStream` 使用 big-endian。

### 3.1.2 字符串和文本

文本传输包含两层映射：字符先映射为整数码点，再按编码方案映射为字节序列。发送端和接收端必须对 `UTF-8`、`ISO-8859-1` 等**字符集**达成一致，不能依赖平台默认值。

```text
字符 → 编码字符集中的整数 → 编码方案生成的字节序列
```

原文称 ASCII 范围为 `0..127`，并强调 Unicode 对 ASCII 区域保持相同编号。文本协议虽然可读，但数字转十进制字符串会增加长度和解析成本。

### 3.3.3 位操作：布尔值编码

**位图**用一个整数的每一位表示一个布尔值：`0=false`，`1=true`。常用操作如下：

```java
int BIT5 = 1 << 5;                 // 建立第 5 位掩码
bitmap |= BIT5;                    // 置位
bitmap &= ~BIT7;                   // 清位
bitmap &= ~(BITS2AND3 | BIT5);     // 一次清多位
boolean bit6IsSet = (bitmap & (1 << 6)) != 0; // 测试位
```

> [!warning] 原文操作符笔误
> 注释示例多次写成 `1<<<5`、`1<<<6`；Java 左移操作符是 `<<`，`<<<` 不存在。代码块上方已按正确语法重述，下面原始代码保持原文不改。

### 3.3.4 原始代码

```java
package com.sjw.socket.chapter3_1;

import java.io.ByteArrayOutputStream;
import java.io.DataOutputStream;
import java.io.IOException;
/*
 * 3.1.1 信息编码
 * 用来实现特定应用程序的协议叫做---应用程序协议
 * 
 * TCP协议以字节传输信息，并且不对其检查和修改，因此，应用程序可以灵活的对传输信息进行编码。
 * 
 * 大部分应用程序协议是由字段序列组成的离散信息定义的，其中每个字段都包含了一段以位序列编码的特定信息，
 * 应用程序定义了这些信息如何排列和解释
 * 
 * TCP/IP协议的唯一约束是：信息必须在块中发送和接收。而块的长度必须是8位的整数倍(即一个字节的整数倍)。
 * 因此，可将传输的信息看作数组序列或数组，每个数字的取值范围是0-255(一个字节的10进制可能值).
 * 
 * 由于TCP和UDP套接字可以发送接收字节数组，使用这个功能，可以对更大的基本整形数据
 * 进行编码。首先需要对每个整形的字节大小定义，int是32位，因此使用4个字节传输任意int变量
 * 
 * 对超过一个字节表示的数据类型，我们必须知道这些字节的发送顺序。有两种顺序：
 * 从整数的右边开始，由地低位到高位地发送，little-endian
 * 或从左边开始，由高位到低位的发送，big-endian
 * 如0x12345678
 * big-endian      12      34       56        78	
 * little-endian    78      56       34       12
 * 
 * 
 * 
 * 
 * 3.1.2 字符串和文本
 * 只要能指定对传输的文本如何编码，就能对其他任何类型的数据进行发送。先将其他类型表示为字符，在发送
 * 
 * 字符串由符号和字符组成，每个string相当于一个字符数组，一个字符在java内部表示为一个整数。
 * 
 * 在一组字符与一组整数之间的映射称为编码字符集。有ASCII(0-127)，映射一些符号和所有英文字母，
 * 用于HTTP协议中。还有unicode(0-65536)，包括ASCII：每个ASCII中定义的符号在Unicode中所映射
 * 的整数于ASCII码中映射的整数相同
 * 
 * 发送者和接收着者在编码字符集达成共识。另外，对于每个小于255的整数只用一个字节就可传输，但对于
 * 超过一个字节的大整数的编码方式，就需要指定。因此，发送者和接收者还需对这些整数如何表示成字节序列
 * 有统一的意见--即编码方案。
 * 
 * 编码字符集和编码方案合称为字符集。如UTF-8，ISO-8859-1
 * 
 * 上面的过程字符---整数----字节序列(0|1序列)
 * 
 * 3.3.3 位操作：布尔值编码
 * 位图是对布尔信息编码的一种紧凑方式，
 * 主要思想是整形数据中每一位对一个布尔值编码----0是false，1是true
 * 
 * 掩码是一个整数值，其中一位或多位被设置为1，其他各位被清空为(0)。
 * 
 * int BIT5 = 1<<<5
 * int BIT7 = 0x80
 * int BITS2AND3 = 12 //8+4
 * int bitmap = 123456
 *  
 * 要设置int变量中的特定一位，需要将该int值与特定为对应的掩码进行按位或操作。
 * bitmap |= BIT5 // 将bitmap的第5为设置为1
 * 
 * 要清空特定一位，则将该整数与特定位所对应的掩码的按位补码(特定位为0，其他位为1)进行按位与操作
 * bitmap &= ~BIT7 // ~表示按位补码，将bitmap的第7位设置为0
 * 
 * 将相应所有掩码进行按位或操作，一次清空多位
 * bitmap &= ~(BITS2AND3|BIT5) // BITS2AND3|BIT5取得bitmap的第2、3、5位的掩码，之后通过~取得补码，最后&
 * 清空多位
 * 
 * 要测试特定位是否被设置为1，则可将该整数与特定位对应的掩码进行按位与，并将操作结果与0比较
 * boolean bit6IsSet = (bitmap & (1<<<6)) != 0
 */
public class BruteForceCoding {
	private static byte byteVal = 101;

	private static short shortVal = 10001;

	private static int intVal = 100000001;

	private static long longVal = 1000000000001L;

	// Java基本类型所占字节数
	private final static int BSIZE = Byte.SIZE;

	private final static int SSIZE = Short.SIZE;

	private final static int ISIZE = Integer.SIZE;

	private final static int LSIZE = Long.SIZE;

	private final static int BYTEMASK = 0xff; // 8位

	/*
	 * 该方法把给定数组中的每个字节作为一个无符号十进制数打印出来。
	 *  BYTEMASK是防止在字节数值转换成int类型时，发生符号扩展，即转换成符号整数
	 */
	public static String byteArrayToDecimalString(byte[] bArray) {
		StringBuilder rtn = new StringBuilder();
		for (byte b : bArray)
			rtn.append(b & BYTEMASK).append(" ");
		return rtn.toString();
	}

	/*
	 * 将数值右移动，使其处于该数值的低8位。然后将其转换成byte，在转换过程中，除了低8位，其他位都丢弃。
	 * 该方法在调用时参数size表示写到字节数组中的字节数。即该类型整形的字节大小将要编码的字节数作为long，
	 * 它是最长整形，能够保存其它整形
	 */
	public static int encodeIntBigEndian(byte[] dst, long val, int offset,
			int size) {
		for (int i = 0; i < size; i++)
			dst[offset++] = (byte) (val >> ((size - i - 1) * BSIZE));
		return offset;
	}

	/*
	 * 根据字节数组迭代，通过每次迭代的坐操作，将所取得的字节的值累计到一个 long型整数中。
	 */
	public static long decodeIntBigEndian(byte[] val, int offset, int size) {
		long rtn = 0;
		for (int i = 0; i < size; i++)
			rtn = (rtn << BSIZE) | ((long) val[offset + i] & BYTEMASK);
		return rtn;
	}

	/*
	 * 由于手动强制编码需要程序员做很多工作：计算每个数组的偏移量和大小，并为编码过程提供合适参数
	 * 基于上面原因，不推荐使用强制编码方法。可使用内置的java方法代替，如下：
	 */
	public void javaBuiltinFunction() throws IOException {
		// 获取写入到流中的字节序列并将其转换成一个字节数组
		ByteArrayOutputStream buf = new ByteArrayOutputStream();
		// 允许将基本类型写入流，按照big-endian顺序，将整形已适当大小的二进制补码形式写入流中
		DataOutputStream out = new DataOutputStream(buf);
		out.writeByte(byteVal);
		out.writeShort(shortVal);
		out.writeInt(intVal);
		out.writeLong(longVal);
		out.flush();
		// 将其转换为一个字节数组
		byte[] msg = buf.toByteArray();
	}
	
	public static void main(String[] args) {
		byte[] message = new byte[BSIZE + SSIZE + ISIZE + LSIZE];

		int offset = encodeIntBigEndian(message, byteVal, 0, BSIZE);
		offset = encodeIntBigEndian(message, shortVal, offset, SSIZE);
		offset = encodeIntBigEndian(message, intVal, offset, ISIZE);
		encodeIntBigEndian(message, longVal, offset, LSIZE);
		System.out.println("Encode Message: "
				+ byteArrayToDecimalString(message));

		long value = decodeIntBigEndian(message, BSIZE, SSIZE);
		System.out.println("Decode short = " + value);
		value = decodeIntBigEndian(message, BSIZE + SSIZE + ISIZE, LSIZE);
		System.out.println("Decode long = " + value);

		offset = 4;
		value = decodeIntBigEndian(message, offset, BSIZE);
		System.out.println("Decode value ( offset " + offset + ", size "
				+ BSIZE + ") = " + value);
		byte bVal = (byte) decodeIntBigEndian(message, offset, BSIZE);
		System.out.println("Same value as byte = " + bVal);
		

		
	}

}
```

### 3.3.5 关键方法逐行解读

- `byteArrayToDecimalString()` 用 `b & 0xff` 抑制 Java `byte` 转 `int` 时的**符号扩展**，把 `-1` 显示为无符号 `255`。
- `encodeIntBigEndian()` 每轮右移到目标字节，再强转 `byte` 截取低 8 位；offset 递增并返回下一字段起点。
- `decodeIntBigEndian()` 先把累计值左移 8 位，再并入当前无符号字节，实现大端重组。
- `javaBuiltinFunction()` 展示更稳妥的 `DataOutputStream.writeByte/Short/Int/Long`，完整结果应为 `1+2+4+8=15` 字节。

> [!warning] `SIZE` 常量被误当成字节数
> `Byte.SIZE=8`、`Short.SIZE=16`、`Integer.SIZE=32`、`Long.SIZE=64` 的单位是**位**，不是字节。当前代码因此分配 `8+16+32+64=120` 字节，并要求 `long` 编码 64 个“字节”。Java 的 long 移位距离还会按低 6 位取模，输出重复且错误。若坚持手工编码，应使用 `Byte.BYTES`、`Short.BYTES`、`Integer.BYTES`、`Long.BYTES`，或分别除以 8。

### 3.3.6 手工编码与内置流对比

| 方案 | 优点 | 易错点 |
|---|---|---|
| 手工移位 | 可精确控制任意字段宽度 | offset、位/字节单位、移位和边界容易出错 |
| `DataOutputStream` | API 明确，默认大端，基本类型宽度正确 | 需与 `DataInputStream` 或等价协议实现配对 |
| `ByteBuffer` | 支持显式设置 `ByteOrder`，随机访问方便 | position/limit 管理错误会导致读写错位 |

## 2 DelimFramer.java：分隔符成帧

### 2.1 作用与协议规则

`DelimFramer` 用换行字节 `\n` 作为帧结束标记：发送时写“消息 + delimiter”，接收时逐字节读到 delimiter。该方案适合文本行协议，但消息正文不能包含未转义的分隔符。

```text
payload bytes | 0x0A
```

> [!note] 三种结束状态
> 读到 `\n`：返回当前帧；在尚未读到任何字节时遇到 EOF：返回 `null`，表示流正常结束；已读到部分帧再遇到 EOF：抛 `EOFException`，表示截断帧。

### 2.2 原始代码

```java
com.sjw.socket.chapter3_1;

import java.io.ByteArrayOutputStream;
import java.io.EOFException;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;

/*
 * 基于定界符的成帧方法
 */
public class DelimFramer implements Framer {
	private InputStream in;

	// 定界符
	private static final byte DELIMITER = '\n';

	public DelimFramer(InputStream in) {
		this.in = in;
	}

	public void frameMsg(byte[] message, OutputStream out) throws IOException {
		for (byte b : message) {
			// 消息中含有定界符
			if (b == DELIMITER)
				throw new IOException("Message contains delimiter");
		}
		out.write(message);
		out.write(DELIMITER);
		out.flush();
	}

	public byte[] nextMsg() throws IOException {
		ByteArrayOutputStream messageBuffer = new ByteArrayOutputStream();
		int nextByte;

		// 获取字节直到分界符位置前
		while ((nextByte = in.read()) != DELIMITER) {
			// 流的末尾
			if (nextByte == -1) {
				// 流的末尾，但是没有数据
				if (messageBuffer.size() == 0) {
					return null;
				} else // 流的末尾，有数据但是没有分界符
				{
					throw new EOFException("非空字节序列没有找到分界符");
				}
			}
			messageBuffer.write(nextByte);
		}
		return messageBuffer.toByteArray();
	}

	public static void main(String[] args) {

	}

}
```

> [!warning] 原文首行无法编译
> 第一行是 `com.sjw.socket.chapter3_1;`，缺少 `package` 关键字，应为 `package com.sjw.socket.chapter3_1;`。这是原始语料中的明确笔误。

### 2.3 关键字段与方法逐行解读

- `in` 保存连续 TCP 输入流；一个 `DelimFramer` 实例应绑定一个连接的输入流。
- `frameMsg()` 先遍历完整 payload，发现 `0x0A` 就拒绝，防止接收端提前截帧。
- 通过两次 `write()` 写 payload 和 delimiter，最后 `flush()` 推送缓冲数据。
- `nextMsg()` 使用 `ByteArrayOutputStream` 动态积累字节；delimiter 自身不进入返回数组。
- 连续两个 delimiter 会产生长度为 0 的合法空帧。

### 2.4 易错点与同类实现对比

> [!warning] 缺少最大帧长
> 若对端持续发送字节却不发送 `\n`，`messageBuffer` 会无限增长。面对不可信连接必须设置最大帧长，超过即关闭连接或抛协议异常，防止内存耗尽。

| 处理正文中的 delimiter | 方法 | 代价 |
|---|---|---|
| 当前实现 | 直接拒绝 | 最简单，但无法传任意二进制 |
| 转义 | 发送前 escape，接收后 unescape | 协议与解析状态更复杂 |
| 长度前缀 | 不需要特殊 delimiter | 必须验证声明长度并处理半包 |

该实现每次 `in.read()` 只读 1 字节，简单但调用开销较大；可用缓冲流改善吞吐，但不能改变边界语义。

## 3 Framer.java：成帧抽象

### 3.3 成帧与解析

TCP 不保留应用消息边界：一次 `write()` 的数据可能被多次 `read()` 返回，多次 `write()` 也可能被一次 `read()` 合并。`Framer` 的任务是让上层始终以“一条完整消息”为单位工作。

> [!abstract] 成帧问题
> 读取过少会得到半包；读取过多可能阻塞形成双方等待，或把下一条消息粘到本条消息中。固定长度消息可按固定字节数读取；变长消息通常采用分隔符或长度前缀。

| 成帧方式 | 格式 | 优点 | 代价 |
|---|---|---|---|
| 固定长度 | 每帧恒定 N 字节 | 解析最简单 | 空间浪费，扩展不灵活 |
| 分隔符 | payload + delimiter | 人类可读，流式扫描 | 需禁止或转义 delimiter |
| 显式长度 | length + payload | 可携带任意字节 | 需处理长度字段、半包和恶意长度 |
| EOF | 最后一帧后关闭写端 | 无额外字段 | 通常只能表达连接上的最后一条消息 |

当最大长度小于 256 字节时，一个无符号字节可表示长度；小于 65536 字节时通常需两个字节。协议还必须明确字节序与“长度是否包含前缀本身”。

### 3.3.1 原始代码

```java
package com.sjw.socket.chapter3_1;

import java.io.IOException;
import java.io.OutputStream;

/*
 * 3.3 成帧与解析
 * 接收端必须将收到的字节还原成原始信息。协议通常处理一组字段组成的离散的信息。成帧技术解决接收端如何定位消息的首位位置的问题。
 * 
 * 如果消息负载在DatagramPacket中发送，则不需要成帧。因为DatagramPacket有确定的长度。
 * 
 * 如果是TCP协议，由于没有消息边界的概念，需要成帧。如果一个消息中所有字段都是固定长度，每个消息又是
 * 通过固定数量的字段组成，那么不需要成帧技术，消息长度可确定，接收者即可通过将消息长度对应的字节数读
 * 到一个byte[]缓存区中。但如果消息长度时可变的(消息中包含一些变长文本字符串)，那么就无法事先知道读取多少
 * 字节。
 * 
 * 如果接收者试图从套接字读取比消息本身更多的字节，将可能发生以下两种情况之一：
 * 如果信道中没有其他消息，接收者将阻塞等待，同时无法处理接收到的消息；如果发送者也在等待接收端的
 * 响应消息，则形成死锁。
 * 如果信道中有其他消息，则接收者会将后面消息的一部分甚至全部读取到第一条消息中去，这将产生协议错误。
 * 
 * 每个字段的开始和结束位置也能使用成帧技术判断，但最简单的处理方法时判断消息的结束位置，将整个消息做
 * 为一帧进行解析
 * 
 * 成帧技术：
 * 1.基于定界符：在结束位置由一个唯一的标识指出，发送者在传输完数据后显示添加一个特殊字节序列，这个字节序列
 *   如果需要出现在消息中，则需要使用填充技术对在消息中的该序列修改。
 *   基于定界符的一个例子是：TCP连接上的最后一个消息(发送者关闭连接)，消息后跟着一个流结束标志-1.
 *   接收者需要扫描输入信息(以字节的方式)来查找定界序列，并将定界符前的字符串返回。缺点：消息本身含有
 *   定界符时，需要特殊处理，导致发送者和接收者都需要扫描消息
 *   
 * 2.基于显示长度：在变长字段或消息前加一个固定大小的字段，用来指定该字段或消息包含多少字节。发送者需要事
 * 先确定消息长度，存入一个整数，将其作为消息前缀。
 * 消息长度上限确定了所需要的字节数：如果消息长度小于256个字节，则消息长度用一个字节表示。如果小于65536
 * 则需要两个字节
 * 
 * 
 */
public interface Framer {
	// 添加成帧信息，并将指定消息输出到指定流中
	void frameMsg(byte[] message, OutputStream out) throws IOException;
	// 扫描指定流，从中抽取下一条消息
	byte[] nextMsg() throws IOException;
}
```

### 3.3.2 接口职责

- `frameMsg(byte[], OutputStream)`：添加边界信息并写出，不改变消息业务内容。
- `nextMsg()`：从构造实现时绑定的输入流提取下一条完整消息；流正常结束可返回 `null`，截断帧应抛异常。
- 接口将成帧与消息内容编解码解耦：前者解决“哪几个字节是一条消息”，后者解决“这些字节代表哪些字段”。

> [!warning] `read()` 返回不等于一帧
> 对 TCP 输入流直接调用一次 `read(byte[])`，返回值只代表“本次得到多少字节”，不能证明拿到了完整消息。固定长度场景也必须循环读取到目标长度或使用 `DataInputStream.readFully()`。

## 4 LengthFramer.java：长度前缀成帧

### 4.1 作用与线格式

`LengthFramer` 在 payload 前写 2 字节无符号长度，采用大端顺序，可表达 `0..65535`。接收端先读长度，再用 `readFully()` 阻塞到 payload 恰好填满。

```text
+------------------+---------------------------+
| length: 2 bytes  | payload: length bytes     |
| unsigned, BE     | arbitrary byte sequence   |
+------------------+---------------------------+
```

### 4.2 原始代码

```java
package com.sjw.socket.chapter3_1;

import java.io.DataInputStream;
import java.io.EOFException;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;

/*
 * 基于长度的成帧方法
 * 适用长度1-65535字节的消息。发送者指定消息长度，并将长度信息以big-endian顺序存入两个字节的整数中，
 * 再将两个字节放在消息内容前。接收端使用DataInputStraem读取整形长度
 */
public class LengthFramer implements Framer {
	public static final int MAXMESSAGELENGTH = 65535;
	public static final int BYTEMASK = 0xff;
	public static final int SHORTMASK = 0xffff;
	public static final int BYTESHIFT = 8;
	
	private DataInputStream in;
	
	public LengthFramer(InputStream in) throws IOException {
		// 获取帧消息源的输入流，并将其包裹在一个DataInputStream中
		this.in  = new DataInputStream(in);
	}

	public void frameMsg(byte[] message, OutputStream out) throws IOException {		
		if (message.length > MAXMESSAGELENGTH)
			throw new IOException("Message Too Long");
		
		// 以big-endian顺序写入长度信息--无符号short型整数
		// message.length >> BYTESHIFT将高8位右移后与0xff相与后写入
		out.write((message.length >> BYTESHIFT) & BYTEMASK);
		out.write(message.length & BYTEMASK);
		out.write(message);
		out.flush();
	}

	public byte[] nextMsg() throws IOException {
		int length;
		try {
			// readUnsignedShort读取两个字节，将它们作为big-endian整数进行解释，并已int返回它们的值			
			length = in.readUnsignedShort();
		} catch(EOFException e) {
			return null;
		}
		byte[] msg = new byte[length];
		// 阻塞等待，直到给定的数组完全填满
		in.readFully(msg);
		return msg;
	}

}
```

> [!warning] 原文拼写
> 注释中的 `DataInputStraem` 应为 `DataInputStream`；原始代码已按语料保留。

### 4.3 `frameMsg()` 逐行解读

1. 超过 `65535` 字节直接抛 `IOException`，保证长度可装入两个字节。
2. `(length >> 8) & 0xff` 取得高 8 位，`length & 0xff` 取得低 8 位，按大端写出。
3. 写完整 payload 并 `flush()`。消息可以包含任意字节，不需要扫描或转义。

可将前缀还原公式写为：

$$length = ((b_0 \mathbin{\&} 0xff) << 8) \;|\; (b_1 \mathbin{\&} 0xff)$$

### 4.4 `nextMsg()` 逐行解读

1. `readUnsignedShort()` 读取两个字节并按大端解释，返回 `int` 范围 `0..65535`。
2. 根据声明长度一次分配数组。
3. `readFully(msg)` 内部循环读取，直到数组填满；若流提前结束则抛 `EOFException`，不会悄悄返回半帧。

> [!warning] 前缀截断被误当正常 EOF
> `readUnsignedShort()` 读不到任何前缀字节和“只读到前缀第一个字节”都会抛 `EOFException`，当前 catch 一律返回 `null`。后者实际是损坏的半个长度字段，应与干净 EOF 区分。

### 4.5 边界与常量问题

- 注释说有效消息长度是 `1..65535`，代码没有拒绝空数组，因此实际接受 `0..65535`。
- `SHORTMASK=0xffff` 未被使用。
- 两字节前缀天然限制内存分配至 65535 字节，比无上限的 delimiter 扫描更容易防御恶意输入。
- `LengthFramer(InputStream)` 声明 `throws IOException`，但包装 `new DataInputStream(in)` 本身不抛该异常。

## 5 两种 Framer 的选择

| 问题 | `DelimFramer` | `LengthFramer` |
|---|---|---|
| payload 可否包含任意字节 | 不可包含 `\n`，除非增加转义 | 可以 |
| 是否需预知长度 | 不需要 | 发送前需要 |
| 接收端内存上限 | 当前无上限 | 最多 65535 字节 |
| 空消息 | `\n` 表示空帧 | `00 00` 表示空帧（代码实际允许） |
| 截断检测 | 部分 payload 后 EOF 会报错 | payload 截断会报错；半个前缀误判 EOF |
| 调试可读性 | 文本协议较直观 | 需查看二进制前缀 |

> [!note] 分层实践
> 先由 `Framer.nextMsg()` 从**TCP字节流**取出完整 `byte[]`，再交给业务 `Coder.fromWire()` 解析字段；发送方向则先编码后成帧。这样可以独立测试边界协议与业务协议。

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. `0x12345678` 的大端与小端字节顺序分别是什么？
> 2. `b & 0xff` 为什么能避免 Java byte 的符号扩展？
> 3. `Byte.SIZE` 与 `Byte.BYTES` 的单位分别是什么，误用会造成什么结果？
> 4. `encodeIntBigEndian()` 和 `decodeIntBigEndian()` 每轮如何移动和合并字节？
> 5. TCP 为什么必须成帧，而 UDP 数据报通常已有消息边界？
> 6. 一次 TCP `read()` 为什么不能视为一次消息读取？
> 7. `DelimFramer` 如何区分干净 EOF 与截断帧？
> 8. 分隔符出现在 payload 中时，当前实现如何处理？还有哪些替代方案？
> 9. 没有最大帧长的分隔符解析器有什么安全风险？
> 10. 两字节大端长度如何拆分、如何还原？
> 11. `readFully()` 与普通 `read(byte[])` 的关键差异是什么？
> 12. `LengthFramer` 对空消息的注释和实际代码有何矛盾？
> 13. 为什么只收到一个长度前缀字节后 EOF 不应返回 `null`？
> 14. 业务编解码器与 Framer 的职责应如何划分？

## 相关笔记

- [[TCP]]
- **UDP**
- **消息成帧**
- **粘包与半包**
- **大端序**
- **小端序**
- **字符编码**
- **位图**
- **DataInputStream**
- **DataOutputStream**
- **ByteBuffer**
- **应用层协议**



