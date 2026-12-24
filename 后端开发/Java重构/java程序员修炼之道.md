---
title: java程序员修炼之道
source: "b022125c5b9fc59a.txt"
author: ""
tags:
  - 后端开发
  - Java
  - Java 7
  - NIO.2
  - JVM
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 35742
---

# java程序员修炼之道

> [!abstract] 全文主线
> 本文是多章节选：Java 7 语言增强解决可读性、异常和资源关闭；NIO.2 统一 Path、文件树、属性、通知和异步通道；Fork/Join 用任务拆分与 work-stealing 提升 CPU 利用率；JMM 用 happens-before 约束可见性；JSR-330 统一依赖注入；类加载、MethodHandle、`javap` 解释 JVM 动态能力；Groovy 展示 JVM 动态语言语法。

> [!warning] 语料结构
> 原文只含 `1.3`、第 2 章、`4.5/4.6`、第 3 章、第 5 章和第 8 章节选，且第 3 章排在第 4 章之后；本文按编号重排但不补造缺失章节。部分 API、类加载器名称和性能判断面向 Java 7 时代。

---

## 第1章（节选）

### 1.3 Java 7 中的新特性

#### 1.3.1 switch 语句中的 String

Java 6 及以前，`switch case` 常量支持 `byte`、`char`、`short`、`int` 及对应包装类型和 enum；Java 7 增加 `String`：

```java
switch (command) {
    case "start": start(); break;
    case "stop": stop(); break;
    default: help();
}
```

> [!warning] null
> String switch 仍不接受 null；表达式为 null 时会抛 `NullPointerException`。

#### 1.3.2 更强的数值文本表示法

Java 7 增加二进制整数字面量与数字下划线：

```java
int x = 0b1100110;       // 十进制 102，可作编译期常量
long value = 2_147_473_646L;
```

Java 6 需要运行时转换：

```java
int x = Integer.parseInt("1100110", 2);
```

> [!warning] 原文数值错误
> 原文目标是十进制 102，却把 Java 7 代码写为 `0b110010`；该二进制值是 50。与 `1100110` 对应的正确字面量是 `0b1100110`。

#### 1.3.3 改善后的异常处理

**multi-catch：**用 `|` 合并处理逻辑相同、彼此不存在继承冲突的异常：

```java
try {
    String text = getFile(fileName);
    cfg = verifyConfig(text);
} catch (FileNotFoundException |
         ParseException |
         ConfigurationException e) {
    handleInvalidConfig(e);
} catch (IOException e) {
    handleReadFailure(e);
}
```

**更精确的重抛：**catch 宽类型后，只要参数未被重新赋值，编译器可推断 try 中实际可能抛出的受检异常：

```java
try {
    doSthWithIOException();
    doSthWithSQLException();
} catch (final Exception e) {
    throw e;
}
```

> [!note] `final` 的作用
> 原文用 `final Exception e` 表达不可重赋值。Java 7 的精确重抛也可基于“effectively final”，关键是 catch 参数没有被重新赋值。

#### 1.3.4 try-with-resource

资源必须实现 `AutoCloseable`，离开 try 时按声明的**逆序**自动关闭：

```java
try (OutputStream out = new FileOutputStream(file);
     InputStream in = url.openStream()) {
    byte[] buf = new byte[1024];
    int len;
    while ((len = in.read(buf)) > 0) {
        out.write(buf, 0, len);
    }
}
```

嵌套构造应拆成两个资源：

```java
try (FileInputStream fin = new FileInputStream("somebin.bin");
     ObjectInputStream in = new ObjectInputStream(fin)) {
    // ...
}
```

如果只声明 `ObjectInputStream`，而其构造阶段在读取流头时失败，内层临时 `FileInputStream` 没有成为受管资源，存在泄漏风险。

> [!warning] 原文笔误
> Java 6 示例写 `IOExcepion`、缓冲区 `4089`，应为 `IOException`；后者不是语法错误但显然不是常用的 4096，Java 7 示例改为 1024。

#### 1.3.5 钻石语法

```java
// Java 6
Map<Integer, Map<String, String>> users =
    new HashMap<Integer, Map<String, String>>();

// Java 7
Map<Integer, Map<String, String>> users = new HashMap<>();
```

编译器由左侧目标类型推断构造器泛型参数。

---

## 第2章 新 I/O

> [!abstract] 本章主线
> **NIO.2** 用 `Path` 表示位置、`Files` 执行文件系统操作、`FileVisitor` 遍历树、`WatchService` 接收变化事件，并提供文件/Socket 的异步 Channel。

