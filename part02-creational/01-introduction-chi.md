---
title: 创建型模式导论
order: 1
---

# 创建型模式导论

每个程序迟早都会问：**这个对象我该怎么造出来？** 这话听起来很轻，直到构造本身变成难处——某个类型带着几十个可选参数，具体类取决于平台或后端，某个子系统必须恰好有一个协调者，或者照着一份现成配置复制，比从零重新拼一遍更稳妥。

创建型模式（Creational Patterns）处理的是**对象如何诞生**：实例怎样被构造、怎样被配置、怎样被接进调用方，好让其余代码不必绑在具体类型上。它们并不代替程序其他部分的设计；它们把创建逻辑收拢到可预期的地方，其余代码就可以依赖抽象。

## 创建型模式要解决的核心问题

创建边界如果没人管，程序里就会堆满散落各处的 `new`。每一个调用点都得自己知道：

- 该实例化哪一个具体类
- 该走哪一个构造函数重载
- 哪些可选依赖可以同时成立
- 这个对象该共享、该克隆，还是该重建

这种耦合让后续改动很贵。按钮和面板若在每个调用点各自构造，要把 Afire 的原生界面换成 Dear ImGui，就得改每一个面板。PDF 导出、页脚 HTML、修链接开关若都得在一开始塞进构造函数，搭一个文档站点就会撞上一个 12 个参数的构造函数。

创建型模式要回答的是：**谁决定类型，谁组装部件，谁掌管这份实例活多久？**

## 五种 GoF 创建型模式

| 模式 | 意图 | 关键问题 | 解开的是哪一层耦合 |
|---------|--------|--------------|---------------------|
| **单例（Singleton）** | 只保留一份共享实例 | 全局访问点归谁管？ | *是否存在*——保证协调者只有一个 |
| **工厂方法（Factory Method）** | 由子类或模块决定造哪一种产品 | 我该构造哪种类型？ | *具体产品类型*——调用方只依赖接口 |
| **抽象工厂（Abstract Factory）** | 创建一整族相关产品 | 要的是哪*一族*对象？ | *产品族*——相关对象保持同一套来源 |
| **生成器（Builder）** | 按步骤拼装复杂对象 | 那么多可选部件怎么装到一起？ | *构造步骤*——组装过程与使用分开 |
| **原型（Prototype）** | 克隆已经存在的实例 | 能不能复制，而不必重做？ | *构造成本*——复制已有结果，而不是重新推导 |

每种模式都用一小段间接层，换取对象诞生处的弹性——变化真正发生的地方。

## 创建型模式与 SOLID

创建型模式不是 SOLID 旁边的另一套说法。它们就是 SOLID 出现在构造时刻的方式。

### 依赖倒置（DIP）

工厂交出去的是接口（`IShape2D`、`IUiButton`、`ISpillWriter`），不是具体类。Afire 物理管线里的调用方依赖 `IShape2D`，它们的源文件里不会出现 `BoxShape2D.hpp`。CubelythicDB 的哈希聚合算子依赖 `ISpillWriter`；测试把同一个接口换成什么都不做的实现再注进去。

### 开闭原则（OCP）

新产品以新的工厂类型或新的工厂方法出现，而不是去改业务逻辑里到处散落的 `new`。给 `ShapeFactory2D` 加上 `CreateCapsule()`，窄相位碰撞代码不用动。加上 `DearImguiControlsFactory`，编辑器面板不用重写——只有组合根（composition root）负责选定后端。

### 单一职责（SRP）

生成器把*构造*和*使用*拆开。`SiteBuilder` 收集命令行开关并校验；`SiteGenerator` 只消费一份不可变的 `SiteConfiguration`。`SiteGenerator` 从不解析命令行参数；`SiteBuilder` 从不渲染 HTML。

### 接口隔离与里氏替换

这两条在创建型模式里不占中心，但工厂若交出过于肥大的接口，它们就会起作用。Afire 的 `IUiControlsFactory` 按控件类型各留一个方法，而不是每种控件再套一个巨型工厂——这一族保持内聚，又不必把互不相干的创建 API 捆在同一个类型上。

## 怎样读后面的模式章节

第 2 部分的每一章都按同一套结构来写：

1. **意图与结构**——UML 层面的角色（Creator、Product、ConcreteFactory、Builder、Prototype）
2. **放回上下文里的问题**——这个例子里为什么单靠 `new` 不够
3. **类的职责**——每个类型做什么，和相邻类型怎样配合
4. **对象创建流程**——从调用方发起，到实例做完，一步一步怎么走
5. **参与者对应**——GoF 角色名对到这套示例里的真实类
6. **在真实项目里会看到**——说明这个模式贴切的生产环境信号
7. **常见错误**——反模式，以及名字贴错的陷阱
8. **项目示例**——取自 MDWeb、Afire、CubelythicDB、SastrugiUI、ImgKit、LightMapper、LightMediator

## 项目覆盖一览

| 模式 | 这套示例里最贴切的例子 | 为什么算得上典型 |
|---------|------------------------------|------------------------|
| 单例 | Afire `UiSystem`，CubelythicDB `NoOpSpillWriter` | 进程范围内的协调者，以及空对象服务 |
| 工厂方法 | Afire `ShapeFactory2D`，`Mesh::CreateUnitCube` | 返回接口的创建者，构造过程并不平凡 |
| 抽象工厂 | Afire `IUiControlsFactory` | 按 UI 后端划分的一整族控件 |
| 生成器 | MDWeb `SiteBuilder` | 链式组装，并在 `Build()` 处设置校验关口 |
| 原型 | CubelythicDB `CompositeJoinKey.DeepClone`，SastrugiUI `CloneProto` | 为哈希键和剪贴板状态准备彼此独立的副本 |

