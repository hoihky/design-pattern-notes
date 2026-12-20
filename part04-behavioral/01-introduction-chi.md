---
title: 行为型模式导论
order: 1
---

# 行为型模式导论

结构型模式（第 3 部分）回答**类怎样接到一起**。创建型模式（第 2 部分）回答**对象怎样被生出来**。行为型模式问的是另一件事：**对象在运行时彼此交谈，究竟发生什么**——谁决定算法，谁通知谁，控制流怎样穿过一条工作流，又不把每个类拧成一团死死耦住的结。

行为型模式关心对象之间的**算法，以及职责如何分派**。它们通常不引入新的关系种类（像组合（Composite）或适配器（Adapter）那样）。它们重组的是*通信*：把发送方和接收方拆开，把会变的部分收成可以互换的方案，把协调收到一处，或者把由状态驱动的行为写明白。

## 行为型模式要对付的核心问题

多数行为型模式都在处理下面这些反复出现的张力里的一种或几种：

| 问题 | 没有模式时的症状 | 对应的模式 |
|---------|---------------------------|----------------|
| **耦合** | 类 A 直接调用 B、C、D；每加一个功能都要改 A | 中介者（Mediator）、命令（Command） |
| **算法变体** | 渲染、过滤、导出靠巨大的 `switch` 或 `if/else` | 策略（Strategy）、模板方法（Template Method） |
| **通知** | 主题自己维护一份手写的订阅者名单；泄漏和顺序缺陷不断出现 | 观察者（Observer） |
| **状态转移** | 枚举加 switch 无界膨胀；进入和退出逻辑散落各处 | 状态（State） |
| **请求路由** | 一个对象必须逐个试若干处理者；或者一条管道必须按顺序跑完 | 责任链（Chain of Responsibility） |
| **遍历与操作** | 暴露内部集合会打破封装；或者每加一种操作就要改每一种节点类型 | 迭代器（Iterator）、访问者（Visitor） |
| **撤销 / 快照** | 调用方伸进私有字段去保存状态 | 备忘录（Memento） |

后面各章把每一个四人组（GoF）模式对应到**本仓库里的真实代码**。目标不是背 UML 方框，而是认出行为问题*什么时候*出现，以及*哪一种*协作形状能把它干净地解开。

## 第 4 部分里的模式

| 模式 | 焦点 | 它要回答的首要问题 |
|---------|-------|----------------------------|
| 责任链 | 把请求沿着处理者链传递 | 「谁有机会处理这个请求——并且按什么顺序？」 |
| 命令 | 把一次请求封装成对象 | 「我怎样把一个动作表示成可以排队、记日志或路由的数据？」 |
| 迭代器 | 顺序访问，但不暴露结构 | 「我怎样走完一个集合，却不必知道它是列表、树，还是一批数据？」 |
| 中介者 | 把复杂的通信集中起来 | 「N 个对象怎样协调，又不必互相持有 N² 条直接引用？」 |
| 备忘录 | 捕获并恢复状态 | 「我怎样给内部状态做快照，又不打破封装？」 |
| 观察者 | 一对多的依赖通知 | 「某件事变化时，依赖方怎样作出反应？」 |
| 状态 | 内部状态一变，行为跟着变 | 「我怎样用多态的生命周期钩子换掉枚举 switch？」 |
| 策略 | 可以互换的算法 | 「我怎样在运行时换算法，又不用改客户？」 |
| 模板方法 | 带子类钩子的算法骨架 | 「哪些步骤是固定工作流，哪些步骤会变？」 |
| 访问者 | 在不改节点类的前提下对结构做操作 | 「我怎样在一棵稳定的树上加一种新操作，又不用改每一个节点？」 |

## 行为型模式在真实系统里怎样叠在一起

生产代码很少单独使用一种模式。本仓库里最丰富的例子，是把行为型模式**叠**起来：

```mermaid
flowchart TB
    subgraph ImgKit["ImgKit 图像 API"]
        CTRL[ImagesController] -->|SendAsync 命令| MED[IMediator]
        MED --> MW[ElapsedRequestLoggingMiddleware]
        MW --> H[ApplyFilterHandler]
        H --> TM[ImageProcessingHandlerBase.ProcessAsync]
        TM --> ST[IImageFilterStrategy.Apply]
    end

    subgraph LightMediator["LightMediator 示例 API"]
        OC[OrdersController] -->|SendAsync| MED2[Mediator]
        MED2 --> COH[CreateOrderHandler]
        OC -->|PublishAsync| NP[SequentialNotificationPublisher]
        NP --> NH[OrderCreatedLogHandler]
    end
```

