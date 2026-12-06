# Lesson 002 — GAS 的模块组成与依赖关系

> Phase 01 · 基础概念与架构 · 教材 v2 · 2026-12-06  
> UE 5.8.4 / commit `f45729c0b6f097038e72b52d366a62baeca3275b`  
> 前置：[Lesson 001](001-why-gas.md)，UE C++ 基础。

## 1. 本课目标

第一课从游戏开发问题推导了 GAS 的核心概念。本课将进入引擎真实源码，回答 GAS 在 UE 中处于什么位置、依赖哪些模块、为什么 GameplayTags 和 GameplayTasks 可以不依赖 GAS 独立使用，以及模块加载与对象初始化的区别。

完成本课应能定位关键源码、读懂插件描述和构建规则的区别、画出三模块依赖与关键类继承关系，并解释 AbilitySystemGlobals 为什么不是模块一加载就必然存在。

本课采用 E1 静态源码分析；读取了八个插件/构建/入口文件以及四个关键类声明，未运行 UBT 或 UE，不将静态关系当成运行测试结果。以下配置表是实际读取内容的整理，示例代码为教学说明，非完整引擎实现。

## 2. 区分 System、Plugin、Module 和 Class

| 概念 | 职责 | 例子 |
| --- | --- | --- |
| System | 功能体系，概念层边界 | Gameplay Ability System |
| Plugin | 功能组织、分发、启用单位 | GameplayAbilities |
| Module | UE 的构建、链接和加载单位 | GameplayAbilities、GameplayAbilitiesEditor |
| Class | 具体 C++ 类型 | UAbilitySystemComponent |

一个 Plugin 可以包含多个 Module；一个 System 可以建立在多个 Plugin 或引擎原生模块之上。UE Module 不是 C++20 module 语言特性。插件启用不等于模块的所有 UObject 都已初始化。

## 3. 在源码树中定位 GAS

```text
Engine/
├── Plugins/
│   └── Runtime/
│       └── GameplayAbilities/
│           ├── GameplayAbilities.uplugin
│           └── Source/
│               ├── GameplayAbilities/
│               │   ├── GameplayAbilities.Build.cs
│               │   ├── Public/
│               │   └── Private/
│               └── GameplayAbilitiesEditor/
│                   └── GameplayAbilitiesEditor.Build.cs
└── Source/
    └── Runtime/
        ├── GameplayTags/
        │   └── GameplayTags.Build.cs
        └── GameplayTasks/
            └── GameplayTasks.Build.cs
```

这是本课相关文件的精简导航，并非完整文件清单。GameplayAbilities 位于引擎插件目录；GameplayTags 与 GameplayTasks 位于独立的引擎 Runtime 模块目录，并不是插件的内部子模块。

## 4. 阅读 GameplayAbilities.uplugin

源码：[GameplayAbilities.uplugin](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/GameplayAbilities.uplugin)。

| 描述字段 | 当前值 | 含义 |
| --- | --- | --- |
| FriendlyName | Gameplay Abilities | 插件显示名称 |
| EnabledByDefault | false | 插件自身声明默认不启用 |
| CanContainContent | false | 插件不作为内容资产容器 |
| IsBetaVersion | false | 描述符未标记 Beta |
| Runtime Module | GameplayAbilities | 运行时模块 |
| UncookedOnly Module | GameplayAbilitiesEditor | 非 Cooked 环境的开发模块 |
| LoadingPhase | 两者均为 PreDefault | 模块加载阶段配置 |

UncookedOnly 是描述符中的真实类型，不应误写为 Editor。EnabledByDefault=false 也不代表其他插件依赖或项目配置不能启用它。

插件描述符还声明四个插件依赖：EngineAssetDefinitions、GameplayTagsEditor、Niagara、DataRegistry。

| 依赖插件 | 相关方向 |
| --- | --- |
| EngineAssetDefinitions | 编辑器资产定义 |
| GameplayTagsEditor | Tag 编辑工具 |
| Niagara | GameplayCue 特效相关 |
| DataRegistry | 数据注册系统 |

表中的相关方向是对功能的说明，不代表已追踪每一个使用点。最重要的是区分三件事：

