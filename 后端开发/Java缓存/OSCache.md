---
title: OSCache
source: "OSCache.docx"
author: ""
tags:
  - 后端开发
  - Java
  - 缓存
  - OSCache
  - JavaEE
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 7318
---

# OSCache

> [!abstract] 全文主线
> 一份中文 Java Web 教材的第 11.2 节，讲 **[[OSCache]]** —— 一个**在 Web 层缓存 JSP 片段/整页/Java 对象**的开源组件（OpenSymphony 出品，早年 SSH 时代常用，现已停止维护）。
> 全章七个层次递进：**是什么 → 怎么装 → 标签库有哪几个 → 三要素（键/范围/持续）→ 标签怎么用 → 整页怎么拦（CacheFilter）→ 对象怎么存（Java API）**。

> [!warning] 学习定位（先想清楚要不要深究）
> OSCache 属于**历史技术**（与同期 Ehcache 竞争，后被 Ehcache / **Caffeine** 等取代）。复习价值在于：**JSP 片段缓存的设计思想**、**键-范围-有效期三要素模型**、**Filter 级整页缓存**——这些概念在今天的 **CDN**、页面片段缓存、[[Redis]] 缓存里仍然通用。具体 API 不必死记。

---

## 11.2 了解 OSCache

> [!tip] 章节定位
> 原文编号不完整：只有 `11.2`、`11.2.3`~`11.2.7`，中间用 ①②③ 罗列。下面的编号为便于复习补齐，**方括号内为原文未显式给出的编号**。

### [11.2.1] OSCache 解决什么问题

**核心机制**：通过**缓存 Web 层已处理过的 JSP 片段**解决问题。

**典型场景**（原文举的例子）：一个网站首页每 **1 小时**才变化一次 → 用 OSCache 把**第一个请求**生成的 HTML 片段缓存下来，后续请求直接取走，不必重复执行 JSP 渲染逻辑。

> [!note] 一句话本质
> **用空间换时间，把"每次都要算"变成"算一次、用多次"**。关键在于识别出"高频访问 + 低频变化"的内容。

### [11.2.2] 安装 OSCache

**三步**：

| 步骤 | 动作 | 落点 |
|---|---|---|
| ① | 放 `oscache.jar` | `/WEB-INF/lib/` |
| ② | 放 `oscache.properties` 和 `oscache.tld` | `/WEB-INF/classes/` |
| ③ | 在 `web.xml` 配标签库 | 见下方版本差异 |

`oscache.properties` **默认配置无需修改**即可使用。

> [!warning] web.xml 写法随 Servlet 规范版本而变（易错点）
> **Servlet 2.4 及以上**，`<taglib>` 必须包在 `<jsp-config>` 里：
> ```xml
> <jsp-config>
>  <taglib>
>   <taglib-uri>oscache</taglib-uri>
>   <taglib-location>/properties/oscache.tld</taglib-location>
>  </taglib>
> </jsp-config>
> ```
> **Servlet 2.3**，直接写 `<taglib>`，没有 `<jsp-config>` 外层：
> ```xml
> <taglib>
> <taglib-uri>oscache</taglib-uri>
> <taglib-location>/properties/oscache.tld</taglib-location>
> </taglib>
> ```
> 2.4 容器里忘了加 `<jsp-config>` 会直接报部署描述符校验失败。

**JSP 页面引入**：

```jsp
<%@ taglib uri="oscache" prefix="cache" %>
```

> [!info] 建议复习原文图表：11.2 节的"缓存前后耗时对比"示例页面
> 核心结论：该示例在同一页面里**并列执行**两段相同的一亿次循环，一段裸跑、一段包在 `<cache:cache>` 里，直接打印两者耗时。**第一次访问两者时间接近**（都要真算），**之后 cached 段耗时降到接近 0**——直观证明了"首次命中 miss、后续命中 hit"的行为。

### 11.2.3 考察 OSCache 标示符库（标签库）

| 标签 | 作用 |
|---|---|
| `<cache>` | **主标签**。标记一段具有缓存能力的 JSP 片段，负责管理**范围、键、持续**三件事 |
| `<usecache>` | 用在 `<cache>` **内部**，表示**强制启用**该标识符 |
| `<flush>` | **清除**缓存——可清特定缓存或全部缓存 |

