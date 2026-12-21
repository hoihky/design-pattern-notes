---
title: 享元
order: 7
---

# 享元（Flyweight）

**意图：** 用共享来撑住大量细小对象：把**内在**状态（共享、不可变）和**外在**状态（随使用场景而变）分开，从而省下内存。

## 结构问题：规模上来之后的内存

想象一块瓦片地图，屏幕上有 50,000 个瓦片**实例**，但独特的瓦片**定义**只有 200 种（纹理、UV 矩形、碰撞标志）。若把完整定义存在每个实例上，内存和缓存行都会被浪费。

**享元**把每一种独特定义在工厂管理的池里**只存一份**。实例只保留：

- **内在状态**——共享、不可变（字形、纹理句柄、颜色记号）。
- **外在状态**——每次使用时传进去（x/y 位置、父控件、当前主题变体）。

操作变成 `flyweight.Draw(extrinsicContext)`，而不是让 `instance.Draw()` 随身带着重复的内在字段。

```mermaid
classDiagram
    class 享元工厂 {
        +获取享元(键)
    }
    class 享元 {
        +操作(外在状态)
    }
    享元工厂 o-- 享元
    客户端 --> 享元工厂
    客户端 --> 享元 : 带着外在状态使用
```

## UML 角色——教科书式映射

| GoF 角色 | 职责 |
|----------|----------------|
| **享元** | 存放内在状态；在方法里接收外在状态 |
| **享元工厂（FlyweightFactory）** | 按键返回共享实例；第一次未命中时创建 |
| **客户端（Client）** | 提供外在状态；从不复制内在数据 |
| **上下文（Context）** | 外在状态的持有者（有时是显式的结构体） |

---

## 如实评估：语料里没有经典的享元工厂

七个项目都没有实现完整的 GoF 结构：

- 没有 `FlyweightFactory.Get(key)` 返回共享对象。
- 没有共享字形/瓦片类型上那种 `Render(extrinsicState)` 形式的操作签名。
- 没有文档声称享元意图（不像 MDWeb 对组合（Composite）模式有明确注释）。

相关的**内存与共享技术**确实出现了——把它们和享元混为一谈，是学习时常见的错：

| 技术 | 项目 | 它做什么 | 是享元吗？ |
|-----------|---------|--------------|------------|
| 不可变调色板单例 | SastrugiUI 的 `SastrugiDarkColorPalette.Instance` | 每种主题一份共享的颜色资源 URI | **像享元**——共享的是内在的主题数据 |
| 资源去重 | Afire 渲染 | 同一个纹理 ID 被引用许多次 | **缓存 / 驻留**——没有外在/内在的 API 拆分 |
| 缓冲池 | CubelythicDB 的 `IBufferPool`、`HybridBufferPool` | 在查询之间复用字节缓冲 | **对象池**——可变复用，不是不可变共享 |
| 生成的映射器单例 | LightMapper | 无状态的 `Map()` 服务 | **单例（Singleton）**——一个实例，不是许多逻辑对象共享状态 |

如实讲解享元，也包括说明这些项目**为什么**选了池和缓存。

---

## 享元、对象池、缓存、单例

| | 享元 | 对象池 | 缓存 | 单例 |
|---|-----------|-------------|-------|-----------|
| **目标** | 许多逻辑对象，很少几个共享实例 | 减少分配抖动 | 避免重复计算 / 重新加载 | 一个协调者 |
| **对象可变性** | 享元不可变 | 池中对象在两次使用之间重置 | 缓存的值可能变化 | 视情况而定 |
| **状态拆分** | 内在状态在享元里；外在状态在每次调用 | 状态住在池中对象里 | 键 → 值 | 不适用 |
| **例子** | 字体字形被一万个字符共享 | `ArrayPool<byte>.Shared` | 纹理按路径只加载一次 | `SastrugiDarkColorPalette.Instance` |

CubelythicDB 的 `PooledFixedWidthColumnChunk` 和 `HybridBufferPool` 回收的是**可变缓冲**，供向量化查询执行使用。取出之后，算子把行批写进缓冲；用完后，内存回到池里。这是**为了分配性能而做的池化**，不是在坐标之间共享不可变的瓦片定义。

---

## SastrugiUI 调色板——非正式的享元教学例子

### 现有的东西

主题调色板为每种变体暴露**一个共享实例**：

```csharp
public sealed class SastrugiDarkColorPalette : ISastrugiColorPalette
{
    public static SastrugiDarkColorPalette Instance { get; } = new();
    public string ResourceUri => SastrugiPaletteUris.Dark;
}
```

并列的类型：`SastrugiLightColorPalette.Instance`、`SastrugiHighContrastColorPalette.Instance`。

### 映射到享元的词汇

| 概念 | SastrugiUI 中的落实 |
|---------|-------------------|
| **内在状态** | Avalonia 资源 URI，指向共享的 XAML 颜色字典（`SastrugiPalette.Dark.axaml`） |
| **外在状态** | 哪个控件引用了调色板；当前的 `ThemeVariant`；正在解析哪个画笔属性 |
| **工厂** | 并不显式——静态 `Instance` 属性充当**固定的享元登记表**（每种主题一条） |
| **客户端** | 跨窗口的成千上万个控件——都通过同一个调色板实例解析颜色 |

