---
title: "chapter4_2：UDP 广播、组播与 TCP 默认行为"
source: "df45307d6059d641.txt; 6090c20e224f4d29.txt; 28a1a720d56eb6f2.txt; 981e0511e65c3492.txt"
author: ""
tags:
  - 后端开发
  - Java网络编程
  - UDP广播
  - IP组播
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 10506
---

# chapter4_2：UDP 广播、组播与 TCP 默认行为

> [!abstract] 主线
> 本章比较**单播**、**广播**和**组播**的一对多传输方式，并以 Java `DatagramSocket` / `MulticastSocket` 演示广播与投票消息组播；同时通过 `TCPDefaultAction` 观察 TCP 默认 socket 行为。重点是地址作用域、组成员关系、TTL、数据报来源，以及示例代码中会直接导致运行失败的生命周期错误。

## 目录概览

1. `BroadCastTest.java`：IPv4 本地广播的发送与接收。
2. `TCPDefaultAction.java`：TCP 默认行为实验。
3. `VoteMulticastRecevier.java`：组播投票接收器。
4. `VoteMulticastSender.java`：组播投票发送器。

## 1 BroadCastTest.java：IPv4 广播

### 1.1 作用与网络模型

当多个接收者需要同一份数据时，逐个单播会让发送方带宽随接收者数量线性增长。广播把数据交给本地网络中的全部主机，组播则只交给加入指定组的主机。

| 模式 | 地址对象 | 接收范围 | 发送方副本数 |
|---|---|---|---:|
| 单播 | 单一主机地址 | 一个目标端点 | 每目标一份 |
| 广播 | IPv4 广播地址 | 广播域内所有主机 | 一份 |
| 组播 | multicast group | 已加入组且路径允许的主机 | 一份 |

语料示例以 1 Mbps 视频流和 3 Mbps 发送链路说明：逐个单播理论上只够 3 个接收者；由网络复制时，发送者只发一份 1 Mbps 流。这个简化模型未计协议开销、网络设备能力和接收路径限制。

> [!warning] 地址拼写
> 原文把 IPv6 链路本地全节点组播地址写成 `FFO2::1`，其中字母 `O` 是笔误，正确十六进制形式为 `FF02::1`。IPv6 没有广播，使用不同作用域的组播替代。

### 1.2 原始代码

