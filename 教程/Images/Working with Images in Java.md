---
title: "Working with Images in Java"
source: "5f9bd2c4427585a2.txt"
author: ""
tags:
  - Java/图像处理
  - AWT
  - 图像IO
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 982
---

# Working with Images in Java

> [!abstract] 全文主线
> 一篇"Java 处理图片"的库选型与用法指南，介绍**四套方案**，每套都按"加载 → 编辑 → 展示"三步走：
> **② `2.` AWT**（Java 内置库；`2.1` 加载、`2.2` 编辑（`Graphics` / `Graphics2D`）、`2.3` 展示（`JLabel`））→ **③ `3.` ImageJ**（`3.1` 依赖、`3.2` 加载、`3.3` 编辑、`3.4` 展示）→ **④ `4.` OpenIMAJ**（计算机绘图/视频/**机器学习/声音处理**框架，与 **Hadoop** 集成）→ **⑤ `5.` TwelveMonkeys ImageIO**（**扩展 Java 内置支持的图片格式**；**不支持的格式读取会抛 NPE**）。
> 一句话记忆：**内置用 AWT（Graphics2D），格式不够用 TwelveMonkeys，科研/批处理用 ImageJ，机器学习/视频用 OpenIMAJ。**

> [!info] 原文结构说明
> 语料保留了编号 `2 / 2.1 / 2.2 / 2.3 / 3 / 3.1 / 3.2 / 3.3 / 3.4 / 4 / 4.1 / 4.2 / 4.3 / 5`，**`1` 缺失**（从 `2` 开始），且 **`4` 下有两个 `4.1`**（Maven Dependency 与 Loading an Image 同为 4.1）。
> 本笔记**如实保留原编号、不擅自重编号**，重复处显式标注；各节代码在抽取中丢失，按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论（内置格式清单、NPE、TwelveMonkeys 格式清单）原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 2 | AWT | Java 内置库；可创建窗口、按钮、监听器，也能**编辑图片** |
| 2.1 / 2.2 / 2.3 | 加载 / 编辑 / 展示 | `Graphics` / `Graphics2D` / `JLabel` |
| 3 | ImageJ | 科学图像处理库 |
| 3.1 ~ 3.4 | 依赖 / 加载 / 编辑 / 展示 | |
| 4 | OpenIMAJ | 计算机绘图 + 视频 + **机器学习** + 声音；与 **Hadoop** 集成 |
| 4.1 / 4.1 / 4.2 / 4.3 | 依赖 / 加载 / 编辑 / 展示（编号重复） | |
| 5 | TwelveMonkeys ImageIO | **扩展 ImageIO 支持的图片格式** |

---

### 2 AWT

> [!note] 原文要点（原样保留）
> **它是一个 Java 内置库，允许用户执行一些关于展示的简单操作。类似创建一个窗口、定义按钮以及监听器等。它也包括让用户可以编辑图片。**

| 要素 | 说明 |
|---|---|
| 性质 | **Java 内置库（built-in library）** —— 无需额外依赖 |
| 主要用途 | **展示相关的简单操作**：**创建窗口、定义按钮、监听器**等（GUI 编程） |
| 本文关注的能力 | **它也包括让用户可以编辑图片** |

> [!note] 补充：AWT 在图像处理中的角色
> | 类型 | 作用 |
> |---|---|
> | `java.awt.Image` | 图像抽象基类 |
> | **`BufferedImage`** | **最常用**——内存中的可编辑图像（有 `Raster`，可读写像素） |
> | **`Graphics`** | 绘制上下文（画笔） |
> | **`Graphics2D`** | `Graphics` 的扩展，提供更精细的 2D 控制 |
> | `ImageIO` | 读写图片文件（见第 5 节） |

#### 2.1 Loading an Image

> [!info] 说明
> 原文仅有 `2.1. Loading an Image` 标题（代码在抽取中丢失）。以下为复习用补全。

```java
// 补充：加载图片
import javax.imageio.ImageIO;
import java.awt.image.BufferedImage;
import java.io.File;
import java.io.IOException;

BufferedImage image = ImageIO.read(new File("input.jpg"));   // 从文件加载
// 也可从 InputStream / URL 加载
BufferedImage image2 = ImageIO.read(new URL("https://example.com/a.png"));
```

| API | 说明 |
|---|---|
| **`ImageIO.read(File/InputStream/URL)`** | 读取图片，返回 `BufferedImage` |
| 读不出时 | 返回 **null**（不是抛异常！见第 5 节的 NPE 风险） |
| 写出 | `ImageIO.write(img, "png", new File("out.png"))` |

#### 2.2 Editing an Image

> [!note] 原文要点（原样保留，逐条）
> **为了编辑图片，使用 `Graphics` 对象去加载图片。`Graphics` 封装了一些被用于基本渲染操作的属性。`Graphics2D` 是一个扩展于 `Graphics` 的对象，它提供对二维形状的更多控制。**
> **Eg：利用 `Graphics2D` 去扩展现有图片的宽度让图片更清晰。**
> **首先通过 `setStroke()` 设置线条特征，`setColor()` 设置颜色，使用 `drawRect` 画矩形。**

| 概念 | 说明 |
|---|---|
| `Graphics` | **封装了一些被用于基本渲染操作的属性**（颜色、字体、剪辑区等） |
| `Graphics2D` | **扩展于 `Graphics`** 的对象，**提供对二维形状的更多控制** |
| 编辑方式 | **使用 `Graphics` 对象去加载（操作）图片** |

```java
// 补充：用 Graphics2D 编辑图片
BufferedImage image = ImageIO.read(new File("input.jpg"));

// Eg：扩展画布宽度（让图片"更宽/更清晰"的示例场景）
int newWidth = image.getWidth() + 100;
BufferedImage bigger = new BufferedImage(newWidth, image.getHeight(),
                                         BufferedImage.TYPE_INT_ARGB);

Graphics2D g2d = bigger.createGraphics();         // ① 取得 Graphics2D
g2d.drawImage(image, 0, 0, null);                 // 把原图画上去

g2d.setStroke(new BasicStroke(3));                // ② setStroke()：设置线条特征（粗细）
g2d.setColor(Color.RED);                          // ③ setColor()：设置颜色
g2d.drawRect(10, 10, 100, 50);                    // ④ drawRect：画矩形

g2d.dispose();                                    // ⑤ 释放资源（必须）
```

**三个关键 API（原文明确列举）**：

| API | 作用 |
|---|---|
| **`setStroke()`** | **设置线条特征**（粗细、虚线样式；传 `BasicStroke`） |
| **`setColor()`** | **设置颜色** |
| **`drawRect(x, y, w, h)`** | **画矩形**（描边） |

**`Graphics2D` 相对 `Graphics` 增强在哪**（补充）：

| 能力 | 说明 |
|---|---|
| `setStroke()` | 线宽、虚线、端点/拐角样式（`Graphics` 无） |
| `setRenderingHint()` | **抗锯齿**、插值质量等渲染提示 |
| 变换 | `rotate()` / `scale()` / `translate()` / `shear()` |
| 填充 | `fill(Shape)`、`GradientPaint`、`TexturePaint` |
| 合成 | `setComposite()`（透明度混合规则） |
| 剪裁 | `clip(Shape)` |

```java
// 补充：抗锯齿（Graphics2D 的常用增强）
g2d.setRenderingHint(RenderingHints.KEY_ANTIALIASING,
                     RenderingHints.VALUE_ANTIALIAS_ON);
g2d.setRenderingHint(RenderingHints.KEY_INTERPOLATION,
                     RenderingHints.VALUE_INTERPOLATION_BILINEAR);
```

> [!warning] 易错点
> ① **`Graphics2D` 用完必须 `dispose()`** —— 它持有系统资源（字体、缓冲），不释放会泄漏。
> ② 直接对 `ImageIO.read()` 得到的图片 `createGraphics()` 修改，会**改动原图对象**；想保留原图应新建 `BufferedImage` 再画。
> ③ 缩放时不做 `setRenderingHint` 插值 → 锯齿严重（"让图片更清晰"的反效果）。

#### 2.3 Displaying an Image

> [!note] 原文要点（原样保留）
> **使用 `Graphics` 画好图像后，接下来就是展示它们。使用 `JLabel` 定义展示区域。**

```java
// 补充：用 JLabel 展示图片
import javax.swing.*;

BufferedImage image = ImageIO.read(new File("output.png"));

ImageIcon icon = new ImageIcon(image);      // 包装成图标
JLabel label = new JLabel(icon);            // ① JLabel 定义展示区域

JFrame frame = new JFrame("Image Viewer");
frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
frame.getContentPane().add(label);          // ② 放进窗口
frame.pack();                               // ③ 按内容自适应大小
frame.setVisible(true);                     // ④ 显示
```

| 要素 | 说明 |
|---|---|
| 展示步骤 | **用 `Graphics` 画好 → 展示** |
| 展示组件 | **`JLabel`** —— **定义展示区域** |
| 承载容器 | `JFrame`（Swing 窗口） |

> [!note] 核心考点
> `JLabel` 本身**不带滚动/缩放**，图片过大需要自己缩放或放进 `JScrollPane`。
> 另外 Swing 的 UI 更新必须在 **EDT（Event Dispatch Thread）** 上执行——用 `SwingUtilities.invokeLater(...)`。

> [!warning] 易错点
> 在无图形界面的服务器环境（headless）调用 `JFrame` 会抛 `HeadlessException`。
> 服务端做图片处理**只做加载/编辑，不要展示**（跳过 2.3）。

---

### 3 ImageJ

> [!tip] 本节定位
> **ImageJ** 是起源于美国国立卫生研究院（NIH）的**科学图像处理**程序/库，在生物医学图像分析领域是事实标准。它比 AWT 更"懂图像"（有 ROI、滤波器、测量、宏/插件体系）。

#### 3.1 Maven Dependency

```xml
<!-- 补充：ImageJ 依赖 -->
<dependency>
    <groupId>net.imagej</groupId>
    <artifactId>ij</artifactId>
    <version>1.54g</version>
</dependency>
```

#### 3.2 Loading an Image

```java
// 补充：ImageJ 加载图片
import ij.ImagePlus;
import ij.io.Opener;

ImagePlus imagePlus = new Opener().openImage("input.jpg");
// 或：IJ.openImage("input.jpg")
```

| API | 说明 |
|---|---|
| **`ImagePlus`** | ImageJ 的核心图像对象（封装 `ImageProcessor` + 元数据） |
| `Opener#openImage(path)` / `IJ.openImage(path)` | 加载 |

#### 3.3 Editing an Image

```java
// 补充：ImageJ 编辑（旋转示例）
ImagePlus imp = IJ.openImage("input.jpg");
imp.getProcessor().rotate(90);        // 旋转
imp.getProcessor().flipHorizontal();  // 水平翻转
imp.updateAndDraw();                  // 刷新显示
```

| 能力 | 说明 |
|---|---|
| `ImageProcessor` | 像素级操作（`get()` / `set()` / 滤波器） |
| 内置滤波器 | 模糊、锐化、边缘检测、阈值等 |
| ROI | 感兴趣区域（只处理选中区域） |
| 测量 | 面积、周长、灰度统计 |

#### 3.4 Displaying an Image

```java
// 补充：展示
imp.show();     // ImagePlus 自带 show() 打开一个窗口
```

> [!note] 核心考点：与 AWT 的差异
> | 维度 | AWT（2） | **ImageJ（3）** |
> |---|---|---|
> | 定位 | 通用 GUI + 基础绘图 | **科学图像处理** |
> | 图像对象 | `BufferedImage` | **`ImagePlus`** |
> | 编辑能力 | 手工用 `Graphics2D` 画 | **内置滤波器、ROI、测量** |
> | 展示 | 自己用 `JLabel` 搭 | **`imp.show()` 一行** |
> | 适用场景 | 简单绘图、水印、缩放 | **批量/科研图像分析** |

---

### 4 OpenIMAJ

> [!note] 原文要点（原样保留）
> **它不仅处理计算机绘图和视频，也是一个机器学习、声音处理框架，它和 Hadoop 集成。**

| 能力 | 说明 |
|---|---|
| ① | **计算机绘图（computer vision / 图像处理）** |
| ② | **视频处理** |
| ③ | **机器学习框架** |
| ④ | **声音处理** |
| ⑤ | **与 Hadoop 集成** |

> [!note] 核心考点：OpenIMAJ 的定位远超"图片处理"
> 它是 **Open Intelligent Multimedia Analysis for Java** 的缩写——一个**多媒体分析**工具集。
> 因此它的适用场景是：**人脸识别、图像检索、视频分析、音频特征提取**，并可用 **Hadoop** 做大规模并行处理。
> 与 AWT / ImageJ 的分工：**前者是"画和处理"，OpenIMAJ 是"分析和理解（含 ML）"**。

#### 4.1 Maven Dependency（原文第一个 4.1）

> [!warning] 编号说明
> 原文在 `4` 下**有两个 `4.1`**（Maven Dependency 与 Loading an Image），疑为原文或抽取的编号错误。
> 本笔记**如实保留**，仅在此标注，以免误以为漏节。

```xml
<!-- 补充：OpenIMAJ 依赖 -->
<dependency>
    <groupId>org.openimaj</groupId>
    <artifactId>core-image</artifactId>
    <version>1.3.10</version>
</dependency>
<!-- 视频 -->
<dependency>
    <groupId>org.openimaj</groupId>
    <artifactId>core-video</artifactId>
    <version>1.3.10</version>
</dependency>
<!-- 机器学习 / 人脸识别 等按需引入 -->
<dependency>
    <groupId>org.openimaj</groupId>
    <artifactId>faces</artifactId>
    <version>1.3.10</version>
</dependency>
```

#### 4.1 Loading an Image（原文第二个 4.1，编号重复）

```java
// 补充：OpenIMAJ 加载图片
import org.openimaj.image.ImageUtilities;
import org.openimaj.image.MBFImage;

MBFImage image = ImageUtilities.readMBF(new File("input.jpg"));
```

| API | 说明 |
|---|---|
| **`MBFImage`** | **Multi-Band Floating point image** —— OpenIMAJ 的核心图像类型（多波段浮点） |
| `ImageUtilities.readMBF(File)` | 加载为 `MBFImage` |
| `ImageUtilities.readF(File)` | 加载为 `FImage`（单波段灰度） |

#### 4.2 Editing an Image

> [!note] 原文要点（原样保留）
> **为了画出一个矩形，定义矩形的四个顶点。**

```java
// 补充：画矩形 —— 定义矩形的四个顶点
MBFImage image = ImageUtilities.readMBF(new File("input.jpg"));

// ① 定义四个顶点（左上 → 左下 → 右下 → 右上，顺时针）
Point2dImpl tl = new Point2dImpl(10, 10);
Point2dImpl bl = new Point2dImpl(10, 60);
Point2dImpl br = new Point2dImpl(110, 60);
Point2dImpl tr = new Point2dImpl(110, 10);

// ② 用多边形线框画出矩形
image.drawPolygon(Arrays.asList(tl, bl, br, tr),   // 四个顶点
                  3,                               // 线宽
                  new Float[] {1.0f, 0.0f, 0.0f}); // RGB 颜色（红）
```

| 要点 | 说明 |
|---|---|
| 画矩形的方式 | **定义矩形的四个顶点**（原文明确），用 `drawPolygon` 连成矩形 |
| 与 AWT 的差别 | AWT 用 `drawRect(x, y, w, h)`（左上 + 宽高）；**OpenIMAJ 用四个顶点** |

> [!note] 核心考点
> 颜色表示也不同：AWT 用 `Color`（或 `Color.RED`）；**OpenIMAJ 用 `Float[]{R, G, B}`**（0.0-1.0 浮点）。

#### 4.3 Displaying an Image

```java
// 补充：展示
import org.openimaj.image.DisplayUtilities;

DisplayUtilities.display(image);     // 一行展示
```

| API | 说明 |
|---|---|
| **`DisplayUtilities.display(MBFImage)`** | 打开窗口显示图像 |
| `DisplayUtilities.display(name, image)` | 带标题 |

---

### 5 TwelveMonkeys ImageIO

> [!note] 原文要点（原样保留，逐条）
> ① **Java 内置图片处理只支持：JPEG, PNG, BMP, WEBMP, GIF。如果在读取图片时使用不支持的图片类型，会抛出 NPE。**
> ② **如果要支持其他图片类型，使用该库，它支持：PNM, PSD, TIFF, HDR, IFF, PCX, PICT, SGI, TGA, ICNS, ICO, CUR, Thumbs.db, SVG, WMF。**
> **不同图片格式需要加入不同依赖，如 `imageio-jpeg` 或 `imageio-tiff`。**
> ③ **Eg：如果要处理 ico 图片，需要加入如下依赖，`imageio-bmp` 支持 ico 图片，`imageio-core` 是该库的核心类库。之后，操作就和 AWT 一样。**

#### ① 内置支持与 NPE 风险

> [!warning] 易错点（原文明确点名，必考）
> **Java 内置图片处理只支持：JPEG、PNG、BMP、WEBMP、GIF**（原文列举，注意：原文写作 **WEBMP**，通常标准为 WebP/BMP，此处**按原文保留，疑为笔误**）。
> **如果在读取图片时使用不支持的图片类型，会抛出 NPE。**

**为什么会是 NPE**（机制解释）：

```java
BufferedImage img = ImageIO.read(new File("a.tiff"));   // 无对应 reader → 返回 null
int w = img.getWidth();                                  // ← NPE 在这里（不是 read 那行！）
```

| 环节 | 行为 |
|---|---|
| `ImageIO.read()` | 找不到 reader 时**返回 `null`，不抛异常** |
| 后续使用返回值 | **NPE** |
| 后果 | 异常堆栈指向**使用处**而非读取处，**极难定位** |

> [!note] 核心考点
> 这条要记牢：**ImageIO 读不了的格式返回 null → NPE**。
> 防御写法：
> ```java
> BufferedImage img = ImageIO.read(file);
> if (img == null) {
>     throw new IOException("Unsupported image format: " + file);
> }
> ```

#### ② TwelveMonkeys 支持的格式

| 类别 | 格式（原文列举） |
|---|---|
| **Java 内置** | **JPEG、PNG、BMP、WEBMP、GIF** |
| **TwelveMonkeys 扩展** | **PNM、PSD、TIFF、HDR、IFF、PCX、PICT、SGI、TGA、ICNS、ICO、CUR、Thumbs.db、SVG、WMF** |

**依赖策略**（原文明确）：

> **不同图片格式需要加入不同依赖**，如 **`imageio-jpeg`** 或 **`imageio-tiff`**。

| 格式 | 依赖 artifactId |
|---|---|
| JPEG | `imageio-jpeg` |
| TIFF | `imageio-tiff` |
| PSD | `imageio-psd` |
| ICO / BMP | **`imageio-bmp`**（原文 ③ 明确 **bmp 支持 ico**） |
| 核心 | **`imageio-core`**（原文 ③ 明确"该库的核心类库"） |

#### ③ ICO 示例（原文完整示例）

> [!note] 原文要点
> **如果要处理 ico 图片，需要加入如下依赖：`imageio-bmp` 支持 ico 图片，`imageio-core` 是该库的核心类库。之后，操作就和 AWT 一样。**

```xml
<!-- 补充：处理 ICO 需要两个依赖 -->
<dependency>
    <groupId>com.twelvemonkeys.imageio</groupId>
    <artifactId>imageio-core</artifactId>     <!-- 核心类库 -->
    <version>3.10.1</version>
</dependency>
<dependency>
    <groupId>com.twelvemonkeys.imageio</groupId>
    <artifactId>imageio-bmp</artifactId>      <!-- 支持 ICO（以及 BMP） -->
    <version>3.10.1</version>
</dependency>
```

```java
// 补充：加完依赖后，操作就和 AWT 一样
BufferedImage ico = ImageIO.read(new File("favicon.ico"));   // 现在能读了
ImageIO.write(ico, "png", new File("favicon.png"));          // 转成 PNG
```

> [!note] 核心考点（原文结论）
> **加了依赖之后，操作就和 AWT 一样。**
> 这正是 TwelveMonkeys 的设计精髓：它是 **`ImageIO` 的插件扩展**（通过 `ServiceLoader` 注册 `ImageReaderSpi`），
> **不改变 API**——你的代码仍然只写 `ImageIO.read(...)`，只是**现在能认更多格式了**。
> 这与 [[Apache CXF]] 通过 SPI 替换 `Provider`、**Bootique** 通过 SPI 加载模块是**同一种机制**。

> [!warning] 易错点
> ① **只引 `imageio-bmp` 不引 `imageio-core`** → 插件无法初始化（核心类缺失）。原文 ③ 明确两个都要。
> ② 依赖加了对**某些格式仍读不了** → 检查是否漏了该格式对应的 artifact（如 TIFF 要 `imageio-tiff`）。
> ③ Web 场景在 **Servlet 容器**中使用时，某些容器会替换 `ServiceLoader` 的上下文类加载器，导致插件不生效——可用 `ImageIO.scanForPlugins()` 或设置线程上下文类加载器。

> [!question] 自测
> 1. AWT 的 `Graphics` 与 `Graphics2D` 的关系？各自能做什么？
> 2. 画矩形的三个 API 步骤？
> 3. 展示图片用什么组件？
> 4. **Java 内置支持哪五种图片格式？不支持时读取会怎样？**
> 5. NPE 发生在哪一行？为什么？如何防御？
> 6. TwelveMonkeys 支持哪些格式（举 5 个）？
> 7. 处理 ICO 需要哪两个依赖？
> 8. 加了 TwelveMonkeys 后代码要改吗？为什么？
> 9. OpenIMAJ 相对 AWT 的能力范围？
> 10. OpenIMAJ 画矩形与 AWT 有何不同？

---

### 补充 A 四套方案选型速查

> [!note] 补充
> 语料未给出统一对比，此处为复习用结构化补全。

| 方案 | 依赖 | 核心类型 | 强项 | 适用 |
|---|---|---|---|---|
| **AWT（内置）** | 无 | `BufferedImage` + `Graphics2D` | 零依赖、通用绘图（水印、缩放、裁剪、画图形） | **简单图片处理首选** |
| **ImageJ** | `net.imagej:ij` | **`ImagePlus`** | 科学图像分析：滤波器、ROI、测量、批量 | 医疗/科研图像 |
| **OpenIMAJ** | `org.openimaj:core-image` 等 | **`MBFImage`** | **计算机视觉 + 视频 + 机器学习 + 音频 + Hadoop** | 人脸/特征/视频分析 |
| **TwelveMonkeys** | `com.twelvemonkeys.imageio:*` | 仍是 `BufferedImage` | **扩展 ImageIO 格式支持**（插件式，不改 API） | 需要读 TIFF/PSD/ICO 等 |

**决策树**：

| 需求 | 选择 |
|---|---|
| 只是缩略图 / 水印 / 加边框 | **AWT** |
| 格式不是内置五种 | **AWT + TwelveMonkeys** |
| 需要滤波、测量、批量科研处理 | **ImageJ** |
| 需要人脸检测、特征提取、视频、ML | **OpenIMAJ** |

---

### 补充 B 核心 API 对照表

> [!note] 补充
> 三套 API 的"加载 / 编辑 / 展示"横向对照，便于记忆差异。

| 操作 | **AWT** | **ImageJ** | **OpenIMAJ** |
|---|---|---|---|
| **加载** | `ImageIO.read(File)` → `BufferedImage` | `IJ.openImage(...)` → `ImagePlus` | `ImageUtilities.readMBF(File)` → `MBFImage` |
| **画布** | `BufferedImage` | `ImageProcessor` | `MBFImage`（多波段浮点） |
| **画笔** | `Graphics2D`（`createGraphics()`） | `getProcessor()` | 直接在 image 上 `drawXxx` / 像素数组 |
| **画矩形** | `drawRect(x,y,w,h)` | `drawRect(...)` / ROI | **`drawPolygon(四个顶点, 线宽, RGB)`** |
| **颜色** | `Color` / `setColor()` | `setColor()` | **`new Float[]{r,g,b}`**（0-1 浮点） |
| **线宽** | `setStroke(new BasicStroke(n))` | `setLineWidth(n)` | `drawPolygon` 的参数 |
| **展示** | `JLabel(ImageIcon)` + `JFrame` | **`imp.show()`** | **`DisplayUtilities.display(img)`** |
| **保存** | `ImageIO.write(img, "png", f)` | `IJ.save(imp, path)` | `ImageUtilities.write(img, f)` |

> [!warning] 易错点
> 三套 API 的**图像类型不通用**（`BufferedImage` / `ImagePlus` / `MBFImage`），混用时需要显式转换——不要指望它们自动兼容。

---

### 补充 C 生产实践要点

> [!note] 补充
> 语料未涉及，为复习用补全。

| 议题 | 建议 |
|---|---|
| **空值防御** | `ImageIO.read()` 返回 null 必须判空（见第 5 节 NPE） |
| **资源释放** | `Graphics2D.dispose()`、`ImageInputStream.close()` 必须调用 |
| **Headless 环境** | 服务器处理图片**不要**用 `JFrame` / `JLabel`；加 `-Djava.awt.headless=true` |
| **内存** | 大图（如 8000×8000）的 `BufferedImage` 占用巨大（`w×h×4` 字节 ≈ 256MB），需**分块处理**或限制尺寸 |
| **EXIF 方向** | 手机照片有 EXIF 旋转标记，`ImageIO` **不会自动旋转** → 需读 EXIF 手动处理 |
| **缩放质量** | 务必设 `KEY_INTERPOLATION` 渲染提示，否则锯齿明显 |
| **格式检测** | 不要信任文件扩展名，用 `ImageIO.getImageReaders(...)` 或魔数判断真实类型 |
| **安全** | 处理用户上传的图片时，**限制尺寸与像素数**，防止"图片炸弹"解压后耗尽内存 |
| **性能** | 批量处理时复用 `BufferedImage`，避免在循环里反复分配 |

> [!warning] 常见坑汇总
> 1. `ImageIO.read()` 对不支持格式**返回 null** → 使用处 NPE。← 最易错
> 2. `Graphics2D` 未 `dispose()` → 资源泄漏。
> 3. 服务端用 `JFrame` → `HeadlessException`。
> 4. 大图未限制 → OOM。
> 5. EXIF 旋转未处理 → 手机照片"躺倒"。
> 6. TwelveMonkeys 只加格式包**未加 `imageio-core`** → 插件不生效。

> [!info] 记忆锚点
> 建议自己画一张"Java 图像处理决策图"：
> `要处理图片 → 内置五种格式？ → 是：AWT(Graphics2D) / 否：AWT + TwelveMonkeys → 需要科学分析？ → ImageJ → 需要 ML/视频/音频？ → OpenIMAJ`。
> 核心结论：**日常 90% 的需求用 AWT + TwelveMonkeys 就够了；ImageJ 与 OpenIMAJ 是为"分析"而非"绘图"准备的。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. AWT 是内置库吗？它的两大用途？
> 2. `Graphics` 与 `Graphics2D` 的关系？后者多了什么？
> 3. `Graphics2D` 增强能力举三项。
> 4. 编辑图片的三个 API 步骤（线条、颜色、矩形）？
> 5. **`Graphics2D` 用完要做什么？**
> 6. 展示图片用什么 Swing 组件？无 GUI 环境会怎样？
> 7. **Java 内置支持的图片格式有哪五种？**
> 8. **读取不支持的格式会抛什么？发生在哪一行？如何防御？**
> 9. TwelveMonkeys 支持哪些格式？举五个。
> 10. 不同格式需要怎样引依赖？
> 11. **处理 ICO 需要哪两个依赖？各自作用？**
> 12. 加了 TwelveMonkeys 后，业务代码要改吗？底层是什么机制？
> 13. ImageJ 的核心图像类型？展示方法？
> 14. OpenIMAJ 的五大能力？
> 15. OpenIMAJ 的图像类型叫什么？画矩形的方式与 AWT 有什么不同？
> 16. OpenIMAJ 的颜色如何表示？
> 17. 四套方案的选型决策树？
> 18. 生产环境处理用户上传图片的三个注意点？

## 相关笔记

- **AWT**
- **BufferedImage**
- **Graphics2D**
- **ImageIO**
- **Swing**
- **ImageJ**
- **OpenIMAJ**
- **TwelveMonkeys**
- **图像处理**
- **计算机视觉**
- **机器学习**
- **Java SPI**

