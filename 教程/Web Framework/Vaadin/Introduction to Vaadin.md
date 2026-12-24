---
title: "Introduction to Vaadin"
source: "9b64336f4a66f6a0.txt"
author: ""
tags:
  - Java/Web框架
  - 服务端UI
  - 组件化
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 1156
---

# Introduction to Vaadin

> [!abstract] 全文主线
> 一篇 Vaadin 入门文，按"是什么 → 搭环境 → 核心概念 → 布局 → 组件 → 推送 → 数据绑定 → 校验"展开：
> **① `1.` 它是 server-side 框架，用 Java 创建前端** → **② `2.` 依赖与搭建**（`maven-war-plugin`、`vaadin-maven-plugin`、`maven-clean-plugin`；加 **Vaadin repository** 与 **dependencyManagement** 统一版本；用 **Jetty**，`mvn jetty:run`）→ **③ `3.` 它是什么**（Java UI 框架，UI 端基于 **Google Widget Toolkit**）→ **④ `4.` Servlet**（**不需要 `web.xml`，用注解定义 servlet**）→ **⑤ `5.` 主类**（继承 **`UI`** 并覆写 **`init`**）→ **⑥ `6.` 布局管理器**（`6.1` Vertical、`6.2` Horizontal、`6.3` Grid、`6.4` Form）→ **⑦ `7.` 组件**（Label/Link/TextField/TextArea/DateField/PasswordField/RichTextArea/Button/CheckBox/Lists/Grid）→ **⑧ `8.` Server Push**（`@Push` 注解 + 定时推送）→ **⑨ `9.` 数据绑定**（UI 组件绑定业务类字段）→ **⑩ `10.` 校验器**（attach validator 到 field，用前先校验）。
> 一句话记忆：**Vaadin = 纯 Java 写 Web UI；`UI` 子类作主类、`@WebServlet` 免 web.xml、布局套组件、数据绑定到 POJO、validator 挂字段、`@Push` 做服务端推送。**

> [!info] 原文结构说明
> 语料保留了全部编号（`1 / 2 / 3 / 4 / 5 / 6 / 6.1~6.4 / 7 / 7.1~7.11 / 8 / 9 / 10`）与要点文字，**示例代码在抽取中丢失**。
> 本笔记**逐节展开、不合并编号**；代码按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论（无 `web.xml`、GWT、三种插件、`@Push`）原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | **server-side 框架**，用 **Java** 创建前端 |
| 2 | Maven Dependencies and Setup | 三个插件 + repository + dependencyManagement；Jetty 运行 |
| 3 | What is Vaadin? | Java UI 框架，UI 端基于 **Google Widget Toolkit** |
| 4 | The Servlet | **不需要 `web.xml`**，用注解定义 servlet |
| 5 | The Main Class | 继承 **`UI`** 并覆写 **`init`** |
| 6 | Layout Managers | `6.1` Vertical / `6.2` Horizontal / `6.3` Grid / `6.4` Form |
| 7 | Components | 11 类组件 |
| 8 | Server Push | `@Push` + 定时推送 |
| 9 | Data Binding | UI 组件 ↔ 业务类字段 |
| 10 | Validators | 挂 validator 到 field，用前先校验 |

---

### 1 概述

> [!note] 原文要点（原样保留）
> **它是一个 server-side 框架，用于创建 WEB UI，使用它可用 Java 创建 front-end。**

| 要素 | 说明 |
|---|---|
| 运行位置 | **server-side（服务器端）** |
| 用途 | **创建 WEB UI** |
| 核心卖点 | **使用它可以用 Java 创建 front-end（前端）** |

> [!note] 核心考点
> Vaadin 的最大特点是**彻底屏蔽前端技术栈**：
> | 传统 Web 开发 | Vaadin |
> |---|---|
> | HTML + CSS + JavaScript + 后端 API | **只有 Java** |
> | 前后端通过 JSON/REST 通信 | 框架在内部用**专有协议**同步组件状态 |
> | 需要懂前端 | **不需要**（组件状态全在服务端 JVM） |
>
> 代价：**服务端有状态**（每个用户会话持有 UI 组件树），内存占用与集群部署复杂度高于无状态方案。

> [!tip] 适用人群
> **后端团队做内部管理系统**（后台、运营平台、数据看板）是 Vaadin 的甜点区：**不需要前端人力，也能快速交付交互完整的 UI**。

