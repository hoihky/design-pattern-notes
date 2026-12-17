---
title: 装饰器
order: 5
---

# 装饰器（Decorator）

**意图：** 在运行时给对象附上额外职责。想扩展功能时，装饰器是比不断派生子类更灵活的一条路。

## 结构问题：为了功能把子类炸开

假设一个图像处理器可以按需记日志、做缓存、压缩、打水印。用子类会得到组合爆炸：

```
ImageProcessor
LoggingImageProcessor
CachingImageProcessor
LoggingCachingImageProcessor
LoggingCachingWatermarkImageProcessor
…
```

**装饰器**包住一个共享的**组件**接口：每个装饰器实现同一接口，持有一个内部组件，在委托之前或之后加上自己的行为。客户端在运行时叠出栈：

```
new LoggingDecorator(new CachingDecorator(new CoreProcessor()))
```

每一层看起来都像核心类型——调用方看不出外面套了几层。

```mermaid
classDiagram
    class 组件 {
        <<接口>>
        +操作()
    }
    class 具体组件
    class 装饰器 {
        -组件: 组件
        +操作()
    }
    class 具体装饰器A
    class 具体装饰器B
    组件 <|.. 具体组件
    组件 <|.. 装饰器
    装饰器 o-- 组件
    装饰器 <|-- 具体装饰器A
    装饰器 <|-- 具体装饰器B
```

## UML 角色——教科书式映射

| GoF 角色 | 职责 |
|----------|----------------|
| **组件（Component）** | 核心对象和包装器共用的接口 |
| **具体组件（ConcreteComponent）** | 基础行为 |
| **装饰器** | 实现组件接口；把调用转给所持有的组件 |
| **具体装饰器（ConcreteDecorator）** | 加上一项具体职责（日志、缓存） |
| **客户端（Client）** | 组装链条；只依赖组件接口 |

---

## 如实评估：语料里没有经典的可叠装饰器

搜过全部七个项目之后，**没有一个**实现教科书上的那种形态：多个类实现**同一个窄接口**，各自包住一个内部实例，并且能在运行时按任意顺序组合。

这种缺席**有信息量**，并不是失败。相近的目标是用别的结构达到的：

| 目标 | 实际用的模式 | 位置 | 为什么替代方案赢了 |
|------|---------------------|-------|---------------------|
| 横切请求行为 | 职责链（Chain of Responsibility）/ 中间件 | LightMediator 的 `IRequestMiddleware` | 有序流水线，共享 `RequestHandlerDelegate`；并不是每一层都共用同一个 `Handle()` 签名 |
| 按发布目标变换 HTML | 策略（Strategy）（单一处理器） | MDWeb 的 `IHtmlPostProcessor` | 模式**互斥**（站点或微信），不是叠上去 |
| 流水线编排 | 具名步骤 | MDWeb 的 `PostProcessHtmlStep` | 步骤共享的是 `SiteContext`，不是同一个 `Render()` 接口 |
| HTTP 图像操作 | 命令（Command）+ 处理器 | ImgKit 的 `ImageHandlers` | API 边界与操作一一对应，不是装饰器栈 |

理解装饰器仍然重要：当你**确实**需要在一个接口上任意叠运行时功能时，要认得出来——不需要时，就有意识地选更简单的模式。

---

## 最接近的情形：MDWeb 的 HTML 后处理

### 现有的东西

Markdown 渲染成 HTML 之后，发布配置可能会变换输出。`IHtmlPostProcessor` 定义如下：

```csharp
public interface IHtmlPostProcessor
{
    PublishMode Mode { get; }
    string Process(string html);
}
```

实现：

| 类 | 角色 | 它做什么 |
|-------|------|--------------|
| **`PassThroughHtmlPostProcessor`** | 空操作策略 | 对 `PublishMode.Site` 原样返回 HTML |
| **`WeChatHtmlPostProcessor`** | 微信策略 | 用 AngleSharp 解析 HTML；去掉脚本和 class；把预设样式内联进去；用占位符替换 Mermaid 块 |

`PostProcessHtmlStep` 按配置的模式选出**一个**处理器：

```csharp
var processor = postProcessors.FirstOrDefault(p => p.Mode == mode);
foreach (var page in context.AllPages)
    page.HtmlContent = processor.Process(page.HtmlContent);
```

### 为什么这是策略，而不是装饰器

- 一次生成只激活**一个处理器**——你不会去叠 `SanitizeDecorator(WatermarkDecorator(html))`。
- 处理器在依赖注入里注册成一个**集合**；挑选依据是 `PublishMode`，不是嵌套。
- 这个接口绑在发布配置上，不是一个可复用的“HTML 流”抽象。

