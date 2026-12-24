---
title: "ConfigurationLoader.java 代码解析"
source: "ConfigurationLoader.java.txt"
author: ""
tags:
  - 后端开发
  - Java
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 4932
---

# ConfigurationLoader.java 代码解析

> [!abstract] 主线
> 本文件是一个**国际化配置加载工具类**：用 `[[ResourceBundle]]` 读取形如 `xxx_zh_CH.properties` 的多语言配置文件，并以 `BundleInfo` 为 key **缓存**已加载的 ResourceBundle，对外提供 `getKeys` / `getValue` 多组重载。一句话记忆：**ConfigurationLoader = 静态门面 + ResourceBundle 缓存 + ISO-8859-1→GBK 中文转码**，但 `getKeysImp` 存在缓存查询用错 key 类型的缺陷。

---

## 正文

### 1. 这个示例演示了什么（定位）

> [!note] 核心定位
> `ConfigurationLoader` 是 `final` + **私有构造器**的**纯静态工具类**（无实例），职责：
> 1. 按 `baseFileName + Locale` 加载 `[[ResourceBundle]]`（对应 `xxx_zh_CH.properties`）；
> 2. 把加载结果按 `BundleInfo` 缓存，避免重复 IO；
> 3. 取值时做 **ISO-8859-1 → GBK** 编码转换以适配中文。

### 2. 类角色关系（角色表）

| 角色 | 类型 | 职责 |
|---|---|---|
| `ConfigurationLoader` | 静态门面类 | 对外暴露 `getKeys`/`getValue` 重载；内部委托 `*Imp` |
| `BundleInfo` | 私有静态内部类 | 封装 `BASE_FILENAME`/`LANGUAGE`/`REGION`/`Locale`，**重写 equals/hashCode 作为缓存 key** |
| `ResourceBundle` | JDK 类 | 真正的国际化资源包，`getKeys()`/`getString(code)` |
| `mapbundles` | `Map<BundleInfo,ResourceBundle>` | 静态缓存 |
| `EncodeTranslater` | 外部工具 | `translateString(result,"ISO-8859-1","GBK")` 转码 |

> [!tip] 设计手法
> 用「私有内部类 `BundleInfo` 重写 equals/hashCode（基于 `retrievePropertiesName()`）」把「文件名+Locale」做成**可哈希的缓存键**——这是典型的 **缓存键封装** 手法。

### 3. 关键调用时序

> [!abstract] getValue 时序
> 1. 调用方选一个 `getValue(...)` 重载 → 构造 `BundleInfo`（填 BASE_FILENAME/LANGUAGE/REGION）；
> 2. 进入 `getValueImp(info, code)`：若 `mapbundles` 为空或 `mapbundles.get(info)` 为 null → 调 `doNoBundleInCache(info)`；
> 3. `doNoBundleInCache`：`ResourceBundle.getBundle(BASE_FILENAME, locale)` 加载，并 `mapbundles.put(info, bundle)` 写入缓存；
> 4. 取 `bundle.getString(code)` → 经 `EncodeTranslater.translateString(...,"ISO-8859-1","GBK")` 转码后返回。

```java
public synchronized static String getValue(String baseFileName, String language, String region, String code) {
    BundleInfo info = new BundleInfo();
    info.LANGUAGE = language; info.REGION = region; info.BASE_FILENAME = baseFileName;
    return getValueImp(info, code);
}
// getValueImp 命中缓存则 bundle.getString(code)，未命中则 doNoBundleInCache 加载并缓存
```

### 4. 缓存机制与编码转换（关键代码）

> [!note] 缓存写入
> ```java
> private static ResourceBundle doNoBundleInCache(BundleInfo info) {
>     ResourceBundle bundle = ResourceBundle.getBundle(info.BASE_FILENAME, info.getLocale());
>     mapbundles.put(info, bundle);   // key 是 BundleInfo
>     return bundle;
> }
> ```
> 文件名推导：`retrievePropertiesName()` 返回 `BASE_FILENAME + "_" + locale.toString()`（如 `res_zh_CN`，无 `.properties` 后缀，由 `getBundle` 自动补）。

> [!warning] 易错点：中文编码
> properties 文件默认按 **ISO-8859-1** 存储，中文需 `EncodeTranslater.translateString(result,"ISO-8859-1","GBK")` 转成 GBK，否则乱码。

### 5. 关键代码缺陷（矛盾标注）

> [!warning] 缺陷：getKeysImp 缓存查询用错 key 类型
> `mapbundles` 声明为 `Map<BundleInfo, ResourceBundle>`，但 `getKeysImp` 里这么查：
> ```java
> ResourceBundle bundle = mapbundles.get(info.retrievePropertiesName());  // 传的是 String！
> ```
> `retrievePropertiesName()` 返回 **String**，而 Map 的 key 类型是 `BundleInfo`。运行时 `String.equals(BundleInfo)` 永远为 false → **缓存永远不命中**，每次 `getKeys` 都走 `doNoBundleInCache` 重新加载。
> 对比 `getValueImp` 用的是 `mapbundles.get(info)`（正确的 `BundleInfo` key），缓存正常。
> **结论：同一类的两套 `*Imp` 缓存查询语义不一致——`getKeys` 路径缓存形同虚设，`getValue` 路径缓存有效。** 这是原代码矛盾，未替它圆过。

### 6. 关键重构建议

> [!note] 修复方向
> - `getKeysImp` 改为 `mapbundles.get(info)`（与 `getValueImp` 一致），让 `BundleInfo.equals/hashCode` 生效；
> - 当前 `mapbundles.size()==0` 的特判可删：`mapbundles.get(info)` 返回 null 已能覆盖「空缓存」分支，避免重复逻辑；
> - 全部 `getValue/getKeys` 重载可收敛为「构造 BundleInfo → 调 *Imp」两行，减少 8 个重载的样板。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. ConfigurationLoader 为何是 final + 私有构造器？它是什么类型的类？
> 2. 它基于哪个 JDK 类读取多语言配置？文件名格式？
> 3. BundleInfo 为何重写 equals/hashCode？缓存 key 由什么决定？
> 4. mapbundles 的 key / value 类型分别是什么？
> 5. getValue 的四步时序？
> 6. doNoBundleInCache 做了哪两件事？
> 7. 中文为何要做 ISO-8859-1→GBK 转换？
> 8. getKeysImp 的缓存查询 bug 在哪一行？为何缓存永远不命中？
> 9. getValueImp 与 getKeysImp 的缓存查询为何不一致？
> 10. 修复该 bug 的最小改动是什么？

## 相关笔记

- **ConfigurationLoader**
- **ResourceBundle**
- **国际化 i18n**
- **Locale**
- **BundleInfo**
- **缓存键封装**
- **静态工具类**
- **编码转换**
- **ISO-8859-1**
- **GBK**
- **HashMap**
- **equals 与 hashCode**
- **重载 overload**
- **门面模式**