---

### 2 Maven Dependencies and Setup

> [!note] 原文要点（原样保留，逐条）
> **同样，需要配置 `maven-war-plugin`、`vaadin-maven-plugin` 和 `maven-clean-plugin`。**
> **另外，需要增加 Vaadin repository 和依赖管理。`DependencyManagement` 用于控制所有的 Vaadin 依赖的版本。**
> **使用 Jetty 作为 web 容器。**
> **运行：`mvn jetty:run`。**

#### ① 三个必须配置的插件

| 插件 | 作用 |
|---|---|
| **`maven-war-plugin`** | 打成 war 包（部署到 Servlet 容器） |
| **`vaadin-maven-plugin`** | **Vaadin 专用**：编译 widgetset、主题（theme）、处理 GWT 编译 |
| **`maven-clean-plugin`** | 清理（Vaadin 的编译产物需要干净重建） |

```xml
<!-- 补充：三个插件 -->
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-war-plugin</artifactId>
            <version>3.4.0</version>
            <configuration><failOnMissingWebXml>false</failOnMissingWebXml></configuration>
        </plugin>
        <plugin>
            <groupId>com.vaadin</groupId>
            <artifactId>vaadin-maven-plugin</artifactId>
            <version>${vaadin.version}</version>
            <executions>
                <execution>
                    <goals>
                        <goal>resources</goal>
                        <goal>update-widgetset</goal>
                        <goal>compile</goal>
                        <goal>compile-theme</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-clean-plugin</artifactId>
            <version>3.3.2</version>
        </plugin>
    </plugins>
</build>
```

> [!note] 核心考点
> **`vaadin-maven-plugin` 是 Vaadin 独有的、必需的**——它负责把 Java 组件"翻译"成浏览器端的 widget（GWT 编译）并编译主题。
> 少了它，页面能起但**组件渲染不出来/样式丢失**。

#### ② Repository 与 dependencyManagement

> [!note] 原文要点
> **需要增加 Vaadin repository 和依赖管理。`DependencyManagement` 用于控制所有的 Vaadin 依赖的版本。**

```xml
<!-- 补充：① Vaadin repository -->
<repositories>
    <repository>
        <id>vaadin-addons</id>
        <url>https://maven.vaadin.com/vaadin-addons</url>
    </repository>
</repositories>

<!-- ② dependencyManagement：统一控制所有 Vaadin 依赖的版本 -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.vaadin</groupId>
            <artifactId>vaadin-bom</artifactId>
            <version>24.4.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>com.vaadin</groupId>
        <artifactId>vaadin-server</artifactId>   <!-- 不写 version，由 BOM 管 -->
    </dependency>
    <dependency>
        <groupId>com.vaadin</groupId>
        <artifactId>vaadin-client-compiled</artifactId>
    </dependency>
    <dependency>
        <groupId>com.vaadin</groupId>
        <artifactId>vaadin-themes</artifactId>
    </dependency>
</dependencies>
```

| 要素 | 说明 |
|---|---|
| **Vaadin repository** | 需要**额外增加**（Vaadin 的插件/addon 不在 Maven 中央仓库） |
| **`dependencyManagement`** | **用于控制所有的 Vaadin 依赖的版本**（用 `vaadin-bom` import） |
| 好处 | 各子依赖**不写 version**，避免版本不一致导致的诡异问题 |

> [!warning] 易错点
> ① **漏配 Vaadin repository** → `vaadin-maven-plugin` 或 addon 下载失败。
> ② **不用 BOM 而手写各依赖版本** → 版本不一致（尤其 `vaadin-server` 与 `vaadin-client-compiled`），运行时出现 `Widgetset does not contain implementation` 一类错误。

#### ③ 运行

| 要素 | 说明 |
|---|---|
| 容器 | **使用 Jetty 作为 web 容器** |
| 命令 | **`mvn jetty:run`** |

```bash
# 补充：启动
mvn jetty:run
# 访问 http://localhost:8080
```

```xml
<!-- 补充：jetty 插件 -->
<plugin>
    <groupId>org.eclipse.jetty</groupId>
    <artifactId>jetty-maven-plugin</artifactId>
    <version>11.0.20</version>
</plugin>
```

> [!warning] 易错点
> Vaadin 的 **widgetset 编译（GWT 编译）非常慢**——首次 `mvn jetty:run` 可能要数分钟。这是 Vaadin 开发体验上最被诟病的一点。