NIO.2 解决旧 `java.io.File` 的三类不足：目录树导航、符号链接、批量文件属性；代表 API 是 `Files.walkFileTree()`、`Files.isSymbolicLink()`、`Files.readAttributes()`。大文件可用 `AsynchronousFileChannel` 避免阻塞主流程。

### 2.2 文件 I/O 的基石：Path

`Path` 表示文件系统位置，可在文件尚不存在时构造；真正创建/读取由 `Files` 执行。Path 也可位于 ZIP/JAR 等自定义 FileSystem。

| 类型 | 职责 |
|---|---|
| `Path` | 路径分段、转换、匹配、normalize |
| `Paths` | 创建 Path 的工具入口 |
| `FileSystem` | 某一文件系统抽象 |
| `FileSystems` | 获取默认/其他 FileSystem |

> [!warning] 原文异常概括错误
> 原文称 Path/Paths 方法“仅抛 IOException”；许多纯路径运算不访问文件系统，也不抛 IOException。异常主要发生在 `Files` I/O 或 `toRealPath()` 等访问真实文件系统的操作。

#### 2.2.1 创建一个 Path

```java
Path listing = Paths.get("/usr/bin/zip");
Path same = FileSystems.getDefault().getPath("/usr/bin/zip");
Path absolute = Paths.get("../usr/bin/zip").toAbsolutePath();
```

`Paths.get(String first, String... more)` 可把多个路径片段组合为 Path。Path 创建不要求目标已经存在。

#### 2.2.2 从 Path 中获取信息

```java
Path p = Paths.get("/usr/bin/zip");
Path name = p.getFileName();    // zip
int count = p.getNameCount();   // 3
Path parent = p.getParent();    // /usr/bin
Path root = p.getRoot();        // /
Path sub = p.subpath(0, 2);     // usr/bin，endIndex 不包含
```

> [!warning] 原示例类型错误
> 原文把上述返回值都声明成 `String`；除 `getNameCount()` 返回 `int` 外，其余返回 `Path`。

#### 2.2.3 移除冗余项

`.` 是当前目录，`..` 是父目录：

```java
Path normalized = Paths.get("./Listing2.java").normalize();
Path real = Paths.get("/usr/logs/log1.txt").toRealPath();
```

- `normalize()` 只做语法归一化，不要求文件存在。
- `toRealPath()` 访问文件系统，得到绝对真实路径并默认解析符号链接。

> [!warning] 原文笔误
> 原文写 `nomalize()`，正确方法是 `normalize()`。

#### 2.2.4 转换 Path

```java
Path prefix = Paths.get("/uat/");
Path completed = prefix.resolve("conf/application.properties");
Path relative = logDir.relativize(confDir);

p.startsWith(prefix);
p.endsWith(suffix);
p.equals(other);
```

`resolve` 把子路径接到基路径；`relativize` 计算从当前 Path 到目标 Path 的相对路径。

> [!warning] 原文拼写
> `startWith`、`endWith` 应为 `startsWith`、`endsWith`；`application.properteis` 应为 `application.properties`。

#### 2.2.5 NIO2 Path 和已有 File 类

```java
Path p = file.toPath();
File f = path.toFile();
```

用于新旧 API 互操作。

### 2.3 处理目录和目录树

目录是具有目录属性的 Path。`DirectoryStream<Path>` 遍历一层，`Files.walkFileTree()` 递归遍历。

#### 2.3.1 在目录中查找文件

```java
Path dir = Paths.get("C:/workspace");
try (DirectoryStream<Path> stream =
         Files.newDirectoryStream(dir, "*.properties")) {
    for (Path entry : stream) {
        System.out.println(entry.getFileName());
    }
}
```

`DirectoryStream` 是资源，必须关闭；glob `*.properties` 只匹配该目录直接子项。

> [!warning] 原文代码损坏
> 语料中的过滤表达式是 `"".properties"`，无法编译；按上下文应为 `"*.properties"`。

#### 2.3.2 遍历目录树

```java
Path start = Paths.get("C:/workspace/java7");
Files.walkFileTree(start, new SimpleFileVisitor<Path>() {
    @Override
    public FileVisitResult visitFile(
            Path file, BasicFileAttributes attrs) {
        if (file.toString().endsWith(".java")) {
            System.out.println(file.getFileName());
        }
        return FileVisitResult.CONTINUE;
    }
});
```

`FileVisitor` 的四个回调：`preVisitDirectory`、`visitFile`、`visitFileFailed`、`postVisitDirectory`。多数任务继承 `SimpleFileVisitor`，只重写需要的方法。

