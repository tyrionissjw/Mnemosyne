---
title: "Apache Mina 网络通信框架"
source: "8a8733683ed482b4.txt"
author: ""
tags:
  - 后端开发
  - Java网络
  - Apache Mina
  - NIO
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 41637
---

# Apache Mina 网络通信框架

> [!abstract] 主线
> Mina 是**网络通信应用框架**，把真正的网络通信与应用程序隔离开——你只需要**发送和接收数据**。
> 核心抽象四层：**IoService（建套接字，自有 Selector）→ **IoProcessor**（读写通道，自有 Selector）→ **IoFilter**（拦截/编解码）→ **IoHandler**（业务）**。
> 复习重点：① 与裸 [[NIO]] 的**关键差异**（Mina 把 Selector 拆成 IoService / IoProcessor 两个）；② 自定义协议编解码（`CumulativeProtocolDecoder` + `doDecode` 返回 true/false）；③ 解码器**状态必须存 `IoSession` 而非 Decoder 实例**（因为 IoProcessor 线程池不保证同一线程）；④ 线程模型与 `ExecutorFilter`。

> [!tip] 复习顺序
> 执行流程（一）→ 跑通 TCP 示例（二）→ 四个核心接口（三·5）→ 过滤器链与生命周期（三·7）→ 编解码器（三·8）→ Demux（三·9）→ 线程模型（三·10）→ UDP（三·11）。

---

## 一、说明

### 1.1 Mina 是什么

1. **Apache Mina Server** 是一个网络通信应用框架，主要针对基于 **TCP/IP、UDP/IP** 协议栈的通信框架。
2. Mina 提供**事件驱动、异步**操作的编程模型——**Mina 的异步 IO 默认使用 JAVA NIO 作为底层支持**。
3. Mina 同时提供网络通信的 **Server 端、Client 端** 封装。

> [!note] 全称
> **Mina = Multipurpose Infrastructure Network Applications**（多用途基础设施网络应用）。

### 1.2 Mina 在整个网络通信中的位置

```
        User Application
                    |
                    |
       Apache   MINA
       |                      |
       |                      |
Java NetWork      IN-VM Communication
API(TPC/UDP/
Serial)
```

> [!note] 核心结论
> **MINA 的 API 将真正的网络通信与应用程序隔离开。只需要发送和接收数据即可。**

### 1.3 执行流程（无论哪一端）

> [!info] 建议复习原文架构图：Mina 四层执行流程
> 核心结论是**职责按"建连接 / 读写 / 过滤 / 业务"四段切分**，且 **IoService 与 IoProcessor 各持有一个 Selector**——这是 Mina 与常规 Java NIO（通常只有一个 Selector）最大的结构差异。

| 序号 | 组件 | 职责 |
|---|---|---|
| ① | **IoService** | 在一个线程上负责**建立套接字**；拥有**自己的 Selector**，监听是否有连接被建立 |
| ② | **IoProcessor** | 在**另一个线程**上检查是否有数据在通道上读写；拥有**自己的 Selector**。负责调用注册在 IoService 上的过滤器，并在**过滤器链之后调用 IoHandler** |
| ③ | **IoFilter** | 定义一组**拦截器**：日志输出、黑名单过滤、数据的编码（**write 方向**）与解码（**read 方向**）等，其中**编解码最为重要** |
| ④ | **IoHandler** | 负责编写**业务逻辑**，也就是接收、发送数据的地方 |

> [!warning] 与 Java NIO 的关键差异
> 通常在 Java NIO 编程中**都是用一个 Selector**，即**不区分 IoService 和 IoProcessor** 两个功能接口。Mina 把它们拆成了两个，各带一个 Selector。

---

## 二、简单的例子

### 2.1 Server 端

```java
public class MyServer {
	public static void main(String[] args) throws IOException {
		/**
		 * Step.1：编写IoService，IoService本身即是服务端，又是客户端，这里编写 服务端，所以使用IoAcceptor实现。
		 * 由于IoAcceptor是与协议无关的，但我们需要编写TCPServer，因此使用它的
		 * 实现类NioSocketAcceptor。实际上它底层就调用ServerSocketChannle类；
		 * 如果使用了Apache的APR库，那么可以选择使用AprSocketAcceptor作为TCPServer
		 * 的实现，AprSocketAcceptor更高效
		 *
		 * Step.2：IoProcessor是由IoService创建的，因此不需要手动创建
		 */
		IoAcceptor acceptor = new NioSocketAcceptor();
        IoSessionConfig ioSessionConfig = acceptor.getSessionConfig();
		/*
            设置读取数据缓冲区，但一般不需要调用这个方法，因为IoProcessor会自动调整缓冲的大小。
            你可以调用setMinReadBufferSize()、setMaxReadBufferSize()方法，这样无论IoProcessor
            无论如何自动调整，都会在你指定的区间
        */
		ioSessionConfig.setReadBufferSize(2048);
		/*
            关联在通道上的读、写或者是读写事件在指定时间内未发生，该通道就进入空闲状态。
            一旦调用这个方法，则每隔idleTime 都会回调过滤器：IoHandler 中的sessionIdle()方法
        */
		ioSessionConfig.setIdleTime(IdleStatus.BOTH_IDLE, 10);
        //  这个方法设置写操作的超时时间10秒
        // ioSessionConfig.setWriteTimeout(10);
		/**
		 * Step.3：编写过滤器。例子处理最简单文本，Mina已经为提供了TextLineCodecFactory的编解码
		 * 器工厂来对字符串进行编解码处理，根据换行符解码的消息最大长度是受限制的，默认最大长度是
         * 1024，相当于缓冲区最大能存放1K的数据。因此使用时，建议调整参数为2K
		 * 这段代码需要在acceptor.bind()前调用
		 */
		acceptor.getFilterChain().addLast(
				"codec",
				new ProtocolCodecFilter(new TextLineCodecFactory(Charset.forName("UTF-8"))));
		// 将IoHandler注册到IoService，不注册会报错
		acceptor.setHandler(new MyIoHandler());
		acceptor.bind(new InetSocketAddress(4000));
	}
}

/**
 * Step.4：编写Handler
 */
class MyIoHandler extends IoHandlerAdapter {
	// 使用SLF4J
	private final static Logger log = LoggerFactory.getLogger("MyIoHandler.class");

	@Override
	public void messageReceived(IoSession session, Object message) throws Exception {
		String str = message.toString();
		System.out.println();
		System.out.println("The message received is ["+str+"]");
		if (str.endsWith("quit")) {
			session.close(true);
			return;
		}
	}
}
```

> [!note] 四步口诀
> **Step.1 建 `IoAcceptor`** → **Step.2 IoProcessor 不用管**（由 IoService 创建）→ **Step.3 加过滤器**（必须在 `bind()` 前）→ **Step.4 写 Handler**（不注册会报错）。

| 配置项 | 示例值 | 说明 |
|---|---|---|
| `setReadBufferSize(2048)` | 2048 | 一般不必调用，`IoProcessor` 会自动调整；可用 `setMinReadBufferSize()` / `setMaxReadBufferSize()` 限定区间 |
| `setIdleTime(IdleStatus.BOTH_IDLE, 10)` | 10 | 每隔 idleTime 回调 `sessionIdle()` |
| `setWriteTimeout(10)` | 10（注释掉） | 写操作超时时间（秒） |
| `TextLineCodecFactory` 默认最大长度 | **1024** | 相当于缓冲区最大存 1K 数据，**建议调整为 2K** |

> [!note] Acceptor 实现选择
> `NioSocketAcceptor` 底层调用 `ServerSocketChannel`；若使用了 Apache 的 **APR 库**，可选 `AprSocketAcceptor`，**更高效**。

> [!warning] 原文笔误标注
> ① 注释中 `ServerSocketChannle` 应为 `ServerSocketChannel`；
> ② `setWriteTimeout(10)` 的注释说"10秒"，但 `setIdleTime` 的单位在原文中未明确，两处"10"含义不同，勿混淆。

### 2.2 Client 端

```java
public class MyClient {
	public static void main(String[] args) {
		/**
		 * Step.1：编写IoService并注册过滤器，IoService的Client端实现是IoConnector
		 *
		 */
		IoConnector connector = new NioSocketConnector();
		connector.setConnectTimeoutMillis(3000);
		connector.getFilterChain().addLast(
				"codec",
				new ProtocolCodecFilter(new TextLineCodecFactory(Charset.forName("UTF-8"))));
		connector.setHandler(new ClientHandler("你好!\r\n大家好! "));
		connector.connect(new InetSocketAddress("localhost", 4000));
	}
}

/**
 * Step.2：编写IoHandler
 */
class ClientHandler extends IoHandlerAdapter {
	// 使用SLF4J
	private final static Logger log = LoggerFactory.getLogger("ClientHandler.class");

	private final String values;

	public ClientHandler(String values) {
		this.values = values;
	}

	@Override
	public void sessionOpened(IoSession session) {
		session.write(values);
	}
}
```

> [!note] 客户端要点
> `setConnectTimeoutMillis(3000)`；在 **`sessionOpened()`** 中 `session.write(values)` 完成首次发送。

### 2.3 消息处理器 `IoHandlerAdapter`

