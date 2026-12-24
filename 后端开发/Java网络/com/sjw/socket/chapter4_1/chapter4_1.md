---
title: "chapter4_1：TCP 并发回显服务器"
source: "311f57d28231f4c3.txt; 788d581de3ee832e.txt; 5753f9f92c5d5279.txt; cda15764c4e1620b.txt; cf4f8260bef64554.txt"
author: ""
tags:
  - 后端开发
  - Java网络编程
  - TCP并发
  - 线程池
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 9603
---

# chapter4_1：TCP 并发回显服务器

> [!abstract] 主线
> 本章把 TCP 回显拆成可复用的 `EchoProtocol`，再比较“每连接一线程”、固定工作线程池和 `Executor` 三种并发调度方式，最后用 `TimelimitEchoProtocol` 给连接处理增加总时限。复习重点是**阻塞IO**下线程如何被占用、任务队列如何形成背压、socket 生命周期由谁负责，以及超时检查为何不能替代 I/O 超时。

## 目录概览

1. `EchoProtocol.java`：回显协议与日志记录。
2. `TCPEchoServerExecutor.java`：基于 `Executor` 的任务提交。
3. `TCPEchoServerPool.java`：手写固定工作线程池。
4. `TCPEchoServerThread.java`：每客户端创建一个线程。
5. `TimelimitEchoProtocol.java`：限制处理总时长。

## 1 EchoProtocol.java：可运行的回显任务

### 1.1 作用

`EchoProtocol` 同时提供静态处理方法和 `Runnable` 适配层。服务器 accept 到客户端 socket 后，可直接调用 `handleEchoClient()`，也可把 `new EchoProtocol(socket, logger)` 提交给线程或执行器。

| 字段 | 含义 |
|---|---|
| `BUFSIZE=32` | 每次读取最多 32 字节，不代表应用消息边界 |
| `clntSocket` | 当前客户端连接 |
| `logger` | 多线程共享的 `java.util.logging.Logger` |

### 1.2 原始代码

