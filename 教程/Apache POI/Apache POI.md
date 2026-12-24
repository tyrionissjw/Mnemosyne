---
title: "Apache POI（Word 与 Excel 处理）"
source: "d9dd5da9ae42bf8f.txt"
author: ""
tags:
  - Java/工具库
  - Java/Office文档处理
  - Excel
  - Word
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 1736
---

# Apache POI（Word 与 Excel 处理）

> [!abstract] 全篇主线
> 本文件覆盖 [[Apache POI]] 的两篇实操文档：
>
> | 成员文档 | 内容 |
> |---|---|
> | **Microsoft Word Processing in Java with Apache POI** | 用 **`XWPFDocument` / `XWPFParagraph` / `XWPFRun`** 生成 `.docx`、插入图片，再把它读回来验证 |
> | **Working with Microsoft Excel in Java** | 用 POI 读写 `.xlsx` / `.xls`，并介绍简化库 **JExcel** 作为 `.xls` 专用替代方案 |
>
> 一句话定位：Apache POI 是一个**基于 Office Open XML（OOXML）和微软 OLE 2 复合文档格式（OLE2）** 的 Java 类库，用于处理不同的文件类型。
> 本篇聚焦 **Apache POI for Microsoft Word** 与 **Excel** 两大场景。

> [!warning] 语料说明
> 两篇均为纯文本大纲，**所有代码块（Maven 坐标、生成/解析 Word、读写 Excel 的示例）在抽取中丢失**。
> 凡为便于复习补出的坐标 / 代码 / API，统一置于 `> [!note] 补充` 块中，不与原文混淆。

> [!warning] 原文编号异常（原样保留）
> - Word 篇：`1,2,3(3.1/3.2),4(4.1-4.4),5(5.1/5.2)` —— 完整。
> - Excel 篇：**从 `2. Maven Dependencies` 开始，缺第 1 节**（没有概述编号）。

> [!tip] 复习建议
> 两组类名必须分清楚、**不能串**：
> - **Word（`.docx`）**：`XWPFDocument` > `XWPFParagraph` > `XWPFRun`（XWPF = XML Word Processor Format）
> - **Excel 新版（`.xlsx`）**：`XSSFWorkbook` > `XSSFSheet` > `XSSFRow` > `XSSFCell`
> - **Excel 老版（`.xls`）**：`HSSFWorkbook` > `HSSFSheet` > `HSSFRow` > `HSSFCell`
> - **JExcel**：`Workbook` > `Sheet` > `Cell`；写入侧是 `WritableWorkbook` / `WritableSheet` / `WritableCell`

## 目录概览

### 第一篇：Microsoft Word Processing in Java with Apache POI

| 编号 | 小节 |
|---|---|
| 1 | 概述 |
| 2 | Maven Dependencies |
| 3.1 | Resource Files |
| 3.2 | Helper Method |
| 4 / 4.1-4.4 | MS Word File Generation（标题/子标题、图片、正文段落、生成文件） |
| 5.1 / 5.2 | Parsing and Testing（准备、读取并校验） |

### 第二篇：Working with Microsoft Excel in Java

| 编号 | 小节 |
|---|---|
| 2（缺 1） | Maven Dependencies |
| 3 / 3.1-3.2 | Apache POI（读 / 写） |
| 4 / 4.1-4.2 | JExcel（读 / 写） |

---

## 第一篇 Microsoft Word Processing in Java with Apache POI

### 1. 概述

- **[[Apache POI]] 是一个 Java 类库，基于 Office Open XML（OOXML）和 Microsoft's OLE 2 Compound Document format（OLE2），用于处理不同的文件类型**。
- **该篇主要基于 Apache POI for Microsoft Word**，它**用于处理 word**。

> [!note] 核心考点：两套格式 = 两套实现
> | 格式 | 全称 | 对应后缀 | POI 前缀 |
> |---|---|---|---|
> | **OOXML** | Office Open XML（XML + zip 打包） | **`.docx` / `.xlsx` / `.pptx`** | **`X`** 开头的类（`XWPFDocument`、`XSSFWorkbook`） |
> | **OLE2** | 微软 OLE 2 复合文档格式（二进制） | **`.doc` / `.xls` / `.ppt`** | **`H`** 开头的类（`HWPFDocument`、`HSSFWorkbook`） |
>
> **记忆法**：X = XML-based（新格式），H = Horrible/legacy binary（老格式，HSSF 官方全称是 Horrible SpreadSheet Format）。