```java
public class IoHandlerAdapter implements IoHandler {
	private static final Logger LOGGER = LoggerFactory.getLogger(IoHandlerAdapter.class);

	public void sessionCreated(IoSession session) throws Exception {
        /**
            这个方法当一个Session 对象被创建的时候被调用。对于TCP 连接来说，连接被接受
            的时候调用，但要注意此时TCP 连接并未建立，此方法仅代表字面含义，也就是连接
            的对象IoSession 被创建完毕的时候，回调这个方法。
            对于UDP 来说，当有数据包收到的时候回调这个方法，因为UDP 是无连接的
        **/
	}

	public void sessionOpened(IoSession session) throws Exception {
        /**
            这个方法在连接被打开时调用，它总是在sessionCreated()方法之后被调用。对于TCP 来
            说，它是在连接被建立之后调用，你可以在这里执行一些认证操作、发送数据等。
            对于UDP 来说，这个方法与sessionCreated()没什么区别，但是紧跟其后执行。如果你每
            隔一段时间，发送一些数据，那么sessionCreated()方法只会在第一次调用，但是
            sessionOpened()方法每次都会调用。
        **/
	}

	public void sessionClosed(IoSession session) throws Exception {
        /**
            对于TCP 来说，连接被关闭时，调用这个方法。
            对于UDP 来说，IoSession 的close()方法被调用时才会回调这个方法
        **/
	}

	public void sessionIdle(IoSession session, IdleStatus status) throws Exception {
        /**
            这个方法在IoSession 的通道进入空闲状态时调用，对于UDP 协议来说，这个方法
            始终不会被调用
        **/
	}

	public void exceptionCaught(IoSession session, Throwable cause) throws Exception {
        // 这个方法在你的程序、Mina 自身出现异常时回调，一般这里是关闭IoSession。
	}

	public void messageReceived(IoSession session, Object message) throws Exception {
        /**
            接收到消息时调用的方法，也就是用于接收消息的方法，一般情况下，message 是一个
            IoBuffer 类，如果你使用了协议编解码器，那么可以强制转换为你需要的类型。通常我们
            都是会使用协议编解码器的， 就像上面的例子， 因为协议编解码器是
            TextLineCodecFactory，所以我们可以强制转message 为String 类型。
        **/
	}

	public void messageSent(IoSession session, Object message) throws Exception {
        /**
            当发送消息成功时调用这个方法，注意这里的措辞，发送成功之后，也就是说发
            送消息是不能用这个方法的。
        **/
	}
}
```

| 回调 | TCP 语义 | UDP 语义 |
|---|---|---|
| `sessionCreated` | 连接被接受时，**此时 TCP 连接并未建立**，仅表示 `IoSession` 对象创建完毕 | 有数据包收到时回调（UDP 无连接） |
| `sessionOpened` | **连接被建立之后**调用，可在此做认证、发送数据；总在 `sessionCreated()` 之后 | 与 `sessionCreated()` 没什么区别，紧跟其后执行 |
| `sessionClosed` | 连接被关闭时 | 只有 `IoSession.close()` 被调用时才回调 |
| `sessionIdle` | 通道进入空闲状态时 | **始终不会被调用** |
| `exceptionCaught` | 程序或 Mina 自身异常时回调，一般这里关闭 `IoSession` | 同 |
| `messageReceived` | 接收消息；`message` 一般是 `IoBuffer`，用了编解码器可强转目标类型 | 同 |
| `messageSent` | **发送成功之后**调用；**发送消息不能用这个方法** | 同 |

> [!note] UDP 的重要差异
> 若你每隔一段时间发送一些数据：**`sessionCreated()` 只会在第一次调用，而 `sessionOpened()` 每次都会调用**。

### 2.4 长连接与进程

> [!note] 现象
> 同时运行 `MyServer` 和 `MyClient` 时，任务管理器会**多出两个 `javaw.exe` 进程**。
> 启动一个 `main` 方法 = 运行一个 Java 应用程序 = 运行一个 JVM = 操作系统多一个进程。再次启动一个客户端进程，又会多一个 `javaw.exe`。
> 这样的客户端进程是**典型的长连接**——如同 **QQ 登录后与服务器建立的就是长连接**，除非关闭 QQ 进程才会断开连接。

### 2.5 短连接与 `dispose()`

> [!note] **短连接**
> 与长连接相对的是短连接，即常说的**请求/响应模式（Http）**：客户端发请求 → 建立连接 → 服务端处理并响应成功 → **主动断开连接**。
> 短连接的问题是**哪一方先断开连接**：**提倡服务端断开连接**。

把服务端逻辑处理类的 `messageSent` 改为：

```java
public void messageSent(IoSession session, Object message) throws Exception {
    session.close(); //加入这段代码，保证发送成功后主动断开与客户端的连接，也可以在messageReceive中关闭
    logger.info("服务端发送信息成功...");
}
```

> [!warning] `IoSession.close()` 不会让 JVM 退出
> 无论在客户端还是服务端，`IoSession` 都用于表示底层的**一个 TCP 连接**。
> 调用 `close()` 之后，**TCP 连接虽然显示关闭，但主线程仍然在运行，也就是 JVM 并未退出**——
> 因为 **`IoSession.close()` 仅仅是关闭了 TCP 的连接通道，并没有关闭 Server 端、Client 端的程序**。
> 你需要调用 **`IoService` 的 `dispose()` 方法**停止 Server 端、Client 端。

> [!warning] 原文笔误标注
> 注释中 `messageReceive` 应为 `messageReceived`（缺少 `d`）。

### 2.6 发送消息的时机

发送消息应该在 **`sessionOpened()`** 与 **`messageReceived()`** 方法中调用 **`IoSession.write()`**。

| 方法 | 时机 | 特点 |
|---|---|---|
| `sessionOpened()` | TCP 连接**建立之后，接收到数据之前** | 连接已真正打开即可发送 |
| `messageReceived()` | **接收到数据之后** | 可依据收到的内容决定发送什么样的数据 |

> [!note] 共同前提
> 两者都在 **TCP 连接打开状态**下调用，只是时机不同。

---

## 三、内部实现

### 3.1 类继承体系

```
                        IoService
                              |
            ________|__________________
            |                 |                                       |
            |                 |                                       |
IoAcceptor     AbstractIoService          IoConnector
           |                  |                                       |
           |-------------|-----------------------------|
                    |                               |
                    |                               |
      AbstractIoAcceptor      AbstractIoConnector
```

### 3.2 `IoAcceptor` 与 `IoConnector`

> [!note] `IoService` 接口
> 声明了**服务端的共有属性和行为**（虽然名字叫 Service，实际是 Server 端与 Client 端共有的基接口）。

**① `IoAcceptor`**：继承 `IoService`，添加服务端特有的接口属性及方法，比如 **`bind()`** 方法，成为典型的服务端接口。

> [!warning] 与传统 `ServerSocket` 的关键差异
> `IoAcceptor` 可以**多次调用 `bind()` 方法**（或者在一个方法中传入多个 `SocketAddress` 参数）**同时监听多个端口**。

**② `IoConnector`**：同样继承 `IoService`，添加客户端特有的接口属性及方法，主要增加：

```java
ConnectFuture connect(SocketAddress remoteAddress, SocketAddress localAddress);
```

- 用于与 Server 端建立连接；
- **第二个参数如果不传递，则使用本地的一个随机端口访问 Server 端**；
- **这个方法是异步执行的**；
- 同样的，**也可以同时连接多个服务端**。

### 3.3 `AbstractIoService`

`AbstractIoService` 实现了 `IoService` 中**管理服务的方法**，比如 **`getFilterChainBuilder`** 方法（获得过滤器链）。

> [!note] 存在意义
> `AbstractIoService` 抽象类实现了**服务端或客户端共有的管理服务的方法**，不需要让 `IoService` 接口的子类重复地实现这些方法。

### 3.4 `AbstractIoAcceptor` / `AbstractIoConnector`

- `AbstractIoAcceptor` 抽象类**继承 `AbstractIoService` 抽象类并实现 `IoAcceptor` 接口**，成为拥有管理服务端实现功能的服务端类；
- **我们常用的 `NioSocketAcceptor` 就是它的子类**；
- 同样地，`AbstractIoConnector` 对应客户端（`NioSocketConnector` 的父类）。

### 3.5 主要接口介绍

#### 3.5.1 `IoService`

提供 **IO 服务**和**管理 Session** 的功能，方法如下：

| 方法 | 说明 |
|---|---|
| `TransportMetadata getTransportMetadata()` | 获取**传输方式的元数据描述信息**，即底层到底基于什么实现，譬如 **nio、apr** 等 |
| `void addListener(IoServiceListener listener)` | 为 IoService 增加监听器，用于监听 IoService 的**创建、活动、失效、空闲、销毁**（参考 `IoServiceListener` 接口中的方法），为你参与 IoService 的**生命周期**提供机会 |
| `void removeListener(IoServiceListener listener)` | 移除监听器 |
| `Map<Long,IoSession> getManagedSessions()` | 获取 IoService 上管理的**所有 IoSession**，**Map 的 key 是 IoSession 的 id** |
| `IoSessionConfig getSessionConfig()` | 获取 IoSession 的配置对象，通过它可设置 **Socket 连接的一些选项** |

#### 3.5.2 `IoSession`

用于表示 **Server 端与 Client 端的连接**，`IoAcceptor.accept()` 的时候返回实例。

| 方法 | 说明 |
|---|---|
| `WriteFuture write(Object message)` | 写数据，**该操作是异步的** |
| `CloseFuture close(boolean immediately)` | 关闭 IoSession，**也是异步的**；`true` 表示**立即关闭**，否则**在所有的写操作都 flush 之后再关闭** |
| `Object setAttribute(Object key,Object value)` | 向会话添加属性，会话过程中都可使用，类似于 **`HttpSession` 的 `setAttribute()`**；**IoSession 内部使用同步的 HashMap 存储**自定义属性 |
| `SocketAddress getRemoteAddress()` | 获取远端连接的套接字地址 |
| `void suspendWrite()` | 挂起写操作，配对方法为 `void resumeWrite()`；对 `read()` 同样适用 |
| `ReadFuture read()` | 读取数据，但**默认不能使用**——需要调用 `IoSessionConfig.setUseReadOperation(true)` 才可用 |
| `IoService getService()` | 返回与当前会话对象关联的 `IoService` 实例 |

> [!warning] `read()` 方法一般不要用
> 其内部实现是将数据保存到一个 **`BlockingQueue`**。
> 假如是 **Server 端**，因为大量的 Client 端发送的数据在 Server 端都这么读取，那么**可能会导致内存泄漏**；但对于 **Client**，可能有时候会比较便利。
>
> 原文 `setAttrbute()` 拼写漏 `i`，应为 `setAttribute()`。

#### 3.5.3 `IoBuffer`

> [!note] 为什么封装 `ByteBuffer`
> `IoBuffer` 是对 JAVA NIO **`ByteBuffer`** 的封装，原因有二：
> ① `ByteBuffer` **只提供了对基本数据类型的读写操作**，没有提供对**字符串等对象类型**的读写方法，用起来不方便；
> ② `ByteBuffer` 是**定长**的，想要可变很麻烦——**`IoBuffer` 的可变长度实现类似于 `StringBuffer`**。
>
> **`IoBuffer` 与 `ByteBuffer` 一样，都是非线程安全的。**