> [!warning] 原文接口错误
> 原文列出不存在的 `preVisitDirectoryFailed`，并把 FileVisitor 说成 5 个方法；标准接口是上面的 4 个。

### 2.4 NIO2 的文件系统 I/O

`Files` 负责创建、复制、移动、删除、读取内容和属性；`WatchService` 监控目录变化。

#### 2.4.1 创建和删除文件

```java
Path target = Paths.get("D:/backup/MyStuff.txt");
Files.createFile(target);
Files.delete(target);
```

POSIX 权限示例：

```java
Set<PosixFilePermission> perms =
    PosixFilePermissions.fromString("rw-rw-rw-");
FileAttribute<Set<PosixFilePermission>> attr =
    PosixFilePermissions.asFileAttribute(perms);
Files.createFile(target, attr);
```

父目录必须已存在；实际权限还受父目录与进程 `umask` 影响。

> [!warning] 平台与拼写
> Windows 路径示例与 POSIX 权限属性不能直接混用；原文 `PoxisFilePermissions`、`unmask` 应为 `PosixFilePermissions`、`umask`。

#### 2.4.2 文件的复制和移动

```java
import static java.nio.file.StandardCopyOption.*;

Files.copy(source, target, REPLACE_EXISTING, COPY_ATTRIBUTES);
Files.move(source, target, REPLACE_EXISTING, ATOMIC_MOVE);
```

| 选项 | 作用 |
|---|---|
| `REPLACE_EXISTING` | 覆盖已存在目标 |
| `COPY_ATTRIBUTES` | 尽量复制文件属性 |
| `ATOMIC_MOVE` | 移动原子化；文件系统不支持时失败 |

> [!warning] 原文 API 错误
> 原文一处写 `File.copy/File.move`，正确工具类是 `Files`；`ATOMIC_MOVE` 是 move 选项，不是 copy 选项；`import statci` 应为 `import static`。

#### 2.4.3 文件的属性

```java
BasicFileAttributes basic = Files.readAttributes(
    path, BasicFileAttributes.class);
System.out.println(Files.getLastModifiedTime(path));
System.out.println(Files.size(path));
System.out.println(Files.isSymbolicLink(path));
System.out.println(Files.isDirectory(path));
```

`DosFileAttributes` 与 `PosixFileAttributes` 是特定文件系统属性视图。POSIX 权限：

```java
PosixFileAttributes attrs = Files.readAttributes(
    profile, PosixFileAttributes.class);
Set<PosixFilePermission> permissions = attrs.permissions();
Files.setPosixFilePermissions(profile, permissions);
```

符号链接：

```java
if (Files.isSymbolicLink(file)) {
    Path linkTarget = Files.readSymbolicLink(file);
}
BasicFileAttributes linkAttrs = Files.readAttributes(
    file, BasicFileAttributes.class, LinkOption.NOFOLLOW_LINKS);
```

默认读取目标属性；`NOFOLLOW_LINKS` 读取链接本身属性。

> [!warning] 原文代码缺失
> `Files.readAttributes(zip, "")` 的属性字符串被截断；应使用类重载，或明确字符串如 `"basic:*"`。不可传空/破损表达式。

#### 2.4.4 快速读写数据

```java
try (BufferedReader reader = Files.newBufferedReader(
        file, StandardCharsets.UTF_8)) {
    String line;
    while ((line = reader.readLine()) != null) { }
}

try (BufferedWriter writer = Files.newBufferedWriter(
        file, StandardCharsets.UTF_8,
        StandardOpenOption.WRITE)) {
    writer.write("aaa");
}
```

流入口：`Files.newInputStream(Path,OpenOption...)`、`newOutputStream(...)`。整文件便利方法：

```java
List<String> lines = Files.readAllLines(file, StandardCharsets.UTF_8);
byte[] bytes = Files.readAllBytes(file);
```

> [!warning] 内存边界与笔误
> `readAllLines/readAllBytes` 会把全文件装入内存，不适合超大文件。原文 `readLin()` 应为 `readLine()`，`APPEND()` 应为枚举常量 `APPEND`。

#### 2.4.5 文件修改通知

```java
import static java.nio.file.StandardWatchEventKinds.*;

try (WatchService watcher =
         FileSystems.getDefault().newWatchService()) {
    Path dir = Paths.get("/usr/kara");
    WatchKey key = dir.register(watcher, ENTRY_MODIFY);
    while (!shutdown) {
        key = watcher.take();
        for (WatchEvent<?> event : key.pollEvents()) {
            if (event.kind() == ENTRY_MODIFY) {
                // 刷新配置等
            }
        }
        if (!key.reset()) break;
    }
}
```

