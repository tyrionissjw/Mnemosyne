---
title: XML_Properties适配器
source: "corpus\\2c5638007961e2ff.txt; corpus\\1465c31d3ce8629a.txt; corpus\\0e2326e2a11bc0da.txt"
author: ""
tags:
  - 设计模式
  - 设计模式/结构型
  - 适配器模式
  - 计算机基础
  - Java
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 4710
---

# XML_Properties适配器

> [!abstract] 这一组源码解决什么问题
> **问题**：`java.util.Properties` 天生只认识 `key=value` 这种**平铺文本格式**（`.properties` 文件）。但配置常常写在 **XML** 里（层级结构、带属性）。客户代码已经写成了 `Properties p = new Properties(); p.load(in); p.getProperty("x");` —— **不想为了换配置格式改客户代码**。
> **解决办法**：做一个 **`XMLPropertiesAdapter`**，让它 **`extends Properties`**、但**重写 `load()` 去走 SAX 解析 XML**。于是**客户代码一行不改**，读进来的却是 XML。
> 这就是 **适配器模式**：**把一个类的接口（XML 解析器 / SAX 事件流）转换成客户期望的另一个接口（`Properties` 的 `load`/`store`/`getProperty`）**。
>
> 三个文件的分工：`XMLPropertiesAdapter`（**Adapter**）→ 委托 → `XMLParser`（**Adaptee 的封装**，内部用 Xerces SAX 解析）→ 底层事件回调；`MySAXapp` 是一个**独立的最小 SAX 示例**，用来演示 SAX 回调本身长什么样。

> [!note] 角色对照表
> | 适配器模式角色 | 本例具体类 / 接口 | 说明 |
> |---|---|---|
> | **Target（目标接口）** | **`java.util.Properties`** | 客户期望的接口：`load(InputStream)`、`store(OutputStream, String)`、`getProperty(String)` |
> | **Adapter（适配器）** | **`XMLPropertiesAdapter`** | `extends Properties`，重写 `load`/`store`/`save`，内部把活交给 `XMLParser` |
> | **Adaptee（被适配者）** | **`XMLParser`**（内部再委托 Xerces `XMLReader`） | 提供的是 **SAX 事件回调**接口（`startElement`/`characters`/`endElement`），与 `Properties` 完全不兼容 |
> | **Client（客户）** | `XMLParser.main()`（残破的示例）／任何写 `Properties.load()` 的既有代码 | **完全不知道 XML 的存在** |
> | **附带示例** | `MySAXapp` | 不参与适配器，只是演示裸 SAX 用法 |

> [!warning] 本例是**不完整的实现**，动手前先看清楚
> 1. `XMLParser` 把 `startElement` 拼成了 **`statrElement`** → **SAX 的元素开始回调根本不会被触发**（详见 4.2 的 Bug 1）。
> 2. `XMLParser` 解析到的内容**只 `System.out.print` 打印出来，从未写进 `xmlprop`** → `load()` 执行完，`Properties` **依然是空的**。
> 3. `XMLPropertiesAdapter.store()` **只写了 XML 头和注释，一个 property 都没写**；`save()` 是**空方法体**（只有一个 `;`）。
> 4. `XMLParser.main()` **无法编译**（缺参数、缺分号、变量拼错）。
> 也就是说：**这套代码演示的是"适配器的骨架"，不是能用的成品**。复习时按骨架看，同时要能指出每处残缺。

---

## 一、`MySAXapp.java`（裸 SAX 用法示例）

```java
import org.xml.sax.helpers.DefaultHandler;
import org.xml.sax.XMLReader;
import org.xml.sax.helpers.XMLReaderFactory;
import org.xml.sax.InputSource;
import org.apache.xerces.parsers.SAXParser;
import java.io.*;
import java.net.URL;

public class  MySAXapp extends DefaultHandler {
	 public MySAXapp() {
	 }
	 
	 
	 /*
	 当sax浏览到xml的开头和末尾时，分别调用者两个方法。	 
	 即便浏览过程中有错，浏览到末尾时，也会调用endDocument
	 */
	 public void startDocument() {
		 System.out.println("begin parse xml");
	 }
	 
	 public void endDocument() {
		 System.out.println("end parse xml");
	 }
	 
	 // sax遇到普通字符数据时，会调用的方法
	 public void characters(char ch[], int start, int length) {
		 for (int i=start ; i<start+length ; i++) 
			 System.out.println(ch[i]);
	 }
	 
	 public static void main(String[] args) throws Exception {	 
		  /*
		  使用灵活绑定sax驱动程序的方式
		  XMLReader xr = XMLReaderFactory.createXMLReader();
		  java -D org.xml.sax.driver = org.apache.xerces.parsers.SAXParser MySAXapp a.xml
		  */
		  // 使用绑定到xerces的sax驱动程序的方式
		  XMLReader reader = new SAXParser();
		  MySAXapp handler = new MySAXapp();
		  reader.setContentHandler(handler);
		  reader.setErrorHandler(handler);
		  		  		  
		  FileReader fr = new FileReader("jdk.xml");
		  // InputSource是一个对FileReader的适配器
		  // 代码28行前运行不会有任何结果(除非xml不符合标准会报错)
		  reader.parse(new InputSource(fr));
		    
 		 
		 
		  
	 }
}
```