---

### 3 What is Vaadin?

> [!note] 原文要点（原样保留）
> **它是一个 Java 框架用于创建 UI，在 UI 端基于 Google Widget Toolkit。**

| 要素 | 说明 |
|---|---|
| 本质 | **Java 框架，用于创建 UI** |
| UI 端技术 | **基于 Google Widget Toolkit（GWT）** |

> [!note] 核心考点：GWT 在 Vaadin 中扮演什么角色
> **GWT = Google Web Toolkit** —— 把 **Java 代码编译成 JavaScript** 的工具链。
> Vaadin 的架构是**两层**：
> | 层 | 技术 | 职责 |
> |---|---|---|
> | **服务端** | **Java**（`UI`、`VerticalLayout`、`Button`…） | 组件状态、事件处理、业务逻辑 |
> | **客户端（浏览器）** | **GWT 编译出的 JS**（widget） | 渲染 DOM、捕获用户事件、与服务端同步 |
>
> 你写的 `new Button("OK")` 在服务端是一个 Java 对象；浏览器里对应一个 **GWT widget**；二者通过 Vaadin 的**内部协议**同步状态。
> **你只写 Java，不写 JS——JS 由 GWT 编译产生。** 这就是第 1 节"用 Java 创建前端"的技术兑现。

> [!warning] 易错点
> 现代 Vaadin（**Vaadin 10+ / Flow**）已经**转向 Web Components**，不再以 GWT 为核心（本文描述的是 **Vaadin 6/7 时代**的架构）。
> 复习时要注意版本语境：老项目（Vaadin 7）才需要 `vaadin-client-compiled` 与 widgetset 编译。

---

### 4 The Servlet

> [!note] 原文要点（原样保留）
> **Vaadin 应用不需要包含 `web.xml`，它通过注解定义 servlet。**

```java
// 补充：用注解定义 servlet（无需 web.xml）
import com.vaadin.server.VaadinServlet;
import javax.servlet.annotation.WebServlet;

@WebServlet(value = "/*", asyncSupported = true)      // ① 注解定义
public class MyVaadinServlet extends VaadinServlet {  // ② 继承 VaadinServlet
    // 通常无需覆写任何方法
}
```

| 要点 | 说明 |
|---|---|
| 基类 | **`VaadinServlet`** |
| 定义方式 | **通过注解（`@WebServlet`）定义 servlet** |
| `web.xml` | **不需要包含**（原文明确） |
| 依赖 | Servlet 3.0+ 才支持注解声明 |

> [!note] 核心考点
> 与 **RESTEasy** 的 `ServletContainerInitializer` 同理：**Servlet 3.0 起，servlet 可以用注解声明，取代 `web.xml`**。
> Vaadin 更进一步：**连 `web.xml` 文件都可以完全没有**（需把 `maven-war-plugin` 的 `failOnMissingWebXml` 设为 `false`）。

> [!warning] 易错点
> ① **`asyncSupported = true`** 是**第 8 节 Server Push 的前提**——忘记加会导致 `@Push` 不工作（尤其是 WebSocket 传输）。
> ② Servlet 3.0 以下容器**不支持**注解声明，必须写 `web.xml`。

---

### 5 The Main Class

> [!note] 原文要点（原样保留）
> **在 servlet 中引用的 VaadinUI 类必须扩展自 `UI` 类，并且覆盖 `init` 方法用于完成应用的启动。下面的代码创建一个 layout 并且把它加入到 main layout 中。**

```java
// 补充：主类
import com.vaadin.ui.*;

public class MyVaadinUI extends UI {          // ① 必须扩展自 UI 类

    @Override
    protected void init(VaadinRequest request) {   // ② 覆盖 init 方法，完成应用启动
        VerticalLayout layout = new VerticalLayout();   // ③ 创建一个 layout
        layout.setMargin(true);
        layout.setSpacing(true);

        Label label = new Label("Hello Vaadin");
        layout.addComponent(label);

        setContent(layout);                  // ④ 把它加入到 main layout（设为 UI 的内容）
    }
}
```

```java
// 补充：把 UI 类与 servlet 关联（Vaadin 7 风格）
@WebServlet(value = "/*", asyncSupported = true)
@VaadinServletConfiguration(ui = MyVaadinUI.class, productionMode = false)
public class MyVaadinServlet extends VaadinServlet { }
```