`WatchService` 用事件替代轮询，适合安全检测、配置刷新。`take()` 会等待事件；每轮处理后必须 `key.reset()`。

> [!warning] 原文代码错误
> 原文把 `ENTRY_MODIFY` 写成 `ENTRY_MODIFT`，并重复用 `dir` 声明 `WatchKey`，随后使用未声明的 `key`；上例已纠正。

#### 2.4.6 SeekableByteChannel

`SeekableByteChannel` 可改变通道位置和大小，`FileChannel` 是常用实现：

```java
try (FileChannel channel = FileChannel.open(
        logFile, StandardOpenOption.READ)) {
    ByteBuffer buffer = ByteBuffer.allocate(1024);
    long position = Math.max(0, channel.size() - 1000);
    channel.read(buffer, position);
}
```

适合从大日志末尾或指定偏移读取；位置必须防止小文件产生负数。

### 同步、异步、阻塞、非阻塞的区别

一次 I/O 读通常分为：等待数据准备；把数据从内核复制到进程缓冲区。

| 维度 | 关注点 | 两端 |
|---|---|---|
| blocking/non-blocking | 调用线程等待结果时是否挂起/立即返回 | 阻塞、非阻塞 |
| synchronous/asynchronous | 完成结果由调用者主动等待，还是被调用者通知/回调 | 同步、异步 |

原文结论：阻塞 I/O、非阻塞 I/O、select/poll/epoll 都属于同步 I/O，因为数据从内核复制到用户缓冲区阶段仍由调用方参与等待；AIO 在“数据准备 + 复制”均完成后通知进程。Java NIO 常被归为同步非阻塞 I/O。

> [!warning] 概念依赖语境
> 这组定义限定在 I/O 模型；操作系统、消息系统和 API 文档可能采用不同边界。判断时要明确“等待的是数据就绪还是完整操作完成”。

### 2.5 异步 I/O 操作

Java 7 的三个异步 Channel：

- `AsynchronousFileChannel`：文件 I/O。
- `AsynchronousSocketChannel`：Socket I/O，支持超时。
- `AsynchronousServerSocketChannel`：异步接受连接。

#### 2.5.1 将来式

```java
try (AsynchronousFileChannel channel =
         AsynchronousFileChannel.open(file, StandardOpenOption.READ)) {
    ByteBuffer buffer = ByteBuffer.allocate(100_000);
    Future<Integer> result = channel.read(buffer, 0);
    while (!result.isDone()) {
        doOtherWork();
    }
    int bytesRead = result.get();
} catch (IOException | InterruptedException | ExecutionException e) {
    // 处理
}
```

Future 适合主线程发起 I/O、继续其他任务，之后轮询 `isDone()` 或用 `get()`/带超时 `get()` 汇合结果。

> [!warning] 原示例遗漏
> `Future.get()` 还会抛 `ExecutionException`；通道也应关闭。忙等 `while(!isDone())` 可能浪费 CPU，能直接回调时优先回调。

#### 2.5.2 回调式

```java
channel.read(buffer, 0, buffer,
    new CompletionHandler<Integer, ByteBuffer>() {
        public void completed(Integer count, ByteBuffer attachment) {
            // 成功后立即处理
        }
        public void failed(Throwable error, ByteBuffer attachment) {
            // 失败后回滚/补偿
        }
    });
```

`CompletionHandler<V,A>` 中 `V` 是结果类型，`A` 是附着对象类型。完成调用 `completed(V,A)`，失败调用 `failed(Throwable,A)`。文件和异步 Socket Channel 都支持 Future/Callback 两种模式。

### 2.6 Socket 和 Channel 的整合

#### 2.6.1 NetworkChannel

`NetworkChannel` 抽象连接到网络套接字的 Channel，可绑定地址并读取/设置 SocketOption：

```java
SelectorProvider provider = SelectorProvider.provider();
NetworkChannel channel = provider.openSocketChannel();
channel.bind(new InetSocketAddress(3080));
Set<SocketOption<?>> options = channel.supportedOptions();
channel.setOption(StandardSocketOptions.IP_TOS, 3);
Boolean keepAlive = channel.getOption(
    StandardSocketOptions.SO_KEEPALIVE);
```

先检查 `supportedOptions()`，平台不支持的选项不能强设。

#### 2.6.2 MulticastChannel

多播把一个数据报发到组播地址，由网络复制给加入该组的接收端：

```java
NetworkInterface nic = NetworkInterface.getByName("net1");
DatagramChannel dc = DatagramChannel.open(StandardProtocolFamily.INET);
dc.setOption(StandardSocketOptions.SO_REUSEADDR, true);
dc.bind(new InetSocketAddress(8080));
dc.setOption(StandardSocketOptions.IP_MULTICAST_IF, nic);
InetAddress group = InetAddress.getByName("180.90.4.12");
MembershipKey membership = dc.join(group, nic);
```