控件并不各自内嵌一份深色主题颜色表。它们持有对共享主题基础设施的引用；**每个控件的位置和状态**仍然是外在的。

### 为什么说它是“非正式”的享元

GoF 享元通常涉及：

- 工厂里有**许多键**（字体 X 里的字符 “A”，瓦片 ID 42）。
- 运行时的**动态查找**。

SastrugiUI 只有**三个**调色板享元（深色/浅色/高对比）——本质上是枚举规模的共享。模式的想法用得上；工厂那套机器则会过度设计。

---

## CubelythicDB — 缓冲池（不是享元）

`CubelythicDbEngine` 把 `HybridBufferPool` 同时接成 `IBufferPool` 和 `IAlignedBufferPool`：

```csharp
var buffers = new HybridBufferPool();
return new CubelythicDbEngine(catalog, buffers, buffers, executor, sql, linq, ...);
```

| 角色 | 类型 |
|------|------|
| 池 | `HybridBufferPool` |
| 客户端 | 经 `IExecutionContext` 使用的查询算子 |
| 取出 | 算子申请缓冲，填入列数据，再归还 |

**为什么数据库适合池化：** 查询批次是**短命的可变草稿空间**。享元意味着不可变的共享列块——每次扫描产出的行都不同，这种语义是错的。

**教学要点：** 性能分析显示分配压力时，先伸手去拿**池**。性能分析显示的是**重复的不可变身份数据**（字形、瓦片、图标定义、重复的语法树节点）时，再伸手去拿**享元**。

---

## Afire — 资源 ID 与合批（缓存，不是享元 API）

Afire 很可能按**资源 ID** 引用纹理和精灵，并在资源管理里做去重。许多 `Sprite` 组件可以引用同一个纹理句柄——共享的是内在的 GPU 资源，每个实体有自己的外在变换。

引擎并不一定暴露 `TileFlyweightFactory`。现代引擎用下面这些手段达到同样的内存画像：

- **驻留的资源路径 → ID**
- **GPU 实例化 / 合批**（外在变换放在实例缓冲里）
- **共享的网格/材质资源**

这是站得住的工程做法——享元是对正在发生的事的**概念标签**，并不是你必须把某个类命名为 `FlyweightFactory`。

---

## 假设：Afire 瓦片地图里的享元

如果 Afire 需要一个显式的教学例子：

```cpp
struct TileFlyweight {
    TextureId texture;
    Rect uv;
    uint32_t collisionFlags;
};

class TileFlyweightFactory {
public:
    TileFlyweight& Get(TileDefinitionId id);
};

void DrawTile(const TileFlyweight& fw, int worldX, int worldY);  // extrinsic position
```

画出的 50,000 块瓦片可能只引用 200 个享元。**当前引擎**很可能用的是资源 ID 加上渲染器合批——类型更少，内存故事相同。

---

## 何时加上显式享元

性能分析出现下列情况时，再加上享元：

- **小对象**数量巨大，彼此只差少数几个共享字段。
- 内在数据在加载之后**不可变**。
- 外在上下文每次操作传递都很便宜（坐标、父 ID、样式键）。

下面这些情况**不要**用享元：

- 可变的工作区缓冲（用池）。
- “共享”状态会按租户变化的对象（用普通实例）。
- 共享变体只有两三种（静态单例就够）。

---

## 客户端走查——教科书享元（参照）

为了和语料对照，下面是一个**完整**享元客户端的行为：

1. 客户端请求 `factory.Get("icon-warning")`——工厂返回共享的 `IconFlyweight`（内在的 SVG 路径数据）。
2. 客户端循环 1,000 个列表行。
3. 对每一行调用 `flyweight.Paint(canvas, x, y, color)`——每次调用传入**外在的**位置和色调。
4. 内存：一个享元 + 1,000 个轻量行模型——不是 1,000 份 SVG 路径字符串的拷贝。

本书没有项目逐字实现这个循环；SastrugiUI 调色板用静态实例近似了第 1 步；CubelythicDB 和 Afire 用的是别的优化。

---

## 小结

| 项目 | 机制 | 最接近的模式标签 |
|---------|-----------|----------------------|
| SastrugiUI 主题 | `SastrugiDarkColorPalette.Instance` | 非正式享元（共享的内在主题） |
| CubelythicDB | `HybridBufferPool` | 对象池 |
| Afire | 资源 ID + GPU 合批 | 缓存 / 共享，但没有享元 API |
| LightMapper | 生成的映射器单例 | 单例服务 |

从**概念上**认出享元，有助于发现重复的不可变数据。认出它的**缺席**，则有助于去选池、缓存和单例，而不必硬造一个你并不需要的工厂。

## 下一章

[代理（Proxy） →](08-proxy-chi.md)
