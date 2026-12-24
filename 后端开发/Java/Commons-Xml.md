---
title: "Commons XML 实战手册（Digester / Betwixt，6.2 - 6.9）"
source: "ca9e5653fd4ca379.txt"
author: ""
tags:
  - 后端开发
  - Java
  - XML
  - Commons-Digester
  - Betwixt
  - Apache Commons
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 19235
---

# Commons XML 实战手册（Digester / Betwixt，6.2 - 6.9）

> [!abstract] 全文主线
> 一份 **Apache Commons XML 家族（**Commons-Digester** 1.5 + Commons Betwixt）的问题-解决方案实操手册**，编号 **6.2 ~ 6.9**，每节都是「问题 → 解决 → 完整 XML/Java 代码 → 讨论」。
> 两条主线：
> 1. **XML → 对象**：用 **Digester**（SAX 封装、规则驱动、栈驱动）把 XML 映射成 JavaBean；进阶包括**命名空间**、**自定义 Rule 做 XML 命令语言**、**变量替换**。
> 2. **对象 ↔ XML**：用 **Betwixt** 的 **`BeanWriter`** 把 Bean 写成 XML、**`BeanReader`** 把 XML 读成 Bean，并用 **`.betwixt` 文件 + `XMLIntrospector`** 定制布局。
>
> 一句话总纲：**Digester 用「pattern（匹配路径）+ Rule（动作）+ Stack（对象栈）」三件套，把 SAX 事件流翻译成对象组装动作；Betwixt 用「内省 + `.betwixt` 描述文件」在 Bean 与 XML 之间双向映射，且 `BeanReader` 本身就是 Digester 的扩展。**

> [!note] 依赖与定位（原文开头三条）
> 1. **依赖 `Commons-beanutils`、`Commons-collections`、`Commons-logging`**。
> 2. **Commons-Digester 是 **SAX** parser 的封装 —— 其中的功能都可以由 SAX parser 独立实现**（即 Digester 不提供 SAX 做不到的事，只是大幅简化）。
> 3. **使用 Commons-Digester 1.5**。

> [!warning] 语料缺失与原文笔误（照实标注）
> - 本文档只覆盖 **6.2 ~ 6.9**；**6.1 缺失**；编号序列中 **6.6 缺失**（从 6.5 直接到 6.7），**原文未给出 6.1 / 6.6 的标题与内容**，不补写。
> - 原文把 **Digester** 多次写成 **`Disgester`**（6.2 规则说明 ①②③），属笔误。
> - 类名 **VariableSubstituor / VariableSubstituorTest** 与正文的 **`VariableSubstitutor`** 不一致（6.5）；**`Common Betwixt`** 应为 **`Commons Betwixt`**（6.7）。
> - 6.5 示例代码 `System.out.println("Email To: " + email.getTo())` **缺少结尾分号**（原文如此）。
> - **6.8 存在原文自相矛盾**：② 的配置只把 `protagonist` 提为属性，未改元素名，但②的输出里已经出现了 `<bio>`（`<bio>` 是 ③ 才引入的改动）。详见 6.8 的 warning，不替它圆过去。
> - 6.9 的问题标题写作「需要将**将** XML 转换成 Bean」（重复"将"），照实保留语义。

---

## 正文

### 6.2 将 XML 转换为对象

> [!tip] 本节定位
> Digester 的**核心范式**课：pattern 怎么匹配、四种 Rule 各干什么、栈怎么组装对象。

**问题**：需要将 XML 转换为对象而**不直接使用 **DOM** 或 **SAX** 的 API**。
**解决**：使用 **Digester**，它允许对 XML 进行转换；**它使用一定的规则（用 XML 定义或代码直接定义），当 Digester 遇到 XML 元素时会按照这些规则解析元素，并转换为对象**。

#### 6.2.1 待解析 XML（play.xml）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<plays>
    <play genre="tragedy" year="1603" language="english">
        <name>Hamlet</name>
        <author>William Shakespeare</author>
        <summary>
            Prince of Denmark freaks out, talks to ghost, gets into a
            crazy nihilistic funk, and dies in a duel.
        </summary>
        <characters>
            <character protagonist="false">
                <name>Claudius</name>
                <description>King of Denmark</description>
            </character>
            <character protagonist="true">
                <name>Hamlet</name>
                <descr>
                    Son to the late, and nephew of the present king
                </descr>
            </character>
            <character protagonist="false">
                <name>Horatio</name>
                <descr>
                    friend to Hamlet
                </descr>
            </character>
        </characters>
    </play>
