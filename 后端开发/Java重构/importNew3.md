---
title: "importNew3：Java API、I/O、集合与可靠消息实践"
source: "3561472b46b5a359.txt"
author: ""
tags:
  - 后端开发
  - Java重构
  - Java IO
  - 分布式事务
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 14553
---

# importNew3：Java API、I/O、集合与可靠消息实践

> [!abstract] 主线
> 这是一组 Java 工程实践摘记，主题跨度较大：可演进 API、内部类与 null、状态管理、`equals()`、继承约束；BIO/NIO/AIO；数组查找；线程协作；继承陷阱；构造器与工厂；内存泄漏；最后以本地事务、2PC 和可靠消息解释**最终一致性**。复习时应把“经验建议”还原为适用条件，而不是机械规则。

> [!warning] 语料完整性与时效
> 标题声称“10 个最佳实践”，正文只保留 1～6，共缺 4 项；I/O 部分的编号“3”重复。AIO、Hashtable、GC、分布式事务等表述含简化或旧结论，本文逐项标注，不补造缺失内容。

## 10个精妙的Java编码最佳实践

### 1、不要相信你早期的SPI演进判断

固定参数列表会冻结扩展点：

```java
interface EventListener {
    // Bad
    void message(String message);
}
```

一旦新增 message ID、source，直接改签名会破坏所有实现。原文改进为参数对象：

```java
interface MessageContext {
    String message();
    Integer id();
    MessageSource source();
}
 
interface EventListener {
    // Awesome!
    void message(MessageContext context);
}
```

`MessageContext` 可增加默认方法、子接口或可选字段，让 **SPI** 的监听方法签名保持稳定。

> [!warning] 参数对象也不是无限兼容
> 向接口直接增加抽象方法同样会破坏已有实现；要演进接口，应考虑 `default` 方法、不可变实现、版本化 context 或 capability 查询。不要把固定参数问题转移成“上帝对象”。

原文 `EventListner` 少写了一个 `e`，正确为 `EventListener`。

### 2、避免返回匿名，本地或者内部类

原始双括号初始化：

```java
new HashMap<String, String>() {{
  put("1", "a");
  put("2", "b");
}}
```

它创建匿名子类，并用实例初始化块写数据。非静态内部/匿名对象可能持有外部实例引用，增加类数量，也会影响序列化、`equals()` 类型判断和类加载。

> [!note] 更直接的替代
> Java 9+ 可用 `Map.of("1","a","2","b")` 创建不可变小 Map；需要可变 Map 时显式创建并 `put`，或用 `new HashMap<>(Map.of(...))`。

### 3、避免让方法返回null

链式调用：

```java
initialise(someArgument).calculate(data).dispatch();
```

任一步返回 null 都会把错误延迟为后续 NPE。API 可按语义选择：

| 语义 | 推荐表达 |
|---|---|
| 必须有结果 | 返回非 null；失败抛有语义异常 |
| 可能没有单值 | `Optional<T>`（主要用于返回值） |
| 可能没有集合项 | 返回空集合 |
| 延迟初始化 | 封装在对象内部，不向调用链暴露未初始化 null |

> [!warning] 不要绝对禁止 null
> null 可明确表示“不存在”，尤其在底层互操作或性能敏感边界；关键是契约清晰、一致并让调用方可判断。

### 4、避免状态，使用函数

原始 JDBC 状态式 API：

```java
CallableStatement s =
  connection.prepareCall("{ ? = ... }");
 
// Verbose manipulation of statement state:
s.registerOutParameter(1, cursor);
s.setString(2, "abc");
s.execute();
ResultSet rs = s.getObject(1);
 
// Verbose manipulation of result set state:
rs.next();
rs.next();
```

调用正确性依赖顺序与隐式 position：注册参数 → 设置参数 → execute → 读取输出；ResultSet 又依赖 cursor 状态。状态对象在多线程下难共享，也难记录“当前处于哪一步”。

更函数式的设计把输入放入参数对象、结果作为返回值，减少共享可变状态；但数据库连接、流和 channel 天然有生命周期，目标是**显式且局部化状态**，不是假装系统无状态。

### 5、短路式 equals()

```java
@Override
public boolean equals(Object other) {
  if (this == other) return true;
  // 其它相等判断逻辑...
}
```

