# 属性初始化、重置与伤害效果

以下设置来自 `/Game/GAS_Learning/Blueprints/AbilitySystem/GameplayEffects` 下资产的类默认对象。初始化、重置和玩家伤害使用 `ScalableFloat`，两种敌人伤害使用 `SetByCaller`。初始化、重置和玩家伤害的类默认对象未保存 `DurationPolicy` 覆写，沿用 UE 5.6 `UGameplayEffect` 的 Instant 默认值。

| 资产 | 属性 | 运算 | 保存的修饰量 |
| --- | --- | --- | --- |
| `GE_Initialize_Attributes` | Health、MaxHealth、Mana、MaxMana | Override | 各 100，无曲线行 |
| `GE_ResetAttributes` | Health、MaxHealth、MaxMana | Override | 各 100，无曲线行 |
| `GE_ResetAttributes` | Mana | Override | 99，无曲线行 |
| `Enemy/GE_Enemy_Melee_Damage` | Health | AddBase | SetByCaller，Data Tag 为 GAS_Tags.SetByCaller.Melee |
| `Enemy/GE_Enemy_Ranged_Damage` | Health | AddBase | SetByCaller，Data Tag 为 GAS_Tags.SetByCaller.Projectile |
| `Player/GE_PlayerDamage` | Health | AddBase | 系数 -1，曲线表 `Player/CT_PlayerDamage` 的 `Primary` 行 |

玩家蓝图与敌人基蓝图均保存 `InitializeAttributesEffect = GE_Initialize_Attributes` 和 `ResetAttributesEffect = GE_ResetAttributes`，近战与远程派生蓝图继承敌人基蓝图的设置。C++ 初始化与重置均创建等级 1 的 Spec，并应用到自身 ASC。

计算伤害修饰量时，先按效果 Spec 的等级从 `Primary` 曲线取值，再乘以 -1。主攻击蓝图保存了 `GetAbilityLevel`、`MakeOutgoingSpec` 和 `BP_ApplyGameplayEffectSpecToTarget` 节点，等级和目标引脚、曲线具体点值仍待核验。

```mermaid
flowchart TD
    init["服务端 InitializeAttributes"] -->|"应用等级 1 的初始化效果"| values["四项属性分别 Override 为 100"]
    reset["ResetAttributes 被调用且效果配置有效"] -->|"应用等级 1 的重置效果"| resetValues["Health / MaxHealth / MaxMana 为 100，Mana 为 99"]
    graph["GA_GAS_Primary 事件图"] -.->|"Spec 等级和命中目标连线待核验"| damage["GE_PlayerDamage Spec"]
    curve["CT_PlayerDamage.Primary"] -->|"按 Spec 等级求值，再乘以 -1"| damage
    damage -->|"执行 AddBase 修饰"| health["修改目标 Health 基础值"]
    health -->|"执行后 Health 小于等于零时，属性集发送事件"| kill["KillScored"]
```

参见 [角色基类](../Characters/CharacterBase.md)、[主攻击](Primary.md) 和 [属性集](AttributeSet.md)。

远程投射物的默认效果为 `Enemy/GE_Enemy_Ranged_Damage`，由伤害工具函数发送玩家事件后，以目标 ASC 创建等级 1 的 Spec 并应用到自身。投射物将 `-Damage` 写入 SetByCaller，C++ 默认 Damage 为 25，生成节点可覆写它。参见 [投射物类](../GameObjects/Projectile.md)。

## 为什么初始化用 Override，扣血用 AddBase

初始化和重置关心的是执行后属性应有的数值。例如敌人还剩 30 点基础生命时，重置效果用 Override 写入 100，重复执行仍是 100。若把这一项改为 AddBase 并保留修饰量 100，第一次重置就会把基础生命加到 130。`GE_ResetAttributes` 单独把 Mana 写为 99、MaxMana 写为 100；资产能确认这两个值，无法从中判断选择 99 的设计原因。

投射物每次命中需要传入本次的伤害量。以基础生命 80、Damage 25、没有其他修饰为例，工具函数写入 -25，远程效果的 AddBase 使生命变为 55。若只将运算改成 Override，同一个 -25 就成了要写入的生命值。

摘自 `Source/GAS_Learning/Utils/GAS_BlueprintLibrary.cpp` 的 `SendDamageEventToPlayer()`，第 100～108 行，省略空行。

```cpp
UAbilitySystemComponent* TargetASC = PlayerCharacter->GetAbilitySystemComponent();
if (!TargetASC) return;
FGameplayEffectContextHandle ContextHandle = TargetASC->MakeEffectContext();
FGameplayEffectSpecHandle SpecHandle = TargetASC->MakeOutgoingSpec(DamageEffect,1.f,ContextHandle);
UAbilitySystemBlueprintLibrary::AssignTagSetByCallerMagnitude(SpecHandle, DataTag, -Damage);
TargetASC->ApplyGameplayEffectSpecToSelf(*SpecHandle.Data.Get());
```

```mermaid
flowchart TD
    hit["服务端：投射物与存活玩家重叠"] -->|"传入正数 Damage 和 Projectile 标签"| helper["SendDamageEventToPlayer"]
    helper -->|"按 Health 减 Damage 判断是否致命"| event["先向玩家发送 Death 或 HitReact"]
    event -->|"调用返回且目标 ASC 有效，创建 Spec"| spec["将负伤害写入该 Spec 的 Projectile 标签"]
    spec -->|"远程 GE 用相同 Data Tag 读取修饰量，执行 AddBase"| hp["服务端目标 Health"]
    hp -->|"属性值复制到客户端时"| rep["客户端 OnRep_Health 通知本端 ASC"]
```

远程 GE 的 Data Tag 必须与投射物传入的 `GAS_Tags.SetByCaller.Projectile` 一致。若误选近战的 `Melee`，远程 GE 就取不到刚写入的 -25。受击事件在创建 Spec 之前已经发送，所以排查“有受击反应却没扣预期血量”时，还要核对效果资产里的 Data Tag。

## GE_BlockHitReact 为什么用 Infinite 和单层堆叠

`/Game/GAS_Learning/Blueprints/AbilitySystem/GameplayEffects/Player/GE_BlockHitReact` 继承 `UGameplayEffect`。提交 `0b37028` 中的类默认值将 Duration Policy 设为 Infinite，目标标签组件的 Added 列表填写 `GAS_Tags.Abilities.BlockHitReact`。效果一旦成功应用，目标 ASC 就在效果有效期间持有这个标签。Infinite 让外部逻辑决定何时移除效果；若用于一段受击保护时间，结束这段时间的调用也需要有明确入口。

Stacking Type 为 Aggregate by Target，Stack Limit Count 为 1。同一目标从不同来源收到同一种 GE 时共用堆叠上限，重复施加不会累加成多层；两名玩家各自在自己的 ASC 上计数。这适合表达“此目标当前带有受击阻止标记”。能否跳过受击动画，还取决于受击逻辑是否读取了这个标记。

```mermaid
flowchart LR
    caller["应用入口与执行端"] -.->|"应用位置待核验"| effect["GE_BlockHitReact"]
    effect -->|"生效期间由目标标签组件授予"| tag["目标 ASC 持有 BlockHitReact"]
    tag -.->|"受击分支是否检查此标签待核验"| skip["跳过受击表现"]
```

当前参考工程中能核实标签注册和 GE 配置。玩家伤害函数仍按 Health 与 Damage 选择事件，已核对的玩家 Cue 图按事件执行；尚未定位应用、移除该效果或按此标签跳过受击的调用。客户端是否持有该标记及实际保护时长也待核验。