</plays>
```

> [!warning] 注意 XML 中的不一致（照实标注）
> 第一个 `character` 用的是 **`<description>`**，后两个用的是 **`<descr>`**。而规则文件里统一写的是 `pattern="descr"`（`propertyname="description"`）⇒ **第一个 character 的 description 不会被填充**。这是示例数据的不一致，实际项目要保证元素名统一。

#### 6.2.2 规则 XML（play-rules.xml）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<digester-rules>
    <!-- 表示当遇到 element 符合 plays/play 这样的形式，执行下面的操作 -->
    <pattern value="plays/play">
        <!-- 创建一个 sjw.demo.digester.Play 对象 -->
        <object-create-rule classname="sjw.demo.digester.Play" />
        <!-- 调用 add 方法将它放入 Stack 中 -->
        <set-next-rule methodname="add" paramtype="java.lang.Object" />
        <set-properties-rule />
        <bean-property-setter-rule pattern="name" />
        <bean-property-setter-rule pattern="summary" />
        <bean-property-setter-rule pattern="author" />
        <!-- Nested Pattern for Characters -->
        <pattern value="characters/character">
            <object-create-rule classname="sjw.demo.digester.Character" />
            <!-- 调用 addCharacter 方法(Play 对象中提供)将它放入 Stack 中 -->
            <set-next-rule methodname="addCharacter" paramtype="sjw.demo.digester.Character" />
            <set-properties-rule />
            <bean-property-setter-rule pattern="name" />
            <bean-property-setter-rule pattern="descr" propertyname="description" />
        </pattern>
    </pattern>
</digester-rules>
```

> [!note] pattern 的本质
> **pattern 就是联系 xml 的 rule（pattern）。** 原例：

| XML 元素 | pattern |
|---|---|
| `<datasources>` | `datasources` |
| `<datasource>` | `datasources/datasource` |
| `<name/>` | `datasources/datasource/name` |
| `<driver/>` | `datasources/datasource/driver` |

⇒ pattern 就是**从根开始的层级路径**，多个同名元素共用同一个 pattern（Digester 每遇到一次就执行一次规则）。

#### 6.2.3 四种核心 Rule 的语义（讨论部分，必背）

| # | Rule | 语义 |
|---|---|---|
| ① | **`set-next-rule`** | **Digester 使用一个栈（Stack）关联对象。`set-next-rule` 表示 Digester 关联 Stack 中的 top 元素和下一个进入 Stack 的 top 元素时使用的方法。** 如 `<set-next-rule methodname="add" paramtype="java.lang.Object" />` 使用 `add` 方法 |
| ② | **对象创建与入栈** | **在 XML 解析前，一个 `List` 被压入栈。每次 Digester 遇到一个 `play` 元素就会创建一个 `Play` 对象：首先将其放入栈顶，其次将其通过 `add` 方法加入栈顶元素的下一个元素（即 `List`）中** |
| ③ | **嵌套对象** | **当遇到 `characters/character`，会首先创建一个 `Character` 对象，将其压入栈中，并且已经在栈顶的对象 `Play` 会调用它的 `addCharacter()` 方法** |
| ④ | **`set-properties-rule`** | **针对元素的属性**：如 `<play genre="tragedy" year="1603" language="english">` 中的三个属性，**分别调用它们的 setter 方法** |
| ⑤ | **`bean-property-setter-rule`** | **针对元素的子元素**：`<play...><name>Hamlet</name></play>` 中的 `name` 元素，**调用它的 setter 方法** |

> [!note] 核心考点：栈（Stack）的运作过程（配合上面的例子完整走一遍）
> 1. `digester.push(plays)` ⇒ **栈底是 `List plays`**。
> 2. 遇到 `plays/play` ⇒ **`ObjectCreateRule` 创建 `Play`** 并**压栈**（栈顶 = Play，栈中下一个 = List）⇒ `SetNextRule("add")` 在元素结束时调用 **`List.add(play)`**。
> 3. 遇到 `plays/play/name` 等子元素 ⇒ **`BeanPropertySetterRule` 调 `play.setName(...)`**。
> 4. 遇到 `characters/character` ⇒ **创建 `Character` 压栈** ⇒ `SetNextRule("addCharacter")` 调 **`play.addCharacter(character)`**，随后 `Character` 出栈。
> 5. `play` 元素结束 ⇒ `Play` 出栈，栈回到 `List`。
>
> 一句话：**`object-create-rule` 压栈、`set-next-rule` 把栈顶元素挂到下一个元素上、`set-properties-rule` 处理属性、`bean-property-setter-rule` 处理子元素文本。**

#### 6.2.4 模型对象

```java
public class Play {
    private String genre;
    private String year;
    private String language;
    private String name;
    private String author;
    private String summary;
    private List characters = new ArrayList();

    public void addCharacter(Character character) {
        characters.add(character);
    }
    // ...getter / setter
}

public class Character {
    private String name;
    private String description;
    private boolean protagonist;
    // ...getter / setter
}
```

> [!warning] 易错点
> `Character` 这个类**与 `java.lang.Character` 同名**！示例包是 `sjw.demo.digester.Character`，**在规则文件里必须写完全限定名**（示例已写 `classname="sjw.demo.digester.Character"`）；在 Java 代码里引用时也会与 JDK 的 `Character` 冲突，**强烈建议实际项目改名**。

#### 6.2.5 客户端调用（XML 定义规则）

```java
List plays = new ArrayList();
URL rules = Xml2Objects.class.getResource("play-rules.xml");
Digester digester = DigesterLoader.createDigester(rules);
digester.push(plays);
InputStream is = Xml2Objects.class.getResourceAsStream("play.xml");
try {
    Object root = digester.parse(is);
} catch (IOException e) {
    e.printStackTrace();
} catch (SAXException e) {
    e.printStackTrace();
}
Play hamlet = (Play) plays.get(0);
List characters = (List) hamlet.getCharacters();
```

**要点**

