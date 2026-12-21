---
title: 单一职责原则
order: 2
---

# 单一职责原则（SRP）

> *一个模块应当有且仅有一个改变的理由。*

— Robert C. Martin

单一职责原则（SRP）常被读成“一个类只许有一个方法”，或者“一个文件只暴露一个公开 API”。比较准的读法是**一条变化轴**：一个类不该把互不相关的关注点搅在一起，以至于不同的需求方、不同的需求，都得来改同一段代码。

## 核心想法

如果“Markdown 怎么渲染”一变，你就得去改那个同时负责把 PDF 写到磁盘的类，这个类就有**两个改变的理由**——渲染策略，以及导出时的 I/O。

拆开之后，两边可以各自演进。“改变的理由”对应的是**需求方或需求维度**：产品经理想要微信支持，不该因此去改 PDF 导出模块；运维同事在调 Puppeteer 超时，也不该去碰 Markdown 渲染。

### 什么叫“一个职责”？

职责是模块为系统其余部分完成的**一件收得拢的工作**。问自己：*谁会来要求改这段代码，又是为了什么？* 如果两个目标不同的人都会来改同一个类，SRP 就已经破了。

内聚是 SRP 正面的那一面：类里面的方法应当朝同一个目的协作。`RenderMarkdownStep` 遍历页面并调用渲染器——每一行都在做“把 Markdown 变成 HTML”。即便类里有循环、有日志、有取消检查，它仍然是内聚的。

## 坏味道：上帝管线

设想一个 `SiteGenerator` 包办了这些事：

1. 在文件系统里扫描 `.md` 文件
2. 解析 YAML 前言
3. 把 Markdown 渲染成 HTML
4. 改写站内链接
5. 做微信专用的 HTML 清理
6. 加载 Scriban 模板
7. 写出结果文件
8. 用无头 Chrome 导出 PDF

每来一个功能——Mermaid、新的发布形态、页脚注入——都要碰这一个类。测试得把整条管线拉起来。链接改写里的回归，会把 PDF 导出的测试也打红。

**为什么这很痛：** SRP 一旦破了，伤害会叠加上去。这个类变成**变更磁铁**——每个 PR 都碰它，合并冲突成倍增加，没人敢重构，因为“可能会弄坏 PDF”。不敢改，本身就是 SRP 失败的症状。

## 重构：一步一个类

MDWeb 把生成拆成离散的**管线步骤**，每一步都实现 `IGenerationStep`。这个接口故意做得很小——它的用处是给管线编排者一份统一契约，同时不让编排者知道步骤内部。

### `IGenerationStep`——管线契约

**它做什么：** 定义站点生成里的一个工作单元。每个步骤暴露一个给人看的 `Name`，以及一个会改写共享 `SiteContext` 的 `ExecuteAsync`。

**它为什么存在：** 没有这个接口，`SiteGenerationPipeline` 就得认识每一个具体步骤类型，再按写死的顺序去调用。有了接口，编排者可以把所有步骤当成同一种东西——这就是责任链（Chain of Responsibility，第 4 部分）。

**它怎样贴合 SRP：** 每个实现者恰好拥有一种变换。接口捆的不是“读取 + 渲染 + 导出”，只是“执行一步”。

**它解决的问题：** 把*顺序*（管线）和*行为*（各个步骤）拆开。

```csharp
public interface IGenerationStep
{
    string Name { get; }
    Task ExecuteAsync(SiteContext context, CancellationToken cancellationToken = default);
}
```

### `SiteContext`——共享的是状态，不是逻辑

**它做什么：** 装着配置、内容树、摊平后的页面列表、主题清单，以及生成产物。步骤读写这个对象；它们不拥有彼此的数据结构。

**它为什么存在：** 如果每个步骤都要传十个参数，内聚会从另一头被破坏（每个步骤的签名都得知道所有东西）。上下文对象是务实的折中——但**逻辑留在步骤里**，不放进上下文。

### `RenderMarkdownStep`——只做一种变换

