# 玩家受击事件与 Gameplay Cue 蓝图

玩家受到伤害时，`GA_GAS_PlayerImpactCues` 分别监听普通受击和死亡事件。两条分支的事件标签、执行引脚和 Cue 参数可以从当前蓝图保存的数据中核对。

| 资产路径，根目录 /Game/GAS_Learning | 保存的设置 |
| --- | --- |
| Blueprints/AbilitySystem/Abilities/PlayerAbilities/GA_GAS_PlayerImpactCues | 父类 UGAS_GameplayAbility，Instanced Per Actor，AssetTags 含 ActivateOnGiven |
| Blueprints/AbilitySystem/GameplayCues/GC_HitReact | 父类 GameplayCueNotify_Actor，GameplayCueTag 为 GameplayCue.HitReact |
| Blueprints/AbilitySystem/GameplayCues/GC_BurstImpact | 父类 GameplayCueNotify_Burst，GameplayCueTag 为 GameplayCue.BurstImpact |
| Blueprints/Characters/Player/Anim/AM_Player_HitReact | 玩家受击蒙太奇资产 |

玩家启动数组同时授予监听能力和玩家死亡能力。`ActivateOnGiven` 让 ASC 在授予监听能力时就尝试激活它，以便接收之后的伤害事件。服务端在扣血前选择事件；普通命中和致死命中只走各自的回调。

摘自 `Source/GAS_Learning/Utils/GAS_BlueprintLibrary.cpp` 的 `SendDamageEventToPlayer()`，第 91～98 行，省略空行。

```cpp
UGAS_AttributeSet* AttributeSet = Cast<UGAS_AttributeSet>(PlayerCharacter->GetAttributeSet());
if (!AttributeSet) return;
const bool bLethal = AttributeSet->GetHealth() - Damage <= 0.f;
const FGameplayTag EventTag = bLethal ? GAS_Tags::Events::Player::Death : GAS_Tags::Events::Player::HitReact;
Payload.OptionalObject = OptionalParticleSystem;
UAbilitySystemBlueprintLibrary::SendGameplayEventToActor(PlayerCharacter, EventTag,Payload);
```

普通命中由等待 HitReact 的回调执行 `GameplayCue.HitReact`。致死命中先按 `GAS_Tags.Abilities.Death` 尝试激活死亡能力，再从该节点的执行输出调用 `ExecuteGameplayCueOnActor`，目标接 `GetAvatarActorFromActorInfo`。这会把爆发效果发给受击玩家的角色。两个节点之间没有用激活返回值作条件，因此死亡能力激活失败也会继续请求 Cue。对照 `0ebb21b` 与 `1bd6da5`，死亡回调正是在这里接上了 `GameplayCue.BurstImpact`。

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
    events -->|"Death 回调，以 Abilities.Death 查询玩家 ASC"| death["TryActivateAbilitiesByTag"]
    death -->|"执行输出，目标接玩家 Avatar"| burst["ExecuteGameplayCueOnActor：GameplayCue.BurstImpact"]
    burst -->|"有 ASC 的目标在权限端执行，按标签分派"| defaults["GC_BurstImpact：先执行 Burst Effects"]
    defaults -->|"默认生成条件通过，执行配置后调用"| extra["OnBurst：尝试播放命中自带的粒子"]
    events -->|"HitReact 监听回调传入 Instigator、SourceObject、EffectContext"| cue["Execute Gameplay Cue With Params：GameplayCue.HitReact"]
    cue -->|"按保存的 Cue 标签匹配"| notify["GC_HitReact.OnExecute"]
    notify -->|"跳转受击蒙太奇 Section 后调用"| shake["PlayWorldCameraShake"]
    shake -->|"随后将 SourceObject 转为 Particle System，成功时"| fx["按命中点生成粒子"]
    notify -.->|"远端客户端的播放时机与命中位置待联机核验"| remote["远端画面"]
```

## 普通受击为什么把两个半径都设为 1000

`GC_HitReact.OnExecute` 中，`Play World Camera Shake` 的 Epicenter 接受击角色的位置，Shake 指定 `BP_ImpactCameraShake`。UE 5.6 的 `PlayerCameraManager.cpp` 在 `CalcRadialShakeScale()` 中按**相机到震中的距离**计算强度。当前 Inner Radius 和 Outer Radius 都是 1000，因此 999 个 UE 单位处系数为 1，恰好 1000 或更远为 0。两个半径相等就没有渐弱区间，调整 Falloff 也不会改变这道边界。粒子转型在镜头节点之后执行，所以命中事件没有携带粒子也能走到镜头节点。

## 致死命中为什么同时配置 Burst Effects 和 OnBurst

`GC_BurstImpact` 的类默认值把 Burst Particles 的 Niagara System 设为 `/Game/GAS_Learning/FX/NS_Burst`，把 Burst Camera Shake 设为 `BP_DeathCameraShake`。UE 5.6 的 `GameplayCueNotify_Burst.cpp` 在默认生成条件通过后先执行 `BurstEffects.ExecuteEffects()`，再调用蓝图 `OnBurst`。这样，死亡自带的 Niagara 和镜头反馈可以独立于武器的命中粒子。

`OnBurst` 从 Cue 参数取 SourceObject，成功转成 Particle System 时才在 HitResult 的 ImpactPoint 生成额外粒子。比如投射物使用伤害函数默认的空粒子参数，这次转型会失败，但已经执行的 Burst Effects 不受影响。Burst 粒子条目的 Override Spawn Condition 和 Override Placement Info 均关闭，该条目使用 Cue 的默认生成条件和放置规则。

| 镜头资产，位于 `/Game/GAS_Learning/FX` | Wave Oscillator 的平移设置 | 时间设置与可见效果 |
| --- | --- | --- |
| BP_ImpactCameraShake | X 振幅 0，Y 和 Z 振幅均为 6，频率分别为 4 和 7 | 持续 0.25 秒，淡入 0.05 秒，淡出 0.1 秒。普通命中产生短促的双轴摇动 |
| BP_DeathCameraShake | X、Y 振幅均为 0，Z 振幅 10、频率 5 | 持续 2 秒，淡入 0.05 秒，淡出 1 秒。死亡反馈沿 Z 轴摇动，后半段逐渐收住 |

两个镜头蓝图都继承 `CameraShakeBase`。死亡 Cue 的 Burst Camera Shake 只覆写了镜头类，沿用 UE 5.6 的 `bPlayInWorld = false`。在收到 Cue 的机器上，`FGameplayCueNotify_CameraShakeInfo::PlayCameraShake()` 查找目标的本地玩家控制器，有 Camera Manager 才启动震动。普通受击的 1000 单位半径只属于 `GC_HitReact` 的世界震动节点。不同客户端实际收到 Cue 的时机及镜头表现仍待联机核验。参见[伤害工具函数](../Utils/BlueprintLibrary.md)、[近战通知](../Notifies/MeleeAttack.md)和[玩家角色](../Characters/PlayerCharacter.md)。
