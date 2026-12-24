---
title: "chapter4_3 压缩协议：TCP 半关闭（CompressClient + CompressProtocol）"
source: "52c2e0593d9f481c.txt; 2d5d97f1ef4cb2af.txt"
author: ""
tags:
  - Java网络
  - Socket
  - TCP
  - 半关闭
  - GZIP
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 2693
---

# chapter4_3 压缩协议：TCP 半关闭（CompressClient + CompressProtocol）

> [!abstract] 主线
> 本章解决一个协议设计难题：**「谁来关闭连接以标志数据结束」**。回显协议由客户端关，HTTP 由服务端关，而**压缩服务器两种都不行**（客户端先关就读不到压缩结果；等到读完再关又不知道压缩后有多大）。解法是 **TCP 半关闭**：客户端发完数据调 `shutdownOutput()`（发 FIN 但保留读方向），服务端 `read()` 因此返回 `-1`，压缩完写回并关闭 socket。两个成员文件：`CompressClient.java`（客户端，含大段设计注释）与 `CompressProtocol.java`（服务端协议处理，`Runnable`，供线程池执行）。

> [!tip] 定位
> 语料共约 2.7k 字符。复习目标：① 能说清为什么压缩场景不能用「谁关连接」来定界；② 能默写出 `shutdownOutput()` 的调用时机与 `-1` 的因果关系；③ 知道 `GZIPOutputStream.finish()` 与 `close()` 的区别；④ 能解释「只适用于小文件，大文件将死锁」。

---

## 目录