**它做什么：** 遍历 `context.AllPages`，对每一页的原始 Markdown 调用 `IMarkdownRenderer.Render`，再把 HTML 和目录标题写回页面模型。

**它为什么存在：** Markdown 渲染和链接改写、套模板、导出 PDF 不是同一件事。把它单独放好，Markdig 扩展一变，只动一个文件。

**它怎样贴合 SRP：** 这一步依赖的是 `IMarkdownRenderer`（抽象），不是 Markdig（实现）。它唯一的改变理由是*Markdown 如何变成 HTML*。

**问题 → 方案 → 走读：**

- **问题：** 渲染逻辑嵌在上帝生成器里，HTML 的产出格式就和无关的管线阶段耦在一起。
- **方案：** 抽出 `RenderMarkdownStep`，注入 `IMarkdownRenderer`。
- **走读：**
  1. `SiteGenerationPipeline` 按依赖注入的登记顺序调用各个步骤。
  2. `RenderMarkdownStep.ExecuteAsync` 跑起来时，`context.AllPages` 已经由 `ReadContentStep` 填好。
  3. 对每一个 `MarkdownPage`，这一步调用 `markdownRenderer.Render(page.RawMarkdown)`。
  4. 结果写进 `page.HtmlContent` 和 `page.TableOfContents`。
  5. 后面的步骤（`RewriteLinksStep`、`PostProcessHtmlStep`、`GeneratePagesStep`）消费这份 HTML——它们不会再去渲染 Markdown。

```csharp
public sealed class RenderMarkdownStep(IMarkdownRenderer markdownRenderer) : IGenerationStep
{
    public string Name => "Render Markdown";

    public Task ExecuteAsync(SiteContext context, CancellationToken cancellationToken = default)
    {
        foreach (var page in context.AllPages)
        {
            var result = markdownRenderer.Render(page.RawMarkdown);
            page.HtmlContent = result.Html;
            page.TableOfContents = result.Headings;
        }
        return Task.CompletedTask;
    }
}
```

**没有这一层会坏掉什么？** 如果渲染住在 `GeneratePagesStep` 里（那一步同时还套 Scriban 模板），Markdig 管线一改，页面布局测试就可能挂。如果渲染住在 `ReadContentStep` 里，凡是要读文件的测试都得带上 Markdig。把这一步分开，失败的范围就隔开了。

### 完整的步骤清单，以及各自的职责

九个步骤在 `MDWeb.Application/DependencyInjection.cs` 里各自登记：

| 步骤 | 单一职责 | 改变的理由 |
|------|----------------------|------------------|
| `ReadContentStep` | 把 Markdown 文件装进内容树 | 内容目录布局、前言解析 |
| `NormalizeMarkdownLinksStep` | 渲染前把链接语法规整好 | Markdown 链接的约定 |
| `RenderMarkdownStep` | Markdown → HTML | 渲染引擎、扩展 |
| `RewriteLinksStep` | 渲染后修正站内 href | 输出 URL 的方案 |
| `PostProcessHtmlStep` | 按发布配置变换 HTML | 微信、打印、AMP 的规则 |
| `LoadThemeStep` | 解析主题资源和清单 | 主题格式 |
| `GeneratePagesStep` | 用 Scriban 模板套到 HTML 上 | 模板引擎、页面布局 |
| `CopyAssetsStep` | 把静态资源复制到输出目录 | 资源管线 |
| `ExportPdfStep` | 把排好的文档导出为 PDF | Puppeteer、打印用 CSS |

**`RenderMarkdownStep` 的改变理由：** Markdown 怎样转成 HTML（例如新的 Markdig 扩展）。不是链接改写，也不是 PDF 导出。

## 例子 2：CubelythicDB——编译与执行

CubelythicDB 把 SRP 落在**子系统**这一层。查询引擎自然分成“弄懂这条查询”和“跑这份计划”，因为两边变的理由不同——一边是 SQL 方言的特性，一边是执行性能。

