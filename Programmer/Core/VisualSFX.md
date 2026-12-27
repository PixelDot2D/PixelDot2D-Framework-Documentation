# Visual SFX System (`PooledObject_VisualSFX`)

`PooledObject_VisualSFX` is a universal, stateful orchestrator for sprite-based visual special effects (Visual SFX) that require an independent lifecycle (such as scaling in, shaking in place, and arcing off-screen).

> [!NOTE]
> Inspect `PooledObject_VisualSFX.cs` and `SO_VisualSFXBlueprint.cs` in the framework source for full lifecycle hooks, pooling internals, and `<see cref="..."/>` cross-references.

---

## Core Architecture

### Single-Prefab Pooling
Rather than maintaining and pooling dozens of individual VFX prefabs, every visual special effect shares a single agnostic pooled prefab:
* Calling `SO_VisualSFXBlueprint.SpawnSFX(...)` retrieves the configured number of instances from `ObjectPoolManager_VisualSFX` and initializes their sprite animations, transform baselines, and 4-channel behaviors on the fly.
* Callers invoke `SpawnSFX(...)` directly on the blueprint asset without interacting with `ObjectPoolManager_VisualSFX` manually.

### Seamless Visual Handoffs & Multi-Stage Chaining
* **Gameplay Handoffs:** Because a sprite swap on the exact same frame is visually imperceptible, gameplay objects (such as a projectile returning to its pool) can spawn a `PooledObject_VisualSFX` immediately before pooling themselves—allowing the visual to finish tumbling or arcing off-screen independently.
* **Blueprint Chaining:** `SO_VisualSFXBlueprint` supports chaining another blueprint upon completion. Designers can sequence multiple blueprints into a continuous multi-phase effect (e.g., Stage 1 shrinks to zero via `ScaleShrink`, handing off seamlessly to Stage 2 which expands, shakes, and exits via `ArcDrop`).

---



## Public API

> [!NOTE]
> **Recommended Entry Point (`SO_VisualSFXBlueprint.SpawnSFX`):** Most callers should spawn effects directly through `SO_VisualSFXBlueprint.SpawnSFX(...)`, which automatically queries `ObjectPoolManager_VisualSFX.m_Instance`, rolls the blueprint's spawn count, and initializes each pooled instance. Use `PooledObject_VisualSFX.Init(...)` directly only when pulling and configuring an instance manually from `ObjectPoolManager_VisualSFX.m_Instance.GetPooledObject()` (for example, inside custom system bridges like `GlyphToVisualSFX_Manager`).

### `SO_VisualSFXBlueprint`

---
```csharp
public void SpawnSFX(Vector2 position, bool respectCameraView = true, Vector2 baseScale = default, float baseRotation = 0.0f, bool flipX = false, bool flipY = false, Sprite sprite = null, float startDelay = -1.0f);
```
> **Method (`SO_VisualSFXBlueprint`).** Centralizes Visual SFX instantiation by pulling the configured number of instances from `ObjectPoolManager_VisualSFX.m_Instance` and initializing them with this ScriptableObject blueprint.
> * **`position`:** World-space position where the effect spawns.
> * **`respectCameraView`:** When `true`, aborts spawning if `position` lies outside the main orthographic camera's view (`IsWithSceneView2D`). Set to `false` to allow off-screen spawns.
> * **`baseScale`:** Optional baseline scale multiplied against `Data_VisualSFXBlueprint.m_StartScale` (e.g., passing `0.4` with a start scale of `Vector2.one` yields `0.4`). Leave at `Vector2.zero` (default) to use the blueprint's start scale unscaled.
> * **`baseRotation`:** Optional baseline Z-rotation (in degrees) added to `Data_VisualSFXBlueprint.m_StartRotation`.
> * **`flipX` / `flipY`:** Flips the spawned sprite horizontally or vertically when `true`.
> * **`sprite`:** Optional single-frame `Sprite` override used when the blueprint's `SO_Animation` array is empty (`Length == 0`).
> * **`startDelay`:** Optional activation delay (in seconds) before the sprite becomes visible and begins its lifecycle.
---

### `PooledObject_VisualSFX`