```java
package com.sjw.socket.chapter4_1;

import java.io.*;
import java.net.Socket;
import java.util.logging.Level;
import java.util.logging.Logger;

public class EchoProtocol implements Runnable {
	private static final int BUFSIZE = 32;

	private Socket clntSocket;
	
	
	/*
	 * Logger:代表本地或远端的一个日志记录工具
	 * 
	 * 服务器上可以有多个日志记录器，每个记录器以不同方式负责不同需求。例如：分别记录操作，安全和错误
	 * 信息
	 * 
	 * 每个日志记录器有一个全局名称，Logger logger = Logger.getLogger("pratical");pratical是它的全局名称，
	 * 如果这个名字的日志记录器不存在，则用这个名字创建一个新的记录器。否则，返回已存在的记录器实例。
	 * 无论调用多少次，都返回同一个实例。
	 * 
	 * 日志有等级或严格度的概念。Level类封装了消息的重要程度信息，每个Logger实例有一个当前等级，每条日志
	 * 消息也有对应的等级，低于Logger实例的当前等级的消息将被抛弃(即不写入日志)。Level实例公有7种等级，或
	 * 用户内置等级(一般不必要)，分别为：severe,warning,info,config,fine,finer,finest
	 * 
	 * 当你写日志时，消息被发送到一个或多个Handler实例中。默认情况，logger有一个ConsoleHandler用来将消息
	 * 打印到System.err中。也可以为一个logger改变或者添加一个handler(如：FileHandler)。每个handler也有自己
	 * 最小的日志等级，因此要发布一条消息，它的等级必须同时高于logger和handler的等级阀值
	 * 
	 * Logger是线程安全的，可在不同线程中调用它的方法。如果没这个特征，由不同线程记录的不同消息将错乱无章
	 * 的写到日志中去。
	 * 
	 * Logger：查找/创建
	 * static Logger getLogger(String name)
	 * static Logger getLogger(String name, String resouceBundleName)
	 * 
	 * Logger：记录日志信息
	 * void severe(String msg)
	 * void waring(String msg)
	 * void info(String msg)
	 * void config(String msg)
	 * void fine(String msg)
	 * void finer(String msg)
	 * void finest(String msg)
	 * void entering(String sourceClass, String sourceMethod)
	 * void entering(String sourceClass, String sourceMethod, Object param)
	 * void entering(String sourceClass, String sourceMethod, Object[] params)
	 * void exiting(String sourceClass, String sourceMethod)
	 * void exiting(String sourceClass, String sourceMethod, Object reuslt)
	 * void throwing(String sourceClass, String sourceMethod, Throwable thrown)
	 * 
	 * void log(Level level, String msg)
	 * void log(Level level, String msg, Throwable thrown)
	 * 前7中方法根据其名字对应的等级，将给定符合等级的消息写入日志。
	 * entering和exiting在程序进入/退出给定类的指定方法时将记录日志信息。
	 * throwing用于将指定方法所抛出的异常信息写入日志。
	 * log方法是一般性日志记录方式，该方法可以指定需要记录的消息等级和内容。
	 * 
	 * Logger：设置/获取日志的等级和处理器
	 * Handler[] getHandlers()
	 * void addHandler(Handler handler)
	 * void removeHandler(Handler handler)
	 * 
	 * Level getLevel()
	 * void setLevel(Level level)
	 * boolean isLoggable(Level level)
	 * getHandlers()返回一个包含了和该记录器关联的所有日志处理器数组。
	 * getLevel和setLevel用于获取/设置日志记录器的最小等级
	 */
	private Logger logger;

	public EchoProtocol(Socket clntSocket, Logger logger) {
		this.clntSocket = clntSocket;
		this.logger = logger;
	}

	public static void handleEchoClient(Socket clntSocket, Logger logger) {
		try {
			InputStream in = clntSocket.getInputStream();
			OutputStream out = clntSocket.getOutputStream();

			int recvMsgSize;
			int totalBytesEchoed = 0;
			byte[] echoBuffer = new byte[BUFSIZE];

			while ((recvMsgSize = in.read(echoBuffer)) != -1) {
				out.write(echoBuffer, 0, recvMsgSize);
				totalBytesEchoed += recvMsgSize;
			}

			logger.info("Client " + clntSocket.getRemoteSocketAddress()
					+ ", echoed " + totalBytesEchoed + " bytes ");
		} catch (IOException ex) {
			logger.log(Level.WARNING, "Exception in echo protocol", ex);
		} finally {
			try {
				clntSocket.close();
			} catch(IOException ex) {
				;
			}
		}
	}

	public void run() {
		handleEchoClient(clntSocket, logger);
	}

}
```

### 1.3 关键方法逐行解读

1. 构造器保存 socket 与 logger，不立即执行 I/O。
2. `getInputStream()` / `getOutputStream()` 取得同一全双工 TCP 连接的双向流。
3. `in.read(echoBuffer)` 每次返回 `1..32` 字节或 EOF `-1`；返回的块不是协议消息。
4. `out.write(buffer, 0, recvMsgSize)` 只回写本次有效字节，避免把缓冲区残留数据发回。
5. `totalBytesEchoed` 累计整个连接的回显字节数，连接结束后用 `INFO` 记录。
6. I/O 异常记录为 `WARNING`；`finally` 无论成功失败都关闭客户端 socket。
7. `run()` 仅委托静态方法，使同一协议可被多种**并发模型**复用。

> [!note] 生命周期所有权
> 接收 `Socket` 的协议任务负责最终关闭它；服务器调度层只负责 accept 和提交任务。职责明确可避免连接泄漏或重复关闭逻辑散落。

### 1.4 Logger 机制与原文笔误

日志消息要同时通过 `Logger` 和 `Handler` 的级别阈值。标准等级由高到低常见为 `SEVERE`、`WARNING`、`INFO`、`CONFIG`、`FINE`、`FINER`、`FINEST`；`Logger` 可供多个处理线程共享。

> [!warning] 原文 API 拼写
> 注释中的 `waring` 应为 `warning`，`resouceBundleName` 应为 `resourceBundleName`，`reuslt` 应为 `result`；示例 logger 名 `pratical` 也疑似 `practical` 的拼写错误。

