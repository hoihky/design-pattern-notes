---
title: 单例（Singleton）
order: 2
---

# 单例（Singleton）

**意图：** 让一个类只保留唯一一份实例，并给出一个全局入口去拿到它。

单例模式解决的是**协调问题**：有些子系统在整个进程里必须恰好有一个主人，掌管共享的状态或行为。少了这份强制的唯一实例，注册表会各做各的，UI 路由会互相打架，空操作服务也会在每条代码路径上重复分配。

它同时也是业界最容易用歪的模式之一。伸手去用之前先问清楚：你要的是*进程里只有一份*，还是仅仅*在这个应用程序的作用域里只有一份*。后者通常是依赖注入的单例生命周期，不需要静态的全局访问。

## 结构

```mermaid
classDiagram
    class Singleton {
        -static instance
        -Singleton()
        +static GetInstance() Singleton
    }
```

### GoF 参与者

| 角色 | 职责 |
|------|----------------|
| **单例** | 定义 `GetInstance()`（或 `Instance`），藏起构造函数，持有那唯一的实例 |

在这套示例里，单例常常和其他模式叠在一起：`NoOpSpillWriter` 同时也是**空对象（Null Object）**；主题调色板是**享元（Flyweight）**（第 3 部分）。

## 什么时候用

- 必须恰好有一份实例来协调某项资源（UI 根、图层注册表、空对象溢写器）
- 可以接受延迟初始化
- 全局访问是有意为之的，写进了文档，并且只用于真正的进程级事务
- 实例本身无状态，或者同步做得仔细

## 什么时候不用

- 到处都去拿 `Instance` 或 `Get()` 时，测试会很难做
- 分布式系统（多个进程）需要的“真正单例”得靠外部存储，不是静态字段
- **“只有一份”若只是针对这个应用程序**，优先用 DI 的单例生命周期，而不是带静态访问的进程级全局
- 对象只是一块缓存——作用域服务，或延迟的 DI 注册，往往就够了

---

## 示例 1：Afire — UiSystem（Meyers 单例）

### 问题

Afire 有两套保留模式的 UI 后端：原生 Afire 控件，以及 Dear ImGui 的包装。游戏代码、编辑器面板和演示程序都要把输入送进去、把绘制排进帧循环、还要拿到当前生效的控件工厂——但它们不能各自再造一个 UI 根。两份 `UiSystem` 意味着两套同时活动的后端、两套输入路由，以及互不一致的帧生命周期钩子。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`UiSystem`** | 单例 | 持有已注册的后端，记录当前后端，转发输入、绘制和引擎钩子 |
| **`AfireUiBackend`** | 具体后端 | Afire 原生的输入、绘制，以及 `AfireUiControlsFactory` |
| **`DearImguiUiBackend`** | 具体后端 | ImGui 的输入、绘制，以及 `DearImguiControlsFactory` |
| **`IUiBackend`** | 策略接口 | 后端契约：工厂访问、帧生命周期 |
| **`IImGuiLayer`** | 外部依赖 | Vulkan 的 ImGui 层，在引擎启动时绑定一次 |

**关系：** `UiSystem` 用 `UniquePtr` 持有两个后端，再用一个指针指向 `activeBackend`。调用方走 `UiSystem::Get()`；它们从不直接构造 `UiSystem`（构造函数是私有的）。

### 对象创建流程

1. 第一次调用 `UiSystem::Get()` 可以发生在任意线程上，只要 C++11 的静态初始化规则已经生效
2. 函数局部的 `static UiSystem instance{}` 只做一次零初始化（Meyers 单例）
3. 引擎启动（`Engine.cpp`）调用 `RegisterAfireNativeBackend()` 和 `RegisterDearImguiBackend()`
4. `RegisterAfireNativeBackend()` 分配 `AfireUiBackend`，若当前还没有活动后端，就把它设为活动
5. `SetActiveBackend(UiBackendKind::DearImGui)` 把 `activeBackend` 换成 ImGui 后端
6. 面板代码调用 `Get().GetActiveBackendPtr()->GetControlsFactory()`——始终是同一份 `UiSystem`，后端则可能不同

```cpp
UiSystem& UiSystem::Get() noexcept {
    static UiSystem instance{};
    return instance;
}
```

```cpp
class UiSystem {
public:
    static UiSystem& Get();
    void SetActiveBackend(UiBackendKind kind);
    IUiBackend* GetActiveBackendPtr();
    // ProcessInput, Paint, OnEnginePreRender, ...
private:
    UiSystem() = default;
    UniquePtr<AfireUiBackend> afireNativeBackend;
    UniquePtr<DearImguiUiBackend> dearImguiBackend;
    IUiBackend* activeBackend = nullptr;
};
```

### 参与者对应

| GoF | Afire 中的类 |
|-----|-------------|
| 单例 | `UiSystem` |
| （相关）策略（Strategy） | `IUiBackend` / `AfireUiBackend` / `DearImguiUiBackend` |

### 在真实项目里会看到

引擎子系统里那个唯一的协调者：音频设备管理器、输入栈、渲染设备门面。自 C++11 起，C++ 里惯用的、线程安全的延迟形式就是 Meyers 单例。