- .uplugin 的 Plugins 声明插件依赖及启用关系。
- .Build.cs 的依赖声明服务于模块构建/链接与公开接口。
- LoadingPhase 指定模块的加载阶段，不保证特定运行时对象已创建。

## 5. 三个核心模块的实际依赖关系

依据以下三个 Build.cs：

- [GameplayAbilities.Build.cs](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/GameplayAbilities.Build.cs)
- [GameplayTags.Build.cs](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Source/Runtime/GameplayTags/GameplayTags.Build.cs)
- [GameplayTasks.Build.cs](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Source/Runtime/GameplayTasks/GameplayTasks.Build.cs)

```mermaid
flowchart TD
    Game["Game Module / Combat System"] --> GAS["GameplayAbilities"]
    GAS --> Tags["GameplayTags"]
    GAS --> Tasks["GameplayTasks"]
    GAS --> Base["Core / CoreUObject / Engine 等"]
    Tags --> Base
    Tasks --> Base
```

箭头是依赖方向；省略其他直接依赖及编辑器模块，不是完整 UE 拓扑。三模块之间的直接构建依赖矩阵：

| 依赖方 → 被依赖方 | GameplayAbilities | GameplayTags | GameplayTasks |
| --- | --- | --- | --- |
| GameplayAbilities | — | 有 | 有 |
| GameplayTags | 无 | — | 无 |
| GameplayTasks | 无 | 无 | — |

GameplayTasks.Build.cs 中的 GameplayTags 依赖候选只是注释，不是生效的构建依赖。不能把注释当成实际配置。

这一方向意味着 GameplayTags 和 GameplayTasks 可以服务于其他引擎或游戏系统，不需要了解 GameplayAbility、GameplayEffect 或 ASC。项目可以使用它们而不启用 GAS 插件。

## 6. GameplayTags：独立的语义系统

GameplayTags 提供层级化语义标识及查询。

| 类型 | 作用 |
| --- | --- |
| FGameplayTag | 单个语义标识 |
| FGameplayTagContainer | 一组 Tag |
| FGameplayTagQuery | 复杂 Tag 条件表达 |
| UGameplayTagsManager | 注册与管理 Tag 层级 |

例如，不启用 GAS 的装备或 AI 模块也可使用：

```text
Item.Weapon.Sword
Item.Weapon.Bow
Character.Faction.Enemy
Character.Faction.Friendly
Surface.Material.Wood
Surface.Material.Stone
AI.Behavior.Patrol
AI.Behavior.Combat
```

它们只是语义；装备、交互、AI 等系统各自决定如何消费这些标识。项目自己的模块需要声明适当的 GameplayTags 构建依赖，不需要因为使用 FGameplayTagContainer 而启用 GameplayAbilities。

上一课的霸体来源计数则属于 GAS 的状态管理层。需要区分通用 Tag 表示和 GAS 在其基础上的计数机制：

```mermaid
flowchart TD
    ASC["GameplayAbilities：ASC 状态管理"] --> Counts["FGameplayTagCountContainer"]
    Counts --> Tags["GameplayTags：Tag / Container / Query"]
```

此为概念分层，FGameplayTagCountContainer 的真实声明、计数传播与事件语义留待 Lesson 014/016，不以本图替代具体源码。

GameplayTags.Build.cs 的 Public Dependency 为 Core、CoreUObject、Engine、DeveloperSettings；Private Dependency 包含 Projects、NetCore、Json、JsonUtilities；在 bCompileAgainstEditor 条件下增加 SlateCore、Slate，并调用 SetupIrisSupport。没有直接 GameplayAbilities 或 GameplayTasks 依赖。

## 7. GameplayTasks：独立的任务执行系统

GameplayTasks 支持游戏任务的生命周期管理、任务激活、结束、Tick 和资源管理等通用机制。技能往往是跨帧行为，需要等待事件、等待动画、执行持续操作，因而 GAS 可以在这套通用任务基础设施上建立 AbilityTask。具体 Wait 类、动画任务和资源调度属于各自实现，不能认为 GameplayTasks 模块自动包含所有这些领域任务。