> [!warning] 易错点
> 用 `XWPFDocument` 去打开 `.doc`（或用 `XSSFWorkbook` 打开 `.xls`）会直接抛 `OLE2NotOfficeXmlFileException` 之类异常——**类名里的 X/H 必须与文件后缀对应**。

### 2. Maven Dependencies

> [!warning] 原文此处缺失
> 只有标题，**坐标丢失**，不做伪造。

> [!note] 补充：坐标（复习用）
> ```xml
> <!-- Word（.docx）用：poi-ooxml 会传递依赖 poi -->
> <dependency>
>     <groupId>org.apache.poi</groupId>
>     <artifactId>poi-ooxml</artifactId>
>     <version>5.2.5</version>
> </dependency>
> <!-- 处理老 .doc 另需 poi-scratchpad -->
> ```
> `poi-ooxml` 已经包含 **`XWPFDocument` / `XSSFWorkbook`**；只处理 Excel 时也可用 `poi`（含 `HSSF`/`XSSF`）。

### 3. Preparation

#### 3.1 Resource Files

- 示例场景：**收集 3 个 text（文本文件），将它们写入 word**；**另外，也会将一个图片加入 word**。

#### 3.2 Helper Method

- **如下方法收集 3 个 text 的内容并转换为字符串**（原代码块丢失）。

> [!note] 补充：准备阶段的要点
> ```java
> // 3.1：把资源准备成可被程序读取的形式（通常放在 resources 目录或临时目录）
> Path[] texts = { Paths.get("file1.txt"), Paths.get("file2.txt"), Paths.get("file3.txt") };
> Path   image = Paths.get("image.png");
>
> // 3.2：一个 helper 把文本文件内容读成 String
> static String readToString(Path p) throws IOException {
>     return Files.readString(p, StandardCharsets.UTF_8);   // 大文件建议用缓冲流逐行处理
> }
> ```
> **注意**：文本编码要显式指定（Windows 上的 txt 常是 GBK），否则中文乱码。

### 4. MS Word File Generation

- **首先，为了生成 word，需要有一个 `XWPFDocument` 对象**。

> [!note] 核心结论：`XWPFDocument` 是整篇文档的容器
> ```java
> XWPFDocument document = new XWPFDocument();   // 空文档，后续往里加 paragraph
> ```
> 模型层级：**`XWPFDocument` ⊃ `XWPFParagraph`（段落）⊃ `XWPFRun`（一段具有相同格式的文本片段）**。
> **记住：真正能设样式（粗体、字号、颜色）的是 `XWPFRun`，不是段落。**

#### 4.1 Formatting Title and Subtitle

原文要点：

1. **为了生成 word 文档的标题，需要生成一个 paragraph**，**使用 `XWPFParagraph` 对象并设置它的 alignment（对齐方式）**。
2. **标题的内容和格式需要使用 `XWPFRun` 包装**；**可以设置它去关联一段字符串，并且设置它的 style**。
3. **类似地，可以通过 `XWPFParagraph` 创建子标题**。
4. **设置子标题内容和格式**。

> [!note] 补充：三步法的标准写法
> ```java
> XWPFParagraph title = document.createParagraph();      // ① 建段落
> title.setAlignment(ParagraphAlignment.CENTER);         // ② 段落级：对齐方式
>
> XWPFRun titleRun = title.createRun();                  // ③ 建 Run
> titleRun.setText("Apache POI 生成的标题");              //    关联字符串
> titleRun.setBold(true);                                //    格式
> titleRun.setFontSize(20);
> titleRun.setColor("000000");
> ```
> | 层级 | 负责什么 |
> |---|---|
> | **`XWPFParagraph`** | 段落级属性：**对齐方式**（`setAlignment`）、缩进、间距 |
> | **`XWPFRun`** | 文本级属性：**字符串内容**、粗体/斜体/下划线、字号、字体、颜色 |
>
> 子标题做法完全一样：再 `createParagraph()` + `createRun()`，换一套字号/粗体参数即可。

