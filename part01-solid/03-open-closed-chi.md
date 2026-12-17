---
title: 开闭原则
order: 3
---

# 开闭原则（OCP）

> *软件实体应当对扩展开放，对修改关闭。*

— Bertrand Meyer

开闭原则（OCP）的意思是：新行为靠**引入新类型**（或登记新的插件）加进来，而不是去**改已有的条件分支**。稳定的核心不动；扩展通过抽象接进来。

## 核心想法

下一个发布目标到来时——微信文章、只用于打印的 CSS、AMP HTML——你不该打开 `PostProcessHtmlStep` 再加一条 `if (mode == ...)`。你新写一个 `IHtmlPostProcessor` 实现，在依赖注入里登记它。

OCP 保护的是**已经能工作的代码，不让它因为回归被碰坏**。条件分支每改一次，所有分支都得重测。`switch` 里每多一个 `case`，就多一处等着发生的合并冲突。用新类型来扩展，改动就被隔开：已有的类原样编译；已有处理器的测试照样通过。

### 扩展与修改

| 做法 | 什么在变 | 风险 |
|----------|-------------|------|
| 修改 | 改已有方法，加一条分支 | 已有模式发生回归 |
| 扩展 | 加一个新类，在 DI 里登记 | 只有新代码需要测试 |

“关闭”并不是“永远不许改”。它的意思是：**稳定的那段算法**——步骤怎样挑出处理器、怎样调用它——不该因为多了一个变体就跟着改。

## 坏味道：不断长高的 switch

```csharp
// 反模式：每新增一种模式都要改这个方法
string PostProcess(string html, PublishMode mode) => mode switch
{
    PublishMode.Site => html,
    PublishMode.WeChat => WeChatSanitize(html),
    PublishMode.Print => InjectPrintCss(html),  // 新需求
    _ => html
};
```

每来一种新模式，已有模式都有回归的风险。每次改动，测试都得覆盖每一条分支。这个方法变成**功能坟场**——没人敢删掉死分支，因为“说不定还有人在用”。

**为什么这违反 OCP：** 后处理的*算法*（遍历页面、变换 HTML）是稳定的，但*变化轴*（发布模式）一直逼着你去改同一个方法。

## 重构：策略注册表

MDWeb 留了一个窄的扩展点。接口故意很小——一个属性和一个方法——新的发布配置只实现真正不同的那一部分。

### `IHtmlPostProcessor`——按发布配置做的变换

**它做什么：** 按某一种 `PublishMode` 变换已经渲染好的 HTML。每个实现用 `Mode` 属性声明自己处理哪一种模式，并实现 `Process(string html)`。

**它为什么存在：** 微信公众号的粘贴流程要求去掉脚本、样式只能内联，标签子集也有限制。普通的站点生成完全不需要这些。它们是同一份 HTML 产物上互相正交的变换。

**它怎样贴合 OCP：** 加上打印模式，就是实现一个 `IHtmlPostProcessor`，让 `Mode => PublishMode.Print`——不必去改 `PostProcessHtmlStep`。

**它解决的问题：** 把*何时*做后处理（管线步骤）和*怎样*做（按模式的策略）拆开。

```csharp
public interface IHtmlPostProcessor
{
    PublishMode Mode { get; }
    string Process(string html);
}
```

### 两个实现——站点与微信

**`PassThroughHtmlPostProcessor`**——**它做什么：** 原样返回 HTML。**它为什么存在：** 普通站点生成不需要后处理；这个明确的空操作让注册表完整，也便于测试。**它解决的问题：** 测试里可以注入一个真的处理器，而不必走微信那套 AngleSharp 解析。

**`WeChatHtmlPostProcessor`**——**它做什么：** 用 AngleSharp 解析 HTML，去掉不安全的标签（`script`、`iframe` 等），剥掉 `class` / `id` / `data-*` 属性，把 `WeChatStylePresets` 里的预设样式内联进去，把 Mermaid 块换成上传占位。**它为什么存在：** 微信的编辑器拒绝外部样式表和 JavaScript。**它解决的问题：** 作者照常写 Markdown；处理器把输出改成可以粘贴的形态。

### `PostProcessHtmlStep`——选择逻辑保持关闭

**它做什么：** 从主题清单读出 `PublishMode`，在注入的 `IEnumerable<IHtmlPostProcessor>` 里找到匹配的处理器，再应用到每一页的 `HtmlContent`。

**它为什么保持关闭：** 这一步的控制流——守卫检查、按模式查找、遍历页面——第三种模式到来时并不改变。变长的只是 DI 登记。

```csharp
// 摘自 PostProcessHtmlStep.cs，已简化
var mode = context.Configuration.ThemeManifest.PublishMode;
var processor = postProcessors.FirstOrDefault(p => p.Mode == mode);
if (processor is null || mode == PublishMode.Site)
    return Task.CompletedTask;

foreach (var page in context.AllPages)
    page.HtmlContent = processor.Process(page.HtmlContent);
```

**问题 → 方案 → 走读：**

