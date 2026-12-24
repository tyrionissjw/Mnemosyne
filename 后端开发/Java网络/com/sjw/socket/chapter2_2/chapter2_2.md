---
title: "chapter2_2：地址解析与 TCP 回显"
source: "a746dbef3f00f7e0.txt; d17aa9e69139aa2d.txt; d55198bbdd5cf820.txt"
author: ""
tags:
  - 后端开发
  - Java网络编程
  - InetAddress
  - TCP
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 13231
---

# chapter2_2：地址解析与 TCP 回显

> [!abstract] 主线
> 本章从 `NetworkInterface` / `InetAddress` 枚举本机接口并解析域名，随后用 TCP 回显客户端和服务端串起连接建立、流式读写、EOF 与资源关闭。复习重点是 IPv4/IPv6 地址表示、DNS/反向解析的差异、TCP 不保留消息边界，以及示例中的默认字符集和输入结束条件。

## 目录概览

1. `IntetAddressExample.java`：网络接口、地址解析和可达性检测。
2. `TCPEchoClient.java`：连接、发送、半关闭与接收回显。
3. `TCPEchoServer.java`：监听、accept 和逐连接回显。

## 1 IntetAddressExample.java：接口与地址枚举

### 1.1 作用与协议分层

程序枚举主机网络接口及其 IPv4/IPv6 地址，再解析 `sougou.com` 的全部地址并输出 host name、数字地址、字符串形式和 canonical host name。

原文采用四层 TCP/IP 模型：

| 层 | 职责 | 示例 |
|---|---|---|
| 应用层 | 定义应用消息与交互 | HTTP、FTP、SMTP |
| 传输层 | 端到端进程通信 | TCP、UDP |
| 网络层 | 寻址与路由 | IP |
| 网络接口层 | 在具体链路上传输 IP 包 | 以太网/Wi-Fi 等 |

> [!warning] 类名拼写
> `IntetAddressExample` 明确缺少 `n`，应为 `InetAddressExample`。原文注释还多次出现 `IntetAddress`、`NetworkInterfaces`、`InterAddress` 等错误拼写，以下逐项标注。

### 1.2 原始代码