| 要点 | 说明 |
|---|---|
| 基类 | **必须扩展自 `UI` 类** |
| 必须覆写 | **`init` 方法**（用于完成应用的启动） |
| 与 servlet 关系 | **在 servlet 中引用**该 UI 类（`@VaadinServletConfiguration(ui = ...)`） |
| 本文代码做的事 | **创建一个 layout，并把它加入到 main layout 中**（`setContent(...)`） |

> [!note] 核心考点
> **`UI` = 一个浏览器标签页/窗口对应的服务端根组件**。
> 每个用户会话可以有多个 `UI`（多标签页）。`init()` 是它的**初始化入口**，在里面搭建组件树。

> [!warning] 易错点
> ① 忘了 `setContent(layout)` → 页面**空白**（组件建了但没挂上去）。
> ② `UI` 是**有状态且绑定到会话**的对象，**不要**在里面放全局共享的可变状态。
> ③ 更新 UI 必须考虑**线程安全**——非 UI 线程改 UI 要用 `UI.access(...)`（见第 8 节推送）。

---

### 6 Vaadin Layout Managers

> [!tip] 本节定位
> 布局管理器决定**组件怎么摆**。本文讲四种：垂直、水平、网格、表单。

#### 6.1 VerticalLayout

> [!note] 原文要点（原样保留）
> **将组件按列叠加。**

```java
// 补充：垂直布局
VerticalLayout vertical = new VerticalLayout();
vertical.addComponent(new Label("第一行"));
vertical.addComponent(new Label("第二行"));   // 按列叠加，从上到下
```

| 要点 | 说明 |
|---|---|
| 行为 | **将组件按列叠加**（自上而下依次排列） |
| 用途 | 页面主容器、表单纵向排列 |

#### 6.2 HorizontalLayout

> [!note] 原文要点（原样保留）
> **将组件横向从左到右放置。**

```java
// 补充：水平布局
HorizontalLayout horizontal = new HorizontalLayout();
horizontal.addComponent(new Button("确定"));
horizontal.addComponent(new Button("取消"));   // 从左到右
```

| 要点 | 说明 |
|---|---|
| 行为 | **将组件横向从左到右放置** |
| 用途 | 工具栏、按钮组 |

#### 6.3 GridLayout

> [!note] 原文要点（原样保留）
> **将布局设置为一个 grid。**

```java
// 补充：网格布局
GridLayout grid = new GridLayout(2, 3);      // 2 列 3 行
grid.addComponent(new Label("姓名"), 0, 0);  // (列, 行)
grid.addComponent(new TextField(), 1, 0);
grid.addComponent(new Label("年龄"), 0, 1);
grid.addComponent(new TextField(), 1, 1);
```

| 要点 | 说明 |
|---|---|
| 行为 | **将布局设置为一个 grid（网格）** |
| 参数 | 构造时指定**列数、行数**；`addComponent(c, column, row)` 定位 |
| 用途 | 表单、复杂对齐 |

#### 6.4 FormLayout

> [!note] 原文要点（原样保留）
> **这个布局将 label 和组件放到两个不同的**列**。**

```java
// 补充：表单布局
FormLayout form = new FormLayout();
TextField name = new TextField("姓名");      // caption 即 label
form.addComponent(name);
form.addComponent(new TextField("邮箱"));
```

| 要点 | 说明 |
|---|---|
| 行为 | **将 label 和组件放到两个不同的列**（左列 label、右列输入组件） |
| 用途 | **表单录入页**（label 与输入框两栏对齐） |

**四种布局对照**：

| 布局 | 排列方式 | 典型用途 |
|---|---|---|
| **VerticalLayout** | **按列叠加**（纵向） | 页面主容器 |
| **HorizontalLayout** | **从左到右**（横向） | 工具栏、按钮组 |
| **GridLayout** | **网格**（指定行列坐标） | 复杂对齐、表单 |
| **FormLayout** | **label 与组件分两列** | 表单录入 |

> [!warning] 易错点
> `GridLayout` 的坐标是 **(column, row)** 且**从 0 开始**；超出构造时声明的行列会抛异常。

---

### 7 Vaadin Components

> [!tip] 本节定位
> 11 个常用组件速览。它们都是 Java 对象，`addComponent()` 挂到布局上即可。

