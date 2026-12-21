---
title: 生成器（Builder）
order: 5
---

# 生成器（Builder）

**意图：** 把复杂对象的组装过程从它最终呈现的形态里拆开，于是同一套组装步骤可以交出不同的成品。

生成器解决的是**分步组装**。有些对象可选部件很多，校验规则要等全貌齐了才说得通，默认值又随调用点而变。一个十四个参数的构造函数——或者一串层层重载的构造函数——会把配置错误散落到各个调用方，运行时才爆出来。生成器把累积收进一个对象，并在 `Build()` 处露出唯一的校验关口。

## 结构

```mermaid
classDiagram
    class Director {
        +construct()
    }
    class Builder {
        +buildPartA()
        +buildPartB()
        +getResult()
    }
    class ConcreteBuilder {
        +buildPartA()
        +buildPartB()
        +getResult()
    }
    Director --> Builder
    Builder <|.. ConcreteBuilder
```

### GoF 参与者

| 角色 | 职责 |
|------|----------------|
| **生成器（Builder）** | 抽象的步骤接口（`WithSource`、`WithTheme` 等） |
| **具体生成器（ConcreteBuilder）** | 实现各步骤；持有可变的累积状态 |
| **产品（Product）** | 不可变（或实际上不可变）的结果（`SiteConfiguration`） |
| **指挥者（Director）** | 可选——写死一套固定的构建顺序；现代代码里常常省掉 |

现代用法常常**省掉指挥者**——客户端自己链式调用，最后执行 `Build()`。MDWeb 的 CLI *就是*指挥者：它知道各个 `With*` 的调用顺序。

---

## 示例 1：MDWeb — SiteBuilder（典型）

### 问题

生成一个文档站点，要绑上源目录、输出路径、主题目录、标题、描述、可选的 PDF 导出、页脚 HTML（内联或来自文件），以及一个修链接开关。这些值来自命令行标志，每次调用的组合都不一样。塞进同一个构造函数，就会出现**构造函数层层重载（telescoping）**：

```csharp
// anti-pattern — which null means "default" vs "absent"?
new SiteConfiguration(source, output, theme, title, desc, pdf: null, fixLinks: true, footer: null, ...);
```

更麻烦的是，有些字段要跨字段校验：主题目录必须存在，并且能加载清单；页脚可以来自 HTML 字符串，*也可以*来自文件路径。这套逻辑不该住在每一个调用方里。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`SiteBuilder`** | 具体生成器 | 累积可选项；校验；产出 `SiteConfiguration` |
| **`ISiteBuilder`** | 生成器接口 | 链式调用的返回类型 |
| **`SiteConfiguration`** | 产品 | 不可变快照，交给 `SiteGenerator` 消费 |
| **`IThemeManifestLoader`** | 协作者 | 在 `Build()` 期间加载主题清单——注入的依赖 |
| **`SiteFooterResolver`** | 协作者 | 在构建时从 HTML 和 / 或文件路径解析页脚 |
| **`PdfExportOptions`** | 值对象 | 嵌套的产品片段（是否启用、是否仅 PDF、输出路径） |

**关系：** 每次 CLI 调用新建一个 `SiteBuilder`。它**不**生成站点——它只产出配置。`SiteGenerator` 依赖 `SiteConfiguration`，从不依赖 `SiteBuilder`。

### 对象创建流程

1. CLI 解析参数：`source`、`output`、`theme`、`title` 等
2. CLI 构造 `new SiteBuilder(themeManifestLoader)`
3. 链式调用：
   ```csharp
   var config = new SiteBuilder(themeManifestLoader)
       .WithSource(source)
       .WithOutput(output)
       .WithTheme(theme)
       .WithTitle(title)
       .WithDescription(description)
       .WithPdfExport(pdfPath, pdfOnly: false)
       .Build();
   ```
4. 每个 `With*` 给一个私有字段赋值，并返回 `this`（类型为 `ISiteBuilder`）
5. `Build()` 执行校验：
   - `source`、`output` 或 `theme` 为空白则抛出
   - 经 `Path.GetFullPath` 规范化路径
   - 调用 `themeManifestLoader.Load(themeDirectory)`——I/O 发生在这里，不在 `WithTheme` 里
   - 调用 `SiteFooterResolver.Resolve(_footerHtml, _footerFilePath)`