```java
package com.sjw.socket.chapter2_2;

import java.util.*;
import java.net.*;


/*
	1、TCP/IP是传输控制协议/网际互联协议，它是一个协议族，包括一系列协议：TCP、IP、UDP、SMTP、FTP等
	2、TCP/IP被看成4层模型，分为应用层、传输层、网络层、网络接口层
	应用层协议有：HTTP、FTP、SMTP等
	传输层：提供应用程序间通信，包括格式化信息流和提供可靠传输等。在这一层有TCP和UDP协议
	网络层：负责相邻计算机间通信，有IP协议，用于定义IP地址
	网络接口层：负责接收IP数据包并通过网络进行发送
	3、java Socket可以实现TCP和UDP两种不同协议类型的通信
*/
public class IntetAddressExample {
	


	/**
	 * @param args
	 * @throws Exception
	 */
	public static void main(String[] args) throws Exception {
		// 返回主机网络接口(网卡)对应的列表，NetworkInterface类代表网络接口
		Enumeration<NetworkInterface> interfacelist = NetworkInterface.getNetworkInterfaces();
		/*
		 * 即使主机没有任何其他网络接口，回环接口也总是存在的。因此，只有当一个主机根本没有网络子系统时列表才为空
		 */
		if (interfacelist == null) {
			System.out.println("没有找到网络接口");
		} else {
			while (interfacelist.hasMoreElements()) {
				NetworkInterface iface = interfacelist.nextElement();
				// 为接口返回一个本地名称：字母+数字，代表接口类型和具体实例。lo0(回环接口),et0(非回环接口)
				System.out.println("网络接口 " + iface.getName() + ":");
				// 返回该接口包含的IP地址，这个列表只能包含ipv4或ipv6,或混合
				Enumeration<InetAddress> addrList = iface.getInetAddresses();
				if (!addrList.hasMoreElements()) {
					System.out.println("\t(没有网络地址对应该网络接口)");
				}
				while (addrList.hasMoreElements()) {
					InetAddress address = addrList.nextElement();
					String v4v6flag = address instanceof Inet4Address ? "(v4)"
							: address instanceof Inet6Address ? "(v6)" : "(?)";
					System.out.print("\tAddress " + v4v6flag);
				}
			}
		}

		for (String host : new String[] { "sougou.com" }) {
			System.out.println(host + ":");
			/*
			 * 获取给定主机名/地址的相关列表(InetAddress的创建和访问)
			 * 
			 * 与其类似的Inet静态方法:
			 * InetAddress.getByName(host)、IntetAddress.getLocalHost()、InetAddress.getAllByName(host)
			 * getByName返回的地址是getAllByName方法返回的第一个IP地址
			 * 1.这些方法获得的实例用于传递给一个套接字方法指定一个主机； 2.host参数可以是域名，数字型地址
			 * 
			 */
			InetAddress[] addressList = InetAddress.getAllByName(host);
			for (InetAddress address : addressList) {
				// 返回一个适当长度(v4 4个字节大小，v6 16个字节大小)的字节数组，代表二进制地址
				for (int i = 0; i < address.getAddress().length; i++) {
					System.out.print(address.getAddress()[i] + " ");
				}
				/*
				 * InetAddress的字符串表示： 
				 * 1.toString()：返回形式如example.com/127.0.0.1 example.com/2000::620:1a30:85b2
				 * 
				 * 2.getHostAddress()：返回单一的数字型地址
				 * 
				 * 3.getHostName()：返回主机名。如果实例最初通过主机名创建，则直接返回该名字。否则，
				 * 通过系统配置的名字解析地址解析成名字。解析失败，返回数字型地址
				 * 
				 * 4.getCanonicalHostName()：返回主机名。总是尝试解析名字。如果不同名字映射到同一地址，
				 * 该方法返回的主机名可能与最初用于创建实例的主机名不同。解析失败，返回数字型地址。
				 *	
				 *	getCanonicalHostName()和getHostName区别
				 * ①前者得到的是主机名，后者得到的是主机别名
				 * ②之所以要使用主机别名，是因为有时主机名可能比较复杂，如Oracle官方网站的主机名bigip-otn-portal.oracle.com，
				 * 因此，为了使用户访问网站更方便，就增加了更简单的主机别名，如www.oracle.com。一个主机名可能对应多个主机别名，
				 * 如oracle.com也是Oracle的主机别名。在IE的地址栏中输入http:// bigip-otn-portal.oracle.com和http://oracle.com都
				 * 可以访问Oracle官方网站。但我们发现，有很多网站通过主机名无法访问，只有通过一些别名才能访问，如126只能通过
				 * www.126.com和126.com两个主机别名访问，而不能通过它的主机名zz-9-77-a8.bta.net.cn来访问。
				 * ③使用InetAddress getLocalHost()创建InetAddress对象：在这种情况下getCanonicalHostName方法和getHostName
				 * 方法得到的都是本机名。
				 * ④使用域名创建InetAddress对象：在前面已经讲过，使用域名创建InetAddress对象后，调用getHostName方法不会
				 * 访问DNS服务器，会得到主机名，但getCanonicalHostName方法就不一定了。这和DNS服务器的设置有关，可能得到主
				 * 机名也可能得到主机别名
				 * ⑤使用IP地址创建InetAddress对象：getCanonicalHostName方法和getHostName方法是完全一样的，也就是说，它
				 * 们得到的都是主机名，而不是主机别名。
				 */
				System.out.println("\t" + address.getHostName() + "/ "
						+ address.getHostAddress() + "/ " + address.toString()
						+ "/ " + address.getCanonicalHostName());
				
				/*
				 *   InetAddress:检测属性(对ipv4和ipv6都适用)
				 *   
				 *   isAnyLocalAddress():是否属于本地地址
				 *   isLinkLocalAddress():是否属于本地链接地址
				 *   isLoopbackAddress():是否属于回环地址
				 *   
				 *   isMulticastAddress():是否是一个多播地址
				 *   
				 *   isMc...():检测多播地址的各种范围(即到达该目的地的报文数据从它的起始地址开始，能传递的最远距离)
				 *   
				 *   isReachable(int timeout):系统尝试在timeout时间内不断发送数据报文以确定是否能和该主机交互报文
				 *   
				 *   isReachable(NetworkInterface netif, int ttl, int timeout):明确指发出的数据报文必须经过的网络接口，
				 *   ttl限制一个数据报文在网络上能够传输的距离(最大路由数)
				 *
				 *	 isReachable方法是通过连接主机的echo端口来确定客户端和服务端是否可连通。但在Internet上使用这
				 *   个方法可能会因为放火墙等因素而无法连通远程主机（实际上，远程主机是可以连通的），因此，
				 *	 isReachable在Internet上并不可靠。但我们可以将isReachable方法应用于局域网中。
				 *   
				 */
				address.isAnyLocalAddress();
				address.isLinkLocalAddress();
				address.isLoopbackAddress();
				address.isMulticastAddress();
				address.isReachable(3);
				address.isReachable(NetworkInterface.getNetworkInterfaces().nextElement(), 3, 3);				
			}
		}
		
		
		/*
		 * NetworkInterfaces: 创建、	获取信息
		 * static Enumeration<NetworkInterfaces> getNetworkInterfaces(): 获得的所有主机接口中，包括不能向
		 * 网络中其他主机发送消息的回环接口，本地链接地址。不能认为第一个接口的第一个地址一定能够访问互联网
		 * 需要通过IntetAddress的属性方法检测地址是和类型
		 * 
		 * staitc NetworkInterfaces getByIntetAddress(IntetAddress addr)
		 * static NetworkInterfaces getByName(String name)
		 * Enumeration<InterAddress> getInterAddresses()
		 * 
		 */
		

	}

}
```

