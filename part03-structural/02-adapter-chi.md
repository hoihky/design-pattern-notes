---
title: 适配器
order: 2
---

# 适配器（Adapter）

**意图：** 把某个类现成的调用方式，改写成客户端已经在用的那一套接口。两边本来因为接口不合而无法协作的类，就此可以放在一起工作。

## 结构问题：接口对不上

库、遗留模块和第三方 API 很少刚好符合你的应用程序已经依赖的那些抽象。若不做适配，选择往往都很差：

- **分叉或给库打补丁**——后续维护成本高。
- **让外来类型漏进每一个调用方**——`MarkdownPipeline`、`Markdig.Syntax.HeadingBlock`，以及原生 `Game` 的虚表，会渗进业务逻辑。
- **把逻辑复制多份**——每个使用方都自己重写同一套翻译。

适配器模式插入的是一层**翻译**：一个对象实现客户端认识的接口（`IMarkdownRenderer`、`ICheckedListItemAdapter`），内部再**委托**给外来 API。客户端不必导入被适配者的类型。

```mermaid
flowchart LR
    CLIENT[客户端代码] --> TARGET[目标接口]
    TARGET --> ADAPTER[适配器]
    ADAPTER --> ADAPTEE[被适配者 / 第三方 API]
```

## 类适配器与对象适配器

| | 类适配器 | 对象适配器 |
|---|---------------|----------------|
| 机制 | 多重继承（C++）：同时继承被适配者和目标 | 对象组合：把被适配者放在字段里 |
| 灵活性 | 编译期就固定 | 运行时可以换被适配者 |
| C# / 现代 C++ | 不可用（单继承） | **各处都更合适** |

本书的例子都是**对象适配器**：类实现目标接口，并包住被适配者。

## UML 角色 → 项目中的名字

| GoF 角色 | 职责 | 语料中的例子 |
|----------|----------------|-------------------|
| **客户端（Client）** | 只依赖目标接口 | `CheckedListBox`、`RenderMarkdownStep`、C# 游戏宿主 |
| **目标（Target）** | 客户端期望的接口 | `ICheckedListItemAdapter`、`IMarkdownRenderer`、原生 `Game` |
| **适配器** | 实现目标；翻译调用 | `DefaultCheckedListItemAdapter`、`MarkdigMarkdownRenderer`、`ManagedGameBridge` |
| **被适配者（Adaptee）** | 已有的、接口不兼容的类 | 领域视图模型、Markdig、托管脚本回调 |

---

## 例子 1：SastrugiUI — ICheckedListItemAdapter（很充分）

### 对不上的地方

`CheckedListBox` 是一个层级勾选列表控件。它必须显示勾选状态、展开/折叠状态，以及父子关系，而绑定进来的模型对象经由 `ItemsSource`，类型可以是**任意的**。控件不能把每一种领域类型（文件节点、权限树、筛选预设）都写死。

### 类的角色

| 类 | 模式角色 | 它包装 / 包含什么 | 为什么这样设计 |
|-------|--------------|--------------------------|-----------------|
| **`ICheckedListItemAdapter`** | 目标 | — | 稳定契约：`GetIsChecked`、`SetIsChecked`、`GetIsExpanded`、`GetChildren`、`HasChildren`。`CheckedListBox` 依赖的是这个接口，不是你的视图模型。 |
| **`DefaultCheckedListItemAdapter`** | 适配器 | `ICheckedListBoxItem` 实例 | 给 SastrugiUI 自己的条目接口做的默认翻译。把 `item.IsChecked` 和适配器调用对上。 |
| **`CheckedListBox`** | 客户端 | 持有 `ItemAdapter` 属性（默认是 `DefaultCheckedListItemAdapter`） | 绘制行，并通过 `CheckedListCheckCoordinator` 处理三态级联；从不查看具体条目类型。 |
| **你的领域模型** | 被适配者（经自定义适配器） | 例如 `FileTreeNode`、`FilterPreset` | 不必沾上勾选列表的 API；你提供自定义的 `ICheckedListItemAdapter`，去读写自己的属性。 |

### 逐步：客户端如何使用这个模式