> [!warning] 原文不一致
> 文字写组地址 `180.92.4.12`，代码写 `180.90.4.12`；无法判断真实意图。另有 `SO_REUSEADDRE` 拼写错误，应为 `SO_REUSEADDR`。

---

## 第3章 依赖注入

JSR-330 的 `javax.inject` 提供 `Provider<T>` 与 5 个注解：`@Inject`、`@Qualifier`、`@Named`、`@Scope`、`@Singleton`，目的是降低代码对具体 [[依赖注入]] 容器的绑定。

> [!warning] 包名演进
> 语料使用 `javax.inject`；迁移 Jakarta 生态时需核对实际依赖包名，不要混用注解类型。

### 3.2.1 `@Inject` 注解

可用于构造器、方法、非 final 字段：

```java
@Inject
public MurmurMessage(Header header, Content content) { }

@Inject
public void setContent(Content content) { }

@Inject
private MurmurMessage murmurMessage;
```

- 构造器参数由 IoC 容器提供，零参数构造器也可标注。
- 注入方法可有 0..n 个参数，但不能是 abstract，也不能声明自己的类型参数。
- 字段不能是 final；原文也建议避免字段注入。

> [!note] 可测试性
> 构造器注入显式表达必需依赖，并允许普通单元测试直接构造；setter/方法注入更适合可选或阶段性依赖。

### 3.2.2 `@Qualifier` 注解

自定义限定符区分同类型绑定：

```java
@Documented
@Retention(RUNTIME)
@Qualifier
public @interface MusicGenre {
    GENRE value() default GENRE.TRANCE;
    enum GENRE { CLASSICAL, METAL, ROCK, TRANCE }
}

@Inject
@MusicGenre(GENRE.METAL)
Genre genre;
```

规则：必须标 `@Qualifier` 和 `@Retention(RUNTIME)`；通常加 `@Documented`；可定义属性；用 `@Target` 约束字段、参数等位置。

> [!warning] 原文示例类型不一致
> 原注解成员声明 `Genre genre()`，内部却定义 `GENRE` 并以 `@MusicGenre(GENRE.METAL)` 使用；上例按使用意图改为 `GENRE value()`。

### 3.2.3 `@Named` 注解

`@Named` 是标准字符串限定符，与 `@Inject` 联用：

```java
@Inject @Named("murmur")
private MurmurMessage murmurMessage;

@Inject @Named("broadcast")
private MurmurMessage broadcastMessage;
```

容器按“类型 + 名称”选择绑定。

### 3.2.4 `@Scope` 注解

- 未声明自定义 Scope 时，原文描述为对象只使用一次。
- 声明 Scope 后，实例生命周期由该 Scope 决定。
- Scope 内对象若跨线程共享，类本身必须线程安全。
- 一个类声明多个 Scope 或不支持的 Scope，容器应报错。

### 3.2.5 `@Singleton` 注解

`@Singleton` 是标准 Scope，表示注入器只提供一个共享实例。

> [!warning] 原文结论不可泛化
> 原文称“大多数 DI 框架默认 Singleton，无需声明”；JSR-330 本身不保证所有容器都默认单例。需要单例语义时应显式标注并核对框架规则。

### 3.2.6 接口 `Provider<T>`

`Provider<T>` 只有 `T get()`，用于：多次获取新/作用域内实例、延迟创建、打破循环依赖、在较小 Scope 中查找对象。

```java
class MurmurMessage {
    @Inject
    MurmurMessage(Provider<Message> provider) {
        Message first = provider.get();
        if (someGlobalCondition) {
            Message second = provider.get();
        }
    }
}
```

> [!warning] 实例数量取决于 Scope
> 调用两次 `get()` 并不必然得到两个不同对象；Singleton Scope 下仍可能返回同一实例。原文“得到复本”必须结合绑定作用域理解。

---

## 第4章（节选）

### 4.5 分支/合并框架

**Fork Join** 把大任务递归拆成小任务，`ForkJoinPool` 用 work-stealing 让空闲 worker 窃取其他队列中的子任务。

| 组件 | 职责 |
|---|---|
| `ForkJoinPool` | 调度 ForkJoinTask，尽量维持与处理器数相称的活动 worker |
| `ForkJoinTask` | 比线程更轻量的任务抽象 |
| 小任务 | 达到阈值后直接计算 |
| 大任务 | 继续拆分、fork，最终 join 汇总 |

