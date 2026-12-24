---
title: "chapter2_3：UDP 回显、超时与重试"
source: "2bf297f45cf8217f.txt; c1edb5f2c8a8a02f.txt"
author: ""
tags:
  - 后端开发
  - Java网络编程
  - UDP
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 7852
---

# chapter2_3：UDP 回显、超时与重试

> [!abstract] 主线
> 本章通过 `UDPEchoClientTimeout` 和 `UDPEchoServer` 展示**UDP**的完整回显链路：客户端把目的地址放入每个**数据报**，以接收超时和有限重试应对丢包；服务端复用接收包中的源地址原路回送。重点是消息边界、缓冲区长度、来源校验以及 UDP“不保证送达、顺序和去重”的应用层责任。

## 目录概览

1. `UDPEchoClientTimeout.java`：发送、超时、重试和响应来源验证。
2. `UDPEchoServer.java`：绑定端口、循环接收并原包回显。

## 1 UDPEchoClientTimeout.java：带超时的 UDP 回显客户端

### 1.1 作用与通信流程

客户端向 `192.168.1.101:1551` 发送“你好”，在每次发送后阻塞等待响应；超过 `TIMEOUT` 后重发，最多经历 `MAXTRIES` 次超时。与[[TCP]]不同，`DatagramSocket` 创建时不必指定远端，每个 `DatagramPacket` 都自带地址和端口。

```text
创建 DatagramSocket
  → 设置 SO_TIMEOUT
  → 构造发送包与接收包
  → send（不等待连接建立）
  → receive（最多等待超时时间）
  → 校验来源 / 超时则重试
  → 输出结果并 close
```

| 常量/参数 | 代码值 | 作用 |
|---|---:|---|
| `TIMEOUT` | `300` ms | `receive()` 的等待上限（非精确实时保证） |
| `MAXTRIES` | `5` | 最多容忍 5 次超时；每次超时前都已发送一次 |
| 服务端地址 | `192.168.1.101` | 固定目标 IP |
| 服务端端口 | `1551` | 固定目标 UDP 端口 |

> [!warning] 原文注释与代码矛盾
> 注释说“最多阻塞 3 秒”，代码却是 `TIMEOUT = 300`，即 **300 毫秒**。注释还写“最多重发 5 次”，实际循环总共最多发送 5 次：首次发送后若超时，剩余 4 次再次发送。

### 1.2 原始代码