- [1. 协议设计问题：谁来关闭连接](#1-协议设计问题谁来关闭连接)
- [2. CompressClient.java](#2-compressclientjava)
- [3. CompressProtocol.java](#3-compressprotocoljava)
- [4. 半关闭机制详解](#4-半关闭机制详解)
- [5. 死锁成因与修复](#5-死锁成因与修复)
- [6. 易错点与源码问题](#6-易错点与源码问题)

---

## 1. 协议设计问题：谁来关闭连接

> [!note] 原文注释的核心论断（逐条整理）
> 「网络协议通常需要**明确指出由谁来发起『关闭』连接**，来指示发送/接收是否完成。」

| 协议 | 由谁关闭 | 原因 |
|---|---|---|
| **回显（Echo）** | **客户端** | 客户端知道「我发完了」，回显内容与请求等长，客户端也知道要收多少 |
| **HTTP** | **服务端** | 客户端先发 `GET`，服务端回 `200 OK` + 文件。客户端**不知道文件大小**，因此必须由服务端**通过关闭连接来指示文件结束** |
| **压缩（Compress）** | **都不行** | 见下 |

### 1.1 为什么压缩场景两种方案都不成立

> [!warning] 原文给出的两个反例（必背）
> 1. 「如果客户端在发送完最后一个字节后就调用 `close`，则**无法接收压缩数据**」（`close()` 是**双向**关闭）。
> 2. 「如果客户端像回显协议一样在接收完压缩数据后再关闭连接 —— 回显协议中必须**事先知道要接收的数据大小**，而**发送数据大小和压缩后数据大小不一样**，因此这种方式也不行。」

### 1.2 解法：半关闭

> [!note] 原文解法
> 使用「**输入输出流分别关闭**」的方式：`shutdownInput()` 和 `shutdownOutput()`。
> - 客户端发送完数据后调用 **`shutdownOutput()`**，然后继续从服务端读取压缩后的字节流；
> - 服务端把压缩后的字节流返回给客户端，**直到客户端调用了 `shutdownOutput` 导致服务端 `read` 操作返回 `-1`**，表示数据流结束；
> - 然后**服务端关闭连接并退出**。

---

## 2. CompressClient.java

### 2.1 类与常量

```java
package com.sjw.socket.chapter4_3;

public class CompressClient {
    public static final int BUFSIZE = 256;      // 客户端缓冲 256 字节
    ...
}
```

| 字段/常量 | 值 | 说明 |
|---|---|---|
| `BUFSIZE` | `256` | 客户端缓冲区（服务端是 `1024`，两边**不必相同**） |
| `server` | `"192.168.1.101"` | 硬编码 IP（示例性质） |
| `port` | `8115` | 服务端口 |
| `filename` | `"f:/msvcp71.dll"` | 待压缩文件 |
| 输出文件 | `filename + ".gz"` | `f:/msvcp71.dll.gz` |

### 2.2 `main` 流程

```java
FileInputStream  fileIn  = new FileInputStream(filename);
FileOutputStream fileOut = new FileOutputStream(filename + ".gz");

Socket sock = new Socket(server, port);     // 建立 TCP 连接

sendBytes(sock, fileIn);                    // ① 发文件 + shutdownOutput

InputStream sockIn = sock.getInputStream(); // ② 读压缩结果
int bytesRead;
byte[] buffer = new byte[BUFSIZE];
while ((bytesRead = sockIn.read(buffer)) != -1) {
    fileOut.write(buffer, 0, bytesRead);
    System.out.println("R");                // 每读一块打印一个 R
}
System.out.println();

sock.close();                               // ③ 双向关闭
fileIn.close();
fileOut.close();
```

### 2.3 `sendBytes`：发送并半关闭输出方向

```java
private static void sendBytes(Socket sock, InputStream fileIn) throws IOException {
    OutputStream sockOut = sock.getOutputStream();
    int bytesRead;
    byte[] buffer = new byte[BUFSIZE];
    while ((bytesRead = fileIn.read(buffer)) != -1) {
        sockOut.write(buffer, 0, bytesRead);
        System.out.println("W");            // 每写一块打印一个 W
    }
    sock.shutdownOutput();                  // ★ 关键：发完数据后只关闭输出方向
}
```

> [!note] 控制台输出的诊断意义
> 运行时会先看到一串 `W`（全写完），然后才开始出现 `R`。这个 `WWWW...RRRR...` 的形态**正是死锁风险的证据**：客户端在写完全部数据之前**一次都不读**。

---

## 3. CompressProtocol.java

### 3.1 结构与字段

```java
public class CompressProtocol implements Runnable {
    public static final int BUFSIZE = 1024;   // 服务端缓冲 1024 字节
    private Socket clntSock;
    private Logger logger;

    public CompressProtocol(Socket clntSock, Logger logger) { ... }

    public void run() {
        handleCompressClient(clntSock, logger);   // 适配线程池：把处理逻辑包装成 Runnable
    }
}
```

> [!note] 为什么 `implements Runnable`
> 原文注释：「可以对 `TCPEchoServerExcutor.java` 进行修改，创建一个 `CompressProtocol` 实例来代替 `EchoProtocol`」：
> ```java
> service.execute(new CompressProtocol(clntSock, logger));
> ```
> 即服务端用 `ExecutorService`（线程池）每来一个连接提交一个任务 —— **一连接一任务**，与 `chapter3_3` 的 `VoteServerTCP` 思路一致。

### 3.2 `handleCompressClient`：读 → 压缩 → 写回

```java
public static void handleCompressClient(Socket clntSock, Logger logger) {
    try {
        InputStream in = clntSock.getInputStream();
        // GIZP   ← 原文注释拼写错误（应为 GZIP）
        GZIPOutputStream out = new GZIPOutputStream(clntSock.getOutputStream());

        byte[] buffer = new byte[BUFSIZE];
        int bytesRead;
        while ((bytesRead = in.read(buffer)) != -1) {   // 客户端 shutdownOutput → 这里返回 -1
            out.write(buffer, 0, bytesRead);
        }
        // 刷新提交可能被压缩算法缓存的字节
        out.finish();
        logger.info("Client " + clntSock.getRemoteSocketAddress() + " finished");
    } catch (IOException ex) {
        logger.log(Level.WARNING, "Exception in echo protocol", ex);   // ⚠ 日志文案残留 echo
    }

    try {
        clntSock.close();                              // 关闭连接 = 通知客户端数据结束
    } catch (IOException ex) {
        logger.info("Exception = " + ex.getMessage());
    }
}
```

| 步骤 | 代码 | 说明 |
|---|---|---|
| ① 取输入流 | `clntSock.getInputStream()` | 原始未压缩字节 |
| ② 包装输出流 | `new GZIPOutputStream(clntSock.getOutputStream())` | 写进去的是**原始字节**，出来的是 **GZIP 格式** |
| ③ 循环搬运 | `in.read(buffer)` → `out.write(...)` | 直到 `read` 返回 `-1` |
| ④ 收尾 | **`out.finish()`** | 把压缩算法缓存的字节**刷出**并写入 GZIP 尾部（trailer + CRC32） |
| ⑤ 关闭 | `clntSock.close()` | 服务端关闭 → 客户端 `read` 返回 `-1`，循环结束 |

> [!warning] 必须是 `finish()` 而不是 `close()`
> `GZIPOutputStream.close()` 会**连带关闭它包装的底层流**（这里是 socket 的 `OutputStream`）→ 提前关闭连接，客户端可能收不到完整数据。
> - `finish()`：**完成压缩流的写入**（写出尾部），**不关闭**底层流。
> - `flush()`：只把已压缩数据刷出，**不写** GZIP 尾部（校验和不完整，`gunzip` 会报错）。
> 本例中 `finish()` 之后再由 `clntSock.close()` 统一收尾，顺序正确。

---

## 4. 半关闭机制详解

### 4.1 三种「关闭」的语义对比

| 方法 | 方向 | 底层 | 还能读吗 | 还能写吗 |
|---|---|---|---|---|
| `Socket.close()` | **双向** | 发 FIN 并释放 fd | ❌ | ❌ |
| `Socket.shutdownOutput()` | 只关**输出** | 发 **FIN**，进入半关闭状态 | ✅ | ❌（再写抛 `IOException`） |
| `Socket.shutdownInput()` | 只关**输入** | 停止接收，后续读到 `-1` | ❌ | ✅ |

### 4.2 时序图（文字版）

```
Client                                   Server
  |-- write(文件字节) x N ------------------>|  read() 返回字节，写入 GZIPOutputStream
  |-- shutdownOutput()  -- FIN ------------->|  read() 返回 -1（循环结束）
  |                                          |  out.finish();  socket.close()
  |<-------- 压缩数据 -------- FIN ----------|
  |  read() 读到压缩字节，最后 read() = -1   |
  |-- socket.close() ---------------------->|
```

> [!note] 关键因果链（必背）
> **客户端 `shutdownOutput()` → 服务端 `read()` 返回 `-1` → 服务端 `finish()` + `close()` → 客户端 `read()` 返回 `-1`。**
> 两个 `-1` 分别由两次「关闭输出方向」产生。

> [!warning] 本例只用了 `shutdownOutput()`
> 注释里提到 `shutdownInput()` 和 `shutdownOutput()` 两种方式，但**代码中客户端只调用了 `shutdownOutput()`**，未用 `shutdownInput()`。

---

## 5. 死锁成因与修复

> [!warning] 原文自述局限
> 源码注释明确写着：「**该程序只适用于小文件，大文件将导致死锁。**」

### 5.1 为什么会死锁

| 主体 | 行为 |
|---|---|
| 客户端 | **先写完整个文件**（`sendBytes` 循环结束才返回），**期间一次都不读** |
| 服务端 | 边读边压缩边写回，**期间一直在写** |

当文件足够大时：
1. 服务端写出的压缩数据填满了「服务端发送缓冲 + 客户端接收缓冲」；
2. 服务端阻塞在 `out.write(...)`，**停止执行 `in.read(...)`**；
3. 客户端继续写，填满「客户端发送缓冲 + 服务端接收缓冲」；
4. 客户端阻塞在 `sockOut.write(...)`；
5. **双方都在等对方读 → 死锁**。

小文件不死锁，仅仅是因为数据量没超过两侧内核缓冲区容量之和。

### 5.2 修复方案对比

| 方案 | 做法 | 评价 |
|---|---|---|
| **① 交替读写（推荐）** | 客户端写完一块就**立即读**一块，不要让写缓冲堆积；或改为「写 N 字节 → 读一次」的循环 | 最贴近本章教学意图 |
| **② 双线程** | 一个线程专写、一个线程专读 | 彻底解耦读写，代价是多一个线程 |
| **③ NIO / Selector** | 非阻塞 + 事件驱动，读写由 `OP_READ`/`OP_WRITE` 触发 | 规模化的正确解法，见 `chapter5_3` 的 `UDPEchoServerSelector` |
| **④ 扩大缓冲** | 只把 `BUFSIZE` 调大 | ❌ 治标不治本，只是提高死锁阈值 |

> [!note] 这类问题的通用名称
> 这是典型的**「无界单向管道 + 同步读写」死锁**，与 **Java网络** 中「请求-响应必须交替」的陷阱同源；凡是「先把请求全写完再读响应」的客户端，都要检查数据量上限。

---

## 6. 易错点与源码问题

> [!warning] 清单
> 1. **只适用于小文件** —— 大文件必死锁（源码注释已承认，非推测）。
> 2. `GZIPOutputStream` 必须 `finish()`，**不能** `close()`（会关掉 socket 输出流）。
> 3. 服务端日志文案写的是 `"Exception in echo protocol"` —— 从 Echo 示例**复制后未修改**，排错时会误导（原文如此，如实标注）。
> 4. 注释 `// GIZP` 拼写错误（应为 `GZIP`）。
> 5. 客户端 `main` 中若 `sendBytes` 抛异常，`fileIn/fileOut/sock` **都不会关闭**（无 `try-finally` / try-with-resources）→ 句柄泄漏。
> 6. 服务端 `handleCompressClient` 的两段 `try` 是分开的：即使 `close()` 失败也只 `logger.info`，不会掩盖前面的异常 —— 这点写法**是好的**。
> 7. `BUFSIZE` 客户端 256 / 服务端 1024，两边不同是允许的，因为 TCP 是**字节流**，不保留消息边界（对比 UDP 的 `DatagramPacket`）。
> 8. 语料**未提供 `CompressServer`（accept 循环 + 线程池）源码**，仅能从 `CompressProtocol` 注释推断其形态为 `service.execute(new CompressProtocol(clntSock, logger))`。

---

## 复习检查清单

> [!question] 自测（合上源码能答出来才算过关）
> 1. 回显协议、HTTP、压缩协议分别由谁关闭连接？为什么？
> 2. 压缩场景中「客户端发完就 close」会导致什么问题？
> 3. 「客户端读完再关」为什么在压缩场景行不通？（与回显的关键差异是什么？）
> 4. `shutdownOutput()` 与 `close()` 的本质区别是什么？底层分别发什么？
> 5. 客户端 `shutdownOutput()` 后，服务端哪个操作会返回 `-1`？
> 6. 客户端最后 `read()` 返回 `-1` 是由哪一步引起的？
> 7. 为什么必须调 `GZIPOutputStream.finish()`？`flush()` 和 `close()` 分别有什么问题？
> 8. 大文件死锁的完整因果链是什么？至少说出两种修复方案。
> 9. `CompressProtocol` 为什么实现 `Runnable`？服务端如何提交它？
> 10. 客户端与服务端 `BUFSIZE` 不同为什么没问题？
> 11. 本例中 `shutdownInput()` 有没有被用到？
> 12. 源码注释里承认的局限是什么？
> 13. 控制台上的 `W`/`R` 输出形态能说明什么？

## 相关笔记

- **Socket**
- [[TCP]]
- **半关闭**
- **shutdownOutput**
- **GZIPOutputStream**
- [[JavaIO]]
- **死锁**
- **线程池**
- **ExecutorService**
- [[HTTP]]
- **Java网络**
- [[chapter3_3]]
