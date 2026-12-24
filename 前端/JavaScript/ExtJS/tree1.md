---
title: "tree1（ExtJS 树节点配置片段）"
source: "tree1.txt"
author: ""
tags:
  - 前端
  - JavaScript
  - 复习笔记
date: 2026-09-21
type: review-note
status: 内容过短
rating: 选读
source_chars: 415
---

# tree1（ExtJS 树节点配置片段）

> [!abstract] 主线
> 一段 **ExtJS** `[[TreePanel]]` 的**节点数据配置**（[[JSON]] 数组），展示树形结构的 `children` 嵌套与 `leaf` 叶子标记。原文仅 11 行配置，无讲解文字，属代码片段型语料。

> [!warning] 内容过短
> 语料仅 415 字符，是一段 ExtJS 树节点配置，**无配套说明文字**，按规范标注 `status: 内容过短`，不做内容伪造，仅归纳主题与给出复习提示。

## 主题归纳

> [!note] 这是一段 ExtJS 树的数据定义
> 顶层是包含两个一级节点的数组：`01`（含子节点）与 `02`（叶子）。结构如下：

```js
[
  { text:'01', qtip:'01', children:[
      { text:'01-01', qtip:'01-01', leaf:true, href:'tree.html' },
      { text:'01-02', qtip:'01-02', children:[
          { text:'01-02-01', qtip:'01-02-01', leaf:true },
          { text:'01-02-02', qtip:'01-02-02', leaf:true }
      ]},
      { text:'01-03', qtip:'01-03', leaf:true }
  ]},
  { text:'02', qtip:'02', leaf:true, href:'tree.html', hrefTarget:'_blank' }
]
```

> [!note] 关键字段
> - `text` / `qtip`：节点显示文本与悬浮提示。
> - `children`：子节点数组，存在则该节点**非叶子**。
> - `leaf:true`：标记为**叶子节点**（无子节点）。
> - `href` / `hrefTarget`：点击跳转链接与目标窗口（`_blank` 新窗口）。
> - 整份配置以字面量数组给出，与 `[[ComboBox]]` 用 `[[store]]` 供数的思路一致，都属于[[数据格式]]层面的约定。

> [!tip] 复习建议
> 配合 **ExtJS**、**TreePanel** 的完整文档看节点配置；重点记 `children` 与 `leaf` 决定树的展开层级，`hrefTarget` 控制打开方式；与 [[tree]]、[[tree_sort]] 对照看同一结构的不同写法。

## 复习检查清单

> [!question] 自测
> 1. `leaf:true` 在 ExtJS 树节点里表示什么？
> 2. 有 `children` 的节点默认是叶子还是分支？
> 3. `hrefTarget:'_blank'` 的作用？
> 4. 这段配置顶层有几个一级节点？

## 相关笔记

- **ExtJS**
- **TreePanel**
- **树形控件**
- [[tree]]
- [[tree_sort]]
- [[combo]]
- [[store]]
- **ComboBox**
- [[JSON]]
- [[数据格式]]
- [[ajax]]
- [[JavaScript]]
