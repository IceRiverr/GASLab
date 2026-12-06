# Lesson 001 — GAS 究竟在解决什么问题？

日期：2026-12-06；Phase 01；状态：已归档；整体掌握 L2（局部预测证据）。基线 UE 5.8.4，commit f45729c0b6f097038e72b52d366a62baeca3275b。

## 核心问题与概念模型

从没有 GAS 的近战游戏出发，Alice、Bob 拥有攻击、闪避、血量、体力、眩晕、死亡等规则。直接在 Character 编写业务逻辑可以工作，GAS 并非必要条件。复杂度增加时，反复出现跨帧行为、资源/状态条件、独立影响、数值组合、异步清理、网络复制与预测等共性问题。

| 问题 | GAS 抽象 |
| --- | --- |
| 行为激活、执行、结束与取消 | GameplayAbility |
| 可独立施加的影响（瞬时/持续/周期） | GameplayEffect |
| 数值及聚合 | GameplayAttribute / AttributeSet |
| 语义标识与条件 | GameplayTag |
| 跨帧异步任务 | AbilityTask |
| 视听反馈 | GameplayCue |
| 协调能力、效果、属性等 | AbilitySystemComponent |
| 网络同步及支持范围内的预测 | Replication / Prediction |

设计价值：将共性机制转为基础设施，以较低耦合、组合和数据驱动的方式增加技能与效果；不是消除业务规则复杂性。Tag 只表达语义，不自动实现眩晕/霸体。GAS 不等于完整战斗系统；输入缓冲、连段、命中检测、帧窗口、取消规则、HitStop 等仍需游戏设计，可利用 GAS 但不是现成方案。

## 关键思想实验（E0，不是实际 UE 测试）

### 行为与效果的生命周期

Berserk：0s 消耗体力 30，0–1s 启动动画，成功后 1–11s 攻击力 +50% 且霸体，1–21s 冷却。Ability 在 1s 结束；Cost 为瞬时 Effect，Buff 和 Cooldown 为相互独立的持续 Effect。Ability 可以创建/施加/移除 Effect，不必为维持 Effect 而持续激活。持续施法或按住格挡则可能要求 Ability 本身持续运行。

第 4 秒净化 Buff：攻击力恢复基础（示例 100），霸体/狂暴消失，Ability 已结束，冷却仍剩 17s。前提是没有其他增益来源。

第 6 秒仅重置冷却且 Buff 仍在：若只检查冷却与体力则能激活，但违反“狂暴期间不能再次释放”的原始规则。应分别检查 Cooldown.Berserk、State.Berserk、体力和其他限制，启动中也需根据实例/并发策略限制重复激活。ActivationBlockedTags 是状态限制的候选配置，具体实现待 024/026 研究。

### Tag 的多个贡献来源

狂暴和铁甲术各授予 State.SuperArmor：0s 狂暴生效，5s 铁甲生效，10s 狂暴结束，12s 铁甲仍在，因此霸体仍存在。TSet 直接增删会丢失来源数量，TMap<Tag,int> 增量计数的简化模型得到 1→2→1→0；也可使用来源集合或全量重算，计数不是来源身份，增减需要配对。实际 GAS 的层级、堆叠及抑制规则待源码课验证。

三来源迁移题：狂暴、铁甲、神圣祝福均贡献霸体，祝福另贡献无敌。初始 (3,1)；移除狂暴 (2,1)；移除祝福 (1,0)；移除铁甲 (0,0)。学习者三步全部正确。NewOrRemoved 与 AnyCountChange 的区分留待 014/016 深入。

### 属性聚合

假定游戏规则为先加后乘，基础 100、武器 +20、装备 +30、Buff ×1.5，结果 225。卸下武器应重新求值为 195，直接从最终值减 20 会得到错误的 205。此为简化模型，不代表所有 GAS Modifier 运算的真实公式；详见 Phase 04。

### 网络预测

100ms RTT 的示意：等待服务器响应才开始本地行为会带来延迟；预测激活可以改善响应，但需处理拒绝、重复副作用、状态校正与依赖。GAS 预测不是通用 Rollback，任意业务 C++ 副作用不会自动恢复。真实网络行为留待 Phase 08/09。

## 源码证据与边界

本课读取固定版本头文件的设计注释，未完整追踪函数体、未编译或运行 UE。

- [AbilitySystemComponent.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/AbilitySystemComponent.h#L34-L56)：Ability、Effect、Attribute 三类主要职责。
- [GameplayAbility.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/Abilities/GameplayAbility.h#L38-L74)：条件、消耗、冷却、实例化、网络预测。
- [GameplayEffect.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayEffect.h#L28-L46)：Effect 生命周期、定义与 Spec、现代 GEComponent。
- [GameplayPrediction.h](https://github.com/IceRiverr/UnrealEngine/blob/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities/Source/GameplayAbilities/Public/GameplayPrediction.h#L21-L56)：Can I do this、Undo、Redo、Completeness、Dependencies、Override 六类设计问题。
- [Epic 官方 GAS 概述](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-ability-system-for-unreal-engine)。

## 实际掌握证据与后续

学习者独立选择 Ability 在启动行为结束时结束，解释 Effect 与冷却独立；正确推导净化后状态；最初认为仅重置冷却即可再次激活，已讲解额外条件但未重新测试。最初认为狂暴结束即无霸体、TSet 足够，经过反例纠正后正确完成三来源计数题。独立解释 GAS 降低新增技能对其他机制的影响及统一进入条件、效果、属性计算；对战斗系统边界明确表示缺乏经验。整体 L2，简化计数局部预测证据，不标记整课 L3；后续复习见 PROGRESS.md。

学习者明确要求后续默认交互式选择题，减少开放式回答；已同步 AGENTS.md。下一课 002：模块组成与依赖。