> [!warning] 易错点
> 混淆点：把样式设在段落上（如期望整段加粗）是无效的，**必须设在 Run 上**。反过来，把对齐设在 Run 上也无效——**对齐是段落属性**。

#### 4.2 Inserting an Image

原文要点：

1. **图片也可以被包装在 `XWPFParagraph` 对象中**。
2. **如下代码设置图片和下面的文字之间的间隔**（代码块丢失）。
3. **设置 image**（代码块丢失）。

> [!note] 补充：插入图片的标准流程
> ```java
> XWPFParagraph imgP = document.createParagraph();
> imgP.setSpacingAfter(200);          // ① 图片与下方文字的间距（原文所说"间隔"）
>
> XWPFRun imgRun = imgP.createRun();
> try (InputStream is = Files.newInputStream(imagePath)) {
>     imgRun.addPicture(is,
>             Document.PICTURE_TYPE_PNG,            // ② 格式常量，须与实际文件一致
>             imagePath.getFileName().toString(),
>             Units.toEMU(400), Units.toEMU(250));  // ③ 宽高必须用 EMU 单位换算
> }
> ```
> 三个要点：
> | 要点 | 说明 |
> |---|---|
> | **图片挂在 Run 上** | 但 Run 本身位于 Paragraph 内，所以原文说"图片被包装在 `XWPFParagraph` 对象中" |
> | **类型常量** | `Document.PICTURE_TYPE_PNG / JPEG / GIF / BMP` 等，**类型写错会导致 Word 打不开/修复提示** |
> | **单位** | 尺寸单位是 **EMU**，需 `Units.toEMU(像素/point)` 换算；直接填 `400` 会得到一个**肉眼看不见的小图** |
>
> `addPicture` 会抛出 `InvalidFormatException` / `IOException`，必须处理。

#### 4.3 Formatting Paragraphs

- **创建第一段，用于展示从 text（3.1 的文本文件）拿到的字符串内容**（代码块丢失）。

> [!note] 补充
> ```java
> XWPFParagraph body = document.createParagraph();
> XWPFRun bodyRun = body.createRun();
> bodyRun.setText(readToString(texts[0]));   // 放入 3.2 helper 读出的字符串
> ```
> 实践中要注意：**长文本需要自行换行/分段**（POI 不会自动分页排版），超出页面宽度靠 Word 自动折行；如需真正的分段，就要**多个 Paragraph**。

#### 4.4 Generating MS Word File

- **生成 word**（原代码块丢失）。

> [!note] 补充
> ```java
> try (FileOutputStream out = new FileOutputStream("generated.docx")) {
>     document.write(out);      // ① 把内存中的 Document 写出去
> }
> document.close();             // ② 必须关闭，释放底层资源
> ```
> 关键点：**`XWPFDocument` 全程在内存中构建**，只有 `write()` 时才会输出到磁盘。大文件（如含大量图片）要考虑内存占用（可用流式 API `SXWPFDocument`）。

### 5. Parsing and Testing

#### 5.1 Preparation

- **首先需要定义一个静态变量**；**之后需要初始化该变量**（原代码块丢失）。

> [!note] 补充
> 测试场景通常是：在 `@BeforeEach` 里**生成（或打开）那个 word 文档并把它读成 `XWPFDocument` 静态变量**，供后续断言使用：
> ```java
> private static XWPFDocument wordDocument;
> @BeforeAll
> static void setUp() throws IOException {
>     try (InputStream is = Files.newInputStream(Paths.get("generated.docx"))) {
>         wordDocument = new XWPFDocument(is);   // 初始化
>     }
> }
> ```

#### 5.2 Parsing MS Word File and Verification

原文要点：

1. **通过上述 `wordDocument` 获取 word 文档内容，将其存储在 `XWPFParagraph`**（代码块丢失）。
2. **之后可获取**（后续读取/校验代码丢失）。

