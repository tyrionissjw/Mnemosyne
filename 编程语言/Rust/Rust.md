---
title: "Rust 语言从入门到实战"
source: "f38eb70eade657d1.txt"
author: "唐刚（Mike）"
tags:
  - 编程语言/Rust
  - Rust/所有权
  - Rust/trait
  - Rust/异步并发
  - 复习笔记
date: 2026-09-25
type: review-note
pages: 379
status: 精读完成
rating: 核心必复习
source_chars: 257835
---

# Rust 语言从入门到实战

> [!abstract] 全书主线
> 这门课（极客时间《Rust 语言从入门到实战》，作者唐刚 / Mike，共 15 讲、379 页）的主线是一条**从「能跑」到「跑得对、跑得快」**的爬坡路线：
> 1. **第 1 讲 快速上手** —— 装工具链、`cargo new/build/run`、基础类型与控制流，先把程序跑起来；
> 2. **第 2-3 讲 **所有权** 与 借用检查** —— Rust 的**灵魂**。资源有且只有一个主人，主人离开作用域资源即释放；借用只有两条规则（「一写或多读」「借用不能比主人活得久」），编译器替你兜底；
> 3. **第 4-8 讲 类型系统** —— **字符串**（`String`/`&str`/`OsString` 等 6 种）、复合类型（struct / enum）、**泛型** 与类型参数、`Option<T>`/`Result<T, E>` 与迭代器；
> 4. **第 9-11 讲 trait** —— 协议约束 + 能力配置，从「静态分发 `impl Trait` / 泛型约束」走到「动态分发 `dyn Trait` / trait object」，再落地到标准库常见 trait；
> 5. **第 12 讲 智能指针** —— `Box`/`Rc`/`RefCell`/`Cow`/`Rc<RefCell<T>>`，用所有权视角重新解释「为什么需要它们」；
> 6. **第 13-15 讲 **并发** 与异步** —— `std::thread`、`Arc<Mutex<T>>`、async/await 的**状态机本质**与 `Future::poll` 模型，最后用 **tokio** 写一个网络命令行工具并解决多任务共享数据。
>
> **一句话记忆**：Rust 的所有语法糖，几乎都是在**不牺牲性能**的前提下，把「谁拥有、谁能改、活多久」这三件事提前到**编译期**说清楚。

> [!tip] 复习路线建议
> - 先默画 **所有权** 三条规则 + 借用两条规则，再往下看，否则后面的 `Rc<RefCell<T>>`、async 生命周期会全线崩塌。
> - 每章结尾的**编译错误示例**是精华：**先看报错，自己想为什么，再看修正**。
> - 全书代码默认 `edition = "2021"`，编译器版本 `rustc 1.69.0 (84c898d65 2023-04-16)`。

---

## 目录概览

| 讲 | 主题 | 起始页 | 核心问题 |
|---|---|---|---|
| 01 | 快速入门：基础语法 | p1 | Rust 程序怎么写、怎么编译运行？ |
| 02 | 所有权（上） | p34 | Rust 如何管理程序中的资源？ |
| 03 | 所有权（下）：借用与引用 | p55 | 借用的两条规则到底是什么？ |
| 04 | 字符串 | p81 | 为什么 Rust 有 6 种字符串类型？ |
| 05 | 复合类型（上）：结构体与面向对象 | p103 | 没有 class 怎么做封装/继承/多态？ |
| 06 | 复合类型（下）：枚举与模式匹配 | p125 | 为什么 Rust 没有 null 却更安全？ |
| 07 | 类型与类型参数 | p153 | 泛型如何给编译器更多信息？ |
| 08 | `Option<T>` / `Result<T,E>` / 迭代器 | p180 | 错误与「无值」如何被类型化？ |
| 09 | 初识 trait | p204 | 协议约束与能力配置怎么做？ |
| 10 | 再探 trait：带类型参数的 trait 与 trait object | p239 | 静态分发 vs 动态分发如何选？ |
| 11 | 常见 trait 解析 | p270 | 标准库里那些 trait 该怎么用？ |
| 12 | 智能指针 | p298 | 从所有权看 `Box`/`Rc`/`RefCell` |
| 13 | 初步了解 Rust 异步并发编程 | p324 | async/await 到底是什么？ |
| 14 | tokio 实战：网络命令行程序 | p344 | 怎么用 tokio 写真实网络程序？ |
| 15 | tokio 编程：多任务操作同一片数据 | p363 | _async_ 下共享数据怎么不出错？ |

---

## 第一部分 基础语法与所有权（第 1-3 讲）

### 01｜快速入门：Rust 中有哪些你不得不了解的基础语法？（p1）

> [!abstract] 本讲主线
> 先让程序**跑起来**（装工具链 → `cargo new` → `cargo build/run`），再扫一遍基础语法全景：
> **基础类型 → 复合类型 → 控制流 → 函数/闭包/模块 → 测试 → Cargo.toml**。
> 本讲最重要的**隐藏考点**是结尾那个指标：**能否在编译期算出某个类型占用的内存大小**（固定尺寸 vs 动态尺寸），这个指标贯穿全书。

#### 1.1 下载安装（p2）

**macOS / Linux / WSL** 一条命令：

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

**Windows 原生**的选择分支：

| 决策点 | 选项 | 后果 |
|---|---|---|
| 32 位 vs 64 位 | 需先确定 | — |
| 工具链 | **GNU** 工具链 | **不需要**额外安装其他软件包 |
| 工具链 | **MSVC** 工具链 | **必须先安装 Visual Studio 依赖**（即 MSVC 生成工具） |

- 不想本地装 / 装不上 → 用官方网页端 **Rust 试验场**：`https://play.rust-lang.org/`，可快速验证片段、便于分享代码。

> [!info] 建议复习原书图表：第 3 页 - VS Code + rust-analyzer 编辑 Rust 的效果截图
> 核心结论：Rust 的智能提示**不是编辑器自带的**，必须装 **`rust-analyzer` 插件**才有自动提示等功能；这是新手觉得「Rust 编辑器体验差」的头号原因。

#### 1.2 编辑器 / IDE（p3）

| 工具 | 定位 |
|---|---|
| **VS Code + rust-analyzer** | 课程推荐；支持**远程编辑**（Windows Host 编辑 WSL Linux 里的代码） |
| VIM / NeoVIM | 常用编辑器 |
| IDEA / CLion | JetBrains 系 |
| **RustRover** | JetBrains **Rust 专用 IDE**（当时处免费使用阶段） |

> [!warning] 语料缺失标注
> 原文 p4 写道「Rust 编译器套件安装好之后，会提供一些工具，这里我们选几个主要的简单介绍一下」，随后应有一组工具列表（推测含 `rustc` / `cargo` / `rustup` / `rustfmt` / `clippy` 等），**PDF 抽取时该表格丢失，语料中无此内容**，此处不做补写。

#### 1.3 创建一个工程（p5）

```bash
cargo new --bin helloworld
# Created binary (application) `helloworld` package
```

生成的目录结构：

```
helloworld
   ├── Cargo.toml
   └── src
       └── main.rs
```

> [!note] 关键考点：`--bin` 与 `--lib`
> `cargo new --bin` 生成**二进制（可执行）**包，带 `src/main.rs`；不加 `--bin` 默认为 bin；用 `--lib` 则生成库包，入口是 `src/lib.rs`，测试章节（1.10）里 `cargo test` 用的就是 `src/lib.rs` 或 `src/main.rs`。

#### 1.4 Hello, World（p6）

`Cargo.toml`：

```toml
[package]
name = "helloworld"
version = "0.1.0"
edition = "2021"
# See more keys and their definitions at https://doc.rust-lang.org/cargo/referenc
[dependencies]
```

```rust
fn main() {
   println!("Hello, world!");
}
```

- **版次（edition）**：Rust **3 年发行一个版次**，有 **2015 / 2018 / 2021**，本课程用 **2021**。
- 课程使用的编译器版本：`rustc 1.69.0 (84c898d65 2023-04-16)`（用 `rustc -V` 查看）。

```bash
$ cargo build
  Compiling helloworld v0.1.0 (/home/mike/works/classes/helloworld)
   Finished dev [unoptimized + debuginfo] target(s) in 1.57s

$ cargo run
   Finished dev [unoptimized + debuginfo] target(s) in 0.01s
    Running `target/debug/helloworld`
Hello, world!
```

> [!warning] 易错点
> `println!` 带 **`!`**，它是**宏**不是函数。同理 `vec![]`、`assert_eq!` 都是宏。
> 另外 `cargo build` 默认 **dev profile：`[unoptimized + debuginfo]`**——要性能必须 `cargo build --release`。

#### 1.5 Rust 的基础类型（p8）

##### 1.5.1 赋值语句（p8）

```rust
fn main() {
    let a: u32 = 1;
}
```

| 要点 | 说明 |
|---|---|
| 关键字 | `let` 定义变量并初始化 |
| **类型位置** | 类型写在**变量名后面**（`a: u32`），与 C/Java 相反 |
| `u32` | 无符号 32 位整数 |
| **初始化保证** | Rust 保证你定义的变量**在第一次使用之前一定被初始化过** |

##### 1.5.2 整数（p9）

```rust
let a = 10u32;   // 类型后缀直接指定字面量类型
```

- **`isize` / `usize`** 的位数**与具体 CPU 架构位数有关**：CPU 64 位 → 它们 64 位；CPU 32 位 → 32 位。
- 整数字面量可以在写字面量时把类型作为**后缀**跟在后面。

> [!warning] 语料缺失标注
> 原文 p9「我们先来看整数。」之后应有**整数类型总表**（有/无符号 × 8/16/32/64/128 位 + `isize`/`usize`），**该表格在 PDF 抽取时丢失**。正文中明确出现的只有 `u32`、`i32`、`u8`、`u64`、`isize`、`usize`。下表为**依据 Rust 标准库常识补充，非原文内容**：

| 位数 | 有符号 | 无符号 |
|---|---|---|
| 8 | `i8` | `u8` |
| 16 | `i16` | `u16` |
| 32 | `i32` | `u32` |
| 64 | `i64` | `u64` |
| 128 | `i128` | `u128` |
| 架构相关 | `isize` | `usize` |

##### 1.5.3 整数字面量的辅助写法（p9）

```
十进制字面量 98_222，使用下划线按三位数字一组隔开
十六进制字面量 0xff，使用0x开头
8进制字面量 0o77，使用0o（小写字母o）开头
二进制字面量 0b1111_0000，使用0b开头，按4位数字一组隔开
字符的字节表示 b'A'，对一个ASCII字符，在其前面加b前缀，直接得到此字符的ASCII码值
```

> [!tip] 记忆点
> 前缀 = **进制**（`0x` / `0o` / `0b`），**`_` 只是给人看的分隔符**，编译期被忽略。目的是「写起来快、看得清、不容易错」。

##### 1.5.4 浮点数（p10）

- 两种：`f32`（32 位）、`f64`（64 位）。同样可作后缀：`let a = 10.0f32;`

##### 1.5.5 布尔类型（p10）

```rust
let a = true;
let b: bool = false;
```

- 只有两个值：`true` / `false`。

##### 1.5.6 字符（p10）

```rust
fn main() {
   let c = 'z';
   let z: char = 'ℤ'; 
   let heart_eyed_cat = '😻';
   let t = '中';
}
```

| 要点 | 说明 |
|---|---|
| 字面量 | **单引号** |
| 存储内容 | **Unicode 码点**（标准库文档用语；读者留言指出「散列值」说法不准确，作者回复以 `doc.rust-lang.org/std/primitive.char.html#validity` 为准 —— **原文此处表述有争议**） |
| **内存占用** | `char` 在内存中**总是 4 个字节**，与 C 语言的 `char`（1 字节）**完全不同** |
| 表达力 | 可表达中文符号、emoji 等 |

##### 1.5.7 字符串（p11）

```rust
let hello = String::from("عليكم السالم");
let hello = String::from("Dobrý den");
let hello = String::from("Hello");
let hello = String::from("ָׁשלֹום");
let hello = String::from("नमस्तेे");
let hello = String::from("こんにちは");
let hello = String::from("안녕하세요");
let hello = String::from("你好");
let hello = String::from("Olá");
let hello = String::from("Здравствуйте");
let hello = String::from("Hola");
```

```rust
let hello = String::from("你好");
let a = hello[0];  // 你可能想把“你”字取出来，但实际上这样是错误的
```

> [!note] 核心考点：`char` vs `String` 与「为什么 String 不能下标访问」
> - `char` 存的是 **Unicode Scalar Value**；`String` 存的是 Unicode 字符串的 **UTF-8 编码**。
> - **因此 `String` 不是 `char` 的数组**（与 C 语言有根本区别）。
> - **UTF-8 是变长编码** → 即使能按下标取值，也只能取到某个字符 UTF-8 编码的**第一个字节**，很可能没有意义 → **Rust 直接禁止对 `String` 做索引操作**。

##### 1.5.8 字符串字面量中的转义（p12）

```rust
fn main() {
   // 将""号进行转义
   let byte_escape = "I'm saying \"Hello\"";
   println!("{}", byte_escape);
   
   // 分两行打印
   let byte_escape = "I'm saying \n 你好";
   println!("{}", byte_escape);
   
   // Windows下的换行符
   let byte_escape = "I'm saying \r\n 你好";
   println!("{}", byte_escape);
   
   // 打印出 \ 本身
   let byte_escape = "I'm saying \\ Ok";
   println!("{}", byte_escape);
   
   // 强行在字符串后面加个0，与C语言的字符串一致。
   let byte_escape = "I'm saying hello.\0";
   println!("{}", byte_escape);
}
```

```rust
fn main() {
   // 使用 \x 输入等值的ASCII字符（最高7位）
   let byte_escape = "I'm saying hello \x7f";
   println!("{}", byte_escape);
   
   // 使用 \u{} 输入等值的Unicode字符（最高24位）
   let byte_escape = "I'm saying hello \u{0065}";
   println!("{}", byte_escape);
}
```

- 转义符是**反斜杠 `\`**，与 C 一致。
- `\x7F` = ASCII 字符（**最高 7 位**）；`\u{0065}` = Unicode 字符（**最高 24 位**）。
- 详细规则见 *Tokens - The Rust Reference*。

> [!question] 自测
> `"I'm saying hello.\0"` 打印出来后面看不到任何东西，是 bug 吗？
> → 不是。`\0` 是 C 字符串的结束符，**不会体现在打印信息上**（作者原回复）。

##### 1.5.9 禁止转义的字符串字面量（p13）

```rust
fn main() {
   // 字符串字面量前面加r，表示不转义
   let raw_str = r"Escapes don't work here: \x3F \u{211D}";
   println!("{}", raw_str);
   
   // 这个字面量必须使用r##这种形式，因为我们希望在字符串字面量里面保留""
   let quotes = r#"And then I said: "There is no escape!""#;
   println!("{}", quotes);
   
   // 如果遇到字面量里面有#号的情况，可以在r后面，加任意多的前后配对的#号，
   // 只要能帮助Rust编译器识别就行
   let longer_delimiter = r###"A string with "# in it. And even "##!"###;
   println!("{}", longer_delimiter);
}
```

| 形式 | 用途 |
|---|---|
| `r"..."` | 原始字符串，不转义 |
| `r#"..."#` | 字面量里要保留 `"` 时用 |
| `r###"..."###` | 字面量里含 `#`（甚至 `"##`）时，**`r` 后可加任意多对 `#`** |

> [!tip] 小提示（原文）
> Rust 中的字符串字面量**都支持换行写**，默认**把换行符包含进去**。

##### 1.5.10 字节串（p14）

```rust
fn main() {
   // 字节串的类型是字节的数组，而不是字符串了
   let bytestring: &[u8; 21] = b"this is a byte string";
   println!("A byte string: {:?}", bytestring);
   
   // 可以看看下面这串打印出什么
   let escaped = b"\x52\x75\x73\x74 as bytes";
   println!("Some escaped bytes: {:?}", escaped);
   // 字节串与原始字面量结合使用
   let raw_bytestring = br"\u{211D} is not escaped here";
   println!("{:?}", raw_bytestring);
}
```

- 形式：`b"..."`；**类型不是字符串，而是字节数组 `[u8; N]`**（N 为字节数）。
- 只用 ASCII 时**更紧凑**；**系统级编程 / 网络协议开发**中常用。
- `br"..."` = 字节串 + 不转义。

##### 1.5.11 数组（p14）

```rust
fn main() {
   let a: [i32; 5] = [1, 2, 3, 4, 5];
   let a = [1, 2, 3, 4, 5];
}
```

| 要点 | 说明 |
|---|---|
| 表示法 | `[T; N]` —— 分号前是**类型**，分号后是**长度** |
| **固定长度** | 编译期就知道占用字节数，**运行期不能改变长度** |
| 为什么区分固定/动态 | **固定尺寸类型可直接放栈上**，创建与回收都比堆上动态分配**性能更好**；Rust 要为不同场景都达到最好性能 |
| 典型用途 | 固定大小的 **Buffer**（接收 IO）；已知元素个数的字面量集合（如一年 12 个月） |

```rust
fn main() {
   let a: [i32; 5] = [1, 2, 3, 4, 5];
   let b = a[0];
   println!("{}", b)
}
// 输出 
1
```

```rust
fn main() {
   let a: [i32; 5] = [1, 2, 3, 4, 5];
   let b = a[5];
   println!("{}", b)
}
```

```
  Compiling playground v0.0.1 (/playground)
error: this operation will panic at runtime
--> src/main.rs:3:13
 |
3 |     let b = a[5];
 |             ^^^^ index out of bounds: the length is 5 but the index is 5
```

> [!note] 核心考点：数组越界是**编译期**错误
> 因为数组**长度确定**，Rust 在编译时就分析并提取了该类型占用空间长度的信息，**直接阻止越界访问**（`error: this operation will panic at runtime`）。这是「类型尺寸信息 → 编译期检查」的第一个例子。

##### 1.5.12 动态数组（p16）

```rust
fn main() {
   let v: Vec<i32> = Vec::new();
   let v = vec![1, 2, 3];
   
   let mut v = Vec::new();
   v.push(5);
   v.push(6);
   v.push(7);
   v.push(8);
}
```

```rust
fn main() {
   let s1 = String::from("superman 1");
   let s2 = String::from("superman 2");
   let s3 = String::from("superman 3");
   let s4 = String::from("superman 4");
   
   let v = vec![s1, s2, s3, s4];
   println!("{:?}", v[0]);
}
// 输出 
"superman 1"
```

```rust
fn main() {
   let s1 = String::from("superman 1");
   let s2 = String::from("superman 2");
   let s3 = String::from("superman 3");
   let s4 = String::from("superman 4");
   
   let v = vec![s1, s2, s3, s4];
   // 这里下标访问越界了
   println!("{:?}", v[4]);
}
```

```
  Compiling playground v0.0.1 (/playground)
   Finished dev [unoptimized + debuginfo] target(s) in 0.62s
    Running `target/debug/playground`
thread 'main' panicked at 'index out of bounds: the len is 4 but the index is 4',
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

> [!warning] 核心对比：`[T; N]` 越界 vs `Vec<T>` 越界
> | | `[T; N]` 数组 | `Vec<T>` 动态数组 |
> |---|---|---|
> | 长度是否编译期已知 | 是 | **否**（运行期可伸缩） |
> | `a[越界]` 的后果 | **编译错误** `error: this operation will panic at runtime` | **通过编译**，运行时 `panicked at 'index out of bounds'` 并**导致主线程崩溃** |
>
> 原因一句话：**编译期能算出尺寸，才能被详尽地分析和检查**。这就是本讲结尾「固定尺寸 vs 不固定尺寸」指标的第一次实战。
> 另外 `for element in v` 遍历**阻止了越界的可能性**，比下标索引访问更安全（见 1.7.2）。

##### 1.5.13 哈希表（p18）

```rust
fn main() {
   use std::collections::HashMap;
   
   let mut scores = HashMap::new();
   scores.insert(String::from("Blue"), 10);
   scores.insert(String::from("Yellow"), 50);
}
```

- 类型 `HashMap`，存储 **Key-Value** 映射。
- **Key 必须同类型**（要么都字符串、要么都数字），**Value 也必须同类型**；**Key 与 Value 的类型不需要相同**。
- 因为能**从键索引到值**，应用非常广泛。

#### 1.6 Rust 中的复合类型（p18）

> [!note] 定义
> 复合类型**可以包含多种基础类型**，是「将类型有效组织」的方式，提供**一级一级搭建更高层类型**的能力。包括：**元组、结构体、枚举**。

##### 1.6.1 元组（p18）

```rust
fn main() {
   let tup: (i32, f64, u8) = (500, 6.4, 1);
}
fn main() {
   let x: (i32, f64, u8) = (500, 6.4, 1);
   
   // 元组使用.运算符访问其元素，下标从0开始，注意语法
   let five_hundred = x.0;
   let six_point_four = x.1;
   let one = x.2;
}
```

| 对比 | 数组 `[T; N]` | 元组 `(T1, T2, ...)` |
|---|---|---|
| 元素个数 | 固定，运行期不可伸缩 | **固定，运行期不可伸缩**（相同点） |
| 元素类型 | **必须相同** | **可以不一样**（不同点） |

- **访问用 `.` 运算符**（`x.0`），不是 `[0]`。下标从 0 开始。
- **典型用途**：作为**函数的返回值**，把多个想返回的值**捆绑在一起一次性返回**。
- **空元组 `()` = unit 类型**：Rust 中非常重要的基础类型，**唯一的值实例就是 `()`，与其类型本身的表示相同**。函数没有返回值时，实际默认返回的就是这个 unit 值。

> [!tip] 记忆锚点
> `fn foo() {}` ≡ `fn foo() -> () {}`。这个 `()` 后面在 `Result<T, E>`、`impl Trait`、异步任务返回值里会反复出现。

##### 1.6.2 结构体（p19）

```rust
struct User {
   active: bool,
   username: String,
   email: String,
   age: u64,
}
```

```rust
fn main() {
   let user1 = User {
       active: true,
       username: String::from("someusername123"),
       email: String::from("someone@example.com"),
       age: 1,
   };
}
```

- 用 `struct` 定义；由若干**字段**组成，每个字段类型可以不一样。

##### 1.6.3 枚举（p20）

```rust
enum IpAddrKind {
   V4,
   V6,
}
let four = IpAddrKind::V4;
let six = IpAddrKind::V6;
```

- 用 `enum` 定义；里面的选项叫此枚举的**变体（variants）**，变体是其所属枚举类型的一部分；用变体实例化。

> [!note] 核心考点：和类型 vs 积类型（必背）
> | | 结构体 struct | 枚举 enum |
> |---|---|---|
> | 学术名 | **积类型（product type）** | **和类型（sum type）** |
> | 语义 | 里面**所有字段同时起作用**才产生一个实例（AND） | 其中**一个变体起作用**就产生一个实例（OR） |
>
> 「枚举是 Rust 中**最强大的复合类型**」：枚举就像一个**载体，可以携带任何类型**（第 06 讲展开）。

#### 1.7 Rust 中的控制流（p21）

##### 1.7.1 分支语句（p21）

```rust
fn main() {
   let number = 6;
   // 判断数字number能被4，3，2中的哪一个数字整除
   if number % 4 == 0 {
       println!("number is divisible by 4");
   } else if number % 3 == 0 {
       println!("number is divisible by 3");
   } else if number % 2 == 0 {
       println!("number is divisible by 2");
   } else {
       println!("number is not divisible by 4, 3, or 2");
   }
}
```

```rust
fn main() {
   let x = 1;
   // 在这里，if else 返回了值
   let y = if x == 0 {
       // 代码块结尾最后一句不加分号，表示把值返回回去
       100
   } else {
       // 代码块结尾最后一句不加分号，表示把值返回回去
       101
   };
   println!("y is {}", y);
}
```

| 要点 | 说明 |
|---|---|
| **不用括号** | Rust 中 `if` 后的条件表达式**不推荐用 `()` 包裹**——设计者认为那是**多余的语法噪音** |
| **if else 支持表达式返回** | 代码块**结尾最后一句不加分号**＝把值返回回去 |
| 与 C 的差异 | 因为有了这个，**Rust 不需要 C 的三目运算符**这种特殊语法 |

##### 1.7.2 循环语句（p22）

三种：`loop`、`while`、`for`。

```rust
fn main() {
   let mut counter = 0;
   
   // 这里，接收从循环体中返回的值，对result进行初始化
   let result = loop {
       counter += 1;
       if counter == 10 {
           // 使用break跳出循环，同时带一个返回值回去
           break counter * 2;
       }
   };
   println!("The result is {result}");
}
```

```rust
fn main() {
   let mut number = 3;
   while number != 0 {
       println!("{number}!");
       number -= 1;
   }
   println!("LIFTOFF!!!");
}
```

```rust
fn main() {
   let a = [10, 20, 30, 40, 50];
   for element in a {
       println!("the value is: {element}");
   }
}
```

```rust
fn main() {
   // 左闭右开区间
   for number in 1..4 {
       println!("{number}");
   }
   println!("--");
   // 左闭右闭区间
   for number in 1..=4 {
       println!("{number}");
   }
   println!("--");
   // 反向
   for number in (1..4).rev() {
       println!("{number}");
   }
}
// 输出
1
2
3
--
1
2
3
4
--
3
2
1
```

```rust
fn main() {
   for ch in 'a'..='z' {
       println!("{ch}");
   }
}
// 输出：a b c … z
```

| 循环 | 语义 | 备注 |
|---|---|---|
| `loop` | **无条件（无限）循环** | 可用 `break 值;` **带一个返回值出去**，用来初始化外部变量——**Rust 习惯用法**，让代码更紧凑 |
| `while` | 条件判断循环 | 条件为真执行；**条件不推荐用 `()` 包裹** |
| `for` | 基本上**只用于迭代器**的遍历 | **Rust 没有 C 风格 `for(init;cond;inc)`**，因为那被认为是不好的设计 |

**区间语法**：

| 写法 | 含义 |
|---|---|
| `1..4` | **左闭右开** → 1,2,3 |
| `1..=4` | **左闭右闭** → 1,2,3,4 |
| `(1..4).rev()` | **反向** → 3,2,1 |
| `'a'..='z'` | 字符区间也能遍历（Rust 很智能） |

> [!note] 为什么 `for` 比下标好
> 对 `Vec` 用 **`for element in v`** 遍历**阻止了越界的可能性**，因此比用下标索引访问**更安全**（呼应 1.5.12）。

#### 1.8 Rust 中的函数和模块（p25）

##### 1.8.1 函数（p25）

```rust
fn print_a_b(a: i32, b: char) {
   println!("The value of a b is: {a}{b}");
}
fn main() {
   print_a_b(5, 'h');
}
```

- `fn` 关键字定义。
- 定义时的参数 = **形式参数（形参）**；调用时传入的值 = **实际参数（实参）**。调用必须与**函数签名**一致：**函数名、参数个数、参数类型、参数顺序、返回类型**。

> [!note] 核心考点：栈帧（frame）
> 各种编程语言在实现时，**都以函数作为基本单元来组织栈上的内存分配和回收**，这个基本的内存单元就是**栈帧**。→ **这是理解第 02 讲「作用域结束时资源自动释放」的底层依据。**
> 格式化串里 `{a}` 是**内联捕获变量**（capture），不必写 `println!("{}", a)`。

##### 1.8.2 闭包（Closure）（p26）

```rust
// 标准的函数定义
fn  add_one_v1   (x: u32) -> u32 { x + 1 }
// 闭包的定义，请注意形式对比
let add_one_v2 = |x: u32| -> u32 { x + 1 };
// 闭包的定义2，省略了类型标注
let add_one_v3 = |x|             { x + 1 };
// 闭包的定义3，花括号也省略了
let add_one_v4 = |x|               x + 1  ;
```

```rust
fn main() {
   let a = 10u32;             // 局部变量
   
   fn  add_v1   (x: u32) -> u32 { x + a }    // 定义一个内部函数
   let add_v2 = |x: u32| -> u32 { x + a };   // 定义一个闭包
   
   let result1 = add_v1(20);  // 调用函数
   let result2 = add_v2(20);  // 调用闭包
   println!("{}", result2);
}
```

编译错误：

```
error[E0434]: can't capture dynamic environment in a fn item
--> src/main.rs:4:40
 |
4 |     fn  add_v1   (x: u32) -> u32 { x + a }    // 定义一个内部函数
 |                                        ^
 |
 = help: use the `|| { ... }` closure form instead
```

| 对比 | 函数 `fn` | 闭包 `\|...\|` |
|---|---|---|
| 语法 | `fn name(x: u32) -> u32 { }` | `\|x: u32\| -> u32 { }`，可**省略类型**、甚至**省略花括号** |
| **能否捕获局部变量** | **不能**（`E0434: can't capture dynamic environment in a fn item`） | **能**，捕获函数中的局部变量「为我所用」 |

> [!note] 为什么闭包能省类型
> 因为闭包**定义在某个函数体内部**，编译器**从闭包的内容和上下文环境中能分析出**那些类型信息。
> 报错提示直接给了修正方案：`= help: use the `|| { ... }` closure form instead`。

##### 1.8.3 模块（p27）

**2018 版（推荐）目录组织**：

```
backyard
├── Cargo.lock
├── Cargo.toml
└── src
   ├── garden              // 子目录
   │   └── vegetables.rs
   ├── garden.rs           // 与子目录同名的.rs文件，表示这个模块的入口
   └── main.rs
```

在 `garden.rs` 中用 `mod vegetables;` 导入 vegetables 子模块；在 `main.rs` 中同样方式导入 garden 模块：

```rust
mod garden;
```

**2015 版目录组织**（也很常见）：

```
backyard
├── Cargo.lock
├── Cargo.toml
└── src
   ├── garden          // 子目录
   │   └── mod.rs      // 子目录中有一个固定文件名 mod.rs，表示这个模块的入口
   │   └── vegetables.rs
   └── main.rs
```

> [!note] 两种模块入口的区别（必背）
> | | 2018 版 | 2015 版 |
> |---|---|---|
> | 模块入口文件 | 与子目录**同名的 `.rs`**（`garden.rs`）放在 `src/` 下 | 子目录内放**固定文件名 `mod.rs`** |
> | 现状 | 课程推荐 / 现代写法 | 老写法，仍常见 |

#### 1.9 测试（p28）

```rust
fn foo() -> u32 { 10u32 }
#[cfg(test)]            // 这里配置测试模块
mod tests {
   use crate::foo;
    
   #[test]             // 具体的单元测试用例
   fn it_works() {
       let result = foo();           // 调用被测试的函数或功能
       assert_eq!(result, 10u32);    // 断言
   }
}
```

```bash
$ cargo test
running 1 test
test tests::it_works ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finis
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finis
```

- Rust **自带**单元测试与集成测试方案；代码写在 `src/lib.rs` 或 `src/main.rs`。
- 三件套：`#[cfg(test)]` 标注测试模块 → `mod tests { }` → `#[test]` 标注用例 → `assert_eq!(实际, 期望)`。
- 意义：**统一了社区的测试设计规范**。

> [!info] 工程结构最佳实践（作者回复读者提问）
> 想找「囊括 lib / bin / 示例 / 单元测试 / 性能测试」的项目结构范例 → 作者推荐 **`https://github.com/tokio-rs/mini-redis/tree/master`**（对初学者比较合适）。

#### 1.10 配置文件 Cargo.toml（p29）

- `Cargo.toml` 是 Rust **包和依赖管理器 **Cargo** 的配置文件**，由官方定义约定。
- 包含知识点非常多，**实战部分再详细解释用到的特性**。

> [!warning] 作者的态度：别绕开复杂性
> 「包依赖」是**软件工程固有的复杂性**（Node.js 的 **npm 依赖黑洞**就是例子，**这怪不得 Node.js，Rust 也类似**）。对固有复杂性**不能绕弯过，只能正面刚**。
> Cargo 已经帮我们搞定了包依赖方方面面的麻烦事（「此刻 C++ 社区羡慕不已」），代价是**配置属性多、配置相对复杂**。

#### 1.11 小结（p30）

> [!abstract] 本讲最重要的指标（全书通用）
> **能否在编译期计算出某个数据类型在运行过程中占用的内存空间大小** —— 这是 Rust 类型系统的**分类依据**：
> | 类型 | 编译期能否算出尺寸 | 后果 |
> |---|---|---|
> | **固定尺寸类型**（如 `[T; N]`、`char`、`u32`、tuple、struct） | 能 | 可**直接放栈上**，创建/回收快；**能被更详尽地分析和检查**（如数组越界在编译期报错） |
> | **不固定尺寸 / 动态类型**（如 `Vec<T>`、`String`） | 不能 | 堆上动态分配；很多检查只能推迟到运行期 |
>
> 根本原因：**Rust 要尽量在编译期间多做一些事情，帮我们做安全性检查**；而**只有能计算出内存尺寸的类型，才能被更详尽地分析和检查**。

#### 1.12 思考题（p30）

1. **Rust 中能否实现类似 JS 中的 `number` 这种通用的数字类型呢？**
2. **Rust 中能否实现 Python 中那种无限大小的数字类型呢？**

> [!note] 读者/作者的参考答案
> - 读者「阿五」：Rust 不像 JS 那样有动态的通用数字类型，但**可以用 `num` crate 配合 Rust 的强类型系统**实现类似的通用数字操作。作者回复「厉害的！」
> - 关于「无限大小的数字类型」：语料中**未给出作者解答**。
> - 作者推荐的项目结构范例：`tokio-rs/mini-redis`。
> - 读者推荐 VS Code 插件：**Rust Syntax**（语法高亮）、**crates**（分析项目依赖）、**Even Better Toml**（项目配置管理）、**Rust Test Lens**（Rust 快速测试）。

### 02｜所有权（上）：Rust 是如何管理程序中的资源的？（p34）

> [!abstract] 本讲主线
> 从**内存结构**（栈 / 堆 / 栈帧）讲起 → 引出**可变性** → 用一个「`u32` 能复制、`String` 不能」的**反直觉实验**引出 **所有权 三条定义** → 用所有权规则改写函数写法 → 最后给出**默认复制 vs 默认移动**的判定清单（7 种 `Copy`）。

> [!tip] 前置：为什么 Rust 要暴露字节数
> Rust 对标 **C++**，定位**通用编程语言**：从**最底层的嵌入式、OS 开发**到**最上层的 Web 应用**都要兼顾 → 数字类型**不可避免地暴露具体字节数**（`i8`/`i16`/`i32`/`i64`）。对比：C/C++/Java 明确定义数字占几个字节；**JavaScript 完全屏蔽底层细节**，统一用 `Number`；Python 给 `int`/`float`/`complex` 三种。

#### 2.1 固定尺寸类型也可以管理非固定尺寸类型（p35）

- **非固定尺寸类型靠指针或引用来指向**，而**指针或引用本身就是一种固定尺寸的类型**。→ 这是「用固定尺寸管理动态尺寸」的钥匙，也是后面 `Box`/`&str`/`Vec` 能成立的基础。

#### 2.2 栈与堆（p35）

| | 栈（stack） | 堆（heap） |
|---|---|---|
| 分配/回收代价 | **只需移动栈顶指针**，所以更高效 | 复杂 |
| 代价的前提 | 必须**精确计算指针的增减量** → 所以栈上一般**只放固定尺寸的值** | 专门划出一大块区域存放非固定尺寸的值 |
| 容量 | **非常有限**，不适合放尺寸太大的值（如 1000 万个元素的数组） | 大 |
| 谁在用 | 固定尺寸值、函数参数、局部变量 | 非固定尺寸值（如 `String`） |

> [!note] 一句话概括内存管理的复杂性
> 计算机程序内存管理的复杂性，**主要就在于堆内存的管理比较复杂——既要高效，又要安全**。

#### 2.3 栈空间与堆空间（p36）

**栈帧（frame）机制**（呼应 1.8.1）：

1. 每次**函数调用**都会分配**一个新的帧**；
2. 函数**调用结束后，这个帧被自动释放** → **栈帧是一个运行时的事物**；
3. 函数中的**参数、局部变量**都放在这个帧里，帧释放时这些局部变量**一起被回收**。

**层级关系**：`main → fn1 → fn2 → fn3 → fn4 …`，程序执行的某个时刻，**这些帧的副本同时存在于栈中**，并形成层级关系。

**堆资源的引用关系**（图中几种情形）：

| 情形 | 说明 |
|---|---|
| 一个栈帧中的多个局部变量指向堆中多个资源 | 如 `fn3` 中的 `b → A`、`c → B` |
| 多个栈帧中的局部变量指向**堆上同一个资源** | 如图中的 `a` 和 `b`、`c` 和 `d` |
| **堆上的资源之间也存在引用关系** | 如图中的 `D` 和 `E` |
| **没有任何栈帧变量引用或间接引用** | 如图中的 `C` → **被泄漏的资源 = 内存泄漏**，它会**一直伴随程序运行，直到进程被 OS 停止时才一起回收** |

> [!info] 建议复习原书图表：第 35-36 页 - 栈空间与堆空间示意图
> 核心结论：**堆内存的安全取决于「栈上还有没有变量指向它」**——一旦没有任何栈帧变量（直接或间接）引用，它就是泄漏资源。这正是 Rust 所有权要「给每个堆资源配一个栈上所有者」的根本动因。这张图后面会被反复回顾。

#### 2.4 变量与可变性（p37）

##### 2.4.1 默认不可变（p37）

```rust
fn main() {
   let x = 5;
   println!("The value of x is: {x}");
   x = 6;
   println!("The value of x is: {x}");
}
```

```
$ cargo run
  Compiling variables v0.1.0 (file:///projects/variables)
error[E0384]: cannot assign twice to immutable variable `x`
--> src/main.rs:4:5
 |
2 |     let x = 5;
 |         -
 |         |
 |         first assignment to `x`
 |         help: consider making this binding mutable: `mut x`
3 |     println!("The value of x is: {x}");
4 |     x = 6;
 |     ^^^^^ cannot assign twice to immutable variable
```

**为什么默认不可变**（原文解释）：减少很低级的 Bug——如果你在**代码量很大、离定义变量很远的某个分支里**改了这个变量，又在后面某个函数调用里用到它，导致行为不符期望，**你很难看出问题出在哪儿**。Rust 干脆禁用这种方式。

##### 2.4.2 变量的 Shadowing（p38）

```rust
fn main() {
   let x = 5;
   println!("The value of x is: {x}");
   let x = 6;    // 注意这里，重新使用了 let 来定义新变量
   println!("The value of x is: {x}");
}
```

| 要点 | 说明 |
|---|---|
| 本质 | 定义了**一个新的变量**，只不过**名字和老的相同**，原来的被**遮盖**起来、访问不到 |
| 最大用处 | **程序员不用再费力想另一个名字** |
| **支持换类型** | Shadow 出来的新变量**类型可以和原来不一样** |

```rust
fn main() {
   let a = 10u32;
   let a = 'a';
   println!("{}", a);
}
```

##### 2.4.3 `mut` 可变性修饰符（p39）

```rust
let mut x = 10u32;
```

```rust
fn main() {
   let mut x = 5;
   println!("The value of x is: {x}");
   x = 6;
   println!("The value of x is: {x}");
}
// 输出 
The value of x is: 5
The value of x is: 6
```

> [!warning] 易错点
> **值的改变只能在同一种类型中变化**。变量 `x` 在定义时类型就被确定为数字了，改成字符串会报错。

| 对比 | `let mut x` | `let x = ...` 再 `let x = ...`（Shadowing） |
|---|---|---|
| 是否新变量 | 否，**同一个变量** | 是，**新变量** |
| 能否改类型 | **不能** | **能** |
| 用途 | 需要修改同一份数据 | 复用名字、做类型转换 |

##### 2.4.4 为什么要叫「变量」却默认不可变（p40）

> [!note] 核心考点：`mut` 的三重意义
> 1. **可变性是一种潜力**：只要有可能会变化，就可以称其为「变量」；Rust 给这种潜力**加了一道开关**（`mut`）。
> 2. **`mut` 是在代码中留下的一种足迹**：读到变量定义时就知道「后面一定会修改它」——因为**如果后面没修改，Rust 编译器会提示你把这个 `mut` 去掉**（多打 4 个字符换来一个明确的信号）。
> 3. **减少滥用概率**：作者构造的**编程语言界墨菲定律** —— 「如果一个特性不太利于程序的健壮性，但是很好用，滥用的成本非常低，那么它一定会被滥用。」
>    - 反例 **TypeScript 的 `any`**：懒得设计类型就写 `any`，「先跑通了再说」→ 最后 `any` 满天飞，TS 设计初衷被抛至脑后。
>    - 反例 **JS 的 `var` 和 `let`**：都是三个字符，**成本一样** → 语言层面**不能驱动程序员往好的实践靠**。靠「推荐规范 / 强制要求」是**补救措施**，哪有从语言层面强制约束来得统一。

#### 2.5 变量的类型（p40）

- 值有类型（`10u32` 是 `u32`）；值绑定到变量 → **变量被指定为该值的类型**。
- 编译器自动推导：`let x = 10u32;` → `x: u32`；完整写法 `let x: u32 = 10u32;`。
- **更推荐的写法**：`let x: u32 = 10;` —— 直接先指定类型再绑定值，**说明你在写这句代码时已经做了架构上的规划和设计**，能帮助在编译阶段阻止错误。

```rust
fn main() {
   let a: u8 = 323232;
   println!("{a}");
}
```

```
error: literal out of range for `u8`
--> src/main.rs:5:17
 |
5 |     let a: u8 = 323232;
 |                 ^^^^^^
 |
 = note: the literal `323232` does not fit into the type `u8` whose range is `0.
```

> [!note] 设计原则
> **所有的变量都应该具有明确的类型**，这是 Rust 程序的基本设计。

#### 2.6 Rust 中「奇怪」的行为（p41）

**实验 A —— 固定尺寸类型（p42）**：

```rust
fn main() {
   let a = 10u32;
   let b = a;
   println!("{a}");
   println!("{b}");
}
```
```
10
10
```
→ **两个都能用**。

**实验 B —— `String`（p42）**：

```rust
fn main() {
   let s1 = String::from("I am a superman.");
   let s2 = s1;
   println!("{s1}");
   println!("{s2}");
}
```

```
  Compiling playground v0.0.1 (/playground)
error[E0382]: borrow of moved value: `s1`
// 借用了移动后的值 `s1`
--> src/main.rs:4:15
 |
2 |     let s1 = String::from("I am a superman.");
 |         -- move occurs because `s1` has type `String`, which does not impleme
// 移动发生了，因为 `s1` 的类型是 `String`，而这种类型并没有实现 `Copy` trait."
3 |     let s2 = s1;
 |              -- value moved here
// 在这里值移动了。
4 |     println!("{s1}");
 |               ^^^^ value borrowed here after move
// 值在被移动后在这里被借用
 |
 = note: this error originates in the macro `$crate::format_args_nl` which comes
help: consider cloning the value if the performance cost is acceptable
// 如果性能成本可以接受的话，考虑克隆这个值
 |
3 |     let s2 = s1.clone();
 |                ++++++++
```

**按编译器建议修正（p43）**：

```rust
fn main() {
   let s1 = String::from("I am a superman.");
   let s2 = s1.clone();
   println!("{s1}");
   println!("{s2}");
}
```
```
I am a superman.
I am a superman.
```

**或者干脆不再用 `s1`（p44）**：

```rust
fn main() {
   let s1 = String::from("I am a superman.");
   let s2 = s1;
   //println!("{s1}");
   println!("{s2}");
}
```
```
I am a superman.
```

**结论**：`let s2 = s1;` 之后，**`s2` 可用，`s1` 不能再用**——**`s1` 把值（资源）「移动」给了 `s2`**。

#### 2.7 与 Java 的对比：Rust 多做了什么（p44）

| 语言 | `int` / `u32` 这类固定尺寸 | `Object` / `String` 这类复杂对象 |
|---|---|---|
| **Java** | 直接复制值 | **只复制引用**（引用的值＝内存地址，存在栈上的局部变量里）；**新旧两个变量同时指向原来那个对象** |
| **Rust** | 同样**直接在栈上拷贝内容** | **也把引用由 `s1` 拷贝到 `s2`，但只保留最新的 `s2` 到字符串的指向，同时把 `s1` 的指向「抹去」**；`s1` 之后处于**「不可用」状态，直到函数结束** |

- Java 为什么只复制引用：**如果那个 Object 占用内存很大，每次赋值就完全克隆是非常低效的**，「凡是脑筋正常的语言都不会那样干」——代价是**隐藏了对象引用复制的细节**。
- **Rust 多做的那件事**就是：**抹去旧变量的指向，并让它进入不可用状态**（由编译器在编译阶段管理）。

> [!info] 建议复习原书图表：第 45 页 - Java 引用复制 vs Rust 移动 对比图
> 核心结论：Java 是「**新旧两个变量同时指向同一对象**」；Rust 是「**只保留最新变量的指向，旧变量被抹去且失效**」。这一张图就是 move 语义的全部视觉解释。

> [!note] 一句话目标
> 「其实这正是 Rust 从头开始梳理整个软件体系的地方，**剑指一个目标：内存安全**。」

#### 2.8 所有权（p46）

> [!abstract] 所有权的三条定义（**必背，全书地基**）
> 1. **Rust 中，每一个值都有一个所有者。**
> 2. **任何一个时刻，一个值只有一个所有者。**
> 3. **当所有者所在作用域（scope）结束的时候，其管理的值会被一起释放掉。**

##### 2.8.1 两个概念：所有者与作用域（p47）

| 概念 | 定义 |
|---|---|
| **所有者** | 在代码里就用**变量**表示 |
| **作用域** | 变量**有效（valid）**的那个代码区间；**简单来说就是它定义时所在的那个最里层的花括号括起的部分**，从变量创建开始，到花括号结束 |

```rust
fn main() {    
   let s = String::from("hello");
   // do stuff with s
}  // 变量s的作用域到这里结束

fn main() {    
   let a = 1u32;
   {
       let s = String::from("hello"); 
   }  // 变量s的作用域到这里结束
   // xxxx
   
}  // 变量a的作用域到这里结束
```

##### 2.8.2 用所有权重新解释：固定尺寸值（p48）

```rust
fn main() {
   let a = 10u32;
   let b = a;
   println!("{a}");
   println!("{b}");
}
```

- `a` 拥有值 `10u32` 的所有权；`let b = a` 时**把值 `10u32` 复制了一份**，`b` 拥有**新的** `10u32` 的所有权。
- `main` 结束时 `a`、`b` 离开作用域，**两个 `10u32` 都被回收**。
- 机制：**栈帧结束 → 栈帧内存被回收 → 局部变量位于栈帧中 → 它们占用的内存被回收**。

##### 2.8.3 用所有权重新解释：`String`（p48）

```rust
fn main() {
   let s1 = String::from("I am a superman.");
   println!("{s1}");
}
```

机制链条：

1. 局部变量 `s1` 拥有字符串的所有权，作用域从定义开始到花括号结束；
2. `s1`（**栈帧上的局部变量**）离开作用域时，它绑定的**内存资源（堆上字符串）被回收**；
3. **之所以能做到**，是因为堆中字符串资源**被栈帧中的局部变量所指向**；
4. 语法层面看起来就是：**变量 `s1` 对那个字符串拥有所有权**。

> [!note] 核心考点：RAII
> 这种「**堆内存资源随着关联的栈上局部变量一起被回收**」的内存管理特性叫 **RAII（Resource Acquisition Is Initialization）**。
> - **RAII 不是 Rust 原创，是 C++ 创造的**。
> - 对比 **C 语言**：`malloc()` 分配堆内存后，**必须由程序员手动在后续代码中使用 `free()` 释放**。有了 RAII **不需要手动写 `free()`**，因此是**一个相当大的进步**。

##### 2.8.4 重看「奇怪」的例子（p49）

```rust
fn main() {
   let s1 = String::from("I am a superman.");
   let s2 = s1;
   //println!("{s1}");
   println!("{s2}");
}
```

时间线：

| 时刻 | 状态 |
|---|---|
| 第 2 行 | `s1` 持有字符串所有权开始 |
| `let s2 = s1` 执行后 | **`s2` 持有所有权；`s1` 处于不可用状态 / 无效状态（invalid）** |
| 状态由谁管理 | **Rust 编译器在编译阶段替我们管理**，只需从所有权模型去理解，不必操心细节（「Rustc 小助手把这些事情给我们打理得明明白白的」） |
| 花括号结束 | `s2` 及其拥有的字符串内存被回收，`s1` 对应的局部变量空间一并回收 |

> [!warning] 极其重要的思维提醒（原文加粗级强调）
> **所有权是内存结构之上的更上层概念**，并不是只有堆中分配的资源才有所有权——**栈上的资源也有所有权**。
> 所有权**屏蔽了底层内存结构的细节**，让我们可以站在**新的层次**上更有效地建模。
> 「Rust 语言中**并不是所有的分析都需要归结到内存结构上去才能搞清楚**，思维一直停留在内存结构上，有时会妨碍你的抽象建模能力——**就像你精通量子力学不一定能当一个好的建筑师**。」

> [!note] 所有权的适用范围
> 用于管理程序中使用的资源：可以是**堆上动态分配的内存资源**，也可以是**栈上的内存资源**，或**其他系统资源（比如 IO 资源）**。

#### 2.9 使用所有权书写函数（p49）

**版本 1：把所有权传进函数（p50）**

```rust
fn foo(s: String) {
   println!("{s}");
}
fn main() {
   let s1 = String::from("I am a superman.");
   foo(s1);
}
```
```
I am a superman.
```
→ 没问题。

**版本 2：函数调用后还想在外面用 `s1`（p50）**

```rust
fn foo(s: String) {
   println!("{s}");
}
fn main() {
   let s1 = String::from("I am a superman.");
   foo(s1);
   println!("{s1}");    // 这里加了一行
}
```

```
error[E0382]: borrow of moved value: `s1`
--> src/main.rs:8:16
 |
6 |     let s1 = String::from("I am a superman.");
 |         -- move occurs because `s1` has type `String`, which does not impleme
7 |     foo(s1);
 |         -- value moved here
8 |     println!("{s1}");
 |                ^^ value borrowed here after move
 |
note: consider changing this parameter type in function `foo` to borrow instead i
--> src/main.rs:1:11
 |
1 | fn foo(s: String) {
 |    ---    ^^^^^^ this parameter takes ownership of the value
 |    |
 |    in this function
 = note: this error originates in the macro `$crate::format_args_nl` which comes
help: consider cloning the value if the performance cost is acceptable
 |
7 |     foo(s1.clone());
 |           ++++++++
```

> [!warning] 反直觉点（初学者崩溃点）
> 这个例子**在其他语言中一般不会有问题**：`foo` 也许会修改字符串，外面重新打印出新的值。但**这其实是一种相当隐晦的设计模式**，可能造成错误（**下一讲会讲到，即借用与数据竞争**），**Rust 阻止了这种模式**。

**为什么不能再打印**：**函数参数 `s` 获取了这个值的所有权**；函数参数是该函数的**局部变量**，在**函数栈帧结束时被回收** → **这个字符串在函数调用结束后就已经被回收了**。

**版本 3：想调用两次 `foo()` 也做不到（p52）**

```rust
fn foo(s: String) {
   println!("{s}");
}
fn main() {
   let s1 = String::from("I am a superman.");
   foo(s1);
   foo(s1);
}
```
→ 同样 `E0382`。

> [!note] 记忆比喻（原文）
> 「一个苹果，你给了别人，那你就没有了。一个知识，我教给了你，我们都会得到。」
> **Rust 的编程模型默认选择了前者（苹果），以往的主流编程语言默认选择了后者（知识）。**

**版本 4：把所有权再转移出来（p52）**

```rust
fn foo(s: String) -> String {
   println!("{s}");
   s
}
fn main() {
   let s1 = String::from("I am a superman.");
   let s1 = foo(s1);
   println!("{s1}");
}
```
```
I am a superman.
I am a superman.
```

> [!tip] 模式总结
> 「既然能把所有权**移动**到函数里面，也当然能把所有权**转移**出来。」——进 `String`、出 `String`。这是第 12 讲之前最常见的规避 move 的手段，第 03 讲会用**借用**优雅地解决。

#### 2.10 移动还是复制（p53）

> [!note] 核心考点：**默认做「复制所有权」的只有 7 种**
> 1. **所有的整数类型**，比如 `u32`；
> 2. **布尔类型 `bool`**；
> 3. **浮点数类型**，比如 `f32`、`f64`；
> 4. **字符类型 `char`**；
> 5. **由以上类型组成的元组类型 tuple**，如 `(i32, i32, char)`；
> 6. **由以上类型组成的数组类型 array**，如 `[9; 100]`；
> 7. **不可变引用类型 `&`**。
>
> **其他类型默认都是做「移动所有权」的操作。**
> 判定依据就是编译器那句：`move occurs because `X` has type `T`, which does not implement the `Copy` trait`

#### 2.11 小结（p53）

- 所有权用于管理程序中使用的**资源**：堆上动态内存 / 栈上内存 / **其他系统资源（如 IO 资源）**。
- 所有权**通过把语句绑定在变量上，封装了栈和堆的实现细节**。
- **固定尺寸基础类型（小尺寸类型）**的值默认**可复制**（主要为编程方便）；
- **非固定尺寸类型或大尺寸类型**在变量再赋值时**默认使用移动操作**；**除非显式 `clone`，否则只保持一份所有权**。
- **所有权可以被转移**，一旦转移，原来持有该资源的变量**就失效**了。变量的作用域是**最近的花括号位置内**。

#### 2.12 思考题（p54）

> [!question] 下面的示例将输出什么？
> ```rust
> fn main() {
>    let s = "I am a superman.".to_string();
>    
>    for i in 1..10 {
>        let tmp_s = s;
> ```

> [!warning] 语料缺失标注
> 该思考题的**代码在语料中被截断**（只到 `let tmp_s = s;` 后面的循环体与 `println!` 缺失），**原文后续内容与作者解答均未在语料中出现**，此处不做推测补全。
> 按所有权规则推断（**此为本人推理，非原文**）：循环第一轮 `let tmp_s = s;` 就会把 `s` 移动走，`tmp_s` 在每轮末尾离开作用域**立即释放**该字符串；第二轮再执行 `let tmp_s = s;` 时 `s` 已被移动，**应触发 `E0382: use of moved value`**。

### 03｜所有权（下）：Rust 中借用与引用的规则是怎样的？（p55）

> [!abstract] 本讲主线
> 上一讲「把所有权传进函数再传出来」太麻烦 → 引入 **借用 / 引用**。
> 本讲用**十几个渐进的编译错误实验**（`E0596` / `E0502` / `E0499` / `E0506` / `E0382` / `E0308` / `E0594`）逼出 **借用检查 的两条铁律**：
> **① 一写或多读**（可变引用与不可变引用作用域不能交叠，可变借用之间也不能交叠）；
> **② 引用的作用域从定义起，到它最后一次使用时结束**（不是到花括号结束）。

#### 3.1 借用与引用（p55）

**动机**：上一讲的写法

```rust
fn foo(s: String) -> String {
   println!("{s}");
   s
}
fn main() {
   let s1 = String::from("I am a superman.");
   let s1 = foo(s1);
   println!("{s1}");
}
```

> 问题（原文）：「一是会给程序员造成一些**心智负担**，还得想着把值传回来再继续使用。如果代码中到处都是所有权传来传去，会让代码显得**相当冗余**，毕竟很多时候函数返回值是要用作其他类型的返回的。」

> [!note] 借用 vs 引用：**一体两面**
> - 生活映射：你有一样东西，别人想用一下，可以**从你这里借**，你可以**借出**。
> - **你把东西借给别人用 = 别人持有了对你这个东西的引用。**
> - 本书后面会**混用**这两个词。
> - 语法：变量前用 **`&`** 表示引用，如 `&x`。

| 引用自身的性质 | 说明 |
|---|---|
| 引用也是一种**值** | 而且是**固定尺寸的值** |
| 尺寸 | **与机器 CPU 位数一致**（64 位或 32 位） |
| 因为是小尺寸固定值 | **赋值时可以直接复制一份这个引用** |

##### 3.1.1 数字的多级引用（p56）

```rust
fn main() {
   let a = 10u32;
   let b = &a;        // b是变量a的一级引用
   let c = &&&&&a;    // c是变量a的多级引用
   let d = &b;        // d是变量a的间接引用
   let e = b;         // 引用b再赋值给e
   
   println!("{a}");
   println!("{b}");
   println!("{c}");
   println!("{d}");
   println!("{e}");
}
// 输出
10
10
10
10
10
```

> [!note] 核心考点：Rust 的 `println!` 会自动解引用到最终值
> - Rust **识别了我们一般情况下的意图**，**不会打印出引用的内存地址**，而是**打印出被引用对象的值**。
> - `c` 是 `a` 的 **5 次引用**，`d` 是 `a` 的**间接引用**，打印时**仍然正确获取到 `a` 的值**。
> - 这是 **Rust 与 C 这种纯底层语言的显著区别**：**Rust 对程序员更友好，更多地面向业务**——因为人们普遍关注**最终那个值**，而不是中间过程的内存地址。
> - `let e = b`：**引用 `b` 再赋值给 `e` 做的是引用的复制**，**并没有再复制一份 `a` 的值**。

##### 3.1.2 字符串的引用（p57）

```rust
fn main() {
   let s1 = String::from("I am a superman.");
   let s2 = &s1;
   let s3 = &&&&&s1;
   let s4 = &s2;
   let s5 = s2;
   
   println!("{s1}");
   println!("{s2}");
   println!("{s3}");
   println!("{s4}");
   println!("{s5}");
}
// 输出 
I am a superman.
I am a superman.
I am a superman.
I am a superman.
I am a superman.
```

> [!note] 关键结论
> - 这些引用**都没有导致堆中的字符串资源被复制**——**字符串的所有权仍然在 `s1` 那里**，`s2`~`s5` 都是对这个所有权变量的引用。
> - **新维度**：变量可分为 **所有权型变量**（如 `s1`）和 **引用型变量**（如 `s2`~`s5`）。
> - 一个所有权型变量**带有值和类型的信息**；一个引用型变量**也带有值和类型的信息**，不然它没法正确回溯到最终的值。这些信息**是 Rust 编译器帮我们维护的**。

#### 3.2 不可变引用、可变引用（p58）

| 形式 | 名称 |
|---|---|
| `&x` | 对变量 `x` 的**不可变引用**（默认） |
| `&mut x` | 对变量 `x` 的**可变引用** |

> [!tip] 语法细节
> `&mut x` 中 **`mut` 和 `x` 中间有个空格**，就是**为了避免和 `&mutx` 混淆**。

**生活类比**：把书借给别人并嘱咐**只能阅读、不能记笔记** = 不可变引用；允许他在书上**写写划划** = 可变引用。

> [!question] 为什么需要可变引用？
> 到目前为止，要修改一个变量的内容，**必须拥有所有权型变量才行**。但很多时候我们**没法拥有那个资源的所有权**——比如**你引用一个别人的库，它没有把所有权类型暴露出来，但是确实又有更新其内部状态的需求**。
> → 于是需要一个「**既是一种引用，又能够修改指向资源的内容**」的东西 = **可变引用**。

##### 3.2.1 忘了 `mut` 的经典报错（p59）

```rust
fn main() {
   let a = 10u32;
   let b = &mut a;
   *b = 20;
   println!("{b}");
}
```

```
error[E0596]: cannot borrow `a` as mutable, as it is not declared as mutable
 --> src/main.rs:19:13
  |
19 |     let b = &mut a;
  |             ^^^^^^ cannot borrow as mutable
  |
help: consider changing this to be mutable
  |
18 |     let mut a = 10u32;
  |         +++
```

修正后：

```rust
fn main() {
   let mut a = 10u32;
   let b = &mut a;
   *b = 20;
   println!("{b}");
}
// 输出 
20
```

##### 3.2.2 只挪动一行打印语句就崩了（p60）

```rust
fn main() {
   let mut a = 10u32;
   let b = &mut a;
   *b = 20;
   println!("{a}");  // 这一句移到前面来
   println!("{b}");
}
```

```
  Compiling playground v0.0.1 (/playground)
error[E0502]: cannot borrow `a` as immutable because it is also borrowed as mutab
--> src/main.rs:6:15
 |
3 |     let b = &mut a;
 |             ------ mutable borrow occurs here
...
6 |     println!("{a}");  // 这一句移到的前面来
 |               ^^^ immutable borrow occurs here
// 提示说这里发生了不可变借用
7 |     println!("{b}");
 |               --- mutable borrow later used here
// 在这后面使用了可变借用
 |
 = note: this error originates in the macro `$crate::format_args_nl` which comes
```

> [!note] 关键提示（原文，解释为什么 `println!("{a}")` 算借用）
> - 打印语句 `println!` 中，**不管是传所有权型变量还是引用型变量，都能打印出预期的值**。
> - **实际上 `println!` 中默认会对所有权变量做不可变借用操作**。
> - 所以第 6 行是一次**不可变借用**，第 7 行是**可变引用的使用**——两者「好像有顺序要求」。

##### 3.2.3 逐步试探作用域边界（p62）

**实验 A —— 只借用不打印，能编译（p62）**：

```rust
fn main() {
   let mut a = 10u32;
   let b = &mut a;
   *b = 20;
   let c = &a;      // 在利用b更新了a的值后，c再次借用a
}
```
→ 编译通过。

**实验 B —— 加一句 `println!("{b}")` 就不行（p62）**：

```rust
fn main() {
   let mut a = 10u32;
   let b = &mut a;
   *b = 20;
   let c = &a;       // 在利用b更新了a的值后，c再次借用a
   
   println!("{b}");  // 加了一句打印语句
}
```

```
  Compiling playground v0.0.1 (/playground)
error[E0502]: cannot borrow `a` as immutable because it is also borrowed as mutab
// 不能将a借用为不可变的，因为它已经被可变借用了
 --> src/main.rs:5:13
 |
3 |     let b = &mut a;
 |             ------ mutable borrow occurs here
// 可变借用发生在这里
4 |     *b = 20;
5 |     let c = &a;
 |             ^^ immutable borrow occurs here
// 不可变借用发生在这里
6 |     
7 |     println!("{b}");  // 加了一句打印语句
 |               --- mutable borrow later used here
// 可变借用在这里使用了
```

**实验 C —— 改成打印 `c`，又能编译（p63）**：

```rust
fn main() {
   let mut a = 10u32;
   let b = &mut a;
   *b = 20;
   let c = &a;
   
   println!("{c}");  // 不打印b了，换成打印c
}
// 输出
20
```

**实验 D —— 把 `c` 的定义移到 `b` 之前，又不行（p63）**：

```rust
fn main() {
   let mut a = 10u32;
   let c = &a;        // c的定义移到这里来了
   let b = &mut a;
   *b = 20;
 
   println!("{c}");
}
```

```
  Compiling playground v0.0.1 (/playground)
error[E0502]: cannot borrow `a` as mutable because it is also borrowed as immutab
--> src/main.rs:4:13
 |
3 |     let c = &a;        // c的定义移到这里来了
 |             -- immutable borrow occurs here
4 |     let b = &mut a;
 |             ^^^^^^ mutable borrow occurs here
...
7 |     println!("{c}");
 |               --- immutable borrow later used here
```

**实验 E —— 打印 `b` 而不是 `c`，又通过（p64）**：

```rust
fn main() {
   let mut a = 10u32;
   let c = &a;           // c的定义移到这里来了
   let b = &mut a;
   *b = 20;
   println!("{b}");      // 这里打印的变量换成b
}
```

> [!info] 分析方法（作者教的，务必学会）
> 1. 先标出**所有权型变量 `a` 的作用域**（定义 → 花括号结束）；
> 2. 再标出每个**引用型变量的作用域**（定义 → **最后一次使用**）；
> 3. 看**可变引用与不可变引用的作用域是否交叠**。
>
> 例（实验 D）：`a` 的作用域 2~8 行，**不可变引用 `c` 的作用域 3~7 行**（因为第 7 行还在用它），**可变引用 `b` 的作用域 4~5 行** → **交叠** → 报错。
> 反例：若 `c` 定义了但**从未被使用**，它的作用域就**只有那一行**，自然不会交叠。

##### 3.2.4 两个可变借用也不能交叠（p65）

```rust
fn main() {
   let mut a = 10u32;
   let b = &mut a;
   *b = 20;
   let d = &mut a;
   
   println!("{d}");      // 打印d
}
// 输出
20
```

改成打印 `b`：

```rust
fn main() {
   let mut a = 10u32;
   let b = &mut a;
   *b = 20;
   let d = &mut a;
   
   println!("{b}");      // 打印b
}
```

```
  Compiling playground v0.0.1 (/playground)
error[E0499]: cannot borrow `a` as mutable more than once at a time
// 在一个时刻不能把`a`以可变借用形式借用超过一次
--> src/main.rs:5:13
 |
3 |     let b = &mut a;
 |             ------ first mutable borrow occurs here
4 |     *b = 20;
5 |     let d = &mut a;
 |             ^^^^^^ second mutable borrow occurs here
6 |     
7 |     println!("{b}");
 |               --- first borrow later used here
```

分析：`b` 的作用域 **3~7 行**，`d` 的作用域是**第 5 行** → **交叠** → 报错。
**新经验：同一个所有权型变量的可变借用之间的作用域也不能交叠。**

##### 3.2.5 借用期间不能通过原所有权变量写（p66）

```rust
fn main() {
   let mut a = 10u32;
   let r1 = &a;
   a = 20;
   
   println!("{r1}");
}
```

```
  Compiling playground v0.0.1 (/playground)
error[E0506]: cannot assign to `a` because it is borrowed
// 不能给a赋值，因为它被借用了
--> src/main.rs:4:5
 |
3 |     let r1 = &a;
 |              -- `a` is borrowed here
4 |     a = 20;
 |     ^^^^^^ `a` is assigned to here but it was already borrowed
5 |     
6 |     println!("{r1}");
 |               ---- borrow later used here
```

可变借用存在时同样：

```rust
fn main() {
   let mut a = 10u32;
   let r1 = &mut a;
   a = 20;
   
   println!("{r1}");
}
```

```
  Compiling playground v0.0.1 (/playground)
error[E0506]: cannot assign to `a` because it is borrowed
--> src/main.rs:4:5
 |
3 |     let r1 = &mut a;
 |              ------ `a` is borrowed here
4 |     a = 20;
 |     ^^^^^^ `a` is assigned to here but it was already borrowed
5 |     
6 |     println!("{r1}");
 |               ---- borrow later used here
```

##### 3.2.6 借用（引用）规则阶段性总结（p68）

> [!abstract] 引用的四条作用域/存在性规则（**必背**）
> 1. **所有权型变量的作用域**是从它**定义时开始到所属那层花括号结束**。
> 2. **引用型变量的作用域**是从它**定义起到它最后一次使用时结束**。（★ 与所有权型完全不同）
> 3. **引用（不可变引用和可变引用）型变量的作用域不会长于所有权变量的作用域** —— 这是肯定的，**不然就会出现悬垂引用（原文写作「悬锤引用」，应为笔误），这是典型的内存安全问题**。
> 4. **一个所有权型变量的不可变引用可以同时存在多个，可以复制多份。**

> [!abstract] 三条核心禁止规则（**必背**）
> 5. **一个所有权型变量的可变引用与不可变引用的作用域不能交叠**，也可以说不能同时存在。
> 6. **某个时刻对某个所有权型变量只能存在一个可变引用**，不能有超过一个可变借用同时存在——可变借用之间的作用域不能交叠。
> 7. **在有借用存在的情况下，不能通过原所有权型变量对值进行更新**。当借用完成后（借用的作用域结束后），**物归原主**，又可以使用所有权型变量对值做更新操作了。

##### 3.2.7 可变引用不能被复制，只能转移（p69）

```rust
fn main() {
   let mut a = 10u32;
   let r1 = &mut a;
   let r2 = r1;
   
   println!("{r1}")
}
```

```
error[E0382]: borrow of moved value: `r1`
--> src/main.rs:6:16
 |
3 |     let r1 = &mut a;
 |         -- move occurs because `r1` has type `&mut u32`, which does not imple
4 |     let r2 = r1;
 |              -- value moved here
5 |     
6 |     println!("{r1}")
 |                ^^ value borrowed here after move
```

改成打印 `r2` 就成功：

```rust
fn main() {
   let mut a = 10u32;
   let r1 = &mut a;
   let r2 = r1;
   
   println!("{r2}");    // 打印r2
}
// 输出
10
```

> [!note] 核心结论
> **可变引用的再赋值会执行移动操作**，赋值后原来的那个可变引用变量**不能再用**。
> 这**类似于所有权的转移** → **一个所有权型变量的可变引用也具有所有权特征**，可以理解为**那个所有权变量的独家代理，具有排它性**。
> （呼应 2.10：7 种默认 `Copy` 里只有**不可变引用 `&`**，**没有 `&mut`**。）

#### 3.3 多级引用（p70）

##### 3.3.1 `mut` 修饰符 × `&mut` × `&` 混用（p70）

```rust
fn main() {
   let mut a1 = 10u32;
   let mut a2 = 15u32;
   let mut b = &mut a1;
   b = &mut a2;
   let mut c = &a1;
   c = &a2;
}
```

- `let mut b = &mut a1;` —— `b` 是**可变引用变量**，所以它自己也要 `mut` 才能被重新赋值指向 `a2`。

##### 3.3.2 多级可变引用与多级解引用（p70）

```rust
fn main() {
   let mut a1 = 10u32;
   let mut b = &mut a1;
   *b = 20;
   let c = &mut b;
   **c = 30;          // 多级解引用操作
   
   println!("{c}");
}
// 输出 
30
```

**解引用层数写错（p71）**：

```rust
fn main() {
   let mut a1 = 10u32;
   let mut b = &mut a1;
   *b = 20;
   let c = &mut b;
   *c = 30;            // 这里对二级可变引用只使用一级解引用操作
   
   println!("{c}");
}
```

```
  Compiling playground v0.0.1 (/playground)
error[E0308]: mismatched types
--> src/main.rs:7:10
 |
7 |     *c = 30;
 |     --   ^^ expected `&mut u32`, found integer
 |     |
 |     expected due to the type of this binding
 |
help: consider dereferencing here to assign to the mutably borrowed value
 |
7 |     **c = 30;
 |     +
```

→ 编译器**正确识别到中间引用的类型为 `&mut u32`**，而我们给它赋 `u32`，所以报错并**给出正确写法建议**。

##### 3.3.3 中间夹了一个不可变引用就写不进去（p72）

```rust
fn main() {
   let mut a1 = 10u32;
   let b = &mut a1;
   let mut c = &b;      // c 是对 b 的不可变引用
   let d = &mut c;
   
   ***d = 30;
   
   println!("{d}");
}
```

```
error[E0594]: cannot assign to `***d`, which is behind a `&` reference
 --> src/main.rs:21:5
  |
21 |     ***d = 30;
  |     ^^^^^^^^^ cannot assign
For more information about this error, try `rustc --explain E0594`.
```

> [!note] 三条关于多级引用的知识点（p72，必背）
> 1. 对于**多级可变引用**，要利用可变引用去修改目标资源的值时，**需要做正确的多级解引用操作**（如例子中的 `**c`，做了**两级**解引用）。
> 2. **只有全是多级可变引用的情况下，才能修改到目标资源的值**——一旦链条中间夹了一个 `&`（不可变引用），就**写不进去**（`E0594: cannot assign ... which is behind a `&` reference`）。
> 3. 对于**多级引用（包含可变和不可变）**，**打印语句中可以自动为我们解引用正确的层数**，直到访问到目标资源的值——**这很符合人的直觉和业务的需求**。

> [!warning] 读者提问 / 作者回复（易错点）
> **Q**：为什么 `let mut b = &mut a1;` 的 `mut` 是必须的，而 `let c = &mut b;` 的 `c` 不需要 `mut`？
> **A（作者）**：因为**后面 `c` 要对 `b` 进行可变借用**，语法上就要求 `b` 在前面加 `mut` 修饰。**你如果后面再有 `d` 对 `c` 进行可变借用，那么 `c` 也需要加 `mut` 修饰。**
> 另一例：读者 `let mut b = &mut a; let c = &mut b; let d = &mut c;` 失败 → **① `c` 前面没加 `mut`；② 解引用时层次多了一个 `*` 号。**

#### 3.4 用引用改进函数的定义（p72）

##### 3.4.1 传不可变引用（p73）

```rust
fn foo(s: &String) {
   println!("in fn foo: {s}");
}
fn main() {
   let s1 = String::from("I am a superman.");
   foo(&s1);    // 注意这里传的是字符串的引用 &s1
   println!("{s1}");    // 这里可以打印s1的值了
}
```
```
in fn foo: I am a superman.
I am a superman.
```

##### 3.4.2 传可变引用并修改（p73）

```rust
fn foo(s: &mut String) {
   s.push_str(" You are batman.");
}
fn main() {
   let mut s1 = String::from("I am a superman.");
   println!("{s1}");
   foo(&mut s1);    // 注意这里传的是字符串的可变引用 &mut s1
   println!("{s1}");
}
```
```
I am a superman.
I am a superman. You are batman.
```

> [!note] 核心考点：**函数签名就是一种「足迹」，直接划分函数意图**
> | 参数形式 | 函数内部意图（一般） |
> |---|---|
> | `&mut s1` / 所有权参数 `s1: String` | **一般都会对其引用的资源进行修改** |
> | `&s1`（只接受不可变引用） | **就一定不会修改被引用的资源** |
>
> 「简单的一个参数的签名形式，就将函数的意图初步划分出来了。就是这么清晰，非常利于代码的阅读。」
> 好处：`foo` 函数**不再需要费力地把所有权再传回来了**。

#### 3.5 小结（p74）

- **在同一时刻，同一个所有权变量的不可变引用和可变引用两者不能同时存在**；**不可变引用可以同时存在多个**。
- **可变引用具有排它性，只能同时存在一个。**
- **借用结束后，原本的所有权变量会重新恢复可读可写的状态。**
- **不可变引用可以被任意复制多份，但是可变引用不能被复制，只能转移**——这也体现了**可变引用具有一定的所有权特征**。
- **所有权和引用模型是 Rust 语言编写高可靠和高性能代码的基础。**

> [!tip] 作者的学习建议
> 「**请一定记住，不要死记硬背那些条条框框**，请你**亲自敲上面的代码示例，编译并运行它**，在实践中去理解它们。久而久之，就会形成一种思维习惯，觉得 Rust 中的这种设计是理所当然的了。」

#### 3.6 思考题（p75）

> [!question] 第 1 题：为何在不可变引用存在的情况下（只是读操作），原所有权变量也无法写入？
> ```rust
> fn main() {
>    let mut a: u32 = 10;
>    let b = &a;
>    a = 20;
>    
>    println!("{}", b);
> }
> ```

> [!question] 第 2 题：可变引用复制的时候，为什么不允许 copy，而是 move？

**精选留言答案（作者认可）**：

| 题 | 读者 | 答案要点 |
|---|---|---|
| 1 | Andylinge | **不可变引用的作用域跨越了所有权变量的写入过程** → 意味着同一作用域同时存在可变引用和不可变引用，编译器**为防止读取错误**不能通过编译。**把 `a = 20` 放到引用之前即可通过。** |
| 1 | -Hedon🍭 | 不可变引用的语义是「借一下这个值使用一下」。**如果在不可变引用作用域结束之前对所有权变量写入，那这个借到的「值」就没有意义了**——**不确定是否跟想借的时候是一致的**。 |
| 1 | 一个人旅行 | 所有权型变量被借用时，不能对所有权型变量进行修改。 |
| 2 | Andylinge | **可变引用如果可以 `Copy`，就违反了「可变引用不能同时存在」的规则**，因此只能 `Move`。 |
| 2 | -Hedon🍭 | 可变引用作用域不能交叉；**若采用 copy，则两份可变引用互不影响、即可以交叉，就产生矛盾了**。 |
| 2 | 刘永臣 | 引用的复制**实际上是所有权的借出，类似于所有权转移，不是复制数据**。 |

> [!note] 作者的补充（重要）
> 读者 Geek_c01211 问「**为啥可变引用和不可变引用 / 多个不可变引用的作用域之间不能重叠？**」
> **作者回复：「很简单：解决多方写冲突的问题。可参考锁机制。这正是 Rust 想解决内存安全问题的基本思路出发点。」**
> → 也就是说：**借用规则本质是一套编译期的读写锁**。

> [!info] 补充：为什么两个 `println!` 一个是不可变借用、一个是可变借用？
> 作者回复：`b` **本身是可变借用**，最后一句用到的就是它；`a` 那一句是在 `println!` 里面**自动加了一个 `&a` 操作**，所以是不可变借用。

### 04｜字符串：对号入座，字符串其实没那么可怕！（p81）

> [!abstract] 本讲主线
> Rust 之所以有「一堆字符串类型」，不是设计冗余，而是**把字符串按场景建模**（每个类型都携带不同的额外信息，喂给编译器做校验）。
> 只要抓住**「所有权形式 vs 借用形式」这一根主轴**，再记住 **`X` / `XBuf` 的对偶关系**，6 族字符串就全部对号入座了。

> [!tip] 本讲三大任务（作者原话）
> 1. 熟悉 Rust 中字符串的各种类型形式，以及它们之间的区别；
> 2. 知道字符串相关类型的**基本转换方式**有哪些；
> 3. 体会**地道的 Rust 代码风格以及对称性**。

#### 4.1 可怕的字符串？（p81）

一眼望去会见到这些：

```
String, &String, 
str, &str, &'static str
[u8], &[u8], &[u8; N], Vec<u8>
as_str(), as_bytes()
OsStr, OsString
Path, PathBuf
CStr, CString
```

> [!note] 为什么 C 只有一个 `char *` 而 Rust 有这么多？
> - **C 语言**：字符串统一叫 `char *`，**确实很简洁，相当于统一的抽象**——但这个统一抽象**付出了代价：丢失了很多额外的信息**。
> - **抽象是用来解决现实问题建模的工具**。Rust 把字符串**在各种场景下的使用给模型化、抽象化**了，相比 C 的 `char *` **多了建模的过程，在这个模型里多了很多额外的信息**。
> - 类比：CPU 只执行二进制序列，但仍有几百上千种语言存在——**就是因为抽象**。

> [!info] 建议复习原书图表：第 82 页 - Rust 字符串复杂性全景图 / 第 84 页 - String、&String、str、&str、&'static str 关系图
> 核心结论：**同一份字符串数据，可以同时被「所有权型变量」和「若干切片引用」从不同位置（堆 / 静态数据区）指向**；`&str` 是**胖指针（指向地址 + 长度）**，它既可以指向堆中的 `String`，也可以指向静态数据区（后者特化为 `&'static str`）。

#### 4.2 不同类型的字符串（p83）

```rust
fn main() {
 let s1: &'static str = "I am a superman."; 
 let s2: String = s1.to_string(); 
 let s3: &String = &s2;
 let s4: &str = &s2[..];
 let s5: &str = &s2[..6];
}
```

| 变量 | 类型 | 内存位置 / 含义 |
|---|---|---|
| `s1` | `&'static str` | 指向**静态数据区**中字符串字面量的**切片引用** |
| `s2` | `String` | `s1.to_string()` **把静态区的字面量拷贝了一份到堆内存**，`s2` **拥有这个堆内存字符串的所有权** |
| `s3` | `&String` | 对 `s2` 的**普通不可变引用** |
| `s4` | `&str` | 对 `s2` 的**切片引用**，取的是**全部**内容 |
| `s5` | `&str` | 对 `s2` 的**部分视图**切片引用，具体是 `"I am a"` 这一部分 |

> [!note] 核心定义（必背）
> | 类型 | 定位 |
> |---|---|
> | **`String`** | 字符串的**所有权形式**，**常常在堆中分配**，**内容大小可以动态变化** |
> | **`str`** | 字符串的**切片类型**，**通常以切片引用 `&str` 形式出现**，是字符串的**视图的借用形式** |
> | **`&String`** | 仅仅是对 `String` 类型的字符串的**普通引用** |
> | **`&'static str`** | `&str` 的**特殊形式**；`'static` 表示**这个引用可以贯穿整个程序的生命期** |

**为什么字符串字面量只能是 `&'static str`**：

1. 字符串字面量**默认存放在静态数据区**；
2. 静态数据区中的字符串**总是贯穿程序运行的整个生命期**，**直到程序结束才被释放**；
3. 因此**不需要某一个变量对其拥有所有权**，也**没有哪个变量能够拥有它的所有权**（即这个资源的分配责任）；
4. → **对于字符串字面量，我们只能拿到它的借用形式 `&'static str`**。

> [!note] `&str` 的两个关键点
> - 对 `String` 做**字符串切片操作**可得到 `&str`，它**指向由 `String` 管理的内存资源**，是**目标字符串资源的借用形式，不会再把字符串内容复制一份**。
> - `&str` **既可以引用堆中的字符串，也可以引用静态数据区中的字符串**。因为**内存本来就是一个线性空间**，一个指针（引用是指针的一种）**理论上可以指向这个线性空间中的任何地址**。

`&str` ↔ `String` 互转：

```rust
let s: String = "I am a superman.".to_string(); 
let a_slice: &str = &s[..];
let another_String: String = a_slice.to_string();
```

#### 4.3 切片（p86）

> [!note] 切片（slice）定义
> **切片是一段连续内存的一个视图（view）**，在 Rust 中由 **`[T]`** 表示（`T` 为元素类型）。这个视图可以是这块连续内存的**全部或一部分**。切片**一般通过切片的引用来访问**。

```rust
let s = String::from("abcdefg");
let s1 = &s[..];    // s1 内容是 "abcdefg"
let s2 = &s[0..4];  // s2 内容是 "abcd"
let s3 = &s[2..5];  // s3 内容是 "cde"
```

| 变量 | 内容 | 指向的堆地址 |
|---|---|---|
| `s` | `"abcdefg"`（所有权型） | 头部 |
| `s1` | `"abcdefg"`（完整视图） | **与 `s` 相同**（头部） |
| `s2` | `"abcd"` | **与 `s`、`s1` 相同**（头部），但内容不同 |
| `s3` | `"cde"`（中间片段） | **与前面的地址不同** |

**`&str` → `String` 的三种方式**：

```rust
let s: &str = "I am a superman.";
let s1: String = String::from(s);  // 使用 String 的from构造器
let s2: String = s.to_string();    // 使用 to_string() 方法
let s3: String = s.to_owned();     // 使用 to_owned() 方法
```

> [!note] `to_owned()` vs `to_string()`（作者回复读者提问）
> **`to_owned()` 更通用**，目的是「**在只能拿到引用的情况下获得所有权**（通过克隆一份资源）」；**`to_string()` 就只是转成字符串而已**。二者**用法重叠，但不完全相同**。

#### 4.4 `[u8]`、`&[u8]`、`&[u8; N]`、`Vec<u8>`（p87）

| 类型 | 含义 |
|---|---|
| `[u8]` | **字节串切片**，**大小可以动态变化** |
| `&[u8]` | 对字节串切片的**引用（切片引用）**，**与 `&str` 是类似的** |
| `&[u8; N]` | 对 `u8` 数组（**其长度为 N**）的**引用** |
| `Vec<u8>` | `u8` 类型的**动态数组**，**与 `String` 类似，是具有所有权的类型** |

```rust
let a_vec: Vec<u8> = vec![1,2,3,4,5,6,7,8];
// a_slice 是 [1,2,3,4,5]
let a_slice: &[u8] = &a_vec[0..5];   
// 用 .to_vec() 方法将切片转换成Vec
let another_vec = a_slice.to_vec();
// 或者用 .to_owned() 方法
let another_vec = a_slice.to_owned();
```

> [!note] 对偶关系（**对称性，全书通用**）
> `Vec<u8>` ↔ `&[u8]` 的关系，**完全对应** `String` ↔ `&str` 的关系。

#### 4.5 `as_str()`、`as_bytes()`、`as_slice()`（p88）

| 方法 | 定义在 | 返回 | 等价写法 |
|---|---|---|---|
| `as_str()` | `String` | **`&str`** | **`&a_string[..]`**（包含完整字符串内容的切片） |
| `as_bytes()` | `String` / `str` | **`&[u8]`** | — |
| `as_slice()` | `Vec<T>` | **`&[T]`** | **`&a_vec[..]`** |

```rust
let s = String::from("foo");
assert_eq!("foo", s.as_str());
```

```rust
let s = String::from("hello");
assert_eq!(&[104, 101, 108, 108, 111], s.as_bytes());
```

```rust
let bytes = "bors".as_bytes();
assert_eq!(b"bors", bytes);
```

```rust
let a_vec = vec![1, 2, 3, 5, 8];
assert_eq!(&[1, 2, 3, 5, 8], a_vec.as_slice());
```

- `&str` 也能转成 `&[u8]`，**用的正是同名方法 `as_bytes()`**（查标准库文档确认）。

#### 4.6 隐式引用类型转换（p89）

**严格性带来的不便（p90）**：

```rust
fn foo(s: &String) {  
}
fn main() {
 let s = String::from("I am a superman.");
 foo(&s);
 let s1 = "I am a superman.";    
 foo(s1);                        
}
```

```
error[E0308]: mismatched types
--> src/main.rs:8:7
 |
8 |   foo(s1);                        // error on this line
 |   --- ^^ expected `&String`, found `&str`
 |   |
 |   arguments to this function are incorrect
 |
 = note: expected reference `&String`
            found reference `&str`
```

**改成 `&str` 参数即可（p90）**：

```rust
fn foo(s: &str) {      // 只需要把这里的参数改为 &str 类型
}
fn main() {
 let s = String::from("I am a superman.");
 foo(&s);
 let s1 = "I am a superman.";    
 foo(s1);                        
}
```

**原理（p91）**：

```rust
let s = String::from("I am a superman.");
let s1 = &s;          // 不指定具体类型 → 只转换成 &String 类型
let s2: &str = &s;    // 指定了目标类型为 &str → 进一步转换成 &str 类型
```

- 在 Rust 中对 `String` 做引用操作时，**可以告诉编译器「我想把 `&String` 直接转换到 `&str`」——只需要在代码中明确指定目标类型**。
- 于是 `foo()` **只定义一种参数，就可以接收两种入参类型：`&String` 和 `&str`**，让调用更符合直觉。
- 底层机制是 **`Deref`**（后面的知识点，本讲跳过）。

**同样的原理作用于 `Vec<T>`**：

```rust
fn foo(s: &[u32]) {
}
fn main() {
 let v: Vec<u32> = vec![1,2,3,4,5];
 foo(&v);
 let a_slice = v.as_slice();
 foo(a_slice);
}
```

> [!warning] 术语争议（原文 vs 读者，显式标注）
> 读者 **plh** 认为本课标题「**隐式引用类型转换**」**有点歧义**：「Rust 不允许自动类型隐式转换，从这个角度来说 Rust 就属于强类型语言……如果换成 **automatic referencing and dereferencing（自动引用和解引用）**，这个说法就更严谨一点。」
> **作者回复**：「从初学者理解的角度来看，这个类型的转换确实是『自动』『隐式』完成的，**只不过这个隐式不是语言内置的，而是在标准库中通过 `Deref` trait 完成的**。……rust 中并没有禁用『隐式』这个词。」
> → 复习时记住：**这是标准库 `Deref` 实现的，不是语言内置的隐式类型转换。**

#### 4.7 字节串转换成字符串（p92）

| 函数 | 输入 → 输出 | 是否检查 | 是否 unsafe |
|---|---|---|---|
| `String::from_utf8()` | `Vec<u8>` → `String` | **检查**，返回 **`Result`**（字节序列不一定是有效的 UTF-8） | 否 |
| `String::from_utf8_unchecked()` | `Vec<u8>` → `String` | **不检查**，直接返回 `String` | **是**，一般不推荐使用 |
| `str::from_utf8()` | `&[u8]` → `&str` | **检查**，返回 **`Result`** | 否 |
| `str::from_utf8_unchecked()` | `&[u8]` → `&str` | **不检查**，直接返回 `&str` | **是**，一般不推荐使用 |

> [!note] 如何看待「返回 `Result` 很繁琐」
> 原文：「有时候会让人觉得很繁琐，但是**这种繁琐实际是客观复杂性的体现**，Rust 的严谨性要求**对这种转换不成功的情况做严肃的自定义处理**。反观其他语言，**对于这种转换不成功的情况往往用一种内置的策略做处理，而无法自定义**。」

#### 4.8 字符串切割成字符数组（p93）

```rust
fn main() {
   let s = String::from("中国你好");                                              
   let char_vec: Vec<char> = s.chars().collect();                               
   println!("{:?}", char_vec); 
   
   for ch in s.chars() {
       println!("{:?}", ch); 
   }
}
```
```
['中', '国', '你', '好']
'中'
'国'
'你'
'好'
```

- `&str` 上的 **`chars()`** 把字符串转成一个**迭代器**（**一种通用的抽象，用来按顺序安全迭代**，后面会讲）；通过它可以取出 `char`。
- **这是绕过「`String` 不能下标访问」的正确方式**（呼应 1.5.7）。

#### 4.9 其他字符串相关类型（p94）

| 类型族 | 所有权形式 | 借用形式 | 为什么存在 |
|---|---|---|---|
| 普通 | **`String`** | **`str` / `&str`** | 通用 UTF-8 字符串 |
| 路径 | **`PathBuf`** | **`Path`** | 处理**跨平台的目录分隔符**（Unix `/`、Windows `\`）以及其他信息 |
| OS 原生 | **`OsString`** | **`OsStr`** | **各操作系统平台上原生字符串定义不同** |
| C 风格 | **`CString`** | **`CStr`** | **C 语言风格字符串，以 0 字节作结束符，串中不能包含 0**；因为 **Rust 要无缝集成 C 的能力** |

> [!note] `OsStr` 存在的具体原因（必背）
> - **Unix**：原生字符串 = **任意非 0 字节序列**，通常解释为 **UTF-8**；
> - **Windows**：原生字符串 = **任意非 0 字节 16 位序列**，通常解释为 **UTF-16**；
> - **Rust 标准 `str`**：是**一个可以包含 0 这个字节的严格 UTF-8 编码序列**——与两者**都不同**。
> → 开发平台相关应用时**往往需要处理这种类型转换的细节**，于是有了 `OsStr`。

> [!note] 对偶关系一句话
> `PathBuf` : `Path` = `String` : `str`；`OsString` : `OsStr` = `String` : `str`；`CString` : `CStr` = `String` : `str`。
> 原文总结：「**其实它们只是具体场景下的字符串而已**，相对于普通的 `String` / `&str`，**只是包含了更多的特定场景的信息**。」
> 「这些平台细节的处理相当繁琐和专业，**Rust 把已处理好这些细节的类型提供给我们，我们直接使用就好了**。理解了这一点，你是否还觉得 C 语言中唯一的 `char *` 是更好的设计吗？」

#### 4.10 Parse 方法（p94）

- **`str::parse()`** 非常强大：**可以从字符串转换到任意 Rust 类型**，只要这个类型**实现了 `FromStr` 这个 trait**。
- **肯定有不成功的可能** → 返回 **`Result`**，需自行处理解析错误。
- `parse()` **相当于 Rust 语言内置的统一的解析器接口**；自己实现的类型若需与字符串互转，**实现这个接口会比较能被整个 Rust 社区接受**，这就是**地道的 Rust 风格**。
- 更复杂通用的转换 → 用**序列化 / 反序列化**方案：生态标准方案是 **`serde`**。

```rust
fn main() {
   let a = "10".parse::<u32>();
   let aa: u32 = "10".parse().unwrap(); // 这种写法也很常见
   println!("{:?}", a);
   
   let a = "10".parse::<f32>();
   println!("{:?}", a);
   
   let a = "4.2".parse::<f32>();
   println!("{:?}", a);
   
   let a = "true".parse::<bool>();
   println!("{:?}", a);
   let a = "a".parse::<char>();
   println!("{:?}", a);
   
   let a = "192.168.1.100".parse::<std::net::IpAddr>();
   println!("{:?}", a);
}
```

> [!info] 读者提问
> 「`parse` 方法执行结果是 `Ok(10)`，VSCode 提示类型是 `Result<u32, std::num::ParseIntError>`，怎么把 `u32` 的值取出来呢？」→ **作者回复：第 08 讲会讲。**

#### 4.11 小结（p95）

> [!abstract] 本讲的方法论
> Rust **把字符串按场景划分成不同的类型，每种类型都包含不同的额外信息**。通过**将研究目标（字符串）按场景类型化**，**在代码中加入更多的信息**，**给 Rust 编译器这个 AI 助手喂了更多的料**，从而让编译器**为我们做更多的校验和推导**，确保程序正确性并尽可能做性能优化。

#### 4.12 思考题（p97）

> [!question] `chars` 函数是定义在 `str` 上的，为什么 `String` 类型能直接调用 `str` 上定义的方法？实际上 `str` 上的所有方法，`String` 都能调用，请问这是为什么呢？

**答案（多位读者 + 作者认可）**：

1. `String` 是 struct 类型，**实现了 `Deref` trait，目标类型为 `str`**；
2. 调用 `chars()` 时，编译器先检查 `String` 是否实现了该方法（检查项包括 `self`、`&self`、`&mut self`）；
3. 没实现 → **编译器调用 `deref()` 解引用得到 `str`**，此时才调用 `str::chars()`。

> [!warning] 作者的纠错（易错点）
> 读者 -Hedon🍭 说「**`String` 类型实现了 `str` 类型的 trait**」→ **作者明确指出这句话不对**。
> 正确说法：**`String` 通过实现 `Deref` trait，目标为 `str`，因此可以调用 `str` 类型上定义的方法。**
> 这个机制**适用于任何类型**——「不管是 `[T]`、`Vec<T>`，甚至 `Vec<Vec<Vec<String>>>`，只要实现了 `Deref` 特性并且 `Vec` 上没有该方法，都会层层解到最后需要的类型的方法上。」

> [!note] 补充考点：`&str` 是胖指针 / 切片边界必须是字符边界
> 读者 Citroen：`&str` 是 **FatPointer**，**包括引用目标的起始地址和长度**，所以 **`str` 和 `&str` 是完全两个不同的概念**。
> 作者补充的非字符边界 panic 实例：
> ```rust
> fn main() {
>     let s = "abcdefghijk".to_string();
>     let a = &s[..5];
>     let s = "我爱中国".to_string();
>     let a = &s[..5];
> }
> ```
> ```
> thread 'main' panicked at src/main.rs:7:15:
> byte index 5 is not a char boundary; it is inside '爱' (bytes 3..6) of `我爱中国`
> ```
> → **切片下标是字节下标，必须落在字符边界上**；`'爱'` 占 **bytes 3..6**。

> [!note] 补充：两种字面量写法是一回事
> 读者问 `let a: &'static str = "hello"` 在静态区，`let b: &str = "world"` 是否在堆上？
> **作者回复：不是，第二种写法就是第一种的简写。字面量要 `to_string()` 一下才会分配到堆上。**

### 05｜复合类型（上）：结构体与面向对象特性（p103）

> [!abstract] 本讲主线
> 结构体是 **Rust 用户自定义类型的主要实现者**，是程序的**骨干**。
> 本讲两条线：**① 结构体的三种形式 + 所有权问题（部分移动）**；**② 用 `impl` 给结构体加「面向对象」能力**（方法 / `Self` / 关联函数 / `new()` / `Default`）。
> 结尾作者的判断很重要：**Rust 不是完整的 OOP 语言（缺乏继承），但 trait 能提供比 OOP 更解耦的抽象。**

> [!warning] 语料异常标注
> 本讲标题下方的作者署名在语料中为「**康杨 · Rust 语言从入门到实战**」，而其余 14 讲均为「**唐刚**」。**疑为原文或抽取时的笔误**，此处如实标注，不做修正。

#### 5.1 结构体示例（p103）

```rust
struct User {
   active: bool,
   username: String,
   email: String,
   sign_in_count: u64,
}
```

| 字段 | 类型 | 含义 |
|---|---|---|
| `active` | `bool` | 用户是否是激活状态 |
| `username` | `String` | 用户名 |
| `email` | `String` | 邮箱（原书此处写作「字段串类型」，应为「字符串类型」的笔误） |
| `sign_in_count` | `u64` | 记录登录了多少次 |

```rust
fn main() {
   let user1 = User {
       active: true,
       username: String::from("someusername123"),
       email: String::from("someone@example.com"),
       sign_in_count: 1,
   };
}
```

**结构体可以嵌套**（p104）：

```rust
struct Class {
 serial_number: u32,
 grade_number: u32,
 entry_year: String,
 members: Vec<User>,  
}
```

> [!note] 核心观点
> 结构体类型**可以不断往上一层一层地套**；实际应用中**结构体往往是一个程序的骨干，用来承载对目标问题进行建模和描述的重任**。

#### 5.2 结构体的形式（p105）

三种：**命名结构体、元组结构体、单元结构体**。

##### 5.2.1 命名结构体（p105）

**字段初始化简写**（变量名与字段名同名时可偷懒）：

```rust
fn main() {
   let active = true;
   let username = String::from("someusername123");
   let email = String::from("someone@example.com");
   let user1 = User {
       active,    // 这里本来应该是 active: active,
       username,  // 这里本来应该是 username: username,
       email,     // 这里本来应该是 email: email,
       sign_in_count: 1,
   };
}
```

**更新单个字段**：

```rust
fn main() {
   let mut user1 = User {
       active: true,
       username: String::from("someusername123"),
       email: String::from("someone@example.com"),
       sign_in_count: 1,
   };
   user1.email = String::from("anotheremail@example.com");
}
```

> [!warning] 易错点
> `user1` 前面的 **`mut` 修饰符必须加**，不加就没办法修改结构体里的字段。

**结构体更新语法 `..`**（p106）：

```rust
fn main() {
   let active = true;
   let username = String::from("someusername123");
   let email = String::from("someone@example.com");
   let user1 = User {
       active,
       username,
       email,
       sign_in_count: 1,
   };
   let user2 = User {
       email: String::from("another@example.com"),
       ..user1    // 注意这里，直接用 ..user1
   };
}
```

> [!note] 典型业务场景（原文）
> 用户信息存数据库，要更新其中一个字段：**先从 DB 取出用户信息 → 做基本校验 → 把要更新的字段替换成新内容 → 存回 DB**：
> ```rust
> // 这个示例是伪代码
> let user_id = get_id_from_request;
> let new_user_name = get_name_from_request();
> let old_user: User = get_from_db(user_id);
> let new_user: User = User {
>    username: new_user_name,
>    ..old_user    // 注意这里的写法
> }
> new_user.save()
> ```
> 特别是当结构体有**几十个字段**而我们只想更新一两个时，「**这能够让我们的代码保持干净清爽**」。

##### 5.2.2 元组结构体（p107）

```rust
struct Color(i32, i32, i32);
struct Point(i32, i32, i32);
fn main() {
   let black = Color(0, 0, 0);
   let origin = Point(0, 0, 0);
}
```

| 要点 | 说明 |
|---|---|
| 又名 | **匿名结构体**；是**元组和结构体的结合体** |
| 特征 | **有类型名，但无字段名**（字段是匿名的） |
| 何时有用 | ① **想名字是一件很头痛的事情**；② 对于 **RGB 颜色对、三维坐标**这种**各分量之间有对称性、又总是一起出现**的场景，用元组结构体**表达会更紧凑** |

> [!warning] 关键：类型名不同就是不同类型
> `Color` 和 `Point` 的元组部分完全一样，都是 `(i32, i32, i32)`，**但由于类型名不同，它们就是不同的类型** → `black` 和 `origin` 是两个完全不同的东西（前者表示黑色，后者表示原点）。

> [!info] 读者质疑 / 作者回应
> 读者「水不要鱼」认为元组结构体「似乎有些多余」，用 `struct {r g b}` 更清晰。
> **作者回复**：「有的哈，文中已说明。有可能你目前比较喜欢 `struct {x y z}` 这种形式吧。」→ **元组结构体有其适用场景（对称分量），并非多余。**

##### 5.2.3 单元结构体（p108）

```rust
struct ArticleModule;
fn main() {
   let module = ArticleModule;    // 请注意这一句，也做了实例化操作
}
```

| 要点 | 说明 |
|---|---|
| 定义 | **只有一个类型名字，没有任何字段** |
| 语法 | 定义和创建实例时，**连后面的花括号都可以省略** |
| 作用 | **相当于定义了一种类型，它的名字就是一种信息**；有类型名就可以实例化，承载很多东西 |
| 注意 | 「这种写法**非常紧凑，所以要注意分辨**，不然会疑惑：类型为什么能直接赋给一个变量」 |

#### 5.3 结构体中的所有权问题（p108）

##### 5.3.1 部分移动（Partial Move）（p108）

```rust
#[derive(Debug)]
struct User {
   active: bool,
   username: String,
   email: String,
   sign_in_count: u32,
}
fn main() {
   let active = true;
   let username = String::from("someusername123");
   let email = String::from("someone@example.com");
   let user1 = User {
       active,
       username,
       email,
       sign_in_count: 1,
   };
   
   let email = user1.email;  // 在这里发生了partially moved
   
   println!("{:?}", user1)   // 这一句无法通过编译
}
```

```
error[E0382]: borrow of partially moved value: `user1`
 --> src/main.rs:22:22
  |
20 |     let email = user1.email;
  |                 ----------- value partially moved here
21 |     
22 |     println!("{:?}", user1)
  |                      ^^^^^ value borrowed here after partial move
```

> [!abstract] 部分移动机制（必背）
> 1. `let email = user1.email;` 看起来是很普通的一行（把结构体的一个字段值赋给新变量）；
> 2. 但 **`email` 字段是 `String` 类型，是一种所有权类型** → **该字段的值被移动了**；
> 3. 移动后 **`email` 变量拥有那个值的所有权**，而 **`user1` 中的 `email` 字段被标记无法访问**；
> 4. 所以 **`println!("{:?}", user1)`（整体打印）无法通过编译**。

**只打印其它字段则可以**：

```rust
let email = user1.email;
println!("{}", user1.username);      // 分别打印另外3个字段 
println!("{}", user1.active);
println!("{}", user1.sign_in_count);
```

> [!warning] 注意
> **单独打印 `email` 字段也是不行的**（它已被移走）。这就是结构体中所有权字段被**部分移动**的情景。

##### 5.3.2 字段是引用类型（p110）

```rust
struct User {
   active: &bool,       // 这里换成了 &bool
   username: &str,      // 这里换成了 &str
   email: &str,         // 这里换成了 &str
   sign_in_count: &u32, // 这里换成了 &u32
}
```

> [!note] 重要结论
> - 全部定义**带所有权的字段**，是我们定义结构体类型的**主要方式**；赋值行为上 **`bool`/`u32` 默认复制一份新的所有权，`String` 移动之前那份所有权**。
> - 但**结构体没有理由不能支持借用类型**——上面的写法「**当然是可以的**」，只是**暂时还没办法通过编译，需要加一些额外的标注**（即 **生命周期** 标注）才能通过，**作者说明在第 20 讲展开**（本讲不展开）。
> - **方法论（极其重要）**：**几乎所有的地方，Rust 都会把问题一分为二**：
>   1. **所有权形式的表示**；
>   2. **借用形式的表示**（又可细分为**不可变借用**和**可变借用**两种）。
>
> 「**一般来说，对于业务系统我们用的几乎都是所有权形式的结构体，而这就已经够用了。对于初学者来说，切忌贪图所有语言特性，应该以实用为主。**」

#### 5.4 给结构体添加标注（p111）

```rust
#[derive(Debug)]        // 这里，在结构体上面添加了一种标注
struct User {
   active: bool,
   username: String,
   email: String,
   sign_in_count: u32,
}
```

```rust
println!("{:?}", user1);    // 注意这里的 :? 符号
```

| 概念 | 说明 |
|---|---|
| `#[derive(...)]` | Rust 中叫**属性标注**，具体是**派生宏属性** |
| 作用对象 | **作用在下面紧接着的结构体类型上**，可以为结构体**自动添加一些功能** |
| `derive(Debug)` 的效果 | 让我们在 `println!` 中用 **`{:?}`** 格式把结构体打印出来，**对调试非常方便** |
| 与 Java 对比 | 与 Java 的**标注（Annotation）语法非常像**，功能也类似（都会对原代码元素产生作用）；但 **Rust 这个特性作为一套完整的宏机制，要强大得多**，「它让 Rust 的语言表达能力又上了一个台阶」 |

#### 5.5 面向对象特性（p112）

> [!note] 定位
> **Rust 不是一门面向对象的语言**，但是**确实有部分面向对象的特性**。承载 OOP 特性的主要类型就是**结构体**。用 **`impl`** 关键字给结构体或其他类型实现方法（**关联在某个类型上的函数**）。

##### 5.5.1 方法（实例方法）（p112）

```rust
#[derive(Debug)]
struct Rectangle {
   width: u32,
   height: u32,
}
impl Rectangle {                // 就像这样去实现
   fn area(self) -> u32 {      // area就是方法，被放在impl实现体中
       self.width * self.height
   }
}
fn main() {
   let rect1 = Rectangle {
       width: 30,
       height: 50,
   };
   println!(
       "The area of the rectangle is {} square pixels.",
       rect1.area()      // 使用点号操作符调用area方法
   );
}
// 输出
The area of the rectangle is 1500 square pixels.
```

##### 5.5.2 `Self`（p113）

> [!note] 语法糖（必背）
> **`self` 的完整写法是 `self: Self`**；`Self` 是 Rust 里一个**特殊的类型名**，表示**正在被实现（`impl`）的那个类型**。

**三种参数形式**（Rust 中所有权形式和借用形式总是成对出现）：

```rust
impl Rectangle {
   fn area1(self) -> u32 {
       self.width * self.height
   }
   fn area2(&self) -> u32 {
       self.width * self.height
   }
   fn area3(&mut self) -> u32 {
       self.width * self.height
   }
}
```

**展开后**：

```rust
impl Rectangle {
   fn area1(self: Self) -> u32 {
       self.width * self.height
   }
   fn area2(self: &Self) -> u32 {
       self.width * self.height
   }
   fn area3(self: &mut Self) -> u32 {
       self.width * self.height
   }
}
```

| 形式 | 含义 |
|---|---|
| `self: Self` | 传入**实例的所有权** |
| `self: &Self` | 传入**实例的不可变引用** |
| `self: &mut Self` | 传入**实例的可变引用** |

```rust
rect1.area1();  // 传入rect1
rect1.area2();  // 传入&rect1
rect1.area3();  // 传入&mut rect1
```

> [!note] 与 C++/Java `this` 的对比
> 有 **`this` 指针的既视感**，但「在 Rust 中，**基本上一切都是显式化的**，**不存在隐藏提供一个参数给你的情况**。这样就会少很多坑」——**如果你是 JavaScript 开发者，在这一点上应该深有体会。**

**实例的引用也能直接调用方法（p115）**：

```rust
#[derive(Debug)]
struct Rectangle {
   width: u32,
   height: u32,
}
impl Rectangle {
   fn area(&self) -> u32 {
       self.width * self.height
   }
}
fn main() {
   let rect1 = Rectangle {
       width: 30,
       height: 50,
   };
   // 在这里，取了实例的引用
   let r1 = &rect1;
   let r2 = &&rect1;
   let r3 = &&&&&&&&&&&&&&&&&&&&&&rect1;  // 不管有多少层
   let r4 = &&r1;
   
   // 以下4行都能打印出正确的结果
   r1.area();
   r2.area();
   r3.area();
   r4.area();
}
```

> **Rust 会自动做正确的多级解引用操作**，不管多少层都能工作。

**对同一个类型，`impl` 可以分开写多次**（p115）：

```rust
impl Rectangle {
   fn area(&self) -> u32 {
       self.width * self.height
   }
}
impl Rectangle {
   fn can_hold(&self, other: &Rectangle) -> bool {
       self.width > other.width && self.height > other.height
   }
}
```

> 这在**组织代码**的时候比较方便。

##### 5.5.3 关联函数（静态方法）（p116）

```rust
impl Rectangle {
   fn numbers(rows: u32, cols: u32) -> u32 {
       rows * cols
   }
}
```

```rust
Rectangle::numbers(10, 10);
```

| 对比 | 实例方法 | 关联函数 |
|---|---|---|
| 第一个参数 | 是 `self` | **不是 `self`** |
| 调用方式 | 实例 + **点运算符 `.`** | **类型名 + 路径符 `::`** |
| 类比 | — | 与 **C++、Java 的静态方法**作用差不多 |

> [!note] 为什么不需要 `static` 关键字
> **靠是否有 `Self` 参数就已经能明确地区分实例方法与关联函数了**，所以不需要额外引入 `static` 修饰符。

##### 5.5.4 构造函数（p116）

**Rust 中没有专门的构造函数**，但需求不变。社区约定：

```rust
impl Rectangle {
 pub fn new(width: u32, height: u32) -> Self {
   Rectangle {
       width,
       height,
   }
 }  
}
```

```rust
let rect1 = Rectangle::new(30, 50);
```

- `new` **不是强制的**；社区很多库还会用 **`from()`、`from_xxx()`** 等名字。
- **Rust 在这块没有强制要求，多熟悉社区中的惯用法，能写出更地道的 Rust 代码。**

**带默认参数的写法（用常量模拟）**：

```rust
#[derive(Debug)]
struct Rectangle {
   width: u32,
   height: u32,
}
impl Rectangle {
 pub fn new(width: u32, height: u32) -> Self {
   Rectangle {
       width,
       height,
   }
 }  
}
const INITWIDTH: u32 = 50;
const INITHEIGHT: u32 = 30;
fn main() {
   // 创建默认初始化值的Rectangle实例
   let rect1 = Rectangle::new(INITWIDTH , INITHEIGHT);
}
```

##### 5.5.5 `Default`（p118）

```rust
#[derive(Debug, Default)]      // 这里加了一个Default派生宏
struct Rectangle {
   width: u32,
   height: u32,
}
fn main() {
   let rect1: Rectangle = Default::default();    // 使用方式1
   let rect2 = Rectangle::default();             // 使用方式2
   
   println!("{:?}", rect1);
   println!("{:?}", rect2);
}
// 打印出如下：
Rectangle { width: 0, height: 0 }
Rectangle { width: 0, height: 0 }
```

| 要点 | 说明 |
|---|---|
| 两种使用方式 | `Default::default()` / `类型名::default()` —— **实例化效果一样** |
| 为什么字段是 0 | 因为 **`u32` 类型默认值就是 0**；**对于 `u32` 这种通用类型，取 0 是最适合的值** |
| 想赋非 0 初始值 | **可以做到，但需要用到后面的知识**；目前先用约定的 **`new` 关联函数 + 参数** 来达到目的 |

#### 5.6 小结（p119）

- 结构体有**命名结构体、元组结构体、单元结构体**三种表现形式；
- **结构体中的所有权问题需要重点关注，尤其是部分移动（Partial Move）的概念**；
- 通过 **`#[derive(...)]` 派生宏标注**增强结构体能力；
- 用 **`impl`** 为结构体实现面向对象特性。

> [!warning] 核心判断（必背）
> **Rust 语言本身并不是一门完整的面向对象语言，比如它缺乏继承等机制。**
> 但是**这并不重要**——**OOP 不是编程语言的全部，Rust 语言从设计之初就没有走向 OOP 的方向。**
> 后面会看到：**Rust 利用 **trait** 等机制，能够提供比 OOP 语言更解耦的抽象、更灵活的配置。**

> [!tip] 作者建议
> 结构体是**用户自定义类型的主要实现者**，要熟练掌握。除了具体语法之外，**建议你用所有权和借用的思路去贯穿 Rust 整个知识体系。**

#### 5.7 思考题（p120）

> [!question] 可以给 `i8` 类型做 `impl` 吗？

**答案汇总（作者认可）**：

| 结论 | 说明 |
|---|---|
| **不能直接对原生类型做 `impl`** | `i8` 是 Rust 的内置类型。读者 soddygo 实践 `impl Default for i8` 失败，**错误提示大意是违反孤儿规则（Rust's orphan rules）** |
| **方案 1：newtype 模式** | 用 struct 把 `i8` 包一层，再 `impl` |
| **方案 2：用 trait** | 定义 trait 再 `impl Trait for i8`（**注意 trait 和类型至少有一个要在当前模块中**） |

```rust
// newtype，包一下i8
struct MyI8(i8);
impl MyI8{
   fn foo(&self){
       println!("foo :{}", self.0);
   }
}
fn main() {
   let a = MyI8(2i8);
   a.foo();
}
```

```rust
trait Operate {
 fn plus(self) -> Self;
}
impl Operate for i8 {
   fn plus(self) -> Self {
       self + self
   }
}
fn main() {
   let  a = 1i8;
   println!("{}",a.plus());
}
```

> [!note] 作者补充
> 「最基本的就是你这种（trait），另外就是用 newtype 方法包一下。」

### 06｜复合类型（下）：枚举与模式匹配（p125）

> [!abstract] 本讲主线
> **枚举 = 容纳「选项的可能性」的复合类型**（和类型），广泛用于**属性配置、错误处理、分支流程、类型聚合**。
> Rust 枚举超强的根源：**变体可以挂载任意类型的负载（payload）**——「**enum 就像一个筐，什么都能往里面装**」。
> 配套 **模式匹配**：`match` / `if let` / `while let` / `let` / `ref` / 函数参数里的模式。

> [!tip] 定位（小结原话）
> 实际场景中，**一般把结构体作为模型的主体承载，把枚举作为周边的辅助配置和逻辑分类**，二者经常搭配使用。

#### 6.1 枚举：强大的复合类型（p125）

```rust
enum Shape {
   Rectangle,
   Triangle,
   Circle,
}
```

- 定义：**枚举是这样一种类型，它容纳选项的可能性，每一种可能的选项都是一个变体（variant）**。用 `enum` 定义（与 Java、C++ 一样），但 **Rust 的枚举具有更强大的表达能力**。
- **与结构体的区别**：结构体实例化需要**所有字段一起起作用**；枚举实例化**只需要且只能是其中一个变体起作用**。

#### 6.2 负载（p126）

```rust
enum Shape {
   Rectangle { width: u32, height: u32},
   Triangle((u32, u32), (u32, u32), (u32, u32)),
   Circle { origin: (u32, u32), radius: u32 },
}
```

| 变体 | 挂载的负载 | 含义 |
|---|---|---|
| `Rectangle` | **结构体负载** `{width: u32, height: u32}` | 宽和高 |
| `Triangle` | **元组负载** `((u32,u32),(u32,u32),(u32,u32))` | 三个顶点 |
| `Circle` | **结构体负载** `{origin: (u32,u32), radius: u32}` | 原点 + 半径 |

也可以单独定义结构体再挂载：

```rust
struct Rectangle {
 width: u32, 
 height: u32
}
enum Shape {
 Rectangle(Rectangle),
 // ...
}
```

> [!note] 核心观点
> **所有其他类型（字符串、元组、结构体等）都可以作为 enum 的负载被挂载到其中一个变体上。**
> 「**枚举的变体能够挂载各种类型的负载，是 Rust 中的枚举超强能力的来源**」「**enum 就像一个筐，什么都能往里面装**」。

**另一个例子（p127）**：

```rust
enum WebEvent {
   PageLoad,
   PageUnload,
   KeyPress(char),
   Paste(String),
   Click { x: i64, y: i64 },
}
```

> [!question] 自测（原文留给读者的练习）
> 你能表述出 `WebEvent` 每个变体的意义，以及每个变体所挂载的负载类型吗？
> → `PageLoad` / `PageUnload`：无负载；`KeyPress(char)`：一个字符；`Paste(String)`：一个所有权字符串；`Click { x: i64, y: i64 }`：结构体负载（坐标）。

#### 6.3 枚举的实例化（p127）

```rust
let a = WebEvent::PageLoad;
let b = WebEvent::PageUnload;
let c = WebEvent::KeyPress('c');
let d = WebEvent::Paste(String::from("batman"));
let e = WebEvent::Click { x: 320, y: 240 };
```

> **枚举的实例化实际是枚举变体的实例化**。不带负载的变体 vs 带负载的变体，实例化方式不同——**带负载的要根据不同变体附带的类型做特定的实例化**。

#### 6.4 类 C 枚举（p128）

```rust
// 给枚举变体一个起始数字值 
enum Number {
   Zero = 0,
   One,
   Two,
}
// 给枚举每个变体赋予不同的值
enum Color {
   Red = 0xff0000,
   Green = 0x00ff00,
   Blue = 0x0000ff,
}
fn main() {
   // 使用 as 进行类型的转化
   println!("zero is {}", Number::Zero as i32);
   println!("one is {}", Number::One as i32);
   println!("roses are #{:06x}", Color::Red as i32);
   println!("violets are #{:06x}", Color::Blue as i32);
}
```
```
// 输出 
zero is 0
one is 1
roses are #ff0000
violets are #0000ff
```

- **可以像 C 语言那样在定义变体时指定具体的值**——在**底层系统级开发、协议栈开发、嵌入式开发**场景经常用到。
- 打印时用 **`as`** 将变体转换为具体数值类型。
- **`{:06x}`** 是格式化参数：**打印出值的 16 进制形式，占位 6 个宽度，不足的用 0 补齐**。

> [!warning] 限制：判别值只接受 `isize`
> 读者「下雨天」问为什么这样不行：
> ```rust
> enum HttpResultCode {
>    Ok = "200",
>    NotFound = "404",
>    Teapot = "418",
> }
> ```
> 报错：`|          ^^^^^ expected `isize`, found `&str``
> **作者回复：「写的只接受 isize 😢」**

#### 6.5 空枚举（p129）

```rust
enum Foo {}  
let a = Foo {}; // 错误的
// 提示
expected struct, variant or union type, found enum `Foo`
not a struct, variant or union type
```

- 形如 `enum MyEnum {};`，**与单元结构体一样，都表示一个类型，但是它不能被实例化**。
- 「目前看起来好像没什么作用，我们只需要了解这种表示形式就可以了。」

#### 6.6 impl 枚举（p129）

```rust
enum MyEnum {
   Add,
   Subtract,
}
impl MyEnum {
   fn run(&self, x: i32, y: i32) -> i32 {
       match self {                  // match 语句
           Self::Add => x + y,
           Self::Subtract => x - y,
       }
   }
}
fn main() {
   // 实例化枚举
   let add = MyEnum::Add;
   // 实例化后执行枚举的方法
   add.run(100, 200);
}
```

**但不能对枚举的变体直接 impl**：

```rust
enum Foo {
 AAA,
 BBB,
 CCC
}
impl Foo::AAA {   // 错误的
}
```

> [!note] 使用定位
> 「一般情况下，**枚举会用来做配置，并结合 `match` 语句使用来做分支管理**。如果要定义一个**新类型**，在 Rust 中**主要还是使用结构体**。」

#### 6.7 match（p130）

##### 6.7.1 match + 枚举（p131）

```rust
#[derive(Debug)]
enum Shape {
   Rectangle,
   Triangle,
   Circle,
}
fn main() {
   let shape_a = Shape::Rectangle;  // 创建实例
   match shape_a {                  // 匹配实例
       Shape::Rectangle => {
           println!("{:?}", Shape::Rectangle);  // 进了这个分支
       }
       Shape::Triangle => {
           println!("{:?}", Shape::Triangle);
       }
       Shape::Circle => {
           println!("{:?}", Shape::Circle);
       }
   }  
}
// 输出
Rectangle
```

##### 6.7.2 match 可返回值（p131）

```rust
#[derive(Debug)]
enum Shape {
   Rectangle,
   Triangle,
   Circle,
}
fn main() {
   let shape_a = Shape::Rectangle;  // 创建实例
   let ret = match shape_a {        // 匹配实例，并返回结果给ret
       Shape::Rectangle => {
           1
       }
       Shape::Triangle => {
           2
       }
       Shape::Circle => {
           3
       }
   };
   println!("{}", ret);  
}
// 输出
1
```

- **`match` 也是表达式，可以有返回值**（所以也叫 **match 表达式**）——「这是比较地道的 Rust 写法，可以让代码显得更紧凑」。
- **注意：match 表达式中各个分支返回的值的类型必须相同。**

##### 6.7.3 所有分支都必须处理（p133）

把 `Shape::Circle` 分支注释掉（p133）：

```rust
#[derive(Debug)]
enum Shape {
   Rectangle,
   Triangle,
   Circle,
}
fn main() {
   let shape_a = Shape::Rectangle;  // 创建实例
   let ret = match shape_a {        // 匹配实例
       Shape::Rectangle => {
           1
       }
       Shape::Triangle => {
           2
       }
       // Shape::Circle => {
       //     3
       // }
   };
   println!("{}", ret);  
}
```

```
error[E0004]: non-exhaustive patterns: `Shape::Circle` not covered
 --> src/main.rs:10:19
  |
10 |   let ret = match shape_a {                  // 匹配实例
  |                   ^^^^^^^ pattern `Shape::Circle` not covered
  |
note: `Shape` defined here
 --> src/main.rs:5:3
  |
2  | enum Shape {
  |      -----
...
5  |   Circle,
  |   ^^^^^^ not covered
  = note: the matched value is of type `Shape`
help: ensure that all possible cases are being handled by adding a match arm with
  |
16 ~     },
17 +     Shape::Circle => todo!()
  |
```

> [!note] 核心考点：**穷尽性检查（exhaustiveness）**
> **match 表达式里所有的分支都必须处理，不然 Rustc 小助手会拦住你，不让你通过。** 错误码 **`E0004: non-exhaustive patterns`**，并且**直接贴心地给出修改建议**（加一个 `Shape::Circle => todo!()` 分支）。
> 「**这种保姆级服务是你在 Java、C++ 等其他语言中感受不到的。**」

##### 6.7.4 `_` 占位符（p134）

```rust
#[derive(Debug)]
enum Shape {
   Rectangle,
   Triangle,
   Circle,
}
fn main() {
   let shape_a = Shape::Rectangle;  
   let ret = match shape_a {                  
       Shape::Rectangle => {
           1
       }
       _ => {
           10
       }
   };
   println!("{}", ret);  
}
```

> 「有时，你确实想测试一些东西，或者就是不想处理一些分支，**可以用 `_` 偷懒**」——相当于除 `Shape::Rectangle` 之外的分支都统一用 `_` 处理。

##### 6.7.5 更广泛的分支（p135）

```rust
fn main() {
   let number = 13;
   // 你可以试着修改上面的数字值，看看下面走哪个分支
   println!("Tell me about {}", number);
   match number {
       // 匹配单个数字
       1 => println!("One!"),
       // 匹配几个数字
       2 | 3 | 5 | 7 | 11 => println!("This is a prime"),
       // 匹配一个范围，左闭右闭区间
       13..=19 => println!("A teen"),
       // 处理剩下的情况
       _ => println!("Ain't special"),
   }
}
```

| 匹配形式 | 示例 |
|---|---|
| 匹配单个数字 | `1 => ...` |
| 匹配几个数字（或） | `2 \| 3 \| 5 \| 7 \| 11 => ...` |
| 匹配区间（**左闭右闭**） | `13..=19 => ...` |
| 兜底 | `_ => ...` |

> 「**在这点上，可比 C、C++，或者 Java 的 `switch..case` 灵活多了。**」

#### 6.8 模式匹配（p135）

> [!note] 定义
> **`match` 实际是模式匹配的入口**。模式匹配就是**按对象值的结构进行匹配，并且可以取出符合模式的值**。
> **模式匹配不限于在 `match` 中使用**——Rust 还提供了 `if let` / `while let` / `let` / 函数参数等语法设施。

##### 6.8.1 `if let`（p135）

```rust
 let shape_a = Shape::Rectangle;  
 match shape_a {                  
   Shape::Rectangle => {
     println!("1");
   }
   _ => {
     println!("10");
   }
 };
```

改写为：

```rust
 let shape_a = Shape::Rectangle;  
 if let Shape::Rectangle = shape_a {                  
   println!("1");
 } else {
   println!("10");
 }
```

> 「**当要匹配的分支只有两个，或者在这个位置只想先处理一个分支的时候，可以直接用 `if let`**」——代码量有所简化。

##### 6.8.2 `while let`（p136）

```rust
#[derive(Debug)]
enum Shape {
   Rectangle,
   Triangle,
   Circle,
}
fn main() {
   let mut shape_a = Shape::Rectangle; 
   let mut i = 0;
   while let Shape::Rectangle = shape_a {    // 注意这一句
       if i > 9 {
           println!("Greater than 9, quit!");
           shape_a = Shape::Circle;
       } else {
           println!("`i` is `{:?}`. Try again.", i);
           i += 1;
       }
   }
}
// 输出
`i` is `0`. Try again.
`i` is `1`. Try again.
...
`i` is `9`. Try again.
Greater than 9, quit!
```

> [!warning] 用 `while Shape::Rectangle == shape_a` 行不行？
> **不行**，编译报错：
> ```
> error[E0369]: binary operation `==` cannot be applied to type `Shape`
> ```
> 原因：**`Shape` 默认没有实现 `PartialEq`**。读者「一个人旅行」补充：**默认情况下 struct 不能比较，需要为 `Shape` 类型实现 `PartialEq` trait**；替代方案：① 用枚举；② 用 trait，所有类型都实现该 trait。

##### 6.8.3 `let`（p138）

```rust
#[derive(Debug)]
enum Shape {
   Rectangle {width: u32, height: u32},
   Triangle,
   Circle,
}
fn main() {
   // 创建实例
   let shape_a = Shape::Rectangle {width: 10, height: 20}; 
   // 模式匹配出负载内容
   let Shape::Rectangle {width, height} = shape_a else {
       panic!("Can't extract rectangle.");
   };
   println!("width: {}, height: {}", width, height);
}
// 输出
width: 10, height: 20
```

- **`let` 本身就支持模式匹配**（其实 `if let`、`while let` 用的就是 `let` 模式匹配的能力）。
- 上例**解开了 `shape_a` 中带的结构体负载，同时定义了 `width` 和 `height` 两个局部变量**并初始化为负载的值，这两个变量在后续代码块中可用。
- 注意 `let ... else { panic!() }` 这种 **let-else** 语法（第 12 行）。

##### 6.8.4 匹配元组（p138）

```rust
fn main() {
   let a = (1,2,'a');
   
   let (b,c,d) = a;
   
   println!("{:?}", a);
   println!("{}", b);
   println!("{}", c);
   println!("{}", d);
}
```

```rust
fn foo() -> (u32, u32, char) {
   (1,2,'a')
}
fn main() {
   let (b,c,d) = foo();
   
   println!("{}", b);
   println!("{}", c);
   println!("{}", d);
}
```

> 「这种用法叫做**元组的析构**，**常用来从函数的多个返回值里取出数据**。」

##### 6.8.5 匹配枚举（p139）

```rust
struct Rectangle {
   width: u32, 
   height: u32
}
enum Shape {
   Rectangle(Rectangle),
   Triangle((u32, u32), (u32, u32), (u32, u32)),
   Circle { origin: (u32, u32), radius: u32 },
}
fn main() {
   let a_rec = Rectangle {
       width: 10,
       height: 20,
   };
 
   // 请打开下面这一行进行实验
   //let shape_a = Shape::Rectangle(a_rec);
   // 请打开下面这一行进行实验
   //let shape_a = Shape::Triangle((0, 1), (3,4), (3, 0));
   
   let shape_a = Shape::Circle { origin: (0, 0), radius: 5 };
   
   // 这里演示了在模式匹配中将枚举的负载解出来的各种形式
   match shape_a {
       Shape::Rectangle(a_rec) => {  // 解出一个结构体
           println!("Rectangle {}, {}", a_rec.width, a_rec.height);
       }
       Shape::Triangle(x, y, z) => {  // 解出一个元组
           println!("Triangle {:?}, {:?}, {:?}", x, y, z);
       }
       Shape::Circle {origin, radius} => {  // 解出一个结构体的字段
           println!("Circle {:?}, {:?}", origin, radius);
       }
   }
}
// 输出
Circle (0, 0), 5
```

> [!note] 三种解负载形式（必背）
> | 负载形态 | 解包写法 |
> |---|---|
> | 结构体整体 `Rectangle(Rectangle)` | `Shape::Rectangle(a_rec)` |
> | 元组 `Triangle(t, t, t)` | `Shape::Triangle(x, y, z)` |
> | 结构体字段 `Circle { origin, radius }` | `Shape::Circle {origin, radius}` |
>
> 「用这种方式，我们**可以在做分支处理的时候，顺便处理携带的信息**，让代码变得**相当紧凑而有意义（高内聚）**。」

##### 6.8.6 匹配结构体（p140）

```rust
#[derive(Debug)]
struct User {
   name: String,
   age: u32,
   student: bool
}
fn main() {
   let a = User {
       name: String::from("mike"),
       age: 20,
       student: false,
   };
   let User {
       name,
       age,
       student,
   } = a;
   
   println!("{}", name);
   println!("{}", age);
   println!("{}", student);
   println!("{:?}", a);      // ← 这一句会报错
}
```

```
error[E0382]: borrow of partially moved value: `a`
 --> src/main.rs:24:22
  |
16 |         name,
  |         ---- value partially moved here
...
24 |     println!("{:?}", a);
  |                      ^ value borrowed here after partial move
  |
  = note: partial move occurs because `a.name` has type `String`, which does not
  = note: this error originates in the macro `$crate::format_args_nl` which come
help: borrow this binding in the pattern to avoid moving the value
  |
16 |         ref name,
  |         +++
```

> [!warning] 核心考点：**模式匹配会发生所有权转移**
> 模式匹配过程中新定义的 `name`、`age`、`student` 分别**得到了对应字段值的所有权**：
> - `age`（`u32`）和 `student`（`bool`）→ **复制所有权**（见第 2 讲「移动还是复制」7 种类型）；
> - `name`（`String`）→ **移动所有权** → **`a.name` 被部分移动到新变量 `name`，于是 `a.name` 无法直接使用**。
>
> 「**这个示例说明 Rust 中的模式匹配是一种释放原对象的所有权的方式。**」

##### 6.8.7 `ref` 关键字（p142）

```rust
#[derive(Debug)]
struct User {
   name: String,
   age: u32,
   student: bool
}
fn main() {
   let a = User {
       name: String::from("mike"),
       age: 20,
       student: false,
   };
   let User {
       ref name,    // 这里加了一个ref
       age,
       student,
   } = a;
   
   println!("{}", name);
   println!("{}", age);
   println!("{}", student);
   println!("{:?}", a);
}
// 输出 
mike
20
false
User { name: "mike", age: 20, student: false }
```

> [!note] `ref` 的作用（必背）
> 有些情况下**我们只是需要读取一下字段的值，不需要获得它的所有权**，这时用 **`ref`** 告诉编译器「**我现在只需要获得那个字段的引用，不要给我所有权**」——**这就是 `ref` 出现的原因：在模式匹配过程中提供一个额外的信息**。
> - 用了 `ref` 后，**新定义的 `name` 的值其实是 `&a.name`，而不是 `a.name`**；
> - Rust **不会再把所有权 move 出来**，因此**不会发生 partially moved**，原来的 `User` 实例 `a` 还有效，能被打印出来。
> - 相应地还有 **`ref mut`** 形式，用于**在模式匹配中获得目标的可变引用**：
>   ```rust
>   let User {
>      ref mut name,    // 这里加了一个ref mut
>      age,
>      student,
>   } = a;
>   ```

> [!info] 补充（作者回复读者提问）
> Q：`ref name` 是不是等于 `&name`？是不是把 `&String` 赋给了 `String`？还是 Rust 会自动用 `&String` 再创建一个 `String`？
> **A（作者）：直接给的引用出来，没有再创建一份新实例。**
>
> **溯源**：Rust 中强大的模式匹配**并不是 Rust 原创，它来自于函数式语言**（可了解 **Ocaml、Haskell 或 Scala** 中的模式匹配）。

##### 6.8.8 函数参数中的模式匹配（p143）

> 「**函数参数其实就是定义局部变量**，因此模式匹配的能力在这里也能得到体现。」

**示例 1 —— 元组参数**：

```rust
fn foo((a, b, c): (u32, u32, char)) {  // 注意这里的定义
   println!("{}", a);
   println!("{}", b);
   println!("{}", c);  
}
fn main() {
   let a = (1,2, 'a');
   foo(a); 
}
```

**示例 2 —— 结构体参数**：

```rust
#[derive(Debug)]
struct User {
   name: String,
   age: u32,
   student: bool
}
fn foo(User {        // 注意这里的定义
   name,
   age,
   student
}: User) {
   println!("{}", name);
   println!("{}", age);
   println!("{}", student);  
}
fn main() {
   let a = User {
       name: String::from("mike"),
       age: 20,
       student: false,
   };
   foo(a);
}
```

#### 6.9 小结（p145）

- **枚举**是 Rust 中的重要概念，广泛用于**属性配置、错误处理、分支流程、类型聚合**；
- **模式匹配**是 Rust 里非常有特色的语言特性：**在做分支逻辑处理时，可以通过模式匹配带上要处理的相关信息，还可以把这些信息解析出来**，让代码的**逻辑和数据内聚得更加紧密**。

#### 6.10 思考题（p146）

> [!question] `match` 表达式的各个分支中，如果有不同的返回类型的情况，应该如何处理？

**读者答案（作者认可）**：

| 读者 | 方案 |
|---|---|
| **下雨天** | 用**枚举聚合**：`enum Result<T1,T2>{ V1(T1), V2(T2) }`，各分支返回不同变体，用方再 `match` 解包 |
| **Taozi** | 「match 表达式不同的返回类型可以使用 **enum 进行聚合**」 |
| **付佳伟** | 让各个类型**实现同一个 trait**，然后用 `Box` 包裹返回值，返回类型定义为 **`Box<dyn Trait>`**（**作者回复：这个方案后面会讲到**） |

```rust
pub enum Result<T1,T2>{
   V1(T1),
   V2(T2)
}
fn get_diff_value(number:i32) -> Result<i32,i32>{
  let r = match number {
      1 => Result::V1(1),
      _ => Result::V2(2)
  };
  r
}
fn main(){
   let r  = get_diff_value(0);
   match r {
       Result::V1(x) => println!("V1={x}"),
       Result::V2(x) => println!("V2={x}")
   }
}
```

> [!note] 作者对聚合的评价
> 「**对，包，解包还是有点麻烦**」——聚合的代价是需要解聚合。

> [!info] 补充：为什么 `let obj = *self` 不合法，但 `match *self` 合法？（作者回复）
> 1. **`match` 的时候 Rust 做了自动解引用**，就是自动加了 `*self`——**这点上 Rust 就是与 C 不同，Rust 有点猜测程序员意图的味道**。类似例子：`fn foo(a: &u32, b: &u32) { if a > b { ... } }` 里也做了自动解引用。
> 2. **`match` 枚举时，这里不存在对负载的匹配捕获**，因此**不存在「再赋值」的操作**，只是比对一下 → **跟它是 Copy 的还是 Move 的就没关系了**。
> 3. `let obj = *self` 因为**做了「再赋值」的操作**，跟 Copy/Move 就有关系 → **不可 Copy 的无法移动**。
> 「**Rust 内部做了很多逻辑自洽的推理。**」

### 07｜类型与类型参数：给 Rust 小助手提供更多信息（p153）

> [!abstract] 本讲主线
> **类型 = 给二进制赋予意义**。本讲三步走：① **什么是类型/类型系统/类型化的好处**；② **类型作为一种约束**（`:` 就是约束）；③ **泛型 类型参数**（定义时 vs 使用时、turbofish、单态化、泛型约束）；最后给 **4 种类型体系建模方法**（struct/enum、newtype、洋葱结构、`type`）。

#### 7.1 类型（p153）

> [!note] 为什么需要类型
> 计算机硬件执行的代码其实是**二进制序列**。对同一个二进制值来说，**正是类型赋予了它意义**：
> **`01100001`**：如果是整数 → **97**；如果是字符 → **`'a'`**。
> 没有类型赋予额外信息，看到这串二进制编码时**不知道它代表什么**。

**《Programming with Types》（2019）的定义**：

> 类型是对数据的分类，这个分类定义了这些数据的**意义**、**被允许的值的集合**，还有**能在这些数据上执行哪些操作**。编译器或运行时会检查类型化过程，以确保**数据的完整性**，对数据**施加访问限制**，以及**把数据按程序员的意图进行解释**。

简化版：**把类型看作集合**——这个集合表达了**该类型的实例能取到的所有可能的值**。

#### 7.2 类型系统（p154）

> [!note] 定义（原书）
> 类型系统是**一套规则集**——把类型**赋予和施加**到编程语言的元素上（元素可以是**变量、函数和其他高阶结构**）。
> - 类型系统通过你在代码中**提供的标注**来给元素赋予类型，或者**根据上下文隐式地推导**某个元素的类型；
> - 类型系统**允许在类型间做各种转换，同时禁止其他的一些转换**。

| 例子 | 说明 |
|---|---|
| `let a: u32 = 10;` | 用 `: u32` 语法对变量 `a` 进行**标注** |
| `let b = a as u64;` | **`u32` 可以转换成 `u64`** |
| `let b = a as String;` | **`u32` 不能直接转换到 `String`** —— 错误的 |

```rust
fn main() {
   let a: u32 = 10;
   let b = a as String;    // 错误的
   println!("{b}");
}
```

#### 7.3 类型化的好处（p155）

> [!note] 5 大好处（必背）
> **正确性、不可变性、封装性、组合性、可读性** —— 每一个都是软件工程理论推崇的。

**Rust 的严格带来的「不适」**：

```rust
fn main() {
   let a = 1.0f32;
   let b = 10;
   
   let c = a * b;
}
```

```
error[E0277]: cannot multiply `f32` by `{integer}`
--> src/main.rs:5:15
 |
5 |     let c = a * b;
 |               ^ no implementation for `f32 * {integer}`
 |
 = help: the trait `Mul<{integer}>` is not implemented for `f32`
 = help: the following other types implement trait `Mul<Rhs>`:
           <&'a f32 as Mul<f32>>
           <&f32 as Mul<&f32>>
           <f32 as Mul<&f32>>
           <f32 as Mul>
```

**修正**：

```rust
fn main() {
   let a = 1.0f32;
   let b = 10 as f32;    // 添加了 as f32
   
   let c = a * b;
}
```

> [!abstract] Rust 的「显式化」两层意思（必背）
> 1. **不做自动隐式转换**；
> 2. **没有内置转换策略**。
>
> 好处：当别人来看你的代码时，**看到 `as f32` 这几个字符，他就明白你是在做类型转换，就会自然地警觉起来**，分析上下文、估计出结果类型。**这相当于由程序员为编译器明确地提供了一些额外的信息。**

**与 JavaScript 的内置转换策略对比**（p157）：

| 表达式 | JavaScript | Rust |
|---|---|---|
| `9 + "1"` | **`"91"`**（字符串拼接） | **不可能通过编译**，更不要说算出「神奇的结果」 |
| `91 - "1"` | **`90`**（数字）—— **策略又变了** | — |

Rust 中要写出类似意图，必须写得非常清晰：

```rust
fn main() {
   let a = 9 + '1' as u8;
   let b = 9.to_string() + "1";
}
```

> 一眼就能推断出 **`a` 为 `u8` 类型，`b` 为 `String` 类型**。
> 「这就是 Rust 的严谨，它有着严密的类型体系……**你的项目越大，使用 Rust 感觉也就越舒服**，原因之一就是严谨的类型系统在为你保驾护航。」

#### 7.4 类型作为一种约束（p158）

- 类型是变量**所有可能取得的值的集合** → **类型实际上限制或定义了变量的取值空间** → **类型对于变量来说就是一种约束**。
- **Rust 中的 `:`（冒号）在语法层面上就是约束。**

```rust
let a: u8 = 10;
let b: String = "123".to_string();
```

- `a` 被限制在 `u8` 的值空间，即 **0 到 255 这 256 个整数**里的一个，`10` 属于这个空间；
- `b` 被限制在字符串值空间内取值（**其实是无限**），这些值与 `u8`、`u32` 的值空间不同。

> [!tip] 记忆锚点
> 「**关于 `:` 作为约束的体现，我们会在后面的课程中不断看到。**」—— 后面 `T: Display`、生命周期 `'a`、trait bound 都是同一个 `:`。

#### 7.5 多种类型如何表示？（p158）

**问题**：想写一个函数，参数要同时能接受 `u8`、`u16`、`u32`、`u64`；或者一个日志函数要同时支持数字和字符串——**只靠单一类型是做不到的**。
**答案**：**类型参数**。

#### 7.6 类型参数（p159）

> [!note] 核心术语（必背）
> - 标准库里常见的 **`Vec<T>`** 带一个类型参数 `T`，可支持 `Vec<u8>`、`Vec<u32>`、`Vec<String>` 等。
> - **`T` 表示一个类型参数，在定义时还不知道它具体是什么类型，只有在使用的时候才会对它赋予一个具体的类型。**
> - **`Vec<T>` 是一个类型整体**，**单独拆开来讲 `Vec` 类型是没有意义的**。
> - `T` **其实也是信息**，提供给 Rust 编译器使用。
> - **带类型参数的类型整体（如 `Vec<T>`）就叫做泛型（generic type）。**

#### 7.7 结构体中的类型参数（p159）

```rust
struct Point<T> {
   x: T,
   y: T,
}
```

- 定义时把 `T` 放在**结构体类型名字后面**，用 `<>` 括起来：`struct Point<T>`。这里的 **`Point<T>` 整体就成为了泛型**。
- **`T` 占据了冒号后面定义类型的位置，所以说它是占位类型也没有问题。**
- **隐藏的重要细节**：`x` 和 `y` 字段的类型**都是 `T`**，意味着 **`x` 和 `y` 两个分量的类型必须一样**。

**实例化**：

```rust
struct Point<T> {
   x: T,
   y: T,
}
fn main() {
   let integer = Point { x: 5, y: 10 };     // 一个整数point
   let float = Point { x: 1.0, y: 4.0 };    // 一个浮点数point
}
```

**给 x/y 不同类型会报错**：

```rust
struct Point<T> {
   x: T,
   y: T,
}
fn main() {
   let wont_work = Point { x: 5, y: 4.0 };
}
```

```
$ cargo run
  Compiling chapter10 v0.1.0 (file:///projects/chapter10)
error[E0308]: mismatched types
--> src/main.rs:7:38
14
15
16
 |
7 |     let wont_work = Point { x: 5, y: 4.0 };
 |                                      ^^^ expected integer, found floating-poi
```

> [!note] 编译器的推导过程（理解泛型的关键）
> 编译器**对 `Point<T>` 中的 `T` 参数进行了推导**：
> 1. 首先遇到 `x` 的值 `5`，是整数 → **把 `T` 具体化成整数类型**；
> 2. 再收到 `y` 的值，发现是浮点数，**和刚才的整数类型不一致**；
> 3. 而 `Point` 定义时**要求 `x` 和 `y` 的类型相同** → **产生冲突 → 报错**。

**解决：定义多个类型参数**：

```rust
struct Point<T, U> {
   x: T,
   y: U,
}
fn main() {
   let both_integer = Point { x: 5, y: 10 };
   let both_float = Point { x: 1.0, y: 4.0 };
   let integer_and_float = Point { x: 5, y: 4.0 };
}
```

> **再次强调：`Point<T>` 和 `Point<T, U>` 都是一个类型整体，把 `Point` 这个符号本身单独拿出来是没有意义的。**

##### 7.7.1 turbofish 语法 `::<>`（p161）

```rust
struct Point<T> {
   x: T,
   y: T,
}
fn main() {
   let integer = Point::<u32> { x: 5, y: 10 };     
   let float = Point::<f32> { x: 1.0, y: 4.0 };    
}
```

```rust
struct Point<T, U> {
   x: T,
   y: U,
}
fn main() {
   let both_integer = Point::<u32, u32> { x: 5, y: 10 };
   let both_float = Point::<f32, f32> { x: 1.0, y: 4.0 };
   let integer_and_float = Point::<u32, f32> { x: 5, y: 4.0 };
}
```

> [!warning] 语法区别（必背）
> | 场景 | 语法 |
> |---|---|
> | **定义**类型参数 | `<>`（如 `struct Point<T>`） |
> | **使用**时提供类型参数信息 | **`::<>`（turbofish）** |
>
> 「**Rust 把定义和使用两个地方通过语法明确地区分开了，而有的语言并没有区分这两个地方。**」

##### 7.7.2 编译期单态化（p162）

> [!abstract] 类型参数的两个过程（必背）
> 1. **定义时**；
> 2. **使用时** —— **仍然是在编译期进行分析**：分析你在代码的某个地方用到了这个带类型参数的类型，然后**把这个参数具体化，从而形成一个最终的类型版本**。

- `Point<T>` 的具化类型可能是 **`Point<u32>`、`Point<f32>`** 等；
- `Point<T, U>` 的具化类型可能是 **`Point<u32, u32>`、`Point<u32, f32>`、`Point<f32, u32>`、`Point<f32, f32>`** 等；
- **到底有多少种具化版本，是看你在后面代码使用时会用到多少种不同的具体类型。这个数目是由编译器自动帮我们计算展开的。**

> [!note] 单态化（monomorphization）
> **这种在编译期间完成的类型展开成具体版本的过程，被叫做编译期单态化。**
> **单态化的意思就是把处于混沌未知的状态具体化到一个单一的状态。**

#### 7.8 在泛型上做 impl（p163）

```rust
struct Point<T> {
   x: T,
   y: T,
}
impl<T> Point<T> {        // 注意这一行
   fn play(n: T) {}      // 注意这一行
}
```

- 对 `Point<T>` 做 impl 时，**需要在 `impl` 后面加一个 `<T>`**，表示**在 impl 的 block 中定义类型参数 `T`**，供 impl block 中的元素使用（包括 `impl<T> Point<T>` 里 `Point<T>` 中的 `T`，以及**整个 impl 花括号 body 中的代码**，如 `play()` 函数的参数）。

> [!warning] 关键细节（必背）
> | 位置 | 含义 |
> |---|---|
> | `struct Point<T>` 里 `Point<T>` 中的 `T` | **定义**类型参数 T |
> | `impl<T> Point<T>` 中 `Point<T>` 里的 `T` | **使用**类型参数 T（这个 T 是在 `impl` 后面那个尖括号中定义的） |

**对具化类型继续 impl 也是可以的**：

```rust
struct Point<T> {
   x: T,
   y: T,
}
impl<T> Point<T> {
   fn play(n: T) {}
}
impl Point<u32> {      // 这里，对具化类型 Point<u32> 继续做 impl
   fn doit() {}
}
```

#### 7.9 枚举中的类型参数（p164）

```rust
enum Option<T> {
   Some(T),
   None,
}
```

```rust
enum Result<T, E> {
   Ok(T),
   Err(E),
}
```

- **枚举的变体可以挂载任意其他类型作为负载，因此每个负载的位置都可以出现类型参数。**
- **`Option<T>` 用来表示有或无**；**`Result<T, E>` 用来表示结果，正确或错误**——`Ok` 变体带类型参数 `T`，`Err` 变体带类型参数 `E`。

```rust
struct Point<T> {
   x: T,
   y: T,
}
enum Aaa<T, U> {
   V1(Point<T>),
   V2(Vec<U>),
}
```

> `Aaa<T, U>` 的变体 `V1` 带了 `Point<T>` 的负载，变体 `V2` 带了 `Vec<U>` 的负载。由于出现两个类型参数 `T` 和 `U`，所以需要在 `Aaa` 后面的尖括号里定义这两个类型参数。
> **类型参数也是一种复用代码的方式，可以让写出的代码更紧凑。**

#### 7.10 函数中的类型参数（p165）

**没有类型参数时的臃肿写法**：

```rust
struct PointU32 {
   x: u32,
   y: u32,
}
struct PointF32 {
   x: f32,
   y: f32,
}
fn print_u32(p: PointU32) {
   println!("Point {}, {}", p.x, p.y);
}
fn print_f32(p: PointF32) {
   println!("Point {}, {}", p.x, p.y);
}
fn main() {
   let p = PointU32 {x: 10, y: 20};
   print_u32(p);
   let p = PointF32 {x: 10.2, y: 20.4};
   print_f32(p);
}
```

**用类型参数优化后**：

```rust
struct Point<T> {
   x: T,
   y: T,
}
fn print<T: std::fmt::Display>(p: Point<T>) {
   println!("Point {}, {}", p.x, p.y);
}
fn main() {
   let p = Point {x: 10, y: 20};
   print(p);
   let p = Point {x: 10.2, y: 20.4};
   print(p);
}
```

> [!note] 泛型约束（本讲先了解，后面详述）
> **`fn print<T: std::fmt::Display>(p: Point<T>)`** 中，`T: std::fmt::Display` 的意思是**要求 `T` 满足某些条件/约束**，具体来说就是 **`T` 要满足可以被打印的条件**——因为这个函数的目的是把 `x`、`y` 打印出来，**它确实要能被打印才行**。

> [!tip] 关键认知
> 「清爽只是我们看到的样子。**在编译的时候，Rust 编译器会帮助我们把这种泛型代码展开成前面那个示例的样子。这种脏活累活，Rust 编译器帮我们完成了。**」→ 即**单态化的代价是代码膨胀**，但换来了**零运行时开销**。

#### 7.11 方法中的类型参数（p167）

```rust
struct Point<T> {
   x: T,
   y: T,
}
impl<T> Point<T> {          // 在impl后定义impl block中要用到的类型参数
   fn x(&self) -> &T {     // 这里，在方法的返回值上使用了这个类型参数
       &self.x
   }
}
fn main() {
   let p = Point { x: 5, y: 10 };
   println!("p.x = {}", p.x());
}
// 输出 
p.x = 5
```

**方法中的类型参数和结构体中的类型参数可以不同（p168）**：

```rust
struct Point<X1, Y1> {
   x: X1,
   y: Y1,
}
// 这里定义了impl block中可以使用的类型参数X3, Y3，
impl<X3, Y3> Point<X3, Y3> {
   // 这里单独为mixup方法定义了两个新的类型参数 X2, Y2
   // 于是在mixup方法中，可以使用4个类型参数：X3, Y3, X2, Y2
   fn mixup<X2, Y2>(self, other: Point<X2, Y2>) -> Point<X3, Y2> {
       Point {
           x: self.x,
           y: other.y,
       }
   }
}
fn main() {
   let p1 = Point { x: 5, y: 10.4 };
   let p2 = Point { x: "Hello", y: 'c' };
   let p3 = p1.mixup(p2);
   println!("p3.x = {}, p3.y = {}", p3.x, p3.y);
}
// 输出 
p3.x = 5, p3.y = c
```

> 在 `Point<X3, Y3>` 的方法 `mixup()` 上**新定义了两个类型参数 `X2`、`Y2`**，于是 `mixup()` 中**可以同时使用 4 个类型参数：`X2`、`Y2`、`X3`、`Y3`**。「这种复杂情况，现在的你只需要了解就可以了。」

#### 7.12 类型体系构建方法（p169）

> [!note] 定义
> **类型体系构建**指的是**如何从最底层的小砖块开始，通过封装、组合、集成，最后修建成一座类型上的摩天大楼**。Rust 里有**四大基础设施**参与搭建：**struct、enum、newtype、type（+ 洋葱结构）**。

##### 7.12.1 struct 和 enum（p169）

| | struct | enum |
|---|---|---|
| 作用 | **把简单类型组合起来的主要结构** | 元素间**在一个时刻只有一种元素起作用**的结构 |
| 字段 | 可以是基础类型，**也可以是其他结构体或枚举等复合类型**，一层一层往上套 | 变体可挂载任意负载 |
| 语义 | **元素间同时起作用的结构**（AND） | **特别适合做配置和类型聚合** |

**综合示例：对某学校的数学课程建模（p169）**：

```rust
// 你可以试着编译这段代码
struct Point(u32, u32);  // 定义点
struct Rectangle {  // 长方形由两个点决定
 p1: Point,
 p2: Point,
}
struct Triangle(Point, Point, Point);  // 三角形由三个点组成
struct Circle(Point, u32);  // 圆由点和半径组成
enum Shape {   // 由枚举把长方形，三角形和圆形聚合在一起
 Rectangle(Rectangle),
 Triangle(Triangle),
 Circle(Circle),
}
struct Axes;   // 定义坐标
struct Geometry {    // 几何学由形状和坐标组成
 shape: Shape,
 axes: Axes,
}
struct Algebra;      // 定义代数
enum Level {         // 定义学校的级别
 Elementary,        // 小学
 Secondary,         // 初中
 High,              // 高中
}
enum Course {          // 数学要学习几何和代数，由枚举来聚合
 Geometry(Geometry),
 Algebra(Algebra),
}
struct MathLesson {      // 定义数学课程，包括数学的科目和级别
 math: Course,
 level: Level,
}
```

> 「请根据注释认真体会其中类型的层级结构。你甚至可以试着去编译一下上述代码……**偷偷告诉你答案：是可以通过的！**」

##### 7.12.2 newtype（p171）

```rust
struct List(Vec<u8>);
```

- 用**单元素的元组结构体**做封装，**实际就是 `Vec<u8>` 类型的一个新封装，相当于给里面原来那种类型取了一个新名字，同时也把原类型的属性和方法等屏蔽起来了**。
- 「这种模式非常常见，于是业界给它取了个名字，叫做 **newtype 模式**，意思是**用新的类型名字替换里面原来那个类型名字**。」
- 也可以没有具化类型参数：`struct List<T>(Vec<T>);`

##### 7.12.3 洋葱结构（p171）

```rust
// 你可以试着编译这段代码
use std::collections::HashMap;
type AAA = HashMap<String, Vec<u8>>;
type BBB = Vec<AAA>;
type CCC = HashMap<String, BBB>;
type DDD = Vec<CCC>;
type EEE = HashMap<String, DDD>;
```

`EEE` 展开就是：

```rust
HashMap<String, Vec<HashMap<String, Vec<HashMap<String, Vec<u8>>>>>>;
```

> 「可以看到，**尖括号的层数很多，像洋葱一样一层一层的，因此叫洋葱类型结构**。只要你开心，你可以把这个层次无限扩展下去。」

**结合 newtype 和 struct 的更复杂示例（p172）**：

```rust
use std::collections::HashMap;
struct AAA(Vec<u8>);
struct BBB {
 hashmap: HashMap<String, AAA>
}
struct CCC(BBB);
type DDD = Vec<CCC>;
type EEE = HashMap<String, Vec<DDD>>;
```
```
最后，EEE展开就类似下面这样（仅示意，无法编译通过）
HashMap<String, Vec<Vec<CCC(BBB {hashmap: HashMap<String, AAA<Vec<u8>>>})>>>
```

##### 7.12.4 `type` 关键字（p172）

| 用途 | 说明 |
|---|---|
| **重命名** | 在洋葱结构表示太长之后，**把一大串类型的表达简化成一个简短的名字**，使**类型大厦的构建过程变得清晰可控** |
| **处理泛型** | 因为最里面那个是类型 `Vec<T>`，**`T` 类型参数还在**，所以重命名时**需要把这个 `T` 参数带上**，于是变成 `MyType<T>` |

```rust
type MyType<T> = HashMap<String, Vec<HashMap<String, Vec<HashMap<String, Vec<T>>>
```

> [!note] 标准库最佳示例（必背）
> ```rust
> pub type Result<T> = Result<T, Error>;
> ```
> 在 **`std::io`** 模块里，取了一个**与 `std::result::Result<T, E>` 同名的 `Result` 类型**，把 `std::result::Result<T, E>` 定义简化了：**具化其 `Error` 类型为 `std::io::Error`，同时仍保留第一个类型参数 `T`**，于是得到了 **`Result<T>`**。
> 参考资料：
> - `https://doc.rust-lang.org/std/result/enum.Result.html`
> - `https://doc.rust-lang.org/std/io/type.Result.html`
> - `https://doc.rust-lang.org/std/io/struct.Error.html`

#### 7.13 小结（p174）

- **现代编程语言的趋势是越来越强调类型化**（如 TypeScript、Rust）。**一个成熟的类型系统对于编写健壮的程序来说至关重要。**
- **类型可以看作是对变量取值空间的一种约束。**
- Rust 有很多对多种类型做统一处理的需求 → 引入**类型参数和泛型**，「**它们实际是在类型化道路上的必然选择**」。
- 「你要先克服对这种参数化设计的畏惧感，只要花一些时间熟悉这节课我们提到的那些形式，这些概念就不难掌握。」

#### 7.14 思考题（p175）

> [!question] 如果你给某个泛型实现了一个方法，那么，还能为它的一个具化类型再实现同样的方法吗？

**答案（读者 + 作者认可）**：

| 情况 | 能否再为具化类型实现同名方法 | 原因 |
|---|---|---|
| **`impl<T>` 中 `T` 没有任何约束** | **不能** | `T` 可以代表 `String`，调用时出现**歧义** → 编译器报错 **`error[E0592]: duplicate definitions with name ...`** |
| **`impl<T: Display>` 中 `T` 有约束** | **可以**（为**不符合该约束**的类型实现） | 此时 `T` 代表不了那些类型，不会出现歧义 |

**报错实例（读者 Geek_de05b4）**：

```rust
impl<T: std::ops::Add<Output = T>> Bar<T> {
   fn plus(self, other: Bar<T>) -> T {
       self.value + other.value
   }
}
impl Bar<u32> {
   fn plus(&self, other: &Bar<u32>) -> u32 {
       self.value + other.value
   }
}
//Output:
error[E0592]: duplicate definitions with name `plus`
 --> src/main.rs:64:5
  |
64 |     fn plus(self, other: Bar<T>) -> T {
  |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ duplicate definitions for `plus`
...
70 |     fn plus(&self, other: &Bar<u32>) -> u32 {
  |     --------------------------------------- other definition for `plus`
```

**「有约束时可以」的实例（读者 -Hedon🍭，作者赞「很棒」）**：

```rust
struct Point<T> {
   x: T,
   y: T,
}
struct NotDisplay {
   a: u32,
}
impl<T: std::fmt::Display> Point<T> {
   fn print(&self) {
       println!("Point: {}, {}", self.x, self.y);
   }
}
impl Point<NotDisplay> {
   fn print(&self) {
       println!("not display");
   }
}
```

> [!note] 通用解法（读者「一个人旅行」，作者认可）
> 如果想为具化类型再实现同样的方法 → **定义一个 trait，用具化类型实现这个 trait**，来达到目的。也可通过 **trait 特化**（读者 Noah●^●，作者回复「对的」）。

### 08｜`Option<T>` 与 `Result<T, E>`、迭代器（p180）

> [!abstract] 本讲主线
> **错误处理 与「无值」的类型化**：`Option<T>` / `Result<T, E>` 本质是**带类型参数的枚举**。
> 关键心法：**不要总是解包**——「如果我们总是先用 `Option<T>` 或 `Result<T, E>` 把值包裹起来，用的时候再手动解包，那其实说明**没有真正抓住它们的设计要义**」。
> 后半讲：**迭代器 = 所有权三态的又一次体现**（`iter()` / `iter_mut()` / `into_iter()`），并揭开 **`for` 语句的真面目**。

> [!note] 语言趋势
> `Option<T>` / `Result<T, E>` **并不是 Rust 独创**：在 Rust 之前，**OCaml、Haskell、Scala** 已使用很久；新兴的 **Kotlin、Swift** 也引入了；**C++17 之后也引入了**。→ 「**使用 `Option<T>` 和 `Result<T, E>` 逐渐成了编程语言圈子的一种新共识**。」

#### 8.1 `Option<T>` 与 `Result<T, E>`（p181）

> 到现在才正式介绍，**就是因为它们实际是带类型参数的枚举类型**。

##### 8.1.1 `Option<T>` 的定义（p181）

```rust
pub enum Option<T> {
   None,
   Some(T),
}
```

```rust
let s = String::from("");
let a: Option<String> = Some(s);
```

- 两个变体：**不带负载的 `None`** 和 **带一个类型参数作为负载的 `Some`**。
- `Option<T>` 的实例在 `Some` 和 `None` 中取值，**表示这个实例有取空值的可能**。
- **「可以把 `Option<T>` 理解为把空值单独提出来了一个维度」**——在没有 `Option<T>` 的语言中，空值是**分散在其他类型中的**：空字符串、空数组、数字 0、NULL 指针……有的语言还区分**空值和未定义的值**（`nil`、`undefined`）。

> [!abstract] Rust 做的两件事（必背）
> 1. **Rust 中所有的变量定义后使用前都必须初始化** → **不存在未定义值**这个情况；
> 2. **Rust 把空值单独提出来统一定义成 `Option<T>::None`**，并在**标准库层面就做好了规范**，上层应用设计时也应遵循这个规范。
>
> 示例里变量 `a` 是携带**空字符串**的 `Option<String>` 类型：**空字符串 `""` 的「空」与 `None` 所表示的「无」表达了不同的意义。**

> [!info] Tony Hoare 的「十亿美元错误」
> Tony Hoare 在 1965 年发明的**空引用（Null references）**被他本人称为「**十亿美元的错误**」：
> 「我把它叫做我的十亿美元错误。那个时候，我正在为一个面向对象语言中的引用设计第一个全面的类型系统。我的目标是让编译器自动施加检查，来确保对引用的所有使用都是绝对安全的。但是我当时无法抵抗空引用的诱惑，**就是因为它非常容易实现**。这导致了难以计数的错误、漏洞和系统崩溃，在后续 **40 年**里这可能已经导致了十亿美元的痛苦和破坏。」
> **Rust 通过所有权并借用检查器、`Option<T>`、`Result<T, E>` 等一整套机制全面解决了 Hoare 想解决的问题。**

##### 8.1.2 `Result<T, E>` 的定义（p182）

```rust
pub enum Result<T, E> {
   Ok(T),
   Err(E),
}
```

- 两个变体**各自带一个类型参数作为负载**：**`Ok(T)` 表示结果正确，`Err(E)` 表示结果有错误**。

**与其他语言的错误返回约定对比**：

| 语言 | 约定 | 问题 |
|---|---|---|
| **C / C++ / Java** | 有时用**返回 0** 表示执行正确，**有时又不是** | 需要**根据代码所在的上下文环境**来判断返回什么值代表正确/错误 |
| **Go** | 强制约定返回两个值：`ret, err := function()`；正确时 `err` 为 `nil` | 已经**朝着把错误信息和正常返回值类型剥离开来走出了一步**，但产生了经典的**满屏 `if err != nil` 代码**（成了 Go 语言圈的一个梗） |
| **Rust** | 用 `Result<T, E>` | ① **Rust 不存在单独的 `nil` 这种空值**；② **直接用带类型参数的枚举就可以达到这个目的** |

```rust
ret, err := function()
if err != nil {
```

```rust
let r: Result<String, String> = function();
```

> [!note] 为什么 `Result<T, E>` 更优
> - **一个枚举实例在一个时刻只能是某一个变体** → 一个函数的返回值，**不论正确还是错误，都能用 `Result<T, E>` 类型统一表达，这样会显得更紧凑**；
> - 同时因为 **`Result<T, E>` 是一种类型**，**我们可以在它之上添加很多操作**（`map` / `and_then` / `map_err` …），用起来很方便。
> - 示例中 `Result<String, String>`：**正确时返回 `String`，错误时错误类型也是 `String`**——**「这两个类型参数可以被任意类型代入」**。
> - `Result<T, E>` 用来支撑 Rust 的错误处理机制，**会在第 18 讲详细讲述**。

##### 8.1.3 解包（p183）

> **问题**：`Option<u32>::Some(10)` 和 `10u32` **已经不是同一种类型**了，**我们真正想要的值被「包裹」在了另外一种类型里面**（这种包裹是通过枚举变体实现的）。

**四种解包方法**：

| 方法 | 作用 | 备注 |
|---|---|---|
| `expect(msg)` | 解包，失败时 panic 并**带上自定义消息** | — |
| `unwrap()` | 解包，失败时 panic | — |
| `unwrap_or(default)` | 解包，失败时返回**提供的默认值** | — |
| `unwrap_or_default()` | 解包，失败时返回**该类型的默认值**（`Default`） | — |

```rust
// Option
let x = Some("value");
assert_eq!(x.expect("fruits are healthy"), "value");
// Result
let path = std::env::var("IMPORTANT_PATH")
   .expect("env variable `IMPORTANT_PATH` should be set by `wrapper_script.sh`")
```

```rust
// Option
let x = Some("air");
assert_eq!(x.unwrap(), "air");
// Result
let x: Result<u32, &str> = Ok(2);
assert_eq!(x.unwrap(), 2);
```

```rust
// Option
assert_eq!(Some("car").unwrap_or("bike"), "car");
assert_eq!(None.unwrap_or("bike"), "bike");
// Result
let default = 2;
let x: Result<u32, &str> = Ok(9);
assert_eq!(x.unwrap_or(default), 9);
let x: Result<u32, &str> = Err("error");
assert_eq!(x.unwrap_or(default), default);
```

```rust
// Option
let x: Option<u32> = None;
let y: Option<u32> = Some(12);
assert_eq!(x.unwrap_or_default(), 0);
assert_eq!(y.unwrap_or_default(), 12);
// Result
let good_year_from_input = "1909";
let bad_year_from_input = "190blarg";
let good_year = good_year_from_input.parse().unwrap_or_default();
let bad_year = bad_year_from_input.parse().unwrap_or_default();
assert_eq!(1909, good_year);
assert_eq!(0, bad_year);
```

> [!warning] 核心观点（必背）
> 「可以看到，**解包操作挺费劲的**。如果我们总是先用 `Option<T>` 或 `Result<T, E>` 把值包裹起来，用的时候再手动解包，那其实说明**没有真正抓住 `Option<T>` 和 `Result<T, E>` 的设计要义**。在 Rust 中，**很多时候我们不需要解包也能操作里面的值**。」

#### 8.2 不解包的情况下如何操作？（p186）

##### 8.2.1 `Option<T>` 上的常用方法（p186）

| 方法 | 作用 |
|---|---|
| **`map(f)`** | `Some` 时，用 `f` **把里面的类型转换成另一种类型**；`None` 时**保持 `None` 不变**。**`map()` 会消耗原类型，也就是获取所有权。** |
| **`cloned()`** | 通过克隆里面的内容，把 **`Option<&T>` 转换成 `Option<T>`** |
| **`is_some()`** | 是 `Some` 返回 `true` |
| **`is_none()`** | 是 `None` 返回 `true` |
| **`as_ref()`** | 把 `Option<T>` / `&Option<T>` 转换成 **`Option<&T>`**；**原来那个 `Option<T>` 实例保持不变** |
| **`as_mut()`** | 把 `Option<T>` / `&mut Option<T>` 转换成 **`Option<&mut T>`** |
| **`take()`** | **把值拿出去，在原地留下一个 `None`**；「相当于把值拿出来用，但是却没有消解原来那个 Option」，**非常有用** |
| **`replace(v)`** | **在原地替换新值，同时把原来那个值抛出来** |
| **`and_then(f)`** | `None` → 返回 `None`；`Some` → 把 `f` 应用到被包裹的内容上并返回运算后的结果 |

```rust
let maybe_some_string = Some(String::from("Hello, World!"));
let maybe_some_len = maybe_some_string.map(|s| s.len());
assert_eq!(maybe_some_len, Some(13));
let x: Option<&str> = None;
assert_eq!(x.map(|s| s.len()), None);
```

```rust
let x = 12;
let opt_x = Some(&x);
assert_eq!(opt_x, Some(&12));
let cloned = opt_x.cloned();
assert_eq!(cloned, Some(12));
```

```rust
let x: Option<u32> = Some(2);
assert_eq!(x.is_some(), true);
let x: Option<u32> = None;
assert_eq!(x.is_some(), false);
```

```rust
let x: Option<u32> = Some(2);
assert_eq!(x.is_none(), false);
let x: Option<u32> = None;
assert_eq!(x.is_none(), true);
```

```rust
let text: Option<String> = Some("Hello, world!".to_string());
let text_length: Option<usize> = text.as_ref().map(|s| s.len());
println!("still can print text: {text:?}");
```

```rust
let mut x = Some(2);
match x.as_mut() {
Some(v) => *v = 42,
None => {},
}
assert_eq!(x, Some(42));
```

```rust
let mut x = Some(2);
let y = x.take();
assert_eq!(x, None);
assert_eq!(y, Some(2));
let mut x: Option<u32> = None;
let y = x.take();
assert_eq!(x, None);
assert_eq!(y, None);
```

```rust
let mut x = Some(2);
let old = x.replace(5);
assert_eq!(x, Some(5));
assert_eq!(old, Some(2));
let mut x = None;
let old = x.replace(3);
assert_eq!(x, Some(3));
assert_eq!(old, None);
```

```rust
fn sq_then_to_string(x: u32) -> Option<String> {
x.checked_mul(x).map(|sq| sq.to_string())
}
assert_eq!(Some(2).and_then(sq_then_to_string), Some(4.to_string()));
assert_eq!(Some(1_000_000).and_then(sq_then_to_string), None); // overflowed!
assert_eq!(None.and_then(sq_then_to_string), None);
```

##### 8.2.2 `Result<T, E>` 上的常用方法（p189）

| 方法 | 作用 |
|---|---|
| **`map(f)`** | `Ok` 时**把 `Ok` 里的类型通过 `f` 运算并可转换成另外一种类型**；`Err` 时**原样返回 `Err` 及其负载** |
| **`is_ok()`** | 是 `Ok` 返回 `true` |
| **`is_err()`** | 是 `Err` 返回 `true` |
| **`as_ref()`** | 从 `Result<T, E>` 到 **`Result<&T, &E>`**；**原实例保持不变** |
| **`as_mut()`** | 从 `Result<T, E>` 到 **`Result<&mut T, &mut E>`**；**原实例保持不变** |
| **`and_then(f)`** | `Ok` 时把 `f` 应用到 `Ok` 携带的内容上并返回一个新的 `Result`；`Err` 时**直接传递返回这个 `Err` 及其负载**。**常常用于一路链式操作**（前提是每一步都返回 `Result`） |
| **`map_err(f)`** | `Ok` 时**原样返回**；`Err` 时**对 `Err` 的负载做运算及类型转换**。**常用于转换 `Err` 负载的类型，在错误处理流程中大量使用** |

```rust
let line = "1\n2\n3\n4\n";
for num in line.lines() {
match num.parse::<i32>().map(|i| i * 2) {
Ok(n) => println!("{n}"),
Err(..) => {}
}
}
```

```rust
let x: Result<i32, &str> = Ok(-3);
assert_eq!(x.is_ok(), true);
let x: Result<i32, &str> = Err("Some error message");
assert_eq!(x.is_ok(), false);
```

```rust
let x: Result<i32, &str> = Ok(-3);
assert_eq!(x.is_err(), false);
let x: Result<i32, &str> = Err("Some error message");
assert_eq!(x.is_err(), true);
```

```rust
let x: Result<u32, &str> = Ok(2);
assert_eq!(x.as_ref(), Ok(&2));
let x: Result<u32, &str> = Err("Error");
assert_eq!(x.as_ref(), Err(&"Error"));
```

```rust
fn mutate(r: &mut Result<i32, i32>) {
match r.as_mut() {
Ok(v) => *v = 42,
Err(e) => *e = 0,
}
}
let mut x: Result<i32, i32> = Ok(2);
mutate(&mut x);
assert_eq!(x.unwrap(), 42);
let mut x: Result<i32, i32> = Err(13);
mutate(&mut x);
assert_eq!(x.unwrap_err(), 0);
```

```rust
fn sq_then_to_string(x: u32) -> Result<String, &'static str> {
x.checked_mul(x).map(|sq| sq.to_string()).ok_or("overflowed")
}
assert_eq!(Ok(2).and_then(sq_then_to_string), Ok(4.to_string()));
assert_eq!(Ok(1_000_000).and_then(sq_then_to_string), Err("overflowed"));
assert_eq!(Err("not a number").and_then(sq_then_to_string), Err("not a number"));
```

```rust
fn stringify(x: u32) -> String { format!("error code: {x}") }
let x: Result<u32, u32> = Ok(2);
assert_eq!(x.map_err(stringify), Ok(2));
let x: Result<u32, u32> = Err(13);
assert_eq!(x.map_err(stringify), Err("error code: 13".to_string()));
```

##### 8.2.3 `Option<T>` 与 `Result<T, E>` 的相互转换（p191）

> [!note] 核心要点
> **`Result<T, E>` 比 `Option<T>` 多一个类型参数，所以它带的信息比 `Option<T>` 多一份**，因此转换时**核心就是要注意信息的添加与抛弃**。

| 方向 | 方法 | 行为 |
|---|---|---|
| `Option<T>` → `Result<T, E>` | **`ok_or(err)`** | `Some` → 内容重新包进 `Ok()`；`None` → **使用 `ok_or()` 里提供的参数作为 `Err` 的内容** |
| `Result<T, E>` → `Option<T>` | **`ok()`** | `Ok` → 内容重新包进 `Some`；`Err` → **换成 `None`，丢弃 `Err` 里的内容**，**原实例被消费** |
| `Result<T, E>` → `Option<T>` | **`err()`** | `Ok` → **换成 `None`，丢弃 `Ok` 里的内容**；`Err` → 内容重新包进 `Some`，**原实例被消费** |

```rust
let x = Some("foo");
assert_eq!(x.ok_or(0), Ok("foo"));
let x: Option<&str> = None;
assert_eq!(x.ok_or(0), Err(0));
```

```rust
let x: Result<u32, &str> = Ok(2);
assert_eq!(x.ok(), Some(2));
let x: Result<u32, &str> = Err("Nothing here");
assert_eq!(x.ok(), None);
```

```rust
let x: Result<u32, &str> = Ok(2);
assert_eq!(x.err(), None);
let x: Result<u32, &str> = Err("Nothing here");
assert_eq!(x.err(), Some("Nothing here"));
```

#### 8.3 迭代器（p193）

> [!note] 定义与三大好处
> **迭代器就是对一个集合类型进行遍历**（如对 `Vec<T>`、`HashMap<K, V>`）。好处：
> 1. **按需使用，不需要把目标集合一次性全部加载到内存**，使用一点加载一点；
> 2. **惰性计算**，可以用来**表达无限区间**（如第 1 讲的 range，可以表达 **1 到无限**这个集合——**这种在其他有些语言中很难表达**）；
> 3. **可以安全地访问边界**，**不需要使用有访问风险的下标操作符**。

##### 8.3.1 `next()` 方法（p193）

- 迭代器上有一个标准方法 **`next()`**，**返回 `Option<Item>`**（`Item` 是组成迭代器的元素）。
- 字面意思：**迭代出下一个元素**；**集合被迭代完成后，最后一次执行会返回 `None`**。

```rust
fn main() {
   let a: Vec<u32> = vec![1, 2, 3, 4, 5];
   let mut an_iter = a.into_iter();    // 将Vec<u32>转换为迭代器
   
   while let Some(i) = an_iter.next() {  // 调用 .next() 方法
       println!("{i}");
   }
}
// 输出
1
2
3
4
5
```

> [!info] 读者补充（作者认可「可以的」）
> ```rust
> loop {
>     match an_iter.next() {
>         Some(i) => println!("{i}"),
>         None => break,
>     }
> }
> ```

##### 8.3.2 `iter()`、`iter_mut()`、`into_iter()` 与三种迭代器（p194）

> [!abstract] 所有权三态 → 三种迭代器（必背）
> **Rust 标准库约定**：
> | 类型上实现的方法 | 返回的迭代器 | 是否会消耗原集合 |
> |---|---|---|
> | **`iter()`** | 获取集合元素**不可变引用**的迭代器 | 否 |
> | **`iter_mut()`** | 获取集合元素**可变引用**的迭代器 | 否 |
> | **`into_iter()`** | 获取集合元素**所有权**的迭代器 | **是——调用后迭代器的执行会消耗掉原集合** |

```rust
fn main() {
   let mut a = [1, 2, 3];    // 一个整数数组
   let mut an_iter = a.iter();  // 转换成第一种迭代器
   
   assert_eq!(Some(&1), an_iter.next());
   assert_eq!(Some(&2), an_iter.next());
   assert_eq!(Some(&3), an_iter.next());
   assert_eq!(None, an_iter.next());
   let mut an_iter = a.iter_mut();  // 转换成第二种迭代器
   
   assert_eq!(Some(&mut 1), an_iter.next());
   assert_eq!(Some(&mut 2), an_iter.next());
   assert_eq!(Some(&mut 3), an_iter.next());
   assert_eq!(None, an_iter.next());
   let mut an_iter = a.into_iter();  // 转换成第三种迭代器，并消耗掉a
   
   assert_eq!(Some(1), an_iter.next());
   assert_eq!(Some(2), an_iter.next());
   assert_eq!(Some(3), an_iter.next());
   assert_eq!(None, an_iter.next());
   println!("{:?}", a);
}
```

```rust
fn main() {
   let mut a = ["1".to_string(), "2".to_string(), "3".to_string()];
   let mut an_iter = a.iter();
   
   assert_eq!(Some(&"1".to_string()), an_iter.next());
   assert_eq!(Some(&"2".to_string()), an_iter.next());
   assert_eq!(Some(&"3".to_string()), an_iter.next());
   assert_eq!(None, an_iter.next());
   let mut an_iter = a.iter_mut();
   
   assert_eq!(Some(&mut "1".to_string()), an_iter.next());
   assert_eq!(Some(&mut "2".to_string()), an_iter.next());
   assert_eq!(Some(&mut "3".to_string()), an_iter.next());
   assert_eq!(None, an_iter.next());
   let mut an_iter = a.into_iter();
   
   assert_eq!(Some("1".to_string()), an_iter.next());
   assert_eq!(Some("2".to_string()), an_iter.next());
   assert_eq!(Some("3".to_string()), an_iter.next());
   assert_eq!(None, an_iter.next());
   
   println!("{:?}", a);    // 请你试试这一行有没有问题？
}
```

> [!warning] 核心对比：`[i32; 3]` vs `[String; 3]` 调 `into_iter()` 后原数组能否再打印
> | 数组类型 | `into_iter()` 后的行为 | 最后 `println!("{:?}", a)` |
> |---|---|---|
> | **整数数组 `[1,2,3]`** | **实际会复制一份这个数组**，再把复制后的数组转成迭代器并消耗掉**这个复制后的数组** | **能打印出原来的 `a`** |
> | **字符串数组 `["1".to_string(), ...]`** | **直接消耗掉这个字符串数组** | **不能打印出原来的 `a`** |
>
> 原因：**从「所有权 / 移动还是复制」（第 2 讲）找答案** —— `i32` 是 `Copy` 类型，`String` 不是。

##### 8.3.3 for 语句的真面目（p196）

> [!abstract] `for` 是语法糖（必背）
> 语句 **`for item in c {}`** 会展开成：
> ```rust
> let mut tmp_iter = c.into_iter();
> while let Some(item) = tmp_iter.next() {}
> ```
> **也就是说，`for` 语句默认使用获取元素所有权的迭代器模式，自动调用了 `into_iter()` 方法。**
> 推论：
> 1. **`for` 语句会消耗集合 `c`**；
> 2. **要将一个类型放在 `for` 语句里迭代，需要这个类型实现了 `into_iter()` 方法**；
> 3. 标准库中常见的 **`Range`、`Vec`、`HashMap`、`BtreeMap`** 等都实现了 `into_iter()`，因此可以被 `for` 迭代。

**配套的辅助语法（不消耗所有权）**：

| 写法 | 等价于 |
|---|---|
| **`for item in &c {}`** | 获取元素的**不可变引用** ≈ 调用 **`c.iter()`** |
| **`for item in &mut c {}`** | 获取元素的**可变引用** ≈ 调用 **`c.iter_mut()`** |

```rust
fn main() {
   let mut a = ["1".to_string(), "2".to_string(), "3".to_string()];
   
   for item in &a {  
       println!("{}", item);
   }
   
   for item in &mut a {
       println!("{}", item);
   }
   
   for item in a {    // 请想一想为什么要把这一句放在后面
       println!("{}", item);
   }
   
   // println!("{:?}", a);  // 你可以试试把这一句打开
}
// 输出
1
2
3
1
2
3
1
2
3
```

> **因为 `into_iter()` 会消耗集合所有权，因此示例中把它放在最后去展示。**

##### 8.3.4 获取集合类型中元素的所有权（p197）

```rust
fn main() {
   let s1 = String::from("aaa");
   let s2 = String::from("bbb");
   let s3 = String::from("ccc");
   let s4 = String::from("ddd");
   
   let v = vec![s1, s2, s3, s4];
   let a = v[0];    // 这里，我们想访问 s1 的内容
}
```

```
error[E0507]: cannot move out of index of `Vec<String>`
 --> src/main.rs:11:13
  |
11 |     let a = v[0];  
  |             ^^^^ move occurs because value has type `String`, which does not
  |
help: consider borrowing here
  |
11 |     let a = &v[0]; 
  |             +
```

**修正为借用**：

```rust
fn main() {
   let s1 = String::from("aaa");
   let s2 = String::from("bbb");
   let s3 = String::from("ccc");
   let s4 = String::from("ddd");
   
   let v = vec![s1, s2, s3, s4];
   let a = &v[0];  // 明确a只获得v中第一个元素的引用
}
```

> [!question] 自测（原文提问）
> 对于 **`Vec<u32>`** 这种动态数组，`let a = v[0];` 能编译通过吗？
> **读者「鸠摩智」的答案（作者回复「是的」）**：**可以**，因为 **`u32` 是可以 `Copy` 的**：
> ```rust
> let arr = vec![1,3,3,4];
> let a = arr[0];
> println!("{}", a);
> println!("{:?}", arr);
> ```
> **深层原因（读者「天高地迥」，作者赞 👍）**：`Vec` 实现了 `Index` trait 的 `index` 方法，**该方法返回一个引用**；使用 `[]` 语法糖时编译器**自动解引用**：`v[0]` 变成 `*v.index(&0)`。→ **错误的本质是 borrowed value 不能 move out**。

**用 `into_iter()` / `for` 拿到所有权（p199）**：

```rust
fn main() {
   let s1 = String::from("aaa");
   let s2 = String::from("bbb");
   let s3 = String::from("ccc");
   let s4 = String::from("ddd");
   
   let v = vec![s1, s2, s3, s4];
   for s in v {      // 这里，s拿到了集合元素的所有权
       println!("{}", s);
   }
}
```

> [!note] 不用 `v[0].clone()` 也能拿到所有权
> 「在上面示例中，你可能为了从集合中获得 `s1` 的所有权，而不得不使用 `let a = v[0].clone()`。而根据迭代器知识，**使用 `into_iter()` 就可以拿到并操作上述动态数组 `v` 中元素的所有权**。
> **这也体现了 Rust 对权限有相当细致的管理：对于下标索引这种不安全的操作，禁止获得集合元素所有权；对于迭代器这种安全的操作，允许它获得集合元素所有权。**」

#### 8.4 小结（p199）

- 详细探讨了 `Option<T>` / `Result<T, E>` 的定义及常见操作，学习了**以解包和不解包两种方式**使用它们；
- **迭代器的 `next()` 方法返回 `Option<Item>` 类型**；
- **在所有权三态理论的指导下，Rust 中的迭代器也划分成三种**，可以通过不同方法获取集合元素的**不可变引用 / 可变引用 / 所有权**——**「这是 Rust 和其他语言的迭代器很不一样的地方」**。

> [!tip] 作者总结
> 「学习完这节课的内容之后，你应该能更深刻地感受到**所有权概念在 Rust 语言中的支配地位**。」

#### 8.5 思考题（p200）

> [!question] 你可以用同样的思路去研究一下，看看如何拿到 `HashMap` 中值的所有权。
> 参考：`https://doc.rust-lang.org/std/collections/struct.HashMap.html`

**读者 PEtFiSh 的答案（作者赞 👍👍）**：

```rust
for (k, v) in myhash { //`myhash` moved due to this implicit call to `.into_iter()`
   // todo:
   // 这里会获得v的所有权，并且消耗掉myhash
}
println!("{:?}", myhash); //value borrowed here after move
```

> [!info] 进阶知识（读者 Ransang 的发现，作者详答 —— 很有价值）
> **Q**：`HashMap` 的 `iter()` 和 `iter_mut()` 分类在 **Implementations** 中，而 `into_iter()` 在 **Trait Implementations** 中，有什么特殊之处？
> **A（作者）**：「**你会发现，所有的 `iter()` 和 `iter_mut()` 都是实现在 types 上的**，它们的输出结果就是将 type 变成另一个 `type_i`，**这个 `type_i` 实现了 `Iterator` trait**。**而对所有实现了 `Iterator` trait 的，又自动为其实现了 `IntoIterator` trait，`into_iter()` 正是这个 trait 中的方法。**（第 09 讲会讲到这方面的预备知识）
> **这种分离实现是 Rust 的典型特色，因为不是所有的类型都需要实现这 3 种迭代器，这样设计可带来最大程度的灵活性。**

> [!warning] 语料笔误标注
> 读者「-」指出：`let a: Vec<u32> = [1, 2, 3, 4, 5];` 语法错误。**作者回复正确写法：`let a: Vec<u32> = vec![1, 2, 3, 4, 5];`**（原文此处示例应为 `vec![]`，**语料中的 `[1,2,3,4,5]` 是笔误**）。

### 09｜初识 trait：协议约束与能力配置（p204）

> [!abstract] 本讲主线（作者的类比，必背）
> - **如果说 **所有权** 是 Rust 中的九阳神功（内功护体），那么类型系统（types + **trait**）就是降龙十八掌。**
> - **如果把 Rust 比作一个 AI 人，那么所有权相当于 Rust 的心脏，类型 + trait 相当于这个 AI 人的大脑。**
> - **注：所有权是这门课程的主线，会一直贯穿到最后。**

> [!abstract] 一句话总结（小结原话）
> **「可以说，Rust 是一门面向约束编程的语言。面向约束是 Rust 中非常独特的设计，也是 Rust 的灵魂。简单地把 trait 当作其他语言中的 class 或 interface 去理解使用，是非常有害的。」**

#### 9.1 trait 是什么？（p205）

> [!note] 定义
> **trait 本身很简单，它就是一个标记（marker 或 tag）而已**。
> ```rust
> trait TraitA {}
> ```
> 只不过**这个标记被用在特定的地方——类型参数的后面，用来限定（bound）这个类型参数可能的类型范围**。
> **所以 trait 往往是跟类型参数结合起来使用的**，如 `T: TraitA` 就是用 `TraitA` 对类型参数 `T` 进行限制。

#### 9.2 trait 是一种约束（p206）

**回顾第 7 讲的例子**：

```rust
struct Point<T> {
   x: T,
   y: T,
}
fn print<T: std::fmt::Display>(p: Point<T>) {
   println!("Point {}, {}", p.x, p.y);
}
fn main() {
   let p = Point {x: 10, y: 20};
   print(p);
   let p = Point {x: 10.2, y: 20.4};
   print(p);
}
// 输出 
Point 10, 20
Point 10.2, 20.4
```

- 这里的 **`Display` 就是一个 trait**，**用来对类型参数 `T` 进行约束**：**必须要实现了 `Display` 的类型才能被代入 `T`**。
- **`std::fmt::Display`** 主要定义为**配合格式化参数 `"{}"` 使用**；与它相对的是 **`std::fmt::Debug`**（配合 **`"{:?}"`** 使用）。
- 整数和浮点数**都默认实现了 `Display`**，因此能代入 `T`，从而执行打印。

**未实现 `Display` 的类型代入 → 编译错误**：

```rust
struct Point<T> {
   x: T,
   y: T,
}
struct Foo;  // 新定义了一种类型
fn print<T: std::fmt::Display>(p: Point<T>) {
   println!("Point {}, {}", p.x, p.y);
}
fn main() {
   let p = Point {x: 10, y: 20};
   print(p);
   let p = Point {x: 10.2, y: 20.4};
   print(p);
   
   let p = Point {x: Foo, y: Foo};  // 初始化一个Point<T> 实例
   print(p);
}
```

```
error[E0277]: `Foo` doesn't implement `std::fmt::Display`
 --> src/main.rs:20:11
  |
20 |     print(p);
  |     ----- ^ `Foo` cannot be formatted with the default formatter
  |     |
  |     required by a bound introduced by this call
  |
  = help: the trait `std::fmt::Display` is not implemented for `Foo`
  = note: in format strings you may be able to use `{:?}` (or {:#?} for pretty-p
```

> [!info] 建议复习原书图表：第 208 页 - 「值空间 → 类型 → 类型参数 → trait 约束」关系图
> 核心结论：**约束是层层收紧的**：变量（任意值空间）→ 指定类型（限定为一种类型的值空间）→ 引入类型参数 `T`（代表不同类型，灵活了但**内涵太宽泛**）→ **引入 trait 对 `T` 再加一层约束**。
> 「**光引入类型参数这个机制还不够，还得配套地引入一个对类型参数进行约束的机制。于是就出现了 trait。**」
> 「从图片里其实也可以看出用 Rust 对问题建模的思维方式……**输入问题，输出模型！**」

**如何给具体类型实现 trait**：

```rust
trait TraitA {}
struct Atype;
impl TraitA for Atype {}
```

- 语法：**`impl TraitA for Atype {}`**。**只需要三行代码就可以**（「这三行代码是可以通过编译的，是不是有点吃惊？」）。
- 对于某个类型 `T`（具体类型），**如果它实现了 `TraitA`，我们就说这个类型满足约束**。

> [!warning] 一个 trait 在一个类型上只能被实现一次
> ```rust
> trait TraitA {}
> struct Atype;
> impl TraitA for Atype {}
> impl TraitA for Atype {}
> ```
> ```
> error[E0119]: conflicting implementations of trait `TraitA` for type `Atype`
> ```
> 「约束声明一次就够了，**多次声明就冲突了，不知道哪一个生效**。」

#### 9.3 trait 是一种能力配置（p209）

> [!abstract] 核心命题：**在 Rust 中「约束」和「能力」是一体两面**
> - `Display` 对 `T` 作了约束 → 另一方面也可以说：**`Display` 给将来代入的具体类型提供了一套「能力」**——**能够打印的能力**（「确实有些值是没法打印出来的，比如原始二进制编码，打出来也是乱码」）。
> - 看到类型参数后面的约束，**就知道到时候代入的类型会具有哪些能力**：
>   | 看到 | 就知道 |
>   |---|---|
>   | **`Display`** | 那些类型具有**打印**的能力 |
>   | **`PartialEq`** | 那些类型具有**比较大小**的能力 |

**多 trait 组合的约束表达式**：

```rust
T: TraitA + TraitB + TraitC + TraitD
```

> 「这个约束表达式，给某种类型 `T` 提供了从 `TraitA` 到 `TraitD` 这 4 套能力。」
> 「我们后面还会看到，**基于多 trait 组合的约束表达式，可以用这种方式提供优美的能力（权限）配置**。」

#### 9.4 trait 中包含什么？（p211）

> **trait 里面可以包含：关联函数、关联类型、关联常量。**

##### 9.4.1 关联函数（p211）

```rust
trait Sport {
 fn play(&self);     // 注意这里直接以分号结尾，表示函数签名
 fn play_mut(&mut self);
 fn play_own(self);
 fn play_some() -> Self;
}
```

- 前 3 个关联函数**都带有 `Self` 参数**（⚠️ **所有权三态又出现了**）→ **被实现到具体类型上时，就成为那个具体类型的方法**；
- 第 4 个 `play_some()` **第一个参数不是 Self 类型** → **被实现到具体类型上时，就是那个类型的关联函数**。

**实现到类型上**：

```rust
struct Football;
impl Sport for Football {
 fn play(&self) {}    // 注意函数后面的花括号，表示实现
 fn play_mut(&mut self) {}
 fn play_own(self) {}
 fn play_some() -> Self { Self }
}
```

> **在 trait 中可以使用 Rust 语言里的标准类型 `Self`，用来指代将要被实现这个 trait 的那个类型**——这里 `Self` 就指代 `Football`。

**默认实现（p212）**：

```rust
trait Sport {
 fn play(&self) {}    // 注意这里一对花括号，就是trait的关联函数的默认实现
 fn play_mut(&mut self) {}
 fn play_own(self);   // 注意这里是以分号结尾，就表示没有默认实现
 fn play_some() -> Self;
}
```

有了默认实现，具体类型实现 trait 时就可以「偷懒」：

```rust
struct Football;
impl Sport for Football {
 fn play_own(self) {}
 fn play_some() -> Self { Self }
}
```

> 这与下面这个**效果是一样的**（相当于 Football 重新实现了一次 `play()` 和 `play_mut()`，**覆盖了 trait 的默认实现**）：
> ```rust
> struct Football;
> impl Sport for Football {
>  fn play(&self) {}
>  fn play_mut(&mut self) {}
>  fn play_own(self) {}
>  fn play_some() -> Self { Self }
> }
> ```

**调用**：

```rust
fn main () {
 let mut f = Football;
 f.play();      // 方法在实例上调用
 f.play_mut();
 f.play_own();
 let _g = Football::play_some();    // 关联函数要在类型上调用
 let _g = <Football as Sport>::play_some();  // 注意这样也是可以的
}
```

##### 9.4.2 关联类型（p213）

> [!note] 定义
> **在 trait 中，可以带一个或多个关联类型。关联类型起一种「类型占位」功能——定义 trait 时声明，在把 trait 实现到类型上的时候为其指定具体的类型。**

```rust
pub trait Sport {
   type SportType;
   
   fn play(&self,  st: Self::SportType);
}
struct Football;
pub enum SportType {
 Land,
 Water,
}
impl Sport for Football {
 type SportType = SportType;  // 这里故意取相同的名字，不同的名字也是可以的
 fn play(&self,  st: Self::SportType){}  // 方法中用到了关联类型
}
fn main() {
 let f = Football;
 f.play(SportType::Land);
}
```

**在 `T` 上使用关联类型（p214）**：

```rust
pub trait Iterator {
   type Item;
   fn next(&mut self) -> Option<Self::Item>;
}
```

> `Iterator` 定义了一个关联类型 `Item`。**注意这里的 `Self::Item` 实际是 `<Self as Iterator>::Item` 的简写。**
> 一般规则：**如果一个类型参数被 `TraitA` 约束，而 `TraitA` 里有关联类型 `MyType`，那么可以用 `T::Mytype` 这种形式来表示路由到这个关联类型。**

```rust
trait TraitA {
 type Mytype;
}
fn doit<T: TraitA>(a: T::Mytype) {}  // 这里在函数中使用了关联类型
struct TypeA;
impl TraitA for TypeA {
 type Mytype = String;  // 具化关联类型为String
}
fn main() {
 doit::<TypeA>("abc".to_string());  // 给Rustc小助手喂信息：T具化为TypeA
}
```

**在约束中具化关联类型（p215）**：

```rust
trait TraitA {
   type Item;
}
struct Foo<T: TraitA<Item=String>> {  // 这里在约束表达式中对关联类型做了具化
   x: T
}
struct A;
impl TraitA for A {
   type Item = String;
}
fn main() {
   let a = Foo {
       x: A,
   };   
}
```

约束表达式：

```rust
T: TraitA<Item=String>
```

> 意思是：**限制必须实现了 `TraitA`，而且它的关联类型必须是 `String` 才能代入这个 `T`**。

把 `Item` 具化为 `u32` 就会报错：

```rust
trait TraitA {
   type Item;
}
struct Foo<T: TraitA<Item=String>> {
   x: T
}
struct A;
impl TraitA for A {
   type Item = u32;  // 这里类型不匹配
}
fn main() {
   let a = Foo {
       x: A,  // 报错
   };   
}
```

**对关联类型的约束（p216）**：

```rust
use std::fmt::Debug;
trait TraitA {
   type Item: Debug;  // 这里对关联类型添加了Debug约束
}
#[derive(Debug)]       // 这里在类型A上自动derive Debug约束
struct A;
struct B;
impl TraitA for B {
 type Item = A;  // 这里这个类型A已满足Debug约束
}
```

**在使用时甚至可以加强对关联类型的约束（p217）**：

```rust
use std::fmt::Debug;
trait TraitA {
   type Item: Debug;  // 这里对关联类型添加了Debug约束
}
#[derive(Debug)]
struct A;
struct B;
impl TraitA for B {
 type Item = A;  // 这里这个类型A已满足Debug约束
}
fn doit<T>()    // 定义类型参数T
where
   T: TraitA,  // 使用where语句将T的约束表达放在后面来
   T::Item: Debug + PartialEq  // 注意这一句，直接对TraitA的关联类型Item添加了更多一个约
{
}
```

> 用 **`where`** 把约束放到后面，同时用 **`T::Item: Debug + PartialEq`** **加强对 `TraitA` 的关联类型 `Item` 的约束**——表示**只有实现过 `TraitA` 且其关联类型 `Item` 的具化版必须满足 `Debug` 和 `PartialEq` 的约束**。
> 「这个例子稍微有点复杂，不过理解后，你会感觉到 Rust trait 的精髓。**目前你可以把这个示例当作思维体操来练一练**。另外，你可以自己修改这个例子，看看 Rustc 小助手会告诉你什么。」

> [!warning] 原文笔误（作者已确认）
> 读者「$侯」问：`pub trait Sport { type SportType; fn play(&self, st: SportType); }` 报错 `error[E0412]: cannot find type `SportType` in this scope`（提示用 `Self::SportType`）。
> **作者回复：「他提示了，用 `Self::SportType`，完整路径。我发现我那个例子也漏了，我加上。」**
> 另一处：读者 A0.何文祥 指出 typo **`Dispaly` → `Display`**，作者回复「眼尖的你，多谢🙏」。

##### 9.4.3 关联常量（p218）

```rust
trait TraitA {
   const LEN: u32 = 10;
}
struct A;
impl TraitA for A {
   const LEN: u32 = 12;
}
fn main() {
   println!("{:?}",A::LEN);
   println!("{:?}",<A as TraitA>::LEN);
}
//输出
12
12
```

**impl 时不指定，就用 trait 定义时的默认值**：

```rust
trait TraitA {
   const LEN: u32 = 10;
}
struct A;
impl TraitA for A {}
fn main() {
   println!("{:?}",A::LEN);
   println!("{:?}",<A as TraitA>::LEN);
}
//输出
10
10
```

> **和关联类型不同的是，关联常量可以在 trait 定义的时候指定，也可以在给具体的类型实现的时候指定。**

#### 9.5 trait 作为一种协议（p219）

> [!note] 核心观点
> trait 里有可选的**关联函数、关联类型、关联常量**三项内容。**一旦 trait 定义好，它就相当于一条法律或协议**，在实现它的各个类型之间、在团队协作中不同的开发者之间，**都必须按照它定义的规范实施。这是强制性的，而且这种强制性是由 Rust 编译器来执行的**。
> 「**如果你不想按这套协议来实施，那么你注定无法编译通过。**」
> → **「这个对于团队开发来说非常重要……从这个意义上来讲，Rust 非常适合团队开发。」**

#### 9.6 Where（p219）

> **当类型参数后面有多个 trait 约束的时候，会显得「头重脚轻」，比较难看**，所以 Rust 提供了 `where` 语法把约束关系统一放在后面。

```rust
fn doit<T: TraitA + TraitB + TraitC + TraitD + TraitE>(t: T) -> i32 {}
```

写成：

```rust
fn doit<T>(t: T) -> i32
where 
   T: TraitA + TraitB + TraitC + TraitD + TraitE
{}
```

> 「这样过多的 trait 约束就不至于太干扰函数签名的视觉完整性。」

#### 9.7 约束依赖（p220）

```rust
trait TraitA: TraitB {}
```

| 要点 | 说明 |
|---|---|
| 含义 | **如果某种类型要实现 `TraitA`，那么它也要同时实现 `TraitB`。反过来不成立。** |
| 与 OOP 继承的区别 | 「初看起来，这跟 C++ 等语言的类的继承有点像。**实际不是，差异很大。**」 |
| 另一种等价写法 | `trait Circle : Shape { ... }` ≡ `trait Circle where Self: Shape { ... }` |

```rust
trait Shape { fn area(&self) -> f64; }
trait Circle : Shape { fn radius(&self) -> f64; }
```

```rust
trait Shape { fn area(&self) -> f64; }
trait Circle where Self: Shape { fn radius(&self) -> f64; }
```

**使用时的约束表示**：

```rust
T: Circle 
实际上表示：
T: Circle + Shape
```

**不满足 supertrait 会报错**：

```rust
trait Shape {}
trait Circle : Shape {}
struct A;
struct B;
impl Shape for A {}
impl Circle for A {}
impl Circle for B {}
```

```
error[E0277]: the trait bound `B: Shape` is not satisfied
--> src/main.rs:7:17
 |
7 | impl Circle for B {}
 |                 ^ the trait `Shape` is not implemented for `B`
 |
 = help: the trait `Shape` is implemented for `A`
note: required by a bound in `Circle`
--> src/main.rs:2:16
 |
2 | trait Circle : Shape {}
 |                ^^^^^ required by this bound in `Circle`
```

**一个 trait 依赖多个 trait 也可以（p222）**：

```rust
trait TraitA: TraitB + TraitC {}
```

> `T: TraitA` 实际表示 `T: TraitA + TraitB + TraitC`，**可以少写不少代码**。

> [!note] 术语与核心理解（必背）
> 在约束依赖中，**冒号后面的叫 supertrait，冒号前面的叫 subtrait**。可以理解为 **subtrait 在 supertrait 的约束之上，又多了一套新的约束**。
> **「约束之间是完全平等的，理解这一点非常重要，通过刚刚的这些例子可以看到约束依赖是消除约束条件冗余的一种方式。」**
> 置顶留言：**「神说，众生平等。Rust 说，众 trait 平等。」**

#### 9.8 约束中同名方法的访问（p222）

```rust
trait Shape {
   fn play(&self) {    // 定义了play()方法
       println!("1");
   }
}
trait Circle : Shape {
   fn play(&self) {    // 也定义了play()方法
       println!("2");
   }
}
struct A;
impl Shape for A {}
impl Circle for A {}
impl A {
   fn play(&self) {    // 又直接在A上实现了play()方法
       println!("3");
   }
}
fn main() {
 let a = A;
 a.play();    // 调用类型A上实现的play()方法
 <A as Circle>::play(&a);  // 调用trait Circle上定义的play()方法
 <A as Shape>::play(&a);   // 调用trait Shape上定义的play()方法
}
//输出
3
2
1
```

> [!note] 完全限定语法（必背）
> **`<A as Circle>::play(&a);` 这种语法，叫做完全限定语法，是调用类型上某一个方法的完整路径表达。**
> **如果 `impl` 和 `impl trait` 时有同名方法，用这个语法就可以明确区分出来。**
> 「可以看到，**在 Rust 中，同名方法没有被覆盖，能精准地路由过去**。」

> [!warning] 动态分派下的歧义（读者实例，作者解释）
> ```rust
> (&a as &dyn Circle).play();
> ```
> ```
> error[E0034]: multiple applicable items in scope
>  --> 07_ownership/src/mytest.rs:32:25
>   |
> 32 |     (&a as &dyn Circle).play();
>   |                         ^^^^ multiple `play` found
>   |
> note: candidate #1 is defined in the trait `Shape`
> note: candidate #2 is defined in the trait `Circle`
> help: disambiguate the method for candidate #1
>   |
> 32 |     Shape::play(&(&a as &dyn Circle));
>   |     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
> help: disambiguate the method for candidate #2
>   |
> 32 |     Circle::play(&(&a as &dyn Circle));
>   |     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
> ```
> **作者回复：「你用的 trait object，动态分派产生的现象。不知道调用哪一个。」**（第 10 讲展开 trait object）

#### 9.9 用 trait 实现能力配置（p223）

##### 9.9.1 trait 提供了寻找方法的范围（p223）

**Rust 在一个实例上查找某方法的顺序**：

1. 检查**有没有直接在这个类型上实现**这个方法；
2. 检查**有没有在这个类型上实现某个 trait**，trait 中有这个方法。

> [!note] 核心机制：惰性 + 手动引入（必背）
> 一个类型可能实现了多个 trait，不同 trait 中各有一套方法，还可能出现同名方法。**Rust 在这里采用了一种惰性的机制，由开发者指定在当前的 mod 或 scope 中使用哪套或哪几套能力。因此，对应地需要开发者手动地将要用到的 trait 引入当前 scope。**

**只引入类型、不引入 trait → 报错**：

```rust
mod module_a {
   pub trait Shape {
       fn play(&self) {
           println!("1");
       }
   }
   
   pub struct A;
   impl Shape for A {}
}
mod module_b {
   use super::module_a::A;  // 这里只引入了另一个模块中的类型
   
   fn doit() {
       let a = A;
       a.play();
   }
}
```

```
error[E0599]: no method named `play` found for struct `A` in the current scope
 --> src/lib.rs:17:11
  |
3  |         fn play(&self) {
  |            ---- the method is available for `A` here
...
8  |     pub struct A;
  |     ------------ method `play` not found for this struct
...
17 |         a.play();
  |           ^^^^ method not found in `A`
  |
  = help: items from traits can only be used if the trait is in scope
help: the following trait is implemented but not in scope; perhaps add a `use` fo
  |
13 +     use crate::module_a::Shape;
```

**引入 trait 就可以了**：

```rust
mod module_a {
   pub trait Shape {
       fn play(&self) {
           println!("1");
       }
   }
   
   pub struct A;
   impl Shape for A {}
}
mod module_b {
   use super::module_a::Shape;  // 引入这个trait
   use super::module_a::A;
   
   fn doit() {
       let a = A;
       a.play();
   }
}
```

> [!abstract] 结论
> 「**在当前 mod 不引入对应的 trait，你就得不到相应的能力。** 因此 Rust 的 trait 需要引入当前 scope 才能使用的方式**可以看作是能力配置（Capability Configuration）机制**。」

##### 9.9.2 约束可按需配置（p226）

```rust
trait TraitA {}
trait TraitB {}
trait TraitC {}
struct A;
struct B;
struct C;
impl TraitA for A {}
impl TraitB for A {}
impl TraitC for A {}  // 对类型A实现了TraitA, TraitB, TraitC
impl TraitB for B {}
impl TraitC for B {}  // 对类型B实现了TraitB, TraitC
impl TraitC for C {}  // 对类型C实现了TraitC
// 7个版本的doit() 函数
fn doit1<T: TraitA + TraitB + TraitC>(t: T) {}
fn doit2<T: TraitA + TraitB>(t: T) {}
fn doit3<T: TraitA + TraitC>(t: T) {}
fn doit4<T: TraitB + TraitC>(t: T) {}
fn doit5<T: TraitA>(t: T) {}
fn doit6<T: TraitB>(t: T) {}
fn doit7<T: TraitC>(t: T) {}
fn main() {
   doit1(A);
   doit2(A);
   doit3(A);
   doit4(A);
   doit5(A);
   doit6(A);
   doit7(A);  // A的实例能用在所有7个函数版本中
   doit4(B);
   doit6(B);
   doit7(B);  // B的实例只能用在3个函数版本中
   
   doit7(C);  // C的实例只能用在1个函数版本中
}
```

| 类型 | 实现的 trait | 能用在几个 `doit` 版本 |
|---|---|---|
| `A` | TraitA, TraitB, TraitC | **7 个（全部）** |
| `B` | TraitB, TraitC | **3 个**（`doit4`/`doit6`/`doit7`） |
| `C` | TraitC | **1 个**（`doit7`） |

**对带类型参数的结构体，在不同 impl 块里按需施加约束（p227）**：

```rust
use std::fmt::Display;
struct Pair<T> {
   x: T,
   y: T,
}
impl<T> Pair<T> {    // 第一次 impl 
   fn new(x: T, y: T) -> Self {
       Self { x, y }
   }
}
impl<T: Display + PartialOrd> Pair<T> {  // 第二次 impl 
   fn cmp_display(&self) {
       if self.x >= self.y {
           println!("The largest member is x = {}", self.x);
       } else {
           println!("The largest member is y = {}", self.y);
       }
   }
}
```

> **因为 `cmp_display` 方法需要用到「打印能力」和「元素比大小排序的能力」，所以对 T 施加了 `Display` 和 `PartialOrd` 两种约束（两种能力）。而 `new` 函数不需要这些能力，因此 impl 的时候就可以不施加这些约束。**
> 「**我们前面讲过，Rust 中对类型是可以多次 impl 的**」（第 5 讲 5.5.2）。

#### 9.10 关于 trait，你还要了解什么？（p227）

##### 9.10.1 孤儿规则（Orphan Rule）（p227）

> [!note] 规则（必背）
> **为了不导致混乱，Rust 要求在一个模块中，如果要对一个类型实现某个 trait，这个类型和这个 trait 其中必须有一个是在当前模块中定义的。**

| 情况 | 代码 | 是否允许 |
|---|---|---|
| 情况 1：类型是当前模块的，trait 是外部的 | `use std::fmt::Display; struct A; impl Display for A {}` | ✅ |
| 情况 2：trait 是当前模块的，类型是外部的（原生类型） | `trait TraitA {} impl TraitA for u32 {}` | ✅ |
| **情况 3：类型和 trait 都是外部的** | `use std::fmt::Display; impl Display for u32 {}` | ❌ |

```
error[E0117]: only traits defined in the current crate can be implemented for pri
--> src/lib.rs:3:1
 |
3 | impl Display for u32 {}
 | ^^^^^^^^^^^^^^^^^---
 | |                |
 | |                `u32` is not defined in the current crate
 | impl doesn't use only types from inside the current crate
 |
 = note: define and implement a trait or new type instead
```

**解法：newtype 模式**：

```rust
use std::fmt::Display;
struct MyU32(u32);    // 用 MyU32 代替 u32
impl Display for MyU32 {
 // 请实现完整
}
impl MyU32 {
   fn get(&self) -> u32 {  // 需要定义一个获取真实数据的方法
       self.0
   }
}
```

##### 9.10.2 Blanket Implementation（统一实现）（p229）

```rust
trait TraitA {}
trait TraitB {}
impl<T: TraitB> TraitA for T {}  // 这里直接对T进行实现TraitA
```

> [!warning] 注意
> **统一实现后，就不要对某个具体的类型再实现一次了。因为同一个 trait 只能实现一次到某个类型上。这个不像是对类型做 impl，可以实现多次（函数名要不冲突）。**

**冲突示例**：

```rust
trait TraitA {}
trait TraitB {}
impl<T: TraitB> TraitA for T {}
impl TraitB for u32 {}
impl TraitA for u32 {}
```

```
error[E0119]: conflicting implementations of trait `TraitA` for type `u32`
 --> src/lib.rs:10:1
  |
6  | impl<T: TraitB> TraitA for T {}
  | ---------------------------- first implementation here
...
10 | impl TraitA for u32 {}
  | ^^^^^^^^^^^^^^^^^^^ conflicting implementation for `u32`
```

**改成这样就 OK（因为 `u32` 没被 `TraitB` 约束，不满足 blanket impl，不算重复）**：

```rust
trait TraitA {}
trait TraitB {}
impl<T: TraitB> TraitA for T {}
impl TraitA for u32 {}
```

#### 9.11 小结（p231）

- **trait 的引入是为了对泛型的类型空间进行约束**，**进入约束的同时也就提供了能力，约束与能力是一体两面**。
- **trait 中可以包含关联函数、关联类型和关联常量**；**其中关联类型的理解难度较大**，但模式也就那么固定的几种，多花点时间熟悉一般不会有问题。
- **trait 定义好后，可以作为代码与代码之间、代码与开发者之间、开发者与开发者之间的强制性法律协议而存在，而这个法律的仲裁者就是 Rustc 编译器。**

> [!warning] 最重要的警告（必背）
> 「**简单地把 trait 当作其他语言中的 class 或 interface 去理解使用，是非常有害的。**」
> 作者回复读者李志勇：**「对的，困在 interface 中，不足以认识 trait 的真实面目。」**

#### 9.12 思考题（p232）

> [!question] 如果你学习或者了解过 Java、C++ 等面向对象语言的话，可以聊一聊 trait 的依赖和 OOP 继承的区别在哪里。

**精选留言**：

| 读者 | 观点 |
|---|---|
| **下雨天**（作者：太形象了，10000 个赞） | **trait 依赖**：小明要听从数学老师、语文老师、英语老师的话——**老师之间是平等关系，多个依赖平等，最小依赖选择自己喜欢的功能**。<br>**OOP 继承**：小明要听他爸、他爷爷、他曾祖父的话——**继承之间存在父子关系，继承过来一堆破属性和方法，也许根本不是自己想要的，还要负重前行**。 |
| **cluski** | trait 很像 Java 的 interface（能力抽象 + 泛型限制）；**Java/C++ 的继承更多强调 is-a 概念**（男人是一个人、鸽子是一个鸟），**而 Rust 的 trait 更强调一种能力和约束**。→ **作者回复：「rust 的 trait 将模型从 oop 的等级森严的牢房里面解救出来了」** |
| **-Hedon🍭** | **Rust 的 trait 更注重行为的抽象和方法的契约，而不涉及数据的继承**；OOP 的继承涉及到类的层次结构，子类继承父类的属性和方法。 |

### 10｜再探 trait：带类型参数的 trait 及 trait object（p239）

> [!abstract] 本讲主线
> 1. **trait 上也可以带类型参数**（`trait TraitA<T>`）——用它在同一个类型上实现同名方法的多种参数形态，**替代其他语言的「函数重载」**；
> 2. 对比**带类型参数的 trait vs 关联类型**；
> 3. 由「**如何让一个函数返回可能的多种类型？**」这个问题，一步步推导出 **`impl Trait`** → **`dyn Trait`（trait object）** → **`Box<dyn Trait>`**；
> 4. **静态分发 vs 动态分发**的取舍，以及三者（enum / impl trait / dyn trait）的**开放-封闭性**对比。

#### 10.1 回顾：类型参数出现的地方（p239）

> [!note] 不同位置的 `T` 侧重点不同（基础意义都是「类型参数」）
> | 位置 | 侧重点 |
> |---|---|
> | `T: TraitA` | 强调「**参数**」，用 `TraitA` 来**削减它的类型空间** |
> | `impl<T: TraitB> TraitA for T {}` 末尾的 `T` | 更强调类型参数的「**类型**」部分，**为某些类型实现 `TraitA`** |
> | `fn doit<T>(a: T) {}` 中第二个 `T` | 表示某种类型，**更强调类型参数的「类型」部分** |

#### 10.2 trait 上带类型参数（p240）

```rust
trait TraitA<T> {}
```

- 表示**这个 trait 里面的函数或方法，可能会用到这个类型参数**。
- **定义 trait 时还没确定这个类型参数的具体类型**，要等到 **impl 甚至使用类型方法的时候**才会具体化。

> [!warning] 关键（必背）
> **`TraitA<T>` 是一个整体，表示一个 trait。比如 `TraitA<u8>` 和 `TraitA<u32>` 就是两个不同的 trait**——**这里单独把 `TraitA` 拿出来说是没有意义的。**

**实现时在 impl 后面先定义类型参数**：

```rust
impl<T> TraitA<T> for Atype {}
```

**也可以将 T 参数具体化**：

```rust
impl TraitA<u8> for Atype {}
```

**被实现的类型自身也带类型参数时**：

```rust
trait TraitA<T> {}
struct Atype<U> {
   a: U,
}
impl<T, U> TraitA<T> for Atype<U> {}
```

**这些类型参数都是可以在 impl 时被约束的**：

```rust
use std::fmt::Debug;
trait TraitA<T> {}
struct Atype<U> {
   a: U,
}
impl<T, U> TraitA<T> for Atype<U> 
where
   T: Debug,      // 在 impl 时添加了约束
   U: PartialEq,  // 在 impl 时添加了约束
{}
```

> 注：**以上代码都是可以放到 playground 中编译通过的。**

##### 10.2.1 impl 示例：用带类型参数的 trait 实现「函数重载」（p241）

**需求**：
1. 平面上**一个点与另一个点相加**，形成新点：x、y 分量分别相加；
2. 平面上**一个点加一个 `i32`**，形成新点：x、y 分量分别加这个 `i32`。

```rust
// 定义一个带类型参数的trait
trait Add<T> {
   type Output;
   fn add(self, rhs: T) -> Self::Output;
}
struct Point {
   x: i32,
   y: i32,
}
// 为 Point 实现 Add<Point> 这个 trait
impl Add<Point> for Point {
   type Output = Self;
   fn add(self, rhs: Point) -> Self::Output {
       Point {
           x: self.x + rhs.x,
           y: self.y + rhs.y,
       }
   }
}
// 为 Point 实现 Add<i32> 这个 trait
impl Add<i32> for Point { 
   type Output = Self;
   fn add(self, rhs: i32) -> Self::Output {
       Point {
           x: self.x + rhs,
           y: self.y + rhs,
       }
   }
}
fn main() {
   let p1 = Point { x: 1, y: 1 };
   let p2 = Point { x: 2, y: 2 };
   let p3 = p1.add(p2);  // 两个Point实例相加
   assert_eq!(p3.x, 3);
   assert_eq!(p3.y, 3);
   
   let p1 = Point { x: 1, y: 1 };
   let delta = 2;
   let p3 = p1.add(delta);   // 一个Point实例加一个i32
   assert_eq!(p3.x, 3);
   assert_eq!(p3.y, 3);
}
```

> [!abstract] 核心结论（必背）
> - `Add<T>` 带一个类型参数 `T`，还带一个关联类型 `Output`。
> - 对 `Point` 实现了**两个 trait：`Add<Point>` 和 `Add<i32>`**——**注意这已经是两个不同的 trait 了，所以能对同一个类型实现**（呼应第 9 讲：**同一个 trait 只能对一个类型实现一次**）。
> - 「通过这种形式，我们**在同一个类型上实现了同名方法（`add`）参数类型的多种形态**。`Point` 实例的 `add` 方法既可以接收 `Point` 参数，又可以接收 `i32` 参数，**Rustc 小助手可以根据不同的参数类型自动找到对应的方法调用**。」
> - **「在 Java、C++ 这些语言中，有语言层面的函数重载特性来支持这种功能，Rust 中自身并不直接支持函数重载特性，但是它用 trait 就轻松实现了同样的效果，这是一种全新的思路。」**
>
> 本示例借鉴自：`https://github.com/pretzelhammer/rust-blog/blob/master/posts/tour-of-rusts-standard-library-traits.md#generic-types-vs-associated-types`

##### 10.2.2 trait 类型参数的默认实现（p243）

```rust
trait TraitA<T = u64> {}
```

→ **`impl TraitA for SomeType {}` 就等价于 `impl TraitA<u64> for SomeType {}`**

```rust
// Self可以用在默认类型位置上
trait TraitA<T = Self> {
   fn func(t: T) {}
}
// 这个默认类型为i32
trait TraitB<T = i32> {
   fn func2(t: T) {}
}
struct SomeType;
// 这里省略了类型参数，所以这里的T为Self
// 进而T就是SomeType本身
impl TraitA for SomeType {
   fn func(t: SomeType) {}
}
// 这里省略了类型参数，使用默认类型i32
impl TraitB for SomeType {
   fn func2(t: i32) {}
}
// 这里不省略类型参数，明确指定类型参数为String
impl TraitA<String> for SomeType {
   fn func(t: String) {}
}
// 这里不省略类型参数，明确指定类型参数为String
impl TraitB<String> for SomeType {
   fn func2(t: String) {}
}
```

> [!warning] 易混淆点（作者明确指出）
> **关联类型的具化**用的是 `=`，**类型参数的默认类型指定**也用 `=`：
> ```rust
> trait TraitA {
>    type Item;
> }
> // 这里，定义结构体类型时，用到了TraitA作为约束
> struct Foo<T: TraitA<Item=String>> {
>    x: T
> }
> ```
> **区别：关联类型的具化是在「应用约束」时；类型参数的默认类型指定是在「定义 trait」时。通过 trait 出现的场景可以区分它们。**
> 「默认参数给表达上带来了一定程度的简洁，但是**增加了初学者识别和理解上的困难**。」

##### 10.2.3 trait 中的类型参数与关联类型的区别（p245）

> [!note] 两点主要不同
> 1. **类型参数可以在 impl 类型的时候具化，也可以延迟到使用的时候具化；而关联类型在被 impl 时就必须具化。**
> 2. **由于类型参数和 trait 名一起组成了完整的 trait 名字，不同的具化类型会构成不同的 trait，所以看起来同一个定义可以在目标类型上实现「多次」。而关联类型没有这个作用。**

**针对第 1 点的示例（p245）**：

```rust
use std::fmt::Debug;
trait TraitA<T> 
where
   T: Debug,  // 定义TraitA<T>的时候，对T作了约束
{
   fn play(&self, _t: T) {}
}
struct Atype;
impl<T> TraitA<T> for Atype
where
   T: Debug + PartialEq,  // 将TraitA<T>实现到类型Atype上时，加强了约束
{}
fn main() {
   let a = Atype;
   a.play(10u32);  // 在使用时，通过实例方法传入的参数类型具化T
}
```

四个要点：

1. **定义带类型参数的 trait 时可以用 `where` 表达，并提供约束**；
2. **impl trait 时可以对类型参数加强约束**（本例 `Debug + PartialEq`）；
3. **impl trait 时可以不具化类型参数**；
4. **可以在使用方法时具化类型参数**（本例 `a.play(10u32)` 把 `T` 具象化成了 `u32`）。

也可以在 impl 时指定成 `u32`：

```rust
use std::fmt::Debug;
trait TraitA<T> 
where
   T: Debug,
{
   fn play(&self, _t: T) {}
}
struct Atype;
impl TraitA<u32> for Atype {} // 这里具化成了 TraitA<u32>
fn main() {
   let a = Atype;
   a.play(10u32);
}
```

> 「但是这样就没前面那么灵活了，**比如 `a.play(10u64)` 就不行了**。」

**针对第 2 点的示例：用关联类型重写 `Add` 模型失败（p247）**：

```rust
trait Add {
   type ToAdd;    // 多定义一个关联类型
   type Output;
   fn add(self, rhs: Self::ToAdd) -> Self::Output;
}
struct Point {
   x: i32,
   y: i32,
}
impl Add for Point {
   type ToAdd = Point;
   type Output = Point;
   fn add(self, rhs: Point) -> Point {
       Point {
           x: self.x + rhs.x,
           y: self.y + rhs.y,
       }
   }
}
impl Add for Point { // 这里重复impl了同一个trait，无法编译通过
   type ToAdd = i32;
   type Output = Point;
   fn add(self, rhs: i32) -> Point {
       Point {
           x: self.x + rhs,
           y: self.y + rhs,
       }
   }
}
```

```
error[E0119]: conflicting implementations of trait `Add` for type `Point`:
 --> src/main.rs:23:1
  |
12 | impl Add for Point {
  | ------------------ first implementation here
...
23 | impl Add for Point {
  | ^^^^^^^^^^^^^^^^^^ conflicting implementation for `Point`
```

> **「所以这个模型仅用关联类型来实现，是写不出来的。」**

> [!note] 关联类型的优点（不要以为它更弱）
> 「这么看起来，好像带类型参数的 trait 功能更强大，那用这个不就够了？但关联类型也有它的优点：
> - **关联类型没有类型参数，不存在多引入了一个参数的问题**；
> - **而类型参数是具有传染性的**，特别是在一个调用层次很深的系统中，**增删一个类型参数可能会导致整个项目文件到处都需要改，非常头疼**；
> - 而**关联类型没有这个问题**，在一些场合下，**关联类型正好是减少类型参数数量的一种方法**；
> - 更不要说，**有时模型比较简单，不需要多态特性，这时用关联类型就更简洁，代码可读性更好。**
>
> 读者「哄哄」的补充（作者赞「思考方式很棒！」）：**关联类型之所以要单独设计，因为编译器可以通过输入判断具体类型，而无法推断出输出类型，所以，输出的类型需要明确指定。**

#### 10.3 trait object（p248）

**起点问题：一个 Rust 函数要返回可能的多种类型，应该怎么写？**

**版本 0：固定返回类型** —— 只能返回那一个类型：

```rust
struct Atype;
struct Btype;
struct Ctype;
fn doit() -> Atype {
   let a = Atype;
   a
}
```

##### 10.3.1 办法一：用 enum 聚合（p249）

```rust
struct Atype;
struct Btype;
struct Ctype;
enum TotalType {
 A(Atype),    // 用变体把目标类型包起来
 B(Btype),
 C(Ctype),
}
fn doit(i: u32) -> TotalType {  // 返回枚举类型
 if i == 0 {
   let a = Atype;
   TotalType::A(a)    // 在这个分支中返回变体A
 } else if i == 1 {
   let b = Btype;
   TotalType::B(b)    // 在这个分支中返回变体B
 } else {
   let c = Ctype;
   TotalType::C(c)    // 在这个分支中返回变体C
 }
}
```

> **enum 常用于聚合类型。这些类型之间可以没有任何关系，用 enum 可以无脑 + 强行把它们揉在一起。**
> **enum 聚合类型是编码时已知的类型**——在聚合前需要知道待聚合类型的边界，**一旦定义完成，之后运行时就不能改动了，它是封闭类型集。**

##### 10.3.2 办法二：引入类型参数（p249）

```rust
struct Atype;
struct Btype;
struct Ctype;
fn doit<T>() -> T {
 let a = Atype;
 a
}
```

```
error[E0308]: mismatched types
--> src/lib.rs:6:3
 |
4 | fn doit<T>() -> T {
 |         -       - expected `T` because of return type
 |         |
 |         this type parameter
5 |   let a = Atype;
6 |   a
 |   ^ expected type parameter `T`, found `Atype`
 |
 = note: expected type parameter `T`
                    found struct `Atype`
```

> 「因为**这里这个类型参数 `T` 是在这个函数调用时指定，而不是在这个函数定义时指定的**。所以针对我们的需求，你没法在这里直接返回一个具体的类型代入 `T`。」

**改成 `T::new()`**：

```rust
struct Atype;
struct Btype;
struct Ctype;
impl Atype {
   fn new() -> Atype {
       Atype
   }
}
impl Btype {
   fn new() -> Btype {
       Btype
   }
}
impl Ctype {
   fn new() -> Ctype {
       Ctype
   }
}
fn doit<T>() -> T {
 T::new()
}
```

```
error[E0599]: no function or associated item named `new` found for type parameter
 --> src/main.rs:24:6
  |
23 | fn doit<T>() -> T {
  |         - function or associated item `new` not found for this type paramete
24 |   T::new()
  |      ^^^ function or associated item not found in `T`
```

**版本三：引入 trait 定义协议（p251）**：

```rust
struct Atype;
struct Btype;
struct Ctype;
trait TraitA {
   fn new() -> Self;    // TraitA中定义了new()函数
}
impl TraitA for Atype {
   fn new() -> Atype {
       Atype
   }
}
impl TraitA for Btype {
   fn new() -> Btype {
       Btype
   }
}
impl TraitA for Ctype {
   fn new() -> Ctype {
       Ctype
   }
}
fn doit<T: TraitA>() -> T {
 T::new()
}
fn main() {
   let a: Atype = doit::<Atype>();
   let b: Btype = doit::<Btype>();
   let c: Ctype = doit::<Ctype>();
}
```

> 「这个版本顺利通过编译。在这个示例中，我们认识到了**引入 trait 的必要性，就是让 Rustc 小助手知道我们在协议层面有一个 `new()` 函数，一旦类型参数被 trait 约束后，它就可以去 trait 中寻找协议定义的函数和方法**。」

##### 10.3.3 办法四：`impl Trait`（p252）

```rust
struct Atype;
struct Btype;
struct Ctype;
trait TraitA {}
impl TraitA for Atype {}
impl TraitA for Btype {}
impl TraitA for Ctype {}
fn doit() -> impl TraitA {  // 注意这一行的函数返回类型
 let a = Atype;
 a
 // 或
 // let b = Btype;
 // b
 // 或
 // let c = Ctype;
 // c
}
```

> 「可以看到，这种表达**非常简洁**，同一个函数签名可以返回多种不同的类型，**并且在函数定义时就可以返回具体的类型的实例**。**更重要的是消除了类型参数 `T`。**」

**但用 if 分支返回不同类型就不行（p253）**：

```rust
struct Atype;
struct Btype;
struct Ctype;
trait TraitA {}
impl TraitA for Atype {}
impl TraitA for Btype {}
impl TraitA for Ctype {}
fn doit(i: u32) -> impl TraitA {  
 if i == 0 {
   let a = Atype;
   a                    // 在这个分支中返回类型a
 } else if i == 1 {
   let b = Btype;
   b                    // 在这个分支中返回类型b
 } else {
   let c = Ctype;
   c                    // 在这个分支中返回类型c
 }
}
```

```
error[E0308]: `if` and `else` have incompatible types
 --> src/lib.rs:22:5
  |
17 |     } else if i == 1 {
  |  __________-
18 | |     let b = Btype;
19 | |     b
  | |     - expected because of this
20 | |   } else {
21 | |     let c = Ctype;
22 | |     c
  | |     ^ expected `Btype`, found `Ctype`
23 | |   }
  | |___- `if` and `else` have incompatible types
```

**用 `return` 也不行（p254）**：

```rust
struct Atype;
struct Btype;
struct Ctype;
trait TraitA {}
impl TraitA for Atype {}
impl TraitA for Btype {}
impl TraitA for Ctype {}
fn doit(i: u32) -> impl TraitA {
 if i == 0 {
   let a = Atype;
   return a;          // 这里用return语句直接从函数返回
 } else if i == 1 {
   let b = Btype;
   return b;
 } else {
   let c = Ctype;
   return c;
 }
}
```

```
error[E0308]: mismatched types
 --> src/lib.rs:19:12
  |
13 | fn doit(i: u32) -> impl TraitA {  // 这一行
  |                    ----------- expected `Atype` because of return type
...
19 |     return b
  |            ^ expected `Atype`, found `Btype`
```

> [!warning] 关键原理（必背）
> 「**原来问题在于，`impl TraitA` 作为函数返回值这种语法，其实也只是指代某一种类型而已，而这种类型是在函数体中由返回值的类型来自动推导出来的。** 例子中，Rustc 小助手遇到 `Atype` 这个分支时，**就已经确定了函数返回类型为 `Atype`**，因此当它分析到后面的 `Btype` 分支时，就发现类型不匹配了。」
> → **`impl Trait` 是「编译期单态化」，一个函数只能对应一个具体返回类型。**

##### 10.3.4 办法五：trait object（`dyn Trait`）+ `Box`（p255）

```rust
struct Atype;
struct Btype;
struct Ctype;
trait TraitA {}
impl TraitA for Atype {}
impl TraitA for Btype {}
impl TraitA for Ctype {}
fn doit(i: u32) -> dyn TraitA { // 注意这里的返回类型换成了 dyn TraitA
 if i == 0 {
   let a = Atype;
   return a
 } else if i == 1 {
   let b = Btype;
   return b
 } else {
   let c = Ctype;
   return c
 }
}
```

```
error[E0746]: return type cannot have an unboxed trait object
 --> src/lib.rs:13:20
  |
13 | fn doit(i: u32) -> dyn TraitA {
  |                    ^^^^^^^^^^ doesn't have a size known at compile-time
  |
help: return an `impl Trait` instead of a `dyn Trait`, if all returned values are
  |
13 | fn doit(i: u32) -> impl TraitA {
  |                    ~~~~
help: box the return type, and wrap all of the returned values in `Box::new`
  |
13 ~ fn doit(i: u32) -> Box<dyn TraitA> {
14 |   if i == 0 {
15 |     let a = Atype;
16 ~     return Box::new(a)
17 |   } else if i == 1 {
18 |     let b = Btype;
19 ~     return Box::new(b)
20 |   } else {
21 |     let c = Ctype;
22 ~     return Box::new(c)
```

> [!note] 这段提示很经典（原文）
> 「它说 **`dyn TraitA` 编译时尺寸未知**。`dyn trait` **确实不是一个固定尺寸类型**。然后给出了第一个建议：你可以用 `impl TraitA` 来解决，**前提是所有分支返回同一类型**。随后给出了第二个建议，**你可以用 `Box` 把 `dyn TraitA` 包起来**。」
> （👨‍🏫：有没有 ChatGPT 的即时感，聪明得不太像一个编译器。）

**最终版本（p257）**：

```rust
struct Atype;
struct Btype;
struct Ctype;
trait TraitA {}
impl TraitA for Atype {}
impl TraitA for Btype {}
impl TraitA for Ctype {}
fn doit(i: u32) -> Box<dyn TraitA> {
   if i == 0 {
       let a = Atype;
       Box::new(a)
   } else if i == 1 {
       let b = Btype;
       Box::new(b)
   } else {
       let c = Ctype;
       Box::new(c)
   }
}
```

> [!abstract] 为什么这里必须用 `Box<T>`（必背）
> - **`Box<T>` 的作用是可以保证获得里面值的所有权，必要的时候会进行内存的复制，比如把栈上的值复制到堆中去。一旦值到了堆中，就很容易掌握到它的所有权。**
> - 具体到本例：**因为 `a`、`b`、`c` 都是函数中的局部变量，这里如果返回引用 `&dyn TraitA` 的话是万万不能的，因为违反了所有权规则**。而 `Box<T>` 就能满足这里的要求。
> - （`Box<T>` 在**智能指针**一讲（第 12 讲）中继续讲解。）
>
> 「这里我们引入了一个新的东西 `Box<T>`……**我希望你可以用一点时间来回顾一下整个推导过程，这次令人印象深刻的类型「体操」值得我们多品味几次。**」

##### 10.3.5 利用 trait object 传参（p258）

**`impl trait` 版**：

```rust
struct Atype;
struct Btype;
struct Ctype;
trait TraitA {}
impl TraitA for Atype {}
impl TraitA for Btype {}
impl TraitA for Ctype {}
fn doit(x: impl TraitA) {}
// 等价于
// fn doit<T: TraitA>(x: T) {}
fn main() {
   let a = Atype;
   doit(a);
   let b = Btype;
   doit(b);
   let c = Ctype;
   doit(c);
}
```

**`dyn trait` 版**：

```rust
struct Atype;
struct Btype;
struct Ctype;
trait TraitA {}
impl TraitA for Atype {}
impl TraitA for Btype {}
impl TraitA for Ctype {}
fn doit(x: &dyn TraitA) {}  // 注意这里用了引用形式 &dyn TraitA
fn main() {
   let a = Atype;
   doit(&a);
   let b = Btype;
   doit(&b);
   let c = Ctype;
   doit(&c);
}
```

> [!abstract] `impl trait` vs `dyn trait`（**必背对比表**）
> | | `impl Trait`（静态分发） | `dyn Trait`（动态分发） |
> |---|---|---|
> | 机制 | **编译器静态展开，即编译时具化（单态化）**，展开成 `doit_a(Atype)` / `doit_b(Btype)` / `doit_c(Ctype)` 三个版本 | **`dyn TraitA` 自己就是一个类型**，相当于一个**代理类型**，**在运行时代理相关类型及调用对应方法** |
> | 性能 | **一步到位调用对应函数，更快** | **调用方法时需要多跳转一次，要慢一点** |
> | 体积 | **会使编译出来的内容体积增大** | **不会** |
> | 适用场合 | **目前只能用于函数参数和函数返回值两处**；其他静态展开场景得用类型参数形式 | **本身是非固定尺寸类型，能应用于更多场合**（如装进集合） |
> | 共性 | **二者都是消除类型参数的办法** |

##### 10.3.6 与 enum 的对比：开放类型集 vs 封闭类型集（p260）

> [!note] 核心区别（**对库的提供者非常重要**）
> | | enum | `impl trait` / `dyn trait` |
> |---|---|---|
> | 类型集性质 | **封闭类型集**（编码时已知，定义后不能改） | **开放类型集** |
> | 扩展性 | **库的使用者没办法对库的 enum 进行扩展**（不鼓励修改库代码） | **只要对新的类型实现 trait，就可以传入使用了 `impl trait` 或 `dyn trait` 的函数，其函数签名不用变** |
>
> 「**用 `impl trait` 或 `dyn trait` 就可以让接口具有可扩展性。用户只需要给他们的类型实现你的库提供的 trait，就可以代入库的接口使用了。**」

##### 10.3.7 利用 trait object 将不同的类型装进集合里（p261）

```rust
struct Atype;
struct Btype;
struct Ctype;
trait TraitA {}
impl TraitA for Atype {}
impl TraitA for Btype {}
impl TraitA for Ctype {}
fn main() {
   let a = Atype;
   let b = Btype;
   let c = Ctype;
   
   let v = vec![a, b, c];
}
```

```
error[E0308]: mismatched types
 --> src/main.rs:19:21
  |
19 |     let v = vec![a, b, c];
  |                     ^ expected `Atype`, found `Btype`
```

**用 trait object「绕」过限制**：

```rust
struct Atype;
struct Btype;
struct Ctype;
trait TraitA {}
impl TraitA for Atype {}
impl TraitA for Btype {}
impl TraitA for Ctype {}
fn main() {
   let a = Atype;
   let b = Btype;
   let c = Ctype;
   let v: Vec<&dyn TraitA> = vec![&a, &b, &c];
}
```

> 「成功了，**不同类型的实例（实际是实例的引用）竟然被放进了同一个 Vec 中**，强大！你可以自己尝试一下，将不同类型的实例放入 `HashMap` 中。」

##### 10.3.8 哪些 trait 能用作 trait object？（对象安全 object safety）（p262）

> [!note] 规则
> **只有满足对象安全（object safety）的 trait 才能被用作 trait object。** Rust 参考手册有详细规则（比较复杂），这里了解常用模式即可。

**安全的 trait object**：

```rust
trait TraitA {
   fn foo(&self) {}
   fn foo_mut(&mut self) {}
   fn foo_box(self: Box<Self>) {}
}
```

**不安全的 trait object**：

```rust
trait NotObjectSafe {
   const CONST: i32 = 1;  // 不能包含关联常量
   fn foo() {}  // 不能包含这样的关联函数
   fn selfin(self); // 不能将Self所有权传入
   fn returns(&self) -> Self; // 不能返回Self
   fn typed<T>(&self, x: T) {} // 方法中不能有类型参数
}
```

> [!warning] 简单记住两种场景
> 1. **不要在 trait 里面定义构造函数，比如 `new` 这种返回 `Self` 的关联函数**——「**你可以发现，确实在整个 Rust 生态中都没有将构造函数定义在 trait 中的习惯**」；
> 2. **trait 里面尽量定义传引用 `&self` 或 `&mut self` 的方法，而不要定义传值 `self` 的方法。**
>
> 「**以 `dyn trait` 使用的场景可能是少数。所以你可以在遇到编译器报错的时候再回头来审视 trait 定义得是否合理。大部分情况下可以放心使用。**」

> [!info] 作者的补充（对象安全原理）
> 读者「-」问「为什么是安全的，为什么是不安全的？」→ **作者回复：**「这里面的设计原理确实比较 dirty 了」，并给出三篇参考：
> - `https://rustcc.cn/article?id=e80a98d7-4adb-4d39-bf0a-4e079bcb1835`
> - `https://segmentfault.com/a/11900000022104780`（**注：语料中此链接显示为此形式，疑有截断**）
> - `https://rust-lang.github.io/rfcs/0255-object-safety.html`

#### 10.4 小结（p263）

- **使用带类型参数的 trait 实现了其他语言中函数重载的功能**。「看起来途径有点曲折，但是带给了我们一条全新的思路：**以往的语言必须给自身添加各种特性来满足用户的要求，在 Rust 中，用好 trait 就能搞定。**」
  → 「**随着时间的发展，它不会像 C++、Java 那样永不停歇地添加可能会导致组合爆炸的新特性，而让自身越来越臃肿。**」
- **带类型参数的 trait 与关联类型之间并不存在绝对优势的一方，在合适的场景下选择合适的方案是最重要的。**
- 通过「如何让一个 Rust 函数返回可能的多种类型」这一问题，**推导出了引入 trait object 方案的必要性**——「整个推导过程比较曲折，同时也是对 Rust 类型系统的一次精彩探索。」
- **类型系统（类型 + trait）是 Rust 的大脑**。

#### 10.5 思考题（p265）

> [!question] 请谈谈在函数参数中传入 `&dyn TraitA` 与 `Box<dyn TraitA>` 两种类型的区别。

**答案（作者认可）**：

| 读者 | 答案 |
|---|---|
| **鸠摩智** | **`&dyn TraitA` 没有所有权，而 `Box<dyn TraitA>` 有所有权。**（作者：「对的」） |
| **-Hedon🍭** | **`&dyn TraitA` 是借用，`Box<dyn TraitA>` 会转移所有权。** 并给出实测： |
| **PEtFiSh** | **`&dyn TraitA` 是实现了 TraitA 的类型的对象的引用，`Box<dyn Trait>` 则获取了该对象的所有权。**（作者补充：**「在具体实现上，`dyn TraitA` 本身会构建一个 virtual table 进行代理过渡」**，参考 `https://docs.rs/vptr/latest/vptr/`） |
| **哄哄**（作者「真不错👍」） | 实践建议：**Rust 生命周期的独特设计……一般来说，我们应该在传入参数的时候用 `&dyn T`，传出结果用 `Box<dyn T>`。** |

**验证代码**：

```rust
fn doit3(t1: &dyn TraitA, t2: Box<dyn TraitA>) {
   println!("{:?}", t1);
   println!("{:?}", t2)
}
fn main() {
   let a = AType;
   let b = BType;
   doit3(&a, Box::new(b));
   println!("{:?}", a);
   println!("{:?}", b);
}
```
```
error[E0382]: borrow of moved value: `b`
 --> examples/trait_object.rs:29:22
  |
26 |     let b = BType;
  |         - move occurs because `b` has type `BType`, which does not implement the `Cop
y` trait
27 |     doit3(&a, Box::new(b));
  |                        - value moved here
28 |     println!("{:?}", a);
29 |     println!("{:?}", b);
  |                      ^ value borrowed here after move
```

> [!info] 补充考点：`&'static dyn TraitA` 能编译但要小心（作者详答）
> 读者 Ransang 试出 `fn doit(i: u32) -> &'static dyn TraitA { return &Atype ... }` **能编译通过**（裸 `&dyn TraitA` 会报 `error[E0106]: missing lifetime specifier`）。
> **作者回复（重要）**：
> - 「**`'static` 生命期是整个程序的持续时间。当你在类型前面加上 `'static` 时，你告诉 Rust 编译器这个引用应该在整个程序运行期间都有效。**」
> - 「**但是这并不意味着你可以返回一个指向局部变量的 `'static` 引用。这是因为局部变量在函数返回时就会被销毁**，所以任何指向它们的引用在函数返回后都将变得无效。」
> - 「**这个 `'static` 告诉 Rust 编译器这个引用应该在整个程序运行期间都有效，于是 Rust 就信了，即使实际上这是不可能的，所以还是要用 `Box`。从这一点也能看出 Rust 编译器也不完美。**」
> - 「**第 20 讲会讲生命期的概念，但是也不会特别深入。初学 Rust 的时候，先不用花大量时间在这上面。**」

> [!note] 读者「老大」的质疑（作者解释）
> 「不要在 trait 里面定义构造函数（如 `new`）」与上面 `trait TraitA { fn new() -> Self; }` 的例子似乎矛盾。
> **作者回复：「上面的例子主要是为了展现可能出现的写法。后面的说明加入了 object safety 的因素，以及社区的约定，所以看起来好像不一致，实际是一致的。」**

### 11｜常见 trait 解析：标准库中的常见 trait 应该怎么用？（p270）

> [!abstract] 本讲主线
> 标准库中包含大量 trait 定义，**甚至 Rust 自身的某些语言特性就是在这些 trait 的帮助下实现的**。这些 trait 和标准库里的各种类型一起，**构成了整个 Rust 生态的根基，只有了解它们才算真正了解 Rust**。
> 注：**本讲大量代码来自 *Tour of Rust's Standard Library Traits***，作者加了必要的注解和分析。

> [!tip] 通用原则（p276 原话）
> **Rust 的类型能够自动被 `derive` 的条件是：它里面的每个元素都能被 `derive`。** 例如结构体里每个字段都是 `i32`，而 `i32` 在标准库里已实现 `Debug`，所以可以直接在 `Point` 上 `derive`。**这个原则适用于所有 trait。**

#### 11.1 `Default`（p270）

```rust
trait Default {
   fn default() -> Self;
}
```

```rust
struct Color(u8, u8, u8);
impl Default for Color {
   // 默认颜色是黑色 (0, 0, 0)
   fn default() -> Self {
       Color(0, 0, 0)
   }
}
fn main() {
   let color = Color::default();
   // 或
   let color: Color = Default::default();
}
```

**其他用到 `Default` 的地方**：

```rust
fn paint(color: Option<Color>) {
   // 如果没有颜色参数传进来，就用默认颜色
   let color = color.unwrap_or_default();
   // ...
}
// 由于default()是在trait中定义的关联函数，因此可方便的由类型参数调用
fn guarantee_length<T: Default>(mut vec: Vec<T>, min_len: usize) -> Vec<T> {
   for _ in 0..min_len.saturating_sub(vec.len()) {
       vec.push(T::default());  // 这里用了 T::default() 这种形式
   }
   vec
}
```

**`#[derive(Default)]` + 部分更新语法（p272）**：

```rust
#[derive(Default)]
struct Color {
   r: u8,
   g: u8,
   b: u8,
}
impl Color {
   fn new(r: u8, g: u8, b: u8) -> Self {
       Color {
           r,
           g,
           b,
       }
   }
}
impl Color {
   fn red(r: u8) -> Self {
       Color {
           r,
           ..Color::default()    // 注意这一句
       }
   }
   fn green(g: u8) -> Self {
       Color {
           g,
           ..Color::default()    // 注意这一句
       }
   }
   fn blue(b: u8) -> Self {
       Color {
           b,
           ..Color::default()    // 注意这一句
       }
   }
}
```

> [!note] 关键细节（必背）
> 「**前面讲过，如果是 struct，还可以使用部分更新语法，这个时候其实是 `Default` 在发挥作用。**」
> **`#[derive()]` 里面出现的这个 `Default` 不是 trait，它是一个同名的派生宏**。这种派生宏标注帮我们实现了 `Default` trait。**Rustc 能正确区分 `Default` 到底是宏还是 trait，因为它们出现的位置不一样。**
> **为什么能自动实现？因为 `Color` 里面的类型是基础类型 `u8`，而 `u8` 实现了 `Default`（默认值为 0）。**

```rust
#[derive(Default)]
struct Color {
   r: u8,
   g: u8,
   b: u8
}
#[derive(Default)]
struct Color2(u8, u8, u8);
```

#### 11.2 `Display`（p273）

```rust
trait Display {
   fn fmt(&self, f: &mut Formatter<'_>) -> Result;
}
```

- **`Display` 对应于格式化符号 `"{}"`**（如 `println!("{}", s)`），**用于决定一个类型如何显示**，其实就是把类型转换成字符串表达。
- **`Display` 需要我们自己手动去实现**（标准库**没有**提供 Display 宏）。

```rust
use std::fmt;
#[derive(Default)]
struct Point {
   x: i32,
   y: i32,
}
// 为Point实现 Display
impl fmt::Display for Point {
   // 实现唯一的fmt方法，这里定义用户自定义的格式
   fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
       write!(f, "({}, {})", self.x, self.y)  // write!宏向stdout写入
   }
}
fn main() {
   println!("origin: {}", Point::default());
   // 打印出 "origin: (0, 0)"
   // 在 format! 中用 "{}" 将类型表示/转换为 String
   let stringified = format!("{}", Point::default());
   assert_eq!("(0, 0)", stringified); // ✅
}
```

#### 11.3 `ToString`（p274）

```rust
trait ToString {
   fn to_string(&self) -> String;
}
```

**标准库的总实现（blanket implementation，第 9 讲提到过）**：

```rust
impl<T: Display> ToString for T
```

> [!note] 核心结论
> **凡是实现了 `Display` 的就实现了 `ToString`。** 二者本质一样（把类型转换成字符串表达），**区别：`Display` 侧重于展现，`ToString` 侧重于类型转换**。

```rust
#[test] // ✅
fn display_point() {
   let origin = Point::default();
   assert_eq!(format!("{}", origin), "(0, 0)");
}
#[test] // ✅
fn point_to_string() {
   let origin = Point::default();
   assert_eq!(origin.to_string(), "(0, 0)");
}
#[test] // ✅
fn display_equals_to_string() {
   let origin = Point::default();
   assert_eq!(format!("{}", origin), origin.to_string());
}
```

```rust
let s = format!("{}", obj);
// 或
let s = obj.to_string();
```

#### 11.4 `Debug`（p275）

| 对比 | `Debug` | `Display` |
|---|---|---|
| 配对格式 | **`"{:?}"`**（还有美化版 **`"{:#?}"`**） | **`"{}"`** |
| 用途 | **调试打印**，**给程序员看** | 给最终用户看 |
| 排版信息 | **比 `Display` 要多一点**；`{:#?}` 把类型打印得更结构化（如 json 结构展开） | — |
| 如何获得 | **用 `#[derive(Debug)]` 宏自动生成**（一般不需要手写） | **必须手动实现**（std 没有提供 Display 宏） |

#### 11.5 `PartialEq` 和 `Eq`（p276）

```rust
#[derive(Debug)]
struct Point {
   x: i32,
   y: i32,
}
```

| 性质 | 含义 |
|---|---|
| **对称性（symmetry）** | `a == b` 导出 `b == a` |
| **传递性（transitivity）** | `a == b && b == c` 导出 `a == c` |
| **自反性** | **对所有 `a` 都有 `a == a`**（`Eq` 在 `PartialEq` 基础上额外添加） |

> [!warning] 核心考点：浮点数只有 `PartialEq`，没有 `Eq`
> **最典型的就是 Rust 中的浮点数只实现了 `PartialEq`，没实现 `Eq`**——因为**根据 IEEE 的规范，浮点数中存在一个 `NaN`，它不等于自己，即 `NaN ≠ NaN`**。
> **对整数来说，`PartialEq` 和 `Eq` 都实现了。**
> **`Eq` 定义为 `PartialEq` 的 subtrait**（第 9 讲约束依赖）。

```rust
#[derive(PartialEq, Debug)]    // 注意这一句
struct Point {
   x: i32,
   y: i32,
}
fn example_assert(p1: Point, p2: Point) {
   assert_eq!(p1, p2);        // 比较
}
fn example_compare_collections<T: PartialEq>(vec1: Vec<T>, vec2: Vec<T>) {
   if vec1 == vec2 {    // 比较
       // some code
   } else {
       // other code
   }
}
```

#### 11.6 `PartialOrd` 和 `Ord`（p277）

- **`PartialOrd` 在 `PartialEq`（只判断相等/不相等）基础上，进一步判断小于、小于等于、大于、大于等于** —— **「它就是为排序功能准备的」**。
- **`PartialOrd` 被定义为 `PartialEq` 的 subtrait**；**`Ord` 定义为 `Eq + PartialOrd` 的 subtrait**。
- 「**如果我们为一个类型实现了 `Ord`，那么对那个类型的所有值，我们可以做出一个严格的总排序**，比如 `u8`，我们可以严格地从 0 排到 255。」
- **同样的，浮点数实现了 `PartialOrd`，但是没实现 `Ord`。**

```rust
#[derive(PartialEq, PartialOrd)]
struct Point {
   x: i32,
   y: i32,
}
#[derive(PartialEq, PartialOrd)]
enum Stoplight {
   Red,
   Yellow,
   Green,
}
```

**`Ord` 的实际用途（p278）**：

```rust
use std::collections::BTreeSet;
#[derive(Ord, PartialOrd, PartialEq, Eq)]  // 注意这一句，4个都写上
struct Point {
   x: i32,
   y: i32,
}
fn example_btreeset() {
   let mut points = BTreeSet::new();
   points.insert(Point { x: 0, y: 0 }); // 作key值插入
}
// 实现了Ord trait的类型的集合，可调用 .sort() 排序方法
fn example_sort<T: Ord>(mut sortable: Vec<T>) -> Vec<T> {
   sortable.sort();
   sortable
}
```

> [!note] 关键结论
> **由于 `Ord` 严格的顺序性，如果一个类型实现了 `Ord`，那么这个类型可以被用作 `BTreeMap` 或 `BTreeSet` 的 key。**
> **`BTreeMap`、`BTreeSet`：相对于 `HashMap` 和 `HashSet`，是两种可排序结构。**

> [!info] 读者提问 / 作者回复
> Q：能否只写 `Ord` 和 `Eq`？（`Ord` 是 `PartialOrd` 的超集，`Eq` 是 `PartialEq` 的超集，编译器应该能判断）
> **A（作者）：不能，Rust 编译器就是要让你多写一点……主要是怕你滥用。**

#### 11.7 运算符重载：`Add`（p278）

```rust
trait Add<Rhs = Self> {
   type Output;
   fn add(self, rhs: Rhs) -> Self::Output;
}
```

> `Add` **带一个类型参数 `Rhs`（可以是任意名字，默认类型是 `Self`），一个关联类型 `Output`，一个方法 `add()`**。

```rust
struct Point {
   x: i32,
   y: i32,
}
// 为 Point 类型实现 Add trait，这样两个Point实例就可以直接相加
impl Add for Point {
   type Output = Point;
   fn add(self, rhs: Point) -> Point {
       Point {
           x: self.x + rhs.x,
           y: self.y + rhs.y,
       }
   }
}
fn main() {
   let p1 = Point { x: 1, y: 2 };
   let p2 = Point { x: 3, y: 4 };
   let p3 = p1 + p2; // 这里直接用+号作用在两个Point实例上
   assert_eq!(p3.x, p1.x + p2.x); // ✅
   assert_eq!(p3.y, p1.y + p2.y); // ✅
}
```

> **「Rust 标准库提供了一套完整的与运算符对应的 trait」，可以在标准库文档中找到可重载的运算符。**

#### 11.8 `Clone`（p279）

```rust
trait Clone {
   fn clone(&self) -> Self;
}
```

```rust
#[derive(Clone)]
struct Point {
   x: u32,
   y: u32,
}
```

- **这个 trait 给目标类型提供了 `clone()` 方法用来完整地克隆实例**。
- **通过方法签名可以看到方法使用的是实例的不可变引用 `&self`。**
- **因为每一个字段（`u32`）都实现了 `Clone`，所以通过 derive 自动为 `Point` 实现了 `Clone`。**

**两种使用场景（p280）**：

1. **已经拿到实例的所有权，clone 一份生成一个新的所有权并被局部变量所持有**；
2. **只拿到一个实例的引用，想拿到它的所有权**——如果这个类型实现了 `Clone`，那么就可以 clone 一份拿到所有权。

> [!note] 关键认知（必背）
> - **`clone()` 是对象的深度拷贝**，可能会有比较大的额外负载，但大多数情况其实还好。
> - 「**不要担心在 Rust 中使用 `clone()`，先把程序功能跑通最重要。Rust 的代码，性能一般都不会太差，毕竟起点很高。**」
> - **浅拷贝** = 按值拷贝一块连续的内存，**只复制一层，不会去深究这个值里面是否有到其它内存资源的引用**；**深拷贝**会**把这些引用对象递归全部拷贝**。
> - 「**在 Rust 生态的代码中，我们经常看到 `clone()`。为什么呢？因为它把对实例引用的持有转换成了对对象所有权的持有。一旦我们拿到了所有权，很多代码写起来就比较轻松了。**」

#### 11.9 `Copy`（p281）

```rust
trait Copy: Clone {}
```

- **定义为 `Clone` 的 subtrait，并且不包含任何内容，仅仅是一个标记（marker）**。
- **我们不能自己为自定义类型实现这个 trait**：

```rust
impl Copy for Point {} // 这是不行的
```

- **但 Rust 标准库提供了 `Copy` 过程宏**，可以自动为目标类型实现 `Copy`：

```rust
#[derive(Copy, Clone)]
struct SomeType;
```

> **因为 `Copy` 是 `Clone` 的 subtrait，所以理所当然要把 `Clone` trait 也一起实现，我们在这里一次性 derive 过来。**

**对含 `Vec` 的类型实现 Copy 会报错（p282）**：

```rust
#[derive(Copy, Clone, Debug)]
struct Atype {
   num: u32,
   a_vec: Vec<u32>,    // 动态数组资源在堆内存中
}
```

```
error[E0204]: the trait `Copy` cannot be implemented for this type
--> src/main.rs:1:10
 |
1 | #[derive(Copy, Clone, Debug)]
 |          ^^^^
...
4 |     a_vec: Vec<u32>,    // 动态数组资源在堆内存中
 |     --------------- this field does not implement `Copy`
```

> [!warning] 原因（必背）
> 「**它说动态数组字段 `a_vec` 没有实现 `Copy` trait，所以你不能对 `Atype` 实现 `Copy` trait。原因也好理解，`Vec` 是一种所有权结构，如果你在它上面实现了 `Copy`，那再赋值的时候，就会出现对同一份资源的两个指向，冲突了！**」

**`clone()` 深拷贝示例**：

```rust
#[derive(Clone, Debug)]
struct Atype {
   num: u32,
   a_vec: Vec<u32>,    // 动态数组资源在堆内存中
}
fn main() {
   let a = Atype {
       num: 100, 
       a_vec: vec![10, 20, 30],
   };
   let mut b = a.clone();  // 克隆，也将堆内存中的Vec资源部分克隆了一份
   b.num = 200;            // 更改b的值
   b.a_vec[0] = 11;
   b.a_vec[1] = 21;
   b.a_vec[2] = 31;
   
   println!("{a:?}");  // 对比两份值
   println!("{b:?}");
}
// 输出 
Atype { num: 100, a_vec: [10, 20, 30] }
Atype { num: 200, a_vec: [11, 21, 31] }
```

**`Copy` 语义 vs `move` 语义（p283）**：

```rust
#[derive(Clone)]
struct Point {
   x: u32,
   y: u32,
}
fn main() {
 let a = Point {x: 10, y: 10};
 let b = a; // 这里发生了所有权move，a在后续不能使用了
}
```

```rust
#[derive(Copy, Clone)]
struct Point {
   x: u32,
   y: u32,
}
fn main() {
 let a = Point {x: 10, y: 10};
 let b = a; // 这里发生了复制，a在后续可以继续使用
 let c = a; // 这里又复制了一份，这下有3份了
}
```

> [!abstract] 核心考点：**为什么自定义类型默认不实现 `Copy`？**（作者原话，必背）
> 「你可能会问，`Point` 结构体里面的字段其实全都是固定尺寸的，并且 `u32` 是 copy 语义的，按理说 `Point` 也是编译时已知固定尺寸的，**为什么它默认不实现 copy 语义呢**？
> **这其实是 Rust 设计者故意这么做的。因为 `Copy` trait 其实关联到赋值语法，仅仅从这个语法（`let a = b;`），很难一下子看出来这到底是 copy 还是 move，它是一种隐式行为。**
> **而在所有权的第一设计原则框架下，Rust 默认选择了 move 语义。** 所以方便起见，**Rust 设计者就只让最基础的那些类型，比如 `u32`、`bool` 等具有 copy 语义。而用户自定义的类型，一概默认 move 语义。** 如果用户想给自定义类型赋予 copy 语义内涵，那么**他需要显式地在那个类型上添加 `Copy` 的 derive**。」
> → 「**仔细体会一下，现在你知道我们在第 2 讲里面讲到的复制与移动的语义区别根源在哪里了吧！**」

> [!note] 为什么 `Copy` 定义为 `Clone` 的 subtrait（而不是反过来）—— 设计哲学
> - **显式地留下足迹，是 Rust 语言设计重要的哲学之一**：
>   - 一个类型实现了 `Clone` 后，**需要显式地调用 `.clone()` 方法**才会导致对象克隆，**这就在代码里面留下了足迹**；
>   - 而如果一个类型实现了 `Copy`，那么**它在用 `=` 号对实例再赋值的时候就发生了复制，这里缺少了附加的足迹**——「**这就为潜在的 Bug 以及性能的降低埋下了隐患，并且由于没有附加足迹，导致后面再回头来审查的时候非常困难**」。
>   - 「试想，如果是 `.clone()`，那么我们**只需要用代码搜索工具搜索代码哪些地方出现了 clone 函数就可以了**。这个设计，在 `Option<T>` 和 `Result<T, E>` 的 `unwrap()` 系列函数上也有体现。」
> - **Rust 鼓励优先使用 `Clone` 而不鼓励使用 `Copy`**，于是**让开发者在 derive `Copy` 的时候，也必须 derive `Clone`，相当于多打了几个字符，多付出了一点代价**。
> - 另一个原因：**`Clone` 和 `Copy` 在本质上其实是一样的，都是内存的按位复制，只是复制的规则有一些区别。**

#### 11.10 `ToOwned`（p285）

> **`ToOwned` 相当于是 `Clone` 更宽泛的版本。`ToOwned` 给类型提供了一个 `to_owned()` 方法，可以将引用转换为所有权实例。**

```rust
let a: &str = "123456";
let s: String = a.to_owned();
```

> 常见的例子如上；**通过查看标准库和第三方库接口文档，你可以确定有没有实现这个 trait。**

#### 11.11 `Deref`（p285）

> [!note] 定义
> **`Deref` trait 可以用来把一种类型转换成另一种类型，但是要在引用符号 `&`、点号操作符 `.` 或其他智能指针的触发下才会产生转换。**

| 转换 | 原因 |
|---|---|
| **`&String` → `&str`**（回顾第 4 讲） | 因为 **`String` 类型实现了 `Deref` trait** |
| **`&Vec<T>` → `&[T]`** | 因为 **`Vec<T>` 实现了 `Deref`** |

> 「**到这里，Rust 里很多魔法就开始揭开神秘面纱了。有了这些 trait 以及在各种类型上的实现，Rust 让我们可以写出顺应直觉、赏心悦目、功能强大的代码。**」

> [!warning] 不要滥用
> 「这里需要提醒你一下，**有人尝试用 `Deref` 机制去实现 OOP 继承，但是那是徒劳和不完整的**。」（作者给了相关链接）

#### 11.12 `Drop`（p287）

```rust
trait Drop {
   fn drop(&mut self);
}
```

- **`Drop` trait 用于给类型做自定义垃圾清理（回收）。**
- **实现了这个 trait 的类型的实例在走出作用域的时候，触发调用 `drop()` 方法，这个调用发生在这个实例被销毁之前。**

```rust
struct A;
impl Drop for A {
 fn drop(&mut self){
   // 可以尝试在这里打印点东西看看什么时候调用
 }
}
```

> **一般来说，我们不需要为自己的类型实现这个 trait**，除非遇到特殊情况——**比如我们要调用外部的 C 库函数，然后在 C 那边分配了资源，由 C 库里的函数负责释放，这个时候我们就要在 Rust 的包装类型（对 C 库中类型的包装）上实现 `Drop`，并调用那个 C 库中释放资源的函数。**
> **课程最后两讲 FFI 编程中，你会看到 `Drop` 的具体使用。**

#### 11.13 闭包相关 trait：`FnOnce`、`FnMut`、`Fn`（p287）

```rust
trait FnOnce<Args> {
   type Output;
   fn call_once(self, args: Args) -> Self::Output;
}
trait FnMut<Args>: FnOnce<Args> {
   fn call_mut(&mut self, args: Args) -> Self::Output;
}
trait Fn<Args>: FnMut<Args> {
   fn call(&self, args: Args) -> Self::Output;
}
```

> [!note] 核心机制（必背）
> - **闭包就是一种能捕获上下文环境变量的函数**，「虽然说它是一种函数，但是不通过 `fn` 进行定义。**在 Rust 中，并不把这个闭包的类型处理成 `fn` 这种函数指针类型，而是有单独的类型定义。**」
> - **闭包的类型是由 Rust 编译器在编译时确定的**，并且在确定类型的时候要**根据这个闭包捕获上下文环境变量时的行为**来确定。
> - **三种行为（⚠️ 所有权三态再现）→ 对应三个 trait**：

| 行为 | 对应 trait |
|---|---|
| **获取了上下文环境变量的所有权** | **`FnOnce`** |
| **只获取了上下文环境变量的 `&mut` 引用** | **`FnMut`** |
| **只获取了上下文环境变量的 `&` 引用** | **`Fn`** |

> 「这三种不同类型的闭包，**具体类型形式我们不知道，Rust 没有暴露给我们**。但是 Rust 给我们暴露了 `FnOnce`、`FnMut`、`Fn` 这 3 个 trait，就刚好对应于那三种类型。**结合我们前面讲到的 trait object，就能在我们的代码中对那些类型进行描述了。**」

**`FnOnce` —— 只能被调用一次（p289）**：

```rust
fn main() {
   let range = 0..10;
   let get_range_count = || range.count();
   assert_eq!(get_range_count(), 10); // ✅
   get_range_count(); // ❌
}
```

**`FnMut` —— 能被调用多次，且能修改上下文环境变量的值（p289）**：

```rust
fn main() {
   let nums = vec![0, 4, 2, 8, 10, 7, 15, 18, 13];
   let mut min = i32::MIN;
   let ascending = nums.into_iter().filter(|&n| {
       if n <= min {
           false
       } else {
           min = n;  // 这里修改了环境变量min的值
           true
       }
   }).collect::<Vec<_>>();
   assert_eq!(vec![0, 4, 8, 10, 15, 18], ascending); // ✅
}
```

> 「**`FnMut` 代表的闭包类型能被调用多次，并且能修改上下文环境变量的值，不过有一些副作用，在某些情况下可能会导致错误或者不可预测的行为。**」

**`Fn` —— 能被调用多次，对上下文环境变量没有副作用（p289）**：

```rust
fn main() {
   let nums = vec![0, 4, 2, 8, 10, 7, 15, 18, 13];
   let min = 9;
   let greater_than_9 = nums.into_iter().filter(|&n| n > min).collect::<Vec<_>>();
   assert_eq!(vec![10, 15, 18, 13], greater_than_9); // ✅
}
```

**`fn` 函数指针（不需要捕获环境变量的场景）（p290）**：

```rust
fn add_one(x: i32) -> i32 {
   x + 1
}
fn main() {
   let mut fn_ptr: fn(i32) -> i32 = add_one;  // 注意这里的类型定义
   assert_eq!(fn_ptr(1), 2); // ✅
   
   // 如果一个闭包没有捕捉环境变量，它可以通过类型转换转成 fn 类型
   fn_ptr = |x| x + 1; // same as add_one
   assert_eq!(fn_ptr(1), 2); // ✅
}
```

#### 11.14 `From<T>` 和 `Into<T>`（p290）

```rust
trait From<T> {
   fn from(T) -> Self;
}
trait Into<T> {
   fn into(self) -> T;
}
```

- **`From<T>` 可以把类型 `T` 转为自己，而 `Into<T>` 可以把自己转为类型 `T`。它们是互逆的 trait。**
- **「实际上，Rust 只允许我们实现 `From<T>`，因为实现了 `From` 后，自动就实现了 `Into`」**——标准库里的总实现：

```rust
impl<T, U> Into<U> for T
where
   U: From<T>,
{
   fn into(self) -> U {
       U::from(self)
   }
}
```

**两种等价的约束与使用（p291）**：

```rust
fn function<T>(t: T)
where
   // 下面这两种约束是等价的
   T: From<i32>,
   i32: Into<T>
{
   // 等价
   let example: T = T::from(0);
   let example: T = 0.into();
}
```

**具体例子**：

```rust
struct Point {
   x: i32,
   y: i32,
}
impl From<(i32, i32)> for Point {    // 实现从(i32, i32)到Point的转换
   fn from((x, y): (i32, i32)) -> Self {
       Point { x, y }
   }
}
impl From<[i32; 2]> for Point {      // 实现从[i32; 2]到Point的转换
   fn from([x, y]: [i32; 2]) -> Self {
       Point { x, y }
   }
}
fn example() {
   // 使用from()转换不同类型
   let origin = Point::from((0, 0));
   let origin = Point::from([0, 0]);
   // 使用into()转换不同类型
   let origin: Point = (0, 0).into();
   let origin: Point = [0, 0].into();
}
```

> [!note] 要点
> - **「其实 `From` 是单向的。对于两个类型要互相转的话，是需要互相实现 `From` 的。」**
> - **`From<T>` 和 `Into<T>` 都隐含了所有权**：**`From<T>` 的 `Self` 是具有所有权的，`Into<T>` 的 `T` 也是具有所有权的。**
> - **`Into<T>` 有个常用的比 `From<T>` 更自然的场景**：**如果你已经拿到了一个变量，想把它变成具有所有权的值，`Into` 写起来更顺手。因为 `into()` 是方法，而 `from()` 是关联函数。**

```rust
struct Person {
   name: String,
}
impl Person {
   // 这个方法只接收String参数
   fn new1(name: String) -> Person {
       Person { name }
   }
   // 这个方法可接收 
   // - String
   // - &String
   // - &str
   // - Box<str>
   // - char
   // 这几种参数，因为它们都实现了Into<String>
   fn new2<N: Into<String>>(name: N) -> Person {
       Person { name: name.into() }  // 调用into()，写起来很简洁
   }
}
```

#### 11.15 `TryFrom` / `TryInto`（p293）

```rust
trait TryFrom<T> {
   type Error;
   fn try_from(value: T) -> Result<Self, Self::Error>;
}
trait TryInto<T> {
   type Error;
   fn try_into(self) -> Result<T, Self::Error>;
}
```

> **`TryFrom<T>` 和 `TryInto<T>` 是 `From<T>` 和 `Into<T>` 的可失败版本。如果你认为转换可能会出现失败的情况，就选择这两个 trait 来实现。**
> **调用 `try_from()` 和 `try_into()` 后返回的是 `Result`，你需要对 `Result` 进行处理。**

#### 11.16 `FromStr`（p293）

```rust
trait FromStr {
   type Err;
   fn from_str(s: &str) -> Result<Self, Self::Err>;
}
```

> **从字符串类型转换到自身。其实我们前面已经遇到过这个 trait，它就是字符串的 `parse()` 方法背后的 trait**（回顾第 4 讲 4.10）。

```rust
use std::str::FromStr;
fn example<T: FromStr>(s: &str) {
   // 下面4种表达等价
   let t: Result<T, _> = FromStr::from_str(s);
   let t = T::from_str(s);
   let t: Result<T, _> = s.parse();
   let t = s.parse::<T>(); // 最常用的写法
}
```

#### 11.17 `AsRef<T>`（p294）

```rust
trait AsRef<T> {
   fn as_ref(&self) -> &T;
}
```

- **它把自身的引用转换成目标类型的引用。**
- **和 `Deref` 的区别：`deref()` 是隐式调用的，而 `as_ref()` 需要你显式地调用。所以代码会更清晰，出错的机会也会更少。**
- 「**你可以把 `Deref` 看成是隐式化（或自动化）+ 弱化版本的 `AsRef<T>`。**」

```rust
// 使用 &str 作为参数可以接收下面两种类型
//  - &str
//  - &String
fn takes_str(s: &str) {
   // use &str
}
// 使用 AsRef<str> 作为参数可以接受下面三种类型
//  - &str
//  - &String
//  - String
fn takes_asref_str<S: AsRef<str>>(s: S) {
   let s: &str = s.as_ref();
   // use &str
}
fn example(slice: &str, borrow: &String, owned: String) {
   takes_str(slice);
   takes_str(borrow);
   takes_str(owned); // ❌
   takes_asref_str(slice);
   takes_asref_str(borrow);
   takes_asref_str(owned); // ✅
}
```

> [!note] 价值
> **`AsRef<T>` 可以让函数参数中传入的类型更加多样化**——「在这个例子里，**具有所有权的 `String` 字符串也可以直接传入参数中了**，相对于 `&str` 的参数类型表达**更加扩展了一步**。」

#### 11.18 小结（p295）

- 本讲快速过了一遍标准库里最常见的一些 trait，「**你可以先有个印象，后面遇到的时候再回过头来查阅**」。
- 「这些 trait 非常重要，**它们一起构成了 Rust 生态宏伟蓝图的基础**。很多前面讲到的一些神奇的『魔法』都在这节课揭开了面纱。」
- > [!abstract] 作者的总结（必背）
  > 「**trait 这种设计真的给 Rust 带来了强大的表达力和灵活性，对它理解越深刻，越能体会 Rust 的厉害。trait 完全解构了从 C++、Java 以来编程语言的发展范式，从紧耦合转换成松散的平铺式，让新特性的添加不会对语言本身造成沉重的负担。**」

> [!tip] 阶段划分
> **到本讲为止，第一阶段「基础篇」的学习完成**（用 11 讲介绍 Rust 最重要的部分）。
> 「**基础篇相当于苦练内功，从第 12 讲开始我们进入进阶篇，学习 Rust 语言及生态中面向实际场景的外功招式。**」

#### 11.19 思考题（p296）

> [!question] 请举例说明 `Deref` 与 `AsRef<T>` 的区别。

**答案要点**：

| 维度 | `Deref` | `AsRef<T>` |
|---|---|---|
| 调用方式 | **`deref()` 是隐式调用的**（由 `&`、`.` 等操作符触发） | **`as_ref()` 需要你显式地调用** |
| 效果 | 隐式化（自动化） | 代码更清晰，出错机会更少 |
| 能否持有所有权类型的参数 | 否 | **能**（如 `AsRef<str>` 可直接接收 `String`） |

> 读者杨赛军：**「Deref 不能传递所有权变量，AsRef 可以传递所有权变量」**。
> **作者回复：「有这个意思在里面，`Deref` 需要通过其它操作符隐式触发，如 `&`、`.` 等，并且做的是自动 `&` 操作。」**

## 第二部分 进阶篇（第 12-15 讲）

### 12｜智能指针：从所有权看智能指针（p298）

> [!abstract] 本讲主线
> **进阶篇 = 外功招式**，本讲**在所有权视角下**学习 **智能指针**。
> 两个主角：**`Box<T>`（单所有权 / 独占所有权模型）** 与 **`Arc<T>`（共享所有权模型）**。
> **学习方法（作者强调）：「不管怎样，学习的方法都是一样的，那就是从所有权的视角去分析研究。」**

#### 12.1 指针和指针的类型（p298）

| 概念 | 定义 |
|---|---|
| **指针** | **如果一个变量，里面存的是另一个变量在内存里的地址值，那么这个变量就被叫做指针** |
| **引用** | **引用（用 `&` 号表示）就是一种指针**——**引用是必定有效的指针，它一定指向一个目前有效（比如没有被释放掉）的类型实例**。**而指针不一定是引用。** |

> [!note] 引用的类型（再次明晰）
> **单独的 `&` 符号本身没有什么意义，但是它和其他类型组合起来就能形成各种各样的引用类型**：
> - **`&str` 是字符串切片引用类型**
> - **`&String` 是所有权字符串的引用类型**
> - **`&u32` 是 `u32` 的引用类型**
>
> **注：`&str`、`&String`、`&u32` 都是一个整体。** 这三种引用类型互不相同；但**同一种引用类型的实例**（如 `&10u32` 和 `&20u32`）**类型是相同的**。
> **指针也类似：指向不同类型实例的指针，类型也有区别 → 这叫做指针的类型。**

#### 12.2 智能指针（p299）

> [!note] 定义
> 「**Rust 中指针的概念非常灵活，比如，它可以是一个结构体类型，只要其中的一个字段存储其他类型实例的地址，然后对这个结构体实现一些 Rust 标准库里提供的 trait，就可以把它变成指针类型。**」
> **这种指针可以在传统指针的基础上添加一些额外信息**（放在额外的字段中），**也可以做一些额外操作**（如**管理引用计数、资源自动回收**等）——**从而显得更加智能，所以被叫做智能指针。**

**其实 `String` 和 `Vec<T>` 就是一种智能指针**：

```rust
pub struct String {
   vec: Vec<u8>,
}
```

```rust
pub struct Vec<T, #[unstable(feature = "allocator_api", issue = "32838")] A: Allo
   buf: RawVec<T, A>,
   len: usize,
}
```

> **通过代码可以看到，`String` 和 `Vec<T>` 实际都定义为结构体。**
> **注：Rust 中智能指针的概念也直接来自于 C++。C++ 里面有 `unique_ptr`、`shared_ptr`。**

> [!note] 智能指针的意义
> 「Rust 基于所有权出发，定义了一套完整的所有权和借用规则。**很多我们习以为常的代码写法，在 Rust 中变成了『违法』**，这导致很多人觉得学习 Rust 的门槛很高。**而智能指针可以在某些方面降低这种门槛。**」

##### 12.2.1 引出问题：为什么不能返回局部变量的引用（p300）

```rust
fn foo() -> u32 {
   let i = 100u32;
   i
}
fn main() {
   let _i = foo();
}
```
→ `foo()` 返回 `i` 用的是 **copy** 行为，把 `100u32` 复制一份返回；`foo()` 调用结束后局部变量 `i` 被销毁。

```rust
fn foo() -> String {
   let s = "abc".to_string();
   s
}
fn main() {
   let _s = foo();
}
```
→ 可行，因为**返回了资源的所有权**。

```rust
fn foo() -> &String {
   let s = "abc".to_string();
   &s
}
fn main() {
   let _s = foo();
}
```
→ **不行。**

> [!warning] 核心解析（必背）
> 「你可能会问，**既然 `String` 资源本身是在堆中，为什么我们不能拿到这个资源的引用而返回呢**？
> **在 `foo()` 函数里，其实我们返回的并不是那个堆里字符串资源的引用，而是栈上局部变量 `s` 的引用。堆里的字符串资源由栈上的变量 `s` 管理，而 `s` 在 `foo()` 函数调用完成后，就被销毁了，堆里的字符串资源也一并被回收了**，所以刚刚那段代码当然行不通了。」

```rust
fn foo() -> &u32 {
   let i = 100u32;
   &i
}
fn main() {
   let _i = foo();
}
```
→ 同样不允许。

#### 12.3 `Box<T>`（p302）

> [!note] 定义
> **`Box<T>` 是一个类型整体，作为智能指针 `Box<T>` 可以把资源强行创建在堆上，并获得资源的所有权，让资源的生命期得以被程序员精确地控制。**
> **注：堆上的资源，默认与整个程序进程的存在时间一样久。**

```rust
fn foo() -> Box<u32> {
   let i = 100u32;
   Box::new(i)
}
fn main() {
   let _i = foo();
}
```

> 「通过 `Box`，我们**把栈上 `i` 的值，强行 copy 了一份并放在堆上某个地址，然后 Box 指针指向这个地址**。」

**返回结构体的 Box 指针（p302）**：

```rust
struct Point {
   x: u32,
   y: u32
}
fn foo() -> Box<Point> {
   let p = Point {x: 10, y: 20};  // 这个结构体的实例创建在栈上
   Box::new(p)
}
fn main() {
   let _p = foo();
}
```

> 「我们看示例的第 7 行，`Point` 的实例 `p` 实际是创建在栈上的。**通过 `Box::new(p)`，把 `p` 实例强行按位复制了一份，并且放到了堆上，我们记为 `p'`。然后 `foo()` 函数返回，把 Box 指针实例 move 给了 `_p`。之后，`_p` 拥有了对 `p'` 的所有权。**」

##### 12.3.1 `Box<T>` 中的所有权分析（p303）

> [!abstract] 核心结论
> - **编译期间已知尺寸的类型实例会默认创建在栈上**。
> - `Point` 有两个字段 `x`、`y`，**尺寸固定，都是 4 个字节，所以 `Point` 的尺寸就是 8 个字节**，实例创建在栈上。**注意 `Point` 并没有默认实现 `Copy`，虽然它的尺寸是固定的。**
> - **在创建 `Box<Point>` 实例的时候会发生所有权转移：资源从栈上 move 到了堆上，原来栈上的那片资源被置为无效状态。**

```rust
struct Point {
   x: u32,
   y: u32
}
fn foo() -> Box<Point> {
   let p = Point {x: 10, y: 20};    
   let boxed = Box::new(p);  // 创建Box实例
   let q = p;                // 这一句用来检查p有没有被move走
   boxed
}
fn main() {
   let _p = foo();
}
```

```
error[E0382]: use of moved value: `p`
--> src/main.rs:9:13
 |
7 |     let p = Point {x: 10, y: 20};    
 |         - move occurs because `p` has type `Point`, which does not implement 
8 |     let boxed = Box::new(p);     // 创建Box实例
 |                          - value moved here
9 |     let q = p;        // 这一句用来检查p有没有被move走
 |             ^ value used here after move
```

**对照：`copy` 语义的类型就不会被 move 走（p304）**：

```rust
fn foo() -> Box<u8> {
   let i = 5;
   let boxed = Box::new(i);  // 创建Box实例
   let q = i;                // 这一句用来检查i有没有被move走
   boxed
}
fn main() {
   let _i = foo();
}
```
→ **可以编译通过。**

> 「也就是说，**在执行 `Box::new()` 创建 Box 实例时，具有 copy 语义的整数类型和具有 move 语义的 `Point` 类型行为不一样。整数会 copy 一份自己，`Point` 实例会把自己 move 到 Box 里面去。**」

**Box 实例本身是 move 语义（p305）**：

```rust
fn foo() -> Box<u8> {
   let i = 5;
   let boxed = Box::new(i);    // 创建Box实例
   let q = i;                  // 这一句用来检查i有没有被move走
   let boxed2 = boxed;         // 这一句检查boxed实例是不是move语义
   boxed
}
fn main() {
   let _i = foo();
}
```

```
error[E0382]: use of moved value: `boxed`
--> src/main.rs:6:5
 |
3 |     let boxed = Box::new(i);    // 创建Box实例
 |         ----- move occurs because `boxed` has type `Box<u8>`, which does not 
4 |     let q = i;                  // 这一句用来检查i有没有被move走
5 |     let boxed2 = boxed;         // 这一句检查boxed实例是不是move语义
 |                  ----- value moved here
6 |     boxed
 |     ^^^^^ value used here after move
```

##### 12.3.2 `Box<T>` 的解引用（p305）

```rust
let val: u8 = 5;
let boxed: Box<u8> = Box::new(val); // 这里 boxed 里面那个u8就是堆上的值 
```

```rust
let boxed: Box<u8> = Box::new(5);
let val: u8 = *boxed;    // 这里这个val整数实例就是在栈上的值
```

> **解引用是 `Box::new()` 的逆操作**，可以看到整个过程是相反的。

**copy 语义类型解引用后 boxed 还能用（p306）**：

```rust
fn main() {
   let boxed: Box<u8> = Box::new(5);
   let val: u8 = *boxed;
   
   println!("{:?}", val);
   println!("{:?}", boxed);  // 用于u8类型，解引用后，boxed实例还能用
}
// 输出
5
5
```

**move 语义类型解引用后会发生所有权转移（p306）**：

```rust
#[derive(Debug)]
struct Point {
   x: u32,
   y: u32
}
fn main() {
   let p = Point {x: 10, y: 20};
   let boxed: Box<Point> = Box::new(p);
   let val: Point = *boxed;  // 这里做了解引用，Point实例回到栈上
   
   println!("{:?}", val);
   println!("{:?}", boxed);  // 解引用后想把boxed再打印出来
}
```

```
error[E0382]: borrow of moved value: `boxed`
 --> src/main.rs:13:22
  |
10 |     let val: Point = *boxed;
  |                      ------ value moved here
...
13 |     println!("{:?}", boxed);
  |                      ^^^^^ value borrowed here after move
```

> [!note] 核心结论
> 「**如果 `Box<T>` 的 T 是 move 语义的，那么对这个 Box 实例做解引用操作，会把这个 Box 实例的所有权释放。**」
> 「关于这些细节，其实你不用太担心能不能一次性掌握好，**因为你用错的时候，Rustc 小助手会贴心地准确提示你**，所以不要有心理负担。」

##### 12.3.3 `Box<T>` 实现了 trait（p307）

> [!note] 核心结论
> - **`Box<T>` 的好处在于它的明确性，它里面的资源一定在堆上**，所以我们就不用再去关心资源是在栈上还是堆上这种细节问题了。
> - **一种类型，被 `Box<>` 包起来的过程就叫作这个类型的盒化（boxed）。**
> - **Rust 在标准库里为 `Box<T>` 实现了 `Deref`、`Drop`、`AsRef<T>` 等 trait，所以 `Box<T>` 可以直接调用 T 实例的方法，访问 T 实例的值。**

```rust
#[derive(Debug)]
struct Point {
   x: u32,
   y: u32,
}
impl Point {
   fn play(&self) {
       println!("I'am a method of Point.");
   }
}
fn main() {
   let boxed: Box<Point> = Box::new(Point{x: 10, y: 20});
   boxed.play();    // 点操作符触发deref
   println!("{:?}", boxed);
}
// 输出
I'am a method of Point.
Point { x: 10, y: 20 }
```

**`Box<T>` 拥有对 T 实例的所有权，所以可以对 T 实例进行写操作（p308）**：

```rust
#[derive(Debug)]
struct Point {
   x: u32,
   y: u32,
}
fn main() {
   let mut boxed: Box<Point> = Box::new(Point{x: 10, y: 20});
   *boxed = Point {    // 这一行，使用解引用操作更新值 
       x: 100,
       y: 200
   };
   println!("{:?}", boxed);
}
// 输出
Point { x: 100, y: 200 }
```

> [!info] 读者补充（作者认可）
> 「**点操作符不会自动用 `Box` 包起来，但是会解开 `Box`。**」（自动解开是因为 `Box<T>` 实现了到 `T` 的 `Deref`：`https://doc.rust-lang.org/std/boxed/struct.Box.html#impl-Deref-for-Box%3CT,+A%3E`）
> 即：`let p = Point{x:1,y:2}; p.play_boxown();` 会报 `method `play_boxown` not found for this struct Point`，必须写 `Box::new(p).play_boxown();`

##### 12.3.4 `Box<T>` 的 `Clone`（p308）

> **`Box<T>` 能否 `Clone`，需要看 `T` 是否实现了 `Clone`，因为我们也需要把 `T` 的资源克隆一份。**

```rust
#[derive(Debug, Clone)]
struct Point {
   x: u32,
   y: u32,
}
fn main() {
   let mut boxed: Box<Point> = Box::new(Point{x: 10, y: 20});
   let mut another_boxed = boxed.clone();   // 克隆
   *another_boxed = Point{x: 100, y: 200};  // 修改新的一份值
   println!("{:?}", boxed);                 // 打印原来一份值
   println!("{:?}", another_boxed);         // 打印新的一份值
}
// 输出
Point { x: 10, y: 20 }
Point { x: 100, y: 200 }
```

##### 12.3.5 `Box<T>` 作为函数参数（p309）

```rust
#[derive(Debug)]
struct Point {
   x: u32,
   y: u32,
}
fn foo(p: Box<Point>) {    // 这里参数类型是 Box<Point>
   println!("{:?}", p);
}
fn main() {
   foo(Box::new(Point {x: 10, y: 20}));
}
// 输出 
Point { x: 10, y: 20 }
```

##### 12.3.6 `&Box<T>`（p310）

```rust
#[derive(Debug)]
struct Point {
   x: u32,
   y: u32,
}
impl Point {
   fn play(&self) {
       println!("I'am a method of Point.");
   }
}
fn main() {
   let boxed: Box<Point> = Box::new(Point{x: 10, y: 20});
   boxed.play();        // 调用类型方法
   let y = &boxed;      // 取boxed实例的引用
   y.play();            // 调用类型方法
   println!("{:?}", y);
}
// 输出 
I'am a method of Point.
I'am a method of Point.
Point { x: 10, y: 20 }
```

**可变引用 `&mut`（p311）**：

```rust
#[derive(Debug)]
struct Point {
   x: u32,
   y: u32,
}
impl Point {
   fn play(&self) {
       println!("I'am a method of Point.");
   }
}
fn main() {
   let mut boxed: Box<Point> = Box::new(Point{x: 10, y: 20});
   let y = &mut boxed;     // 这里&mut Box<Point>
   y.play();               // 调用类型方法
   println!("{:?}", y);    // 修改前的值
   **y = Point {x: 100, y: 200};  // 注意这里用了二级解引用
   println!("{:?}", y);    // 修改后的值
}
// 输出 
I'am a method of Point.
Point { x: 10, y: 20 }
Point { x: 100, y: 200 }
```

> 「这个示例里值得注意的是第 18 行，**做了两次解引用，第一次是对 `&mut` 做的，第二次是对 `Box<T>` 做的**。」

##### 12.3.7 `Box<Self>`（p311）

```rust
#[derive(Debug)]
struct Point {
   x: u32,
   y: u32,
}
impl Point {
   fn play_ref(&self) {
       println!("I'am play_ref of Point.");
   }
   fn play_mutref(&mut self) {
       println!("I'am play_mutref of Point.");
   }
   fn play_own(self) {
       println!("I'am play_own of Point.");
   }
   fn play_boxown(self: Box<Self>) {    // 注意这里
       println!("I'am play_boxown of Point.");
   }
}
fn main() {
   let mut boxed: Box<Point> = Box::new(Point{x: 10, y: 20});
   boxed.play_ref();
   boxed.play_mutref();
   boxed.play_boxown();
   // boxed.play_own();  // play_boxown()和 play_own() 只能同时打开一个
}
```

> [!question] 为什么 `play_boxown()` 和 `play_own()` 只能同时打开一个？
> **读者答案（作者认可）：「`play_boxown()` 和 `play_own()` 只能同时打开一个，这两个方法调用都会消耗所有权，导致没法调用另外一个。」**

##### 12.3.8 结构体中的 `Box`（p312）

```rust
struct Point {
   x: u32,
   y: u32,
}
struct Triangle {
   one: Box<Point>,    // 三个字段类型都是 Box<Point>
   two: Box<Point>,
   three: Box<Point>,
}
fn main() {
   let t = Triangle {
       one: Box::new(Point {
           x: 10,
           y: 10,
       }),
       two: Box::new(Point {
           x: 20,
           y: 20,
       }),
       three: Box::new(Point {
           x: 10,
           y: 20,
       }),
   };
}
```

##### 12.3.9 `Box<dyn trait>`（p313）

> [!note] 为什么 `Box<dyn Trait>` 比 `&dyn Trait` 更常见
> 「回忆第 10 讲的 trait object，它代表一种类型，这种类型可以代理一批其他的类型。但是 **`dyn trait` 本身的尺寸在编译期是未知的，所以 `dyn trait` 的出现总是要借助于引用或智能指针**。
> **`Box<dyn trait>` 是最常见的，甚至比 `&dyn trait` 更常见。原因就是 `Box<dyn Trait>` 拥有所有权，这就是 `Box<T>` 方便的地方，而 `&dyn Trait` 不拥有所有权，有的时候就没那么方便。**」

```rust
struct Atype;
struct Btype;
struct Ctype;
trait TraitA {}
impl TraitA for Atype {}
impl TraitA for Btype {}
impl TraitA for Ctype {}
fn doit(x: Box<dyn TraitA>) {}
fn main() {
   let a = Atype;
   doit(Box::new(a));
   let b = Btype;
   doit(Box::new(b));
   let c = Ctype;
   doit(Box::new(c));
}
```

> 这个示例里的 `doit()` 函数**能接收 `Atype`、`Btype`、`Ctype` 三种不同类型的实例**。

**结构体字段用 `Box<dyn TraitA>` 能编译（p314）**：

```rust
struct Atype;
struct Btype;
struct Ctype;
trait TraitA {}
impl TraitA for Atype {}
impl TraitA for Btype {}
impl TraitA for Ctype {}
struct MyStruct {
   x: Box<dyn TraitA>  // 结构体的字段类型是 Box<dyn TraitA>
}
fn main() {
   let a = Atype;
   let t1 = MyStruct {x: Box::new(a)};
   let b = Btype;
   let t2 = MyStruct {x: Box::new(b)};
   let c = Ctype;
   let t3 = MyStruct {x: Box::new(c)};
}
```

**结构体字段用 `&dyn TraitA` 就不能编译（p314）**：

```rust
struct Atype;
struct Btype;
struct Ctype;
trait TraitA {}
impl TraitA for Atype {}
impl TraitA for Btype {}
impl TraitA for Ctype {}
struct MyStruct {
   x: &dyn TraitA    // 结构体字段类型是 &dyn TraitA 
}
```

```
error[E0106]: missing lifetime specifier
 --> src/lib.rs:12:8
  |
12 |     x: &dyn TraitA
  |        ^ expected named lifetime parameter
  |
help: consider introducing a named lifetime parameter
  |
11 ~ struct MyStruct<'a> {
12 ~     x: &'a dyn TraitA
  |
```

> 「这个错误涉及到**第 20 讲引用的生命期**的概念，现在我们不去深究。」

#### 12.4 `Arc<T>`（p315）

> [!note] 定位（必背）
> **`Box<T>` 是单所有权或独占所有权模型的智能指针，而 `Arc<T>` 是共享所有权模型的智能指针，也就是多个变量可以同时拥有一个资源的所有权。**
> **和 `Box<T>` 一样，`Arc<T>` 也会保证被包装的内容被分配在堆上。**

##### 12.4.1 `clone` 与引用计数（p315）

> [!abstract] 机制（必背）
> **`Arc` 的主要功能是和 `clone()` 配合使用。在 `Arc` 实例上每一次新的 `clone()` 操作，总是会将资源的引用数 +1，而保持原来那一份资源不动**，这个信息记录在 `Arc` 实例里面。**每一个指向同一个资源的 `Arc` 实例走出作用域，就会给这个引用计数 -1。直到最后一个 `Arc` 实例消失，目标资源才会被销毁释放。**

```rust
use std::sync::Arc;
#[derive(Debug)]    // 这里不需要目标type实现Clone trait
struct Point {
   x: u32,
   y: u32,
}
impl Point {
   fn play(&self) {
       println!("I'am a method of Point.");
   }
}
fn main() {
   let arced: Arc<Point> = Arc::new(Point{x: 10, y: 20});
   let another_arced = arced.clone();      // 克隆引用
   println!("{:?}", arced);                // 打印一份值
   println!("{:?}", another_arced);        // 打印同一份值
   arced.play();
   another_arced.play();
   let arc3_ref = &another_arced;
   arc3_ref.play();
}
// 输出
Point { x: 10, y: 20 }
Point { x: 10, y: 20 }
I'am a method of Point.
I'am a method of Point.
I'am a method of Point.
```

> [!note] 关键对比（必背）
> **相比于 `Box<T>`，`Arc<T>` 的 `clone` 不要求 `T` 实现了 `Clone` trait。**
> **`Arc<T>` 的克隆行为只会改变 `Arc` 的引用计数，而不会克隆里面的内容。由于不需要克隆原始资源，所以性能是很高的。**
> **类似于 `Box<T>`，`Arc<T>` 也实现了 `Deref`、`Drop`、`Clone` 等 trait。** 因此 `Arc<T>` 也可以符合人类的习惯访问到里面类型 `T` 的方法。**`Arc<T>` 的不可变引用 `&Arc<>` 也可以顺利调用到 `T` 上的方法。**

##### 12.4.2 `Arc<Self>`：`self` 参数的变体（p317）

```rust
use std::sync::Arc;
#[derive(Debug)]
struct Point {
   x: u32,
   y: u32,
}
impl Point {
   fn play_ref(&self) {
       println!("I'am play_ref of Point.");
   }
   fn play_mutref(&mut self) {
       println!("I'am play_mutref of Point.");
   }
   fn play_own(self) {
       println!("I'am play_own of Point.");
   }
   fn play_boxown(self: Box<Self>) {    // 注意这里
       println!("I'am play_boxown of Point.");
   }
   fn play_arcown(self: Arc<Self>) {    // 注意这里
       println!("I'am play_arcown of Point.");
   }
}
fn main() {
   let mut boxed: Box<Point> = Box::new(Point{x: 10, y: 20});
   boxed.play_ref();
   boxed.play_mutref();
   boxed.play_boxown();
   // boxed.play_own();  // play_boxown()和 play_own() 只能同时打开一个
   
   let arced: Arc<Point> = Arc::new(Point{x: 10, y: 20});
   arced.play_ref();
   // arced.play_mutref();  // 不能用
   // arced.play_own();     // 不能用，Arc<T> 中的T无法被移出
   arced.play_arcown(); 
}
// 输出
I'am play_ref of Point.
I'am play_mutref of Point.
I'am play_boxown of Point.
I'am play_ref of Point.
I'am play_arcown of Point.
```

> [!warning] 核心限制（必背）
> 「**不能通过 `Arc<>` 直接修改里面类型的值，也不能像 `Box<>` 的解引用操作那样，把里面的内容从 `Arc<>` 中移动出来。**」
> 读者补充（作者认可）：
> - `arced.play_mutref();` → **`Arc<T>` 没有实现智能指针的 `DerefMut` trait**（另一说：`Arc` 只提供不可变引用）；
> - `arced.play_own();` → **不能从 `Arc<T>` 中移出值，除非 `T` 实现了 `Copy`**。

##### 12.4.3 `Arc<dyn trait>`（p318）

```rust
use std::sync::Arc;
struct Atype;
struct Btype;
struct Ctype;
trait TraitA {}
impl TraitA for Atype {}
impl TraitA for Btype {}
impl TraitA for Ctype {}
struct MyStruct {
   x: Arc<dyn TraitA>
}
fn main() {
   let a = Atype;
   let t1 = MyStruct {x: Arc::new(a)};
   let b = Btype;
   let t2 = MyStruct {x: Arc::new(b)};
   let c = Ctype;
   let t3 = MyStruct {x: Arc::new(c)};
}
```

##### 12.4.4 值的修改（p319）

> [!abstract] 核心结论（必背）
> **多所有权条件下，怎么修改 `Arc` 里面的值呢？答案是不能修改。**
> - **虽然 `Arc<T>` 是拥有所有权的，但 `Arc<T>` 不提供修改 `T` 的能力，这也是 `Arc<T>` 和 `Box<T>` 不一样的地方。**
> - **想要修改 `Arc` 里面的内容，必须配合锁才能完成，比如 `Arc<Mutex<T>>`**（后面并发编程部分会讲 `Mutex`、`RwLock` 等锁）。
> - **原因**：「**共享所有权的场景下，如果任意一方能随意修改被包裹的值，那就会影响其他所有权的持有者，整个就乱套了。所以要修改的话必须引入锁的机制。**」

##### 12.4.5 `Arc<T>` 与不可变引用 `&` 的区别（p319）

| | `Arc<T>` | `&` |
|---|---|---|
| 共性 | **都是共享对象的行为，本质上都是指针** | 同左 |
| 模型 | **共享了所有权模型** | **只是共享借用模型** |
| 规则 | **所有权模型由自己来管理资源的 scope，所以处理起来比较方便** | **共享借用模型就得遵循借用检查器的规则——借用的有效性依赖于被借用资源的 scope。对于这个的分析是非常复杂的** |

#### 12.5 小结（p319）

- 本讲学习了最常用的两个智能指针：**`Box<T>` 和 `Arc<T>`**。
- **「其实 Rust 里还有很多智能指针，比如 `Rc`、`Cell`、`RefCell` 等等，每一种智能指针类型都有自己的特点。但是不管怎样，学习的方法都是一样的，那就是从所有权的视角去分析研究。」**
- 「后面我们会看到，**在智能指针的加持下，Rust 代码写起来会非常流畅，可以和 Java 不相上下。再结合 Rust 强大的类型系统建模能力，等你写得熟练之后，在中大项目中，使用 Rust 甚至会有超越 Python 的开发效率。**」

> [!info] 读者补充（作者认可）
> **「`Arc` 开销较大，如果不是为了多线程，就应该用 `Rc`。」** → **作者回复：「你讲的没问题，我会把 `Rc` 放进阶部分去讲，主要是要照顾从 js、py、php 等语言过来的同学。」**
> 另一条：关于「超越 Python 的开发效率」→ **作者回复：「py 代码量上来后，可维护性和可重构性比 rust 差得太远。」**

#### 12.6 思考题（p321）

> [!question] 你试着打开示例中的这两句，看看报错信息，然后分析一下是为什么？
> ```rust
>    // arced.play_mutref();  // 不能用
>    // arced.play_own();     // 不能用
> ```

| 读者 | 分析 |
|---|---|
| **Taozi** | **`Arc` 本质上是个引用，所以不允许同时存在可变引用或者移动。**（作者 👍） |
| **下雨天** | 1. `arced` **只提供不可变引用**，而 `play_mutref` 参数是可变引用 → 报错；<br>2. `play_own` 的参数 `self` 表示 `Point`，而 `arced` 类型是 `Arc<Point>`，**不能强制转换**。（作者：**「是的，里面的 T 无法被移出 Arc，这点与 Box 不同。」**） |
| **duwoodly** | `arced.play_mutref()` → **`Arc<T>` 没有实现智能指针的 `DerefMut` trait**；`arced.play_own()` → **不能从 `Arc<T>` 中移出值，除非 `T` 实现了 `Copy`**。（作者：**「对的，自己动手试验，得到最准确最全面的信息。」**） |

### 13｜独立王国：初步了解Rust异步并发编程（p324）

> [!abstract] 本讲主线
> 本讲进入 **异步编程 / 并发** 世界：异步 Rust（async Rust）是 Rust 世界里的**一片独立王国**——`async`/`.await` 只是语言层面的语法，真正驱动异步代码执行必须依赖**外部运行时（Runtime）**。本讲回答三个问题：① 为什么 `async fn` 写完不会自己跑？② 为什么 `main` 不能加 `async`？③ tokio 凭什么成为事实标准？
> 关键认知：**「futures do nothing unless you `.await` or poll them」**；async 代码具有**传染性**；tokio 采用 **M:N 合作式（非抢占）** 轻量级线程模型，底层建立在 OS 的 epoll / kqueue 之上。

#### 13.1 为什么叫「独立王国」：async Rust 的由来（p324）

- 从 Rust **v1.39** 版本以后，Rust 引入了 `async` 关键字，用于支持异步编程的**工程学体验**——让程序员可以用**已经习惯了的同步代码书写方式**来编写异步代码。
- 早期 JavaScript 是**回调模式**，会产生**「回调地狱」**（callback hell）；可搜索该关键词了解其成因与解法。
- JavaScript 在 **ECMAScript 2017** 引入 `async/await` 关键字组合，让异步代码可以「顺序逻辑」书写，而不再用回调把连续逻辑切成小块。
- Rust 用类似方式引入了 `async`/`.await` 关键字对。背景：**Mozilla** 是互联网标准组织重要成员，JavaScript 之父在 Mozilla 并参与 JS 标准制定全过程；Mozilla 同时推出了 **Rust 语言**与 **WebAssembly** 字节码规范。（p325）

> [!tip] 复习抓手
> 把 `async` 理解成「**定义一个 Future**」，把 `.await` 理解成「**驱动这个 Future 执行并等结果**」。二者必须配对，但 `.await` **自身又只能写在 async 上下文里**——这正是后面「鸡生蛋」困境的根源。

#### 13.2 async 函数与 async 块（p325）

在原来的 `fn` 前加 `async` 修饰即 async 函数；也可以直接在 `async` 后加花括号，即 **async 块**：

```rust
async fn foo() {
 
}
```

```rust
fn foo() {
   async {
     // 这就是async块
   };
}
fn foo() {
   async move { 
     // 加move，类似闭包，明确标识把用到的环境变量移动进来
   };
}
```

> [!note] `async move` 与**所有权**
> `async move { }` 中的 `move` 与闭包的 `move` 语义一致：**把用到的环境变量移动（move）进异步块**，避免默认借用导致生命周期不够长。这是 **所有权** 知识在异步王国里的直接沿用——「独立并不代表封闭，我们前面所有的知识和经验仍然能顺利地在这个王国里发挥作用」。

> [!warning] 上面的函数可以编译通过，但「这样写本身会有一些问题」
> 只写 `async fn foo() {}` 或 `async {}`，代码**不会自动执行**——见下一节。

#### 13.3 铁律：futures do nothing unless you `.await` or poll them（p326）

> [!abstract] 原文提示（p326）
> **`futures do nothing unless you `.await` or poll them`**
> 翻译：**futures 不做任何事情，除非你用 `.await` 或轮询它们。**

- Rust 中，`async` 函数或块会被视作一个 **Future 对象**，**类似于 JS 里的 Promise**。
- `async` 关键字**只是用来定义这个 Future 对象**；定义好的异步代码**并不会自动执行**，而是需要 `.await` 去驱动它才会执行。

先试这样写（会报错）：

```rust
fn foo() {
   let a = async {};
   a.await;            // 用.await驱动异步块
}
// 或者更紧凑的写法
fn foo() {
   async {}.await;
}
```

报错：

```text
error[E0728]: `await` is only allowed inside `async` functions and blocks
```

> [!warning] 编译错误 E0728
> 提示说：**`await` 关键字只能在 `async` 块或函数里使用**。于是必须把外层也改成 `async fn`：

```rust
async fn foo() {
   let a = async {};
   a.await;
}
```

#### 13.4 两条规则 → 鸡生蛋问题（p327）

| 编号 | 规则 |
|---|---|
| 1 | 用 `async` 定义异步代码，用 `.await` 驱动执行。 |
| 2 | 但是 `.await` **又只能在 `async` 块中调用**。 |

> [!question] 细心的你一下子就推理出来了：这不就是鸡和蛋的问题吗？
> 那么**第一个最外层的 async 代码块或函数**如何被调用？

- Rust 程序都从 `main` 函数开始执行，**即使是异步代码，也不能破坏这个规则**：
  ```rust
  fn main() {
  }
  ```

#### 13.5 `main` 前不能加 async（p327-328）

试着给 `main` 加 `async`：

```rust
async fn main() {      // 在main函数前加一个async修饰
   let a = async {};
   a.await;
}
```

报错：

```text
error[E0752]: `main` function is not allowed to be `async`
```

> [!warning] 编译错误 E0752
> Rust **明确规定了 `main` 函数前不能加 `async` 修饰**。

于是只能写成：

```rust
fn main() {
   let a = async {};
   a.await;
}
```

但 `.await` 又只能写在 async 块/函数里 —— **两难境地**：「如果就在目前这个体系里面寻找解决方案的话，那只能原地打转。」

> [!tip] 破局：引入外部驱动机制
> 必须有一个**辅助函数**，它可以接收 Future 并驱动它，而**不需要使用 `.await`**：
> ```rust
> fn main() {
>    let a = async {};
>    block_on(a);  // 辅助驱动函数 block_on
> }
> ```
> 这个 `block_on()` **不是一个普通的函数，它必须是一个运行时（Runtime）的入口**；在它下面蕴藏着**一整套运行时机制**。

#### 13.6 异步运行时（Runtime）是什么（p329-330）

- **截至目前结论**：仅仅利用之前学到的 Rust 知识，**还驱动不了异步代码**，必须借助一种叫做**运行时（Runtime）**的机制才能处理。
- Rust **标准库中还没有内置一个官方的异步 Runtime**；生态中有很多第三方 Runtime 实现库：**tokio、async-std** 等。
- **tokio 应用最为广泛**，通过几年时间在第三方异步 Runtime 的激烈竞争中胜出，**已经成为 Rust 生态中异步运行时事实上的标准**。

> [!abstract] 定义
> 异步运行时是一个**库**，这个库包含一个**响应器（reactor）**和一个或多个**执行器（executor）**。

**Runtime 要处理的 6 项任务**（合并原文 p329 与 p330 两处编号列表——它们描述的是同一组职责）：

| # | 职责（p329 表述） | 对应归纳（p329-330 表述） |
|---|---|---|
| 1 | **执行异步代码**。 | 异步代码的执行 |
| 2 | 遇到 `.await` 时判断能不能获取到结果；**不能**时 CPU **不会一直阻塞等**，而是**缓存当前任务状态**，将任务**挂起**放到内部**任务池**，同时**向 OS 注册要监听等待的外部事件**。 | 任务的暂停 |
| 3 | **询问或执行其他任务**。若所有任务都暂时没进展，进入**空闲（idle）**状态，**不会使 CPU 忙等待**。 | 状态的缓存 |
| 4 | 只要某任务监听的**信号来了**（有结果返回），把对应任务重新捡起，**从缓存恢复暂停前状态**，**从上一个 `.await` 后面继续往下执行**。 | 外部事件的监听注册 |
| 5 | 遇到下一个 `.await`，**重复第 1～4 步**。 | 外部信号来了后，唤醒对应的任务，恢复任务状态 |
| 6 | 直到这个异步代码（函数）**执行完毕**，完成操作或返回结果。 | 多个任务间的调度 |

> [!note] 语料说明
> 原文在 p329 与 p330 各给出一组 1-6 编号列表，措辞不同但**指向同一组 Runtime 职责**；上表已合并，未新增内容。

#### 13.7 tokio 异步编程：引入依赖与 `#[tokio::main]`（p330-332）

**引入依赖**（`Cargo.toml`，**Cargo**）：

```toml
tokio = { version = "1", features = ["full"] }
```

**main 函数**：把 tokio 提供的**属性宏**标注在 `main` 上，这样 `main` 前就可以加 `async`：

```rust
#[tokio::main]      // 这个是tokio库里面提供的一个属性宏标注
async fn main() {   // 注意 main 函数前面有 async 
   println!("Hello world");
}
```

`#[tokio::main]` 做的其实就是**把用 async 修饰的 main 函数展开**：

```rust
fn main() {
   tokio::runtime::Builder::new_multi_thread()
       .enable_all()
       .build()
       .unwrap()
       .block_on(async {              // 注意这里block_on，里面是异步代码
           println!("Hello world");
       })
}
```

| 片段 | 含义 |
|---|---|
| `tokio::runtime::Builder::new_multi_thread()` | **多线程版本**的 Runtime 实例；`::` 也叫**路径符** |
| `.enable_all()` | 打开默认所有配置 |
| `.build()` | 真正创建实例，返回用 `Result` 包起来的结果 |
| `.unwrap()` | 把 `Result` 解开，取出 Runtime 实例 |
| `.block_on(async { ... })` | **执行异步代码**，把异步代码加载到 Runtime 实例上并驱动起来 |

> [!tip] 链式调用
> 整个过程用的是**链式调用风格**（只要遵循前一个函数调用返回自身或者新的对象即可），这个风格在其他语言中也很普遍。

**单线程 Runtime**（基于当前系统线程）：

```rust
#[tokio::main(flavor = "current_thread")]  // 属性标注里面配置参数
async fn main() {
   println!("Hello world");
}
```

展开（仅 `Builder::new_current_thread()` 一句不同）：

```rust
fn main() {
   tokio::runtime::Builder::new_current_thread()  // 注意这一句
       .enable_all()
       .build()
       .unwrap()
       .block_on(async {
           println!("Hello world");
       })
}
```

#### 13.8 代码示例：文件写 / 文件读 / 定时器（p332-333）

**文件写**（注意引入 `AsyncWriteExt` **trait**）：

```rust
use tokio::fs::File;
use tokio::io::AsyncWriteExt;     // 引入AsyncWriteExt trait
async fn doit() -> std::io::Result<()> {             
   let mut file = File::create("foo.txt").await.unwrap();  // 创建文件
   file.write_all(b"hello, world!").await.unwrap();        // 写入内容
   Ok(())
}
#[tokio::main]
async fn main() {
   let result = doit().await;   // 注意这里的.await
}
```

**文件读**（注意引入 `AsyncReadExt` **trait**）：

```rust
use tokio::fs::File;
use tokio::io::AsyncReadExt;   // 引入AsyncReadExt trait
async fn doit() -> std::io::Result<()> {
   let mut file = File::open("foo.txt").await.unwrap();  // 打开文件
   let mut contents = vec![];
   // 将文件内容读到contents动态数组里面，注意传入的是可变引用
   file.read_to_end(&mut contents).await.unwrap();  
   println!("len = {}", contents.len());
   Ok(())
}
#[tokio::main]
async fn main() {
   let result = doit().await;  // 注意这里的.await
   // process
}
```

> [!note] 与 JS 的对比
> Rust 的异步代码和 JavaScript 的异步代码**非常类似**，只不过 **JavaScript 的 `await` 关键字是放在语句前面的**。

**定时器操作**：

```rust
use tokio::time;
use std::time::Duration;
#[tokio::main]
async fn main() {
   // 创建Interval实例
   let mut interval = time::interval(Duration::from_millis(10));
   // 滴答，立即执行
   interval.tick().await;
   // 滴答，这个滴答完成后，10ms过去了
   interval.tick().await;
   // 滴答，这个滴答完成后，20ms过去了
   interval.tick().await;
}
```

> [!tip] 为什么用 `Duration` 而不是直接传数字？（p334）
> `Duration::from_millis(10)` 表示创建一个 **10ms** 的时间段。其他语言更多习惯直接传入一个数字（比如传 10000 进去，默认单位是 us）；但 Rust **会尽可能地类型化**，因此定义了 `Duration` 类型，可以接收来自 **s、ms、us** 等单位的数值来构造时间段。**在这一点上，Java 和 Rust 是比较像的。**

#### 13.9 tokio 的 6 大组件（p334）

tokio 已针对异步场景把 Rust 标准库里对应的类型和设施**重新实现了一遍**，具体包含 6 个部分：

| # | 组件 | 说明 |
|---|---|---|
| 1 | **Runtime 设施组件** | 可自由配置创建**基于系统单线程**的 Runtime 和**多线程**的 Runtime |
| 2 | **轻量级任务 task** | 可理解成类似 Go 语言中的 **Goroutine** 这种轻量级线程，**而不是**操作系统层面的线程 |
| 3 | **异步输入输出（I/O）** | 网络模块 `net`、文件操作模块 `fs`、`signal` 模块、`process` 模块等 |
| 4 | **时间模块** | 定时器 `Interval` 等 |
| 5 | **异步场景下的同步原语** | `channel`、`Mutex` 锁等等 |
| 6 | **计算密集型任务方案** | 在异步环境下执行计算密集型任务的方案 `spawn_blocking` 等等 |

基于这些基础设施，上层建筑蓬勃发展：

- **Hyper**：HTTP 协议 Server 和 Client 的实现
- **Axum**：Web 开发框架
- **async-graphql**：GraphQL 开发框架
- **tonic**：gRPC 框架的 Rust 实现

#### 13.10 tokio 底层机制（p335）

> [!info] 建议复习原书机制示意：第 335 页（语料未标注图号，按页索引）
> 核心结论：**Tokio 的异步 Runtime 能力正是建立在操作系统的这些异步机制上的**——reactor 接收从 OS 异步框架传回的消息事件，然后通知 tokio waker 把对应的任务唤醒，放回 tokio executor 中执行；每一个任务会被抽象成一个 **Future** 来独立处理，而每一个 Future 在 Rust 中会被处理成**一个结构体，用状态机的方式来管理**。

分层与流程：

| 层 | 内容 |
|---|---|
| 最底层 | 硬件、CPU 等 |
| 其上 | 操作系统：Linux、Windows、macOS 等 |
| OS 异步抽象 | 不同 OS 提供不同异步抽象机制：**Linux 下有 `epoll`，macOS 下有 `kqueue`** |
| Tokio reactor | 用来**接收从操作系统的异步框架中传回的消息事件** |
| Tokio waker | **通知并唤醒对应的任务** |
| Tokio executor | 被唤醒的任务**放回 executor 中执行** |
| Future | 每个任务抽象成一个 Future；Future 在 Rust 中是**结构体 + 状态机** |
| 调度 | Tokio 中还实现了**对这些任务的安排调度机制** |

> [!note] 延伸阅读（作者原注）
> 官方 **async book** 有对这个专题更深入的讲解，不过「**这本异步书写得偏难，并不适合新手**，有兴趣的话可以翻阅一下」。

#### 13.11 task：轻量级线程（p336）

- tokio 提供的是一种**合作式（而非抢占式）**的任务模型：每个任务 task 都可以看作是一个**轻量级线程**，与操作系统线程相对。
- **资源对比**：操作系统默认的线程机制需要消耗比较多的资源，一台普通服务器上能启动的总线程数**一般最多也就几千个**；而 tokio 的轻量级线程可以在一台普通服务器上创建**上百万个**。

**M:N 模型**

| 符号 | 含义 |
|---|---|
| **M** | 轻量级线程的数量 |
| **N** | 操作系统线程的数量 |

- 实际是将**所有的轻量级线程映射到具体的 N 个操作系统线程上来执行**，相当于**在操作系统线程之上抽象了一层**。
- **这层抽象是否高效，正是衡量一个 Runtime 好坏的核心标准**。
- **N 是可以由开发者自行配置的**，最常用默认配置：**一个机器上有多少 CPU 逻辑处理器核，N 就等于多少**。

**合作式**

- 同一个 CPU 核上的任务**大家是配合着执行**（不同 CPU 核上的任务是并行执行的）。
- 场景推演：A 和 B 两个任务被分配到同一个 CPU 核上，A 先执行 —— **只有在 A 异步代码中碰到 `.await` 而且不能立即得到返回值的时候，才会触发挂起**，进而切换到任务 B 执行。
  - 当任务 B 碰到 `.await` 时，又会回去检查一下任务 A 所 await 的那个值回来没有：**如果回来了就唤醒任务 A，从之前那个 `.await` 后面的语句继续执行**；如果没回来就继续等待，或者**看看能不能从其他核上拿点任务过来执行**（因为此时任务 A 和任务 B 都在等待 await 的值回来）。
  - 任何一个 task 里 await 的值回来后（**会由操作系统向 tokio 通知一个事件**），tokio 就会唤醒对应的 task 继续往下执行。
- **本质**：在一个 task **没有遇到 `.await` 之前，它是不会主动交出这个 CPU 核的**，其他 task 也**不能主动来抢占**这个 CPU 核 —— 所以 tokio 实现的这个模型叫做**合作式的**。
  - 相对地：**Go 语言自带的 Runtime 实现的 Goroutine 是一种抢占式的轻量级线程**。

#### 13.12 非阻塞（p336-337）

| 视角 | 表现 |
|---|---|
| **程序员视角（代码层）** | 一段异步代码遇到 `.await` 时，**看起来就好像是被阻塞住了**，会等待请求结果的返回 |
| **tokio 底层运行/调度视角** | 它是**非阻塞**的：一个轻量级线程 task 的「卡住」，**不会把用来承载它的操作系统线程给真正地卡住**，OS 线程被调度了新的任务执行，**CPU 资源没有被浪费** |

- task 之间的调度工作是在 **tokio 内部自动完成**的，**对程序员来说是不可见的**。
- **巨大好处**：程序员写异步并发代码**就跟之前写同步代码基本一样**，顺着将逻辑写下去就行了；**不会因为去适应异步回调而把代码逻辑打碎分散到文件的各个地方**。
- **结论**：tokio 的 task 在真正执行的时候是**非阻塞**的，不会对系统资源造成浪费。

#### 13.13 创建 task：`task::spawn()`（p337）

```rust
use tokio::task;
#[tokio::main]
async fn main() {
   task::spawn(async {
       // 在这里执行异步任务
   });
}
```

- tokio 管理下的 `async fn main() {}` **本身就是一个 task**；在 main task 中创建新的 task 来执行 —— **main task 就是父 task，新创建的这个 task 是子 task**。

> [!warning] 父子 task 的生存关系：「它们其实是没有关系的」
> - 在 tokio 中，**子 task 的生存期有可能超过父 task 的生存期**（父 task 执行结束了，但子 task 还在执行）。
> - 如果在父 task 里要**等待子 task 执行完，再结束自己**，保险的做法是用 **`JoinHandler`**。
> - 作者原注：**「在 main 函数中有更多细节，如果 main 函数所在的 task 先结束了，会导致整个程序进程退出，有可能会强制杀掉那些新创建的子 task。」**

#### 13.14 JoinHandler（p338）

- `task::spawn()` **实际有一个返回值**，它返回一个 **handler**，可以让我们在 main task 里**管理**新创建的 task；这个 handler 也可以用来**指代这个新的 task**，相当于**给这个 task 取了一个名字**。
- 命名后**立即执行**（「在用 `spawn()` 创建 task_a 后，这个新任务就立即执行」）。

```rust
use tokio::task;
#[tokio::main]
async fn main() {
   // 在这里执行异步任务
   let task_a = task::spawn(async {    
       "hello world!"
   });
   // ...
   // 等待子任务结束，返回结果
   let result = task_a.await.unwrap();
   assert_eq!(result, "hello world!");
}
```

- `task_a.await` **会返回一个 `Result`**，所以上面代码中需要加一个 `unwrap()` **把 task_a 真正的返回内容解包出来**。

> [!question] 对 task 的 `.await` 为什么会返回一个 `Result`，而不是直接返回异步任务的返回值本身？
> 因为 **task 里有可能会发生 panic**：

```rust
use tokio::task;
#[tokio::main]
async fn main() {
   let task_a = task::spawn(async {
       panic!("something bad happened!")
   });
   // 当task_a里面panic时，对task handler进行.await，会得到Err
   assert!(task_a.await.is_err());
}
```

> [!tip] **错误处理** 的 Rust 典型做法
> 「在 Rust 中，**只要过程中有可能返回错误，那就果断用 `Result` 包一层作为返回值**，这是典型做法。」

#### 13.15 批量创建任务并收集结果（p339）

```rust
use tokio::task;
async fn my_background_op(id: i32) -> String {
   let s = format!("Starting background task {}.", id);
   println!("{}", s);
   s
}
#[tokio::main]
async fn main() {
   let ops = vec![1, 2, 3];
   let mut tasks = Vec::with_capacity(ops.len());
   for op in ops {
       // 任务创建后，立即开始运行，我们用一个Vec来持有各个任务的handler
       tasks.push(tokio::spawn(my_background_op(op)));
   }
   let mut outputs = Vec::with_capacity(tasks.len());
   for task in tasks {
       outputs.push(task.await.unwrap());
   }
   println!("{:?}", outputs);
}
// 输出
Starting background task 1.
Starting background task 2.
Starting background task 3.
```

- 用 `tasks` 这个动态数组持有 3 个异步任务的 handler，它们是**并发执行的**；然后对 `tasks` 进行迭代，**等待每个 task 执行完成**，并且搜集任务的结果放到 `outputs` 动态数组里，最后打印出来。（p340）
- 「在 tokio 中创建一批任务并发执行非常简单，**循环调用 `task::spawn()` 就行**，并且还能对创建的任务进行**管理**。」

#### 13.16 哪些操作要加 `.await`？（p340）

> [!tip] 总体原则
> **涉及到 I/O 操作的，都可以加**，因为 **tokio 已经帮我们实现了一份异步的、对应于 Rust 标准库的 I/O 实现**。最常见的 I/O 操作就是**网络 I/O、磁盘 I/O** 等。

需要加 `.await` 的几大模块：

| 模块 | 说明 |
|---|---|
| `net` 模块 | 网络操作 |
| `fs` 模块 | 文件操作 |
| 定时器操作 | `Interval`、`sleep` 等函数 |
| `channel` | 四种管道：`oneshot`、`mpsc`、`watch`、`broadcast` |
| `signal` 模块 | 系统信号处理 |
| `process` 模块 | 调用系统命令等 |

**判断口诀**：

- 查看 tokio API 文档时，**只要那个接口前面有 `async` 关键字修饰，那么使用的时候就需要加 `.await`**。比如 `tokio::fs::read()` 的定义：
  ```rust
  pub async fn read(path: impl AsRef<Path>) -> Result<Vec<u8>>
  ```
- 像 **`Vec<T>`、`HashMap<K, V>`** 等其他数据结构的基本操作，由于它们**都是在内存里执行**，它们的接口前面**也没有 `async` 关键字修饰**，所以**不需要也不能加 `.await`**。

#### 13.17 小结（p341-342）

- 本讲一起学习了 **Async Rust 和 tokio 相关的基本概念**。**Async Rust 在整个 Rust 的体系中，相对于 std Rust 来讲是一片新的领地**。
- **Rust 中的 async 代码具有传染性**：也就是说一个函数如果要调用一个 `async` 函数的话，**它本身也需要是 `async` 函数**。
- Rust **在语言层面提供了 `async`/`.await` 语法的支持，但是其并没有提供一个官方的异步运行时**，来对异步代码的执行进行驱动。
- **tokio** 是整个 Rust 生态中经历过激烈竞争后的异步运行时**胜出者**，具有**强大的功能、丰富的特性和广泛的使用度**。
- tokio 提供了一套**轻量级线程模型**，方便程序员使用 Rust 进行**大规模并发程序**开发，**特别适合高性能 Web 服务器领域**，也适合处理一般的异步业务。

#### 13.18 思考题（p342）

> [!question] 为什么我们要把 async Rust 叫做「独立王国」呢？

#### 13.19 留言与作者回复（p342-343）

| 读者 | 问题 | 作者回复 |
|---|---|---|
| **Geek_72807e**（山西） | ① 如果 crateA 为 crateB **1.1 版本**实现了一个 trait，而我的项目中依赖了 crateB **1.0 版本**，那么这个 trait 会失效吗？② 如果一个 struct 的 trait 分散在各个 crate 中，怎么能让这些 trait 都生效呢？ | 「先回答第二个问题，**得都 `use` 到当前 crate 中来**。」「第一个问题没懂什么意思哈。」 |
| **Apa琦**（上海） | tokio 是完全使用操作系统的 api 实现的异步，那 rust 底层就没有提供异步的方法么？ | 「**对的，rust 没有内置 async runtime**」 |
| **刘丹**（广东） | 如果异步函数返回的是 `Result`，那么就必须在 `.await` 后面继续调用 `.unwrap()`？在实际项目里，有没有不使用 `unwrap()` 的写法吗？ | 「**08 里面有讲，18 里面也要讲**关于这个的处理方法。」 |
| **哄哄**（北京） | rust 的命名难以一眼分清引入的是 **struct 还是 trait**（都是首字母大写驼峰命名），而且程序用到什么 trait 就需要引用什么 trait，不像 python 里引用类就行了。 | 「对，这块儿没做区分，有时会搞混，不知道一个符号是 struct 还是 trait。这块儿可以在自己项目中约定，比如 **trait 都以 `Tr` 结尾**。trait 的 **scope 机制**大家在开始时都不适应，后面应该 **ide 能帮助提示**。」 |

> [!warning] 读者手误示例（Citroen，辽宁）——照葫芦画瓢把 `main` 拼成了 `mian`
> ```text
> error[E0433]: failed to resolve: could not find `mian` in `tokio`
> --> src\bin\_13.rs:3:10
>  |
> 3 | #[tokio::mian]
>  |          ^^^^ could not find `mian` in `tokio`
> ```

### 14｜tokio实战：编写一个网络命令行程序（p344）

> [!abstract] 本讲主线
> 用 tokio 从零做出一个**获取远程服务器时间的命令行程序 `getinfo`**：先做命令行雏形与 tcp server/client（**裸字节流 + 手动维护 offset**），再体会其复杂性，最后用 **Frame 层（`Framed` + `LengthDelimitedCodec`）** 彻底重塑心智模型——**不再关注底层传输细节，真正面向业务编码**。
> 两条并行线索：① **Cargo** 多 bin 配置与依赖管理；② 网络字节流 → Frame 序列的抽象跃迁，配套 **错误处理**（`?` 问号操作符 + `Box<dyn Error>`）。

#### 14.1 准备阶段：目标与任务分解（p344）

- 场景：「我们常常需要知道远程服务器上的一些信息」。
- **目标：编写一个获取服务器时间的命令行程序。**
- 任务分解：

| # | 任务 | 说明 |
|---|---|---|
| 1 | **命令行** | 工具取名为 **`getinfo`**，参数格式 **`getinfo {ip}`**（在 `getinfo` 后接 IP 地址），获取服务器时间 |
| 2 | **tcp server** | **监听 8888 端口**，获取从客户端来的请求，然后获取服务器本地时间，返回 |
| 3 | **tcp client** | 连接服务端地址 `ip:port`，向服务端发送获取服务器时间指令 |
| 4 | **测试** | 编译运行服务端/客户端，查看执行效果 |

#### 14.2 实现：创建项目与命令行雏形（p345）

**创建项目**（终端或 IDE Terminal）：

```bash
cargo new --bin getinfo
```

**命令行参数获取**：Rust 标准库的 `std::env::args()` 提供了一种获取命令行参数的方法，**可以将命令行参数转换成一个迭代器**——可以 `for` 循环遍历所有参数，也可以使用迭代器上的 **`.nth()`** 直接定位到某一个参数：

```rust
let addr = env::args()
   .nth(1)
   .unwrap_or_else(|| "127.0.0.1:8888".to_string());
```

初始版本 `main.rs`（语料给出的是 `unwrap_or` 形式）：

```rust
use std::env;
fn main() {
 let addr = env::args()
   .nth(1)
   .unwrap_or("127.0.0.1:8888".to_string());
 println!("{}", addr);
}
```

> [!note] 两种写法的**错误处理**差异
> 雏形用 `.unwrap_or("127.0.0.1:8888".to_string())`（**先构造好默认值**）；后面 server/client 正式版改用 `.unwrap_or_else(|| "127.0.0.1:8888".to_string())`（**闭包惰性构造**）。两者在本例等价，但 `unwrap_or_else` 在默认值构造开销大时更优。

#### 14.3 Cargo.toml、编译与命令行参数序号（p346）

**Cargo.toml**（检查应用名字应为 `getinfo`）：

```toml
[package]
name = "getinfo"
version = "0.1.0"
edition = "2021"
# See more keys and their definitions at https://doc.rust-lang.org/cargo/referenc
[dependencies]
```

**编译与运行**：

| 操作 | 命令 | 结果 |
|---|---|---|
| 编译 | `cargo build` | 会出现 **`target` 目录** |
| 目录结构 | — | `Cargo.lock  Cargo.toml  src/  target/` |
| 默认运行 | `cargo run` 或 `./target/debug/getinfo` | 输出 **`127.0.0.1:8888`** |
| 带参运行 | `cargo run -- 127.0.0.1:8000` 或 `./target/debug/getinfo 127.0.0.1:8000` | 输出 **`127.0.0.1:8000`** |

**命令行参数序号分析**：

- 命令行形式：`./target/debug/getinfo ip_address`
- 参数**从左到右按序号从 0 开始计数**：`./target/debug/getinfo` 序号为 **0**，`ip_address` 部分序号就是 **1**；后面还有其他参数则依次递增。
- **所以可以理解为什么代码中使用 `.nth(1)` 取 IP 地址的信息。**

> [!tip] 生态补充（p347）
> 「标准库中命令行相关的功能虽然比较初级，但是对于我们的例子来说，已经够用了。」
> Rust 生态中有个非常好用的写命令行的库：**clap**，如果想写一个功能丰富的命令行程序，可以去尝试一下。

#### 14.4 添加依赖：`cargo add`（p347）

在项目目录下执行：

```bash
cargo add tokio --features full
cargo add tokio-util --features full
cargo add futures
cargo add bytes
```

- 「`cargo add` 工具为我们准确配置了具体依赖库的版本号和特性。」
- 执行完后的 `Cargo.toml`（`cat Cargo.toml`）：

```toml
[package]
name = "getinfo"
version = "0.1.0"
edition = "2021"
# See more keys and their definitions at https://doc.rust-lang.org/cargo/referenc
[dependencies]
bytes = "1.5.0"
futures = "0.3.29"
tokio = { version = "1.33.0", features = ["full"] }
tokio-util = { version = "0.7.10", features = ["full"] }
```

#### 14.5 基于 tokio 实现 tcp server（p348-350）

**tcp server 实际要干的 4 件事**：

| # | 事项 |
|---|---|
| 1 | **接收 tcp client 的连接**，每一个新连接创建一个新的 task |
| 2 | **读取** tcp client 发过来的指令数据 |
| 3 | 根据指令，**获取服务器本地的时间信息** |
| 4 | 将得到的信息字符串**写入 socket，返回给客户端** |

**服务端完整代码**：

```rust
use std::env;
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpListener;
use tokio::process::Command;
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
   let addr = env::args()
       .nth(1)
       .unwrap_or_else(|| "127.0.0.1:8888".to_string());
   println!("Listening on: {}", addr);
   let listener = TcpListener::bind(&addr).await?;
   // 注意这里是一个无条件循环，表明始终处于服务状态
   loop {
       // 等待客户端请求连上来
       let (mut socket, _) = listener.accept().await?;
       // 来一个客户端连接，创建一个对应的新任务
       tokio::spawn(async move {
           // 分配一个缓冲存
           let mut buf = [0; 1024];
           let mut offset = 0;
           // 循环读，因为不能确保一次能从网络线路上读完数据
           loop {
               // 读操作，返回的n表示读了多少个字节
               // 正常情况下，读到数据才会返回，如果没有读到，就会等待
               let n = socket
                   .read(&mut buf[offset..])
                   .await
                   .expect("failed to read data from socket");
               // n返回0的情况，是碰到了EOF，表明远端的写操作已断开，这个一定要判断
               if n == 0 {
                   // 碰到了EOF就直接返回结束此任务，因为后面的操作没了意义
                   return;
               }
               println!("offset: {offset}, n: {n}");
               let end = offset + n;
               // 转换指令为字符串
               if let Ok(directive) = std::str::from_utf8(&buf[..end]) {
                   println!("{directive}");
                   // 执行指令对应的工作
                   let output = process(directive).await;
                   println!("{output}");
                   // 向客户端返回处理结果
                   socket
                       .write_all(&output.as_bytes())
                       .await
                       .expect("failed to write data to socket");
               } else {
                   // 判断是否转换失败，如果失败，就有可能是网络上的数据还没读完
                   // 要继续loop读下一波数据
                   offset = end;
               }
           }
       });
   }
}
async fn process(directive: &str) -> String {
   if directive == "gettime" {
       // 这里我们用了unwrap()是因为我们一般确信执行date命令不会失败
       // 更可靠的做法是对返回的Result作处理
       let output = Command::new("date").output().await.unwrap();
       String::from_utf8(output.stdout).unwrap()
   } else {
       // 如果是其他指令，我们目前返回 无效指令
       "invalid command".to_owned()
   }
}
```

**逐行补充说明（p349-350）**：

| 位置 | 要点 |
|---|---|
| `main` 返回类型 | **`Result<(), Box<dyn std::error::Error>>`**。错误类型部分是一个**用 `Box<T>` 装盒的 trait object**，这个 trait object 是针对标准库中的 **`Error` trait** 的。**凡是实现了 `Error` trait 的类型都可以作为错误类型从 main 函数中返回** |
| 第 12 行 `TcpListener::bind(&addr).await?` | 行末 **`?` 是 Rust 的问号操作符**：`.await` 得到数据后是一个 `Result<>`，如果是 **`Ok` 值就解开它，返回里面的内容**（这里是一个 `TcpListener` 实例）；如果是 **`Err` 值就直接从函数中返回，不再往下执行**。**问号操作符起一个防御式编程的作用，能够让流程代码显得更简洁** |
| 第 15 行 `loop` | **无条件循环（死循环）**。原因：**这是个服务端程序，是需要一直跑着的，退出就意味着出问题了** |
| 第 17 行 `let (mut socket, _) = listener.accept().await?;` | 监听客户端来的连接，**来一个就产生一个 socket 实例**。`let` 后面用了**模式匹配写法，直接把元组析构**了。**如果来了多个连接，就会产生多个 task，它们之间互不干扰，是并发处理的** |
| 第 20 行 `tokio::spawn(async move { ... })` | 针对每一个连上的客户端连接，**创建一个新的 tokio 轻量级线程 task** 来处理对应任务 |
| 第 22 行 `let mut buf = [0; 1024];` | 服务端程序为**每个连接创建了一个缓冲区，大小是 1024 字节**；从网络上读到的数据会放在这个缓冲区里 |
| 第 25 行内层 `loop` | **再次用了一个循环**。因为网络上的数据是呈**流**的形式过来的，在一次 CPU 读取它之前，这些数据**有可能还没完全到达服务器上面**，因此可能需要多次读。**读没读够，可以尝试把已经读到数据转换成字符串，看是否能成功来判断**（作者注明：**这个判断方式并不严谨，这里主要用于说明流程**）。成功就调用 `process()` 业务函数来计算 |
| `n == 0` | **碰到 EOF**，表明远端的写操作已断开，**这个一定要判断**，直接 `return` 结束此任务 |
| `process()` | 异步函数中使用 **`tokio::process::Command`** 类型来调用系统中的 **`date`** 命令（Linux 下查看系统日期时间的命令） |
| 返回数据 | 通过**同一个 socket** 将数据返回给客户端连接：`socket.write_all` |

`date` 命令输出格式示例：

```text
Tue Oct 31 14:56:27 CST 2023
```

> [!warning] Windows 注意（作者原注）
> 「**注：如果你使用 Windows 的话，可以找找 Windows 里的替代命令。**」（见 14.13 留言区 Windows 11 真实报错）
>
> 「在多次读的过程中，要注意**偏移量 `offset` 的处理**。可以看到，代码量虽然不多，但是**充满了细节**，请你仔细品味一下。」

#### 14.6 基于 tokio 实现 tcp client（p351-352）

默认的 `cargo run` **只能启动一个二进制文件**，不能满足「再创建一个可执行程序」的需求，所以要改 `Cargo.toml`，加入：

```toml
[[bin]]
name = "server"
path = "src/server.rs"
[[bin]]
name = "client"
path = "src/client.rs"
```

并把 `src` 目录下的 **`main.rs` 改成 `server.rs`**，同时创建一个新文件 **`client.rs`**。

**客户端完整代码**：

```rust
use std::env;
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpStream;
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
   let addr = env::args()
       .nth(1)
       .unwrap_or_else(|| "127.0.0.1:8888".to_string());
   // 连接到服务端
   let mut stream = TcpStream::connect(&addr).await?;
   // 写入指令数据，这是一种最简单的协议.
   stream.write_all(b"gettime").await?;
   // 等待tcp server的回复，读取内容
   // 这里用动态数组来存储从服务端返回的内容
   let mut buf: Vec<u8> = Vec::with_capacity(8128);
   // 读取的缓冲区
   let mut resp = [0u8; 2048];
   loop {
       // 尝试一次读，返回读到的字节数
       let n = stream.read(&mut resp).await?;
       // 将读到的字节合并到buf中去
       buf.extend_from_slice(&resp[0..n]);
       if n == 0 {
           // 流断掉了
           panic!("Unexpected EOF");
       } else if buf.len() >= 28 {
           // like: "Tue Oct 31 14:56:27 CST 2023"
           // buf 已经填充了足够的内容
           break;
       } else {
           // buf 中还没有足够多的内容，继续填充...
           continue;
       }
   }
   // 转换并打印返回的信息
   let timeinfo = String::from_utf8(buf)?;
   println!("{}", timeinfo);
   Ok(())
}
```

**补充说明（p352）**：

| 位置 | 要点 |
|---|---|
| 第 11 行 `TcpStream::connect(&addr).await?` | 连到服务端上去——**注意这点和服务端的监听是不同的** |
| 第 14 行 `stream.write_all(b"gettime").await?` | 向 tcp 连接中写入协议指令，这里就是**最简单的字节串：`b"gettime"`** |
| 第 17-25 行 | 采用了**另外一种方式**来存储读回来的数据：用动态数组 `Vec` 的 API **`extend_from_slice()`** —— **好处是不需要由自己来维护每次读到的偏移量** |
| 第 21 行 `loop` | 再次使用 `loop`，**还是同样的原因**：网络上的数据流，我们有可能一次读取不完，**需要多次读才行** |
| 第 29 行 `else if buf.len() >= 28` | 跳出此循环的判断条件：**因为我们知道会返回 `date` 命令的输出结果，它是固定的 28 个字节的长度**。作者注明：**「这个条件相当死板，这里也只是起演示作用。」** |

#### 14.7 测试（p353）

| 端 | 命令 | 输出 |
|---|---|---|
| **服务端** | `cargo run --bin server` 或 `cargo run --bin server -- 127.0.0.1:8888` | ```Listening on: 127.0.0.1:8888```<br>```offset: 0, n: 7```<br>```gettime```<br>```Tue Oct 31 15:04:08 CST 2023``` |
| **客户端** | `cargo run --bin client` 或 `cargo run --bin client -- 127.0.0.1:8888` | ```Tue Oct 31 15:07:48 CST 2023``` |

- 「这样，我们就**成功实现了我们的第一个命令行应用**，并完整体验了 tokio 网络编程。」

#### 14.8 Frame 层：为什么要抽象？（p354）

前面实现完成了初步功能，但对初学者来说难度还是比较大，**主要体现在 4 个方面**：

| # | 难点 |
|---|---|
| 1 | **什么时候要加 `loop`，什么时候不加？** |
| 2 | **两个端的合法性判定条件是什么？能否推广到适用面更广的方式？** |
| 3 | **多次读取的偏移量或缓冲区如何准确维护？** |
| 4 | **tcp 网络协议的背景知识**（服务端与客户端的基本概念，**EOF 在什么条件下触发**等等） |

> [!tip] 归类
> 「其中**前面三条都属于实现层面的细节**」，可以来了解一下产生这些复杂性的原因。

**复杂性的来源**：

- 一个 tcp 连接**就像一个管道一样，里面流过的是一个个的字节**，也就是说，它传输的是**一个字节流**。
- 由于网络本身的复杂性（如服务器在很远的地方，数据要经历很多次路由器/交换机才能到达），**有可能一个字节和下一个字节之间会间隔一段时间才能传过来**。
- 这时候，**直接在 socket 上做的一次 `read`，并不能保证就一定读完整了我们想要的内容，有可能只读到了一个片段而已**。
- 「这个问题其实属于**传输层的问题，不应该让上层业务开发人员来担忧**。如果在考虑业务的同时，还要考虑这种底层问题的话，**总会感觉施展不开，各种细节会缠得你寸步难行**。」

**期望的编程接口（A 与 B 的例子）**：

- A 给 B 发送两条消息 `msg_a` 和 `msg_b`，B 接收消息的时候，一般会希望编程接口**每次拿到一个完整的消息**：第一次取是 `msg_a`，**不多也不少**；第二次取是 `msg_b`，**不多也不少**。
- 不希望担心每次取的时候消息可能取不完整，需要用一个循环重复取，并且还得把每次取到的片段拼接成一个大的完整消息内容。
- 「当消息体小的时候，可能问题不明显，当消息体大的时候，比如一次有几兆内容的时候，**这个问题其实就无法忽略了**。」

#### 14.9 Frame 概念与四种编解码器（p355-356）

- tokio 生态引入了 **Frame** 的概念：**Frame 就是一个帧 / 框**，一个 Frame 里可以包含**一段完整的可预期的信息**。
- **相当于它在 tcp 这一层之上又抽象了一层**，封装了「具体怎么读取和切分原始的字节序列」这个问题。
- **Frame 让我们读到的总是业务关心的一批批数据：`msg`**。
- **Frame 机制将网络流的原始字节序列转换成 Frame 序列，并且会自动帮我们确定 Frame 的边界在哪里。**

**Frame 编解码**：Frame 本身**只是一个框的概念**，这个框里面具体填什么格式的内容，是由**编码**决定的——**写入的时候编码，取出的时候需要解码**。

`tokio_util` crate 提供的四种最简单编解码类型：

| 类型 | 说明 |
|---|---|
| **BytesCodec** | **Frame 长度为 1 的编解码。一个字节一个 Frame。** 适用于**文本和二进制的任何网络协议**。如果你的应用就想一个字节一个字节地处理数据流，这个就是合适的选择 |
| **LinesCodec** | **行编解码协议**，它使用 **`\n`** 作为 Frame 之间的分隔。这个协议用得很多，**特别适合文本网络协议** |
| **AnyDelimiterCodec** | **指定间隔符的编解码协议**，相当于 **LinesCodec 的扩展版本**。用这个协议，你可以**自定义任何 Frame 分隔符**，比如 `;`、`,`、`#` 等等。它也比较适用于**文本网络协议** |
| **LengthDelimitedCodec** | **长度分隔编解码协议**。思路：每一个 msg 发送的时候，在它**前面都加上一个固定位数的长度表示前缀**；这样，每次读到这个前缀数字的时候，就知道接下来要读多少个字节，才会形成一个完整的 Frame |

> [!info] 建议复习原书图表：第 356 页 - LengthDelimitedCodec 帧结构示意（语料以 ASCII 图呈现，未标图号）
> 核心结论：**长度前缀法 = 协议设计的典型方法，通用性非常强**。编码后的一个 Frame 结构如下：
> ```
> +----------+--------------------------------+
> | len: u32 |          frame payload         |
> +----------+--------------------------------+
> ```
> 「这个方法是**协议设计的典型方法，具有非常强的通用性**，适用于**文本或二进制的网络协议**。」

- tokio **不仅提供了这些默认的简单的编解码方案，它还允许你自定义 Codec**：如果上面 4 种都不能满足需求，**完全可以按它的规范自定义一个**。
- 本讲选用 **LengthDelimitedCodec**，「只需要在基本的 `TcpStream` 上套一下就可以了」。

#### 14.10 使用 Frame 改造代码（p356-359）

**服务端代码**（`Framed` + `LengthDelimitedCodec`）：

```rust
use bytes::Bytes;
use futures::{SinkExt, StreamExt};
use std::env;
use tokio::net::TcpListener;
use tokio::process::Command;
use tokio_util::codec::{Framed, LengthDelimitedCodec};
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
   let addr = env::args()
       .nth(1)
       .unwrap_or_else(|| "127.0.0.1:8888".to_string());
   println!("Listening on: {}", addr);
   let listener = TcpListener::bind(&addr).await?;
   // 注意这里是一个无条件循环，表明始终处于服务状态
   loop {
       // 等待客户端请求连上来
       let (stream, _) = listener.accept().await?;
       // 包裹成一个Frame stream
       let mut framed_stream = Framed::new(stream, LengthDelimitedCodec::new());
       // 创建子task执行任务
       tokio::spawn(async move {
           // 等待读取一个一个msg，如果返回None，会退出这个循环
           while let Some(msg) = framed_stream.next().await {
               match msg {
                   Ok(msg) => {
                       // 解析指令，执行任务
                       let directive = String::from_utf8(msg.to_vec())
                           .expect("error when converting to string directive.")
                       println!("{directive}");
                       let output = process(&directive).await;
                       println!("{output}");
                       // 返回执行结果
                       _ = framed_stream.send(Bytes::from(output)).await;
                   }
                   Err(e) => {
                       println!("{e:?}");
                   }
               }
           }
       });
   }
}
async fn process(directive: &str) -> String {
   if directive == "gettime" {
       // 这里我们用了unwrap()是因为我们一般确信执行date命令不会失败
       // 更可靠的做法是对返回的Result作处理
       let output = Command::new("date").output().await.unwrap();
       String::from_utf8(output.stdout).unwrap()
   } else {
       // 如果是其他指令，我们目前返回 无效指令
       "invalid command".to_owned()
   }
}
```

> [!tip] 改造要点（p358）
> 在监听到连接 stream（第 19 行）后，**把它包裹成 Frame stream**（第 21 行：`Framed::new(stream, LengthDelimitedCodec::new())`），然后使用 **`while let` 配合 `framed_stream.next()`** 对这个流进行迭代，就读出了里面**一帧一帧的数据 `msg`**。需要返回结果的时候，使用 **`framed_stream.send()`** 就可以了。

**客户端代码**：

```rust
use bytes::Bytes;
use futures::{SinkExt, StreamExt};
use std::env;
use tokio::net::TcpStream;
use tokio_util::codec::{Framed, LengthDelimitedCodec};
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
   let addr = env::args()
       .nth(1)
       .unwrap_or_else(|| "127.0.0.1:8888".to_string());
   // 连接到服务端
   let stream = TcpStream::connect(&addr).await?;
   // 包裹成 Frame stream
   let mut framed_stream = Framed::new(stream, LengthDelimitedCodec::new());
   // 发送指令
   framed_stream.send(Bytes::from("gettime")).await?;
   // 读取返回数据，这里只读一次
   if let Some(msg) = framed_stream.next().await {
       match msg {
           Ok(msg) => {
               let timeinfo = String::from_utf8(msg.to_vec())?;
               println!("{}", timeinfo);
           }
           Err(e) => return Err(e.into()),
       }
   }
   Ok(())
}
```

> [!tip] 客户端改造要点（p359）
> 在连接到服务器、得到连接 stream（第 13 行）后，**把它包裹成 Frame stream**（第 15 行），然后使用 **`framed_stream.send()`** 发送一条指令，在后面用**迭代器方法**等待指令执行后返回的内容 `msg`。**对 `msg` 的处理方式和服务端代码一致**。

> [!abstract] 改造效果（作者原话）
> 「可以看到，经过 **Frame 层抽象后，大大精简了代码逻辑，整体变得非常清爽**。最关键的是，改造后的代码实际**完全重塑了程序员的心智模型**：我们**不再需要关注底层传输的大量细节**了，真正实现了**面向业务编码**，可以按时下班了，非常开心。」

> [!note] 完整代码
> 作者原注：**「这节课的完整代码点击『这里』可以获取。」**（语料中该链接仅有锚文本「这里」，**实际 URL 未在语料中给出**，需回到原书/原文获取。）

#### 14.11 小结（p359）

- 本讲学习了如何**循序渐进地基于 tokio 开发一个服务端和客户端 tcp 网络应用命令行程序**。
- 「网络编程有其复杂性在里面，所以这节课我们应该**重点掌握使用 Frame 的编程模型，同时了解原始字节流的处理原理**。」
- 知识点回顾清单：

| # | 知识点 |
|---|---|
| 1 | Rust 中**命令行参数的获取方式** |
| 2 | 在 **`Cargo.toml`** 配置文件中**添加依赖** |
| 3 | 在服务端**建立 tcp listener**（原文写作 `lisener`，**疑为拼写笔误**） |
| 4 | **根据新的连接创建新的 task** |
| 5 | **读取 tcp 数据输入，以及写入返回内容** |
| 6 | **建立 tcp client 连接** |
| 7 | **编译测试 Rust 命令行程序** |
| 8 | **tokio 的 Frame 概念和编解码** |
| 9 | **使用 Frame 简化网络编程** |

#### 14.12 思考题（p360）

> [!question] 请思考 2 个问题
> 1. **EOF 是什么，什么时候会碰到 EOF？**
> 2. **请问 `stream.read_to_end()` 接口能读完网络连接中的数据吗？**

#### 14.13 留言与作者回复（p360-362）

| 读者 | 内容 | 作者回复 |
|---|---|---|
| **哄哄**（北京） | 应该用什么已有的 crate 包，感觉也是新人的一个问题。请问上哪能快速认识常用第三方包呢？ | **「crates.io, lib.rs, https://github.com/rust-unofficial/awesome-rust」** |
| **PEtFiSh**（四川） | **EOF: End of file**。在 linux 万物皆 file 的情况下 connection 也可以是一个 file，所以**当 Connection 关闭的时候，就会产生 EOF**。`stream.read_to_end()` 是**持续 `read()` 直到 EOF**，因此能够读完网络里的数据；如果使用 `stream.read_to_end(&mut buf).await?;` 读取的话，**会持续 wait，直到连接关闭才能进行后续的操作**。 | **「👍，真棒！」** |
| **A0.何文祥**（广东） | **`cargo new --bin getinf` 应为 `cargo new --bin getinfo`** | 编辑回复：**「再次感谢🤝」**（**确认原文笔误**） |

> [!warning] Windows 11 真实报错（Andylinge，江苏）
> 「Windows 11 报如下错误，大家可以把 process 里面的获取时间命令自己用 Rust 重写一下。」
> ```text
> Listening on: 127.0.0.1:8880
> Accepted a connection from: 127.0.0.1:9354
> gettime
> thread 'tokio-runtime-worker' panicked at src/server.rs:80:58:
> called `Result::unwrap()` on an `Err` value: Error { kind: NotFound, message: "program no
> t found" }
> note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
> error: process didn't exit successfully: `r14_tokio
> \getinfo\target\debug\server.exe` (exit code: 0xc000013a, STATUS_CONTROL_C_EXIT)
> ```
> 作者回复：**「对的，`date` 命令是 linux 下的，抱歉忘了这个细节，后面想办法补充说明一下。」**
> → 复习提示：`Command::new("date")` 在 Windows 下会 `NotFound` 并 panic；跨平台需用 Rust 自行实现取时间。

| 读者 | 内容 | 作者回复 |
|---|---|---|
| **学水**（加拿大） | 感觉这部分内容和 **java 的 netty 包**有点像 | **「对的，其实网络编程到了底层基本都是这个样子了。」** |
| **学水**（加拿大） | 第一版 server 代码，**没读到完整请求的话，为啥更新 `offset` 为 `n` 而不是 `end` 呢** | **「恭喜同学，你找到了一条虫子。👍」** |

> [!warning] 第一版代码 offset 维护的 bug（作者已确认）
> 读者质疑「没读到完整请求时，为啥更新 `offset` 为 `n` 而不是 `end`」，作者回复**「恭喜同学，你找到了一条虫子 👍」**——即**确认第一版 server 代码在偏移量维护上存在问题**。
> **语料正文 else 分支实际写作 `offset = end;`**（与读者所指 `offset = n` 的版本不一致，疑为读者看到的是更早版本或线上版本）。复习时请**以实际代码为准，并重点留意该偏移量维护细节**——这正是 14.8 中「难点 3：多次读取的偏移量或缓冲区如何准确维护」的真实案例。

### 15｜tokio编程：在多任务之间操作同一片数据（p363）

> [!abstract] 本讲主线
> 目标：**在 tokio 的多个并发任务之间共享并更新同一片数据**。用「四次方案尝试 + 四次被编译器拒绝」的真实推演，最终收敛到 **`Arc<Mutex<T>>`** 这一固定模式（社区称为 **「Rust 三板斧」：`Arc` + `Mutex` + `clone()`**）。
> 灵魂结论：**Rust **所有权** 模型在并发场景下发挥关键作用——一旦你在所有权指导下写出并发代码，就一定不会产生竞争条件导致的概率性 Bug。**

#### 15.1 引子：各语言的并发共享方案（p363）

- **并发任务之间如何共享数据是一个非常重要的课题，在所有语言中都会碰到**，不同语言提供的方案支持不尽相同：
  - **Erlang**：默认只提供**消息模型**。
  - **Golang**：推荐使用 **channel** 来在并发任务之间进行同步。
- **Rust** 考虑到其应用领域的广泛性和多样性，**提供了多种机制**来达到这一目的，需要**根据不同的场景自行选择最合适的机制**。

> [!tip] 学习成本的另一面
> 「所以相对来说，Rust 在这方面要学的知识点要多一些，**好处是它在几乎所有场景中都能做到最好**。」

#### 15.2 任务目标（p363）

- **定义一个内存数据库 `db`，在不同的子任务中，并发地向这个内存数据库更新数据。**

#### 15.3 潜在问题：没有协同机制会怎样（p363-364）

- 为简化问题，**把 `Vec<u32>` 当作 db**，db 中现在有 10 个数据：

```rust
let mut db: Vec<u32> = vec![1,2,3,4,5,6,7,8,9,10];
```

- 场景：两个任务 **task_a** 和 **task_b** 都想更新 db 里的第 4 个元素 **`db[4]`**：**task_a 想更新成 50，task_b 想更新成 100**。
- 前提：**这两个任务之间是没有协同机制的**，也就是互相不知道对方的存在，更不知道对方要干嘛。

**紊乱推演（逐步）**：

| 步 | 发生的事 |
|---|---|
| 1 | 两个任务**几乎同时**发起更新请求 |
| 2 | task_a **领先一点点时间**，`db[4]` 先被更新成 **50**；但它得**校验**更新正确没，于是发起索引请求把 `db[4]` 取出来看看是不是 50 |
| 3 | 但在 task_a **去检查 `db[4]` 的值之前极小的一个时间片段**里，**task_b 的更新也发生了**，`db[4]` 被更新成 **100** |
| 4 | task_a 取回值之后，发现值是 **100** —— **很奇怪**，并判断自己没有更新成功，**有可能再更新一次**，再次把 `db[4]` 置为 50 |
| 5 | 这又可能**对 task_b 的校验机制造成干扰** —— **于是整个系统就开始紊乱了** |

#### 15.4 方案一：全局变量（p364-366）

思路：用全局变量 `DB`（`Vec<u32>` 类型）实现多任务数据共享，每个任务都能访问并向里 push。

**尝试 1：不可变 static**

```rust
static DB: Vec<u32> = Vec::new();
fn main() {
   DB.push(10);
}
```

报错：

```text
error[E0596]: cannot borrow immutable static item `DB` as mutable
--> src/main.rs:4:5
 |
4 |     DB.push(10);
 |     ^^^^^^^^^^^ cannot borrow as mutable
```

**尝试 2：加 `mut`**

```rust
static mut DB: Vec<u32> = Vec::new();
fn main() {
   DB.push(10);
}
```

还是出错：

```text
error[E0133]: use of mutable static is unsafe and requires unsafe function or blo
--> src/main.rs:4:5
 |
4 |     DB.push(10);
 |     ^^^^^^^^^^^ use of mutable static
 |
 = note: mutable statics can be mutated by multiple threads: aliasing violations
```

> [!warning] 结论（p366）
> Rust 编译器报错说，**要使用可变的静态全局变量是不安全的，需要用到 `unsafe` 功能**。
> 「总之，**Rust 不推荐使用全局（静态）变量**。因为全局变量不是一个好的方案，**特别是对于多任务并发程序来说，应该尽可能避免**。」

> [!tip] 转向
> 那既然全局变量不能用了，有一个可行的选择是：**在 main 函数中创建一个对象实例，把这个实例传给各个任务**。因为这个实例是在 main 函数中创建的，**它的生命期跟 main 函数一样长，所以也相当于全局变量了**。

#### 15.5 方案二：main 函数中的对象（p366-370）

**先验证在 main 中直接操作（可以）**：

```rust
fn main() {
   let mut db: Vec<u32> = vec![1,2,3,4,5,6,7,8,9,10];
   db[4] = 50;
}
```

**再尝试在 main 中创建一个 tokio 任务**：

```rust
#[tokio::main]
async fn main() {
   let mut db: Vec<u32> = vec![1,2,3,4,5,6,7,8,9,10];
   let task_a = tokio::task::spawn(async {
       db[4] = 50;
   });
   _ = task_a.await.unwrap();
   println!("{:?}", db);
}
```

> [!warning] 编译错误 E0373（p367）——async 块可能活得比当前函数更久
> ```text
> error[E0373]: async block may outlive the current function, but it borrows `db`, 
> --> src/main.rs:5:37
>  |
> 5 |       let task_a = tokio::task::spawn(async {
>  |  _____________________________________^
> 6 | |         db[4] = 50;
>  | |         -- `db` is borrowed here
> 7 | |     });
>  | |_____^ may outlive borrowed value `db`
>  |
>  = note: async blocks are not executed immediately and must either take refere
> help: to force the async block to take ownership of `db` (and any other refere
>  |
> 5 |     let task_a = tokio::task::spawn(async move {
>  |                                           ++++
> ```
>
> **分析**：错误第 1 行说，**任何异步块都有可能超出当前函数的生存期**，但它里面依赖的 `db` 是在当前函数定义的，因此在异步块执行的时候，**`db` 指向的对象有可能会消失，从而出错**。
> **错误原因跟 **所有权** 相关**：**task_a 运行的生存时间段有可能超过 main task 生存的时间段**，所以 task_a 里的 async 块中**直接借用** main 函数中的局部变量 `db` 会有所有权相关风险。

> [!question] 疑问：我们不是在 main 中手动 `.await` 了吗？
> 会等待这个子 task 的返回结果，**但是 Rust 并没有分析到这一点**。它可能会觉得你在 `task_a.await` 这一句之前**其实是有机会将 `db` 给弄消失的**——比如手动 `drop()` 掉这个 db，或者说调用了什么别的函数，把 db 的所有权在那里给消耗了。

**按编译器建议加 `move`**（错误信息第 12 行建议「这样指明强制将 db 的所有权移动进 task_ 里去」）：

```rust
#[tokio::main]
async fn main() {
   let mut db: Vec<u32> = vec![1,2,3,4,5,6,7,8,9,10];
   let task_a = tokio::task::spawn(async move {
       db[4] = 50;
   });
   _ = task_a.await.unwrap();
   println!("{:?}", db);
}
```

> [!warning] 编译错误 E0382（p368）——仍然出错，报错信息换了
> ```text
> error[E0382]: borrow of moved value: `db`
>  --> src/main.rs:10:22
>   |
> 3  |       let mut db: Vec<u32> = vec![1,2,3,4,5,6,7,8,9,10];
>   |           ------ move occurs because `db` has type `Vec<u32>`, which does no
> 4  |
> 5  |       let task_a = tokio::task::spawn(async move {
>   |  _____________________________________-
> 6  | |         db[4] = 50;
>   | |         -- variable moved due to use in generator
> 7  | |     });
>   | |_____- value moved here
> ...
> 10 |       println!("{:?}", db);
>   |                        ^^ value borrowed here after move
> ```
>
> 说明：**`db` 已经被移动到了 task_a 里了，所以在 main 函数中访问不到**。
> 「这种严苛性，**对于从其他语言过来的新手来说，确实令人崩溃**。不过反过来想想 **Rust 确实把细节抠得很死，这也是它比其他语言安全的原因**。」

**去掉 main 中的打印，能编译通过**：

```rust
#[tokio::main]
async fn main() {
   let mut db: Vec<u32> = vec![1,2,3,4,5,6,7,8,9,10];
   let task_a = tokio::task::spawn(async move {
       db[4] = 50;
   });
   _ = task_a.await.unwrap();
}
```

**增加第二个任务（测试并发）**（p369）：

```rust
use tokio::task;
#[tokio::main]
async fn main() {
   let mut db: Vec<u32> = vec![1,2,3,4,5,6,7,8,9,10];
   
   let task_a = task::spawn(async move {
       db[4] = 50;
   });
   let task_b = task::spawn(async move {
       db[4] = 100;
   });
   _ = task_a.await.unwrap();
   _ = task_b.await.unwrap();
}
```

> [!note] 不需要编译也能预判
> 「这种写法**明显会有问题，我们甚至不需要编译就可以知道，因为出现了两次 `async move` 块**。**db 在第一个 async move 时已经被移动进 task_a 了，后面不可能再移动进 task_b。**」

编译验证（p370）：

```text
error[E0382]: use of moved value: `db`
 --> src/main.rs:10:30
  |
5  |       let mut db: Vec<u32> = vec![1,2,3,4,5,6,7,8,9,10];
  |           ------ move occurs because `db` has type `Vec<u32>`, which does no
6  |       
7  |       let task_a = task::spawn(async move {
  |  ______________________________-
8  | |         db[4] = 50;
  | |         -- variable moved due to use in generator
9  | |     });
  | |_____- value moved here
10 |       let task_b = task::spawn(async move {
  |  ______________________________^
11 | |         db[4] = 100;
  | |         -- use occurs due to use in generator
12 | |     });
  | |_____^ value used here after move
```

#### 15.6 方案三：利用 Arc（p370-371）

- 回想**第 12 讲**讲过的 **`Arc`** 这个**智能指针**：**它可以让多个持有者共享对同一资源的所有权**。
- **但是 Arc 也有一个巨大的限制，就是它无法修改被包裹的值。**

```rust
use std::sync::Arc;
#[tokio::main]
async fn main() {
   let mut db: Vec<u32> = vec![1,2,3,4,5,6,7,8,9,10];
   let arc_db = Arc::new(db);
   let arc_db2 = arc_db.clone();
   let task_a = tokio::task::spawn(async move {
       arc_db[4] = 50;
   });
   let task_b = tokio::task::spawn(async move {
       arc_db2[4] = 100;
   });
   _ = task_a.await.unwrap();
   _ = task_b.await.unwrap();
   // println!("{:?}", db);
}
```

> [!warning] 编译错误 E0596（p371）——不出所料，仍然编译不通过
> ```text
> error[E0596]: cannot borrow data in an `Arc` as mutable
>  --> src/main.rs:10:9
>   |
> 10 |         arc_db[4] = 50;
>   |         ^^^^^^ cannot borrow as mutable
>   |
>   = help: trait `DerefMut` is required to modify through a dereference, but it i
> error[E0596]: cannot borrow data in an `Arc` as mutable
>  --> src/main.rs:13:9
>   |
> 13 |         arc_db2[4] = 100;
>   |         ^^^^^^^ cannot borrow as mutable
>   |
>   = help: trait `DerefMut` is required to modify through a dereference, but it i
> ```
>
> 结论：**通过 `Arc<T>` 没办法修改里面的值**（呼应第 12 讲：`Arc` **没有实现 `DerefMut`**，且 T 不能被移出）。

> [!tip] 但方向是对的
> 「虽然现在我们的代码还是没有编译通过，但是**思路是没问题的**：要在并发的多个任务中，访问同一个资源，那么**必然涉及到多所有权，所以使用 Arc 是完全没有问题的**。现在的问题是，有没有办法更改被 Arc 包裹起来的值。**答案是有的，利用 Mutex 就可以。**」

#### 15.7 方案四：Arc + Mutex（p371-373）

> [!abstract] 为什么必须用锁
> 「一个多任务并发编程要修改同一个值，**那必然要防止修改冲突**，这就不得不用到计算机领域里一个常见的工具——**锁**。」

**Mutex（互斥锁）语义**：

| 要点 | 说明 |
|---|---|
| 基本性质 | 被 **Mutex** 包裹住的对象，**同时只能存在一个 reader 或一个 writer** |
| 使用方式 | 要先**获得 Mutex 锁**，成功后，才能读或写这个锁里面的值 |
| 互斥性 | **多个任务不能同时获得同一个 Mutex 锁** |
| 等待与释放 | 当一个任务持有 Mutex 锁时，**其他任务会处于等待状态**，直到那个任务用完了 Mutex 锁，并**自动释放**了它 |

**最终可用代码**（p372）：

```rust
use std::sync::Arc;
use tokio::sync::Mutex;
#[tokio::main]
async fn main() {
   let db: Vec<u32> = vec![1,2,3,4,5,6,7,8,9,10];
   let arc_db = Arc::new(Mutex::new(db));  // 加锁
   let arc_db2 = arc_db.clone();
   let arc_db3 = arc_db.clone();
   let task_a = tokio::task::spawn(async move {
       let mut db = arc_db.lock().await;  // 获取锁
       db[4] = 50;
       assert_eq!(db[4], 50);             // 校验值
   });
   let task_b = tokio::task::spawn(async move {
       let mut db = arc_db2.lock().await;  // 获取锁
       db[4] = 100;
       assert_eq!(db[4], 100);            // 校验值
   });
   _ = task_a.await.unwrap();
   _ = task_b.await.unwrap();
   println!("{:?}", arc_db3.lock().await);  // 获取锁
}
// 输出
[1, 2, 3, 4, 100, 6, 7, 8, 9, 10]
```

**要点解释**：

| 位置 | 说明 |
|---|---|
| 第 7 行 | 使用 **`Arc::new(Mutex::new())` 组合把 db 包了两层：外层是 `Arc`，里层是 `Mutex`** |
| 克隆 | 把 `arc_db` **克隆了两次**，这种克隆**只是增加 Arc 的引用计数，代价非常低** |
| 取锁 | 每次使用时，**先通过 `arc_db.lock().await` 这种方式获得锁**，再等待取出锁中对象的引用（这里也就是 `Vec` 的引用），然后通过这个引用去更新 db 的值 |
| 打印 | **利用 Arc 与 Mutex 的组合，还顺便解决了在 main task 不能打印这个 db 的问题**（多 clone 一份 `arc_db3` 来打印） |

> [!abstract] 「Rust 三板斧」（p373）
> 「在 Rust 中，**`Arc<Mutex<T>>` 是一对很常见的组合**，利用它们的组合技术，**基本上可以满足绝大部分的并发编程场景**。
> 有了这两兄弟的加持，我们用 Rust 写业务代码就**变得像 Java 一样高效、便捷**。相对于 Go、Python 或 JavaScript 来说，Rust 的异步并发编程代码稍微有些繁琐，但是**它的模式是非常固定的，最后这个示例里的模式可以无脑使用**。正因为如此，**`Arc`、`Mutex` 和 `clone()` 一起，被社区叫做「Rust 三板斧」**，就是因为它们**简单粗暴，方便好用**。」

#### 15.8 其他锁：tokio::sync::RwLock（p373-374）

**RwLock 是读写锁**。与 Mutex 的区别：

| 对比项 | **Mutex** | **RwLock** |
|---|---|---|
| 读-读 | **同时只有一个能拿到锁**：一个 task 在读，另一个 task 也想读时，**仍然需要等待**第一个 task 先释放锁 | 当一个任务拿的是**读锁**时，其他任务**也能再拿到读锁**，**多个读锁之间可以同时存在** |
| 写锁获取 | 读或写都是独占 | 想拿**写锁**时，必须**等待其他所有读锁或写锁释放**后才能拿到 |
| 持写锁时 | — | 其他任务**只能等待它完成后才能继续操作**，不管其他任务是要写还是读 |
| 性能结论 | 「所以在**读比较多的情况下，Mutex 的运行效率不是太理想**」 | 「在**读操作比写操作多很多**的情况下，**RwLock 的性能会比 Mutex 好很多**」 |

> [!tip] 与引用规则的对应
> 「**对于写来讲，RwLock 是排斥型访问；对于读来讲，RwLock 提供了共享访问。这一点与不可变引用和可变引用的关系特别像。**」（呼应 **借用检查** 的「一写或多读」）

**示例**：

```rust
use tokio::sync::RwLock;
#[tokio::main]
async fn main() {
   let lock = RwLock::new(5);
   // 多个读锁可以同时存在
   {
       let r1 = lock.read().await;
       let r2 = lock.read().await;
       assert_eq!(*r1, 5);
       assert_eq!(*r2, 5);
   } // 在这一句结束时，两个读锁都释放掉了
   
   // 同时只能存在一个写锁
   {
       let mut w = lock.write().await;
       *w += 1;
       assert_eq!(*w, 6);
   } // 在这一句结束时，写锁释放掉了
}
```

#### 15.9 std::sync::atomic：简单类型的原子锁（p374-375）

- 如果共享数据的只是一些**简单类型**（`bool`、`i32`、`u8`、`usize` 等），就**不需要使用 Mutex 或 RwLock 把这些类型包起来**（比如 `Arc<Mutex<u32>>`），可以**直接用 Rust 标准库里提供的原子类型**。
- `std::sync::atomic` 模块下提供很多原子类型，比如 **`AtomicBool`、`AtomicI8`、`AtomicI16`** 等等。
- **`Mutex<u32>` 对应的原子类型是 `std::sync::atomic::AtomicU32`。**

```rust
use std::sync::atomic::AtomicU32;
fn main() {
   // 创建
   let atomic_forty_two = AtomicU32::new(42);
   let arc_data = Arc::new(atomic_forty_two);
   
   let mut some_var = AtomicU32::new(10);
   // 更新
   *some_var.get_mut() = 5;
   assert_eq!(*some_var.get_mut(), 5);
}
```

> [!note] 为什么要单独提原子类型
> 「其他类型按类似的方式使用就可以了。**原子类型之所以会单独提出来，是因为它是锁的基础**，其他的锁会**建立在这些基础原子类型之上**；这些原子类型也可以**充分利用硬件提供的关于原子操作的支持**，从而提高应用的性能。」
>
> 作者原注：**在多核 CPU 中，常见的硬件支持原子操作的方法包括 CPU 中的缓存一致性协议、总线锁定等机制**，可以使多个线程或进程同时对同一变量进行原子操作时，**不会出现数据竞争和线程同步的问题**。

> [!tip] 延伸阅读
> 「**锁（lock）和无锁（lock-free）**是计算机科学领域一个非常大的课题，Rust 有本书 **《Rust Atomics and Locks》** 专门讲这个，有兴趣的话你可以看一看。」

#### 15.10 小结（p375）

- 本讲通过**一步步验证**的方式，学习了在 Rust 和 tokio 中如何在多个任务中操作共享数据；**经过多次被编译器拒绝的痛苦**，最后得到了一个相当舒服的方案。
- 「这个方案可以供我们以后在做并发编程时使用，**使用时的模式非常固定，没有什么心智负担**。整个探索过程虽然比较辛苦，但是结果却是比较美好的。**这也许就是 Rust 的学习过程吧，先苦后甜。**」

> [!abstract] 本讲灵魂结论
> 「在整个探索过程中，我们也能深切体会 **Rust 所有权模型在并发场景下发挥的重要作用**。如果你想让程序编译通过，那么**必须严格遵守 Rust 的所有权模型**；一旦你在 Rust 的所有权指导下捣鼓出了并发代码，**那么你的并发代码就一定不会产生由于竞争条件而导致的概率性 Bug**。
> 如果你有这方面的经验教训，你一定会特别憎恶这种概率性的 Bug，因为**有可能仅仅是重现 Bug 现场就要花一个月的时间**。同时，你会爱上 Rust，因为它**从语言层面就帮我们杜绝了这种情况**，让我们的线上服务特别稳定，**晚上可以安心睡觉了**。」

#### 15.11 思考题（p375-376）

> [!question] 这节课代码里下面这两句的意义是什么，第一行会阻塞第二句吗？
> ```rust
>    _ = task_a.await.unwrap();
>    _ = task_b.await.unwrap();
> ```

#### 15.12 留言与作者回复（p376-379）

| 读者 | 内容 | 作者回复 |
|---|---|---|
| **Geek_72807e**（山西） | 方案四中，会不会出现**两次修改操作顺序不确定**的问题，最终结构可以是 40，也会是 100？（**语料写作「40」，疑为「50」笔误**） | **「很棒的思考👍，有可能出现。看哪个任务后执行完成，后抢到锁。」** |
| **-**（北京） | 有个疑问，`Arc::new(Mutex::new(db))` 后**可以将一个不可变的变量变成可变变量**？这是什么原因 | **「思考得很棒，前后联系起来了。arc mutex 其实是拿到了对象所有权，有所有权了当然修改值就方便了。跟前面并不冲突，当然如果还想深入下去，可以看看 内部可变性 这个概念。」** |
| **PEtFiSh**（上海） | `await` 代码会持续等待直到任务结束，因此在 main thread 里**第一行会阻塞第二行**。但这**不会让 task_a 阻塞 task_b**。加入 `await` 可以使最后的 `println!` 打印两个任务执行完以后被修改的 db 值；如果不加入 `await`，有一定几率最后 `println!` 打印的还是原始的 db | **「👍」** |
| **lilp**（广东） | 1. 应该是**防止这两个任务还没走完，主线程就结束了**？2. **不会阻塞**。这两个任务同时启动，顺序完成；不管怎么抢锁，最后完成顺序还是和 main 中写的 `.await()` 顺序一样。 | **「1 是的。 2 `spawn` 后就立即执行。后面这两句只是等待任务返回。在执行第二句之前有可能第二个任务已经执行完了，第二句只是把其任务的返回值取回来。」** |
| **Taozi**（上海） | 关于 arc 里面为何需要套 lock 才能修改值——**为了在运行时保证内存安全**。为什么说在「运行时」，因为还有对应的在「静态时」：每个值都有一个 owner，保证 owner 在作用域结束时释放值，这**可以通过代码静态分析**出来；**所有权不能静态确定**时，就需要 **Arc 这个第三方来持有所有权，动态决定何时释放值**，原理就是**引用计数**。同样，「一个值只能同时存在一个可变借用或多个不可变借用」也可**通过静态分析保证**，但**在 arc 这里只能通过加锁在运行时保证**这点。 | **「👍很棒的分析，赞」** |
| **Lin**（北京） | 太方便了，不像 java，即使有各种同步锁也要考虑多种情况下的不一致 | **「不错👌」** |
| **哄哄**（北京） | 看命名是否规范，有些人会将 future 命名为 task。如果 task_a 和 task_b 都是 **task**，那么他们都会在各自执行，**task_b 不需要等待 task_a 完成才开始执行，而是在 `spawn` 之后就开始执行**；如果 task_a 和 task_b 都是 **future**，那么就是**按照顺序执行，task_b 必须等待 task_a 完成才能执行**。 | **「对，关键点在于 `spawn`，下一节会专门提到这个。」** |
| **哄哄**（北京） | Rwlock：怎么理解 **Each read and write should be run in its own task. Otherwise, they can cause a deadlock.** | **「对的，可以参考一下这个例子 https://github.com/Amanieu/parking_lot/issues/212 。关于 rust 中的 deadlock 我后面会在这个课程之外单独写专题分析。」** |
| **谢鸿旺**（广东） | 会（阻塞），因为要获取 mutex | **「不会，你执行就知道了。原因在下一讲有讲。」** |
| **伯阳**（北京） | 确实比其他语言方便多一些 | **「666」** |

## 复习检查清单

> [!question] 自测 1：所有权三定义与 Copy 语义
> 说出**所有权**的**三条定义**；为什么默认不可变变量重新赋值要加 `mut`（`E0384`）？哪些类型是**默认复制**的（说出 7 种）？`Copy` 与 `Clone` 的关系是什么（`Copy: Clone`）？

> [!question] 自测 2：借用检查两铁律与作用域
> 复述**借用检查**的两条铁律；为什么引用型变量的作用域是「定义到最后一次使用」而不是「到花括号结束」？`E0596` / `E0502` / `E0499` / `E0506` / `E0382` 分别对应什么违规？

> [!question] 自测 3：字符串家族
> 一口气说出 6 类字符串形式，并说明 `String` 与 `&str` 的转换关系；`&String` 为什么能当 `&str` 用（`Deref`）？为什么 `&str` 下标切割可能 panic？`Path/PathBuf`、`OsStr/OsString`、`CStr/CString` 三对偶各自解决什么问题？

> [!question] 自测 4：struct / enum / 模式匹配
> 命名结构体 / 元组结构体 / 单元结构体的区别？什么是**部分移动**？`match` 为什么必须穷尽（`E0004`）？`if let` / `while let` / `ref` / `ref mut` 各自适用场景？

> [!question] 自测 5：**泛型**与单态化
> 什么是**编译期单态化**？`turbofish` `::<>` 什么时候必须写？类型参数与关联类型有哪两点关键差异？为什么 `Add` 用关联类型而不能用类型参数做重载（`E0119`）？

> [!question] 自测 6：**trait** 作为约束 + 能力配置
> trait 的三重身份是什么？关联函数 / 关联类型 / 关联常量怎么写？什么是**孤儿规则**（`E0117`）？同名方法冲突时如何用**完全限定语法** `<A as Trait>::method()` 消歧（`E0034`）？

> [!question] 自测 7：`impl Trait` vs `dyn Trait`
> 静态分发与动态分发的区别？为什么 `-> dyn Trait` 会报 `E0746`？为什么 `if/else` 两分支返回不同类型会报 `E0308`？什么是**对象安全**？`Box<dyn Trait>` 为何能装进 `Vec`？

> [!question] 自测 8：常见 trait 速记
> `Default` / `Display` / `ToString` / `Debug` / `PartialEq` / `Eq` / `PartialOrd` / `Ord` / `Add` / `Clone` / `Copy` / `ToOwned` / `Deref` / `Drop` / `From` / `Into` / `TryFrom` / `TryInto` / `FromStr` / `AsRef` —— **各用一句话说清用途**；特别记住：**`NaN != NaN` 所以 `f32/f64` 只有 `PartialOrd` 没有 `Ord`**。

> [!question] 自测 9：**智能指针** `Box` 与 `Arc`
> `Box<T>` 的三大用途？为什么 `Box<T>` 可以 `DerefMut` 而 `Arc<T>` 不行？`Arc::clone()` 到底克隆了什么？为什么 `Arc<T>` 里的 T **不能被移出**（与 `Box` 的关键差异）？

> [!question] 自测 10：**错误处理** `Option` / `Result`
> 解包的 4 个方法（`expect` / `unwrap` / `unwrap_or` / `unwrap_or_default`）与不解包的常用方法（`map` / `and_then` / `map_err` / `as_ref` / `as_mut` / `take` / `replace` / `ok_or` / `ok` / `err`）分别是什么？`?` 问号操作符的展开语义？

> [!question] 自测 11：迭代器三种形态
> `iter()` / `iter_mut()` / `into_iter()` 的所有权差异？`for` 循环展开成什么？为什么下标访问 `Vec<String>` 不能 move（`E0507`）而 `Vec<u32>` 可以？

> [!question] 自测 12：**异步编程** 的「鸡生蛋」困境
> 为什么 `async fn` 定义了不会自动执行？`E0728` 与 `E0752` 分别是什么？为什么 `main` 不能加 `async`？`block_on()` 的本质是什么？

> [!question] 自测 13：Runtime 的 6 项职责
> 复述异步运行时要干的 6 件事（执行 / 暂停 / 缓存状态 / 注册外部事件 / 唤醒恢复 / 调度）；`reactor` 与 `executor` 分别干什么？

> [!question] 自测 14：tokio 的 M:N 合作式模型
> M 和 N 分别指什么？默认 N 等于多少？**合作式**与 Go 的**抢占式** Goroutine 区别？为什么说「一个 task 没遇到 `.await` 之前不会主动交出 CPU 核」？

> [!question] 自测 15：**并发** task 与 JoinHandler
> `task::spawn()` 返回什么？为什么对 handler `.await` 得到的是 `Result` 而不是直接的值？父 task 结束对子 task 有什么影响？批量任务如何收集结果？

> [!question] 自测 16：哪些操作要加 `.await`
> 判断口诀是什么？`net` / `fs` / 定时器 / `channel`（四种）/ `signal` / `process` 分别属于哪类？为什么 `Vec<T>`、`HashMap<K,V>` 的操作**不能**加 `.await`？

> [!question] 自测 17：Frame 层为什么要存在
> tcp 传输的是字节流，直接 `read` 有什么风险？`tokio_util` 的四种编解码器（`BytesCodec` / `LinesCodec` / `AnyDelimiterCodec` / `LengthDelimitedCodec`）各自适用什么场景？为什么说 Frame **重塑了心智模型**？

> [!question] 自测 18：`EOF` 与 `read_to_end`
> EOF 是什么、什么时候触发（提示：Connection 关闭时）？`stream.read_to_end()` 能读完网络数据吗？代价是什么？

> [!question] 自测 19：共享数据的四次方案推演
> 按序复述：全局变量（`E0596` → `E0133`）→ main 中的对象（`E0373` → `E0382`）→ `Arc`（`E0596` 不能改）→ **`Arc<Mutex<T>>`（成功）**。每一步被拒的根本原因是什么？

> [!question] 自测 20：「Rust 三板斧」与原子类型
> `Arc` + `Mutex` + `clone()` 为什么叫三板斧？`RwLock` 与 `Mutex` 在「读多」场景下的差异？简单类型（`u32`/`bool` 等）为什么可以用 `std::sync::atomic` 而不必加锁？

## 相关笔记

- [[Rust]]
- **所有权**
- **借用检查**
- **生命周期**
- **字符串**
- **泛型**
- **trait**
- **错误处理**
- **迭代器**
- **智能指针**
- **并发**
- **异步编程**
- **模式匹配**
- **Cargo**
- **面向对象**
- **类型系统**