### 1.5 协议与并发易错点

- 循环结束条件是客户端关闭输出方向或整个连接；若双方都等待，连接可永久占用工作线程。
- `OutputStream` 未包装缓冲流，因此每次 `write()` 会直接交给 socket 输出流；这里无需依赖 `flush()` 才能发送。
- `finally` 中关闭失败被空语句吞掉，无法观测资源释放异常。
- `totalBytesEchoed` 为 `int`，超长连接累计超过约 2 GiB 后可能溢出，计量更适合 `long`。

## 2 TCPEchoServerExecutor.java：CachedThreadPool 调度

### 2.1 作用与结构

主线程只执行 `accept()` 和 `execute()`；实际连接 I/O 由 `newCachedThreadPool()` 管理的线程执行。`Executor` 把“提交任务”与“如何创建、复用、排队线程”解耦。

```text
accept socket → new EchoProtocol(socket, logger) → Executor.execute(task)
                                                   ↓
                                           工作线程运行 run()
```

### 2.2 原始代码

```java
package com.sjw.socket.chapter4_1;


import java.net.*;
import java.util.concurrent.Executor;
import java.util.concurrent.Executors;
import java.util.logging.Logger;

/*
 * Executor接口代表一种根据某种策略执行Runnable实例的对象，其中可能包括排队和调度的细节，或如何选择
 * 要执行的任务。它只有一个方法
 * interface Executor {
 * 	   void Execute(Runnable task)
 * }
 * 
 * Java提供大量Executor内置实现，也可对实现进行扩展。ExecutorService接口继承Executor接口，并提供一个
 * 更高级工具来关闭服务器，包括正常的关闭和突然的关闭。ExecutorService还允许完成一个任务后返回一个结果，
 * 这就需要用到Callable接口。Excutors类的各种静态工厂方法可以获取不同ExecutorService的实例
 * 
 * Executor方法中，如果一个"工人"线程死掉了，会创建一个新的线程代替它。
 * 循环时，任务会在Executor的内部排队，而不是以前写的代码会在服务器那样的网络系统中排队
 * 
 */
public class TCPEchoServerExecutor {

	public static void main(String[] args) throws Exception {
		int echoServPort = 8111;
		
		ServerSocket servSocket = new ServerSocket(echoServPort);
		
		Logger logger = Logger.getLogger("pratical");
		
		/*
		 * CachedThreadPool：当调用它的execute时，如果必要它将创建一个新的线程来处理任务。然而，它首先
		 * 尝试使用已有的线程。如果一个线程空闲了60s以上，则将移出线程池。
		 */
		Executor service = Executors.newCachedThreadPool();
		
		/*
		 * 在使用CachedThreadPool一段时间后(即while循环一段时间后)，它到达稳定状态时，
		 * 缓存线程池将保持合适的线程数，以使每个线程都保持忙碌，同时又很少创建和销毁线程
		 */
		while(true) {
			Socket clntSocket = servSocket.accept();
			service.execute(new EchoProtocol(clntSocket, logger));
		}
	}

}
```

### 2.3 关键方法逐行解读

1. `new ServerSocket(8111)` 建立监听 socket。
2. `Logger.getLogger("pratical")` 返回同名共享 logger。
3. `Executors.newCachedThreadPool()` 优先复用空闲线程，无可用线程时创建新线程；默认空闲约 60 秒回收。
4. `accept()` 仍由主线程串行调用，但它只等待连接，不处理连接数据。
5. 每个 socket 被包装成 `EchoProtocol` 并提交，任务结束时协议对象关闭 socket。

> [!warning] CachedThreadPool 不是容量保护
> 缓存线程池的最大线程数实际上近乎无界，底层通常以 `SynchronousQueue` 直接移交任务，而不是用有界队列积压。若大量慢客户端长期占据阻塞读，线程数可快速增长并耗尽内存或调度能力。

### 2.4 接口选择与关闭问题

