# UGAS_BlueprintLibrary 与 EHitDirection

源码：`Source/GAS_Learning/Utils/GAS_BlueprintLibrary.h`、`GAS_BlueprintLibrary.cpp`。核对日期：2026-11-05。

## 头文件：枚举与类声明

`EHitDirection : uint8` 标记为 `UENUM(BlueprintType)`，枚举值依次为 Left、Right、Forward、Back。

`UGAS_BlueprintLibrary` 继承 `UBlueprintFunctionLibrary`，没有成员变量或自定义构造函数。方向相关的两个 public 静态函数标记为 `BlueprintPure`：

| 声明 | 输入与返回值 |
| --- | --- |
| `GetHitDirection(const FVector& TargetForward, const FVector& ToInstigator)` | 接收目标前向和指向发起者的向量，返回 EHitDirection |
| `GetHitDirectionName(const EHitDirection& HitDirection)` | 接收枚举，返回 FName |

方向函数直接使用传入的向量和枚举。

## GetHitDirection：点积与前后判定

摘自 `GAS_BlueprintLibrary.cpp` 的 `GetHitDirection()`，仅保留点积和 Back 分支，省略行尾注释：

```cpp
const float Dot = FVector::DotProduct(TargetForward, ToInstigator);
if (Dot < -0.5f)
{
    return EHitDirection::Back;
}
```

函数直接使用传入向量，不在内部归一化或投影到水平面。调用者应传入有效的方向向量。向量长度会改变点积，可能让同一方向落入不同的判定分支。

## GetHitDirection：叉积与左右判定

当 `Dot < 0.5f` 且未进入 Back 分支时，函数检查叉积。摘自同一函数，仅保留该分支内部代码，省略注释与空行：

```cpp
const FVector Cross = FVector::CrossProduct(TargetForward, ToInstigator);
if (Cross.Z < 0.f)
{
    return EHitDirection::Left;
}
return EHitDirection::Right;
```

不进入以上两个点积分支时返回 Forward。边界值按实际比较符处理：

| 条件（按执行顺序） | 返回 |
| --- | --- |
| Dot < -0.5 | Back |
| -0.5 ≤ Dot < 0.5，Cross.Z < 0 | Left |
| -0.5 ≤ Dot < 0.5，Cross.Z ≥ 0 | Right |
| Dot ≥ 0.5 | Forward |

所以 Dot 等于 -0.5 时进入左右分支，等于 0.5 时返回 Forward。零向量输入会得到 Dot = 0、Cross.Z = 0，按当前分支返回 Right；源码没有“无效方向”枚举或输入检查。

```mermaid
flowchart TD
    input["TargetForward 与 ToInstigator"] -->|"DotProduct"| back{"Dot 小于 -0.5？"}
    back -->|"是"| backResult["Back"]
    back -->|"否"| side{"Dot 小于 0.5？"}
    side -->|"否，包括等于 0.5"| forward["Forward"]
    side -->|"是，CrossProduct 后"| cross{"Cross.Z 小于 0？"}
    cross -->|"是"| left["Left"]
    cross -->|"否，包括等于 0"| right["Right"]
```

## GetHitDirectionName：枚举与名称映射

该函数使用 switch，映射 Left、Right、Forward、Back 为同名 `FName`。以下摘自该函数，仅保留 switch 内的 case 和 default：

```cpp
case EHitDirection::Left:
    return FName("Left");
case EHitDirection::Right:
    return FName("Right");
case EHitDirection::Forward:
    return FName("Forward");
case EHitDirection::Back:
    return FName("Back");
default:
    return FName("None");
```

None 是 default 分支返回的名称，不是 EHitDirection 的一个声明值。名称可供外部逻辑使用，但本类没有按名称查找动画或蒙太奇片段的实现。

## 与 UGAS_HitReact 的数据关系

[UGAS_HitReact](../AbilitySystem/HitReact.md) 的 `AvatarForward` 和 `ToInstigator` 在意义上对应这里的两个输入；缓存函数已归一化 ToInstigator，但同位置和输入有效性仍需调用者处理。

