# 玩家受击事件与 Gameplay Cue 蓝图

资产数据核对了以下父类和节点。事件引脚与播放时机仍需在编辑器中确认。

| 资产路径，根目录 /Game/GAS_Learning | 保存的设置 |
| --- | --- |
| Blueprints/AbilitySystem/Abilities/PlayerAbilities/GA_GAS_PlayerImpactCues | 父类 UGAS_GameplayAbility，Instanced Per Actor，AssetTags 含 ActivateOnGiven |
| Blueprints/AbilitySystem/GameplayCues/GC_HitReact | 父类 GameplayCueNotify_Actor，GameplayCueTag 为 GameplayCue.HitReact |
| Blueprints/Characters/Player/Anim/AM_Player_HitReact | 玩家受击蒙太奇资产 |

玩家启动数组依次为 Primary、Secondary、Teriary、击杀监听和 PlayerImpactCues。PlayerImpactCues 图中保存两个 WaitGameplayEvent 节点，以及 Events.Player.HitReact 和 Events.Player.Death 标签。GC_HitReact 保存 OnExecute 与 PrintString 节点。

```mermaid
flowchart TD
    source["服务端投射物或近战调用"] -->|"先按 Health 与 Damage 判定"| helper["SendDamageEventToPlayer"]
    helper -->|"向受击者发送"| events["Events.Player.HitReact / Death"]
    events -.->|"等待标签及回调引脚待核验"| ability["GA_GAS_PlayerImpactCues"]
    ability -.->|"Cue 调用与受击动画连接待核验"| cue["GC_HitReact / AM_Player_HitReact"]
```

参见 [伤害工具函数](../Utils/BlueprintLibrary.md) 和 [玩家角色](../Characters/PlayerCharacter.md)。
