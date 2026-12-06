# Lesson 001 — GAS 究竟在解决什么问题？

> Phase 01 · 基础概念与架构 · 教材修订 v2 · 2026-12-06  
> UE 5.8.4 / commit `f45729c0b6f097038e72b52d366a62baeca3275b`  
> 前置知识：C++、Actor、ActorComponent 的基础概念。无 GAS 使用经验也可阅读。

## 1. 本课目标

Gameplay Ability System（GAS）不是游戏能够实现技能的必要条件。本课先假设没有 GAS，从游戏开发中反复出现的工程问题出发，再推导 Epic 提供的几个核心抽象。读完应能解释为什么需要 Ability、Effect、Attribute、Tag 与 ASC，为什么行为与影响应分离，以及框架解决什么、不解决什么。

本课不要求记住 API；代码均为原创教学示意，省略 UE 反射、头文件、完整的网络和资源管理，不是可直接编译的工程或引擎实现。图表和实验均为静态思想实验（E0），源码证据限于已阅读的设计注释（E1），不声称运行验证。

## 2. 从没有 GAS 的动作游戏开始

Alice 是玩家，Bob 是敌人。两者初始生命 100、体力 100、攻击力 20。角色能移动、攻击、闪避、受击、眩晕、死亡。暂时不考虑联机。

最直接的实现是把数据和行为写在 Character 中：

```cpp
class ACombatCharacter : public ACharacter
{
    float Health = 100;
    float Stamina = 100;
    float AttackPower = 20;

    bool bIsAttacking = false;
    bool bIsDodging = false;
    bool bIsStunned = false;
    bool bIsDead = false;

    void Attack();
    void Dodge();
    void TakeDamage(float Damage);
    void Die();
};
```

普通攻击可能这样写：

```cpp
void ACombatCharacter::Attack()
{
    if (bIsDead || bIsStunned || bIsAttacking)
        return;
    if (Stamina < 10)
        return;

    Stamina -= 10;
    bIsAttacking = true;
    PlayAttackMontage();
}
```

这对于小型游戏完全合理；并不存在必须使用 GAS 的技术要求。随着技能数量、交互规则和联机复杂度增长，我们才开始面临以下问题。

## 3. 问题一：游戏行为不是一次函数调用

刚才的 Attack 同时承担状态检查、资源检查、资源消耗、动画执行四种职责。函数返回不意味着攻击完成。

```mermaid
flowchart LR
    Input["攻击输入"] --> Check["状态与体力检查"]
    Check --> Start["前摇 Startup"]
    Start --> Active["生效 Active"]
    Active --> Recover["后摇 Recovery"]
    Recover --> End["结束与清理"]
    Start -.受击或死亡.-> Cancel["取消与清理"]
    Active -.允许的打断.-> Cancel
    Recover -.允许的取消.-> Cancel
```

| 阶段 | 游戏需要处理的事情 |
| --- | --- |
| 前摇 | 动画启动、准备攻击、等待生效时机 |
| 生效 | 开启碰撞检测、对有效目标结算 |
| 后摇 | 关闭判定、等待结束或允许派生 |
| 结束 | 清理攻击状态、事件监听及资源 |
| 取消 | 处理受击、死亡或其他行为打断后的清理 |

闪避、重攻击、跳跃攻击、施法和必杀技也有类似问题：是否能开始、何时消耗资源、如何等待事件、是否能被打断、如何清理。不同技能的领域逻辑不同，但生命周期管理有共性。

因此我们需要一种具有激活条件、跨帧执行与结束机制的行为抽象。这就是理解 GameplayAbility 的切入点。GAS 不自动定义前摇、生效、后摇的具体战斗规则；这些阶段是本例的游戏设计。

## 4. 问题二：状态及其来源

新增规则如下：