---
```csharp
public void Init(Vector2 position, SO_VisualSFXBlueprint data, Vector2 baseScale = default, float baseRotation = 0.0f, bool flipX = false, bool flipY = false, Sprite sprite = null, float startDelay = -1.0f);
```
> **Method (`PooledObject_VisualSFX`).** Initializes and activates a pooled Visual SFX instance retrieved from `ObjectPoolManager_VisualSFX.m_Instance.GetPooledObject()` at the specified world position using the provided `SO_VisualSFXBlueprint`.
> * **`data`:** The `SO_VisualSFXBlueprint` defining the animation, active channels, and exit behavior.
> * **`sprite`:** Optional sprite handoff used when `Data_VisualSFXBlueprint.m_Animations` is empty (`Length == 0`), allowing a single generic blueprint to drive dynamic runtime visuals across multiple callers (such as projectiles, hitboxes, or `GlyphToVisualSFX_Manager`) without dedicated per-sprite blueprints.
> * **`startDelay`:** Optional activation delay (in seconds) before the sprite becomes visible and begins running its lifecycle—used by systems like `GlyphToVisualSFX_Manager` to stagger sequential characters smoothly across words or numbers.
---







## 2-Phase Lifecycle & Channel Isolation Rules

Every `PooledObject_VisualSFX` instance executes across two sequential lifecycle phases driven by the active duration configured on the blueprint. At spawn, the active duration is rolled randomly from the blueprint's duration array; if the array is empty (`Length == 0`) or the rolled duration is `<= 0`, it automatically falls back to the sprite animation's total duration.

1. **Active Phase (`0` -> Resolved Active Duration):** Runs three concurrent transform channels every physics tick:
   * **Scale Channel** (`Base_State_VisualSFX_ScaleAction`)
   * **Position Channel** (`Base_State_VisualSFX_PositionAction`)
   * **Rotation Channel** (`Base_State_VisualSFX_RotationAction`)
2. **Finished / Exit Phase (`> Resolved Active Duration`):** Once the active duration expires, the three active channels stop executing and control hands off exclusively to the terminal **Exit Channel** (`Base_State_VisualSFX_Exit`), which owns the final behavior and pool return.

> [!CAUTION]
> **Channel Isolation Rule (Not Compiler-Enforced):** During the **Active Phase**, each channel must strictly mutate **only** its own transform property (e.g., a Scale action must only modify scale, never position or rotation). Because all three active channels run simultaneously, mutating the same property in two channels causes transform fighting and unpredictable designer results.
>
> Once the **Finished / Exit Phase** begins, the active channels are stopped—so the **Exit Action** is completely free to manipulate scale, position, rotation, or any other property as needed.

> [!TIP]
> Individual active channels are not required to animate for the entire active duration. Channels can complete early or wait, letting designers compose timed beats and pauses (e.g., shake for `0.3s`, hold still for `0.2s`, then shrink and drop during Exit).

---

## Extending Visual SFX Actions

Each channel follows the framework's standard **SO / Data / State** triad pattern. To keep lookups fast, lightweight, and free of reflection issues on IL2CPP builds, custom actions register via a decoupled enum key (`Enum_VisualSFX_*`) rather than string lookups.

> [!TIP]
> **Creation Hub Auto-Discovery:** Keeping `GameStatics.M_CORE_VISUALS_SFX_*_ACTIONS_PATH + "/[Custom] ..."` and `Enum_GameIndexOrders.Core_Visuals` in your `[CreateAssetMenu]` attribute ensures the Advanced Creation Hub automatically discovers and lists your custom action assets. Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**.


---

### 1. Expanding Scale Action

To keep lookups lightweight, fast, and free of reflection issues on IL2CPP builds, register your custom key in `Enum_VisualSFX_ScaleActions`:

```diff
  public enum Enum_VisualSFX_ScaleActions
  {
      // ...
+     YourCustom,
  }
```

> * **`m_Owner` Access:** At any point in the lifecycle, `m_Owner` can be accessed to reference the underlying `PooledObject_VisualSFX` `MonoBehaviour`, granting full access to its `GameObject`, `Transform`, and state properties.
> * **`OnStart(PooledObject_VisualSFX owner)`:** Invoked once when the pooled instance is first allocated internally by the framework.
> * **`Enter(Base_SO_State data)`:** Invoked every time the Visual SFX is activated from the pool. Unwrap `_data` and reset any runtime variables here as a soft reset without allocating.
> * **`OnFixedUpdate(float deltaTime, float timeScale = 1)`:** Runs every physics tick **only** during the **Active Phase** and stops automatically once the effect transitions into the Exit Phase. (`Update`, `FixedUpdate`, and `LateUpdate` are sealed on the base class.)
> * **`Exit()`:** Invoked when the Visual SFX finishes and returns to the pool.
> * **`Destroy()`:** Invoked on final teardown when the pooled instance is destroyed (such as pooler cleanup across scene transitions).