```java
package com.sjw.socket.chapter2_3;

import java.io.IOException;
import java.io.InterruptedIOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;

/*
 * UDP协议不同于TCP协议的端到端服务，它只实现两个功能
 * a.在IP协议的基础上添加另一层地址(端口)
 * b.对数据传输过程种可能产生的数据错误进行检查，并抛弃已损坏的数据
 * 
 * UDP套接字使用前不需要连接，它的通信类似于邮件通信，TCP协议类似电话
 * 
 * 每条信息(datagram,即数据报文)负载了自己的地址信息，与其它信息相互独立。
 * 
 * UDP套接字一旦被创建，就可以连续的向不同地址发送信息，或者从任何地址接受
 * 信息
 * 
 * UDP套接字于TCP不同之处：
 * a.UDP保留边界信息。这个特性使应用程序在接收信息时，从某方面来说比使用TCP套接字更简单。
 * b.UDP套接字的程序必须准备处理信息的丢失和重排
 * 
 * UDP优势：
 * 效率--对于传送少量数据，TCP建立连接至少就要传输其两倍的信息量(还有两倍的往返
 * 延迟时间)
 * 灵活性
 * 
 * 
 * 
 */
public class UDPEchoClientTimeout {
	private static final int TIMEOUT = 300;

	private static final int MAXTRIES = 5;

	/*
	 * 典型的UDP客户端主要执行以下三步：
	 * 1.创建一个DatagramSocket实例，可以选择对本地地址和端口设置
	 * 2.使用其send和receive方法通信
	 * 3.通信完成后close
	 * 
	 * 与Socket类不同，DatagramSocket实例在创建时不指定目的地址。在数据交换时，TCP在关闭之前只能和
	 * 相连接的套接字关联通信。而UDP进行通信之前不需要建立连接，每个数据报文都可以发送或接收不同的目的
	 * 地址
	 * 
	 * 
	 */
	public static void main(String[] args) throws Exception {
		InetAddress serverAddress = InetAddress.getByName("192.168.1.101");
		int srvPort = 1551;
		byte[] bytesToSend = "你好".getBytes();

		/*
		 * DatagramSocket：创建
		 * DatagramSocket()
		 * DatagramSocket(int localPort)
		 * DatagramSocket(int localPort, InetAddress localAddr)
		 * 分别或同时设置本地端口和地址。如果端口没指定或指定为0，使用任何可用本地端口。如果没指定地址，
		 * 数据包可以接收发送向任何本地地址的数据报文。
		 * 
		 * DatagramSocket：连接与关闭
		 * void connect(InetAddress remoteAddr, int remotePort)
		 * void connect(SocketAddress remoteAddr)
		 * void disconnect()
		 * void close()
		 * connect设置套接字的远程地址和端口。一旦连接成功，该套接字就只能于指定的地址和端口进行通信，
		 * 任何向其它地址发送报文都将抛异常。套接字也只接受从指定地址和端口发送的报文，从其它地址接受
		 * 的报文被忽略。注意，连接仅仅是本地操作。而不是TCP中数据包交换
		 * 
		 * close()：表明该套接字不再使用，之后任何发送和接受数据的尝试都将抛出异常
		 * 
		 * 如果connect的地址信息和DatagramPacket中的地址信息不同，则抛出异常
		 * 
		 */
		DatagramSocket socket = new DatagramSocket();
		/*
		 * 由于UDP协议会导致数据报文丢失。回顾TCP例子，客户端发送字符串后将在read方法上阻塞等待响应。
		 * 如果在UDP中使用相同策略，则数据报文丢失后，客户端会永远阻塞在receive方法上。为避免此问题使用
		 * setSoTimeout设置超时时间解决，超时后抛出InterruptedIOException。超时时间不是精确的，receive的
		 * 阻塞时间可能比超时时间要长
		 * a.客户端向服务器端发送字符串
		 * b.在receive方法上最多阻塞3秒，在超时前没收到响应则重发请求(最多重发5此)
		 * c.终止客户端
		 */
		socket.setSoTimeout(TIMEOUT);

		/*
		 * DatagramPacket
		 * UDP交换的是一种数据报文，在JAVA中表示为DatagramPacket实例
		 * 
		 * 发送时传递给DatagramSocket的send方法作为参数，接收时先创建一个DatagramPacket
		 * 实例，在该实例中预先分配一些空间(一个字节数组byte[])。然后把该实例作为参数传递给
		 * DatagramSocket的receive方法
		 * 
		 * DatagramSocket理论上UDP报文的最大长度为65536字节，但是实际上，
		 * 大多数系统限制了数据报的长度为8192字节
		 * 
		 * DatagramPacket中除需传递的信息外，还有地址和端口信息。其含义取决于该数据报文是
		 * 被发送还是接受：
		 * 若是发送报文，地址则是指明了目的地址和端口(创建时指定)
		 * 若是接收报文，地址则是指明了所接收信息的源地址(创建时不指定，从receive方法中获取)
		 * 
		 * DatagramPacket：创建
		 * DatagramPacket(byte[] data, int length)
		 * DatagramPacket(byte[] data, int offset, int length)
		 * DatagramPacket(byte[] data, int length, InetAddress remoteAddr, int remotePort)
		 * DatagramPacket(byte[] data, int offset, int length, InetAddress remoteAddr, int remotePort)
		 * DatagramPacket(byte[] data, int length, SocketAddress socketAddr)
		 * DatagramPacket(byte[] data, int offset, int length, SocketAddress socketAddr)
		 * 
		 * 以上构造函数都可以创建一个数据部分被包含在指定的字节数组中的数据报文，
		 * 
		 * 前两种形式的构造函数主要用来创建接收端的DatagramPacket实例，因为没有指定目的地址，
		 * 后四种创建发送端的DatagramPacket实例
		 * 
		 * 如果指定了offset，数据报文的数据部分将从字节数组的指定位置发送或接收数据。length指定
		 * 了字节数组中在发送时要传输的字节数，或在接收时所能接收的最多字节数。length可能比data
		 * .length小，但不能大
		 * 
		 * DatagramPacket：地址处理
		 * InetAddress getAddress():
		 * int getPort()
		 * void setAddress(InetAddress addr)		 
		 * void setPort(int port)
		 * SocketAddress getSocketAddress()
		 * void setSocketAddress(SocketAddress socketAddr)
		 * 除DatagramPacket构造函数外，以上方法也能访问和修改DatagramPacket的地址信息
		 * 
		 * DatagramPacket：处理数据
		 * int getLength()
		 * void setLength(int length)
		 * void getOffset()
		 * byte[] getData()
		 * void setData(byte[] data)
		 * void setData(byte[] buffer, int offset, int length)
		 * 
		 * 前两个方法返回和设置数据报文中数据部分的内部长度。此内部长度也可通过构造函数length设定，
		 * 当通过setLength设定时。若试图设定的比关联的缓冲区(data)大小更大时，抛异常
		 * DatagramSocket的receive在两个方面使用内部长度：接收时，用来指定接收到的将被复制到缓冲区
		 * 的消息的最长字节数，在接收完成后，用来指示实际存入缓冲区的字节数
		 * 
		 * getOffset返回偏移量。没有setOffset，不过可以使用setData设置偏移量
		 * 
		 * getData()返回与数据报文相关联的字节数组的一个引用，而关联则是通过DatagramPacket构造函数
		 * 或setData完成。
		 * 
		 * setData的第一种形式将整个字节数组作为缓冲区，第二种形式把字节数组从offset到offset+length-1
		 * 作为缓冲区。每次调用第二种setData方法都将更新内部偏移量和长度
		 * 
		 */
		DatagramPacket sendPacket = new DatagramPacket(bytesToSend,
				bytesToSend.length, serverAddress, srvPort);
		DatagramPacket receivePacket = new DatagramPacket(
				new byte[bytesToSend.length], bytesToSend.length);

		int tries = 0;
		boolean receiveResponse = false;
				
		do {
			// 该方法不阻塞
			socket.send(sendPacket);
			try {
				socket.receive(receivePacket);
				// 由于数据报文可能发送自任何地址，需要验证所接收的数据报文，检查与发送地址是否相同
				if (!receivePacket.getAddress().equals(serverAddress)) {
					throw new IOException("收到的报文来自未知的源");
				}
				receiveResponse = true;
			} catch (InterruptedIOException ex) {
				tries += 1;
				System.out.println("Timed out, " + (MAXTRIES - tries)
						+ "more tries...");
			}

		} while ((!receiveResponse) && (tries < MAXTRIES));


		if (receiveResponse) {
			System.out.println("Received: "
					+ new String(receivePacket.getData()));
		} else {
			System.out.println("No response -- giving up.");
		}
		socket.close();
	}

}
```