**ImgKit** 在一次缩放请求上的层次是：**命令**（HTTP 正文变成一条 `ResizeImageCommand`），**中介者**（正好路由到一个处理者），**责任链**（日志中间件包住处理者），**模板方法**（`ProcessAsync` 掌管 I/O 和线程），以及可选的**策略**（变换钩子里面的滤镜 / 增强族）。

**LightMediator 示例**在创建订单时：**命令**（`CreateOrderCommand`），**中介者**（`SendAsync`），然后是借**中介者通知**实现的**观察者**（`PublishAsync` 加上 `OrderCreatedLogHandler`）。通知怎样扇出，本身还可以用**策略**换掉（`SequentialNotificationPublisher` 对比 `ParallelNotificationPublisher`）。

理解行为型模式，就是认出这些**层次**：传输（HTTP / UI）→ 消息对象（命令 / 通知）→ 协调者（中介者 / 管道）→ 算法（策略 / 状态 / 模板钩子）。

## 行为型模式最丰富的项目

这些仓库会反复出现，因为它们用清楚的边界同时操练多种模式：

1. **LightMediator** —— 中介者、命令、链（中间件）、观察者（通知）。这个库*就是*一套行为型模式工具箱：`IRequest` / `IRequestHandler`、`IRequestMiddleware`、`INotification` / `INotificationHandler`，以及 `Mediator.SendCore` 把中间件收成洋葱。

2. **MDWeb** —— 链（站点生成管道）、策略（Markdown 渲染器、模板引擎、导出器）。每一个构建步骤都是一个 `IGenerationStep`，去改写共享的 `SiteContext`；选哪一个渲染器，是注入进来的策略。

3. **Afire** —— 状态（`FsmStateMachine`）、策略（碰撞体烘焙、组件快照处理者）、备忘录（`SceneSerializer` / `SceneDocument`）、观察者（实体组件系统 ECS 里的 `EmitSignal` / `OnSignal`）。玩法和工具共用同一套行为词汇。

4. **ImgKit** —— 命令、策略、模板方法、链（中间件）。从多部分（multipart）上传一直走到 PillowNet 变换，横切关注点放在基类处理者里。

5. **SastrugiUI** —— 访问者（`IFilterNodeVisitor`）、命令（模型-视图-视图模型 MVVM 里的 `ICommand`）、观察者（滤镜节点上的 `INotifyPropertyChanged`）。滤镜树是组合 + 访问者 + 数据绑定。

## 四人组词汇与现代框架

四人组的目录早于 ASP.NET Core、MVVM 和 ECS 游戏引擎。现在的名字不一样；协作关系常常对得上：

| GoF 术语 | 本仓库里的现代对应物 |
|----------|------------------------------|
| 命令 | `IRequest<TResponse>`、UI 的 `ICommand`、ImgKit 的 `*Command` 记录 |
| 调用者（Invoker） | `IMediator.SendAsync`、Avalonia 按钮绑定 |
| 接收者（Receiver） | `IRequestHandler`、`ApplyFilterHandler`、视图模型上的动作 |
| 具体中介者（ConcreteMediator） | `LightMediator.Mediator` |
| 同事（Colleague） | 处理者与中间件——它们从不直接互相引用 |
| 主题（Subject） / 观察者 | `INotification` 加上处理者；`INotifyPropertyChanged`；`GameObject::EmitSignal` |
| 上下文（Context，状态模式） | 持有 `current` 状态 id 的 `FsmStateMachine` |
| 策略 | `IMarkdownRenderer`、`IImageFilterStrategy`、`IComponentSnapshotHandler` |

读源码时，先对应**角色**（谁发起、谁执行、共享的是哪一份状态），再把类名对到模式标签上。

## 阅读顺序

第 4 部分沿着一条实用的弧线展开：

1. **责任链**和**命令** —— 给工作路由，并把工作封装起来（管道、中间件、请求）。
2. **迭代器**和**中介者** —— 遍历，以及集中起来的协调。
3. **备忘录**和**观察者** —— 快照，以及反应式更新。
4. **状态**和**策略** —— 随时间改变的行为，对比在某一时刻选定的算法。
5. **模板方法**和**访问者** —— 带钩子的固定骨架，对比在稳定结构上增加新操作。

每一章都包含时序走读、参与者表，以及扎在上述项目里的取舍。

## 下一章

[责任链 →](02-chain-of-responsibility-chi.md)