| 编号 | 组件 | 说明 |
|---|---|---|
| 7.1 | **Label** | 显示文本 |
| 7.2 | **Link** | 超链接 |
| 7.3 | **TextField** | 单行输入；**可用 `setIcon()` 加图片** |
| 7.4 | **TextArea** | 多行输入 |
| 7.5 | **DateField / InlineDateField** | 日期选择（下拉日历 / 内联日历） |
| 7.6 | **PasswordField** | 密码输入（内容遮蔽） |
| 7.7 | **RichTextArea** | 富文本编辑 |
| 7.8 | **Button** | **普通 button** |
| 7.9 | **CheckBox** | 复选框 |
| 7.10 | **Lists** | 列表选择（如 `ListSelect`、`TwinColSelect`） |
| 7.11 | **Grid** | 数据表格（分页、排序、编辑） |

```java
// 补充：组件用法示例
Label label = new Label("用户名");
Link link = new Link("Vaadin 官网", new ExternalResource("https://vaadin.com"));

TextField name = new TextField("姓名");
name.setIcon(new ThemeResource("img/user.png"));    // 7.3：通过 setIcon() 加入图片
name.setRequiredIndicatorVisible(true);

TextArea desc = new TextArea("描述");
DateField birth = new DateField("出生日期");
InlineDateField inline = new InlineDateField();     // 内联日历
PasswordField pwd = new PasswordField("密码");
RichTextArea rich = new RichTextArea("正文");

Button button = new Button("提交");                 // 7.8 普通 button
button.addClickListener(e -> Notification.show("已提交"));

CheckBox check = new CheckBox("同意条款");
```

> [!note] 核心考点：7.3 的 `setIcon()`
> 原文特别提到 **TextField 可以定制，比如通过 `setIcon()` API 加入图片**。
> 图标资源通常用 **`ThemeResource`**（主题目录下的图片）或 **`ExternalResource`**（外部 URL）。

> [!warning] 易错点
> ① `TextField` 的**构造参数字符串是 caption**（标签文字），不是值——取值用 `getValue()`，设值用 `setValue()`。
> ② `PasswordField` **不会**加密，只是显示遮蔽；传输仍需 HTTPS。
> ③ `Grid` 功能强大但配置复杂（列定义、数据源、编辑器），是 Vaadin 里最重量级的组件。

---

### 8 Server Push

> [!note] 原文要点（原样保留，逐条）
> **另一个功能是发送消息从 server 端到 UI 端，引入 maven。**
> **在 UI 类上加入注解 `@Push`。**
> **创建一个 label 捕获服务器推送消息。**
> **创建一个定期器去发送消息从 server 到 label。**

| 步骤 | 说明 |
|---|---|
| ① | **引入 maven** 依赖（`vaadin-push`） |
| ② | **在 UI 类上加入注解 `@Push`** |
| ③ | **创建一个 label 捕获服务器推送消息** |
| ④ | **创建一个定期器（定时器）去发送消息从 server 到 label** |

```xml
<!-- 补充：① Server Push 依赖 -->
<dependency>
    <groupId>com.vaadin</groupId>
    <artifactId>vaadin-push</artifactId>
</dependency>
```

```java
// 补充：②③④ 完整示例
@Push                                       // ② 在 UI 类上加 @Push
public class MyVaadinUI extends UI {

    @Override
    protected void init(VaadinRequest request) {
        VerticalLayout layout = new VerticalLayout();

        Label clock = new Label();          // ③ 创建一个 label 捕获推送消息
        layout.addComponent(clock);
        setContent(layout);

        // ④ 创建一个定时器，定期从 server 发消息到 label
        ScheduledExecutorService scheduler = Executors.newSingleThreadScheduledExecutor();
        scheduler.scheduleAtFixedRate(() -> {
            // 关键：跨线程更新 UI 必须用 access()
            access(() -> clock.setValue("现在时间：" + LocalTime.now()));
        }, 0, 1, TimeUnit.SECONDS);
    }
}
```

> [!note] 核心考点：什么是 Server Push
> 传统 Web 是**客户端拉**（请求-响应）。**Server Push 让服务端主动把更新推给浏览器**——无需用户操作、无需前端轮询。
> 底层传输：**WebSocket**（优先）或长轮询（降级）。

