---
title: "ImportNew Java 技术文集（一）"
source: "6d69addff55c4ffb.txt"
author: ""
tags:
  - 后端开发
  - Java
  - JVM
  - IO
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 37622
---

# ImportNew Java 技术文集（一）

> [!abstract] 主线
> 本文集是 ImportNew 站点的 14 篇 Java 短文合集，覆盖四条主线：
> ① **序列化与异常设计**——**serialVersionUID** 兼容重构、`writeReplace`/`readResolve` 代理、错误码枚举化、异常三原则；
> ② **I/O 与 NIO**——缓冲缺失的历史包袱、自写 `Braf`、`WatchService`、`Selector`、`MappedByteBuffer`；
> ③ **JVM 与 GC**——分代模型、Minor/Full GC、GC 日志参数、三种堆/收集器配置的实测对比；
> ④ **语言细节与面试**——内部类持有外部引用、**volatile** 与内存屏障、双检锁、**类型擦除**、编译时/运行时判定。
> 复习目标：**记住每个结论背后的"为什么"，以及所有可量化的数字**（10~20 倍、25%、80%、3~5 秒、89.8%/91.5%/66.3%）。

> [!tip] 复习优先级
> GC（七、十）→ volatile/JMM（十一）→ 序列化（一）→ 异常设计（二、三、八）→ NIO（九）→ 面试细节（十三、十四）。

## 目录

| 编号 | 主题 | 核心考点 |
|---|---|---|
| 01 | Java 对象序列化您不知道的 5 件事 | `serialVersionUID`、可逆性、`writeReplace`/`readResolve`、`ObjectInputValidation` |
| 02 | 记录异常日志的 7 条规则 | 只记技术性异常、日志级别、只记一次 |
| 03 | 改进异常处理的 6 条建议 | 全局异常类 + 枚举错误码 + 动态属性 + `wrap` |
| 04 | 内部类和嵌套类 | 内部类持有外部引用 → 优先 `static` |
| 05 | 字符串反转的几种方式 | 递归 / 双指针数组交换 |
| 06 | 如何增强 Java 的 I/O 性能 | 缓冲缺失、`Braf` 实现、同步开销约 6 倍 |
| 07 | JVM 垃圾回收机制 | 三代空间、Minor/Full GC、OOM 与参数 |
| 08 | 有效处理 Java 异常三原则 | 具体明确、提早抛出、延迟捕获 |
| 09 | 5 种调优 Java NIO 和 NIO.2 的方式 | WatchService、Selector、Channel、内存映射 |
| 10 | Java 垃圾回收调优实战 | GC 日志解读 + 三组配置实测 |
| 11 | Java 内存模型与 volatile | 可见性非原子、DCL 失效、内存屏障 |
| 12 | 提升 Java 应用性能：改善数据处理 | 11 条数据处理优化 |
| 13 | Java 的设计模式 | 适配器、单例（反射/序列化破坏） |
| 14 | 面试题：编译时与运行时 | 常量折叠、重载/覆盖、泛型擦除、注解 |

---

## 一、Java 对象序列化您不知道的 5 件事

### 1.1 序列化允许重构（只要 `serialVersionUID` 相同）

原始类：

```java
public class Person
    implements java.io.Serializable
{
    public Person(String fn, String ln, int a)
    {
        this.firstName = fn; this.lastName = ln; this.age = a;
    }

    public String getFirstName() { return firstName; }
    public String getLastName() { return lastName; }
    public int getAge() { return age; }
    public Person getSpouse() { return spouse; }

    public void setFirstName(String value) { firstName = value; }
    public void setLastName(String value) { lastName = value; }
    public void setAge(int value) { age = value; }
    public void setSpouse(Person value) { spouse = value; }

    public String toString()
    {
        return "[Person: firstName=" + firstName +
            " lastName=" + lastName +
            " age=" + age +
            " spouse=" + spouse.getFirstName() +
            "]";
    }

    private String firstName;
    private String lastName;
    private int age;
    private Person spouse;
}
```

重构后的类（多出一个 `Gender` 枚举字段）：

```java
enum Gender
{
    MALE, FEMALE
}

public class Person
    implements java.io.Serializable
{
    public Person(String fn, String ln, int a, Gender g)
    {
        this.firstName = fn; this.lastName = ln; this.age = a; this.gender = g;
    }

    public String getFirstName() { return firstName; }
    public String getLastName() { return lastName; }
    public Gender getGender() { return gender; }
    public int getAge() { return age; }
    public Person getSpouse() { return spouse; }

    public void setFirstName(String value) { firstName = value; }
    public void setLastName(String value) { lastName = value; }
    public void setGender(Gender value) { gender = value; }
    public void setAge(int value) { age = value; }
    public void setSpouse(Person value) { spouse = value; }

    public String toString()
    {
        return "[Person: firstName=" + firstName +
            " lastName=" + lastName +
            " gender=" + gender +
            " age=" + age +
            " spouse=" + spouse.getFirstName() +
            "]";
    }

    private String firstName;
    private String lastName;
    private int age;
    private Person spouse;
    private Gender gender;
}
```

> [!note] 双向兼容
> 只要 `serialVersionUID` 相同：
> - 老数据 → 新类：新字段被设为**缺省值**（最常见是 `null`）；
> - 新数据 → 老类：同样能反序列化（多出的字段被忽略）。
>
> 标题说"5 件事"，但**语料中只给出第 1、2、3 条**（重构、不安全、代理），第 4、5 条缺失，如实标注。

### 1.2 序列化并不安全

> [!warning] 序列化 = 明文
> 序列化的**二进制格式完全编写在文档中，并且完全可逆**。只需把二进制序列化流转储到控制台，就足以看清类是什么样、包含什么内容。
> 通过 **RMI** 进行远程方法调用时，对象中任何 **`private` 字段几乎都是以明文方式出现在套接字流中**。

对策：在 `Serializable` 对象上提供 `writeObject` 方法，对敏感字段加入算法。
示例（敏感数据是 `age` 字段）：序列化前在 `writeObject` 中**模糊化**（将数位**循环左移一位**），反序列化后复位。

### 1.3 序列化允许将代理放在流中

- 为原始对象提供 **`writeReplace`** 方法 → 可以序列化**不同类型的对象**来代替它。
- 反序列化期间发现 **`readResolve`** 方法 → 调用它，将**替代对象**提供给调用者。
- 用途：类被重构成另一种类型后，用 `readResolve` **静默地**把被序列化的对象转换成新类型；也可用 `writeReplace` 把旧类序列化成新版本。

```java
class PersonProxy
    implements java.io.Serializable
{
    public PersonProxy(Person orig)
    {
        data = orig.getFirstName() + "," + orig.getLastName() + "," + orig.getAge();
        if (orig.getSpouse() != null)
        {
            Person spouse = orig.getSpouse();
            data = data + "," + spouse.getFirstName() + "," + spouse.getLastName() + ","
              + spouse.getAge();
        }
    }

    public String data;
    private Object readResolve()
        throws java.io.ObjectStreamException
    {
        String[] pieces = data.split(",");
        Person result = new Person(pieces[0], pieces[1], Integer.parseInt(pieces[2]));
        if (pieces.length > 3)
        {
            result.setSpouse(new Person(pieces[3], pieces[4], Integer.parseInt
              (pieces[5])));
            result.getSpouse().setSpouse(result);
        }
        return result;
    }
}

public class Person
    implements java.io.Serializable
{
    public Person(String fn, String ln, int a)
    {
        this.firstName = fn; this.lastName = ln; this.age = a;
    }

    public String getFirstName() { return firstName; }
    public String getLastName() { return lastName; }
    public int getAge() { return age; }
    public Person getSpouse() { return spouse; }

    private Object writeReplace()
        throws java.io.ObjectStreamException
    {
        return new PersonProxy(this);
    }

    public void setFirstName(String value) { firstName = value; }
    public void setLastName(String value) { lastName = value; }
    public void setAge(int value) { age = value; }
    public void setSpouse(Person value) { spouse = value; }

    public String toString()
    {
        return "[Person: firstName=" + firstName +
            " lastName=" + lastName +
            " age=" + age +
            " spouse=" + spouse.getFirstName() +
            "]";
    }

    private String firstName;
    private String lastName;
    private int age;
    private Person spouse;
}
```

> [!note] 代理模式的两个收益
> ① 流里只有紧凑的 `String data`（flyweight/代理），体积小；
> ② 反序列化时通过 `readResolve` 还原成**真正的 Person 类型**，对调用方完全透明。

### 1.4 校验反序列化后的字段

对于序列化的对象，可以**验证字段**以确保反序列化后仍具有正确的值：
实现 **`ObjectInputValidation`** 接口，覆盖 **`validateObject()`** 方法；若发现某处有错误，抛出 **`InvalidObjectException`**。

---

## 二、记录异常日志的 7 条规则