> [!note] 补充：读取并校验
> ```java
> List<XWPFParagraph> paragraphs = wordDocument.getParagraphs();  // ① 段落列表
> StringBuilder sb = new StringBuilder();
> for (XWPFParagraph p : paragraphs) {
>     sb.append(p.getText());                                     // ② 段落文本
>     for (XWPFRun r : p.getRuns()) { ... }                       //    若要检查粗体/字号等格式
> }
> assertTrue(sb.toString().contains("Apache POI"));               // ③ 断言
> ```
> 注意：**图片不在 `getParagraphs()` 的文本里**，它是 resource/附件，需通过 `getAllPictures()` 或 `XWPFRun.getEmbeddedPictures()` 获取。

> [!warning] 易错点
> `getText()` 取不到**表格里的文字**（表格要用 `getTables()` 遍历），也取不到**页眉页脚**（`getHeaderList()` / `getFooterList()`）。测试时若断言失败，先确认内容是否在 paragraph 层。

---

## 第二篇 Working with Microsoft Excel in Java

> [!tip] 本篇定位
> 对比两条路线：**Apache POI（支持 `.xls` 与 `.xlsx`）** vs **JExcel（简化 API，但只支持 `.xls`）**。

### 2. Maven Dependencies（本篇缺第 1 节）

> [!warning] 原文此处缺失
> 只有标题，**坐标丢失**，不做伪造。

> [!note] 补充：坐标（复习用）
> ```xml
> <!-- POI：含 HSSF(.xls) 与 XSSF(.xlsx) -->
> <dependency>
>     <groupId>org.apache.poi</groupId>
>     <artifactId>poi-ooxml</artifactId>
>     <version>5.2.5</version>
> </dependency>
> <!-- JExcel API（仅 .xls） -->
> <dependency>
>     <groupId>net.sourceforge.jexcelapi</groupId>
>     <artifactId>jxl</artifactId>
>     <version>2.6.12</version>
> </dependency>
> ```

### 3. Apache POI

原文要点：

1. **POI 支持 `.xls` 和 `.xlsx` 文件**。
2. **它提供 `Workbook` 用于对 Excel 文件建模**；**`Sheet`、`Row`、`Cell` 用于对 Excel 中各个元素建模**。
3. **当和 `.xlsx` 工作时，使用 `XSSFWorkbook`、`XSSFSheet`、`XSSFRow`、`XSSFCell` classes**。
4. **当和 `.xls` 工作时，使用 `HSSFWorkbook`、`HSSFSheet`、`HSSFRow`、`HSSFCell`**。

> [!note] 核心考点：接口 vs 实现类（必背）
> | 抽象（通用） | `.xlsx`（OOXML） | `.xls`（OLE2） | 层级关系 |
> |---|---|---|---|
> | **`Workbook`** | `XSSFWorkbook` | `HSSFWorkbook` | 整个工作簿 |
> | **`Sheet`** | `XSSFSheet` | `HSSFSheet` | 一张工作表 |
> | **`Row`** | `XSSFRow` | `HSSFRow` | 一行 |
> | **`Cell`** | `XSSFCell` | `HSSFCell` | 一格 |
>
> **推荐写法：变量声明用接口 `Workbook` / `Sheet` / `Row` / `Cell`，只在 `new` 的时候选 `XSSF*` 或 `HSSF*`**——这样切换格式只改一行。
> 更省事的做法：`WorkbookFactory.create(file)` 让 POI **自动识别后缀**创建对应实现。

> [!warning] 易错点
> `.xls`（HSSF）有硬性上限：**最多 65,536 行 × 256 列**（老版 Excel 限制）。大数据量必须用 `.xlsx`；再大就要用 `SXSSFWorkbook`（流式写）。

#### 3.1 Reading from Excel

原文要点：

1. 示例：**打开 `.xlsx`，从第一页读取内容**。
2. **遍历第一个 sheet 页的所有 row**。
3. **Apache POI 有不同的方法去针对不同类型读取内容**：
   - **如果是 STRING 类型**；
   - **如果是 NUMERIC**，**判断是数字还是日期**；
   - **如果是 BOOLEAN 类型**；
   - **如果是 FORMULA 类型**。

