---
title: "chapter3_2：投票消息与编解码"
source: "9d0681645531ace5.txt; 659a62f8db7c0e0e.txt; a6ac67df70544c1c.txt; a865cd61b4965979.txt"
author: ""
tags:
  - 后端开发
  - Java网络编程
  - 协议编解码
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 7155
---

# chapter3_2：投票消息与编解码

> [!abstract] 主线
> 本章用 `VoteMsg` 定义投票协议的领域模型，再分别以 `VoteMsgBinCoder` 与 `VoteMsgTextCoder` 实现**二进制协议**和**文本协议**，由 `VoteMsgCoder` 统一编解码契约。复习重点不是 JavaBean 写法，而是**业务不变量、线格式、字段边界、字节序、输入完整性与两种编码的取舍**。

## 目录概览

1. `VoteMsg.java`：消息语义、字段约束与可变对象风险。
2. `VoteMsgBinCoder.java`：定长二进制帧及位标志。
3. `VoteMsgCoder.java`：协议实现的公共接口。
4. `VoteMsgTextCoder.java`：ASCII 文本线格式与解析。

## 1 VoteMsg.java：投票消息领域模型

### 1.1 作用

`VoteMsg` 是编解码器共享的**领域模型**，表示“查询/投票请求”或“服务器响应”。它只保存消息状态，不负责网络 I/O；构造器承担第一层**参数校验**。

| 字段 | 类型 | 语义 | 约束 |
|---|---|---|---|
| `isInquiry` | `boolean` | 是否为查询消息 | 与 `isResponse` 独立存储，类内未限制组合 |
| `isResponse` | `boolean` | `true` 表示响应，`false` 表示请求 | 请求的计数应为 `0` |
| `candidateID` | `int` | 候选人编号 | 实际代码允许 `0..1000` |
| `voutCount` | `long` | 累计票数 | 构造时不得小于 `0` |
| `MAX_CANDIDATE_ID` | `int` | 候选人编号上限 | 常量值 `1000` |

> [!warning] 原文命名与注释问题
> 字段及访问器写成 `voutCount`，按语义应为 `voteCount`，这是贯穿后续编解码器的原文拼写。注释声称 `0 < candidateID <= 1000`，但判断是 `candidateID < 0`，所以 **`candidateID == 0` 会通过**；笔记保留代码事实，不替原文修正。

### 1.2 原始代码

```java
package com.sjw.socket.chapter3_2;

public class VoteMsg {
	private boolean isInquiry;

	private boolean isResponse;

	private int candidateID;

	private long voutCount;

	public static final int MAX_CANDIDATE_ID = 1000;

	public VoteMsg(boolean isResponse, boolean isInquiry, int candidateID,
			long voutCount) throws IllegalArgumentException {
		// 请求投票的投票计数必须是0
		if (voutCount != 0 && !isResponse) {
			throw new IllegalArgumentException("Request vote count must be zero");
		}
		// candidateID的范围  0<candidateID<=1000
		if (candidateID<0 || candidateID>MAX_CANDIDATE_ID) {
			throw new IllegalArgumentException("Bad Candidate ID: "+candidateID);
		}
		// 投票计数必须大于0
		if (voutCount < 0) {
			throw new IllegalArgumentException("Total must be >= zero"); 
		}
		this.candidateID = candidateID;
		this.isResponse = isResponse;
		this.isInquiry = isInquiry;
		this.voutCount = voutCount;
	}

	public void setInquiry(boolean isInquiry) {
		this.isInquiry = isInquiry;
	}

	public boolean isInquiry() {
		return isInquiry;
	}

	public void setResponse(boolean isResponse) {
		this.isResponse = isResponse;
	}

	public boolean isResponse() {
		return isResponse;
	}
	
	public void setCandidateID(int candidateID) throws IllegalArgumentException {
		// candidateID的范围  0<candidateID<=1000
		if (candidateID<0 || candidateID>MAX_CANDIDATE_ID) {
			throw new IllegalArgumentException("Bad Candidate ID: "+candidateID);
		}
		this.candidateID = candidateID;
	}
	
	public int getCandidateID() {
		return candidateID;
	}
	
	public void setVoutCount(long voutCount) {
		// 请求投票的投票计数必须是0
		if (voutCount != 0 && !isResponse) {
			throw new IllegalArgumentException("Request vote count must be zero");
		}
		this.voutCount = voutCount;
	}
	
	public long getVoutCount() {
		return voutCount;
	}
	
	

}
```

