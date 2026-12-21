---
title: 模式组合导论
order: 1
---

# 模式组合导论

真实系统很少只靠一种模式过日子。生产代码会在 SOLID 的边界后面，把创建型、结构型和行为型模式**一层层叠起来**，而且这些模式会**彼此交谈**。建造者拼出配置对象，外观把它交给职责链；链上的步骤改写一棵组合树，再把渲染委托给包在适配器里的策略对象。

第五部分讲的就是这种协作。重点不是孤立地说“这个文件用了访问者”，而是访问者与组合怎样一起解决过滤编辑器，或者命令、中介者、模板方法与策略怎样在 ImgKit 里叠成一次 HTTP 请求。

## 为什么要有第五部分

第二到第四部分一次只教一种模式，每种都配一个最小例子。教学上必须如此：你得先见过 `Strategy`，才认得出 ImgKit 里面的三族策略。真实子系统会把模式组合起来，因为**真实的作用力是结伴而来的**：

- MDWeb 既要接受许多可选的 CLI 标志，又要按顺序跑完九个阶段，还要把文件系统当成导航，并按发布模式更换 Markdown 引擎。
- Afire 既要整套更换 UI 后端，又要序列化异构的 ECS 组件，还要驱动 AI，同时避免 `switch` 爆炸。
- SastrugiUI 既要编辑一棵嵌套的过滤树，又要导出 SQL，还要让 Avalonia 绑定保持有效。这是同一套稳定结构上的三族不同操作。

第五部分把这些子系统从头走到尾。每一章都顺着一个**用户看得见的功能**，穿过每一层模式，并说明抽掉某一层之后会坏在哪里。

## 组合的维度：模式如何串联

模式不是可以互相替换的瓷砖。它们在调用图里占据不同的**角色**：

```mermaid
flowchart TB
    subgraph creation [创建型：谁来构建对象？]
        BUILD[建造者组装 SiteConfiguration]
        FACT[抽象工厂创建控件族]
    end
    subgraph structure [结构型：复杂度如何成形？]
        FAC[外观藏起 SiteGenerator 的内部]
        COMP[组合表示文件夹树]
        BRIDGE[桥接把 UiSystem 与 IUiBackend 分开]
    end
    subgraph behavior [行为型：运行时发生什么？]
        CHAIN[职责链按序运行 IGenerationStep]
        STRAT[策略在 Markdig 与微信渲染器之间选择]
        CMD[命令封装 ResizeImageCommand]
        VIS[访问者把过滤树导出为 SQL]
    end
    creation --> structure
    structure --> behavior
```

**创建型**模式回答搭建问题：*怎样从十二个可选的 CLI 标志构造出合法的 `SiteConfiguration`，而不写一个十二参数的构造函数？* **结构型**模式回答形状问题：*其余代码怎样跟九个流水线阶段对话，却不必知道它们的名字？* **行为型**模式回答运行时问题：*这个主题该用哪个 Markdown 渲染器，链接改写又按什么顺序发生？*

箭头 `creation → structure → behavior` 是常见顺序：先建好配置，再经外观送进流水线，每一步各自应用策略。ImgKit 的顺序略有颠倒，HTTP 请求先到达，但应用核心内部仍然是同一套分层。

## 第五部分各章：讲系统，不列模式清单

| 章节 | 系统 | 主要模式 | 它们合在一起解决什么 |
|---------|--------|------------------|--------------------------|
| MDWeb 流水线 | 静态站点生成 | 建造者、外观、职责链、组合、策略、适配器 | 一条 CLI 命令变成已校验的配置，再变成有序生成、文件夹形态的导航，以及可替换的渲染器 |
| Afire 引擎 | 游戏与编辑器运行时 | 外观、桥接、抽象工厂、状态、备忘录、策略 | 游戏代码只看见 `IEngineContext`；编辑器可更换 UI 后端；场景保存与加载不必靠一块巨型序列化器 |
| ImgKit 技术栈 | 图像处理 API | 命令、中介者、职责链、模板方法、策略 | 控制器保持薄；横切日志统一；输入输出外壳相同；像素算法可以替换 |
| SastrugiUI 过滤编辑器 | 查询过滤界面 | 组合、访问者、命令、策略、观察者 | 同一棵树在界面里编辑、导出成 SQL、在表单里校验，不必把树遍历写好几遍 |
| CubelythicDB 引擎 | 列式查询执行 | 外观、单一职责拆分、类似策略的分发、原型、依赖倒置 | SQL 的编译与执行分开；通过 `IExecutionContext` 注入测试替身 |
| 如何选择模式 | 决策指南 | 贯穿全部项目的启发式 | 何时组合，何时该用 YAGNI 停手 |

每一章都包含四件事：

1. 一段**端到端的用户旅程**（作者运行 CLI，玩家保存场景，浏览器 POST 一张图，分析师执行 SQL）。
2. **类一级的说明**：为什么 `SiteBuilder.Build()` 要加载主题清单，为什么要有 `FilterNodeBase.Accept()`，为什么 `DefaultQueryExecutor` 要按计划类型做模式匹配。
3. **交互分析**：去掉外观会怎样影响职责链，访问者如何依赖组合上统一的 `Accept`。
4. **“如果去掉模式 X”** 的影响小节。

## 一个走通的例子：模式之间交接状态

看 MDWeb 的 `SiteContext`。它是穿过每个流水线步骤的共享可变状态：

```csharp
public sealed class SiteContext
{
    public required SiteConfiguration Configuration { get; init; }
    public ContentFolder Root { get; set; } = null!;
    public List<MarkdownPage> AllPages { get; } = [];
    public MarkdownPage? HomePage { get; set; }
    public string? PdfOutputPath { get; set; }
}
```

