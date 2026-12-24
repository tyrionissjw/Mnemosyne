---
title: "Dispatchers"
type: hub
tags:
  - 枢纽页
  - 编程语言
refs: 21
docs: 12
date: 2026-10-03
---

# Dispatchers

决定协程在哪个线程池上执行：`Default`（CPU 密集型，线程数=核数）、`IO`（阻塞 I/O，按需扩容）、`Main`（UI 线程）、`Unconfined`（不限制线程，慎用）。它作为元素存在于 [[CoroutineContext]] 中。

## 相关笔记

### Kotlin in Action

- [[编程语言/Kotlin/Kotlin in Action/第14章 协程]]　（5 处）
- [[编程语言/Kotlin/Kotlin in Action/第15章 结构化并发]]　（2 处）
- [[编程语言/Kotlin/Kotlin in Action/第18章 错误处理与测试]]　（1 处）

### Kotlin Cookbook

- [[编程语言/Kotlin/Kotlin Cookbook/第13章 协程与结构化并发]]　（3 处）

### 深入理解Kotlin协程

- [[编程语言/Kotlin/深入理解Kotlin协程/第1章 异步程序设计介绍]]　（2 处）
- [[编程语言/Kotlin/深入理解Kotlin协程/第8章 Kotlin 协程在 Web 服务中的应用]]　（2 处）
- [[编程语言/Kotlin/深入理解Kotlin协程/第3章 Kotlin 协程的基础设施]]　（1 处）
- [[编程语言/Kotlin/深入理解Kotlin协程/第5章 Kotlin 协程框架开发初探]]　（1 处）
- [[编程语言/Kotlin/深入理解Kotlin协程/第6章 Kotlin 协程的官方框架]]　（1 处）
- [[编程语言/Kotlin/深入理解Kotlin协程/第7章 Kotlin 协程在 Android 上的应用]]　（1 处）
- [[编程语言/Kotlin/深入理解Kotlin协程/第9章 Kotlin 协程在其他平台上的应用]]　（1 处）

### 根目录

- [[知识库整理报告_Kotlin]]　（1 处）

---

> 枢纽页：全库 12 篇笔记提及「Dispatchers」，共 21 处引用。
> 完整的引用位置见 Obsidian 反向链接面板。
