---
title: 原型（Prototype）
order: 6
---

# 原型（Prototype）

**意图：** 新对象靠**复制**一份已经存在的实例（原型）得来，而不是从零开始构造。

原型解决的是**重新推导的代价**。有时从第一性原理造一个对象很贵、容易出错，或者需要藏在现有实例里的私有知识。复制——浅的或深的——能保住已经成立的不变量。另一些时候，运行期需要一份副本以便隔离：哈希表的键不能和即将被复用的批次内存共享可变的底层数组。

## 结构

```mermaid
classDiagram
    class Prototype {
        <<interface>>
        +clone()
    }
    class ConcretePrototype {
        +clone()
    }
    Prototype <|.. ConcretePrototype
```

### GoF 参与者

| 角色 | 职责 |
|------|----------------|
| **原型（Prototype）** | 声明 `Clone()` / `DeepClone()` |
| **具体原型（ConcretePrototype）** | 实现复制逻辑；也可以登记进原型注册表 |
| **客户端（Client）** | 请原型去克隆，而不是带着全套构造参数去 `new` |

经典原型还会加一张**注册表**，把名字映射到原型实例。这套示例用的是**就地写的克隆方法**——意图相同，结构更轻。

## 什么时候用

- 创建对象很贵，复制更便宜
- 配置很复杂，克隆能保住不变量
- 运行到执行时才知道具体类型（一份原型注册表）
- 存下来的键或剪贴板条目必须是活数据的**隔离副本**

## 什么时候不用

- 类型可以从公开字段平凡地构造出来
- 深拷贝的成本已经超过重建
- 复制语义含糊（共享的句柄、无法克隆的资源）

## 什么时候克隆并不是原型

构造函数里的防御性拷贝（`plan.Nodes.ToArray()`）是在保护内部状态。除非克隆是新领域对象的**主要创建方式**，否则这不算原型模式。

---

## 示例 1：CubelythicDB — CompositeJoinKey.DeepClone

### 问题

CubelythicDB 的哈希聚合和哈希连接按**组合键**给行分组。键里可以有定宽的数值部分，也可以有从列式批次里抽出的 UTF-8 字符串载荷。并行聚合时，每个工作线程累积自己的局部字典。局部结果合并进全局字典时，来自批次内存的键不能按引用存放——下一批到来时，底层字节数组可能被复用。

若直接使用 `CompositeJoinKeyBuilder.Build(...)` 造出来的键、不做复制，两个字典条目就会共享同一块 `byte[]` 后盾；改动或回收批次内存，会让哈希查找在无声中损坏。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`CompositeJoinKey`** | 具体原型 | 持有 `NullMask`、`NumericParts`、`Utf8Payloads`；实现 `DeepClone()` |
| **`CompositeJoinKeyBuilder`** | 工厂（相关） | 从批次行造出键——**不是**原型；它从列数据创建全新的键 |
| **`CompositeJoinKeyComparer`** | 客户端辅助 | 排序 / 比较键；不负责克隆 |
| **`HashAggregateEngine`** | 客户端 | 合并局部字典；插入全局表时调用 `DeepClone()` |
| **`JoinExecutionEngine`** | 客户端 | 在构建 / 探测哈希表里使用这些键 |

**关系：** 键由 `CompositeJoinKeyBuilder` 根据还在使用的批次数据造出来。只有当一把键变成**字典自己持有的状态**时，引擎才去克隆。相等性和哈希用的是键的各个部分；克隆产出一把逻辑值相同、数组却彼此独立的新键。

### 对象创建流程

**造一把键（工厂，不是原型）：**

1. 算子扫描列式批次里的行 `r`
2. `CompositeJoinKeyBuilder.Build(schema, batch, r, keyIndices)` 分配 `numeric[]`、`utf8Payloads[]`
3. 对 UTF-8 列，`CopyUtf8Payload` 把块里的一段拷进新的 `byte[]`
4. 返回新的 `CompositeJoinKey(mask, numeric, utf8Payloads)`

**为稳定的字典所有权而克隆（原型）：**

1. `MergePartialsComposite` 遍历局部字典的条目
2. 第一次见到全局表里还没有的键：
   ```csharp
   global[kv.Key.DeepClone()] = merged;
   ```
3. `DeepClone()` 复制 `NumericParts` 数组，以及每一段非空的 UTF-8 载荷数组
4. 全局字典的键不再受批次生命周期约束
5. 键发生碰撞时，累加器就地合并——不需要再克隆一次

```csharp
public CompositeJoinKey DeepClone()
{
    var nums = (ulong[])NumericParts.Clone();
    byte[]?[] utf = new byte[Utf8Payloads.Length][];
    for (var i = 0; i < Utf8Payloads.Length; i++)
        utf[i] = Utf8Payloads[i] is { } u ? (byte[])u.Clone() : null;
    return new CompositeJoinKey(NullMask, nums, utf);
}
```