- 变量声明为 `Executor`，只能调用 `execute()`，无法调用 `shutdown()` / `shutdownNow()`；若需要服务生命周期管理，应持有 `ExecutorService`。
- `Executor.execute` 方法名是小写 `execute`，原注释写成 `Execute`；`Excutors` 应为 `Executors`。
- 监听 socket 没有关闭路径，`while(true)` 也没有中断或优雅停机策略。
- 任务提交若抛 `RejectedExecutionException`，当前代码不会关闭刚 accept 的 socket；对当前 cached pool 通常不会拒绝，除非执行器已关闭。

## 3 TCPEchoServerPool.java：手写固定工作线程池

### 3.1 作用与并发模型

程序预先创建 10 个线程；每个线程重复执行“`accept()` → 同步服务该客户端 → 回到 `accept()`”。线程总数固定，避免每连接创建线程的无限增长。

```text
同一个 ServerSocket
 ├─ worker-1: accept → handle client → accept
 ├─ worker-2: accept → handle client → accept
 └─ ... 共 10 个
```

当 10 个线程都在处理慢客户端时，新连接只能等待于操作系统的监听 backlog，直到某个线程再次调用 `accept()`。

### 3.2 原始代码

```java
package com.sjw.socket.chapter4_1;

import java.io.IOException;
import java.net.ServerSocket;
import java.net.Socket;
import java.util.logging.Level;
import java.util.logging.Logger;

/*
 * 每个线程都会消耗系统资源：创建新线程占用CPU周期，每个线程自己的数据结构要消耗内存。线程需要上下文
 * 切换。随着线程数量增加，导致系统花费更多时间处理上下文转换和线程管理，更少时间来对连接进行服务。
 * 此时，加入一个额外的线程实际上可能增加客户端总服务时间
 * 解决方案---线程池
 * 
 * 线程池中所有线程都反复循环，一个接一个处理客户端连接，线程池服务行为就如同有一组
 * 迭代服务器。与一客户一线程服务器不同，线程池中的线程在完成一个客户端的服务后并不
 * 终止，相反，它重新开始accept
 * 
 */
public class TCPEchoServerPool {

	public static void main(String[] args) throws Exception {
		int echoServPort = 8111;
		int threadPoolSize = 10;

		final ServerSocket servSocket = new ServerSocket(echoServPort);

		final Logger logger = Logger.getLogger("pratical");
		
		/*
		 * 在未接收任何客户端连接前，N个线程就已经创建并start。由于线程中的accept方法阻塞，因此每个
		 * 线程创建后是阻塞状态。直到一个新的客户端连接建立，系统选择任意一个线程，新连接对应Socket
		 * 实例则只在选中的线程中返回，其他线程继续阻塞。
		 * 
		 * 如果没有线程在accept方法上阻塞(即所有线程都忙着为其所接收的客户端连接服务)，
		 * 系统则将新连接排列在一个队列中，直到下一次调用accept
		 * 
		 * 线程池的方法只需付出创建N个线程的系统开销，与客户端连接总数无关。线程池需要根据负载调整
		 * 大小(Excutor接口)
		 * 
		 */
		for (int i = 0; i < threadPoolSize; i++) {
			Thread thread = new Thread() {
				public void run() {
					while (true) {
						try {
							Socket clntSocket = servSocket.accept();
							EchoProtocol.handleEchoClient(clntSocket, logger);
						} catch (IOException ex) {
							logger.log(Level.WARNING, "Client accept failed ",
									ex);
						}
					}
				}
			};
			thread.start();
			logger.info("Created and started Thread " + thread.getName());
		}
	}

}
```

### 3.3 关键字段与方法逐行解读

1. `threadPoolSize=10` 同时限定最多 10 个正在服务的连接。
2. `servSocket` 与 `logger` 被匿名内部类捕获，所以声明为 `final`（旧版 Java 语法要求）。
3. 所有 worker 可并发调用同一个 `ServerSocket.accept()`；每个已建立连接只会由一个调用返回。
4. worker 在 `handleEchoClient()` 返回后复用，不产生持续的线程创建与销毁开销。
5. `IOException` 被记录后继续循环，单次 accept 失败不会终止 worker。

> [!note] 这不是“任务队列线程池”
> 工作线程自己调用 `accept()`，代码中没有 Java 任务队列。等待连接位于操作系统监听队列；连接一旦被某 worker 接收，该 worker 会一直阻塞服务它，直到客户端 EOF。