> [!warning] 原文对 ExecutorService 的描述错误
> 原文称一个 Callable 开始后会阻塞其他所有 Callable；普通线程池可并发执行多个 Callable。Fork/Join 的优势是递归任务的工作窃取与细粒度调度，不是因为 ExecutorService 天生串行。

#### 4.5.1 一个简单的分支/合并例子

`RecursiveAction` 无返回值，`RecursiveTask<V>` 的 `compute()` 返回 V：

```java
class IncrementTask extends RecursiveAction {
    final long[] array;
    final int lo, hi;

    protected void compute() {
        if (hi - lo < THRESHOLD) {
            for (int i = lo; i < hi; i++) array[i]++;
        } else {
            int mid = (lo + hi) >>> 1;
            invokeAll(
                new IncrementTask(array, lo, mid),
                new IncrementTask(array, mid, hi));
        }
    }
}
```

`invokeAll()` 负责 fork/join 组合，减少手写“先 fork 两个、再按不利顺序 join”造成的等待。

> [!warning] 原文错误示例有两处逻辑缺陷
> `if ((start - end) < THRESHOLD)` 在 `start < end` 时几乎总成立，任务不会拆分，应比较 `end - start`；左区间 `[start,middle)` 与右区间 `[middle+1,end)` 还会漏掉 `middle`，右侧应从 `middle` 开始。

#### 4.5.2 ForkJoinTask 与工作窃取

每个 worker 维护任务双端队列；空闲线程从忙碌线程队列另一端窃取任务。大小任务耗时相差显著时，这能降低等待并自动平衡负载。`RecursiveTask<V>` 特别适合 MapReduce 式返回并归并结果。

#### 4.5.2 并行问题

> [!warning] 重复编号
> 原文连续使用两个 `4.5.2`。此处原样保留；按结构第二个很可能应为后续小节编号，但语料未给勘误依据。

适用检查：

1. 子任务能否不与其他子任务显式协作/同步而独立工作？
2. 子任务是否主要计算结果，尽量不修改共享数据？
3. 子任务是否能继续拆成粒度更细的子任务？

典型场景：粒子模拟、日志分析、MapReduce 计数。

### 4.6 Java 内存模型

核心关系：

- **happens-before**：A 的效果对 B 可见，且 A 在 B 前有序。
- **synchronizes-with**：同步动作之间建立主内存可见性边。

语料列出的规则：

1. 同一 monitor 的 unlock synchronizes-with 后续 lock。
2. 对 volatile 变量的 write synchronizes-with 后续 read。
3. synchronizes-with 蕴含 happens-before。
4. 线程内 program order 建立 happens-before。
5. happens-before 具有传递性。
6. 线程 `t2` 从 `t1.join()` 成功返回后，可见 `t1` 终止前的写入。

```text
A unlock(m) → B lock(m)
A write volatile v → B read volatile v
A → B 且 B → C，则 A → C
```

> [!warning] 可见性不等于原子性
> volatile 写读建立可见性与顺序，但复合操作如 `count++` 仍不是原子操作。

---

## 第5章 类文件与字节码

### 5.1 类加载和类对象

类进入 JVM 运行态经历：

```text
.class 字节流
  → Loading
  → Linking: Verification → Preparation → Resolution
  → Initialization
  → 可用 Class 对象/类型
```

#### 5.1.1 加载和连接概览

- Loading：读取 class 字节并创建初步 `Class` 对象。
- Verification：验证格式、符号与字节码安全。
- Preparation：为 static 字段分配内存并赋默认值，不执行 Java 初始化代码。
- Resolution：把常量池符号引用解析为直接引用，必要时触发其他类加载。
- Initialization：执行 static 字段初始化表达式和 static block。

#### 5.1.2 验证

验证内容包括：

1. 类文件完整、格式正确。
2. 常量池符号自洽，遵守语言/VM 规则，例如 final 方法不得重写。
3. 字节码遵守访问控制。
4. 方法调用参数个数和静态类型正确。
5. 操作数栈不被滥用。
6. 变量使用前正确初始化且只接收兼容类型。

> [!note] Preparation 与 Initialization
> Preparation 只分配 static 存储并给默认值；真正执行 `static int x=compute()` 与静态块是在 Initialization。

#### 5.1.3 Class 对象

加载与连接最终产生表示该类型的 `Class` 对象。类初始化可按首次主动使用延后，不应把“已有 Class 对象”与“已执行静态初始化”混为一谈。

#### 5.1.4 类加载器