```java
package com.sjw.socket.chapter4_2;

import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.InetAddress;

/*
 * 前面接收的套接字处理都是两个实体之间的通信，通常是一个服务器和一个客户端，这种方式称为单播
 * 但对于某些情况，多个接收者都感兴趣，如果为每个接收者单播一个数据副本，效率非常低，浪费带宽。
 * 
 * 实际上，如果要发送固定大小字节的数据给多个接收者，网络带宽就已经限制了所能支持的接收者数量。
 * 例如，如果视频服务器以1Mbps的速率发送数据，而其连接速率是3Mbps，那么连接最多只能支持3个人
 * 
 * 一个更有效使用带宽的方法---将复制数据包的工作交给网络，而不是发送者。在视频服务器例子中，将数据
 * 流的单个副本发送到网络，再由网络在适当时将数据复制为多份。使用这个复制模式，无论有多少客户端，
 * 服务器都只需要使用其网络连接的1Mbps带宽。
 * 
 * 有两种类型的一对多服务：广播(BroadCast)和多播(multicast)。对于广播，本地网络中的所有主机都会
 * 接收到一份数据副本。对于多播，消息只是发送给一个多播地址，网络只是将数据分发给那些表示想要
 * 接收发送到该多播地址的数据的主机。
 * 
 * 广播UDP与单播类似。唯一区别是广播使用一个固定的广播地址而不是一个常规(单播)地址。对于IPv6并
 * 没有一个明确的提供广播地址；然而可以使用一个特殊的全节点、本地连接范围的多播地址FFO2::1代替，
 * 发送给该地址的消息将多播到一个连接上的所有节点。IPv4的本地广播地址是255.255.255.255。
 * 
 * 本地广播信息绝不会被路由器转发。但是，IPv4还指定了定向广播地址，允许向指定网络中的所有主机进行广播
 * 不能向互联网中所有主机进行广播，原因：耗尽带宽。本地广播可用于网络游戏中处于同一个本地(广播)网络的
 * 玩家之间交换状态信息。
 * 
 * 单播和广播代码基本相同。要实现广播，只需要指定数据报的地址为255.255.255.255，并且广播不能使用
 * DatagramSocket的connect方法指定连接。有些操作系统不支持广播
 * 
 */
public class BroadCastTest {

	public static void main(String args[]) throws Exception {		
        //sendBroadcast();  
        receiveBroadcast();  
	}

	public static void sendBroadcast() throws Exception {
		DatagramSocket socket;
		DatagramPacket packet;
		byte[] data = { 1, 2, 3, 4 };

		socket = new DatagramSocket();
		socket.setBroadcast(true); // 有没有没啥不同
		// send端指定接受端的端口，自己的端口是随机的
		packet = new DatagramPacket(data, data.length, InetAddress
				.getByName("255.255.255.255"), 8300);
		socket.send(packet);
		System.out.println("here");
		socket.close();
		for (int i = 0; i < 50; i++) {
		    Thread.sleep(1000);
			socket.send(packet);
		}
	}

	public static void receiveBroadcast() throws Exception {
		byte[] buffer = new byte[65507];
		DatagramSocket server = new DatagramSocket(8300);
		DatagramPacket packet = new DatagramPacket(buffer, buffer.length);
		for (;;) {
			System.out.println("1");
			server.receive(packet);
			System.out.println("2");
			String s = new String(packet.getData(), 0, packet.getLength());
			System.out.println(packet.getAddress() + " at port "
					+ packet.getPort() + " says " + s);
		}
	}

}
```

### 1.3 关键方法逐行解读

#### 1.3.1 `sendBroadcast()`

1. 无参 `DatagramSocket` 使用临时本地端口。
2. `setBroadcast(true)` 允许发送广播数据报；是否需要显式设置受平台默认值与实现影响，不应依赖注释“有没有没啥不同”。
3. 目标是 `255.255.255.255:8300`，payload 为四个原始字节 `{1,2,3,4}`。
4. 第一次 `send()` 后立即关闭 socket。
5. 随后的 50 次循环试图每秒再次发送，但第一次循环就会因 socket 已关闭而失败。

> [!warning] 明确的生命周期错误
> `socket.close()` 位于重发循环之前。该方法只能成功发送一次，之后对已关闭 socket 调 `send()` 会抛异常；若要发送 51 次，close 必须位于循环结束之后。

#### 1.3.2 `receiveBroadcast()`

1. 分配 65507 字节缓冲区并绑定 UDP 端口 8300。
2. 无限循环阻塞接收，打印来源地址、来源端口和 payload。
3. 构造字符串时使用本次 `packet.getLength()`，避免读取未使用的数组尾部。

> [!warning] 原始字节不是可读文本
> `{1,2,3,4}` 是控制字节，用平台默认字符集转成 `String` 通常不可见。若要观察内容，应输出十六进制/十进制；若要传文本，应显式用 UTF-8 编码。

### 1.4 广播边界与风险

- `255.255.255.255` 是受限广播，路由器通常不转发；定向广播也常因安全原因被禁用。
- 广播面向广播域内所有主机，接收方必须在应用层校验协议 magic、版本和来源。
- 65507 是常见 IPv4 UDP 最大 payload 理论值（无 IP options），但接近上限的数据报会分片，任一分片丢失都会使整包不可用；实际应远小于 MTU 或由应用分片。
- `receiveBroadcast()` 没有关闭路径和读取超时，适合演示而非长期服务。

## 2 TCPDefaultAction.java：Socket 默认行为与选项

### 2.1 作用

该类的 `main()` 为空，实际知识全部位于注释：它枚举 TCP/UDP socket 的九组常用选项。类名虽为 `TCPDefaultAction`，内容也包含 `DatagramSocket` 的 UDP 选项。