常用方法：

| 方法 | 说明 |
|---|---|
| `static IoBuffer allocate(int capacity, boolean useDirectBuffer)` | 内部通过 `SimpleBufferAllocator` 创建实例；参数1=初始化容量，参数2=**使用直接缓冲区还是 JAVA 内存堆的缓存区，默认为 `false`** |
| `void free()` | 释放缓冲区以便被 `IoBufferAllocator` 的实现重用；**一般没有必要调用**，除非想提升性能（但可能未必效果明显） |
| `IoBuffer setAutoExpand(boolean autoExpand)` | 设置**自动扩展容量**（即可变长度）；**长度可变这个特性默认是不开启的** |
| `IoBuffer setAutoShrink(boolean autoShrink)` | 设置**自动收缩**，这样在 **`compact()`** 方法调用之后可以裁减掉没使用的空间；若未调用或为 `false`，也可手动调 `shrink()` |
| `IoBuffer order(ByteOrder bo)` | 设置 **Big Endian** 还是 **Little Endian**；**JAVA 中默认是 Big Endian**，C++ 和其他语言一般是 Little Endian |
| `IoBuffer asReadOnlyBuffer()` | 设置为只读 |
| `Boolean prefixedDataAvailable(int prefixLength, int maxDataLength)` | 用于数据最开始的 **1、2、4 个字节表示数据长度**的情况；`prefixLength` 只能是 **1、2、4** 之一；`maxDataLength` 表示最多要读取的字节数 |
| `String getPrefixedString(int prefixLength, CharsetDecoder decoder)` | 若上一方法返回 `true`，此方法读取**表示长度的字节之后**的数据；**必须保持两个方法的 `prefixLength` 值一致** |

> [!info] `prefixedDataAvailable` 的判定式
> 返回结果依赖于等式：
> $$\text{remaining}() - \text{prefixLength} \ge \text{maxDataLength}$$
> 即：**总的数据减去表示长度的字节，剩下的字节数要比打算读取的字节数大或者相等**。
>
> G、H 两个方法（即 `prefixedDataAvailable` 与 `getPrefixedString`）在后面讲到的 **`PrefixedStringDecoder`** 的内部实现中使用。

`IoBuffer` 剩余方法与 `ByteBuffer` 差不多，额外增加了便利方法，例如：
- `IoBuffer putString(String value, CharsetEncoder encoder)` —— 方便地以指定编码方式存储字符串；
- `InputStream asInputStream()` —— 从 IoBuffer 剩余的未读数据转为输入流。

#### 3.5.4 `IoFuture`

> [!note] 命名约定
> 在 Mina 的很多操作中，返回值是 **`XXXFuture`**，实际上它们都是 **`IoFuture` 的子类**。
> **看到这样的返回值，就说明这个方法是异步执行的。**
> 主要子类：**`ConnectFuture`、`CloseFuture`、`ReadFuture`、`WriteFuture`**。
> 其大部分操作与 `java.util.concurrent.Future` 类似，譬如 `await()`、`awaitUninterruptibly()`；**一般常用 `awaitUninterruptibly()`** 等待异步执行结果返回。

| 方法 | 说明 |
|---|---|
| `IoFuture addListener(IoFutureListener<?> listener)` | 添加监听器，异步结果返回时回调 **`operationComplete(IoFuture future)`**；这是替代 `awaitUninterruptibly()` 的另一种方法，**好处是不会产生阻塞** |
| `IoFuture removeListener(IoFutureListener<?> listener)` | 移除指定的监听器 |
| `IoSession getSession()` | 返回当前的 IoSession |

**连接成功后执行一些事情（如获取 IoSession 对象）的两种办法：**

第一种（异步转同步）：

```java
ConnectFuture future = connector.connect(new InetSocketAddress(HOSTNAME, PORT));
// 等待是否连接成功，相当于是转异步执行为同步执行。
future.awaitUninterruptibly();
// 连接成功后获取会话对象。如果没有上面的等待，由于connect()方法是异步的，session
// 可能会无法获取。
session = future.getSession();
```

第二种（监听器，不阻塞）：

```java
ConnectFuture future = connector.connect(new InetSocketAddress(HOSTNAME, PORT));
future.addListener(new IoFutureListener<ConnectFuture>() {
    @Override
    public void operationComplete(ConnectFuture future) {
        try {
            Thread.sleep(5000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        IoSession session = future.getSession();
        System.out.println("++++++++++++++++++++++++++++");
    }
});
System.out.println("*************");
```

> [!note] 实测执行顺序（证明监听器是异步的）
> 回调中暂停 5 秒后输出 `+++`，最后输出 `***`。执行后：
> **先输出 `***`（证明监听器异步执行，未阻塞主线程）→ IoSession 对象 Created → 系统暂停 5 秒 → 输出 `+++` → 最后 IoSession 对象 Opened（TCP 连接建立）。**

### 3.6 日志配置

#### 3.6.1 SLF4J

> [!note] Mina 使用 **SLF4J**（Simple Logging Facade for Java）
> 好处：**如果你在开发过程中把日志系统从 `java.util.logging` 改为 `log4j`，你根本不需要修改你的代码**。

#### 3.6.2 选择正确的 jar 包

| 日志系统 | 需要的 jar |
|---|---|
| **Log4J 1.3.x** | `slf4j-api.jar`, `slf4j-log4j13.jar`, `log4j.jar` |
| **java.util.logging** | `slf4j-api.jar`, `slf4j-jdk14.jar` |
| **Commons Logging** | `slf4j-api.jar`, `slf4j-jcl.jar` |

**注意事项：**

| # | 注意点 |
|---|---|
| a | 对于任意一种日志系统，**`slf4j-api.jar` 是必须的** |
| b | classpath 上**不能放置多于一个日志系统实现 jar 包**（例如同时放 `slf4j-log4j12.jar` 和 `slf4j-jdk14.jar`），这将导致日志出现**不可预知的行为** |
| c | **`slf4j-api.jar` 和 `slf4j-<impl>.jar` 的版本应该是一致的** |

> [!warning] 原文矛盾标注
> 表格中 Log4J 1.3.x 对应的是 **`slf4j-log4j13.jar`**，而注意事项 b 的举例中出现的却是 **`slf4j-log4j12.jar`**。二者不一致，**原文自相矛盾**，此处如实保留、不作调和。

#### 3.6.3 log4j 配置示例

```properties
log4j.rootLogger=DEBUG,MINA,file

log4j.appender.MINA=org.apache.log4j.ConsoleAppender

log4j.appender.MINA.layout=org.apache.log4j.PatternLayout
log4j.appender.MINA.layout.ConversionPattern=%d{yyyy-MM-dd HH\:mm\:ss,SSS} %-5p %c{1} %x - %m%n

log4j.appender.file=org.apache.log4j.RollingFileAppender
log4j.appender.file.File=./log/minademos.log
log4j.appender.file.MaxFileSize=5120KB
log4j.appender.file.MaxBackupIndex=10
log4j.appender.file.layout=org.apache.log4j.PatternLayout
log4j.appender.file.layout.ConversionPattern=%-4r [%t] %-5p %c{1} %x - %m%n
```

#### 3.6.4 `LoggingFilter` 跟踪 Mina 运行细节

配置 `LoggingFilter` 过滤器，可以看到 **Session 建立、打开、空闲**等一系列细节在日志中输出。
**默认 SLF4J 是按照 DEBUG 级别输出跟踪信息**；若想给某一类别的 Mina 运行信息指定输出级别，可调用 `LoggingFilter` 的 **`setXXXLogLevel(LogLevel.XXX)`**。

```java
LoggingFilter lf = new LoggingFilter();
lf.setSessionOpendLogLevel(LogLevel.ERROR);
acceptor.getFilterChain().addLast("logger", lf);
```

> [!note] 效果
> 这里 **IoSession 被打开的跟踪信息将以 ERROR 级别**输出到日志。

> [!warning] 原文笔误标注
> ① `setSessionOpendLogLevel` 应为 `setSessionOpenedLogLevel`（`Opend` 拼写错误）；
> ② 原文 "默认SJF4J是按照DEBUG级别" 中的 `SJF4J` 应为 `SLF4J`。

### 3.7 过滤器

#### 3.7.1 IoFilter 的作用与类图

> [!note] 定位
> 在 **IoProcessor 与 IoHandler 之间**可以有**很多**过滤器，这种设计为你提供**可插拔似的扩展功能**提供了非常便利的方式。
> **`IoFilter` 用于消息过滤，`IoHandler` 用于业务处理。**

`IoFilter` 的几个作用：

| # | 作用 |
|---|---|
| a | 记录事件的日志（默认提供 `LoggingFilter`） |
| b | 测量系统性能 |
| c | 信息验证 |
| d | 过载控制 |
| e | **信息的转换（编码和解码）** |
| f | 和其他更多的信息 |

类图：

```
                        IoFilter
                           |
____________|________________
            |                                                   |
            |                                                   |
  IoFilterAdatper                       ReferenceCountingFilter
           |
_____|______________
|          |                              |
|      LoggingFilter              |
ExecutorFilter      ProtocolCodecFilter
```

#### 3.7.2 两个实现类

**a. `IoFilterAdapter`**：抽象的适配器类，可按需扩展并**有选择地覆盖**过滤器的方法；**所有方法的默认行为是把事件转发到下一个过滤器**。

```java
public void sessionOpened(NextFilter nextFilter, IoSession session)throws Exception {
        nextFilter.sessionOpened(session);
}
```

**b. `ReferenceCountingFilter`**：**封装了 `IoFilter` 实例**，它查看调用该 filter 的对象个数，**如果没有任何对象调用该 IoFilter，就自动销毁 IoFilter**。

> [!warning] 原文笔误标注
> 类图中 `IoFilterAdatper` 拼写错误，应为 **`IoFilterAdapter`**（正文中的写法正确）。

#### 3.7.3 过滤器链 `DefaultIoFilterChainBuilder`

`IoService` 实例上会绑定一个 **`DefaultIoFilterChainBuilder`** 实例，它会使用内部的 **`EntryImpl`** 类把所有的过滤器**按照顺序连在一起**，组成过滤器链。
通过 **`IoService` 的 `getFilterChain`** 得到的就是 `DefaultIoFilterChainBuilder`。