- 用 **`DigesterLoader.createDigester(rules)`** 从规则 XML 创建 Digester。
- **`digester.push(plays)`** —— 把承载结果的 `List` 压入栈底。
- **`digester.parse(is)`** 抛两个受检异常：**`IOException`** 与 **`SAXException`**。
- 结果从**自己压入的 `plays` 里取**（`Object root` 是栈顶返回对象，示例并未使用）。

#### 6.2.6 用代码定义规则（讨论②）

> **Digester 就是定义一些规则，当解析 XML 时符合规则，就会执行一些动作（rules）。**
> **使用代码定义规则，这种方式没有使用 XML 定义规则更容易维护。**

```java
Digester digester = new Digester();
Rules rules = digester.getRules();
rules.add("plays/play", new ObjectCreateRule("sjw.demo.digester.Play"));
rules.add("plays/play", new SetNextRule("add", "java.lang.Object"));
rules.add("plays/play", new SetPropertiesRule());
rules.add("plays/play/name", new BeanPropertySetterRule("name"));
rules.add("plays/play/summary", new BeanPropertySetterRule("summary"));
rules.add("plays/play/author", new BeanPropertySetterRule("author"));
rules.add("plays/play/characters/character", new ObjectCreateRule("sjw.demo.digester.Character"));
rules.add("plays/play/characters/character", new SetNextRule("addCharacter", "sjw.demo.digester.Character"));
rules.add("plays/play/characters/character", new SetPropertiesRule());
rules.add("plays/play/characters/character/name", new BeanPropertySetterRule("name"));
rules.add("plays/play/characters/character/description", new BeanPropertySetterRule("description"));

List plays = new ArrayList();
digester.push(plays);
InputStream is = Xml2Objects.class.getResourceAsStream("play.xml");
try {
    Object root = digester.parse(is);
} catch (IOException e) {
    e.printStackTrace();
} catch (SAXException e) {
    e.printStackTrace();
}
Play hamlet = (Play) plays.get(0);
System.out.println(hamlet);
List characters = (List) hamlet.getCharacters();
System.out.println(characters);
```

**XML 规则 ↔ 代码规则对照表（核心考点）**

| XML 规则元素 | 代码 Rule 类 |
|---|---|
| `<object-create-rule classname="..."/>` | **`ObjectCreateRule(String className)`** |
| `<set-next-rule methodname="..." paramtype="..."/>` | **`SetNextRule(String methodName, String paramType)`** |
| `<set-properties-rule />` | **`SetPropertiesRule()`** |
| `<bean-property-setter-rule pattern="xxx"/>` | **`BeanPropertySetterRule(String propertyName)`** |
| `<pattern value="...">`（嵌套） | `rules.add("父pattern/子pattern", rule)` —— **代码里要写完整路径** |

> [!warning] 易错点
> - **XML 规则用嵌套 `<pattern>` 表达层级**（内层 pattern 是相对路径）；**代码规则必须写从根起的完整路径**（如 `plays/play/characters/character/name`）。两种写法形式不同，别混。
> - 代码方式里最后一条用的是 **`character/description`**，而 XML 规则用的是 **`descr` + `propertyname="description"`** —— 两者**对不上**（见 6.2.1 的 warning），实际项目要统一。

---

### 6.3 可以使用命名空间的解析方式

> [!tip] 本节定位
> 多命名空间 XML 的解析：**`setNamespaceAware(true)` + 每个命名空间一个 `RuleSet`**，pattern 用 **`*/元素名`** 前缀通配。

**问题**：需要解析一个**有多个命名空间的 XML**。
**解决**：使用 **`digester.setNamespaceAware(true)`**，并且**提供两个 `RuleSet` 去解析每一个命名空间中的元素**。

#### 6.3.1 含两个命名空间的 XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<pages xmlns="http://discursive.com/page" xmlns:person="http://discursive.com/person">
    <page type="standard">
        <person:person firstName="Al" lastName="Gore">
            <person:role>Co-author</person:role>
        </person:person>
        <person:person firstName="George" lastName="Bush">
            <person:role>Co-author</person:role>
        </person:person>
    </page>
</pages>
```

| 命名空间前缀 | URI |
|---|---|
| **默认（无前缀）** | `http://discursive.com/page` |
| **`person:`** | `http://discursive.com/person` |

#### 6.3.2 定义 RuleSet（代码方式）

```java
class PersonRuleSet extends RuleSetBase {
    public PersonRuleSet() {
        this.namespaceURI = "http://discursive.com/person";
    }

    public void addRuleInstances(Digester digester) {
        digester.addObjectCreate("*/person", Person.class);
        digester.addSetNext("*/person", "addPerson");
        digester.addSetProperties("*/person");
        digester.addBeanPropertySetter("*/person/role", "role");
    }
}

class PageRuleSet extends RuleSetBase {
    public PageRuleSet() {
        this.namespaceURI = "http://discursive.com/page";
    }

    public void addRuleInstances(Digester digester) {
        digester.addObjectCreate("*/page", Page.class);
        digester.addSetNext("*/page", "addPage");
        digester.addSetProperties("*/page");
        digester.addBeanPropertySetter("*/page/summary", "summary");
    }
}
```

#### 6.3.3 JavaBean

