---
title: "XMLParser.java"
source: "15e2ea1059602b84.txt"
author: ""
tags:
  - Java
  - XML
  - SAX
  - 解析器
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 2220
---

# XMLParser.java

> [!abstract] 主线
> 一个基于 **SAX 2.0** 的 [[XML]] 解析器示例：继承 `DefaultHandler` 作为回调处理器，用反射实例化 Xerces 的 `org.apache.xerces.parsers.SAXParser` 作为 `XMLReader`，在**构造器里**就完成整个文档的解析并 `System.out` 打印元素名、属性与文本。复习价值在于三块：① SAX 的事件模型与 4 个核心回调；② `XMLReader + InputSource + ContentHandler` 的装配顺序；③ 源码中**大量真实存在的拼写错误与编译错误**（`statrElement`、`gerParserClass`、`new adpeter()`），正好用来检验「回调方法签名必须精确匹配才会被触发」。

> [!tip] 定位
> 语料 2220 字符，是短小但坑很多的课堂示例。复习目标：① 能说出 SAX 与 DOM 的区别；② 能排出解析器的装配顺序；③ 能指出本类至少 5 处错误；④ 能解释 `characters()` 为什么会被多次调用。

---

## 1. 这个类是干什么的

| 维度 | 内容 |
|---|---|
| 继承 | `extends org.xml.sax.helpers.DefaultHandler` —— **自身就是**事件处理器 |
| 解析器产品 | `PARSE_PRODUCT = "org.apache.xerces.parsers.SAXParser"`（**Xerces** 实现） |
| 解析方式 | SAX（Simple API for XML）：**事件驱动、流式、边读边回调**，不构建整棵树 |
| 输出 | 把每个元素的 `uri/localName/qName`、所有属性名值、以及文本内容打到标准输出 |
| 典型用途 | 打印/抽取型场景；配合 `XMLPropertiesAdapter` 把 XML 灌进 `Properties`（该适配器源码**未在语料中给出**，见 §5） |

> [!note] 核心考点：SAX vs DOM
> | 维度 | SAX | DOM |
> |---|---|---|
> | 模型 | 事件流（push） | 内存树（随机访问） |
> | 内存 | O(1)，与文档大小无关 | O(n)，整棵树入堆 |
> | 能否回头 | ❌ 单向，只能解析一次 | ✅ 可反复遍历、可 XPath |
> | 能否修改/回写 | ❌ | ✅ |
> | 适合 | 大文件、只读抽取、流式校验 | 小文件、需要反复查询/修改 |

---

## 2. 关键字段与方法逐行解读

### 2.1 字段

```java
public static final String PARSE_PRODUCT = "org.apache.xerces.parsers.SAXParser"; // 解析器实现类全名
private Class parser_class;      // 缓存 Class 对象，避免重复 Class.forName（后者较贵且需同步）
private XMLReader parser;        // SAX 2.0 的解析器抽象（替代 SAX1 的 Parser 接口）
private Properties xmlprop;      // 解析产物容器（详见 §5 的类型问题）
```

### 2.2 构造器 → 立即解析

```java
public XMLParser(InputStream is, XMLPropertiesAdapter xmlprop) throws IOException, SAXException {
    this.xmlprop = xmlprop;
    initParser(is);              // ⚠ 构造器里就干完了全部解析工作
}
```

> [!warning] 设计问题
> 在构造器中执行 I/O 和完整解析是**反模式**：对象尚未构造完成就产生副作用，异常难以定位，也无法复用同一个实例解析多个文档。更合理的是 `new XMLParser(...)` 之后显式调用 `parse(is)`。

### 2.3 `initParser`：装配 + 解析三步走

```java
private void initParser(InputStream is) throws SAXException {
    try {
        parser = getParser();                 // ① 造解析器
        parser.setContentHandler(this);        // ② 注册回调（this 就是 DefaultHandler 子类）
        parser.parse(new InputSource(is));     // ③ 开始解析，同步阻塞直到文档结束
    } catch(Exception ex) {
        throw new SAXException("can't create parser");  // ⚠ 一切异常都变成同一句话
    }
}
```

| 步骤 | API | 说明 |
|---|---|---|
| ① | `getParser()` → `XMLReader` | 反射 new 出 Xerces 的 SAXParser |
| ② | `XMLReader.setContentHandler(ContentHandler)` | 必须**在 parse 之前**注册，否则回调不会触发 |
| ③ | `XMLReader.parse(InputSource)` | `InputSource` 包装 `InputStream`；也可直接传 systemId 字符串（URI） |

