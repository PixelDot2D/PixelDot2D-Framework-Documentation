# Weapon Execution

Executions act as the terminal payload and outcome engine for a `WeaponizedModule`. While commonly used to deal damage, an execution is completely agnostic to combat math—it can spawn warning telegraphs, trigger UI text, or perform any custom action with any Virtual Transform, Aiming, and Execution Gates.

The framework includes three built-in execution modules:
* **[Projectiles](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/Combat/Projectiles.md) & [Hitboxes](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/Combat/Hitbox.md):** Feature-rich, general-purpose modules capable of complex spatial patterns, multi-hit behaviors, and custom visuals (see the Designer documentation for full configuration options).
* **[Hitscans](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/Combat/Hitscans.md):** A more specialized, direct module built for fast, linear raycast queries.

Because weapons are modular, you are not restricted to a single behavior or even damage-dealing outcomes. A weapon can reuse the same base configuration to fire a telegraph or warning execution first, and then swap into an attacking execution via no-code sequencing systems like [Sequence CombatManager](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Combat/Sequence_CombatManager.md).

## Core Architecture

All custom execution states inherit from `Base_State_WeaponizedModule_Execution`, which enforces several critical contracts:

* **Dual-Layered Execution Loop (`IsExecuting()` & `Execute()`):** Before evaluating Execution Gates or triggering a new shot, `WeaponizedModule` queries `IsExecuting()`. Returning `true` signals that a multi-step timeline (such as a burst fire, multi-raycast sweep, or channeled beam) is actively running and blocks external interrupts from breaking the sequence. Once clear, `Execute()` runs as the terminal endpoint for the weapon's payload.
* **Damage & Telemetry Pipeline (`TryDamage`):** Built-in impact resolution routes through `TryDamage(GameObject, Vector2)` to evaluate hits against `IDamageable` contracts. When damage succeeds, telemetry flows back up to the firing host via `IWeaponizable.IWeaponizable_OnSuccessfulDamageDone(IDamageable, float)` for hooks like lifesteal, combo counters, or damage popups.
* **Physics-Timeline Processing:** Execution states run strictly on the physics timeline via `FixedUpdate()`. Standard `Update()` and `LateUpdate()` hooks throw a `NotImplementedException` by default to prevent frame-rate-dependent desyncs. If a specialized execution requires per-frame visual interpolation (e.g., procedural material fading or scaling), override those methods directly and remove the exception.
* **Immediate Interruption Kill-Switch (`CancelAllCurrentTasks()`):** Acts as the structural abort hook. `WeaponizedModule` invokes this method when disabled, swapped, or forcibly interrupted to immediately halt active burst timers, FixedUpdate Logic, or lingering visual effects.

> [!TIP]
> Inspect `Base_State_WeaponizedModule_Execution.cs` directly to review all available helper methods, damage calculation wrappers, and `IWeaponizable` callbacks before building a custom execution.



## Creating a Custom Execution

Custom executions can live outside the framework `.asmdef` and follow the standard 3-tier `SO_` / `Data_` / `State_` pattern.

### 1. Register the Execution Enum Type

To avoid reflection overhead and runtime guesswork, register a unique identifier in `Enum_WeaponizedModuleExecutionType` before creating your ScriptableObject:

```diff
public enum Enum_WeaponizedModuleExecutionType
{
    // ...
+   CustomExecution = 3,
}
```

### 2. Implement the SO, Data, and State Classes

* **Creation Hub Auto-Discovery:** Keeping `GameStatics.M_WEAPONIZED_MODULE_Execution_TYPE_PATH` and `Enum_GameIndexOrders.Weaponized_Execution_Index` in `[CreateAssetMenu]` automatically registers your asset inside the Advanced Creation Hub (**Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**).
* **Zero-Allocation Lazy Pooling:** When a `WeaponizedModule` encounters your execution type for the first time, it calls `GetRuntimeInstance()` once to instantiate the state, caches it internally, and reuses that single instance for all subsequent swaps without calling `new()` again.

---
#### Lifecycle & Method Contracts