```java
public class Pages {
    private List<Page> pages = new ArrayList<Page>();
    public void addPage(Page page) { pages.add(page); }
    // ...
}
public class Page {
    private String type;
    private String summary;
    private List<Person> list = new ArrayList<Person>();
    public void addPerson(Person p) { list.add(p); }
    // ..
}
public class Person {
    private String role;
    private String firstName;
    private String lastName;
    // ...
}
```

#### 6.3.4 客户端调用（代码方式）

```java
Pages pages = new Pages();
Digester digester = new Digester();
digester.setNamespaceAware(true);
digester.addRuleSet(new PageRuleSet());
digester.addRuleSet(new PersonRuleSet());
digester.push(pages);
InputStream input = ParsingNamespaceTest.class.getResourceAsStream("pageWithNamespace.xml");
digester.parse(input);
System.out.println(pages.getPages().get(0));
```

**讨论要点**

| # | 要点 |
|---|---|
| ① | **通过继承 `RuleSetBase`，创建 Page 和 Person 的 RuleSet，每个 RuleSet 中的 `addRuleInstances(Digester d)` 将规则加入到 Digester** |
| ② | **当继承 `RuleSetBase` 时，在构造函数中将命名空间设置为该 Rule 的命名空间**（`this.namespaceURI = "http://discursive.com/person";`）—— **这告诉 Digester 将这个 RuleSet 中定义的规则应用到这个命名空间** |

> [!note] 关键结论：`*/person` 的通配含义
> 开启 namespace-aware 后，pattern 里写 **`*/person`** —— `*` 通配任意前缀路径，这样**不管 `person` 元素嵌在哪一层**（本例中嵌在 `page` 里）都能匹配。

#### 6.3.5 用 XML 定义规则（讨论③）

```java
Pages pages = new Pages();
Digester digester = new Digester();
digester.setNamespaceAware(true);

// Add page namespace
digester.setRuleNamespaceURI("http://discursive.com/page");
URL pageRules = getClass().getResource("./page-rules.xml");
digester.addRuleSet(new FromXmlRuleSet(pageRules));

// Add person namespace
digester.setRuleNamespaceURI("http://discursive.com/person");
URL personRules = getClass().getResource("./person-rules.xml");
digester.addRuleSet(new FromXmlRuleSet(personRules));

digester.push(pages);
InputStream input = getClass().getResourceAsStream("./content.xml");
digester.parse(input);
```

| # | 要点 |
|---|---|
| **a** | **使用 `FromXmlRuleSet` 代替自定义的 RuleSet** |
| **b** | **Digester 调用 `setRuleNamespaceURI` 将 rule 关联到指定命名空间，而不是在 `FromXmlRuleSet` 的对象上指定** —— **因为 `namespaceURI` 是一个 `protected` 域** |

> [!warning] 易错点
> `RuleSetBase.namespaceURI` 是 **`protected`**，外部无法直接设置 ⇒ **XML 规则方式必须走 `digester.setRuleNamespaceURI(...)`**，并且**每加一个命名空间的规则前都要先设置一次 URI**。

---

### 6.4 创建一个简单的 XML 命令语言

> [!tip] 本节定位
> 把 XML 当**脚本语言**用：自定义 `Rule` 子类，在解析过程中**执行动作**（改文本、发邮件）。核心是 `Rule` 的四个生命周期方法。

**问题**：需要**捕获 XML 文档中的命令**，创建一个框架去执行它们。
**解决**：**定制 `Rule` 的实现类，并创建一个 `RuleSet` 让 Digester 作为命令执行这些被解析的特殊元素。**

#### 6.4.1 XML 定义（encrypt.xml）

```xml
<?xml version="1.0"?>
<operations xmlns="http://discursive.com/textmanip">
  <email to="tobrien@discursive.com"
         from="root@discursive.com">
    <replace search="o" replace="q"/>
    <replace search="d" replace="z"/>
    <lower/>
    <reverse/>
  </email>
</operations>
```

> [!warning] 原文示例的不一致（照实标注）
> XML 里出现了 **`<reverse/>`** 元素，但下面的 Rule 定义与调用代码**只注册了 `email`、`lower`、`replace` 三条规则，没有 `reverse` 的 Rule** ⇒ `<reverse/>` 不会被执行（输出也确实没有反转效果）。

#### 6.4.2 自定义 Rule

```java
class LowerRule extends Rule {
    public LowerRule() { super(); }
    public void body(String namespace, String name, String text) throws Exception {
        Message message = (Message) this.digester.getRoot();
        String lower = StringUtils.lowerCase(message.getText());
        message.setText(lower);
    }
}

class ReplaceRule extends Rule {
    public ReplaceRule() { super(); }

    public void begin(Attributes attributes) throws Exception {
        Message message = (Message) this.digester.getRoot();
        String repl = attributes.getValue("search");
        String with = attributes.getValue("replace");
        String text = message.getText();
        String translated = StringUtils.replace(text, repl, with);
        message.setText(translated);
    }
}

class EmailRule extends Rule {
    private String to;
    private String from;

    public EmailRule() { super(); }

    public void begin(Attributes attributes) throws Exception {
        to = attributes.getValue("to");
        from = attributes.getValue("from");
    }

    public void end() throws Exception {
        Message message = (Message) this.digester.getRoot();
        System.out.println("SMTP MOCK TO:" + to);
        System.out.println("SMTP MOCK SEND:" + message);
        System.out.println("SMTP MOCK FROM:" + from);
    }
}
```

