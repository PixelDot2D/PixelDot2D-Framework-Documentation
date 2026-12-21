# WeaponsAiming

> [!NOTE]
> If you wish to dive deeper and read the XML header documentation and implementation details, please inspect `Base_State_WeaponizedModule_Aiming.cs` (and its concrete derivations) directly in your IDE.

`WeaponsAiming` acts as the behavioral orientation modifier and angular offset layer for the modular weapon subsystem. Rather than mutating the underlying `WeaponsVirtualTransform` directly, it supplies an independent angular manipulation value that gets combined with the virtual transform's baseline angle during `GetFinalizedAngle()`.

Because aiming offsets are applied additively without altering the virtual transform's core state, the virtual transform never loses track of its true baseline orientation or needs to reverse-calculate where it was before a shot fired.

---

## Core Architecture

* **Pure Query vs. State Mutation ("Why Two Angle Methods?"):** To isolate Scene view Gizmo previews from gameplay state, aiming enforces a strict separation between visual inspection and mechanical execution:
  * `GetAngleForEditorViewing()`: A pure, side-effect-free query used exclusively by the virtual transform's Editor Gizmo pipeline to preview the current target angle without advancing pattern indices or triggering aiming steps.
  * `GetAngleManipulation()`: The true runtime execution endpoint. It returns the calculated angular offset while simultaneously advancing internal state logic (such as stepping through alternating burst arrays, applying recoil spikes, or shifting spread profiles).
  * *Why this matters:* Background Scene view Gizmo drawing can never accidentally advance pattern matrices or prematurely consume the trajectory profile of the next upcoming shot.
* **Strict Physics Timeline (`FixedUpdate`):** Aiming executes within the physics timeline via `FixedUpdate`. Calling `Update` or `LateUpdate` throws a `System.NotImplementedException` by default to preserve deterministic boundaries (though specialized derived states may override them if frame-rate-dependent interpolation is required).
* **Immediate Reset (`CancelAllCurrentTasks`):** Acts as the structural kill-switch when the hosting `WeaponizedModule` halts execution, immediately clearing running pattern sequences and resetting volatile aiming variables.

---

## Expanding with Custom Aiming Modules

To avoid reflection and keep runtime lookups instant, the aiming pipeline relies on the same two core mechanisms as virtual transforms:
* **Lazy Evaluation:** `FixedUpdate` runs every physics frame for continuous state and recovery logic, while angular queries (`GetAngleManipulation()`) are only evaluated at runtime when an execution shot actually fires. Inside the Unity Editor, `GetAngleForEditorViewing()` is queried to drive Scene view Gizmo visualization.
* **Lazy Initialization & Enum Indexing:** Runtime state instances are instantiated on demand via `GetRuntimeInstance()` the first time a `WeaponizedModule` uses that aiming type, and pooled/reused across subsequent weapon swaps.

> [!TIP]
> **Editor Gizmo Best Practice:** Keep `GetAngleForEditorViewing()` completely free of state mutations so Gizmo rendering in `WeaponsVirtualTransform` never alters runtime behavior. Inspecting the framework's built-in aiming classes is also recommended for additional pattern and spread examples.

---

### Step 1: Register the Enum Entry

Open `Enum_WeaponizedModuleAimingType.cs` and add an entry for your custom aiming behavior:

```diff
public enum Enum_WeaponizedModuleAimingType
{
    // ...
+   YourCustomAim,
}
```

---
### Step 2: Implement the `SO_`, `Data_`, and `State_` Classes

Create your custom aiming module using the three-part `SO_` / `Data_` / `State_` pattern. Keeping `GameStatics.M_WEAPONIZED_MODULE_AIMING_TYPE_PATH` and `Enum_GameIndexOrders.Weaponized_Aiming_Index` in `[CreateAssetMenu]` automatically registers your asset with the **Advanced Creation Hub** (`Ctrl + E`).

> [!TIP]
> The template below combines all three classes with shared `using` directives so you can copy-paste it directly into a single `.cs` file for immediate testing, then split them into separate files for production.