6. 返回 `new SiteConfiguration { ... }`，字段都已填好
7. `SiteGenerator` 收到 `config` 并跑管线——生成器随即丢弃

```csharp
/// <summary>
/// Builder pattern: fluent API for configuring site generation.
/// </summary>
public sealed class SiteBuilder(IThemeManifestLoader themeManifestLoader) : ISiteBuilder
{
    private string _sourceDirectory = string.Empty;
    private string _outputDirectory = string.Empty;
    // ... defaults for title, description, pdf, footer

    public ISiteBuilder WithSource(string sourceDirectory) { ... return this; }
    public ISiteBuilder WithOutput(string outputDirectory) { ... return this; }
    public ISiteBuilder WithTheme(string themeDirectory) { ... return this; }
    // ... other With* methods

    public SiteConfiguration Build()
    {
        if (string.IsNullOrWhiteSpace(_sourceDirectory))
            throw new InvalidOperationException("Source directory is required.");
        // validate output, theme...
        var themeManifest = themeManifestLoader.Load(themeDirectory);
        return new SiteConfiguration { /* immutable result */ };
    }
}
```

### 参与者对应

| GoF | MDWeb |
|-----|-------|
| 生成器 | `ISiteBuilder` / `SiteBuilder` |
| 产品 | `SiteConfiguration` |
| 指挥者 | MDWeb 的 CLI（`Program.cs`）——编排调用顺序 |
| 协作者 | `IThemeManifestLoader`、`SiteFooterResolver` |

### 在真实项目里会看到

- CLI 和配置对象（`HostBuilder`、`DbContextOptionsBuilder`、`UriBuilder`）
- HTTP 请求构建、查询构建、测试数据构建
- 任何“必填字段 + 大量可选项 + 最后再校验”的场合

### 常见错误

- **`Build()` 不做校验**——半成品配置漏进生产环境
- **同一个生成器跨线程复用**——生成器是可变的；每次操作新建一个
- **生成器还顺手把管线跑完**——违反单一职责；MDWeb 正确地停在 `SiteConfiguration`

---

## 生成器与层层重载的构造函数

| 做法 | 问题 |
|----------|---------|
| 许多构造函数 | 组合爆炸；默认值说不清 |
| 可空的可选参数 | `null` 的含义含糊 |
| 属性袋，稍后再校验 | 不完整的非法状态会在实际运行里存在 |
| **生成器** | 只有合法产品能离开 `Build()`；调用点读起来是链式的 |

参数变多、各调用点的默认值又不一样时，生成器才划算。它真正出色的地方，是**校验必须把多个字段放在一起看**（页脚解析、加载主题清单）。

---

## 示例 2：ImgKit — 请求生成器

### 问题

ImgKit 的 Web API 接受 multipart 表单请求。每种图像操作（缩放、裁剪、滤镜等）要追加的表单字段和元数据都不一样。一个带大量 switch 的巨型方法，会把 HTTP 格式和每种操作的参数形状耦在一起。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`ImageOperationRequestBuilderBase`** | 抽象生成器 | 定义 `Descriptor` 和 `AppendParameters` 契约 |
| **`ResizeRequestBuilder`、`CropRequestBuilder` 等** | 具体生成器 | 每种操作一个生成器 |
| **`IImageOperationRequestBuilder`** | 生成器接口 | 多态的追加钩子 |
| **`ImageOperationDescriptor`** | 元数据 | 操作名、路由、校验规则 |
| **`MultipartFormDataContent`** | 组装目标 | 正在构造的 HTTP 正文 |
| **处理工作室服务** | 客户端 / 指挥者 | 按用户的操作选中对应的生成器 |

### 对象创建流程

1. 用户在 UI 里选择“应用滤镜”
2. 服务从 DI 解析出 `ApplyFilterRequestBuilder`
3. 服务创建 `MultipartFormDataContent`
4. 调用 `builder.AppendParameters(content, request)`——生成器加入滤镜名、半径、图像字节
5. HTTP 客户端把组装好的内容发出去
6. 换一种操作 → 换一个生成器类；组装协议相同

```csharp
public abstract class ImageOperationRequestBuilderBase : IImageOperationRequestBuilder
{
    public abstract ImageOperationDescriptor Descriptor { get; }
    public abstract void AppendParameters(MultipartFormDataContent content, ImageOperationRequest request);
}
```