### 1.3 关键字段与方法逐行解读

1. `NetworkInterface.getNetworkInterfaces()` 返回接口枚举；可能包含回环、链路本地、虚拟和未联网接口，顺序不代表优先级。
2. `iface.getInetAddresses()` 返回该接口绑定的 IPv4/IPv6 地址。
3. `instanceof Inet4Address/Inet6Address` 区分地址族。
4. `address.getAddress()` 返回网络地址原始字节：IPv4 长 4，IPv6 长 16；Java `byte` 有符号，直接打印会出现负数。
5. `InetAddress.getAllByName(host)` 执行名称解析并返回全部地址；`getByName()` 通常提供其中一个结果，顺序受 DNS/JVM/系统影响。
6. `getHostAddress()` 返回数字地址；`getHostName()` 可能复用创建时名称或执行反查；`getCanonicalHostName()` 尝试取得 fully qualified name，但结果依赖 DNS。
7. `isAnyLocalAddress()`、`isLinkLocalAddress()`、`isLoopbackAddress()`、`isMulticastAddress()` 检测地址属性。
8. `isReachable(timeout)` 与带接口/TTL 重载只提供探测结果，受 ICMP 权限、防火墙与系统实现影响。

> [!warning] 3 毫秒几乎没有诊断价值
> 两次 `isReachable` 的 timeout 都是 `3`，单位毫秒，不是秒。公网或普通局域网调度抖动都可能超过该值；返回 false 也不能证明主机不可达。

### 1.4 原文 API 拼写与认知风险

- `IntetAddress.getLocalHost()` 应为 `InetAddress.getLocalHost()`。
- 类型是 `NetworkInterface`（单数），不是 `NetworkInterfaces`。
- `getByIntetAddress` 应为 `getByInetAddress`。
- `getInterAddresses()` 应为 `getInetAddresses()`。
- `staitc` 应为 `static`，“放火墙”应为“防火墙”。
- canonical host name 不应简单等同“真实主机名”，host name 也不总是“别名”；两者由对象创建方式和正反向 DNS 决定。