> * **`OnStart(...)` vs. `Enter(...)`:** `OnStart` runs once when the pooled state instance is first created. `Enter` is **always** called whenever the state is activated—including on initial creation as well as every subsequent reuse—because it safely unwraps the incoming `SO_` payload via `UnwrapData<TData>(data)`. Treat `Enter` as your standard reset point for timers and cached fields, as the payload may differ from the previous activation.
> * **`Exit()` vs. `Destroy()`:** `Exit` runs when the aiming module is parked during a weapon rebuild; `Destroy` runs when the hosting entity's `OnDestroy()` is called for final reference cleanup.
> * **`CancelAllCurrentTasks()`:** Acts as a soft reset when execution is interrupted (e.g., resetting `_currentAngle` back to `_data.m_StartAngle`).
> * **`GetAngleForEditorViewing()` vs. `GetAngleManipulation()`:** Return a read-only preview angle from `GetAngleForEditorViewing()` for Scene view Gizmo rendering without advancing indices or timers, and perform any step/sequence state progression inside `GetAngleManipulation()` when a shot actually fires.


---


```csharp
using PixelDot2D.Combat.Enums;
using PixelDot2D.Combat.Weapons.Aiming;
using PixelDot2D.Combat.Weapons.Modules;
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Extensions;
using PixelDot2D.Core.Utility;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Custom Aiming",
    menuName = GameStatics.M_WEAPONIZED_MODULE_AIMING_TYPE_PATH + "/[Custom] Aiming",
    order = (int)Enum_GameIndexOrders.Weaponized_Aiming_Index
)]
public class SO_WeaponizedModule_Aiming_CustomAiming : Base_SO_WeaponizedModule_Aiming
{
    #region Fields
    [SerializeField] private Data_WeaponizedModule_Aiming_CustomAiming _data = new();
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    //=========================================================================
    public override Enum_WeaponizedModuleAimingType GetAimingType()
    {
        return Enum_WeaponizedModuleAimingType.YourCustomAim;
    }
    //=========================================================================
    public override Base_State_WeaponizedModule_Aiming CreateRuntimeInstance(WeaponizedModule owner, bool enter)
    {
        return GetRuntimeInstance<State_WeaponizedModule_Aiming_CustomAiming, WeaponizedModule>(owner, enter);
    }
    #endregion
}

[System.Serializable]
public class Data_WeaponizedModule_Aiming_CustomAiming : Base_Data_WeaponizedModule_Aiming
{
    #region Fields
    [SerializeField] private float _startAngle;
    #endregion

    #region Accessors
    public float m_StartAngle => _startAngle;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public Data_WeaponizedModule_Aiming_CustomAiming() : base()
    {
        _startAngle = 100.0f;
    }
    #endregion
}

public class State_WeaponizedModule_Aiming_CustomAiming : Base_State_WeaponizedModule_Aiming
{
    #region Fields
    private float _currentAngle;
    private Data_WeaponizedModule_Aiming_CustomAiming _data;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public State_WeaponizedModule_Aiming_CustomAiming() : base()
    {
        _data = null;
        _currentAngle = 0.0f;
    }
    //=========================================================================
    protected override void OnStart(WeaponizedModule owner)
    {
    }
    //=========================================================================
    public override void Enter(Base_SO_State data)
    {
        _data = UnwrapData<Data_WeaponizedModule_Aiming_CustomAiming>(data);

        if (_data == null)
        {
            return;
        }

        _currentAngle = _data.m_StartAngle;
    }
    //=========================================================================
    public override void FixedUpdate(float deltaTime, float timeScale = 1.0f)
    {
        _currentAngle += deltaTime * timeScale;
        _currentAngle = _currentAngle.ClampAngle();
    }
    //=========================================================================
    public override float GetAngleForEditorViewing()
    {
        return _currentAngle;
    }
    //=========================================================================
    public override float GetAngleManipulation()
    {
        return _currentAngle;
    }
    //=========================================================================
    public override void CancelAllCurrentTasks()
    {
        _currentAngle = _data.m_StartAngle;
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