| 行为 | 禁止条件（示例） |
| --- | --- |
| 普通攻击 | 死亡、眩晕 |
| 重攻击 | 死亡、眩晕、体力不足 |
| 闪避 | 死亡、眩晕、定身 |
| 法术 | 死亡、眩晕、沉默 |
| 格挡 | 死亡、破防 |

如果用 bool 表达所有状态，可能越来越多：

```cpp
bool bIsDead;
bool bIsStunned;
bool bIsSilenced;
bool bIsRooted;
bool bIsAttacking;
bool bIsDodging;
bool bIsInvincible;
bool bIsBlocking;
bool bHasSuperArmor;
```

问题不只是成员变量数量，而是多个来源会同时贡献同一个状态。假设重攻击在 0s 产生 3 秒眩晕，陷阱在 1s 产生 5 秒眩晕。

| 时间区间 | 重攻击眩晕 | 陷阱眩晕 | 有效来源 | 可攻击（仅考虑眩晕） |
| --- | --- | --- | ---: | --- |
| [0,1) | 生效 | 未开始 | 1 | 否 |
| [1,3) | 生效 | 生效 | 2 | 否 |
| [3,6) | 已结束 | 生效 | 1 | 否 |
| 6s 以后 | 已结束 | 已结束 | 0 | 是 |

在 3s 执行 bIsStunned = false 会错误地解除陷阱的眩晕。因此要区分状态语义和状态来源。

GameplayTag 可以表示层级化语义：

```text
State.Dead
State.Stunned
State.Silenced
State.Combat.Attacking
State.Combat.Dodging
State.Combat.Invincible
```

Tag 是标识，不会自己施加眩晕、死亡或无敌。技能激活规则、伤害规则、其他系统需要明确消费这些语义。GAS 进一步管理多个来源的贡献和状态变化，后文会用霸体案例推导计数方案。

## 5. 问题三：数值是组合求值，而不只是变量

现在单独考虑属性实验，Alice 基础攻击力为 100（与初始战斗场景的 20 无关）。武器 +20，装备 +30，临时 Buff ×1.5。假设本游戏先加后乘：

```text
Attack = (100 + 20 + 30) × 1.5 = 225
```

直接依次改写最终值：

```cpp
AttackPower += 20;
AttackPower += 30;
AttackPower *= 1.5f;
```

如果卸下武器，再执行 AttackPower -= 20，得到 205。但正确结果应为 (100 + 30) × 1.5 = 195。直接逆运算失败，因为被撤销的贡献已经参与后续运算。

更合理的模型是保留基础值、有效修改规则，并根据规则重新求值：

```mermaid
flowchart TD
    Base["基础值 100"] --> Eval["聚合求值"]
    W["武器 +20"] --> Eval
    E["装备 +30"] --> Eval
    B["Buff ×1.5"] --> Eval
    Eval --> Current["当前值 225"]
```

| 操作 | 有效修改 | 当前攻击力 |
| --- | --- | ---: |
| 初始 | 无 | 100 |
| 装备武器 | +20 | 120 |
| 穿戴装备 | +20、+30 | 150 |
| 施加 Buff | +20、+30、×1.5 | 225 |
| 卸下武器 | +30、×1.5 | 195 |
| 移除 Buff | +30 | 130 |
| 卸下装备 | 无 | 100 |

这种模型使修改可组合、可移除、可重新求值。它引出了 GameplayAttribute、AttributeSet、Modifier 和 Aggregator 等概念。上面只是一种示例计算规则，不能据此认定 GAS 的多 Modifier、乘法、Override 或 Evaluation Channel 总是按这一公式计算。真实算法将在 Phase 04 研究。

## 6. 问题四：行为与行为产生的影响需要分离

普通攻击造成 20 点伤害，重攻击造成 40 点伤害及 2 秒眩晕，毒刃造成 15 点伤害并中毒 5 秒。假设毒刃攻击持续 0.8s，0.4s 命中：