### 1.1 类职责与 SAX 回调

| 成员 | 作用 |
|---|---|
| `extends DefaultHandler` | 继承 SAX 的**默认处理器空实现**，只重写关心的回调（**这是"用继承做钩子"的典型用法**）。`DefaultHandler` 同时实现了 `ContentHandler` / `ErrorHandler` / `DTDHandler` / `EntityResolver` 四个接口 |
| `startDocument()` | 解析器**浏览到 XML 开头**时调用。本例打印 `begin parse xml` |
| `endDocument()` | 解析器**浏览到末尾**时调用。**注意原文注释：即便解析过程中有错，到末尾时也会调用 `endDocument`** |
| `characters(char ch[], int start, int length)` | 遇到**普通字符数据**时调用。注意：**不是从 `ch[0]` 开始**，而是从 `start` 开始取 `length` 个字符 |

> [!warning] `characters()` 的两个经典陷阱
> 1. **必须从 `start` 开始、只取 `length` 个**：`ch` 是解析器内部缓冲区的**引用**，缓冲区里 `length` 之后的内容是垃圾数据。本例 `for (int i=start ; i<start+length ; i++)` 写得**正确**。
> 2. **`characters()` 可能被同一个文本节点调用多次**（解析器可任意切分字符数据），所以真实代码要**累积到一个 `StringBuilder`，在 `endElement()` 里再取用**。本例直接逐字符 `println`，所以**每个字符一行**，输出很碎——这是只求演示的写法。

### 1.2 `main()` 的两条驱动绑定路线

| 路线 | 代码 | 说明 |
|---|---|---|
| **① 灵活绑定**（注释里，未启用） | `XMLReader xr = XMLReaderFactory.createXMLReader();` | 由**系统属性** `org.xml.sax.driver` 决定用哪个解析器，**编译期不依赖具体实现**，换解析器不用改代码 |
| **② 硬编码绑定**（实际启用） | `XMLReader reader = new SAXParser();` | **直接 new Xerces 的 `SAXParser`**，把实现**硬编码**进代码，注释原话："使用绑定到 xerces 的 sax 驱动程序的方式" |

- 路线 ① 的启动方式（注释原文）：`java -D org.xml.sax.driver = org.apache.xerces.parsers.SAXParser MySAXapp a.xml`

> [!warning] 注释里的 `-D` 命令写法有误
> 原文写作 `java -D org.xml.sax.driver = org.apache.xerces.parsers.SAXParser MySAXapp a.xml`。
> 正确的 JVM 参数写法是 `-D<name>=<value>`，**`-D` 与 name 之间、name 与 `=` 之间、`=` 与 value 之间都不能有空格**：
> ```
> java -Dorg.xml.sax.driver=org.apache.xerces.parsers.SAXParser MySAXapp a.xml
> ```
> 照原文写，`org.xml.sax.driver` 会被当成主类名，报 `ClassNotFoundException`。

### 1.3 SAX 装配顺序与 `InputSource`

`main()` 的调用顺序（**SAX 的固定套路**）：

1. `XMLReader reader = new SAXParser();` —— 造**解析器**（事件源）。
2. `MySAXapp handler = new MySAXapp();` —— 造**处理器**（监听器）。
3. `reader.setContentHandler(handler);` —— **注册内容回调**（`startDocument` / `characters` / `endDocument` 等）。
4. `reader.setErrorHandler(handler);` —— **注册错误回调**（同一个对象兼任，因为它继承了 `DefaultHandler`）。
5. `FileReader fr = new FileReader("jdk.xml");` —— 打开**字符流**。
6. `reader.parse(new InputSource(fr));` —— **用 `InputSource` 包住 `FileReader` 再喂给解析器**。