### 若是装饰器会是什么样（假设）

假如微信导出需要把若干变换**按顺序可组合地**作用到标准站点 HTML 上：

```csharp
IHtmlPostProcessor pipeline = new InlineStylesDecorator(
    new StripScriptsDecorator(
        new MermaidPlaceholderDecorator(coreProcessor)));
html = pipeline.Process(html);
```

每个装饰器实现 `Process(string)` 时，先调用 `_inner.Process(html)`，再改结果。MDWeb 不需要这样——微信模式是**一次完整、自成一体的变换**（`WeChatHtmlPostProcessor` 有 180 多行 DOM 工作）。一个类比五个薄装饰器更容易测试，也更好推理。

**教学要点：** 功能彼此**独立**、又能**组合**时（日志 ∧ 缓存 ∧ 加密），装饰器最合适。变换构成一份**连贯的配置**时，策略或单个服务类更清楚。

---

## 中间件是装饰器的近亲

LightMediator 通过包装委托来搭建请求流水线：

```csharp
RequestHandlerDelegate<TResponse> next = ct => handler.HandleAsync(request, ct);
for (var i = middlewares.Length - 1; i >= 0; i--)
{
    var middleware = middlewares[i];
    var inner = next;
    next = ct => middleware.HandleAsync(request, inner, ct);
}
```

### 像装饰器的行为

每个中间件都**包住**下一个委托——外层代码在内层代码之前和之后运行。概念上是：

```
LoggingMiddleware → AuthMiddleware → ValidationMiddleware → Handler
```

### 为什么 GoF 把它标成职责链（第 4 部分）

- 中间件类型实现的是 `IRequestMiddleware`，不是共享的 `IRequestHandler` 组件接口。
- 被包住的是一个**委托**，并不是和核心处理器同一个接口。
- 顺序明确写在数组里；装饰器通常在构造时嵌套。

**心智模型：** 中间件是**流水线上的装饰器语义**，结构上则是 ASP.NET 风格组合所用的**职责链**。对横切关注点来说，两者都好过派生子类。

---

## ImgKit — 显式处理器，而不是装饰器链

ImgKit 通过命令处理器处理图像（`ImageHandlers`、`ImageProcessingHandlerBase`）。可选步骤（缩放、滤镜、格式转换）是**离散的 API 操作**，不是包在共享的 `IImageProcessor.Process(Image)` 外面的包装器。

假如每次上传都要在运行时任意组合“去掉 EXIF + 水印 + 滤镜”，那么在 `IImageProcessor` 上做一条装饰器链就合适。当前的 HTTP API 设计偏向**显式的端点和命令**——OpenAPI 文档更清楚，按操作做授权也更简单。

---

## 在实际代码里认出装饰器

留心这些迹象：

- 包装者和被包装者是同一个接口。
- 构造函数接收 `IComponent inner`（或类似参数）。
- `operation()` 调用 `_inner.operation()`，并加上额外工作。
- 客户端代码（或依赖注入）负责组装链条。

现代 .NET 有时用 **`DispatchProxy`** 或源生成器做拦截——意图是装饰器，却不必手写包装类。

## 何时选择装饰器

在这些情况下选择装饰器：

- 多项**彼此独立**的增强要任意组合。
- 增强在**运行时**挂上（按请求、按租户配置）。
- **同一个接口**必须贯穿整条栈（对调用方透明）。

在这些情况下选择**策略**：

- 同一时刻恰好有**一个**算法在起作用（发布模式、排序方式、渲染器选择）。

在这些情况下选择**流水线步骤**：

- 各阶段共享丰富的上下文（`SiteContext`、`IServiceProvider`）。
- 各阶段的**方法签名或职责不同**（读磁盘 → 渲染 → 写出）。

在这些情况下选择**中间件**：

- 横切关注点用委托链包住**请求处理**。

## 有意识地实现装饰器

若你要在自己的代码里加装饰器栈：

1. 让**组件接口保持很小**——一两个方法。
2. 让装饰器成为**纯粹的包装**——不要藏着单例。
3. 写明**顺序是否敏感**（先加密再压缩，还是先压缩再加密）。
4. 优先用依赖注入的工厂方法，按配置组装链条。

这套语料选了更简单的模式，是因为这些领域很少需要任意叠功能——这是值得和学习教科书模式放在一起研究的工程结果。

## 下一章

[外观（Facade） →](06-facade-chi.md)
