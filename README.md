# GASLab — Unreal Engine GAS Mastery

> 北极星：建立对 Gameplay Ability System 的源码级理解，能够独立解释、预测、诊断、设计和扩展其运行机制，并将知识应用于高质量动作游戏开发。

GASLab 是个人长期学习与研究实验室，也是一套持续编写的《Unreal Engine GAS 源码深度解析》正式技术教材，不是以功能数量为目标的战斗框架。Chat 是主要学习场所，GitHub 是持久化知识与证据载体，Codex 和本地 UE 按需承担实验实现与运行。AI 帮助学习者理解，而不是替代学习者理解。

## 开始或继续学习

1. 阅读 [AGENTS.md](AGENTS.md)：教学与研究协议。
2. 阅读 [CURRICULUM.md](CURRICULUM.md)：12 个阶段、120 个初始课程单元。
3. 阅读 [PROGRESS.md](PROGRESS.md)：实际学习位置、掌握程度、待解决问题。
4. 每次只研究一个 Lesson，允许多轮讨论；经学习者确认才结束本课并归档。

在新 Chat 中输入：

> 继续 GASLab 学习：https://github.com/IceRiverr/GASLab 。先读取 AGENTS.md、CURRICULUM.md、PROGRESS.md，再根据进度继续一课。引擎源码：https://github.com/IceRiverr/UnrealEngine 。以源码为依据，优先帮助我建立理解，不要自动推进或实施代码。

普通 Chat 不保证自动发现仓库内 AGENTS.md，显式提供此入口。若连接不可用，应说明，不能假装已读。

## 研究基线

- Unreal Engine 5.8.4，官方 Fork：[IceRiverr/UnrealEngine](https://github.com/IceRiverr/UnrealEngine)，初始 release 快照：`f45729c0b6f097038e72b52d366a62baeca3275b`（初始化时查询到的分支头；正式课程仍需核查文件与版本）。
- [GameplayAbilities 插件](https://github.com/IceRiverr/UnrealEngine/tree/f45729c0b6f097038e72b52d366a62baeca3275b/Engine/Plugins/Runtime/GameplayAbilities)；同时研究 GameplayTags、GameplayTasks、网络、动画等相关模块。
- C++ 为主，Blueprint 为辅。优先读真实源码，再读 [Epic GAS 文档](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-ability-system-for-unreal-engine)、[Lyra](https://dev.epicgames.com/documentation/en-us/unreal-engine/abilities-in-lyra-in-unreal-engine)、[tranek/GASDocumentation](https://github.com/tranek/GASDocumentation)。外部资料需标注适用版本。
- 单机机制先行，再研究权威服务器、复制、预测；动作游戏重点为输入缓冲、取消窗口、连段、命中结算、受击及固定帧与 GAS 时间模型的边界。

## 目标目录（按需增长）

```text
GASLab/
  README.md
  AGENTS.md
  CURRICULUM.md
  PROGRESS.md
  lessons/       # 可脱离 Chat 独立阅读的正式教材
  wiki/          # 成熟主题的综合知识
  experiments/   # 实验规格、证据与结论
  references/    # 按需积累资料与源码索引
  project/       # 未来实际 UE 工程
```

不预生成空白课程或 UE 工程。每课经确认后编写为独立教材，保留完整推导、代码示例、图表、源码依据、反例和练习解析；归档不是摘要。个人掌握情况单独维护在 PROGRESS.md。

## 已归档教材

- [Lesson 001 — GAS 究竟在解决什么问题？](lessons/001-why-gas.md)
- [Lesson 002 — GAS 的模块组成与依赖关系](lessons/002-module-architecture.md)
- [Lesson 003 — AbilitySystemComponent 的职责与内部结构](lessons/003-ability-system-component.md)

完整课程目录见 [CURRICULUM.md](CURRICULUM.md)。读者无需原始 Chat 即可学习已归档章节。

## 成功标准

能从源码独立追踪调用链、解释状态变化、预测异常场景、诊断实际故障、设计可维护的动作游戏战斗架构，并知道何时不该使用 GAS。完成目录不等于成为专家；必须通过迁移、实验和真实开发验证。

## 源码与权限

研究时可通过有权限的 UE Fork 阅读完整源码并精确引用路径、符号和提交。GASLab 初始化时仍为公开仓库；不提交 Epic 原始实现或其他受限制的资料。转私有后也应遵守 Unreal Engine EULA 的源码分发与访问约束；私有不等于无限制转载。优先保存自己的解释、原创实验和源码永久链接。不得修改上游引擎仓库，除非另有明确授权。
