# Lesson 003 — AbilitySystemComponent 的职责与内部结构

> Phase 01 · 基础概念与架构 · Textbook Standard v2 · 2026-12-06  
> UE 5.8.4 / commit `f45729c0b6f097038e72b52d366a62baeca3275b`  
> 前置：[Lesson 001](001-why-gas.md)、[Lesson 002](002-module-architecture.md)。

## 1. 本课目标与研究边界

GAS 提供 Ability、Effect、Attribute、Tag 等不同概念。它们在 C++ 运行时究竟如何组织？本课通过真实 ASC 成员、对应容器声明和代表性函数实现，回答数据归属、生命周期与访问路径的问题。

读完应能画出 ASC 的内部对象模型，区分技能授予和执行、Effect 定义和活动记录、属性值与聚合器，并追踪一项操作主要改变哪份数据。暂不深入 Owner/Avatar 初始化、实例化策略、聚合数学、完整效果执行和网络预测算法，这些是后续专题。

本课实际读取完整 AbilitySystemComponent.h（1992 行，约 11 万字符）、相关类型声明及选定函数体。静态分析为 E1；综合战斗实验为 E0；未编译或运行 UE。以下代码为原创教学伪代码或成员类型导航，不是完整引擎实现。

## 2. 从角色到 ASC：为什么需要协调组件

假设 Alice 有普通攻击、闪避、重攻击、狂暴四个技能；Health、Stamina、AttackPower、Defense 四种属性；正在承受增益和冷却，拥有 State.Berserk、State.SuperArmor，且普通攻击正在等待动画结束。

若没有 GAS，可以自行编写技能、状态、数值及任务管理器。使用 GAS 后，ASC 提供这些机制的主要运行时协调入口。

```mermaid
flowchart TD
    A["Alice Actor"] --> ASC["AbilitySystemComponent"]
    A --> Move["CharacterMovement"]
    A --> Mesh["SkeletalMesh"]
    ASC --> Ability["技能授予与运行记录"]
    ASC --> Effect["活动效果与聚合"]
    ASC --> Attr["属性集引用"]
    ASC --> Tags["状态计数"]
    ASC --> Task["任务管理"]
    ASC --> Net["预测及同步"]
```

这不是 UObject Outer 图，也不是实际内存布局。ASC 不替代移动、动画、Mesh 或完整游戏战斗系统；技能在需要时通过相关接口与它们协作。

## 3. 真实继承关系