> [!warning] 语料缺失说明
> 标题为"7 条规则"，但语料中**只列出 6 条**，且第 6 条**只有标题无正文**。第 7 条完全缺失。以下如实按 1~6 记录。

### 2.1 记录技术性异常而不是用户异常

| 类型 | 例子 | 处理方式 |
|---|---|---|
| 用户异常 | "登录用户名已经存在" | 显示给用户即可，要么什么都别管，要么**根本就不是异常**（如"用户尚未认证"） |
| 技术性异常 | "文件存储不够，没法订阅此产品" | **这才需要你调试并做出反应** |

> [!note] 理由
> 如果记录所有事情，很可能因**日志实体太长**而不能真正有意义地反映到你所记录的异常日志中。

### 2.2 把数据存储在异常中以便更易于记录

"没法收取账户费用"这类异常应**存储异常的上下文**，就像 JUnit 所做的（"期望…但是得到…"），以便更易于调试。

### 2.3 输出导致异常的原因

如果异常中以**包装的方式**作为异常的起因，那么**记录所有的原因**。
有些日志框架已帮你做了，有些还没有——必须确保**异常的所有原因都记录在日志文件中**，且所有相关堆栈追踪信息的**开始处**记录在文件中，而不是杂乱无章。

### 2.4 选择合理的日志级别

- 异常是危急的 → 记录为 **`Level.CRITICAL`**。
- 拥有自己的异常实现 **`isCritical()`** 或者 **`CRITICALException` 接口**，用封装类以及正确的日志级别记录异常到文件中。
- **如果你的日志框架找不到合理的级别，那么创建它。**

### 2.5 不要记录后又重新向外抛出

```java
catch (NoUserException e) {
       LOG.error("No user available", e);
       throw new UserServiceException("Nouseravailable", e);
}
```

> [!warning] 禁止
> 不要这么做——你的日志文件会在**堆栈级别上包含相同的异常好几次**。记住：**仅仅记录一次**。

### 2.6 不要使用 System.out 或者 System.err 记录

原文仅列标题，**无正文**。

---

## 三、改进异常处理的 6 条建议

> [!warning] 语料缺失说明
> 标题为"6 条建议"，语料中**只给出 5 条**（1~5），第 6 条缺失。

### 3.1 使用一个系统全局异常类

- 不必为每种异常类型建立单独的类，**一个就够了**。
- 确保这个异常类**继承 `RuntimeException`** → 减少类个数，并**移除不必要的异常声明**。

> [!question] 只有一个类型，怎么知道具体是什么异常、怎么追踪具体属性？
> 答案在 3.2（枚举错误码）与 3.4（动态属性）。

### 3.2 使用枚举错误码

传统做法（把异常转为错误信息）的**三个缺点**：

| # | 缺点 |
|---|---|
| ① | 错误信息**不会被翻译** |
| ② | 错误信息**不会转换为用户友好的文字** |
| ③ | 错误信息**不能用编程的方式检测** |

更好的办法：**用枚举表示异常类型**。为每个错误分类创建一个枚举（付款、认证等），让枚举实现 `ErrorCode` 接口并作为异常的一个属性。

类图（原文 ASCII）：

```
                        <<interface>>
                          ErrorCode
                        +getNumber(): int
                                ↑
                                ↑
        ↑------------↑--------------↑
        ↑                           ↑
  <<enum>>                     <<enum>>
ValidationCode                PaymentCode
SERVICE_TIMEOUT           CREDIT_CARD_EXPIRED
    ...                            ...

SystemException ------> -errorCode: ErrorCode
                       -setXxx
                       -getXxx
                       ...
```

抛出时只需传入合适的枚举：

```java
throw new SystemException(PaymentCode.CREDIT_CARD_EXPIRED);
```

测试异常时比较异常代码与枚举即可：

```java
} catch (SystemException e) {
  if (e.getErrorCode() == PaymentCode.CREDIT_CARD_EXPIRED) {
  ...
  }
}
```

把错误码作为查找资源的 key，即可方便提供友好的**国际化文本**：

```java
public class SystemExceptionExample3 {

    public static void main(String[] args) {
        System.out.println(getUserText(ValidationCode.VALUE_TOO_SHORT));
    }

    public static String getUserText(ErrorCode errorCode) {
        if (errorCode == null) {
            return null;
        }
        String key = errorCode.getClass().getSimpleName() + "__" + errorCode;
        ResourceBundle bundle = ResourceBundle.getBundle("com.northconcepts.exception.example.exceptions");
        return bundle.getString(key);
    }
}
```

> [!note] key 的构造规则
> `枚举类的简单名 + "__" + 枚举常量名`，例如 `ValidationCode__VALUE_TOO_SHORT`。

### 3.3 为枚举添加错误值

很多时候可以为异常添加错误值（比如 **HTTP 返回值**）：在 `ErrorCode` 接口添加 **`getNumber`** 方法，并在每个枚举中实现。

```java
public enum PaymentCode implements ErrorCode {
  SERVICE_TIMEOUT(101),
  CREDIT_CARD_EXPIRED(102),
  AMOUNT_TOO_HIGH(103),
  INSUFFICIENT_FUNDS(104);

  private final int number;

  private PaymentCode(int number) {
    this.number = number;
  }

  @Override
  public int getNumber() {
    return number;
  }

}
```

> [!note] 错误码来源可选
> 可以是**全局数值**，也可以每个枚举自己负责；可以直接使用枚举里的 **`ordinal()`** 方法，或者**从文件或数据库加载**。

### 3.4 为异常添加动态属性

- 好的异常处理还应**记录相关数据**而不仅仅是堆栈信息——诊断与重现错误时能节省大量时间（**用户不会在你的应用停止工作时告诉你他们到底做了什么**）。
- 最简单的办法：给异常添加一个 **`java.util.Map`** 字段，通过名字保存相关数据；添加 setter 方法可遵循**流式接口**。

```java
throw new SystemException(ValidationCode.VALUE_TOO_SHORT)
  .set("field", field)
  .set("value", value)
  .set("min-length", MIN_LENGTH);
```

### 3.5 避免不必要的嵌套

冗长的堆栈信息毫无帮助，更糟的是浪费时间和资源。
重新抛出异常时**调用静态函数而不是异常构造函数**——封装的静态函数决定**什么时候嵌套异常、什么时候只要返回原来的实例**。

```java
public static SystemException wrap(Throwable exception, ErrorCode errorCode) {
  if (exception instanceof SystemException) {
    SystemException se = (SystemException)exception;
    if (errorCode != null && errorCode != se.getErrorCode()) {
      return new SystemException(exception.getMessage(), exception, errorCode);
    }
    return se;
  } else {
    return new SystemException(exception.getMessage(), exception, errorCode);
  }
}

public static SystemException wrap(Throwable exception) {
  return wrap(exception, null);
}
```

使用：

```java
} catch (IOException e) {
  throw SystemException.wrap(e).set("fileName", fileName);
}
```

> [!note] 三条分支语义
> ① 已经是 `SystemException` 且**错误码不同** → 包一层新的（带新 errorCode）；
> ② 已经是 `SystemException` 且错误码相同或 `errorCode == null` → **直接返回原实例**（不嵌套）；
> ③ 其它类型 → 包一层。

---

## 四、内部类和嵌套类

### 4.1 内部类（非 static）

```java
public final class Clazz {
  private final class InnerClazz implements Runnable {
        public InnerClazz() {
        }

        @Override
        public void run() {
            System.out.println("Hello world");
        }
  }

  public Clazz() {
  }

  public Runnable getRunnable(){
        return new InnerClazz();
  }
}
```

> [!warning] 内部类会保留一个指向其父类的引用
> 后果：
> ① 只要 `InnerClazz` 被引用，**其父类就不能被 JVM 的垃圾回收机制自动回收**；
> ② 该引用使内部类实例**更大**（拥有外部类的实例）；
> ③ 使**外部对象的生存期尽可能长**。
>
> **如果可能，这个类应该被定义成静态的。**

### 4.2 嵌套类（static）

```java
public final class Clazz {
     // static keyword is added
    static private final class NestedNotInnerClazz implements Runnable {
        public NestedNotInnerClazz() {
        }

        @Override
        public void run() {
          System.out.println("Hello world");
        }
    }

    public Clazz() {
    }

    public Runnable getRunnable(){
        return new NestedNotInnerClazz();
    }
}
```

| 对比 | 内部类 | 嵌套类 |
|---|---|---|
| 关键字 | 无 | `static` |
| 是否持有外部类引用 | **是** | 否 |
| 是否阻碍外部类 GC | **是** | 否 |
| 实例大小 | 更大 | 更小 |

---

## 五、字符串反转的几种方式

### 5.1 递归

```java
public String reverse(String str) {
   if ((null == str) || (str.length()  <= 1)) {
       return str;
   }
   return reverse(str.substring(1)) + str.charAt(0);
}
```

### 5.2 数组（双指针原地交换）

