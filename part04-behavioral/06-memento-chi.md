---
title: 备忘录
order: 6
---

# 备忘录

**意图：** 封装保持原样，对象仍能把当时的内部状态交到外面存着，以后再按这份记录回到那个时候。

## 行为问题：保存状态，又不打破封装

撤销、存档、检查点和崩溃恢复，都需要复杂对象图的**快照**。朴素做法把内部亮出来：每个私有字段都配公开 getter，对还活着的实体做 JSON 序列化，或者用友元类伸进组件里面。那会把持久化格式耦合到运行时类型上，重构就变得危险——任何一个字段改名，存档就坏。

**备忘录（Memento）**把角色拆开：

- **原发者（Originator）**知道怎样产出一份快照，也知道怎样把它吃回去（捕获 / 恢复钩子）。
- **备忘录**持有快照数据——对局外人来说，最好是不透明的。
- **看管者（Caretaker）**存放这些备忘录，并决定何时保存、何时恢复——不去检查备忘录里面是什么。

看管者可以把备忘录堆成栈来做撤销；只有原发者这个类才解释快照里的字节或记录。

---

## 四人组（GoF）参与者 → Afire 的场景序列化

| GoF 角色 | Afire 的类 | 持有的状态 | 谁调用谁 |
|----------|-------------|------------|----------------|
| **原发者** | `GameWorld` 里活着的 `GameObject`，以及挂在上面的 `GameComponent` | 运行时的变换、网格、物理、生命值…… | 捕获时被序列化器查询；恢复时被改写 |
| **备忘录** | `SceneDocument`、`ComponentRecord`、实体头 | 序列化后的文本或二进制结构——没有活指针 | 由 `SceneSerializer` 产出；由 `SceneDeserializer` 消费 |
| **看管者** | `SceneSerializer`、`SceneDeserializer`、编辑器的保存 / 加载、文件 I/O | 路径字符串、可选的过滤器 | 编排捕获、写入、读取、应用；不解析组件载荷 |
| **策略（Strategy）辅助** | 每种 `ComponentKind` 一个 `IComponentSnapshotHandler` | 无状态的处理者 | 注册表按组件类型分发捕获和恢复 |

```mermaid
flowchart LR
    subgraph Live["运行中的实体组件系统（ECS，原发者）"]
        GW[GameWorld]
        GO[GameObject 与组件]
    end

    subgraph MementoBox["备忘录（不透明快照）"]
        DOC[SceneDocument]
        REC[ComponentRecord 条目]
    end

    subgraph CaretakerBox["看管者"]
        SER[SceneSerializer]
        DES[SceneDeserializer]
        FILE[(.afirescene 场景文件)]
    end

    GW --> GO
    SER -->|Capture| DOC
    DOC --> REC
    SER -->|WriteToFile| FILE
    FILE -->|ReadFromFile| DES
    DES -->|Apply| GW
```

---

## 示例 1：Afire —— 场景序列化

Afire 的编辑器和运行时从文本**场景文档**加载场景，模拟时用的是 ECS 实体。序列化就是引擎尺度上的备忘录：活着的世界是原发者；文档是备忘录；序列化器和反序列化器是看管者。

### SceneSerializer（看管者——捕获一侧）

公开 API：

```cpp
class SceneSerializer {
public:
    explicit SceneSerializer(const ComponentSnapshotRegistry& registry = ...);

    SceneDocument Capture(
        const GameWorld& world,
        const SceneCaptureContext& ctx,
        const std::function<bool(const GameObject*)>& includeEntity) const;

    bool WriteToFile(const SceneDocument& document, const char* path) const;
    bool WriteToString(const SceneDocument& document, Utf8String& out) const;
private:
    const ComponentSnapshotRegistry& registry;
};
```

**状态：** 对 `ComponentSnapshotRegistry` 的引用（策略注册表——不是快照数据本身）。

**行为：**

1. 遍历 `GameWorld` 里符合 `includeEntity` 谓词的实体。
2. 对每个 `GameObject`，按确定的捕获顺序走已经注册的组件种类（实现里的 `kCaptureOrder` 数组——Transform 在 Mesh 之前，Mesh 在 Material 之前，依此类推）。
3. 对每个在场的组件，向注册表要 `IComponentSnapshotHandler`，再调用 `TryCapture`。
4. 把 `ComponentRecord` 条目追加进 `SceneDocument`。
5. 把头部行（名称、资源根、场景 UID）和实体块写到文件或字符串里。

看管者**从不**直接去读网格顶点或碰撞体半径——领域知识由那些处理者来编码。

### SceneDeserializer（看管者——恢复一侧）

```cpp
class SceneDeserializer {
public:
    bool ReadFromFile(const char* path, SceneDocument& out) const;
    bool Apply(const SceneDocument& document, GameWorld& world, const SceneApplyContext& ctx, ...) const;
};
```

**应用的顺序：**

1. 把文档解析成内存里的备忘录结构。
2. 为每条实体记录创建 `GameObject` 实例。
3. 对每条 `ComponentRecord`，注册表找到处理者，再由 `TryRestore` 把组件状态挂上去。
4. 等组件就位，再链接父子层次（变换层次依赖稳定的实体 id）。

部分失败时的政策：若某一个实体失败，已经成功创建的对象可以留下来——看管者把这一点写明了；用户可能得手工清理。