Java 7 时代层次：Bootstrap → Extension (`ExtClassLoader`) → Application (`AppClassLoader`) → Custom ClassLoader。父委派先让父加载器查找，父找不到才由当前加载器查找；依赖类通常由发起加载的 ClassLoader 负责。

`NoSuchMethodError` 常见根因：运行时先加载了旧版 jar，例如代码按 commons-lang 3.x 编译，却实际链接到不含目标方法的 2.x 类。

> [!warning] 版本边界
> `rt.jar`、扩展目录和 `ExtClassLoader` 是 Java 8 及更早的模型；Java 9 模块化后启动类加载体系已变化，但父委派与类路径冲突仍是排错核心。

### 5.2 使用方法句柄

#### 5.2.1 MethodHandle

`java.lang.invoke.MethodHandle` 是对方法、字段访问或构造器等可执行操作的类型化引用：

```java
MethodHandle mh = ...;
MyType result = (MyType) mh.invokeExact(obj, arg0, arg1);
```

句柄类型只由返回类型与参数类型决定，与底层方法名/声明类无关；例如 `String.length()` 与 `Integer.intValue()` 都是 `()int`。

#### 5.2.2 MethodType

`MethodType` 是不可变方法签名，不含方法名和接收者类型：

```java
MethodType noArgString = MethodType.methodType(String.class);
MethodType setter = MethodType.methodType(void.class, Object.class);
MethodType comparator = MethodType.methodType(
    int.class, String.class, String.class);
```

第一个参数是返回类型，之后是形参类型。

#### 5.2.3 查找方法句柄

```java
public MethodHandle getToStringMH()
        throws NoSuchMethodException, IllegalAccessException {
    MethodType type = MethodType.methodType(String.class);
    MethodHandles.Lookup lookup = MethodHandles.lookup();
    return lookup.findVirtual(getClass(), "toString", type);
}
```

`Lookup` 代表当前访问上下文；查找 virtual method 需提供声明类、方法名、MethodType。

#### 5.2.4 反射、代理与方法句柄

| 方式 | 调用/访问 | 类型纪律 | 代价特征 |
|---|---|---|---|
| Reflection | `getDeclaredMethod`、`setAccessible`、`invoke` | 不匹配运行时报错 | 原文称较慢 |
| 手写 Proxy 类 | 普通静态调用转发 | 编译期严格 | 接近普通调用，但需维护代理类 |
| MethodHandle | Lookup + `findVirtual` + invoke | `invokeExact` 精确，`invoke` 可适配 | 原文称接近普通调用 |

- `invokeExact()` 要求调用点签名与句柄精确一致。
- `invoke()` 可做部分参数/返回类型适配。
- 私有方法能否查找取决于 Lookup 的访问上下文，不是无条件绕过访问控制。

#### 5.2.5 为什么选择 MethodHandle

避免为每种签名定义代理接口/类，并保持运行时类型安全。静态上下文取得当前声明类：

```java
Logger log = LoggerFactory.getLogger(
    MethodHandles.lookup().lookupClass());
```

重构父类/子类时不必硬编码 `MyClass.class`。

### 5.3 检查类文件

#### 5.3.1 javap

```bash
javap Example.class
javap -p Example.class
```

默认显示 public、protected 与 package-private 成员；`-p` 额外显示 private 成员与字段。

#### 5.3.2 方法签名的内部形式

`javap -s` 输出 JVM descriptor：

| 描述符 | 类型 |
|---|---|
| `B` | byte |
| `C` | char |
| `D` | double |
| `F` | float |
| `I` | int |
| `J` | long |
| `Lpkg/Type;` | 引用类型 |
| `S` | short |
| `Z` | boolean |
| `[` | array-of |
| `V` | void |

> [!warning] 原文类型错误
> 原文把 `J` 解释为包装类型 `Long`；JVM descriptor 中 `J` 表示基本类型 `long`，`java.lang.Long` 应写成 `Ljava/lang/Long;`。

---

## 第8章 Groovy

- Groovy 动态分派常经 `GroovyObject.invokeMethod(String,Object)`，原文据此提醒高性能敏感场景需实测。
- 安装：下载解压，设置 `GROOVY_HOME`，把 `%GROOVY_HOME%\bin` 加入 Path。

```groovy
System.out.println("It's Groovy")
```

```bash
groovyc Hello.groovy
groovy Hello
groovy Hello.groovy
groovyConsole
```

源码在 classpath 时可直接解释/编译运行 `.groovy`，不必预先生成 `.class`。原文还推荐 groovserv 复用 JVM 以降低脚本启动成本。

### 8.2 Groovy 101：语法和语义

Groovy 代码可直接写在类外作为脚本；执行前仍会解析、编译并在 JVM 上运行。也可写完整 Java 风格 class + `main`。

