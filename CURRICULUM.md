# GAS Mastery — 课程路线 v1.0

初始规划：12 Phase / 120 Lessons。源码基线与学习协议见 [README](README.md) 和 [AGENTS](AGENTS.md)。实际进度见 [PROGRESS](PROGRESS.md)。

课程按知识依赖排序；前期只引入必要的前置概念，后续专题补齐。阶段验收不另占 Lesson 编号。每课可持续多轮对话，按真实理解调整；复杂内容可增加稳定子编号。下列源码名称为待研究导航，不代表已经完整审计或验证当前版本全部实现。

## Phase 01 — 基础概念与架构（001–008）

**验收目标：** 能解释 ASC 的对象关系、初始化和生命周期，比较 Character 与 PlayerState 持有 ASC 的取舍。

**源码导航：** ASC、GameplayAbilityTypes、AbilitySystemInterface、GameplayAbilities.Build.cs（具体路径、函数及行号在正式课程中核查）。

| Lesson | 核心问题/机制 |
| --- | --- |
| 001 | GAS 试图解决什么问题 |
| 002 | GAS 模块组成与依赖关系 |
| 003 | AbilitySystemComponent 的职责与内部结构 |
| 004 | OwnerActor 与 AvatarActor |
| 005 | FGameplayAbilityActorInfo |
| 006 | ASC 创建与初始化生命周期 |
| 007 | IAbilitySystemInterface 与 ASC 查找机制 |
| 008 | 最小 C++ GAS 工程 |

## Phase 02 — GameplayTag 系统（009–016）

**验收目标：** 能预测层级匹配、多个来源的计数变化与监听结果，正确设计状态语义。

**源码导航：** GameplayTagContainer、GameplayTagsManager、GameplayEffectTypes（具体路径、函数及行号在正式课程中核查）。

| Lesson | 核心问题/机制 |
| --- | --- |
| 009 | GameplayTag 的设计思想 |
| 010 | GameplayTagManager 与 Tag 注册 |
| 011 | Tag 层级结构与匹配算法 |
| 012 | FGameplayTagContainer |
| 013 | FGameplayTagQuery 的表达与求值 |
| 014 | FGameplayTagCountContainer 与引用计数 |
| 015 | Loose Tag、Owned Tag 与 Tag 来源 |
| 016 | Tag 变化事件与监听机制 |

## Phase 03 — GameplayAbility 核心机制（017–028）

**验收目标：** 能从授予追踪到激活、提交、结束和取消，诊断激活失败、重复激活及实例状态问题。

**源码导航：** GameplayAbility、GameplayAbilitySpec、AbilitySystemComponent_Abilities（具体路径、函数及行号在正式课程中核查）。

| Lesson | 核心问题/机制 |
| --- | --- |
| 017 | UGameplayAbility 的对象模型 |
| 018 | FGameplayAbilitySpec 的运行时语义 |
| 019 | AbilitySpecHandle 与技能身份 |
| 020 | FGameplayAbilitySpecContainer |
| 021 | GiveAbility 技能授予机制 |
| 022 | Ability 实例化策略与 CDO |
| 023 | TryActivateAbility 激活入口 |
| 024 | CanActivateAbility 与激活条件检查 |
| 025 | InternalTryActivateAbility 内部激活流程 |
| 026 | CommitAbility、Cost 与 Cooldown |
| 027 | EndAbility 与 CancelAbility |
| 028 | 技能并发、可取消性与 Ability List Scope Lock |

## Phase 04 — Attribute 与 Aggregator（029–038）

**验收目标：** 能预测 Base/Current 变化、多个 Modifier 的求值、移除及 Dirty 传播，解释回调时机。

**源码导航：** AttributeSet、GameplayEffectAggregator（具体路径、函数及行号在正式课程中核查）。

| Lesson | 核心问题/机制 |
| --- | --- |
| 029 | UAttributeSet 的组织方式 |
| 030 | FGameplayAttribute 与反射属性访问 |
| 031 | FGameplayAttributeData |
| 032 | BaseValue 与 CurrentValue |
| 033 | AttributeSet 注册与初始化 |
| 034 | FAggregator 的内部结构 |
| 035 | Modifier 运算与聚合算法 |
| 036 | Modifier Evaluation Channel |
| 037 | Aggregator Dirty 与属性重新计算 |
| 038 | AttributeSet 回调与属性变化委托 |

## Phase 05 — GameplayEffect 系统（039–053）

**验收目标：** 能追踪 Effect 应用、执行、移除、堆叠、捕获和持续条件，设计可验证伤害与 Buff 规则。

