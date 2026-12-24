---
title: "Introduction to the Wicket Framework"
source: "bdc949069f20d4cf.txt"
author: ""
tags:
  - Java/Web框架
  - 组件化
  - Ajax
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 932
---

# Introduction to the Wicket Framework

> [!abstract] 全文主线
> 一篇 Wicket 入门文，按"是什么 → 搭建 → HelloWorld → 组件模型"展开：
> **① `1.` 面向组件的服务器端 Web 框架**，用桌面 UI 的模式简化 Web 开发；**只用 Java 代码 + XHTML**，**不需要 JavaScript，也不需要 XML 配置文件**；在请求-响应周期上提供抽象层 → **② `2.` Setup** → **③ `3.` HelloWorld Wicket**（`WebApplication` 子类作主入口；**Java 文件与 HTML 文件同名同目录**；`web.xml` 加 filter；打 war 部署，访问 `http://localhost:8080/HelloWorld/`）→ **④ `4.` Wicket Components**（**组件 = Java 类 + HTML 标记 + 模型 的三元组**；模型是访问数据的 **facade**；Ajax 示例：dropdown + label）。
> 一句话记忆：**Wicket = 服务端组件化框架；一个组件 = Java 类 + HTML 标记 + Model 三元组；HTML 用 `wicket:id` 与 Java 绑定，无需 JS 与 XML 配置。**

> [!info] 原文结构说明
> 语料保留了编号 `1 / 2 / 3 / 4` 与要点文字，**示例代码与 HTML 在抽取中丢失**。
> 本笔记**逐节展开、不合并编号**；代码按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论（无 JS、无 XML 配置、三元组、同名同目录、`setOutputMarkupId`、`target.add()`）原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | **面向组件**的服务器端 Web 框架；只用 Java + XHTML；**不需要 JS 与 XML 配置** |
| 2 | Setup | 引入依赖 |
| 3 | HelloWorld Wicket | `WebApplication` 子类入口；Java 与 HTML **同名同目录**；`web.xml` 加 filter |
| 4 | Wicket Components | **Java 类 + HTML 标记 + 模型** 三元组；Ajax 示例 |

---

### 1 概述

> [!note] 原文要点（原样保留，逐条）
> **Wicket 是 Java 服务器端面向 Web 组件的框架，旨在通过引入桌面 UI 开发中已知的模式来简化 Web 界面的构建。**
> **使用 Wicket，它可以只用 Java code 和符合 XHTML 的 HTML 来构建 Web 应用程序。不需要 JavaScript，也不需要 XML 配置文件。**
> **它在整个请求响应周期中提供了一个层，以避免在低级别工作，并允许开发人员专注于业务逻辑。**

| 要素 | 说明 |
|---|---|
| 运行位置 | **服务器端（server-side）** |
| 编程范式 | **面向组件（component-oriented）** |
| 设计灵感 | **引入桌面 UI 开发中已知的模式**（如 Swing 的组件、事件监听）来简化 Web 界面构建 |
| 技术构成 | **只用 Java code + 符合 XHTML 的 HTML** |
| **不需要** | **不需要 JavaScript，也不需要 XML 配置文件**（原文明确两点） |
| 抽象层次 | 在**整个请求响应周期**中提供**一个层**，**避免在低级别工作**（不用碰 `HttpServletRequest`、URL 拼接、状态管理），让开发者**专注于业务逻辑** |

> [!note] 核心考点：三句话定位
> 1. **面向组件** —— 页面 = 组件树；每个组件有 Java 类 + HTML 片段 + 模型。与 Struts/Spring MVC 的"**面向动作**（Action/Controller）"形成对照。
> 2. **桌面 UI 模式** —— 组件有状态、有事件监听器（`onClick`、`onUpdate`），像写 Swing 一样写 Web。
> 3. **零 JS / 零 XML 配置** —— 连 **Ajax 都由框架生成 JS**（见第 4 节），配置文件只需要 `web.xml` 里一个 filter（见第 3 节）。

**与主流 MVC 框架的范式对比**：

