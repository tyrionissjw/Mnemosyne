---
title: Ehcache Cache Server User Guide
source: "9fc01e77600be5db.txt"
author: "Software AG"
tags:
  - 后端开发
  - Java
  - Ehcache
  - REST
  - SOAP
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 29
status: 精读完成
rating: 重点复习
source_chars: 36804
---

# Ehcache Cache Server User Guide

> [!abstract] 全文主线
> Ehcache Cache Server 2.10.4 把单例 `CacheManager` 暴露成语言无关的 REST 与 SOAP 服务。部署形态有 WAR 和内嵌 GlassFish 的 standalone server；运维通过 JMX；扩容通过按 key 分区、负载均衡与节点复制；安全默认未启用，必须由 Web 容器或 WS-Security 补齐。

> [!warning] 时效与兼容性
> 文档发布于 2017-04，要求 Java 5/6、Servlet 2.5，并使用 GlassFish V2/V3、Tomcat 6、Jetty 6、Python 2 `urllib2`、XWSS 3.0 等历史组件。所有版本、端口与兼容结论仅用于复习旧系统。

---

## 第1章 About Cache Server（p5）

### What is Cache Server?（p6）

Cache Server 有两种发布形态：

| 形态 | 内容 | 运行位置 |
|---|---|---|
| WAR | Web 应用模块 | 部署到外部 Web Container |
| Standalone | 完整目录、内嵌 GlassFish V3、启停脚本 | 独立进程 |

提供两套语言无关 API：

- RESTful resource-oriented API。
- W3C SOAP Web Service。

> [!warning] BigMemory 兼容边界
> 文档明确：Cache Server 只与 **BigMemory 4.0 之前**版本配合，不支持 BigMemory 4.0 及以上。

---

## 第2章 Installing the Cache Server Module（p7）

### Requirements（p8）

| 项目 | 要求/已测试组合 |
|---|---|
| Java | Java 5 或 6 |
| Web Container | Servlet 2.5 |
| 已测试容器 | GlassFish V2/V3、Tomcat 6、Jetty 6 |
| Standalone | 自带内嵌 GlassFish |

### Downloading（p8-p9）

SourceForge 分发包含：

- `ehcache-server`：WAR，部署到自己的容器。
- `ehcache-standalone-server`：独立目录 + GlassFish V3 + shell scripts。

Maven WAR：

```xml
<dependency>
  <groupId>net.sf.ehcache</groupId>
  <artifactId>ehcache-server</artifactId>
  <version>enter_version_here</version>
  <type>war</type>
</dependency>
```

只嵌入 jar：

```xml
<dependency>
  <groupId>net.sf.ehcache</groupId>
  <artifactId>ehcache-server</artifactId>
  <version>enter_version_here</version>
  <type>jar</type>
  <classifier>jaronly</classifier>
</dependency>
```

`jaronly` 排除 `META-INF`、`WEB-INF` 和 `ehcache.xml`，项目必须自己提供这些配置。

### Installing the WAR File（p9）

按容器说明部署 WAR，或用 Maven WAR Plugin 集成。WAR 内容器配置：

| 文件 | 容器 |
|---|---|
| `sun-web.xml` | GlassFish V2/V3 |
| `jetty-web.xml` | Jetty V5/V6 |
| 无专用文件 | Tomcat V6，原文称通过全部集成测试 |

#### Configuring the Web Application（p9）

1. 展开 WAR。
2. 编辑 `web.xml`。
3. 按需注释 REST 或 SOAP 服务声明。
4. 编辑 `WEB-INF/classes/ehcache.xml` 配置 Cache。

> [!warning] 原文复制错误
> “Disabling the SOAP Web Service” 下仍写“Comment out the RESTful web service section”，应是注释 SOAP 对应配置，不能两次都删除 REST 段。

### Using the Cache Server with WebLogic（p9-p10）

文档测试 WebLogic **10.3.2**，内置 SOAP 库不兼容。选择之一：在 `web.xml` 禁用 SOAP；或：

1. 解压 `ehcache-server.war` 到 `ehcache` 目录。
2. 删除：`jaxws-rt-2.1.4.jar`、`metro-webservices-api-1.2.jar`、`metro-webservices-rt-1.2.jar`、`metro-webservices-tools-1.2.jar`。
3. 把目录部署到 WebLogic。
4. 用 SoapUI 从 `http://<hostname>:<port>/ehcache/soap/EhcacheWebServiceEndpoint?wsdl` 建项目。