> [!warning] 异常处理的两个毛病
> 1. `catch(Exception)` 一刀切，把 `IOException`、`SAXParseException`、`ClassNotFoundException` 全部压成一句 `"can't create parser"`，**没有把 `ex` 作为 cause 传入**，也无法知道出错行号。
> 2. 方法签名声明 `throws SAXException` 但构造器还声明了 `IOException` —— 实际上 `IOException` **永远不会被抛出**（已被 catch 吞掉），声明形同虚设。

### 2.4 `getParser` / `gerParserClass`：反射 + 缓存

```java
private XMLReader getParser() {
    try {
        return (XMLReader) gerParserClass().newInstance();   // 反射实例化
    } catch(Exception ex) {
        throw new RuntimeException("Unable to intantiate : " + PARSE_PRODUCT);  // 原文拼写 intantiate
    }
}

private Class gerParserClass() throws ClassNotFoundException {
    if (parser_class == null)                 // 懒加载 + 缓存
        parser_class = Class.forName(PARSE_PRODUCT);
    return parser_class;
}
```

> [!note] 考点
> - `Class.forName` 需要**无参公共构造器**；`newInstance()` 在 JDK 9+ 已废弃，推荐 `getDeclaredConstructor().newInstance()`。
> - 缓存 `Class` 对象是合理的，但**未做线程安全处理**（多线程并发构造 `XMLParser` 时可能重复赋值；此处无害，因为 `Class.forName` 幂等）。
> - 硬编码产品类名换来了「可切换解析器实现」，但今天的正确做法是 **JAXP 工厂**：`SAXParserFactory.newInstance().newSAXParser()`，通过系统属性/jar 服务发现选择实现，不必写死 `org.apache.xerces...`（JDK 自带 Xerces 衍生实现后，连 Xerces 依赖都不需要）。

### 2.5 三个回调方法

```java
// ⚠ 原文方法名拼错：statrElement → startElement
public void statrElement(String uri, String localName, String qName, Attributes atts) throws SAXException {
    System.out.println("uri: " + uri + " localName: " + localName + " qName: " + qName);
    if (atts != null) {
        int attsLen = atts.getLength();
        for (int i = 0; i < attsLen; i++) {
            System.out.println("attName: " + atts.getQName(i) + " attValue: " + atts.getValue(i));
        }
    }
    System.out.println("startElment function end");
}

public void endElement(String uri, String localName, String qName) throws SAXException {
    System.out.println("endElement function end");   // 正确的回调名，会被触发
}

public void characters(char[] ch, int start, int length) throws SAXException {
    for (int i = start; i < start + length; i++)
        System.out.print(ch[i]);
    System.out.println();
}
```

| 回调 | 触发时机 | 关键参数 |
|---|---|---|
| `startDocument` / `endDocument` | 文档开始/结束（本类未覆写） | — |
| `startElement` | 遇到**开始标签** | `uri`（命名空间）、`localName`（本地名）、`qName`（带前缀的限定名）、`atts`（属性集） |
| `characters` | 遇到**文本节点** | `ch` 是**可复用缓冲区**，`start`/`length` 给出有效区间 |
| `endElement` | 遇到**结束标签** | 同前三项，无 `Attributes` |

> [!warning] 三参数命名空间的坑
> 未开启命名空间特性时，`uri` 常为空串、`localName` 常为空串，**只有 `qName` 有值**；开启 `http://xml.org/sax/features/namespaces` 后才 `uri + localName` 有效。**不要假设 `localName` 一定有值**，稳妥写法是 `qName` 为空时回退到 `localName`。

> [!warning] `characters()` 的最大陷阱
> SAX **不保证**一次把标签内全部文本交给你：遇到实体引用、缓冲区边界、大文本时会**分多次回调**。正确做法是**累加**到 `StringBuilder`，在 `endElement` 里再统一处理；本类每次都直接 `println`，长文本会被切成多行输出。

---

## 3. SAX 事件流示意

```
<person id="1">Tom</person>
```

| 顺序 | 事件 | `uri` | `localName` | `qName` | 其他 |
|---|---|---|---|---|---|
| 1 | `startDocument` | — | — | — | — |
| 2 | `startElement` | `""` | `""` | `person` | `atts: id=1` |
| 3 | `characters` | — | — | — | `ch[start..start+3] = "Tom"` |
| 4 | `endElement` | `""` | `""` | `person` | — |
| 5 | `endDocument` | — | — | — | — |

> [!note] 白空格也是文本
> 若 XML 带缩进换行，标签之间的 `\n  ` 也会触发 `characters()`，这是「为什么会多打印空行」的原因。