常用方法：

| 方法 | 说明 |
|---|---|
| `void addFirst(String name, IoFilter filter)` | 添加到过滤器链**头部**——头部就是 **IoProcessor 之后的第一个过滤器**；`addLast()` 则添加到**尾部** |
| `void addBefore(String baseName, String name, IoFilter filter)` | 添加到 `baseName` 指定过滤器的**前面**；`addAfter()` 添加到**后面** |
| `IoFilter remove(String name)` | 移除指定名称的过滤器；也有重载的 `remove()`，指定要移除的 `IoFilter` **类型** |
| `List<Entry> getAll()` | 返回当前 IoService 上注册的所有过滤器 |

> [!warning] 过滤器名字必须唯一
> 无论哪种添加方法，**每个过滤器的名字（参数 `name`）必须是唯一的**。
>
> 原文 `remove(Stirng name)` 拼写错误，应为 `remove(String name)`。

> [!note] 两个隐藏过滤器
> **默认情况下过滤器链中是空的**，即 `getAll()` 返回**长度为 0** 的 List，但实际 Mina 内部有**两个隐藏的过滤器：`HeadFilter`、`TailFilter`**，分别在 List 的**最开始和最末端**。
> **很明显，`TailFilter` 在最末端是为了在调用过滤器链之后，调用 `IoHandler`。** 这两个过滤器对你透明，可忽略其存在。

#### 3.7.4 编写自己的过滤器

实现 `IoFilter` 接口；若只关注某几个方法，可继承 **`IoFilterAdapter`**。
`IoFilter` 接口中主要包含**两类**方法：
1. 与 `IoHandler` 中**方法名一致**的方法（相当于拦截 `IoHandler` 中的方法）；
2. `IoFilter` 的**生命周期回调方法**。

生命周期回调方法的执行顺序：

| 序号 | 方法 | 说明 |
|---|---|---|
| (1) | `init()` | **首次添加到链中**时被调用；**但你必须将这个 IoFilter 用 `ReferenceCountingFilter` 包装起来，否则 `init()` 永远不会被调用** |
| (2) | `onPreAdd()` | 调用添加到链中的方法时被调用，**此时还未真正加入链** |
| (3) | `onPostAdd()` | 调用添加到链中的方法**之后**被调用；**若此方法抛异常，过滤器会立即被移除，同时 `destroy()` 也会被调用**（前提是使用 `ReferenceCountingFilter` 包装） |
| (4) | `onPreRemove()` | 从链中移除**之前**调用 |
| (5) | `onPostRemove()` | 从链中移除**之后**调用 |
| (6) | `destroy()` | 从链中移除时被调用，**使用方法与 `init()` 要求相同** |

> [!warning] 原文笔误标注
> 原文写作 `destory()`，应为 **`destroy()`**。

#### 3.7.5 注册到链尾并观察执行顺序

```java
acceptor.getFilterChain().addLast("myIoFilter",new ReferenceCountingFilter(new MyIoFilter()));
```

启动客户端访问，然后关闭客户端，执行顺序为：

```
init--->onPreAdd--->onPostAdd--->sessionCreated--->sessionOpened--->messageReceived--->filterClose--->sessionClosed--->onPreRemove--->onPostRemove--->destroy
```

> [!warning] 关键陷阱：init/onPreAdd/onPostAdd 不在 Server 启动时调用
> **这三个方法并不是在 Server 启动时调用的，而是在 `IoSession` 对象创建之前调用的。**
> 也就是说 **`IoFilterChain.addXXX()` 方法仅仅负责初始化过滤器并注册过滤器，但并不调用任何方法**——包括 **`init()` 初始化方法也是在 `IoProcessor` 开始工作的时候被调用**。

#### 3.7.6 多个过滤器时的调用顺序

若有 `filter1`、`filter2` 两个过滤器，`sessionCreated()` 的执行顺序：

```
filter1-sessionCreated--->filter2-sessionCreated--->IoHandler-sessionCreated
```

> [!note] 顺序结论
> 按加入链的**先后顺序**依次穿过各过滤器，最后由 `TailFilter` 交给 `IoHandler`。

#### 3.7.7 `IoFilter` 是单例的，`init()` 会执行几次？

> [!warning] 反直觉结论
> **这个是不一定的。**
> 因为 **`IoFilter` 是被 `IoProcessor` 调用的**，而**每个 `IoService` 通常关联多个 `IoProcessor`**，所以 **`IoFilter` 的 `init()` 方法是在每个 `IoProcessor` 线程上只执行一次**。
>
> **`init()` 与 `destroy()` 的调用次数与 `IoProcessor` 的个数有关**：假如一个 `IoService` 关联了 **3 个 `IoProcessor`**，有**五个并发的客户端请求**，那么你会看到 **三次 `init()` 被调用，以后将不再会调用**。

### 3.8 协议解码器

#### 3.8.1 为什么需要编解码器

> [!note] 根因
> **在网络传输时是二进制数据，而在程序中使用的是 Java 对象**——因此发送数据时需把 Java 对象**编码为二进制**，接收数据时把二进制**解码为 Java 对象**。

Mina 中的协议编解码器通过过滤器 **`ProtocolCodecFilter`** 构造，这个过滤器的构造方法需要一个 **`ProtocolCodecFactory`**（从前面注册 `TextLineCodecFactory` 的代码即可看出）。

```java
public interface ProtocolCodecFactory {
    PortocolEncoder getEncoder(IoSession session) throws Exception;
    PortocolDecoder getDecoder(IoSession session) throws Exception;
}
```

因此构建一个 `ProtocolCodecFactory` 需要 **`ProtocolEncoder`** 和 **`ProtocolDecoder`** 两个类：

| 角色 | 做法 |
|---|---|
| 实现 `ProtocolEncoder` | 一般继承 **`ProtocolEncoderAdapter`**，覆盖 `public void encode(IoSession session, Object message, ProtocolEncoderOutput out) throws Exception` |
| 实现 `ProtocolDecoder` | 一般继承 **`ProtocolDecoderAdapter`**，覆盖 `public abstract void decode(IoSession paramIoSession, IoBuffer paramIoBuffer, ProtocolDecoderOutput out) throws Exception` |

> [!warning] 原文笔误标注
> 接口中 `PortocolEncoder` / `PortocolDecoder` 拼写错误，应为 **`ProtocolEncoder` / `ProtocolDecoder`**（正文中写法正确）。

#### 3.8.2 Java 对象 ↔ 二进制：依赖具体协议

根据**具体协议**，即 **server 和 client 约定的网络传输数据的格式**。
例如：**第一个字节表示数据长度，第二个字节数据类型，之后是真正数据**；读取时从第三个字节读取第一个字节指定长度的数据。
上面的 **`TextLineCodecFactory`** 就是当发现 **ASCII 字符的 10、13 字符（`\r`、`\n`）** 就认为之前的字节是一个字符串。

> [!note] 协议层次定位
> 这些协议**位于 TCP、IP 之上，处于网络七层结构中的应用层协议**。
> **Mina 的协议编解码器就是让自己实现一套自己的应用层协议栈。**

#### 3.8.3 Mina 自带的解码器

| 解码器 | 说明 |
|---|---|
| **`CumulativeProtocolDecoder`** | 累积性协议解码器（见下） |
| **`SynchronizedProtocolDecoder`** | 同步化的协议解码器 |
| **`TextLineDecoder`** | 按照文本的换行符解码数据：**Windows `\r\n`、Linux `\n`、Mac `\r`** |
| **`PrefixedStringDecoder`** | **继承自 `CumulativeProtocolDecoder`**，用于读取数据**最前端的 1、2、4 个字节**表示后面数据长度的数据 |

#### 3.8.4 实例：模拟电信运营商短信协议

##### 3.8.4.1 协议定义

```
M sip:wap.fetion.com.cn SIP-C/2.0
S: 1580101xxxx
R: 1889020xxxx
L: 21
Hello World!
```

| 行 | 含义 |
|---|---|
| 第 1 行 | **状态行**，一般表示协议的名字、版本号等 |
| 第 2 行 | 短信的**发送号码** |
| 第 3 行 | 短信的**接收号码** |
| 第 4 行 | 短信的**字节数** |
| 最后 | 短信的**内容** |

- 上面**每一行的末尾使用 ASCII 的 10（`\n`）作为换行符**；
- 因为这是纯文本数据，协议要求**双方使用 UTF-8 对字符串编解码**。

##### 3.8.4.2 数据读取截止点的三种方式

> [!warning] 前提认知：TCP 中发送数据没有"规模性"
> 所谓规模性就是：作为**数据的接收端，不知道到底什么时候数据算是读取完毕**。
> 所以**应用层协议在制定的时候，必须指定数据读取的截止点**。

| 方式 | 说明 | 例子 |
|---|---|---|
| (1) **使用分隔符** | 遇见分隔符就表示数据读完；可使用 `\r`、`\n`、`NUL` 这些 ASCII 特殊字符 | `TextLine` 编解码器 |
| (2) **定长的字节数** | 使用长度固定的数据发送，一般适用于**指令发送** | 规定都是双字节：**AA 表示启动、BB 表示关闭** |
| (3) **在数据中的某个位置使用一个长度域** | 表示数据的长度，**最为灵活** | 短信协议中的 **`L`**；**HTTP 协议消息报头中的 `Content-Length`** |

##### 3.8.4.3 协议对象

```java
public class SmsObject {
	private String sender;// 短信发送者
	private String receiver;// 短信接受者
	private String message;// 短信内容X
    // getter-setter..
}
```

> [!warning] 原文笔误标注
> 注释中"短信内容X"多了一个 `X`，应为"短信内容"。

##### 3.8.4.4 Encoder