#### 6.4.3 调用与输出

```java
Message message = new Message();
message.setText("Hello World!");
InputStream encrypt = XmlCommand.class.getResourceAsStream("encrypt.xml");
Digester digester = new Digester();
digester.addRule("*/email", new EmailRule());
digester.addRule("*/lower", new LowerRule());
digester.addRule("*/replace", new ReplaceRule());
digester.push(message);
digester.parse(encrypt);
System.out.println("Resulting Message: " + message.getText());
```

**输出**

```
SMTP MOCK TO:tobrien@discursive.com
SMTP MOCK SEND:sjw.demo.digester.Message@42552c
SMTP MOCK FROM:root@discursive.com
Resulting Message: hellq wqrlz!
```

> [!note] 输出推演（验证理解）
> 初始文本 `Hello World!`
> 1. `<replace search="o" replace="q"/>` ⇒ `Hellq Wqrld!`
> 2. `<replace search="d" replace="z"/>` ⇒ `Hellq Wqrlz!`
> 3. `<lower/>` ⇒ **`hellq wqrlz!`** ✓
>
> **顺序即 XML 中元素的出现顺序** —— 这正是「XML 作为命令语言」的关键：**命令按文档顺序执行**。
> 输出中 `SMTP MOCK SEND:` 打印的是 `Message` 对象的 `toString()`（**`sjw.demo.digester.Message@42552c`**），说明 `Message` **没有重写 `toString()`**。

#### 6.4.4 Rule 的四个生命周期方法（讨论③，必背）

> **定制的 `Rule` 对象有 `begin()`、`body()`、`end()` 和 `finish()` 方法可以覆盖，用于不同阶段对元素的解析：**

| 方法 | 何时用 |
|---|---|
| **a. `begin(Attributes)`** | **当需要访问元素属性时，使用 `begin()` 方法** |
| **b. `body(namespace, name, text)`** | **当需要访问元素的 namespace、local name 和 body text 时，使用 `body()`** |
| **c. `end()`** | **当遇到元素的结束标签时，使用 `end()`** |
| **d. `finish()`** | **`finish()` 方法在 `end()` 后调用，用于清理数据、释放资源** |

> [!note] 关键结论（讨论②）
> **它们从 Digester 获取并操作其 root 对象，这个 Root 对象就是栈顶的对象。**
> **由于将 `Message` 放入栈顶（`digester.push(message)`），因此在 Rule 中可以通过 `this.digester.getRoot()` 得到 `Message` 对象，然后操作。**
> ⇒ 这里的 `getRoot()` 取的其实是**栈底/根对象**（示例只压了一个对象，所以根 = 栈底 = 栈顶）。

---

### 6.5 变量替换和 XML 解析

> [!tip] 本节定位
> XML 里写 `${email.to}` 占位符，解析时从 `Map` 里取值替换 —— 靠 `Substitutor` 机制。

**问题**：需要解析**包含变量引用的 XML**，在解析时需要将变量引用替换为变量值。
**解决**：使用 **`MultiVariableExpander`** 和 **`VariableSubstitutor`** 在解析 XML 时扩展变量引用。

#### 6.5.1 含变量的 XML（variableEmail.xml）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<email to="${email.to}" from="ceo@xyzblah.com">
    <subject>Purchase Confirmation: ${order.id}</subject>
    <priority>High</priority>
    <message>
        Dear ${user.name}, we appreciate your business. As CEO
        of Big Software Company, Inc., I would like to
        personally thank you for helping us become filthy rich.
        Your purchase of ${product.name} helped me purchase an
        even larger boat for myself. Thanks again.
    </message>
</email>
```

#### 6.5.2 规则文件（variableEmail-rules.xml）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<digester-rules>
    <pattern value="email">
        <object-create-rule classname="sjw.demo.digester.Email"/>
        <set-next-rule methodname="add" paramtype="java.lang.Object"/>
        <set-properties-rule/>
        <bean-property-setter-rule pattern="subject"/>
        <bean-property-setter-rule pattern="priority"/>
        <bean-property-setter-rule pattern="message"/>
    </pattern>
</digester-rules>
```

#### 6.5.3 JavaBean

```java
public class Email {
    private String to;
    private String from;
    private String subject;
    private String priority;
    private String message;
    // ...
}
```

#### 6.5.4 客户端调用

```java
URL rule = VariableSubstituorTest.class.getResource("variableEmail-rules.xml");
Digester digester = DigesterLoader.createDigester(rule);
List emails = new ArrayList();
digester.push(emails);

Map vars = new HashMap();
vars.put("email.to", "ldavid@hbo.com");
vars.put("user.name", "Tim");
vars.put("order.id", "1RR2E223WVVS");
vars.put("product.name", "Foundation");

MultiVariableExpander expander = new MultiVariableExpander();
expander.addSource("$", vars);
Substitutor substitutor = new VariableSubstitutor(expander);
digester.setSubstitutor(substitutor);

InputStream is = VariableSubstituorTest.class.getResourceAsStream("variableEmail.xml");
digester.parse(is);

Email email = (Email) emails.get(0);
System.out.println("Email Subject: " + email.getSubject());
System.out.println("Email To: " + email.getTo())     // 原文缺少结尾分号
```