### 2.2 原始代码

```java
package com.sjw.socket.chapter4_2;

/*
 * TCP/IP协议的默认行为满足大部分应用
 * 
 * *************** 1.Keep-Alive
 * 如果一段时间内没有数据交换，通信终端会怀疑对方是否处在活跃状态。TCP协议提供一种Keep-alive机制，该机制在
 * 经过一段不活动时间后，将向对方发送一个探测消息。如果另一个终端还在活跃状态，它将回复一个确认消息。如果
 * 经过几次尝试后依然没有收到另一个终端的确认消息，则停止发送探测消息，关闭套接字，并在下一次I/O操作时抛出
 * 一个异常。应用程序只有在探测消息失败时才能觉察到Keep-alive机制的工作
 * 
 * Socket：保持活跃
 * boolean getKeepAlive()
 * void setKeepAlive(boolean on)
 * 默认关闭。true打开
 * 
 * 
 * *************** 2.发送和接收缓冲区大小
 * 一但创建了一个Socket或者DatagramSocket实例，操作系统就必须为其分配缓存区以存放接收和要发送的数据。
 * 
 * Socket,DatagramSocket：设置和获取缓冲区大小
 * int getReceiveBufferSize()
 * void setReceiveBufferSize(int size)
 * int getSendBufferSize()
 * void setSendBufferSize(int size)
 * 单位字节。这里的大小只是一种建议，与实际大小存在差异。
 * 
 * ServerSocket：设置获取缓冲区大小
 * int getReceiveBufferSize()
 * void setReceiveBufferSize(int size)
 * 在ServerSocket上指定接收缓冲区大小，是为accept()方法所创建的Socket实例设置接收缓存区大小。通常
 * ServerSocket上不设置发送缓冲区大小。原因：当接收一个新的Socket时，它就立刻开始接收数据，因此需要在accept
 * 方法完成连接之前设置好接收缓冲区大小，而新接收的Socket发送数据时，还有时间设置Socket的缓冲区，因此不需
 * 要在ServerSocket上设置
 * 
 * 
 * *************** 3.超时
 *Socket、ServerSocket、DatagramSocket：设置/获取I/O超时时间
 *int getSoTimeout()
 *void setSoTimeout(int timeout)
 *用来设置/获取 读/接收数据操作以及accept操作的最长阻塞时间。0表示永不超时
 *
 *
 * *************** 4.地址重用
 * 决定是否一个端口可以被绑定多次。大多数操纵系统不允许一个端口被多次绑定。如果一个serversocket对象绑定了
 * 已经被占用的端口，会报错。java提供这个选项的目的主要是为了防止由于频繁绑定释放一个固定端口而使系统无法正常
 * 工作。因为对于TCP来说，当ServerSocket关闭后，如果它中间仍然有未处理的数据，那么它所绑定的端口可能在一段时间
 * 内不会释放。这就造成其他ServerSocket无法绑定这个端口。在设置这个选项时，如果某个端口第一次绑定，无需调用
 * setReuseAddress()方法，而再次绑定这个端口时，必须使用setReuseAddress()方法将这个选项设为true。这个方法必须
 * 在调用bind前调用，当绑定后，客户端发送的消息由新绑定的ServerSocket接收。
 * 对于UDP，在同一个主机上多个程序加入相同多播组。
 * 
 * Socket、ServerSocket、DatagramSocket：设置/获取地址重用
 * boolean getReuseAddress()
 * void setReuseAddress(boolean on)
 * 
 * 
 * 
 *  *************** 5.消除缓冲区延迟
 *  TCP协议将数据缓存直到足够多时一次性发送，以避免发送过多小的数据包而浪费网络资源。应用有时会对所造成的
 *  缓冲区延迟不能容忍。java可以禁用该功能
 *  
 *  Socket：设置/获取TCP缓冲区延迟
 *  boolean getTcpNoDelay()
 *  void setTcpNoDelay(boolean on)
 *  设置为true禁用缓存延迟功能
 *  
 *  
 *   *************** 6.紧急数据
 *   假设你已经向一个慢速接收者发送了很多数据，突然有一个紧急数据。如果常规方法发送，会追加到数据队列后面，
 *   无法保证立即接收。TCP协议中包含了紧急数据的概念，这类数据可以(理论上)跳到前面去，绕过常规数据流，这些
 *   数据流称为频道外数据。
 *   
 *   Socket：紧急数据
 *   void sendUrgentData(int data)
 *   boolean getOOBInline()
 *   void setOOBInline(boolean on)
 *   发送紧急数据需要调用sendUrgentData方法，它发送int参数的最低位字节。要接收这个字节，必须为setOOBInline
 *   传递true参数开启接收频道外数据。该字节在接收者的输入流中被接收，如果没有启用OOBInline，紧急字节被丢弃。
 *   
 *   java中紧急数据几乎没用，因为紧急字节与常规字节按照传输的顺序混在一起了，无法区分。
 *   
 *   
 *   *************** 7.关闭后停留
 *   当调用套接字的close方法后，即使套接字的缓存区中还有没有发送的数据，它也会立即返回。这样不发送完所有数据
 *   可能会导致的问题是主机将在后面的某个时刻发生故障。可以让close方法阻塞一段时间，直到所有数据已经发送并得到
 *   确认，或者发生了超时。
 *   
 *   Socket：在close()方法停留
 *   int getSoLinger()
 *   void setSoLinger(boolean on, int linger)
 *   如果调用setSoLinger并将其设置为true，那么后面调用close()方法将阻塞等待，直到远程终端对所有数据都返回了
 *   确认消息，或者发生了指定的超时linger时间(秒)。如果超时，TCP连接强行关闭。如果开启了停留功能，getSoLinger
 *   返回超时时间。否则，返回-1
 *   
 *   
 *   *************** 8.广播许可
 *   一些操作系统需要设置许可才能进行广播，另外，通过禁用许可禁止广播。
 *   
 *   DatagramSocket：设置/获取广播许可
 *   boolean getBroadcast()
 *   void setBroadcast(boolean on)
 *   
 *   
 *   *************** 9.通信等级
 *   有网络提供者对满足服务条件的数据包提供增强的服务或者“额外的保险”，如：有的网络会对“黄金服务”等级的
 *   数据包提供较高的优先级，以减少其传输的延迟和丢失，这类服务需要额外收取费用，因此不能保证这些选项是否
 *   生效。
 *   
 *   Socket、DatagramSocket：设置/获取通信等级
 *   int getTrafficClass()
 *   void setTrafficClass(int c)
 *   通信等级通常由一个整数或一组标记位指定。标记位的数量和意义取决于所使用的IP协议的版本。
 *   
 */
public class TCPDefaultAction {
	public static void main(String[] args) {
		;
	}
}
```