**源码导航：** GameplayEffect、GameplayEffectTypes、GameplayEffectComponents、GameplayEffectExecutionCalculation、GameplayModMagnitudeCalculation（具体路径、函数及行号在正式课程中核查）。

| Lesson | 核心问题/机制 |
| --- | --- |
| 039 | UGameplayEffect 定义对象 |
| 040 | FGameplayEffectSpec 运行时应用数据 |
| 041 | FGameplayEffectContext 上下文 |
| 042 | FActiveGameplayEffect 活动效果 |
| 043 | FActiveGameplayEffectsContainer |
| 044 | GameplayEffect 应用调用链 |
| 045 | Instant、Duration、Infinite 的内部区别 |
| 046 | Periodic Effect 与周期执行 |
| 047 | FScalableFloat 与 Magnitude 类型 |
| 048 | Attribute Capture 与 Snapshot |
| 049 | SetByCaller 参数传递 |
| 050 | ModifierMagnitudeCalculation（MMC） |
| 051 | GameplayEffectExecutionCalculation（ExecCalc） |
| 052 | GameplayEffect Stacking 堆叠机制 |
| 053 | GameplayEffectComponent 与 Effect 生命周期扩展 |

## Phase 06 — AbilityTask 与异步执行（054–061）

**验收目标：** 能设计自定义 Task，追踪事件和动画回调，在中断、取消及销毁中正确清理资源。

**源码导航：** GameplayTasks、AbilityTask、WaitGameplayEvent、PlayMontageAndWait（具体路径、函数及行号在正式课程中核查）。

| Lesson | 核心问题/机制 |
| --- | --- |
| 054 | GameplayTasks 框架 |
| 055 | UAbilityTask 对象创建与初始化 |
| 056 | AbilityTask 激活与销毁生命周期 |
| 057 | Delegate 与异步执行模型 |
| 058 | WaitGameplayEvent 与事件派发 |
| 059 | WaitInputPress、WaitInputRelease |
| 060 | PlayMontageAndWait 内部机制 |
| 061 | 自定义 C++ AbilityTask |

## Phase 07 — GameplayCue 系统（062–067）

**验收目标：** 能解释 Cue 路由、生命周期和网络传播，将表现与权威逻辑分离。

**源码导航：** GameplayCueManager、GameplayCueNotify_Static、GameplayCueNotify_Actor（具体路径、函数及行号在正式课程中核查）。

| Lesson | 核心问题/机制 |
| --- | --- |
| 062 | GameplayCue 的设计思想与 Tag 路由 |
| 063 | GameplayCueManager 与 Cue 查找 |
| 064 | GameplayCueNotify_Static |
| 065 | GameplayCueNotify_Actor |
| 066 | Execute、OnActive、WhileActive、Removed |
| 067 | GameplayCue 网络传播、生命周期与对象复用 |

## Phase 08 — 网络复制（068–076）

**验收目标：** 能预测 DS、Owning Client、Simulated Proxy 分别持有哪些信息，诊断复制模式与 RPC 问题。

**源码导航：** ASC、GameplayAbilitySpec、GameplayEffect、FastArraySerializer、网络复制后端（具体路径、函数及行号在正式课程中核查）。

| Lesson | 核心问题/机制 |
| --- | --- |
| 068 | GAS 的 Authority、Owner 与网络角色 |
| 069 | AbilitySystemComponent 的复制布局 |
| 070 | AbilitySpec 与 FastArray 复制 |
| 071 | GameplayAbility 实例及 Subobject 复制 |
| 072 | Attribute 属性复制与 OnRep |
| 073 | ActiveGameplayEffect 的网络复制 |
| 074 | GameplayTag 的网络复制 |
| 075 | Full、Mixed、Minimal 复制模式 |
| 076 | Ability RPC、TargetData 与网络安全策略 |

## Phase 09 — 客户端预测（077–088）

**验收目标：** 能追踪 Key 生成、拒绝、确认、Catch-up 和预测效果恢复，并判断何种行为不能由 GAS 自动回滚。

**源码导航：** GameplayPrediction、AbilitySystemComponent_Abilities、GameplayEffect、AbilityTask（具体路径、函数及行号在正式课程中核查）。

| Lesson | 核心问题/机制 |
| --- | --- |
| 077 | 为什么 GAS 需要客户端预测 |
| 078 | Ability Net Execution Policy |
| 079 | FPredictionKey 数据结构 |
| 080 | FScopedPredictionWindow |
| 081 | LocalPredicted Ability 激活流程 |
| 082 | 服务器接受与拒绝技能激活 |
| 083 | PredictionKey 的确认与 Catch-up |
| 084 | PredictionKey 依赖关系 |
| 085 | Predicted GameplayEffect |
| 086 | Predicted Attribute 的校正机制 |
| 087 | 异步 AbilityTask 中的预测窗口 |
| 088 | GAS 预测边界与不可预测行为 |

