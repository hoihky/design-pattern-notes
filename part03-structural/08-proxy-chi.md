---
title: 代理
order: 8
---

# 代理（Proxy）

**意图：** 为另一个对象提供替身或占位符，以便控制对它的访问、延迟初始化、记日志，或把调用委托到远端。

## 结构问题：对昂贵或敏感资源的访问不受控

有些对象直接使用会很贵，或很危险：

- 构造时就加载数 GB 的纹理，会拖慢启动。
- 不加限制地访问数据库或图像处理器，会给人滥用的机会。
- 远程服务后面是网络延迟和失败模式。

**代理**实现与真实主体**相同的接口**。客户端调用代理；由代理决定**何时**以及**是否**转发给真实对象。

```mermaid
classDiagram
    class 主体 {
        <<接口>>
        +请求()
    }
    class 真实主体
    class 代理 {
        -真实主体
        +请求()
    }
    主体 <|.. 真实主体
    主体 <|.. 代理
    代理 --> 真实主体 : 转发
    客户端 --> 主体
```

## 代理的变体

| 类型 | 目的 | 机制 |
|------|---------|-----------|
| **虚拟代理** | 推迟昂贵的创建 | 第一次使用时才创建 `RealSubject` |
| **保护代理** | 访问控制 | 转发之前检查权限 |
| **远程代理** | 网络透明 | 本地存根把调用序列化 |
| **日志 / 审计代理** | 可观测性 | 先记日志，再转发 |

---

## 如实评估：语料里没有经典的 GoF 代理

没有项目定义 `IImageProcessor`，再配一个 `ImageProcessorProxy`：实现每一个方法，持有一个延迟的 `RealImageProcessor`，转发调用的同时加上访问检查。

这个缺口反映的是**现代平台的惯用法**：同样的问题，不必靠替身类来解决。

| 需求 | 经典代理 | 这套语料实际用的 |
|------|---------------|------------------------------|
| 延迟初始化 | 包住服务的虚拟代理 | `Lazy<T>`、依赖注入里的推迟构造、`TryGet*` 在就绪前返回空指针 |
| 访问控制 | 保护代理 | ASP.NET 授权中间件、处理器一级的检查 |
| 并发上限 | 把访问串行化的代理 | **资源闸门**——ImgKit 的 `IPillowNetProcessingGate` |
| 缓存 | 记住结果的代理 | LightMediator 发送调用器里的 `ConcurrentDictionary` |
| 远程 API | 远程代理 | 带类型的 HTTP 客户端接口——没有生成的存根包装类 |

即使你的应用用的是闸门和中间件，理解代理对 ORM、RPC 和拦截框架仍然必要。

---

## UML 角色——它们会落在哪里

| GoF 角色 | 本来会是 | 在语料中 |
|----------|----------|-----------|
| **主体（Subject）** | 客户端依赖的服务接口 | `IImageProcessor`、`IRealService`——**没有被包起来** |
| **真实主体（RealSubject）** | 沉重的实现 | `PillowNetProcessor`、引擎子系统 |
| **代理** | 实现主体接口的替身 | 作为具名模式**缺席** |
| **客户端（Client）** | 使用主体的代码 | 处理器在取得闸门之后直接调用服务 |

---

## ImgKit — IPillowNetProcessingGate（闸门，不是代理）

### 问题

原生 PillowNet 图像处理在无限并行下**不能安全地重入**。多个 HTTP 请求不能把共享的原生状态弄乱。

### 现有的东西——一道并发闸门

```csharp
internal sealed class PillowNetProcessingGate : IPillowNetProcessingGate
{
    private readonly SemaphoreSlim _semaphore = new(1, 1);

    public async Task<IDisposable> AcquireAsync(CancellationToken cancellationToken = default)
    {
        await _semaphore.WaitAsync(cancellationToken);
        return new ReleaseHandle(_semaphore);
    }
}
```

处理器这样用：

```csharp
await using (await processingGate.AcquireAsync(cancellationToken))
{
    // call PillowNet directly
}
```

### 类的角色

| 类 | 角色 | 为什么不是代理 |
|-------|------|---------------|
| **`IPillowNetProcessingGate`** | 并发契约 | 获取/释放——**不是**转发 `ProcessImage()` |
| **`PillowNetProcessingGate`** | 信号量包装 | 把访问串行化；**并不**实现图像 API |
| **`ImageProcessingHandlerBase`** | 客户端 | 先调用闸门，再调用真实处理器——两个分开的类型 |

### 代理与闸门——概念上的区别

| | 代理 | 闸门 |
|---|-------|------|
| **接口** | 与真实主体相同 | 不同（`Acquire` / `IDisposable`） |
| **调用方看到的** | 一个服务对象 | 服务 + 显式的锁范围 |
| **目的** | 透明的控制 | 显式的资源串行化 |

**保护代理**会长这样：

```csharp
class PillowNetProcessorProxy : IImageProcessor {
    public ImageResult Process(ImageRequest req) {
        _gate.Wait();
        try { return _inner.Process(req); }
        finally { _gate.Release(); }
    }
}
```

ImgKit 选了**看得见的闸门**，而不是**透明的代理**——调用方看得到临界区，这有助于代码评审，也避免假装代理就是完整的处理器接口。

### 逐步：处理器处理一张图

1. HTTP 请求打到 `ResizeImageHandler`。
2. 处理器校验命令 DTO（授权可能跑在 ASP.NET 流水线里——另一种非代理的控制）。
3. 处理器 `await using (await gate.AcquireAsync(ct))`——若另一次原生调用还在进行，就等待。
4. 处理器在缓冲上调用 PillowNet 缩放——**直接调用**，不经过代理。
5. 退出时 `ReleaseHandle.Dispose()` 释放信号量。
6. 处理器返回 HTTP 响应。