### 2.3 1. Keep-Alive

`Socket#setKeepAlive(true)` 启用 TCP keepalive 探测，用于发现长期空闲后已经失效的对端。探测空闲时间、间隔和次数多由操作系统决定，Java 传统 API 只提供总开关；它不是应用层心跳，也不保证快速发现故障。

### 2.4 2. 发送和接收缓冲区大小

`get/setReceiveBufferSize()` 与 `get/setSendBufferSize()` 的单位是字节，设置值通常只是给系统的建议，实际值可能不同。`ServerSocket#setReceiveBufferSize()` 影响后续 accept 出来的 socket，因此应在绑定/接受连接前配置。

### 2.5 3. 超时

`setSoTimeout(ms)` 约束 `Socket` 读、`DatagramSocket.receive()` 和 `ServerSocket.accept()` 的阻塞；`0` 表示无限等待。它不等价于连接超时，也不约束一般的 TCP 写等待。

### 2.6 4. 地址重用

`setReuseAddress(true)` 通常应在 `bind()` 前调用，用于适配端口处于 `TIME_WAIT` 等状态时的重新绑定，以及 UDP 多进程组播接收。它的精确行为依赖操作系统，**不应理解为任意多个 TCP 服务器可安全抢占同一端口**。

### 2.7 5. 消除缓冲区延迟