| 维度 | Wicket（面向组件） | Spring MVC / Struts（面向动作） |
|---|---|---|
| 抽象单位 | **组件**（Component） | **Controller / Action** |
| 状态 | **有状态**（组件持有状态，存在 session） | 无状态（请求驱动） |
| HTML | **与 Java 组件一一绑定**（`wicket:id`） | 模板 + 表达式（`${}` / Thymeleaf） |
| 事件 | **事件监听器**（`onClick`） | 请求映射（`@GetMapping`） |
| Ajax | **框架生成 JS** | 需自己写 JS |
| 配置文件 | **不需要 XML 配置**（除 web.xml 的 filter） | 通常需要 |

> [!warning] 易错点
> "不需要 JavaScript" 指的是**开发者不必手写 JS**，而不是"页面不含 JS"——Wicket 的 Ajax 行为会**自动生成并注入 JS**（第 4 节可见）。
> 另外"不需要 XML 配置文件"指没有 Struts 那样的 `struts.xml` / Spring 的 bean 配置；**`web.xml` 仍需要一个 filter 声明**（原文 3. 明确要求）。

---

### 2 Setup

> [!info] 说明
> 原文仅有 `2. Setup` 标题（依赖文本在抽取中丢失）。以下为复习用补全。

> [!note] 补充：Maven 坐标
> ```xml
> <dependency>
>     <groupId>org.apache.wicket</groupId>
>     <artifactId>wicket-core</artifactId>
>     <version>10.1.0</version>
> </dependency>
> ```
> | 要素 | 值 |
> |---|---|
> | groupId | `org.apache.wicket` |
> | artifactId | **`wicket-core`** |
> | 产出自 | **Apache Wicket**（原为 JavaOne 获奖框架，现为 Apache 顶级项目） |
> | 可选扩展 | `wicket-extensions`（更多组件）、`wicket-auth-roles`（权限）、`wicket-spring`（Spring 集成） |

> [!warning] 易错点
> Wicket 是**有状态**框架，组件状态通常存 **session**。
> 集群部署时需要 **session 复制 / 粘性会话 / 外部 session 存储**（如 Redis），否则会出现"刷新一下状态丢失"。

---

### 3 HelloWorld Wicket

> [!note] 原文要点（原样保留，逐条）
> **Wicket 会使用如下类（继承自 `WebApplication`）作为主入口。**
> **创建一个 web 页面的方法：创建一个同名的 java 文件和 HTML 文件并将它们放在同一目录下。额外的配置只有在需要更改默认配置时才起作用。**
> **在 `web.xml` 中加入 filter 定义。**
> **通过 mvn 去构建一个 war 包，将其部署到 servlet 容器后即可运行。通过 `http://localhost:8080/HelloWorld/` 可访问。**

#### ① 应用主入口

```java
// 补充：主入口类，继承自 WebApplication
import org.apache.wicket.protocol.http.WebApplication;

public class HelloWorldApplication extends WebApplication {   // ① 继承 WebApplication

    @Override
    public Class<? extends Page> getHomePage() {
        return HelloWorldPage.class;          // ② 指定首页
    }
}
```

| 要点 | 说明 |
|---|---|
| 基类 | **`WebApplication`** |
| 角色 | **主入口（main entry point）** |
| 必须实现 | **`getHomePage()`** —— 返回首页的 `Page` 类 |

#### ② 创建页面的方法（本节最关键的约定）

> [!note] 核心考点（原文明确，必考）
> **创建一个 web 页面的方法：创建一个同名的 java 文件和 HTML 文件，并将它们放在同一目录下。**
> **额外的配置只有在需要更改默认配置时才起作用。**

```
src/main/java/com/example/HelloWorldPage.java      ← Java 文件
src/main/java/com/example/HelloWorldPage.html      ← HTML 文件（同名、同目录！）
```

| 要素 | 规则 |
|---|---|
| 文件对 | `XxxPage.java` + **`XxxPage.html`** |
| 命名 | **同名**（仅扩展名不同） |
| 位置 | **同一个目录下** |
| 配置 | **不需要额外配置**（默认约定自动配对）；只有**需要更改默认配置时**才起作用 |