引用相同必然相等，最先判断可避免昂贵字段比较。完整 `equals()` 还应处理 null、类型、字段，并与 `hashCode()` 保持一致。

### 6、尽量使方法默认为final

原文主张默认 `final`，以防意外 override，并提醒 static 方法属于编译期**方法隐藏**而非多态覆盖。

> [!warning] 这是设计取舍，不是“肯定没错”
> `final` 可保护不变量和安全关键流程，但会限制测试替身与扩展。更稳妥的规则是：只开放经过设计、记录契约且可安全覆盖的扩展点；类若非为继承设计，可优先 `final` 类或组合。

## Java I/O

### 1、五种 I/O 模型

语料列出：blocking I/O、nonblocking I/O、I/O multiplexing（select/poll）、signal-driven I/O（SIGIO）、asynchronous I/O（POSIX AIO）。这些是操作系统层概念，Java API 与底层实现并非一一对应。

### 2、NIO 与平台实现

Java 1.4 引入 NIO，核心是 `Channel`、`Buffer`、`Selector`。Selector 在不同平台可映射到 epoll、kqueue、Windows select/poll 等机制，具体取决于 JDK 与平台。

> [!warning] “NIO 为支持异步 I/O 而诞生”不精确
> NIO 1.x 主要提供非阻塞 channel 与 I/O 多路复用；真正的 Java 异步 channel API 在 NIO.2（Java 7）中出现。

### 3、Java I/O 的三种方式

#### 3.1 同步并阻塞（BIO）

一个连接常占一个线程；线程在 connect/read/write 等阻塞调用期间不能处理其他连接。优点是控制流简单、低连接数下响应直接；缺点是大量空闲连接仍占线程栈和调度资源，可用有界线程池缓解但不能消除阻塞。

#### 3.2 同步非阻塞（NIO）

channel 注册到 selector，一个线程可等待多个通道的 accept/read/write 就绪事件，再执行非阻塞操作。NIO 面向 `ByteBuffer`，必须正确管理 `position/limit`，并处理一次读写未完成的状态。

> [!warning] Selector 不必“持续忙轮询”
> `select()` 可以阻塞等待事件，不等于 while 循环无休止扫描全部 socket。错误实现才会造成空轮询和高 CPU。

#### 3.3 异步非阻塞（AIO）

Java 7 NIO.2 的 `AsynchronousSocketChannel` 提交操作后由 Future 或 CompletionHandler 获知完成。线程不必在 I/O 未完成时一直占用。

> [!warning] Linux AIO 不可简单等同 epoll
> Java AIO 的底层策略由 JDK/平台决定；“AIO 采用 Linux epoll 模型”是过度概括，epoll 本身是就绪通知机制，不等于所有异步文件/网络 I/O。

### 3、比较（原文重复编号）

| 模型 | 等待者 | 连接与线程关系 | 编程难点 |
|---|---|---|---|
| BIO | 业务线程阻塞等待 | 常见一连接一线程 | 线程上限、超时、背压 |
| NIO | Selector 等待就绪 | 少量线程管理多连接 | 状态机、半包、Buffer |
| AIO | 系统/运行时通知完成 | 不要求等待线程绑定连接 | completion 生命周期、并发回调 |

连接数多且大多空闲时 NIO/AIO 更节省线程；低并发或业务本身阻塞时，BIO + 有界池可能更简单。不能仅按“连接数 = 线程数”机械判断吞吐。

### 4、AIO

#### 4.1 服务端程序

原始代码：

