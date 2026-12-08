# 死亡与生命值监听蓝图

能力蓝图位于 `/Game/GAS_Learning/Blueprints/AbilitySystem/Abilities`，效果资产位于同级 GameplayEffects 目录。以下设置来自资产注册信息、类默认对象和事件图节点的序列化数据。

| 资产 | 已保存的父类与默认值 |
| --- | --- |
| GA_GAS_ListebForHealthChange | UGAS_GameplayAbility，AssetTags 含 GAS_Tags.Abilities.ActivateOnGiven，Instanced Per Actor，Server Initiated，bDrawDebugs 开启 |
| GA_GAS_Death | UGAS_GameplayAbility，AssetTags 含 GAS_Tags.Abilities.Death，Instanced Per Actor，bDrawDebugs 开启 |
| EnemyAbilities/Melee/GA_GAS_Death_Melee | DeathMontage 为 AM_Death_Melee |
| EnemyAbilities/Ranged/GA_GAS_Death_Ranged | DeathMontage 为 AM_Death_Ranged |
| PlayerAbilities/GA_GAS_Death_Player | 父类 GA_GAS_Death，DeathMontage 为 AM_Death_Player |
| GameplayEffects/GE_Death | Duration Policy 为 Infinite，Stack Limit Count 为 1，目标标签组件配置 GAS_Tags.Status.Dead |

`GA_GAS_ListebForHealthChange` 保留资产文件中的实际拼写。事件图保存了 `K2_ActivateAbility`、`ListenForAttributeChange`、数值小于等于比较、`TryActivateAbilitiesByTag`、`K2_OnEndAbility` 与 `EndTask` 节点。资产数据也包含 `UGAS_AttributeSet.Health` 字段引用。还需在编辑器中确认比较阈值、Tag 引脚的取值或连接，以及结束回调接到了哪个节点。

`GA_GAS_Death` 保存 `GE_Death` 资产引用，并有 `MakeOutgoingSpec`、`BP_ApplyGameplayEffectSpecToSelf`、蒙太奇任务和 `BP_RemoveGameplayEffectFromOwnerWithGrantedTags` 节点。玩家派生类将 `DeathMontage` 指向玩家动画，并把自己的 `K2_ActivateAbility` 执行输出接到父类激活节点。这样可以复用父类死亡流程，同时给玩家选择单独的蒙太奇。实际播放时机仍待运行验证。

父类图中还有 `RespawnCharacter`、`K2_HasAuthority`、`K2_FindPlayerStart`、`K2_SetActorLocation`、`ResetAttributes` 和 `HandleRespawn` 节点。玩家和敌人基蓝图都指定了重置效果。调用顺序、调用端及玩家复活分支是否执行重置仍待核验。参见 [属性效果设置](GameplayEffects.md)。

```mermaid
flowchart TD
    actor["近战与远程敌人蓝图"] -->|"默认启动数组含监听能力，服务端授予"| listener["GA_GAS_ListebForHealthChange"]
    listener -->|"ActivateOnGiven 匹配时由 ASC 尝试激活"| activate["授予后的激活检查"]
    listener -.->|"监听节点、Health 字段及回调引脚待核验"| health["Health 数值变化"]
    health -.->|"比较结果与死亡能力激活引脚待核验"| death["GA_GAS_Death / 敌人死亡能力"]
    death -->|"基础死亡能力资产引用"| effect["GE_Death"]
    effect -->|"目标标签组件的保存值"| tag["GAS_Tags.Status.Dead"]
    death -.->|"效果应用、播放与结束的执行顺序待核验"| done["蒙太奇、效果移除与 RespawnCharacter"]
    player["玩家启动数组"] -->|"服务端授予玩家死亡能力"| pd["GA_GAS_Death_Player"]
    pd -->|"DeathMontage 指定"| pm["AM_Death_Player"]
```

角色的 C++ 生命值回调和蓝图监听代理各自通过 ASC 接收属性变化。参见 [角色基类](../Characters/CharacterBase.md) 和 [属性监听代理](../Tasks/AttributeChangeTask.md)。