```java
public String reverse(String str) {
  if ((null == str) || (str.length() <= 1)) {
      return str;
  }
  char[] chars = str.toCharArray();
  int right = chars.length - 1;
  for (int left = 0; left < right; left++) {
      char swap = chars[left];
      chars[left] = chars[right];
      chars[right--] = swap;
  }
  return new String(chars);
}
```

> [!note] 两种方式的共同边界处理
> `null` 或长度 `<= 1` 直接返回原串。递归版每次 `substring(1)` 会产生新字符串对象，**开销随长度线性增长**；数组版只做一次 `toCharArray()`。

---

## 六、如何增强 Java 的 I/O 性能

### 6.1 JDK 1.0.2 的 `java.io` 设计缺陷

> [!warning] 关键问题是**缓冲**
> 绝大多数 `java.io` 中的类**都未做缓冲**。事实上只有 **`BufferedInputStream`** 和 **`BufferedOutputStream`** 两个类做了缓冲，但它们提供的方法有限。

- 大多数文件操作需要**逐行解析**，但唯一提供 `readLine` 方法的类是 **`DataInputStream`**，而它**没有内部缓冲**。
- `DataInputStream.readLine()` 实际上是**从输入流中逐个读取字符**，直到遇到 `"\n"` 或 `"\r\n"`。**每个读取字符操作都涉及一次文件 I/O**。
- 量化后果：**没有缓冲的情况下，一个 5 兆字节的文件至少需要 500 万次读取字符的文件 I/O 操作**。

> [!warning] 原文笔误标注
> 原文把换行符写作 `"n"` 与 `"rn"`，实际应为 `"\n"` 与 `"\r\n"`，系转义字符在抽取时丢失。

### 6.2 JDK 1.1 的改进与遗留问题

- JDK 1.1 增加了一套 **`Reader`/`Writer`** 类改进 I/O 性能：在大文件读取中 **`BufferedReader.readLine()` 至少比以前的 `DataInputStream` 快 10 到 20 倍**。
- **遗留问题**：当你想解析大文件但又不希望全部读到内存时，需要用 **`RandomAccessFile`**，而 JDK 1.1 里的它**也没有做缓冲**，也没有提供类似的其他 `Reader` 类。

### 6.3 自写带缓冲的 `Braf extends RandomAccessFile`

`Braf` 继承自 `RandomAccessFile`，**重用**了 `RandomAccessFile` 中的所有方法。

#### 6.3.1 缓冲区状态变量

```java
/*
    出于效率原因，我们定义了一个字节缓冲区而不是字符缓冲区。使用buf_end、buf_pos和real_pos三个变量来记录缓冲区上有
    用的位置信息。
*/
byte buffer[];
int buf_end = 0;
int buf_pos = 0;
long real_pos = 0;
```

| 变量 | 含义 |
|---|---|
| `buf_end` | 缓冲区中有效数据的末尾下标（上界） |
| `buf_pos` | 当前读取位置 |
| `real_pos` | 底层文件的真实指针位置 |

#### 6.3.2 覆盖 `read()`

```java
/*
    新写了一个read方法，它永远优先读取缓冲区。它覆盖了原来的read方法，在缓冲区读完时，会调用fillBuffer
*/
public final int read() throws IOException{
  if(buf_pos >= buf_end) {
      if(fillBuffer() < 0)
        return -1;
  }
  if(buf_end == 0) {
    return -1;
  } else {
    return buffer[buf_pos++];
  }
}
// 它将调用父类的read方法读取字节，填充到缓冲区中
private int fillBuffer() throws IOException {
  int n = super.read(buffer, 0, BUF_SIZE);
  if(n >= 0) {
    real_pos +=n;
    buf_end = n;
    buf_pos = 0;
  }
  return n;
}
```

#### 6.3.3 `invalidate()` —— 缓冲区失效

```java
/*
    私有函数invalidate被用来判断缓冲区中是否包含合法数据，它在seek方法被调用、文件指针可能
    被定位到缓冲区之外时是非常有必要的
*/
private void invalidate() throws IOException {
  buf_end = 0;
  buf_pos = 0;
  real_pos = super.getFilePointer();
}
```

#### 6.3.4 批量 `read(byte[], int, int)` —— 用 `System.arraycopy`

```java
/*
    另一个参数化的读取方法也被重载，代码如下。如果缓冲足够的话，它就会调用System.arraycopy 方法直接从缓冲中
    拷贝一部分到用户区。这个也能显著提升性能
*/
public int read(byte b[], int off, int len) throws IOException {
  int leftover = buf_end - buf_pos;
  if(len <= leftover) {
    System.arraycopy(buffer, buf_pos, b, off, len);
    buf_pos += len;
    return len;
  }
  for(int i = 0; i < len; i++) {
    int c = this.read();
    if(c != -1)
      b[off+i] = (byte)c;
    else {
      return i;
    }
  }
  return len;
}
```

#### 6.3.5 重载 `getFilePointer()` / `seek()`

```java
//原来的getFilePointer和seek方法也需要被重载来配合缓冲
public long getFilePointer() throws IOException{
  long l = real_pos;
  return (l - buf_end + buf_pos) ;
}
public void seek(long pos) throws IOException {
  int n = (int)(real_pos - pos);
  if(n >= 0 && n <= buf_end) {
    buf_pos = buf_end - n;
  } else {
    super.seek(pos);
    invalidate();
  }
}
```

> [!note] seek 的两条路径
> ① 目标位置**落在当前缓冲区内**（`n >= 0 && n <= buf_end`）→ 只挪 `buf_pos`，**不触碰文件**；
> ② 否则 → 调 `super.seek(pos)` 并 `invalidate()` 清空缓冲。

#### 6.3.6 `getNextLine()` 替换 `readLine()`

```java
/*
    一个新的方法，getNextLine，被加入来替换readLine。我们不能简单的重载readLine，因为它是final定义的。getNextLine
    方法首先需要确定buffer是否有未读数据。如果没有，缓冲区需要被填满。读取时如果遇到换行符，新的一行就从缓冲区中
    读出转换为String对象。否则，将继续调用read方法逐个读取字节
*/
public final String getNextLine() throws IOException {
  String str = null;
  if(buf_end-buf_pos <= 0) {
    if(fillBuffer() < 0) {
      throw new IOException("error in filling buffer!");
    }
  }
  int lineend = -1;
  for(int i = buf_pos; i < buf_end; i++) {
    if(buffer[i] == '\n') {          // 原文写作 'n'，此处按语义修正为 '\n'
      lineend = i;
      break;
    }
  }
  if(lineend < 0) {
    StringBuffer input = new StringBuffer(256);
    int c;
    while (((c = read()) != -1) && (c != '\n')) {
      input.append((char)c);
    }
    if ((c == -1) && (input.length() == 0)) {
      return null;
    }
    return input.toString();
  }
  if(lineend > 0 && buffer[lineend-1] == '\r')
    str = new String(buffer, 0, buf_pos, lineend - buf_pos -1);
    else str = new String(buffer, 0, buf_pos, lineend - buf_pos);
    buf_pos = lineend +1;
    return str;
  }
```

> [!warning] 为什么叫 `getNextLine` 而不是 `readLine`
> 因为 `RandomAccessFile.readLine()` 是 **`final`** 定义的，**无法覆盖**，只能另起一个方法名。
>
> 原文中 `'\n'` / `'\r'` 被抽取成 `'n'` / `'r'`（转义丢失），此处按语义还原并标注。

### 6.4 同步的开销

> [!note] 量化结论
> **同步方法的成本大约是普通方法的 6 倍。**
> 如果你在写没有多线程的应用，或应用中肯定只单线程运行的部分，**不需要做任何同步声明**。
>
> 当时（JDK 1.1）Java 还没有机制来关闭同步。一个**非正规的方法**：拿到源码 → 去掉同步声明 → 创建一个新类。
> 例如 `BufferedInputStream` 中两个 `read` 方法都是同步的（因为其他 I/O 方法都依赖它们）；可以拷贝 JDK 1.1 的 `BufferedInputStream.java` 源码，创建新的 `NewBIS` 类，删掉同步声明，重新编译。

---

## 七、JVM 垃圾回收机制

### 7.1 每个 Java 程序员迟早会碰到 `java.lang.OutOfMemoryError`

常见（但不完备）的两条建议：
1. **增加 `MaxPermSize` 值**
2. **增加最大堆内存到 512M（`-Xmx` 参数）**

### 7.2 垃圾回收器的三项职责

| # | 职责 |
|---|---|
| ① | **分配内存** |
| ② | 保证所有**正在被引用的对象**还存在于内存中 |
| ③ | 回收**执行代码已经不再引用的对象**所占的内存 |

> [!note] 量化代价
> 应用执行时，定位和回收垃圾对象的过程会占用**总执行时间的将近 25%**。

### 7.3 分代设计与弱年代假设

HotSpot VM 的垃圾回收器是**分代垃圾回收器**：把内存划分为不同阶段，不同生命周期的对象放在不同地址池中。