**输出**

```
Email Subject: Purchase Confirmation: 1RR2E223WVVS
Email To: ldavid@hbo.com
```

**变量映射表**

| 变量引用 | 取值 |
|---|---|
| `${email.to}` | **`ldavid@hbo.com`** |
| `${user.name}` | **`Tim`** |
| `${order.id}` | **`1RR2E223WVVS`** |
| `${product.name}` | **`Foundation`** |

> [!note] 核心考点（讨论①）
> **变量替换由 `VariableSubstitutor` 类执行，该类通过 `MultiVariableExpander` 类进行配置。**
> **`MultiVariableExpander` 从一个 `Map` 中获取变量值，通过 `addSource()` 的 `"$"` 参数表示需要被替换的变量在 XML 中是被 `${...}` 包围。**

**三步装配**

```java
MultiVariableExpander expander = new MultiVariableExpander();
expander.addSource("$", vars);                       // ① "$" 表示 ${...} 语法
Substitutor substitutor = new VariableSubstitutor(expander);  // ② 包装成 Substitutor
digester.setSubstitutor(substitutor);                // ③ 挂到 Digester 上
```

> [!warning] 易错点（命名不一致）
> 示例类名写作 **`VariableSubstituorTest`**、讨论里写 **`VariableSubstituor` 类**，但代码里实际用的是 **`VariableSubstitutor`**。原文拼写不一致，实际 API 以 **`VariableSubstitutor`** 为准。
> 另外最后一行的 `System.out.println("Email To: " + email.getTo())` **原文漏了分号**，照抄无法编译。

---

### 6.7 将 Bean 转换为 XML 文档

> [!warning] 编号缺失
> **6.6 缺失** —— 原文从 6.5 直接到 6.7，未给出 6.6 的标题与内容。

> [!tip] 本节定位
> 进入 **Betwixt** 部分：**`BeanWriter` 把 Bean 写成 XML**。

**问题**：需要从 Bean 创建一个 XML。
**解决**：使用 **Commons Betwixt 的 `BeanWriter`**。

```java
Play play = new Play();
// 填充 play 的值
Writer outputWriter = new FileWriter("c:/test.dat");
BeanWriter beanWriter = new BeanWriter(outputWriter);
beanWriter.setEndOfLine("\r\n");
beanWriter.setIndent("\t");
beanWriter.enablePrettyPrint();
beanWriter.write(play);
outputWriter.close();
```

**`test.dat` 的内容**

```xml
<Play id="1">
<author>1</author>
<characters>
  <character id="2">
    <description>a</description>
    <name>b</name>
    <protagonist>false</protagonist>
  </character>
</characters>
<genre>2</genre>
<language>3</language>
<name>4</name>
<summary>5</summary>
<year>6</year>
</Play>
```

**`BeanWriter` 的四个常用设置**

| 方法 | 作用 | 示例值 |
|---|---|---|
| **构造函数** | 传入 `Writer` 决定输出目标 | `new BeanWriter(outputWriter)` |
| **`setEndOfLine(String)`** | 设置行结束符 | **`"\r\n"`** |
| **`setIndent(String)`** | 设置缩进 | **`"\t"`** |
| **`enablePrettyPrint()`** | 开启格式化输出 | — |

> [!note] 讨论①
> **如果 `BeanWriter` 的构造函数参数为空，那么将 XML 输出到控制台。**

> [!warning] 注意输出里的 `id` 属性
> 输出中 `<Play id="1">`、`<character id="2">` 都有 **`id` 属性**，但 `Play` / `Character` 的字段里**并没有 `id`** —— 这是 **Betwixt 自动为对象生成的 `id`**（用于对象引用/图序列化）。原文**未解释该 `id` 的来源**，此处只如实记录现象，不作推断。
> 另外子元素是**按字母序排列**的（`author` → `characters` → `genre` → `language` → `name` → `summary` → `year`），而 `Play` 的字段声明顺序是 genre/year/language/name/author/summary/characters —— **输出顺序与声明顺序不同**。

---

### 6.8 定制从一个对象生成 XML

> [!tip] 本节定位
> 用 **`<类名>.betwixt` 描述文件** 定制布局（属性 vs 元素、重命名），用 **`XMLIntrospector`** 控制集合是否包装。

**问题**：需要定制**从一个对象生成 XML 的方式**，主要定制生成 XML 的**布局和结构**。
**解决**：使用 `BeanWriter`，**使用一个 `对象名称.betwixt` 文件用于存储需要定制的方式，该文件需要与对象在同一个包下**。

#### 6.8.1 `Play.betwixt`：把部分属性提为 XML 属性

```xml
<info primitiveTypes="element">
  <element name="play">
    <attribute name="genre" property="genre"/>
    <attribute name="year" property="year"/>
    <attribute name="language" property="language"/>
    <addDefaults/>
  </element>
</info>
```

```java
Play play = new Play();
// 填充 play
BeanWriter beanWriter = new BeanWriter();
beanWriter.enablePrettyPrint();
beanWriter.write(play);
```

**输出**