- **问题：** 微信的 HTML 规则和普通站点输出差得很远；把 `if (mode == WeChat)` 写在里面，管线流程就和微信专用的 AngleSharp 逻辑耦在一起。
- **方案：** 抽出若干 `IHtmlPostProcessor` 实现；在 `MDWeb.Infrastructure/DependencyInjection.cs` 里把两个都登记上。
- **走读：**
  1. `RenderMarkdownStep` 在 `page.HtmlContent` 里产出标准 HTML。
  2. `PostProcessHtmlStep` 跑在渲染和链接改写之后。
  3. `SiteGenerationGuard.ShouldGenerateSite` 可能在只导出的运行里跳过后处理。
  4. 这一步按主题清单里的 `PublishMode` 解析出处理器。
  5. 对微信主题，`WeChatHtmlPostProcessor.Process` 逐页做清洗。
  6. 下游的 `GeneratePagesStep` 拿到的已经是适配过的 HTML。

**没有这一层会坏掉什么？** 每来一个新的发布目标，都要改 `PostProcessHtmlStep`。打印模式每改一次，微信的回归测试都得跑。这一步会把 AngleSharp、打印 CSS 和 AMP 逻辑堆进同一个文件——SRP 的违反叠在 OCP 的违反上面。

## 例子 2：Spark——组件快照处理器

Spark 把 ECS 组件序列化进场景文档。每种组件（Transform、Mesh、Rigidbody、SpriteAnimator 等）的捕获和还原逻辑都不一样。序列化方法里按组件类型写一个巨大的 switch，你再加一种组件，OCP 立刻破掉。

### `IComponentSnapshotHandler`——按组件的策略

**它做什么：** 从活的 `GameObject` 上捕获一种组件，写进 `ComponentRecord`，再还原回 `GameWorld`。处理器是无状态的策略对象。

**它为什么存在：** 组件的序列化规则差得很远——`TransformComponent` 存的是位置和旋转；`MeshComponent` 要通过 `SceneCaptureContext` 的回调去解析资源路径；动画组件则引用状态机。

**它怎样贴合 OCP：** `SceneSerializer` 把工作交给注册表；新组件加一个处理器文件，不必去改序列化器。

```cpp
class IComponentSnapshotHandler {
public:
    virtual ~IComponentSnapshotHandler() = default;
    virtual ComponentKind GetKind() const noexcept = 0;
    virtual const char* GetKindTag() const noexcept = 0;
    virtual bool TryCapture(const GameObject& owner, const SceneCaptureContext& ctx,
                            ComponentRecord& out) const = 0;
    virtual bool TryRestore(GameObject& owner, const ComponentRecord& record,
                            GameWorld& world, const SceneApplyContext& ctx) const = 0;
};
```

### 配套类型

**`ComponentRecord`**——场景文档里序列化后的组件载荷。

**`SceneCaptureContext`**——捕获期间可选的回调，用来解析资源路径（网格路径、纹理键、蒙皮模型路径）。

**`SceneApplyContext`**——还原期间的挂钩（资源根目录、经 `GameWorldAssetLoader` 的延迟加载、实体创建后的回调）。

**`ComponentSnapshotRegistry`**——把 `ComponentKind` 映射到处理器。处理器在静态初始化或启动时通过 `Register()` 登记。

**问题 → 方案 → 走读：**

- **问题：** `SceneSerializer` 里按组件类型写死的 switch 会无限变长；渲染、物理和瓦片地图的人全在改同一个文件。
- **方案：** 把处理器拆到 `ComponentSnapshotHandlersRendering.cpp`、`ComponentSnapshotHandlersExtended.cpp`、`ComponentSnapshotHandlersMore.cpp`。
- **走读：**
  1. 保存场景：序列化器遍历实体和组件。
  2. 对每个组件，按 `ComponentKind` 到注册表里查找。
  3. 处理器的 `TryCapture` 把字段写进 `ComponentRecord`。
  4. 加载场景：对每条记录，处理器的 `TryRestore` 把组件挂到 `GameObject` 上。
  5. 延迟还原（异步加载资源）走 `SceneApplyContext.onDeferredComponent`。

**没有这一层会坏掉什么？** 加上 `TilemapAutotileComponent`，就得去改一个五千行的序列化器。物理快照里的缺陷会弄坏渲染测试。互不相关领域的处理器逻辑交织在一起，代码评审做不下去。

## 例子 3：ImgKit——图像滤镜策略

ImgKit 通过一族策略来加滤镜（模糊、锐化、灰度、边缘增强等）。HTTP 处理器和 LightMediator 的命令处理器依赖的是工厂——从不直接依赖滤镜的名字。

### `IImageFilterStrategy` 与工厂

**它做什么：** 每个策略暴露一个 `Name`，以及一个 `Apply(PillowNet.Image, FilterStrategyOptions)` 方法。工厂在启动时，用所有已登记的策略建一个不区分大小写的字典。

**它为什么存在：** 滤镜算法的参数不同（半径、百分比、阈值），调用的 PillowNet API 也不同。处理器方法里按滤镜写分支，每加一种滤镜就会变长。