### 参与者对应

| GoF | CubelythicDB |
|-----|--------|
| 具体原型 | `CompositeJoinKey` |
| 客户端 | `HashAggregateEngine.MergePartialsComposite` |
| 克隆操作 | `DeepClone()` |

说明：`CompositeJoinKeyBuilder` 是**简单工厂（Simple Factory）**，不属于原型。模式的边界是那次作为稳定键创建手段的 **`DeepClone()` 复制**。

### 在真实项目里会看到

- 包着可变字节缓冲的字典键
- 数据库和游戏引擎里的写时复制结构
- 图节点复制，邻接表不能互相别名

### 常见错误

- 对带嵌套数组的键做**浅克隆**——两个字典槽共享 UTF-8 字节；批次回收就会损坏数据
- 每次比较都克隆——只在长期结构**取得所有权**时才克隆
- 把构建辅助和原型弄混——前者从列创建；后者从已有的键复制

---

## 示例 2：SastrugiUI — VideoTimeline.CloneProto

### 问题

`VideoTimeline` 支持对片段做剪切、复制、粘贴。复制必须把彼此独立的片段放上内部剪贴板；用户编辑粘贴出来的片段时，不得改到原稿。手工再填一遍片段数据，字段映射会重复，模型以后新增属性也容易漏掉。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`VideoTimeline`** | 客户端 | 拥有轨道、片段、选择和剪贴板 |
| **`TimelineClipItem`** | 具体原型 | 片段模型：`TrackId`、`StartTime`、`Duration`、`Label`、`Tag` |
| **`CloneProto`** | 克隆方法 | 静态辅助，产出字段已复制的新片段 |
| **`_clipboard`** | 存储 | 等待粘贴的已克隆片段列表 |

**关系：** `TimelineClipItem` 是普通的模型对象。`CloneProto` 不在接口上——它是控件上的私有静态方法（对局限在 UI 内部的原型，这样可以接受）。新片段的新 `Id` 在粘贴时分配（下游的粘贴逻辑），不在克隆时分配。

### 对象创建流程

1. 用户选中片段并触发复制（`CopyInternal`）
2. 对每个选中的片段 id，时间线在 `Clips` 里找到 `TimelineClipItem`
3. `_clipboard.Add(CloneProto(c))`
4. `CloneProto` 分配新的 `TimelineClipItem`，标量字段照抄：
   ```csharp
   private static TimelineClipItem CloneProto(TimelineClipItem c) =>
       new()
       {
           TrackId = c.TrackId,
           StartTime = c.StartTime,
           Duration = c.Duration,
           Label = c.Label,
           Tag = c.Tag,
       };
   ```
5. 剪切先调用 `CopyInternal()`，再调用 `DeleteSelectedClips()`——剪贴板里留着被移走片段的原型
6. 粘贴从剪贴板再复制一份（时间或轨道可以偏移），不碰原稿

### 参与者对应

| GoF | SastrugiUI |
|-----|-------|
| 具体原型 | `TimelineClipItem` |
| 客户端 | `VideoTimeline` |
| 克隆操作 | `CloneProto`（私有静态） |

这是**浅原型**——片段持有的是值类型和字符串；没有需要深拷贝的嵌套可变集合。

### 在真实项目里会看到

- 编辑器里的剪贴板（文本、时间线、图节点）
- 创作工具里的“复制幻灯片 / 页面 / 图层”
- 分支式撤销快照：复制比把操作重放一遍更便宜

### 常见错误

- `Tag` 持有可变引用类型时仍做浅拷贝——标签对象被共享又被修改，就会串数据
- 去克隆 UI 控件而不是模型——克隆数据（`TimelineClipItem`），可视部分另外重建

---

## 示例 3：LightMapper — Map 与 MapTo

### 问题

高吞吐的映射路径希望避免每次 `Map()` 都分配一个新的 DTO，因为缓冲已经在对象池里，或已经在栈上。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`ILightMapper<TSource,TDest>`** | 原型 / 工厂的混合 | `Map` 创建新的；`MapTo` 填进已有的 |
| **生成的映射器** | 具体原型的行为 | 把字段从源拷进目标实例 |

### 对象创建流程

**接近工厂的路径：**

1. 调用方执行 `mapper.Map(order)`
2. 映射器分配新的 `OrderDto`，拷贝字段，返回它

**原型变体的路径（复用目标）：**

1. 调用方从池里租一个 `OrderDto`
2. 调用 `mapper.MapTo(order, dto)`——就地覆盖 dto 的字段
3. 用完后调用方把 dto 还回池

```csharp
TDestination Map(TSource source);           // creates new destination
void MapTo(TSource source, TDestination destination);  // fills existing
```