> [!note] 原文注释点出的第二个适配器
> 注释第 45 行："**`InputSource` 是一个对 `FileReader` 的适配器**"。
> 这是本目录里**除了 `XMLPropertiesAdapter` 之外的第二个适配器实例**（而且是 JDK 自带的）：`XMLReader.parse()` 只接受 `InputSource`，而用户手里是 `FileReader` / `InputStream` / `String uri` → `InputSource` 提供**多个构造器**把它们统一成 `InputSource`。
> **这就是适配器模式的本质：把"用户手里已有的东西"变成"被调用者唯一接受的东西"。**
> 注释第 46 行"代码 28 行前运行不会有任何结果"指的是：**在 `parse()` 之前，所有回调都不会触发**——因为 SAX 是**推模式（push）**，事件由 `parse()` 驱动。

> [!info] 这个类**没有**重写 `startElement` / `endElement`
> 所以它**只能打印文档开始/结束 + 所有字符数据**，看不到元素的层级结构。这正是后面 `XMLParser` 要补上的能力——**也正因为它没补上（拼错了方法名），解析结果同样看不到结构**。

---

## 二、`XMLParser.java`（Adaptee：SAX 解析器的封装）

```java
import org.xml.sax.*;
import org.xml.sax.helpers.*;
import java.io.*;
import java.util.*;
public class XMLParser extends DefaultHandler {
	 public static final String PARSE_PRODUCT = "org.apache.xerces.parsers.SAXParser";
	 private Class parser_class;
	 private XMLReader parser;
	 private Properties xmlprop;
	 	 
	 public XMLParser(InputStream is , XMLPropertiesAdapter xmlprop) throws IOException, SAXException {
		 this.xmlprop = xmlprop;		 		 
		 initParser(is);
	 }
	 
	 private void initParser(InputStream is) throws SAXException {
		 try {
			parser = getParser();
			parser.setContentHandler(this);
			parser.parse(new InputSource(is));
		 } catch(Exception ex) {
			 throw new SAXException("can't create parser");
		 }
	 }
	 
	 private XMLReader getParser() {
		 try {
			 return (XMLReader)gerParserClass().newInstance();
		 } catch(Exception ex) {
			 throw new RuntimeException("Unable to intantiate : "+PARSE_PRODUCT);
		 }		 
	 }
	 
	private Class gerParserClass() throws ClassNotFoundException {
		 if (parser_class == null) 
			 parser_class = Class.forName(PARSE_PRODUCT);
		 return parser_class;
	 }
	 
	 public void statrElement(String uri, String localName, String qName, Attributes atts)  throws SAXException {			 
		 System.out.println("uri: "+uri+" localName: "+localName+" qName: "+qName);
		 if (atts != null) {
			 int attsLen = atts.getLength();
			 for (int i=0 ; i<attsLen ; i++) {
				 System.out.println("attName: "+atts.getQName(i)+" attValue: "+atts.getValue(i));
			 }
		 }
		 System.out.println("startElment function end");
	 }
	 
	 public void endElement(String uri, String localName, String qName) throws SAXException {
		 System.out.println("endElement function end");
	 }
	 
	 public void characters(char[] ch, int start,  int length) throws SAXException {		
		 for (int i=start ; i<start+length ; i++) 
			 System.out.print(ch[i]);
         System.out.println();			 
	 }
	 
	 public static void main(String[] args) {
		 XMLPropertiesAdapter adapter = new XMLPropertiesAdapter();
		 InputStream is = new BufferedInputStream()
		 XMLParser parser = new XMLParser(new adpeter)
	 }
	 
	 
}
```

### 2.1 类职责与成员