### 1.3 关键 API 与逐行逻辑

#### 1.3.1 `DatagramSocket` 的创建、连接和关闭

- `new DatagramSocket()` 绑定任意可用本地端口；指定端口 `0` 也表示由系统选择。
- UDP 的 `connect(remoteAddr, remotePort)` 是本地过滤与默认目标设置，不执行 TCP 式**三次握手**。
- connect 后只能向指定端点发送，也只接收该端点的数据报；`disconnect()` 可解除限制。
- `close()` 后继续 `send()`/`receive()` 会失败。

#### 1.3.2 `DatagramPacket` 的长度语义

- 发送包构造器中的 `length` 是实际发送字节数。
- 接收包构造器中的 `length` 是最多可接收字节数；`receive()` 返回后，`getLength()` 变成实际收到的长度。
- `getData()` 返回底层数组引用，不代表整块数组都是本次有效数据；正确解码应同时使用 `getOffset()` 与 `getLength()`。

> [!note] UDP 保留消息边界
> 一次 `send()` 对应一个数据报，一次 `receive()` 取一个数据报；如果接收缓冲区过小，超出的部分会被截断，而不是像 TCP 那样留待下一次读取。

#### 1.3.3 超时与重试循环

`socket.setSoTimeout(300)` 使阻塞的 `receive()` 超时后抛出 `InterruptedIOException`（常见具体子类为 `SocketTimeoutException`）。每次超时才增加 `tries`，成功响应立即令循环终止。

> [!warning] 重试会产生重复请求
> UDP 响应丢失时，服务器可能已处理第一次请求，客户端却会重发。回显操作无副作用，但真实写操作必须带 request ID，并在服务端实现**幂等性**或去重。

### 1.4 易错点

1. `"你好".getBytes()` 与 `new String(...)` 都使用平台默认字符集，跨环境可能乱码，应成对指定 UTF-8。
2. 接收缓冲区只有请求字节数，响应稍长即被截断。
3. 输出使用整个 `getData()`，没有按 `getLength()` 截取；复用较大缓冲区时会打印残留或 `\0`。
4. 来源校验只比较 IP，不比较 `receivePacket.getPort()` 与 `srvPort`，同一主机其他端口的数据也会被接受。
5. `IOException` 来源错误会直接抛出并跳过 `socket.close()`；生产代码宜用 try-with-resources。
6. 原文列出的 `void getOffset()` 签名有误，Java API 实际返回 `int`。

## 2 UDPEchoServer.java：单套接字循环回显

### 2.1 作用与服务端流程