挑这些例子，是因为源码里写明了意图（`/// Builder pattern`、`/** Factory Method */`、`/** Abstract Factory */`），或者因为结构在代码评审里已经一眼能认出来。

## 在几种创建型模式之间怎么选

不止一种模式看起来都适用时，按下面的判断走：

```mermaid
flowchart TD
    START[需要一个对象] --> ONE{恰好只要<br/>一份共享实例？}
    ONE -->|是| SINGLE[单例，或 DI 的单例生命周期]
    ONE -->|否| FAMILY{多种彼此相关的<br/>产品类型？}
    FAMILY -->|是| AF[抽象工厂]
    FAMILY -->|否| COMPLEX{有很多可选的<br/>组装步骤？}
    COMPLEX -->|是| BUILD[生成器]
    COMPLEX -->|否| COPY{复制现有实例<br/>更划算？}
    COPY -->|是| PROTO[原型]
    COPY -->|否| FM[工厂方法]
```

模式可以叠在一起用。Afire 的 `UiSystem`（单例）选定一个 `IUiBackend`，后者再暴露 `IUiControlsFactory`（抽象工厂）。CubelythicDB 的 `CubelythicDbEngine.CreateDefault()`（工厂方法）把 `NoOpSpillWriter.Instance`（单例）接进引擎的对象图。

## 反模式：伪装成工厂的服务定位器

```csharp
var renderer = ServiceLocator.Get<IMarkdownRenderer>(); // hides dependencies
```

服务定位器（Service Locator）看起来像工厂，依赖方向却反了：调用方伸手去一个全局登记处里取东西，而不是在自己的构造函数上声明需要什么。依赖因此从构造函数里消失，测试变得困难，调用图也无法再靠静态阅读追下去。

**优先使用构造函数注入。** 工厂放在组合根（`CubelythicDbEngine.CreateDefault`、MDWeb 的 DI 注册、Afire 的 `Engine.cpp` 启动过程），或者放在调用方明确依赖的接口后面（`DiagramSurface` 上的 `IDiagramNodePresenterFactory`）。

MDWeb 对 `IMarkdownRenderer` 这类服务使用的是 DI 的单例*生命周期*——这**不是** GoF 的单例。容器在一个作用域里持有一份实例；拿到它靠的是构造函数参数，不是 `Class.Instance`。审查代码时要把这个区别讲明白。

## 反模式：业务逻辑里四处散落的 `new`

```csharp
// scattered through handlers
var pipeline = new MarkdownPipelineBuilder().UseAdvancedExtensions()...Build();
var shape = new BoxShape2D(ComputeAabb(owner, collider));
```

构造若需要领域知识（从碰撞体算出世界空间的 AABB，按输出渠道挑选 Markdig 扩展集），这些知识属于工厂或生成器，不该在每个调用点各抄一份。

## 在真实项目里会看到

- **启动阶段 / 组合根**——`Program.cs`、`Engine.cpp`、`CubelythicDbEngine.CreateDefault()`：对象图在这里接好
- **插件或后端切换**——选择 UI 工具包、选择 Markdown 渲染器、注入溢写器
- **测试替身**——`NoOpSpillWriter.Instance`、假的 `IDiagramNodePresenterFactory`、无界面运行的 `DearImguiControlsFactory`
- **生成出来的代码**——LightMapper 会发出单例映射器；那个源生成器本身就在充当工厂
- **静态便利 API**——`Mesh::CreateUnitCube()`、`SastrugiValidators.Email()`：构造方式稳定、返回的又是抽象时，这样可以接受

## 常见错误

| 错误 | 为什么会伤到代码 | 更好的做法 |
|---------|--------------|-----------------|
| 把每个静态方法都叫成“工厂” | 词汇被稀释，结构上的意图被看丢 | “工厂方法”留给那些返回接口、并把不平凡的构造包起来的创建者 |
| 把每个链式 API 都叫成“生成器” | `NavigationBuilder` 可能是在遍历，不是在组装 | 要找的是复杂产品，外加 `Build()` 处的校验关口 |
| 图方便就上单例 | 全局状态藏起来，测试还会撞上顺序依赖 | 用 DI 的单例生命周期，再显式注入 |
| 把不同产品族混在一起 | Afire 的按钮配上 ImGui 的面板 | 在后端这一层划出抽象工厂的边界 |
| 该深拷贝时只做了浅拷贝 | 哈希表里共享着可变数组 | 像 CubelythicDB 那样，对组合键提供明确的 `DeepClone()` |

## 值得了解的现代做法

| 做法 | 它在什么场合接替创建型模式 |
|----------|--------------------------------------|
| **DI 容器**（`AddSingleton`、`AddTransient`） | 管理生命周期，而不用静态 `Get()` |
| **源生成器**（LightMapper） | 在编译期发出工厂或注册表 |
| **主构造函数与 record** | 生成器组装完成之后，产品本身简单且不可变 |
| **函数式工厂**（`Func<T>`） | 在 DI 里推迟创建；这不是一个模式名字，而是一种机制 |

这些做法没有换掉那些*想法*，它们是同一组解耦目标的实现方式。

## 下一章

[单例（Singleton）→](02-singleton-chi.md)