```java
import java.io.IOException;
import java.net.InetSocketAddress;
import java.nio.ByteBuffer;
import java.nio.channels.AsynchronousServerSocketChannel;
import java.nio.channels.AsynchronousSocketChannel;
import java.nio.channels.CompletionHandler;
import java.util.concurrent.ExecutionException;
 
public class SimpleServer {
public SimpleServer(int port) throws IOException { 
final AsynchronousServerSocketChannel listener = 
 AsynchronousServerSocketChannel.open().bind(new InetSocketAddress(port));
//监听消息，收到后启动 Handle 处理模块
listener.accept(null, new CompletionHandler<AsynchronousSocketChannel, Void>() {
public void completed(AsynchronousSocketChannel ch, Void att) { 
listener.accept(null, this);// 接受下一个连接 
handle(ch);// 处理当前连接 
}
 
@Override
public void failed(Throwable exc, Void attachment) {
// TODO Auto-generated method stub
 
} 
 
});
}
 
public void handle(AsynchronousSocketChannel ch) { 
ByteBuffer byteBuffer = ByteBuffer.allocate(32);//开一个 Buffer 
try { 
 ch.read(byteBuffer).get();//读取输入 
} catch (InterruptedException e) { 
 // TODO Auto-generated catch block 
 e.printStackTrace(); 
} catch (ExecutionException e) { 
 // TODO Auto-generated catch block 
 e.printStackTrace(); 
} 
byteBuffer.flip(); 
System.out.println(byteBuffer.get()); 
// Do something 
} 
 
}
```

`completed()` 先再次 `accept()`，保证继续监听，再处理当前 channel。可是 `handle()` 调 `ch.read(...).get()`，会在 completion 回调线程中阻塞等待，削弱 AIO 优势；也没有循环处理半包、检查 EOF 或关闭 channel。`failed()` 为空会隐藏监听失败。

#### 4.2 客户端程序

```java
import java.io.IOException;
import java.net.InetSocketAddress;
import java.nio.ByteBuffer;
import java.nio.channels.AsynchronousSocketChannel;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.Future;
 
public class SimpleClientClass {
private AsynchronousSocketChannel client; 
public SimpleClientClass(String host, int port) throws IOException, 
                                    InterruptedException, ExecutionException { 
 this.client = AsynchronousSocketChannel.open(); 
 Future<?> future = client.connect(new InetSocketAddress(host, port)); 
 future.get(); 
} 
 
public void write(byte b) { 
 ByteBuffer byteBuffer = ByteBuffer.allocate(32);
 System.out.println("byteBuffer="+byteBuffer);
 byteBuffer.put(b);//向 buffer 写入读取到的字符 
 byteBuffer.flip();
 System.out.println("byteBuffer="+byteBuffer);
 client.write(byteBuffer); 
} 
 
}
```

构造器用 `Future#get()` 同步等待连接；`write()` 提交后不等待也不检查写入结果，不能保证一个字节已发送完毕，更没有关闭 client。

#### 4.3 Main 函数

```java
import java.io.IOException;
import java.util.concurrent.ExecutionException;
 
import org.junit.Test;
 
public class AIODemoTest {
 
@Test
public void testServer() throws IOException, InterruptedException { 
 SimpleServer server = new SimpleServer(9021); 
 Thread.sleep(10000);//由于是异步操作，所以睡眠一定时间，以免程序很快结束
} 
 
@Test
public void testClient() throws IOException, InterruptedException, ExecutionException { 
SimpleClientClass client = new SimpleClientClass("localhost", 9021); 
 client.write((byte) 11); 
}
 
public static void main(String[] args){
AIODemoTest demoTest = new AIODemoTest();
try {
demoTest.testServer();
} catch (IOException e) {
// TODO Auto-generated catch block
e.printStackTrace();
} catch (InterruptedException e) {
// TODO Auto-generated catch block
e.printStackTrace();
}
try {
demoTest.testClient();
} catch (IOException e) {
// TODO Auto-generated catch block
e.printStackTrace();
} catch (InterruptedException e) {
// TODO Auto-generated catch block
e.printStackTrace();
} catch (ExecutionException e) {
// TODO Auto-generated catch block
e.printStackTrace();
}
}
 
}
```

> [!warning] 测试依赖 sleep 不可靠
> `Thread.sleep(10000)` 既慢又不能证明监听已就绪；main 还会先等 10 秒再启动客户端。测试应以 future/latch 同步启动状态，并在 finally 关闭 channel/group。

## 如何高效地判断数组中是否包含某特定值

### 1、四种方法

#### 1.1 使用List

```java
public static boolean useList(String[] arr, String targetValue) {
    return Arrays.asList(arr).contains(targetValue);
}
```

`Arrays.asList` 通常创建数组视图，不会先复制所有元素；`contains` 仍为线性扫描，时间复杂度 $O(n)$。

#### 1.2 使用Set