```java
/*在Mina 中编写编码器可以实现ProtocolEncoder，其中有encode()、dispose()两个方法需
    要实现。这里的dispose()方法用于在销毁编码器时释放关联的资源，由于这个方法一般我
    们并不关心，所以通常我们直接继承适配器ProtocolEncoderAdapter。
*/
public class CmccSipcEncoder extends ProtocolEncoderAdapter {
	private final Charset charset;

	public CmccSipcEncoder(Charset charset) {
		this.charset = charset;
	}

	public void encode(IoSession session, Object message, ProtocolEncoderOutput out) throws Exception {
		/**
		    ①根据字符集类型对message对象进行编码，编码的方式就是按照短信协议拼
			装字符串到IoBuffer 缓冲区，然后调用ProtocolEncoderOutput 的write()
			方法输出字节流
			②编码器编写的一般步骤：
			A. 将 encode()方法中的message 对象强制转换为指定的对象类型；
			B. 创建IoBuffer 缓冲区对象，并设置为自动扩展；
			C. 将转换后的message 对象中的各个部分按照指定的应用层协议进行组装，并put()到
				IoBuffer 缓冲区；
			D. 当你组装数据完毕之后，调用flip()方法，为输出做好准备，切记在write()方法之前，
				要调用IoBuffer 的flip()方法，否则缓冲区的position 的后面是没有数据可以用来输
				出的，你必须调用flip()方法将position 移至0，limit 移至刚才的position
			E. 最后调用ProtocolEncoderOutput 的write()方法输出IoBuffer 缓冲区实例。
		 */
		SmsObject sms = (SmsObject) message;
		CharsetEncoder ce = charset.newEncoder();
		IoBuffer buffer = IoBuffer.allocate(100).setAutoExpand(true);
		String statusLine = "M sip:wap.fetion.com.cn SIP-C/2.0";
		String sender = sms.getSender();
		String receiver = sms.getReceiver();
		String smsContent = sms.getMessage();
		buffer.putString(statusLine+'\n', ce);
		buffer.putString("S: " + sender + '\n', ce);
		buffer.putString("R: " + receiver + '\n', ce);
		// 生成长度时要考虑编码类型
		buffer.putString("L: " + (smsContent.getBytes(charset).length) + "\n",ce);
		buffer.putString(smsContent, ce);
		buffer.flip();
		out.write(buffer);
	}
}
```

> [!note] 编码器编写五步（A~E）
> **A 强转 message** → **B 建 `IoBuffer` 并 `setAutoExpand(true)`** → **C 按协议组装并 `put()`** → **D `flip()`（必须在 `write()` 前！）** → **E `out.write(buffer)`**。
>
> **为什么必须 `flip()`**：不调用的话，缓冲区的 **`position` 后面是没有数据可以用来输出的**；`flip()` 把 **position 移至 0、limit 移至刚才的 position**。
>
> **生成长度时要考虑编码类型**：`smsContent.getBytes(charset).length`——不能用 `smsContent.length()`（字符数 ≠ 字节数）。

##### 3.8.4.5 Decoder（无状态版）

```java
/**
 * ①其中有decode()、finishDecode()、dispose()三个方法。这里的finishDecode()方法
 * 可以用于处理在IoSession 关闭时剩余的未读取数据，一般这个方法并不会被使用到，
 * 除非协议中未定义任何标识数据什么时候截止的约定，譬如：Http响应的Content-Length
 * 未设定，那么在你认为读取完数据后，关闭TCP连接（IoSession 的关闭）后，就可以调
 * 用这个方法处理剩余的数据，当然你也可以忽略调剩余的数据。同样的，一般情况下，我
 * 们只需要继承适配器ProtocolDecoderAdapter，关注decode()方法即可。
 *
 * ②但前面说过解码器相对编码器来说，最麻烦的是数据发送过来的规模，以聊天室为例，
 * 比如客户端发送一个请求有400个字节，先发送了200个字节，这时暂停某段时间，然后
 * 又发送了剩余200字节；在解码时，Decode的IoBuffer中先解码200个接收到的字节，
 * 此时，解码工作并未完成；但因为使用了java NIO，发生IO阻塞时会处理其他请求
 * 那么Mina中幸好提供了CumulativeProtocolDecoder类，从名字上可以看出累积性的
 * 协议解码器，也就是说只要有数据发送过来，这个类就会去读取数据，然后累积到内部的
 * IoBuffer 缓冲区，但是具体的拆包（把累积到缓冲区的数据 解码为JAVA对象）交由子
 * 类的doDecode()方法完成，实际上CumulativeProtocolDecoder就是在decode()反复的
 * 调用暴漏给子类实现的doDecode()方法。简而言之，当你认为读取到的数据已经够解码
 * 了，那么就返回true，否则就返回false。这 个CumulativeProtocolDecoder其实最重要
 * 的工作就是帮你完成了数据的累积，因为这个工 作是很烦琐的。
 */
public class CmccSipcDecoder extends CumulativeProtocolDecoder {
	private final Charset charset;

	public CmccSipcDecoder(Charset charset) {
		this.charset = charset;
	}

	public boolean doDecode(IoSession session, IoBuffer in, ProtocolDecoderOutput out) throws Exception {
		IoBuffer buffer = IoBuffer.allocate(100).setAutoExpand(true);
		CharsetDecoder cd = charset.newDecoder();
		/**
		  变量i：记录解析到了短信协议中的哪一行
		  变量matchCount：记录在当前行中读取到了哪一个字节
		  ①状态变量在解码器中经常被使用。假如数据的发送被拆成了多次(譬如：
		  短信协议的短信内容、消息报头被拆成了两次数据发送)，那么上面的代
		  码势必就会存在问题，因为当第二次调用doDecode()方法时，状态变量i、
		  matchCount 势必会被重置，也就是原来的状态值并没有被保存。那么我
		  们如何解决状态保存的问题呢？
		  将状态变量保存在IoSession 中或者是Decoder 实例自身，但推荐使用前者，因为
		  虽然Decoder 是单例的，其中的实例变量保存的状态在Decoder 实例销毁前始终保持，但
          Mina 并不保证每次调用doDecode()方法时都是同一个线程（这也就是说第一次调用
          doDecode()是IoProcessor-1 线程，第二次有可能就是IoProcessor-2 线程），这就会产生
            多线程中的实例变量的可视性问题。IoSession中使用一个同步的HashMap 保存对象，所以
            你不需要担心多线程带来的问题。
            ②使用IoSession 保存解码器的状态变量通常的写法如下所示：
			A. 在解码器中定义私有的内部类Context，然后将需要保存的状态变量定义在Context 中
			存储。
			B. 在解码器中定义方法获取这个Context 的实例，这个方法的实现要优先从IoSession 中
			获取Context。
			// 上下文作为保存状态的内部类的名字，意思很明显，就是让状态跟随上下文，在整个调
			//      用过程中都可以被保持。
			public class XXXDecoder extends CumulativeProtocolDecoder{
				private final AttributeKey CONTEXT = new AttributeKey(getClass(), "context" );
				public Context getContext(IoSession session){
					Context ctx=(Context)session.getAttribute(CONTEXT);
					if(ctx==null){
						ctx=new Context();
						session.setAttribute(CONTEXT,ctx);
					}
				}
				private class Context {
				//状态变量
				}
			}
		 */
		int matchCount = 0;
		int i = 1;
		String statusLine = "", sender = "", receiver = "", length = "", sms = "";
		while (in.hasRemaining()) {
			//一个字节一个字节读取
			byte b = in.get();
			buffer.put(b);
			// 当发现\n时，就需要判断
			if (b == 10 && i < 5) {
				matchCount++;
				if (i == 1) {
					buffer.flip();
					statusLine = buffer.getString(matchCount, cd);
					statusLine = statusLine.substring(0, statusLine.length() - 1);
					matchCount = 0;
					buffer.clear();
				}
				if (i == 2) {
					buffer.flip();
					sender = buffer.getString(matchCount, cd);
					sender = sender.substring(0, sender.length() - 1);
					matchCount = 0;
					buffer.clear();
				}
				if (i == 3) {
					buffer.flip();
					receiver = buffer.getString(matchCount, cd);
					receiver = receiver.substring(0, receiver.length() - 1);
					matchCount = 0;
					buffer.clear();
				}
				if (i == 4) {
					buffer.flip();
					length = buffer.getString(matchCount, cd);
					length = length.substring(0, length.length() - 1);
					matchCount = 0;
					buffer.clear();
				}
				i++;
			} else if (i == 5) {
				matchCount++;
				if (matchCount == Long.parseLong(length.split(": ")[1])) {
					buffer.flip();
					sms = buffer.getString(matchCount, cd);
					i++;
					break;
				}
			} else {
				matchCount++;
			}
		}
		SmsObject smsObject = new SmsObject();
		smsObject.setSender(sender.split(": ")[1]);
		smsObject.setReceiver(receiver.split(": ")[1]);
		smsObject.setMessage(sms);
		out.write(smsObject);
		return false;
	}

}
```

> [!note] `CumulativeProtocolDecoder` 的核心机制
> 只要有数据来就读取并**累积到内部的 `IoBuffer`**；**具体的拆包（把累积的数据解码为 JAVA 对象）交由子类的 `doDecode()` 完成**。
> `CumulativeProtocolDecoder` 在 `decode()` 中**反复调用**暴露给子类的 `doDecode()`。
> **`doDecode()` 返回值语义：认为读到的数据已经够解码了 → 返回 `true`；否则返回 `false`。**
> 它最重要的工作就是**帮你完成数据的累积**（这个工作很烦琐）。

> [!warning] 无状态版的问题（必须记住）
> 假如数据被拆成多次发送，第二次调用 `doDecode()` 时**状态变量 `i`、`matchCount` 会被重置，原来的状态值没有保存**。
> 状态可保存在 **IoSession** 或 **Decoder 实例自身**，但**推荐使用前者**（IoSession）。
> 理由：**虽然 Decoder 是单例的**，实例变量在销毁前始终保持，但 **Mina 并不保证每次调用 `doDecode()` 都是同一个线程**（第一次是 `IoProcessor-1`，第二次可能是 `IoProcessor-2`），**会产生多线程中的实例变量可见性问题**。
> 而 **`IoSession` 中使用一个同步的 HashMap 保存对象**，所以不需要担心多线程问题。

> [!warning] 原文笔误标注
> ① 注释中"忽略调剩余的数据"应为"忽略掉"；"暴漏"应为"暴露"；"工 作"中的多余空格系排版问题；
> ② 示例代码 `getContext(IoSession session)` **缺少 `return context;`**（原文代码中方法体在 `session.setAttribute(CONTEXT,ctx);` 后直接结束），属**原文代码缺失**，实际使用必须补上返回值。