### 1.3 关键字段与方法逐行解读

1. 第 4～10 行定义四个可变实例字段；没有 `final`，因此对象创建后仍可改变协议语义。
2. 第 12 行把候选人上限固定为 `1000`，供构造器、setter 和编解码器共同验证。
3. 第 14～31 行构造器依次检查“请求计数必须为零”“候选人范围”“计数非负”，验证通过后才赋值，避免构造出部分初始化对象。
4. `setCandidateID()` 重复候选人范围检查；`setVoutCount()` 只检查请求计数是否为零，却**漏掉了负数检查**。
5. `setResponse()` 与 `setInquiry()` 不重新校验其他字段，调用顺序可破坏构造器建立的不变量。

> [!note] 不变量的真实边界
> 构造 `new VoteMsg(true, false, 1, 10)` 合法；随后调用 `setResponse(false)`，对象就变成“请求携带 10 票”，但不会抛异常。同样，响应对象调用 `setVoutCount(-1)` 也会通过。该类适合教学示例，不适合作为不受信任输入的最终安全边界。

### 1.4 易错点与同类实现对比

| 实现方式 | 优点 | 风险 |
|---|---|---|
| 当前可变 JavaBean | 编解码器赋值直观 | setter 顺序可破坏不变量；并发共享需同步 |
| 不可变值对象 | 构造后状态稳定，天然更利于**线程安全** | 解码时需一次收齐全部字段 |
| `record` + compact constructor | 样板代码少，集中校验 | 依赖较新 Java 版本 |

> [!warning] 边界校验不能只靠模型
> 网络数据属于不可信输入。解码器应先验证长度、格式和数值范围，再调用构造器；不能假定收到的字节天然符合 `VoteMsg` 约束。

## 2 VoteMsgBinCoder.java：定长二进制编解码

### 2.1 作用与线格式

该类实现 `VoteMsgCoder`，通过 `DataOutputStream`/`DataInputStream` 在 Java 基本类型与**字节流**之间转换。请求消息写 4 字节，响应消息额外写 8 字节票数，按代码实际长度为 12 字节。

| 偏移 | 长度 | 字段 | 编码 |
|---|---:|---|---|
| 0 | 2 字节 | magic + flags | `short`；高 6 位为 `010101`，低位承载 response/inquiry |
| 2 | 2 字节 | `candidateID` | 有符号 `short`，业务范围 `0..1000` |
| 4 | 8 字节 | `voutCount` | 仅响应存在，`long` |

`MAGIC=0x5400`，`MAGIC_MASK=0xfc00`；`RESPONSE_FLAG=0x0200`，`INQUIRE_FLAG=0x0100`。`DataOutputStream` 默认使用**大端序**，因此双方必须遵守相同**网络字节序**。

> [!warning] 原文长度常量与代码不一致
> `MIN_WIRE_LENGTH=4` 与请求长度一致；但 `MAX_WIRE_LENGTH=16` 和实际写入的 `2 + 2 + 8 = 12` 字节不一致，而且该常量未用于校验。这里显式记录矛盾，不推测缺失的 4 字节用途。

### 2.2 原始代码