### 3.4 易错点与 Executor 对比

| 维度 | 手写 Pool | `Executor` 版本 |
|---|---|---|
| 并发上限 | 固定 10 | cached pool 近乎无界 |
| accept 方 | 每个 worker 都 accept | 主线程 accept |
| 排队位置 | 监听 backlog | cached pool 通常直接移交；资源不足时建线程 |
| 生命周期 API | 无 | 若使用 `ExecutorService` 可 shutdown |
| 扩展策略 | 需手写 | JDK 提供队列、拒绝策略、线程工厂 |

> [!warning] 关闭后可能日志空转
> 若其他代码关闭 `servSocket`，所有 worker 的 `accept()` 会持续抛 `IOException`，catch 后又立即进入下一轮，可能形成高 CPU 日志循环。优雅关闭必须设置停止条件并在 socket 关闭异常时跳出。

原文中的 `Excutor` 应为 `Executor`。

## 4 TCPEchoServerThread.java：每连接一线程

### 4.1 作用

这是最直接的并发 TCP 服务器：主线程持续 accept，每得到一个客户端就创建并启动一个新线程。与串行服务器相比，慢客户端不会阻塞主线程接收后续连接。

### 4.2 原始代码

```java
package com.sjw.socket.chapter4_1;


import java.net.ServerSocket;
import java.net.Socket;
import java.util.logging.Logger;

public class TCPEchoServerThread {
	public static void main(String[] args) throws Exception {
		int echoServPort = 8111;

		ServerSocket servSocket = new ServerSocket(echoServPort);

		Logger logger = Logger.getLogger("pratical");

		while (true) {
			Socket clntSocket = servSocket.accept();
			// 创建一个新的线程来处理新的连接
			Thread thread = new Thread(new EchoProtocol(clntSocket, logger));
			thread.start();
			logger.info("Created and started Thread " + thread.getName());
		}
	}

}
```

### 4.3 逐行解读

1. `ServerSocket(8111)` 建立固定监听端口。
2. 主线程在 `accept()` 阻塞；建立连接后立即返回客户端 `Socket`。
3. `EchoProtocol` 同时封装连接资源与处理逻辑。
4. `thread.start()` 才创建并发执行路径；直接调用 `thread.run()` 会留在主线程串行执行。
5. 日志记录 JVM 自动分配的线程名。

> [!warning] 线程数无上限
> 每个连接都创建平台线程。大量空闲或恶意慢连接会分别占用线程栈、调度开销和 socket，最终触发资源耗尽。该模型适合低并发教学或受控环境，不提供背压。

### 4.4 与另外两种模型对比

| 模型 | 优点 | 主要风险 |
|---|---|---|
| 每连接新线程 | 代码最少，连接隔离直观 | 创建成本高、线程无上限 |
| 10 个 accept worker | 资源上限明确 | 第 11 个活跃连接要等待，手写生命周期困难 |
| CachedThreadPool | 线程自动复用 | 仍可能创建近乎无限线程 |

三种实现共享 `EchoProtocol`，说明业务协议不应依赖具体线程创建策略。

## 5 TimelimitEchoProtocol.java：总服务时限

### 4.2 阻塞和超时

原文列出四类潜在阻塞：`accept()` 等待连接、`read()`/UDP `receive()` 等待数据、`Socket` 建连、TCP `write()` 等本地发送缓冲可用。`setSoTimeout(ms)` 可约束 accept/read/receive 的等待；带超时连接应使用无参 `Socket` 后调用 `connect(remote, timeout)`。

> [!warning] 异常类型笔误
> 原文称超时抛 `InterruptedException`，socket 读/接收超时实际通常抛 `SocketTimeoutException`，它继承 `InterruptedIOException` 和 `IOException`，不继承 `InterruptedException`。`available()` 也只能表示当前无需阻塞可读的估计字节数，不能判断完整消息是否已到达。

### 4.2.1 原始代码