##### 3.8.4.6 使用 Context 保存状态的 Decoder

```java
public class CmccSipcDecoderWithContext extends CumulativeProtocolDecoder {
	private final Charset charset;
	private final AttributeKey CONTEXT = new AttributeKey(getClass(), "context");

	public CmccSipcDecoderWithContext(Charset charset) {
		this.charset = charset;
	}

	@Override
	protected boolean doDecode(IoSession session, IoBuffer in, ProtocolDecoderOutput out) throws Exception {
		Context ctx = getContext(session);
		CharsetDecoder cd = charset.newDecoder();
		int matchCount = ctx.getMatchCount();
		int line = ctx.getLine();
		IoBuffer buffer = ctx.innerBuffer;
		String statusLine = ctx.getStatusLine(), sender = ctx.getSender(), receiver = ctx.getReceiver(), length = ctx.getLength(), sms = ctx.getSms();
		while (in.hasRemaining()) {
			byte b = in.get();
			matchCount++;
			buffer.put(b);
			if (line < 4 && b == 10) {
				if (line == 0) {
					buffer.flip();
					statusLine = buffer.getString(matchCount, cd);
					statusLine = statusLine.substring(0, statusLine.length() - 1);
					matchCount = 0;
					buffer.clear();
					ctx.setStatusLine(statusLine);
				}
				if (line == 1) {
					buffer.flip();
					sender = buffer.getString(matchCount, cd);
					sender = sender.substring(0, sender.length() - 1);
					matchCount = 0;
					buffer.clear();
					ctx.setSender(sender);
				}
				if (line == 2) {
					buffer.flip();
					receiver = buffer.getString(matchCount, cd);
					receiver = receiver.substring(0, receiver.length() - 1);
					matchCount = 0;
					buffer.clear();
					ctx.setReceiver(receiver);
				}
				if (line == 3) {
					buffer.flip();
					length = buffer.getString(matchCount, cd);
					length = length.substring(0, length.length() - 1);
					matchCount = 0;
					buffer.clear();
					ctx.setLength(length);
				}
				line++;
			} else if (line == 4) {
				if (matchCount == Long.parseLong(length.split(": ")[1])) {
					buffer.flip();
					sms = buffer.getString(matchCount, cd);
					ctx.setSms(sms);
					// 由于下面的break，这里需要调用else外面的两行代码
					ctx.setMatchCount(matchCount);
					ctx.setLine(line);
					break;
				}
			}
			ctx.setMatchCount(matchCount);
			ctx.setLine(line);
		}
		if (ctx.getLine() == 4 && Long.parseLong(ctx.getLength().split(": ")[1]) == ctx.getMatchCount()) {
			SmsObject smsObject = new SmsObject();
			smsObject.setSender(sender.split(": ")[1]);
			smsObject.setReceiver(receiver.split(": ")[1]);
			smsObject.setMessage(sms);
			out.write(smsObject);
			ctx.reset();
			return true;
		} else {
			return false;
		}
	}

	private Context getContext(IoSession session) {
		Context context = (Context) session.getAttribute(CONTEXT);
		if (context == null) {
			context = new Context();
			session.setAttribute(CONTEXT, context);
		}
		return context;
	}

	private class Context {
		private final IoBuffer innerBuffer;
		private String statusLine = "";
		private String sender = "";
		private String receiver = "";
		private String length = "";
		private String sms = "";

		public Context() {
			innerBuffer = IoBuffer.allocate(100).setAutoExpand(true);
		}

		private int matchCount = 0;
		private int line = 0;

		public int getMatchCount() { return matchCount; }
		public void setMatchCount(int matchCount) { this.matchCount = matchCount; }
		public int getLine() { return line; }
		public void setLine(int line) { this.line = line; }
		public String getStatusLine() { return statusLine; }
		public void setStatusLine(String statusLine) { this.statusLine = statusLine; }
		public String getSender() { return sender; }
		public void setSender(String sender) { this.sender = sender; }
		public String getReceiver() { return receiver; }
		public void setReceiver(String receiver) { this.receiver = receiver; }
		public String getLength() { return length; }
		public void setLength(String length) { this.length = length; }
		public String getSms() { return sms; }
		public void setSms(String sms) { this.sms = sms; }

		public void reset() {
			this.innerBuffer.clear();
			this.matchCount = 0;
			this.line = 0;
			this.statusLine = "";
			this.sender = "";
			this.receiver = "";
			this.length = "";
			this.sms = "";
		}
	}
}
```

> [!note] Context 模式三要素
> ① `private final AttributeKey CONTEXT = new AttributeKey(getClass(), "context");`
> ② `getContext(IoSession)`：**优先从 IoSession 取**，取不到则 new 一个并 `setAttribute`；
> ③ 私有内部类 `Context` 持有所有状态变量 + `IoBuffer innerBuffer`（构造里 `IoBuffer.allocate(100).setAutoExpand(true)`）+ `reset()`。
>
> 注意行号差：无状态版用 `i`（1~5），Context 版用 `line`（**0~4**）。

##### 3.8.4.7 `ProtocolCodecFactory` 工厂实现

```java
public class CmccSipcCodecFactory implements ProtocolCodecFactory {
	private final CmccSipcEncoder encoder;
	private final CmccSipcDecoder decoder;

	public CmccSipcCodecFactory() {
		this(Charset.defaultCharset());
	}

	public CmccSipcCodecFactory(Charset charSet) {
		this.encoder = new CmccSipcEncoder(charSet);
		this.decoder = new CmccSipcDecoder(charSet);
	}

	@Override
	public ProtocolDecoder getDecoder(IoSession session) throws Exception {
		return decoder;
	}

	@Override
	public ProtocolEncoder getEncoder(IoSession session) throws Exception {
		return encoder;
	}
}
```

##### 3.8.4.8 注册到过滤器链

```java
acceptor.getFilterChain().addLast("codec",new ProtocolCodecFilter(new CmccSipcCodecFactory(Charset.forName("UTF-8"))));
connector.getFilterChain().addLast("codec",new ProtocolCodecFilter(new CmccSipcCodecFactory(Charset.forName("UTF-8"))));
```

> [!warning] 原文笔误标注
> 客户端那一行原文写作 `newCmccSipcCodecFactory(...)`（`new` 与类名之间缺空格），此处已补空格。

### 3.9 多路分解的解码器（Demux）

#### 3.9.1 要解决的问题

> [!question] 场景
> 假设一段数据发送过来，需要**根据某种条件决定使用哪个解码器**，而不是使用一个固定的解码器，该如何做？

使用 **`org.apache.mina.filter.codec.demux`** 包完成这种**多路分离（Demultiplexes）** 的解码工作，即**同时注册多个解码器，运行时依据传入的数据决定使用哪个解码器**。

> [!note] 举例
> 依据**状态行**判断使用 **1.0 版本的短信协议解码器**还是 **2.0 版本的短信协议解码器**。

#### 3.9.2 Demux 开发编解码器的步骤

| 步骤 | 内容 |
|---|---|
| a | 定义 Client 端、Server 端**发送、接收的数据对象** |
| b | 使用 Demux 编写**编码器**是实现 **`MessageEncoder<T>`** 接口（T 是要编码的数据对象），这个 `MessageEncoder` 会在 **`DemuxingProtocolEncoder`** 中调用 |
| c | 使用 Demux 编写**解码器**是实现 **`MessageDecoder`** 接口，这个 `MessageDecoder` 接口在 **`DemuxingProtocolDecoder`** 对象中 |
| d | 在 **`DemuxingProtocolCodecFactory`** 中调用 **`addMessageEncoder()`、`addMessageDecoder()`** 方法组装编解码器 |

> [!warning] 原文笔误标注
> 正文出现 `MessageDeacoder` 与 `DmuxingProtocolDecoder` 两处拼写错误，应为 **`MessageDecoder`** 与 **`DemuxingProtocolDecoder`**。

#### 3.9.3 接口说明

```java
public interface MessageEncoder<T> {
void encode(IoSession session, T message, ProtocolEncoderOutput out)
throws Exception;
}
```

> [!note] 与 `ProtocolEncoder` 的区别
> **区别就是 `Object message` 被泛型具体化了类型，你不需要手动的类型转换了。**

```java
public interface MessageDecoder {
    static MessageDecoderResult OK = MessageDecoderResult.OK;
    static MessageDecoderResult NEED_DATA = MessageDecoderResult.NEED_DATA;
    static MessageDecoderResult NOT_OK = MessageDecoderResult.NOT_OK;
    MessageDecoderResult decodable(IoSession session, IoBuffer in);
    MessageDecoderResult decode(IoSession session, IoBuffer in,
    ProtocolDecoderOutput out) throws Exception;
    void finishDecode(IoSession session, ProtocolDecoderOutput out)
    throws Exception;
}
```

**`decodable()` 的三个返回值：**

| 返回值 | 含义 |
|---|---|
| `MessageDecoderResult.OK` | 这个解码器**可以解码**读入的数据，然后调用 `decode()` 方法 |
| `MessageDecoderResult.NOT_OK` | 这个解码器**不适合**解码数据，然后检查其他解码器；**如果都不满足会抛出异常** |
| `MessageDecoderResult.NEED_DATA` | 当前读入的数据**不够判断**是否能够用这个解码器解码，然后再次调用 `decodable()` 检查其它解码器；**如果都是 `NEED_DATA`，则等待下次输入** |

> [!note] `decodable()` 是"预读取"
> **`decodable()` 方法对参数 `IoBuffer in` 的任何操作在方法结束之后都会复原**——即不必担心调用 `decode()` 时 `position` 已经不在缓冲区起始位置。
> 这个方法**相当于预读取，用于判断是否是可用的解码器**。

**`decode()` 的三个返回值：**

| 返回值 | 含义 |
|---|---|
| `MessageDecoderResult.NOT_OK` | 解码失败，**会抛异常** |
| `MessageDecoderResult.NEED_DATA` | 数据不够，需要读到新数据后**再次调用 `decode()`** |
| `MessageDecoderResult.OK` | 解码成功 |

#### 3.9.4 示例：加减法多路分解