> [!warning] 易错点（Server Push 的两大坑）
> ① **`@Push` 要加在 `UI` 类上**，加在别的类不生效；同时 servlet 的 `@WebServlet` 必须有 **`asyncSupported = true`**（见第 4 节）。
> ② **从后台线程更新 UI 必须用 `UI.access(...)`**——直接改组件会导致并发问题或更新丢失。这是最容易漏的一条。

---

### 9 Data Binding

> [!note] 原文要点（原样保留，逐条）
> **可以把 UI 类绑定到业务类上，假设有业务类。**
> **我们将具有单个字段的类绑定到用户界面中的 `textfield`。**

```java
// 补充：① 业务类
public class User {
    private String name;
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}
```

```java
// 补充：② 把单个字段绑定到 TextField
User user = new User();

// Vaadin 7 风格：用 Property/Item + FieldGroup
BeanItem<User> item = new BeanItem<>(user);         // 把 POJO 包成 Item
FieldGroup binder = new FieldGroup(item);           // 绑定器

TextField nameField = new TextField("姓名");
binder.bind(nameField, "name");                     // 绑定到业务类的 name 字段
layout.addComponent(nameField);

// 提交时把 UI 值写回业务对象
Button save = new Button("保存", e -> {
    try {
        binder.commit();                            // UI → 对象
        System.out.println(user.getName());
    } catch (FieldGroup.CommitException ex) { ... }
});
```

| 要点 | 说明 |
|---|---|
| 能力 | **可以把 UI（组件）绑定到业务类上** |
| 本文示例 | **将具有单个字段的类绑定到用户界面中的 `textfield`** |
| 机制 | `BeanItem` 包装 POJO + `FieldGroup`/`Binder` 做字段级绑定 |
| 双向 | `commit()`（UI → 对象）、`discard()`（回滚）、`setItemDataSource()`（对象 → UI） |

> [!note] 核心考点
> 数据绑定让**领域对象与 UI 解耦**：组件只认识"字段名"，业务对象通过 JavaBean 属性暴露数据。
> 这正是第 1 节"用 Java 写前端"的又一体现——**连表单回填都不用手写 `setText()`**。

> [!warning] 易错点
> ① 绑定依赖 **JavaBean 规范**（必须有 getter/setter），字段名写错会绑定失败（**静默**或抛异常取决于实现）。
> ② 类型转换（如 `String` → `Integer`）由绑定的 **converter** 处理，转换失败会在 `commit()` 时抛出。
> ③ Vaadin 8+ 改用 `Binder` API（`Binder<User>` + `bind(field, getter, setter)`），与本文的 `FieldGroup` 风格不同。

---

### 10 Validators

> [!note] 原文要点（原样保留，逐条）
> **创建 validator 去校验输入，为了这么做，将 validator attach 到想去校验的 field 上。**
> **在使用数据前先校验它。**

```java
// 补充：① 创建 validator
import com.vaadin.data.validator.*;

TextField email = new TextField("邮箱");

// ② 将 validator attach 到想去校验的 field 上
email.addValidator(new EmailValidator("请输入有效的邮箱地址"));
email.addValidator(new StringLengthValidator("长度需 5-50", 5, 50, false));
email.setRequiredIndicatorVisible(true);
```

```java
// ③ 在使用数据前先校验它
Button submit = new Button("提交", e -> {
    try {
        email.validate();                    // ← 使用前先校验，失败抛 InvalidValueException
        // 校验通过 → 使用数据
        saveUser(email.getValue());
    } catch (InvalidValueException ex) {
        Notification.show(ex.getMessage(), Notification.Type.ERROR_MESSAGE);
    }
});
```

| 要点 | 说明 |
|---|---|
| 做什么 | **创建 validator 去校验输入** |
| 怎么用 | **将 validator attach（挂载）到想去校验的 field 上** |
| 何时触发 | **在使用数据前先校验它**（显式 `validate()`） |

**常用内置 Validator（补充）**：

| Validator | 作用 |
|---|---|
| `EmailValidator` | 邮箱格式 |
| `StringLengthValidator(min, max)` | 字符串长度 |
| `RegexpValidator(pattern, msg)` | 正则 |
| `IntegerRangeValidator` / `DoubleRangeValidator` | 数值范围 |
| `NullValidator(msg, allowNull)` | 非空 |
| `BeanValidator` | 基于 **JSR-303 注解**（见 **Apache BVal**） |