### 常见错误

- 在其他翻译单元的静态初始化里调用 `Get()`（初始化顺序会乱成一团）——Meyers 把初始化推迟到 `Get()` 内部，避开了这个问题
- 把测试用的可变状态塞进单例，又没有复位钩子——测试里切换后端时，优先用 `SetActiveBackend`，不要整份单例换掉

---

## 示例 2：Afire — RenderLayerRegistry

### 问题

可绘制对象必须按全局图层顺序排序（`Background`、`Default`、`UI`，以及脚本注册的自定义图层）。如果每个 `SpriteRenderer` 自己留一张图层名表，图层 ID 在场景图、序列化和脚本互操作之间就没法一致比较。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`RenderLayerRegistry`** | 单例注册表 | 注册内置图层和自定义图层；分配稳定的 `RenderLayerId` |
| **`RenderLayerId`** | 句柄 | 指向注册表图层表的下标 |
| **`DrawableSortResolver`** | 调用方 | 从 `RenderLayerRegistry::Instance()` 读取排序 |

### 对象创建流程

1. 第一次 `RenderLayerRegistry::Instance()` 创建这份静态注册表
2. 构造函数调用 `RegisterBuiltInLayers()`——填入默认图层名和排序键
3. 脚本通过互操作调用 `RegisterLayer(name, sortingOrder)`——改的是同一份注册表
4. 序列化处理程序经 `Instance()` 读写图层名，以便保住稳定的 ID

### 参与者对应

| GoF | Afire 中的类 |
|-----|-------------|
| 单例 | `RenderLayerRegistry` |
| （相关）注册表 | 单例内部的图层名 → `RenderLayerId` 映射 |

### 在真实项目里会看到

全局注册表：MIME 类型、着色器配置表、动画状态名的哈希。一张表、一次查找——典型的注册表单例。

### 常见错误

- 可绘制对象已经缓存了 ID 之后才去注册图层——注册必须发生在启动时，或发生在第一次使用之前
- 把这份注册表当成通用的服务定位器——它只拥有一件事（渲染图层）

---

## 示例 3：CubelythicDB — NoOpSpillWriter

### 问题

哈希聚合以及以后的连接算子都接受一个 `ISpillWriter`，部分状态超出内存阈值时，用来把溢出写到磁盘。多数部署和全部单元测试都完全在内存里跑。如果传入空引用，每个算子都得写 `if (spillEnabled)` 分支；测试也会在每次会话里分配用完即弃的写出器。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`ISpillWriter`** | 产品接口 | `IsEnabled`、`SpillChunkAsync` 的契约 |
| **`NoOpSpillWriter`** | 单例 + 空对象 | 唯一共享实例；`IsEnabled == false`；溢写调用立即完成 |
| **`CubelythicDbEngine`** | 调用方 / 组合根 | 没有注入时，把 `SpillWriter` 默认成 `NoOpSpillWriter.Instance` |
| **`CubelythicDbExecutionContext`** | 会话调用方 | 从引擎收到同一份溢写器 |

### 对象创建流程

1. `NoOpSpillWriter` 的静态属性初始化器只跑一次：`Instance { get; } = new()`
2. 私有构造函数阻止别处再 `new NoOpSpillWriter()`
3. `CubelythicDbEngine.CreateDefault()` 把 `NoOpSpillWriter.Instance` 传进构造函数
4. 构造函数里：`SpillWriter = spillWriter ?? NoOpSpillWriter.Instance`
5. `CreateSession()` 用这份共享引用组装 `CubelythicDbExecutionContext`
6. 算子检查 `context.SpillWriter.IsEnabled`——对这个单例来说是 false——于是跳过溢写分支

```csharp
public sealed class NoOpSpillWriter : ISpillWriter
{
    public static NoOpSpillWriter Instance { get; } = new();
    private NoOpSpillWriter() { }
    public bool IsEnabled => false;
    public ValueTask SpillChunkAsync(...) => ValueTask.CompletedTask;
}
```

### 参与者对应

| GoF | CubelythicDB 中的类 |
|-----|--------------|
| 单例 | `NoOpSpillWriter` |
| 产品 / 接口 | `ISpillWriter` |

### 在真实项目里会看到

空对象单例：`Stream.Null`、什么都不做的日志器、类似 `CancellationToken.None` 的哨兵值。整个进程只分配一次；语义是“正确地什么都不做”。

### 常见错误

- 为了测试把 `NoOpSpillWriter` 改成可变的——改为注入一个实现 `ISpillWriter` 的测试替身
- 以为单例就自动保证*修改*也是线程安全的——这个实例不可变，到处用都安全

---

## 示例 4：LightMapper — 生成出来的映射器单例

### 问题

LightMapper 为每一对源类型 / 目标类型生成一个映射器类。分发发生在热路径上，次数以百万计。若每次 `Map()` 都新分配一个映射器，这些无状态对象会带来额外的 GC 压力。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`LightMapper__Order__OrderDto`**（生成） | 具体映射器 | 实现 `ILightMapper<Order, OrderDto>` |
| **`Instance`**（生成的静态字段） | 单例访问点 | 每一对类型一份只读映射器 |
| **`MapperRegistry`**（生成） | 注册表 / 分发器 | 返回 `(ILightMapper<TSource,TDest>)(object)ConcreteMapper.Instance` |
| **`MappingCodeEmitter`** | 源生成器 | 在编译期发出单例字段和注册表分发 |

