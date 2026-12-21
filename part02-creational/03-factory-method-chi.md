---
title: 工厂方法（Factory Method）
order: 3
---

# 工厂方法（Factory Method）

**意图：** 先约定创建对象的接口，至于真正实例化哪一个类，交给子类，或交给专门的工厂类型去决定。

工厂方法解决的是**“到底用哪个具体类型？”**。调用方需要一个产品，却不该把挑选规则写死在自己身上：是 `BoxShape2D` 还是 `CircleShape2D`，是 `DiagramNodePresenter` 还是自定义呈现器，是完整的 Markdig 管线还是微信渠道受限的那一套。规则集中在一个工厂里；调用方只依赖产品接口。

## 结构

```mermaid
classDiagram
    class Creator {
        +factoryMethod() Product
    }
    class ConcreteCreator {
        +factoryMethod() Product
    }
    Creator <|-- ConcreteCreator
    Product <|.. ConcreteProduct
    ConcreteCreator ..> ConcreteProduct : creates
```

### GoF 参与者

| 角色 | 职责 |
|------|----------------|
| **产品（Product）** | 调用方使用的接口或基类型（`IShape2D`、`IDiagramNodePresenter`） |
| **具体产品（ConcreteProduct）** | 真正被构造出来的类（`BoxShape2D`、`DiagramNodePresenter`） |
| **创建者（Creator）** | 声明工厂方法；也可以提供默认实现 |
| **具体创建者（ConcreteCreator）** | 重写工厂方法，返回某一种具体产品 |

现代代码常常把创建者和具体创建者收成一个静态类（`ShapeFactory2D`），或收成一个接口实现（`DefaultDiagramNodePresenterFactory`）。

## 现代代码里的几种变体

1. **虚工厂方法**——在子类里重写（经典 GoF）
2. **静态工厂方法**——产品的伴随类型上的 `Mesh::CreateUnitCube()`
3. **接口工厂**——`IDiagramNodePresenterFactory.CreatePresenter()`
4. **模板工厂**——`GameObject::AddComponent<T>()`（Afire 的 ECS）
5. **组合根工厂**——`CubelythicDbEngine.CreateDefault()` 把整张对象图接好

---

## 示例 1：Afire — ShapeFactory2D

### 问题

Afire 的二维物理窄相位操作的是 `IShape2D`——轴对齐盒子、圆、凸多边形。形状的来源很多：原始 AABB、烘焙好的瓦片地图碰撞体、活着的 `GameObject` 上的 ECS 组件 `BoxCollider2DComponent`。每种来源要的数学不一样（世界空间变换、多边形烘焙）。如果每个调用点都写 `new BoxShape2D(...)`，碰撞体转换逻辑就会在 `DynamicCollider2D`、`ColliderBakeStrategies2D` 和测试里各抄一份。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`ShapeFactory2D`** | 创建者（静态） | 具名工厂方法；选定具体形状类型 |
| **`IShape2D`** | 产品 | 窄相位使用的碰撞查询接口 |
| **`BoxShape2D`** | 具体产品 | 以 AABB 为后盾的形状 |
| **`CircleShape2D`** | 具体产品 | 带圆心和半径的圆 |
| **`ConvexPolygonShape2D`** | 具体产品 | 烘焙后的多边形顶点 |
| **`BoxCollider2DComponent`** | 输入数据 | ECS 组件；本身不是形状——工厂去读它 |
| **`GameObject`** | 上下文 | 提供变换，供换算到世界空间 |

**关系：** 工厂方法返回 `UniquePtr<IShape2D>`——独占所有权交给物理管线。碰撞体组件从不实现 `IShape2D`；工厂负责把 ECS 和物理接起来。

### 对象创建流程

**路径 A——直接给几何：**

1. 调用方执行 `ShapeFactory2D::CreateBox(aabb)`
2. 工厂执行 `return UniquePtr<IShape2D>(new BoxShape2D(aabb))`
3. 调用方拿到抽象指针；窄相位在 `IShape2D` 上调用虚方法

**路径 B——从活动中的碰撞体：**

1. 调用方执行 `CreateFromBoxCollider(owner, collider)`
2. 工厂调用 `ComputeBoxCollider2WorldAabb(owner, collider, aabb)`——领域逻辑集中在这里
3. 工厂再委托给 `CreateBox(aabb)` → `BoxShape2D`
4. `DynamicCollider2D` 把 `UniquePtr<IShape2D>` 存在碰撞体快照上

**路径 C——从烘焙好的静态碰撞体分发：**

