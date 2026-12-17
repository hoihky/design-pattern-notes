---
title: 模板方法
order: 10
---

# 模板方法

**意图：** 在一个操作里定下算法的骨架，把其中若干步骤留给子类，或留给注入进来的钩子。

## 行为问题：工作流固定，步骤可变

许多操作共享**同一段顺序**，只在某一个阶段不同：

- 加载图像 → **变换** → 保存图像
- 校验 HTTP 请求 → **追加参数** → 发送 multipart
- 进入有限状态机的某个状态 → **tick** → 退出该状态

把共享阶段复制粘贴进每一个处理者，容易出错的样板代码（临时文件、超时、门闩、清理）就会重复。用空的重写去做子类化，又会迫使每个变体都去继承。**模板方法（Template Method）** 把不变的步骤写在基类（或基函数）里，变化的那一步通过**钩子**完成——虚方法、抽象方法，或 `Func<>` 委托。

行为上，这是在分配责任：**基类知道顺序和不变式**；**子类或处理者知道领域上的变化**。

---

## 四人组参与者 → ImgKit 的 ImageProcessingHandlerBase

| GoF 角色 | ImgKit 中的对应 |
|----------|-----------------|
| **抽象类（AbstractClass）** | `ImageProcessingHandlerBase` |
| **具体类（ConcreteClass）** | 各个 `*ImageHandler`（通过钩子 lambda，而不是重写） |
| **模板方法** | `ProcessAsync`、`InspectAsync` |
| **基本操作（固定）** | 校验、获取门闩、写临时文件、`Task.Run`、删除临时文件 |
| **钩子操作（可变）** | 传给 `ProcessAsync` 的 `Func<Image, Image> transform` |

ImgKit 用**委托钩子**，而不是虚的 `protected abstract Image Transform(Image)`——模板方法的语义相同，继承层次更浅。

---

## 示例 1：ImageProcessingHandlerBase（主要例子）

源码把意图写得很明确：

```csharp
/// Template Method base for handlers that load an image, process it, and serialize output.
public abstract class ImageProcessingHandlerBase(
    ITempImageFileStore tempFiles,
    IPillowNetProcessingGate processingGate)
```

### 基类持有的状态

| 依赖 | 角色 |
|------|------|
| `ITempImageFileStore` | 把上传的字节写到磁盘路径；处理完再删除 |
| `IPillowNetProcessingGate` | 限制并发的 PillowNet 工作——获取/释放作用域 |

具体处理者通过主构造函数继承这些依赖——字段不必再抄一遍。

### 模板方法：ProcessAsync

```csharp
protected async Task<ProcessedImageModel> ProcessAsync(
    ImageInput input,
    Func<Image, Image> transform,   // HOOK — variant step
    string? outputFormat = null,
    CancellationToken cancellationToken = default)
{
    ImageOperationValidator.ValidateInput(input);

    using var processingScope = await processingGate.AcquireAsync(cancellationToken);
    using var timeoutSource = CreateTimeoutSource(cancellationToken);

    var inputPath = await tempFiles.WriteAsync(input.Data, input.FileName, timeoutSource.Token);
    var (outputPath, format, contentType) = ImageOutputHelper.ResolveOutput(input.FileName, outputFormat);

    try
    {
        return await Task.Run(
            () => ProcessOnBackgroundThread(inputPath, outputPath, format, contentType, transform),
            timeoutSource.Token);
    }
    finally
    {
        tempFiles.Delete(inputPath);
        tempFiles.Delete(outputPath);
    }
}
```

### 固定骨架（不变步骤）

1. **校验输入** — 尽早拒绝空文件或过大的上传。
2. **获取处理门闩** — 所有处理者共享的全局并发上限。
3. **创建链接的超时令牌** — 受 `MaxProcessingSeconds` 约束。
4. **写入临时输入文件** — PillowNet 按路径工作。
5. **解析输出路径、格式和内容类型** — `ImageOutputHelper`。
6. **放到线程池上跑** — `ProcessOnBackgroundThread` 打开图像、调用钩子、保存，再把字节读进模型。
7. **finally 里删除临时文件** — 即使抛异常也会执行。

### 钩子：transform

`ProcessOnBackgroundThread`：

```csharp
using var source = Image.Open(inputPath);
using var processed = transform(source);  // hook invocation
processed.Save(outputPath, format);
// build ProcessedImageModel from bytes + metadata
```

每个处理者在调用点提供钩子：

```csharp
// ResizeImageHandler
await ProcessAsync(request.Image, image => image.Resize((w, h), resampling), ...);

// ApplyFilterHandler — Strategy inside hook
await ProcessAsync(request.Image, image => strategy.Apply(image, options), ...);
```

**谁调用谁：** 具体处理者的 `IRequestHandler.HandleAsync` → `ProcessAsync`（模板）→ 处理者的 lambda → 可选的策略（Strategy）。

### 第二个模板：InspectAsync

只读元数据走同一套骨架——没有「写出输出文件」那条变换保存路径；用的是 `InspectOnBackgroundThread`。`GetImageInfoHandler` 使用这个模板，不必承担像素变更钩子的复杂度。

### 时序：缩放请求穿过模板