```csharp
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using PixelDot2D.Core.Visuals;
using PixelDot2D.Core.Visuals.States.ScaleActions;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Visual SFX Scale Action Custom",
    menuName = GameStatics.M_CORE_VISUALS_SFX_SCALE_ACTIONS_PATH + "/[Custom] Scale Action Custom",
    order = (int)Enum_GameIndexOrders.Core_Visuals
)]
public class SO_VisualSFX_ScaleAction_Custom : Base_SO_VisualSFX_ScaleAction
{
    #region Fields
    //SerializeFields
    [SerializeField] private Data_VisualSFX_ScaleAction_Custom _data = new();
    //Accessors
    //Private
    //Public
    #endregion

    #region MonoBehaviour
    //=========================================================================
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_State_VisualSFX_ScaleAction CreateRuntimeInstance(PooledObject_VisualSFX owner, bool enter)
    {
        return GetRuntimeInstance<State_VisualSFX_ScaleAction_Custom, PooledObject_VisualSFX>(owner, enter);
    }
    //=========================================================================
    public override Enum_VisualSFX_ScaleActions GetScaleActionType()
    {
        return Enum_VisualSFX_ScaleActions.YourCustom;
    }
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    #endregion
}

[System.Serializable]
public class Data_VisualSFX_ScaleAction_Custom : Base_Data_VisualSFX_ScaleAction
{
    #region Fields
    //SerializeFields
    //Accessors
    //Private
    //Public
    #endregion

    #region MonoBehaviour
    //=========================================================================
    public Data_VisualSFX_ScaleAction_Custom() : base()
    {
    }
    #endregion
}

public class State_VisualSFX_ScaleAction_Custom : Base_State_VisualSFX_ScaleAction
{
    #region Fields
    //SerializeFields
    //Accessors
    //Private
    private Data_VisualSFX_ScaleAction_Custom _data;
    //Public
    #endregion

    #region MonoBehaviour
    //=========================================================================
    public State_VisualSFX_ScaleAction_Custom() : base()
    {
        _data = null;
    }
    //=========================================================================
    public override void Destroy()
    {
    }
    //=========================================================================
    public override void Enter(Base_SO_State data)
    {
        _data = UnwrapData<Data_VisualSFX_ScaleAction_Custom>(data);
    }
    //=========================================================================
    public override void Exit()
    {
    }
    //=========================================================================
    protected override void OnFixedUpdate(float deltaTime, float timeScale = 1)
    {
    }
    //=========================================================================
    protected override void OnStart(PooledObject_VisualSFX owner)
    {
    }
    #endregion
}
```
---

### 2. Expanding Position Action

Register your custom key in `Enum_VisualSFX_PositionActions`:

```diff
  public enum Enum_VisualSFX_PositionActions
  {
      // ...
+     YourCustom,
  }
```

> * **`m_Owner` Access:** At any point in the lifecycle, `m_Owner` can be accessed to reference the underlying `PooledObject_VisualSFX` `MonoBehaviour`, granting full access to its `GameObject`, `Transform`, and state properties.
> * **`OnStart(PooledObject_VisualSFX owner)`:** Invoked once when the pooled instance is first allocated internally by the framework.
> * **`Enter(Base_SO_State data)`:** Invoked every time the Visual SFX is activated from the pool. Unwrap `_data` and reset any runtime variables here as a soft reset without allocating.
> * **`OnFixedUpdate(float deltaTime, float timeScale = 1)`:** Runs every physics tick **only** during the **Active Phase** and stops automatically once the effect transitions into the Exit Phase. (`Update`, `FixedUpdate`, and `LateUpdate` are sealed on the base class.)
> * **`Exit()`:** Invoked when the Visual SFX finishes and returns to the pool.
> * **`Destroy()`:** Invoked on final teardown when the pooled instance is destroyed (such as pooler cleanup across scene transitions).