### 子系统边界

| 组件 | 职责 | 接口 | 它绝不能做的事 |
|-----------|----------------|-----------|---------------------|
| SQL 编译器 | SQL 文本 → 逻辑计划 → 物理计划 | `ISqlCompiler` | 分配缓冲区、扫描表 |
| LINQ 编译器 | 表达式树 → 物理计划 | `ILinqCompiler` | 解析 SQL 字符串 |
| 查询执行器 | 运行一份已编译的物理计划 | `IQueryExecutor` | 解析 SQL、绑定表 |

执行器的文档把这条边界写死了：

```csharp
/// <summary>运行一份已经编译好的物理计划（SRP：解析和规划在别处完成）。</summary>
public interface IQueryExecutor
{
    ValueTask<IQueryResult> ExecuteAsync(IPhysicalPlan plan, IExecutionContext context);
}
```

**`IQueryExecutor` 做什么：** 接收一份已经编译好的 `IPhysicalPlan`，以及一个 `IExecutionContext`（目录、缓冲池、溢出写入器、取消标记），再分派到合适的引擎（`VectorizedScanEngine`、`HashAggregateEngine`、`JoinExecutionEngine` 等）。

**它为什么存在：** 执行算子不该在每次查询时重新解析 SQL。编译产出一份计划；执行消费这份计划。真实的数据库也是这样分的（PostgreSQL 把解析、规划、执行分开）。

**问题 → 方案 → 走读：**

- **问题：** 把 SQL 解析和哈希连接的实现混在一起，词法器的缺陷就可能把连接执行搞不稳；做向量化扫描的优化时，还得先懂解析器。
- **方案：** `DefaultSqlCompiler` 产出 `IPhysicalPlan`；`DefaultQueryExecutor` 去跑它。
- **走读：**
  1. 客户端把 SQL 字符串交给 `ISqlCompiler.Compile`。
  2. 编译器通过 `ICatalog` 绑定表，发出一份物理计划（例如 `VectorizedScanPhysicalPlan`）。
  3. 客户端调用 `IQueryExecutor.ExecuteAsync(plan, context)`。
  4. 执行器按计划类型做模式匹配，从目录取出 `IColumnarTableSource`，再交给专门的引擎。
  5. 引擎返回 `IQueryResult`——执行器不去排版 SQL，也不重新绑定。

**没有这一层会坏掉什么？** 改 SQL 的 `GROUP BY` 语法，就得去改连接执行的代码。给向量化扫描做基准测试时，测试里就得拼 SQL 字符串，而不能直接造计划。编译和执行分开之后，测试可以把手工拼好的 `IPhysicalPlan` 喂给执行器。

## 例子 3：Afire——编辑器面板

Afire 的编辑器把界面分成**面板**，每一块都实现 `IEditorPanel`。编辑器外壳（`EditorApplication`）负责停靠、布局和输入路由；面板负责各自领域的界面。

### `IEditorPanel`——停靠区域的契约

**它做什么：** 定义一块编辑器区域的生命周期和身份（Hierarchy、Inspector、Project Browser 等）。面板暴露一个根 `IUiElement`，响应挂上、卸下、逐帧回调，也可以释放自己的控件子树。

**它为什么存在：** 没有这个接口，`EditorApplication` 就会把层级树、属性网格和资源浏览器的逻辑全嵌进一个类——这就是上帝管线的 C++ 版本。

**它怎样贴合 SRP：** 每个面板实现拥有编辑器里的一件事。`HierarchyPanel` 管场景树视图；`InspectorPanel` 显示选中实体的属性；`ProjectBrowserPanel` 列出项目文件。

```cpp
class IEditorPanel {
public:
    virtual ~IEditorPanel() = default;
    virtual Utf8String GetPanelId() const = 0;
    virtual Utf8String GetDisplayName() const = 0;
    virtual Ui::IUiElement* GetRootElement() noexcept = 0;
    virtual void OnAttach(EditorContext& ctx) {}
    virtual void OnDetach() {}
    virtual void OnTick(const FrameTiming& timing, EditorContext& ctx) {}
};
```