| 成员 | 作用 |
|---|---|
| `PARSE_PRODUCT` | **常量**，硬编码解析器类名 `org.apache.xerces.parsers.SAXParser` |
| `Class parser_class` | 缓存加载到的解析器 `Class` 对象（**懒加载**：`gerParserClass()` 里判空再 `Class.forName`） |
| `XMLReader parser` | 真正的 SAX 解析器实例 |
| `Properties xmlprop` | **回写目标**——注意声明类型是 `Properties` 而非 `XMLPropertiesAdapter`，因为 `XMLPropertiesAdapter extends Properties`，**向上转型即可**（这是适配器能被当普通 `Properties` 用的直接证据） |
| 构造器 `XMLParser(InputStream, XMLPropertiesAdapter)` | 存下回写目标，**立刻**调 `initParser(is)` 开始解析（**构造即解析**，副作用式设计） |
| `initParser(InputStream)` | 三步：`getParser()` → `setContentHandler(this)` → `parse(new InputSource(is))` |
| `getParser()` | 反射 `newInstance()` 造解析器，失败转 `RuntimeException` |
| `gerParserClass()` | `Class.forName(PARSE_PRODUCT)` 并缓存 |
| `statrElement(...)` | ⚠️ **拼错的方法名**，见 Bug 1 |
| `endElement(...)` | 打印 `endElement function end` |
| `characters(...)` | 与 `MySAXapp` 相同，但用 `print` 且末尾多一个 `println()`（**同一段文本输出成一行**） |

### 2.2 反射创建解析器的链路

```
构造器 XMLParser(is, xmlprop)
   └─ initParser(is)
        ├─ getParser()
        │    └─ gerParserClass()            // Class.forName(PARSE_PRODUCT)，结果缓存进 parser_class
        │         └─ parser_class.newInstance()   // 反射造实例，强转 (XMLReader)
        ├─ parser.setContentHandler(this)   // 把自己(this)注册为回调处理器
        └─ parser.parse(new InputSource(is))// 开始推事件 → 触发本类的 characters/endElement
```

> [!note] 为什么用反射而不是 `new SAXParser()`
> 对比 `MySAXapp` 里的 `new SAXParser()`（**硬编码**）：`XMLParser` 用 `Class.forName(PARSE_PRODUCT).newInstance()`，把**具体类名收敛到一个字符串常量**里。
> 好处：换解析器只需改 `PARSE_PRODUCT` 一个常量，**不需要 import 具体类** → 编译期**不依赖** Xerces。这是"**依赖倒置**"的朴素实现（虽然类名还是硬编码在字符串里，更彻底的做法是走 `XMLReaderFactory.createXMLReader()` + 系统属性，即 `MySAXapp` 注释里的路线 ①）。

> [!warning] Bug 1（致命）：`statrElement` 拼写错误 → 元素开始回调**永不触发**
> ```java
> public void statrElement(String uri, String localName, String qName, Attributes atts)
> ```
> 正确的方法名是 **`startElement`**（`s-t-a-r-t`），源码写成了 **`statrElement`**（`s-t-a-t-r`）。
> 后果：这是**新增的一个普通方法**，**没有重写** `ContentHandler.startElement`。SAX 解析器在遇到元素开始标签时调用的是 `startElement` → 落到 `DefaultHandler` 的**空实现** → **本类里那段打印 uri/localName/qName/属性的代码永远不会执行**。
> 而且**编译器不会报错**（不重写接口方法完全合法），是典型的**静默失效 bug**。
> 顺带一提，方法体里最后一行的字符串也是错的：`"startElment function end"`（`Elment` 少了 `e`）——**三处笔误集中在同一个方法上**，说明这个方法从写完就没被真正调用过。

> [!warning] Bug 2：解析结果**从未写入 `xmlprop`**
> `xmlprop` 字段在构造器里赋值后，**后面再没有任何一行用到它**。
> `characters()` / `endElement()` 全都是 `System.out.print(...)`——**内容只去了控制台，没进 Properties**。
> 后果：`XMLPropertiesAdapter.load(is)` 执行完毕后，**这个 `Properties` 里一条 key 都没有**，`getProperty()` 全返回 `null`。**适配器名存实亡**。
> 正确做法应在 `startElement`/`characters`/`endElement` 里拼出 key 和 value，再 `xmlprop.setProperty(key, value)`。

> [!warning] Bug 3：`initParser` 用 `catch(Exception)` **吞掉了真实异常**
> ```java
> try {
>    parser = getParser();
>    parser.setContentHandler(this);
>    parser.parse(new InputSource(is));
> } catch(Exception ex) {
>    throw new SAXException("can't create parser");
> }
> ```
> 三个问题：
> 1. **`parse()` 抛出的解析错误也被当成"无法创建解析器"** —— XML 格式错误时报 `can't create parser`，**完全误导**。
> 2. **`ex` 被丢弃**，没有 `new SAXException(msg, ex)` 传 cause → **原始堆栈丢失**，无法定位真正的错误行号。
> 3. `getParser()` 里已经把异常转成 `RuntimeException` 了，这里再包一层 `SAXException` 属于**二次包装**。
> 另外：构造器声明 `throws IOException, SAXException`，但 `IOException` **实际不可能抛出**（所有 IO 异常都被 `catch(Exception)` 转成 `SAXException` 了），属于**多余声明**。

