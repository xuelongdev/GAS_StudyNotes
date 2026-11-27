# 跨文件关系索引：Gameplay Event 与受击方向

主攻击能力发送受击事件，受击能力可以用事件发起者的位置计算方向。核对日期：2026-11-16。

## 文件与类职责

| 所属文件 / 类 | 已确认内容 | 详细说明 |
| --- | --- | --- |
| GAS_Tags.h / .cpp | 注册 Primary 与 Enemy.HitReact 事件标签 | [GAS_Tags](../Tags/GameplayTags.md) |
| AGAS_PlayerController | 按能力 Tag 尝试激活，没有在输入回调发送 Gameplay Event | [Controller](../Player/PlayerController.md) |
| UGAS_Primary | 返回去重后的查询结果，按传入数组发送受击事件 | [Primary](Primary.md) |
| UGAS_HitReact | 从传入 Instigator 与当前 Avatar 缓存方向 | [HitReact](HitReact.md) |
| UGAS_BlueprintLibrary | 按点积 / 叉积判定方向，将枚举映射为名称 | [方向工具](../Utils/BlueprintLibrary.md) |
| UGAS_GameplayAbility | 转交激活参数，按开关显示能力名，不自行解析 Payload | [能力基类](GameplayAbility.md) |

Primary 输入标签与事件标签不同。当前 C++ 发送的是 `GAS_Tags.Events.Enemy.HitReact`，通过独立 Tag 参数传递；Payload 显式填写 `Instigator` 为发起能力的 Avatar。Player.Primary 的事件字符串为 `GAS_Tags.Events.Player.Primary`，包含 `.Player`，当前没有直接发送该标签的自定义 C++ 调用。

## 已实现与待核验连接

```mermaid
flowchart TD
    query["Primary.HitBoxOverlapTest"] -->|"返回 AddUnique 收集的目标"| actors["ActorsHit"]
    actors -.->|"调用者是否传入，待蓝图核验"| send["Primary.SendHitReactEventToActors"]
    source["发起能力的 Avatar"] -->|"写入 Payload.Instigator"| send
    send -->|"逐目标，Enemy.HitReact Tag"| target["目标 ASC.HandleGameplayEvent"]
    target -.->|"触发 / 监听配置与执行端，待核验"| hit["HitReact 能力蓝图"]
    hit -.->|"是否将事件 Instigator 传入，待核验"| cache["CacheHitDirectionVector"]
    cache -->|"写入成员"| vectors["AvatarForward 与 ToInstigator"]
    vectors -.->|"蓝图参数连接，待核验"| direction["GetHitDirection"]
    direction -->|"返回的枚举可作为输入"| name["GetHitDirectionName"]
    name -.->|"名称与动画的对应配置，待核验"| animation["受击动画 / 蒙太奇片段"]
```

实线表示已确认的调用、输出或参数类型关系。查询函数只返回命中结果，发送函数也没有调用方向缓存。图中用虚线标出这些仍需核对的连接。

发送 API 的本机引擎实现取得目标 ASC 后调用 `HandleGameplayEvent()`。项目代码没有为此封装 RPC，也没有伤害结算调用；不能由单次发送推断所有端都接收或受击能力必定激活。

## 业务资产入口

路径以 `Content/GAS_Learning/Blueprints` 为根：

| 目录 | 文件 | 待编辑器核验内容 |
| --- | --- | --- |
| Notifies | AN_SendEventToActor.uasset | 目标与 Payload 引脚，通知执行端 |
| Characters/Player/Anim | AM_GAS_Primary_A / B、Primary_A / B | 通知的具体触发时间 |
| AbilitySystem/Abilities/PlayerAbilities | GA_GAS_Primary | 检测、发送、伤害与结束的执行连线 |
| AbilitySystem/Abilities/EnemyAbilities | GA_GAS_HitReact、GA_GAS_HitReact_Melee / Ranged | 等待节点的 Tag 与 Payload 引脚，方向缓存及工具调用的连线 |
| Characters/Enemy/Anim | AM_HitReact_Melee / Ranged | 方向名称与动画片段对应、播放和结束行为 |

能力的类默认值见 [主攻击](Primary.md) 和 [受击能力](HitReact.md)。

## 主攻击蒙太奇的通知设置

`/Game/GAS_Learning/Blueprints/Characters/Player/Anim` 下的 `AM_GAS_Primary_A` 与 `AM_GAS_Primary_B` 均保存 `AN_SendEventToActor` 通知实例，其 `EventTag` 为 `GAS_Tags.Events.Player.Primary`。

`/Game/GAS_Learning/Blueprints/Notifies/AN_SendEventToActor` 的父类为 `UAnimNotify`。`Received_Notify` 图保存了 `GetOwner`、`GetAbilitySystemComponent` 和 `SendGameplayEventToActor` 节点。通知执行端、发送目标与能力等待节点的引脚连线待核验。

```mermaid
flowchart TD
    montages["AM_GAS_Primary_A / B"] -->|"保存 AN_SendEventToActor 实例及 EventTag"| notify["GAS_Tags.Events.Player.Primary"]
    notify -.->|"Received_Notify 的执行与目标引脚待核验"| send["SendGameplayEventToActor 节点"]
    send -.->|"等待事件的执行端与连接待核验"| wait["GA_GAS_Primary.WaitGameplayEvent"]
```

## 远程投射物与受击路径

```mermaid
flowchart TD
    attack["服务端远程攻击能力"] -.->|"生成节点与时机待核验"| projectile["BP_GAS_Projectile"]
    projectile -->|"服务端重叠存活玩家时"| helper["SendDamageEventToPlayer"]
    helper -->|"先发送玩家 HitReact 或 Death 事件"| signal["目标玩家 ASC 事件接收"]
    helper -->|"事件发送后应用效果"| effect["目标 ASC 应用 GE_Enemy_Ranged_Damage"]
    effect -->|"Health 按 -Damage 修改，值经 ASC 变化委托送达"| health["角色生命值回调与 UI 刷新"]
    effect -->|"效果执行后满足击杀条件时"| kill["AttributeSet 发送 KillScored"]
    kill -.->|"上下文 Instigator 与射手归属待运行核验"| listener["击杀监听能力"]
```

投射物使用目标玩家的 ASC 创建上下文。具体上下文来源见 [投射物类](../GameObjects/Projectile.md)。
