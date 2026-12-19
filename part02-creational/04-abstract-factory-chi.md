---
title: 抽象工厂（Abstract Factory）
order: 4
---

# 抽象工厂（Abstract Factory）

**意图：** 给出一套创建接口，用来产出彼此相关或互相依赖的**一族**对象，调用方不用写出它们的具体类。

抽象工厂解决的是相关产品之间的**一致性**。一块 UI 面板、它上面的按钮、它里面的列表，必须共享布局假设、样式钩子和输入行为。若每种控件都走各自独立的工厂方法，就可能不小心混用——Afire 的按钮装进 ImGui 的面板包装里——渲染和命中测试都会坏。

它和工厂方法的关键差别在于：**多种产品类型**必须在同一族里保持一致。

## 结构

```mermaid
classDiagram
    class AbstractFactory {
        <<interface>>
        +createProductA()
        +createProductB()
    }
    class ConcreteFactory1 {
        +createProductA()
        +createProductB()
    }
    class ConcreteFactory2 {
        +createProductA()
        +createProductB()
    }
    AbstractFactory <|.. ConcreteFactory1
    AbstractFactory <|.. ConcreteFactory2
```

### GoF 参与者

| 角色 | 职责 |
|------|----------------|
| **抽象工厂（AbstractFactory）** | 为族里的每一种产品声明创建方法 |
| **具体工厂（ConcreteFactory）** | 实现某一族的全部创建方法 |
| **抽象产品（AbstractProduct）** | 每一种产品的接口（`IUiButton`、`IPanel`） |
| **具体产品（ConcreteProduct）** | 某一族自己的实现（`AfireButton`、`ImGuiButton`） |
| **客户端（Client）** | 只用抽象工厂和抽象产品的接口 |

---

## 示例 1：Afire — IUiControlsFactory（典型）

### 问题

Afire 带了两套保留模式的 UI 栈：**Afire 原生**（有主题的 HUD、编辑器外框）和 **Dear ImGui 保留模式**（停靠工具、快速搭出来的内部面板）。编辑器面板要建出按钮、滑条、面板、列表、树视图和停靠工作区组成的树。每种控件都有一份 Afire 实现，和一份 ImGui 包装实现。

如果 `HierarchyPanel` 直接 `new AfireButton(...)`，换成 ImGui 就得重写每一个面板。如果按钮和面板来自互不相关的工厂，开发者就可能把后端混在一起——Afire 的布局度量配上 ImGui 的输入路由——冒出来的缺陷很隐蔽。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`IUiControlsFactory`** | 抽象工厂 | 每种控件一个 `Create*` 方法；纯虚 |
| **`AfireUiControlsFactory`** | 具体工厂 | 返回 `AfireButton`、`AfirePanel`、`AfireList` 等 |
| **`DearImguiControlsFactory`** | 具体工厂 | 返回 ImGui 包装后的对应物 |
| **`IUiButton`、`IPanel`、`IList` 等** | 抽象产品 | `IUiControls.hpp` 里的控件接口 |
| **`AfireButton`、`ImGuiButton` 等** | 具体产品 | 各后端自己的实现 |
| **`IUiBackend`** | 族的上下文 | 为当前栈暴露 `GetControlsFactory()` |
| **`AfireUiBackend` / `DearImguiUiBackend`** | 具体工厂的持有者 | 持有与自己匹配的那份工厂实例 |
| **`UiSystem`** | 客户端协调者 | 选定活动后端；面板经它拿到工厂 |
| **`*Desc` 结构体** | 创建参数 | `ButtonDesc`、`PanelDesc`——与后端无关的配置 |

**关系：**

```mermaid
flowchart TB
    PANEL[HierarchyPanel] --> UISYS[UiSystem]
    UISYS --> BACKEND[IUiBackend]
    BACKEND --> FACTORY[IUiControlsFactory]
    FACTORY --> BTN[IUiButton]
    FACTORY --> PNL[IPanel]
    FACTORY --> LST[IList]
    FACTORY --> TV[ITreeView]
```

每个 `IUiBackend` 恰好拥有一个 `IUiControlsFactory`。产品族的边界与**后端**的边界重合。

### 对象创建流程

1. 引擎启动时在 `UiSystem::Get()` 上注册各个后端
2. `SetActiveBackend(UiBackendKind::AfireNative)` 把 `activeBackend` 设为 `AfireUiBackend`
3. `HierarchyPanel` 取得工厂：
   `UiSystem::Get().GetActiveBackendPtr()->GetControlsFactory()`
4. 面板搭建 UI：
   ```cpp
   auto& factory = /* step 3 */;
   auto panel = factory.CreatePanel({ .title = "Hierarchy" });
   auto tree = factory.CreateTreeView({ .rootLabel = "Scene" });
   panel->AddChild(tree.get());
   ```