### 7.1 Task 对象的继承关系

```mermaid
classDiagram
    UObject <|-- UGameplayTask
    UGameplayTask <|-- UAbilityTask
```

| 类 | 模块 | 职责 |
| --- | --- | --- |
| UObject | CoreUObject | UE 对象基础 |
| UGameplayTask | GameplayTasks | 通用任务对象 |
| UAbilityTask | GameplayAbilities | 技能相关任务扩展 |

真实声明见 [GameplayTask.h L144–145](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Source/Runtime/GameplayTasks/Classes/GameplayTask.h#L144-L145)、[AbilityTask.h L89–90](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/Abilities/Tasks/AbilityTask.h#L89-L90)。图中省略接口。

### 7.2 Task 管理组件的继承关系

```mermaid
classDiagram
    UActorComponent <|-- UGameplayTasksComponent
    UGameplayTasksComponent <|-- UAbilitySystemComponent
```

| 类 | 模块 | 职责 |
| --- | --- | --- |
| UActorComponent | Engine | Actor 组件基础 |
| UGameplayTasksComponent | GameplayTasks | 通用任务管理组件 |
| UAbilitySystemComponent | GameplayAbilities | 技能、效果、属性与任务等运行时协调 |

实际声明见 [GameplayTasksComponent.h L60–61](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Source/Runtime/GameplayTasks/Classes/GameplayTasksComponent.h#L60-L61)、[AbilitySystemComponent.h L108–109](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AbilitySystemComponent.h#L108-L109)。ASC 还实现 IGameplayTagAssetInterface 和 IAbilitySystemReplicationProxyInterface，图中为了突出主继承链省略接口。

不要把 Task 对象和 Task 管理组件混为一谈。ASC 不是 UGameplayTask 的子类；它通过 UGameplayTasksComponent 继承管理能力，UAbilityTask 通过 UGameplayTask 继承任务行为。这是理解 Phase 06 的前置知识。

GameplayTasks.Build.cs 直接 Public 依赖 Core、CoreUObject、Engine、NetCore；bBuildEditor 时存在 EditorFramework、UnrealEd 等配置，并调用 SetupIrisSupport。它不需要 GameplayAbilities。

## 8. GameplayAbilities 的实际构建配置

源码：[GameplayAbilities.Build.cs](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/GameplayAbilities.Build.cs)。

| 模块 | 依赖分类 | 关联职责（概括） |
| --- | --- | --- |
| Core | Public | 容器、数学、基础类型 |
| CoreUObject | Public | UObject、反射 |
| NetCore | Public | 网络基础能力 |
| Engine | Public | Actor、Component、动画等 |
| GameplayTags | Public | 语义表示与查询 |
| GameplayTasks | Public | 任务与生命周期 |
| MovieScene | Public | 时间序列相关基础设施 |
| PhysicsCore | Public | 物理基础类型 |
| DeveloperSettings | Public | 配置 |
| DataRegistry | Public | 数据注册 |
| Niagara | Private | GameplayCue Notify 特效支持（构建文件注释明确说明） |

bBuildEditor 时还增加 EditorFramework、UnrealEd、Slate、SequenceRecorder 私有依赖。构建规则调用 SetupGameplayDebuggerSupport(Target) 与 SetupIrisSupport(Target)。这些调用证明构建考虑相关集成，但不能证明具体运行路径一定使用 Iris，真实网络后端需在 Phase 08 验证。

### 8.1 Public 和 Private Dependency

```mermaid
flowchart LR
    Game["Game Module"] --> GAS["GameplayAbilities"]
    GAS -->|"Public"| Tags["GameplayTags"]
    GAS -->|"Private"| N["Niagara"]
```

Public 依赖通常服务于公开头文件与接口，并把相应的构建依赖向消费者传播；Private 依赖用于模块内部实现，不应被理解成消费者也可以任意使用其接口。不要仅依赖传递关系掩盖自己模块的直接使用需求。

例如，若游戏模块的公开头文件直接使用 FGameplayTagContainer，通常应明确声明 GameplayTags 为 Public 依赖；只在私有实现使用时，可考虑 Private。仅用于说明原则：

```csharp
// 自己的游戏 ModuleRules 中的示意配置。
PublicDependencyModuleNames.Add("GameplayTags");
// 若使用仅出现在私有实现中，可改用 PrivateDependencyModuleNames。
// 是否还需 GameplayAbilities、GameplayTasks 取决于本模块实际使用。
```

### 8.2 编辑器模块与运行时模块

源码：[GameplayAbilitiesEditor.Build.cs](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilitiesEditor/GameplayAbilitiesEditor.Build.cs)。

此文件将 GameplayTasks 声明为 Public 依赖，Private 依赖包含 GameplayAbilities、GameplayTags、GameplayTagsEditor、GameplayTasksEditor、PropertyEditor、BlueprintGraph、Kismet、Sequencer、UnrealEd、DataRegistryEditor 等。此处为主要成员摘述，不是完整枚举。

方向是编辑器工具依赖运行时能力，再结合编辑器基础设施。运行时模块也存在按构建目标条件启用的编辑器依赖，不能简单说它在所有构建目标中绝不接触编辑器模块。最终 Cooked 构建行为需结合目标配置和实际打包验证。

## 9. 从构建依赖进一步到运行时初始化

Build.cs 只能说明模块构建配置，不能说明模块启动后创建了哪些对象。为此阅读了三份模块入口。

### 9.1 GameplayAbilitiesModule：全局对象延迟创建

源码：[GameplayAbilitiesModule.cpp](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/GameplayAbilitiesModule.cpp)。

真实模块以 IMPLEMENT_MODULE 注册。StartupModule 的主体包含：

- 将 AbilitySystemGlobals 指针置空，设计为首次请求时加载。
- 在 WITH_GAMEPLAY_DEBUGGER 条件下注册 Abilities 调试分类。
- 非 Dedicated Server 环境注册 HUD ShowDebug 回调。

最关键的首次请求发生在 GetAbilitySystemGlobals：

```mermaid
sequenceDiagram
    participant M as GameplayAbilitiesModule
    participant C as Caller
    participant S as DeveloperSettings
    participant G as AbilitySystemGlobals
    Note over M: StartupModule：指针置空
    C->>M: GetAbilitySystemGlobals()
    alt 尚未创建
        M->>S: 读取 AbilitySystemGlobalsClassName
        M->>M: TryLoadClass，检查有效性
        M->>G: NewObject（TransientPackage）
        M->>G: AddToRoot
        M->>G: InitGlobalData
        M->>M: Broadcast ReadyCallback
    else 已创建
        Note over M: 复用现有对象
    end
    M-->>C: 返回全局对象
```

| 步骤 | 数据或副作用 |
| --- | --- |
| 查询 UGameplayAbilitiesDeveloperSettings | 读取配置的类路径 |
| TryLoadClass | 获得配置的 UClass，存在有效性检查 |
| NewObject | 创建模块管理的 UAbilitySystemGlobals 对象 |
| AddToRoot | 加入 UObject Root 集 |
| InitGlobalData | 执行全局数据初始化 |
| ReadyCallback.Broadcast | 通知等待初始化完成的监听者 |
| 返回指针 | 后续请求复用该对象 |

模块还提供 IsAbilitySystemGlobalsAvailable 查询及 CallOrRegister_OnAbilitySystemGlobalsReady：若已有对象，立即执行传入委托，否则登记等待。完整 InitGlobalData 内部流程、初始化异常与卸载资源路径不属于本课验证范围。

设计含义：可以通过配置指定 UAbilitySystemGlobals 的具体子类，模块加载并不意味着全局对象立即创建。其他启动流程可能很早就调用 Getter，因此不能把延迟初始化误解为必然等到某个 Character BeginPlay。

### 9.2 GameplayTagsModule：主动初始化

源码：[GameplayTagsModule.cpp](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Source/Runtime/GameplayTags/Private/GameplayTagsModule.cpp)。

StartupModule 主动调用 UGameplayTagsManager::Get，目的是触发 Manager 初始化。与 AbilitySystemGlobals 不同，它在模块启动入口就主动请求全局 Manager。Manager 具体构建 Tag Tree 的过程留待 Lesson 010。

### 9.3 GameplayTasksModule：轻量模块入口

源码：[GameplayTasksModule.cpp](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Source/Runtime/GameplayTasks/Private/GameplayTasksModule.cpp)。

StartupModule 主要检查 GConfig，ShutdownModule 在当前文件中没有实际操作。任务对象的运行时创建及管理另由相应类型负责；不是说 GameplayTasks 不需要初始化任务对象。

### 9.4 三种初始化策略的比较

| 模块 | 启动入口策略 | 本课能够确认的事实 |
| --- | --- | --- |
| GameplayTags | 主动请求全局 Manager | StartupModule 调用 Getter |
| GameplayTasks | 轻量启动 | StartupModule 检查 GConfig |
| GameplayAbilities | 全局对象按需创建 | StartupModule 置空；Getter 首次创建、初始化 |

```mermaid
flowchart TD
    M["模块生命周期"] --> G["模块级全局对象生命周期"]
    M --> A["Actor 上的 ASC 实例生命周期"]
    G -.提供全局支持.-> A
```

图表示三个不同层次，并非保证固定初始化先后：

| 层级 | 关注点 |
| --- | --- |
| Module | 加载/卸载与 StartupModule |
| UAbilitySystemGlobals | 配置驱动的全局对象创建、数据初始化 |
| ASC | 具体游戏对象关联的组件创建与初始化 |

ASC 的 Owner/Avatar 与 ActorInfo 初始化将在 Lesson 003–006 深入。不要把模块已经加载、全局对象已存在、具体 ASC 已就绪当成同一个状态。

## 10. 应用：动作游戏为什么值得采用这种分层

假设装备模块只需要识别武器类别，AI 需要识别巡逻/战斗语义，而战斗执行模块使用 GAS。装备和 AI 不必因为使用 Tag 就依赖整个 GameplayAbilities 插件。自定义游戏的通用任务也可以基于 GameplayTasks，而不是强行实现成 AbilityTask。

```mermaid
flowchart TD
    Combat["游戏战斗规则：连段/取消/命中"] --> GA["GameplayAbilities"]
    Equipment["装备语义"] --> Tags["GameplayTags"]
    AI["AI 语义"] --> Tags
    GA --> Tags
    GA --> Tasks["GameplayTasks"]
    Tags --> UE["UE 基础设施"]
    Tasks --> UE
```

可复用语义与任务能力独立于上层技能框架，降低不必要的依赖传播。上述是基于依赖方向和类关系的架构推论，并非 Epic 拆分模块的历史动机原文。也不代表任何游戏架构都必须按照此图分包。

## 11. 常见误解

| 误解 | 正确认识 |
| --- | --- |
| GAS 是单一 C++ 模块 | GAS 是功能体系，插件包含运行时与开发模块，并依赖其他模块 |
| GameplayTags 必须随 GAS 启用 | GameplayTags 独立，项目可直接依赖 |
| GameplayTasks 必须依赖 GameplayTags | 当前三个 Build.cs 中不存在该直接依赖 |
| ASC 直接继承 UActorComponent | 直接父类是 UGameplayTasksComponent |
| AbilityTask 与 ASC 是同一条继承链 | 两条独立继承链，分别是任务与管理组件 |
| PreDefault 表示所有对象已经初始化 | 模块加载与全局/实例对象初始化不同 |
| 有 SetupIrisSupport 就代表所有 GAS 复制走 Iris | 只能确认构建支持；运行路径待验证 |

## 12. 原课堂选择题

1. 一个项目完全不启用 GameplayAbilities 插件，但装备系统需要使用 FGameplayTagContainer。应该怎么办？
   - A. 必须先启用 GAS 并创建 ASC
   - B. 直接依赖 GameplayTags 模块即可
   - C. 必须依赖 GameplayTasks 模块
   - D. 自己重新实现一套 Tag 系统

2. UAbilitySystemComponent 直接继承自哪个类？
   - A. UActorComponent
   - B. UGameplayTasksComponent
   - C. UGameplayTask
   - D. UGameplayAbility

3. GameplayAbilities 模块已执行 StartupModule，但还没有请求 AbilitySystemGlobals。此时全局对象是什么状态？
   - A. 一定已初始化完成
   - B. 已创建但未执行 InitGlobalData
   - C. 尚未创建，等待首次请求
   - D. 必须等第一个 Character 执行 BeginPlay 才能创建

<details>
<summary>答案与解析</summary>

**1. B。** GameplayTags 是独立的 Engine Runtime Module。A 不必要，C 无对应直接依赖，D 重复建设。项目仍需正确声明自己的构建依赖。

**2. B。** ASC 的直接基类是 UGameplayTasksComponent；A 是间接祖先，C 属于任务对象继承链，D 是另一种 UObject 类型。ASC 继承任务管理能力，并额外实现相关接口。

**3. C。** 根据模块实现，StartupModule 置空指针，GetAbilitySystemGlobals 首次请求时创建及初始化。A/B 与给定前提不符；D 不存在这种必要约束。如果其他流程提前请求，实际初始化可早于 Character BeginPlay。

</details>

补充复习（非课堂答题记录）：如果一个游戏模块公开头文件直接暴露 GameplayTags 类型，是否应只依赖 GAS 的传递依赖？通常应明确声明自身使用的 GameplayTags Public 依赖，避免隐藏真实模块依赖。

## 13. 源码导航与证据范围

所有内部链接固定于 UE commit `f45729c0b6f097038e72b52d366a62baeca3275b`。

| 文件 | 本课核查范围 |
| --- | --- |
| [GameplayAbilities.uplugin](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/GameplayAbilities.uplugin) | 描述字段、模块类型、加载阶段、插件依赖 |
| [GameplayAbilities.Build.cs](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/GameplayAbilities.Build.cs) | Public/Private 与条件构建依赖 |
| [GameplayAbilitiesEditor.Build.cs](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilitiesEditor/GameplayAbilitiesEditor.Build.cs) | 开发模块依赖 |
| [GameplayTags.Build.cs](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Source/Runtime/GameplayTags/GameplayTags.Build.cs) | 独立模块构建配置 |
| [GameplayTasks.Build.cs](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Source/Runtime/GameplayTasks/GameplayTasks.Build.cs) | 独立模块构建配置 |
| [GameplayAbilitiesModule.cpp](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/GameplayAbilitiesModule.cpp) | StartupModule、Getter、ReadyCallback |
| [GameplayTagsModule.cpp](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Source/Runtime/GameplayTags/Private/GameplayTagsModule.cpp) | StartupModule |
| [GameplayTasksModule.cpp](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Source/Runtime/GameplayTasks/Private/GameplayTasksModule.cpp) | StartupModule |
| [AbilitySystemComponent.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AbilitySystemComponent.h#L108-L109) | ASC 主继承与接口 |
| [AbilityTask.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/Abilities/Tasks/AbilityTask.h#L89-L90) | AbilityTask 继承 |
| [GameplayTask.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Source/Runtime/GameplayTasks/Classes/GameplayTask.h#L144-L145) | GameplayTask 继承 |
| [GameplayTasksComponent.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Source/Runtime/GameplayTasks/Classes/GameplayTasksComponent.h#L60-L61) | TasksComponent 继承 |

官方延伸：[Unreal Engine Modules](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-modules)、[Gameplay Tags](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-gameplay-tags-in-unreal-engine)。这些资料解释公开概念，当前版本实现以固定源码为依据。

## 14. 核心结论与下一课

GAS 是建立在通用 GameplayTags、GameplayTasks 及 UE 基础设施之上的技能框架。三者之间的直接依赖是 GameplayAbilities→GameplayTags / GameplayTasks，底层模块没有反向直接依赖。两条关键继承链连接了通用任务与 GAS 任务，以及通用任务管理组件与 ASC。模块加载、全局对象初始化、ASC 实例初始化必须分开理解。

下一课：Lesson 003 — AbilitySystemComponent 的职责与内部结构（尚未开始）。个人答题和掌握记录见 [PROGRESS.md](../PROGRESS.md)。