| 时间 | 攻击行为 | 中毒效果 |
| --- | --- | --- |
| 0s | 开始 | 无 |
| 0.4s | 命中 | 开始 |
| 0.8s | 行为完成 | 继续存在 |
| 1.4s、2.4s、3.4s、4.4s | 已结束 | 示例周期伤害 |
| 5.4s | 已结束 | 持续期结束；最后一次周期是否执行取决于规则 |

周期时序只是说明生命周期分离，不是对 UE 同帧计时顺序的断言。

如果中毒完全由攻击对象管理，攻击结束后谁继续执行中毒？攻击者死亡怎么办？陷阱也造成相同中毒时，要复制逻辑吗？

```mermaid
flowchart LR
    A["毒刃 Ability"] --> E["中毒 Effect"]
    T["陷阱"] --> E
    I["其他技能或物品"] --> E
    E --> H["目标属性变化"]
```

GameplayAbility 表达行为，GameplayEffect 表达施加到对象上的影响。行为可以创建、施加和移除效果，但效果并不一定与行为同时结束。不同来源可以施加同一类 Effect；持续效果一般由目标 ASC 的活动效果管理机制维护，而不是让原 Ability 为此一直运行。

## 7. 问题五：联机中的响应与一致性

假设 Alice、Bob 连接 Dedicated Server，Alice 按下攻击键，往返延迟 RTT = 100ms，忽略帧调度、服务器处理和渲染，假设上下行各 50ms。

```mermaid
sequenceDiagram
    participant C as Alice Client
    participant S as Server
    Note over C: t=0 输入攻击
    C->>S: 激活请求
    Note over C: 可预测本地行为及受支持的副作用
    Note over S: t=50ms 验证请求
    S-->>C: 接受或拒绝（示意）
    Note over C: t=100ms 收到响应
    Note over C: 根据确认、拒绝及复制结果校正
```

| 方式 | 理论本地启动时间 | 服务器响应时间 |
| --- | ---: | ---: |
| 等待服务器响应后才启动 | 100ms | 100ms |
| 客户端预测启动 | 0ms（不计本地开销） | 100ms |

预测改善响应，但产生新问题：客户端认为体力充足，服务器认为不足怎么办？已扣除的预测体力如何恢复？如何避免服务器同步回来时重复播放副作用？多个预测行为相互依赖如何处理？

GAS 为受支持的机制提供预测、复制、拒绝和校正基础设施。它不是通用游戏状态 Rollback，不能自动撤销任意 C++ 业务副作用。局部纯表现也不一定属于 GAS 预测。Phase 08/09 将研究真实网络角色、PredictionKey、支持范围与校正流程。

## 8. 从问题推导核心概念

```mermaid
flowchart TD
    Input["输入或外部游戏逻辑"] --> GA["GameplayAbility：行为"]
    GA --> GE["GameplayEffect：施加影响"]
    GA --> Task["AbilityTask：异步工作"]
    GE --> Attr["Attribute：数值"]
    GE --> Tag["GameplayTag：语义"]
    GA --> Cue["GameplayCue：表现"]
    GE --> Cue
    ASC["ASC：运行时协调"] --- GA
    ASC --- GE
    ASC --- Attr
    ASC --- Tag
    Net["Replication / Prediction"] --- ASC
```

这是概念图，不是严格的源码调用图或依赖图；Effect 也可以不经 Ability 施加，Tag 可由其他来源产生，Cue 亦可有其他触发路径。

| 开发问题 | GAS 抽象 | 核心理解 |
| --- | --- | --- |
| 行为激活、执行、结束、取消 | GameplayAbility | 行为有生命周期 |
| 瞬时、持续、周期影响 | GameplayEffect | 行为与影响可分离 |
| 数值存储和聚合 | Attribute / AttributeSet | 基础与有效修改规则 |
| 语义与条件 | GameplayTag | 统一表达状态与规则 |
| 跨帧异步执行 | AbilityTask | 管理任务和相关清理 |
| 视听反馈 | GameplayCue | 表现与业务结果区分 |
| 运行时协调 | AbilitySystemComponent | 管理能力、效果等 |
| 联机 | Replication / Prediction | 同步及支持范围内的预测 |