5. `AfireUiControlsFactory::CreateTreeView` 返回 `UniquePtr<ITreeView>`，里面拥有 `AfireTreeView`
6. 用户经 `UiToolkitSettings` 切换后端 → `SetActiveBackend(DearImGui)`
7. 面板代码不变；第 3 步现在返回 `DearImguiControlsFactory`；第 5 步改为创建 ImGui 包装

```cpp
/**
 * Abstract Factory: creates families of UI controls for a single backend
 * (Afire native or Dear ImGui).
 */
class IUiControlsFactory {
public:
    virtual UniquePtr<IUiButton> CreateButton(const ButtonDesc& desc) = 0;
    virtual UniquePtr<ISlider> CreateSlider(const SliderDesc& desc) = 0;
    virtual UniquePtr<IPanel> CreatePanel(const PanelDesc& desc) = 0;
    virtual UniquePtr<ILabel> CreateLabel(const LabelDesc& desc) = 0;
    virtual UniquePtr<IList> CreateList(const ListDesc& desc) = 0;
    virtual UniquePtr<ITreeView> CreateTreeView(const TreeViewDesc& desc) = 0;
    // ... full control family
};
```

```cpp
class IUiBackend {
public:
    virtual IUiControlsFactory& GetControlsFactory() noexcept = 0;
    virtual void ProcessInput(...) = 0;
    virtual void Paint(...) = 0;
};
```

### 参与者对应

| GoF | Afire |
|-----|-------|
| 抽象工厂 | `IUiControlsFactory` |
| 具体工厂 | `AfireUiControlsFactory`、`DearImguiControlsFactory` |
| 抽象产品 | `IUiButton`、`IPanel`、`IList` 等 |
| 具体产品 | `AfireButton`、ImGui 包装的控件 |
| 客户端 | 编辑器面板、演示（`HierarchyPanel`、`InspectorPanel`） |

### 在真实项目里会看到

- **UI 工具包抽象**——Qt 对原生、Skia 对 CPU 渲染器，各自成族
- **跨平台 SDK**——iOS 与 Android 的控件集，由同一个 `PlatformWidgetFactory` 创建
- **主题系统**——浅色与深色控件皮肤不能混用

### 常见错误

- 每种控件的工厂方法散落在互不相关的类里——产品是**一起使用**的时候，才用抽象工厂
- 把后端专属类型塞进 `*Desc` 结构体——描述符必须保持与后端无关
- 有的控件走工厂，有的控件直接调 `ImGui::`——族的一致性就破了（Afire 的文档允许调试覆盖层*旁边*使用原始 ImGui，但不允许在同一棵保留模式树里混用）

---

## 为什么不按控件各做一个工厂方法？

你*可以*拆成 `IButtonFactory`、`IPanelFactory` 等等。抽象工厂把它们收在一起，是因为：

- Afire 按钮假定父级是 Afire 面板，布局度量和子节点挂接才对得上
- ImGui 按钮假定父级是 ImGui 面板包装，滚动和停靠行为才对得上
- Afire 按钮配 ImGui 面板，命中测试和布局都会坏
- 切换后端必须**原子地**换掉全部控件创建者——靠的是同一份 `IUiControlsFactory` 引用

工厂方法回答“要哪一种按钮？”；抽象工厂回答“要哪**一整套彼此一致**的控件类型？”

---

## 示例 2：ImgKit — 策略工厂（接近抽象工厂）

### 问题

ImgKit 的处理工作室暴露滤镜、增强和图像操作。每一类都有多种策略（模糊、锐化、灰度等）。Web 请求的构建过程必须按用户选中的名字解析出策略，又不能认识每一个具体的 PillowNet 包装类。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`IImageFilterStrategyFactory`** | 抽象工厂（一条产品线） | `GetStrategy(filterName)` |
| **`ImageFilterStrategyFactory`** | 具体工厂 | DI 注入的策略字典 |
| **`IImageFilterStrategy`** | 抽象产品 | `Name`、`Apply(image, options)` |
| **具体策略** | 具体产品 | `BlurFilterStrategy` 等 |
| **并行的若干工厂** | 并列的族 | `IImageEnhancementStrategyFactory`、`IImageOpsStrategyFactory` |

每个工厂覆盖**一个类别**（滤镜、增强、操作）。结构上接近抽象工厂的产品族，只是分族的键是操作名，不是平台后端。

### 对象创建流程