> * **`OnStart(WeaponizedModule owner)` vs. `OnEnter(Base_SO_State data)`:** `OnStart` runs **only once** when the state is first lazily instantiated—use it for one-time initialization or hooking into external world/game systems. `OnEnter` runs on that initial startup **and every subsequent time** the execution is activated or swapped onto the weapon. Treat `OnEnter` like a soft `new()`: unwrap incoming data with `UnwrapData<TData>(data)` and reset timers, counters, or payload variables, as different ScriptableObject assets may share the same runtime state class.
> * **`Execute()`, `FixedUpdate(...)`, & `IsExecuting()`:** Trigger your initial firing logic inside `Execute()`. If your execution spans multiple physics ticks (e.g., a burst, delay, or sustained effect), return `true` from `IsExecuting()` and advance your logic inside `FixedUpdate(...)`. Once the sequence completes, reset its active flag so `IsExecuting()` returns `false`, signaling that the weapon is ready for the next `Execute()` call.
> * **`CancelAllCurrentTasks()`:** Acts as an immediate abort hook. Reset active timers or ongoing burst and park the execution in an idle state until the next `Execute()` attempt.
> * **`Exit()` vs. `Destroy()`:** `Exit()` is called when the weapon is reconfigured or swapped to a different execution—use it as a soft stop to halt active behavior while keeping the cached state reusable. `Destroy()` is final end-of-life cleanup (triggered when the hosting `WeaponizedModule` is destroyed via `MonoBehaviour.OnDestroy`), where you should release permanent references and unsubscribe from external events.

> [!WARNING]
> **Scene Transitions & Stale Object Cache (`CleanCacheOfNulls`):** `Base_State_WeaponizedModule_Execution` maintains internal static caches (such as resolved `IDamageable` lookups) to avoid repeated `GetComponent` allocations during combat. Because Unity "fake-null" destroyed objects can linger in static dictionaries across scene loads or level restarts, you must manually invoke `Base_State_WeaponizedModule_Execution.CleanCacheOfNulls()` during your game's level transitions or scene resets.

---

```csharp
using PixelDot2D.Combat.Enums;
using PixelDot2D.Combat.Weapons.Execution;
using PixelDot2D.Combat.Weapons.Modules;
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Custom Execution",
    menuName = GameStatics.M_WEAPONIZED_MODULE_EXECUTION_TYPE_PATH + "/[Custom] Execution",
    order = (int)Enum_GameIndexOrders.Weaponized_Execution_Index
)]
public class SO_WeaponizedModule_Execution_CustomExecution : Base_SO_WeaponizedModule_Execution
{
    #region Fields
    [SerializeField] private Data_WeaponizedModule_Execution_CustomExecution _data = new();
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    //=========================================================================
    public override Enum_WeaponizedModuleExecutionType GetExecutionType()
    {
        return Enum_WeaponizedModuleExecutionType.CustomExecution;
    }
    //=========================================================================
    public override Base_State_WeaponizedModule_Execution CreateRuntimeInstance(WeaponizedModule owner, bool enter)
    {
        return GetRuntimeInstance<State_WeaponizedModule_Execution_CustomExecution, WeaponizedModule>(owner, enter);
    }
    #endregion
}

[System.Serializable]
public class Data_WeaponizedModule_Execution_CustomExecution : Base_Data_WeaponizedModule_Execution
{
    #region nonMonoBehaviour
    //=========================================================================
    public Data_WeaponizedModule_Execution_CustomExecution() : base()
    {
    }
    #endregion
}

public class State_WeaponizedModule_Execution_CustomExecution : Base_State_WeaponizedModule_Execution
{
    #region Fields
    private float _timer;
    private bool _isActive;
    private Data_WeaponizedModule_Execution_CustomExecution _data;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public State_WeaponizedModule_Execution_CustomExecution() : base()
    {
        _data = null;
        _timer = 0.0f;
        _isActive = false;
    }
    //=========================================================================
    public override void CancelAllCurrentTasks()
    {
        _timer = 0.0f;
        _isActive = false;
    }
    //=========================================================================
    public override void Destroy()
    {
    }
    //=========================================================================
    public override void Execute()
    {
        _timer = 1.0f;
        _isActive = true;
    }
    //=========================================================================
    public override void Exit()
    {
        CancelAllCurrentTasks();
    }
    //=========================================================================
    public override void FixedUpdate(float deltaTime, float timeScale = 1)
    {
        if (!_isActive)
        {
            return;
        }

        _timer -= deltaTime * timeScale;

        GameObject target = null;
        Vector2 contactPoint = Vector2.zero;

        float damageResult = TryDamage
        (
            target,
            contactPoint,
            m_Owner.GetSource(),
            _data,
            out var damageReceiver
        );

        if (damageResult > 0.0f)
        {
            //Extra Logic if desired.
        }

        if (_timer <= 0.0f)
        {
            _isActive = false;
        }
    }
    //=========================================================================
    public override bool IsExecuting()
    {
        return _isActive;
    }
    //=========================================================================
    protected override void OnEnter(Base_SO_State data)
    {
        _data = UnwrapData<Data_WeaponizedModule_Execution_CustomExecution>(data);

        if (_data == null)
        {
            return;
        }

        _timer = 0.0f;
        _isActive = false;
    }
    //=========================================================================
    protected override void OnStart(WeaponizedModule owner)
    {
    }
    #endregion
}

```