> [!warning] Bug 4：`main()` 无法编译
> ```java
> public static void main(String[] args) {
>     XMLPropertiesAdapter adapter = new XMLPropertiesAdapter();
>     InputStream is = new BufferedInputStream()        // ❌ ① 缺参数 ② 缺分号
>     XMLParser parser = new XMLParser(new adpeter)     // ❌ ③ adpeter 拼错 ④ new 后面应是变量不是 new ⑤ 构造器要 2 个参数 ⑥ 缺分号
> }
> ```
> 逐条：① `BufferedInputStream` 构造器需要一个 `InputStream` 参数；② 缺分号；③ `adpeter` 应为 `adapter`（原文笔误）；④ `new adpeter` 语法错误，应传 `adapter`；⑤ `XMLParser` 构造器签名是 `(InputStream, XMLPropertiesAdapter)`，**只传 1 个参数不匹配**；⑥ 缺分号。
> 从这段残码能看出作者的意图：`new BufferedInputStream(new FileInputStream(file))` + `new XMLParser(is, adapter)`（对照 `XMLPropertiesAdapter.load(File)` 里的写法即可确认）。

> [!warning] 其他笔误（不影响编译，但要认得）
> - `gerParserClass()` —— 应为 `getParserClass`（与调用处一致地错，所以能编译）。
> - `"Unable to intantiate : "` —— `intantiate` 应为 `instantiate`（字符串内容，编译无感）。
> - `catch(Exception ex)` 里的 `ex` 未使用。
> - `Class.newInstance()` 自 **Java 9 起已废弃**，应改用 `parser_class.getDeclaredConstructor().newInstance()`。

### 2.3 SAX 解析的复杂度

| 指标 | 结论 |
|---|---|
| **时间复杂度** | **$O(n)$**，$n$ = XML 文档字符数。SAX **单遍顺序扫描**（流式），每个字符/元素恰好被访问常数次 |
| **空间复杂度** | **$O(1)$**（不含输出）——**不构建文档树**，只有一个字符缓冲区。这是 SAX 相对 **DOM** 的核心优势 |
| **对照 DOM** | DOM 时间也是 $O(n)$，但**空间 $O(n)$**（整棵树驻留内存）；大文件（上百 MB）用 DOM 会 OOM，用 SAX 不会 |
| **代价** | SAX **无法回看、无法随机访问**（单向流），也**不能修改文档**；需要层级上下文时要自己维护栈 |

> [!info] 为什么适配器里选 SAX 而不是 DOM
> 因为目标是把 XML **读成扁平的 `Properties`**（`key → value`），**只需要一遍扫描累积 key 和 value**，不需要树结构。SAX 的 $O(1)$ 空间正好匹配这个需求。

---

## 三、`XMLPropertiesAdapter.java`（Adapter：核心）

```java
import java.util.*;
import java.io.*;
import org.xml.sax.*;
public class XMLPropertiesAdapter extends Properties {
	 private XMLParser xmlParser;
	 
	 public XMLPropertiesAdapter() {
		 super();
	 }
	 
	 public XMLPropertiesAdapter(Properties p) {
		 super(p);
	 }
	 
	 public synchronized void load(InputStream is) throws IOException {
		 try {
			 xmlParser = new XMLParser(is, this);
		 } catch(SAXException ex) {
			 throw new IOException(ex);
		 }
	 }
	 
	 public synchronized void load(File file) throws SAXException, IOException {
		 InputStream is = new BufferedInputStream(new FileInputStream(file));
		 try {
			 xmlParser = new XMLParser(is, this);
		 } catch(SAXException ex) {
			 ex.printStackTrace();
			 throw ex;
		 }
	 }
	 
	 public synchronized void save(OutputStream out, String comments) {
		 ;
	 }
	 
	 public synchronized void store(OutputStream out, String comments) throws IOException {
		 PrintWriter wout = new PrintWriter(out);
		 wout.println("<?xml version='1.0' ?>");
		 if (comments != null) {
			 wout.println("<!--"+comments+"-->");
		 }
		 
	 }
}
```

