---
title: 接口隔离原则
order: 5
---

# 接口隔离原则（ISP）

> *客户端不应当被迫依赖自己用不到的接口。*

— Robert C. Martin

接口隔离原则（ISP）对付的是**臃肿接口**——一个类型把互不相关的操作捆在一起，于是每个实现者、每个消费者都得知道自己永远不会调用的方法。

## 核心想法

把大接口拆成**按角色**划分的小接口。消费者只依赖自己需要的角色。实现者只实现自己支持的角色（或者实现多个小接口）。

ISP 是 SRP 在消费者这一侧的镜像。SRP 问的是“这个类是不是干得太多？”ISP 问的是“这个接口是不是强迫客户端知道得太多？”一个焦点很准的类，仍然可能露出一个臃肿接口，伤害它的调用方。

### 臃肿接口会造出看不见的耦合

客户端依赖一个有七个方法的 `IImageService` 时，它就和七族操作都耦上了——哪怕它只调用一个。改其中一个方法的签名，无关的处理器也得重新编译。模拟对象的搭建要桩掉六个空操作。ISP 把这些噪音拿掉。

## 坏味道：IGodService

```csharp
interface IImageService
{
    Task ResizeAsync(...);
    Task CropAsync(...);
    Task ApplyFilterAsync(...);
    Task EnhanceAsync(...);
    Task ConvertFormatAsync(...);
    Task ExtractMetadataAsync(...);
    Task GenerateThumbnailAsync(...);
}
```

缩略图端点依赖整个接口，尽管它只调用一个方法。做模拟得桩上七个操作。再加上第八个方法，测试套件里每一个模拟都得改——连那些只测缩放处理器的测试也不例外。

**为什么这违反 ISP：** 这个接口没有点出任何客户端角色。它描述的是整个图像领域，不是某一个调用方需要的东西。

## 重构：按客户端角色隔离

ImgKit 把图像操作拆成三个策略族，每一族有自己的工厂。处理器只依赖自己这条命令真正需要的、最窄的那个工厂。

### 三个平行的家族

| 家族 | 策略接口 | 工厂接口 | 实现举例 |
|--------|---------------------|-------------------|------------------------|
| 滤镜 | `IImageFilterStrategy` | `IImageFilterStrategyFactory` | 模糊、锐化、灰度、边缘增强 |
| 增强 | `IImageEnhancementStrategy` | `IImageEnhancementStrategyFactory` | 亮度、对比度 |
| 操作 | `IImageOpsStrategy` | `IImageOpsStrategyFactory` | 缩放、裁剪、旋转、水印 |

**`IImageFilterStrategy`**——**它做什么：** 用带类型的选项施加一种具名的 PillowNet 滤镜（`FilterStrategyOptions`：半径、百分比、阈值、尺寸）。**它为什么存在：** 滤镜共享一份共同的 `Apply` 签名，和缩放、裁剪那些操作不是一回事。**在 ISP 里的角色：** 滤镜处理器只依赖滤镜抽象。

**`IImageFilterStrategyFactory`**——**它做什么：** 按不区分大小写的名字解析策略。**它为什么存在：** 处理器不该认识所有滤镜类型——它只需要知道怎样查出一个。

**`ApplyFilterHandler`**（以及同类处理器）依赖 `IImageFilterStrategyFactory`——不依赖增强工厂或操作工厂。每个处理器的构造函数只列出它真正用到的东西。

**问题 → 方案 → 走读：**

- **问题：** 一个包揽所有图像操作的巨型接口，让每个 API 端点都和每一种 PillowNet 依赖耦在一起。
- **方案：** 三对策略加工厂；每种命令一个处理器。
- **走读：**
  1. `ImagesController` 收到 HTTP 请求，映射成命令（`ApplyFilterCommand`）。
  2. LightMediator 分派给 `ApplyFilterHandler`。
  3. 处理器只注入 `IImageFilterStrategyFactory`。
  4. 工厂按名字返回 `IImageFilterStrategy`。
  5. 处理器应用策略，返回 `ProcessedImageResult`。

**没有这一层会坏掉什么？** 缩放处理器会间接依赖滤镜和增强的类型。DI 登记会要求每个处理器都带上全部策略。裁剪的单元测试会去模拟它们从未调用的滤镜方法。

## 例子 1：Afire——UI 控件接口

Afire 没有做一个包揽所有控件 API 的 `IUiControl`。隔离后的接口继承一个极小的 `IUiElement` 基类。

### 接口层次

**`IUiElement`**——所有控件共享的布局、可见性和层次操作。