```java
package com.sjw.socket.chapter4_1;

import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.net.Socket;
import java.util.logging.Level;
import java.util.logging.Logger;


/*
 * 4.2阻塞和超时
 * 阻塞原因：数据输入方法read和receive在没有数据可读时；TCP套接字的write在没有足够的空间缓存传输的数据
 * 时；ServerSocket的accept方法和Socket的构造函数在没有建立连接前，同时，长时间的信息往返，高错误率的
 * 连接和慢速的服务器，都可能导致需要很长时间来建立连接。
 * 
 * 当程序等待一次调用完成时还需做别的任务(如：更新“忙碌”状态图标或响应用户请求)这些程序没时间等待一个阻塞
 * 方法调用的完成。另一种情况，是UDP数据报文丢失，接收端无限等待
 * 
 * accept、read、receive
 * 这些方法都可以使用对应的setSoTimeout()来设置阻塞时间(毫秒为单位)。如果指定时间内没返回，则抛出
 * InterruptedException异常。对于Socket实例，在read前，还可以调用available()方法检查是否有数据可读
 * 
 * Socket的构造函数会阻塞，直到连接建立或发生了系统定义的超时。不幸的是，系统定义的超时很长，而java没有缩短
 * 它的方法。因此，要改变Socket的构造函数阻塞时间，需先创建一个无参的Socket构造函数，它返回一个没有建立连接
 * 的Socket实例。需要建立连接时，调用该实例的connect方法，并制定一个远程终端和超时时间
 * 
 * write方法也会阻塞，直到最后一个字节成功写入到TCP实现的本地缓存中。在缓存过小时，write必须等待一些数据成功
 * 从缓存传输到连接的另一端。因此，write方法的阻塞总时间取决于接收端程序。java没有提供write超时或打断的方法，
 * 因此，如果要一个Socket实例发送大量数据可能会无限制阻塞下去。
 */
public class TimelimitEchoProtocol implements Runnable {
	private static final int BUFSIZE = 32;

	private static final String TIMELIMIT = "10000";

	private static final String TIMELIMITPROP = "Timelimit";

	private static int timelimit;

	private Socket clntSocket;

	private Logger logger;

	public TimelimitEchoProtocol(Socket clntSocket, Logger logger) {
		this.clntSocket = clntSocket;
		this.logger = logger;
		// 从系统阻塞时间获取，如果系统阻塞时间没有定义(一般需要手动定义)，则获取默认值TIMELIMIT
		timelimit = Integer.parseInt(System.getProperty(TIMELIMITPROP,
				TIMELIMIT));
	}
	
	public static void handleEchoClient(Socket clntSocket, Logger logger) {
		try {
			InputStream in = clntSocket.getInputStream();
			OutputStream out = clntSocket.getOutputStream();
			int recvMsgSize;
			int totalBytesEchoed = 0;
			byte[] echoBuffer = new byte[BUFSIZE];
			
			long endTime = System.currentTimeMillis()+timelimit;
			int timeBoundMillis = timelimit;
			/*
			 * 将回显连接的总服务时间限制在10秒钟内。每次read后重新计算当前时间与截止时间时间差，即剩余服务时间。
			 * 并将套接字设这为该服务时间
			 */
			clntSocket.setSoTimeout(timeBoundMillis);
			
			while((timeBoundMillis > 0) && ((recvMsgSize = in.read(echoBuffer)) != -1)) {
				out.write(echoBuffer, 0, recvMsgSize);
				totalBytesEchoed += recvMsgSize;
				
				timeBoundMillis = (int)(endTime - System.currentTimeMillis());
				clntSocket.setSoTimeout(timeBoundMillis);
			}
			logger.info("Client " + clntSocket.getRemoteSocketAddress()
					+ ", echoed " + totalBytesEchoed + " bytes ");			
		} catch(IOException ex) {
			logger.log(Level.WARNING, "Exception in echo protocol", ex);
		}
	}

	
	public void run() {
		handleEchoClient(clntSocket, logger);
	}
	


}
```

### 4.2.2 字段与方法逐行解读