```xml
<play genre="2" year="6" language="3" id="1">
<author>1</author>
<characters>
  <character id="2">
    <description>a</description>
    <name>b</name>
    <protagonist>false</protagonist>
  </character>
</characters>
<name>4</name>
<summary>5</summary>
</play>
```

| # | 要点 |
|---|---|
| **①** | **上述定制文件 `Play.betwixt` 表示 `genre`、`year`、`language` 作为 XML 的属性，其余的 bean 属性写成 XML 元素** |
| — | `<element name="play">` 把根元素名从默认的 `Play` 改成了 **`play`**（首字母小写） |
| — | **`<addDefaults/>`** 表示其余属性按默认规则（元素）输出 |

#### 6.8.2 `Character.betwixt`：让 `protagonist` 也成为属性

```xml
<info primitiveTypes="element">
  <element name="character">
    <attribute name="protagonist" property="protagonist"/>
    <addDefaults/>
  </element>
</info>
```

> [!warning] 原文自相矛盾（显式标注，不圆场）
> 原文 ② 说：「**上述 `Character` 的 `protagonist` 属性作为了 XML 的元素，如果希望它作为属性，可以再定义一个 `Character.betwixt` 文件如下**」（只加了 `<attribute name="protagonist">`），**但其给出的输出 XML 里却已经出现了 `<bio>a</bio>`**：
> ```xml
> <character protagonist="false" id="2">
>   <bio>a</bio>
>   <name>b</name>
> </character>
> ```
> 而 `<bio>`（把 `description` 改名成 `bio`）是**下一步 ③ 才引入的改动**，按此处的配置应该仍是 **`<description>a</description>`**。
> **原文此处配置与输出不匹配（疑为输出示例错位/复制自 ③ 的结果）**，此处如实并列，不作修正。

#### 6.8.3 改元素名：`description` → `bio`

```xml
<info primitiveTypes="element">
  <element name="character">
    <attribute name="protagonist" property="protagonist"/>
    <element name="bio" property="description"/>
    <addDefaults/>
  </element>
</info>
```

**输出**

```xml
<play genre="2" year="6" language="3" id="1">
<author>1</author>
<characters>
  <character protagonist="false" id="2">
    <bio>a</bio>
    <name>b</name>
  </character>
</characters>
<name>4</name>
<summary>5</summary>
</play>
```

> [!note] 核心考点：`attribute` 与 `element` 的语义
> - **`<attribute name="X" property="Y"/>`** ⇒ bean 属性 `Y` 输出成 **XML 属性** `X`；
> - **`<element name="X" property="Y"/>`** ⇒ bean 属性 `Y` 输出成 **XML 子元素** `X`；
> - **`<addDefaults/>`** ⇒ 未被显式声明的其余属性按默认（元素）输出。
> - `primitiveTypes="element"`（在 `<info>` 上）⇒ 基本类型默认输出为**元素**。

#### 6.8.4 去掉集合包装元素：`XMLIntrospector`

**问题**：上面所有例子中 `character` 都被包装在 **`characters`** 元素下；如果希望 `character` **直接作为 `play` 的子元素**，使用 **`XMLIntrospector`**。

```java
BeanWriter beanWriter = new BeanWriter();
beanWriter.enablePrettyPrint();
XMLIntrospector introspector = beanWriter.getXMLIntrospector();
introspector.setWrapCollectionsInElement(false);
beanWriter.write(play);
```

**输出**

```xml
<play genre="2" year="6" language="3" id="1">
<author>1</author>
<character protagonist="false" id="2">
  <bio>a</bio>
  <name>b</name>
</character>
<name>4</name>
<summary>5</summary>
</play>
```

| 设置 | 效果 |
|---|---|
| **`setWrapCollectionsInElement(true)`**（默认） | 集合被包进 `<characters>` 元素 |
| **`setWrapCollectionsInElement(false)`** | **集合元素直接作为父元素的子元素**（去掉 `<characters>` 一层） |

---

### 6.9 将 XML 转换成 Bean

> [!tip] 本节定位
> **`BeanReader` 反向解析** —— 并且揭示一个关键事实：**`BeanReader` 是 Digester 的扩展**。

**问题**：需要将 XML 转换成 Bean。
**解决**：使用 **Betwixt 的 `BeanReader`** 解析一个 XML 文档并创建一个 bean 实例。

#### 6.9.1 XML 文档（由 `BeanWriter` 生成）

```xml
<play genre="tragedy" year="1603" language="english">
  <author>William Shakespeare</author>
  <character protagonist="false">
    <description>King of Denmark</description>
    <name>Claudius</name>
  </character>
  <character protagonist="true">
    <description>Son to the late, and nephew of the present king</description>
    <name>Hamlet</name>
  </character>
  <character protagonist="false">
    <description>friend to Hamlet</description>
    <name>Horatio</name>
  </character>
  <name>Hamlet</name>
  <summary>Prince of Denmark (Hamlet) freaks out, talks to father's ghost, and
    finally dies in a duel.</summary>
</play>
```

> [!note] 注意
> 这个 XML 里的 `<character>` **没有 `<characters>` 包装层** ⇒ 对应 6.8.4 的 `setWrapCollectionsInElement(false)` 配置，所以下面的客户端代码**必须做同样设置**。

#### 6.9.2 客户端调用

