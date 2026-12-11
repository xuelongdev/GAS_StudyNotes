# 配置文件、构建类与资源索引

参考项目为 `..\GAS_Learning`，核对日期：2026-11-18。

## GAS_Learning.uproject

引擎关联为 `5.6`；运行时模块为 `GAS_Learning`，加载阶段 Default。`GameplayAbilities` 插件已启用，`ModelingToolsEditorMode` 仅面向 Editor 启用。

## GAS_Learning.Build.cs：GAS_Learning

构建规则类继承 `ModuleRules`。构造函数设置 `PCHUsageMode.UseExplicitOrSharedPCHs`；公开依赖为 Core、CoreUObject、Engine、InputCore、EnhancedInput、GameplayAbilities、GameplayTags、GameplayTasks、UMG，私有依赖为 AIModule。

| 模块 | 项目中的使用者 |
| --- | --- |
| EnhancedInput | AGAS_PlayerController 的输入 Action、Mapping Context 和子系统 API |
| GameplayAbilities | 自定义 ASC、能力类、GAS 接口和 Spec |
| GameplayTags | GAS_Tags 命名空间及 Tag 查询 |
| GameplayTasks | GAS 相关依赖。属性监听代理继承 UBlueprintAsyncActionBase |
| UMG | UGAS_WidgetComponent 继承的 UWidgetComponent 及 UI 类型依赖 |

## Target.cs：游戏与编辑器目标类

| 文件 / 类 | 基类 | 构造设置 |
| --- | --- | --- |
| `Source/GAS_Learning.Target.cs` / GAS_LearningTarget | TargetRules | TargetType.Game |
| `Source/GAS_LearningEditor.Target.cs` / GAS_LearningEditorTarget | TargetRules | TargetType.Editor |

两个构造函数均使用 BuildSettingsVersion.V5、EngineIncludeOrderVersion.Unreal5_6，并将 `GAS_Learning` 加入 ExtraModuleNames。

## GAS_Learning.h / .cpp：模块入口

头文件只包含 `CoreMinimal.h`，不定义玩法类；源文件通过 `IMPLEMENT_PRIMARY_GAME_MODULE(FDefaultGameModuleImpl, GAS_Learning, "GAS_Learning")` 注册主游戏模块。

## Config：地图、GameMode 与输入类型

`DefaultEngine.ini` 的 GameMapsSettings 指定：

```ini
GameDefaultMap=/Game/GAS_Learning/Maps/Map_Main.Map_Main
EditorStartupMap=/Game/GAS_Learning/Maps/Map_Main.Map_Main
GlobalDefaultGameMode=/Game/GAS_Learning/Blueprints/Game/BP_GAS_Gamemode.BP_GAS_Gamemode_C
```

`DefaultInput.ini` 指定：

```ini
DefaultPlayerInputClass=/Script/EnhancedInput.EnhancedPlayerInput
DefaultInputComponentClass=/Script/EnhancedInput.EnhancedInputComponent
```

```mermaid
flowchart TD
    project["uproject"] -->|"启用 GameplayAbilities 插件"| plugin["GAS 插件模块"]
    build["Build.cs：公开依赖"] -->|"声明可使用的 GAS API"| gas["ASC、能力类与原生标签"]
    plugin -->|"提供实现"| gas
    build -->|"依赖 EnhancedInput"| controller["AGAS_PlayerController 输入绑定"]
    input["DefaultInput.ini"] -->|"选择输入默认类"| controller
    engine["DefaultEngine.ini"] -->|"指定启动地图"| map["Map_Main"]
    engine -->|"指定全局默认生成类"| mode["BP_GAS_Gamemode"]
    map -.->|"地图级 GameMode 覆盖，待核验"| mode
```

图中的箭头表示配置项之间的依赖。GameMode 类配置见 [BP_GAS_Gamemode](GameMode.md)。

## 脚本模块重定向与资源路径

当前源码 API 宏为 `GAS_LEARNING_API`，头文件包含路径以 `GAS_Learning/...` 为根。`DefaultEngine.ini` 保留下面的脚本包重定向：

```ini
[CoreRedirects]
+PackageRedirects=(OldName="/Script/GAS_Acquaintance",NewName="/Script/GAS_Learning")
```

模块、业务资源、默认地图与 GameMode 均使用 GAS_Learning。上述配置为旧脚本包引用提供重定向。

## Content：业务资产

以下路径以 `Content/GAS_Learning` 为根：