```java
public static boolean useSet(String[] arr, String targetValue) {
    Set<String> set = new HashSet<String>(Arrays.asList(arr));
    return set.contains(targetValue);
}
```

建 Set 为期望 $O(n)$，单次 contains 期望 $O(1)$。只查一次时构建成本通常不划算；同一数组反复查询时可复用 Set 获益。

#### 1.3 使用简单循环

```java
public static boolean useLoop(String[] arr, String targetValue) {
    for(String s: arr){
        if(s.equals(targetValue))
            return true;
    }
    return false;
}
```

单次查询无额外集合分配且可提前返回，通常最直接。若数组元素可能 null，`s.equals` 会 NPE，可改为 `Objects.equals(s,targetValue)`。

#### 1.4 使用Arrays.binarySearch()

```java
public static boolean useArraysBinarySearch(String[] arr, String targetValue) { 
    int a =  Arrays.binarySearch(arr, targetValue);
    if(a > 0)
        return true;
    else
        return false;
}
```

> [!warning] 两个必要条件
> 数组必须按同一比较规则预先排序；返回索引 **0 也表示找到**，判断应为 `a >= 0`，原代码的 `a > 0` 会漏掉首元素。若只为一次查找临时排序，总成本 $O(n\log n)$，通常不如线性扫描。

## 线程50问

> [!warning] 语料缺失
> 标题称“50问”，这里只保留 3 个问题。

### 1、停止线程的方法

使用 `volatile` 标志让 run 循环协作退出，或调用 `interrupt()` 请求取消。阻塞方法可能以 `InterruptedException` 响应；代码应恢复中断标志或结束任务，而不是吞掉中断。不要使用已废弃且不安全的 `Thread.stop()`。

### 2、怎么检测一个线程是否拥有锁？

调用静态方法 `Thread.holdsLock(obj)`；仅当**当前线程**持有 obj monitor 时返回 true，不能查询任意其他线程是否持锁。

### 3、有三个线程T1，T2，T3，怎么确保它们按顺序执行？

可先启动 T1/T2/T3，再由协调线程依次 `t1.join()`、`t2.join()`、`t3.join()`；或让 T2 在执行前等待 T1、T3 等待 T2。原文“先启动最后一个”只有在 T3 内启动并 join T2、T2 内启动并 join T1 的特定嵌套结构下成立，不是普遍规则。

## 在类C的一个方法m中调用this.getClass()是不是永远返回C？

不是。`this.getClass()` 使用运行时类型：若实例实际是子类 `C1`，即使执行继承的 `C.m()` 或通过 `super.m()` 进入，结果仍是 `C1.class`。只有对象不可能存在子类（例如 `C` 为 final）时才固定为 C。

## 我尝试向super传一个方法，但有时候它不正常工作。为什么？

原始代码：

```java
public class HashtableWithPlurals extends Hashtable
{
    /** Make the table map both key and key + "s" to value. **/
    public Object put(Object key, Object value) 
    {
        super.put(key + "s", value);
        return super.put(key, value);
    }
}
```

它试图一次 put 同时写 `key` 与 `key+s`。原文声称 Hashtable 扩容内部递归调用虚方法 `put()`，从而可能产生 `dogss`。

> [!warning] 不要依赖该具体内部调用结论
> JDK 内部实现会随版本变化，不能仅凭本语料断言 `Hashtable.put` 扩容必然虚调用子类 override。确定的问题是：子类改变了父类 `Map.put` “一次调用写一个映射”的契约，且继承具体集合会暴露于父类内部自调用。更安全的是组合一个 Map，并显式提供 `putWithPlural()`。

## 为什么在我使用get时，Properties对象总是忽略默认值？

```java
Properties defaults = new Properties();
defaults.put("color", "black");
Properties props = new Properties(defaults);
System.out.println(props.get("color") + ", " +
props.getProperty(color));
// This prints "null, black"
```

`get()` 继承自 Hashtable，只看当前表；`getProperty()` 才沿 `defaults` 链查找字符串属性。

> [!warning] 示例变量错误
> `getProperty(color)` 中 `color` 未定义；若意图按键读取，应写 `getProperty("color")`。此外最好用 `defaults.setProperty("color","black")` 保持 String 契约。

## 继承看起来很容易出错

