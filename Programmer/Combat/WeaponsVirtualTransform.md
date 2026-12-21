# WeaponsVirtualTransform

> [!NOTE]
> If you wish to dive deeper and read the XML header documentation and implementation details, please inspect `Base_State_WeaponizedModule_VirtualTransform.cs` (and its concrete derivations) directly in your IDE.

`WeaponsVirtualTransform` acts as the virtual spatial anchor for the modular weapon subsystem. It calculates world-space positions, directional vectors, and finalized angles (combining baseline orientation with aiming offsets) so downstream modules always know where the weapon is in world space and which direction it is pointing.

When extending this layer with custom virtual transforms, keep its responsibility strictly focused on answering two questions:
1. **Where is the weapon positioned in world space?**
2. **What is its finalized aim angle (base orientation + aiming offsets)?**

---

## Core Architecture

* **Pure Math Decoupling ("Why Virtual?"):** Rather than binding to a Unity `GameObject` or mutating `Transform` hierarchies every frame, the virtual transform queries an `IVirtualTransform` (`WeaponizedModule.GetVirtualTransformPosition`) strictly as a baseline coordinate and rotation source, computing all offsets, mirroring, and directional math in pure C#. Because `IVirtualTransform` can be backed by a `Transform`, a `Rigidbody2D`, a target entity, or raw calculated math, weapon logic stays completely isolated from scene hierarchy mutations, parent scaling quirks, and nesting overhead.
* **Built-In Spatial Utilities:**
  * `GetFacingRelativeAngle(...)`: Handles directional mirroring so baseline right-facing angles (`0.0f` degrees) accurately resolve to mirrored left-facing orientations (`180.0f` degrees) when flipped.
* **Strict Physics Timeline (`FixedUpdate`):** Spatial calculations run exclusively inside `FixedUpdate`. Calling `Update` or `LateUpdate` intentionally throws a `System.NotImplementedException` as a protective execution gate to keep weapon math deterministic with physics.
* **Immediate Reset (`CancelAllCurrentTasks`):** Acts as the structural kill-switch when the hosting `WeaponizedModule` halts execution, immediately stopping or resetting active spatial calculations.

---

## Expanding with Custom Virtual Transforms

To avoid reflection and keep runtime lookups instant, the virtual transform pipeline relies on two core mechanisms:
* **Lazy Evaluation:** `FixedUpdate` runs every physics frame for continuous state and timer logic, while spatial queries (`GetPosition()` and `GetFinalizedAngle()`) are only evaluated at runtime when an execution shot actually fires. Inside the Unity Editor, spatial math is also evaluated to drive Scene view Gizmo visualization.
* **Lazy Initialization & Enum Indexing:** Runtime state instances are instantiated on demand via `GetRuntimeInstance()` the first time a `WeaponizedModule` uses that virtual transform type, and pooled/reused across subsequent weapon swaps.

> [!TIP]
> **Editor Gizmo Best Practice:** Use `FixedUpdate` for your core update logic, and wrap debug drawing calls inside `#if UNITY_EDITOR` to visualize the virtual transform's position and finalized angles in the Scene view (as shown in the template below). Inspecting the framework's built-in virtual transform classes is also recommended for additional Gizmo drawing examples.

---
### Step 1: Register the Enum Entry

Open `Enum_WeaponizedModuleVirtualTransformType.cs` and add an entry for your custom virtual transform:

```diff
public enum Enum_WeaponizedModuleVirtualTransformType
{
    // ...
+   YourCustomVirtualTransformType,
}
```

---
### Step 2: Implement the `SO_`, `Data_`, and `State_` Classes

Create your custom virtual transform using the three-part `SO_` / `Data_` / `State_` pattern. Keeping `GameStatics.M_WEAPONIZED_MODULE_VIRTUAL_TRANSFORM_TYPE_PATH` and `Enum_GameIndexOrders.Weaponized_VirtualTransform_Index` in `[CreateAssetMenu]` automatically registers your asset with the **Advanced Creation Hub** (`Ctrl + E`).

> [!TIP]
> The template below combines all three classes with shared `using` directives so you can copy-paste it directly into a single `.cs` file for immediate testing, then split them into separate files for production.

