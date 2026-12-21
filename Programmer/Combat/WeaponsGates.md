# WeaponGates

> [!NOTE]
> If you wish to dive deeper and read the XML header documentation and implementation details, please inspect `Base_State_WeaponizedModule_ExecutionGate.cs` (and its concrete derivations) directly in your IDE.

`WeaponGates` acts as the logical firewall and final checkpoint for the modular weapon subsystem. Rather than limiting this layer to simple cooldown timers, it is designed as an open-ended gatekeeper capable of enforcing any firing condition—such as cooldown recovery, charge-up thresholds, ammunition counts, heat limits, or inventory item requirements.

When an execution request is made, the orchestrator first ensures the weapon is not already mid-task (such as running a delayed multi-shot burst); once clear, the active gate holds the **final authority** on whether the weapon is permitted to fire.

---

## Core Architecture

* **The Gatekeeper (`CanExecute()`):** Every concrete gate overrides `CanExecute()` to evaluate its custom condition and return `true` only when all requirements are satisfied. Because `CanExecute()` is decoupled from execution logic, any firing rule can be swapped onto any weapon without modifying the weapon's projectile or melee behavior.
* **Strict Physics Timeline (`FixedUpdate`):** Timers, charge accumulation, and cooldown recovery tick exclusively within the physics timeline via `FixedUpdate`. Calling `Update` or `LateUpdate` throws a `System.NotImplementedException` by default to keep gate evaluation deterministic (though specialized derived gates may override them if frame-rate-dependent logic is required).
* **Immediate Reset (`CancelAllCurrentTasks`):** Acts as the structural kill-switch when the hosting `WeaponizedModule` halts execution, immediately flushing running reload sequences, clearing charge progress, or resetting volatile gate variables.

---

## Expanding with Custom Weapon Gates

To avoid reflection and keep runtime lookups instant, the gate pipeline relies on the same two core mechanisms as the other weapon modules:
* **Lazy Evaluation:** `FixedUpdate` runs every physics frame to advance timers, charges, or recovery states, while `CanExecute()` is only queried when the hosting `WeaponizedModule` attempts to fire.
* **Lazy Initialization & Enum Indexing:** Runtime state instances are instantiated on demand via `GetRuntimeInstance()` the first time a `WeaponizedModule` uses that gate type, and pooled/reused across subsequent weapon swaps.

> [!TIP]
> **Reference Implementations:** Inspect the framework's built-in gate classes (such as cooldown, charge, or item requirement gates) for examples of how gates reset their state after a successful `CanExecute()` pass or respond to `CancelAllCurrentTasks()`.


---
### Step 1: Register the Enum Entry

Open `Enum_WeaponizedModuleExecutionGateType.cs` and add an entry for your custom gate:

```diff
public enum Enum_WeaponizedModuleExecutionGateType
{
    // ...
+   CustomGate,
}
```

---
### Step 2: Implement the `SO_`, `Data_`, and `State_` Classes

Create your custom gate using the three-part `SO_` / `Data_` / `State_` pattern. Keeping `GameStatics.M_WEAPONIZED_MODULE_EXECUTION_GATE_TYPE_PATH` and `Enum_GameIndexOrders.Weaponized_ExecutionGate_Index` in `[CreateAssetMenu]` automatically registers your asset with the **Advanced Creation Hub** (`Ctrl + E`).

> [!TIP]
> The template below combines all three classes with shared `using` directives so you can copy-paste it directly into a single `.cs` file for immediate testing, then split them into separate files for production.