**弱年代假设**（两个）：
1. **越早分配的对象越容易失效**；
2. **老对象很少会引用新对象**。

堆布局示意（原文 ASCII）：

```
Perm |  Old   | SS1 | SS2 | Eden |
64mb |            |<----young------------->|
JVM |<------used by application --->|
<-------total heap space ------------->|
```

> [!note] 分代的收益
> **减少垃圾回收的停顿时间**以及**大范围对象的回收成本**。

### 7.4 HotSpot 堆的三个分代空间

#### 7.4.1 年轻代（Young Generation）

- Java 应用分配的对象先被分配到年轻代堆空间。
- 这个空间**大多是小对象并且会被频繁回收**。
- 由于回收很频繁，其回收算法**更重视回收效率**。

#### 7.4.2 年老代（Old Generation）

- 年轻代中长期存活的对象会转移（也许是永久性转移）到年老代。
- 该空间**通常比年轻代大**，且**增长速度较缓**。
- 由于大部分 JVM 堆空间都分配给了年老代，其算法需要**更节省空间**，且要能处理**低垃圾密度**的堆。

> [!warning] 原文笔误标注
> 原文标题写作 "Old Generationn"，多了一个 `n`。

#### 7.4.3 持久代（Permanent Generation）

存放 **VM 和 Java 类的元数据（metadata）**，以及 **interned 字符串**和**类的静态变量**。

### 7.5 次收集（Minor GC）与全收集（Full GC）

当三个分代空间紧张或没有足够空间为新请求分配时，GC 起作用。

| 类型 | 触发条件 | 特点 |
|---|---|---|
| **次收集 Minor GC** | **年轻代堆空间满了** | 将还存活的对象移到年老代；相对全收集**间隔较短** |
| **全收集 Full GC** | **年老代或持久代堆空间满了** | 覆盖**全范围**的对象堆；可用 `System.gc()` **显式启动** |

> [!warning] Full GC 的时间红线
> 全收集一般根据堆大小不同耗时不同，但**一般会比较长**。
> **如果全收集时间超过 3 到 5 秒钟，那就太长了。**

### 7.6 GC 调优目标与手段

全收集通常时间最长，是程序无法延迟执行或无法达到吞吐量目标的**主因**。GC 的目标是**减少程序运行过程中垃圾回收的频率**。

**从系统方面考虑：**
1. 尽量采用**大堆**，但**不要大到需要系统从磁盘上"换"页**。一般而言，**可用的 RAM（没有被系统进程占用的）的 80% 都应该分配给 JVM**。
2. Java 堆空间越大，垃圾回收器和 Java 应用在**吞吐量（throughput）**和**延迟执行（latency）**方面的效果越好。

**从应用方面考虑：**
1. **减少对象分配操作**，或采用**对象保留**方式，有助于减小存活数据大小，反过来帮助 GC 做得更好。

### 7.7 `OutOfMemoryError` 与诊断参数

> [!note] OOM 不一定是内存泄露
> 当一个应用耗尽内存且 JVM GC 也**无法回收任何对象空间**时发生 OOM。但它**并不一定意味着内存泄露**——也可能只是**配置问题**（设置的堆大小，或没设置时的缺省堆大小，对应用来说不够用）。

**打开调试日志：**

```bash
-Xloggc:gc.log -XX:+PrintGCDetails -XX:+PrintGCTimeStamps
// PrintGCTimeStamps：打印从HotSpot 虚拟机开始执行直至垃圾收集事件发生所花费的时间
```

系统会生成 `gc.log` 文件。

```bash
-XX:+HeapDumpOnOutOfMemoryError
```

系统会生成**堆内存转储文件**。

### 7.8 JVM 命令行参数

堆结构示意（原文 ASCII）：

```
Young Generation|
                       |-----the java heap
Old Generation     |

Permanent Generation ----- >--XX:PermSize & -XX:MaxPermSIze
```

| 参数 | 作用 | 示例 |
|---|---|---|
| `-Xms` | 设置 Java 堆大小的**初始值/最小值** | `-Xms512m` |
| `-Xmx` | 设置 Java 堆大小的**最大值** | — |
| `-Xmn` | 设置**年轻代**堆空间的初始值、最小值和最大值 | 注意：**年老代堆空间大小依赖于年轻代堆空间大小** |
| `-XX:PermSize=<n>[g\|m\|k]` | 设置**持久代**堆空间的初始值和最小值 | — |
| `-XX:MaxPermSize=<n>[g\|m\|k]` | 设置**持久代**堆空间的最大值 | — |

> [!warning] 原文笔误标注
> 原文 `-XX:PermSize` 条目写作 `XX:MaxPermSize`（缺少前导 `-`），且示意图中写作 `MaxPermSIze`（`S` 大写），均属原文笔误。

> [!tip] 最重要的一条调优建议
> **服务器端调优的最好方式就是不去调优。**
> 且不要为不影响同一系统上其他应用而把堆设置得过大。

---

## 八、有效处理 Java 异常三原则

### 8.1 异常为什么是强大的调试手段

异常回答了三个问题：

| 问题 | 由什么回答 |
|---|---|
| **什么**出了错？ | **异常类型** |
| **在哪**出的错？ | **异常堆栈跟踪** |
| **为什么**出错？ | **异常信息** |

> [!note] 判断标准
> 如果你的异常**没有回答以上全部问题**，那么可能你没有很好地使用它们。

三原则：**具体明确 / 提早抛出 / 延迟捕获**。

### 8.2 具体明确

- Java 异常类层次：`Throwable` → `Error` 与 `Exception`，`Exception` → `RuntimeException`。
- **这四个类是泛化的，并不提供多少出错信息**，最好把它们当**虚基类**看，使用**更加特化的子类**。

捕获时也要尽量明确——对同一 `try` 块定义**多个 `catch` 块**：

```java
File prefsFile = new File(prefsFilename);

try{
    readPreferences(prefsFile);
}
catch (FileNotFoundException e){
    // alert the user that the specified file
    // does not exist
}
catch (EOFException e){
    // alert the user that the end of the file
    // was reached
}
catch (ObjectStreamException e){
     // alert the user that the file is corrupted
}
catch (IOException e){
    // alert the user that some other I/O
    // error occurred
}
```

> [!note] 模式
> 除前三个 catch 块处理的异常外，最后一个 catch 块在 `IOException` 抛出时提供更泛化的错误信息。程序**尽可能提供具体信息，同时也有能力处理未预料到的其他异常**。

### 8.3 提早抛出（Fail Fast）

`NullPointerException` 的问题：它**压根不提我们最关心的事情——到底哪里是 null**，我们不得不回退几步去找。

```
java.lang.NullPointerException
at java.io.FileInputStream.open(Native Method)
at java.io.FileInputStream.<init>(FileInputStream.java:103)
at jcheckbook.JCheckbook.readPreferences(JCheckbook.java:225)
at jcheckbook.JCheckbook.startup(JCheckbook.java:116)
at jcheckbook.JCheckbook.<init>(JCheckbook.java:27)
at jcheckbook.JCheckbook.main(JCheckbook.java:318)
```

→ **无法回到那三个问题**。

通过**提早抛出异常（又称"迅速失败"）**，异常得以清晰又准确：

```java
public void readPreferences(String filename)
throws IllegalArgumentException{
    if (filename == null){
         throw new IllegalArgumentException("filename is null");
    }  //if

   //...perform other operations...

   InputStream in = new FileInputStream(filename);

   //...read the preferences file...
}
```

```
java.lang.IllegalArgumentException: filename is null
at jcheckbook.JCheckbook.readPreferences(JCheckbook.java:207)
at jcheckbook.JCheckbook.startup(JCheckbook.java:116)
at jcheckbook.JCheckbook.<init>(JCheckbook.java:27)
at jcheckbook.JCheckbook.main(JCheckbook.java:318)
```

> [!note] 新堆栈信息立即回答了三问
> **什么**出了错（提供了非法参数值）、**为什么**出错（文件名不能为空值）、**哪里**出的错（`readPreferences()` 的前部分）。

### 8.4 延迟捕获

当**没有能力处理异常**时，需要将异常**抛出到调用栈**。

---

## 九、5 种调优 Java NIO 和 NIO.2 的方式

### 9.1 五种方式一览

1. **变更通知**（因为每个事件都需要一个监听者）
2. **选择器和异步 IO**：通过选择器来提高多路复用
3. **通道**——承诺与现实
4. **内存映射**——好钢用在刀刃上
5. **字符编码和搜索**

> [!warning] NIO 是平台相关的
> NIO 提升性能的能力**不仅仅取决于 OS**，同时也取决于你所使用的 **JVM**、**主机的虚拟上下文**、**大容量存储的特性**，甚至和**数据**也是相关的。
> 如果你是第一次使用 NIO，需要**仔细衡量**。

### 9.2 变更通知（WatchService）