### IComponentSnapshotHandler（原发者的委托 / 策略）

每种组件类型自己实现捕获和恢复，而不把序列化器胀大：

```cpp
class IComponentSnapshotHandler {
public:
    virtual ComponentKind GetKind() const noexcept = 0;
    virtual bool TryCapture(const GameObject& owner, const SceneCaptureContext& ctx,
                            ComponentRecord& out) const = 0;
    virtual bool TryRestore(GameObject& owner, const ComponentRecord& record,
                            GameWorld& world, const SceneApplyContext& ctx) const = 0;
};
```

**源码里的说明：** 这些实现是**无状态的策略对象**。这符合开闭原则（OCP）：新的组件种类等于新的处理者类再加一条注册表条目，而不是一个 5000 行的序列化器 switch。

**SceneCaptureContext / SceneApplyContext** 持有可选的回调（解析网格资源路径、把异步资源加载往后推）。上下文对象给捕获和恢复做参数，而不把状态存在处理者里面。

### ComponentSnapshotRegistry

把 `ComponentKind` 映射到处理者指针。**状态：** 启动时建好的注册表。**谁来调用：** 序列化器和反序列化器，针对每一条记录。

---

## 时序走读：从编辑器保存场景

```mermaid
sequenceDiagram
    participant Ed as 场景编辑器
    participant Ser as SceneSerializer
    participant Reg as ComponentSnapshotRegistry
    participant H as TransformSnapshotHandler
    participant Doc as SceneDocument
    participant FS as 文件系统

    Ed->>Ser: Capture(world, ctx, includeAll)
    loop 每个 GameObject
        Ser->>Reg: ComponentKind::Transform 的处理者
        Reg->>H: TryCapture(owner, ctx, record)
        H->>Doc: 追加 ComponentRecord
    end
    Ed->>Ser: WriteToFile(doc, "level.afirescene")
    Ser->>FS: 文本行：H/E/C 记录
```

## 时序走读：把场景载入游玩模式

```mermaid
sequenceDiagram
    participant RT as 运行时启动
    participant Des as SceneDeserializer
    participant Doc as SceneDocument
    participant Reg as ComponentSnapshotRegistry
    participant W as GameWorld

    RT->>Des: ReadFromFile(path, doc)
    RT->>Des: Apply(doc, world, ctx)
    Des->>W: 为每个实体 CreateGameObject
    loop 每条 ComponentRecord
        Des->>Reg: GetHandler(kind)
        Reg-->>Des: IComponentSnapshotHandler
        Des->>W: 在 owner 上 TryRestore
    end
    Des->>W: 链接父子索引
```

---

## 备忘录与原型

| 备忘录 | 原型（Prototype） |
|---------|-----------|
| 为了撤销或保存而做的外部快照 | 克隆活着的对象，得到一个**新**实例 |
| 看管者存放一份不透明的文档 | 客户在原发者上调用 `Clone()` |
| Afire 的 `.afirescene` 场景文件 | CubelythicDB 在键上做 `DeepClone` |
| 时间这一维：以后把**同一个**实体身份恢复回来 | 空间这一维：复制一份，用来分叉 |

场景保存是**恢复进**一个世界（这个世界可能是空的）；原型是**另造一个**对象，并带上复制过来的状态。

---

## 遗留的碰撞体快照

Afire 的物理碰撞体暴露 `FromLegacySnapshot` / `ToLegacySnapshot`——这是 API 版本之间的**迁移备忘录**。做法相同：一块不透明的数据，由原发者知道怎么解释；工具去转换旧文件，而不必把还在跑的玩法代码路径一起升级。

---

## 撤销 / 重做（编辑器以后的功能）

交互式撤销会使用**同一份** `SceneDocument` 备忘录：

1. 每一次编辑，看管者把 `Capture(world)` 压上撤销栈。
2. 撤销时弹出备忘录，对世界做 `Apply`（或按差异来优化）。
3. 重做栈保存朝前的那些备忘录。

当前代码库强调的是**保存 / 加载**，而不是交互式撤销——看管者的角色是文件 I/O 和启动引导，不是按键级的撤销栈。模式相同；变的只是看管者的政策。

---

## 封装边界

| 看管者可以知道的 | 看管者不得知道的 |
|-------------------------|------------------------------|
| 文件路径、文档头部 | 网格缓冲区怎样布局 |
| 何时捕获、何时应用 | `HealthComponent` 怎样把浮点数编码进去 |
| 包含或排除实体的过滤器 | 材质着色器的参数名 |

处理者把每种组件的编码包起来；组件各自演化的时候，文档格式仍然保持稳定。

---

## 取舍

| 收益 | 代价 |
|---------|------|
| 增加组件时不必重写序列化器 | 注册表得有纪律 |
| 对大多数代码，备忘录是不透明的 | 调试存档需要格式文档 |
| 处理者可以单独测试 | 完整场景的往返测试很重 |
| 经 ApplyContext 把异步资源往后推 | 部分 Apply 失败会留下一个混杂的世界 |

**替代做法：** 把公开的数据传输对象（DTO）整场景序列化成 JSON（赶工很快，封装就破了）；实体流式数据库；命令溯源（command sourcing：存下的是编辑，不是快照——在撤销这件事上和备忘录互补）。

---

## 下一章

[观察者（Observer） →](07-observer-chi.md)