## 9. 综合案例：狂暴技能 Berserk

### 9.1 完整需求

- 按下技能键消耗 30 体力，播放 1s 启动动画。
- 启动成功后攻击力提高 50%，持续 10s，并获得霸体。
- 狂暴期间不能再次释放狂暴，但仍能攻击、闪避和释放其他技能（启动阶段是否限制并发需另定）。
- 冷却 20s，从启动成功开始。

问题：Ability 应在启动结束（1s）、Buff 结束（11s）、冷却结束（21s）时结束，还是其他时刻？

选择 1s 是合理方案，因为 Ability 本身负责启动行为，而持续增益与冷却可以由独立 Effect 管理。

| 对象（示例资产名） | 职责 | 生命周期 |
| --- | --- | --- |
| GA_Berserk | 执行启动动作，成功后施加效果 | 0–1s |
| GE_BerserkCost | 扣除体力 | 0s 瞬时 |
| GE_BerserkBuff | +50% 攻击力，授予狂暴/霸体 Tag | 1–11s |
| GE_BerserkCooldown | 冷却限制 | 1–21s |

这些 GE 可以是独立配置的资产，不要求各自实现一个不同 C++ 类。由于消耗与冷却在本规则中发生于不同时刻，不能未经分析就认为一个默认 CommitAbility 调用可以直接满足规则；具体提交时机留待 Lesson 026。

```mermaid
gantt
    title Berserk 生命周期（相对秒）
    dateFormat X
    axisFormat %S s
    section Ability
    启动行为 :a, 0, 1s
    section Effects
    狂暴增益与霸体 :b, 1, 10s
    冷却 :c, 1, 20s
```

假设基础攻击力 100、初始体力 100，无恢复、其他 Buff 或其他限制：

| 时刻 | Ability 激活 | 攻击力 | 体力 | 狂暴/霸体 | 冷却 |
| --- | --- | ---: | ---: | --- | --- |
| 0s 消耗后 | 是 | 100 | 70 | 否 | 否 |
| 1s 启动完成 | 否 | 150 | 70 | 是 | 是 |
| 5s | 否 | 150 | 70 | 是 | 剩16s |
| 11s | 否 | 100 | 70 | 否 | 剩10s |
| 21s | 否 | 100 | 70 | 否 | 否 |

这里的关键不变量是：Ability 是否激活与角色是否拥有狂暴状态是两个不同问题。普通攻击可通过 Attribute/Tag 查询当前状态，而无须持有 GA_Berserk 引用。

并非所有 Ability 都应该尽早结束。例如按住格挡、持续施法、蓄力攻击的行为本身持续存在，合理的 Ability 生命周期可能覆盖整个执行过程。判断标准是它负责的行为何时完成，而不是所有影响何时消失。

### 9.2 净化与冷却重置：独立条件

新增两种能力：Purify 仅移除狂暴 Buff；Reset Cooldown 仅清除狂暴冷却。第4秒净化的结果：

| 状态 | 净化前 | 净化后 |
| --- | --- | --- |
| 攻击力 | 150 | 100 |
| 霸体/狂暴 | 有 | 无 |
| Ability | 已结束 | 已结束 |
| 冷却剩余 | 17s | 17s |

净化只需识别符合条件的 Effect，不必重新调用已经结束的 Ability。

另一独立场景：不进行净化，第6秒只重置冷却。此时能否再释放？

若实现仅检查冷却和体力，答案是能；但违反原规则「狂暴期间不能再释放」。正确的领域设计应该同时验证两种限制。