> * **`OnStart(...)` vs. `Enter(...)`:** `OnStart` runs once when the pooled state instance is first created. `Enter` is **always** called whenever the state is activated—including on initial creation as well as every subsequent reuse—because it safely unwraps the incoming `SO_` payload via `UnwrapData<TData>(data)`. Treat `Enter` as your standard reset point for timers and cached fields, as the payload may differ from the previous activation.
> * **`Exit()` vs. `Destroy()`:** `Exit` runs when the virtual transform is parked during a weapon rebuild; `Destroy` runs when the hosting entity's `OnDestroy()` is called for final reference cleanup.
> * **`CancelAllCurrentTasks()`:** Acts as a soft reset when execution is interrupted (e.g., resetting an active rotation sweep back to its baseline).
> * **`GetFinalizedAngle()` & `GetPosition()`:** Combine your spatial offsets with `m_Owner.GetVirtualTransformPosition()`, `m_Owner.GetVirtualTransformRotation()`, and `m_Owner.GetAimingAngleManipulation()`, using `GetFacingRelativeAngle(...)` and `.ClampAngle()` to keep angles normalized.
> * **Editor Gizmos (`#if UNITY_EDITOR`):** Use `Helper.DrawDebugCircle(...)`, `Helper.DrawDebugArrow(...)`, and `m_Owner.GetAimingAngleManipulationForEditorOnly()` inside `FixedUpdate` to preview both baseline and aim-manipulated vectors in the Scene view without triggering runtime execution logic.

---

```csharp
using PixelDot2D.Combat.Enums;
using PixelDot2D.Combat.Weapons.Modules;
using PixelDot2D.Combat.Weapons.VirtualTransform;
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Extensions;
using PixelDot2D.Core.Utility;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "VT YourCustom",
    menuName = GameStatics.M_WEAPONIZED_MODULE_VIRTUAL_TRANSFORM_TYPE_PATH + "/[Custom] Your VT",
    order = (int)Enum_GameIndexOrders.Weaponized_VirtualTransform_Index
)]
public class SO_WeaponizedModule_VirtualTransform_CustomVT : Base_SO_WeaponizedModule_VirtualTransform
{
    #region Fields
    [SerializeField] private Data_WeaponizedModule_VirtualTransform_CustomVT _data = new();
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    //=========================================================================
    public override Enum_WeaponizedModuleVirtualTransformType GetVirtualTransformType()
    {
        return Enum_WeaponizedModuleVirtualTransformType.YourCustomVirtualTransformType;
    }
    //=========================================================================
    public override Base_State_WeaponizedModule_VirtualTransform CreateRuntimeInstance(WeaponizedModule owner, bool enter)
    {
        return GetRuntimeInstance<State_WeaponizedModule_VirtualTransform_CustomVT, WeaponizedModule>(owner, enter);
    }
    #endregion
}

[System.Serializable]
public class Data_WeaponizedModule_VirtualTransform_CustomVT : Base_Data_WeaponizedModule_VirtualTransform
{
    #region Fields
    [SerializeField] private float _someAngle = 0.0f;
    #endregion

    #region Accessors
    public float m_SomeAngle => _someAngle;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public Data_WeaponizedModule_VirtualTransform_CustomVT() : base()
    {
        _someAngle = 100.0f;
    }
    #endregion
}

public class State_WeaponizedModule_VirtualTransform_CustomVT : Base_State_WeaponizedModule_VirtualTransform
{
    #region Fields
    private Data_WeaponizedModule_VirtualTransform_CustomVT _data;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public State_WeaponizedModule_VirtualTransform_CustomVT() : base()
    {
        _data = null;
    }
    //=========================================================================
    protected override void OnStart(WeaponizedModule owner)
    {
    }
    //=========================================================================
    public override void Enter(Base_SO_State data)
    {
        _data = UnwrapData<Data_WeaponizedModule_VirtualTransform_CustomVT>(data);
    }
    //=========================================================================
    public override void FixedUpdate(float deltaTime, float timeScale = 1.0f)
    {
#if UNITY_EDITOR
        Helper.DrawDebugCircle(GetPosition(), 0.25f, Color.red, 0.0f);

        float baseAngle = GetFacingRelativeAngle(_data.m_SomeAngle).ClampAngle();
        Helper.DrawDebugArrow(GetPosition(), baseAngle, Vector2.zero, Color.cyan, 0.5f, 2.5f);

        float manipulatedAngle = (_data.m_SomeAngle + m_Owner.GetAimingAngleManipulationForEditorOnly());
        manipulatedAngle = GetFacingRelativeAngle(manipulatedAngle).ClampAngle();
        Helper.DrawDebugArrow(GetPosition(), manipulatedAngle, Vector2.zero, Color.red);
#endif
    }
    //=========================================================================
    public override Vector2 GetPosition()
    {
        Vector2 startPosition = Vector2.zero;
        //Automatically adds the offset from the data.
        Vector2 currentVTPosiiton = GetVirtualTransformPosition(_data);

        return startPosition + currentVTPosiiton;
    }
    //=========================================================================
    public override float GetFinalizedAngle()
    {
        float baseAngle = _data.m_SomeAngle;
        float aimingAngle = m_Owner.GetAimingAngleManipulation();
        float finalizedAngle = GetFacingRelativeAngle(baseAngle + aimingAngle).ClampAngle();
        float optionalVTRotation = m_Owner.GetVirtualTransformRotation();

        return finalizedAngle;
    }
    //=========================================================================
    public override void CancelAllCurrentTasks()
    {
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