> [!note] 记忆锚点
> 三个标签对应三种动作：**缓存（cache）/ 强制用（usecache）/ 清掉（flush）**。`flush` 是缓存体系必备的失效出口，没有它就只能等过期。

### 11.2.4 了解 OSCache 概念（三要素）

**每个缓存条目都有三个特征：键（key）、范围（scope）、持续（duration）**。前面的例子全是自动设置的（默认值）。

| 要素 | 默认值 | 含义与取舍 |
|---|---|---|
| **键** | 整个查询字符串 + 请求 URI | 缓存片段的主键。**设 key 是为了在多个 JSP 间共享缓存内存** |
| **范围** | `application` | `application`：全应用共享（默认）；`session`：每个用户各一份 |
| **持续** | **1 小时** | 到期后缓存刷新 |

**什么时候不必设 key**：单个页面里只有一个被缓存片段，且不打算共享 → 不用设。

**什么时候必须用 session 范围**（原文例子）：邮件应用里每个用户有**独特的邮件内容**，但新邮件**每小时才检索一次**。那么在一小时内的其余时间，用 `session` 范围缓存即可 —— 既避免重复检索，又保证每个用户看到自己的邮件。

> [!warning] 选错 scope 的后果（核心易错点）
> 把**用户私有数据**存进 `application` 范围 → **串号**（A 看到 B 的数据）。
> 把**全局公共数据**存进 `session` 范围 → **内存放大**（N 个用户 N 份相同副本）。
> 判断标准只有一条：**这份内容对所有用户是否完全一样？** 是 → application；否 → session。

### 11.2.5 缓存实例

**① 指定 key + 指定 scope**：

```jsp
<cache:cache key="foobar" scope="session">
<% // 自己的JSP代码内容 %>
</cache:cache>
```

**② 动态 key + 超时 + 强制刷新**：

```jsp
<cache:cache key="<%= product.getId() %>" time="1800" refresh="<%= needRefresh %>">
<% // 自己的JSP代码内容 %>
</cache:cache>
```

- `time="1800"`：缓存 1800 秒（30 分钟）
- `refresh`：布尔值，`true` 强制刷新
- **因为 OSCache 用 key 标识缓存内容，相同 key 被视为同一份缓存** → 用**动态 key**（如商品 id）才能按不同角色/需求返回不同缓存内容

**③ `time="-1"` 让缓存永不过期**：

```jsp
<cache:cache time="-1">
<% // 自己的JSP代码内容 %>
</cache:cache>
```

**④ 用 `duration` 设置超期时间**（支持带单位写法）：

```jsp
<cache:cache duration="10s">
<% // 自己的JSP代码内容 %>
</cache:cache>
```

**⑤ `mode="silent"` 让被缓存内容不写入响应**：

```jsp
<cache:cache mode='silent'>
<% // 自己的JSP代码内容 %>
</cache:cache>
```

> [!note] mode='silent' 的实际用途
> 内容**照常执行并被缓存**，但**不输出给客户端**。适合"为后续请求预热缓存"或"只为副作用（如统计）跑一遍"的场景。

**⑥ 时间 + 范围组合验证**（原文的实测输出，最能说明 scope 差异）：

```jsp
<%=new Date() %><br/>                                            <!-- 基准，永远实时 -->

<cache:cache key="timer" duration="10s">
<%=new Date() %>
</cache:cache><br/>                                              <!-- application 级 -->

<cache:cache key="timer" duration="10s" scope="session">
<%=new Date() %>
</cache:cache><br/>                                              <!-- session 级 -->
```

| 时刻 | 第 1 行（实时） | 第 2 行（application） | 第 3 行（session） |
|---|---|---|---|
| 首次 19:12:25 | 19:12:25 | 19:12:25 | 19:12:25 |
| 3 秒后刷新 | 19:12:39 | 19:12:36 | 19:12:36 |
| 10 秒后刷新 | 19:13:33 | 19:13:33 | 19:13:33 |
| **立刻开第二个会话** | 19:13:35 | **19:13:33**（未过期，复用） | **19:13:35**（新 session，重新生成） |