1. 继承没有源码/稳定契约的具体类风险高。
2. `super` 调用仍可能进入父类内部流程，而父类某些自调用可能动态分派回子类。
3. 子类若违反父类方法或类级不变量，会破坏**里氏替换原则**。

> [!note] 优先组合
> 只有确实满足 is-a 关系并理解 protected 扩展点时才继承；包装/委托通常能把行为边界写得更明确。

## 该何时调用构造函数，何时调用其它方法呢？

### 1、Setter方法

原文建议控制构造器数量，再用返回 `this` 的 setter 链式初始化。该方式适合大量可选属性，但必填字段应在构造时提供，防止对象处于半初始化状态；可变 setter 也会削弱线程安全。

### 2、工厂

**工厂方法**可返回接口的不同实现、复用缓存实例、使用有意义名称并隐藏构造细节；构造器必然创建声明类的新对象，工厂则不必。

### 3、缓存与回收

原文建议以 `x ? Boolean.TRUE : Boolean.FALSE` 替代 `new Boolean(x)`；现代 Java 直接使用 `Boolean.valueOf(x)` 或自动装箱。对象池只适合创建昂贵且生命周期可控的对象，不应用于普通短命小对象。

## 内存泄露

### 1、不再使用却仍可达的引用

Java GC 只能回收不可达对象。集合、listener、static 字段或缓存仍持有引用时，即使业务不再需要，对象也不会释放。

### 2、大量状态与无界缓存

Web session、未设上限/过期策略的缓存会随用户量持续增长。必须设置容量、TTL、淘汰策略与指标。

### 3、对象创建与 GC 压力

高分配率会提高 GC 频率和 CPU 占用，造成响应时间抖动。原文称 “GC trashing”，常见术语是 GC thrashing。

### 4、GC 配置

“垃圾回收器缺失”表述不准确，JVM 总有 GC；问题通常是算法/堆大小/停顿目标不匹配，或应用保留对象过多。应先用 heap dump、GC log 和 profiler 定位。

### 5、HTTPSession作为缓存

把大对象长期塞进 `HttpSession` 会按活跃用户放大内存，并影响 session 复制/序列化。Session 只保存必要的小型会话状态。

### 6、线程本地变量内存泄露

线程池线程生命周期长，`ThreadLocal` value 会在任务结束后继续挂在线程上。必须在 `finally` 调用 `remove()`：

```java
try {
    context.set(value);
    // business
} finally {
    context.remove();
}
```

### 7、大型临时对象

原始增长数组代码：

```java
byte tmpData[] = new byte [1024];
int offs = 0;
do {
	int readLen = bis.read (tmpData, offs, tmpData.length - offs);
	if (readLen == -1)
	break;
	offs+= readLen;
	if (oofs == tmpData.length) {
		byte newres[] = new byte[tmpData.length + 1024];
		System.arraycopy(tmpData, 0, newres, 0, tmpData.length);
		tmpData = newres;
	}
} while (true);
```

> [!warning] 拼写与复杂度
> 条件中的 `oofs` 应为 `offs`。每次只增长 1 KiB 会反复分配并复制全部旧数据，总复制量呈 $O(n^2)$，峰值还同时持有旧/新数组。应流式处理，或使用 `ByteArrayOutputStream`/几何倍增并设置最大文档大小。

## 如何用消息系统避免分布式事务？

### 1、问题

两个数据更新跨库时，本地 ACID 事务不能同时覆盖。例如账户 A 扣 10000 与账户 B 加 10000 必须保持最终一致。

### 2、本地事务

原始 SQL：

```sql
Begin transaction          
update A set amount=amount-10000 where userId=1;         
update B set amount=amount+10000 where userId=1; 
End transaction commit;
```

两表位于同一数据库实例时可由本地事务原子提交；跨物理数据库后不再成立。

### 3、分布式事务—两阶段提交协议

**两阶段提交**包含协调器 TC 和多个参与者 Si：

1. TC 持久化 prepare 日志并向所有参与者发 `prepare`。
2. 各 Si 执行本地事务但不 commit，持久化投票后返回 `yes/no`。
3. 全部 yes → TC 发 commit；任一 no → 发 abort。
4. 恢复时参与者查日志：已见 commit 就提交，已见 abort 就回滚，仅有 yes 则询问协调器。