> [!warning] 升级风险
> 删除 WAR 内依赖是特定旧版 WebLogic 的兼容方案；对其他版本照搬可能造成缺类或协议实现不一致。

### Installing the Standalone Server（p10-p11）

快速启动：

```bash
bin/start.sh
bin/stop.sh
```

默认：HTTP `8080`；JMX `8081`；REST 与 SOAP 都启用；使用 WAR 示例 `ehcache.xml`。配置文件仍在 `war/web.xml`。

#### Starting and Stopping the Standalone Server（p10）

##### Using Commons Daemon jsvc（p10-p11）

`jsvc` 在 Unix（Linux、Solaris、macOS）创建 daemon，启动后返回并写 PID 文件；需安装 Apache Commons Daemon 原生二进制，源码包为 `bin/jsvc.tar.gz`。

| 操作 | 脚本 |
|---|---|
| start | `daemon_start.sh` |
| stop | `daemon_stop.sh` |

| 信号 | 编号 | 效果 |
|---|---:|---|
| HUP | 1 | 重启服务器 |
| INT | 2 | 中断服务器 |
| KILL | 9 | 直接杀进程，无机会有序关闭 |
| TERM | 15 | 有序停止 |

> [!warning] 关闭语义
> KILL/SIGKILL 不执行清理，可能使持久化或正在写入的数据处于不完整状态；运维应优先 TERM 或 stop 脚本。

##### Executable jar（p11）

```bash
# Unix
java -jar ../lib/ehcache-standalone-server-0.7.jar 8080 ../war

# Windows（原文形式）
java -jar ..\lib\ehcache-standalone-server-0.7.jar 8080 ..\war
```

参数依次是 HTTP 端口和 WAR 目录。版本号 `0.7` 与指南产品版本 `2.10.4` 不同，是 standalone server 包自身版本示例。

---

## 第3章 Monitoring the Cache Server（p13）

### About Monitoring the Cache Server（p14）

Cache Server 把 Ehcache MBeans 注册到平台 `MBeanServer`。远程开放、认证和加密由 Web/Application Server 负责，需按容器文档配置。

### Remotely Monitoring the Standalone Server with JMX（p14）

Standalone 自动把 MBeanServer 暴露在 **HTTP 监听端口 + 1**：

```text
HTTP 8080 → JMX 8081
HTTP 8685 → JMX 8686
```

JConsole 操作：

1. 启动 JConsole。
2. Remote 填 `host:JMX-port`。
3. Connect。
4. 打开 MBeans 页。
5. 展开 `net.sf.ehcache`，查看 CacheStatistics 等 MBean。

> [!info] 建议复习原书图表：p14 CacheStatistics MBeans in JConsole
> 核心结论是 Cache Server 自动注册 Ehcache MBean；真正能否远程连接仍取决于容器 JMX 暴露与安全配置。

---

## 第4章 Using the RESTful Services（p15）

### About RESTful Web Services（p16）

- 操作由 HTTP method 表达：`GET`、`HEAD`、`PUT/POST`、`DELETE`，URI 不携带方法名。
- 资源范围由 URI path 表达。
- `OPTIONS` 返回描述 URI、输入和输出的 WADL。
- 实现基于 JSR-311 与 Jersey。

> [!note] 资源式设计
> 同一路径 `/cache/key` 上用 method 区分读取、写入和删除；不要设计 `/getElement`、`/deleteElement` 这类动词 URI。

### The RESTful Web Services API（p16）

API 暴露一个通常由 `ehcache.xml` 或 IoC 容器配置的**单例 CacheManager**，不支持多个 CacheManager。URI 模板中的 `{cache}`、`{element}` 用实际值替换，状态码与 Header 遵循 HTTP 约定。

### CacheManager Resource Operations（p16）

| Method | Path | 操作 |
|---|---|---|
| `OPTIONS` | `/` | 返回 CacheManager 操作 WADL |
| `GET` | `/` | 列出 CacheManager 内 Cache |