- NIO.2 的**文件变更通知者（file change notifier）** 是新输入/输出 API 里最让人感兴趣的特性。
- 企业级应用需要在这些情况做特殊处理：文件上传到 FTP 文件夹、配置定义被修改、草稿文档被上传、其他文件系统事件。
- **旧方式**：**轮询（polling）**——一种特殊的无限循环：检查文件系统或其他对象并与之前状态对比，无变化则在**大概几百个毫秒或者 10 秒**的间隔后继续检查，一直循环。
- **NIO.2 提供了更好的方式**。

```java
 public class Watcher {
     public static void main(String[] args) {
         Path this_dir = Paths.get(".");
         System.out.println("Now watching the current directory ...");

         try {
             WatchService watcher = this_dir.getFileSystem().newWatchService();
             this_dir.register(watcher, StandardWatchEventKinds.ENTRY_CREATE);

             WatchKey watckKey = watcher.take();

             List<WatchEvent<?>> events = watckKey.pollEvents();
             for (WatchEvent event : events) {
                 System.out.println("Someone just created the file '" + event.context().toString() + "'.");

            }

        } catch (Exception e) {
            System.out.println("Error: " + e.toString());
        }
     }
 }
```

编译后在命令行执行；在相同目录下创建新文件（例如 `touch example1` 或 `copy Watcher.class example1`），会看到通知：

```
Someone just created the file 'example1'.
```

> [!warning] 原文笔误标注（三处）
> ① `List<WatchEvent<<64;>> events` 是抽取乱码，泛型应为 `List<WatchEvent<?>>`；
> ② 变量名 `watckKey` 应为 `watchKey`；
> ③ 输出示例原文写作 `Someone just create the fiel ‘example1′.`（`create`→`created`、`fiel`→`file`），属原文笔误。

### 9.3 选择器和异步 IO：多路复用

- NIO 的**非阻塞 I/O 是事件驱动的**。
- 给一个 I/O 通道定义一个**选择器（回调或者监听器）**，然后程序可以继续运行；当事件发生在该选择器上时（例如接收到一行输入），选择器会"**醒来**"并且执行。
- **所有这些都是通过一个单线程来实现的**，这和 Java 的标准 I/O 有显著差别。

```java
import java.io.*;
import java.net.*;
import java.nio.*;
import java.nio.channels.*;
import java.util.*;

public class MultiPortEcho
{
  private int ports[];
  private ByteBuffer echoBuffer = ByteBuffer.allocate( 1024 );

  public MultiPortEcho( int ports[] ) throws IOException {
    this.ports = ports;

    configure_selector();
  }

  private void configure_selector() throws IOException {
    // Create a new selector
    Selector selector = Selector.open();

    // Open a listener on each port, and register each one
    // with the selector
    for (int i=0; i<ports.length; ++i) {
      ServerSocketChannel ssc = ServerSocketChannel.open();
      ssc.configureBlocking(false);
      ServerSocket ss = ssc.socket();
      InetSocketAddress address = new InetSocketAddress(ports[i]);
      ss.bind(address);

      SelectionKey key = ssc.register(selector, SelectionKey.OP_ACCEPT);

      System.out.println("Going to listen on " + ports[i]);
    }

    while (true) {
      int num = selector.select();

      Set selectedKeys = selector.selectedKeys();
      Iterator it = selectedKeys.iterator();

      while (it.hasNext()) {
        SelectionKey key = (SelectionKey) it.next();

        if ((key.readyOps() & SelectionKey.OP_ACCEPT)
          == SelectionKey.OP_ACCEPT) {
          // Accept the new connection
          ServerSocketChannel ssc = (ServerSocketChannel)key.channel();
          SocketChannel sc = ssc.accept();
          sc.configureBlocking(false);

          // Add the new connection to the selector
          SelectionKey newKey = sc.register(selector, SelectionKey.OP_READ);
          it.remove();

          System.out.println( "Got connection from "+sc );
        } else if ((key.readyOps() & SelectionKey.OP_READ)
          == SelectionKey.OP_READ) {
          // Read the data
          SocketChannel sc = (SocketChannel)key.channel();

          // Echo data
          int bytesEchoed = 0;
          while (true) {
            echoBuffer.clear();

            int number_of_bytes = sc.read(echoBuffer);

            if (number_of_bytes <= 0) {
              break;
            }

            echoBuffer.flip();

            sc.write(echoBuffer);
            bytesEchoed += number_of_bytes;
          }

          System.out.println("Echoed " + bytesEchoed + " from " + sc);

          it.remove();
        }

      }
    }
  }

  static public void main( String args[] ) throws Exception {
    if (args.length<=0) {
      System.err.println("Usage: java MultiPortEcho port [port port ...]");
      System.exit(1);
    }

    int ports[] = new int[args.length];

    for (int i=0; i<args.length; ++i) {
      ports[i] = Integer.parseInt(args[i]);
    }

    new MultiPortEcho(ports);
  }
}
```

> [!note] 关键点
> `ByteBuffer.allocate(1024)`；`configureBlocking(false)`；`register(selector, OP_ACCEPT)` / `OP_READ`；`selector.select()`；`clear()` → `read()` → `flip()` → `write()`；处理完必须 **`it.remove()`**。

### 9.4 通道：承诺与现实

- 在 NIO 里，一个**通道（channel）** 可以表示任何可以读写的对象，作用是为**文件和套接口**提供抽象（无论标准输出、网络连接还是正在使用的通道）。

> [!warning] NIO 更准确的优势是"响应快速"，不是"性能高"
> 在有些场景下 **NIO 会比基本的 Java I/O 性能更差**：
> ① 对于**小文件的简单顺序读写**，用流实现的性能可能比对应的面向事件的、基于通道的实现**快两到三倍**；
> ② **非多路复用**的通道（每个线程一个单独的通道）要比**多个通道把各自的选择器注册在同一个线程**里**慢多了**。

选型自检五问：
1. 你需要读写多少个 I/O 对象？
2. 不同的 I/O 对象之间是否有顺序，还是都需要同时发生？
3. 你的 I/O 对象是需要持续一小段时间还是在整个进程生命周期都存在？
4. 你的 I/O 是适合在单个线程里处理还是在几个不同的线程里？
5. 网络通信和本地 I/O 看起来一样，还是各自有不同模式？

> [!note] 定位
> **NIO 和 NIO.2 不是基本 I/O 的替代，而是它的一个补充。**

### 9.5 内存映射

- 内存映射是 **NIO 里对性能提升最显著**的特性。
- 它是一个**系统层面**的服务，把程序里用到的**文件的一段当作内存来处理**。
- 更高层次的效果：**使文件访问的 I/O 性能达到内存访问的速度**——内存访问速度往往比文件访问**快几个数量级**。

```java
import java.io.RandomAccessFile;
import java.nio.MappedByteBuffer;
import java.nio.channels.FileChannel;

  public class mem_map_example {
    private static int mem_map_size = 20 * 1024 * 1024;
    private static String fn = "example_memory_mapped_file.txt";

    public static void main(String[] args) throws Exception {
        RandomAccessFile memoryMappedFile = new RandomAccessFile(fn, "rw");

        //Mapping a file into memory
        MappedByteBuffer out = memoryMappedFile.getChannel().map(FileChannel.MapMode.READ_WRITE, 0, mem_map_size);

        //Writing into Memory Mapped File
        for (int i = 0; i < mem_map_size; i++) {
            out.put((byte) 'A');
        }
        System.out.println("File '" + fn + "' is now " + Integer.toString(mem_map_size) + " bytes full.");

        // Read from memory-mapped file.
        for (int i = 0; i < 30 ; i++) {
            System.out.print((char) out.get(i));
        }
        System.out.println("\nReading from memory-mapped file '" + fn + "' is complete.");
    }
}
```

- 该示例创建 **20M** 的文件 `example_memory_mapped_file.txt`，用字符 `A` 填充，然后读取**前 30 个字节**。
- 实际应用中，内存映射不仅提高 I/O 原始速度，还**允许多个不同的 reader 和 writer 同时处理同一个文件镜像**。

> [!warning] 强大但危险
> 这个技术功能强大但也很危险；**如果正确使用，它会使得你的 IO 速度提高数倍**。

### 9.6 字符编码和搜索

原文第 5 种方式「字符编码和搜索」**仅在开篇列表中出现，正文未展开**，如实标注缺失。

---

## 十、Java 垃圾回收调优实战

### 10.1 调优过程（五步循环）

1. **明确自己的性能目标。**
2. **测试。**
3. **测量调优结果。**
4. **与目标进行比较。**
5. **改变方法并再次测试。**

### 10.2 示例程序