> [!note] 核心考点
> Vaadin 的校验是**字段级、可叠加**的：一个 field 可以挂**多个** validator，逐个执行。
> 与 **Apache BVal** 的关系：`BeanValidator` 让 Vaadin 复用 **Bean Validation 注解**（`@NotNull`、`@Size`…）做校验——**两套体系可打通**。

> [!warning] 易错点
> ① **`validate()` 不会自动触发**——必须在提交时**显式调用**（原文强调"在使用数据前先校验它"）。
> ② 校验失败抛 **`InvalidValueException`**，必须捕获，否则异常冒泡到框架层变成错误页。
> ③ 只挂 validator 而不设 `setRequiredIndicatorVisible(true)`，用户看不到"必填"提示（体验问题）。

> [!question] 自测
> 1. Vaadin 的最大特点？代价是什么？
> 2. 三个必须配置的 Maven 插件？
> 3. 为什么需要 Vaadin repository 与 dependencyManagement？
> 4. 用什么容器？启动命令？
> 5. Vaadin 与 GWT 的关系？
> 6. 是否要写 `web.xml`？如何声明 servlet？
> 7. **`@WebServlet` 的哪个属性对 Server Push 必需？**
> 8. 主类继承什么？必须覆写什么方法？
> 9. 四种布局的排列方式？
> 10. 11 个组件分别是什么？`setIcon()` 属于哪个组件？
> 11. Server Push 的四步？跨线程更新 UI 要注意什么？
> 12. 数据绑定依赖什么规范？
> 13. 校验的三步？失败抛什么异常？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

| API / 注解 | 作用 |
|---|---|
| `UI` | UI 根类（一个浏览器窗口/标签页） |
| `init(VaadinRequest)` | 初始化入口（**必须覆写**） |
| `setContent(Component)` | 设置根组件 |
| `VaadinServlet` | Servlet 基类 |
| `@WebServlet(value="/*", asyncSupported=true)` | **注解声明 servlet（免 web.xml）** |
| `@VaadinServletConfiguration(ui = ..., productionMode = ...)` | 关联 UI 类 |
| **`@Push`** | **开启服务端推送**（加在 UI 类上） |
| `UI.access(Runnable)` | **跨线程安全更新 UI** |
| `VerticalLayout` / `HorizontalLayout` / `GridLayout` / `FormLayout` | 四种布局 |
| `addComponent(c)` / `addComponent(c, col, row)` | 添加组件 |
| `Label` / `Link` / `TextField` / `TextArea` / `DateField` / `InlineDateField` / `PasswordField` / `RichTextArea` / `Button` / `CheckBox` / `Grid` | 组件 |
| `setIcon(Resource)` | 设置图标（`ThemeResource` / `ExternalResource`） |
| `addClickListener(e -> ...)` | 事件监听 |
| `BeanItem<T>` / `FieldGroup`（7.x）或 `Binder<T>`（8+） | **数据绑定** |
| `binder.bind(field, "property")` | 字段绑定 |
| `binder.commit()` / `discard()` | UI→对象 / 回滚 |
| `field.addValidator(v)` | **挂校验器** |
| `field.validate()` | **显式触发校验** |
| `Notification.show(msg)` | 提示消息 |

**Maven 速记**：

| 类别 | 名称 |
|---|---|
| 插件 | `maven-war-plugin` / **`vaadin-maven-plugin`** / `maven-clean-plugin` |
| 容器插件 | `jetty-maven-plugin`（`mvn jetty:run`） |
| BOM | `com.vaadin:vaadin-bom` |
| Push 依赖 | `com.vaadin:vaadin-push` |

---

### 补充 B Vaadin 的架构与状态模型

> [!note] 补充
> 帮助理解"用 Java 写前端"到底是怎么跑起来的。

```mermaid
flowchart LR
    A["浏览器（GWT 编译出的 widget / Web Component）"] <-->|"内部同步协议<br/>WebSocket / XHR"| B["服务端 JVM<br/>UI 组件树（有状态）"]
    B --> C["业务层 / 数据库"]
```

| 特征 | 说明 |
|---|---|
| **服务端有状态** | 每个用户会话在服务端持有**完整的组件树**（按钮、表格、输入框都是 Java 对象） |
| 通信 | 用户操作 → 事件发到服务端 → 服务端改组件状态 → **差异**推回浏览器 |
| 优点 | **无需写 JS、无需设计 REST API、无需前后端联调** |
| 代价 | **内存占用**（每会话一棵组件树）、**集群需 session 亲和/复制** |