> [!warning] 原文排版损坏
> 语料写成 `OPTIONS /{cache}}`、`GET} /`；按章节“CacheManager Resource”及后续层级，应理解为根资源操作，原始符号明显损坏。

### Cache Resource Operations（p16-p17）

| Method | Path | 操作 |
|---|---|---|
| `OPTIONS` | `/{cache}` | 返回 Cache 操作 WADL |
| `HEAD` | `/{cache}` | 返回 GET 会有的元数据 Header，无 body |
| `GET` | `/{cache}` | 获取 Cache 表示，含配置与统计 |
| `PUT` | `/{cache}` | 用默认 Cache 配置创建 |
| `DELETE` | `/{cache}` | 删除 Cache |

### Element Resource Operations（p17）

| Method | Path | 操作 |
|---|---|---|
| `OPTIONS` | `/{cache}/{element}` | 返回 Element 操作 WADL |
| `HEAD` | `/{cache}/{element}` | 获取 GET 对应元数据 Header，无 body |
| `GET` | `/{cache}/{element}` | 获取元素值 |
| `PUT` | `/{cache}/{element}` | 写入元素 |
| `DELETE` | `/{cache}/{element}` | 删除元素 |
| `DELETE` | `/{cache}/*` | 调用 `cache.removeAll()` |

PUT 默认继承 Cache TTL；请求头 `ehcacheTimeToLiveSeconds` 可覆盖，取值 **0..2147483647**，`0` 表示 eternal。

> [!warning] 原文重复
> 元素操作表连续列了两次 `HEAD /{cache}/{element}`，分别说“同 GET 元数据 Header”和“获取元素元数据”，本质是同一个 HEAD 语义，不是两个独立端点。

### Resource Representations（p18）

REST 交换的是资源表示。PUT Element 时应设置 `Content-Type`，服务端用 `MimeTypeByteArray` 同时保存 `byte[]` 与 MIME 类型，供后续 GET 使用。

#### Element Resource Representations（p18）

| MIME | 表示 |
|---|---|
| `text/plain` | 纯文本 |
| `text/xml` | XML（原文引用 RFC 3023） |
| `application/json` | JSON（原文引用 RFC 4627） |
| `application/x-java-serialized-object` | Java 序列化对象 |

复制进入 Cache Server 的 Java 对象可能没有 MIME；服务端会检查 Element 推断表示。能 PUT 到服务器的对象必须可序列化，才能参与缓存集群分发。

### RESTful Code Samples（p18）

#### Curl Code Samples（p18-p19）

```bash
# WADL
curl --request OPTIONS http://localhost:8080/ehcache/rest/sampleCache2/2

# 只取响应头
curl --head http://localhost:8080/ehcache/rest/sampleCache2/2

# 从 stdin PUT 文本到 key=3
printf "Hello World" | curl -S -T - \
  -H "Content-Type: text/plain" \
  http://localhost:8080/ehcache/rest/sampleCache2/3

# GET key=2
curl http://localhost:8080/ehcache/rest/sampleCache2/2
```

原文 HEAD 样例返回 `200 OK`、`Last-Modified`、`ETag`、`Content-Type`、`Content-Length` 等 Header；PUT 样例响应 `201 Created` 与 `Location`。

#### Ruby Code Samples（p19）

```ruby
require 'rubygems'
require 'open-uri'
require 'rexml/document'
response = open('http://localhost:8080/ehcache/rest/sampleCache2/2')
puts response.read
```

#### Python Code Samples（p20）

```python
# 原文为 Python 2
import urllib2
f = urllib2.urlopen(
    'http://localhost:8080/ehcache/rest/sampleCache2/2')
print f.read()
```

> [!warning] 语言版本
> `urllib2` 和 `print value` 是 Python 2 语法；Python 3 需迁移到 `urllib.request`，但本文不改写原示例行为。

#### Java Code Samples（p20-p22）

原代码用 `HttpURLConnection` 完成三步：