> [!warning] 易错点
> ① HTML 文件**必须与 Java 类同包同目录**——Wicket 用 **classpath 资源查找**定位它。放在 `webapp/` 下会报 "Markup not found"。
> ② Maven 默认**只打包 `src/main/resources` 下的资源**，`src/main/java` 下的 `.html` 需要额外配置 `<resources>` 才能被打进 war（否则本地能跑、打 war 后 404）。这是 Wicket + Maven 的经典坑。
> ③ 文件名**大小写必须一致**（Linux 部署时尤其致命）。

```xml
<!-- 补充：让 Maven 打包 src/main/java 下的 .html -->
<build>
    <resources>
        <resource>
            <directory>src/main/java</directory>
            <includes><include>**/*.html</include></includes>
        </resource>
        <resource>
            <directory>src/main/resources</directory>
        </resource>
    </resources>
</build>
```

#### ③ `web.xml` 中的 filter

```xml
<!-- 补充：web.xml 中的 filter 定义 -->
<filter>
    <filter-name>wicket.helloworld</filter-name>
    <filter-class>org.apache.wicket.protocol.http.WicketFilter</filter-class>
    <init-param>
        <param-name>applicationClassName</param-name>
        <param-value>com.example.HelloWorldApplication</param-value>
    </init-param>
</filter>
<filter-mapping>
    <filter-name>wicket.helloworld</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

| 要素 | 说明 |
|---|---|
| Filter 类 | **`WicketFilter`** |
| 关键 `init-param` | **`applicationClassName`** 指向你的 `WebApplication` 子类 |
| 映射 | 通常 `/*` |

#### ④ 构建与访问

| 步骤 | 说明 |
|---|---|
| 构建 | **通过 mvn 去构建一个 war 包**（`mvn package`） |
| 部署 | **将其部署到 servlet 容器**（Tomcat 等） |
| 访问 | **`http://localhost:8080/HelloWorld/`** |

> [!note] 核心考点
> 访问 URL 末尾的 **`/HelloWorld/`** 是 **war 的上下文路径**（由部署决定），其后的路径由 Wicket 处理（首页即 `getHomePage()` 指定的页面）。
> Wicket 的 URL 通常是**可书签化（bookmarkable）**的，形如 `?page=...` 或挂载后的 `/mount/path`。

> [!warning] 易错点
> 忘了 `applicationClassName` 参数 → 启动报 "**Application class not found**"。
> 另外 war 部署到 Tomcat 时，上下文名取决于 war 文件名（`HelloWorld.war` → `/HelloWorld`）。

---

### 4 Wicket Components

> [!note] 原文要点（原样保留，逐条）
> **Wicket 中的组件是由 Java 类、HTML 标记和模型组成的三元组。模型是组件用来访问数据的 facade。这种结构可以很好地分离关注点，通过将组件与以数据为中心的操作解耦，可以提高代码的重用性。**
> **Eg：加入一个 Ajax 特性到组件中，页面由两部分组成：dropdown 和 label。随着 dropdown 的变化，label 会被更新。**
> **Html：**
> **Java 代码创建 label。Label 的第一个参数对应 html 中 `wicket:id`。第二个参数是组件模型，它用于包装组件中显示的基础数据。`setOutputMarkupId` 方法使组件可以通过 Ajax 进行修改。**
> **`DropDownChoice` 的创建类似 `Label`，它的第三个参数表示 dropdown 中列表名称。通过覆盖 `AjaxFormComponentUpdatingBehavior` 的 `onUpdate` 回调方法去更新 label 模型；一旦发出 Ajax 请求，之后通过 `address.setAddress` 方法去更新 label 组件，最后调用 `target.add()` 去刷新 Label 组件。**

#### ① 组件三元组（本节最核心的概念）

> [!note] 核心考点（原文明确，必考）
> **Wicket 中的组件 = Java 类 + HTML 标记 + 模型（Model）的**三元组（triplet）**。**

| 组成 | 作用 |
|---|---|
| **Java 类** | 组件的行为（渲染逻辑、事件处理） |
| **HTML 标记（markup）** | 组件的外观（XHTML 片段，用 `wicket:id` 标记） |
| **模型（Model）** | **组件用来访问数据的 facade** |

**模型为什么是 facade**：

| 要点 | 说明 |
|---|---|
| 定义 | **模型是组件用来访问数据的 facade（门面）** |
| 作用 | 组件**不直接持有数据**，而是通过一个统一的 `IModel` 接口**间接**读写 |
| 好处 ① | **很好地分离关注点** |
| 好处 ② | **将组件与以数据为中心的操作解耦** |
| 好处 ③ | **提高代码的重用性** |

> [!note] 核心结论
> 因为组件只依赖 `IModel` 接口，**同一个组件换个 Model 就能显示不同来源的数据**（`Model.of("常量")` / `PropertyModel`（取对象属性）/ `LoadableDetachableModel`（按需加载并 detach））。
> 这就是"**解耦 → 复用**"的具体机制。

#### ② Ajax 示例：dropdown + label

> [!note] 原文要点
> 页面由两部分组成：**dropdown** 和 **label**。**随着 dropdown 的变化，label 会被更新。**

**HTML**（原文有 `Html:` 段，内容丢失）：

```html
<!-- 补充：HTML 模板 -->
<select wicket:id="addresses"></select>       <!-- dropdown -->
<span wicket:id="address"></span>             <!-- label -->
```

**Java 代码**：

```java
// 补充：Java 创建 label 与 dropdown
// ① Label：第一个参数是 wicket:id，第二个参数是模型
Label address = new Label("address", new PropertyModel<>(this, "selectedAddress.name"));
address.setOutputMarkupId(true);    // ② 使组件可以通过 Ajax 进行修改（必须有！）
add(address);

// ③ DropDownChoice：第三个参数表示 dropdown 中列表名称
DropDownChoice<Address> addresses = new DropDownChoice<>(
        "addresses",                                   // wicket:id
        new PropertyModel<>(this, "selectedAddress"),  // 模型
        addressList                                    // 第三个参数：下拉列表项
);

// ④ 覆盖 AjaxFormComponentUpdatingBehavior 的 onUpdate 回调
addresses.add(new AjaxFormComponentUpdatingBehavior("change") {
    @Override
    protected void onUpdate(AjaxRequestTarget target) {
        // 一旦发出 Ajax 请求 → 更新 label 模型
        address.setDefaultModelObject(...);            // 或用 address.setAddress 之类更新
        // ⑤ 最后调用 target.add() 刷新 Label 组件
        target.add(address);
    }
});
add(addresses);
```

**逐条对照原文要点**：

| 原文要点 | 说明 |
|---|---|
| **Label 的第一个参数对应 html 中 `wicket:id`** | `new Label("address", ...)` 绑定到 `<span wicket:id="address">` |
| **第二个参数是组件模型，用于包装组件中显示的基础数据** | 第二个参数传 `IModel`（如 `PropertyModel`） |
| **`setOutputMarkupId` 方法使组件可以通过 Ajax 进行修改** | **必须调用**，否则 HTML 里没有 id，Ajax 无法定位并替换它 |
| **`DropDownChoice` 的创建类似 `Label`** | 同样：第 1 参 wicket:id，第 2 参模型 |
| **它的第三个参数表示 dropdown 中列表名称** | 第 3 参 = 下拉选项列表（`List<Address>`） |
| **覆盖 `AjaxFormComponentUpdatingBehavior` 的 `onUpdate` 回调方法** | 用匿名内部类覆写 `onUpdate(AjaxRequestTarget)` |
| **一旦发出 Ajax 请求，之后通过 `address.setAddress` 方法去更新 label 组件** | 在 `onUpdate` 里更新 label 的模型数据 |
| **最后调用 `target.add()` 去刷新 Label 组件** | `target.add(component)` 把组件加入 Ajax 响应，浏览器端刷新它 |

> [!warning] 易错点（Ajax 场景第一号错误）
> **忘了 `setOutputMarkupId(true)`** → HTML 里不生成 `id` 属性 → Ajax 响应回来了但**页面无变化**（**不报错，最难排查**）。
> 任何要被 `target.add()` 刷新的组件，都**必须**先 `setOutputMarkupId(true)`。

> [!warning] 易错点 2
> **必须 `target.add()` 才刷新**——只改模型不改 target，服务端数据变了但**浏览器不更新**。
> 另外 `AjaxFormComponentUpdatingBehavior("change")` 里的事件名（`"change"`）要与 HTML 事件匹配；写错则不触发。

**`wicket:id` 绑定机制小结**：

| 环节 | 规则 |
|---|---|
| HTML | 用 **`wicket:id="xxx"`** 标记元素 |
| Java | 组件构造器的**第一个参数** = 同一个字符串 |
| 匹配 | 父子组件的 id 构成**组件树**；不匹配会抛 "Component not found" |

> [!question] 自测
> 1. Wicket 的编程范式？灵感来源？
> 2. "不需要 JavaScript / XML 配置"准确含义是什么？
> 3. 应用主入口继承哪个类？必须实现什么方法？
> 4. **创建页面的约定是什么（文件名、位置）？**
> 5. `web.xml` 里要配什么？关键 init-param 叫什么？
> 6. 访问 URL 是什么？
> 7. **组件三元组是哪三个？模型的作用？**
> 8. Label 的两个参数分别是什么？
> 9. **`setOutputMarkupId` 的作用？忘了会怎样？**
> 10. `DropDownChoice` 的第三个参数是什么？
> 11. Ajax 更新要覆写哪个回调？最后调用什么刷新？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

| API / 类型 | 作用 |
|---|---|
| `WebApplication` | 应用主入口基类 |
| `getHomePage()` | 指定首页 |
| `WebPage` / `Page` | 页面基类 |
| `Component` | 所有组件的基类 |
| `Label(id, model)` | 文本标签 |
| `DropDownChoice(id, model, list)` | 下拉选择 |
| `TextField` / `TextArea` / `CheckBox` | 表单组件 |
| `Form` / `Button` | 表单与按钮 |
| `Link` / `AjaxLink` | 链接（普通 / Ajax） |
| `ListView` / `DataView` | 列表/表格重复组件 |
| `RepeatingView` | 动态重复容器 |
| **`setOutputMarkupId(true)`** | **允许被 Ajax 更新**（必考） |
| `IModel<T>` | 模型接口 |
| `Model.of(value)` | 常量模型 |
| `PropertyModel<>(obj, "prop")` | 属性模型（按属性名反射读写） |
| `CompoundPropertyModel` | 复合模型（子组件按 id 自动取属性） |
| `LoadableDetachableModel` | 可分离模型（`load()` 按需加载，用完释放） |
| `AjaxRequestTarget` | Ajax 目标：`target.add(component)` |
| `AjaxFormComponentUpdatingBehavior("change")` | 表单组件的 Ajax 行为 |
| `AjaxEventBehavior("click")` | 事件的 Ajax 行为 |
| `FeedbackPanel` | 反馈消息面板 |

**常用 `wicket:id` 规则**：

| 规则 | 说明 |
|---|---|
| HTML 标记 | `wicket:id="xxx"` |
| Java 组件 | `new Xxx("xxx", model)` |
| 必须一一对应 | 不匹配 → 抛异常 |
| 组件树 | 父子嵌套形成层级 |

---

### 补充 B 组件树与页面结构

> [!note] 补充
> 帮助建立"面向组件"的整认知。

```mermaid
flowchart TD
    A["Page（页面）"] --> B["Form（表单）"]
    B --> C["DropDownChoice 'addresses'<br/>Java 类 + HTML select + PropertyModel"]
    B --> D["Label 'address'<br/>Java 类 + HTML span + PropertyModel"]
    C -->|"onUpdate: 更新模型"| E["target.add(label)"]
    E -->|"只刷新 label 的 HTML 片段"| D
```

> [!note] 核心结论
> **Wicket 的 Ajax 不是"返回 JSON 再自己拼 DOM"，而是"服务端重新渲染组件片段，通过 Ajax 响应整块替换 HTML"。**
> 因此开发者**不写 JS**：只管改模型 + `target.add(组件)`，框架负责生成 JS、请求、替换 DOM。
> 这正是第 1 节"不需要 JavaScript"的技术兑现。

---

### 补充 C 与同类 Web 框架对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 框架 | 范式 | 状态 | 视图 | 与 Wicket 的关键差异 |
|---|---|---|---|---|
| **Wicket** | **面向组件** | **有状态**（session） | Java + XHTML（`wicket:id`） | 桌面 UI 模式、Ajax 无需 JS；状态存 session |
| JSF | **面向组件** | 有状态 | Facelets + 组件库 | Java EE 官方规范；更重、生态（PrimeFaces）更大 |
| Tapestry | **面向组件** | 有状态 | HTML + 注解 | 与 Wicket 理念最接近 |
| Spring MVC | **面向动作** | 无状态 | Thymeleaf / JSP / FreeMarker | **主流**；REST 友好、易测试 |
| Vaadin | **面向组件（服务端 UI）** | 有状态 | **纯 Java 写 UI**（无 HTML） | 见 **Vaadin**；比 Wicket 更彻底地屏蔽 HTML |
| GWT | 面向组件（编译成 JS） | 客户端 | Java → JS | 已式微 |

**选型结论**：

1. 想要**桌面式开发体验**、不想写 JS、页面交互复杂但团队偏后端 → **Wicket**。
2. 要 RESTful、无状态、易水平扩展、前后端分离 → **Spring MVC / Spring Boot + 前端框架**。
3. 在 Java EE 规范体系内要组件化 → **JSF**。
4. 连 HTML 都不想写 → **Vaadin**。

**Wicket 的固有代价**：

| 代价 | 说明 |
|---|---|
| **有状态** | 组件状态存 session → **内存占用高**、**集群部署需 session 复制** |
| URL 不够 RESTful | 页面状态编码在 URL/会话中，可书签性弱于 REST |
| 前后端分离困难 | 强耦合服务端渲染，不适合 SPA |
| 学习曲线 | 组件树、模型、生命周期概念较多 |
| 生态规模 | 小于 Spring 生态 |

> [!warning] 易错点汇总
> 1. **`setOutputMarkupId(true)` 忘了** → Ajax 无效果（静默）。← 最易错
> 2. **HTML 与 Java 不同目录/不同名** → "Markup not found"。
> 3. **Maven 未打包 `src/main/java` 下的 `.html`** → 本地 OK、war 部署后 404。
> 4. **`wicket:id` 不匹配** → 抛 Component not found。
> 5. **忘了 `target.add()`** → 服务端数据变了但页面不更新。
> 6. **集群部署未处理 session** → 状态随机丢失。

> [!info] 记忆锚点
> 建议自己画一张"Wicket 组件三元组图"：
> `Java 类（Label） ⟷ wicket:id ⟷ HTML 标记（<span>）`，下方挂 `Model（IModel 门面）`，右侧接 `AjaxRequestTarget`。
> 核心结论：**Wicket 用"组件 + 模型"把 Web 变成了桌面 GUI 编程；数据访问一律走 Model 门面，这是它复用性的来源；Ajax 只需 `setOutputMarkupId` + `target.add`。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. Wicket 的编程范式与灵感来源？
> 2. 它宣称不需要哪两样东西？准确含义是什么？
> 3. 它在请求响应周期上提供什么？目的是什么？
> 4. Maven artifactId 是什么？
> 5. **有状态带来什么部署上的注意点？**
> 6. 应用主入口继承哪个类？必须实现哪个方法？
> 7. **创建页面的三条约定（Java 文件、HTML 文件、位置）？**
> 8. Maven 打包时有什么经典坑？如何解决？
> 9. `web.xml` 配哪个 filter？关键 init-param 叫什么？
> 10. 示例的访问 URL 是什么？
> 11. **组件三元组是什么？模型为什么是 facade？**
> 12. 这种结构带来哪三个好处？
> 13. `Label` 的两个参数分别是什么？
> 14. **`setOutputMarkupId` 的作用？忘了的后果？**
> 15. `DropDownChoice` 第三个参数是什么？
> 16. Ajax 更新覆写哪个类的哪个方法？如何刷新组件？
> 17. **Wicket 的 Ajax 与 REST 返回 JSON 的方式有什么本质区别？**
> 18. Wicket 相对 Spring MVC 的优劣？

## 相关笔记

- **Wicket**
- **面向组件**
- **Web框架**
- [[Ajax]]
- [[MVC]]
- **模型层**
- **会话状态**
- **XHTML**
- **JSF**
- **Vaadin**
- **Tapestry**
- **Servlet Filter**

