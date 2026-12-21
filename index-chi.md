---
title: 设计模式与 SOLID 实践
order: 0
---

# 设计模式与 SOLID 实践

这本电子书用七个开源项目里的真实代码来讲 **SOLID 原则**和 **GoF 设计模式**。这些不是课堂玩具，而是可以研读、扩展、拿去交付的生产架构。

## 这本书写给谁

- 叫得出模式的名字，却不知道怎么用进真实系统的开发者
- 用 C# 和 C++ 编写库、引擎和应用框架的工程师
- 正在维护或扩展本书所引用项目的人

## 预备知识

- 能读 C# 和 C++（例子两种都有）
- 面向对象基础：接口、继承、多态、依赖注入
- 熟悉至少一个参考项目会有帮助，但不是必须

## 参考项目

每一章的例子都取自下面这些仓库。

| 项目 | 语言 | 在本书中的角色 |
|---------|----------|-------------------|
| **[MDWeb](https://github.com/hoihky/MDWeb)** | C# | 静态站点生成器——流水线、组合、建造者、策略 |
| **[Afire](https://github.com/hoihky/AfireGame)** | C++ | 游戏引擎——抽象工厂、状态、外观、备忘录 |
| **[SastrugiUI](https://github.com/hoihky/SastrugiUI)** | C# | Avalonia 界面工具包——访问者、组合、适配器 |
| **[CubelythicDB](https://github.com/hoihky/CubelythicDB)** | C# | 列式查询引擎——编译与执行分责（单一职责）、原型 |
| **[ImgKit](https://github.com/hoihky/imgkit)** | C# | 图像处理 API——命令、策略、模板方法 |
| **[LightMediator](https://github.com/hoihky/lightmediator)** | C# | 进程内中介者——中介者、命令、职责链 |
| **[LightMapper](https://github.com/hoihky/lightmapper)** | C# | 源码生成的对象映射器——依赖倒置、外观、适配器 |

## 六个部分

| 部分 | 章节数 | 主题 |
|------|----------|--------|
| **第 1 部分——SOLID 原则** | 7 | 单一职责（SRP）、开闭（OCP）、里氏替换（LSP）、接口隔离（ISP）、依赖倒置（DIP）、陷阱、项目纵览 |
| **第 2 部分——创建型模式** | 6 | 单例、工厂方法、抽象工厂、生成器、原型 |
| **第 3 部分——结构型模式** | 8 | 适配器、桥接、组合、装饰器、外观、享元、代理 |
| **第 4 部分——行为型模式** | 11 | 责任链、命令、迭代器、中介者、备忘录、观察者、状态、策略、模板方法、访问者 |
| **第 5 部分——组合模式** | 7 | MDWeb 流水线、Afire 分层、ImgKit 技术栈、SastrugiUI 过滤器编辑器、CubelythicDB 引擎、跨库整合 |
| **第 6 部分——应用架构** | 10 | 模型-视图-视图模型（MVVM）、整洁架构（Clean Architecture）、命令查询职责分离（CQRS），以及它们在真实项目里如何叠在一起 |

```mermaid
flowchart TB
    SOLID[第 1 部分 SOLID] --> CREATE[第 2 部分 创建型]
    CREATE --> STRUCT[第 3 部分 结构型]
    STRUCT --> BEHAVE[第 4 部分 行为型]
    BEHAVE --> COMBINE[第 5 部分 组合]
    COMBINE --> ARCH[第 6 部分 架构]
```

## 学习路径

### 第 1 部分——SOLID 原则

1. [SOLID 导论](part01-solid/01-introduction-chi.md)
2. [单一职责原则（SRP）](part01-solid/02-single-responsibility-chi.md)
3. [开闭原则（OCP）](part01-solid/03-open-closed-chi.md)
4. [里氏替换原则（LSP）](part01-solid/04-liskov-substitution-chi.md)
5. [接口隔离原则（ISP）](part01-solid/05-interface-segregation-chi.md)
6. [依赖倒置原则（DIP）](part01-solid/06-dependency-inversion-chi.md)
7. [实践中的 SOLID——陷阱与项目纵览](part01-solid/07-solid-in-practice-chi.md)

### 第 2 部分——创建型模式

1. [创建型模式导论](part02-creational/01-introduction-chi.md)
2. [单例（Singleton）](part02-creational/02-singleton-chi.md)
3. [工厂方法（Factory Method）](part02-creational/03-factory-method-chi.md)
4. [抽象工厂（Abstract Factory）](part02-creational/04-abstract-factory-chi.md)
5. [生成器（Builder）](part02-creational/05-builder-chi.md)
6. [原型（Prototype）](part02-creational/06-prototype-chi.md)

### 第 3 部分——结构型模式

1. [结构型模式导论](part03-structural/01-introduction-chi.md)
2. [适配器（Adapter）](part03-structural/02-adapter-chi.md)
3. [桥接（Bridge）](part03-structural/03-bridge-chi.md)
4. [组合（Composite）](part03-structural/04-composite-chi.md)
5. [装饰器（Decorator）](part03-structural/05-decorator-chi.md)
6. [外观（Facade）](part03-structural/06-facade-chi.md)
7. [享元（Flyweight）](part03-structural/07-flyweight-chi.md)
8. [代理（Proxy）](part03-structural/08-proxy-chi.md)

### 第 4 部分——行为型模式

1. [行为型模式导论](part04-behavioral/01-introduction-chi.md)
2. [责任链（Chain of Responsibility）](part04-behavioral/02-chain-of-responsibility-chi.md)
3. [命令（Command）](part04-behavioral/03-command-chi.md)
4. [迭代器（Iterator）](part04-behavioral/04-iterator-chi.md)
5. [中介者（Mediator）](part04-behavioral/05-mediator-chi.md)
6. [备忘录（Memento）](part04-behavioral/06-memento-chi.md)
7. [观察者（Observer）](part04-behavioral/07-observer-chi.md)
8. [状态（State）](part04-behavioral/08-state-chi.md)
9. [策略（Strategy）](part04-behavioral/09-strategy-chi.md)
10. [模板方法（Template Method）](part04-behavioral/10-template-method-chi.md)
11. [访问者（Visitor）](part04-behavioral/11-visitor-chi.md)

### 第 5 部分——在真实系统里组合模式

1. [模式组合导论](part05-combining/01-introduction-chi.md)
2. [MDWeb 流水线架构](part05-combining/02-mdweb-pipeline-chi.md)
3. [Afire 游戏引擎分层](part05-combining/03-afire-engine-chi.md)
4. [ImgKit 全栈命令查询职责分离（CQRS）](part05-combining/04-imgkit-stack-chi.md)
5. [SastrugiUI 过滤编辑器（组合 + 访问者）](part05-combining/05-sastrugiui-filter-editor-chi.md)
6. [CubelythicDB 查询引擎的组合](part05-combining/06-cubelythicdb-engine-chi.md)
7. [为真实问题选择模式](part05-combining/07-choosing-patterns-chi.md)

### 第 6 部分——应用架构

1. [应用架构导论](part06-architecture/01-introduction-chi.md)
2. [模型-视图-视图模型（MVVM）基础](part06-architecture/02-mvvm-fundamentals-chi.md)
3. [SastrugiUI 中的模型-视图-视图模型（MVVM）](part06-architecture/03-mvvm-sastrugiui-chi.md)
4. [应用规模的模型-视图-视图模型（MVVM）——Spark Studio](part06-architecture/04-mvvm-spark-studio-chi.md)
5. [整洁架构（Clean Architecture）基础](part06-architecture/05-clean-architecture-chi.md)
6. [整洁架构实践](part06-architecture/06-clean-architecture-projects-chi.md)
7. [命令查询职责分离（CQRS）基础](part06-architecture/07-cqrs-fundamentals-chi.md)
8. [用 LightMediator 与 ImgKit 实践 CQRS](part06-architecture/08-cqrs-practice-chi.md)
9. [CubelythicDB 中的存储层 CQRS](part06-architecture/09-cqrs-cubelythicdb-chi.md)
10. [组合 MVVM、整洁架构与 CQRS](part06-architecture/10-combining-architecture-chi.md)

## 如何构建本书

本书用 Markdown 写成，由 **MDWeb**（参考项目之一）渲染。构建命令见 [README-chi.md](README-chi.md)。