并发控制做到了；代理模式没有用上。

---

## Afire — TryGet 模式（可选访问，不是代理）

`IEngineContext` 暴露可选子系统：

```cpp
virtual SoundEngine* TryGetSoundEngine() noexcept = 0;
virtual Scene* TryGetScene() noexcept = 0;
virtual IImGuiLayer* TryGetImGuiLayer() noexcept = 0;
```

### 这是什么

- **空对象 / 可选能力**——子系统不存在时为空指针（没有绑定场景的游戏，没有音频的宿主）。
- **不是延迟代理**——它并不实现 `SoundEngine` 的接口，也不在延迟初始化之后转发调用。

音频的**虚拟代理**会在一个轻量存根上暴露 `PlaySound` 方法，第一次播放时才加载 `SoundEngine`。Afire 则是在引擎启动期间构造子系统，可用时再暴露原始指针。

**教学要点：** `TryGet*` 简化的是外观（Facade）上的**能力查询**——这和替身转发是不同的问题。

---

## 现代替代——再看深一点

### 延迟初始化（`Lazy<T>`、依赖注入的推迟初始化）

依赖注入容器在第一次解析时构造服务。没有手写的代理类——容器或工厂握着延迟逻辑。**虚拟代理的意图相同**，由框架提供。

### 中间件与过滤器

授权和日志包住 HTTP 流水线——在 `HttpContext` 上类似**装饰器（Decorator）/ 代理**的语义，但结构是中间件链（见装饰器一章）。ASP.NET 不会为每个端点生成 `ControllerProxy`。

### HTTP 客户端

`HttpClient` 加上带类型的接口（`IImgKitApi`）调用远程服务。CORBA/RMI 时代的远程代理，对应到**生成的客户端或 Refit 接口**——这个“代理”常常是源生成的，不是应用里看得见的一个类。

### DispatchProxy（.NET）

运行时生成的代理，用来拦截接口——用于模拟，以及一些面向切面的库。在审阅过的代码里，七个项目都没有用 `DispatchProxy` 做生产服务。

---

## 经典代理仍然说得通的时候

| 场景 | 为什么代理合适 |
|----------|----------------|
| ORM 对导航属性做延迟加载 | 访问属性就触发数据库读取——对调用方透明 |
| gRPC / CORBA 存根 | 生成的本地替身与服务的接口定义一致 |
| .NET 的 `DispatchProxy` | 在接口上做横切日志，不必手写包装 |
| 大文件 / 纹理句柄 | 虚拟代理把 IO 推迟到第一次读取 |

如果你需要在一个**宽接口**上做**透明的**延迟加载或访问控制，代理（或生成出来的等价物）好过在真实主体的每个方法里散落 `if (!_loaded) Load()`——把那段逻辑抽进一个替身类。

---

## 结构型部分小结

| 模式 | 语料中最好的例子 | UML → 真实映射 |
|---------|---------------------|-------------------|
| **适配器（Adapter）** | SastrugiUI 的 `ICheckedListItemAdapter` | 目标 → 适配器 → 领域模型 / Markdig |
| **桥接（Bridge）** | Afire 的 `IUiBackend` | 抽象（`UiSystem`）→ 实现者（`AfireUiBackend`、`DearImguiUiBackend`） |
| **组合（Composite）** | MDWeb 的 `ContentNode` | 组件 → `ContentFolder`（组合节点）/ `MarkdownPage`（叶子） |
| **装饰器（Decorator）** | 并不显式——用中间件（第 4 部分）或策略（Strategy） | 有包装意图，但没有共享的组件栈 |
| **外观（Facade）** | MDWeb 的 `SiteGenerator`，CubelythicDB 的 `CubelythicDbEngine` | 客户端 → 外观 → 流水线 / 编译器 / 执行器 |
| **享元（Flyweight）** | SastrugiUI 调色板（非正式） | 共享的 `Instance` + 外在的控件上下文 |
| **代理** | 现代依赖注入、闸门、`TryGet*` 取代经典替身 | 闸门 ≠ 代理；要知道差别 |

---

## 跨部分的联系

- **组合 + 访问者（Visitor）**——SastrugiUI 筛选的 SQL 导出（第 4 部分）。
- **外观 + 流水线**——MDWeb 的生成步骤共享 `SiteContext`。
- **桥接 + 抽象工厂（Abstract Factory）**——Afire 的 UI 后端和控件工厂。
- **适配器与外观**——`MarkdigMarkdownRenderer` 转换一个 API；`SiteGenerator` 简化许多个。

结构型模式塑造**对象图**。行为型模式（第 4 部分）塑造这些图上的**通信**。分界并不总是清楚——中间件用类似装饰器的结构包住委托（行为型）——但这套词汇帮助你给所构建的东西命名，也帮助你看清自己有意省略了什么。

---

## 第 3 部分的收束

本书里最强的例子——适配器、桥接、组合、外观——在源码注释和类型结构里是**显式的**。较弱的例子——装饰器、享元、代理——同样有教学价值：它们展示的是**现代替代**：用策略代替装饰器栈，用池代替享元，用闸门和依赖注入代替替身类。给你*没有*使用的模式起名，和给你正在使用的模式起名一样有价值。

## 下一章

[第 4 部分：行为型模式导论 →](../part04-behavioral/01-introduction-chi.md)