```java
public class Producer implements Runnable {

  private static ScheduledExecutorService executorService = Executors.newScheduledThreadPool(2);

  private Deque<byte[]> deque;
  private int objectSize;
  private int queueSize;

  public Producer(int objectSize, int ttl) {
    this.deque = new ArrayDeque<byte[]>();
    this.objectSize = objectSize;
    this.queueSize = ttl * 1000;
  }

  @Override
  public void run() {
    for (int i = 0; i < 100; i++) {
      deque.add(new byte[objectSize]);
      if (deque.size() > queueSize) {
        deque.poll();
      }
    }
  }

  public static void main(String[] args) throws InterruptedException {
    executorService.scheduleAtFixedRate(new Producer(200 * 1024 * 1024 / 1000, 5), 0, 100, TimeUnit.MILLISECONDS);
    executorService.scheduleAtFixedRate(new Producer(50 * 1024 * 1024 / 1000, 120), 0, 100, TimeUnit.MILLISECONDS);
    TimeUnit.MINUTES.sleep(10);
    executorService.shutdownNow();
  }
}
```

- 提交了**两个作业（job）**，**每 100ms 运行一次**。
- 每个作业模拟特定对象的生命周期：**先创建对象 → 让它们"存活"一段时间 → 忘记它们 → 让 GC 回收内存**。
- 开启 GC 日志参数：**`-XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+PrintGCTimeStamps`**。

### 10.3 GC 日志样本

```
2015-06-04T13:34:16.119-0200: 1.723: [GC (Allocation Failure) [PSYoungGen: 114016K->73191K(234496K)] 421540K->421269K(745984K), 0.0858176 secs] [Times: user=0.04 sys=0.06, real=0.09 secs]
2015-06-04T13:34:16.738-0200: 2.342: [GC (Allocation Failure) [PSYoungGen: 234462K->93677K(254976K)] 582540K->593275K(766464K), 0.2357086 secs] [Times: user=0.11 sys=0.14, real=0.24 secs]
2015-06-04T13:34:16.974-0200: 2.578: [Full GC (Ergonomics) [PSYoungGen: 93677K->70109K(254976K)] [ParOldGen: 499597K->511230K(761856K)] 593275K->581339K(1016832K), [Metaspace: 2936K->2936K(1056768K)], 0.0713174 secs] [Times: user=0.21 sys=0.02, real=0.07 secs]
```

> [!info] 日志字段解读
> `时间戳: JVM启动后秒数: [GC类型 (原因) [年轻代: 回收前->回收后(总容量)] 整堆回收前->整堆回收后(整堆容量), 耗时] [Times: user=.. sys=.., real=..]`
> 第二条 Full GC 额外含 `[ParOldGen: ...]` 与 `[Metaspace: ...]` 段。

### 10.4 三个调优目标

1. 确保 **GC pause（垃圾回收暂停）的最坏情况**不要超过预期的临界值。
2. 确保**应用程序线程停滞时间**不超过预先确定的阀值。
3. **降低基础架构成本**，同时确保仍能实现合理的延迟和吞吐量目标。

### 10.5 三组配置实测对比（各运行 10 分钟）

| 堆 | GC 算法 | 有效工作（吞吐量） | 长暂停 |
|---|---|---|---|
| `-Xmx12g` | `-XX:+UseConcMarkSweepGC` | **89.8%** | **560 ms** |
| `-Xmx12g` | `-XX:+UseParallelGC` | **91.5%** | 1,104 ms |
| `-Xmx8g` | `-XX:+UseConcMarkSweepGC` | **66.3%** | 1,610 ms |

> [!note] 结论（从数据读出）
> ① **吞吐**：`ParallelGC` 最高（91.5%）> `CMS @12g`（89.8%）>> `CMS @8g`（66.3%）；
> ② **延迟**：`CMS @12g` 的长暂停最短（560 ms），`ParallelGC` 是其 **约 2 倍**（1104 ms），堆缩到 8g 后恶化到 1610 ms；
> ③ **堆大小的影响远大于收集器选择**：同为 CMS，12g→8g 让有效工作从 89.8% 掉到 66.3%。
> → **CMS 换低延迟，Parallel 换高吞吐**；但先把堆给够。

---

## 十一、Java 内存模型与 volatile 关键字

### 11.1 volatile 的语义：可见性，不是原子性

变量定义为 `volatile` 后，可以保证**此变量对所有线程的可见性**：一个线程修改了值，新值对其他线程**可以立即得知**（对 volatile 变量所有的写操作都能立刻被其他线程得知）。

> [!warning] 但这**不代表**基于 volatile 变量的运算在并发下是安全的
> volatile **只保证内存可见性，没有保证对变量操作的原子性**。

```java
/**
 * 发起20个线程，每个线程对race变量进行10000次自增操作，如果代码能够正确并发，
 * 则最终race的结果应为200000，但实际的运行结果却小于200000。
 *
 */
public class VolatileTest {
    public static volatile int race = 0;

    public static void increase() {
        race++;
    }

    private static final int THREADS_COUNT = 20;

    public static void main(String[] args) {
        Thread[] threads = new Thread[THREADS_COUNT];

        for (int i = 0; i < THREADS_COUNT; i++) {
            threads[i] = new Thread(new Runnable() {

                @Override
                public void run() {
                    for (int i = 0; i < 10000; i++) {
                        increase();
                    }
                }
            });
            threads[i].start();
        }

        while (Thread.activeCount() > 1)
            Thread.yield();

        System.out.println(race);
    }
}
```

- 期望值 `20 × 10000 = 200000`，**实际运行结果却小于 200000**。
- 根因：**`race++` 不是一个原子操作**，导致一些线程对 `race` 的修改丢失。

> [!note] 使用 volatile 的两个前提场景
> ① 变量的**运算结果并不依赖于变量的当前值**，或**能够保证只有单一的线程修改变量的值**；
> ② 变量**不需要与其他的状态变量共同参与不变约束**。

> [!warning] 原文笔误标注
> 原文 `若要使用volatale变量` 中的 `volatale` 拼写错误，应为 `volatile`。

### 11.2 volatile 禁止指令重排序：单例双检锁（DCL）

#### 11.2.1 例程一：有缺陷的 DCL

```java
/**
 * 单例模式例程一
 *
 * @author Colin Wang
 *
 */
public class Singleton_1 {

    private static Singleton_1 instance = null;

    private Singleton_1() {
    }

    public static Singleton_1 getInstacne() {
        /*
         * 这种实现进行了两次instance==null的判断，这便是单例模式的双检锁。
         * 第一次检查是说如果对象实例已经被创建了，则直接返回，不需要再进入同步代码。
         * 否则就开始同步线程，进入临界区后，进行的第二次检查是说：
         * 如果被同步的线程有一个创建了对象实例， 其它的线程就不必再创建实例了。
         */
        if (instance == null) {
            synchronized (Singleton_1.class) {
                if (instance == null) {
                    /*
                     * 仍然存在的问题：下面这句代码并不是一个原子操作，JVM在执行这行代码时，会分解成如下的操作：
                     * 1.给instance分配内存，在栈中分配并初始化为null
                     * 2.调用Singleton_1的构造函数，生成对象实例，在堆中分配
                     * 3.把instance指向在堆中分配的对象
                     * 由于指令重排序优化，执行顺序可能会变成1，3，2，
                     * 那么当一个线程执行完1，3之后，被另一个线程抢占，
                     * 这时instance已经不是null了，就会直接返回。
                     * 然而2还没有执行过，也就是说这个对象实例还没有初始化过。
                     */
                    instance = new Singleton_1();
                }
            }
        }
        return instance;
    }
}
```

> [!warning] DCL 失效的根因
> `instance = new Singleton_1()` 被分解为三步：
> **1. 分配内存** → **2. 调用构造函数** → **3. instance 指向对象**。
> 重排序后可能变成 **1 → 3 → 2**：线程 A 执行完 1、3 后被抢占，此时 `instance != null`；线程 B 进来直接返回**尚未初始化**的对象。

#### 11.2.2 例程二：加 volatile 修复

```java
/**
 * 单例模式例程二
 *
 * @author Colin Wang
 *
 */
public class Singleton_2 {

    /*
     * 为了避免JIT编译器对代码的指令重排序优化，可以使用volatile关键字，
     * 通过这个关键字还可以使该变量不会在多个线程中存在副本，
     * 变量可以看作是直接从主内存中读取，相当于实现了一个轻量级的锁。
     */
    private volatile static Singleton_2 instance = null;

    private Singleton_2() {
    }

    public static Singleton_2 getInstacne() {
        if (instance == null) {
            synchronized (Singleton_2.class) {
                if (instance == null) {
                    instance = new Singleton_2();
                }
            }
        }
        return instance;
    }
}
```

> [!note] volatile 的两重作用（此处）
> ① **禁止 JIT 指令重排序**（写操作后有**内存屏障**，后面的指令不能被重排序到屏障之前）；
> ② 使变量**不会在多个线程中存在副本**，可看作**直接从主内存读取**，相当于实现了一个**轻量级的锁**。

> [!warning] 原文笔误标注
> 两处方法名 `getInstacne()` 拼写错误，应为 `getInstance()`；原文 `volalite`、`volatale` 亦为 `volatile` 的笔误。