1. ASP.NET 的 DI 注册全部 `IImageFilterStrategy` 实现
2. `ImageFilterStrategyFactory` 的构造函数按 `Name` 建出 `Dictionary<string, IImageFilterStrategy>`
3. API 处理程序从 multipart 请求里拿到滤镜名
4. 调用 `_filterFactory.GetStrategy("GaussianBlur")`
5. 返回单例作用域的策略实例；`Apply` 改动 PillowNet 图像

```csharp
public interface IImageFilterStrategyFactory
{
    IImageFilterStrategy GetStrategy(string filterName);
}
```

### 参与者对应

| GoF | ImgKit |
|-----|--------|
| 抽象工厂 | `IImageFilterStrategyFactory`（按类别） |
| 具体工厂 | `ImageFilterStrategyFactory` |
| 抽象产品 | `IImageFilterStrategy` |

在 ImgKit 里，它主要被记成**策略（Strategy）**（第 4 部分）——工厂的形状负责的是策略如何被**选中**，不是策略在运行时如何变化。

### 在真实项目里会看到

插件注册表：`IFilterFactory`、编解码器工厂、支付提供方工厂。每个提供方交出一套连贯的服务（授权、捕获、退款）。

### 常见错误

- 一个巨型工厂返回互不相关的类型（滤镜 + 导出器 + 邮件发送器）——按领域把族拆开
- 未知名字时抛出泛泛的 `Exception`——为 API 错误返回带类型的“未找到”

---

## 示例 3：LightMapper — MapperRegistry

### 问题

应用会定义几十对源 / 目标映射。每个程序集手写一个抽象工厂类，规模上撑不住。LightMapper 在编译期生成映射器和一份注册表。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`MapperRegistry`**（生成） | 抽象工厂的替代物 | `Get<TSource, TDestination>()` |
| **`LightMapper__*__*`**（生成） | 具体产品 + 单例 | 每一对类型一个映射器 |
| **`ILightMapper<TSource,TDest>`** | 抽象产品 | `Map`、`MapTo` |
| **`MappingCodeEmitter`** | 源生成器 | 发出注册表和映射器 |

### 对象创建流程

1. 开发者用 `[LightMapper]` 标注类型
2. 源生成器发出带 typeof 分发表的 `MapperRegistry`
3. 调用方执行 `MapperRegistry.Get<Order, OrderDto>()`
4. 注册表返回这一对类型已有的单例映射器
5. 不需要手写 `OrderMapperFactory : IMapperFactory`

### 在真实项目里会看到

源生成器取代手写的抽象工厂层级：DI 自动注册、RPC 客户端存根、ORM 提供方工厂。

---

## 抽象工厂与工厂方法

| | 工厂方法 | 抽象工厂 |
|---|----------------|------------------|
| 产品 | 每个创建者方法一种 | 每个工厂多种相关产品 |
| 扩展方式 | 新的创建者子类，或新的静态方法 | 新的工厂实现 |
| 客户端知道的 | 一个产品接口 | 经一份工厂引用看到整族 |
| Afire 中的例子 | `ShapeFactory2D::CreateBox` | `IUiControlsFactory::CreateButton` + `CreatePanel` + … |
| 切换成本 | 通常是局部的 | 换掉整条产品线 |

## 抽象工厂与生成器

- **抽象工厂**立刻创建**相关的多个产品**——每个 `Create*` 返回一个已经完成的控件
- **生成器**一步一步组装**一个复杂产品**（`SiteBuilder`，下一章）——部件可选，校验放在最后

不要把 `MarkdownPipelineFactory`（两条彼此独立的管线——工厂方法 / 简单工厂）和 `IUiControlsFactory`（一整套要配合的控件）看成同一种东西。

## 测试

无界面测试里注入或选中 `DearImguiControlsFactory`；编辑器构建里用 `AfireUiControlsFactory`。面板源码相同，产品族不同：

1. 测试宿主调用 `UiSystem::Get().SetActiveBackend(UiBackendKind::DearImGui)`
2. 面板经工厂建树
3. 对 `IUiTreeView` 的行为做断言，不依赖带 GPU 的 Afire 原生外框

## 在真实项目里会看到（小结）

- 带多种控件 / 窗口部件的平台或主题后端
- 返回一整束配套能力的插件 SDK
- 生成出来的注册表（LightMapper）取代手写的工厂层级

## 常见错误（小结）

| 错误 | 改法 |
|---------|-----|
| 工厂泄漏具体产品 | 返回 `UniquePtr<IUiButton>`，不要返回 `AfireButton*` |
| 只换了族的一部分 | 换的是 `IUiBackend`，不是单个控件 |
| 只有一种产品却用抽象工厂 | 改用工厂方法 |
| 工厂接口过肥，违反接口隔离（ISP） | 按真实的族边界分组（Afire 的控件集确实是一起用的） |

## 下一章

[生成器（Builder）→](05-builder-chi.md)