```cpp
// 概念伪代码，不是 GAS API 的完整用法。
bool CanActivateBerserk()
{
    return !HasTag("Cooldown.Berserk")
        && !HasTag("State.Berserk")
        && Stamina >= 30;
}
```

还需根据实际策略处理启动阶段的重复激活、死亡与眩晕。本例不展开实现。

| 狂暴 Buff | 冷却 | 体力 | 只检查冷却和体力 | 同时检查狂暴状态 |
| --- | --- | ---: | --- | --- |
| 有 | 有 | 70 | 禁止 | 禁止 |
| 有 | 无 | 70 | 允许（违反规则） | 禁止 |
| 无 | 有 | 70 | 禁止 | 禁止 |
| 无 | 无 | 70 | 允许 | 允许 |
| 无 | 无 | 20 | 禁止 | 禁止 |

技能可以使用诸如 ActivationBlockedTags 的机制表达状态条件，例如 State.Dead、State.Stunned、State.Berserk，消耗与冷却另有对应检查机制（Lesson 024/026）。重点是将「依赖其他对象」转化为「依赖统一的状态语义」，而不是要求每个技能直接引用眩晕、死亡、Buff 系统。

```mermaid
flowchart TD
    B["Berserk Ability"] --> Q["查询统一状态与资源"]
    S["眩晕来源"] --> Q
    D["死亡逻辑"] --> Q
    F["狂暴 Effect"] --> Q
    C["冷却 Effect"] --> Q
```

## 10. 深入推导：为什么状态管理需要计数

### 10.1 两种效果共同贡献霸体

| Effect | 生效区间 | 授予 Tag |
| --- | --- | --- |
| Berserk | [0,10) | State.SuperArmor |
| Iron Armor | [5,25) | State.SuperArmor |

这里重新以 Buff 生效为时间零点。第12秒，狂暴已经结束，铁甲仍然存在，所以 Alice 仍拥有霸体。

直观实现如下：

```cpp
TSet<FGameplayTag> OwnedTags;

void AddTag(FGameplayTag Tag)
{
    OwnedTags.Add(Tag);
}

void RemoveTag(FGameplayTag Tag)
{
    OwnedTags.Remove(Tag);
}
```

| 时间 | 事件 | TSet | 真实状态 |
| --- | --- | --- | --- |
| 0s | 狂暴生效 | SuperArmor | 有 |
| 5s | 铁甲生效 | SuperArmor | 有 |
| 10s | 狂暴结束 | 空 | 仍有（错误） |
| 25s | 铁甲结束 | 空 | 无 |

TSet 把多个来源压缩为一条存在性记录，丢失贡献数量，不能独立处理增量移除。

### 10.2 推导计数方案

```cpp
TMap<FGameplayTag, int32> TagCounts;

void AddTag(FGameplayTag Tag)
{
    TagCounts.FindOrAdd(Tag)++;
}

void RemoveTag(FGameplayTag Tag)
{
    if (int32* Count = TagCounts.Find(Tag))
    {
        if (--(*Count) <= 0)
        {
            TagCounts.Remove(Tag);
        }
    }
}

bool HasTag(FGameplayTag Tag) const
{
    return TagCounts.FindRef(Tag) > 0;
}
```

这只是独立的教学模型：没有父子 Tag 传播、事件派发、网络复制、错误检测、来源身份或堆叠规则。

| 时间 | 事件 | 计数 | 是否霸体 |
| --- | --- | ---: | --- |
| 0s | 狂暴生效 | 1 | 有 |
| 5s | 铁甲生效 | 2 | 有 |
| 10s | 狂暴结束 | 1 | 有 |
| 12s | 铁甲被净化（替代自然到期） | 0 | 无 |

```mermaid
flowchart LR
    Z["0：无"] -->|"添加狂暴"| O["1：有"]
    O -->|"添加铁甲"| T["2：有"]
    T -->|"移除狂暴"| P["1：仍有"]
    P -->|"移除铁甲"| E["0：无"]
```