---

## 4. 源码中的错误清单（如实标注，不替原文圆过去）

> [!warning] 编译期错误
> 1. **`statrElement`** —— 应为 `startElement`。**后果最严重**：拼写错的方法只是个普通方法，不会被 `DefaultHandler` 覆盖，**元素开始事件完全收不到回调**（`endElement` 却正常）。这是「覆写父类方法」类错误的经典案例，建议加 `@Override` 让编译器把关。
> 2. **`gerParserClass`** —— 应为 `getParserClass`（仅命名不规范，因调用处一致故仍可编译）。
> 3. `main` 中 **`new adpeter()`** —— `adpeter` 类型**未定义**（疑为 `adapter` 的拼写错误），且 **`XMLParser` 构造器需要两个参数**，这里只传了一个 → 编译失败。
> 4. `main` 中 `new FileInputStream("")` —— 空字符串路径必然抛 `FileNotFoundException`（且构造器未声明/未处理）。
> 5. `main` 声明未抛出 `IOException`/`SAXException` 却调用了会抛异常的构造器 → 编译失败。
> 6. `main` 里的局部变量 `parser` **遮蔽**了同名字段，且 `is` 构造后从未使用。

> [!warning] 运行期/设计问题
> 7. `InputStream is` **从未关闭** —— 无 `try-finally`，也无 try-with-resources，存在**文件句柄泄漏**。
> 8. `xmlprop` 字段声明为 `java.util.Properties`，却接收 `XMLPropertiesAdapter` 类型参数 —— 只有当 `XMLPropertiesAdapter extends Properties` 时才成立（该类源码**未包含在语料中**，无法确认，如实标注）。
> 9. `catch(Exception)` 吞掉具体异常且**不带 cause**。
> 10. `xmlprop` 被赋值后**从未被使用** —— 解析结果没有真正写回属性容器，本类目前只是 `System.out` 打印器。

---

## 5. 与同类实现对比

| 实现 | 装配方式 | 优点 | 缺点 |
|---|---|---|---|
| 本类（SAX + 反射固定 Xerces 类） | `Class.forName(...).newInstance()` | 直观展示 SAX 2.0 三件套 | 硬编码实现类名、异常吞掉、资源不关 |
| **JAXP 标准写法（推荐）** | `SAXParserFactory.newInstance()` → `newSAXParser()` → `parse(is, handler)` | 实现可插拔、无需第三方依赖、可开启命名空间/校验特性 | 多一层工厂 |
| DOM（`DocumentBuilder`） | 一次性建树 | 可随机访问、可回写 | 大文件内存爆炸 |
| StAX（`XMLStreamReader`，JDK 6+） | 拉模式（pull），`while(reader.hasNext())` | 由调用方控制节奏，代码比 SAX 的回调式更好读 | 仍是一次性流式 |
| JAXB / Jackson XML | 注解绑定 POJO | 零解析代码 | 需要 schema/注解，灵活性低 |

> [!note] 迁移建议
> 把 `getParser()` 换成 `SAXParserFactory.newInstance().newSAXParser().getXMLReader()`，即可删除 `PARSE_PRODUCT` 常量与反射代码，同时消除 `ClassNotFoundException`。

---

## 复习检查清单

> [!question] 自测（合上源码能答出来才算过关）
> 1. SAX 与 DOM 在内存占用和访问方式上的根本区别是什么？
> 2. `XMLReader` 的装配顺序（三步）是什么？漏掉 `setContentHandler` 会怎样？
> 3. `startElement` 的四个参数分别是什么？未开启命名空间时哪个可能为空？
> 4. `characters(char[], int, int)` 为什么可能被多次调用？正确写法是什么？
> 5. 缩进换行为什么会额外触发 `characters`？如何过滤？
> 6. 本类 `statrElement` 拼错会导致什么后果？如何避免这类错误？
> 7. `Class.forName(...).newInstance()` 有什么限制？JDK 9+ 推荐写法？
> 8. 构造器里执行完整解析有什么问题？
> 9. 本类有哪些资源泄漏与异常处理问题？
> 10. 用 JAXP 工厂替代硬编码 Xerces 类名的好处是什么？
> 11. `main` 方法里至少有几处编译错误？
> 12. StAX 与 SAX 的控制流差别是什么？

## 相关笔记

- [[XML]]
- **SAX**
- **DOM**
- **DefaultHandler**
- **XMLReader**
- **反射**
- **Xerces**
- [[JavaIO]]
- **异常处理**
- [[配置文件]]