> [!note] 核心考点：**按 cell 类型分别取值**（这是 Excel 读取最容易写错的地方）
> | `CellType` | 取值方法 | 说明 |
> |---|---|---|
> | **STRING** | `cell.getStringCellValue()` | 文本 |
> | **NUMERIC** | `cell.getNumericCellValue()` | **数字或日期都可能落在这里**——必须用 `DateUtil.isCellDateFormatted(cell)` 判断，再用 `getDateCellValue()` 读日期 |
> | **BOOLEAN** | `cell.getBooleanCellValue()` | 布尔 |
> | **FORMULA** | `cell.getCellFormula()`（或取cached值） | 公式本身 vs 计算结果的取舍 |
> | BLANK | — | 空单元格；**注意行/单元格可能为 `null`，必须判空** |
>
> ```java
> Workbook wb = new XSSFWorkbook(new FileInputStream("data.xlsx"));
> Sheet sheet = wb.getSheetAt(0);                 // 第一个 sheet
> for (Row row : sheet) {                         // 遍历所有 row
>     for (Cell cell : row) {
>         switch (cell.getCellType()) {
>             case STRING:  System.out.print(cell.getStringCellValue()); break;
>             case NUMERIC:
>                 if (DateUtil.isCellDateFormatted(cell)) System.out.print(cell.getDateCellValue());
>                 else System.out.print(cell.getNumericCellValue());
>                 break;
>             case BOOLEAN: System.out.print(cell.getBooleanCellValue()); break;
>             case FORMULA: System.out.print(cell.getCellFormula()); break;
>             default: break;
>         }
>     }
> }
> wb.close();
> ```

> [!warning] 易错点
> 直接用 `row.cellIterator()` 会**跳过空单元格**，导致列错位；要按位置取，请用 `row.getCell(i, Row.MissingCellPolicy.CREATE_NULL_AS_BLANK)`。
> 另外：**日期本质就是一个带格式的 NUMERIC cell**，不做判断会得到 `44197.0` 这种序列号。

#### 3.2 Writing to Excel

原文要点：

1. **创建一个 Excel，并且创建一个 sheet 叫做 "Persons"，其中包含两列 "name" 和 "age"**。
2. **在列头下写入内容**。
3. **保存，并关闭 workbook**。

> [!note] 补充：写文件的三步
> ```java
> Workbook wb = new XSSFWorkbook();                  // ① 新建工作簿
> Sheet sheet = wb.createSheet("Persons");
>
> Row header = sheet.createRow(0);                   // ② 表头
> header.createCell(0).setCellValue("name");
> header.createCell(1).setCellValue("age");
>
> Row r1 = sheet.createRow(1);                       // ③ 数据行
> r1.createCell(0).setCellValue("Tom");
> r1.createCell(1).setCellValue(18);
>
> try (FileOutputStream out = new FileOutputStream("persons.xlsx")) {
>     wb.write(out);                                 // 保存
> }
> wb.close();                                        // 关闭
> ```
> **必须强调：不 `write()` 就没有文件，不 `close()` 会泄漏/文件损坏。**

### 4. JExcel

- **简化 POI**，**但只支持 xls**。

> [!note] 核心结论：JExcel 的取舍
> | 维度 | JExcel | Apache POI |
> |---|---|---|
> | API 复杂度 | **更简单** | 功能全、API 多 |
> | 支持格式 | **仅 `.xls`（老格式）** | **`.xls` + `.xlsx`** |
> | 维护活跃度 | 长期停滞 | 活跃 |
> | 适用 | 老系统维护、简单导出 | 新项目首选 |
>
> **选型判据**：需要 `.xlsx` → **只能 POI**；只做老格式简单报表 → JExcel 代码更少。

#### 4.1 Reading from Excel

原文要点：

1. **`Workbook` 表示 sheet 页的集合**。
2. **`Sheet` 表示一个单独的 sheet**。
3. **`Cell` 表示 excel 中的一格**。
4. **读取**（代码块丢失）。