> [!note] 可达性不是服务健康
> `isReachable()` 成功最多说明某种探测得到响应；失败可能是探测被过滤。判断服务可用应对目标 host/port 建立带超时连接，并执行应用层健康检查。

## 2 TCPEchoClient.java：TCP 回显客户端

### 2.1 作用与流程

客户端连接 `192.168.1.101:8111`，发送“你好”的字节，再循环读取，直到累计字节数等于发送长度。这个循环直接展示了 TCP 的**半包**语义。

```text
解析地址并 connect → 取得双向流 → write 全部请求
→ 循环 read 到 data.length → 解码并打印 → close
```

### 2.2 原始代码

```java
package com.sjw.socket.chapter2_2;

import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.net.InetAddress;
import java.net.InetSocketAddress;
import java.net.Socket;
import java.net.SocketException;
import java.net.UnknownHostException;

public class TCPEchoClient {
	public static void main(String[] args) throws UnknownHostException,
			IOException {
		String server = "192.168.1.101";
		String str = "你好";
		int port = 8111;
		
		// tcp套接字只发送和接受字节序列信息
		byte[] data = str.getBytes();
		/*
		 * 底层的TCP协议只能处理ip地址，如果给出的是主机名字，socket类具体实现的时候会
		 * 将其解析成相应的地址。若解析失败，则抛出异常
		 * 
		 * Socket创建：
		 * Socket(InetAddress remoteAddr, int remotePort)
		 * Socket(String remoteHost, int remotePort)
		 * Socket(InetAddress remoteAddr, int remotePort, InetAddr localAddr, int localPort)
		 * Socket(String remoteHost, int remotePort, InetAddr localAddr, int localPort)
		 * Socket()
		 * 前四个构造函数创建一个TCP套接字后，先连接到指定的远程地址和端口号上，再返回给
		 * 应用程序。
		 * 前两个构造函数没有指定本地地址和端口，因此将采用默认地址和可用端口，在多接口主机
		 * 上指定本地地址是有用的。
		 * 中间两个构造函数指：后两个参数表示要将套接字绑定到本地的地址和端口信息，前两个参数表示要连接的远程地址和端口
		 * 最后一个构造函数创建一个没有连接的套接字，使用它通信前，必须显示连接。 
		 * 		
		 */
		Socket socket = new Socket(server, port);
		System.out.println("Connected to Server ... sending echo string");
		
		/*
		 * 每个socket都关联一个InputStream(接收信息)和一个OutputStream(发送信息)
		 * 
		 * Socket操作：
		 * void connect(SocketAddress dest)
		 * void connect(SocketAddress dest, int timeout)
		 * InputStream getInputStream()
		 * OutputStream getOutputStream()
		 * void close()
		 * void shutdownInput()
		 * void shutdownOutput()
		 *  1.connect将使指定的终端打开一个TCP连接，SocketAddress代表套接字地址的一般形式，
		 *  它的子类InetSocketAddress是针对TCP/IP套接字的特殊形式。
		 *  2.通信使用输入输出流
		 *  3.close关闭关联的输入输出流，阻止进一步操作
		 *  4.shutdownInput关闭TCP流的输入端，任何没有读取的数据都将被舍弃，包括哪些已被套接字
		 *  缓存的数据、正在传输的数据以及将要到达的数据，后续的任何从套接字读取数据的尝试都将
		 *  抛出异常
		 *  5.shutdownOutput，对已经写入套接字的数据，将尽量保证能发送到另一端
		 */
		InputStream in = socket.getInputStream();
		OutputStream out = socket.getOutputStream();
		
		
		/*
		 * Socket:获取/检测属性
		 * IntetAddress getInetAddress()
		 * int getPort()
		 * InetAddress getLocalAddress()
		 * int getLocalPort()
		 * SocketAddress getRemoteSocketAddress()
		 * SocketAddress getLoacalSocketAddress()
		 * 
		 * 返回为SocketAddress的方法实际返回的都是一个InetSocketAddress,通过该实例的
		 * getAddress()和getPort()得到它封装的一个InetAddress和一个端口号
		 */
		InetSocketAddress addr = (InetSocketAddress)socket.getRemoteSocketAddress();
		InetAddress iaddr = addr.getAddress();
		int port1 = addr.getPort();
		socket.getLocalSocketAddress();
		
		/*
		 * InetSocketAddress: 创建与访问
		 * 
		 * InetSocketAddress(InetAddress addr, int port)
		 * InetSocketAddress(int port)
		 * InetSocketAddress(String hostName, int port)
		 * static InetSocketAddress createUnresolved(String host, int port)
		 * boolean isUnresolved()
		 * InetAddress getAddress()
		 * int getPort()
		 * String getHostName()
		 * String toString()
		 * 
		 * 1、InetSocketAddrss为地址和端口号提供了一个不可变的组合
		 * 2、InetSocketAddress(int port)当只接受端口号作为参数的构造函数时，将使用特殊的“任何”地址来创建实例，
		 *      这对于服务器非常有用
		 * 3、InetSocketAddress(String hostName, int port)尝试将主机名解析为ip地址
		 * 4、createUnresolved不对主机名进行解析而创建实例
		 * 5、isUnresolved对没有解析的或者解析失败的实例返回true
		 * 6、toString()形式：host/ip:port。没有解析的，返回host:port
		 * 7、即使写入失败也不会抛出异常，并且会一直阻塞直到写入操作系统或网络IO出现异常
		 */
		// out可以连续调用多次，只要socket没有关闭，多次调用都会发送
		//out.write("aaa".getBytes());
		out.write(data);
		

		int totalByteRcvd = 0;
		int bytesRcvd;
		// 重复从回馈服务器接收信息，重复执行接收过程，直到接收了于发送的字节数相等
		while (totalByteRcvd < data.length) {		
			/*
			 * in.read解释
			 * data：接收数据的字节数组
			 * totalByteRcvd：接收的第一个字节应该放入数组的位置
			 * data.length - totalByteRcvd：放入数组的最大字节数
			 * 
			 * read方法在没有可读数据时会阻塞等待，直到有新的数据可读，然后读取指定的最大
			 * 字节数，并返回实际放入数组的字节数(可能少于指定的最大字节数)
			 * 
			 * -1表示服务器端提前关闭了TCP连接
			 * 
			 * 为什么不用read(data)方法，而要用read(data, totalByte, data.length- totalByteRcvd)？
			 * 因为TCP协议不能确定read和write方法中发送信息的界限，回馈服务器可能对write的字符
			 * 串从多个块上接受该信息。即使字符串只存在于回馈服务器的一个块上，返回时，也会被TCP
			 * 协议分割成多个部分。因此read方法需要循环接受信息,组成一个连续的字节数组
			 */
			if ((bytesRcvd = in.read(data, totalByteRcvd, data.length
					- totalByteRcvd)) == -1)
				throw new SocketException("Connected Closed");
			totalByteRcvd += bytesRcvd;
		}
		System.out.println("Received: " + new String(data));
		socket.close();
	}

}
```