**问题 → 方案 → 走读：**

- **问题：** 一个编辑器类同时揉进层级、检查器和项目浏览器，每个面板再长出功能（搜索、拖放、过滤）之后就没法维护。
- **方案：** 每个面板一个类，都实现 `IEditorPanel`；`EditorApplication` 负责登记和排布。
- **走读：**
  1. 编辑器启动时创建各个面板实例（`HierarchyPanel`、`InspectorPanel` 等）。
  2. `OnAttach` 收到 `EditorContext`——共享的编辑器状态（当前选择、活动场景），面板不必伸手去拿别人的控件。
  3. 每一帧，`OnTick` 更新这块面板自己的逻辑（例如场景变了就刷新层级）。
  4. `GetRootElement` 返回这块面板的控件子树，交给停靠外壳去做布局。
  5. 输入事件由外壳转发；面板只处理落在自己元素上的事件。

**没有这一层会坏掉什么？** 给检查器加撤销/重做，就可能弄坏层级里的选择。测层级过滤，就得把整个编辑器造出来。所有东西住在同一个翻译单元里时，按面板做热重载（只重编一块面板）就做不到。

## SRP 与文件、目录结构

SRP 常常和目录布局对得上：

```
MDWeb.Application/Pipeline/
  ReadContentStep.cs
  RenderMarkdownStep.cs
  ExportPdfStep.cs
```

目标不是一个类一个文件——目标是**一个类一个改变的理由**。如果几个很小的辅助类型和某个步骤共享同一条变化轴，把它们放在一起是正当的。

CubelythicDB 也是同样的镜像：

```
CubelythicDB.Sql/Compilation/     ← ISqlCompiler 的实现
CubelythicDB.Query/Execution/     ← IQueryExecutor 与各个引擎
CubelythicDB.Abstractions/        ← 两边共同依赖的接口
```

目录名本身就标出了职责边界。修连接性能的人知道待在 `CubelythicDB.Query/Execution/`，不必去碰 SQL 解析。

## 常见误解

| 误解 | 实际情况 |
|---------------|---------|
| “SRP 就是类必须写得很小” | 只要服务于一件收得拢的事，类可以很长（例如 `WeChatHtmlPostProcessor` 很长，但它只为微信的 HTML 规则而变） |
| “SRP 不许有多个公开方法” | 很多方法完全可以，只要它们都服务于同一个职责 |
| “SRP 只针对类” | 模块、命名空间、微服务同样适用 |
| “一直抽，抽到类只剩 10 行” | 抽过头只会增加来回跳转，改变之间的耦合并没有减少 |

## SRP 与其他原则

- **开闭原则（OCP）**：SRP 把扩展点变得显眼——小类用新类型来扩展，比在上帝类里堆条件分支容易
- **接口隔离原则（ISP）**：常常跟着 SRP 来——类只干一件事，它的接口自然就窄
- **依赖倒置原则（DIP）**：依赖单一的小类，更容易把依赖倒过来

## 评审检查清单

代码评审时问这几个问题：

- [ ] 我能不能用一句话讲清这个类的工作，而且这句话里没有“并且”？
- [ ] 两个不同的功能需求，会不会改到这个文件的不同部分？
- [ ] 类名和它主要的行为对得上吗？
- [ ] 我能不能在不模拟那些无关子系统的情况下，对这个类做单元测试？

## 练习

1. 打开 `MDWeb/src/MDWeb.Application/Pipeline/`，用一行字写下每个步骤的单一职责。
2. 在 CubelythicDB 里，从 `ISqlCompiler` 追一条 SQL 到 `IQueryExecutor`，标出编译在哪里结束、执行从哪里开始。
3. 在你自己的代码里找一个把 I/O 和业务逻辑混在一起的类。草拟一下你会怎样拆。

## 下一章

[开闭原则 →](03-open-closed-chi.md)