> [!note] 补充：注意命名冲突！
> JExcel 的 **`Workbook` / `Sheet` / `Cell`** 与 POI 的**同名接口/类重名**（包名不同：`jxl.Workbook` vs `org.apache.poi.ss.usermodel.Workbook`）。
> 同项目里混用两者（很多人这么干）时，**import 必须写明全限定名**，否则编译期/运行期出现"方法不存在"的困惑。
>
> ```java
> jxl.Workbook wb = jxl.Workbook.getWorkbook(new File("data.xls"));
> jxl.Sheet sheet = wb.getSheet(0);
> String value = sheet.getCell(0, 0).getContents();   // 索引顺序：(列, 行)
> wb.close();
> ```
> **索引顺序是 JExcel 的经典坑**：`sheet.getCell(column, row)`，而 POI 是 `row.getCell(column)`（先取行再取列）。写反会得到错数据却不报错。

#### 4.2 Writing to Excel

原文要点：

1. **对于写入相关的类，如下：`WritableWorkbook`、`WritableSheet`、`WritableCell`**。
2. **`WritableCell` 类有各种子类，代表不同需要写入的类型：`Label`、`DateTime`、`Number`、`Boolean`、`Blank`、`Formula`**。

> [!note] 补充：类型 → 子类映射表（背下来）
> | 要写入的数据 | JExcel 类 | 构造示例 |
> |---|---|---|
> | **文本** | **`Label`** | `new Label(0, 0, "name")`（列, 行, 值） |
> | **日期时间** | **`DateTime`** | `new DateTime(1, 0, new Date())` |
> | **数字** | **`Number`** | `new Number(1, 0, 18)` |
> | **布尔** | **`Boolean`** | `new Boolean(1, 0, true)` |
> | **空白** | **`Blank`** | `new Blank(1, 0)` |
> | **公式** | **`Formula`** | `new Formula(2, 0, "A1+B1")` |
>
> ```java
> WritableWorkbook wb  = jxl.Workbook.createWorkbook(new File("out.xls"));
> WritableSheet   sheet = wb.createSheet("Persons", 0);
> sheet.addCell(new Label(0, 0, "name"));      // 先列后行的构造顺序
> sheet.addCell(new Label(1, 0, "age"));
> sheet.addCell(new Label(0, 1, "Tom"));
> sheet.addCell(new Number(1, 1, 18));
> wb.write();    // ① 必须显式 write
> wb.close();    // ② 必须 close
> ```
> **注意：只读用 `Workbook`，可写用 `WritableWorkbook`**——两个不同世界，不能互转（要改已有文件需用副本方式）。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> **Word 篇**
> 1. Apache POI 基于哪两种文件格式标准？
> 2. X 开头和 H 开头的类分别对应什么格式的什么技术？
> 3. 生成 word 的第一个对象是什么？
> 4. Word 的模型层级是怎样的？（Document → Paragraph → Run）
> 5. 对齐方式应设在哪个对象上？粗体/字号应设在哪个对象上？
> 6. 插入图片时的两个关键点是什么？（类型常量、EMU 单位）
> 7. 图片与下方文字的间隔通过什么设置？
> 8. 生成文件最后要做什么动作？（`write` + `close`）
> 9. 读取时如何拿到所有段落？表格里的文字能被 `getParagraphs()` 取到吗？
>
> **Excel 篇**
> 10. POI 对 Excel 的四层建模模型是什么？
> 11. `.xlsx` 用哪四个类？`.xls` 用哪四个类？
> 12. 读取一个 cell 时要按哪些类型分支处理？
> 13. NUMERIC 类型的 cell 为什么还要二次判断？怎么判断？
> 14. FORMULA 类型能读到什么？
> 15. 写出一个 Excel 文件需要哪几个动作？
> 16. JExcel 相比 POI 的优缺点是什么？
> 17. JExcel 里 `Workbook` / `Sheet` / `Cell` 分别代表什么？
> 18. JExcel 写入侧的三个类是什么？
> 19. `WritableCell` 的六个子类分别写什么类型？
> 20. JExcel 取单元格的坐标顺序与 POI 有何不同？

## 相关笔记

- [[Apache POI]]
- **JExcel**
- **Excel**
- **Microsoft Word**
- **Office Open XML**
- **OLE2**
- [[HttpClient]]
- [[Maven]]
- [[单元测试]]
- **文件格式**
- **流处理**
