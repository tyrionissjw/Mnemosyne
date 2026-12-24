---
title: Java NIO 核心（Buffer 缓冲区 · Channel 通道 · Selector 选择器 · 零拷贝）
source: ed2140377a647298.txt
tags:
  - 后端开发
  - Java
  - JavaNIO
  - NIO
  - Buffer
  - Channel
  - Selector
  - 零拷贝
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 60185
---

# Java NIO 核心：缓冲区 · 通道 · 选择器（Buffer / Channel / Selector · 零拷贝）

> [!abstract] 主线索
> 这篇笔记的主线索只有一句话：**NIO 用「缓冲区 + 通道 + 选择器」三个新抽象，把 I/O 从「面向字节、阻塞、一个连接一个线程」改造成「面向块、可非阻塞、一个线程管成百上千连接」**。
> 拆成四层理解：
> 1. **为什么需要缓冲区**——第一章先讲清「用户空间 / 内核空间 / DMA / 虚拟内存 / 内存页面调度」，说明一次 `read()` 至少要经过「磁盘 → 内核缓冲区 → 用户缓冲区」两次搬运；减少拷贝就是性能的全部秘密（这是后面「直接缓冲区 / 内存映射 / 零拷贝 transferTo」的总根）。
> 2. **Buffer**——固定容量的数据容器，靠 `capacity / limit / position / mark` 四个属性区分「填充态」与「排干态」；`flip()` 是写→读的开关，`clear()`/`compact()` 是读→写的开关。
> 3. **Channel**——比流更接近操作系统的双向管道，**只与 ByteBuffer 打交道**；`FileChannel` 提供 `position/size/truncate/force/map/transferTo/transferFrom`；socket 通道可非阻塞、可选择。
> 4. **Selector**——就绪选择必须由操作系统完成；`Selector` 维护三个键集合，`select()` 三步过程（清已取消键 → 快照 interest 集合 → 向 OS 查询就绪），`selectedKeys()` 只增不减，**处理完必须手动 `remove()`**。
>
> 一句话记忆：**Buffer 管数据、Channel 管连接、Selector 管就绪、ByteBuffer 是唯一被通道接受的货币**。

> [!note] 覆盖范围与缺失说明
> 本笔记覆盖语料 `ed2140377a647298.txt`（60185 字符）的**全部 4 章**：
> - **第 1 章 简介**：简介 + `1.4` 缓冲区操作（`1.4.1` 缓冲区操作 / `1.4.1.1` 发散汇聚 / `1.4.2` 虚拟内存 / `1.4.3` 内存页面调度）
> - **第 2 章 缓冲区**：`2.1` 基础（`2.1.1`–`2.1.10`）、`2.2` 创建缓冲区、`2.3` 复制缓冲区、`2.4` 字节缓冲区（`2.4.1` 字节顺序 / `2.4.2` 直接缓冲区 / `2.4.3` 视图缓冲区 / `2.4.4` 数据元素视图）
> - **第 3 章 通道**：`3.1` 通道基础（`3.1.1` 打开通道 / `3.1.2` 使用通道 / `3.1.3` 关闭通道）、`3.2` Scatter/Gather、`3.3` 文件通道（`3.3.1` 访问文件 / `3.3.2` 文件锁定）、`3.4` 内存映射文件（`3.4.1` Channel-to-Channel 传输）、`3.5` Socket 通道（`3.5.1` 非阻塞模式 / `3.5.2` ServerSocketChannel / `3.5.3` SocketChannel）、`3.6` 管道、`3.7` 通道工具类
> - **第 4 章 选择器**：`4.1` 选择器基础（`4.1.1` 选择器、可选择通道和选择键类 / `4.1.2` 建立选择器）、`4.2` 使用选择键、`4.3` 使用选择器
>
> **语料缺失 / 截断（如实标注，不编造）**：
> 1. **语料在第 4 章 `4.3` 使用选择器的「选择过程第 ③ 步 a 分支」处硬截断**，末尾是大量空行。因此**缺失**：③ 的 **b 分支**（键已在已选择集合中时的 ready 更新语义）、**第 ④ 步**（选择操作收尾 / 返回值语义）、`wakeup()` 的使用示例、`selectedKeys()` 的完整遍历-移除示例代码、`close()` 的完整说明。
> 2. 第 1 章**未见 `1.1`–`1.3`**，语料直接从「简介」跳到 `1.4`。
> 3. **语料未涉及 NIO.2**（`java.nio.file`：`Path`/`Files`/`DirectoryStream`/`WatchService`/`AsynchronousFileChannel`），也未涉及 `Charset`/编解码、`SelectorProvider` 的 SPI 实现细节、`Selector` 在 Linux 上的 epoll 实现细节。
> 4. 语料**没有使用「零拷贝（zero-copy）」这个词**，而是用「Channel-to-Channel 传输 / 不需要通过一个中间缓冲区来传递数据」来表述（`3.4.1`）。本笔记在 `3.4.1` 处把该节与「零拷贝」对上号，并说明二者关系。
> 5. 第 3 章 `3.5` 只列到 `3.5.3`，**`DatagramChannel` 没有独立小节**，仅在 `3.5` 引言与 `Socket 通道` 总述中被提及（已另设小节归纳）。
>
> **凡本笔记中标注「（语料未展开，属通用实践补充）」的内容，均不是语料原文**，用于补完被截断的知识点，读者可自行取舍。

> [!warning] 原文笔误 / 异常标注（照录 + 标注，未静默修正）
> 1. **`FileChannel` 的声明原文写作 `public abstract class FileChannel extends AbstractChannel`**（见 `3.4` 内存映射文件与 `3.4.1` 的 API 片段）。真实 JDK 中 `FileChannel extends AbstractInterruptibleChannel`，且该类是 `abstract` 但并非如此被直接声明（JDK 中为 `public abstract class FileChannel extends AbstractInterruptibleChannel implements SeekableByteChannel, GatheringByteChannel, ScatteringByteChannel`）。**原文 `AbstractChannel` 视为笔误/简化**。
> 2. **`ChannelCopy` 示例的两条中文注释与代码语义相互矛盾**（`3.1.2`）：`channelCopy1` 注释为「产生数据复制，但是更少的系统调用」，`channelCopy2` 注释为「不需要数据复制，但是需要更多的系统调用」。事实上 `channelCopy1` 用 `compact()`（**会拷贝数据**），`channelCopy2` 用内层 `while` + `clear()`（**更多次 write 调用**）。两个方法**都**没有"不需要数据复制"，注释表述极易误导，**疑为原文两条注释写反**。本笔记按代码实际行为解释，并保留原文注释原文。
> 3. **文件空洞示例的变量名原文写作 `holy`**（`3.3.1`），应为 `hole`。
> 4. **原文 `public abstract int select (long timeout)` 方法名与括号之间多了一个空格**（`4.3`），JDK 签名为 `select(long timeout)`。
> 5. **原文 `Selector` 的 API 片段把静态工厂 `open()`、`close()`、`isOpen()`、`provider()` 放在 `4.1.2`，而把 `keys()/selectedKeys()/select()/wakeup()` 放在 `4.3`**，同一个类被拆成两处且不完整，读起来容易以为 `Selector` 没有 `close()`。
> 6. **`Buffer` 类的 `clear()` 原文写作 `Clear()`**（首字母大写，见 `2.1.6` 附近「Clear()函数将缓冲区重置为空状态」），JDK 方法名为 `clear()`。
> 7. **批量移动的循环示例原文写作 `for (int i = 0; i < count, i++)`**（`2.1.10` 附近），`for` 循环三个表达式之间应为分号 `;` 而非逗号 `,`，**该写法无法编译**。
> 8. **原文 2.1.4 的 `buffer.put((byte)'H')...` 之后紧接的 ASCII 表格中出现 `48 65 6C 6C 6F` 与字符行混排**，属排版产物，本笔记改用文字描述。
> 9. 语料中存在大量**空行与 `\r` 残留**（文件实际 2803 行而有效内容约 1400 行），不影响内容理解，但说明该语料为 DOCX 转换产物、存在换行污染。

> [!info] 建议复习原书图表
> 以下图表是本篇的骨架，**文字再详细也替代不了看图**，复习时务必回原书对照：
> 1. **`1.4.1` 的「用户空间 / 内核空间 / 磁盘控制器 / DMA」数据流图**（进程 → `read()` 系统调用 → 内核命令磁盘控制器 → DMA 写入内核缓冲区 → 内核拷贝到用户缓冲区）。这是理解「为什么要直接缓冲区 / 内存映射 / 零拷贝」的唯一入口。
> 2. **`1.4.2` 虚拟内存示意图**（多个虚拟地址映射到同一物理页；虚拟地址空间大于物理内存）。
> 3. **`2.1.1` 缓冲区四个属性的带状图**（`mark ≤ position ≤ limit ≤ capacity`，以及「新创建 → 填充 → flip → 排干 → clear」五个状态的 position/limit 位置）。
> 4. **`2.1.5` 翻转（flip）前后的 limit/position 变化图**。
> 5. **`4.1.1` 的 Selector ↔ SelectionKey ↔ Channel 关系图**（3 个 channel 各持一个 key，interest 分别是 Write / Read / Read&Write，共同指向 1 个 Selector）。
> 6. **`3.2` Scatter/Gather 的多缓冲区拼接 / 拆分示意图**。

## 目录