`setTcpNoDelay(true)` 禁用**Nagle算法**，降低小包等待合并造成的延迟，但可能增加小数据包数量和协议开销。应针对低延迟小消息场景评估，而非无条件开启。

### 2.8 6. 紧急数据

`sendUrgentData(int)` 只发送参数最低 8 位；`setOOBInline(true)` 让紧急字节进入普通输入流。Java 难以在普通流中区分它与常规字节，跨平台语义也有限，因此很少用于应用协议。

### 2.9 7. 关闭后停留

`setSoLinger(true, seconds)` 让 `close()` 至多阻塞指定秒数等待已发送数据确认；启用时 `getSoLinger()` 返回秒数，未启用返回 `-1`。超时可能导致强制关闭，错误使用会阻塞关闭线程或产生 RST。

### 2.10 8. 广播许可

`DatagramSocket#setBroadcast(boolean)` 控制是否允许发送广播，`getBroadcast()` 查询状态。该选项只适用于 UDP 数据报。

### 2.11 9. 通信等级

`setTrafficClass(int)` 设置 IP traffic class / ToS 提示；范围和位语义取决于 IP 版本与平台。网络设备可能忽略、重写或按策略处理，应用不能假定优先级一定生效。

> [!warning] 选项不是端到端保证
> 缓冲区大小、traffic class、keepalive 参数等均受到 JVM、操作系统和网络设备影响。设置成功只表示请求被接受，不代表链路按应用期望执行。

## 3 VoteMulticastRecevier.java：投票组播接收器

### 3.1 作用与组成员机制

接收器绑定端口 `8111`，加入组播地址 `239.255.111.111`，接收一个数据报后用 `VoteMsgTextCoder` 解码。发送者只需向组地址发送；接收者必须通过 `joinGroup()` 表示成员资格，网络才会把相应组流量交给主机/接口。

> [!warning] 类名与 API 拼写
> 类名 `VoteMulticastRecevier` 把 `Receiver` 拼成了 `Recevier`；原文方法列表中的 `IntetAddress getInterface()` 应为 `InetAddress getInterface()`。两处都按要求显式标注。

### 3.2 原始代码