服务端显式绑定端口 `1551`，用一个 `DatagramSocket` 和一个可复用 `DatagramPacket` 顺序处理所有客户端。`receive(packet)` 返回后，packet 同时包含有效负载、客户端 IP 和客户端端口；直接 `send(packet)` 就会把相同有效字节回送原端点。

```text
绑定 UDP 1551
  → 创建 255 字节接收缓冲区
  → receive(packet)
  → 从 packet 读取客户端 IP/端口
  → send(packet) 原路回显
  → setLength(255) 恢复下一次接收容量
  → 循环
```

### 2.2 原始代码

```java
package com.sjw.socket.chapter2_3;

import java.net.DatagramPacket;
import java.net.DatagramSocket;

/*
 * UDP协议保留了消息的边界信息：DatagramSocket的每一次receive方法调用最多只能接收调用一次send方法
 * 所发送的数据(TCP可以接收多次调用out.write发送的所有数据)。
	而且，不同receive方法调用绝不会返回同一个send调用所发送的信息
 * 
 * TCP套接字在write后，所有调用者都知道数据被复制到一个缓存区，数据可能被传输或等待传送中。缓冲区为了
 * 支持错误恢复机制
 * UDP协议由于不支持错误恢复机制，因此没有缓冲区。send调用时，数据已被发送到底层的传输通道中，并正在
 * 发送途中。
 * 
 * 消息到达后，TCP/UDP的read和receive方法返回前，数据储存在一个FIFO队列中。UDP的receive方法在一个缓冲
 * 区大小为n的DatagramPacket中调用，而接收队列中的第一条信息长度大于n，则receive方法只返回这条消息的前n
 * 个字节。超出部分的其他字节都自动被丢弃，而对接收程序也没有任何消息丢失的提示。出于这个原因，需要将
 * DatagramPacket设为最大长度65600左右保证安全
 * 
 *	DatagramPacket的getData()方法，该方法总是返回缓冲区的原始大小，忽略了实际数据的
 * 内部偏移量和长度信息。消息接收到DatagramPacket的缓冲区时，只是修改了存放消息数据
 *	的地址。例如：
 * 有一个20字节的buf数组被初始化为每个字节存放该字节在数组中的索引：
 * 0 1 2 3 4 5。。。20
 * 有一个DatagramPacket实例dg,将dg的缓冲区设置为buf数组的中间10个字节：
 * dg.setData(buf, 5, 10)
 * 有人向DatagramSocket的实例dgsocket发送一个包含8个字节的信息：
 * 41 42 43 44 45 46 47 48
 * 该消息接收到了dg中
 * dgsocket.receive(dg)
 * 此时调用dg.getData()方法将得到buf数组的原始引用，其内容变为:
 * 0 1 2 3 4 41 42 .... 48 13 14 15...20
 * 只有5-12字节被修改。因此，一般需要使用getOffset和getData重新将消息从dg中复制到一个新的数组， 
 * byte[] destBuf = Arrays.copyOfRange(dg.getData(), dg.getOffset(), dg.getOffset()+dg.getLength());
 * 
 * 每个数据报套接字上发送或接收的包都是单独编址和路由的。从一台计算机发送到另一台计算机上的多个包可能
 * 选择不同的路由，也可能按不同的顺序到达
 */
public class UDPEchoServer {
	// 只接受和发送前255个字符，超出部分将在套接字的具体实现中无提示丢失
	private static final int ECHOMAX = 255;

	public static void main(String[] args) throws Exception {
		int srvPort = 1551;
		
		// 与UDP客户端不同，服务器端必须显示设置端口。否则客户端不知道将报文发送至何处
		DatagramSocket socket = new DatagramSocket(srvPort);
		// 接收客户端报文同时发送回馈信息
		DatagramPacket packet = new DatagramPacket(new byte[ECHOMAX], ECHOMAX);

		while (true) {
			// UDP服务器为所有请求使用同一个套接字，这与TCP服务器不同。
			socket.receive(packet);			
			// 数据报文中包含客户端地址信息
			System.out.println("Handling Client at "
					+ packet.getAddress().getHostAddress() + " on Port "
					+ packet.getPort());
			// 由于数据报文中有客户端地址信息，因此send只是简单的传输之前接收到的数据报文
			socket.send(packet);
			/*
				每一个DatagramPacket实例都包含一个内部消息长度值，而该实例一接收到新消息，这个
				长度值都可能改变(以反映实际接收消息的字节数)。如果一个应用程序使用同一个Datagram
				Packet实例多次调用receive()方法，每次调用前都必须显示将消息内部长度值重置为缓冲区
				的实际长度值
			*/
			packet.setLength(ECHOMAX);
		}

	}

}
```