计数只关心贡献增减；Effect 管理系统需要知道何时添加或移除对应贡献。引用计数本身不识别来源，因此必须保证增减配对。

### 10.3 状态变化通知

UI、动画或战斗系统往往只关心是否进入和退出某种状态，不关心贡献从1变成2。但另外一些系统确实需要知道每次计数变化。

| 变化 | 状态变化 | NewOrRemoved（概念） | AnyCountChange（概念） |
| --- | --- | --- | --- |
| 0→1 | 进入 | 通知 | 通知 |
| 1→2 | 仍存在 | 不通知 | 通知 |
| 2→1 | 仍存在 | 不通知 | 通知 |
| 1→0 | 退出 | 通知 | 通知 |

GAS 对应的 Tag 事件类型会在 Lesson 014/016 研究；本表不是对所有内部通知路径、堆叠或父子传播的完整保证。

### 10.4 设计取舍

| 实现 | 特点 |
| --- | --- |
| TSet 直接增删 | 简单但在多来源条件下丢失信息 |
| TSet 全量重算 | 从所有有效来源重建，正确但需遍历来源 |
| TMap 计数 | 增量维护，需保证贡献配对，不记录身份 |
| Tag→来源集合 | 能追踪具体来源，但增加存储与维护成本 |

所以 TSet 并非错误的数据结构，错误是把它当作唯一状态来源并进行无来源信息的直接增删。FGameplayTagCountContainer 是 GAS 中后续值得深入研究的机制。

### 10.5 迁移练习

狂暴、铁甲、神圣祝福分别提供霸体；神圣祝福另提供无敌。三者同时生效后，依次移除狂暴、祝福、铁甲。每步两个 Tag 的计数如何？

<details>
<summary>答案及解释</summary>

| 事件 | SuperArmor | Invincible | 霸体 | 无敌 |
| --- | ---: | ---: | --- | --- |
| 初始 | 3 | 1 | 有 | 有 |
| 移除狂暴 | 2 | 1 | 有 | 有 |
| 移除祝福 | 1 | 0 | 有 | 无 |
| 移除铁甲 | 0 | 0 | 无 | 无 |

每个 Effect 只撤销自身贡献。状态存在性由剩余贡献决定。

</details>

## 11. GAS 和动作游戏战斗系统的边界

| 一次近战攻击的步骤 | 框架与领域职责 |
| --- | --- |
| 输入采集、输入缓冲 | 游戏规则；可接入 Enhanced Input |
| 选择连段、攻击派生 | 自行设计动作选择及连段逻辑 |
| 检查激活条件 | GAS 提供 Tag、Cost、Cooldown 等机制 |
| 启动并执行动作 | Ability / AbilityTask 可作为执行载体 |
| 确定生效时机 | 自行定义帧窗口、动画时序 |
| 武器碰撞与命中 | 自行设计 HitBox、HurtBox、Sweep 等 |
| 伤害与状态结算 | Effect / Attribute 可作为基础设施，公式与业务规则仍由游戏定义 |
| 受击、硬直、取消 | 领域仲裁规则，可结合 GAS |
| 特效与声音 | 可利用 GameplayCue |

使用 GAS 的价值是降低共性机制的重复实现与耦合，而不是让框架替你设计动作游戏。对于100技能、200 Buff、50状态、30属性的游戏，这些组合规则仍然复杂，但可以通过统一的行为、效果、语义、属性和网络基础设施组织。自研框架也可以采用类似原则，是否使用 GAS 需要考虑需求和维护成本。

## 12. 源码中的设计证据

本课以以下固定版本文件中的设计注释为依据，尚未追踪完整函数体。

