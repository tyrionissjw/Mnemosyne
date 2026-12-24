---
title: "Commons-IO 常用功能示例"
source: "Commons-IO.txt"
author: ""
tags:
  - 后端开发
  - Java
  - 工具类
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 9096
---

# Commons-IO 常用功能示例

> [!abstract] 主线
> 本文汇总 **Apache Commons IO** 的 IO 操作范式：用 **IOUtils** / **CopyUtils** 拷贝流与读写、用 `closeQuietly` 静默关流、用 **FileUtils** 做可读大小/拷贝/删除/目录尺寸/`touch`、用 **IOFileFilter** 族做文件过滤、用 **CountingOutputStream** 计量字节、用 **TeeOutputStream** 把输出分流到两个流。一句话记忆：**Commons IO 把「拷贝/关流/文件大小/递归删/过滤/计数/分流」都封装成一行 API**。

---

## 正文

### 10.2 拷贝流、byte[]、Reader 和 Writer

> [!note] 核心要点
> 用 `IOUtils.copy(is, writer, "UTF-8")` 把 `InputStream` / `Reader` 拷到 `OutputStream` / `Writer`；用 `IOUtils.toString(urlInput)` 直接读 URL 内容。`"UTF-8"` 参数保证中文不乱码。

```java
Writer writer = new FileWriter("test.dat");
InputStream is = CopyingTEST.class.getResourceAsStream("test.resource");
int copy = IOUtils.copy(is, writer, "UTF-8");

URL url = new URL("http://www.baidu.com");
InputStream urlInput = url.openStream();
String contents = IOUtils.toString(urlInput);   // 百度首页源代码
```

> [!warning] 易错点：copy 用 4KB 缓存 + 必须手动关流
> `copy` 内部用 **4KB 缓存**，无需自己用 buffer 包装流/reader；但**必须保证输入流和输出流关闭**（语料示例未用 try-with-resources，生产应改写）。

### 10.3 关闭输入和输出流

> [!note] 核心要点
> `IOUtils.closeQuietly(stream)` **不测试 null、不抛出 IOException**，适合写在 `finally` 里。

```java
Reader reader = null;
try {
    reader = new FileReader(file);
    result = IOUtils.toString(reader);
} catch (IOException ex) { ex.printStackTrace(); }
finally { IOUtils.closeQuietly(reader); }
```

> [!tip] 现代写法
> 语料用 `closeQuietly` 是为避免 finally 里的判空与异常；Java 7+ 优先用 **try-with-resources**，但 `closeQuietly` 在老代码/回调里仍有价值。

### 10.4 打印可读的文件大小

> [!note] 核心要点
> `FileUtils.byteCountToDisplaySize(bytes)` 生成近似可读大小（KB/MB/GB）。内部用常量 `ONE_KB = 1024L`、`ONE_MB` 等，不断除以常量直到商 > 0。

```java
long bytes = file.length();                       // 342294528
String display = FileUtils.byteCountToDisplaySize(bytes);  // "326 MB"
```

> [!warning] 易错点：不四舍五入
> 该方法**不做四舍五入**，直接整除截断余数——2.9MB 的文件会返回 **"2 MB"**。需要精确值应自己算。

### 10.5 拷贝文件、字符串、URL

> [!abstract] 拷贝 API 总览
> | 方法 | 作用 |
> |---|---|
> | `FileUtils.copyFile(src, dest)` | 文件 → 文件 |
> | `FileUtils.copyFileToDirectory(src, dir)` | 文件 → 目录 |
> | `FileUtils.copyDirectory(dir, destDir)` | 目录 → 目录 |
> | `FileUtils.writeStringToFile(dest, s, "UTF-8", true)` | 字符串写文件（true=追加） |
> | `FileUtils.copyURLToFile(src, dest)` | URL → 文件 |

```java
FileUtils.copyFile(src, dest);
FileUtils.copyFileToDirectory(src, dir);
FileUtils.copyDirectory(dir, destDir);
FileUtils.writeStringToFile(dest, "你好, Jakarta Commons", "UTF-8", true); // true=追加，否则清空
FileUtils.copyURLToFile(new URL("http://www.nytimes.com"), new File("times.html"));
```

> [!note] 关键参数
> `writeStringToFile` 末位 `true` 表示**追加写入**，否则每次写入清空文件。