> [!warning] 易错点（架构层面）
> ① **服务端有状态 → 水平扩展更复杂**：需要**粘性会话**或分布式 session。
> ② 大量并发用户时**内存是主要瓶颈**（估算：每会话数百 KB~数 MB）。
> ③ 不适合**互联网高并发 C 端**场景；**企业内部系统**才是主场。

---

### 补充 C 与同类框架对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 框架 | 是否写 HTML/JS | 状态位置 | 与 Vaadin 的关键差异 |
|---|---|---|---|
| **Vaadin** | **完全不写**（纯 Java） | **服务端** | 最彻底的"后端写 UI"；有状态、内存高 |
| Wicket | 要写 HTML（`wicket:id`） | 服务端 | 半组件化，HTML 可控（见 **Wicket**） |
| JSF | 要写 Facelets | 服务端 | Java EE 规范，组件库生态大 |
| GWT | 写 Java，**编译成前端 JS** | **客户端** | 与 Vaadin 相反：产物是纯前端 |
| Thymeleaf + Spring MVC | **要写 HTML** | 无状态 | 主流、REST 友好 |
| React/Vue + REST | **大量前端** | 客户端 | 前后端分离，体验最好，人力最多 |

**选型结论**：

1. **后端团队、内部管理系统、要快速交付、无前端人力** → **Vaadin**。
2. 想要组件化但**保留 HTML 控制权** → **Wicket**。
3. 需要**极致交互体验 + 高并发 C 端** → **前后端分离**（React/Vue + REST）。
4. Java EE 规范体系 → **JSF**。

> [!warning] 版本语境提醒
> 本文描述的是 **Vaadin 6/7**（GWT widgetset、widgetset 编译慢、`FieldGroup`）。
> **Vaadin 10+ / Flow** 已转向 **Web Components**（不再需要 widgetset 编译），`Binder` 取代 `FieldGroup`。
> 复习老项目时务必确认版本，否则 API 全对不上。

> [!info] 记忆锚点
> 建议自己画一张"Vaadin 应用骨架图"：
> `vaadin-maven-plugin + BOM + Jetty → @WebServlet(asyncSupported=true) + @VaadinServletConfiguration(ui=...) → UI 子类.init() → 布局（Vertical/Horizontal/Grid/Form）→ 组件（11 类）→ 数据绑定（BeanItem/Binder）→ 校验（addValidator + validate）→ @Push 做推送`。
> 核心结论：**Vaadin 把"前端开发"变成了"服务端组件编程"——代价是服务端有状态与内存开销，收益是后端团队可以零前端交付完整 UI。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. Vaadin 的定位？"用 Java 创建前端"的技术代价是什么？
> 2. 三个必须配置的 Maven 插件？`vaadin-maven-plugin` 的作用？
> 3. 为什么需要额外的 Vaadin repository？`dependencyManagement` 的作用？
> 4. 用什么容器？启动命令？
> 5. Vaadin 与 GWT 的关系？服务端/客户端各自是什么？
> 6. **需要 `web.xml` 吗？servlet 如何定义？**
> 7. **`@WebServlet` 的哪个属性是 Server Push 的前提？**
> 8. 主类继承哪个类？覆写哪个方法？忘了 `setContent` 会怎样？
> 9. 四种布局的排列方式与典型用途？
> 10. 11 个组件分别是什么？
> 11. `setIcon()` 属于哪个组件的定制能力？资源用什么类型？
> 12. Server Push 的四步？
> 13. **跨线程更新 UI 必须用什么 API？**
> 14. 数据绑定依赖 Java 的什么规范？`commit()` 的作用？
> 15. 校验的三步？失败抛什么异常？
> 16. Vaadin 与 Bean Validation 如何打通？
> 17. **服务端有状态带来哪两个工程代价？**
> 18. Vaadin 6/7 与 Vaadin 10+ 的架构差异？
> 19. 什么场景最适合 Vaadin？什么场景不适合？

## 相关笔记

- **Vaadin**
- **服务端UI**
- **GWT**
- **Wicket**
- **JSF**
- **组件化**
- **WebSocket**
- **服务端推送**
- **数据绑定**
- **数据校验**
- [[Servlet]]
- **Jetty**