### 对象创建流程

1. Roslyn 源生成器在编译期分析带 `[LightMapper]` 的映射
2. 生成器发出密封的映射器类，带上 `internal static readonly ... Instance = new();`
3. `MapperRegistry.Get<Order, OrderDto>()` 经 typeof 分发返回这份单例
4. DI 注册（`AddLightMapperMappers`）把每个映射器注册为单例，指向 `Instance`
5. 调用方执行 `mapper.Map(source)`——每次调用不再分配

```csharp
internal sealed class LightMapper__Order__OrderDto : ILightMapper<Order, OrderDto>
{
    internal static readonly LightMapper__Order__OrderDto Instance = new();
    // Map / MapTo implementation...
}
```

### 参与者对应

| GoF | LightMapper 中的产物 |
|-----|---------------------|
| 单例 | 每个映射器类上生成的 `Instance` 字段 |
| 工厂（生成出来的） | `MapperRegistry.Get<TSource, TDestination>()` |

### 在真实项目里会看到

为无状态适配器生成的单例：序列化器、比较器、按类型对缓存的表达式编译器。

### 常见错误

- 把可变的映射配置放在单例映射器上——映射器应保持无状态
- 每次调用的映射上下文都不一样，却仍用单例——把上下文改成方法参数传进去

---

## 示例 5：SastrugiUI — 不可变调色板单例

### 问题

Avalonia 主题需要共享的画刷和颜色令牌，成百上千处 XAML `{StaticResource}` 和代码隐藏都要引用它们。每个控件都新分配一份调色板会浪费内存；改动一份共享调色板又会串到别的控件上。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`SastrugiDarkColorPalette`** | 单例享元 | 不可变的颜色令牌；`Instance` 属性 |
| **`ISastrugiColorPalette`** | 接口 | 供主题切换使用的调色板契约 |
| **主题 XAML** | 调用方 | 引用调色板资源 |

```csharp
public sealed class SastrugiDarkColorPalette : ISastrugiColorPalette
{
    public static SastrugiDarkColorPalette Instance { get; } = new();
    // read-only color properties...
}
```

### 对象创建流程

1. CLR 在第一次访问之前初始化静态属性
2. `Instance` 为每种主题变体（Dark、Light、HighContrast）创建一份调色板对象
3. 控件从这份共享实例读取画刷——不再按控件分配
4. 切换主题时，换的是*选中*哪一份单例调色板，不是去改实例内部

### 参与者对应

| GoF | SastrugiUI 中的类 |
|-----|-------------|
| 单例 | `SastrugiDarkColorPalette.Instance` |
| 享元（第 3 部分） | 共享的不可变主题令牌 |

---

## 单例与 DI 的 `AddSingleton`

| 方面 | GoF 单例 | DI 单例 |
|--------|---------------|--------------|
| 访问方式 | `Class.Instance` / `Get()` | 构造函数注入 |
| 生命周期 | 进程范围的静态对象 | 由容器按作用域持有 |
| 测试 | 更难——依赖藏在静态访问后面 | 在测试宿主里换掉注册 |
| 例子 | `UiSystem::Get()` | MDWeb 的 `AddSingleton<IMarkdownRenderer, ...>()` |

MDWeb 对服务使用的是 DI 单例生命周期——**不是** GoF 单例。代码评审里要把这个区别讲明白。

## 线程安全

- C++11 及以后的 **Meyers 单例**在初始化上是线程安全的
- C# 在首次访问前初始化的 `static readonly`，对不可变单例是安全的
- 现代 C# / C++ 里很少还需要延迟的双重检查锁定（double-checked locking）
- 可变单例需要同步，或限制在一个线程里——优先做成不可变

## 在真实项目里会看到（小结）

- 进程级协调者（UI、音频、输入）
- 按引用共享的空对象和空操作服务
- 不可变的享元注册表（主题令牌、驻留字符串）
- 生成出来的无状态适配器（LightMapper）

## 常见错误（小结）

| 错误 | 改法 |
|---------|-----|
| 因为“我的应用里只要一个”就用单例 | DI 的 `AddSingleton` 加上构造函数注入 |
| 单例扛着大量可变状态 | 把协调者（单例）和数据（作用域服务）拆开 |
| 测试时无法复位 | 留出接缝（`SetActiveBackend`，或注入 `ISpillWriter`） |
| 急切的静态初始化顺序出错 | C++ 用 Meyers / 延迟静态；避免跨翻译单元的静态初始化链 |

## 审查清单

- [ ] 全局访问是不是真的必要？
- [ ] 实例是无状态的，还是同步做得仔细？
- [ ] 测试能不能替换它，或把状态复位？
- [ ] 不用静态 `Get()`，DI 的单例生命周期是不是就够了？

## 下一章

[工厂方法（Factory Method）→](03-factory-method-chi.md)