### 10.6 递归删除目录

> [!note] 核心要点
> `FileUtils.deleteDirectory(dir)` 类似 `rm -r`，删目录及其全部内容；`FileUtils.cleanDirectory(dir)` **只清内容（含子目录），不删目录本身**。

> [!warning] 易错点：clean vs delete
> 想保留空目录用 `cleanDirectory`，想连目录一起删用 `deleteDirectory`——二者别混淆。

### 10.7 得到目录的大小

> [!note] 核心要点
> `FileUtils.sizeOfDirectory(dir)` 返回目录总字节数（常与 `byteCountToDisplaySize` 配合显示）。

> [!warning] 易错点：大目录会阻塞
> 目录过大时 `sizeOfDirectory` 会**阻塞很长时间**，调用前评估规模。

### 10.8 touch 文件

> [!note] 核心要点
> `FileUtils.touch(f)` 类似 Linux `touch`：文件不存在则创建，存在则把修改日期更新为当前时间。

### 10.9 过滤文件（IOFileFilter）

> [!abstract] 过滤器总览
> `IOFileFilter` 接口位于 `org.apache.commons.io.filefilter`，**同时继承 `FileFilter` 与 `FilenameFilter`**。该包下的类都是其实现。

```java
FilenameFilter filter = new SuffixFileFilter(".xml");
String[] xmlFiles = rootDir.list(filter);   // {aa.xml,test.xml,...}
```

| 过滤器 | 匹配规则 |
|---|---|
| `SuffixFileFilter` / `PrefixFileFilter` | 按后缀 / 前缀 |
| `NameFileFilter` | 按指定名称 |
| `DirectoryFileFilter.DIRECTORY` | 只匹配文件夹 |
| `AndFileFilter` / `OrFileFilter` / `NotFileFilter` | 逻辑与 / 或 / 非组合 |

```java
IOFileFilter htmlFilter = new OrFileFilter(new SuffixFileFilter("htm"), new SuffixFileFilter("html"));
IOFileFilter notDirectory = new NotFileFilter(DirectoryFileFilter.DIRECTORY);
FilenameFilter fileFilter = new AndFileFilter(htmlFilter, notDirectory); // 以 htm/html 结尾的文件，但排除文件夹
```

### 10.10 测量流（字节计数）

> [!note] 核心要点
> 用 `CountingInputStream` / `CountingOutputStream` 包装底层流，`getCount()` 取已读/写字节数。

```java
CountingOutputStream countStream = new CountingOutputStream(new FileOutputStream(test));
countStream.write("Hello".getBytes());
int bytesWritten = countStream.getCount();   // 5
```

### 10.11 分隔输出流（Tee）

> [!note] 核心要点
> `TeeOutputStream(fos1, fos2)` 把同一份数据**同时写进两个输出流**（构造函数传两个流实例）。

```java
OutputStream os = new TeeOutputStream(new FileOutputStream(test1), new FileOutputStream(test2));
os.write("One Two Three".getBytes());
os.flush();
```

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. IOUtils.copy 的内部缓存多大？拷贝完还要手动关流吗？
> 2. IOUtils.toString(urlInput) 能直接读什么？
> 3. closeQuietly 的两个「不做」是什么？
> 4. byteCountToDisplaySize 是否四舍五入？2.9MB 返回什么？
> 5. 文件→文件/文件→目录/目录→目录分别用哪个方法？
> 6. writeStringToFile 末位 true 的含义？
> 7. deleteDirectory 与 cleanDirectory 的区别？
> 8. sizeOfDirectory 在大目录上有何风险？
> 9. touch 对「不存在/已存在」文件分别做什么？
> 10. IOFileFilter 继承了哪两个接口？And/Or/Not 三个组合过滤器叫什么？
> 11. CountingOutputStream 如何取字节数？
> 12. TeeOutputStream 的作用与构造参数？

## 相关笔记

- **Apache Commons IO**
- **Apache Commons**
- **IOUtils**
- **CopyUtils**
- **FileUtils**
- **IOFileFilter**
- **SuffixFileFilter**
- **CountingOutputStream**
- **TeeOutputStream**
- **closeQuietly**
- **try-with-resources**
- **FileFilter**
- **InputStream**
- **OutputStream**
- **字符集 UTF-8**
