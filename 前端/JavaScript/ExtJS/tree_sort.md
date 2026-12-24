---
title: "tree_sort（ExtJS 树节点配置片段）"
source: "tree_sort.txt"
author: ""
tags:
  - 前端
  - JavaScript
  - 复习笔记
date: 2026-09-21
type: review-note
status: 内容过短
rating: 选读
source_chars: 324
---

# tree_sort（ExtJS 树节点配置片段）

> [!abstract] 主线
> 一段 **ExtJS** `[[TreePanel]]` 节点数据配置（[[JSON]] 数组），与 [[tree1]]、[[tree]] 同型。原文仅 12 行，无说明文字，属代码片段型语料；节点顺序为 `00 / 01 / 03 / 02 / 04`（未排序，故名或指向"排序"相关示例）。

> [!warning] 内容过短
> 语料仅 324 字符，无讲解文字，标注 `status: 内容过短`，不伪造内容，仅归纳结构。

## 主题归纳

> [!note] 节点配置结构
> 顶层为 5 个一级节点，其中 `01`、`02` 含子节点，`00 / 03 / 04` 为叶子：

```js
[
  { text:'00', leaf:true },
  { text:'01', qtip:'01', children:[
      { text:'01-01', qtip:'01-01', leaf:true },
      { text:'01-02', qtip:'01-02', leaf:true }
  ]},
  { text:'03', leaf:true },
  { text:'02', qtip:'02', children:[
      { text:'02-01', qtip:'02-01', leaf:true }
  ]},
  { text:'04', leaf:true }
]
```

> [!warning] 易错点
> 数组里节点**书写顺序是 `00,01,03,02,04`，并非数字有序**——若期望树按 `00~04` 展示，需业务层自行排序（这很可能正是 `tree_sort` 示例要演示的点）。

> [!note] 字段含义
> - `text` / `qtip`：显示文本 / 悬浮提示。
> - `children`：存在即分支节点；`leaf:true` 即叶子。
> - 与 `[[ComboBox]]` 用 `[[store]]` 提供数据同理，这份 [[数据格式]] 也是直接以字面量数组给出，不依赖后端接口。

> [!tip] 复习建议
> 与 [[tree1]]、[[tree]]、**TreePanel** 对照看；重点记 `children`/`leaf` 决定层级、节点显示顺序由数组顺序决定（不会自动排序）。

## 复习检查清单

> [!question] 自测
> 1. `leaf:true` 的含义？
> 2. 这段配置顶层有几个一级节点？其中几个有子节点？
> 3. 数组顺序 `00,01,03,02,04` 在树里会怎样显示？ExtJS 会自动按文本排序吗？
> 4. children 字段存在说明该节点是什么类型？

## 相关笔记

- **ExtJS**
- **TreePanel**
- **树形控件**
- [[tree1]]
- [[tree]]
- [[combo]]
- [[store]]
- **ComboBox**
- [[JSON]]
- [[数据格式]]
- [[ajax]]
- [[JavaScript]]