```java
package com.sjw.socket.chapter3_2;

import java.io.*;

/*
 * 二进制方式对消息进行编码
 * 
 * 与基于文本相反，使用固定字节长度的消息。每个消息由一个特殊字节开始，该字节最高六位是一个
 * “魔术”值010101，该字节最低两位对两个布尔值进行编码。消息的第二字节总是0，第三、四自字节
 * 包含candidateID值。只有响应消息的最后8个字节才包含选票总数信息
 */
public class VoteMsgBinCoder implements VoteMsgCoder {
	public static final int MIN_WIRE_LENGTH = 4;

	public static final int MAX_WIRE_LENGTH = 16;

	public static final int MAGIC = 0x5400;

	public static final int MAGIC_MASK = 0xfc00;

	public static final int MAGIC_SHIFT = 8;

	public static final int RESPONSE_FLAG = 0x0200;

	public static final int INQUIRE_FLAG = 0x100;

	public byte[] toWire(VoteMsg msg) throws IOException {
		/*
		 * 对于需要转换为二进制形式的消息，一般先使用DataOutputStream对其类型写入
		 * 在通过被包装的ByteArrayOutputStream得到二进制字节序列形式
		 */
		ByteArrayOutputStream byteStream = new ByteArrayOutputStream();
		DataOutputStream out = new DataOutputStream(byteStream);

		short magicAndFlags = MAGIC;
		if (msg.isInquiry()) {
			magicAndFlags |= INQUIRE_FLAG;
		}
		if (msg.isResponse()) {
			magicAndFlags |= RESPONSE_FLAG;
		}
		out.writeShort(magicAndFlags);

		out.writeShort((short) msg.getCandidateID());
		if (msg.isResponse()) {
			out.writeLong(msg.getVoutCount());
		}
		out.flush();
		byte[] data = byteStream.toByteArray();
		return data;
	}

	public VoteMsg fromWire(byte[] input) throws IOException {
		if (input.length < MIN_WIRE_LENGTH) {
			throw new IOException("Runt Message");
		}
		ByteArrayInputStream bs = new ByteArrayInputStream(input);
		DataInputStream in = new DataInputStream(bs);

		int magic = in.readShort();
		if ((magic & MAGIC_MASK) != magic) {
			throw new IOException("Bad Magic #: "
					+ ((magic & MAGIC_MASK) >> MAGIC_SHIFT));
		}
		boolean resp = ((magic & RESPONSE_FLAG) != 0);
		boolean inq = ((magic & INQUIRE_FLAG) != 0);

		int candidateID = in.readShort();
		if (candidateID < 0 || candidateID > 1000) {
			throw new IOException("Bad candidateID: " + candidateID);
		}

		long count = 0;
		if (resp) {
			count = in.readLong();
			if (count < 0)
				throw new IOException("Bad Vote count: " + count);
		}
		return new VoteMsg(resp, inq, candidateID, count);
	}

}
```

### 2.3 `toWire()` 逐步解读

1. `ByteArrayOutputStream` 在内存中收集字节，`DataOutputStream` 提供 `writeShort()`、`writeLong()`。
2. `magicAndFlags` 从 `0x5400` 开始，用位或 `|=` 写入 inquiry/response 标志，避免增加独立字段。
3. 候选人 ID 强转为 `short` 后写 2 字节；当前模型上限 1000，不会溢出。
4. 只有响应写 `long` 票数，所以请求与响应长度不同。
5. `flush()` 后调用 `toByteArray()` 得到可发送的独立字节数组。

### 2.4 `fromWire()` 逐步解读

1. 先拒绝少于 4 字节的“Runt Message”。
2. 读取前 2 字节并提取 magic、response、inquiry。
3. 读取候选人 ID，拒绝小于 0 或大于 1000 的值。
4. 若为响应，再读取 8 字节票数并拒绝负值；请求计数保持 0。
5. 最终交给 `VoteMsg` 构造器再次校验，形成“解码层 + 模型层”两道防线。