代价是多轮网络通信、锁持有时间长、协调器/参与者故障恢复复杂，因此高并发下吞吐与可用性受影响。

### 4、使用消息队列来避免分布式事务

#### 4.1 业务与消息耦合的方式

把业务更新与 outbox 消息写入同一本地事务：

```sql
Begin transaction          
update A set amount=amount-10000 where userId=1;          
insert into message(userId, amount,status) values(1, 10000, 1); 
End transaction commit;
```

提交后由消息服务发送，消费成功后更新/删除消息。这就是**Transactional Outbox**思路：业务成功则消息凭证必然存在。

#### 4.2 业务与消息解耦方式

1. 扣款事务提交前向消息服务写“待确认”消息，成功后才继续业务事务。
2. 本地事务成功后发确认，消息服务再真正投递。
3. 本地事务回滚后发取消。
4. 若确认/取消丢失，由消息状态确认系统定时回查业务结果。

优点是消息数据独立；代价是发送需两次请求，业务系统还要提供状态回查接口。这类方案需要明确超时、补偿与状态机，不能只靠一次 RPC。

#### 4.3 如何解决消息重复投递的问题

原始消费伪代码：

```text
for each msg in queue   
Begin transaction     
select count(*) as cnt from message_apply where msg_id=msg.msg_id;     
if cnt==0 then       
update B set amount=amount+10000 where userId=1;       
insert into message_apply(msg_id) values(msg.msg_id);   
End transaction   commit;
```

消息系统常提供至少一次投递；生产者在“消费成功但确认/删除前崩溃”时会再次发送。消费者应把业务变更与 `message_apply` 去重记录放在同一本地事务中。

> [!warning] 先 count 再 insert 存在并发竞态
> 两个并发消费者都可能读到 0。`message_apply.msg_id` 必须有唯一约束，并在同一事务中以插入成功作为处理资格，或使用等价原子 upsert/锁定策略；之后再确认消息。还要保存处理结果，区分处理中、成功和永久失败。

> [!note] 语义边界
> 消息队列通常不能神奇地产生 exactly-once；常见目标是“至少一次投递 + 幂等消费 + 可重放 + 可审计”，从而获得业务上的 effectively-once 效果。

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. 为什么 SPI 使用参数对象更易演进，接口新增抽象方法又有什么风险？
> 2. 双括号初始化实际创建了什么，可能保留什么引用？
> 3. 返回 null、空集合、Optional 和异常分别适合什么语义？
> 4. 状态式 JDBC API 为什么难并发和复用？
> 5. `equals()` 先判断 `this==other` 的收益是什么，还需遵守什么契约？
> 6. 方法/类设 final 的收益和扩展代价是什么？
> 7. BIO、NIO、AIO 在等待和线程占用上如何区别？
> 8. 为什么示例 AIO 服务端的 `read(...).get()` 仍会阻塞？
> 9. 单次数组查找为何常用循环，重复查找何时值得建 Set？
> 10. `Arrays.binarySearch()` 的两个前提/错误点是什么？
> 11. `Thread.holdsLock(obj)` 能检测谁持有 monitor？
> 12. 如何可靠保证 T1、T2、T3 顺序执行？
> 13. `this.getClass()` 返回声明类还是运行时类？
> 14. 为什么组合通常比继承具体集合更稳健？
> 15. `Properties#get()` 与 `getProperty()` 对 defaults 有何不同？
> 16. ThreadLocal 为什么在线程池中易泄漏，怎样清理？
> 17. 线性扩容数组为何产生 $O(n^2)$ 复制？
> 18. 2PC 的 prepare/commit 阶段及主要性能代价是什么？
> 19. Transactional Outbox 怎样把业务更新与消息凭证绑定？
> 20. 消费去重为什么必须依赖唯一约束和本地事务？

## 相关笔记

- **API设计**
- **SPI**
- **不可变对象**
- [[JavaNIO]]
- **Java AIO**
- **Selector**
- **线程中断**
- **里氏替换原则**
- **工厂方法**
- **Java内存泄漏**
- **ThreadLocal**
- **垃圾回收**
- **两阶段提交**
- **Transactional Outbox**
- **幂等消费**
- **最终一致性**