```mermaid
sequenceDiagram
    participant H as ResizeImageHandler
    participant Base as ImageProcessingHandlerBase
    participant Gate as IPillowNetProcessingGate
    participant Temp as ITempImageFileStore
    participant PN as PillowNet Image

    H->>Base: ProcessAsync(input, img => img.Resize(...))
    Base->>Base: ValidateInput
    Base->>Gate: AcquireAsync
    Base->>Temp: WriteAsync(bytes)
    Base->>Base: Task.Run(ProcessOnBackgroundThread)
    Base->>PN: Open(inputPath)
    Base->>PN: transform（Resize）
    Base->>PN: Save(outputPath)
    Base->>Temp: 删除路径（finally）
    Base-->>H: ProcessedImageModel
```

### 与命令和策略的协作

| 层 | 模式 | 责任 |
|----|------|------|
| `ImagesController` | 命令（Command）的客户端 | 构建 `ResizeImageCommand` |
| `ResizeImageHandler` | 命令的接收者 | 把命令映射成钩子 |
| `ImageProcessingHandlerBase` | 模板方法 | I/O、线程与清理 |
| `IImageFilterStrategy` | 策略 | 钩子内部的像素算法 |

没有模板方法的话，每个处理者都要重复门闩、超时和临时文件逻辑——九个处理者 × 大约 40 行 = 维护上的隐患。

---

## 示例 2：ImageOperationRequestBuilderBase（更小的模板）

构建 multipart 请求的 API 客户端共享同一结构：

```csharp
public abstract class ImageOperationRequestBuilderBase
{
    public abstract ImageOperationDescriptor Descriptor { get; }
    public abstract void AppendParameters(MultipartFormDataContent content, ImageOperationRequest request);
}
```

如果基类上有共享的 `BuildRequest()` 循环，它会：

1. 创建 multipart 内容
2. 追加图像流
3. 调用 `AppendParameters` 钩子
4. 返回请求消息

子类提供描述符元数据和表单字段——这是 HTTP 客户端边界上的模板方法，与服务端的 `ProcessAsync` 对称。

---

## 模板方法与策略（ImgKit）

| 模板方法 | 策略 |
|----------|------|
| **固定的：** 校验、门闩、临时文件、线程 | **可替换的：** 模糊、锐化、缩放的数学 |
| 继承，加上基类上的委托钩子 | 接口加上工厂 |
| 每个族一条骨架（`ProcessAsync`） | 每个族许多算法 |
| 横切的资源管理 | 领域里的像素运算 |

**两者**会出现在同一个处理者里：模板方法把策略包在钩子内部。

怎么选：

- **顺序和资源规则**绝不能被跳过 → 模板方法。
- **算法**要按名字在运行时更换 → 策略。
- 整条工作流都不同（查看和修改）→ 分成两个模板方法（`InspectAsync` 与 `ProcessAsync`），而不是塞进同一个策略接口。

---

## 示例 3：Spark — IFsmState 生命周期（边界上的模板方法）

`FsmStateMachine::Tick` 和 `SendEvent` 规定了不变的调用顺序：

1. 第一次 tick：对初始状态 `OnEnter`
2. 每一次 tick：当前状态的 `OnTick`
3. 转移时：旧状态 `OnExit` → 新状态 `OnEnter`

具体状态实现钩子；状态机拥有骨架。这把**状态（State，第 8 章）**和模板方法揉在一起——生命周期框架里很常见。

---

## 模板方法与回调 / 高阶函数

现代 C# 常常用 **`Func<>` 钩子**（ImgKit）来代替 `protected virtual` 方法：

| 虚函数重写风格 | Func 钩子风格 |
|----------------|---------------|
| 每个变体一个子类 | 每个处理者类一个 lambda |
| 编译器强制重写 | 闭包捕获很灵活 |
| 经典四人组 | 搭配记录类型和处理者的惯用 C# |

行为模式是同一件事：到了钩子那一点，**别来调用我们，到时候我们会调用你**。

---

## 取舍

| 收益 | 代价 |
|------|------|
| 不变步骤不必重复（DRY） | 钩子太多时，基类会变成上帝基类 |
| 超时和清理保持一致 | 子类依赖继承（可用受保护的辅助方法减轻） |
| 加处理者很容易 | 多条彼此独立的骨架很难再组合 |

**替代方案：**

- 每一步一个**装饰器（Decorator）**栈（灵活，啰嗦）。
- 小函数组成的**管道**（函数式风格）。
- **只用中间件** — LightMediator 包住处理者，但替换不了 ImgKit 处理者内部那套按领域划分的 I/O 模板。

ImgKit 用**中间件**做日志，用**模板方法**守 PillowNet 的资源规则——不变式的边界不同。

---

## 测试模板方法

基类行为测一次就够：

- 模拟 `ITempImageFileStore` 和门闩
- 传入一个给图像打标记或直接抛异常的钩子
- 断言成功和失败时临时文件都被删除
- 断言门闩被获取、也被释放

测处理者时，用轻量钩子断言领域参数即可——不必在每个处理者里重测超时逻辑。

---

## 下一章

[访问者 →](11-visitor-chi.md)
