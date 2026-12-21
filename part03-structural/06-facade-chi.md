---
title: 外观
order: 6
---

# 外观（Facade）

**意图：** 给子系统里的那一组接口配一个统一的、更高层的入口。外观不定义新功能——它把访问变简单。

## 结构问题：子系统太复杂

子系统会长出许多活动部件：

- 目录、缓冲池、SQL 编译器、查询执行器、溢写器（数据库）。
- 九个有序的流水线步骤、输出清理、计时、错误汇总（静态站点生成器）。
- 窗口、输入、音频、场景、ImGui 层（游戏引擎）。

客户端如果直接伸进每一个类：

- 必须学会正确的**调用顺序**（先编译再执行；先清理输出再写入）。
- 内部接线一变就会坏。
- 在命令行、测试和示例里把启动代码复制多份。

**外观**提供一个**入口**，向内委托。它不取代子系统里的类——它在一个稳定的表面后面**协调**它们。

```mermaid
flowchart LR
    CLIENT[命令行 / 游戏 / 应用] --> FACADE[外观]
    FACADE --> S1[子系统 A]
    FACADE --> S2[子系统 B]
    FACADE --> S3[子系统 C]
```

## UML 角色 → 项目映射

| GoF 角色 | 职责 | 例子 |
|----------|----------------|----------|
| **外观** | 简单 API；委托给子系统 | `SiteGenerator`、`CubelythicDbEngine`、`IEngineContext` |
| **子系统类** | 做真正的工作 | 流水线步骤、编译器、执行器、引擎内部 |
| **客户端（Client）** | 只用外观 | MDWeb 命令行、CubelythicDB 示例、Afire 游戏的 `OnAttach` |

外观**必须委托**。如果它自己重新实现解析、编译或渲染逻辑，它就变成**上帝对象**，也违背单一职责原则（SRP）。

---

## 例子 1：MDWeb — SiteGenerator（很充分）

### 问题

生成一个静态站点涉及：

1. 设置输出目录，并按需要清理。
2. 根据配置构建 `SiteContext`。
3. 执行 `SiteGenerationPipeline`（读内容 → 渲染 Markdown → 套模板 → 后处理 → 写文件 → 可选 PDF）。
4. 汇总耗时、页面数和错误。

命令行、监视服务和集成测试应当调用**一个方法**，而不是自己构造步骤并排好顺序。

### 类的角色

| 类 | 模式角色 | 它包装 / 使用什么 | 为什么 |
|-------|--------------|----------------------|-----|
| **`SiteGenerator`** | 外观 | `SiteGenerationPipeline`、`IOutputWriter`、`ILogger` | 文档写着：外观，负责协调完整的站点生成过程。实现 `ISiteGenerator`。 |
| **`SiteGenerationPipeline`** | 子系统 | 有序的 `IGenerationStep` 列表 | 知道步骤顺序；不暴露给命令行。 |
| **`IOutputWriter`** | 子系统 | 目录的清理/创建、文件写入 | 外观在流水线运行前设置输出路径。 |
| **`SiteContext`** | 共享的状态袋 | 页面、配置、PDF 路径 | 在流水线步骤之间传递——外观创建它，流水线修改它。 |
| **`Program` / 测试** | 客户端 | `await generator.GenerateAsync(config)` | 单一的调用表面。 |

```csharp
public sealed class SiteGenerator(
    SiteGenerationPipeline pipeline,
    IOutputWriter outputWriter,
    ILogger<SiteGenerator> logger) : ISiteGenerator
{
    public async Task<GenerationResult> GenerateAsync(
        SiteConfiguration configuration, CancellationToken cancellationToken = default)
    {
        outputWriter.SetOutputDirectory(configuration.OutputDirectory);
        // clean or create output directory based on PDF/site flags
        var context = new SiteContext { Configuration = configuration };
        await pipeline.ExecuteAsync(context, cancellationToken);
        return GenerationResult.Ok(...);
    }
}
```

### 逐步：命令行生成站点

1. 命令行把参数解析成 `SiteConfiguration`（内容根目录、输出目录、主题、发布模式）。
2. 依赖注入解析 `ISiteGenerator` → 具体的 `SiteGenerator`，流水线和写入器已经注入。
3. 命令行调用 `GenerateAsync(config, cancellationToken)`。
4. 外观配置输出写入器；请求完整站点生成时清理目录。
5. 外观创建空的 `SiteContext`，交给 `pipeline.ExecuteAsync`。
6. 流水线运行各步骤（读文件系统 → 构建 `ContentFolder` 树 → 渲染每个 `MarkdownPage` → 排版 → 后处理 → 写出 HTML）。
7. 外观记录页面数和耗时，返回带成功/失败和路径的 `GenerationResult`。
8. 命令行打印结果——从未按名字引用 `RenderMarkdownStep` 或 `PostProcessHtmlStep`。