### 3.1 类职责与成员

| 成员 | 作用 |
|---|---|
| **`extends Properties`** | **适配器的关键**：让适配器**在类型上就是**客户期望的 `Properties`（继承 `Hashtable<Object,Object>`），从而能被传给任何接受 `Properties` 的既有代码 |
| `private XMLParser xmlParser` | **持有 Adaptee**（组合关系） |
| `XMLPropertiesAdapter()` | 空构造 → `super()` |
| `XMLPropertiesAdapter(Properties p)` | 用**已有 defaults** 构造 → `super(p)`（对应 JDK `Properties(Properties defaults)` 构造器，支持**默认值链**） |
| `load(InputStream)` | **重写** —— 把"读 `.properties` 文本"改成"**解析 XML**" |
| `load(File)` | **新增重载**（`Properties` **没有**这个方法）——打开文件流后复用上面的逻辑 |
| `save(OutputStream, String)` | **重写** JDK 里**已废弃**的 `save()`，但**方法体只有一个 `;`（空实现）** |
| `store(OutputStream, String)` | **重写** —— 写 XML 头 + 注释，**没写任何 property** |

### 3.2 `load(InputStream)` —— 适配动作的核心

三步：

1. `new XMLParser(is, this)` —— **把自己（`this`）作为回写目标传给 Adaptee**。注意传的是 `this`，类型是 `XMLPropertiesAdapter`，而 `XMLParser` 构造器形参是 `XMLPropertiesAdapter`，**恰好匹配**（在 `XMLParser` 内部再向上转型成 `Properties` 存起来）。
2. `XMLParser` 的构造器**立即解析**（`initParser`），SAX 事件回调把内容灌回来（**本例实际只打印，见 Bug 2**）。
3. `catch(SAXException ex) → throw new IOException(ex)` —— **把 Adaptee 的异常类型翻译成 Target 承诺的异常类型**。

> [!note] 这一行 `throw new IOException(ex)` 就是适配器模式的精髓
> `Properties.load(InputStream)` 的契约是 **`throws IOException`**，客户代码只会 `catch IOException`。
> 而 Adaptee（`XMLParser`）抛的是 **`SAXException`**——一个客户完全不认识、也不该认识的异常。
> 适配器的职责正是**把 Adaptee 的异常翻译成 Target 的异常**，让客户**察觉不到底层换了个解析器**。
> 对照看 `load(File)`：那里**直接抛出 `SAXException`**，不翻译——这是**设计不一致**，见下方 warning。

### 3.3 `load(File)` 与 `load(InputStream)` 的差异（对照表）

| 维度 | `load(InputStream)` | `load(File)` |
|---|---|---|
| 是否重写父类方法 | ✅ **是**（`Properties.load(InputStream)`） | ❌ **否** —— `Properties` **没有** `load(File)`，是**新增重载** |
| 流的来源 | 由调用方传入 | 自己 `new BufferedInputStream(new FileInputStream(file))` **包了缓冲** |
| 异常翻译 | `SAXException` → **`IOException`** | **直接抛 `SAXException`**（还先 `printStackTrace()`） |
| 声明抛出 | `IOException` | `SAXException, IOException` |
| 是否关闭流 | ❌ **没有 `close()`** | ❌ **没有 `close()`**（`FileInputStream` 泄漏） |

> [!warning] 三个设计问题
> 1. **异常翻译不一致**：`load(InputStream)` 把 `SAXException` 包成 `IOException`（对，符合父类契约）；`load(File)` **却把 `SAXException` 直接抛给客户**（错，泄漏了 Adaptee 的异常类型）。同一类里两种风格，**客户要写两套 catch**。
> 2. **`ex.printStackTrace()` 后又 `throw ex`** —— **既打印又抛出**，会导致同一错误在日志里出现两次，且把"是否打印"的决定权从客户手里抢走了。正确做法是**二选一**。
> 3. **`FileInputStream` 从不关闭** —— 两个 `load` 都没有 `try-finally` / `try-with-resources`，**文件句柄泄漏**。

### 3.4 `store()` 与 `save()` —— 残缺的"反向适配"