1. 视图模型建出一棵自定义对象的树（这些对象并不实现 `ICheckedListBoxItem`）。
2. 视图创建一个**自定义适配器**，实现 `ICheckedListItemAdapter`——例如 `GetIsChecked` 读取 `node.IsSelected`，`GetChildren` 返回 `node.SubFolders`。
3. 视图设置 `CheckedListBox.ItemAdapter = myAdapter`，以及 `ItemsSource = rootNodes`。
4. 用户切换复选框 → 控件调用 `adapter.SetIsChecked(item, true)` → 适配器更新领域对象。
5. 用户展开一行 → 控件调用 `GetChildren` → 适配器返回领域里的子集合 → 控件重建扁平的 `Rows`，供虚拟化使用。

控件源码里的注释把意图写得很明确：依赖倒置——`CheckedListBox` 依赖这个接口，而不是具体的视图模型。

```csharp
public interface ICheckedListItemAdapter
{
    bool? GetIsChecked(object? item);
    void SetIsChecked(object? item, bool? value);
    bool GetIsExpanded(object? item);
    void SetIsExpanded(object? item, bool value);
    IEnumerable<object?> GetChildren(object? item);
    bool HasChildren(object? item);
}
```

`DefaultCheckedListItemAdapter` 是**参照实现**：它展示了面向 `ICheckedListBoxItem` 的翻译方式：

```csharp
public bool? GetIsChecked(object? item) =>
    item is ICheckedListBoxItem i ? i.IsChecked : false;
```

接入新的模型形状时，换掉的是适配器，不是控件。

---

## 例子 2：MDWeb — 从 Markdig 到 IMarkdownRenderer

### 对不上的地方

MDWeb 的流水线步骤（`RenderMarkdownStep`、导航构建、PDF 导出）需要从 Markdown 源文得到 **HTML 以及标题元数据**。Markdig 暴露的是 `MarkdownPipeline`、`Markdown.Parse`、`Markdown.ToHtml`，以及 `HeadingBlock` 这类抽象语法树类型。流水线代码不该引用其中任何一种——发布模式可能会更换渲染器（普通站点与面向微信的流水线）。

### 类的角色

| 类 | 模式角色 | 它包装什么 | 为什么 |
|-------|--------------|---------------|-----|
| **`IMarkdownRenderer`** | 目标 | `Render(string) → MarkdownRenderResult` | 面向应用程序的契约，位于 `MDWeb.Core.Abstractions`。 |
| **`MarkdigMarkdownRenderer`** | 适配器 | 私有的 `MarkdownPipeline _pipeline`，来自 `MarkdownPipelineFactory.CreateSitePipeline()` | 把解析 → HTML → 后处理修正 → 标题提取包在里面。 |
| **`WeChatMarkdownRenderer`** | 另一个适配器 | 为微信调过的另一条 Markdig 流水线 | 同一个目标接口；通过依赖注入更换。 |
| **`RenderMarkdownStep`** | 客户端 | 注入 `IMarkdownRenderer`；遍历 `context.AllPages` | 从不导入 `Markdig` 命名空间。 |

### 逐步：渲染一页

1. `SiteGenerationPipeline` 走到 `RenderMarkdownStep`。
2. 步骤从依赖注入取得 `IMarkdownRenderer`（通常是 `MarkdigMarkdownRenderer`）。
3. 对每个 `MarkdownPage`，步骤调用 `renderer.Render(page.RawMarkdown)`。
4. 适配器内部：`Markdown.Parse` → `Markdown.ToHtml` → `CodeBlockIndentFixer.Fix` → 从语法树 `ExtractHeadings`。
5. 步骤把 `result.Html` 和 `result.Headings` 写回页面模型。

适配器**藏起了** slug 生成、语法高亮流水线的配置，以及 Markdig 的行内遍历。要换一种 Markdown 引擎，就加一个新的适配器类，不必给流水线动手术。

---

## 例子 3：Afire — ManagedGameBridge

### 对不上的地方

Afire 的原生引擎通过 `Game` 基类驱动游戏：虚方法包括 `OnAttach`、`OnUpdate`、`OnRender` 等。C# 脚本不能直接继承 C++ 虚表。引擎需要一个**原生 `Game` 实例**，把生命周期事件转发给启动时登记的**托管函数指针**。

### 类的角色