> [!TIP]
> * **Smooth Frame Interpolation:** Mutating position inside `OnFixedUpdate` is completely safe and recommended—`PooledObject_VisualSFX` caches target positions each physics tick and interpolates the sprite renderer's transform during `Update()` to mimic `Rigidbody2D` interpolation for buttery-smooth movement.
> * **Capturing Origin Position:** `Enter(...)` is invoked during initialization right before the `GameObject` is activated, so `m_Owner.m_StartPosition` already holds the exact spawn coordinates. Cache it in `Enter(...)` (as shown below) whenever your action needs a reliable origin anchor for radius checks, offsets, or orbital bounds.


```csharp
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using PixelDot2D.Core.Visuals;
using PixelDot2D.Core.Visuals.States.PositionActions;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Visual SFX Position Action Custom",
    menuName = GameStatics.M_CORE_VISUALS_SFX_POSITION_ACTIONS_PATH + "/[Custom] Position Action Custom",
    order = (int)Enum_GameIndexOrders.Core_Visuals
)]
public class SO_VisualSFX_PositionAction_Custom : Base_SO_VisualSFX_PositionAction
{
    #region Fields
    //SerializeFields
    [SerializeField] private Data_VisualSFX_PositionAction_Custom _data = new();
    //Accessors
    //Private
    //Public
    #endregion

    #region MonoBehaviour
    //=========================================================================
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_State_VisualSFX_PositionAction CreateRuntimeInstance(PooledObject_VisualSFX owner, bool enter)
    {
        return GetRuntimeInstance<State_VisualSFX_PositionAction_Custom, PooledObject_VisualSFX>(owner, enter);
    }
    //=========================================================================
    public override Enum_VisualSFX_PositionActions GetPositionActionType()
    {
        return Enum_VisualSFX_PositionActions.YourCustom;
    }
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    #endregion
}

[System.Serializable]
public class Data_VisualSFX_PositionAction_Custom : Base_Data_VisualSFX_PositionAction
{
    #region Fields
    //SerializeFields
    //Accessors
    //Private
    //Public
    #endregion

    #region MonoBehaviour
    //=========================================================================
    public Data_VisualSFX_PositionAction_Custom() : base()
    {
    }
    #endregion
}

public class State_VisualSFX_PositionAction_Custom : Base_State_VisualSFX_PositionAction
{
    #region Fields
    //SerializeFields
    //Accessors
    //Private
    Vector2 _startPosition;
    private Data_VisualSFX_PositionAction_Custom _data;
    //Public
    #endregion

    #region MonoBehaviour
    //=========================================================================
    public State_VisualSFX_PositionAction_Custom() : base()
    {
        _data = null;
        _startPosition = Vector2.zero;
    }
    //=========================================================================
    public override void Destroy()
    {
    }
    //=========================================================================
    public override void Enter(Base_SO_State data)
    {
        _data = UnwrapData<Data_VisualSFX_PositionAction_Custom>(data);

        if (_data == null)
        {
            return;
        }

        _startPosition = m_Owner.m_StartPosition;
    }
    //=========================================================================
    public override void Exit()
    {
    }
    //=========================================================================
    protected override void OnFixedUpdate(float deltaTime, float timeScale = 1)
    {
    }
    //=========================================================================
    protected override void OnStart(PooledObject_VisualSFX owner)
    {
    }
    #endregion
}
```

---

### 3. Expanding Rotation Action

Register your custom key in `Enum_VisualSFX_RotationActions`:

```diff
  public enum Enum_VisualSFX_RotationActions
  {
      // ...
+     YourCustom,
  }
```

> * **`m_Owner` Access:** At any point in the lifecycle, `m_Owner` can be accessed to reference the underlying `PooledObject_VisualSFX` `MonoBehaviour`, granting full access to its `GameObject`, `Transform`, and state properties.
> * **`OnStart(PooledObject_VisualSFX owner)`:** Invoked once when the pooled instance is first allocated internally by the framework.
> * **`Enter(Base_SO_State data)`:** Invoked every time the Visual SFX is activated from the pool. Unwrap `_data` and reset any runtime variables here as a soft reset without allocating.
> * **`OnFixedUpdate(float deltaTime, float timeScale = 1)`:** Runs every physics tick **only** during the **Active Phase** and stops automatically once the effect transitions into the Exit Phase. (`Update`, `FixedUpdate`, and `LateUpdate` are sealed on the base class.)
> * **`Exit()`:** Invoked when the Visual SFX finishes and returns to the pool.
> * **`Destroy()`:** Invoked on final teardown when the pooled instance is destroyed (such as pooler cleanup across scene transitions).