## Phase 10 — 动作游戏战斗系统（089–104）

**验收目标：** 能独立设计输入、连段、取消、命中、受击与时序系统，清晰划分 GAS 和独立战斗逻辑的职责。

**源码导航：** GAS 核心、EnhancedInput、AnimMontage、CharacterMovement、MotionWarping（按课定位）（具体路径、函数及行号在正式课程中核查）。

| Lesson | 核心问题/机制 |
| --- | --- |
| 089 | Combat System 与 GAS 的职责边界 |
| 090 | Enhanced Input 与 Ability 输入路由 |
| 091 | Input Buffer 输入缓冲 |
| 092 | 普通攻击的生命周期设计 |
| 093 | 攻击 Startup、Active、Recovery 阶段 |
| 094 | Montage、AnimNotify 与战斗时序 |
| 095 | Combo 连段与攻击派生 |
| 096 | Cancel Window 技能取消窗口 |
| 097 | 技能优先级与互斥仲裁 |
| 098 | HitBox、HurtBox 与命中检测 |
| 099 | TargetData 与命中数据传递 |
| 100 | Damage Pipeline 伤害结算管线 |
| 101 | 受击、硬直、霸体与韧性 |
| 102 | 闪避、无敌帧、格挡与弹反 |
| 103 | Root Motion、Motion Warping 与技能移动 |
| 104 | 固定帧战斗模拟与 GAS 的时间模型（含 HitStop 的时钟边界） |

## Phase 11 — 大型项目工程化（105–112）

**验收目标：** 能比较原生 GAS、Lyra 扩展及独立模块，设计技能授予、装备、AI 和生命周期的工程边界。

**源码导航：** Lyra 示例、GameplayAbilities、StateTree、装备相关实现（具体路径、函数及行号在正式课程中核查）。

| Lesson | 核心问题/机制 |
| --- | --- |
| 105 | Lyra 的 AbilitySystemComponent 扩展 |
| 106 | Lyra 的 Activation Policy 与输入处理 |
| 107 | Activation Group 技能并发模型 |
| 108 | AbilityTagRelationshipMapping |
| 109 | AbilitySet 与技能授予、回收管理 |
| 110 | 装备系统与 GAS 集成 |
| 111 | AI、StateTree 与 GAS 协作 |
| 112 | 数据驱动技能框架与模块化组织 |

## Phase 12 — 调试、性能与底层扩展（113–120）

**验收目标：** 能用可复现证据定位陌生故障，评估性能与网络成本，并完成战斗架构评审。

**源码导航：** GAS 调试及自动化测试、Insights、网络分析、各模块扩展点（具体路径、函数及行号在正式课程中核查）。

| Lesson | 核心问题/机制 |
| --- | --- |
| 113 | GAS Debugger 与 Visual Logger |
| 114 | 技能生命周期故障诊断 |
| 115 | 网络预测异常与状态不一致诊断 |
| 116 | GAS CPU、内存与网络性能分析 |
| 117 | 大量 Actor 与高频技能的性能优化 |
| 118 | GAS 自动化测试与网络测试 |
| 119 | 原生扩展点与修改引擎源码的边界 |
| 120 | 完整战斗系统架构评审与毕业项目 |

## 实践主线

A. GAS Sandbox：普通 Actor/Cube、Tag、属性、Effect，排除动画与网络干扰。
B. Combat Sandbox：Alice、Bob、攻击、体力、Buff、伤害和死亡。
C. Network Combat：Dedicated Server + 两客户端，验证预测拒绝、延迟、丢包、校正与复制角色差异。
D. Action Combat Arena：连段、取消窗口、闪避、格挡、弹反、霸体、受击、空中攻击及多敌人战斗。

实践按问题需要采用 E0–E3，未实际运行的结果必须标记待验证。不要为了完成课表而提前实施工程。

## 贯穿课程的复习与验收

每课按需做无提示解释、结果预测或源码定位；每个 Phase 完成后进行一次陌生案例迁移检查。后续 Lesson 遇到前置误解应返回复习，不机械推进。阶段验收目标为计划目标，不是当前成果。

毕业验收：独立追踪技能调用链；正确预测 Tag/GE/Ability 复杂交互；设计动作游戏战斗系统；诊断多人预测和复制问题；实现必要扩展；说明 GAS 不适用的场景。真实开发与实验是专家能力验证的必要部分。

初始下一课：Lesson 001 — GAS 试图解决什么问题。从没有 GAS 的最小动作游戏出发，识别反复出现的能力、状态、属性及网络问题，推导框架职责。先不实现代码。