> [!warning] magic 校验疑似原文缺陷
> 代码使用 `(magic & MAGIC_MASK) != magic`。一旦 response 或 inquiry 位为 1，掩码运算会清掉这些位，结果自然不再等于原值，合法带标志消息可能被判为 `Bad Magic`。常见写法应是比较掩码结果与 `MAGIC`，但此处只标注问题，不改写原始代码。

### 2.5 完整性与同类实现对比

- 响应只检查“至少 4 字节”，随后 `readLong()` 遇截断会抛 `EOFException`；功能上能失败，但错误信息不够精确。
- 请求输入即使多出尾随字节也会被接受，因为没有检查 `input.length == 4/12` 或剩余字节数。
- 二进制格式紧凑、解析无需分隔符扫描，但可读性和手工调试性弱于文本格式。
- 固定字段宽度便于做**消息边界**校验，也要求协议升级时明确版本或兼容策略。

## 3 VoteMsgCoder.java：统一编解码契约

### 3.1 作用

`VoteMsgCoder` 把抽象消息 `VoteMsg` 与具体线格式分离：调用方只依赖 `toWire()` 和 `fromWire()`，可以在二进制、文本实现间切换。这是[[策略模式]]式的轻量设计，也是**依赖倒置**在协议层的直接应用。

### 3.2 原始代码

```java
package com.sjw.socket.chapter3_2;

import java.io.IOException;

/*
 *  * 3.4 Java特定编码
 * 如果知道通信双发都是用java实现，且对协议有完全控制权，那么就可以使用RMI或者Serializable接口工具。
 * 但在实际应用中，这些工具不一定比“实现自己的方法”更简单、高效。因为：
 * 首先，它们是很笼统的工具，通信开销上不能是最高效的。java序列化对象其包含的信息在java虚拟机外毫无
 * 用处。
 * 其次，Serializable接口不能用于已经定义了不同传输格式的情况--如一个标准协议
 * 最后，用户必须自己实现序列化接口，容易出错
 * 
 * 
 * 
 * 
 *  对投票消息进行序列化和反序列化
 *  
 *  两种实现：基于文本的编码方式和基于二进制的编码方式
 *  如果可以确定一直不变得使用一种编码方式，可以将toWire和fromWire放在VoteMsg中实现，而不用
 *  单独创建接口和实现类，这样去强调抽象表示和编码细节是相互独立的。
 */
public interface VoteMsgCoder {
	// 根据一个特定协议将消息转换成一个字节序列
	byte[] toWire(VoteMsg msg) throws IOException;
	// 对给定的字节序列进行解析，并根据信息的内容构造出信息类的实例
	VoteMsg fromWire(byte[] input) throws IOException; 
}
```

> [!note] 两个方法的责任
> `toWire(VoteMsg)` 负责“对象 → 协议字节”，`fromWire(byte[])` 负责“协议字节 → 已校验对象”。二者都声明 `IOException`，让格式错误、截断和底层 I/O 风格异常统一进入调用方的错误处理路径。

### 3.3 Java 原生序列化与自定义协议

| 方案 | 跨语言 | 开销 | 既有协议兼容 | 演进控制 |
|---|---|---|---|---|
| `Serializable` | 差，携带 Java/JVM 特定信息 | 通常较高 | 不适合已有标准线格式 | 易受类结构和 `serialVersionUID` 影响 |
| **RMI** | 主要面向 Java 体系 | 框架开销较多 | 不用于任意标准协议 | 受 RMI 模型约束 |
| 自定义 `VoteMsgCoder` | 可按规范跨语言 | 可精确控制 | 可以实现既有协议 | 需自行处理边界、版本与校验 |

> [!warning] 原文表述问题
> 注释中的“通信双发”应为“通信双方”，“一直不变得使用”应为“一直不变地使用”。这些属于原文笔误；代码接口本身不受影响。

### 3.4 设计边界