| 方法 | 现状 | 应该做 |
|---|---|---|
| `store(OutputStream, String)` | 只有 3 行：写 `<?xml version='1.0' ?>`、`<!--注释-->`。**没有任何 property 被写出去** | 遍历 `entrySet()`，把每个 key/value 写成 XML 元素；**还要 `flush()`**（`PrintWriter` 默认不自动刷，且未 `close`） |
| `save(OutputStream, String)` | **方法体只有一个 `;`** —— 完全空实现 | JDK 中 `save()` 已 `@Deprecated`，本应委托给 `store()` 或直接删掉 |

> [!warning] `save()` 重写的是**已废弃**方法，且**缩小了异常声明**
> JDK 的签名是 `public synchronized void save(OutputStream out, String comments) throws IOException`（已 `@Deprecated`）。
> 本例重写时**去掉了 `throws IOException`** —— 这**在 Java 里合法**（重写方法可以**缩小或去掉** throws），但后果是：**客户若按父类契约 `catch IOException`，编译器会说"该异常从未被抛出"**。
> 另外重写废弃方法**没有加 `@Deprecated` 注解**，编译器会警告。

> [!note] 结论：这是一个**单向、且只完成了一半**的适配器
> - **读方向（XML → Properties）**：接口适配**到位**（`load` 改写 + 异常翻译），但**数据流没打通**（Bug 2：内容没进 Properties）。
> - **写方向（Properties → XML）**：`store()` 只有骨架，`save()` 是空的 —— **完全没实现**。
> 所以严格说它目前是"**读方向的接口适配骨架**"。

---

## 四、适配器模式要点总结

### 4.1 本例属于哪种适配器？

| 分类 | 判据 | 本例 |
|---|---|---|
| **类适配器** | Adapter **继承** Adaptee（靠多重继承实现，Java 里只能适配一个类） | ❌ 不是。本例**没有继承** `XMLParser` |
| **对象适配器** | Adapter **持有** Adaptee 的**实例**（组合/委托） | ✅ **是**。字段 `private XMLParser xmlParser` |
| **（特殊）继承 Target** | Adapter **继承** Target | ✅ **也是**。因为 Target 是**具体类** `Properties`（不是接口），而客户代码依赖的是这个类 → **只能继承，没有别的选择** |

> [!note] 一句话概括本例结构
> **继承 Target（`Properties`）+ 组合 Adaptee（`XMLParser`）**。
> 这不是教科书的标准形态，而是由 **Target 是具体类** 这个约束逼出来的：
> - 若 Target 是**接口**（理想情况）→ 实现接口 + 组合 Adaptee = **标准对象适配器**，最灵活；
> - 若 Target 是**具体类**（如本例的 `Properties extends Hashtable`）→ 只能 `extends`，代价是**把适配器的类型钉死在 `Properties` 上**（不能再继承别的类，且继承了 `Hashtable` 的全部方法）。
> **启示**：设计库时把对外契约定义成**接口**，才能给别人留适配余地；定义成具体类会逼着适配器用继承。

### 4.2 适配器 vs 相近模式

| 对比 | 区别 |
|---|---|
| **适配器 vs 装饰模式** | 适配器**改变接口**（`load` 读的还是流，但语义变成解析 XML）；装饰**保持接口不变、增加职责**。适配器通常**只包一层**，装饰**可以层层嵌套** |
| **适配器 vs 外观模式** | 适配器**让一个已有接口匹配另一个接口**（1 对 1 转换）；外观**为一组复杂子系统提供一个简化的新接口**（多对 1 简化）。本例的 `XMLParser` 对 `XMLReader` 的封装**带一点外观的味道**（把 反射造实例 + 注册 handler + parse 三步合成一个构造器） |
| **适配器 vs 桥接模式** | 适配器是**事后补救**（两个已有接口不兼容，事后加一层）；桥接是**事前设计**（抽象与实现各自独立演化） |
| **适配器 vs 代理模式** | 代理**接口完全相同**，控制访问；适配器**接口不同**，做转换 |

> [!tip] 什么时候用适配器
> - **复用既有类，但它接口不合**（本例：Xerces 的 SAX 接口 vs `Properties` 接口）。
> - **想让客户代码不依赖某个具体实现**（本例：客户完全不知道 XML/Xerces 的存在）。
> - **统一多个类的接口**：多个 Adaptee 各有各的接口，用一个 Target 接口把它们都适配成一致（如 JDBC 驱动、SLF4J 桥接 log4j/jul）。
>
> **什么时候别用**
> - 能**直接改接口**时（自己维护的代码）→ 直接改比加一层清晰。
> - 接口差异**过大**（要适配几十个方法、语义都不对）→ 说明抽象选错了，加适配器只会变成"阻抗不匹配"的泥潭。
> - 需要**双向**且两侧都会频繁变动时 → 适配器会变成维护负担（本例 `store()` 残缺就是征兆）。