> [!warning] 这张表是全章最该记住的一组数据
> 关键在第 4 行：**同一时刻、同一个 key，application 缓存返回旧时间戳，session 缓存返回新时间戳**。因为第二个会话是一个新的 session，第 3 行的 session 级缓存对它不可见，必须重新生成；而第 2 行是 application 级，全应用共享，仍在 10 秒有效期内。
> 反过来说：**session 范围缓存的"省"只对同一会话生效**，并发用户一多，命中率会显著低于 application。

### 11.2.6 缓存过滤器 CacheFilter

**用途**：实现**页面级缓存**（区别于前面的片段级），主要针对需要生成 **PDF / 报表 / 图片**的动态页面。

> [!note] 为什么这类页面最该缓存
> 它们的特点是**单次生成成本极高**（查库 + 渲染 + 格式转换），而内容变化频率低。缓存收益 = 节省数据库交互 + 降低 Web 服务器 CPU 消耗，两边同时减压。

**三条硬规则**：

1. 通过 `web.xml` 配置决定缓存哪一个 / 哪一组页面，并可设置缓存属性
2. **只有 HTTP 响应码为 200（成功）的页面才会被缓存** —— 报错页、重定向、304 都不会进缓存
3. 可配 `time`（默认 3600 秒）与 `scope`（默认 application）

**配置示例**（注意将 pattern 换成目标页面）：

```xml
<filter>
  <filter-name>CacheFilter</filter-name>
  <filter-class>com.opensymphony.oscache.web.filter.CacheFilter</filter-class>
  <!-- 缓存时间是10s，默认是3600s -->
  <init-param>
    <param-name>time</param-name>
    <param-value>10</param-value>
  </init-param>
  <!-- 缓存范围是session，默认是application -->
  <init-param>
    <param-name>scope</param-name>
    <param-value>session</param-value>
  </init-param>
</filter>

<filter-mapping>
  <filter-name>CacheFilter</filter-name>
  <url-pattern>/HelloWorld.jsp</url-pattern>
</filter-mapping>
```

> [!warning] 原文存在前后不一致（照实标注，未替它圆过去）
> 注释写"确定对 **/testContent.jsp** 页面进行缓存"，而 `<url-pattern>` 实际写的是 **`/HelloWorld.jsp`**。二者不一致。
> 实际生效的是 `<url-pattern>` 的值。若照着注释去改/去测试 `testContent.jsp`，会发现缓存完全没生效——**这类"注释与配置不符"是排查缓存失效时的经典陷阱**。

### 11.2.7 缓存对象（Java API）

脱离 JSP 标签，直接用 Java 代码管理任意对象，需继承 **`GeneralCacheAdministrator`**。

**① 封装一个 BaseCache**：

```java
public class BaseCache extends GeneralCacheAdministrator {
    private int refreshPeriod;   // 过期时间
    private String keyPrefix;    // 关键字前缀

    public BaseCache(String keyPrefix, int refreshPeriod) {
        super();
        this.keyPrefix = keyPrefix;
        this.refreshPeriod = refreshPeriod;
    }

    // 添加缓存
    public void put(String key, Object value) {
        this.putInCache(this.keyPrefix + "_" + key, value);
    }

    // 删除被缓存对象
    public void remove(String key) {
        this.flushEntry(this.keyPrefix + "_" + key);
    }

    // 删除所有缓存对象
    public void removeAll(Date date) { this.flushAll(date); }
    public void removeAll()          { this.flushAll(); }

    public Object get(String key) throws Exception {
        try {
            return this.getFromCache(this.keyPrefix + "_" + key, this.refreshPeriod);
        } catch (NeedsRefreshException e) {
            this.cancelUpdate(this.keyPrefix + "_" + key);
            throw e;
        }
    }
}
```

**API 对照表**：

| 自定义方法 | 底层 API | 语义 |
|---|---|---|
| `put` | `putInCache(key, value)` | 写入缓存 |
| `get` | `getFromCache(key, refreshPeriod)` | 读取，**过期或不存在时抛 `NeedsRefreshException`** |
| `remove` | `flushEntry(key)` | 清除**单个**条目 |
| `removeAll` | `flushAll()` / `flushAll(date)` | 清空全部（可指定时间点） |
| — | `cancelUpdate(key)` | 取缓存失败后**回滚更新状态** |

