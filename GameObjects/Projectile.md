# AGAS_Projectile

继承 `AActor`，以静态网格作为根组件，使用 `UProjectileMovementComponent` 移动。源码为 `Source/GAS_Learning/GameObjects/GAS_Projectile.h` 与同名 `.cpp`。

## 成员与构造函数

| 声明 | 可见性与设置 | 职责 |
| --- | --- | --- |
| Damage | public，EditAnywhere、BlueprintReadOnly，ExposeOnSpawn，ClampMin 0.0，默认 25 | 暴露给生成节点的伤害参数 |
| SpawnImpactEffects() | public，BlueprintImplementableEvent | 服务端应用效果后调用的命中表现入口 |
| MeshComponent | private，VisibleAnywhere | 静态网格根组件 |
| ProjectileMovement | private，VisibleAnywhere | 投射物移动组件 |
| DamageEffect | private，EditDefaultsOnly | 应用于玩家的效果类 |
| NotifyActorBeginOverlap | public override | 重叠时检查目标、应用效果并销毁自身 |

构造函数关闭 Actor Tick，创建 Mesh 与 ProjectileMovement，并设置 `bReplicates = true`。初速度、生命周期、网格和伤害效果在蓝图中配置。

## NotifyActorBeginOverlap

函数先执行父类重叠回调，将 `OtherActor` 转为 `AGAS_PlayerCharacter`，检查玩家是否存活、是否持有 ASC，再用 `HasAuthority()` 检查投射物自身的网络权限。随后构造事件数据，Instigator 为投射物 Owner，Target 为命中玩家，再调用工具函数处理事件与伤害。

以下摘自 `GAS_Projectile.cpp` 的 `NotifyActorBeginOverlap()`，保留 Payload 到销毁的部分，省略空行。

```cpp
FGameplayEventData Payload;
Payload.Instigator = GetOwner();
Payload.Target = PlayerCharacter;
UGAS_BlueprintLibrary::SendDamageEventToPlayer(PlayerCharacter, DamageEffect, Payload,GAS_Tags::SetByCaller::Projectile,Damage);
SpawnImpactEffects();
Destroy();
```

```mermaid
flowchart TD
    overlap["NotifyActorBeginOverlap"] -->|"目标为存活玩家，ASC 有效且 HasAuthority"| payload["Payload：Owner 为 Instigator，玩家为 Target"]
    payload -->|"传入 Damage 与 Projectile DataTag"| helper["SendDamageEventToPlayer"]
    helper -->|"先选择并发送玩家受击或死亡事件，再应用效果"| target["玩家 ASC"]
    helper -->|"调用返回后"| impact["SpawnImpactEffects"]
    impact -->|"随后"| destroy["Destroy"]
```

Payload 的 Instigator 依赖生成节点的 Owner 赋值。工具函数中的效果上下文另由目标 ASC 创建，击杀归属需核验效果上下文中的 Instigator。

## BP_GAS_Projectile 的设置

资产路径为 `/Game/GAS_Learning/GameObjects/BP_GAS_Projectile`，保存的父类为 `AGAS_Projectile`。

| 字段 / 组件 | 已核验的保存值 |
| --- | --- |
| DamageEffect | GE_Enemy_Ranged_Damage |
| InitialLifeSpan | 10 秒 |
| ProjectileMovement.InitialSpeed | 3000 |
| Mesh.StaticMesh | GameObjects/Mesh/SM_Projectile |
| Mesh.BodyInstance.CollisionEnabled | QueryOnly |
| Mesh.BodyInstance.CollisionProfileName | OverlapAll |
| Mesh.BodyInstance.ObjectType | WorldStatic |

蓝图覆盖 `SpawnImpactEffects`，图中保存 `SpawnEmitterAtLocation`、`K2_GetComponentLocation` 与 `K2_GetComponentToWorld` 节点，并引用 `P_Dragon_Fireball_Projectile`。C++ 在服务端效果应用后调用该事件。表现是否通过其他节点转发至客户端，以及粒子参数连线待核验。

远程攻击能力保存投射物类引用及生成节点，也包含 `K2_HasAuthority`、`GetSocketTransform`、`GetForwardVector` 和 `MakeRotFromX` 节点。生成端、Socket 名、位置旋转、Owner、Instigator 和 Damage 引脚均待核验。

```mermaid
flowchart TD
    attack["GA_GAS_Attack_Ranged"] -->|"资产保存生成类引用"| projectile["BP_GAS_Projectile"]
    attack -.->|"权限、Socket 与生成引脚待核验"| spawn["SpawnActorFromClass"]
    spawn -.->|"运行时生成参数待核验"| projectile
    projectile -->|"DamageEffect 默认类"| effect["GE_Enemy_Ranged_Damage"]
    effect -->|"Health 的 AddBase 修饰量读取 -Damage"| value["玩家 Health"]
```

参见 [远程攻击](../AbilitySystem/SearchForTarget.md)、[属性效果](../AbilitySystem/GameplayEffects.md) 和 [属性集](../AbilitySystem/AttributeSet.md)。
