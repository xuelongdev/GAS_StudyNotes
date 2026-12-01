# AGAS_PlayerController

`AGAS_PlayerController` 继承 `APlayerController`，把 Enhanced Input 事件转换成角色移动、视角更新、跳跃和按 Gameplay Tag 激活能力的调用。

源码：`Source/GAS_Learning/Player/GAS_PlayerController.h`、`GAS_PlayerController.cpp`。

## 头文件：成员与函数

本类没有自定义构造函数。以下输入成员均为 private、EditDefaultsOnly；InputMappingContexts 的类型为 `TArray<TObjectPtr<UInputMappingContext>>`，六个 Action 成员为 `TObjectPtr<UInputAction>`。

| 可见性 | 函数声明 | 职责 |
| --- | --- | --- |
| protected override | `SetupInputComponent()` | 注册上下文、转型输入组件、绑定事件 |
| private | `Jump()` / `StopJumping()` | 当前 Character 跳跃 / 停止跳跃 |
| private | `Move(const FInputActionValue&)` | 相对控制器水平朝向移动 |
| private | `Look(const FInputActionValue&)` | 更新控制器 Yaw / Pitch |
| private | `Primary()` / `Secondary()` / `Tertiary()` | 选择对应能力 Tag |
| private | `ActivateAbility(const FGameplayTag&) const` | 从当前 Pawn 取得 ASC 并按 Tag 尝试激活 |


## SetupInputComponent：成员引用与输入初始化

所有输入资源属性均为 `EditDefaultsOnly`，需要在类默认值中配置：

| 属性 | 对应业务资源 | 用途 |
| --- | --- | --- |
| `InputMappingContexts` | `IMC_Movement`、`IMC_Abilities` | 映射上下文数组 |
| `JumpAction` | `IA_Jump` | 跳跃 |
| `MoveAction` | `IA_Move` | 二维移动输入 |
| `LookAction` | `IA_Look` | 二维视角输入 |
| `PrimaryAction` | `IA_Primary` | 主能力入口 |
| `SecondaryAction` | `IA_Secondary` | 次能力入口 |
| `TertiaryAction` | `IA_Tertiary` | 第三能力入口 |

蓝图 `/Game/GAS_Learning/Blueprints/Player/BP_GAS_PlayerController` 的父类为 `AGAS_PlayerController`。类默认值中，`InputMappingContexts` 按 `IMC_Movement`、`IMC_Abilities` 排列，六个 Action 成员均引用上表对应资产。映射数据保存在 `/Game/GAS_Learning/Blueprints/Input`。

| IMC | 键 | Action | 映射中的 Modifier |
| --- | --- | --- | --- |
| IMC_Movement | SpaceBar | IA_Jump | 空 |
| IMC_Movement | Mouse2D | IA_Look | Negate，仅 Y 开启 |
| IMC_Movement | W | IA_Move | Swizzle Axis，YXZ |
| IMC_Movement | S | IA_Move | Swizzle Axis，YXZ，再 Negate |
| IMC_Movement | A | IA_Move | Negate |
| IMC_Movement | D | IA_Move | 空 |
| IMC_Abilities | LeftMouseButton | IA_Primary | 空 |
| IMC_Abilities | One | IA_Secondary | 空 |
| IMC_Abilities | Two | IA_Tertiary | 空 |
| IMC_Abilities | L | IA_LevelUpAbility | 空 |

`IA_Move` 与 `IA_Look` 的资产值类型为 Axis2D。W 与 S 的 Swizzle 对象沿用 UE 5.6 的默认顺序 YXZ，两个键因此将一维键值写入移动输入的 Y 轴。升级 Action 的图节点归入玩家角色蓝图笔记。参见 [玩家角色](../Characters/PlayerCharacter.md)。

`SetupInputComponent()` 先调用父类，然后取得 `UEnhancedInputLocalPlayerSubsystem`，将数组中的每个 Context 以优先级 `0` 加入，再把 `InputComponent` 转型为 `UEnhancedInputComponent` 并绑定输入。取得子系统或转型失败都会提前返回。

摘自 `Source/GAS_Learning/Player/GAS_PlayerController.cpp` 的 `SetupInputComponent()`，仅保留取得子系统与添加 Context 的部分，省略空行：

```cpp
UEnhancedInputLocalPlayerSubsystem* InputSystem = ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(GetLocalPlayer());
if (!InputSystem) return;
for (UInputMappingContext* Context : InputMappingContexts)
{
    InputSystem->AddMappingContext(Context,0);
}
```

这段代码对应下图的子系统检查和映射添加；转型输入组件与 `BindAction` 在它之后执行。

```mermaid
flowchart TD
    setup["SetupInputComponent"] -->|"先调用"| parent["Super.SetupInputComponent"]
    parent -->|"通过 LocalPlayer 查找"| subsystem{"Enhanced Input 子系统是否有效？"}
    subsystem -->|"否"| earlyReturn["提前返回"]
    subsystem -->|"是"| contexts["遍历 InputMappingContexts"]
    contexts -->|"逐项以优先级 0 添加"| mappings["AddMappingContext"]
    mappings -->|"遍历结束后转型 InputComponent"| component{"是否为 UEnhancedInputComponent？"}
    component -->|"否"| earlyReturn
    component -->|"是"| bindings["BindAction：绑定输入事件和回调"]
```

即使 Context 数组为空，函数也会继续转型输入组件并绑定 Action。

`Config/DefaultInput.ini` 已指定 `EnhancedPlayerInput` 和 `EnhancedInputComponent`。当前 C++ 没有逐项检查 Context / Action 是否为空，编辑器赋值是排查输入无响应的重点。