```mermaid
flowchart LR
    cache["HitReact 的两个向量成员"] -.->|"蓝图是否连接到参数，待核验"| direction["GetHitDirection"]
    direction -->|"返回 EHitDirection，可作为输入"| name["GetHitDirectionName"]
    name -.->|"名称用于动画选择或片段跳转，待核验"| animation["受击动画逻辑"]
```

虚线关系未在当前 C++ 中直接调用，需在能力蓝图核验；两个静态函数可独立使用，不要求固定连续调用。

## FindClosestActorWithTag

`GAS_BlueprintLibrary.h` 声明蓝图可调用函数和 `FClosestActorWithTagResult`。结果包含弱引用 Actor 和浮点 Distance。函数对匹配 Actor Tag 的对象检查角色类型及存活状态，再比较与 Origin 的三维直线距离。没有有效目标时，返回空 Actor 和 `TNumericLimits<float>::Max()`。

```mermaid
flowchart TD
    tag["WorldContext / Origin / GameplayTag"] -->|"以 Tag.GetTagName 查询 Actor Tags"| candidates["GetAllActorsWithTag"]
    candidates -->|"排除空对象与非存活 GAS 角色"| valid["有效候选"]
    valid -->|"按 FVector.Dist 取最小值"| result["FClosestActorWithTagResult"]
    result -->|"服务端索敌读取 Actor"| search["UGAS_SearchForTarget.Search"]
```

参见 [玩家的 Actor Tag](../Characters/PlayerCharacter.md) 和 [索敌能力](../AbilitySystem/SearchForTarget.md)。

## SendDamageEventToPlayer

公开的 BlueprintCallable 静态函数接收 Target、DamageEffect、按引用传入的 Payload、DataTag、Damage，以及默认值为 nullptr 的 OptionalParticleSystem。它要求目标是存活的 GAS 角色，并取得自定义属性集，以当前 Health 减 Damage 的结果选择玩家 Death 或 HitReact 事件。

以下摘自 `GAS_BlueprintLibrary.cpp` 的该函数，保留事件选择和发送部分以及后续 ASC 检查。

```cpp
const bool bLethal = AttributeSet->GetHealth() - Damage <= 0.f;
const FGameplayTag EventTag = bLethal ? GAS_Tags::Events::Player::Death : GAS_Tags::Events::Player::HitReact;
Payload.OptionalObject = OptionalParticleSystem;
UAbilitySystemBlueprintLibrary::SendGameplayEventToActor(PlayerCharacter, EventTag,Payload);
UAbilitySystemComponent* TargetASC = PlayerCharacter->GetAbilitySystemComponent();
if (!TargetASC) return;
```

事件发送早于效果应用。函数随后用目标 ASC 创建等级 1 的 Spec，写入 DataTag 对应的 -Damage，再应用到自身。传入 Payload 用于事件，效果上下文则由目标 ASC 独立创建。致死判断按传入 Damage 计算，最终属性值还取决于效果配置。

```mermaid
flowchart TD
    caller["调用者提供 Target、效果、Payload、DataTag、Damage"] -->|"目标存活且有属性集"| lethal{"Health 减 Damage 小于等于零？"}
    lethal -->|"是"| death["向目标发送 Events.Player.Death"]
    lethal -->|"否"| hit["向目标发送 Events.Player.HitReact"]
    death -->|"发送后检查目标 ASC"| asc["创建效果上下文与等级 1 Spec"]
    hit -->|"发送后检查目标 ASC"| asc
    asc -->|"写入 SetByCaller 为 -Damage"| apply["ApplyGameplayEffectSpecToSelf"]
```

投射物在服务端重叠检查后调用本函数，近战蓝图也保存该函数节点。函数自身的执行端由调用者决定。参见 [投射物](../GameObjects/Projectile.md) 和 [近战通知](../Notifies/MeleeAttack.md)。