1. `CreateFromStaticCollider(collider)` 查看 `collider.shape` 枚举
2. 圆 → `CreateCircle(...)`；凸多边形 → `CreateConvexPolygon(...)`；其余 → `CreateBox(...)`

```cpp
/** Factory for ECS-free 2D shapes (Factory Method). */
class ShapeFactory2D {
public:
    static UniquePtr<IShape2D> CreateBox(CollisionAabb2 aabb);
    static UniquePtr<IShape2D> CreateCircle(float centerX, float centerY, float radius);
    static UniquePtr<IShape2D> CreateFromBoxCollider(GameObject& owner, const BoxCollider2DComponent& collider);
    // ...
};
```

### 参与者对应

| GoF | Afire |
|-----|-------|
| 创建者 | `ShapeFactory2D` |
| 产品 | `IShape2D` |
| 具体产品 | `BoxShape2D`、`CircleShape2D`、`ConvexPolygonShape2D` |

### 在真实项目里会看到

按平台创建对象、枚举到类型的分发、把 DTO 或组件转换成领域模型并返回接口的辅助函数。

### 常见错误

- 工厂方法返回具体类型——目的就没了；调用方又重新耦合到 `BoxShape2D`
- 把与创建无关的业务逻辑塞进工厂——转换和烘焙规则可以留；模拟步骤不要加

---

## 示例 2：Afire — Mesh 的静态创建函数

### 问题

演示程序和 Vulkan 渲染器需要程序化网格（单位立方体、地面、天空球），顶点布局、法线和索引拓扑都得正确。每个演示都手写顶点缓冲，几何代码既重复又容易出错。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`Mesh`** | 产品 + 创建者 | 持有顶点 / 索引数据；静态方法建造标准网格 |
| **`CreateUnitCube()`** | 工厂方法 | 发出 24 顶点的立方体，每个面有自己的法线 |
| **`CreateGroundPlane()`** | 工厂方法 | 用于阴影和反射的大水平四边形 |
| **`CreateSkySphere()`** | 工厂方法 | 用于天空穹顶渲染的内翻球体 |

### 对象创建流程

1. 演示程序在资源初始化时调用 `Mesh::CreateUnitCube()`
2. 工厂方法按已知拓扑填好 `std::vector<Vertex>` 和索引缓冲
3. 按值返回 `Mesh`（移动可被省略），或经 `MakeShared` 放进 `SharedPtr<Mesh>`
4. `ComponentSnapshotRegistry` 反序列化网格占位时调用同一套工厂——加载出来的几何保持一致

```cpp
static Mesh CreateUnitCube();
static Mesh CreateGroundPlane(float size);
static Mesh CreateSkySphere(float radius);
```

### 参与者对应

| GoF | Afire |
|-----|-------|
| 创建者 | `Mesh`（静态方法） |
| 产品 | `Mesh` |
| 具体产品 | 同一个类——变体由方法名选定，不是由子类型选定 |

这是**简单工厂（Simple Factory）** / 静态工厂方法变体：一个产品类，多份构造配方。

### 在真实项目里会看到

`File.OpenRead`、`Task.Run`、`TimeSpan.FromMinutes`——产品类型上的具名构造方法。

### 常见错误

- 用一个带枚举参数的巨型方法（`CreateMesh(MeshKind kind)`），而具名方法更清楚，类型也更安全

---

## 示例 3：Afire — ImGuiLayerFactory

### 问题

引擎启动需要一个 `IImGuiLayer`，给基于 Vulkan 的 Dear ImGui 用，但具体类绑在渲染器内部。启动代码应该只调用一个函数，不必包含后端头文件。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`CreateImGuiLayer()`** | 自由函数形式的创建者 | 返回 `UniquePtr<IImGuiLayer>` |
| **`IImGuiLayer`** | 产品 | ImGui 帧接口 |
| **具体的 ImGui 层** | 具体产品 | 针对 Vulkan 的实现（对外隐藏） |

### 对象创建流程

1. `Engine.cpp` 在搭建渲染器时调用 `CreateImGuiLayer()`
2. 工厂带上后端依赖，分配具体的层
3. `UiSystem::BindImGuiLayer(layer.get())` 把 UI 系统和渲染器接上
4. 引擎代码里从不出现具体类名

### 在真实项目里会看到

C++ 里用自由函数工厂，避免在公开头文件中暴露实现类型。

---

## 示例 4：SastrugiUI — DiagramNodePresenterFactory

### 问题

