---
title: "Commons-Net 常用功能示例"
source: "Commons-Net.txt"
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
source_chars: 5509
---

# Commons-Net 常用功能示例

> [!abstract] 主线
> **Apache Commons Net** 是一组**普通网络协议的简单客户端**：FTP / TFTP / Telnet / POP3 等，每种协议对应一个包（如 FTP 用 `org.apache.commons.net.ftp`）。本文覆盖三类客户端：**FTPClient**（下载/列目录）、**SMTPClient**（发邮件）、**POP3Client**（查收件箱）。一句话记忆：**connect → login → 业务操作 → disconnect，是 Commons Net 所有客户端的统一生命周期**。

---

## 正文

### 1. Commons Net 概览

> [!note] 核心要点
> Commons Net 提供常见网络协议的**客户端**实现；协议与包一一对应，例如 FTP 用 `org.apache.commons.net.ftp` 包。

### 2. 写一个 FTP 客户端（FTPClient）

> [!abstract] FTP 生命周期
> `connect` → `login`（匿名 `"anonymous",""`）→ `enterLocalPassiveMode()` → `retrieveFile(remote, os)` 下载 → `disconnect()`。

```java
FTPClient client = new FTPClient();
OutputStream os = null;
try {
    client.connect("ftp.ibiblio.org");
    client.login("anonymous", "");
    String remoteFile = "/pub/micro/pc-stuff/winnt/fax_v509.tml";
    os = new FileOutputStream("d:/fax_v509.tml");
    client.enterLocalPassiveMode();
    client.retrieveFile(remoteFile, os);          // 下载到输出流
} finally {
    IOUtils.closeQuietly(os);
    client.disconnect();
}
```

> [!warning] 易错点：必须 enterLocalPassiveMode
> 语料明确：**不加 `client.enterLocalPassiveMode()` 无法正常下载**（被动模式绕开服务端防火墙限制）。

> [!info] 列目录：listFiles
> ```java
> client.enterLocalPassiveMode();
> FTPFile[] remoteFiles = client.listFiles("/pub/micro/pc-stuff/winnt/");
> for (FTPFile f : remoteFiles) {
>     String name = f.getName();
>     String readableLength = FileUtils.byteCountToDisplaySize(f.getSize());
> }
> ```
> `FTPFile` 提供 `getName()` / `getSize()`；配合 Commons IO 的 `byteCountToDisplaySize` 可直接打印可读大小。

### 10.16 使用 SMTP 发送邮件（SMTPClient）

> [!abstract] SMTP 两种发信方式
> 简单场景用 `sendSimpleMessage(from, to, msg)`；需要多收件人或自定义体时用 `setSender` + `addRecipient` + `sendMessageData()`(Writer) + `completePendingCommand()`。

```java
SMTPClient client = new SMTPClient();
client.connect("smtp.126.com");
client.sendSimpleMessage("user@example.com", "user@example.com", "Hey! don't foget");
```

> [!note] 多收件人
> 收件人用 `String[]` 封装：`client.sendSimpleMessage("astronaut@nasa.gov", recipients, "The eagle has landed.")`。

> [!info] 完整流程（带响应校验）
> ```java
> client.connect("www.discursive.com");
> int response = client.getReplyCode();
> if (SMTPReply.isPositiveCompletion(response)) {          // 响应在 200~299 之间
>     client.setSender("tobrien@discursive.com");
>     client.addRecipient("president@whitehouse.gov");
>     Writer message = client.sendMessageData();           // 返回 Writer
>     message.write("Spend more money on energy research. Thanks.");
>     message.close();                                      // 关闭 Writer 即提交正文
>     boolean success = client.completePendingCommand();    // true=发送成功
> }
> ```
> 讨论：telnet SMTP 的 25 端口返回 **220** 代码；`SMTPReply.isPositiveCompletion()` 判断响应码是否在 **200~299** 之间。

### 10.17 检查 POP3 邮箱（POP3Client）

> [!abstract] POP3 收信流程
> `connect(host, 110)` → `login(user, pwd)` → `listMessages()` 取邮件元信息 → `retrieveMessage(num)` 返回 `Reader` 读正文 → `disconnect()`。

```java
POP3Client client = new POP3Client();
client.connect("pop.126.com", 110);
client.login("user@example.com", "********");
POP3MessageInfo[] messages = client.listMessages();
for (int i = 0; i < messages.length; i++) {
    int messageNum = messages[i].number;
    Reader reader = client.retrieveMessage(messageNum);
    System.out.println("Message:\n" + IOUtils.toString(reader));
    IOUtils.closeQuietly(reader);
}
```

> [!note] 关键方法
> - `connect(host, 110)`：POP3 默认端口 **110**；
> - `listMessages()`：返回 `POP3MessageInfo[]`，每项有 `number`；
> - `retrieveMessage(num)`：返回 `Reader`，用 `IOUtils.toString(reader)` 读全文。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Commons Net 覆盖哪些协议？FTP 用哪个包？
> 2. FTPClient 的统一生命周期四步是什么？
> 3. 为什么下载前必须 enterLocalPassiveMode？
> 4. retrieveFile 的两个参数分别是什么？
> 5. listFiles 返回什么类型？FTPFile 能取哪些属性？
> 6. SMTPClient 发简单邮件用哪个方法？
> 7. 多收件人如何传？SMTPReply.isPositiveCompletion 判断什么范围？
> 8. 完整 SMTP 流程里 sendMessageData 返回什么？completePendingCommand 返回什么？
> 9. POP3 默认端口是多少？
> 10. POP3Client 列出邮件与读取正文分别用哪两个方法？
> 11. retrieveMessage 返回什么，怎么转成字符串？

## 相关笔记

- **Apache Commons Net**
- **Apache Commons**
- **FTPClient**
- **SMTPClient**
- **POP3Client**
- **FTP**
- **SMTP**
- **POP3**
- **Telnet**
- **主动/被动模式**
- **SMTPReply**
- **IOUtils**
- **FileUtils**
- **网络协议客户端**