### 2.3 关键字段与方法逐行解读

1. `str.getBytes()` 把字符转为 TCP 可发送的字节，长度依平台默认字符集而变。
2. `new Socket(server, port)` 同步完成名称解析（若需要）、本地地址/端口选择与连接建立。
3. 每个 socket 暴露一个输入流和一个输出流；`close()` 关闭两者和连接。
4. `getRemoteSocketAddress()` 返回远端地址对象；示例强转 `InetSocketAddress` 后取 IP/port，但变量未继续使用。
5. `out.write(data)` 写全部请求字节到 socket 输出路径。
6. 循环的 offset 为 `totalByteRcvd`，剩余容量为 `data.length-totalByteRcvd`，直到拼满原长度。
7. 提前 EOF 抛 `SocketException("Connected Closed")`，否则用同一数组解码响应并关闭。

> [!note] 为什么复用 `data` 可行
> 请求已经由 `write()` 复制到输出路径后，数组可被接收数据覆盖；但异步写 API 下不能自然沿用这个假设。更清晰的代码仍可使用独立 receive buffer。

### 2.4 半关闭与地址对象

- `shutdownOutput()` 发送 TCP FIN 表示本端不再发送，仍可读取；适合以 EOF 标记请求结束的协议。
- `shutdownInput()` 丢弃接收方向数据并禁止后续读取，不等于通知对端业务成功。
- `InetSocketAddress` 是 host/address + port 的不可变组合；`createUnresolved()` 保留未解析 host，`isUnresolved()` 检查状态。
- 无参 `Socket` 配合 `connect(endpoint, timeout)` 可显式限制建连时间。