```java
package com.sjw.socket.chapter4_2;

import java.net.DatagramPacket;
import java.net.InetAddress;
import java.net.MulticastSocket;
import java.util.Arrays;

import com.sjw.socket.chapter3_2.VoteMsg;
import com.sjw.socket.chapter3_2.VoteMsgCoder;
import com.sjw.socket.chapter3_2.VoteMsgTextCoder;

/*
 * 网络多播消息只将消息副本发送给指定的一组接收者。这组接收者叫做多播组，通过共享的多播地址确定。
 * 接收者需要一种机制来通知网络它对发送到某一特定地址的消息感兴趣，以使网络数据包转发给它。
 * 这种通知机制叫做加入一组，可由joinGroup方法实现
 * 
 * 多播数据报文的发送其实可以使用DatagramSocket，只需要简单指定一个多播地址。但是使用MulticastSocket
 * 有一些特别的功能：a.允许指定数据报文的TTL b.允许指定和改变通过哪个接口将数据报文发送到组。
 * 另一方面，一个多播数据报的接收者必须使用MulticastSocket。因为它需要该类的joinGroup方法
 * 
 * 决定使用广播还是多播需要考虑多方面，最主要因素：接收者的网络地址和通信双方的知识。
 * 
 * 互联网广播的范围是限定在一个本地广播网络之内的，并对广播接收者的位置进行严格限制。
 * 
 * 多播通信可能包括网络中的任何位置(对于谁可以接收互联网上的多播信息也进行了限制，但只有当发送者和接收者在同一个
 * lan中时才能使用多播)，因此多播能覆盖一组分布在各处的接收者。IP多播的不足是接收者必须知道多播组地址。
 * 
 * 所有主机在默认情况下都能接收广播，因此，在一个网络中向所有主机询问“打印机在哪？”是很容易的
 * 
 * UDP单播，多播，广播都是基于底层UDP套接字实现的，它们的接收者都可以使用connect()方法限定数据报文的源地址和端口
 * 同时，一个DatagramSocket实例也可以在构造函数指定本地单播地址，阻止接收多播和广播数据包。
 */
public class VoteMulticastRecevier {

	public static void main(String[] args) throws Exception {
		InetAddress address = InetAddress.getByName("239.255.111.111");
		if (!address.isMulticastAddress()) {
			throw new IllegalArgumentException("不是一个多播地址");
		}

		int port = 8111;
		
		/*
		 * MulticastSocket：创建
		 * MulticastSocket()
		 * MulticastSocket(int localPort)
		 * MulticastSocket(SocketAddress bindAddr)
		 * 
		 * 如果没有指定端口或者指定端口为0，套接字绑定到任意一个本地端口。如果指定了地址，该套接字
		 * 使用本地的地址、端口创建MulticastSocket
		 * 
		 * 
		 * MulticastSocket：组管理
		 * void joinGroup(InetAddress addr)
		 * void joinGroup(SocketAddress addr, NetworkInterface netif)
		 * void leaveGroup(InetAddress addr)
		 * void leaveGroup(SocketAddress addr, NetworkInterface netif)
		 * 
		 * 如果要接收数据报文，必须指定加入一个多播组中。
		 * 一个套接字可以同时为多个多播组成员。如果一个套接字已经加入一个组，或者在没有加入任何一个组的情况
		 * 下离开一个组，都会抛出异常。leaveGroup表示离开某个多播组
		 * 
		 * MulticastSocket：设置/获取多播选项
		 * int getTimeToLive()
		 * void setTimeToLive(int ttl)
		 * boolean getLoopbackMode()
		 * void setLoopbackMode(boolean disable)
		 * IntetAddress getInterface()
		 * void setInterface(InetAddress inf)
		 * NetworkInterface getNetworkInterface()
		 * void setNetworkInterface(NetworkInterface netif)
		 * 
		 * 前两个方法设置/获取报文的TTL。
		 * loopbackmode是用来设置回环模式，如果启用回环模式，则会接收到自己发送的数据报文，将其设置为true表示关闭
		 * 回环模式。
		 * 最后的方法是用来设置从哪个接口发送多播数据报，主要用于多接口机器
		 * 
		 * 
		 */
		MulticastSocket sock = new MulticastSocket(port);
		sock.joinGroup(address);

		VoteMsgCoder coder = new VoteMsgTextCoder();

		DatagramPacket packet = new DatagramPacket(
				new byte[VoteMsgTextCoder.MAX_WIRE_LENGTH],
				VoteMsgTextCoder.MAX_WIRE_LENGTH);
		sock.receive(packet);

		VoteMsg vote = coder.fromWire(Arrays.copyOfRange(packet.getData(), 0,
				packet.getLength()));
		
		System.out.println("Received Text-Encoded Request ("+packet.getLength()+" bytes); ");
		System.out.println(vote);
		
		sock.close();
	}

}
```

### 3.3 关键字段与方法逐行解读

1. `InetAddress.getByName("239.255.111.111")` 得到 IPv4 组地址；`isMulticastAddress()` 在 bind/join 前做类型检查。
2. `new MulticastSocket(8111)` 绑定所有适配地址上的指定端口。
3. `joinGroup(address)` 加入默认网络接口上的组；多网卡机器应显式指定 `NetworkInterface`。
4. 缓冲区上限来自 `VoteMsgTextCoder.MAX_WIRE_LENGTH=2000`。
5. 收到一包后复制 `0..getLength()` 的有效字节并解码。
6. 程序只收一条消息，随后关闭 socket；关闭会自动撤销成员关系。

### 3.4 TTL、回环与接口