#### 11.2.3 volatile 的性能

- **读性能与普通变量类似**（几乎一样）；
- **写性能要低一些**——需要插入**内存屏障指令**来保证处理器不发生乱序执行；
- 即便如此，**大多数场景下 volatile 的总开销仍然要比锁低**；volatile 语义能满足需求时，**选择 volatile 要优于使用锁**。

### 11.3 附：正确使用 volatile 变量（原文编号重开）

> [!info] 语料结构说明
> 以下 11.3.1 ~ 11.3.4 在原文中**编号从 1 重新开始**（1、2、3、4），且与上文的 volatile 主题同源但独立成篇，疑为另一篇文章《正确使用 Volatile 变量》被合并。此处按原文顺序保留并单独成节，不与之合并编号。

#### 11.3.1 锁的两大特性 vs volatile

- **锁**提供两种主要特性：**互斥（mutual exclusion）** 和 **可见性（visibility）**。
  可见性必须确保：**释放锁之前对共享数据做出的更改，对于随后获得该锁的另一个线程是可见的**。
- **volatile 变量具有 synchronized 的可见性特性，但不具备原子特性**——线程能够**自动发现 volatile 变量的最新值**。

> [!warning] volatile 不能实现什么
> 单独使用 volatile **还不足以实现计数器、互斥锁**，或任何具有**与多个变量相关的不变式（Invariants）** 的类（例如 `start <= end`）。

#### 11.3.2 正确使用 volatile 的两个条件（必须同时满足）

| 条件 | 内容 |
|---|---|
| a | 对变量的**写操作不依赖于当前值** |
| b | 该变量**没有包含在具有其他变量的不变式中** |

> [!note] 条件的含义
> 可以被写入 volatile 变量的这些**有效值独立于任何程序的状态，包括变量的当前状态**。

#### 11.3.3 第一个条件使 volatile 不能用作线程安全计数器

增量操作（`x++`）**看上去**类似一个单独操作，实际上它是一个由**"读取－修改－写入"操作序列**组成的**组合操作**，必须以**原子方式**执行，而 volatile **不能提供必须的原子特性**。
实现正确操作需要**使 x 的值在操作期间保持不变**，volatile 做不到。

> [!note] 例外
> 如果将值调整为**只从单个线程写入**，那么可以忽略第一个条件。

> [!warning] 现实性提醒
> **大多数编程情形都会与这两个条件的其中之一冲突。**

#### 11.3.4 性能考虑

使用 volatile 变量的**次要原因**是性能：某些情况下 volatile 同步机制的性能**优于锁**。
在目前大多数处理器架构上：

| 操作 | 开销 |
|---|---|
| volatile **读** | **非常低** —— 几乎和非 volatile 读操作一样 |
| volatile **写** | 比非 volatile 写**多很多**（需要 **Memory Fence / 内存界定**） |
| 总体 | 即便如此，volatile 的**总开销仍然要比锁获取低** |

---

## 十二、提升你的 Java 应用性能：改善数据处理

### 12.1 减少数据传输

- 方法调用要么为调用方完成某项任务，要么对输入数据进行处理，两者都需要**数据交换**。
- 经验之谈：**数据越小好处越多**（处理越少、需清理的对象越少、内存占用更少）。
- 程序设计应努力**减少不同方法、层次和应用程序之间，甚至组织之间的数据传递**——通过"源端数据处理"达成。

### 12.2 延迟加载

**延迟数据加载** = 直到**实际需要的最后一刻**才从数据存储中获取数据。面对**重量级对象**时非常有益。

> [!info] 例子
> 数据库中存储的文件实体，包含 blob 及其他属性；**blob 大小可以从几 KB 到几十兆**。中间层逻辑在显示文件内容之前**只依赖其他属性** → 用延迟加载处理这个 blob 属性。

### 12.3 不断重复数据调用

远程调用（数据库调用、Web 服务调用、其他编解码调用）时，**反复调用取得数据会严重影响性能**。
对策：使用 **Facade 模式**一次获得所有所需数据，尽可能减小**连接成本**和**网络传输成本**。

### 12.4 高速缓冲

**经常使用但不经常变化的数据**可以缓存，通常需要缓存的是**静态或服务端数据**。
如今对**应用事务数据**也有很高要求，这些数据也需要加入缓存。
简单规则：设计时识别这类实体并缓存到合适位置（通常这些实体**不会频繁改变甚至根本不会变化**）；**刷新对象时也可以采用这个规则**。

### 12.5 在源端处理数据

在**数据源或存储位置本身**进行处理是好习惯——把大量数据发给客户端再处理需要**传输成本**，且客户端处理逻辑有时会**改变数据格式**。

> [!info] 对比
> 在 **Oracle** 中过滤数据很简单——**为查询添加一个 `WHERE` 子句**。
> 而在 Java 程序中过滤这些数据需要**先获取记录再逐行挨个属性比较** → Java 可能不是最佳实现。

### 12.6 尽可能减少数据转换和避免不正确的数据类型

数据从一种格式转换到另一种需要**转换成本**。对**单个值**转换的消耗可能微不足道，但**记录个数成千上万时性能问题就十分明显**。
例：选择 `String` 数据类型的值并转换为 `double` 或其他基本类型，反之亦然。

### 12.7 对数据处理算法进一步优化

有时候性能问题是**算法或实现逻辑**造成的。实现逻辑应把性能作为要求达到的目标（如内存占用）。优化手段：

1. 优化**开销很大的调用**和**数据库循环调用**
2. 优化**循环里的对象声明**
3. 避免**不必要的嵌套循环**
4. 将对象**存储到多个集合**

### 12.8 Finalize 重型数据对象

不能保证会**立即执行垃圾收集**，但**为对象设置为 `final` 或置为 `null`** 是一个很好的做法。

### 12.9 数据序列化和反序列化

设计时需要**避免性能代价过高的操作**；如果没有这样的操作，还可以**把数据转换减到最小**。
例：Web 应用程序可以**尽量减少会话的输出数据**。

### 12.10 并行处理数据

如果需要处理的数据量很大，可以**并行处理不相关的数据**以减少总处理时间。

### 12.11 对象重用

对于**重量级对象**不要从头创建，可以对现有对象进行**克隆**并且只修改必要的属性，尽可能重用现有信息。
通过**浅拷贝和深拷贝**来控制重用的数量。

---

## 十三、Java 的设计模式

### 13.1 适配器模式（Adapter）

场景：旧系统需要适应新的三方库，但新库用的是**完全不同的 API**。旧系统适用的接口完全不同于新库。

> [!warning] 不要这样做
> ```
>                         Request
> Existing System--------------->New Lib(Adaptee)  Don't do this
> ```
> 不要为了适配新接口去改掉旧代码——**对于所有旧系统来说，千万不要这么做**。

> [!note] 正确做法：写一个适配器
> ```
>                         Request                  Translated Request
> Existing System--------------->Adapter------------------------->New Lib(Adaptee)  Do like this
> ```
> **好的设计不仅是可以重复使用，还要具有可扩展性。**

### 13.2 单例模式

> [!note] DCL 的前提
> **双重检查在 Java version 5.0 以上运行得很好**，因为 **`synchronized` 和 `volatile` 特性已经实现了**。

```java
public class ApplicationCache{

   private Map<String, Object> attributeMap;
   // volatile so that JVM out-of-order writes do not happen
   private static volatile ApplicationCache instance;

   public static ApplicationCache getInstance(){
      // Checked once
      if(instance == null){
         // Synchronized on Class level lock
         synchronized(ApplicationCache.class){
            // Checked again
            if(instance == null){
               instance == new ApplicationCache();   // 原文笔误：应为 =
            }
         }
      }
      return instance;
   }

   private ApplicationCache(){
      attributeMap = createCache(); // Initialize the cache
   }
}
```

- 让 `instance` 变量 **`volatile`**，这样 JVM **避免了乱序写操作（out-of-order writes）**。
- 初始化时做**两次 `instance == null` 检查**，避免**两个以上线程创建多过一个 cache 实例**。

> [!warning] 原文笔误标注（重要）
> 原文 `instance == new ApplicationCache();` 使用的是**比较运算符 `==`** 而非赋值 `=`，**代码逻辑错误**，应为 `instance = new ApplicationCache();`。此为原文笔误，非抽取问题。

**单例的两个破坏点与防御：**

| 破坏方式 | 防御 |
|---|---|
| **反射（Reflection）API** 会调用私有构造器 | **从构造器抛出异常** |
| **序列化和反序列化**可能创建两个不同的实例 | **重写序列化 API 中的 `readResolve()` 方法** |

---

## 十四、Java 面试题问与答：编译时与运行时

### 14.1 常量折叠（Constant Folding）

