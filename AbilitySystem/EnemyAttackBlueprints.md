# 敌人攻击蓝图与近战通知

资产以 `/Game/GAS_Learning/Blueprints` 为根。近战与远程攻击能力的父类均为 `UGAS_GameplayAbility`，AssetTags 均保存 `GAS_Tags.Abilities.Enemy.Attack`，实例策略为 Instanced Per Actor，网络执行策略为 Server Only。

## 攻击能力

| 资产 | 已核验的节点或配置 |
| --- | --- |
| AbilitySystem/Abilities/EnemyAbilities/Melee/GA_GAS_Attack_Melee | Array_Random、蒙太奇任务、SendGameplayEventToActor、K2_EndAbility、K2_OnEndAbility |
| AbilitySystem/Abilities/EnemyAbilities/Ranged/GA_GAS_Attack_Ranged | Array_Random、蒙太奇任务、投射物生成节点、SendGameplayEventToActor、K2_EndAbility |
| Characters/Enemy/BP_Enemy_Melee | 启动数组包含 GA_GAS_Attack_Melee |
| Characters/Enemy/BP_Enemy_Ranged | 启动数组包含 GA_GAS_Attack_Ranged |

两项攻击资产均保存 EndAttack 标签。随机蒙太奇数组、事件目标与结束分支的引脚连线待核验。

## AN_MeleeAttack 与原生通知

`Notifies/AN_MeleeAttack` 继承 `UGAS_MeleeAttack`。保存的默认 Socket 为 `FX_Trail_01_R`，球形检测半径为 60。函数图包括 `Received_NotifyTick` 与 `BP_PerformSphereTrace`，含 `GetOwner`、`GetSocketTransform`、`GetForwardVector`、`SphereTraceMulti` 及向量运算节点。

`Characters/Enemy/Anim/Melee/AM_Attack_Melee_1` 中有一个该通知的实例。通知窗口、检测起终点、忽略列表、命中去重和伤害应用连线待核验。

```mermaid
flowchart TD
    search["服务端 SearchForTarget.Attack"] -->|"按 Enemy.Attack 标签尝试激活"| query["ASC 查询已授予能力"]
    melee["近战启动数组"] -->|"提供近战攻击 Spec"| query
    ranged["远程启动数组"] -->|"提供远程攻击 Spec"| query
    query -->|"按对应 Spec 激活"| attack["GA_GAS_Attack_Melee / Ranged"]
    attack -.->|"Array_Random 与蒙太奇任务连线待核验"| montage["对应攻击蒙太奇"]
    montage -->|"AM_Attack_Melee_1 保存通知实例"| notify["AN_MeleeAttack"]
    notify -.->|"NotifyTick 至球形检测的引脚待核验"| trace["SphereTraceMulti"]
    attack -.->|"发送目标与时机待核验"| event["EndAttack"]
    event -->|"目标 ASC 的等待代理收到事件"| restart["StartSearch"]
```

两类敌人的动画资产分别位于 `Characters/Enemy/Anim/Melee` 和 `Characters/Enemy/Anim/Ranged`。参见 [索敌能力](SearchForTarget.md)、[敌人角色](../Characters/EnemyCharacter.md) 和 [投射物](../GameObjects/Projectile.md)。

近战能力图保存了 `WaitGameplayEvent`、`SendDamageEventToPlayer`、`HasMatchingGameplayTag` 与 `GAS_Tags.SetByCaller.Melee`。具体命中回调、伤害量及重复命中的处理连线待核验。原生通知的扫描与事件发送见 [UGAS_MeleeAttack](../Notifies/MeleeAttack.md)。

### 为什么近战能力单独指定 ImpactParticle

`GA_GAS_Attack_Melee` 当前的类默认值把 `ImpactParticle` 设为 `P_Dragon_Fireball_WorldImpact`。在 `bcc72b4` 的父版本中，这个默认对象已指定 `DamageEffect = GE_Enemy_Melee_Damage`，但没有保存粒子字段。两项设置各有用途：伤害效果按 Melee 标签读取扣血量，粒子资源则可以随这一次命中的事件交给受击者。换一个粒子不会改变效果里的 Health 修饰量。

```mermaid
flowchart TD
    melee["服务端近战能力的 ImpactParticle"] -->|"连接 OptionalParticleSystem 引脚"| helper["SendDamageEventToPlayer"]
    helper -->|"写入 Payload.OptionalObject，再向玩家发送事件"| receiver["玩家的 HitReact 或 Death 事件"]
    helper -->|"另用 DataTag 写入负伤害并应用 GE"| health["目标 ASC 的 Health"]
    receiver -->|"HitReact 分支将 OptionalObject 传给 Cue 的 SourceObject"| fx["GC_HitReact 的粒子模板"]
    fx -.->|"远端播放待联机核验"| client["客户端画面"]
```

可选参数留空时，C++ 会把事件的 OptionalObject 写为空，随后仍按原流程应用伤害。若近战能扣血却看不到粒子，应分别核对近战能力的资源默认值、伤害节点的可选参数引脚，以及受击 Cue 读取的参数。参见[伤害工具函数](../Utils/BlueprintLibrary.md)和[玩家受击 Cue](PlayerImpactCues.md)。