```text
Blueprints/
  AbilitySystem/
    Abilities/
      EnemyAbilities/
        GA_GAS_HitReact.uasset
        GA_GAS_SearchForTarget.uasset
        Melee/
          GA_GAS_Attack_Melee.uasset
          GA_GAS_Death_Melee.uasset
          GA_GAS_HitReact_Melee.uasset
        Ranged/
          GA_GAS_Attack_Ranged.uasset
          GA_GAS_Death_Ranged.uasset
          GA_GAS_HitReact_Ranged.uasset
      GA_GAS_Death.uasset
      GA_GAS_ListebForHealthChange.uasset
      PlayerAbilities/
        GA_GAS_Death_Player.uasset
        GA_GAS_LitenForKillScored.uasset
        GA_GAS_PlayerImpactCues.uasset
        GA_GAS_Primary.uasset
        GA_Secondary.uasset
        GA_Teriary.uasset
    GameplayCues/
      GC_BurstImpact.uasset
      GC_HitReact.uasset
    GameplayEffects/
      Enemy/
        GE_Enemy_Melee_Damage.uasset
        GE_Enemy_Ranged_Damage.uasset
      GE_Death.uasset
      GE_Initialize_Attributes.uasset
      GE_ResetAttributes.uasset
      Player/
        CT_PlayerDamage.uasset
        GE_BlockHitReact.uasset
        GE_PlayerDamage.uasset
  Characters/
    Enemy/
      Anim/
        Melee/
          ABP_Enemy_Melee.uasset
          AM_Attack_Melee_1.uasset
          AM_Attack_Melee_2.uasset
          AM_Attack_Melee_3.uasset
          AM_Attack_Melee_4.uasset
          AM_Attack_Melee_5.uasset
          AM_Attack_Melee_6.uasset
          AM_Death_Melee.uasset
          AM_HitReact_Melee.uasset
        Ranged/
          ABP_Enemy_Ranged.uasset
          AM_Attack_Ranged_1.uasset
          AM_Attack_Ranged_2.uasset
          AM_Attack_Ranged_3.uasset
          AM_Attack_Ranged_4.uasset
          AM_Death_Ranged.uasset
          AM_HitReact_Ranged.uasset
      BP_Enemy_Melee.uasset
      BP_Enemy_Ranged.uasset
      BP_GAS_EnemyBase.uasset
    Player/
      Anim/
        AM_GAS_Primary_A.uasset
        AM_GAS_Primary_B.uasset
        AM_Player_HitReact.uasset
        Primary_A.uasset
        Primary_B.uasset
      BP_GAS_PlayerCharacter.uasset
  Game/
    BP_GAS_Gamemode.uasset
  Input/
    AbilityActions/
      IA_LevelUpAbility.uasset
      IA_Primary.uasset
      IA_Secondary.uasset
      IA_Tertiary.uasset
    IMC_Abilities.uasset
    IMC_Movement.uasset
    MovementActions/
      IA_Jump.uasset
      IA_Look.uasset
      IA_Move.uasset
  Notifies/
    AN_MeleeAttack.uasset
    AN_SendEventToActor.uasset
  Player/
    BP_EnemyController.uasset
    BP_GAS_PlayerController.uasset
    BP_GAS_PlayerState.uasset
FX/
  BP_DeathCameraShake.uasset
  BP_ImpactCameraShake.uasset
  NS_Burst.uasset
GameObjects/
  BP_GAS_Projectile.uasset
  Mesh/
    MI_Projectile.uasset
    M_Projectile.uasset
    SM_Projectile.uasset
Maps/
  Map_Main.umap
  _GENERATED/
    ASUS/
      Capsule_7D45A9AB.uasset
UI/
  BP_GAS_WidgetComponent.uasset
  BP_HealthBar.uasset
  BP_ManaBar.uasset
  BP_PlayerStatsWidget.uasset
```

`/Game/...` 对应磁盘 `Content/...`；GameMode 路径的 `_C` 指蓝图生成类。上述资源均已核对文件路径。蓝图父类、已保存的默认引用及通知配置记录在对应类或资产笔记中。

玩法类的完整文件索引见 [README](../README.md)，成员与函数说明保留在各类笔记中。

角色的初始效果引用、输入映射与 UI 类型已从资产数据核验。初始化、重置和玩家伤害的修饰量见 [属性效果设置](../AbilitySystem/GameplayEffects.md)。