```java
BeanReader beanReader = new BeanReader();
InputStream is = BeanReaderTest.class.getResourceAsStream("customized-play.xml");
beanReader.getXMLIntrospector().setWrapCollectionsInElement(false);
beanReader.registerBeanClass(Play.class);
Play play = (Play) beanReader.parse(is);
System.out.println(play);
```

**讨论要点（4 条，必背）**

| # | 要点 |
|---|---|
| **①** | **`BeanReader` 必须使用和 `BeanWriter` 一样的 `XMLIntrospector` 设置**（本例：`setWrapCollectionsInElement(false)`） |
| **②** | **使用 `registerBeanClass(xxx.class)` 注册需要转换的 Bean** |
| **③** | **`BeanReader` 是 Digester 的扩展** —— **`BeanReader` 创建 `RuleSet` 通过使用 introspection 和 `xxx.betwixt` 定义文件；Betwixt 内置了 Digester，其中 `BeanReader` 使用更少的代码** |
| **④** | **`BeanReader` 自动调用了 `Play` 对象中的 `addCharacter()` 方法** —— **如果没有该方法，那么 `Play` 对象的 `List characters` 无法填充**；**`BeanReader` 自动寻找这个 `List` 属性通过名称**，如：**`characters`、`characterList` 或 `characterSet`** |

> [!note] 核心考点：Betwixt 与 Digester 的关系
> **Betwixt 内置了 Digester** —— `BeanReader` 本质上是「**用内省 + `.betwixt` 自动生成 Digester 的 RuleSet**」，所以**不需要手写 6.2 那样的规则**。这是 6.9 与 6.2 的本质区别：**同样做 XML→Bean，Digester 要手写规则，Betwixt 靠内省**。

> [!warning] 易错点
> - ④ 揭示的隐式约定：**集合属性必须有对应的 `addXxx()` 方法**，否则集合填不进去。BeanReader 会按 **`characters` / `characterList` / `characterSet`** 这类名字去找。
> - ① 是最容易踩的坑：**写和读的 `XMLIntrospector` 配置必须一致**，否则 `<characters>` 包装层的有无对不上，解析结果为空集合。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Commons-Digester 依赖哪三个 Commons 组件？它与 SAX 的关系（是不是提供了 SAX 做不到的功能）？使用的版本？
> 2. pattern 的本质是什么？`datasources/datasource/name` 对应 XML 的什么？
> 3. 四种核心 Rule（`object-create-rule` / `set-next-rule` / `set-properties-rule` / `bean-property-setter-rule`）各自做什么？
> 4. 栈的运作过程：解析 `plays/play` 时对象怎么入栈、怎么挂到 List 上？嵌套 `character` 怎么挂到 `Play` 上？
> 5. XML 规则元素与代码 Rule 类的对应关系（4 组）？
> 6. 代码方式定义规则与 XML 方式在 pattern 写法上的关键区别（完整路径 vs 嵌套 pattern）？
> 7. 原文说哪种定义方式"更容易维护"？
> 8. `digester.parse()` 抛哪两个受检异常？结果从哪里取？
> 9. 解析多命名空间 XML 的两个必要条件？`RuleSetBase` 的 `namespaceURI` 在构造函数里怎么设？
> 10. `*/person` 里的 `*` 是什么含义？为什么要这么写？
> 11. 用 XML 规则处理命名空间时，为什么不能直接在 `FromXmlRuleSet` 上指定 namespaceURI？
> 12. 自定义 `Rule` 的四个生命周期方法（`begin` / `body` / `end` / `finish`）分别在什么场景用？调用顺序（`finish` 在 `end` 之后）？
> 13. 6.4 的输出 `hellq wqrlz!` 是怎么从 `Hello World!` 推出来的？命令按什么顺序执行？
> 14. XML 里写了 `<reverse/>` 但没注册 Rule 会怎样？
> 15. 变量替换的三步装配？`addSource("$", vars)` 中 `"$"` 的含义？
> 16. `BeanWriter` 的四个常用设置（构造函数 / setEndOfLine / setIndent / enablePrettyPrint）？构造函数为空时输出到哪里？
> 17. `.betwixt` 文件要放在哪里？`<attribute>` / `<element>` / `<addDefaults/>` 各自的语义？
> 18. `setWrapCollectionsInElement(false)` 的效果？为什么 `BeanReader` 必须与 `BeanWriter` 设置一致？
> 19. `BeanReader` 与 Digester 的关系？它怎么生成 RuleSet？
> 20. `BeanReader` 自动寻找集合属性的名字有哪三种形式？没有 `addCharacter()` 会怎样？
> 21. 本文档缺失哪两个编号（6.1 / 6.6）？
> 22. 原文笔误有哪些（`Disgester`、`VariableSubstituor`、缺分号、`Common Betwixt`）？
> 23. 6.8 中配置与输出的自相矛盾具体是什么（`bio` 提前出现）？
> 24. 6.2 中 XML 数据 `<description>` 与 `<descr>` 混用会导致什么后果？
> 25. `Character` 类名与 `java.lang.Character` 冲突会带来什么麻烦？

## 相关笔记

- [[Commons-HttpClient]]
- [[Commons-Lang]]
- [[Java]]
- [[XML]]
- **SAX**
- **DOM**
- **JavaBean**
- **Apache Commons**
- [[Java编码规范]]