> * **`OnStart(...)` vs. `Enter(...)`:** `OnStart` runs once when the pooled state instance is first created. `Enter` is **always** called whenever the state is activated—including on initial creation as well as every subsequent reuse—because it safely unwraps the incoming `SO_` payload via `UnwrapData<TData>(data)`. Treat `Enter` as your standard reset point for timers, counters, and cached fields, as the payload may differ from the previous activation.
> * **`Exit()` vs. `Destroy()`:** `Exit` runs when the gate is parked during a weapon rebuild; `Destroy` runs when the hosting entity's `OnDestroy()` is called for final reference cleanup.
> * **`CancelAllCurrentTasks()`:** Acts as a soft reset when execution is interrupted (e.g., resetting `_attempts` or flushing an active charge/reload sequence back to `0`).
> * **`CanExecute()`:** Evaluates whether the weapon is permitted to fire. Return `true` only when all requirements are satisfied, and handle any post-pass state reset (such as consuming ammo or resetting a threshold counter) right before returning `true`.
> * **`GetGateContextLongDescription()` & `GetGateContextShortDescription()`:** Optional UI helper strings. If you drive your UI through custom logic, return `string.Empty`; otherwise, inspect the framework's built-in gate classes to see how status descriptions are formatted.

---

```csharp
using PixelDot2D.Combat.Enums;
using PixelDot2D.Combat.Weapons.ExecutionGate;
using PixelDot2D.Combat.Weapons.Modules;
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Custom Gate",
    menuName = GameStatics.M_WEAPONIZED_MODULE_EXECUTION_GATE_TYPE_PATH + "/[Custom] Gate",
    order = (int)Enum_GameIndexOrders.Weaponized_ExecutionGate_Index
)]
public class SO_WeaponizedModule_ExecutionGate_CustomGate : Base_SO_WeaponizedModule_ExecutionGate
{
    #region Fields
    [SerializeField] private Data_WeaponizedModule_ExecutionGate_CustomGate _data = new();
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    //=========================================================================
    public override Enum_WeaponizedModuleExecutionGateType GetExecutionGateType()
    {
        return Enum_WeaponizedModuleExecutionGateType.CustomGate;
    }
    //=========================================================================
    public override Base_State_WeaponizedModule_ExecutionGate CreateRuntimeInstance(WeaponizedModule owner, bool enter)
    {
        return GetRuntimeInstance<State_WeaponizedModule_ExecutionGate_CustomGate, WeaponizedModule>(owner, enter);
    }
    #endregion
}

[System.Serializable]
public class Data_WeaponizedModule_ExecutionGate_CustomGate : Base_Data_WeaponizedModule_ExecutionGate
{
    #region Fields
    [SerializeField] private int _threshold;
    #endregion

    #region Accessors
    public int m_Threshold => _threshold;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public Data_WeaponizedModule_ExecutionGate_CustomGate() : base()
    {
        _threshold = 25;
    }
    #endregion
}

public class State_WeaponizedModule_ExecutionGate_CustomGate : Base_State_WeaponizedModule_ExecutionGate
{
    #region Fields
    private int _attempts;
    private Data_WeaponizedModule_ExecutionGate_CustomGate _data;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public State_WeaponizedModule_ExecutionGate_CustomGate() : base()
    {
        _data = null;
        _attempts = 0;
    }
    //=========================================================================
    protected override void OnStart(WeaponizedModule owner)
    {
    }
    //=========================================================================
    public override void Enter(Base_SO_State data)
    {
        _data = UnwrapData<Data_WeaponizedModule_ExecutionGate_CustomGate>(data);

        if (_data == null)
        {
            return;
        }

        _attempts = 0;
    }
    //=========================================================================
    public override void FixedUpdate(float deltaTime, float timeScale = 1.0f)
    {
    }
    //=========================================================================
    public override bool CanExecute()
    {
        if (_attempts >= _data.m_Threshold)
        {
            _attempts = 0;
            return true;
        }

        _attempts++;

        return false;
    }
    //=========================================================================
    public override void CancelAllCurrentTasks()
    {
        _attempts = 0;
    }
    //=========================================================================
    public override string GetGateContextLongDescription()
    {
        return string.Empty;
    }
    //=========================================================================
    public override string GetGateContextShortDescription()
    {
        return string.Empty;
    }
    //=========================================================================
    public override void Exit()
    {
    }
    //=========================================================================
    public override void Destroy()
    {
    }
    #endregion
}


```