**规则：**
1. 客户端传入**两个 int 类型的数字**，还有一个 **char 类型的符号**；
2. 如果符号是 **`+`**，服务端就用 **1 号解码器**，对两个数字**相加**，把结果返回给客户端；
3. 如果符号是 **`-`**，服务端就使用 **2 号解码器**，将两个数字**变为相反数**然后相加，把结果返回给客户端。

**数据对象：**

```java
// 客户端发送的数据对象
public class SendMessage {
	private int i = 0;
	private int j = 0;
	private char symbol = '+';
    // getter setter

// 服务端发送的返回结果对象
public class ResultMessage {
	private int result = 0;
     // getter setter
```

**1 号解码器（符号 `+`）：**

```java
// 服务端使用的SendMessage的1号解码器
public class SendMessageDecoderPositive implements MessageDecoder 	{
	@Override
	public MessageDecoderResult decodable(IoSession session, IoBuffer in) {
		/**
		 * 因为客户端发送的SendMessage 的前两个字节（char）就是符号位，所以我们在decodable()
			方法中对此条件进行了判断，之后读到两个字节，并且这两个字节表示的字符是+时，才认
			为这个解码器可用。
		 */
		if (in.remaining() < 2)
			return MessageDecoderResult.NEED_DATA;
		else {
			char symbol = in.getChar();
			if (symbol == '+') {
				return MessageDecoderResult.OK;
			} else {
				return MessageDecoderResult.NOT_OK;
			}
		}
	}

	@Override
	public MessageDecoderResult decode(IoSession session, IoBuffer in, ProtocolDecoderOutput out) throws Exception {
		SendMessage sm = new SendMessage();
		sm.setSymbol(in.getChar());
		sm.setI(in.getInt());
		sm.setJ(in.getInt());
		out.write(sm);
		return MessageDecoderResult.OK;
	}
	@Override
	public void finishDecode(IoSession arg0, ProtocolDecoderOutput arg1) throws Exception {
	}
}
```

**2 号解码器（符号 `-`，取相反数）：**

```java
// 服务端使用的SendMessage的2号解码器
public class SendMessageDecoderNegative implements MessageDecoder {

	@Override
	public MessageDecoderResult decodable(IoSession session, IoBuffer in) {
		if (in.remaining() < 2)
			return MessageDecoderResult.NEED_DATA;
		else {
			char symbol = in.getChar();
			if (symbol == '-') {
				return MessageDecoderResult.OK;
			} else {
				return MessageDecoderResult.NOT_OK;
			}
		}
	}

	@Override
	public MessageDecoderResult decode(IoSession session, IoBuffer in, ProtocolDecoderOutput out) throws Exception {
		SendMessage sm = new SendMessage();
		sm.setSymbol(in.getChar());
		sm.setI(-in.getInt());
		sm.setJ(-in.getInt());
		out.write(sm);
		return MessageDecoderResult.OK;
	}

	@Override
	public void finishDecode(IoSession arg0, ProtocolDecoderOutput arg1) throws Exception {
	}
}
```

**服务端结果编码器 / 客户端结果解码器：**

```java
// 服务端使用的ResultMessage的编码器
public class ResultMessageEncoder implements MessageEncoder<ResultMessage> {
	@Override
	public void encode(IoSession session, ResultMessage message, ProtocolEncoderOutput out) throws Exception {
		IoBuffer buffer = IoBuffer.allocate(4);
		buffer.putInt(message.getResult());
		buffer.flip();
		out.write(buffer);
	}
}

// 客户端使用的ResultMessage的解码器
public class ResultMessageDecoder implements MessageDecoder {
	@Override
	public MessageDecoderResult decodable(IoSession session, IoBuffer in) {
		if (in.remaining() < 4)
			return MessageDecoderResult.NEED_DATA;
		else if (in.remaining() == 4)
			return MessageDecoderResult.OK;
		else
			return MessageDecoderResult.NOT_OK;
	}

	@Override
	public MessageDecoderResult decode(IoSession session, IoBuffer in, ProtocolDecoderOutput out) throws Exception {
		ResultMessage rm = new ResultMessage();
		rm.setResult(in.getInt());
		out.write(rm);
		return MessageDecoderResult.OK;
	}

	@Override
	public void finishDecode(IoSession session, ProtocolDecoderOutput out) throws Exception {
		// undo
	}
}
```

**组装工厂：**

```java
// 组装这些编解码器的工厂
public class MathProtocolCodecFactory extends DemuxingProtocolCodecFactory {

	public MathProtocolCodecFactory(boolean server) {
		if (server) {
			super.addMessageEncoder(ResultMessage.class, ResultMessageEncoder.class);
			super.addMessageDecoder(SendMessageDecoderPositive.class);
			super.addMessageDecoder(SendMessageDecoderNegative.class);
		} else {
			super.addMessageEncoder(SendMessage.class, SendMessageEncoder.class);
			super.addMessageDecoder(ResultMessageDecoder.class);
		}
	}
}
// 在server端调用时：
acceptor.getFilterChain().addLast("codec", new ProtocolCodecFilter(new MathProtocolCodecFactory(true)));
// 在client端调用时：
acceptor.getFilterChain().addLast("codec", new ProtocolCodecFilter(new MathProtocolCodecFactory(false)));
```

> [!note] 编码长度
> `ResultMessageEncoder` 用 `IoBuffer.allocate(4)` + `putInt` —— **一个 int = 4 字节**；`ResultMessageDecoder` 的 `decodable()` 据此判断 `remaining() < 4` 返回 `NEED_DATA`、`== 4` 返回 `OK`、否则 `NOT_OK`。
> **`decodable()` 的判定字段：符号位占前 2 字节（char），所以 `remaining() < 2` → `NEED_DATA`。**

> [!warning] 原文笔误标注
> 客户端调用示例写的是 `acceptor.getFilterChain()...`（应为 **`connector`**），属原文笔误。

### 3.10 线程模型配置

#### 3.10.1 Mina 默认使用线程的三个地方

| 组件 | 线程行为 |
|---|---|
| ① **`IoAcceptor`** | 用于接收客户端的连接请求。**每监听一个端口（每调用一次 `bind()` 方法），都启用一个线程**，监听该端口是否有数据到来，**一旦发现就创建 `IoSession` 对象** |
| ② **`IoConnector`** | 用于与服务端建立连接。**每连接一个服务端（每调用一次 `connect()` 方法），就启用一个线程，不能改变**。这个线程监听是否有连接建立，**一旦发现就创建一个 `IoSession` 对象** |
| ③ **`IoProcessor`** | 执行真正的 IO 操作。**默认启用的线程个数是 CPU 的核数 + 1**。单 CPU 双核的，创建 **3 个**线程。即一个 `IoAcceptor` 或 `IoConnector` 默认会关联一个 **`IoProcessor` 池**，这个池中有 **3 个 `IoProcessor`** |

**调整 `IoProcessor` 数量：**

```java
IoAcceptor acceptor=new NioSocketAcceptor(5);
IoConnector connector=new NioSocketConnector(5);
```

> [!note] 效果
> 上面每个 `IoProcessor` 池中的数量变为 **5 个**，即**可以同时处理 5 个读写操作**。

> [!warning] 与解码器状态的关联（重要）
> 上面多路分解的解码器中，**不能将变量保存在 Decoder 本身上**，就是因为使用了 **`IoProcessor` 线程池**——
> **不保证每次执行 `doDecode()` 方法的都是同一个 `IoProcessor`**，而 `IoProcessor` 又关联 Decoder，因此**不能保证每次执行 `doDecode()` 方法的都是同一个 Decoder**。

#### 3.10.2 Mina 的完整工作流程

| 步骤 | 内容 |
|---|---|
| ① | 当 **`IoService` 实例创建时**，同时**一个关联在 `IoService` 上的 `IoProcessor` 池也被创建** |
| ② | 当 `IoService` 建立套接字（`IoAcceptor` 的 **`bind()`** 或 `IoConnector` 的 **`connect()`** 被调用时），**`IoService` 从线程池中取出一个线程，监听套接字端口** |
| ③ | 当 `IoService` 监听到套接字上有连接请求时，**建立 `IoSession` 对象**，**从 `IoProcessor` 池中取出一个 `IoProcessor` 实例**执行这个会话通道上的过滤器、`IoHandler` |
| ④ | 当这条 `IoSession` 通道**进入空闲或者关闭**时，**`IoProcessor` 被回收** |

#### 3.10.3 `ExecutorFilter`：把某些事件方法放到独立线程

> [!note] 默认模型的局限
> 上面是 Mina 默认的线程工作方式：对于**一个 `IoProcessor` 负责执行一个会话上的所有过滤器、`IoHandler`**——也就是**对于 IO 读写来说是单线程工作方式**。
> 假如想让某个事件方法（譬如 **`sessionIdle()`、`sessionOpened()`** 等）在单独的线程中运行（也就是**非 `IoProcessor` 所在的线程**），就需要用到 **`ExecutorFilter`** 过滤器。

**① 原理**：`IoProcessor` 的构造方法中有一个参数是 `java.util.concurrent.Executor`，也就是可以让 `IoProcessor` 调用的过滤器、`IoHandler` 中的**某些事件方法在线程池分配的线程上独立运行**，而不是运行在 `IoProcessor` 所在的线程。

```java
acceptor.getFilterChain().addLast("executor", new ExecutorFilter());
```

**② `ExecutorFilter` 的重载构造参数主要指定：**

**a. 线程的属性信息**：核心大小、最大大小、等待队列的性质。

**b. 线程池实现**：`ExecutorFilter` **内部默认使用的是 `OrderedThreadPoolExecutor`** 作为线程池的实现。

> [!note] 为什么默认用 `OrderedThreadPoolExecutor`
> 从名字上可以看出是**保证各个事件在多线程执行中的顺序**：
> - 各个事件方法的执行是**排他的**，即**不可能出现两个事件方法被同时执行**；
> - **`messageReceived()` 总是在 `sessionClosed()` 方法之前执行**。
>
> 因为**多线程的执行是异步的**，如果没有 `OrderedThreadPoolExecutor` 来保证 `IoHandler` 中方法的调用顺序，**可能会出现严重的问题**。
> 但如果你的代码**确实没有依赖于 `IoHandler` 中事件方法的执行顺序**，那么可以使用 **`UnorderedThreadPoolExecutor`**。
>
> **因此，最好不要改变默认的 Executor 实现**，否则事件执行顺序会混乱，譬如 **`messageReceived()`、`messageSent()` 方法被同时执行**。