**它怎样贴合 OCP：** 新滤镜 = 一个新的密封策略类 + DI 登记。工厂字典通过注入 `IEnumerable<IImageFilterStrategy>` 自动变长。

```csharp
internal sealed class ImageFilterStrategyFactory : IImageFilterStrategyFactory
{
    private readonly IReadOnlyDictionary<string, IImageFilterStrategy> _strategies;

    public ImageFilterStrategyFactory(IEnumerable<IImageFilterStrategy> strategies) =>
        _strategies = strategies.ToDictionary(s => s.Name, StringComparer.OrdinalIgnoreCase);

    public IImageFilterStrategy GetStrategy(string filterName) =>
        _strategies.TryGetValue(filterName, out var strategy)
            ? strategy
            : throw new ArgumentException($"Unsupported filter '{filterName}'.", nameof(filterName));
}
```

ImgKit 对 **`IImageEnhancementStrategyFactory`**（亮度、对比度）和 **`IImageOpsStrategyFactory`**（缩放、裁剪、旋转）用了同一套做法——三条平行的扩展轴，每一条都符合 OCP。

**问题 → 方案 → 走读：**

- **问题：** `ApplyFilterHandler` 里按滤镜名写 switch，HTTP 层就和每一种 PillowNet 滤镜 API 耦在一起。
- **方案：** 处理器调用 `_filterFactory.GetStrategy(request.FilterName).Apply(image, options)`。
- **走读：**
  1. API 收到滤镜命令，带着滤镜名和选项。
  2. 处理器经 `ImageOperationValidator` 做校验，通过 `IPillowNetProcessingGate` 取得图像。
  3. 工厂按名字解析出策略。
  4. 策略做 PillowNet 变换，返回改过的图像。
  5. 处理器经 `ITempImageFileStore` 写出临时文件，返回结果 DTO。

**没有这一层会坏掉什么？** 加上 `GaussianBlurFilterStrategy`，就得改处理器，以及每一个模拟了这个处理器的测试。滤镜各自的校验会散落在同一个方法里。平行的策略族（增强对操作）会撞进同一个上帝 switch。

## 本书项目里的 OCP 手法

| 手法 | 项目 | 扩展怎样发生 |
|-----------|----------|---------------------|
| 接口 + DI | MDWeb、ImgKit、LightMediator | 新实现，用 `AddSingleton` 登记 |
| 注册表 | Spark 的快照处理器、碰撞体烘焙 | 静态初始化或启动时 `Register()` |
| 源生成器 | LightMapper | 新的 `[LightMapFrom]` 配对 → 生成映射器 + 一行 DI |
| 管线步骤列表 | MDWeb | 在有序登记里加一个新的 `IGenerationStep` |
| 中间件链 | LightMediator | 新的 `IRequestMiddleware<TRequest,TResponse>` |

### LightMapper——用代码生成落实 OCP

当你用 `[LightMapFrom]` 声明一对新的映射，源生成器会发出一个具体的映射器类，以及 `AddLightMapperMappers()` 里的一行登记。映射能力可以扩展，运行时的映射器基础设施不用改——OCP 在构建期就被守住了。

## OCP 与 YAGNI

YAGNI（You Aren't Gonna Need It，眼下用不上就先别做）提醒你别提前铺扩展点。OCP 不是“第一天就把每个扩展点都造出来”。它的意思是：**第二个**变体出现时，把 `if` / `else` 重构成抽象——而不是等到第十个变体逼你重写。

ImgKit 一开始只有几种滤镜；滤镜数量和测试面变大之后，策略工厂才出现。MDWeb 的 `IHtmlPostProcessor` 是微信模式成真之后才有的，不是项目开工那天就有。

**经验：** 只有一个实现，而且第二个变体还没被确认 = 写在原地就行。有了两个实现 = 把接口抽出来。

## OCP 走过头的时候

把只有一个实现的东西过度抽象，会得到：

- 永远只有一个实现者的接口
- 包了一层 `new ConcreteType()` 的工厂
- 为两个写死的选项准备的插件注册表

**经验：** 当你已经有**两个**真实变体，或者**已经确认**很快会有第三个，再引入这层抽象。

## 评审检查清单

- [ ] 我能不能只靠登记和接线、不去改已有的类，就加上一个新变体？
- [ ] 按类型或模式分支的条件，是不是集中在组合根？
- [ ] 我加上一个新变体之后，已有变体的测试是不是仍然通过？
- [ ] 扩展点的名字是不是按着**变化轴**起的（发布模式、滤镜名、组件种类）？

## 与模式的关系

OCP 是这些模式背后的原则：

- **策略**（Strategy，第 4 部分）——可以互换的算法
- **抽象工厂**（Abstract Factory，第 2 部分）——可以互换的产品族
- **责任链**（Chain of Responsibility，第 4 部分）——链上可以加入新的处理器

## 下一章

[里氏替换原则 →](04-liskov-substitution-chi.md)