`DiagramSurface` 负责画出图节点。默认节点用标准外观；宿主应用可能需要为领域节点（ER 图、状态机）提供自定义呈现器。表面不能对每个新加的节点都写死 `new DiagramNodePresenter(...)`。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`IDiagramNodePresenterFactory`** | 创建者接口 | `CreatePresenter(host, node)` |
| **`DefaultDiagramNodePresenterFactory`** | 具体创建者 | 返回标准的 `DiagramNodePresenter` |
| **`DiagramSurface`** | 客户端 | 持有样式化属性 `NodeFactory`；同步节点时调用工厂 |
| **`DiagramNode`** | 输入 | 驱动呈现器选择的模型数据 |
| **`Control`** | 产品（Avalonia） | 交回给图的可视根 |

### 对象创建流程

1. `DiagramSurface` 的构造函数设置 `NodeFactory = new DefaultDiagramNodePresenterFactory()`
2. 模型里加入节点时，表面调用 `NodeFactory.CreatePresenter(this, node)`
3. 工厂返回 `Control`（呈现器），挂到图画布上
4. 测试在加载节点之前，通过 `NodeFactory` 属性换上一个假工厂
5. 自定义应用实现或派生 `IDiagramNodePresenterFactory`，换一套外观

```csharp
public interface IDiagramNodePresenterFactory
{
    Control CreatePresenter(DiagramSurface host, DiagramNode node);
}
```

### 参与者对应

| GoF | SastrugiUI |
|-----|-------|
| 创建者 | `IDiagramNodePresenterFactory` |
| 具体创建者 | `DefaultDiagramNodePresenterFactory` |
| 产品 | `Control`（呈现器实现） |
| 客户端 | `DiagramSurface` |

### 在真实项目里会看到

可插拔的 UI 单元格 / 项模板、ASP.NET 的 `IControllerActivator`、MVVM 框架里的视图模型工厂。

### 常见错误

- 工厂吃进 15 个参数——改成传入一个上下文对象（`DiagramSurface`、`DiagramNode`）
- 在模型层里创建呈现器——创建留在视图边界上

---

## 示例 5：SastrugiUI — SastrugiValidators 的工厂方法

### 问题

表单字段需要在声明时组合校验器（`Required`、`Email`、`Range`）。调用方应该依赖 `ISastrugiValidator`，而不是具体校验器类，这样规则才能替换，也能再组合。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`SastrugiValidators`** | 创建者（静态） | 按规则类型提供的具名工厂方法 |
| **`ISastrugiValidator`** | 产品 | `Validate(value)` 契约 |
| **`RequiredValidator`、`EmailValidator` 等** | 具体产品 | 各条规则的实现 |

### 对象创建流程

1. 视图模型这样声明：`SastrugiValidators.Required("Email is required.")`、`SastrugiValidators.Email()`
2. 每个静态方法分配具体校验器，返回 `ISastrugiValidator`
3. `SastrugiFormField` 在值变化时跑校验器——只依赖接口
4. `CompositeSastrugiValidator` 把多个 `ISastrugiValidator` 合在一起（与此相关的是组合模式）

### 在真实项目里会看到

`Enum.Parse<T>`、日志的 `Log.ForContext<T>()`、FluentValidation 里返回已配置校验器的 `RuleFor` 构建过程。

---

## 示例 6：MDWeb — MarkdownPipelineFactory

### 问题

MDWeb 为两条渠道渲染 Markdown：完整文档站点（图表、Bootstrap、自动 ID）和微信导出（扩展受限，不支持图表）。把管线构造嵌进每个渲染器，Markdig 配置就会重复，两条渠道也容易渐渐分叉。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`MarkdownPipelineFactory`** | 创建者（静态） | `CreateSitePipeline()`、`CreateWeChatPipeline()` |
| **`MarkdownPipeline`** | 产品（Markdig） | 配置完成、不可变的解析器 / 渲染器 |
| **`MarkdigMarkdownRenderer`** | 客户端 | 持有工厂给出的站点管线 |
| **`WeChatMarkdownRenderer`** | 客户端 | 持有工厂给出的微信管线 |

### 对象创建流程

1. 渲染器的字段初始化器：`MarkdownPipelineFactory.CreateSitePipeline()`
2. 工厂搭建 `MarkdownPipelineBuilder`，按渠道打开扩展，调用 `.Build()`
3. 渲染器在每次 `Render()` 时把管线交给 Markdig
4. 增加一条渠道 = 增加一个工厂方法——渲染器不用改

```csharp
public static MarkdownPipeline CreateSitePipeline() =>
    new MarkdownPipelineBuilder()
        .UseAdvancedExtensions()
        .UseDiagrams()
        .UseAutoIdentifiers(AutoIdentifierOptions.GitHub)
        // ...
        .Build();
```

### 参与者对应

| GoF | MDWeb |
|-----|-------|
| 创建者 | `MarkdownPipelineFactory` |
| 产品 | `MarkdownPipeline` |