### 2.5 易错点与原文笔误

- `getBytes()` 和 `new String(data)` 未指定同一显式字符集，跨平台可能乱码。
- 无 read timeout，服务器无响应时会永久阻塞。
- 没有 try-with-resources，异常路径会泄漏 socket。
- 只按发送长度收响应，协议若变长/变短就会截断或阻塞；通用协议需成帧。
- 原文“写入失败也不会抛异常”错误；`OutputStream.write()` 声明并可能抛 `IOException`，只是部分网络失败可能延迟到后续 I/O 才暴露。
- `IntetAddress`、`InetAddr`、`getLoacalSocketAddress`、`InetSocketAddrss` 均为拼写错误，分别应为 `InetAddress`、`InetAddress`、`getLocalSocketAddress`、`InetSocketAddress`。

## 3 TCPEchoServer.java：迭代式 TCP 回显服务端

### 3.1 作用与流程

服务端监听 8111，逐个 accept 客户端，循环读取最多 32 字节并立即原样写回，直到客户端关闭连接。当前是**迭代服务器**：同一时间只服务一个客户端。

```text
创建 ServerSocket → accept 一个连接
→ read 一块 → write 有效字节 → 重复到 EOF
→ close 客户端 → 再 accept
```

### 3.2 原始代码

```java
package com.sjw.socket.chapter2_2;

import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.net.ServerSocket;
import java.net.Socket;
import java.net.SocketAddress;

/*
 * 典型的TCP服务器端执行如下两步：
 * 1、创建ServerSocket实例并监听本地端口上的客户端连接
 * 2、重复执行：
 *   a.调用ServerSocket的accept()方法获取下一个客户端连接。基于新建立的客户端
 *   连接，创建一个Socket实例，并由accept()返回
 *   b.使用所返回的Socket实例的InputStream和OutputStream与客户端通信
 *   c.完成通信后，关闭Socket实例
 *   
 *   该例子一直运行反复接受请求，并返回字节信息。直到客户端关闭了连接，它才
 *   关闭客户端套接字并停止接受和回馈字节信息
 */
public class TCPEchoServer {
	private static final int BUFSIZE = 32;
	public static void main(String[] args) throws IOException {
		int serverPort = 8111;
		/*
		 * 侦听特定端口上的客户端连接请求,ServerSocket的唯一目的是
		 * 为新的TCP连接请求提供一个新的已连接到远程客户端的Socket实例
		 * 
		 * ServerSocket创建：
		 * ServerSocket(int localPort)
		 * ServerSocket(int localPort, int queueLimit)
		 * ServerSocket(int localPort, int queueLimit, InetAddress localAddr)
		 * ServerSocket()
		 * 必须与特定的端口关联，前三个构造函数创建一个TCP端口，此端口于特定的本地端口
		 * 相关联且已经准本好接受传入的连接请求。如果端口号被设为0，将选择任意没有使用
		 * 的端口
		 * 
		 * queueLimit设置连接请求的队列长度，当超出长度时，服务器会拒绝客户端连接
		 * 它将覆盖操作系统的队列长度(一般为50)，但是在特殊情况下仍然会使用操作系统的：
		 * queueLimit大于操作系统的限定值、queueLimit<=0
		 * 
		 * 如果指定了本地地址，该地址必须是该服务器的网络接口之一。如果没有指定，套接字
		 * 将接受指向主机任何IP地址的连接。而指定地址对有多个网络接口服务而服务器端只接受其中
		 * 一个接口连接的主机非常有用
		 * 
		 * 第四个构造函数创建一个没有任何关联的实例，使用前需要绑定
		 */
		ServerSocket servSock = new ServerSocket(serverPort);
		

		
		int recvMsgSize;
		byte[] receiveBuf = new byte[BUFSIZE];
		
		/*
		 * 永久循环，迭代处理新的请求
		 */
		while(true) {
			/*
			 * accept()方法将阻塞等待，直到有向ServerSocket实例指定端口的新的请求到来。
			 * 
			 * 如果新的请求到来时，服务器端的ServerSocket刚创建而未调用accept()方法，
			 * 那么新的连接将排在一个队列中，在这种情况下调用accept()方法，将立即得到
			 * 响应
			 * 
			 * ServerSocket操作：
			 * void bind(int port)
		     * void bind(int port, int queueLimit)
	    	 * Socket accpet()
	    	 * void close()
	    	 * 
	    	 *  bind操作为套接字关联一个本地端口，如果ServerSocket已经关联一个端口，或
	    	 *  所指定的端口已经被占用，则抛出IOException
	  	 */			 
			Socket clntSocket = servSock.accept();
			

			/*
			 * ServerSocket:获取属性(均返回服务器端的本地地址或端口)
			 * InetAddress getInetAddress()
			 * SocketAddress getLocalSocketAddress()
			 * int getLocalPort() 
			 */
			SocketAddress clientAddress = clntSocket.getRemoteSocketAddress();
			
			
			/*
			 * int read(byte[] data)
			 * int read(byte[] data, int offset, int length)
			 * int available()
			 * void close()
			 * 
			 * available()返回当前可读字节总数
			 */
			InputStream in = clntSocket.getInputStream();
			
			/*
			 * void write(byte[] data)
			 * void write(byte[] data, int offset, int length)
			 * void flush()
			 * void close()
			 * 
			 * 
			 * 如果在一个TCP套接字关联的输出流上进行write，当大量数据已经发出而连接的
			 * 另一端所关联的输入流最近没有调用read方法，write方法会阻塞
			 */
			OutputStream out = clntSocket.getOutputStream();
			
			/*
			 * while循环反复读取字节数据，并立即将同样的字节返回给输出流，这个过程一直
			 * 持续到客户端关闭连接。
			 * 
			 * in.read(receiveBuf)：每次获取缓存数组所能放下的最多的字节(BUFSIZE)，并存入
			 * 该数组(receiveBuf)，同时返回实际读取的字节数。
			 * 
			 * read将阻塞，直到有数据可用。
			 * 
			 * 在本例和TCPEchoClient.class交互时，客户端(TCPEchoClient)接受的字节数与其发送的
			 * 字节数相等时，客户端就退出循环，关闭连接。此时，服务器端的read返回-1，
			 * 表示客户端关闭连接。而客户端read返回-1时则表示发生了一个协议错误，服务器端提前
			 * 关闭了连接
			 * 
			 * read方法不一定要在整个字节数组填满后才返回。实际上它只接受一个字节时就可以返回。
			 * write方法将receiveBuf中的recvMsgSize字节写入套接字，参数二表示要发送的第一个字节在
			 * 数组中的偏移量。0表示从data的最前端传送数组。
			 * 
			 * 如果使用write(receiveBuf)这种方式发送，会把缓存数组中所有字节到传送，包括recvMsgSize
			 * 之后的字节，那些字节不是从客户端接受的数据
			 * 
			 */
			while((recvMsgSize = in.read(receiveBuf)) != -1) {				
				out.write(receiveBuf,0, recvMsgSize);
			}
			/*
			 * 关闭套接字释放资源，同时对于服务器这是必须得，因为每个程序所能够打开的
			 * Socket实例数量是受到系统限制的
			 */
			clntSocket.close();
		}
	}
}
```