### 2.3 关键字段与方法逐行解读

1. `ECHOMAX=255` 是接收缓冲区容量，单位是**字节**而不是注释中的“字符”。多字节字符可容纳数量更少。
2. `new DatagramSocket(srvPort)` 把服务端绑定到固定端口；否则客户端没有稳定目标。
3. `new DatagramPacket(new byte[ECHOMAX], ECHOMAX)` 预分配接收空间。
4. `receive(packet)` 阻塞到一个数据报到达，同时把 packet 的内部长度改为本次实际长度，并填入源端点。
5. `send(packet)` 使用刚收到的源端点作为目的端点，只发送 packet 当前有效范围。
6. `packet.setLength(ECHOMAX)` 恢复接收上限。若漏掉，下一次接收容量会被上一个短报文的长度限制，造成意外截断。

> [!note] 复用 `DatagramPacket` 的关键
> 接收后 `getLength()` 从“可接收上限”变成“实际消息长度”。因此循环末尾重置长度不是优化，而是正确性要求。

### 2.4 偏移量示例

若底层数组长 20，调用 `packet.setData(buf, 5, 10)` 后接收 8 字节，则有效区间是 `[5, 13)`；`getData()` 仍返回完整 20 字节数组。提取消息应使用：

```java
byte[] destBuf = Arrays.copyOfRange(
    packet.getData(),
    packet.getOffset(),
    packet.getOffset() + packet.getLength()
);
```

### 2.5 易错点与事实校正

> [!warning] 原文最大长度说法不可靠
> 原文建议把 `DatagramPacket` 设为“65600 左右”，这超过 IPv4 数据报总长度 65535 的上限；UDP 有效负载还要扣除 IP 与 UDP 头。实际应用还应考虑**MTU**和 IP 分片，不能简单分配超大数组就称为“安全”。

- 原文“UDP 没有缓冲区”是过度简化；Java/操作系统仍可能维护套接字发送与接收缓冲，UDP 缺少的是 TCP 那套可靠重传、按序字节流语义。
- `ECHOMAX=255` 会静默截断更长数据报，应用没有协议字段判断原始长度，无法恢复被丢弃部分。
- 单线程循环一次只处理一个包，逻辑简单；高吞吐或耗时业务应把处理工作交给线程池，但仍可共享一个接收 socket 并谨慎管理 packet 数据副本。
- 无限循环没有正常关闭路径；异常会终止服务且 socket 未显式关闭。

## 3 UDP 与 TCP 回显对比

| 维度 | UDP 示例 | TCP 回显示例 |
|---|---|---|
| 连接 | 无需握手；可选本地 `connect()` | 先建立连接 |
| 数据语义 | 保留数据报边界 | 连续**字节流**，需自行成帧 |
| 服务端对象 | 一个 socket 可服务所有来源 | 监听 socket + 每连接一个 socket |
| 可靠性 | 可能丢失、重复、乱序 | 可靠、有序、无重复字节流 |
| 超时后行为 | 应用决定是否重试 | TCP 栈负责段级重传，应用仍可设读超时 |
| 包过大 | 接收缓冲不足时尾部丢弃 | 未读字节留在流中供后续读取 |

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. UDP 相比 TCP 保留了什么边界，又不保证哪三种传输性质？
> 2. `DatagramSocket.connect()` 为什么不是 TCP 式连接？它改变了哪些收发规则？
> 3. `TIMEOUT=300` 与原文“3 秒”有何矛盾？当前循环最多发送几次？
> 4. 为什么 UDP 客户端不能无限阻塞等待响应？
> 5. 重试为什么可能造成重复业务操作，如何用 request ID 和幂等处理？
> 6. 发送包与接收包构造器中的 `length` 含义有何不同？
> 7. 为什么解析接收包不能只用 `getData()`？
> 8. 当前客户端来源校验漏掉了哪个关键信息？
> 9. 服务端为何必须在每轮末尾调用 `packet.setLength(ECHOMAX)`？
> 10. 接收缓冲区小于数据报时，超出部分会怎样处理？
> 11. 为什么“65600 字节即可保证安全”的说法不成立？
> 12. UDP 服务端为何可以用一个 socket 回送多个客户端，而 TCP 通常需要每连接一个 socket？

## 相关笔记

- **UDP**
- [[TCP]]
- **Java Socket**
- **DatagramSocket**
- **DatagramPacket**
- **网络超时**
- **重试机制**
- **幂等性**
- **消息边界**
- **字符编码**
- **MTU**
- **IP 分片**