**`IUiButton`**——**它做什么：** 标签文本、点击回调、点击状态查询。**它为什么存在：** 按钮的客户端要的是点击语义，不是滑块的范围 API。**在 ISP 里的角色：** 创建按钮的代码依赖 `IUiButton`，不是整个控件表面。

**`ISlider`**——数值、范围、变更回调——和按钮标签无关。

**`ILabel`**——文本和弱化样式——和输入、点击无关。

```cpp
class IUiButton : public virtual IUiElement {
public:
    virtual void SetLabel(Utf8String label) = 0;
    virtual void SetOnClick(UiVoidCallback handler) = 0;
};

class ISlider : public virtual IUiElement {
public:
    virtual void SetValue(float value) = 0;
    virtual void SetRange(float minValue, float maxValue) = 0;
};

class ILabel : public virtual IUiElement {
public:
    virtual void SetText(Utf8String text) = 0;
    virtual void SetMuted(bool muted) = 0;
};
```

**`IUiControlsFactory`**（抽象工厂，Abstract Factory，第 2 部分）——创建具体的控件类型。负责摆放标签的布局代码，不必去包含滑块的头文件。

**问题 → 方案 → 走读：**

- **问题：** 演示界面只需要一个滑块，却会通过一个臃肿接口带上按钮、标签、复选框的方法。
- **方案：** 把控件接口隔开，工厂返回具体的控件类型。
- **走读：**
  1. 演示代码调用 `factory.CreateSlider(parent)`。
  2. 得到 `ISlider*`（做布局时它也是 `IUiElement*`）。
  3. 配置范围和回调——永远看不到按钮 API。
  4. 布局系统只通过 `IUiElement` 基类来定位。

**没有这一层会坏掉什么？** 任何一个控件加一个方法，每个 UI 消费者都得重新编译。模拟用的 UI 后端要实现几十个空桩。如果一个巨型接口试图同时覆盖 ImGui、原生和无头后端，虚继承的复杂度会爆开。

## 例子 2：CubelythicDB——分层的表接口

表的访问按能力拆开。不是每个目录消费者都需要列式批次的布局。

### `ITableSource`——只有元数据

**它做什么：** 暴露 `TableId`、`Name`、`TableSchema` 和 `SchemaVersion`。**它为什么存在：** 查询规划、目录列举和模式校验需要表的身份，不必去读数据页。**在 ISP 里的角色：** 元数据客户端不必依赖列式存储的布局。

### `IColumnarTableSource`——扫描目标

**它做什么：** 在 `ITableSource` 上扩展出 `IReadOnlyList<IColumnarBatch> Batches`。**它为什么存在：** 向量化扫描、哈希聚合和连接引擎要读列式批次。**在 ISP 里的角色：** 扫描引擎选用更重的接口；元数据工具不用。

```csharp
public interface ITableSource
{
    TableId Id { get; }
    string Name { get; }
    TableSchema Schema { get; }
    int SchemaVersion { get; }
}

public interface IColumnarTableSource : ITableSource
{
    IReadOnlyList<IColumnarBatch> Batches { get; }
}
```

**`DefaultQueryExecutor`** 对物理计划做模式匹配，只在执行扫描、连接、聚合时，才把目录项转型为 `IColumnarTableSource`。只处理元数据的代码路径使用 `ITableSource`，不去碰批次。

### 缓冲池的隔离

**`IBufferPool`**——为溢出 I/O 和一般用途的内存做字节缓冲区分配。

**`IAlignedBufferPool`**——为向量化内核提供 SIMD 对齐的缓冲区（`FixedWidthSelectionKernels`、`ProjectGather`）。

向量化算子依赖 `IAlignedBufferPool`；溢出写入器使用 `IBufferPool`。把它们混进一个接口，溢出代码就不得不知道 SIMD 对齐的要求。

**问题 → 方案 → 走读：**

- **问题：** 一个带 `GetRows()` 的 `ITable` 接口，会迫使元数据工具去链接列式批次类型。
- **方案：** 把 `ITableSource` 分层到 `IColumnarTableSource`；缓冲接口分开。
- **走读：**
  1. SQL 编译器经 `ICatalog` 把表名绑定成 `TableId`。
  2. 物理计划只携带 `TableId`。
  3. 执行器从目录解析出 `ITableSource`。
  4. 扫描计划：转型为 `IColumnarTableSource`，把批次交给 `VectorizedScanOperator`。
  5. 只做解释的计划：从 `ITableSource` 读模式，从不碰批次。

**没有这一层会坏掉什么？** 列举目录会拖进列式依赖。模式校验的测试会无谓地分配对齐缓冲区。接口隔离让每个客户端在编译期的依赖保持最小。