| 类 | 模式角色 | 它包装什么 | 为什么 |
|-------|--------------|---------------|-----|
| **`Game`** | 目标（原生接口） | 引擎会调用的抽象生命周期 | 引擎循环调用 `OnUpdate` 时不必知道 C# |
| **`ManagedGameBridge`** | 适配器 | `AfireManagedGameCallbacks callbacks` 结构体 | 实现 `Game`；每个重写都转发到对应的 C 回调 |
| **C# 脚本 / 宿主** | 被适配者 | 通过 `AfireHostApi` 登记回调 | 托管代码从不派生 C++ 的 `Game` |

```cpp
class ManagedGameBridge final : public Game {
public:
    void SetCallbacks(AfireManagedGameCallbacks callbacks);
    void OnAttach(IEngineContext& context) override;
    void OnUpdate(const FrameTiming& timing, IEngineContext& context) override;
    void OnRender(IRenderFrame& frame, IEngineContext& context) override;
private:
    AfireManagedGameCallbacks callbacks{};
};
```

**关于命名：** Afire 的源文件有时在文件名里写 “bridge”（`ManagedGameBridge`）。这指的是**跨语言边界**，并不等于 GoF 的桥接（Bridge）模式。这里要修的是**事后补上的兼容**（托管 API → 原生 `Game`），这是典型的**适配器**。若要看有意把抽象和实现分开的做法（`IUiBackend`），请读桥接那一章。

---

## 例子 4：LightMapper — ILightMapper

生成的映射代码把 DTO 的属性布局适配到领域实体的形状：

```csharp
public interface ILightMapper<TSource, TDestination>
{
    TDestination Map(TSource source);
    void MapTo(TSource source, TDestination destination);
}
```

| 角色 | 类型 |
|------|------|
| 目标 | `ILightMapper<TSource, TDestination>` |
| 适配器 | 按类型对生成的映射器类 |
| 被适配者 | 反射 / 表达式树的拷贝逻辑 |
| 客户端 | 调用 `Maps.Map(dto)` 的应用服务 |

这是很薄的一层适配：所谓被适配者，其实是机械的属性拷贝；价值在于，异构的类型对之上有一个**统一的 Map API**。

---

## 例子 5：SastrugiUI — ListVirtualGridDataSource

虚拟网格说的是 `IVirtualGridDataSource`：`RowCount`、`GetRow(long index)`、`StructureChanged`。应用代码手里往往已经有一个 `IList`。

| 类 | 角色 |
|-------|------|
| **`IVirtualGridDataSource`** | 目标——网格虚拟化协议 |
| **`ListVirtualGridDataSource`** | 适配器——持有 `IList _list`，转发按行访问 |
| **`IList` / `ObservableCollection`** | 被适配者 |
| **虚拟网格控件** | 客户端 |

源码注释的意思是：把内存中的 `IList` 接到 `IVirtualGridDataSource` 上。适配器还会在列表上订阅 `INotifyCollectionChanged`，并引发 `StructureChanged`，这样增删行时网格会刷新——翻译的不只是方法签名，还包括**事件语义**。

---

## 适配器、外观（Facade）、桥接

| | 适配器 | 外观 | 桥接 |
|---|---------|--------|--------|
| **问题** | 一个不兼容的接口 | 许多类，一扇前门 | 两个维度必须独立变化 |
| **范围** | 通常一个被适配者 | 整个子系统 | 平行的层次 |
| **时机** | 事后补上 | 常常是事先规划 | 事先规划 |
| **例子** | `MarkdigMarkdownRenderer` | `SiteGenerator` | `IUiBackend` |

`MarkdigMarkdownRenderer` 把 Markdig 转成 `IMarkdownRenderer`（**适配器**）。`SiteGenerator` 编排流水线和输出写入器，却不把步骤类型暴露出去（**外观**）。不要因为 `ManagedGameBridge` 的文件名，就把它当成 GoF 的桥接。

---

## 什么时候伸手去拿适配器

- 接入第三方库，又不想污染领域层。
- 把遗留 API 包在接口后面，让测试可以做模拟。
- 把层级领域模型交给通用 UI 控件（`ICheckedListItemAdapter`）。
- 跨语言边界（原生 ↔ 托管，C++ ↔ C#）。

在 C# 和 C++ 里，优先用**通过对象组合实现的对象适配器**。把适配器注册进依赖注入，让客户端只拿到目标接口。

## 下一章

[桥接 →](03-bridge-chi.md)