### 3.3 关键字段与方法逐行解读

1. `BUFSIZE=32` 只控制每次复制块大小。
2. `new ServerSocket(8111)` 绑定 wildcard 地址和端口并开始监听；端口 0 会让系统选择临时端口。
3. `accept()` 从已完成连接队列取出一个连接，返回新的客户端 socket；监听 socket 继续存在。
4. `clientAddress` 取得远端端点，但示例未打印或使用。
5. `read()` 可返回 1～32 字节，不要求填满数组。
6. `write(receiveBuf, 0, recvMsgSize)` 只发送本次有效区域；使用 `write(receiveBuf)` 会错误发送尾部旧数据。
7. 客户端 EOF 后关闭该连接，再处理下一客户端。

### 3.4 backlog 与并发细节

`ServerSocket(localPort, backlog)` 的 backlog 是请求的期望队列长度，实际值受操作系统限制；不能简单认为默认总是 50 或 Java 值必然覆盖系统值。该服务端在处理一个长连接期间不会 accept 新连接，后续连接只能排队，队列满后可能超时或被拒绝。

> [!warning] 原文 API 签名笔误
> `ServerSocket.bind` 参数应为 `SocketAddress`，重载为 `bind(SocketAddress)` 和 `bind(SocketAddress, int backlog)`，不是 `bind(int port)`；`accpet()` 应为 `accept()`，“准本”应为“准备”。