```java
// 1. 创建 Cache
HttpURLConnection c = (HttpURLConnection)
    new URL(CACHE_URL).openConnection();
c.setRequestMethod("PUT");
int createStatus = c.getResponseCode();
c.disconnect();

// 2. 获取 Cache 表示
c = (HttpURLConnection) new URL(CACHE_URL).openConnection();
c.setRequestMethod("GET");
try (InputStream in = c.getInputStream()) {
    byte[] buf = new byte[4096];
    for (int n; (n = in.read(buf)) != -1; ) {
        System.out.write(buf, 0, n);
    }
} finally {
    c.disconnect();
}

// 3. 创建 Element
c = (HttpURLConnection) new URL(ELEMENT_URL).openConnection();
c.setRequestProperty("Content-Type", "text/plain");
c.setDoOutput(true);
c.setRequestMethod("PUT");
try (OutputStream out = c.getOutputStream()) {
    out.write("Ehcache is way cool!!!".getBytes());
}
System.out.println(c.getResponseCode());
c.disconnect();
```

> [!warning] 原文代码问题
> 首行 `mport java.io.InputStream` 缺少 `i`；写入后打印的 `result` 沿用上一次读取值，不代表 PUT 结果；`getBytes()` 未指定 charset；资源关闭结构冗长且存在重复关闭，应以 try-with-resources 整理。

#### Scala Code Samples（p22）

```scala
import java.net.URL
import scala.io.Source.fromInputStream
object ExampleScalaGet extends Application {
  val url = new URL(
    "http://localhost:8080/ehcache/rest/sampleCache2/2")
  fromInputStream(url.openStream).getLines.foreach(print)
}
```

运行：`scala -e ExampleScalaGet`。语法属于旧 Scala 示例。

#### PHP Code Samples（p22-p23）

GET：

```php
<?php
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL,
  "http://localhost:8080/ehcache/rest/sampleCache2/3");
curl_setopt($ch, CURLOPT_HEADER, 0);
curl_exec($ch);
curl_close($ch);
?>
```

PUT：设置 `CURLOPT_PUT`、`CURLOPT_INFILE`、`CURLOPT_INFILESIZE`，执行后读取 `CURLINFO_HTTP_CODE`，并关闭 curl/file handle。原文样例服务器返回 `201 Created`。

> [!warning] 原文 PHP 起始标签损坏
> 语料写成 `?<php`，正确 PHP 起始标签是 `<?php`。

### Creating Massive Caches with Load Balancers and Partitioning（p23）

原文容量估算：单 Ehcache 实例内存约 **20 GB**，单 DiskStore 约 **100 GB**（语料写 `100Gb`），50 个 20 GB 节点约 **1 TB**。扩容要决定：谁负责 partitioning；是否需要 redundancy。

#### Non-redundant, Scalable with client hash-based routing（p24）

客户端直接按 key 哈希选节点，无负载均衡器、无冗余：

```java
String[] servers = {
    "cacheserver0.company.com", "cacheserver1.company.com",
    "cacheserver2.company.com", "cacheserver3.company.com",
    "cacheserver4.company.com", "cacheserver5.company.com"
};
int index = Math.abs(key.hashCode()) % servers.length;
String server = servers[index];
```

> [!warning] 简单取模的两个缺陷
> `Math.abs(Integer.MIN_VALUE)` 仍为负数，可能得到负索引；节点数量变化还会让大量 key 重映射。原文只给简单 hash 示例，没有一致性哈希或再平衡方案。

#### Redundant, Scalable with client hash-based routing（p25）

把每个分区节点替换为两节点集群，并把集群放在负载均衡 VIP 后。原文历史能力：Ehcache 1.5 用 RMI/JGroups，1.6 将增加 JMS。

```text
client hash(key) → partition VIP → node A / replica B
```

#### Redundant, Scalable with load balancer hash-based routing（p26）

把分区从客户端移到支持 URI routing 的内容交换负载均衡器：

```text
/ehcache/rest/sampleCache1/[a-h]* → cluster1
/ehcache/rest/sampleCache1/[i-z]* → cluster2
```

F5 可用 TCL iRules 对 URI 最后一段 key 做 hash，例如路径末尾 `3432`。

> [!warning] 路由规则覆盖问题
> 字母范围示例不覆盖数字 key `3432`，且简单正则/前缀分片可能分布不均；生产规则必须覆盖完整 key 空间并保持客户端、负载均衡器与扩容策略一致。

---

## 第5章 Using the W3C (SOAP) Web Services（p27）

### About W3C (SOAP) Web Services（p28）

Ehcache SOAP 服务遵循 SOAP/WSDL 与 WS-I 互操作约束，使用 GlassFish Metro 库；WS-Security 1.1 提供：安全令牌、消息完整性、消息机密性。