### 参与者对应

| GoF | ImgKit |
|-----|--------|
| 生成器 | `IImageOperationRequestBuilder` 这一层继承 |
| 产品 | 完成的 `MultipartFormDataContent`（HTTP 载荷） |
| 指挥者 | 处理工作室服务 |

**变体：** 形状像生成器，但是**每种操作一个生成器**，而不是一个巨型生成器包办全部操作。这仍然成立——每个生成器经 `AppendParameters` 一步步组装出一种表示（multipart 正文）。

### 在真实项目里会看到

- 序列化生成器（JSON、protobuf）
- 带方言子类的 SQL 查询生成器
- 用链式设置准备测试对象的对象母版（Object Mother）

### 常见错误

- 追加参数时去改全局状态
- 工厂或注册表里漏了某种操作——用户选到不支持的操作时，运行期才失败

---

## 这套示例里哪些不是生成器

并非每个链式 API 都是生成器。要找的是**复杂产品的组装，加上 `Build()` 处的校验关口**。

| 名字 | 实际模式 | 为什么不是生成器 |
|------|----------------|----------------------|
| CubelythicDB 的 `CompositeJoinKeyFactory` | 静态构造辅助 | 一次做成一个值；没有链式累积，也没有 `Build()` 关口 |
| MDWeb 的 `NavigationBuilder` | 树遍历 / 数据组装 | 走过内容图；并不经步骤产出一个不可变配置对象 |
| Markdig 的 `MarkdownPipelineBuilder` | 第三方链式 API | 外部库；形状相似，但不是 MDWeb 自己领域里的生成器 |

把这些都叫成“生成器”，模式的名字就被稀释了，真实意图（抽取键、导航图、Markdig 配置）也被盖住。

---

## 生成器与不可变性

生成器持有**可变**的累积（`_sourceDirectory`、`_pdfExport` 等）。`Build()` 之后的产品应当**不可变**（或按不可变来对待）：

- `SiteConfiguration` 是一份类似 record 的快照——渲染进行到一半时，`SiteGenerator` 不得再改它
- 在线程之间共享生成器不安全；共享 `SiteConfiguration` 是安全的

这样分开之后，配置可以沿着管线传递，每一层都不必再做防御性拷贝。

## 线程安全

生成器通常**不是**线程安全的——每个配置线程一份生成器。`SiteBuilder` 按 CLI 调用创建。ImgKit 的请求生成器在 ASP.NET Core 里按 HTTP 请求划定作用域。

若需要并发配置，要么给生成器加同步，要么每个线程自己一份生成器，最后再合并进一份共享的不可变产品。

## 生成器与抽象工厂

| 生成器 | 抽象工厂 |
|---------|------------------|
| 一个复杂产品 | 多个相关产品 |
| 步骤是同一对象的可选部件 | 每个 `Create*` 是一个完成的控件 |
| 校验发生在 `Build()` | 每个工厂方法交出的产品各自有效 |
| MDWeb 的 `SiteBuilder` | Afire 的 `IUiControlsFactory` |

## 在真实项目里会看到（小结）

- 带必填和可选字段的 CLI / 配置
- 按操作类型组装 HTTP / multipart
- 带合理默认值的测试数据生成器
- `StringBuilder`、`UriBuilder`、EF 的 `ModelBuilder`——库里自带的例子

## 常见错误（小结）

| 错误 | 改法 |
|---------|-----|
| 没有 `Build()`——可变产品逃了出去 | 始终过渡到不可变产品 |
| 每个 `With*` 都做 I/O | 把 I/O 推迟到 `Build()`（MDWeb 在最后只加载一次主题清单） |
| `With*` 返回 void | 返回 `this` 或接口，才能链式调用 |
| 指挥者的逻辑写进了生成器 | 生成器保持通用；CLI 或服务才是指挥者 |

## 审查清单

- [ ] `Build()` 有没有校验必填字段？
- [ ] 我能不能加上可选参数，而不破坏已有调用点？
- [ ] 建成的产品是否与生成器分开（没有共享的可变状态）？
- [ ] 生成器有没有摆脱“把整条管线跑完”的职责？

## 下一章

[原型（Prototype）→](06-prototype-chi.md)