### 外观与流水线

**流水线**是子系统内部。**外观**是产品 API。测试可以模拟 `ISiteGenerator`；集成测试打到真实外观上，以便把整个子系统跑一遍。

---

## 例子 2：Afire — IEngineContext

### 问题

游戏和演示需要窗口尺寸、输入、场景访问、音频，以及可选的 ImGui——却不必包含半个 `Engine.hpp`，也不必链接每一个子系统头文件。

### 类的角色

| 类 | 模式角色 | 它暴露什么 | 为什么 |
|-------|--------------|-----------------|-----|
| **`IEngineContext`** | 外观接口 | `GetWindow`、`GetInput`、`GetFramebufferSize`、`TryGetScene`、`TryGetSoundEngine`、`TryGetImGuiLayer`、场景渲染参数 | 文档写着：传给游戏代码的外观——稳定的表面，藏起 Engine 的内部。 |
| **`EngineContext`** | 具体外观 | 持有指向运行中 `Engine` 子系统的引用 | 实现 `IEngineContext`；按游戏实例构造。 |
| **`Game::OnAttach(IEngineContext&)`** | 客户端入口 | 收到的是外观，不是 `Engine*` | 游戏代码使用窄的表面。 |
| **`Engine` 内部** | 子系统 | 渲染、音频、场景图、UI | 藏在上下文方法后面。 |

```cpp
class IEngineContext {
public:
    virtual Window& GetWindow() = 0;
    virtual IInput& GetInput() = 0;
    virtual void GetFramebufferSize(int& outWidth, int& outHeight) const = 0;
    virtual SoundEngine* TryGetSoundEngine() noexcept = 0;
    virtual Scene* TryGetScene() noexcept = 0;
    virtual IImGuiLayer* TryGetImGuiLayer() noexcept = 0;
};
```

### 逐步：游戏启动

1. 引擎创建 `EngineContext`，包住正在运行的引擎子系统。
2. 引擎调用 `game->OnAttach(context)`。
3. 游戏保存 `context` 引用，或取出 `GetWindow()` 用来设标题和尺寸。
4. 每一帧：`OnUpdate(timing, context)` 经 `context.GetInput()` 读取输入。
5. `OnRender(frame, context)` 可以调用 `TryGetScene()`——没有绑定场景的游戏得到空指针。
6. 游戏从不直接分配 `SoundEngine`；需要音频时使用 `TryGetSoundEngine()`。

`TryGet*` 方法在不抛异常的前提下暴露可选子系统——外观简化的是**能力探测**，不只是把名字藏起来。

### Afire 的其他外观

| 外观 | 藏起的子系统 |
|--------|------------------|
| **`SoundEngine`** | 设备初始化、混音、片段播放 |
| **`PhysicsSubsystem`** | 二维/三维世界、射线检测 |
| **`UiSystem`** | 当前的 `IUiBackend`、绘制/输入路由 |
| **`SceneSerializer`** | ECS 捕捉、组件注册表、文件格式——一个类负责“把场景存进文件” |

`SceneSerializer::Capture` 遍历 `GameWorld` 的实体，用 `ComponentSnapshotRegistry` 做按组件的序列化，产出 `SceneDocument`。客户端调用 `WriteToFile`——不必自己按组件种类迭代。

---

## 例子 3：CubelythicDB — CubelythicDbEngine

### 问题

组装嵌入式分析引擎需要：

- `ICatalog`，存放表元数据
- `IBufferPool` / `IAlignedBufferPool`，提供向量化内存
- `ISqlCompiler` 和 `ILinqCompiler`，把查询文本变成计划
- `IQueryExecutor`，把计划变成结果
- 可选的 `ISpillWriter`、`CubelythicDbFileDatabase`，用于持久化

示例程序和测试不该把这套接线复制一遍。

### 类的角色