- 接口接收完整 `byte[]`，不负责从 TCP 流切帧；**消息成帧**应由上一层完成。
- 接口没有版本参数、字符集参数或最大消息限制，具体实现必须自行固定协议规则。
- 若产品永远只有一种格式，可把方法放入 `VoteMsg`；独立接口的价值在于测试替身与多编码实现，而不是为了抽象而抽象。

## 4 VoteMsgTextCoder.java：ASCII 文本编解码

### 4.1 作用与线格式

该类用空格分隔 token，以 `US-ASCII` 编码字符串。magic 字符串 `Voting` 用于从其他输入中识别投票协议；`v`/`i` 区分投票与查询，`R` 标记响应。

```text
请求：Voting <v|i> <candidateID> <count>
响应：Voting <v|i> R <candidateID> <count>
```

按 `toWire()` 的实际行为，请求也会写最后的 `count`（模型约束其为 0）；但 `fromWire()` 在请求分支不读取该 token，而是直接把计数设为 0。

### 4.2 原始代码

```java
package com.sjw.socket.chapter3_2;

import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.Scanner;

/*
 * 
 * 文本方式对消息进行编码
 * 消息开头是一个魔术字符串，即一个字符序列。用于将投票消息和其他垃圾消息区分
 * 
 * 投票/查询值为：'v‘表示投票，'i'表示查询消息。消息的状态，即是否为服务器响应，由字符'R'表示
 * 状态后面是候选人ID，其后是选票总数，它们都被编码成十进制
 * 
 */
public class VoteMsgTextCoder implements VoteMsgCoder {
	public static final String MAGIC = "Voting";

	public static final String VOTESTER = "v";

	public static final String INQSTR = "i";

	public static final String RESPONSESTR = "R";

	public static final String CHARSETNAME = "US-ASCII";

	public static final String DELIMSTR = " ";

	public static final int MAX_WIRE_LENGTH = 2000;
	
	public byte[] toWire(VoteMsg msg) throws IOException {
		// MAGIC是魔术字符串，表明这是一个投票信息而不是网络上其他输入
		String msgString = MAGIC + DELIMSTR
				+ (msg.isInquiry() ? INQSTR : VOTESTER) + DELIMSTR
				+ (msg.isResponse() ? RESPONSESTR + DELIMSTR : "")
				+ Integer.toString(msg.getCandidateID()) + DELIMSTR
				+ Long.toString(msg.getVoutCount());
		byte[] data = msgString.getBytes(CHARSETNAME);
		return data;
	}

	public VoteMsg fromWire(byte[] input) throws IOException {
		ByteArrayInputStream msgStream = new ByteArrayInputStream(input);
		// 根据空白符一个一个读取字符
		Scanner s = new Scanner(new InputStreamReader(msgStream, CHARSETNAME));

		boolean isInquiry;
		boolean isResponse;
		int candidateID;
		long voutCount;
		String token;

		try {
			token = s.next();
			// 首先检查是否为一个投票消息
			if (!token.equals(MAGIC)) {
				throw new IOException("Bad Magic String: " + token);
			}

			token = s.next();
			if (token.equals(VOTESTER)) {
				isInquiry = false;
			} else if (!token.equals(INQSTR)) {
				throw new IOException("Bad vote/inq indicator " + token);
			} else {
				isInquiry = true;
			}

			token = s.next();
			if (token.equals(RESPONSESTR)) {
				isResponse = true;
				token = s.next();
			} else {
				isResponse = false;
			}

			candidateID = Integer.parseInt(token);
			if (isResponse) {
				token = s.next();
				voutCount = Long.parseLong(token);
			} else {
				voutCount = 0;
			}
		} catch (IOException ioe) {
			throw new IOException("Parse error. . .");
		}
		return new VoteMsg(isResponse, isInquiry, candidateID, voutCount);
	}



}
```

### 4.3 `toWire()` 逐步解读