> [!TIP]
> Mutating rotation inside `OnFixedUpdate` is completely safe and recommended—`PooledObject_VisualSFX` caches target rotations each physics tick and interpolates the sprite renderer's rotation during `Update()` to mimic `Rigidbody2D` interpolation for smooth spinning or oscillating motion.

```csharp
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using PixelDot2D.Core.Visuals;
using PixelDot2D.Core.Visuals.States.RotationActions;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Visual SFX Rotation Action Custom",
    menuName = GameStatics.M_CORE_VISUALS_SFX_ROTATION_ACTIONS_PATH + "/[Custom] Rotation Action Custom",
    order = (int)Enum_GameIndexOrders.Core_Visuals
)]
public class SO_VisualSFX_RotationAction_Custom : Base_SO_VisualSFX_RotationAction
{
    #region Fields
    //SerializeFields
    [SerializeField] private Data_VisualSFX_RotationAction_Custom _data = new();
    //Accessors
    //Private
    //Public
    #endregion

    #region MonoBehaviour
    //=========================================================================
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_State_VisualSFX_RotationAction CreateRuntimeInstance(PooledObject_VisualSFX owner, bool enter)
    {
        return GetRuntimeInstance<State_VisualSFX_RotationAction_Custom, PooledObject_VisualSFX>(owner, enter);
    }
    //=========================================================================
    public override Enum_VisualSFX_RotationActions GetRotationActionType()
    {
        return Enum_VisualSFX_RotationActions.YourCustom;
    }
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    #endregion
}

[System.Serializable]
public class Data_VisualSFX_RotationAction_Custom : Base_Data_VisualSFX_RotationAction
{
    #region Fields
    //SerializeFields
    //Accessors
    //Private
    //Public
    #endregion

    #region MonoBehaviour
    //=========================================================================
    public Data_VisualSFX_RotationAction_Custom() : base()
    {
    }
    #endregion
}

public class State_VisualSFX_RotationAction_Custom : Base_State_VisualSFX_RotationAction
{
    #region Fields
    //SerializeFields
    //Accessors
    //Private
    private Data_VisualSFX_RotationAction_Custom _data;
    //Public
    #endregion

    #region MonoBehaviour
    //=========================================================================
    public State_VisualSFX_RotationAction_Custom() : base()
    {
        _data = null;
    }
    //=========================================================================
    public override void Destroy()
    {
    }
    //=========================================================================
    public override void Enter(Base_SO_State data)
    {
        _data = UnwrapData<Data_VisualSFX_RotationAction_Custom>(data);
    }
    //=========================================================================
    public override void Exit()
    {
    }
    //=========================================================================
    protected override void OnFixedUpdate(float deltaTime, float timeScale = 1)
    {
    }
    //=========================================================================
    protected override void OnStart(PooledObject_VisualSFX owner)
    {
    }
    #endregion
}
```

---

### 4. Expanding Exit

Register your custom key in `Enum_VisualSFX_Exits`:

```diff
  public enum Enum_VisualSFX_Exits
  {
      // ...
+     YourCustom,
  }
```

> * **`m_Owner` Access:** At any point in the lifecycle, `m_Owner` can be accessed to reference the underlying `PooledObject_VisualSFX` `MonoBehaviour`, granting full access to its `GameObject`, `Transform`, and state properties.
> * **`OnStart(PooledObject_VisualSFX owner)`:** Invoked once when the pooled instance is first allocated internally by the framework.
> * **`Enter(Base_SO_State data)`:** Invoked when the Visual SFX transitions from the Active Phase into the Exit Phase. Unwrap `_data` and reset any runtime variables here as a soft reset without allocating.
> * **`OnFixedUpdate(float deltaTime, float timeScale = 1)`:** Runs every physics tick **only** during the **Finished / Exit Phase** after the active duration expires. (`Update`, `FixedUpdate`, and `LateUpdate` are sealed on the base class.)
> * **`Exit()`:** Invoked when the Visual SFX finishes and returns to the pool.
> * **`Destroy()`:** Invoked on final teardown when the pooled instance is destroyed (such as pooler cleanup across scene transitions).