这是**简单工厂**（两种产品，一个创建者类），不是抽象工厂，因为这些产品并不是一整族彼此配套的控件。

---

## 示例 7：CubelythicDB — CubelythicDbEngine.CreateDefault

### 问题

打开 CubelythicDB 要把目录、缓冲池、SQL / LINQ 编译器、执行器和溢写器接成一台连贯的引擎。应用代码应该只调用一个入口，而不是按正确顺序自己构造八个协作者。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`CubelythicDbEngine.CreateDefault()`** | 工厂方法 | 搭建默认的内存引擎对象图 |
| **`CubelythicDbEngine.OpenPersistent()`** | 工厂方法 | 同一张图，加上文件支撑的目录 |
| **`CubelythicDbEngine`** | 产品（门面） | 托管目录、缓冲池、编译器、执行器 |
| **`HybridBufferPool`** | 协作者 | 在工厂内部创建 |
| **`NoOpSpillWriter.Instance`** | 协作者 | 默认注入 |

### 对象创建流程

1. 调用方执行 `CubelythicDbEngine.CreateDefault()` 或 `OpenPersistent(path)`
2. 工厂分配 `HybridBufferPool`、`DefaultQueryExecutor`、各个编译器
3. 工厂把 `NoOpSpillWriter.Instance` 作为溢写器传进去
4. 返回已经接好的 `CubelythicDbEngine`
5. 调用方执行 `ExecuteSqlAsync`——从未碰过各个协作者的构造函数

```csharp
public static CubelythicDbEngine CreateDefault(ICatalog catalog)
{
    var buffers = new HybridBufferPool();
    var executor = new DefaultQueryExecutor(new DefaultQueryOperatorSuite());
    var sql = new DefaultSqlCompiler();
    var linq = new DefaultLinqCompiler();
    return new CubelythicDbEngine(catalog, buffers, buffers, executor, sql, linq, NoOpSpillWriter.Instance);
}
```

### 在真实项目里会看到

`DbContext` 的选项构建、`Host.CreateDefaultBuilder`、SDK 里的 `Client.Create()` 方法。

---

## 示例 8：LightMediator — CreateSendInvoker

### 问题

类似 MediatR 的分发必须对任意请求 / 响应类型对调用 `Send<TRequest,TResponse>`，这些类型对是运行时从处理程序注册里发现的。开放泛型委托在类型参数闭合之前无法被调用。

### 类与职责

| 类 | 角色 | 职责 |
|-------|------|----------------|
| **`Mediator`** | 客户端 + 缓存 | 以（请求类型, 响应类型）为键的 `ConcurrentDictionary` |
| **`CreateSendInvoker`** | 工厂方法 | 用反射做出闭合的泛型方法 |
| **`SendInvoker`** | 产品 | 供分发使用的带类型委托包装 |

### 对象创建流程

1. 某一对 `(RequestType, ResponseType)` 的第一次 `Send` 发现缓存未命中
2. `CreateSendInvoker(requestType, responseType)` 对开放的 `SendCore` 调用 `MakeGenericMethod`
3. 返回 `new SendInvoker(closedMethod)`，存进字典
4. 之后的发送复用缓存的调用器——工厂对每一对类型只跑一次

### 在真实项目里会看到

基于反射的序列化器、ORM 的物化器、表达式树编译器——运行时闭合类型，并配上缓存。

---

## 工厂方法与简单的 `new`

下列情况用工厂：

- 构造并不平凡，或跟平台有关
- 返回类型应该是接口
- 创建点可能变化（DI、测试、后端）
- 具体类型由枚举值或 schema 决定

下列情况用 `new`：

- 类型是具体的、稳定的，构造只有一行，没有领域规则

## 在真实项目里会看到（小结）

- 返回接口的静态 `Create*` 方法
- 注入到客户端里的接口工厂（`IDiagramNodePresenterFactory`）
- 在组合根用 `CreateDefault()` 装配对象图
- 带缓存的反射工厂（LightMediator）

## 常见错误（小结）

| 错误 | 改法 |
|---------|-----|
| 一个上帝工厂塞了 50 个方法 | 按领域拆开（`ShapeFactory2D` 与 `ShapeFactory3D`） |
| 工厂返回 `void`，只产生副作用 | 工厂负责创建；客户端负责使用产品 |
| 把简单工厂和抽象工厂弄混 | 一种产品，对上一整族要一起配合的产品 |
| 产品上没有接口 | 调用方又重新耦合到具体类 |

## 下一章

[抽象工厂（Abstract Factory）→](04-abstract-factory-chi.md)