| 选项 | 含义 |
|---|---|
| `setTimeToLive(int ttl)` | 限制组播包跨越的路由跳数/作用范围，常见范围 `0..255` |
| `setLoopbackMode(boolean disable)` | 旧 API 参数为 `true` 表示**禁用**回环，语义反直觉 |
| `setNetworkInterface(...)` | 多网卡主机选择组播出接口 |
| `joinGroup(SocketAddress, NetworkInterface)` | 明确在哪个接口加入哪个组 |

> [!warning] 原文关于范围自相矛盾
> 原文先说多播可覆盖网络中不同位置，随后又说“只有发送者和接收者在同一 LAN 才能使用”。实际能否跨网段取决于组播地址作用域、TTL、路由器与网络是否部署组播路由，不能一概而论。

### 3.5 易错点

- 旧 `joinGroup(InetAddress)` 不能明确选择接口；现代代码优先使用带 `SocketAddress` 和 `NetworkInterface` 的重载。
- `Arrays.copyOfRange(..., 0, length)` 在当前 packet offset 为 0 时正确；通用代码应使用 `getOffset()`。
- `VoteMsg` 未覆盖 `toString()` 时，`println(vote)` 只会显示类名和哈希值，不能直观看到字段。
- 代码没有 `finally`/try-with-resources；解码异常时 socket 不会关闭。

## 4 VoteMulticastSender.java：投票组播发送器

### 4.1 作用与地址范围

发送器把一个文本编码 `VoteMsg` 发往 `239.255.111.111:8111`，并把组播 TTL 设为 3。IPv4 组播地址范围是 `224.0.0.0..239.255.255.255`；IPv6 组播地址以 `FF` 开头，但具体地址还编码 flags 与 scope。

### 4.2 原始代码

```java
package com.sjw.socket.chapter4_2;

import java.net.DatagramPacket;
import java.net.InetAddress;
import java.net.MulticastSocket;

import com.sjw.socket.chapter3_2.VoteMsg;
import com.sjw.socket.chapter3_2.VoteMsgCoder;
import com.sjw.socket.chapter3_2.VoteMsgTextCoder;

/*
 * 与广播一样，多播与单播之间的一个区别也是地址形式。一个多播地址指示了一组接收者。
 * IP协议为多播分配了一定范围的地址空间，IPv4中的多播地址范围224.0.0.0到239.255.255.255
 * IPv6中的多播地址是任何以FF开头的地址。
 * 
 * java中的多播是通过MulticastSocket实现，它是一个DatagramSocket的子类。需要理解的是一个
 * MulticastSocket实际就是一个UDP套接字(DatagramSocket)，其包含了一些额外的可以控制的多播
 * 属性
 * 
 * 
 */
public class VoteMulticastSender {

	public static final int CANDIDATEID = 475;

	public static void main(String[] args) throws Exception {
		InetAddress destAddr = InetAddress.getByName("239.255.111.111");
		if (!destAddr.isMulticastAddress()) {
			throw new IllegalArgumentException("不是一个多播地址");
		}

		int destPort = 8111;
		int ttl = 3;

		MulticastSocket sock = new MulticastSocket();
		/*
		 * 多播数据报文需要设置初始TTL
		 * TTL是Time to Live，生命周期。每个IP数据报文都有一个TTL，它被初始化为某个默认值，并在
		 * 每个路由器转发时对其减1。当TTL为0时，就丢弃该报文。通过设置TTL的初始值，可以限制数据包
		 * 从发送者开始能传递的最远距离(多播的TTL规则不同以上，对于一个TTL=4的数据包并不一定会传递
		 * 4次，但传递距离肯定不会超过4次)
		 */
		sock.setTimeToLive(ttl);

		VoteMsgCoder coder = new VoteMsgTextCoder();
		VoteMsg vote = new VoteMsg(true, true, CANDIDATEID, 1000001L);

		byte[] msg = coder.toWire(vote);
		DatagramPacket message = new DatagramPacket(msg, msg.length, destAddr,
				destPort);
		System.out.println("Sending Text-encoded Request (" + msg.length
				+ " bytes);");
		System.out.println(vote);
		sock.send(message);
		sock.close();

	}

}
```