- [[#第 1 章 简介：I/O 与缓冲区操作]]
  - [[#1.4 缓冲区操作]]
  - [[#1.4.1 缓冲区操作详解]]
  - [[#1.4.1.1 发散汇聚（Scatter / Gather）]]
  - [[#1.4.2 虚拟内存]]
  - [[#1.4.3 内存页面调度]]
- [[#第 2 章 缓冲区 Buffer]]
  - [[#2.1 缓冲区基础]]
  - [[#2.1.1 属性]]
  - [[#2.1.2 Buffer API]]
  - [[#2.1.3 存取]]
  - [[#2.1.4 填充]]
  - [[#2.1.5 翻转]]
  - [[#2.1.6 释放]]
  - [[#2.1.7 压缩]]
  - [[#2.1.8 标记]]
  - [[#2.1.9 比较]]
  - [[#2.1.10 批量移动]]
  - [[#2.2 创建缓冲区]]
  - [[#2.3 复制缓冲区]]
  - [[#2.4 字节缓冲区 ByteBuffer]]
  - [[#2.4.1 字节顺序]]
  - [[#2.4.2 直接缓冲区]]
  - [[#2.4.3 视图缓冲区]]
  - [[#2.4.4 数据元素视图]]
- [[#第 3 章 通道 Channel]]
  - [[#3.1 通道基础]]
  - [[#3.1.1 打开通道]]
  - [[#3.1.2 使用通道]]
  - [[#3.1.3 关闭通道]]
  - [[#3.2 Scatter / Gather]]
  - [[#3.3 文件通道 FileChannel]]
  - [[#3.3.1 访问文件]]
  - [[#3.3.2 文件锁定]]
  - [[#3.4 内存映射文件]]
  - [[#3.4.1 Channel-to-Channel 传输（零拷贝）]]
  - [[#3.5 Socket 通道]]
  - [[#3.5.1 非阻塞模式]]
  - [[#3.5.2 ServerSocketChannel]]
  - [[#3.5.3 SocketChannel]]
  - [[#3.5.4 DatagramChannel（语料未单列，归纳）]]
  - [[#3.6 管道 Pipe]]
  - [[#3.7 通道工具类 Channels]]
- [[#第 4 章 选择器 Selector]]
  - [[#4.1 选择器基础]]
  - [[#4.1.1 选择器、可选择通道和选择键类]]
  - [[#4.1.2 建立选择器]]
  - [[#4.2 使用选择键]]
  - [[#4.3 使用选择器]]
  - [[#4.3.1 select 过程（语料截断处）与标准处理循环]]
- [[#归纳：NIO 三层抽象的协作全貌]]
- [[#复习检查清单]]
- [[#相关笔记]]

---

## 第 1 章 简介：I/O 与缓冲区操作

### 1.4 缓冲区操作

**核心考点**：理解"一次 `read()` 到底发生了几次数据搬运"，后面所有 NIO 优化（直接缓冲区、内存映射、零拷贝）都是在这条链路上做减法。

缓冲区操作是 I/O 的基础。**进程执行 I/O 操作，归结起来就是向操作系统发出请求，让它要么把缓冲区里的数据排干（写），要么用数据把缓冲区填满（读）**。

一次 `read()` 的完整流程（对照 `1.4.1` 数据流图）：

| 步骤 | 谁在做 | 发生了什么 | 需要 CPU 拷贝吗 |
|---|---|---|---|
| ① | 进程 | 调用 `read()` 系统调用，要求自己的缓冲区被填满 | — |
| ② | 内核 | 向磁盘控制硬件发出命令，要求从磁盘读取数据 | — |
| ③ | 磁盘控制器 | 通过 **DMA（Direct Memory Access）** 把数据**直接**写入内核内存缓冲区 | **不需要 CPU 参与** |
| ④ | 内核 | 把数据从**内核空间的临时缓冲区**拷贝到**进程执行 `read()` 时指定的缓冲区**（用户空间） | **需要一次 CPU 拷贝** |

> [!question] 为什么不直接让磁盘控制器把数据送到用户空间的缓冲区？
> 原文给出两个原因，**这是面试高频题**：
> 1. **硬件设备通常不能直接访问用户空间**。磁盘控制器这类设备只能与内核空间的内存打交道（受保护模式 / 地址空间隔离限制）。
> 2. **像磁盘这样基于块存储的硬件设备，操作的是固定大小的数据块**，而用户进程请求的可能是**任意大小**或**非对齐**的数据块。内核必须在中间做"按块取、按请求给"的转接。
>
> 正因为如此，"内核缓冲区 → 用户缓冲区"这一步拷贝在常规 I/O 中**不可避免**。NIO 的所有高性能手段，本质上都是在**消除或绕过这一步**。

### 1.4.1 缓冲区操作详解

- **用户空间 / 内核空间**：操作系统把内存划分为两部分。用户进程运行在**用户空间**（非特权，不能直接访问硬件、不能访问内核内存）；操作系统内核运行在**内核空间**（特权，可以访问所有内存、可以直接驱动硬件）。
- **为什么划分**：为了**安全与隔离**——一个进程的错误不能破坏操作系统或其他进程；同时也提供了统一的硬件抽象。
- **进程不能直接在内存中操作**：进程必须通过系统调用（system call）请求内核代为完成 I/O。系统调用是有成本的（用户态 ↔ 内核态切换、寄存器保存恢复），**减少系统调用次数**是 I/O 优化的重要方向（这也解释了为什么要有缓冲区、为什么要有批量读写、为什么要有 Scatter/Gather）。
- **DMA 的价值**：DMA 让设备控制器在**不占用 CPU** 的情况下直接把数据搬进/搬出内存，CPU 只在传输完成时被中断通知一次。

### 1.4.1.1 发散汇聚（Scatter / Gather）

- **问题**：内核空间的缓冲区与用户空间的缓冲区之间那次拷贝，在"用户数据分散在多个缓冲区"或"用户数据要拆成多份"的场景下，可能需要**多次**拷贝。
- **解决办法**：**许多操作系统能把这种装配 / 分解过程自动化**，从而**避免一次以上的拷贝**。这就是散播（scatter）与汇聚（gather）：
  - **gather（汇聚）**：用户空间多个缓冲区 → 一次系统调用 → 内核（对应写）。
  - **scatter（发散）**：内核 → 一次系统调用 → 用户空间多个缓冲区（对应读）。
- **落到 Java**：这个能力在 NIO 里对应 `3.2 Scatter/Gather`，API 是 `ScatteringByteChannel.read(ByteBuffer[])` 与 `GatheringByteChannel.write(ByteBuffer[])`。
- **性能提示**：原文明确说 **Scatter/Gather 应该使用直接的 ByteBuffer（`allocateDirect`）以从本地 I/O 获取最大性能优势**。

### 1.4.2 虚拟内存

- **定义**：**虚拟内存意味着使用虚拟（逻辑）地址取代物理（硬件）地址**。内存管理单元（MMU）负责把虚拟地址翻译成物理地址。
- **带来的两个关键好处**：
  1. **一个以上的虚拟地址可以指向同一个物理内存地址**。
  2. **虚拟内存空间可以大于实际的硬件内存**（配合磁盘交换区）。
- **对 I/O 的意义（本篇的题眼）**：
  - 设备控制器**不能**通过 DMA 直接存储到用户空间（见 `1.4`）。
  - 但**如果把内核空间的地址与用户空间的虚拟地址映射到同一个物理内存页上，就能达到"DMA 直达用户缓冲区"的同样效果，从而省去内核空间与用户空间之间的那次拷贝**。
  - 这就是**内存映射 I/O（Memory Mapped I/O）** 的原理，对应 Java 里的 `FileChannel.map()`（见 `3.4`）。
- **代价 / 限制**：这种映射要求
  - 缓冲区必须是**内存页面对齐**的；
  - 缓冲区的大小必须是**磁盘块大小的倍数**（因为磁盘按块读，内存按页管）。
  - 这两条限制解释了"为什么不能对所有 I/O 都用内存映射"（见 `3.4` 的注意事项）。

### 1.4.3 内存页面调度

- **内存页面（page）**：操作系统把物理内存和虚拟内存都划分成固定大小的**页**（典型 4 KB），页是内存管理的最小单位。
- **页面调度（paging）**：操作系统按需把虚拟内存页在**物理内存**与**磁盘（交换空间）**之间换入换出。
- **分页的作用**：
  - 让进程的虚拟地址空间看起来是连续且独占的，实际物理页可以离散分布；
  - 让"虚拟内存大于物理内存"成为可能（不常用的页换出到磁盘）。
- **与 I/O 的关系**：因为内存是按页管理的，**内存映射 I/O 要求映射区域与页边界对齐**，且**映射的单位是页**。映射一个很小的文件时，实际开销（建立页表、可能的缺页中断）可能远大于直接 `read()` 几个字节——**这是"不要对小文件用内存映射"的根本原因**。
- **缺页（page fault）**：访问一个当前不在物理内存中的页时触发，操作系统负责把该页换入。内存映射文件的首次访问通常会触发缺页，这是"惰性加载"的体现（对应 `MappedByteBuffer.load()` 的价值）。

---

## 第 2 章 缓冲区 Buffer

### 2.1 缓冲区基础

**核心考点**：Buffer 是什么、有什么用、为什么通道不直接读写数组。

- **定义**：**`Buffer` 对象是一个固定大小的基本数据元素的容器**，它包装了一个数组，并提供对其中数据的结构化访问（位置、上界、标记等）。
- **作用**：**缓冲区是通道（Channel）的输入 / 输出的中转站**。数据总是从缓冲区流向通道，或从通道流向缓冲区——**不存在"通道直接读写 byte[]"这回事**。
- **类层次**：
  ```
  Buffer (abstract)
   ├── ByteBuffer      (byte)
   ├── CharBuffer      (char)
   ├── ShortBuffer     (short)
   ├── IntBuffer       (int)
   ├── LongBuffer      (long)
   ├── FloatBuffer     (float)
   └── DoubleBuffer    (double)
  ```
  **共 7 种，没有 `BooleanBuffer`**。`Buffer` 类本身**没有定义 `get()` / `put()`**，这些方法由 7 个具体子类定义（因为返回类型不同）。
- **与 `[[JavaIO]]` 的区别**：IO 是**面向流（stream）**的，一次一个字节、单向、常常阻塞；NIO 是**面向块（block）**的，一次一块、双向（通过 Channel）、可非阻塞。
- **缓冲区不是多线程安全的**（原文明确）：**"缓冲区并不是多线程安全的。如果您想以多线程同时存取特定的缓冲区，您需要在存取缓冲区之前进行同步。"**
- **缓冲区的复用**：一旦缓冲区对象完成填充并释放，**它可以被重新使用**（不必每次都新建）。

> [!info] 建议复习原书图表
> `2.1.1` 的"新创建 → 填充 → 翻转 → 排干 → 清空"五态图，以及 `0 1 2 3 ... position limit capacity` 的带状示意。**把这张图刻在脑子里，本节所有 API 都能推出来**。

### 2.1.1 属性

**核心考点（必背）**：四个属性 + 不变式 + 各 API 对它们的影响。

| 属性 | 含义 | 备注 |
|---|---|---|
| **capacity（容量）** | 缓冲区能容纳的数据元素的**最大数量** | 创建时设定，**永远不能改变**；写满后必须清空才能继续写 |
| **limit（上界）** | **第一个不能被读或写的元素的索引**；也就是"现存元素的计数" | 写模式下通常 = capacity；读模式下 = 之前写入的元素个数 |
| **position（位置）** | **下一个要被读或写的元素的索引** | 由 `get()` / `put()` 自动更新 |
| **mark（标记）** | 一个**备忘位置**，用于 `reset()` | 未设置时为"未定义"（-1） |

**不变式（必背）**：

```
0 <= mark <= position <= limit <= capacity
```

**读 / 写两种模式的切换**：

| 状态 | position | limit | 典型操作 |
|---|---|---|---|
| 新创建（`allocate(10)`） | 0 | 10 (capacity) | 可写 |
| 填充 5 个元素后 | 5 | 10 | 可写 |
| `flip()` 之后 | 0 | 5 | **可读 5 个** |
| 读完 5 个后 | 5 | 5 | 无剩余 |
| `clear()` 之后 | 0 | 10 | 回到可写 |

### 2.1.2 Buffer API

```java
public abstract class Buffer {
    public final int capacity( );
    public final int position( );
    public final Buffer position (int newPosition);
    public final int limit( );
    public final Buffer limit (int newLimit);
    public final Buffer mark( );
    public final Buffer reset( );
    public final Buffer clear( );
    public final Buffer flip( );
    public final Buffer rewind( );
    public final int remaining( );
    public final boolean hasRemaining( );
    public abstract boolean isReadOnly( );
}
```

**关键解析**：

1. **链式调用**：`position(int)` 与 `limit(int)` **返回 `Buffer` 引用**，因此可以链式书写：
   ```java
   buffer.mark( ).position(5).limit(10);   // 但注意 position() 无参版本返回 int
   ```
2. **合法性校验（易错点）**：
   - `position(newPos)` 要求 `0 <= newPosition <= limit`，否则抛 `IllegalArgumentException`。
   - `limit(newLimit)` 要求 `0 <= newLimit <= capacity`，否则抛 `IllegalArgumentException`。
   - **注意：设置 position 时是拿 limit 做上界，不是 capacity**。
3. **`remaining()` 与 `hasRemaining()`**：`remaining() = limit - position`；`hasRemaining()` 等价于 `remaining() > 0`。
   - 原文给出的**高效释放写法**：先取 `int count = buffer.remaining();` 再 `for (int i = 0; i < count; i++) myByteArray[i] = buffer.get();`，**因为上界不必在每次循环时都被检查**——但这要求你对缓冲区有专门的控制（期间不会被别人改动）。
4. **`isReadOnly()`**：是否为只读缓冲区（见 `2.3` 的 `asReadOnlyBuffer()`）。
5. **`mark()` 返回的是 `this`（Buffer）**，而 `position()` 无参返回 `int`——**重载易混淆**。

### 2.1.3 存取

**核心考点**：相对 vs 绝对；三种越界异常分别是什么、什么时候抛。

- **`get()` / `put()` 有相对（relative）和绝对（absolute）两种形式**。
- **相对版本**：不使用索引参数。
  - `get()` 返回**当前 position 处**的元素，然后 **position 前进 1**。
  - `put(x)` 把数据写入**当前 position**，然后 **position 前进 1**。
  - 如果位置前进过多，相对运算会抛异常。
- **绝对版本**：带索引参数，`get(int index)` / `put(int index, X value)`。
  - **绝对存取不会影响缓冲区的 position 属性**。
  - 若索引越界（负数或不小于上界），抛 `IndexOutOfBoundsException`。

**三种边界异常对照表（必背，面试高频）**：

| 场景 | 异常 |
|---|---|
| 相对 `put()` 导致 position 超出 limit | `BufferOverflowException` |
| 相对 `get()` 时 position 不小于 limit | `BufferUnderflowException` |
| 绝对 `get(index)` / `put(index, ...)` 索引越界 | `IndexOutOfBoundsException` |
| `mark` 未定义时调用 `reset()` | `InvalidMarkException` |
| 对只读缓冲区 `put()` | `ReadOnlyBufferException` |

> [!warning] 易错点
> 相对 `get()` 判断的是 **`position >= limit`**（不是 capacity）。`flip()` 之后 limit 变小，所以读到底会抛 `BufferUnderflowException`，这正是"读完了"的信号（当然更好的写法是先用 `hasRemaining()` 判断）。

### 2.1.4 填充

示例：把 `"Hello"` 的 ASCII 码载入一个 `ByteBuffer`：

```java
buffer.put((byte)'H').put((byte)'e').put((byte)'l').put((byte)'l').put((byte)'o');
```

**关键解析**：
1. **每个字符都必须强制转换为 `byte`**。不能写成 `buffer.put('H')`——`'H'` 是 `char`（2 字节），`ByteBuffer` 只接受 `byte`。
2. 原文给出的另一种写法是循环填充：
   ```java
   while (buffer.hasRemaining()) {
       buffer.put((byte) 'x');
   }
   ```
3. 填充后：`position = 5`，`limit = capacity`（例如 10）。
4. **ASCII 对照**：`H=48(hex) / e=65 / l=6C / l=6C / o=6F`（原文表格给出的十六进制值）。

> [!note] 填充态的语义
> 填充时 **`limit` 恒等于 `capacity`**，`position` 表示"已写入多少"。因此"还能写多少"`= capacity - position = remaining()`。

### 2.1.5 翻转

**核心考点（必背）**：`flip()` 的源码语义、`flip()` 与 `rewind()` 的区别、连续两次 `flip()` 的坑。

`flip()` 把缓冲区的**填充（写）状态翻转成释放/排干（读）状态**：

```java
public final Buffer flip( ) {
    limit = position;   // 上界设为"已写入多少"
    position = 0;       // 位置回到起点
    mark = -1;          // 丢弃标记
    return this;
}
```

配套的读取循环：

```java
buffer.flip();                          // 写 → 读
while (buffer.hasRemaining()) {
    byte b = buffer.get();
}
// 或
int count = buffer.remaining();
for (int i = 0; i < count; i++) {
    myByteArray[i] = buffer.get();
}
```

**`rewind()`：与 `flip()` 相似，但**不影响 limit**：

```java
public final Buffer rewind( ) {
    position = 0;
    mark = -1;
    return this;
}
```

| 方法 | position | limit | mark | 用途 |
|---|---|---|---|---|
| `flip()` | → 0 | → 原 position | → -1 | **写 → 读**（最常用） |
| `rewind()` | → 0 | **不变** | → -1 | **重读**已读过的数据（如重新解析报文） |
| `clear()` | → 0 | → capacity | → -1 | **读 → 写**（清空状态，不擦数据） |

> [!warning] 高频坑：连续两次 `flip()`
> 第一次 `flip()` 后 `position=0, limit=5`；此时**再调一次 `flip()`**，会得到 `limit = position = 0`，于是 `remaining() = 0`，**缓冲区变成"空的"**，什么都读不到。
> 忘记 `flip()`（读到旧数据/抛异常）和**多调一次 `flip()`**（什么都读不到）是两个最常见的 NIO bug。

### 2.1.6 释放

- **释放（drain）** 就是把缓冲区里的数据读出来：`get()` 直到 `hasRemaining()` 为 false。
- **`clear()` 把缓冲区重置为空状态**：

```java
public final Buffer clear( ) {
    position = 0;
    limit = capacity;
    mark = -1;
    return this;
}
```

> [!warning] `clear()` **不会擦除数据**
> **"它并不改变缓冲区中的任何数据元素，而是仅仅将上界设为容量的值，并把位置设回 0。"**
> 也就是说 `clear()` 之后，原有的字节**仍然在数组里**，只是 position/limit 让你"看不见"也"不会读"它们了。下次 `put()` 会**覆盖**它们。
> **安全含义**：如果缓冲区里是敏感数据（密码、令牌），`clear()` 并不能清除内存中的副本，需要显式覆盖写 0。

- 释放后缓冲区**可以重新使用**（这就是"缓冲区复用"，比反复 `allocate()` 更高效）。

### 2.1.7 压缩

**核心考点**：`compact()` 与 `clear()` 的区别——**`compact()` 会搬数据，`clear()` 只改指针**。

- **场景**：一次 `read()` 读到的数据没处理完（比如只处理了前 2 条报文，第 3 条不完整），需要**保留未读部分**，然后把缓冲区腾出来继续读。
- **`compact()` 的行为**：
  1. 把 **`position` 到 `limit` 之间的未读数据拷贝到缓冲区的起始处**（索引 0 开始）；
  2. 把 `position` 设为**剩余数据的长度**（即紧接未读数据之后）；
  3. 把 `limit` 设为 `capacity`。
  4. **丢弃标记（mark）**。

```java
// 伪代码语义
public ByteBuffer compact( ) {
    int remaining = limit - position;
    // 把 [position, limit) 拷贝到 [0, remaining)
    System.arraycopy(data, position, data, 0, remaining);
    position = remaining;
    limit = capacity;
    mark = -1;
    return this;
}
```

**对照表**：

| 方法 | 是否拷贝数据 | position | limit | 适用场景 |
|---|---|---|---|---|
| `clear()` | **否** | 0 | capacity | 数据已全部处理完，缓冲区可以丢掉 |
| `compact()` | **是**（搬移未读数据） | 未读数据长度 | capacity | **还有未读数据**要保留（半包场景） |

> [!note] 等价关系
> 如果调用 `compact()` 时 `position == limit`（即没有未读数据），那么 **`compact()` 的效果等价于 `clear()`**（但仍有拷贝开销，实际为 0 字节拷贝）。

- **代价**：`compact()` 涉及数据搬移，**是有成本的**（对比 `clear()` 只改三个 int）。"读一点、处理一点"的循环里，这个成本通常是值得的。

### 2.1.8 标记

**核心考点**：`mark()`/`reset()` 的用法、什么时候标记失效。

- `mark()`：**`mark = position`**（在当前位置打个记号）。
- `reset()`：**`position = mark`**（回到记号处）。
- 若 **mark 未定义**（值为 -1）时调用 `reset()`，抛 **`InvalidMarkException`**。
- **典型用法**：先 `mark()`，试探性地读一段（如解析变长字段），发现读错了就 `reset()` 回去用另一条规则重读。

```java
buffer.mark();                 // 记下起点
int len = buffer.getShort();   // 试探读长度字段
if (len > buffer.remaining()) {
    buffer.reset();            // 长度不对，退回去
    // ... 改用其它策略
}
```

> [!warning] 哪些操作会丢弃标记？
> **`rewind()`、`clear()`、`flip()` 都会把 mark 置为 -1（丢弃已设置的标记）**。
> 也就是说：只要你在写→读、读→写之间切换，标记就没了。只有 `mark()` 与 `reset()` 之间、且没有调用上述三个方法时，标记才有效。

### 2.1.9 比较

**核心考点**：`equals()` 的三条判定、只比较"剩余元素"、`compareTo()` 的语义。

**`equals()` 判定两个缓冲区相等的三条规则（全都要满足）**：

1. **两个对象的类型相同**（必须都是 `ByteBuffer`、或都是 `IntBuffer`…… 混合类型返回 false）；
2. **两个对象都剩余同样数量的元素**（`remaining()` 相等）；
3. **在每个缓冲区中剩余的（从 position 到 limit 的）数据元素序列必须逐一相同**。

```java
public boolean equals (Object ob) {
    if (this == ob) return true;
    if (!(ob instanceof ByteBuffer)) return false;
    ByteBuffer that = (ByteBuffer)ob;
    if (this.remaining() != that.remaining()) return false;
    int p = this.position();
    for (int i = this.limit() - 1, j = that.limit() - 1; i >= p; i--, j--) {
        if (!equals(this.get(i), that.get(j))) return false;
    }
    return true;
}
```

> [!warning] 关键：`equals()` 比的是"剩余内容"，与 capacity 和 position 的绝对值无关
> 一个 `capacity=100, position=0, limit=5` 的缓冲区，和一个 `capacity=10, position=3, limit=8` 的缓冲区，只要那 5 个元素相同，**`equals()` 返回 `true`**。
> **已经读过的数据（position 之前）不参与比较**，未使用的容量（limit 之后）也不参与比较。

**`compareTo()`**：

- 按**字典序**比较两缓冲区**剩余**的数据元素。
- 与 `equals()` 一样只比较剩余元素。
- **若一个缓冲区是另一个的"前缀"（前 `n` 个元素相同但长度更短），则剩余元素较少的那个更小**。
- **不支持跨类型比较**（类型不同时 `compareTo()` 抛 `ClassCastException`；`equals()` 则是返回 false）。
- 用途：缓冲区**排序**。

### 2.1.10 批量移动

**核心考点**：批量 API 的签名、语义、为什么更高效、异常行为。

- **目的**：使用缓冲区完成"一次读写多个元素"，**提高效率**（减少方法调用与边界检查的开销，且实现通常会走本地内存拷贝）。

```java
public abstract class ByteBuffer extends Buffer implements Comparable {
    // 批量 get
    public ByteBuffer get (byte [] dst);
    public ByteBuffer get (byte [] dst, int offset, int length);
    // 批量 put
    public ByteBuffer put (byte [] src);
    public ByteBuffer put (byte [] src, int offset, int length);
    public ByteBuffer put (ByteBuffer src);   // 从另一个缓冲区批量搬
    // ... 还有各类型的 get/put
}
```

**语义等价关系（必背）**：

```java
buffer.get(myArray);
// 等价于：
for (int i = 0; buffer.hasRemaining(); i++) {
    myArray[i] = buffer.get();
}
// 但批量版本通常更高效（可能使用本地代码）
```

```java
buffer.put(myArray);
// 等价于：
for (int i = 0; i < myArray.length; i++) {
    buffer.put(myArray[i]);
}
```

**关键解析**：

1. **批量 `get(dst)` 受两头上界约束**：既受 `dst.length` 限制，也受缓冲区 `remaining()` 限制。目标是"读满 dst 或读完缓冲区"。
2. **`get(dst, offset, length)` 的语义**：`dst` 从 `offset` 开始填，填 `length` 个；**注意 `offset` 是数组的偏移，不是缓冲区的偏移**。
3. **异常**：
   - 缓冲区剩余不足（要取 length 个但 remaining < length）→ `BufferUnderflowException`。
   - 缓冲区空间不足（要放 length 个但 remaining < length）→ `BufferOverflowException`。
   - **批量操作的原子性语义**：如果空间不足，**不会移动任何数据就抛出异常**（不会"搬一半"）。
4. **`put(ByteBuffer src)`**：
   - 把 `src` 的**剩余数据**（position → limit）搬进 `this`，并**推进 `src` 的 position**（src 被消费掉）。
   - **`src` 不能是 `this` 自身**，否则抛 `IllegalArgumentException`。
   - 空间检查用 `remaining()`。
5. **性能提示**：批量移动通常比逐元素循环快很多，因为实现可以走 `System.arraycopy` 或本地代码。**能用批量就用批量**。

### 2.2 创建缓冲区

**核心考点**：`allocate()` vs `wrap()`；备份数组（backing array）；哪 7 种；`hasArray/array/arrayOffset`。

- **7 种缓冲区类**（见 `2.1`），全部是 **abstract**，**不能直接 `new`**，必须通过静态工厂方法创建。
- **两种创建方式**：

```java
// ① 分配：在 JVM 堆上创建，隐式分配 backing array（间接缓冲区）
ByteBuffer charBuffer = ByteBuffer.allocate(10);

// ② 包装：把已有数组包装成缓冲区
byte[] myArray = new byte[100];
ByteBuffer buffer = ByteBuffer.wrap(myArray);

// 带偏移与长度的包装
ByteBuffer buffer2 = ByteBuffer.wrap(myArray, 12, 42);
```

**`wrap()` 的语义（必背）**：

| 版本 | position | limit | capacity |
|---|---|---|---|
| `wrap(array)` | 0 | `array.length` | `array.length` |
| `wrap(array, offset, length)` | `offset` | `offset + length` | `array.length` |

- **`wrap()` 出来的缓冲区直接以传入的数组作为备份存储（backing array）**，不拷贝数据。因此：
  - 通过缓冲区 `put()` 修改元素 → **数组里对应位置也变了**；
  - 直接改数组元素 → **缓冲区里读到的也变了**。
- **`wrap(myArray, 12, 42)`** 之后：position=12、limit=54、capacity=100。

**备份数组相关 API**：

```java
public abstract boolean hasArray( );        // 是否有可访问的备份数组
public abstract Object array( );            // 返回备份数组（无则抛 UnsupportedOperationException / ReadOnlyBufferException）
public abstract int arrayOffset( );         // 缓冲区第一个元素在备份数组中的偏移量
```

> [!warning] `hasArray()` 为 false 的两种情况
> 1. **直接缓冲区**（`allocateDirect()`）——数据不在 JVM 堆上，没有备份数组；
> 2. **只读缓冲区**（`asReadOnlyBuffer()`）——即使底层有数组也不允许通过 `array()` 暴露（防止写穿）。
>
> 因此**调用 `array()` 之前必须先 `hasArray()` 判断**，否则抛异常。

- **间接缓冲区（non-direct）**：`allocate()` 与 `wrap()` 得到的都是**间接缓冲区**，存在 JVM 堆上，受 GC 管理。

### 2.3 复制缓冲区

**核心考点（高频）**：`duplicate()` / `asReadOnlyBuffer()` / `slice()` 三者都不拷贝数据，区别只在"视图范围"与"只读"。

- **共同点**：三者都**共享底层数据元素**，**不拷贝数据**；新缓冲区都有**自己的 position / limit / mark**（互不影响）。修改一个缓冲区的元素，另一个能看到。
- **若原缓冲区是只读的或直接缓冲区，则复制出来的也是**。

| 方法 | 视图范围 | capacity | 初始 position | 只读？ |
|---|---|---|---|---|
| `duplicate()` | **整个缓冲区** | 与原相同 | 复制自原缓冲区 | 否（跟随原） |
| `asReadOnlyBuffer()` | **整个缓冲区** | 与原相同 | 复制自原缓冲区 | **是**（`put()` 抛 `ReadOnlyBufferException`） |
| `slice()` | **当前 position → limit** | `原.remaining()` | 0 | 否（跟随原） |

**`slice()` 示例（必背）**：

```java
ByteBuffer buffer = ByteBuffer.allocate(8);
buffer.position(3).limit(6);
ByteBuffer slice = buffer.slice();
// slice: capacity = 3 (= 6-3), limit = 3, position = 0
// slice 的第 0 个元素 == buffer 的第 3 个元素（共享存储）
```

**`slice()` 的典型用途**：

1. **切分协议报文**：一个大缓冲区里同时放了 header 和 body，`slice()` 出两个逻辑视图分别处理。
2. **只读地"交出"一段数据**：配合 `asReadOnlyBuffer()`，把数据交给下游但不允许它改。
3. **复用大缓冲区**：避免为每段数据都 `allocate()`。

```java
// 典型：header + body 的切分
ByteBuffer buf = ByteBuffer.allocate(1024);
channel.read(buf);
buf.flip();
buf.limit(HEADER_LEN);
ByteBuffer header = buf.slice();      // 只看到 header
buf.position(HEADER_LEN).limit(buf.capacity());
ByteBuffer body = buf.slice();        // 只看到 body
```

> [!note] 视图的"索引原点"
> `slice()` 创建的新缓冲区 **position 从 0 开始**，它的索引 0 对应**原缓冲区的当前 position**。所以上面例子里 `header.get(0)` 就是报文的第一个字节。

### 2.4 字节缓冲区 ByteBuffer

**核心考点**：ByteBuffer 的特殊地位——**通道只接受 ByteBuffer**。

> [!note] 为什么只有 ByteBuffer 能进通道？
> 因为**字节是操作系统与所有 I/O 设备打交道的最小通用单位**。通道的 `read`/`write` 签名全部是 `read(ByteBuffer)` / `write(ByteBuffer)`。
> 要读写 `int`/`char`/`float` 等类型，要么用**数据元素视图**（`2.4.4` 的 `getInt()` 等），要么用**视图缓冲区**（`2.4.3` 的 `asIntBuffer()` 等）。

### 2.4.1 字节顺序

**核心考点**：大端 / 小端、默认是什么、`order()` 的作用范围、视图缓冲区继承且不可改。

- **字节顺序（endian / byte order）**：多字节数值（如一个 `int` 占 4 字节）在内存中**字节的排列顺序**。
  - **BIG_ENDIAN（大端）**：**高位字节在低地址**（如 `0x12345678` 存为 `12 34 56 78`）。**网络字节序就是大端**。
  - **LITTLE_ENDIAN（小端）**：**低位字节在低地址**（`0x12345678` 存为 `78 56 34 12`）。**x86 架构是小端**。

```java
public final class ByteOrder {
    public static final ByteOrder BIG_ENDIAN;
    public static final ByteOrder LITTLE_ENDIAN;
    public static ByteOrder nativeOrder( );   // 返回本地硬件的字节顺序
}
```

**`ByteBuffer` 的 `order()`**：

```java
public final ByteOrder order( );               // 无参：返回当前字节顺序
public final ByteBuffer order (ByteOrder bo);  // 有参：设置字节顺序，返回 this
```

> [!warning] 默认值（必背）
> **`ByteBuffer` 的字节顺序默认永远是 `BIG_ENDIAN`，与底层硬件无关**。即便你在一台 x86（小端）机器上运行，新建的 `ByteBuffer` 也是大端。
> 这与 `IntBuffer` 等的行为不同——那些是按"元素"而非"字节"组织的，不存在字节顺序问题。

**关键解析**：

1. **字节顺序只对 `ByteBuffer` 有意义**，并且**只影响 `getInt/putInt/getLong/putLong/...` 这类"把多个字节组合成一个基本类型"的操作**（即 `2.4.4` 的数据元素视图）。单纯的 `get()/put()`（单字节）不受影响。
2. **视图缓冲区（`asIntBuffer()` 等）在创建时继承当前 `ByteBuffer` 的字节顺序，并且创建之后不可更改**。
3. **网络通信时必须显式对齐字节顺序**：如果协议规定小端，就要 `buffer.order(ByteOrder.LITTLE_ENDIAN)`；跨架构交换数据（如与 C 程序、与 x86 服务器）时这是必踩的坑。
4. 判断本机：`ByteOrder.nativeOrder()`。

### 2.4.2 直接缓冲区

**核心考点（重中之重）**：为什么直接缓冲区更快、代价是什么、什么时候该用。

- **创建**：`ByteBuffer.allocateDirect(int capacity)`；**判断**：`isDirect()`。
- **本质**：直接缓冲区的内存**不在 JVM 堆上**，而是通过本地代码向操作系统申请的内存（通常是可以直接被 DMA 访问的物理内存）。

```java
ByteBuffer direct = ByteBuffer.allocateDirect(16 * 1024);
System.out.println(direct.isDirect());    // true
System.out.println(direct.hasArray());    // false —— 没有备份数组！
```

**为什么更快（必背，对应第 1 章的拷贝链）**：

**非直接缓冲区**每次 I/O 实际上要经历：

| 步骤 | 动作 |
|---|---|
| ① | 内核把数据读到**内核缓冲区**（DMA） |
| ② | JVM **在操作系统的本地内存中创建一个临时的直接缓冲区** |
| ③ | 把数据从内核缓冲区**拷贝**到这个临时直接缓冲区 |
| ④ | 再把数据从临时直接缓冲区**拷贝**到 JVM 堆上的非直接缓冲区 |
| ⑤ | 之后每次调用还可能重复 ②~④ |

**直接缓冲区**省掉了 ② 和 ④ 中的中间环节——**内核可以直接与这块内存打交道**。

> [!note] 原文的补充
> 通道**只接收 `ByteBuffer` 作为参数**。如果传入的是非直接缓冲区，**通道每次调用都会隐含地创建一个临时直接缓冲区**（JVM 会尽力缓存复用，但拷贝与分配开销仍在）。

**代价（必背）**：

1. **分配与释放成本更高**：`allocateDirect()` 是一次本地内存分配，比堆上 `allocate()`（只是 new 一个数组）贵得多。
2. **不受 GC 常规管理**：内存在堆外，不受 `-Xmx` 常规堆回收路径管理（Java 对象引用本身在堆上，被回收时通过清理机制释放本地内存）；**内存占用不直观，容易 OOM（Direct buffer memory）**。
3. **因此原文明确建议**：**只把直接缓冲区分配给那些"大、生命周期长、可复用"的 I/O 缓冲区**。用完就扔的小缓冲区，用堆上的 `allocate()` 反而更快。

| 对比项 | `allocate()`（非直接） | `allocateDirect()`（直接） |
|---|---|---|
| 内存位置 | JVM 堆 | 堆外（本地内存） |
| `isDirect()` | false | true |
| `hasArray()` | true | **false** |
| 分配成本 | 低 | **高** |
| I/O 性能 | 每次可能有隐式拷贝 | **高**（少一次拷贝） |
| GC 管理 | 常规 | 间接（清理机制） |
| 适用 | 小、短命、用完即弃 | **大、长命、可复用** |

### 2.4.3 视图缓冲区

**核心考点**：`asXxxBuffer()` 六兄弟、共享数据、索引单位、capacity 计算、字节顺序继承且不可改。

- **API**（在 `ByteBuffer` 上）：

```java
public abstract CharBuffer   asCharBuffer( );
public abstract ShortBuffer  asShortBuffer( );
public abstract IntBuffer    asIntBuffer( );
public abstract LongBuffer   asLongBuffer( );
public abstract FloatBuffer  asFloatBuffer( );
public abstract DoubleBuffer asDoubleBuffer( );
```

**关键解析**：

1. **视图缓冲区与底层 `ByteBuffer` 共享数据**，不拷贝。一边改另一边可见。
2. **索引单位变了**：视图的索引是"**元素个数**"，不是字节数。视图的 `get(0)` 取的是底层第 0~N 个字节组成的那个元素（N = 类型字节数）。
3. **capacity 计算（向下取整）**：

   ```
   视图 capacity = 底层 ByteBuffer 当前 remaining() / 类型字节数
   ```

   例如：一个 `remaining()` 为 100 字节的 `ByteBuffer`，`asIntBuffer()` 得到的 `IntBuffer` capacity = **25**（100 / 4）；如果 remaining 是 99，则 capacity = **24**（末尾 3 个字节被丢弃，凑不出一个 int）。

4. **视图从 `ByteBuffer` 的当前 position 开始**（不是从 0）。这与 `slice()` 一致。
5. **字节顺序（重点）**：视图**在创建时继承** `ByteBuffer` 当前的 `order()`，并且**创建之后不可更改**——视图上的 `order()` 是只读的，改底层 `ByteBuffer` 的 order 也不会影响已创建的视图。

   ```java
   ByteBuffer bb = ByteBuffer.allocate(8);
   bb.order(ByteOrder.LITTLE_ENDIAN);
   IntBuffer ib = bb.asIntBuffer();     // ib 用 LITTLE_ENDIAN
   bb.order(ByteOrder.BIG_ENDIAN);      // 改底层不影响 ib
   ```

6. **视图不能被通道直接使用**（通道只认 `ByteBuffer`）。视图是**给人用的**（方便按类型处理数据），通道那一层仍然用 `ByteBuffer`。
7. **典型用法**：解析固定格式的二进制协议（如消息头里 4 字节长度 + 4 字节类型 + 8 字节时间戳 → `asIntBuffer()` / `asLongBuffer()`）。

### 2.4.4 数据元素视图

**核心考点**：`getInt()` 这类方法是什么、相对/绝对、与字节顺序的关系、异常。

- **定义**：`ByteBuffer` 提供了一套**直接读写多字节基本类型**的方法，这些方法是**字节顺序敏感**的——按缓冲区当前的 `order()` 把若干字节组合成（或拆分成）一个值。

```java
// CharBuffer 之外，ByteBuffer 额外提供：
public abstract char   getChar( );          public abstract ByteBuffer putChar  (char value);
public abstract short  getShort( );         public abstract ByteBuffer putShort (short value);
public abstract int    getInt( );           public abstract ByteBuffer putInt   (int value);
public abstract long   getLong( );          public abstract ByteBuffer putLong  (long value);
public abstract float  getFloat( );         public abstract ByteBuffer putFloat (float value);
public abstract double getDouble( );        public abstract ByteBuffer putDouble(double value);

// 每个都有绝对版本（带 index，不改变 position）
public abstract int getInt (int index);
public abstract ByteBuffer putInt (int index, int value);
// ... 其余同理
```

**关键解析**：

1. **相对版本会推进 position**，推进的**字节数**等于类型大小：`getChar()` 前进 2、`getInt()`/`getFloat()` 前进 4、`getLong()`/`getDouble()` 前进 8、`getShort()` 前进 2。
2. **绝对版本不改变 position**（与 `2.1.3` 的绝对存取规则一致）。
3. **空间不足时抛 `BufferUnderflowException`**：例如 `remaining() = 3` 时调 `getInt()`（需要 4 字节）会抛异常。
4. **字节顺序敏感**：同一个 `ByteBuffer` 内容，在 `BIG_ENDIAN` 与 `LITTLE_ENDIAN` 下 `getInt()` 得到的数值不同。**这是跨系统通信的头号陷阱**。
5. **没有 `getBoolean()` / `putBoolean()`**——布尔不是多字节类型。
6. **用途**：手工解析 / 组装二进制协议报文（比视图缓冲区更灵活，可以在同一个 `ByteBuffer` 上混用 `get()`、`getShort()`、`getInt()`）。

```java
// 解析：2 字节长度 + 1 字节类型 + 4 字节时间戳
ByteBuffer bb = ...;
bb.order(ByteOrder.BIG_ENDIAN);
short len   = bb.getShort();   // position += 2
byte  type  = bb.get();        // position += 1
long  ts    = bb.getInt();     // position += 4  (32 位时间戳)
```

---

## 第 3 章 通道 Channel

### 3.1 通道基础

**核心考点**：Channel 是什么、与流（Stream）的区别、单向/双向、"通道性能受 I/O 服务限制"。

- **定义**：**`Channel` 代表与一个 I/O 服务（如文件、socket）的连接**。通道是 NIO 中数据传输的**管道**，数据总是**在通道与缓冲区之间**流动。

```java
public interface Channel {
    public boolean isOpen( );
    public void close( ) throws IOException;
}
```

**与 `[[JavaIO]]` 流的区别（必背对比表）**：

| 维度 | IO 流（Stream） | NIO 通道（Channel） |
|---|---|---|
| 方向 | **单向**（`InputStream` 只能读、`OutputStream` 只能写） | **可双向**（实现 `ByteChannel` 的既能读又能写） |
| 数据单位 | 一次一个字节 / 字节数组 | **缓冲区（块）** |
| 阻塞 | 通常阻塞 | **可非阻塞**（面向流的通道） |
| 与操作系统的贴合度 | 较高层抽象 | 更贴近 OS，支持 `position`/`lock`/`map`/`transferTo` 等 |
| 选择器 | 不支持 | 支持（`SelectableChannel`） |

**单向 vs 双向（必背）**：

```java
public interface ReadableByteChannel extends Channel {
    public int read (ByteBuffer dst) throws IOException;
}
public interface WritableByteChannel extends Channel {
    public int write (ByteBuffer src) throws IOException;
}
public interface ByteChannel extends ReadableByteChannel, WritableByteChannel { }
```

- 只实现 `ReadableByteChannel` 或 `WritableByteChannel` 之一 → **单向**；
- 实现 `ByteChannel`（即两者都实现）→ **双向**。

> [!warning] 接口上双向 ≠ 实际可以双向读写（易错点）
> **原文关键句**："一个文件可以在不同的时候以不同的权限打开。从 `FileInputStream` 对象的 `getChannel()` 方法获取的 `FileChannel` 对象是**只读**的，不过**从接口声明的角度来看却是双向的**，因为 `FileChannel` 实现 `ByteChannel` 接口。在这样一个通道上调用 `write()` 方法将抛出**未经检查的 `NonWritableChannelException`** 异常，因为 `FileInputStream` 对象总是以 read-only 的权限打开文件。"
>
> **记住**：**通道会连接一个特定 I/O 服务，且通道实例的性能受它所连接的 I/O 服务的特征限制**。一个连接到只读文件的 Channel 实例不能进行写操作，**即使该实例所属的类有 `write()` 方法**。
> 同理：`FileOutputStream.getChannel()` 得到的通道上 `read()` 会抛 `NonReadableChannelException`。

**阻塞与非阻塞**：

- **非阻塞模式的通道永远不会让调用的线程休眠**。请求的操作要么立即完成，要么返回一个结果表明未进行任何操作。
- **只有面向流的（stream-oriented）通道，如 sockets 和 pipes 才能使用非阻塞模式**。**`FileChannel` 永远阻塞**（它也不是 `SelectableChannel`）。

### 3.1.1 打开通道

- **I/O 的广义分类**：**File I/O** 与 **Stream I/O**。

**File 通道（不能 new，只能"借"）**：

> [!warning] `FileChannel` 没有公开的 `open()` 工厂方法
> **`FileChannel` 只能通过在一个打开的 `RandomAccessFile`、`FileInputStream` 或 `FileOutputStream` 对象上调用 `getChannel()` 来获取**。直接调用 `FileChannel.open()` 是不可能的（在 NIO 时代；NIO.2 才引入 `FileChannel.open(Path, ...)`，本语料未涉及）。

```java
RandomAccessFile raf = new RandomAccessFile("somefile", "r");
FileChannel fc = raf.getChannel();            // 只读（因为 "r"）
```

**Socket 通道（有工厂方法）**：

```java
SocketChannel sc = SocketChannel.open( );
sc.connect(new InetSocketAddress("somehost", someport));

ServerSocketChannel ssc = ServerSocketChannel.open( );
ssc.socket( ).bind(new InetSocketAddress(1234));

DatagramChannel dc = DatagramChannel.open( );
```

**第三种方式：把流"包"成通道**（见 `3.7` 的 `Channels` 工具类）：

```java
ReadableByteChannel source = Channels.newChannel(System.in);
WritableByteChannel dest   = Channels.newChannel(System.out);
```

### 3.1.2 使用通道

原文给出的 `ChannelCopy` 示例（**注意：两条中文注释疑为写反，见开头 `> [!warning]` 第 2 条**）：

```java
public class ChannelCopy {
    public static void main(String[] args) throws Exception {
        ReadableByteChannel source = Channels.newChannel(System.in);
        WritableByteChannel dest   = Channels.newChannel(System.out);
        channelCopy1(source, dest);
        //channelCopy2(source, dest);
        source.close();
        dest.close();
    }

    // 原文注释：产生数据复制，但是更少的系统调用
    private static void channelCopy1(ReadableByteChannel src,
                                     WritableByteChannel dest) throws Exception {
        ByteBuffer buffer = ByteBuffer.allocateDirect(16 * 1024);
        while (src.read(buffer) != -1) {
            buffer.flip();
            dest.write(buffer);
            buffer.compact();      // 保留未写完的数据
        }
        buffer.flip();
        while (buffer.hasRemaining()) {
            dest.write(buffer);
        }
    }

    // 原文注释：不需要数据复制，但是需要更多的系统调用
    private static void channelCopy2(ReadableByteChannel src,
                                     WritableByteChannel dest) throws Exception {
        ByteBuffer buffer = ByteBuffer.allocateDirect(16 * 1024);
        while (src.read(buffer) != -1) {
            buffer.flip();
            while (buffer.hasRemaining()) {
                dest.write(buffer);   // 内层循环：多次 write 调用
            }
            buffer.clear();
        }
    }
}
```

**关键解析（按代码事实，不按注释）**：

| 版本 | 缓冲处理 | 特点 |
|---|---|---|
| `channelCopy1` | `flip()` → `write()` 一次 → **`compact()`** | `write()` 可能只写出一部分，`compact()` 把未写出的挪到开头，下次循环继续写。**`compact()` 会拷贝数据**；`write()` 调用次数少 |
| `channelCopy2` | `flip()` → **`while(hasRemaining()) write()`** → `clear()` | 内层循环保证一次 `read()` 的数据**全部写出**，然后 `clear()`。**不搬数据，但 `write()` 调用次数多** |

> [!warning] 两个版本都要注意的收尾
> `channelCopy1` 在 `while` 循环**结束后**还有一段"收尾"：再 `flip()` 一次，把 `compact()` 之后残留的数据写完。
> **原因**：`src.read()` 返回 -1（EOF）时跳出循环，此时缓冲区里可能还有 `compact()` 留下的未写数据。**忘记这段收尾会丢掉最后一块数据**——这是 `compact()` 写法的经典 bug。
> `channelCopy2` 因为内层循环保证每次都写完，所以不需要收尾。

**通用要点**：

1. **通道与缓冲区配合的标准姿势**：`read(buf)` → `buf.flip()` → 处理 / `write(buf)` → `buf.clear()`（或 `compact()`）。
2. **`:= -1` 的判断**：`read()` 返回 `-1` 表示**已到末尾（EOF）**；返回 `0` 表示**本次没读到**（非阻塞时常见）。
3. **`write()` 不一定一次写完**，要看 `hasRemaining()`（这就是 `channelCopy2` 内层 `while` 存在的原因）。
4. 示例用的是 **`allocateDirect(16*1024)`**——正是"大、复用"的直接缓冲区典型用法。

### 3.1.3 关闭通道

**核心考点**：通道不能复用、`close()` 可能阻塞、中断语义（两个异常）、异步关闭。

1. **与缓冲区不同，通道不能被重复使用**。一个打开的通道即代表与一个特定 I/O 服务的**特定连接**并封装该连接的状态。**当通道关闭时，那个连接会丢失**。
2. **`close()` 可能导致阻塞**：调用 `close()` 时，**可能会导致在通道关闭底层 I/O 服务的过程中线程暂时阻塞，哪怕该通道处于非阻塞模式**。阻塞行为高度取决于操作系统或文件系统。
3. **多次 `close()` 无害**：
   - 在一个通道上多次调用 `close()` 没有坏处；
   - **但如果第一个线程在 `close()` 中阻塞，那么在它完成关闭之前，任何其他调用 `close()` 的线程都会阻塞**；
   - **后续在该已关闭通道上调用 `close()` 不会产生任何操作，只会立即返回**。

**中断语义（`InterruptibleChannel`，必背）**：

```java
public interface InterruptibleChannel extends Channel {
    public void close( ) throws IOException;
}
```

| 场景 | 结果 |
|---|---|
| ① 一个线程在通道上被阻塞，同时被另一个线程 `interrupt()` | **通道被关闭**，被阻塞线程收到 **`ClosedByInterruptException`** |
| ② 线程的 interrupt status **已**被设置，且该线程**试图访问**一个通道 | **通道立即被关闭**，同时抛出**同样的 `ClosedByInterruptException`** |
| ③ 通道被 `close()`（异步关闭），而另一线程正阻塞在该通道的 I/O 上 | 所有休眠在该通道上的线程**被唤醒**并收到 **`AsynchronousCloseException`**，随后通道关闭并不可用 |

- **interrupt status 相关 API**：
  - `Thread.interrupt()` —— 设置目标线程的 interrupt status；
  - `thread.isInterrupted()` —— **测试**某线程当前的 interrupt status（**不清除**）；
  - **`Thread.interrupted()`**（静态）—— **测试并清除当前线程**的 interrupt status。
- **可中断的通道也是可以异步关闭的**：实现 `InterruptibleChannel` 的通道**可以在任何时候被关闭**，即使有另一个被阻塞的线程在等待该通道上的 I/O 操作完成。

> [!question] 为什么语义这么"苛刻"？
> 一旦线程被中断，通道就**直接关闭**（而不是"取消这次操作、通道仍然可用"）。这看起来很粗暴，但**这正是 NIO 架构为实现可依赖性（dependability）而付出的代价**——因为它无法保证"取消一次 I/O 后通道仍处于一致状态"。
> **实践含义**：**不要用中断来"取消"一次通道 I/O**；中断意味着"这个连接废了，要重建"。

### 3.2 Scatter / Gather

**核心考点**：矢量 I/O、scatter 与 gather 的方向、为什么要用直接缓冲区、API 签名。

- **定义**：**Scatter/Gather（有时也被称为矢量 I/O，vectored I/O）是指在多个缓冲区上实现一个简单的 I/O 操作**。

| 方向 | 名称 | 行为 |
|---|---|---|
| **write** | **gather（汇聚）** | 数据从**几个缓冲区按顺序抽取**，并沿着通道发送。效果就好比全部缓冲区的内容被**连结**起来，并在发送前存放到一个大的缓冲区中 |
| **read** | **scatter（发散）** | 从通道读取的数据会**按顺序被散布到多个缓冲区**，**将每个缓冲区填满**，直至通道中的数据或缓冲区的最大空间被消耗完 |

- **缓冲区本身并不需要具备 gather 的能力**（通常它们也没有此能力）——这是**通道**提供的能力。
- **性能（必背）**：
  > "大多数现代操作系统都支持**本地矢量 I/O（native vectored I/O）**。当您在一个通道上请求一个 Scatter/Gather 操作时，该请求会被**翻译为适当的本地调用**来直接填充或抽取缓冲区，**减少或避免了缓冲区拷贝和系统调用**。"
  > **Scatter/Gather 应该使用直接的 ByteBuffer（`allocateDirect`）以从本地 I/O 获取最大性能优势。**

**API**：

```java
public interface ScatteringByteChannel extends ReadableByteChannel {
    public long read (ByteBuffer [] dsts) throws IOException;
    public long read (ByteBuffer [] dsts, int offset, int length) throws IOException;
}

public interface GatheringByteChannel extends WritableByteChannel {
    public long write (ByteBuffer [] srcs) throws IOException;
    public long write (ByteBuffer [] srcs, int offset, int length) throws IOException;
}
```

**关键解析**：

1. **返回值是 `long`**（不是 `int`）——因为是多个缓冲区的**总字节数**。
2. **带 `offset/length` 的版本**：只对数组中的**第 offset 个到第 offset+length-1 个**缓冲区做操作（用于缓冲区池 / 复用数组）。
3. **`offset` / `length` 是数组索引，不是缓冲区内的位置**。

**典型用法：变长协议报文的读（header + body）**：

```java
// ① 先读固定长度的 header
ByteBuffer header = ByteBuffer.allocate(HEADER_LENGTH);
channel.read(header);
header.flip();
int bodyLength = parseBodyLength(header);   // 从 header 判断 body 长度

// ② 再按 body 长度读 body
ByteBuffer body = ByteBuffer.allocate(bodyLength);
channel.read(body);
```

用 Scatter 可以一次搞定（**前提是 header 与 body 长度都已知**）：

```java
ByteBuffer header = ByteBuffer.allocate(HEADER_LENGTH);
ByteBuffer body   = ByteBuffer.allocate(bodyLength);
ByteBuffer[] buffers = { header, body };
long total = channel.read(buffers);      // 先填满 header，再填 body
```

**Gather 写（header + body 一次写出）**：

```java
ByteBuffer[] out = { headerBuf, bodyBuf };
channel.write(out);     // 按数组顺序依次发送
```

> [!note] Scatter/Gather 的适用边界
> **Scatter 适用于"每一段长度已知"的场景**（如固定长度的协议头 + 已知长度的 body）。如果长度要先读出来才知道（变长），就只能像上面那样分两步读——这时 Scatter 帮不上忙。
> Gather 则天然适合"把若干段拼成一个报文一次写出"（省掉手工拼接的一次拷贝 + 多次 write 系统调用）。

### 3.3 文件通道 FileChannel

**核心考点**：如何获取、`position/size/truncate/force`、绝对读写与多线程、文件空洞。

- **获取方式**：只能通过 `RandomAccessFile` / `FileInputStream` / `FileOutputStream` 的 **`getChannel()`**（见 `3.1.1`）。
- **`FileChannel` 实现 `ByteChannel, GatheringByteChannel, ScatteringByteChannel`**，因此**支持 Scatter/Gather**。
- **`FileChannel` 永远阻塞，不可非阻塞，也不可选择**（不是 `SelectableChannel`，见 `4.1.1`）。

> [!note] 语料未明确说明的一点
> 语料在本节**没有**给出 `FileChannel` 的线程安全性原文表述（本笔记不做断言）。但 `3.3.1` 明确说了：**带 position 参数的绝对 `read()`/`write()` 可以让多个线程并发访问同一个文件而互不干扰，因为每次调用都是原子性的、不依靠调用之间系统所记住的状态**。见下。

### 3.3.1 访问文件

**API**：

```java
public abstract class FileChannel extends AbstractChannel
        implements ByteChannel, GatheringByteChannel, ScatteringByteChannel {
    public abstract int  read  (ByteBuffer dst) throws IOException;
    public abstract int  read  (ByteBuffer dst, long position) throws IOException;
    public abstract int  write (ByteBuffer src) throws IOException;
    public abstract int  write (ByteBuffer src, long position) throws IOException;
    public abstract long position( ) throws IOException;
    public abstract void position (long newPosition) throws IOException;
    public abstract long size( ) throws IOException;
    public abstract void truncate (long size) throws IOException;
    public abstract void force (boolean metaData) throws IOException;
}
```

（**注**：原文写作 `extends AbstractChannel`，真实 JDK 为 `extends AbstractInterruptibleChannel`，见开头 `> [!warning]` 第 1 条。）

**逐条解析**：

| 方法 | 语义 | 关键点 |
|---|---|---|
| `read(dst)` | 从**当前 position** 读到 dst | **推进 position**；返回 -1 表示 EOF |
| `read(dst, position)` | **绝对读** | **不改变通道的 position** |
| `write(src)` | 从**当前 position** 写 | **推进 position** |
| `write(src, position)` | **绝对写** | **不改变通道的 position** |
| `position()` / `position(long)` | 获取 / 设置当前位置 | 与 `RandomAccessFile.seek()` 对应 |
| `size()` | 文件大小（字节） | — |
| `truncate(size)` | 把文件**砍到**指定大小 | 用于**减少**文件 size；超出部分丢弃 |
| `force(metaData)` | 强制把尚未落盘的数据刷到磁盘 | 类似 `FileDescriptor.sync()`；`metaData=true` 时连文件元数据（修改时间、权限等）一起刷 |

**关键解析（必背）**：

1. **EOF 判定**：**"如果 position 值达到了文件大小的值（可通过 `size()` 返回），`read()` 方法会返回一个文件尾条件值（-1）。"**
2. **写会扩展文件，读不会**：**"不同于缓冲区的是，如果实现 `write()` 方法时 position 前进到超过文件大小的值，该文件会**扩展**以容纳新写入的字节。"**（缓冲区写超 limit 是抛 `BufferOverflowException`，文件则是自动扩展——**这是两者的本质差别**。）
3. **绝对读写的三大优势（原文）**：
   - **不改变当前的文件 position**（通道状态无需更新）；
   - **更加有效率**——操作请求可以直接传到本地代码；
   - **多个线程可以并发访问同一个文件而不会相互产生干扰**，因为**每次调用都是原子性的（atomic），并不依靠调用之间系统所记住的状态**。
   > 这是"无状态 I/O"的威力：把 position 变成参数，通道就不需要在调用之间维护共享状态了。
4. **`truncate()`**：原文说"当需要减少一个文件的 size 时，`truncate()` 方法会砍掉您所指定的新 size 之后的所有字节"。

> [!warning] 文件空洞（file hole）
> **"带 position 参数的 `write()` 会在文件末尾和新写入的文件位置处产生文件空洞。"**
> 也就是说：用绝对 `write(buf, 1000)` 往一个只有 100 字节的文件写，中间的 100~999 字节就是**文件空洞**：
> - **读取空洞区域返回 0 字节**；
> - **空洞不占用实际的磁盘块**（稀疏文件）。
>
> 原文示例变量名为 **`holy`**（应为 `hole`，见开头 `> [!warning]` 第 3 条）。

### 3.3.2 文件锁定

**核心考点（高频）**：`lock()` vs `tryLock()`、共享 vs 独占、**锁的是文件不是通道也不是线程**、`OverlappingFileLockException`、建议锁。

```java
public abstract class FileChannel extends AbstractChannel ... {
    public final FileLock lock( ) throws IOException;
    public abstract FileLock lock (long position, long size, boolean shared) throws IOException;
    public final FileLock tryLock( ) throws IOException;
    public abstract FileLock tryLock (long position, long size, boolean shared) throws IOException;
}
```

| 方法 | 阻塞？ | 无法获得锁时 |
|---|---|---|
| `lock()` / `lock(pos, size, shared)` | **阻塞**——一直等到获得锁 | 一直等待（或抛异常，如 `OverlappingFileLockException` / `IOException`） |
| `tryLock()` / `tryLock(pos, size, shared)` | **非阻塞** | **返回 `null`** |

**参数语义**（`position` / `size` 与 `map()` 的两个参数语义相同）：

- `position`：锁定区域的**起始位置**；
- `size`：锁定区域的**字节数**；
- `shared`：**`true` = 请求共享锁（读锁）**；**`false` = 请求独占锁（写锁）**；
- **无参版本等价于 `lock(0L, Long.MAX_VALUE, false)`**（锁定整个文件、独占）。

**`FileLock` 的 API**：

```java
public abstract class FileLock {
    public final FileChannel channel( );     // 该锁来自哪个通道
    public final long position( );           // 锁定区域起始
    public final long size( );               // 锁定区域大小
    public final boolean isShared( );        // 是否共享锁
    public final boolean overlaps (long position, long size);  // 区域是否重叠
    public abstract boolean isValid( );      // 锁是否还有效
    public abstract void release( ) throws IOException;        // 释放锁
}
```

> [!warning] 三条最易错的语义（必背）
> 1. **锁的对象是文件，不是通道，也不是线程。**
>    > "锁是在文件上的，不是在通道或线程上的。"
>    **因此文件锁不适合用来做线程间的同步**——同一 JVM 内，两个线程在同一个 `FileChannel` 上竞争**同一区域**的锁，会抛 **`OverlappingFileLockException`**（未检查异常），因为对同一个 JVM 进程而言锁已经"被自己持有"了。
> 2. **锁是"建议锁"（advisory lock），不是强制锁**。它**依赖于所有参与进程的协作**——不检查锁的进程照样可以读写文件。
> 3. **共享 / 独占的具体语义依赖底层操作系统**。有些 OS 不支持共享锁，此时**所有锁都被当作独占锁处理**。所以**不能把 `shared=true` 当成可移植的保证**。
>
> 补充要点：
> - 锁定区域**可以超出文件的当前大小**，并随着文件增长而覆盖新增部分（这也是"锁住未来写入区域"的常用技巧）。
> - 锁在**通道关闭**或 **JVM 退出**时自动释放；也可用 `release()` 显式释放。
> - 锁与文件位置（position）无关——两者是独立的概念。
> - `FileLock` 对象本身是线程安全的，多线程可安全访问它。

### 3.4 内存映射文件

**核心考点**：`map()` 的三个 `MapMode`、为什么快、什么时候不该用、`load/isLoaded/force`。

```java
public abstract class FileChannel extends AbstractChannel ... {
    public abstract MappedByteBuffer map (MapMode mode, long position, long size);
    public static class MapMode {
        public static final MapMode READ_ONLY;
        public static final MapMode READ_WRITE;
        public static final MapMode PRIVATE;
    }
}
```

**三个 `MapMode`（必背对比表）**：

| 模式 | 能写吗 | 修改会写回文件吗 | 其他进程可见吗 |
|---|---|---|---|
| **`READ_ONLY`** | **不能**（尝试写抛 `ReadOnlyBufferException`） | — | — |
| **`READ_WRITE`** | 能 | **会**（最终会写回磁盘文件） | **会**（能读到改动；可见时机取决于 OS） |
| **`PRIVATE`** | 能 | **不会**（**copy-on-write**：改动只在本进程内可见，写到私有副本） | **不会** |

- **参数**：`position` 与 `size` 的语义**与 `lock()` 方法的这两个参数一样**（起始位置 + 字节数）。
- **返回 `MappedByteBuffer`**，它是 **`ByteBuffer` 的子类**，而且**是直接缓冲区**。

**为什么快（对应第 1 章）**：

- 内存映射把**文件的一段区域直接映射到进程的虚拟地址空间**（见 `1.4.2`）。此后访问这段区域就像访问一个普通的字节数组，**没有 `read()` 系统调用，也没有内核空间 → 用户空间的拷贝**。
- **原文**：一旦数据被映射进来（页被换入），**"它就能以完全的硬件速度再次被访问而不需要再次调用系统命令来获取数据"**。
- **特别适合**：**"那些包含索引以及其他需频繁引用或更新的内容的巨大而结构化文件能因内存映射机制受益非常多"**（典型：数据库索引文件、大日志的随机访问）。

> [!warning] 什么时候**不该**用内存映射（必背）
> 1. **小文件 / 一次性小读取不划算**。建立映射要建页表、可能触发缺页；映射只读 30 字节，"比常规读 30 字节要多做很多工作"。**只映射较大的文件**。
> 2. **受页对齐与页大小限制**（见 `1.4.2`/`1.4.3`）：映射的单位是页，因此粒度有限。
> 3. **映射是"一次性"的**：`map()` 返回的缓冲区**一直有效直到被垃圾回收**（期间文件一直被"占用"）。
> 4. **关闭通道不会使映射失效**——映射独立于通道存在。
> 5. **单次映射的大小受 `int` 索引限制**：`MappedByteBuffer` 用 `int` 做元素索引，**一次映射不宜超过 2 GB**（超大文件要分段映射）。
> 6. **内存占用不直观**：映射区域占用的物理内存由 OS 按需换入换出，不受 `-Xmx` 约束，容易造成系统级内存压力。

**`MappedByteBuffer` 的特有 API**：

```java
public abstract class MappedByteBuffer extends ByteBuffer {
    public final MappedByteBuffer load( );      // 把整个文件加载到内存（尽量让它常驻）
    public final boolean isLoaded( );           // 是否已完全驻留在物理内存中
    public final MappedByteBuffer force( );     // 把对该缓冲区内容的改动强制写回磁盘
}
```

| 方法 | 作用 | 注意 |
|---|---|---|
| `load()` | **尽量**把文件内容加载进物理内存并常驻 | 只是**提示**，不保证；可能触发大量缺页 |
| `isLoaded()` | 判断文件是否已完全驻留物理内存 | 结果只是一个"快照"，可能立刻变化 |
| `force()` | 把改动**强制刷到磁盘** | 对 `READ_ONLY` 模式无意义；**对 `PRIVATE`（copy-on-write）模式也无意义**（本来就不写回） |

### 3.4.1 Channel-to-Channel 传输（零拷贝）

**核心考点（本篇的"零拷贝"落点，必背）**：只有 `FileChannel` 有这两个方法、不需要中间缓冲区、语义与限制。

```java
public abstract class FileChannel extends AbstractChannel ... {
    public abstract long transferTo  (long position, long count, WritableByteChannel target);
    public abstract long transferFrom (ReadableByteChannel src, long position, long count);
}
```

> [!abstract] 这就是语料里的"零拷贝"
> **原文**："`transferTo()` 和 `transferFrom()` 方法允许将一个通道**交叉连接**到另一个通道，而**不需要通过一个中间缓冲区来传递数据**。"
> 本语料没有使用"零拷贝（zero-copy）"这个词，但这里描述的正是它：**数据在内核空间内直接从一个通道搬到另一个通道，不经过用户空间的缓冲区**。在最好的情况下（文件 → 网络 socket），数据甚至可以由 DMA 直接从文件缓存送到网卡，CPU 完全不参与拷贝。

**关键解析（逐条对应原文）**：

1. **只有 `FileChannel` 类有这两个方法**，因此 **channel-to-channel 传输中通道之一必须是 `FileChannel`**。
2. **不能在 socket 通道之间直接传输数据**。但 socket 通道实现了 `WritableByteChannel` / `ReadableByteChannel`，所以：
   - **文件内容 → socket**：`fileChannel.transferTo(...)`，target 是 socket 通道；
   - **socket → 文件**：`fileChannel.transferFrom(socketChannel, ...)`。
3. **不更新 position**：**"直接的通道传输不会更新与某个 `FileChannel` 关联的 position 值。请求的数据传输将从 `position` 参数指定的位置开始，传输的字节数不超过 `count` 参数的值。"**
4. **返回值是实际传输的字节数，可能少于请求的字节数**（必须循环处理！）。
5. **`transferTo()` 的两种提前终止**：
   - **如果 `position + count` 大于文件的 size**，传输会在**文件尾**终止；
   - **如果目标是非阻塞模式的 socket 通道**，那么当**发送队列（send queue）满了**之后传输就可能终止；**如果输出队列（output queue）已满，可能一个字节都发不出去（返回 0）**。
6. **`transferFrom()` 的两种提前终止**：
   - **如果来源 `src` 是另一个 `FileChannel` 并且已经到达文件尾**，传输将提早终止；
   - **如果来源 `src` 是一个非阻塞 socket 通道**，**只有当前处于队列中的数据才会被传输**（可能没有数据，即返回 0）。
7. **通用规律**：**"许多通道实现都是提供它们当前队列中已有的数据，而不是等待您请求的全部数据都准备好。"** ——所以**必须用循环 + 判断返回值**。

**原文示例 `ChannelTransfer`**（把文件内容直接"cat"到 `System.out`）：

```java
public class ChannelTransfer {
    public static void main(String[] args) throws Exception {
        String[] files = new String[]{"jQueryDemo2.html"};
        catFiles(Channels.newChannel(System.out), files);
    }

    private static void catFiles(WritableByteChannel target, String[] files) throws Exception {
        for (int i = 0; i < files.length; i++) {
            FileInputStream fis = null;
            FileChannel channel = null;
            try {
                fis = new FileInputStream(files[i]);
                channel = fis.getChannel();
                channel.transferTo(0, channel.size(), target);
            } finally {
                fis.close();
                channel.close();
            }
        }
    }
}
```

**生产环境的正确写法（循环 + 防死循环）**：

```java
FileChannel in = new FileInputStream("src.bin").getChannel();
WritableByteChannel out = Channels.newChannel(System.out);   // 或 SocketChannel
long pos = 0, size = in.size();
while (pos < size) {
    long n = in.transferTo(pos, size - pos, out);
    if (n <= 0) {
        break;              // 目标队列满 / 无法继续：必须退出，否则死循环
    }
    pos += n;
}
```

> [!warning] 两个必踩的坑
> 1. **返回值可能小于 count，必须循环**。原文示例 `channel.transferTo(0, channel.size(), target)` **一次调用就完事**是**不严谨的**——在目标是非阻塞 socket 时很可能只传了一部分。
> 2. **返回 0 时不能继续空转**。若目标发送队列满，`transferTo()` 会返回 0；**不加 `break` 就是 100% CPU 的死循环**。遇到 0 的正确做法是：**把该通道注册 `OP_WRITE` 到 Selector，等可写事件再继续传**（这也正是 `OP_WRITE` 存在的意义）。

### 3.5 Socket 通道

**核心考点**：三个类、为什么有价值（伸缩性）、与 `java.net` socket 的对等关系。

**三个 socket 通道类**：

| 类 | 协议 / 角色 | 是否实现读写接口 |
|---|---|---|
| **`DatagramChannel`** | UDP | **是**（读 / 写） |
| **`SocketChannel`** | TCP 客户端（也可是已建立的连接） | **是**（读 / 写） |
| **`ServerSocketChannel`** | TCP 服务端监听 | **否**——它**只负责监听传入的连接和创建新的 `SocketChannel` 对象，它本身从不传输数据** |

**价值（必背原文）**：

> "新的 socket 通道类可以运行**非阻塞模式**并且是**可选择**的。这两个性能可以激活大程序（如网络服务器和中间件组件）**巨大的可伸缩性和灵活性**，**再也没有为每个 socket 连接使用一个线程的必要了**，也避免了管理大量线程所需的**上下文交换总开销**。借助新的 NIO 类，**一个或几个线程就可以管理成百上千的活动 socket 连接**了并且只有很少甚至可能没有性能损失。"

**继承关系**：**全部 socket 通道类（`DatagramChannel`、`SocketChannel` 和 `ServerSocketChannel`）都是由位于 `java.nio.channels.spi` 包中的 `AbstractSelectableChannel` 引申而来**。这意味着**可以用一个 `Selector` 对象来执行 socket 通道的有条件的选择（就绪选择）**。

**与传统 socket 的对等关系（必背，易错）**：

- 全部 socket 通道类**在被实例化时都会创建一个对等 socket 对象**（`java.net` 的 `Socket`、`ServerSocket`、`DatagramSocket`）。
- **对等 socket 可以通过调用 `socket()` 方法从一个通道上获取**。
- **这三个 `java.net` 类现在都有 `getChannel()` 方法**。
- **但反过来不成立**：**虽然每个 socket 通道都有一个关联的 `java.net` socket 对象，却并非所有的 socket 都有一个关联的通道**。
  > 例如：用 `new Socket()` **无参构造器**创建、再 `connect()` 的 socket，**没有**关联通道，`getChannel()` 返回 `null`。只有通过 `SocketChannel.open()` 或通道的 `socket()` 得到的 socket 才有通道。

**`socket()` 的用途**：通道只暴露 NIO 风格的 API，很多传统配置（如 `setSoTimeout`、`setTcpNoDelay`、`bind`）还要走对等 socket：

```java
ServerSocketChannel ssc = ServerSocketChannel.open();
ssc.socket().bind(new InetSocketAddress(1234));    // bind 走 socket()
SocketChannel sc = SocketChannel.open();
sc.socket().setTcpNoDelay(true);
```

### 3.5.1 非阻塞模式

**核心考点**：`configureBlocking()`、阻塞/非阻塞下 `connect`/`read`/`write` 的行为差异、注册后不能回退。

```java
public abstract class SelectableChannel extends AbstractInterruptibleChannel implements Channel {
    public abstract void configureBlocking (boolean block) throws IOException;
    public abstract boolean isBlocking( );
    public abstract Object blockingLock( );
}
```

**行为对比表（必背）**：

| 操作 | 阻塞模式 | 非阻塞模式 |
|---|---|---|
| `connect(remote)` | **阻塞直到连接建立**（或失败） | 若连接不能立即建立则**返回 false**，连接在后台继续 |
| `read(buf)` | **阻塞直到至少读到 1 字节**（或 EOF 返回 -1） | 立即返回；**可能返回 0**（无数据）或 -1（EOF） |
| `write(buf)` | **阻塞直到全部写出** | 立即返回；**可能只写出一部分**（看 `hasRemaining()`） |
| `accept()` | 阻塞直到有连接到来 | 无连接到来时**返回 `null`** |

> [!warning] 三条约束（易错）
> 1. **只有面向流的通道（sockets 和 pipes）能使用非阻塞模式**——**`FileChannel` 不支持非阻塞，也不支持 `configureBlocking()`**。
> 2. **通道必须处于非阻塞模式才能注册到 `Selector`**；若在阻塞模式下注册，抛 **`IllegalBlockingModeException`**。
> 3. **注册之后不能再切回阻塞模式**（切回也会抛 `IllegalBlockingModeException`）。若确需修改，必须先 `key.cancel()` 并注销，改完再重新注册。
> 4. `configureBlocking()` 的调用必须同步，原文提供了 `blockingLock()` 作为"阻塞模式修改"的同步锁对象。

**非阻塞模式的代价**：**非阻塞只保证"调用不休眠"，但它不告诉你"什么时候有数据"**。要得到这个能力就必须**配合 `Selector` 做就绪选择**（见第 4 章）。这也正是 `4.1` 开头强调的"**非阻塞模式不能替代就绪检查**"。

### 3.5.2 ServerSocketChannel

```java
public abstract class ServerSocketChannel extends AbstractSelectableChannel {
    public static ServerSocketChannel open( ) throws IOException;
    public abstract ServerSocket socket( );
    public abstract SocketChannel accept( ) throws IOException;
    public final int validOps( );       // 只支持 OP_ACCEPT
}
```

**关键解析**：

1. **`open()`** 是静态工厂方法。
2. **`socket()`** 拿到对等的 `ServerSocket`，用于 `bind()` 等传统配置。
3. **`accept()` 返回的是 `SocketChannel`，不是 `Socket`**（这是与 `ServerSocket.accept()` 的显著区别）。
4. **非阻塞模式下，如果没有连接在等待，`accept()` 返回 `null`**——**这是非阻塞 accept 的关键语义：返回 null 而不是阻塞**。
5. **`validOps()` 只有 `SelectionKey.OP_ACCEPT`**——`ServerSocketChannel` 只支持"接受连接"这一种就绪操作。
6. **继承性**：由非阻塞的 `ServerSocketChannel` `accept()` 出来的 `SocketChannel` **也是非阻塞的**。

**原文示例 `ChannelAccept`**（非阻塞 accept 的轮询写法）：

```java
ServerSocketChannel ssc = ServerSocketChannel.open();
ssc.socket().bind(new InetSocketAddress(port));
ssc.configureBlocking(false);

while (true) {
    SocketChannel sc = ssc.accept();
    if (sc == null) {
        Thread.sleep(...);          // 没有连接到来，歇一会儿再问
    } else {
        // 处理新连接（通常注册到 Selector 并关注 OP_READ）
    }
}
```

> [!note] 轮询 vs Selector
> 上面的"非阻塞 + `sleep` 轮询"只是**演示非阻塞语义**，**不是推荐做法**——它既浪费 CPU 又有延迟。真正的做法是**注册到 `Selector` 并关注 `OP_ACCEPT`**（见第 4 章）。

### 3.5.3 SocketChannel

```java
public abstract class SocketChannel extends AbstractSelectableChannel
        implements ByteChannel, ScatteringByteChannel, GatheringByteChannel {
    public static SocketChannel open( ) throws IOException;
    public static SocketChannel open (InetSocketAddress remote) throws IOException;
    public abstract Socket socket( );
    public abstract boolean connect (SocketAddress remote) throws IOException;
    public abstract boolean isConnectionPending( );
    public abstract boolean finishConnect( ) throws IOException;
    public abstract boolean isConnected( );
    public final int validOps( );        // OP_READ | OP_WRITE | OP_CONNECT
}
```

**创建**：

| 方法 | 行为 |
|---|---|
| `open()` | 创建一个**未连接**的 `SocketChannel` |
| `open(InetSocketAddress remote)` | 创建**并连接**——**阻塞直到连上**（失败则抛异常，如 `UnresolvedAddressException` / `ConnectException`） |

**`connect()` 的两种行为**：

- **阻塞模式**：阻塞直到连接完成或失败。
- **非阻塞模式**：**如果连接不能立即建立，返回 `false`**，连接在后台继续进行（这就是"连接挂起 / pending"）。

**`finishConnect()` 的四种结果（必背，面试高频）**：

| # | 前置条件 | `finishConnect()` 的结果 |
|---|---|---|
| ① | **`connect()` 尚未被调用** | 抛 **`NoConnectionPendingException`** |
| ② | 连接建立**正在进行且尚未完成** | 返回 **`false`** |
| ③ | 非阻塞模式下调用 `connect()` 之后，**连接成功** | 返回 **`true`**，连接建立完成 |
| ④ | **连接已建立**（已连接） | 返回 **`true`**，**不做任何事情**（可反复调用，幂等） |

**状态查询**：

- **`isConnectionPending()`**：判断是否**有一个连接正在进行**（pending）。
- **`isConnected()`**：判断 socket **是否已经连接上**。

**非阻塞连接的标准处理（必背）**：

```java
SocketChannel sc = SocketChannel.open();
sc.configureBlocking(false);
if (sc.connect(new InetSocketAddress(host, port))) {
    // 立即连上了（少见，通常是本机）
    sc.register(selector, SelectionKey.OP_READ);
} else {
    // 连接进行中：等 OP_CONNECT 事件
    sc.register(selector, SelectionKey.OP_CONNECT);
}

// 在 Selector 线程中：
if (key.isConnectable()) {
    SocketChannel ch = (SocketChannel) key.channel();
    if (ch.isConnectionPending()) {
        ch.finishConnect();          // 完成连接
    }
    ch.register(selector, SelectionKey.OP_READ);   // 改成关注读
}
```

> [!warning] 连接建立期间要关注 `OP_CONNECT`，不是 `OP_READ`
> 非阻塞连接建立之前通道**既不可读也不可写**，只有"连接完成"这个事件。所以必须先注册 `OP_CONNECT`，`finishConnect()` 成功后再 `interestOps(OP_READ)` 切换。

**并发 / 线程安全（原文要点）**：

- **`connect()` 和 `finishConnect()` 是互相同步的**，多线程调用时状态保持一致（不需要额外加锁）。
- 一旦连接建立，**读写可以并发进行**（一个线程读、另一个线程写），因为 TCP 是全双工的。

**`validOps()`**：`OP_READ | OP_WRITE | OP_CONNECT` —— **不支持 `OP_ACCEPT`**（那是 `ServerSocketChannel` 的）。

### 3.5.4 DatagramChannel（语料未单列，归纳）

> [!note] 说明
> 语料的 `3.5` **没有为 `DatagramChannel` 设立独立小节**（`3.5` 只列到 `3.5.3`）。以下内容是把语料中**散落提及**的 `DatagramChannel` 事实归纳在一起，未添加语料之外的新 API。

语料中明确提及的 `DatagramChannel` 事实：

1. 属于**全部 socket 通道类**之一，与 `SocketChannel`、`ServerSocketChannel` 同由 `AbstractSelectableChannel` 引申而来 → **可选择、可非阻塞**。
2. **实现定义读 / 写功能的接口**（与 `SocketChannel` 一样能传输数据；`ServerSocketChannel` 不实现）。
3. 实例化时会创建**对等 socket 对象** `java.net.DatagramSocket`，可通过 `socket()` 获取；`DatagramSocket` 也有 `getChannel()`。
4. 面向 **UDP**：无连接、不保证可靠/有序。

### 3.6 管道 Pipe

**核心考点**：同一 JVM 内的两个线程单向传数据、source/sink、可选非阻塞可注册 Selector。

```java
public abstract class Pipe {
    public static Pipe open( ) throws IOException;
    public abstract SourceChannel source( );   // 读端
    public abstract SinkChannel   sink( );     // 写端

    public abstract static class SourceChannel extends AbstractSelectableChannel
            implements ReadableByteChannel, ScatteringByteChannel { }
    public abstract static class SinkChannel extends AbstractSelectableChannel
            implements WritableByteChannel, GatheringByteChannel { }
}
```

**关键解析**：

1. **单向**：数据从 **`sink`（写端）** 写入，从 **`source`（读端）** 读出。
2. **作用域是同一个 JVM**：**不需要走网络、不需要本机 socket**，是纯 JVM 内的线程间数据通道。
3. **两端都继承 `AbstractSelectableChannel`** → **都可以设置为非阻塞，都可以注册到 `Selector`**。这是 `Pipe` 最有价值的性质。
4. **顺序保证（FIFO）**：写入顺序与读出顺序一致。
5. **关闭写端（sink）后，读端 `read()` 返回 -1（EOF）**。
6. **典型用途**：
   - 用 NIO 的 `Selector` 机制做**线程间通信**（把"内部任务"和"网络 I/O"统一到一个事件循环里）；
   - 实现 **self-pipe（自管道）技巧**——用一个管道来"唤醒"阻塞在 `select()` 上的线程。**不过 `Selector.wakeup()` 已经把这个能力内置了**（见 `4.3`），通常不必自己造。

**原文示例 `PipeTest` 的结构**（一个 `Worker` 线程往 sink 写随机字节，主线程从 source 读并打印）：

```java
Pipe pipe = Pipe.open();
Pipe.SinkChannel   sink   = pipe.sink();
Pipe.SourceChannel source = pipe.source();

// 写端（Worker 线程）
ByteBuffer wb = ByteBuffer.allocate(16);
// ... 填充随机字节
wb.flip();
while (sink.write(wb) > 0) { /* 继续写 */ }

// 读端（主线程）
ByteBuffer rb = ByteBuffer.allocate(16);
while (source.read(rb) > 0) {
    rb.flip();
    while (rb.hasRemaining()) {
        byte b = rb.get();
        // 处理
    }
    rb.clear();
}
```

> [!note] `Pipe` 与 `[[JavaIO]]` 的 `PipedInputStream` / `PipedOutputStream` 对照
> 两者都是"JVM 内线程间单向管道"，但：
> | 维度 | IO `PipedInputStream/OutputStream` | NIO `Pipe` |
> |---|---|---|
> | 数据单位 | 字节 / 字节数组 | **`ByteBuffer`** |
> | 阻塞 | 阻塞 | **可非阻塞** |
> | 选择器 | 不支持 | **支持**（两端都是 `SelectableChannel`） |
> | 死锁风险 | 同一线程内同时读写易死锁 | 同样需注意，但可非阻塞规避 |

### 3.7 通道工具类 Channels

**核心考点**：NIO ↔ 传统 IO 的桥、8 个静态工厂方法、包封产物的限制。

**`java.nio.channels.Channels` 是一个工具类，提供在通道与传统流 / 读写器之间互转的静态方法。**

| 方法 | 返回 | 用途 |
|---|---|---|
| `newChannel(InputStream in)` | `ReadableByteChannel` | **流 → 通道（读）** |
| `newChannel(OutputStream out)` | `WritableByteChannel` | **流 → 通道（写）** |
| `newInputStream(ReadableByteChannel ch)` | `InputStream` | **通道 → 流（读）** |
| `newOutputStream(WritableByteChannel ch)` | `OutputStream` | **通道 → 流（写）** |
| `newReader(ReadableByteChannel ch, CharsetDecoder dec, int minBufferCap)` | `Reader` | 通道 → 字符流（指定解码器） |
| `newReader(ReadableByteChannel ch, String csName)` | `Reader` | 通道 → 字符流（指定字符集名） |
| `newWriter(WritableByteChannel ch, CharsetEncoder enc, int minBufferCap)` | `Writer` | 通道 → 字符流（指定编码器） |
| `newWriter(WritableByteChannel ch, String csName)` | `Writer` | 通道 → 字符流（指定字符集名） |

**典型用法（必背）**：把 `System.in` / `System.out` 之类的传统流接入 NIO：

```java
ReadableByteChannel source = Channels.newChannel(System.in);
WritableByteChannel dest   = Channels.newChannel(System.out);
```

**反向：把通道交给只接受流的老 API**：

```java
InputStream  in  = Channels.newInputStream(socketChannel);
OutputStream out = Channels.newOutputStream(socketChannel);
```

> [!warning] 包封（wrapping）产物的两条限制（原文明确，必背）
> **包封出来的 Channel 可能不实现 `InterruptibleChannel`，也可能不是 `SelectableChannel`。**
>
> 具体说：
> 1. **从流包成的通道，不一定能响应中断**（不保证实现 `InterruptibleChannel`）；
> 2. **从流包成的通道，通常不是 `SelectableChannel`，因此不能注册到 `Selector`**（`Channels.newChannel(System.in)` 得到的通道就无法注册）；
> 3. 反过来，**从通道包成的流，也不保证支持 `mark()` / `reset()`**（因为底层通道没有这个语义）。
>
> **实践含义**：`Channels` 是"**接入老代码**"的桥梁，**不是**"让老流获得 NIO 全部能力"的魔法。

---

## 第 4 章 选择器 Selector

### 4.1 选择器基础

**核心考点**：就绪选择解决什么问题、为什么必须由操作系统做、为什么非阻塞不能替代就绪检查。

- **就绪选择（readiness selection）的价值**：**一个线程可以同时监控多个通道的 I/O 就绪状态**，从而不必为每个连接开一个线程。
  > 呼应 `3.5` 的"一个或几个线程就可以管理成百上千的活动 socket 连接"。
- **就绪选择必须由操作系统完成**。Java 的 `Selector` 只是**对操作系统提供的就绪选择机制（如 `select()` / `poll()` / `epoll()` / `kqueue()`）的包装**。
  > 这解释了为什么 `Selector` 是"重量级对象"——它背后是一个真实的 OS 句柄。
- **非阻塞模式不能替代就绪检查（必背）**：
  > "**非阻塞模式不能替代就绪检查**。"
  **理由**：非阻塞只保证"调用不会让线程休眠"，但它**不告诉你"什么时候有数据"**。要在"有数据时才去读"而不空转轮询，就必须有就绪选择机制。

### 4.1.1 选择器、可选择通道和选择键类

**核心考点**：三个类的分工、`FileChannel` 为什么不可选择、注册的前置条件、`SelectionKey` 的两个比特集合。

**三个类的分工**：

| 类 | 职责 |
|---|---|
| **`Selector`** | **管理被注册的通道的集合，以及它们的就绪状态** |
| **`SelectableChannel`** | **所有支持就绪检查的通道的父类**（`AbstractSelectableChannel` 是它的默认实现） |
| **`SelectionKey`** | **封装"通道 + 选择器"的注册关系**，并包含**两个比特集合**（interest / ready） |

**哪些通道可选？**

- **socket 通道**（`SocketChannel` / `ServerSocketChannel` / `DatagramChannel`）都是可选择的（它们继承 `AbstractSelectableChannel`）。
- **`Pipe` 得到的两个通道（`SourceChannel` / `SinkChannel`）也是可选择的**。
- **`FileChannel` 不可选择（必背）**：**因为它没有继承 `SelectableChannel`**。
  > **为什么？** 从语义上讲，**文件 I/O 不会"等待数据到达"**——文件描述符**永远处于就绪状态**（要么读到数据，要么 EOF）。对一个永远就绪的东西做"就绪选择"毫无意义。
  > 同理，`FileChannel` 也不支持非阻塞模式（见 `3.1`）。

**注册 API**：

```java
public abstract class SelectableChannel extends AbstractInterruptibleChannel implements Channel {
    public abstract SelectionKey register (Selector sel, int ops) throws ClosedChannelException;
    public abstract SelectionKey register (Selector sel, int ops, Object att) throws ClosedChannelException;
    public abstract boolean isRegistered( );
    public abstract SelectionKey keyFor (Selector sel);
    public abstract int validOps( );
    public abstract void configureBlocking (boolean block) throws IOException;
    public abstract boolean isBlocking( );
    public abstract Object blockingLock( );
}
```

**注册规则（必背）**：

| 规则 | 说明 |
|---|---|
| ① **一个通道可以注册到多个选择器** | 同一个通道注册到多个 `Selector` 是允许的（每个注册关系一个 `SelectionKey`） |
| ② **但对每个选择器只能注册一次** | 对同一个 `Selector` **重复 `register()` 只是修改 interest 集合 / 附件，并返回同一个 `SelectionKey`**，不会创建第二个键 |
| ③ **通道必须处于非阻塞模式** | 阻塞通道调用 `register()` 抛 **`IllegalBlockingModeException`** |
| ④ **注册后不能切回阻塞模式** | 再调 `configureBlocking(true)` 会抛 `IllegalBlockingModeException`（须先 `cancel()` + 注销） |

> [!info] 建议复习原书图表
> `4.1.1` 的 ASCII 关系图：**3 个 channel ↔ 3 个 SelectionKey ↔ 1 个 Selector**，三个 key 的 interest 集合分别是 `Write` / `Read` / `Read & Write`。
> **要点**：`SelectionKey` 是**连接通道与选择器的边**，而 interest / ready 两个比特集合就挂在**这条边**上（不是挂在通道上）。

### 4.1.2 建立选择器

```java
public abstract class Selector {
    public static Selector open( ) throws IOException;   // 静态工厂
    public abstract boolean isOpen( );
    public abstract void close( ) throws IOException;
    public abstract SelectorProvider provider( );
}
```

**建立与注册的完整示例**：

```java
Selector selector = Selector.open();
channel1.register(selector, SelectionKey.OP_READ);
channel2.register(selector, SelectionKey.OP_WRITE);
channel3.register(selector, SelectionKey.OP_READ | SelectionKey.OP_WRITE);

selector.select(10000);      // 最多阻塞 10 秒
```

**四种可选操作（interest 掩码，必背）**：

| 操作 | 常量 | 含义 | 典型通道 |
|---|---|---|---|
| **connect** | `SelectionKey.OP_CONNECT` | 通道已连接到远程服务器（连接建立完成） | `SocketChannel` |
| **accept** | `SelectionKey.OP_ACCEPT` | 有新的连接到来，可以 `accept()` | `ServerSocketChannel`（**只有它**） |
| **read** | `SelectionKey.OP_READ` | 有数据可读 | `SocketChannel` / `DatagramChannel` / `Pipe.SourceChannel` |
| **write** | `SelectionKey.OP_WRITE` | 可以写数据（发送缓冲区有空间） | `SocketChannel` / `Pipe.SinkChannel` |

**关键解析**：

1. **`ops` 参数是比特掩码**，多个操作用 `|` 组合：`OP_READ | OP_WRITE`。
2. **非法操作抛 `IllegalArgumentException`**：例如给 `ServerSocketChannel` 注册 `OP_READ`（它只支持 `OP_ACCEPT`）。
3. **`validOps()` 用于查询**某个通道支持哪些操作（避免硬编码）：
   - `ServerSocketChannel.validOps()` → `OP_ACCEPT`
   - `SocketChannel.validOps()` → `OP_READ | OP_WRITE | OP_CONNECT`
4. **`isRegistered()` 的语义很弱（易错点）**：**它只表明该通道至少注册到了"某一个"选择器**，不特指某个 `Selector`。
5. **`keyFor(selector)` 才是精确的**：**返回与该通道 + 该选择器关联的键**；若未注册到该选择器，返回 `null`。
   ```java
   SelectionKey key = channel.keyFor(selector);    // 查"这个通道在这个 selector 上的键"
   ```
6. **`Selector.close()`**：关闭 Selector 会使**所有注册的键失效**（被注销），但**通道本身不会被关闭**。
7. **`open()` 的成本**：创建 `Selector` 会向操作系统申请一个就绪选择机制的实例，**是较重量级的操作**，通常一个 Selector 线程只创建一个。

### 4.2 使用选择键

```java
public abstract class SelectionKey {
    public static final int OP_READ;
    public static final int OP_WRITE;
    public static final int OP_CONNECT;
    public static final int OP_ACCEPT;

    public abstract SelectableChannel channel( );    // 该键关联的通道
    public abstract Selector selector( );            // 该键关联的选择器
    public abstract void cancel( );                  // 请求取消注册关系
    public abstract boolean isValid( );              // 键是否仍有效
    public abstract int interestOps( );              // 获取 interest 集合
    public abstract SelectionKey interestOps (int ops);  // 设置 interest 集合
    public abstract int readyOps( );                 // 获取 ready 集合

    public final boolean isReadable( );
    public final boolean isWritable( );
    public final boolean isConnectable( );
    public final boolean isAcceptable( );

    public final Object attach (Object ob);
    public final Object attachment( );
}
```

**`cancel()` 的语义（必背，易错）**：

- `cancel()` 请求取消"通道与选择器"的注册关系。
- **键会立即失效**（`isValid()` 立刻返回 `false`）；
- **但真正的注销（deregister）在下一次 `select()` 时才完成**——在此期间该键被放进**"已取消的键的集合"**（见 `4.3`）。
- **通道被关闭时，与之相关的所有键会自动取消**；`Selector` 被关闭时，所有键失效。

**interest 集合 vs ready 集合（本篇核心，必背）**：

| 集合 | 谁设置的 | 含义 | 修改方式 |
|---|---|---|---|
| **interest（感兴趣）集合** | **你的代码** | 你**关心**这个通道的哪些操作 | `interestOps(int)`（**选择器永远不会改它**） |
| **ready（就绪）集合** | **选择器**（在上一次 `select()` 时） | 这个通道**实际已就绪**的哪些操作 | 只能由 `select()` 更新，**你没有 setter** |

- **`readyOps()` 返回的集合一定是 interest 集合的子集**（不可能"你没关心却就绪"）。

**四个便捷方法（等价于位运算，必背）**：

```java
key.isReadable()    == ((key.readyOps() & SelectionKey.OP_READ)    != 0)
key.isWritable()    == ((key.readyOps() & SelectionKey.OP_WRITE)   != 0)
key.isConnectable() == ((key.readyOps() & SelectionKey.OP_CONNECT) != 0)
key.isAcceptable()  == ((key.readyOps() & SelectionKey.OP_ACCEPT)  != 0)
```

> [!warning] ready 集合只是"提示"，不是"保证"（必背）
> **上一次 `select()` 说某个通道可读，等你真正去 `read()` 时，可能已经没有数据了**（数据已被其他线程读走、或者连接在此期间被关闭）。
> **实践含义**：
> - `read()` 返回 **0** 是**正常的**，不要当成错误；
> - `read()` 返回 **-1** 才是 **EOF / 对端关闭**，此时应关闭通道；
> - 所有 I/O 都必须处理"就绪但实际读不到"的情况。

**附件（attachment）**：

- `attach(Object ob)` 把任意对象附加到键上；`attachment()` 取回。
- **`register(sel, ops, myObject)` 等价于**：
  ```java
  SelectionKey key = channel.register(sel, ops);
  key.attach(myObject);
  ```
- **用途**：存放与该连接关联的**状态机、缓冲区、会话对象**（这是 NIO 服务端框架的通用做法——避免用 `HashMap<Channel, State>` 去查）。

> [!warning] 内存泄漏风险
> **长生命周期的键如果不清理 attachment，会导致附加对象无法被 GC**（键一直挂在 Selector 上，attachment 就一直被强引用）。
> **尤其是"重新注册"时**：旧键被 `cancel()` 后如果附件没清，对象仍可能在下一次 `select()` 之前一直存活。
> **正确做法**：关闭连接时 `key.cancel()` + `key.attach(null)`。

### 4.3 使用选择器

**核心考点（本篇最难也最重要）**：三个键集合、`select()` 三步过程、`wakeup()`。

**Selector 维护的三个键的集合（必背）**：

```java
public abstract class Selector {
    public abstract Set keys( );
    public abstract Set selectedKeys( );
    public abstract int select( ) throws IOException;
    public abstract int select (long timeout) throws IOException;
    public abstract int selectNow( ) throws IOException;
    public abstract void wakeup( );
}
```
（**注**：`open()` / `isOpen()` / `close()` / `provider()` 在 `4.1.2` 给出，语料把同一个类的 API 拆成了两处。）

| # | 集合 | 通过 | 能否修改 | 说明 |
|---|---|---|---|---|
| ① | **已注册的键的集合** | `keys()` | **不能直接修改**（试图修改抛异常） | 与选择器关联的**已经注册的键**。注意：**并不是所有注册过的键都仍然有效**（已取消但未注销的键也在这里）。**可能是空的** |
| ② | **已选择的键的集合** | `selectedKeys()` | **只能从中移除，不能添加** | 是①的**子集**。每个成员的通道**在前一个选择操作中被判断为已准备好**，且包含于该键的 interest 集合中的操作。**可能是空的** |
| ③ | **已取消的键的集合** | **无（私有成员，无法直接访问）** | — | 是①的**子集**，包含**已调用 `cancel()`（已无效化）但尚未注销**的键 |

> [!warning] 不要把"已选择的键的集合"与"ready 集合"搞混（原文特别强调）
> - **已选择的键的集合**（`selectedKeys()`）是一个**键的集合**——每个键对应一个"至少准备好一种操作的通道"。
> - **ready 集合**是**每个键内部**的一个比特集合——它指示"这个通道**具体**准备好了哪些操作"。
>
> 关系：**`selectedKeys()` 里的每个键，内部都有一个非空的 ready 集合**。

**三种 `select()` 形式**：

| 方法 | 阻塞行为 |
|---|---|
| **`select()`** | **阻塞**，直到至少有一个通道就绪（或被 `wakeup()`、被中断、`close()`）才返回 |
| **`select(long timeout)`** | **最多阻塞 `timeout` 毫秒**；超时（无就绪）返回 0 |
| **`selectNow()`** | **非阻塞**，**立即返回**（即使一个通道都没就绪） |

**`wakeup()`（必背）**：

- 使**阻塞在 `select()` 中的线程立即返回**；
- **如果调用 `wakeup()` 时没有线程阻塞在 `select()` 上**，那么**下一次 `select()` 调用会立即返回**（唤醒被"记住"了，不会丢失）；
- **用途**：让 Selector 线程从阻塞中醒来去处理新任务（如注册新通道、修改 interest、优雅退出）。这是**跨线程与 Selector 交互的标准手段**。

> [!warning] 不要在 Selector 线程之外直接操作 Selector
> 另一个线程直接调 `channel.register(selector, ...)` 时，如果 Selector 正阻塞在 `select()` 中，**注册不会立即生效**，而且并发修改键集合可能引发 `ConcurrentModificationException`。
> **标准做法**：把"注册 / 改 interest"封装成任务丢进队列，然后 `selector.wakeup()`，由 Selector 线程自己醒来执行。

### 4.3.1 select 过程（语料截断处）与标准处理循环

> [!warning] 以下第 ①② 步与第 ③ 步的 a 分支是语料原文；**第 ③ 步的 b 分支与第 ④ 步语料在此截断，未给出**。
> 标注为"**通用实践补充**"的部分**不是语料内容**，是为补完被截断的知识点而写，读者可自行甄别。

**选择操作执行的步骤（语料原文，①②③ + a）**：

> 选择操作是当三种形式的 `select()`（`select()`、`select(long timeout)`、`selectNow()`）中的**任意一种**被调用时，由选择器执行的。**不管是哪一种形式的调用，下面步骤将被执行**：

**① 检查已取消的键的集合**

- 如果它是**非空**的，**每个已取消的键的集合中的键将从另外两个集合中移除**（即：从"已注册的键的集合"和"已选择的键的集合"中移除），**并且相关的通道将被注销（deregister）**。
- **这个步骤结束后，已取消的键的集合将是空的。**
> 这解释了为什么 `cancel()` 之后键"立即失效"但"要等下一次 select 才真正注销"。

**② 检查已注册键的 interest 集合**

- 已注册的键的集合中的键的 **interest 集合将被检查**。
- **在这个步骤中的检查执行过后，对 interest 集合的改动不会影响剩余的检查过程。**
> **含义**：`select()` 用的是 interest 集合的**快照**。如果你在 `select()` 阻塞期间（从另一个线程）改了某个键的 interest，**本次 select 不会感知**——要让它生效，必须 `wakeup()` 后重新 `select()`。

**③ 向底层操作系统查询就绪状态**

- 一旦就绪条件被定下来，**底层操作系统将会进行查询**，以确定每个通道所关心的操作的**真实就绪状态**。
- **依赖于特定的 `select()` 方法调用**，如果没有通道已经准备好，**线程可能会在这时阻塞**，**通常会有一个超时值**。
- **对于那些还没准备好的通道将不会执行任何的操作。**
- 对于那些**操作系统指示至少已经准备好 interest 集合中的一种操作**的通道，将执行以下两种操作中的**一种**：
  - **a.** 如果通道的键**还没有**处于已选择的键的集合中，那么键的 **ready 集合将被清空**，然后表示操作系统发现的当前通道已经准备好的操作的比特掩码将被设置。
  - **b.** （**语料在此截断，未给出**）

**④** （**语料在此截断，未给出**）

> [!info] 通用实践补充：b 分支与第 ④ 步应该是什么
> 按 JDK 的行为（**非语料原文**）：
> - **b 分支**：如果通道的键**已经**处于已选择的键的集合中，那么键的 **ready 集合不会被清空**，而是**与**操作系统新报告的比特掩码**做按位或（OR）累积**。
>   **这正是"处理完必须手动 `selectedKeys().remove(key)`"的根本原因**——累积语义下，如果不移除，键会一直留在集合里被反复处理（表现为 CPU 100% 的 busy loop）。
> - **第 ④ 步**：返回"自上一次 `select()` 以来，被**加入**（或 ready 集合被更新）到已选择集合中的键的数量"；如果期间没有变化则返回 0。

**通用实践补充：selectedKeys 的标准处理循环（非语料原文）**：

```java
while (true) {
    int n = selector.select();               // 阻塞等待就绪
    if (n == 0) continue;

    Set<SelectionKey> selected = selector.selectedKeys();
    Iterator<SelectionKey> it = selected.iterator();
    while (it.hasNext()) {
        SelectionKey key = it.next();
        it.remove();                          // ★ 必须手动移除，否则反复处理
        if (!key.isValid()) continue;         // 已被 cancel / 通道已关闭

        if (key.isAcceptable()) {
            ServerSocketChannel ssc = (ServerSocketChannel) key.channel();
            SocketChannel sc = ssc.accept();
            sc.configureBlocking(false);
            sc.register(selector, SelectionKey.OP_READ);
        } else if (key.isConnectable()) {
            SocketChannel ch = (SocketChannel) key.channel();
            if (ch.isConnectionPending()) ch.finishConnect();
            key.interestOps(SelectionKey.OP_READ);   // 连上后改为关注读
        } else if (key.isReadable()) {
            SocketChannel ch = (SocketChannel) key.channel();
            ByteBuffer buf = ByteBuffer.allocate(1024);
            int r = ch.read(buf);
            if (r == -1) {                    // 对端关闭
                key.cancel();
                ch.close();
            } else if (r > 0) {               // r == 0 也是正常的，不处理
                buf.flip();
                // ... 处理数据
            }
        } else if (key.isWritable()) {
            SocketChannel ch = (SocketChannel) key.channel();
            // ... 写出数据
            key.interestOps(SelectionKey.OP_READ);   // ★ 写完立刻摘掉 OP_WRITE
        }
    }
}
```

**通用实践补充：两条铁律**：

1. **必须 `it.remove()`**：**`Selector` 只会往 `selectedKeys()` 里加，不会自己删**。不删 → 同一键被反复处理 → **CPU 100%**。
2. **`OP_WRITE` 要"按需注册、写完就摘"**：**`OP_WRITE` 在发送缓冲区有空间时几乎总是就绪的**（不像 `OP_READ` 需要等数据）。如果一直挂在 interest 里，`select()` 会**立刻返回**，形成忙循环。正确做法是：**要写数据时才加 `OP_WRITE`，写完立即改回 `OP_READ`**。

---

## 归纳：NIO 三层抽象的协作全貌

> [!abstract] 一张表串起全篇
> | 层 | 类 | 解决什么 | 关键知识点 |
> |---|---|---|---|
> | **数据容器** | `Buffer`（7 种） | 把 I/O 从"一个字节"变成"一块" | 四属性不变式 `0 ≤ mark ≤ position ≤ limit ≤ capacity`；`flip()` 写→读、`clear()`/`compact()` 读→写 |
> | **传输管道** | `Channel` | 双向、`ByteBuffer` 进出的连接 | `ByteChannel` 双向；`FileChannel` 不可非阻塞不可选择；socket 通道可非阻塞可选择 |
> | **就绪通知** | `Selector` + `SelectionKey` + `SelectableChannel` | 一个线程管成千上万连接 | 三个键集合；`select()` 三步过程；`selectedKeys()` 只增不减 |
> | **桥接** | `Channels` | NIO ↔ 传统 IO | 8 个静态工厂；包封产物不一定能中断 / 可选择 |
>
> **四种"减少拷贝"的手段（对应第 1 章的那条拷贝链）**：
> | 手段 | 位置 | 消除了什么 |
> |---|---|---|
> | **直接缓冲区** `allocateDirect()` | `2.4.2` | 消除"非直接缓冲区 → 临时直接缓冲区"的隐式拷贝 |
> | **内存映射** `FileChannel.map()` | `3.4` | 消除"内核缓冲区 → 用户缓冲区"的拷贝（虚拟地址直接映射到同一物理页） |
> | **Scatter / Gather** | `3.2` | 消除"多个缓冲区 → 一个大缓冲区"的拼接拷贝 + 减少系统调用 |
> | **Channel-to-Channel 传输（零拷贝）** `transferTo()` / `transferFrom()` | `3.4.1` | **完全不经过用户空间的中间缓冲区**，数据在内核里直接搬（最好情况可由 DMA 直达网卡） |

> [!tip] 复习时的三条主线
> 1. **属性线**：`capacity / limit / position / mark` → `flip / rewind / clear / compact / mark / reset` 各自改哪几个。
> 2. **异常线**：`BufferOverflowException` / `BufferUnderflowException` / `IndexOutOfBoundsException` / `InvalidMarkException` / `ReadOnlyBufferException` / `IllegalBlockingModeException` / `OverlappingFileLockException` / `ClosedByInterruptException` / `AsynchronousCloseException` / `NonWritableChannelException` / `NoConnectionPendingException` —— **每个异常对应哪个操作**。
> 3. **集合线**：Selector 的 **keys / selectedKeys / cancelledKeys** 三个集合 + 每个键内部的 **interest / ready** 两个集合，**谁改谁、谁能删**。

---

## 复习检查清单

**第 1 章 缓冲区操作**

1. 一次 `read()` 经历哪四步？其中哪一步是 CPU 拷贝、哪一步是 DMA？
2. 为什么不能让磁盘控制器直接把数据 DMA 到用户空间缓冲区？（两条理由）
3. 用户空间与内核空间划分的目的是什么？进程为什么不能直接访问硬件？
4. 什么是 scatter / gather（发散 / 汇聚）？分别对应读还是写？
5. 为什么 Scatter/Gather 要用直接 ByteBuffer？
6. 虚拟内存的两个好处是什么？"多个虚拟地址指向同一物理地址"对 I/O 有什么用？
7. 内存映射 I/O 为什么要求缓冲区页面对齐、且大小是磁盘块大小的倍数？
8. 什么是内存页面调度（paging）与缺页？为什么小文件不适合内存映射？

**第 2 章 缓冲区 · 基础**

9. Buffer 的四个属性分别是什么含义？
10. 不变式 `0 <= mark <= position <= limit <= capacity` 能否默写？
11. NIO 有哪 7 种缓冲区？为什么没有 `BooleanBuffer`？
12. `Buffer` 基类本身有没有 `get()` / `put()`？为什么？
13. 缓冲区是不是多线程安全的？多线程存取要做什么？
14. `remaining()` 与 `hasRemaining()` 的定义？
15. 为什么"先取 `count = remaining()` 再循环"比每次判断 `hasRemaining()` 更高效？

**第 2 章 缓冲区 · 存取与状态切换**

16. 相对 `get()/put()` 与绝对 `get(int)/put(int, ...)` 对 position 的影响有何不同？
17. `BufferOverflowException` / `BufferUnderflowException` / `IndexOutOfBoundsException` 分别在什么操作下抛出？
18. `flip()` 的三行源码是什么（limit、position、mark 各自怎么变）？
19. `rewind()` 与 `flip()` 的唯一区别是什么？
20. 连续调用两次 `flip()` 会发生什么？为什么？
21. `clear()` 会不会擦除缓冲区里的数据？它实际做了什么？
22. `clear()` 与 `compact()` 的核心区别是什么？后者在什么场景下必须用？
23. `compact()` 之后 position 与 limit 分别是多少？
24. `mark()` / `reset()` 的语义？mark 未定义时 `reset()` 抛什么异常？
25. 哪三个方法会丢弃（清除）已设置的标记？
26. `equals()` 判定两个缓冲区相等需要满足哪三条？比较的是哪一段数据？
27. 一个 `capacity=100, position=0, limit=5` 与一个 `capacity=10, position=3, limit=8` 的 ByteBuffer 可能 `equals()` 为 true 吗？
28. `compareTo()` 在"一个缓冲区是另一个前缀"时如何判定大小？

**第 2 章 缓冲区 · 创建 / 复制 / 字节序**

29. 创建缓冲区有哪两种方式？`wrap(array, 12, 42)` 之后 position/limit/capacity 各是多少？
30. `allocate()` 与 `wrap()` 得到的都是直接缓冲区还是间接缓冲区？
31. `hasArray()` 在什么情况下返回 false？（两种）
32. 调用 `array()` 之前必须先做什么判断？否则可能抛什么异常？
33. `duplicate()` / `asReadOnlyBuffer()` / `slice()` 三者的共同点是什么？是否拷贝数据？
34. `slice()` 的视图范围是什么？capacity 怎么算？初始 position 是多少？
35. 为什么 ByteBuffer 是唯一能直接被通道读写的缓冲区？
36. 大端 BIG_ENDIAN 与小端 LITTLE_ENDIAN 的区别？网络字节序是哪种？x86 是哪种？
37. `ByteBuffer` 的默认字节顺序是什么？与本机硬件有关吗？
38. 字节顺序影响哪些操作？对单字节的 `get()`/`put()` 有影响吗？
39. `ByteOrder.nativeOrder()` 有什么用？
40. 直接缓冲区为什么更快？（对照第 1 章的拷贝链说明）
41. 直接缓冲区的三个代价是什么？什么时候**不该**用直接缓冲区？
42. `allocateDirect()` 得到的缓冲区 `hasArray()` 返回什么？为什么？
43. `asIntBuffer()` 等视图缓冲区的 capacity 怎么计算？从底层 ByteBuffer 的哪里开始？
44. 视图缓冲区的字节顺序能否在创建后修改？底层 ByteBuffer 之后再改 order 会影响已创建的视图吗？
45. `getInt()` / `putInt()` 这类"数据元素视图"方法是相对还是绝对？相对版本让 position 前进几个字节？
46. `remaining() = 3` 时调用 `getInt()` 会抛什么异常？
47. ByteBuffer 有没有 `getBoolean()`？

**第 3 章 通道 · 基础**

48. Channel 与 IO 流（Stream）的四点区别？
49. `ReadableByteChannel` / `WritableByteChannel` / `ByteChannel` 三者的关系？单向与双向如何判定？
50. 从 `FileInputStream.getChannel()` 得到的 FileChannel 调用 `write()` 会怎样？抛什么异常？为什么？
51. "通道实例的性能受它所连接的 I/O 服务的特征限制"这句话的含义？
52. 哪些通道能使用非阻塞模式？`FileChannel` 可以吗？
53. `FileChannel` 有公开的 `open()` 工厂方法吗？怎么获取它？
54. `ChannelCopy` 的 `channelCopy1`（`compact()`）与 `channelCopy2`（内层 `while` + `clear()`）的差别？为什么 `channelCopy1` 循环外还要写一段收尾代码？
55. 通道能否被重复使用？为什么？
56. `close()` 在非阻塞通道上会不会阻塞？多次 `close()` 有什么后果？
57. 线程在通道上阻塞时被 `interrupt()`，会发生什么？抛什么异常？
58. 线程的 interrupt status 已设置时去访问通道，会发生什么？异常叫什么？
59. `isInterrupted()` 与 `Thread.interrupted()` 的区别？
60. 通道被异步 `close()` 时，阻塞在上面的线程收到什么异常？
61. `ClosedByInterruptException` 与 `AsynchronousCloseException` 的区别？

**第 3 章 通道 · Scatter/Gather 与 FileChannel**

62. Scatter 与 Gather 分别对应读还是写？缓冲区本身需要具备 gather 能力吗？
63. `read(ByteBuffer[])` 的返回值类型是什么？`offset/length` 参数是数组索引还是缓冲区内偏移？
64. 为什么 Scatter/Gather 能减少拷贝和系统调用？
65. Scatter 适用于什么场景？变长报文能用一步 Scatter 读完吗？
66. `FileChannel` 的 `read(dst, position)` 会不会改变通道的 position？它相比相对版本有哪三个优势？
67. `read()` 返回 -1 表示什么？`write()` 把 position 推进到超过文件大小时会怎样？
68. `truncate()` 的作用？`force(metaData)` 的作用？
69. 什么是文件空洞？怎么产生的？读取空洞得到什么？空洞占不占磁盘空间？
70. `lock()` 与 `tryLock()` 的区别？拿不到锁时各自表现如何？
71. 文件锁的 `shared` 参数为 true / false 分别表示什么？无参 `lock()` 等价于什么调用？
72. **"锁的对象是文件，不是通道，也不是线程"**——同一 JVM 两个线程竞争同一区域会怎样？
73. 文件锁是建议锁还是强制锁？共享锁的语义在所有 OS 上都可靠吗？
74. `FileLock` 在什么时候自动释放？

**第 3 章 通道 · 内存映射与零拷贝**

75. `map()` 的三个 `MapMode` 各是什么语义？哪个是 copy-on-write？
76. `READ_WRITE` 模式的修改会不会写回文件？`PRIVATE` 呢？
77. 内存映射为什么快？什么时候**不该**用内存映射？（至少两条）
78. `MappedByteBuffer` 的 `load()` / `isLoaded()` / `force()` 各做什么？它们是"保证"还是"提示"？
79. 关闭通道后内存映射还有效吗？
80. **零拷贝**：`transferTo()` / `transferFrom()` 属于哪个类？为什么"通道之一必须是 FileChannel"？
81. 能在两个 socket 通道之间直接传输吗？
82. `transferTo()` 会不会更新 FileChannel 的 position？
83. `transferTo()` 在目标是非阻塞 socket 且发送队列满时会怎样？返回什么？
84. 为什么必须循环调用 `transferTo()`？返回 0 时应该怎么处理？不处理会怎样？

**第 3 章 通道 · Socket 通道 / Pipe / Channels**

85. 三个 socket 通道类分别是什么？哪一个**不实现**读写接口、只负责创建连接？
86. socket 通道可非阻塞 + 可选择的价值是什么？（"一个线程管成百上千连接"）
87. 三个 socket 通道的共同父类是什么？在哪个包？
88. 通道的 `socket()` 方法有什么用？反过来，**是否所有 `java.net` socket 都有关联的通道**？
89. 阻塞 vs 非阻塞下 `connect()` / `read()` / `write()` / `accept()` 各自的行为差异？
90. 通道注册到 Selector 后还能切回阻塞模式吗？抛什么异常？
91. `ServerSocketChannel.accept()` 返回什么类型？非阻塞且无连接到来时返回什么？
92. `ServerSocketChannel.validOps()` 是什么？
93. 非阻塞 `ServerSocketChannel` accept 出来的 `SocketChannel` 是阻塞还是非阻塞？
94. `SocketChannel.open()` 与 `open(remote)` 的区别？
95. **`finishConnect()` 的四种结果分别是什么**（含抛异常的那一种）？
96. `isConnectionPending()` 与 `isConnected()` 的区别？
97. 非阻塞连接建立期间应该注册哪个事件？连上后要改成什么？
98. `SocketChannel.validOps()` 是哪三个？支持 `OP_ACCEPT` 吗？
99. `Pipe` 的 `source()` 与 `sink()` 分别是读端还是写端？数据方向如何？
100. `Pipe` 的两端能设置非阻塞、能注册到 Selector 吗？为什么？
101. 关闭 `Pipe` 的 sink 之后，source 的 `read()` 返回什么？
102. `Channels` 工具类有哪 8 个静态工厂方法？分别把什么转成什么？
103. 用 `Channels.newChannel(InputStream)` 包出来的通道，**一定能**注册到 Selector 吗？**一定能**响应中断吗？

**第 4 章 选择器**

104. 为什么"就绪选择必须由操作系统完成"？Java 的 Selector 是什么？
105. 为什么"非阻塞模式不能替代就绪检查"？
106. `Selector` / `SelectableChannel` / `SelectionKey` 三者的职责分工？
107. **`FileChannel` 为什么不可选择**？（从继承关系 + 语义两方面回答）
108. 一个通道可以注册到多个 Selector 吗？对同一个 Selector 重复 `register()` 会怎样？
109. 阻塞通道调用 `register()` 会抛什么异常？
110. 四种可选操作（interest 掩码）的常量名与含义？
111. 给 `ServerSocketChannel` 注册 `OP_READ` 会怎样？如何避免（哪个方法）？
112. `isRegistered()` 与 `keyFor(selector)` 的语义差别？
113. `Selector.close()` 会不会关闭已注册的通道？
114. `SelectionKey.cancel()` 之后键是立即失效还是立即注销？真正的注销在什么时候完成？
115. interest 集合与 ready 集合分别是谁设置的？谁可以修改？
116. `readyOps()` 与 interest 集合的关系（子集？超集？）
117. `isReadable()` 等四个便捷方法等价于什么位运算？
118. ready 集合是"保证"还是"提示"？`read()` 返回 0 / -1 分别代表什么？
119. `attach()` / `attachment()` 的用途？`register(sel, ops, obj)` 等价于哪两步？
120. 键的 attachment 不清理会导致什么问题？
121. Selector 维护的三个键的集合分别叫什么？分别通过什么方法访问？
122. 三个集合中，哪个**无法直接访问**（是私有成员）？
123. 已注册的键的集合能否直接修改？已选择的键的集合能否添加元素？能否移除？
124. "已选择的键的集合"与"ready 集合"的区别（原文特别强调不要搞混）？
125. `select()` / `select(long)` / `selectNow()` 三种形式的阻塞行为差异？
126. `wakeup()` 的作用？如果调用时没有线程阻塞在 `select()` 上会怎样？
127. **select 过程的第 ① 步做什么**（已取消键的处理）？结束后该集合是什么状态？
128. **select 过程的第 ② 步做什么**？"对 interest 集合的改动不会影响剩余的检查过程"意味着什么？
129. **select 过程的第 ③ 步做什么**？由谁去查询真实就绪状态？
130. select 过程第 ③ 步的 **a 分支**是什么？（键尚未处于已选择集合时）
131. 语料在哪一步截断？缺失了哪些内容？（b 分支、第 ④ 步、`wakeup()` 示例、处理循环示例）
132. **为什么处理完 `selectedKeys()` 后必须手动 `remove()`**？不移除会怎样？
133. **为什么 `OP_WRITE` 要"按需注册、写完就摘"**？一直挂在 interest 里会怎样？
134. 为什么不要在 Selector 线程之外直接 `register()`？标准做法是什么？

**综合**

135. NIO 有哪四种"减少拷贝"的手段？各自消除的是哪一次拷贝？
136. 说出本篇涉及的 11 个异常/错误各自由什么操作触发。
137. 说出 `flip / rewind / clear / compact / mark / reset` 各自对 position/limit/mark 的影响。

---

## 相关笔记

- [[JavaIO]] —— 本笔记的"对照面"：面向流的单向阻塞 I/O、装饰器体系（`FilterInputStream` / `FilterOutputStream`），与 NIO 的"面向块 + 双向 + 可非阻塞"形成对比
- [[NIO]] —— 同目录已有笔记，可与本篇互相印证（本篇是精读产物，**未修改该笔记**）
- [[Netty]] —— NIO 的最主流工业级封装：Reactor 线程模型、`EventLoop`、`ByteBuf`，本文的 Selector / `OP_WRITE` 处理在 Netty 中被封装
- [[ApacheMina]] —— 另一个基于 NIO 的网络应用框架，与 Netty 同属"NIO 框架"谱系
- [[Java Thread]] —— `interrupt()` / interrupt status / `Thread.interrupted()`，对应 `3.1.3` 的 `ClosedByInterruptException` 语义
- [[URL和URLConnection]] —— 传统阻塞式网络 I/O，与 `SocketChannel` 的非阻塞 + 就绪选择对比
- [[HttpClient]] —— 应用层 HTTP 客户端，底层最终落到 socket（阻塞或 NIO）
- [[Servlet]] —— 传统 BIO 的"一个请求一个线程"模型，正是 NIO 要用"一个线程管上千连接"来替代的对象
- [[Tomcat基本概念]] —— 连接器（Connector）的 BIO / NIO / NIO2 / APR 四种模式，直接对应本文的 Channel + Selector
- [[Java WebSocket]] —— 长连接场景，服务端大量并发连接正是 Selector 的用武之地
- [[Commons-IO]] —— 传统 IO 的工具库，与本文的 `java.nio.channels.Channels` 工具类形成"IO 侧 vs NIO 侧"的对照
- [[Java编码规范]] —— 资源关闭、异常处理（本文涉及大量未检查异常）的规范约束
- [[异常]] —— 本文 11 个异常中受检与未受检的区分：`IOException` 系 vs `BufferOverflowException` / `IllegalBlockingModeException` 等运行时异常
- [[JavaEE8 Cookbook]] —— Java EE 中的 NIO 相关用法
- [[事务]] —— `FileChannel.force()` 的"强制落盘"与事务持久性（durability）概念相通

> [!note] 本笔记的边界
> 本篇**只覆盖语料 60185 字符内的 4 章**（Buffer / Channel / Selector + 零拷贝）。**未涉及**：NIO.2（`Path` / `Files` / `AsynchronousFileChannel`）、`Charset` 编解码、`SelectorProvider` SPI、epoll 实现细节。这些需要另立笔记（可参见 [[NIO]] 与 [[Netty]]）。