> [!IMPORTANT]
> **Explicit Pool Termination:** The Exit state owns when the Visual SFX terminates. You **must** call `m_Owner.DisablePooledObject()` once your exit condition is met—otherwise, the Visual SFX remains active indefinitely unless you manually force a global cleanup (such as during a scene transition) via `ObjectPoolManager_VisualSFX.DisableAllPooledObjects()`.

```csharp
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using PixelDot2D.Core.Visuals;
using PixelDot2D.Core.Visuals.States.Exits;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Visual SFX Exit Custom",
    menuName = GameStatics.M_CORE_VISUALS_SFX_EXIT_ACTIONS_PATH + "/[Custom] Exit Custom",
    order = (int)Enum_GameIndexOrders.Core_Visuals
)]
public class SO_VisualSFX_Exit_Custom : Base_SO_VisualSFX_Exit
{
    #region Fields
    //SerializeFields
    [SerializeField] private Data_VisualSFX_Exit_Custom _data = new();
    //Accessors
    //Private
    //Public
    #endregion

    #region MonoBehaviour
    //=========================================================================
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_State_VisualSFX_Exit CreateRuntimeInstance(PooledObject_VisualSFX owner, bool enter)
    {
        return GetRuntimeInstance<State_VisualSFX_Exit_Custom, PooledObject_VisualSFX>(owner, enter);
    }
    //=========================================================================
    public override Enum_VisualSFX_Exits GetExitType()
    {
        return Enum_VisualSFX_Exits.YourCustom;
    }
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    #endregion
}

[System.Serializable]
public class Data_VisualSFX_Exit_Custom : Base_Data_VisualSFX_Exit
{
    #region Fields
    //SerializeFields
    //Accessors
    //Private
    //Public
    #endregion

    #region MonoBehaviour
    //=========================================================================
    public Data_VisualSFX_Exit_Custom() : base()
    {
    }
    #endregion
}

public class State_VisualSFX_Exit_Custom : Base_State_VisualSFX_Exit
{
    #region Fields
    //SerializeFields
    //Accessors
    //Private
    private Data_VisualSFX_Exit_Custom _data;
    //Public
    #endregion

    #region MonoBehaviour
    //=========================================================================
    public State_VisualSFX_Exit_Custom() : base()
    {
        _data = null;
    }
    //=========================================================================
    public override void Destroy()
    {
    }
    //=========================================================================
    public override void Enter(Base_SO_State data)
    {
        _data = UnwrapData<Data_VisualSFX_Exit_Custom>(data);
    }
    //=========================================================================
    public override void Exit()
    {
    }
    //=========================================================================
    protected override void OnFixedUpdate(float deltaTime, float timeScale = 1)
    {
        if (true)
        {
            m_Owner.DisablePooledObject();
        }
    }
    //=========================================================================
    protected override void OnStart(PooledObject_VisualSFX owner)
    {
    }
    #endregion
}
```






---

## Minimal Test Setup

The following test harness spawns a configured `SO_VisualSFXBlueprint` at the cursor position while holding the left mouse button inside the active camera view.

> [!IMPORTANT]
> **Scene Prerequisite:** Ensure the **Core Managers** (`PixelDot2D -> Core -> Prefabs -> Core Managers`) prefab is present in your scene before running this example, as `KeybindManager` and `ObjectPoolManager_VisualSFX` are initialized there.

```csharp
using PixelDot2D.Core.Extensions;
using PixelDot2D.Core.InputSource;
using PixelDot2D.Core.Visuals;
using UnityEngine;
using UnityEngine.InputSystem;

public class DocumentationExample : MonoBehaviour
{
    #region Fields
    [SerializeField] private SO_VisualSFXBlueprint _visualEffect = null;

    private float _cooldown = 0.0f;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Update()
    {
        if (_cooldown > 0.0f)
        {
            _cooldown -= Time.deltaTime;
        }

        if (Mouse.current.leftButton.isPressed && _cooldown <= 0.0f)
        {
            if (_visualEffect == null)
            {
                return;
            }

            Vector2 position = KeybindManager.m_Instance.GetMousePosition(Camera.main);

            if (!Camera.main.IsWithSceneView2D(position))
            {
                return;
            }

            _visualEffect.SpawnSFX(position);

            _cooldown = 0.05f;
        }
    }
    #endregion
}
```