1. 以 `Voting` 起始，避免把任意文本误当协议消息。
2. 三元表达式写 `i` 或 `v`；若为响应，再插入 `R`。
3. `candidateID` 和 `voutCount` 用十进制字符串表示，字段间固定一个空格。
4. 最后显式以 `US-ASCII` 转字节，避免依赖平台默认**字符集**。

### 4.4 `fromWire()` 逐步解读

1. `Scanner` 默认按空白切 token，因此连续空格、换行或制表符都可作为分隔。
2. 首 token 必须为 `Voting`；第二个必须为 `v` 或 `i`。
3. 第三个 token 若为 `R`，再读候选人 ID；否则第三个 token 本身就是候选人 ID。
4. 仅响应读取票数；请求直接令 `voutCount=0`。
5. `new VoteMsg(...)` 最后验证候选人和计数业务规则。

> [!warning] 异常捕获不完整
> `catch` 只处理代码主动抛出的 `IOException`。缺少 token 的 `NoSuchElementException`、数字格式错误的 `NumberFormatException`、模型校验产生的 `IllegalArgumentException` 都会直接逸出，与接口表现不一致；而被捕获的 `IOException` 又丢失了原始错误原因。

> [!warning] 长度常量没有形成防线
> `MAX_WIRE_LENGTH=2000` 从未在 `toWire()` 或 `fromWire()` 使用。超长输入仍会交给 `Scanner`，协议层并未真正实施 2000 字节上限。

### 4.5 文本与二进制实现对比

| 维度 | `VoteMsgTextCoder` | `VoteMsgBinCoder` |
|---|---|---|
| 可读性 | 可直接查看和手工构造 | 需十六进制工具 |
| 长度 | 数字位数变化，较冗长 | 请求 4 字节、响应实际 12 字节 |
| 解析成本 | token 扫描 + 十进制转换 | 固定偏移读取基本类型 |
| 边界 | 依赖外层成帧或完整数组 | 同样依赖外层提供完整数组 |
| 互操作 | 明确 ASCII 后易跨语言 | 需明确大端序和字段宽度 |
| 当前缺陷 | 忽略请求尾部 token，异常类型不统一 | magic 比较疑似错误，最大长度不一致 |

> [!note] 协议分层结论
> `Framer` 解决“从连续 TCP 字节流切出一条消息”，`VoteMsgCoder` 解决“一条消息如何解释为字段”，`VoteMsg` 解决“字段组合是否合法”。三层职责不能混淆。

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. `VoteMsg` 的四个字段分别表示什么，构造器建立了哪些不变量？
> 2. 为什么注释中的候选人范围与代码真实范围不一致？`candidateID=0` 是否合法？
> 3. 哪两个 setter 调用场景会破坏构造器已经建立的不变量？
> 4. 二进制请求与响应按实际代码各占多少字节？为什么 `MAX_WIRE_LENGTH=16` 值得警惕？
> 5. `MAGIC_MASK`、`RESPONSE_FLAG`、`INQUIRE_FLAG` 分别怎样参与首个 `short`？
> 6. 当前 magic 校验为什么可能拒绝合法的 inquiry/response 消息？
> 7. `VoteMsgCoder` 为什么比把两个方法直接塞进 `VoteMsg` 更利于扩展和测试？
> 8. 为什么 Java `Serializable` 不适合实现一个既有的跨语言标准协议？
> 9. 文本请求和响应的 token 顺序分别是什么？
> 10. `toWire()` 与 `fromWire()` 对请求尾部票数的处理为何不对称？
> 11. 文本解码有哪些异常不会被当前 `catch (IOException)` 捕获？
> 12. 文本协议与二进制协议在长度、可读性、解析成本和互操作性上如何取舍？

## 相关笔记

- **Java Socket**
- **应用层协议**
- **协议编解码**
- **二进制协议**
- **文本协议**
- **网络字节序**
- **消息成帧**
- [[JavaIO]]
- **参数校验**
- **不可变对象**
- [[策略模式]]
- **异常处理**