> [!warning] `cancelUpdate` 这一步不能省（最易漏）
> `getFromCache` 抛 `NeedsRefreshException` 时，OSCache **已经把这个 key 标记为"正在更新"**。如果不调用 `cancelUpdate` 就离开，该 key 会**长时间卡在更新态**，导致后续所有请求都读到旧的或拿不到值。
> 正确写法就是原文那样：`catch` 里先 `cancelUpdate`，再把异常抛出去让上层决定如何重建。这是手写一个健壮 `BaseCache` 的关键。

**② 被缓存的实体 User**（标准 POJO，`toString` 里带 `accessTime`，便于观察缓存是否真的复用）：

```java
public String toString() {
    return "User info is : id=" + id + "  accessTime=" + accessTime.toString();
}
```

> [!tip] 这个 toString 设计得很聪明
> 打印 `accessTime`（对象创建时刻）而不是当前时间，**一眼就能看出拿到的对象是"新造的"还是"缓存里复用的"**——因为复用对象的 accessTime 不会变。测试缓存时建议都这么设计。

**③ 测试类**（循环 1000 次，每次读 key="100"，睡眠 1 秒）：

```java
BaseCache newsCache = new BaseCache("news", 120);   // 前缀 news，过期 120 秒
for (int i = 0; i < 1000; i++) {
    try {
        user = (User) newsCache.get("100");
    } catch (Exception e) {
        User news = new User(100);
        newsCache.put(news.getId() + "", news);      // miss 后现场重建并回填
    }
    System.out.println("<<" + i + ">>: " + user);
    if (i == 10) newsCache.remove("100");            // 第 10 次：清除单个
    if (i == 20) newsCache.removeAll();              // 第 20 次：清空全部
    Thread.sleep(1000);
}
```

**这段测试演示了三种失效**，务必分清：

| i | 操作 | 触发的失效类型 |
|---|---|---|
| 10 | `remove("100")` | **主动删除单条** → 下次 miss，重建，accessTime 变新 |
| 20 | `removeAll()` | **主动清空全部** → 同上 |
| 其他 | 无 | **自然过期**：`refreshPeriod=120` 秒 vs 每次睡眠 1 秒 → 约每 120 次循环过期一次 |

> [!warning] 原文代码的两个小瑕疵（照实标注）
> 1. **首次循环打印的是 `null`**：`catch` 块里构造并 `put` 了 `User`，但**没有赋值给 `user`**，所以第一次 `System.out.println(user)` 输出 `null`，从第二次起才有值。不影响缓存逻辑，但看着像 bug。
> 2. 注释写"每 10s 刷新一次缓存"，实际由 `i==10` / `i==20` 这两个**循环计数**触发，恰好因为每次睡眠 1s 才等价于"约每 10 秒一次"。**二者是巧合而非因果**，改睡眠时长就对不上了。

---

## 复习检查清单

> [!question] 自测
> 1. OSCache 的三个标签 `<cache>` / `<usecache>` / `<flush>` 各管什么？
> 2. 缓存三要素的**默认值**分别是什么？（键 / 范围 / 持续，一起背出来）
> 3. 什么情况下必须把 scope 设成 `session` 而不是 `application`？选错的后果是什么？
> 4. `time="-1"` 和 `duration="10s"` 分别怎么用？二者是什么关系？
> 5. `mode='silent'` 的语义是什么？典型用途？
> 6. **重点**：原文的"时间+范围"实测表，为什么**第二个会话**里 application 缓存返回旧时间、session 缓存返回新时间？
> 7. Servlet 2.4 与 2.3 的 taglib 配置写法差别在哪？漏写 `<jsp-config>` 会怎样？
> 8. CacheFilter **只缓存什么状态码**的响应？它的两个 init-param 及默认值是什么？
> 9. **重点**：为什么捕获 `NeedsRefreshException` 后**必须**调 `cancelUpdate`？不调会怎样？
> 10. `flushEntry` 与 `flushAll` 的区别？`flushAll(date)` 的 date 参数什么含义？
> 11. 测试类里三种缓存失效分别怎么触发？注释说的"每 10s"其实依赖什么巧合？
> 12. 原文 `/testContent.jsp` 注释与 `/HelloWorld.jsp` 配置不一致时，**实际生效的是哪个**？

## 相关笔记

- [[OSCache]]
- [[缓存]]
- **Ehcache**
- **Caffeine**
- [[JSP]]
- [[Servlet]]
- **Filter**
- **JavaEE**
- [[Redis]]
- **CDN**
- **应用层缓存**