`Map` 更像工厂；`MapTo` 让预先分配好的目标对象得以**复用**——这是热路径上偏性能的一种原型变体。

### 在真实项目里会看到

- 带 `CopyTo` / `ParseInto` API 的对象池
- 游戏引擎就地更新组件数据
- 序列化写进预先定好大小的缓冲

---

## Afire — 场景快照（相关，但不是纯粹的原型）

### 问题

保存 / 加载和撤销需要抓住场景状态。

### 为什么它是备忘录，不是原型

`SceneSerializer` 把 ECS 状态抓进 `SceneDocument`，`SceneDeserializer` 再把它恢复出来。这更接近**备忘录（Memento）**（第 4 部分）——为撤销和保存外化出去的状态——而不是在活着的 `GameObject` 上做运行时 `Clone()`。创建发生在反序列化，不是复制一份还在内存里的原型实例。

活实例**本身就是**模板时，用原型；状态被**抽出去**变成外部表示时，用备忘录。

---

## 原型注册表（这套示例里没有）

经典原型会加一张注册表：

```csharp
prototypes["circle"] = new CirclePrototype();
var shape = prototypes["circle"].Clone();
```

Afire 的 `ShapeFactory2D` 用的是**工厂方法**——按参数显式创建，不是从模板克隆。下列情况选原型：

- 实例在运行时各不相同，而且已经配置好
- 复制比重建更能保住不变量
- 类型集合是开放的（插件形状从默认实例克隆而来）

构造规则是静态的、由参数驱动时，选工厂方法。

---

## 深克隆与浅克隆

| 克隆 | 行为 | 风险 | 示例中的例子 |
|-------|----------|------|----------------|
| 浅 | 拷贝顶层字段；嵌套引用仍然共享 | 共享可变状态 | `CloneProto`——字段是标量或字符串时是安全的 |
| 深 | 递归拷贝嵌套数据 | 成本更高；隔离才正确 | `CompositeJoinKey.DeepClone`——拷贝全部字节数组 |

CubelythicDB 的 `DeepClone` 把深度写明了——这对带 UTF-8 载荷、以 `byte[]` 存放的聚合键是一个教学点。

### C# 与 C++ 的注意点

- **C#：** 不鼓励 `ICloneable`（返回 `object`，深度没有契约）；优先用带类型的 `DeepClone()`，或语义清楚的拷贝构造函数
- **C++：** 多态类型用拷贝构造函数 / 虚 `Clone()`；经基类指针拷贝时要当心**切片（slicing）**——虚 `Clone()` 应返回 `UniquePtr<Base>`
- **record：** C# 的 record 提供基于值的相等性，但不会自动为嵌套的可变集合做深克隆

## 原型与其他创建型模式

| 问题 | 模式 |
|----------|---------|
| 需要恰好一份共享实例？ | 单例 |
| 需要按参数决定类型？ | 工厂方法 |
| 需要一整族一致的类型？ | 抽象工厂 |
| 需要分步组装再加校验？ | 生成器 |
| 需要已配置好的现有实例的副本？ | **原型** |

## 在真实项目里会看到（小结）

- 编辑器里的剪贴板和复制操作
- 把组合键防御性地拷进长期索引
- 面向池化 DTO 的 `MapTo` / 就地填充
- 框架里的 `MemberwiseClone`（要知道浅拷贝是否安全）

## 常见错误（小结）

| 错误 | 改法 |
|---------|-----|
| 嵌套状态可变时做了浅克隆 | 明确的深克隆（CubelythicDB） |
| 原型注册表没有说清克隆契约 | 写明深度；优先带类型的方法，而不是 `ICloneable` |
| 用克隆代替不可变 | 不可变的键不需要克隆——CubelythicDB 的键是可变数组，所以必须复制 |
| 把构造函数里的防御性拷贝标成原型 | 这个名字留给“以复制为主要创建方式” |

## 第 2 部分小结

| 模式 | 最突出的例子 | 解开的核心耦合 |
|---------|-------------|-----------------|
| 单例 | `UiSystem::Get()`、`NoOpSpillWriter.Instance` | 进程里唯一的协调者 |
| 工厂方法 | `ShapeFactory2D`、`Mesh::CreateUnitCube` | 具体类型的选择 |
| 抽象工厂 | `IUiControlsFactory` 加上各个后端 | 相关的产品族 |
| 生成器 | `SiteBuilder` | 分步组装加上校验 |
| 原型 | `CompositeJoinKey.DeepClone`、`CloneProto` | 复制，而不是重建 |

创建型模式收束到同一个目标：**把对象的诞生从业务逻辑里挪走**。下一部分用同样的纪律，去处理对象已经存在之后怎样组合。

## 下一章

[第 3 部分：结构型模式导论 →](../part03-structural/01-introduction-chi.md)
