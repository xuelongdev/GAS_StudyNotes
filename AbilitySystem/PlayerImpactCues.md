# 玩家受击事件与 Gameplay Cue 蓝图

玩家受到伤害时，`GA_GAS_PlayerImpactCues` 分别监听普通受击和死亡事件。两条分支的事件标签、执行引脚和 Cue 参数可以从当前蓝图保存的数据中核对。

| 资产路径，根目录 /Game/GAS_Learning | 保存的设置 |
| --- | --- |
| Blueprints/AbilitySystem/Abilities/PlayerAbilities/GA_GAS_PlayerImpactCues | 父类 UGAS_GameplayAbility，Instanced Per Actor，AssetTags 含 ActivateOnGiven |
| Blueprints/AbilitySystem/GameplayCues/GC_HitReact | 父类 GameplayCueNotify_Actor，GameplayCueTag 为 GameplayCue.HitReact |
| Blueprints/Characters/Player/Anim/AM_Player_HitReact | 玩家受击蒙太奇资产 |

玩家启动数组同时授予监听能力和玩家死亡能力。监听能力带 `ActivateOnGiven`，让 ASC 在授予时就尝试激活它；如果等到受击之后才开始等待，当次事件就可能已经过去。收到 `GAS_Tags.Events.Player.Death` 后，事件回调以 `GAS_Tags.Abilities.Death` 查询本角色 ASC，尝试激活已授予的死亡能力。收到 `GAS_Tags.Events.Player.HitReact` 时，另一个回调拆开 Payload，用其中的数据执行 `GameplayCue.HitReact`。

## 为什么命中粒子需要三个不同的输入

| GC_HitReact 的 OnExecute 图 | 已保存的连接 | 用途 |
| --- | --- | --- |
| SpawnEmitterAtLocation · Emitter Template | Cue 的 SourceObject 转为 Particle System，成功后接入 | 决定播放哪一种粒子。SourceObject 来自伤害事件的 OptionalObject；为空或类型不匹配时走 Cast Failed 分支，跳过生成节点 |
| SpawnEmitterAtLocation · Location | BreakHitResult 的 ImpactPoint | 把粒子放在此次碰撞的接触点。近战通知把 HitResult 放入上下文，监听能力将 Payload.ContextHandle 传给 Cue 的 EffectContext |
| SpawnEmitterAtLocation · World Context Object | 局部变量 InInstigator，取自 Cue 参数的 Instigator | 让生成节点用攻击者对象找到所属世界。粒子的坐标仍取自 ImpactPoint |

对照 `0ebb21b` 的父版本，Emitter Template 和 Location 已有上述连线，World Context Object 在旧图中没有连接，当前图接到了 InInstigator。近战通知将攻击者 Mesh 的 Owner 写入 Payload.Instigator，监听能力再把它传给 Cue。若排查粒子位置，应先看传入的 HitResult；若攻击者引用为空，应查 Instigator 的来源。

```mermaid
flowchart TD
    source["服务端投射物或近战调用"] -->|"先按 Health 与 Damage 判定"| helper["SendDamageEventToPlayer"]
    helper -->|"向受击者发送"| events["Events.Player.HitReact / Death"]
    events -->|"Death 监听回调，用 Abilities.Death 尝试激活"| death["玩家 ASC 的死亡能力"]
    events -->|"HitReact 监听回调传入 Instigator、SourceObject、EffectContext"| cue["Execute Gameplay Cue With Params：GameplayCue.HitReact"]
    cue -->|"按保存的 Cue 标签匹配"| notify["GC_HitReact.OnExecute"]
    notify -->|"跳转受击蒙太奇 Section 后，粒子转型成功"| fx["按命中点生成粒子"]
    notify -.->|"远端客户端的播放时机与命中位置待联机核验"| remote["远端画面"]
```

同次提交在 C++ 注册了 `GameplayCue.BurstImpact`。`GA_GAS_PlayerImpactCues` 的执行节点和 `GC_HitReact` 类默认对象仍使用 `GameplayCue.HitReact`。只改其中一处会使这对调用与接收标签失去当前的精确匹配。参见[伤害工具函数](../Utils/BlueprintLibrary.md)、[近战通知](../Notifies/MeleeAttack.md)和[玩家角色](../Characters/PlayerCharacter.md)。