| 源码 | 阅读要点 |
| --- | --- |
| [AbilitySystemComponent.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AbilitySystemComponent.h#L34-L56) | ASC 提供 Ability 授予/管理、Effect 应用/查询/移除、AttributeSet 管理 |
| [GameplayAbility.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/Abilities/GameplayAbility.h#L38-L74) | Ability 表达自定义逻辑，框架提供条件、消耗、冷却、实例化、激活通信与预测 |
| [GameplayEffect.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayEffect.h#L28-L46) | Effect 定义、瞬时与持续生命周期、周期执行、运行时 Spec，现代 GEComponent |
| [GameplayPrediction.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayPrediction.h#L21-L56) | 预测的目标、范围和待解决问题 |

GameplayPrediction 的设计注释列出六类问题：

| 问题 | 含义 |
| --- | --- |
| Can I do this? | 是否允许预测行为 |
| Undo | 拒绝时如何撤销副作用 |
| Redo | 如何避免权威结果重复执行已预测副作用 |
| Completeness | 如何确定必要的副作用都被预测 |
| Dependencies | 如何处理预测行为的依赖链 |
| Override | 如何预测性覆盖服务器掌握的状态 |

这些是设计意图和课程入口，不是完整实现证明。注意当前版本的 Effect 设计已采用 GameplayEffectComponent，不能直接套用所有早期 UE4 教程。

外部资料：[Epic GAS 官方概述](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-ability-system-for-unreal-engine)。具体版本行为仍以源码与运行证据为准。

## 13. 复习题（先作答，再展开答案）

1. 狂暴启动1s、增益10s、冷却20s，何时结束 Ability？A. 启动成功；B. Buff 到期；C. 冷却结束；D. 必须一直运行。
2. 第4秒净化狂暴且不重置冷却，哪项正确？A. 攻击力恢复且霸体消失，冷却保持；B. Ability 重新激活；C. 冷却也消失；D. 属性不变。
3. 没有净化，第6秒仅清除冷却，规则明确狂暴期间不得再释放。A. 必然可释放；B. 仍应由狂暴状态阻止；C. 必须销毁原 Ability；D. 必须重置所有属性。
4. 狂暴与铁甲均授予霸体，狂暴到期而铁甲仍有效。A. 无霸体；B. 仍有霸体；C. 取决于攻击力；D. 无法用状态计数表达。
5. 为什么 TSet 直接移除会失败？A. 无法存储 Tag；B. 无法区分多个来源的贡献；C. 不能存储任何层级标识；D. 必须有网络才可用。
6. GAS 是否自动定义所有技能的攻击判定与连段窗口？A. 是；B. 否，游戏须定义具体规则。

<details>
<summary>答案解析</summary>

1. A 是本例合理设计，因为启动行为完成，影响由独立效果维持；B/C 并非框架要求，只有业务行为确实持续时才考虑长生命周期。
2. A。净化只撤销 Buff，Ability 原先已结束；B/C/D 混淆了相互独立的状态。
3. B。只检查冷却可能得到 A，但违反原始需求，C/D 不是必要操作。
4. B。另一份有效贡献仍存在，A 是直接增删集合造成的错误；攻击力与霸体可独立。
5. B。TSet 可以存储 Tag，但单独的存在性无法表示贡献数量；其他选项不是限制的原因。
6. B。GAS 提供基础设施，具体动作、命中、派生与时序必须由领域规则决定。

</details>

## 14. 本课结论与后续阅读

GAS 从行为执行、影响管理、属性与状态、网络基础设施四个方面组织复杂 Gameplay。核心思想是生命周期分离、状态贡献、组合求值和规则复用。GAS 不是所有项目的必要条件，更不是完整战斗系统。

后续：[Lesson 002 — 模块组成与依赖关系](002-module-architecture.md)。014/016 深入 Tag 计数与事件；024/026 深入激活条件、消耗与冷却；Phase 04/05 深入属性与 Effect；Phase 08/09 深入网络；Phase 10 深入动作战斗边界。

个人掌握情况与复习事项记录在 [PROGRESS.md](../PROGRESS.md)，不属于教材正文。