| 类 | 角色 | 包含 / 暴露 |
|-------|------|-------------------|
| **`CubelythicDbEngine`** | 外观 + 组合根 | 属性：`Catalog`、`BufferPool`、`Executor`、`SqlCompiler`、`LinqCompiler`、`SpillWriter`、`FileDatabase` |
| **`CreateDefault()`** | 外观上的工厂 | 接上 `InMemoryCatalog`、`HybridBufferPool`、`DefaultQueryExecutor`、编译器 |
| **`OpenPersistent(path)`** | 外观上的工厂 | 打开基于文件的 catalog，执行器和编译器的接线相同 |
| **`ExecuteSqlAsync`** | 便捷委托 | `CreateSession` → 编译 → 执行——对简单调用方藏起会话对象的生命周期 |
| **分析演示 / 测试** | 客户端 | `CubelythicDbEngine.CreateDefault()`，然后 `ExecuteSqlAsync("SELECT ...")` |

```csharp
public sealed class CubelythicDbEngine
{
    public ICatalog Catalog { get; }
    public IQueryExecutor Executor { get; }
    public ISqlCompiler SqlCompiler { get; }
    // ...

    public static CubelythicDbEngine CreateDefault() => CreateDefault(new InMemoryCatalog());

    public async ValueTask<IQueryResult> ExecuteSqlAsync(string sql, CancellationToken ct = default)
    {
        var ctx = CreateSession(ct);
        var plan = await SqlCompiler.CompileAsync(sql, Catalog, ct);
        return await Executor.ExecuteAsync(plan, ctx);
    }
}
```

### 逐步：跑一条 SQL

1. 客户端调用 `CubelythicDbEngine.CreateDefault()` 或 `OpenPersistent("./data")`。
2. 外观构造函数保存共享的协作者（一个缓冲池、一个执行器）。
3. 客户端可以选用 `engine.Catalog`，经公开的目录 API 建表。
4. 客户端调用 `await engine.ExecuteSqlAsync("SELECT * FROM t")`。
5. 外观创建 `CubelythicDbExecutionContext`（会话），带上目录、池和溢写器。
6. 外观把编译委托给 `SqlCompiler`，把执行委托给 `Executor`。
7. 客户端读取 `IQueryResult`——从未直接实例化 `DefaultSqlCompiler`。

进阶测试仍可分别访问 `SqlCompiler` 和 `Executor` 做单元隔离——外观并不**禁止**深入访问，它只是把简单路径当成**默认**。

---

## 例子 4：LightMapper — Maps 外观

生成的 `LightMapper.Generated.Maps` 暴露：

```csharp
public static TDestination Map<TSource, TDestination>(TSource source);
public static void MapTo<TSource, TDestination>(TSource source, TDestination destination);
```

外观后面是分派表、生成的映射器单例、反射元数据。应用代码用静态方法映射 DTO——子系统的复杂度留在生成的程序集里。

---

## 例子 5：ImgKit — IProcessingStudioService

图像实验的 Web UI 通过一个服务编排上传、操作选择和 API 调用——对 Razor 组件藏起 HTTP 客户端的构造、路由 URL，以及命令载荷的形状。

---

## 外观、中介者、适配器（Adapter）

| | 外观 | 中介者（Mediator） | 适配器（Adapter） |
|---|--------|----------|---------|
| **目标** | 为**客户端**简化子系统 | 转发**同事**之间的消息 | 转换**一个**接口 |
| **方向** | 客户端 → 子系统（主要如此） | 同事 ↔ 中介者 ↔ 同事 | 客户端 → 目标 ← 被适配者 |
| **例子** | `SiteGenerator` | `LightMediator.Mediator` | `MarkdigMarkdownRenderer` |

## 外观与上帝对象——危险信号

| 健康的外观 | 上帝对象 |
|----------------|------------|
| 方法是一行，或只做薄的编排 | 方法里装着业务算法 |
| 子系统类仍可单独测试 | 全部逻辑都迁进外观 |
| 新功能是加子系统类，再加一次外观调用 | 每个功能都去改同一个 2000 行的类 |

如果 `SiteGenerator` 开始在内部解析 Markdown，就把这部分抽回流水线步骤。

---

## 何时引入外观

- 命令行、公开 SDK 或示例代码必须启动一个复杂子系统。
- 你希望能重排内部步骤，又不破坏调用方。
- 多种入口风格（SQL 字符串、LINQ、物理计划）共享同一个引擎实例。

把外观注册进依赖注入，作为**默认的、面向客户端的类型**；子系统接口保持公开，以便进阶扩展和测试。

## 下一章

[享元（Flyweight） →](07-flyweight-chi.md)