#### 8.2.1 默认导入

隐式导入：

```groovy
import groovy.lang.*
import groovy.util.*
import java.lang.*
import java.io.*
import java.math.BigDecimal
import java.math.BigInteger
import java.net.*
import java.util.*
```

第三方 jar 可放 classpath，或用 Grape：

```groovy
@Grab(group='org.ccil.cowan.tagsoup',
      module='tagsoup', version='0.9.7')
```

#### 8.2.2 数字处理

Groovy 十进制浮点字面量默认采用 `BigDecimal` 思路，避免从 binary double 构造产生误差：

```java
new BigDecimal(0.2);   // 带入 double 的二进制近似
new BigDecimal("0.2"); // 精确十进制 0.2
```

原文示例 `3 + 0.2` 用 double 构造会出现很长的小数尾差；字符串构造得到精确十进制值。

#### 8.2.3 变量、动态与静态类型、作用域

动态变量可在运行时更换类型：

```groovy
x = new Date()
x = 1
```

显式静态类型会约束赋值：

```groovy
Date x = new Date()
x = 1 // 类型错误
```

脚本作用域：

| 作用域 | 形成方式 | 脚本方法能否直接访问 |
|---|---|---|
| binding | 顶层直接赋值，如 `hello = "hello"` | 可以通过 binding |
| local | `def hello` 或显式类型声明 | 不能直接访问 |

```groovy
String hello = "xx"
void checkHello() {
    println hello // 方法看不到脚本 run 方法的局部变量
}
```

> [!warning] 动态不等于无类型
> Groovy 对象仍有运行时类型；动态变量只是声明时不固定静态类型。显式类型可提前暴露不兼容赋值。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Java 7 String switch、二进制字面量和数字下划线分别解决什么问题？
> 2. 原文 `0b110010` 为什么不等于目标十进制 102？
> 3. multi-catch 与精确重抛的编译约束是什么？
> 4. TWR 为什么要把 `FileInputStream` 与 `ObjectInputStream` 分开声明？关闭顺序是什么？
> 5. Path 与 Files 的职责如何分离？`normalize()` 与 `toRealPath()` 有何差异？
> 6. `resolve()`、`relativize()`、`subpath()` 分别计算什么？
> 7. DirectoryStream 的 glob 怎样过滤 `.properties`？为什么必须关闭？
> 8. FileVisitor 标准有哪四个回调？`SimpleFileVisitor` 解决什么问题？
> 9. `REPLACE_EXISTING`、`COPY_ATTRIBUTES`、`ATOMIC_MOVE` 各适用于什么操作？
> 10. 如何读取符号链接本身而不是目标文件的属性？
> 11. `readAllBytes()` 为什么不适合大文件？`SeekableByteChannel` 如何从文件尾读取？
> 12. WatchService 的注册、take、pollEvents、reset 流程是什么？
> 13. 同步/异步与阻塞/非阻塞分别关注哪个维度？
> 14. Future 式和 CompletionHandler 式异步 I/O 分别适合什么控制流？
> 15. NetworkChannel 的 `supportedOptions()` 为什么应先于 `setOption()`？
> 16. `@Inject` 可用于哪三类成员？为什么优先构造器注入？
> 17. 自定义 `@Qualifier` 至少需要哪些元注解？原示例的 enum 类型错在哪里？
> 18. `Provider<T>` 如何支持延迟获取和打破循环依赖？为何 `get()` 两次未必产生两个实例？
> 19. ForkJoinPool 的 work-stealing 如何减少 worker 空闲？原 Calculator 为什么永不拆分且漏元素？
> 20. unlock/lock、volatile write/read、thread join 如何建立 happens-before？
> 21. 类的 Loading、Verification、Preparation、Resolution、Initialization 各做什么？
> 22. `NoSuchMethodError` 为什么常指向运行时 jar 冲突？
> 23. `MethodType` 包含什么、不包含什么？`invokeExact()` 与 `invoke()` 有何差异？
> 24. JVM descriptor 中 `J`、`L...;`、`[`、`V` 分别表示什么？
> 25. Groovy binding 变量与 `def`/显式类型局部变量在脚本方法可见性上有何不同？

## 相关笔记

- **Java 7**
- **try-with-resources**
- **NIO.2**
- **Path**
- **WatchService**
- **异步IO**
- **Fork Join**
- **工作窃取**
- **Java内存模型**
- **Happens-Before**
- [[依赖注入]]
- **JSR-330**
- **类加载机制**
- **MethodHandle**
- **JVM字节码**
- [[Groovy]]