## SetupInputComponent：事件绑定

| Action | 事件 | 回调 |
| --- | --- | --- |
| Jump | `Started` | `Jump()` |
| Jump | `Completed` | `StopJumping()` |
| Move | `Triggered` | `Move(Value)` |
| Look | `Triggered` | `Look(Value)` |
| Primary / Secondary / Tertiary | `Started` | 各自的能力入口 |

源码没有为 Jump 绑定 `Canceled`，也没有为能力输入绑定松开事件或持续按住事件。当前输入处理不包含能力的按住、松开和取消事件转发。

## Move、Look、Jump、StopJumping

`Move()` 读取 `FVector2D`，使用 Controller 的 Yaw 构造水平旋转，从旋转矩阵取得 X 轴前向和 Y 轴右向。以下摘自 `GAS_PlayerController.cpp` 的 `Move()`，仅保留方向计算与移动提交部分：

```cpp
const FRotator YawRotation(0.f, GetControlRotation().Yaw, 0.f);
const FVector ForwardDirection = FRotationMatrix(YawRotation).GetUnitAxis(EAxis::X);
const FVector RightDirection = FRotationMatrix(YawRotation).GetUnitAxis(EAxis::Y);

CurPawn->AddMovementInput(ForwardDirection, MovementVector.Y);
CurPawn->AddMovementInput(RightDirection, MovementVector.X);
```

单独按下一个方向键时，原始键值落在 X 轴，值为 +1。`Move()` 却用输入 Y 驱动前向、输入 X 驱动右向，这正是 `IMC_Movement` 给四个键配不同 Modifier 的原因。

| 单独按键 | 修饰后的 IA_Move (X, Y) | 在当前控制器朝向下的移动 |
| --- | --- | --- |
| W | (0, +1) | Swizzle 将 X 换到 Y，沿前向走 |
| S | (0, -1) | 换到 Y 再取反，向后退 |
| A | (-1, 0) | 保留 X 轴并取反，向左走 |
| D | (+1, 0) | 原始正 X 已对应向右，无需修饰 |

若只移除 W 的 Swizzle，按 W 仍会触发 `Move()`，但会和 D 一样向右走。如果鼠标仍能触发主能力，而移动、视角和跳跃都没有响应，则应先看本地玩家是否已添加 `IMC_Movement`：这三种键位都在该 Context 内，能力键用的是另一个 Context。

`Look()` 将输入 X 交给 `AddYawInput()`，Y 交给 `AddPitchInput()`。`Jump()` 和 `StopJumping()` 取得当前 `ACharacter` 后直接调用角色跳跃 API；当前跳跃没有走 GAS 能力路径。

```mermaid
flowchart TD
    keys["本地玩家：W / S / A / D"] -->|"IMC_Movement 按键修饰，生成二维值"| action["IA_Move"]
    action -->|"Move.Triggered：传入二维值"| move["Move：读取 FVector2D"]
    move -->|"取得 Controller Yaw，计算前向与右向"| directions["水平移动方向"]
    directions -->|"输入 Y 沿前向，输入 X 沿右向"| movement["Pawn.AddMovementInput"]
    input["本地 Enhanced Input：其他已绑定 Action"] -->|"Look.Triggered"| look["Look：读取 FVector2D"]
    look -->|"X 传给 AddYawInput，Y 传给 AddPitchInput"| rotation["更新 Controller 控制旋转"]
    rotation -->|"作为后续移动方向的 Yaw 来源"| directions
    rotation -->|"弹簧臂使用 Pawn 控制旋转"| camera["CameraBoom 与跟随摄像机"]
    input -->|"Jump.Started"| jump["Character.Jump"]
    input -->|"Jump.Completed"| stop["Character.StopJumping"]
    input -->|"能力 Action.Started"| ability["Primary / Secondary / Tertiary"]
    ability -->|"选择标签并调用 ActivateAbility"| gas["ASC.TryActivateAbilitiesByTag"]
```

移动和跳跃节点均以取得有效 Pawn / Character 为前提。能力分支的 ASC 查找与标签匹配详见 [完整激活流程](../AbilitySystem/StartupAbilities.md)。

## Primary、Secondary、Tertiary 与 ActivateAbility

三个能力回调仅选择标签，例如 `Primary()` 调用 `ActivateAbility(GAS_Tags::Abilities::Primary)`，之后复用同一个函数。

摘自 `Source/GAS_Learning/Player/GAS_PlayerController.cpp` 的 `ActivateAbility()`，省略原注释，保留完整函数；仅调整空白排版：

```cpp
void AGAS_PlayerController::ActivateAbility(const FGameplayTag& AbilityTag) const
{
    UAbilitySystemComponent* ASC =
        UAbilitySystemBlueprintLibrary::GetAbilitySystemComponent(GetPawn());
    if (!ASC) return;

    ASC->TryActivateAbilitiesByTag(AbilityTag.GetSingleTagContainer());
}
```

Controller 从当前 Pawn 查找 ASC，而玩家角色通过 GAS 接口返回 PlayerState 的 ASC，因而无需在 Controller 中再持有一份 ASC。

`TryActivateAbilitiesByTag()` 是尝试激活匹配能力，不是根据资源名创建能力。能力必须先被授予；标签匹配后仍可能因能力自身的激活条件而失败。当前函数没有检查返回值，也没有打印失败原因。

网络执行和预测还取决于能力的 Net Execution Policy、实例化和其他设置，不能仅凭本地输入调用就判断能力会在所有客户端执行。

参见：[Gameplay Tags](../Tags/GameplayTags.md)、[启动能力与激活流程](../AbilitySystem/StartupAbilities.md)。