## 例子 3：SastrugiUI——校验器

SastrugiUI 的表单校验用一份极小的契约。复杂校验靠组合搭出来，不靠把接口吹大。

### `ISastrugiValidator`——单条规则的契约

**它做什么：** 接受一个表单值（`object?`），返回 `SastrugiValidationResult`（有效或无效，并带上消息）。**它为什么存在：** 每条校验规则——必填、邮箱、范围、最小长度——都共享这一个操作。**在 ISP 里的角色：** 表单字段只依赖一个方法，而不是一个带几十个规则方法的校验服务。

```csharp
public interface ISastrugiValidator
{
    SastrugiValidationResult Validate(object? value);
}
```

### 内置校验器与组合

**`SastrugiValidators`**——静态工厂方法（`Required`、`Email`、`Range`、`MinLength` 等）返回 `ISastrugiValidator`。每个工厂造出一个由委托支撑的小校验器。

**`CompositeSastrugiValidator`**——**它做什么：** 按顺序运行各个校验器，返回第一个失败。**它为什么存在：** 表单需要多规则校验，但不需要一个臃肿的 `IValidationService`。**在开闭原则里的角色：** 加规则就是往组合体里加校验器，不必去改一个中心 switch。

```csharp
public sealed class CompositeSastrugiValidator : ISastrugiValidator
{
    public SastrugiValidationResult Validate(object? value)
    {
        foreach (var validator in _validators)
        {
            var result = validator.Validate(value);
            if (!result.IsValid)
                return result;
        }
        return SastrugiValidationResult.Valid;
    }
}
```

**`SastrugiFormField`**——把一个输入绑到零个或多个 `ISastrugiValidator` 实例上。字段代码对自己组合好的校验器调用 `Validate`——从不调用单独的规则方法。

**问题 → 方案 → 走读：**

- **问题：** `IFormValidationService.ValidateEmailAndRequiredAndRange(...)` 会随着每条新规则变长。
- **方案：** 只有一个方法的 `ISastrugiValidator`；用 `CompositeSastrugiValidator` 来组合。
- **走读：**
  1. 视图模型创建 `new CompositeSastrugiValidator(SastrugiValidators.Required(), SastrugiValidators.Email())`。
  2. 用户编辑字段；`SastrugiFormField` 读出输入值。
  3. 调用 `validator.Validate(value)`。
  4. 第一条失败的规则返回 `SastrugiValidationResult.Invalid(message)`。
  5. 界面显示错误；合法输入则清掉错误状态。

**没有这一层会坏掉什么？** 每来一条新的校验规则，都要改一个中心服务。表单字段会耦到自己不用的规则上。测邮箱校验时，还得去模拟范围、正则和密码强度那些方法。

## ISP 与 SRP

| 原则 | 关注点 |
|-----------|-------|
| SRP | 类有一个改变的理由 |
| ISP | 接口只暴露客户端需要的东西 |

一个类可以只有一个公开方法、从而满足 SRP，但它的接口仍然把用不到的依赖强加给*调用方*——那是消费者一侧的 ISP 问题。

## ISP 与依赖注入

在 ASP.NET Core / `Microsoft.Extensions.DependencyInjection` 里，把 `IImageFilterStrategyFactory` 和 `IImageEnhancementStrategyFactory` 分开登记，处理器就能在构造函数里只要窄依赖——容器只解析真正需要的东西。

ImgKit 在 `ImgKit.Application/DependencyInjection.cs` 里登记处理器时，给每个处理器接上它自己的工厂和门闩依赖——构造函数签名把客户端角色写得很明白。

## 隔离过头

太多只有一个方法的接口会带来：

- 登记上的噪音
- 不好找（“四十个接口里我该注入哪一个？”）

**平衡：** 当**多个客户端**使用操作的**不同子集**时再隔离。如果每个客户端都用到每个方法，一个接口就够了。

CubelythicDB 的两层表层次（`ITableSource` → `IColumnarTableSource`）是带着有意义基类的隔离——不是把 `ITableName`、`ITableSchema`、`ITableId` 拆成各自可注入的碎片。

## 评审检查清单

- [ ] 这个接口的名字是不是在描述一个客户端角色？
- [ ] 模拟实现者会不会为用不到的方法写空桩？
- [ ] 我能不能拆开，又不造出循环依赖？
- [ ] 实现者是否共享一个有意义的基类（例如 `ITableSource`），以便满足 LSP？

## 下一章

[依赖倒置原则 →](06-dependency-inversion-chi.md)