源码：[AbilitySystemComponent.h L108–109](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AbilitySystemComponent.h#L108-L109)。

```mermaid
classDiagram
    UActorComponent <|-- UGameplayTasksComponent
    UGameplayTasksComponent <|-- UAbilitySystemComponent
    IGameplayTagAssetInterface <|.. UAbilitySystemComponent
    IAbilitySystemReplicationProxyInterface <|.. UAbilitySystemComponent
```

| 基类或接口 | 提供的基础 |
| --- | --- |
| UActorComponent | Actor 组件、生命周期及复制基础 |
| UGameplayTasksComponent | 通用任务管理 |
| IGameplayTagAssetInterface | Tag 查询接口 |
| IAbilitySystemReplicationProxyInterface | GAS 复制代理相关接口 |

ASC 直接继承 UGameplayTasksComponent，间接继承 UActorComponent。参见 Lesson 002 的两条任务继承链。不是从零实现任务系统。

## 4. 主要成员：运行时数据地图

以下是从实际头文件中定位出的成员与类型，省略大量其他状态、委托、缓存及辅助字段。

| 成员 | 类型 | 用途 |
| --- | --- | --- |
| ActivatableAbilities | FGameplayAbilitySpecContainer | 技能授予记录及有关状态 |
| ActiveGameplayEffects | FActiveGameplayEffectsContainer | 活动效果、属性聚合及事件 |
| SpawnedAttributes | TArray&lt;TObjectPtr&lt;UAttributeSet&gt;&gt; | 已注册的属性集引用 |
| GameplayTagCountContainer | FGameplayTagCountContainer | Owned Tag 及有效计数 |
| BlockedAbilityTags | FGameplayTagCountContainer | 被禁止激活的技能类别 |
| ActiveGameplayCues | FActiveGameplayCueContainer | 独立于 GE 执行的活动 Cue |
| MinimalReplicationGameplayCues | FActiveGameplayCueContainer | 特定复制模式下的 Cue |
| AbilityActorInfo | TSharedPtr&lt;FGameplayAbilityActorInfo&gt; | 技能执行上下文缓存 |
| AbilityTargetDataMap | FGameplayAbilityReplicatedDataContainer | 技能相关复制数据及回调 |
| LocalAnimMontageInfo | FGameplayAbilityLocalAnimMontage | 本地 Montage 状态 |
| RepAnimMontageInfo | FGameplayAbilityRepAnimMontage | Montage 复制信息 |
| ScopedPredictionKey | FPredictionKey | 当前作用域的预测标识 |
| ReplicatedPredictionKeyMap | FReplicatedPredictionKeyMap | 预测确认相关数据 |

四个核心问题：拥有哪些技能？当前有哪些效果？属性保存在哪里？有哪些状态？分别由前四个成员及其引用对象回答。任务管理还继承自父类，不能把所有数据归为 ASC 直接成员。

源码导航：[ASC L1650–1690](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AbilitySystemComponent.h#L1650-L1690)、[ASC L1845–1955](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AbilitySystemComponent.h#L1845-L1955)、[ActorInfo L1495–1535](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AbilitySystemComponent.h#L1495-L1535)。

## 5. ActivatableAbilities：技能授予记录

### 5.1 为什么不是一个 Ability 指针数组？

最简单的自研方案可能使用 TArray&lt;UGameplayAbility*&gt;。但它不直接表达不同授予来源、等级、独立身份及执行状态。实际 ASC 使用 FGameplayAbilitySpecContainer，其内部 Items 是 TArray&lt;FGameplayAbilitySpec&gt;；该容器继承 FFastArraySerializer，单项继承 FFastArraySerializerItem。容器还持有 Owner ASC 引用。

假设 Alice 的授予列表如下（Handle 数字仅为示意）：

| 技能 | Spec Handle | Level | ActiveCount |
| --- | ---: | ---: | ---: |
| GA_Attack | 101 | 3 | 1 |
| GA_Dodge | 102 | 1 | 0 |
| GA_HeavyAttack | 103 | 2 | 0 |
| GA_Berserk | 104 | 1 | 0 |

真实 Spec 的重要字段：

| 字段 | 语义 |
| --- | --- |
| Handle | 标识这份授予记录 |
| Ability | 技能 CDO（以 Spec 自身定义的注释为依据） |
| Level | 等级 |
| InputID | 输入绑定标识（若使用） |
| SourceObject | 来源对象弱引用 |
| ActiveCount | 激活次数减结束次数的本地计数，实例化技能对应活动实例数量 |
| InputPressed | 当前输入按下状态 |
| RemoveAfterActivation、PendingRemove | 结束后移除、等待移除等控制状态 |
| NonReplicatedInstances | 非复制实例列表 |
| ReplicatedInstances | 复制实例列表 |

注意 ActiveCount、InputPressed 等声明为 NotReplicated，不能认为服务器与每个客户端都有完全相同的执行状态。旧 Spec ActivationInfo 已在 UE 5.5 标记弃用，当前实例化技能使用实例上的信息。具体预测语义以后研究。

证据：[GameplayAbilitySpec.h L168–265](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayAbilitySpec.h#L168-L265)、[容器 L301–330](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayAbilitySpec.h#L301-L330)。ASC 的 ActivatableAbilities 字段附近注释存在较早的描述；区分该注释与 Spec.Ability 的明确 CDO 定义。

### 5.2 CDO、Spec、Instance

```mermaid
flowchart TD
    CDO["GA_Attack CDO：共同默认定义"]
    A["Alice Spec：Handle 101，Level 3"] --> CDO
    B["Bob Spec：Handle 205，Level 5"] --> CDO
    A --> AI["Alice 对应运行实例"]
    B --> BI["Bob 对应运行实例"]
```

CDO 描述类默认定义；Spec 表示某 ASC 获得的技能及相关信息；Instance 保存执行所需的实例状态。实例数量和创建时机取决于 InstancingPolicy，不是每个 Spec 必定只有一个实例。每次执行也不必创建新的 Spec。后续 Lesson 017–022 深入。

### 5.3 GiveAbility 的真实路径

源码：[AbilitySystemComponent_Abilities.cpp L292–337](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/AbilitySystemComponent_Abilities.cpp#L292-L337)。

```mermaid
flowchart TD
    G["GiveAbility(Spec)"] --> Valid{"Ability 有效？"}
    Valid -->|否| Fail["返回无效 Handle"]
    Valid -->|是| Auth{"Owner 有 Authority？"}
    Auth -->|否| Fail
    Auth -->|是| Lock{"Ability 列表已锁？"}
    Lock -->|是| Pending["加入 AbilityPendingAdds，返回 Handle"]
    Lock -->|否| Add["获取 Scope Lock，向 Items 添加 Spec"]
    Add --> Inst{"InstancedPerActor？"}
    Inst -->|是| Create["创建实例"]
    Inst -->|否| OnGive["OnGiveAbility"]
    Create --> OnGive
    OnGive --> Dirty["MarkAbilitySpecDirty"]
    Dirty --> Return["返回 OwnedSpec.Handle"]
```

这展示的是 GiveAbility 主体，不展开 OnGiveAbility 或实例创建内部。授予本身的职责是添加技能记录，不等同于激活；由授予钩子、触发或项目策略引发的特殊激活需另行分析。Ability List Scope Lock 也使「调用返回」和「记录已经进入 Items」在部分情况下不同。

四种常规操作的区别（假设正常授予、成功激活一次、无自动移除，最后完成移除）：

| 操作 | Spec 存在 | ActiveCount |
| --- | --- | ---: |
| GiveAbility | 是 | 0 |
| TryActivateAbility 成功 | 是 | 1 |
| EndAbility | 是 | 0 |
| ClearAbility 完成 | 否 | — |

因此角色可以多次释放同一个技能，不必每次 GiveAbility。查找普通 Spec 的实现也通过遍历 ActivatableAbilities.Items 匹配 Handle，并考虑 PendingRemove；其他待处理路径和作用域锁细节留待 Lesson 019/028，不在本课推定其正确性。

## 6. ActiveGameplayEffects：当前活动效果

### 6.1 定义、应用数据和活动记录

实际 ASC 的 ActiveGameplayEffects 类型为 FActiveGameplayEffectsContainer，该结构继承 FFastArraySerializer。内部活动列表名为 GameplayEffects_Internal，元素是 FActiveGameplayEffect，源码明确要求使用容器的访问方法而不是直接访问数组。

```mermaid
flowchart TD
    Def["UGameplayEffect：定义规则"] --> Spec["FGameplayEffectSpec：某次应用数据"]
    Spec --> A["FActiveGameplayEffect：持续活动记录"]
    A --> Container["目标 ASC 的 ActiveGameplayEffects"]
```

| FActiveGameplayEffect 成员 | 作用 |
| --- | --- |
| Handle | 活动效果标识；不是跨网络同步的全局业务 ID |
| Spec | 本次应用数据 |
| PredictionKey | 关联预测 |
| StartServerWorldTime | 服务器开始时间 |
| StartWorldTime | 本地使用的开始时间 |
| bIsInhibited | 是否受到抑制 |
| PeriodHandle / DurationHandle | 周期/持续期计时器句柄 |
| GrantedAbilityHandles | 由效果授予的技能记录 |
| EventSet | 活动效果相关事件 |

一个容器条目不一定等于一次施加行为：堆叠可能修改既有条目；受抑制的记录仍可存在。详见 Phase 05。

证据：[GameplayEffect.h L1355–1460](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayEffect.h#L1355-L1460)、[容器 L1652](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayEffect.h#L1652)、[活动数组及内部方法 L1900–1974](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayEffect.h#L1900-L1974)。

### 6.2 施加者和承受者不同：Alice 毒刃攻击 Bob

Alice 的攻击技能属于 Alice ASC，但中毒效果作用于 Bob，因此持续效果记录由 Bob ASC 管理。

```mermaid
sequenceDiagram
    participant A as Alice ASC
    participant B as Bob ASC
    participant E as Bob ActiveGameplayEffects
    A->>B: ApplyGameplayEffectSpecToTarget 转调目标 Self
    B->>B: ApplyGameplayEffectSpecToSelf 检查
    B->>E: 持续效果应用或堆叠
    Note over A: Alice 攻击结束
    Note over E: 已施加的中毒可继续存在
```

实际 ApplyGameplayEffectSpecToTarget 在 Target 非空时调用 Target->ApplyGameplayEffectSpecToSelf，并根据全局是否允许预测目标效果调整 PredictionKey。Self 主体检查定义、权限、周期预测限制、ApplicationQuery、CanApply 及 Modifier 属性有效性，然后按效果类型进入不同分支。

| 事件 | 对 Bob 中毒的默认关系 |
| --- | --- |
| Alice 攻击正常结束 | 不因此自动移除 |
| Alice 攻击取消 | 不必然移除此前成功施加的效果 |
| Alice 死亡 | 不必然移除；游戏可额外规定 |
| Bob 净化 | 可根据规则找到并移除 |
| 中毒到期 | 进入效果到期处理 |

上述默认关系以成功施加且无额外取消/清理规则为前提。不要把技能结束、目标效果移除或来源生命周期混为一谈。

源码：[ApplyToTarget / ApplyToSelf L975–1088](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/AbilitySystemComponent.cpp#L975-L1088)、[RemoveActiveGameplayEffect L1249–1287](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/AbilitySystemComponent.cpp#L1249-L1287)。后者在相应条件检查后将移除交给 ActiveGameplayEffects，当前版本还存在兼容和预测移除相关分支，不在本课完整分析。

### 6.3 并非所有 Effect 都保留活动记录

| 类型 | 通常是否留下活动记录 |
| --- | --- |
| 瞬时扣血、治疗、体力消耗 | 否，执行后不保留 |
| 持续5秒攻击力增益 | 是 |
| 无限持续装备增益 | 是 |
| 持续10秒周期中毒 | 是 |

特殊情况：客户端预测的 Instant Effect 在满足源码中的本地预测条件时会被当作无限持续效果暂存以便校正。周期效果的预测有明确限制。源码的 bTreatAsInfiniteDuration 分支已核查，预测处理完整机制留待 Phase 09。

## 7. SpawnedAttributes：属性数值存在哪里？

ASC 的 SpawnedAttributes 是属性集对象的引用数组，而不是所有数值的名字到 float 的映射。假设游戏定义三个 UAttributeSet 子类：

| 属性集（原创例子） | 属性及示例当前值 |
| --- | --- |
| UHealthSet | Health=100，MaxHealth=100 |
| UCombatSet | AttackPower=150，Defense=20 |
| UResourceSet | Stamina=70，MaxStamina=100 |

```mermaid
flowchart TD
    ASC["Alice ASC"] --> List["SpawnedAttributes"]
    List --> H["UHealthSet"]
    List --> C["UCombatSet"]
    List --> R["UResourceSet"]
    C --> AP["AttackPower：FGameplayAttributeData"]
```

### 7.1 Outer 与管理关系不是一回事

GetOrCreateAttributeSubobject 获取组件的 GetOwner()，先按属性集类查找，找不到且 Actor 和类有效时以该 Actor 为 Outer 创建 UAttributeSet，再 AddSpawnedAttribute 注册。

| 概念 | 含义 |
| --- | --- |
| UObject Outer | 对象的外部对象关系 |
| ASC 引用 | ASC 能查找、访问这个 Set |
| 管理关系 | 通过 ASC 和效果容器协调属性变更 |

AddSpawnedAttribute 会检查对象有效性、避免同一指针重复加入；在适用条件下注册复制子对象并标记列表 Dirty。RemoveSpawnedAttribute 在移除后清理该 Set 属性关联的 Aggregator。不能因为 ASC 管理 Set 就断言其 Outer 必定是 ASC，也不能认为数组注册等同于任意多个同类型 Set 都可被无歧义寻址。

证据：[GetOrCreate / GetAttributeSubobject L110–145](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/AbilitySystemComponent.cpp#L110-L145)、[注册/移除 L3200–3275](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/AbilitySystemComponent.cpp#L3200-L3275)。

### 7.2 真实属性读取路径

示例调用（项目自定义 UCombatSet 及访问器）：

```cpp
float AttackPower = ASC->GetNumericAttribute(
    UCombatSet::GetAttackPowerAttribute()
);
```

```mermaid
flowchart TD
    A["GetNumericAttribute(Attribute)"] --> S{"System Attribute？"}
    S -->|是| Zero["返回 0"]
    S -->|否| Class["GetAttributeSetClass"]
    Class --> Find["GetAttributeSubobject：遍历注册列表，按 IsA 匹配"]
    Find --> Exist{"找到 Set？"}
    Exist -->|否| Zero
    Exist -->|是| Read["Attribute.GetNumericValue(Set)"]
    Read --> Return["返回数值"]
```

普通查询缺少 Set 时返回0，并不意味着属性真实存在且值为0。需要区分查询失败与合法零值，Checked 版本及 HasAttributeSetForAttribute 提供不同语义。读取函数并非每次重新遍历所有 Effect 来计算。

源码：[GetNumericAttribute L483–507](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/AbilitySystemComponent.cpp#L483-L507)。

### 7.3 FGameplayAttribute 与 FGameplayAttributeData

| 类型 | 职责 |
| --- | --- |
| FGameplayAttribute | 反射属性描述与定位 |
| FGameplayAttributeData | 实际数值数据，含 BaseValue 和 CurrentValue |
| UAttributeSet | 保存一组属性的 UObject，提供回调等机制 |
| ASC | 注册、查找、协调属性 |

原创示意声明：UPROPERTY() FGameplayAttributeData Health; 真实属性集还需按项目需求实现访问器、复制与回调。FGameplayAttribute 不是 Health 的数值副本。ASC 也有少量系统属性相关字段，不能把「业务 Health 等一般由 Set 保存」概括为 ASC 绝无属性。

源码：[AttributeSet.h L21–56](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AttributeSet.h#L21-L56)。

## 8. Aggregator 的实际归属

关键发现：FActiveGameplayEffectsContainer 中存在 AttributeAggregatorMap（TMap&lt;FGameplayAttribute, FAggregatorRef&gt;），以及 AttributeValueChangeDelegates。它不是 UAttributeSet 的成员。

```mermaid
flowchart TD
    ASC["ASC"] --> EC["ActiveGameplayEffectsContainer"]
    EC --> EL["活动效果列表"]
    EC --> Map["AttributeAggregatorMap"]
    Map --> Agg["AttackPower 对应 FAggregator"]
    EL -.修改规则.-> Agg
    Agg --> Data["UCombatSet.AttackPower"]
    Data --> Base["BaseValue = 100"]
    Data --> Cur["CurrentValue = 150"]
    ASC --> Sets["SpawnedAttributes"]
    Sets --> Data
```

假设对应 Aggregator 已建立且持续 Buff 使当前值达到150。Aggregator 自身也涉及基础值和 Modifier，AttributeSet 则保存可访问的属性数据。何时创建、基础值同步、Dirty 和回调顺序待 Phase 04 深入，不能认为所有属性始终有 Aggregator 或所有 Base/Current 永远保持示例关系。

| 操作 | 已核查路径 |
| --- | --- |
| 读取当前值 | ASC.GetNumericAttribute → 找到 Set → FGameplayAttribute 读取属性 |
| 设基础值 | ASC.SetNumericAttributeBase → ActiveGameplayEffects.SetAttributeBaseValue |
| 读取基础值 | 普通非系统属性经 ActiveGameplayEffects.GetAttributeBaseValue |
| 直接内部写入 | SetNumericAttribute_Internal → 找到 Set → Attribute.SetNumericValueChecked |
| 监听属性变化 | ASC.GetGameplayAttributeValueChangeDelegate → ActiveGameplayEffects 同名方法 |

读取与修改路径并不对称：修改基础值应走合适的 GAS 接口，使聚合和相关更新得到处理；不要任意直接赋值破坏一致性。内部直接写入是框架受控实现的一部分，不代表项目应绕过聚合。完整计算链尚未追踪。

证据：[AggregatorMap 与委托 L1966–1974](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayEffect.h#L1966-L1974)、[属性访问 L460–507](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/AbilitySystemComponent.cpp#L460-L507)、[变化委托 L930–933](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/AbilitySystemComponent.cpp#L930-L933)。

## 9. GameplayTagCountContainer：从思想实验到真实成员

Lesson 001 中狂暴与铁甲各贡献一份霸体，狂暴到期后计数2→1，霸体仍存在。本课查看真实 FGameplayTagCountContainer。

| 成员 | 类型或含义 |
| --- | --- |
| Items | TArray&lt;FGameplayTagCountItem&gt;，显式 Tag 及计数 |
| GameplayTagCountMap | TMap&lt;FGameplayTag,int32&gt;，有效计数查询 |
| ExplicitTags | FGameplayTagContainer，显式添加的 Tag |
| GameplayTagEventMap | Tag 到事件委托信息的映射 |
| OnAnyTagChangeDelegate | 状态存在性变化通知 |
| Owner | ASC 引用，源码注释说明用于诊断复制不匹配 |

这是比单一 TMap 更完整的结构。显式记录、父子层级、事件、复制状态不可混为一谈；当前版本的显式计数存储包含 Items，而不是凭旧教程断言一定有 ExplicitTagCountMap。后续 Lesson 014/016 追踪实际增减、父级传播和事件。

```mermaid
flowchart LR
    Q["HasMatchingGameplayTag"] --> C["GameplayTagCountContainer"]
    C --> M["GameplayTagCountMap"]
    G["GetOwnedGameplayTags"] --> E["ExplicitTags"]
    D["RegisterGameplayTagEvent"] --> C
    C --> Events["GameplayTagEventMap"]
```

ASC 的 GetTagCount 也委托给该容器。实际 UpdateTagMapSingle_Internal / UpdateTagMap_Internal 会进行计数更新及相应通知，具体延迟父级移除、Iris Dirty 分支留待后续。现代 ASC 还保留自5.7弃用的 MinimalReplicationTags、ReplicatedLooseTags，后续不能直接套用旧版复制描述。

源码：[GameplayEffectTypes.h L1380–1415](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayEffectTypes.h#L1380-L1415)、[ASC Tag 查询 L577–650](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AbilitySystemComponent.h#L577-L650)、[Tag 更新及注册 L715–917](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/AbilitySystemComponent.cpp#L715-L917)。

### 9.1 三种容易混淆的 Tag 规则

| 机制 | 回答的问题 | 示例 |
| --- | --- | --- |
| GameplayTagCountContainer | 角色拥有何种语义？ | State.Stunned、State.Berserk |
| BlockedAbilityTags | 哪类 Ability 被阻止激活？ | Ability.Attack、Ability.Spell |
| 单个 Ability 的 ActivationBlockedTags | 哪些角色状态使此技能不能启动？ | State.Dead、State.Stunned |

Owned Tags 和 BlockedAbilityTags 都使用 FGameplayTagCountContainer，却承担不同语义。角色拥有 State.Stunned 不等于框架无条件阻止所有技能；要有对应规则。后续 Lesson 024/028 研究条件和阻止机制。

## 10. ASC 的其他协调状态

AbilityActorInfo 缓存角色上下文，AbilityTargetDataMap 管理技能相关复制数据及回调，LocalAnimMontageInfo 和 RepAnimMontageInfo 对应动画相关状态，ActiveGameplayCues 管理独立于 GE 的活动 Cue，MinimalReplicationGameplayCues 用于特定复制场景，ScopedPredictionKey 与 ReplicatedPredictionKeyMap 用于预测相关机制。任务管理还来自基类。

这些结构让 Ability 能与动画、目标、任务和网络协作，但 ASC 不替代 AnimInstance、Movement 或角色的自定义战斗规则。Owner/Avatar 和 ActorInfo 分别将在 004/005 研究。

## 11. 网络：不同数据有不同复制需求

从 GetLifetimeReplicatedProps 的实际函数中可见以下注册条件（选取主要成员）：

| 成员 | 注册条件 |
| --- | --- |
| ActivatableAbilities | COND_ReplayOrOwner |
| SpawnedAttributes | COND_None |
| ActiveGameplayEffects | COND_Dynamic 或 COND_None，取决于配置 |
| OwnerActor / AvatarActor | COND_None |
| GameplayTagCountContainer | COND_None |
| RepAnimMontageInfo | COND_None |
| ReplicatedPredictionKeyMap | COND_OwnerOnly |
| BlockedAbilityBindings | COND_OwnerOnly |
| MinimalReplicationGameplayCues | COND_SkipOwner |

源码：[GetLifetimeReplicatedProps L1842–1876](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/AbilitySystemComponent.cpp#L1842-L1876)。

这里仅确认注册条件，不保证每个客户端最终收到相同内容。实际还受 Actor 相关性、子对象、动态条件、FastArray 过滤与网络后端影响。例如旁观者可能只需动画、可见状态和表现，不需要完整技能授予列表。Phase 08 深入。FastArray 与普通属性的复制机制也不能混为一谈。

## 12. 综合思想实验：从狂暴到命中

初始单机权威场景，Alice 已获得普通攻击和狂暴，基础攻击力100、体力100。狂暴消耗30，启动完成后攻击力+50%、霸体10秒、冷却20秒。普通攻击示例固定瞬时伤害20并施加持续中毒（不使用实际 AttackPower 公式），Bob 初始血量100。无其他干扰，不计体力恢复。以下将课堂交互模拟转换为可独立阅读的状态表。

### 12.1 Alice 的授予、活动与属性状态

| 步骤 | Attack ActiveCount | Berserk ActiveCount | Alice 活动效果 | AttackPower | Stamina |
| --- | ---: | ---: | --- | ---: | ---: |
| 0 初始 | 0 | 0 | 无 | 100 | 100 |
| 1 狂暴启动 | 0 | 1 | 无（瞬时 Cost 已执行） | 100 | 70 |
| 2 狂暴成功、结束 Ability | 0 | 0 | Buff、Cooldown | 150 | 70 |
| 3 开始攻击 | 1 | 0 | Buff、Cooldown | 150 | 70 |
| 4 命中 Bob | 1 | 0 | Buff、Cooldown | 150 | 70 |
| 5 攻击结束 | 0 | 0 | Buff、Cooldown | 150 | 70 |
| 6 狂暴到期 | 0 | 0 | Cooldown | 100 | 70 |
| 7 冷却到期 | 0 | 0 | 无 | 100 | 70 |

假设两个 Spec 都未被移除，在所有步骤中持续存在。启动阶段与消耗提交顺序是示例业务规则，而非默认 API 保证。

### 12.2 Tag 和 Bob 的状态

| 步骤 | Alice Berserk | Alice SuperArmor | Alice Cooldown | Bob 活动中毒 | Bob Health |
| --- | ---: | ---: | ---: | --- | --- |
| 0 初始 | 0 | 0 | 0 | 无 | 100 |
| 1 启动 | 0 | 0 | 0 | 无 | 100 |
| 2 成功 | 1 | 1 | 1 | 无 | 100 |
| 3 攻击 | 1 | 1 | 1 | 无 | 100 |
| 4 命中 | 1 | 1 | 1 | 有 | 80（瞬时结算后） |
| 5 结束 | 1 | 1 | 1 | 有 | 未指定后续周期结算 |
| 6 Buff 到期 | 0 | 0 | 1 | 无（假设已到期） | 未指定 |
| 7 冷却到期 | 0 | 0 | 0 | 无 | 未指定 |

计数只列三个显式示例 Tag，不展开父级计数。周期伤害未给数值或执行时序，因此不虚构 Bob 最终 Health。

### 12.3 操作主要影响的结构

| 操作 | 主要数据变化 |
| --- | --- |
| 初始化 | ActivatableAbilities、SpawnedAttributes |
| 狂暴启动 | Spec 激活状态、体力属性 |
| 狂暴成功 | Buff/Cooldown 活动记录、属性聚合、Tag；Ability 结束 |
| 攻击开始 | 普通攻击 Spec 激活状态 |
| 命中 | Bob 属性变化及活动中毒 |
| 攻击结束 | 普通攻击激活状态，已施加效果不必清除 |
| Buff 到期 | Effect 移除、聚合更新、相关 Tag 撤销 |
| 冷却到期 | 冷却记录及其 Tag 贡献移除 |

读表练习：从步骤2跳到步骤5，Alice 的两个技能依然持有，但都已不激活；Buff 与冷却仍然存在，Bob 的中毒由 Bob 管理。只有当符合独立移除规则时，持有记录和持续效果才消失。这不是 UE 运行日志。

## 13. ASC 的设计角色与调试导航

```mermaid
flowchart TD
    Game["游戏输入 / AI / 战斗逻辑"] --> API["ASC：Give / Activate / Apply / Query / Remove"]
    API --> Ab["ActivatableAbilities"]
    API --> Eff["ActiveGameplayEffects"]
    API --> Tag["GameplayTagCountContainer"]
    API --> At["SpawnedAttributes"]
    Eff --> Agg["AttributeAggregatorMap"]
    Agg --> At
    Eff -.贡献与移除.-> Tag
    API --> Context["ActorInfo / Tasks / Events / Montage"]
    API --> Net["Replication / Prediction"]
```

三个架构角色：State Holder（直接或间接持有运行时状态）、Coordinator（协调各机制）、Network Endpoint（GAS 网络交互入口）。此为基于实现的架构归纳，不是类的官方分类，也不是每个调用都必经 ASC 的断言。

遇到问题时先定位数据：

| 问题 | 首先检查 |
| --- | --- |
| 角色没获得技能 | ActivatableAbilities / GiveAbility |
| 技能已经拥有但未执行 | Spec 激活状态、条件与生命周期 |
| 毒持续时间异常 | 目标 ActiveGameplayEffects、Spec/计时器 |
| 读到的攻击力不符合预期 | 对应 AttributeSet、Aggregator 与有效 Modifier |
| 技能被错误阻止 | Owned Tags、BlockedAbilityTags、Ability 自身条件 |
| 动画或控制角色错误 | ActorInfo、Montage 状态 |
| 客户端状态不一致 | 相应数据的复制条件及预测机制 |

这比试图背诵两千行头文件更有价值。

## 14. 原课堂选择题与解析

1. Alice 已拥有狂暴技能但从未释放。哪种状态合理？
   - A. ActivatableAbilities 中有 Spec，ActiveCount 为0
   - B. ActiveGameplayEffects 已存在狂暴 Buff
   - C. 只有 CDO，没有授予记录
   - D. 必须先激活才能保存技能
2. Alice 施加5秒中毒给 Bob 后正常结束攻击，哪个对象继续管理中毒？
   - A. Alice 的 GameplayAbility 实例
   - B. Alice 的 ActivatableAbilities
   - C. Bob 的 ActiveGameplayEffectsContainer
   - D. AbilitySystemGlobals
3. AttackPower 实际数值和对应 Aggregator 分别在哪里？
   - A. 两者都直接在 ASC 的 TMap 中
   - B. 数值在 AttributeSet，Aggregator 在 ActiveGameplayEffectsContainer
   - C. 数值在 GameplayEffectSpec，Aggregator 在 AttributeSet
   - D. 两者都在 GameplayAbilitySpec

<details>
<summary>答案与解释</summary>

**1. A。** 普通授予与激活是独立操作。没有释放不代表没有 Spec，也不会仅因为持有就自动拥有狂暴增益（忽略另有授予被动规则的情况）。B/C/D 混淆效果、定义与授予。

**2. C。** 持续效果由目标 ASC 管理；Alice 是 Source，不是此中毒记录的持有者。A/B 把行为与影响绑死，D 则把模块级全局资源误认为每个目标的活动容器。

**3. B。** 属性实际数据存于 Set，对应聚合器在效果容器的 Map 中。A 忽略对象边界，C/D 把定义或运行描述误认为实际数值与聚合结构。假设对应 Aggregator 已创建。

</details>

## 15. 源码导航与证据边界

所有引擎链接使用固定 commit `f45729c0b6f097038e72b52d366a62baeca3275b`。本课静态核查下列实际文件（不是完整审计）：

| 文件 | 核查内容 |
| --- | --- |
| [AbilitySystemComponent.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AbilitySystemComponent.h) | 完整头文件，关键成员、继承、Tag API |
| [GameplayAbilitySpec.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayAbilitySpec.h) | Spec 字段、FastArray 容器 |
| [GameplayEffect.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayEffect.h) | ActiveEffect、活动列表、AggregatorMap |
| [GameplayEffectTypes.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayEffectTypes.h) | 真实 Tag Count 容器 |
| [AttributeSet.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AttributeSet.h) | 属性描述与属性值 |
| [AbilitySystemComponent.cpp](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/AbilitySystemComponent.cpp) | 属性注册与访问、Effect 应用与移除、Tag 入口、复制注册 |
| [AbilitySystemComponent_Abilities.cpp](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Private/AbilitySystemComponent_Abilities.cpp) | GiveAbility、Spec 查找等 |

尝试独立的 AbilitySystemComponent_Effects.cpp、AbilitySystemComponent_Tags.cpp 路径返回404；相关实际实现已在 AbilitySystemComponent.cpp 定位，不影响上述核查。未进行 UE 运行测试。引用为原创分析与永久链接，不整段复制引擎实现。

外部参考：[Epic ASC 与 AttributeSet 官方文档](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-ability-system-component-and-gameplay-attributes-in-unreal-engine?application_version=5.8)。

## 16. 本课结论及后续

ASC 的核心价值是把技能授予、活动效果、属性对象、Tag 计数、任务与网络状态组织到同一套运行时协调机制中。不要把所有数据理解为直接存于 ASC，更不要把不同记录的生命周期等同。下一课 Lesson 004：OwnerActor 与 AvatarActor。个人答题证据与掌握级别见 [PROGRESS.md](../PROGRESS.md)。