这个对象是模式之间的**粘合剂**：

| 步骤 | 模式角色 | 它在 `SiteContext` 上读什么、写什么 |
|------|--------------|---------------------------------------|
| `SiteBuilder.Build()` | 建造者 | 产出 `Configuration`（构建之后不可变） |
| `SiteGenerator.GenerateAsync()` | 外观 | 创建 `SiteContext`，调用流水线，读取 `AllPages.Count` 作为结果 |
| `ReadContentStep` | 职责链环节 + 组合 | 设置 `Root`（`ContentFolder` 树），填充 `AllPages`，选出 `HomePage` |
| `RenderMarkdownStep` | 职责链环节 + 策略 | 遍历 `AllPages`，对每一页调用 `IMarkdownRenderer.Render()` |
| `GeneratePagesStep` | 职责链环节 + 组合 + 策略 | 经 `NavigationBuilder.Build()` 走 `Root`，经 `ITemplateEngine` 渲染 |

没有任何一种模式独自拥有整条流程。**建造者**从不碰 Markdown。**组合**不知道 Markdig 的存在。**外观**也不实现链接改写。每种模式只承担一种作用力，`SiteContext` 是它们之间的共享契约。

## 设计启发式预览

下面这些启发式，在全部七个项目里反复出现。

### 1. 先从职责出发（单一职责）

给模式起名之前，先把职责列出来。MDWeb 的生成至少有九项不同职责：读取、规范化链接、渲染、改写、后处理、加载主题、生成页面、复制资源、导出 PDF。这份清单**本身**就是一条职责链，一项职责对应一个 `IGenerationStep`。CubelythicDB 把编译（`ISqlCompiler`）和执行（`IQueryExecutor`）拆开，理由相同。

### 2. 找出变化轴

行为可以独立变化的每一根轴，都是策略或抽象工厂的候选：

- **发布模式**（普通站点与微信文章）对应 MDWeb 里的 `IMarkdownRenderer` 与 `IHtmlPostProcessor` 策略。
- **UI 后端**（Afire 原生与 Dear ImGui）对应 Afire 里的 `IUiBackend` 桥接，以及 `IUiControlsFactory` 抽象工厂。
- **滤镜名称**（Blur 与 GaussianBlur）对应 ImgKit 里的 `IImageFilterStrategy` 与 `ImageFilterStrategyFactory`。

如果两根轴一起变（控件类型**以及**渲染风格），就考虑抽象工厂，而不是单独一个策略。

### 3. 认出树形结构

领域**本身**就是一棵树时，组合往往是第一个该上场的结构型模式：

- MDWeb：文件夹里有页面，也有子文件夹。
- SastrugiUI：AND/OR 分组里有条件，也有嵌套分组。
- Afire（以后）：场景图、UI 树。

树一旦稳定，**访问者**就能在不修改节点类的前提下增加操作，例如 SQL 导出、校验、JSON 导出。SastrugiUI 的 `IFilterNodeVisitor<T>` 就是这样做的。

### 4. 认出请求流

HTTP 端点、CLI 命令和界面按钮点击共享同一种形状：把请求封装起来，把它路由出去，需要时再用中间件包一层。ImgKit 里的 `ResizeImageCommand` → `IMediator.SendAsync` → `ElapsedRequestLoggingMiddleware` → `ResizeImageHandler` 就是这套典型堆叠。LightMediator 提供中介者、命令和职责链（中间件）这层基础设施；ImgKit 提供领域处理器。

### 5. 不要挂名：模式应当从作用力里长出来

CubelythicDB 的 `DefaultQueryExecutor` 对 `IPhysicalPlan` 的子类型做模式匹配，再委托给专门的引擎。这是类似策略的分发，但代码里并没有 `IExecutionStrategy` 接口。原因是目前只有大约七种计划类型，插件式算子系统还构不成一种作用力。那一章会说明这种务实选择何时站得住，何时该改成显式模式。

## 跨项目反复出现的主题

把七个代码库放在一起读，会看到几套反复出现的组合手法：

| 主题 | 出现在哪里 | 模式堆叠 |
|-------|------------------|---------------|
| 组合根与依赖注入 | `MDWeb.Cli/Program.cs`、`CubelythicDbEngine.CreateDefault()`、ImgKit 的 `Program.cs` | 外观 + 工厂方法（服务注册） |
| 共享上下文对象 | `SiteContext`、`IExecutionContext`、`AiBlackboard` | 依赖包（依赖倒置） |
| 策略注册表 | `ComponentSnapshotRegistry`、`ImageFilterStrategyFactory` | 策略 + 开闭原则 |
| 入口薄、流水线厚 | `SiteGenerator`、`ImagesController`、`FilterEditorViewModel` | 外观，或 MVVM 加委托出去的工作 |
| 代码生成充当适配器 | LightMapper 的 `ILightMapper<T,T>`、LightMediator 的处理器分发 | 生成的胶水代码取代手写样板 |

## 怎样阅读第五部分

每一章的节奏相同：

1. **用户旅程**：坐在键盘前的人经历了什么。
2. **架构图**：模式坐在调用图的什么位置。
3. **逐个模式**：作用力是什么，选了哪个类，它和邻居如何配合。
4. **影响分析**：“如果去掉 X……”
5. **教训**：可以带到别的项目里的启发式。

读完一章，打开对应的源码目录，自己把这段旅程走一遍。这本书有意绑在你可以在本地运行的代码上。

## 下一章

[MDWeb 流水线架构 →](02-mdweb-pipeline-chi.md)