> [!info] JDK / 框架里的适配器实例（可与本例对照）
> - **`InputSource`**（本例注释亲自指出）：把 `InputStream` / `Reader` / `String uri` 适配成 SAX `parse()` 唯一接受的 `InputSource`。
> - **`InputStreamReader` / `OutputStreamWriter`**：把**字节流**适配成**字符流**（`Reader`/`Writer` 接口）。
> - **`Arrays.asList()`**：把**数组**适配成 **`List`** 接口。
> - **`Collections.enumeration(collection)` / `Collections.list(enumeration)`**：`Enumeration` ↔ `Collection` 互转。
> - **`javax.xml.bind.annotation.adapters.XmlAdapter`**：JAXB 里 XML 类型 ↔ Java 类型的双向适配器（**这才是完整的双向适配器，本例只做了一半**）。

---

## 复习检查清单

> [!question] 自测（合上源码能答出来才算过关）
> 1. 适配器模式解决什么问题？本例的 **Target / Adapter / Adaptee / Client** 分别是谁？
> 2. 为什么 `XMLPropertiesAdapter` 必须 **`extends Properties`** 而不是实现某接口？如果 `Properties` 是接口，写法会怎么变？
> 3. 本例属于**类适配器**还是**对象适配器**？判据是什么？
> 4. `load(InputStream)` 里 `throw new IOException(ex)` 这一行的**设计意义**是什么？它体现了适配器的哪项职责？
> 5. `load(File)` 和 `load(InputStream)` 有哪 **3 处不一致**？哪个更符合适配器原则？
> 6. `load(File)` 是不是对父类方法的重写？为什么？
> 7. **`Bug 1`**：`XMLParser` 里哪个方法名拼错了？会造成什么后果？为什么编译器不报错？
> 8. **`Bug 2`**：解析出来的内容最终去了哪里？`xmlprop` 字段被用了吗？后果是什么？
> 9. **`Bug 3`**：`initParser` 的 `catch(Exception)` 有哪 3 个问题？构造器声明的 `throws IOException` 合理吗？
> 10. **`Bug 4`**：`XMLParser.main()` 有哪 6 处语法/逻辑错误？作者的原意是什么？
> 11. `XMLParser` 为什么用**反射**（`Class.forName`）而不是 `new SAXParser()`？和 `MySAXapp` 的做法比有什么好处？
> 12. `gerParserClass()` 的懒加载是怎么实现的？`Class.newInstance()` 现在推荐怎么写？
> 13. SAX 的**装配顺序**是什么（4 步）？`setContentHandler` / `setErrorHandler` 分别在注册什么？
> 14. `characters(char[] ch, int start, int length)` 的两个经典陷阱是什么？为什么必须按 `start` / `length` 取？
> 15. `endDocument()` 在**解析出错时还会被调用吗**？（原文注释怎么说的）
> 16. 原文注释说"`InputSource` 是一个对 `FileReader` 的适配器"——它适配了哪几种输入？这说明了适配器的什么本质？
> 17. `MySAXapp` 注释里的 `-D` 启动命令写错了什么？正确写法是什么？
> 18. SAX 相对 DOM 的**时间和空间复杂度**各是多少？为什么本例选 SAX？
> 19. `store()` 目前写了什么？缺什么？`PrintWriter` 没 `flush()` 会怎样？
> 20. `save()` 重写的是 JDK 里什么状态的方法？去掉 `throws IOException` 在 Java 里合法吗？会有什么副作用？
> 21. 两个 `load` 方法都**没有关闭流**，会造成什么问题？
> 22. 源码里出现了哪几处**拼写错误**（`statrElement` / `gerParserClass` / `adpeter` / `intantiate` / `Elment`）？它们分别属于"编译报错"还是"静默失效"？
> 23. 适配器模式和 **装饰模式** / **外观模式** / **代理模式** 的区别各是什么？
> 24. 举出 **3 个 JDK 自带的适配器**例子。

## 相关笔记

- [[设计模式]]
- **适配器模式**
- **装饰模式**
- **外观模式**
- **代理模式**
- **桥接模式**
- [[JavaIO]]
- **SAX**
- **DOM**
- [[10-装饰模式]]
- [[9-合成模式]]