**c. 哪些事件方法用这个线程池执行**：线程池可以异步执行的事件类型位于 **`IoEventType`** 中的**九个枚举值**中**除了 `SESSION_CREATED` 之外的其余 8 个**。

```java
public enum IoEventType {
    SESSION_CREATED,
    SESSION_OPENED,
    SESSION_CLOSED,
    MESSAGE_RECEIVED,
    MESSAGE_SENT,
    SESSION_IDLE,
    EXCEPTION_CAUGHT,
    WRITE,
    CLOSE,
}
```

> [!warning] 硬性限制
> 这说明 **Session 建立的事件只能与 `IoProcessor` 在同一个线程上执行**。
> **绝对不能开启线程让其执行 `sessionCreated()` 方法。**

**默认情况下（没有配置关注的事件类型），有如下六个事件方法会被自动使用线程池异步执行：**

```
IoEventType.EXCEPTION_CAUGHT,
IoEventType.MESSAGE_RECEIVED,
IoEventType.MESSAGE_SENT,
IoEventType.SESSION_CLOSED,
IoEventType.SESSION_IDLE,
IoEventType.SESSION_OPENED
```

> [!note] 9 - 1 = 8 可用；默认启用 6 个
> 九个枚举中 `SESSION_CREATED` 不可异步 → 剩 8 个可用；默认配置下其中 **6 个**被启用（`WRITE`、`CLOSE` 不在默认列表中）。

**d. 工作机制**：`ExecutorFilter` 的工作机制很简单，就是在**调用下一个过滤器的事件方法时**，把其交给 **`Executor` 的 `execute(Runnable runnable)`** 方法来执行。

> [!note] 也可以自己开线程，但会失去可配置性
> 你自己在 `IoHandler` 或某个过滤器的事件方法中开启一个线程，也可以完成同样的功能，**只不过这样做，你就失去了程序的可配置性，线程调用的代码也会完全耦合在代码中**。

#### 3.10.4 `ExecutorFilter` 的使用场景

> [!warning] 放置位置很重要
> 如果你真的打算使用这个 `ExecutorFilter`，那么**最好想清楚它该放在过滤器链的哪个位置**，针对哪些事件做异步处理机制。
> **一般 `ExecutorFilter` 都是要放在 `ProtocolCodecFilter` 过滤器的后面**——
> 也就是**不要让编解码运行在独立的线程上，而是要运行在 `IoProcessor` 所在的线程**，因为**编解码处理的数据都是由 `IoProcessor` 读取和发送的，没必要开启新的线程，否则性能反而会下降**。
>
> **典型场景**：将**业务逻辑**（譬如：**耗时的数据库操作**）放在单独的线程中运行；也就是说**与 IO 处理无关的操作**可以考虑使用 `ExecutorFilter` 来异步执行。

### 3.11 UDP 协议示例

> [!note] 与 TCP 的差别极小
> **MINA 中 UDP 协议和 TCP 协议没什么太大区别，只是将实现类换成 `XXXDatagramYYY`**，这是使用框架的好处，**统一了编程模型**。

**服务端：**

```java
public class UDPServer {
	public static void main(String[] args) throws IOException {
		IoAcceptor acceptor = new NioDatagramAcceptor();
		acceptor.setHandler(new UDPServerHandler());
		acceptor.getFilterChain().addLast("logger", new LoggingFilter());
		((DatagramSessionConfig)acceptor.getSessionConfig()).setReuseAddress(true);
		acceptor.bind(new InetSocketAddress(9122));
	}

}

class UDPServerHandler extends IoHandlerAdapter {
	public void messageReceived(IoSession session, Object message) throws Exception {
		IoBuffer buffer = (IoBuffer)message;
		String msg = buffer.getString(3, Charset.forName("UTF-8").newDecoder());
		System.out.println(msg);
	}
}
```

**客户端：**

```java
public class UDPClient {
	public static void main(String[] args) throws CharacterCodingException {
		IoConnector connector = new NioDatagramConnector();
		connector.setHandler(new UDPClientHandler());
		ConnectFuture connFuture = connector.connect(new InetSocketAddress("localhost",9122));
		connFuture.awaitUninterruptibly();
		IoSession session = connFuture.getSession();
		IoBuffer buffer = IoBuffer.allocate(3);
		buffer.putString("OK!", Charset.forName("UTF-8").newEncoder());
		buffer.flip();
		WriteFuture future = session.write(buffer);
		future.awaitUninterruptibly();
		connector.dispose();
	}
}

// 方法全是空，因为在main方法发送数据
class UDPClientHandler extends IoHandlerAdapter {
	;
}
```

| 对比项 | TCP | UDP |
|---|---|---|
| Acceptor / Connector | `NioSocketAcceptor` / `NioSocketConnector` | **`NioDatagramAcceptor` / `NioDatagramConnector`** |
| 端口 | 4000（示例） | **9122** |
| 额外配置 | `ProtocolCodecFilter` | `LoggingFilter` + **`((DatagramSessionConfig)...).setReuseAddress(true)`** |
| Handler 取消息 | `message.toString()`（有 TextLine 编解码器） | **`(IoBuffer) message` + `buffer.getString(3, decoder)`** |

> [!note] UDP 客户端流程
> `connect()` → `awaitUninterruptibly()` → `getSession()` → `IoBuffer.allocate(3)` + `putString("OK!")` + **`flip()`** → `session.write(buffer)` → `future.awaitUninterruptibly()` → **`connector.dispose()`**（否则 JVM 不退出，见 2.5）。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Mina 全称是什么？它的异步 IO 底层默认用什么？
> 2. Mina 执行流程的四个组件及各自职责？**与裸 NIO 最大的结构差异是什么**（Selector 数量/分工）？
> 3. 写 Server 的四步是什么？`TextLineCodecFactory` 默认最大消息长度是多少、建议调到多少？
> 4. `NioSocketAcceptor` 底层调用哪个类？用 APR 库时换成哪个、为什么？
> 5. `sessionCreated` 与 `sessionOpened` 在 TCP/UDP 下的语义差异？（提示：UDP 下 `sessionCreated` 只调用第一次）
> 6. `sessionIdle` 在 UDP 下会调用吗？`messageSent` 能用来发送消息吗？
> 7. 为什么 `IoSession.close()` 后 JVM 仍不退出？该怎么办？
> 8. 发送消息应该在哪些回调里调用 `write()`？两者时机有何不同？
> 9. `IoAcceptor` 相比传统 `ServerSocket` 的独特能力是什么？`IoConnector.connect(remote, local)` 第二参数不传会怎样？
> 10. `IoSession.read()` 默认能用吗？怎么开启？为什么 Server 端一般不用它？
> 11. 为什么要有 `IoBuffer`？它和 `ByteBuffer` 的两个共同点/差异？线程安全吗？
> 12. `allocate(capacity, useDirectBuffer)` 第二参数默认是什么？`setAutoExpand` 默认开启吗？`order()` 默认字节序？
> 13. `prefixedDataAvailable` 的判定等式是什么？`prefixLength` 只能取哪些值？
> 14. 看到返回 `XXXFuture` 说明什么？四个主要子类？两种"连接成功后拿 session"的写法及区别？
> 15. 用监听器方式时，输出顺序是什么？为什么先输出 `***`？
> 16. SLF4J 三种日志实现各需哪些 jar？三条注意事项？原文在哪一处自相矛盾？
> 17. `LoggingFilter` 如何给某类信息指定日志级别？举例方法名。
> 18. 过滤器链默认 `getAll()` 返回什么？隐藏的两个过滤器叫什么、各自作用？`addFirst` 的"头部"是相对谁？
> 19. 过滤器生命周期六回调的顺序？`init()`/`destroy()` 被调用的前提是什么？
> 20. 自定义过滤器注册后，完整执行顺序串是什么？`init/onPreAdd/onPostAdd` 是在 Server 启动时调用吗？
> 21. 3 个 IoProcessor + 5 个并发请求，`init()` 被调用几次？为什么？
> 22. 应用层协议指定"数据读取截止点"的三种方式及各自例子？
> 23. Encoder 编写五步（A~E）？为什么 `write()` 前必须 `flip()`？生成 `L:` 长度时为什么用 `getBytes(charset).length`？
> 24. `CumulativeProtocolDecoder` 帮你做了什么？`doDecode()` 返回 true/false 的含义？
> 25. **为什么解码器状态要存 `IoSession` 而不是 Decoder 实例自身？**（从 IoProcessor 线程池角度答）
> 26. Context 模式三要素（`AttributeKey`、`getContext`、`Context` 内部类）？无状态版用 `i`（1~5），Context 版 `line` 的取值范围是多少？
> 27. Demux 的四个开发步骤？`decodable()` 与 `decode()` 各有哪些返回值、含义是什么？
> 28. `decodable()` 对 `IoBuffer` 的操作会留下副作用吗？为什么？
> 29. Mina 默认三个用线程的地方？`IoProcessor` 默认线程数公式？单 CPU 双核是多少？
> 30. Mina 完整工作流程四步？
> 31. `ExecutorFilter` 默认线程池实现是什么、为什么？什么时候可以换成 `UnorderedThreadPoolExecutor`？
> 32. `IoEventType` 有九个枚举，**不能**异步的是哪个？默认自动异步的六个是哪些？
> 33. `ExecutorFilter` 应该放在 `ProtocolCodecFilter` 的**前面还是后面**？为什么？典型使用场景是什么？
> 34. UDP 的服务端/客户端实现类分别叫什么？端口是多少？需要设置哪个特殊的 SessionConfig 项？

## 相关笔记

- [[ApacheMina]]
- **IoService**
- **IoAcceptor**
- **IoConnector**
- **IoProcessor**
- **IoSession**
- **IoBuffer**
- **IoFuture**
- **IoFilter**
- **IoHandler**
- **ProtocolCodecFilter**
- **CumulativeProtocolDecoder**
- **DemuxingProtocolCodecFactory**
- **ExecutorFilter**
- [[NIO]]
- **Selector**
- **长连接**
- **短连接**
- **SLF4J**
- **应用层协议**
- **Java网络**
