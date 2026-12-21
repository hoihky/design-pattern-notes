---
title: 应用架构导论
order: 1
---

# 应用架构导论

本书第 1 至第 5 部分讲的是**类这一级**的设计：SOLID 原则，以及那些塑造单个类型、小范围协作的 GoF 模式。第 6 部分往上走一步，进入**应用架构**——整套系统怎样划层，怎样把界面和后端的职责拆开，以及用户的意图怎样在代码里被送到该去的地方。

当今 .NET 和跨平台应用里，有三种组织方式最常见。**模型-视图-视图模型（MVVM）** 把界面标记和屏幕上的状态拆开，逻辑可以不启动界面就测。**整洁架构（Clean Architecture）** 让源码依赖朝内，指向稳定的领域代码，界面和存储留在外面。**命令查询职责分离（CQRS）** 在应用边界把“改数据”和“查数据”分成两种消息，各自走自己的处理器。

| 模式 | 它主要回答的问题 | 本书里最贴切的例子 |
|---------|------------------|----------------------------|
| **MVVM** | 界面怎样保持可测试，又不和业务逻辑缠在一起？ | SastrugiUI、Spark Studio |
| **整洁架构** | 依赖怎样朝内，指向稳定的领域代码？ | MDWeb、ImgKit、CubelythicDB |
| **CQRS** | 在应用边界上，怎样把读和写拆开？ | LightMediator、ImgKit、CubelythicDB |

这三者不是互相替换的关系。一个真实产品往往**三种一起用**：

```mermaid
flowchart TB
    subgraph presentation [表现层]
        VIEW[视图 XAML]
        VM[视图模型]
    end
    subgraph application [应用层 - 整洁架构]
        MED[IMediator]
        CMD[命令处理器]
        QRY[查询处理器]
    end
    subgraph domain [领域 / 核心]
        PORTS[端口与模型]
    end
    subgraph infra [基础设施]
        DB[(存储)]
        API[外部服务]
    end
    VIEW -->|绑定| VM
    VM -->|SendAsync| MED
    MED --> CMD
    MED --> QRY
    CMD --> PORTS
    QRY --> PORTS
    PORTS --> DB
    PORTS --> API
```

**Spark Studio**（Afire 引擎的 Avalonia 编辑器）把这套叠法摆了出来：`MainWindowViewModel` 绑到 XAML，通过 `IMediator` 调用用例，并依赖在组合根里注册好的服务——上面是 MVVM，底下是整洁架构，消息经 LightMediator 传递，风格接近 CQRS。

## 第 6 部分和前面各部分的关系

| 前面的概念 | 和应用架构怎么接上 |
|-----------------|-------------------------------------|
| **命令**（第 4 部分） | CQRS 的命令，就是放到应用层的命令模式 |
| **中介者**（第 4 部分） | CQRS 的分发中枢——`IMediator.SendAsync` |
| **观察者**（第 4 部分） | MVVM 的 `INotifyPropertyChanged`，加上 CQRS 的 `INotification` |
| **外观**（第 3 部分） | 整洁架构的组合根（`SiteGenerator`、`CubelythicDbEngine`） |
| **依赖倒置原则（DIP）**（第 1 部分） | 依赖规则*就是*整洁架构的核心约束 |
| **策略**（第 4 部分） | 层边界上可替换的渲染器、图像滤镜、SQL 导出器 |

## 这里不讲什么

- **微服务**——这些项目都是进程内的库和应用
- **事件溯源**——这里的 CQRS 用处理器和存储，不用事件日志
- **完整的领域驱动设计**——没有聚合根，也没有限界上下文的映射练习

重点是**能落地的分层和消息传递**，你今天就能在本地仓库里打开看。

## 第 6 部分的章节

1. [MVVM 基础](02-mvvm-fundamentals-chi.md) — 模型、视图、视图模型各自的角色，以及数据绑定
2. [SastrugiUI 中的 MVVM](03-mvvm-sastrugiui-chi.md) — 控件库里的筛选编辑器、表单、行模型
3. [应用规模的 MVVM](04-mvvm-spark-studio-chi.md) — Spark Studio 的外壳、依赖注入、中介者集成
4. [整洁架构基础](05-clean-architecture-chi.md) — 同心环、依赖规则、端口与适配器
5. [整洁架构实践](06-clean-architecture-projects-chi.md) — MDWeb、ImgKit、CubelythicDB、Afire
6. [命令查询职责分离（CQRS）基础](07-cqrs-fundamentals-chi.md) — 命令、查询、通知，以及读写分离
7. [用 LightMediator 与 ImgKit 实践 CQRS](08-cqrs-practice-chi.md) — 端到端的处理器流程
8. [CubelythicDB 中的存储层 CQRS](09-cqrs-cubelythicdb-chi.md) — 没有中介者时的追加与执行
9. [组合 MVVM、整洁架构与 CQRS](10-combining-architecture-chi.md) — 全栈做法

## 下一章

[MVVM 基础 →](02-mvvm-fundamentals-chi.md)