### 3.5 易错点与客户端配对

- `receiveBuf` 可跨连接复用，因为每次 write 都使用实际 `recvMsgSize`；但服务端改为并发后不能让多个线程共享同一缓冲数组。
- 客户端按已知请求长度结束读取；服务端按 EOF 结束连接，双方不会死锁，因为服务端边读边回写，客户端收齐后 close。
- 任一 I/O 异常都会跳出 `main`，当前客户端 socket 和监听 socket 可能不关闭，应使用嵌套 try-with-resources。
- `available()` 只表示当前可无阻塞读取的字节，不是完整请求长度。

## 4 三个类的协作关系

| 类 | 解决的问题 | 不解决的问题 |
|---|---|---|
| `IntetAddressExample` | 枚举接口、DNS 与地址属性 | 不建立业务连接 |
| `TCPEchoClient` | 连接并收齐固定长度回显 | 不支持变长帧、超时或重试 |
| `TCPEchoServer` | 监听并逐块回显 | 不支持并发和优雅停机 |

> [!note] 最小协议契约
> 客户端知道响应长度等于请求长度，因而可按长度成帧；服务端不知道请求总长度，只在客户端关闭后看到 EOF。若改成“一条连接多次请求”，双方必须增加固定长度、分隔符或长度前缀协议。

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. TCP/IP 四层模型各自负责什么？
> 2. 如何枚举本机全部网络接口及每个接口的地址？
> 3. IPv4/IPv6 的原始地址数组分别多长？为什么直接打印 byte 可能为负？
> 4. `getHostName()`、`getHostAddress()`、`getCanonicalHostName()` 有何区别？
> 5. 为什么 `isReachable(false)` 不能证明目标不可达？
> 6. `IntetAddressExample` 及注释中有哪些明确的类名/API 拼写错误？
> 7. `Socket(String,int)` 与无参 Socket + `connect(timeout)` 有何差异？
> 8. `shutdownOutput()` 与 `close()` 的方向性有何区别？
> 9. 客户端为什么必须循环 read，而不是调用一次 `read(data)`？
> 10. 当前客户端怎样判断响应完整？该约定何时会失效？
> 11. 服务端监听 socket 与 accept 返回 socket 的职责分别是什么？
> 12. 为什么服务端必须 `write(buffer,0,recvMsgSize)`？
> 13. backlog 是什么，为什么不能把参数值当绝对队列长度？
> 14. 当前服务端为何只能串行处理客户端？
> 15. 若要在同一连接处理多条变长消息，应增加哪类成帧协议？

## 相关笔记

- **TCP-IP模型**
- **InetAddress**
- **NetworkInterface**
- **DNS**
- **IPv4**
- **IPv6**
- **Java Socket**
- **ServerSocket**
- [[TCP]]
- **阻塞IO**
- **半关闭**
- **消息成帧**
- **粘包与半包**
- **迭代服务器**