| REST | SOAP |
|---|---|
| method 表达操作 | 操作位于 SOAP envelope/body 与 HTTP Header |
| URI path 表达资源范围 | body 表达作用域 |
| 使用多种 HTTP method | 固定 HTTP POST |
| OPTIONS 暴露 WADL | 暴露 WSDL/XSD |

### The W3C Web Services API（p28）

同 REST API 一样，只暴露单例 CacheManager，不支持多个实例。定义文件：

- WSDL：`EhcacheWebServiceEndpointService.wsdl`
- 类型：`EhcacheWebServiceEndpointService_schema1.xsd`

### Security（p28-p29）

默认**没有安全配置**。可用 Servlet 2.5 `web.xml` 的容器安全，也可启用 XWSS 3.0。WAR 已带 XWSS 库和注释状态的 `WEB-INF/server_security_config.xml`。

XWSS 步骤：

1. 在 `server_security_config.xml` 添加服务端安全配置。
2. 实现 `CallbackHandler`，把完全限定类名写入 `SecurityEnvironmentHandler`。
3. 参考 `EhcacheWebServiceEndpoint` 集成测试配置客户端。
4. 客户端 classpath 根放 `client_security_config.xml`。
5. 通过 `BindingProvider` 写凭据：

```java
cacheService = new EhcacheWebServiceEndpointService()
    .getEhcacheWebServiceEndpointPort();
Map<String, Object> ctx =
    ((BindingProvider) cacheService).getRequestContext();
ctx.put(BindingProvider.USERNAME_PROPERTY, "<username>");
ctx.put(BindingProvider.PASSWORD_PROPERTY, "<password>");
String result = cacheService.ping();
```

> [!warning] 生产安全
> 文档附带的 `SecurityEnvironmentHandler` 从 System property 查明文密码，并明确“不推荐生产使用”。REST/SOAP 默认无安全也意味着绝不能直接暴露公网；至少需要认证、TLS、授权与密钥管理。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Cache Server 的 WAR 与 standalone 两种形态各包含什么？
> 2. 它与 BigMemory 的兼容上限是什么？
> 3. WAR、jaronly 两种 Maven 依赖有什么差异，jaronly 需要自行提供哪些文件？
> 4. WebLogic 10.3.2 的 SOAP 冲突有哪两类处理方式？
> 5. Standalone 默认 HTTP/JMX 端口是什么？为什么 JMX 是 HTTP 端口加 1？
> 6. HUP、INT、KILL、TERM 对服务进程有什么不同影响？
> 7. JConsole 怎样定位 Cache Server 的 `net.sf.ehcache` MBeans？
> 8. REST 如何分别用 method 与 URI 表达操作和资源？OPTIONS 返回什么？
> 9. CacheManager、Cache、Element 三层资源分别有哪些 method/path？
> 10. `ehcacheTimeToLiveSeconds` 的范围是什么？0 表示什么？
> 11. 为什么 PUT Element 要设置 MIME？`MimeTypeByteArray` 保存哪两项？
> 12. 原文重复两个 Element HEAD 应如何理解？
> 13. curl PUT 的 `-T -` 表示什么输入来源？成功样例返回什么状态？
> 14. Java HttpURLConnection 示例有哪些资源、编码和变量错误？
> 15. 20 GB × 50 节点如何得到 1 TB？100Gb/GB 为什么要区分单位？
> 16. 客户端 hash 分区、客户端 hash + 副本、负载均衡器 hash 三种拓扑如何权衡？
> 17. `Math.abs(hashCode) % n` 有哪两个工程缺陷？
> 18. REST 与 SOAP 在 HTTP method、作用域位置和描述文件上有何差异？
> 19. WS-Security 1.1 的三个安全目标是什么？
> 20. XWSS 启用需要哪五步？为什么示例密码处理不能用于生产？

## 相关笔记

- **Ehcache**
- **缓存服务器**
- [[REST]]
- **SOAP**
- **WADL**
- **WSDL**
- **JMX**
- **JConsole**
- **MBean**
- **CacheManager**
- **缓存分片**
- **一致性哈希**
- [[负载均衡]]
- **WS-Security**
- [[Servlet]]
- **MIME**