1. 默认时限字符串为 `"10000"`，即 10 秒；系统属性键为 `Timelimit`。
2. 构造器通过 `System.getProperty(key, default)` 读取配置，再转成 `int`。
3. `endTime = currentTimeMillis + timelimit` 固定整个连接的截止时刻。
4. 第一次读取前将 `SO_TIMEOUT` 设置为完整剩余时间。
5. 每次成功 echo 后重新计算剩余毫秒并更新下一次 read 的超时。
6. `run()` 委托静态处理方法，延续 `Runnable` 调度方式。

### 4.2.3 时限算法的缺陷

> [!warning] `setSoTimeout(0)` 与负值
> Java 中超时值 `0` 表示无限等待，负值会抛 `IllegalArgumentException`。第 73 行计算结果可能已经是 0 或负数，第 74 行却在下一轮条件判断前直接设置，因此代码可能意外取消超时或抛未捕获异常。

- `timelimit` 是 `static` 可变字段，每创建一个协议对象都重写全局值；它应是实例级不可变配置或在类初始化时只读一次。
- 若直接调用静态 `handleEchoClient()` 而从未构造实例，`timelimit` 默认是 0，`setSoTimeout(0)` 会无限等待。
- `Integer.parseInt()` 的 `NumberFormatException` 未处理；非法系统属性会使构造失败。
- 该类没有 `finally` 关闭 `clntSocket`，与 `EchoProtocol` 相比存在明确的连接泄漏。
- `SO_TIMEOUT` 只限制读取，无法直接限制阻塞的 `write()`；“总服务时限”并非严格覆盖所有 I/O。
- `System.currentTimeMillis()` 可能受系统时钟调整影响；计算持续时间更适合单调时钟 `System.nanoTime()`。

## 6 并发与超时方案总览

| 实现 | 并发上限 | 资源复用 | 超时 | 主要缺陷 |
|---|---:|---|---|---|
| `TCPEchoServerThread` | 无硬上限 | 不复用线程 | 无 | 线程爆炸 |
| `TCPEchoServerPool` | 10 | 固定 worker | 无 | accept/处理耦合，停机困难 |
| `TCPEchoServerExecutor` | cached pool 近乎无上限 | 空闲线程复用 | 无 | 缺少容量与 shutdown |
| `TimelimitEchoProtocol` | 取决于调度层 | 取决于调度层 | 目标总时限 10 秒 | 0/负超时、静态配置、未关闭 socket |

> [!note] 更稳健的组合
> 生产型阻塞 I/O 服务通常采用有界 `ThreadPoolExecutor`、明确拒绝策略、每连接读超时、协议最大帧长、统一 `finally` 关闭资源以及可触发的优雅停机，而不是单独依赖 cached pool 或墙钟时限。

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. `EchoProtocol` 为什么实现 `Runnable`，静态处理方法又有什么价值？
> 2. `read(echoBuffer)` 返回的 32 字节块为什么不是应用消息边界？
> 3. 客户端 socket 的关闭责任落在哪一层？
> 4. Logger 与 Handler 的级别为什么都要通过才会输出消息？
> 5. 每连接一线程模型的资源风险是什么？
> 6. 手写固定池的 10 个线程如何共享同一个 `ServerSocket`？
> 7. 所有 worker 忙碌时，新连接在哪里等待？
> 8. cached thread pool 为什么不能提供可靠背压？
> 9. 把变量声明成 `Executor` 而不是 `ExecutorService` 会失去哪类能力？
> 10. `SO_TIMEOUT` 能约束哪些阻塞，不能直接约束哪种 socket 写阻塞？
> 11. `TimelimitEchoProtocol` 如何用截止时刻更新下一次 read 超时？
> 12. 剩余时限为 0 或负数时，当前代码分别可能发生什么？
> 13. `static timelimit` 在并发和直接静态调用下各有什么问题？
> 14. 为什么 `TimelimitEchoProtocol` 存在 socket 泄漏？

## 相关笔记

- **Java Socket**
- [[TCP]]
- **阻塞IO**
- **线程池**
- **Executor**
- **ExecutorService**
- **ThreadPoolExecutor**
- **网络超时**
- **SocketTimeoutException**
- **背压**
- **优雅停机**
- **Java Logging**




