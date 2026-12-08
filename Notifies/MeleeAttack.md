# UGAS_MeleeAttack

继承 `UAnimNotifyState`，在通知窗口内逐帧检测 Socket 前方的命中，并向网格所属 Actor 发送事件。源码为 `Source/GAS_Learning/Notifies/GAS_MeleeAttack.h` 与同名 `.cpp`。

## 成员与函数

| 声明 | 设置与用途 |
| --- | --- |
| NotifyTick | public override，检查 MeshComp 与 Owner，执行检测并发送事件 |
| PerformSphereTrace | private const，返回 TArray<FHitResult> |
| SendEventsToActor | private const，整理命中数据并发送 MeleeTraceHit |
| bDrawDebugs | EditDefaultsOnly，默认 false |
| SocketName | EditAnywhere，默认 FX_Trail_01_R |
| SocketExtensionOffset | EditAnywhere，默认 40 |
| SphereTraceRadius | EditAnywhere，默认 60 |

`PerformSphereTrace()` 用 Socket 位置作为 Start，End 为 Start 减去 Socket 前向乘偏移。查询忽略网格 Owner，响应参数只将 Pawn 通道设为 Block，使用 Visibility 通道扫掠半径 60 的球。World 获取失败时返回空数组。调试开启时绘制五秒的检测结果。

## SendEventsToActor

每个命中目标都先检查 ASC，再创建上下文并添加 HitResult，随后要求对象可转型为存活的 `AGAS_BaseCharacters`。以下摘自 `GAS_MeleeAttack.cpp` 的发送函数，保留 Payload 构造及发送部分。

```cpp
const FGameplayTag Tag = GAS_Tags::Events::Enemy::MeleeTraceHit;
FGameplayEventData Payload;
Payload.Instigator = MeshComp->GetOwner();
Payload.Target = PlayerCharacter;
Payload.ContextHandle = ContextHandle;
UAbilitySystemBlueprintLibrary::SendGameplayEventToActor(MeshComp->GetOwner(),Tag,Payload);
```

事件接收者是攻击者的网格 Owner，Payload.Target 是命中角色。当前函数逐条发送命中结果，每次 NotifyTick 都会再次检测。伤害调用的权限、频率及去重由后续调用链决定。

```mermaid
flowchart TD
    tick["本端 NotifyTick"] -->|"MeshComp 与 Owner 有效"| trace["PerformSphereTrace"]
    trace -->|"逐条命中，要求 ASC 与存活 GAS 角色"| context["上下文添加 HitResult"]
    context -->|"保留 HitResult，Instigator 为攻击者，Target 为命中角色"| payload["MeleeTraceHit Payload"]
    payload -->|"发送给攻击者 Mesh Owner"| receiver["攻击者 ASC"]
    receiver -.->|"等待事件和伤害参数引脚待核验"| ability["GA_GAS_Attack_Melee"]
```

## AN_MeleeAttack 蓝图

`/Game/GAS_Learning/Blueprints/Notifies/AN_MeleeAttack` 的父类为本类。资产仍保留 `Received_NotifyTick`、`BP_PerformSphereTrace`、`BP_SendEventsToActors` 以及旧球形检测节点。蓝图回调与 C++ NotifyTick 的具体执行关系需要在编辑器核验。参见 [敌人攻击蓝图](../AbilitySystem/EnemyAttackBlueprints.md)。