### 4.3 关键字段与方法逐行解读

1. `CANDIDATEID=475` 是固定候选人编号。
2. 地址解析后用 `isMulticastAddress()` 防止误把单播地址当组地址。
3. 无参 `MulticastSocket` 绑定临时本地端口；发送组播本身不要求加入组。
4. `setTimeToLive(3)` 限制可跨越的路由范围，每次路由转发都会减少 TTL。
5. `VoteMsgTextCoder` 先把领域对象编码为 ASCII 字节，再放入 `DatagramPacket`。
6. `send()` 发送一个数据报后立即关闭 socket。

> [!warning] “Request”与对象状态矛盾
> 构造调用是 `new VoteMsg(true, true, 475, 1000001L)`：第一个参数 `isResponse=true`，因此这是带计数的**响应**；日志却写 `Sending Text-encoded Request`。若改成请求，按 `VoteMsg` 约束票数必须为 0。

### 4.4 发送器与接收器配对

| 项目 | Sender | Recevier |
|---|---|---|
| 组地址 | `239.255.111.111` | 相同并 join |
| 端口 | 目标 `8111` | 本地绑定 `8111` |
| 编码器 | `VoteMsgTextCoder` | `VoteMsgTextCoder` |
| 最大长度 | 由实际编码结果决定 | 缓冲 2000 字节 |
| 生命周期 | 发送一次后关闭 | 接收一次后关闭 |
| TTL | 显式 3 | 不设置，接收端无需匹配 TTL |

> [!note] 组播仍然是不可靠 UDP
> 加入组只决定接收资格，不提供确认、重传、顺序或去重。投票类业务若据此累计结果，必须用消息 ID、发送者身份、签名/认证与去重规则抵抗丢包、重复和伪造。

## 5 广播、组播与单播的选择

| 条件 | 更适合广播 | 更适合组播 | 更适合单播 |
|---|---|---|---|
| 接收者发现 | 本地所有主机都可能响应 | 接收者已知组地址并主动加入 | 目标端点明确 |
| 网络范围 | 单一广播域 | 网络支持的组播作用域 | 可路由到任意目标 |
| 接收者过滤 | 所有主机先收到再判断 | 网络按组成员复制 | 地址天然精确 |
| 可靠交付 | 无 | 无 | UDP 单播仍无；TCP 可提供可靠流 |
| 基础设施依赖 | 广播许可、防火墙 | IGMP/MLD、组播路由、接口选择 | 最少 |

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. 单播、广播、组播的数据复制位置和接收范围有何区别？
> 2. 为什么 IPv6 使用组播而没有广播？原文哪个地址拼错了？
> 3. `BroadCastTest.sendBroadcast()` 为什么只能成功发送一次？
> 4. 为什么 `{1,2,3,4}` 不应直接当可读字符串输出？
> 5. UDP 最大 payload 与 MTU/分片之间是什么关系？
> 6. TCP keepalive 与应用心跳分别解决什么问题？
> 7. `setSoTimeout(0)` 代表什么，它不限制哪类操作？
> 8. `SO_REUSEADDR` 为什么不能简单理解为多个 TCP 服务任意复用端口？
> 9. `TCP_NODELAY=true` 对延迟和包数量有何影响？
> 10. `SO_LINGER` 如何改变 `close()` 行为？
> 11. 组播接收者为什么要 `joinGroup()`，发送者为什么不需要？
> 12. 多网卡环境为什么应显式选择 `NetworkInterface`？
> 13. `VoteMulticastRecevier` 和 `IntetAddress` 分别是什么拼写错误？
> 14. 投票发送器日志与 `VoteMsg` 状态有什么矛盾？
> 15. 组播投票为什么仍需消息 ID、认证和去重？

## 相关笔记

- **UDP**
- [[TCP]]
- **单播**
- **广播**
- **组播**
- **MulticastSocket**
- **DatagramSocket**
- **IGMP**
- **TTL**
- **Nagle算法**
- **Socket选项**
- **消息认证**



