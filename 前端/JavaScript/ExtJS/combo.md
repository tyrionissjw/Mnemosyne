---
title: "combo（ExtJS 下拉框数据片段）"
source: "combo.txt"
author: ""
tags:
  - 前端
  - JavaScript
  - 复习笔记
date: 2026-09-21
type: review-note
status: 内容过短
rating: 选读
source_chars: 297
---

# combo（ExtJS 下拉框数据片段）

> [!abstract] 主线
> 一段 **ExtJS** `[[ComboBox]]` 的 **[[store]] 数据**（二维数组，每项为 `[value, text]` 对）。原文仅 12 行数据，无说明文字，属代码片段型语料。

> [!warning] 内容过短
> 语料仅 297 字符，无讲解，标注 `status: 内容过短`，不伪造内容，仅归纳结构。

## 主题归纳

> [!note] 数据格式
> 每项 `[value, text]`：`value` 为提交值，`text` 为下拉显示文本。两组示例数据 `value1*` 与 `value2*`：

```js
[
  ['value1','text1'],     ['value11','text11'],   ['value111','text111'],
  ['value1111','text1111'], ['value11111','text11111'],
  ['value2','text2'],     ['value22','text22'],   ['value222','text222'],
  ['value2222','text2222'], ['value22222','text22222']
]
```

> [!note] 字段含义
> - 第 0 列 = `[[valueField]]`（实际值）。
> - 第 1 列 = `[[displayField]]`（显示文本）。
> - 这种 `[value, text]` 二元数组是 ExtJS `ComboBox` `store` 的紧凑写法（等价于每行一个 `{value, text}` 对象），本质是一种**紧凑的 [[数据格式]]**。

> [!tip] 复习建议
> 配合 **ExtJS**、**ComboBox** 文档看 `[[valueField]]` / `[[displayField]]` 映射；本文只给数据，需补完整 [[store]] 配置复习（远端数据通常经 [[ajax]] 加载）。

## 复习检查清单

> [!question] 自测
> 1. 这个数组每一项的含义（value / text）？
> 2. ComboBox 的 valueField 与 displayField 分别对应数组哪一列？
> 3. 这段数据共有几个选项？分几组？

## 相关笔记

- **ExtJS**
- **ComboBox**
- **下拉框**
- [[store]]
- **valueField**
- **displayField**
- [[数据格式]]
- [[ajax]]
- [[JS]]
- [[tree1]]
- [[tree_sort]]
- [[JavaScript]]