```java
public class ConstantFolding {
    static final  int number1 = 5;
    static final  int number2 = 6;
    static int number3 = 5;
    static int number4= 6;
    public static void main(String[ ] args) {
          int product1 = number1 * number2;         //line A
          int product2 = number3 * number4;         //line B
    }
}
```

> [!note] 答案
> **行 A 的 `product` 在编译期计算，行 B 在运行时计算。**

用 Java 反编译器（例如 **jd-gui**）反编译 `ConstantFolding.class` 得到：

```java
public class ConstantFolding
{
  static final int number1 = 5;
  static final int number2 = 6;
  static int number3 = 5;
  static int number4 = 6;

  public static void main(String[ ] args)
  {
      int product1 = 30;
      int product2 = number3 * number4;
  }
}
```

> [!warning] 关键区分
> `static final` 且**编译期常量** → 折叠；仅 `static`（非 final）→ 运行时计算。

### 14.2 查看编译后代码的其他用途

除了代码优化，查看编译过的代码还有助于理解**泛型**——Java 里的泛型是**在编译时构造的**，可以通过查看编译后的 class 文件来理解泛型，并解决泛型相关问题。

### 14.3 方法重载：编译时

> [!note] 方法重载也被称为**编译时多态**
> 编译器可以根据**参数的类型**来选择使用哪个方法。
> 编译 `evaluate("My Test Argument passed to param1");` 时，编译器根据传入的参数是**字符串常量**，生成调用 **#1 方法**的字节码。

### 14.4 方法覆盖：运行时

```java
public class A {
   public int compute(int input) {          //method #3
        return 3 * input;
   }
}

public class B extends A {
   @Override
   public int compute(int input) {          //method #4
        return 4 * input;
   }
}
```

```java
public int evaluate(A reference, int arg2)  {
     int result = reference.compute(arg2);
}
```

> [!note] 方法覆盖也被称为**运行时多态**
> 因为**编译期编译器不知道并且没法知道该去调用哪个方法**——它不知道传入的 `reference` 的类型是 A 还是 B。**JVM 会在代码运行时做出决定**（根据赋给 `reference` 的对象类型是 A 还是 B 的实例，决定调用 method #3 还是 #4）。

> [!warning] 原文笔误标注
> 原文写"方法重载被称为运行时多态"，此处语境应为**方法覆盖**，属原文笔误。

### 14.5 泛型（类型检验）：编译时

- 编译器负责**检查程序中类型的正确性**，然后把使用了泛型的代码**翻译或者重写成可以执行在当前 JVM 上的非泛型代码**。
- 这个技术被称为**"类型擦除"**——编译器**擦除所有在尖括号里的类型信息**，以保证和版本 **1.4.0 或更早版本的 JRE** 的兼容性。

```java
List<String> myList = new ArrayList<String>(10);
```

编译后成为：

```java
List myList = new ArrayList(10);
```

### 14.6 注解（Annotation）：运行时或编译时皆可

```java
public class B extends A {
   @Override
    public int compute(int input){      //method #4
        return 4 * input;
    }
}
```

| 注解 | 时机 | 作用 |
|---|---|---|
| `@Override` | **编译时** | 捕获类似于在子类中把 `toString()` 写成 `tostring()` 这样的错误 |
| 用户自定义注解 | **编译时** | Java 5 中可用**注解处理工具（APT）**在编译时处理 |
| `@Test`（JUnit） | **运行时** | JUnit 框架通过**反射**决定调用测试类的哪个（些）方法 |

### 14.7 继承：编译时

**继承发生在编译时，因为它是静态的。**

### 14.8 代理或者组合：运行时

**代理或者组合发生在运行时，因为它更加具有动态性和灵活性。**

### 14.9 组合优于继承怎么理解？

**三条规则：**

1. **继承是一种多态工具，而不是一种代码复用工具。** 有些开发者喜欢用继承实现代码复用，即使在没有多态关系的情况下。使用继承的规则是：**继承只能用在类之间有"父子"关系的情况下**。
2. **不要仅仅为了代码复用而继承。** 过度使用 `extends` 的话，**如果修改了父类，会损坏所有的子类**——因为**子类和父类的紧耦合关系是在编译期产生的**。
3. **不要仅仅为了多态而继承。** 如果类之间没有继承关系而你想实现多态，可以通过**接口和组合**的方式实现，这样不仅可以实现代码重用，同时也可以实现**运行时的灵活性**。

```java
public class Parent {
    public String saySomething( ) {
          return "Parent is called";
    }
}

public class Child  {
     private Parent parent = null;

     public Child( ){
          this.parent = new Parent( );
     }

     public String saySomething( ) {
          return this.parent.saySomething( ) +  ", Child is called";
    }
}
```

> [!note] 组合示例解读
> `Child` **不 extends `Parent`**，而是**持有一个 `Parent` 实例**并转发调用、追加自己的行为 → 运行期可替换 `parent` 的具体实现（配合接口），这是继承做不到的。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. `serialVersionUID` 相同的情况下，老数据→新类、新数据→老类分别怎么处理新字段/多出字段？
> 2. 为什么说序列化"不安全"？RMI 场景下 private 字段会怎样？`writeObject` 里对 age 的模糊化手法是什么？
> 3. `writeReplace` 与 `readResolve` 分别在序列化/反序列化的哪一步被调用？各自作用是什么？
> 4. 校验反序列化字段要实现哪个接口、覆盖哪个方法、失败时抛什么异常？
> 5. 记录异常日志时，"用户异常"与"技术性异常"分别怎么处理？为什么"记录后又重新抛出"是错的？
> 6. 全局异常类为什么要继承 `RuntimeException`？错误信息作为异常内容的三个缺点是什么？
> 7. `getUserText` 里 ResourceBundle 的 key 是怎么拼出来的？
> 8. `PaymentCode` 里 4 个枚举常量的 number 分别是多少？错误码还可以从哪来？
> 9. `SystemException.wrap(Throwable, ErrorCode)` 的三条分支分别返回什么？
> 10. 内部类与嵌套类的根本区别？内部类会带来哪三个后果？结论是什么？
> 11. 字符串反转的递归版与数组版各自的边界判断是什么？递归版的性能问题在哪？
> 12. JDK 1.0.2 的 `java.io` 只有哪两个类做了缓冲？5MB 文件无缓冲时至少多少次 I/O？
> 13. `BufferedReader.readLine()` 比 `DataInputStream.readLine()` 快多少倍？
> 14. `Braf` 的三个缓冲区变量是什么？`seek` 落在缓冲区内/外分别怎么处理？为什么新方法叫 `getNextLine` 而不是覆盖 `readLine`？
> 15. 同步方法成本大约是普通方法的几倍？
> 16. GC 的三项职责？GC 大约占总执行时间的百分之多少？
> 17. 弱年代假设的两条是什么？HotSpot 三代空间各自放什么、算法侧重点有何不同？
> 18. Minor GC 与 Full GC 的触发条件分别是什么？Full GC 超过多久算太长？
> 19. 可用 RAM 的百分之多少应分配给 JVM？OOM 是否一定意味着内存泄露？
> 20. 写出打开 GC 日志与 OOM 堆转储的 JVM 参数。`-Xms` / `-Xmx` / `-Xmn` 分别管什么？
> 21. 异常三原则是什么？`NullPointerException` 为什么回答不了三问？提早抛出后堆栈如何回答三问？
> 22. NIO 调优的五种方式是什么？为什么小文件顺序读写用流反而快 2~3 倍？
> 23. `MappedByteBuffer` 的 `map` 调用签名是什么？示例中映射多大？
> 24. GC 调优五步过程？三个调优目标？
> 25. 三组配置实测的吞吐量与长暂停分别是多少？堆大小与收集器选择，哪个影响更大？
> 26. `VolatileTest` 的期望值与实际结果？为什么？用 volatile 必须同时满足哪两个条件？
> 27. DCL 为什么失效（写出 1/2/3 三步与 1→3→2 的重排序后果）？加 volatile 后如何修复？
> 28. volatile 读/写的开销分别如何？与锁相比总开销如何？
> 29. 单例会被哪两种方式破坏？分别怎么防？
> 30. 重载/覆盖/泛型/注解/继承/组合分别发生在编译时还是运行时？类型擦除的目的是什么？
> 31. 组合优于继承的三条规则是什么？

## 相关笔记

- **Java序列化**
- **serialVersionUID**
- **writeReplace**
- **readResolve**
- **异常日志**
- **错误码**
- **内部类**
- **嵌套类**
- **BufferedReader**
- **RandomAccessFile**
- **JVM垃圾回收**
- **分代收集**
- **Minor GC**
- **Full GC**
- **OutOfMemoryError**
- [[NIO]]
- **WatchService**
- **Selector**
- **内存映射**
- **MappedByteBuffer**
- **volatile**
- **内存屏障**
- **指令重排序**
- **双检锁**
- **适配器模式**
- [[单例模式]]
- **类型擦除**
- [[importNew1]]
- [[importNew2]]
- [[Java QA]]
