
# RB2DMovement Manager

The **RB2DMovement Manager** is the unified physics movement backbone used across the entire PixelDot2D framework. Because characters, projectiles, and entities all share this underlying movement pipeline, any custom movement module you implement automatically becomes available to every system in the framework.

By default, the framework imposes zero third-party dependencies (such as external pathfinding packages). Instead, it provides a clean extension architecture where you can integrate custom steering, spline math, or third-party pathfinding solutions once and immediately reuse them everywhere.


---

## Public API

Below are the core public methods and delegates for driving `RB2DMovementManager`. For a deeper dive—or if you are building custom edge-case integrations and want to explore lower-level public hooks used internally across the framework—open `RB2DMovementManager.cs` directly in your IDE, where methods and members are documented with full XML comments and `<see cref="..."/>` cross-references.

### Fields

---
```csharp
public Vector2 m_OriginPoint;
```
> **Field.** A deterministic reference anchor used for relative spatial calculations. Stamping a fixed origin from an external source (such as a spawn point or fire point) lets the motor resolve bounded wandering, orbital paths, or formations without relying on global context or internal state memory.
---




### Configuration & Setup

---
```csharp
public void SetBodyType(RigidbodyType2D bodyType);
```
> Updates the underlying `Rigidbody2D.bodyType` at runtime (for example, switching between `Dynamic` and `Kinematic` during scripted transitions).
---
```csharp
public void SetInterpolation(RigidbodyInterpolation2D interpolation);
```
> Updates the underlying `Rigidbody2D.interpolation` mode at runtime.
---
```csharp
public void SetAnimationPlayer(AnimationPlayer2D animationPlayer);
```
> Assigns or swaps the optional `AnimationPlayer2D` reference used to trigger movement-linked animations.
---




### Lifecycle & Sequence Execution

---
```csharp
public void Init(Rigidbody2D rb, RigidbodyInterpolation2D Interpolation = RigidbodyInterpolation2D.Interpolate, RigidbodyType2D bodyType = RigidbodyType2D.Dynamic, AnimationPlayer2D animationPlayer = null);
```
> Initializes the manager with its target `Rigidbody2D`, sets `gravityScale` to `0.0f`, configures interpolation and body type defaults, binds an optional `AnimationPlayer2D`, and resets internal sequence indices and movement state pools.
---
```csharp
public void Enter(Vector2 originPoint, Base_SO_MovementSequence movementSequence);
public void Enter(Base_SO_MovementSequence movementSequence); // (2 Overloads)
```
> Immediately halts any active movement sequence and starts executing `movementSequence` with zero frame latency, stamping `originPoint` as the spatial reference anchor (`m_OriginPoint`). Use this at startup or mid-lifecycle to hot-swap movement patterns in response to AI state changes or timers. The single-parameter overload defaults `originPoint` to the `Rigidbody2D`'s current world position.
---
```csharp
public void Destroy();
```
> Executes a hard cleanup of all pooled movement states, internal references, and subscribed event/delegate handlers. Always call this in your host component's `OnDestroy()` when using non-pooled entities so external references are released for garbage collection.
---







### Delegates & Events

---
```csharp
public delegate (bool isValidCoordinates, Vector2 coordinates) GetCoordinatesDelegate();
public event GetCoordinatesDelegate m_GetTargetCoordinates;
```
> Decoupled spatial query that supplies world-space target coordinates instead of a `GameObject` reference, eliminating empty placeholder transforms. Returning `(false, Vector2.zero)` acts as a safe validation boundary that halts tracking cleanly if a target is destroyed or out of range mid-frame.
---

```csharp
public delegate Vector2[] GetMultiGameObjectPath();
public event GetMultiGameObjectPath m_GetMultiPointPath;
```
> Supplies a fixed-size array of world-space waypoints for multi-point pathing movement modules. Do not resize or mutate an array after returning it; if you need to cycle between different paths, pre-allocate a jagged array (`Vector2[][]`) and return the active sub-array by index:
>
> ```csharp
> public Vector2[] GetPathToFollow()
> {
>     _currentJaggedArrayIndex++;
>     _currentJaggedArrayIndex = _currentJaggedArrayIndex.ClampOverflow(0, _followPoints.Length - 1);
>
>     return _followPoints[_currentJaggedArrayIndex];
> }
> ```
---

```csharp
public delegate void OnOuterIndexChange(int outerIndex, int innerIndex);
public event OnOuterIndexChange m_OnOuterIndexChange;
```
> Invoked when entering a sequence and each time the outer sequence layer increments. If the outer sequence size is `1`, this fires only once on entry.
---
```csharp
public delegate void OnInnerIndexChange(int outerIndex, int innerIndex);
public event OnInnerIndexChange m_OnInnerIndexChange;
```
> Invoked when entering a sequence and each time the inner sequence step increments. Unlike `m_OnOuterIndexChange`, an inner layer of size `1` fires again each time the sequence advances into a new outer layer.
---






### Core Execution & Physics Tick

---
```csharp
public void FixedUpdate(float deltaTime, Vector2 worldSpaceUp, Vector2 worldSpaceRight, Vector2 speedMultiplier, float timeScale);
```
> Drives the nested sequencing engine, updates localized step timers, and ticks the active movement module. Because `RB2DMovementManager` is decoupled from `MonoBehaviour`, call this manually from your host controller's `FixedUpdate` to retain deterministic execution order.
>
> * **Basis Injection (`worldSpaceUp`, `worldSpaceRight`):** Injects custom orientation vectors (such as `(-1f, 0f)` for a left-facing sprite flip) without relying on `Transform` rotation. Incoming values are normalized via `Mathf.Sign` to prevent fractional scaling artifacts.
> * **Dual Speed Scaling (`speedMultiplier`):** Multiplies against the ScriptableObject's `m_MoveSpeed`. Setting an asset axis to `1.0f` lets `speedMultiplier` inject runtime character stats or variance, while passing `Vector2.one` defers completely to fixed asset speeds; setting either side to `0.0f` locks that axis.
> * **Local Time Dilation (`timeScale`):** Scales progression independently of Unity's global `Time.timeScale` for localized slow-motion fields or speed bursts.
---







### Spatial Basis & Orientation

---
```csharp
public Vector2 GetTransformRight();
```
> Returns a normalized, orientation-safe local "Right" vector derived trigonometrically from the `Rigidbody2D` rotation combined with the injected horizontal direction multiplier. Use this when extending movement modules instead of reading Unity's `Transform.right` directly, allowing 2D entities to flip horizontally via `-1` without modifying `localScale.x` or corrupting the physical transform matrix.
---
```csharp
public Vector2 GetTransformUp();
```
> Returns a normalized, orientation-safe local "Up" vector (`-sin, cos`) perpendicular to the `Rigidbody2D` rotation and scaled by the injected vertical multiplier. Decouples vertical movement math from Unity's `Transform.up` for inverted gravity or custom orientation fields.
---






## Architecture & Pooling

Unlike Modular Character states that rely on a centralized state factory, `Base_State_RB2DMovement` modules use **lazy initialization and internal instance reuse**:
* Movement states focus on composable, specialized behaviors that can be chained together in sequences rather than massive state trees.
* Your ScriptableObject's `GetRuntimeInstance()` returns a `new` concrete runtime state once, and the manager lazily caches, pools, and recycles that instance across subsequent activations.

## Extending RB2DMovement (Custom Movement Module)

### Step 1: Register the Movement Enum
Open `Enum_RB2DMovementType.cs` and add an entry for your custom movement. This enum acts as a decoupled lookup key so the manager can identify and pool your runtime state without expensive reflection.

```diff
public enum Enum_RB2DMovementType
{
    // ...
+   CustomMovement
}
```

### Step 2: Create the Asset, Data, and Runtime State
Create your custom `SO_`, `Data_`, and `State_` classes. Keeping the `GameStatics.M_RB2D_MOVEMENT_STATES_PATH` menu path and `Enum_GameIndexOrders` order automatically registers your asset inside the **Advanced Creation Hub** (`Ctrl + E`).

> [!NOTE]
> For copy-paste convenience, all three classes are combined below with a shared set of `using` directives. If you split these classes into separate files, each file only needs the namespaces required by its own types.

```csharp
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Movement;
using PixelDot2D.Core.Utility;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "[Custom] Custom Movement",
    menuName = GameStatics.M_RB2D_MOVEMENT_STATES_PATH + "/[Custom] Your Movement",
    order = (int)Enum_GameIndexOrders.RB2DMovement_State_Data_Index
)]
public class SO_CustomMovement : Base_SO_RB2DMovement
{
    #region Fields
    [SerializeField] private Data_CustomMovement _data = new();
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    //=========================================================================
    public override Enum_RB2DMovementType GetMovementType()
    {
        return Enum_RB2DMovementType.CustomMovement;
    }
    //=========================================================================
    public override Base_State_RB2DMovement CreateRuntimeInstance(RB2DMovementManager owner, bool enter)
    {
        return GetRuntimeInstance<State_CustomMovement, RB2DMovementManager>(owner, enter);
    }
    #endregion
}

[System.Serializable]
public class Data_CustomMovement : Base_Data_RB2DMovement
{
    #region nonMonoBehaviour
    //=========================================================================
    public Data_CustomMovement() : base()
    {
    }
    #endregion
}

public class State_CustomMovement : Base_State_RB2DMovement
{
    #region Fields
    private Data_CustomMovement _data;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    protected override void OnEnter(Base_SO_State data)
    {
        _data = UnwrapData<Data_CustomMovement>(data);
    }
    //=========================================================================
    public override void FixedUpdate(float deltaTime, float timeScale = 1)
    {
        Vector2 speed = GetMoveSpeed();
        Vector2 right = m_Owner.GetTransformRight();
        Vector2 up = m_Owner.GetTransformUp();

        MoveRBLinearVelocity(speed, right, up, timeScale);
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
---
## Lifecycle & Runtime Contracts

Refer to the XML documentation (`<see cref="..."/>`) on `RB2DMovementManager` for full method signatures. Keep the following contracts in mind when implementing custom states:

* **State Initialization (`OnEnter`):** Treat `OnEnter` as a fresh reset (`new()`). Because runtime instances are pooled and recycled, each `UnwrapData<TData>(data)` call may deliver a different ScriptableObject payload. Cache any per-run values (such as steering rates or target snapshots) here for the duration of the active sequence step.
* **Exit vs. Destroy (`Exit` / `Destroy`):**
  * `Exit()` acts as a **soft reset** when the current movement step finishes, advances to the next sequence step, or the manager stops running. Reset transient state here.
  * `Destroy()` is called only when the owning `RB2DMovementManager` is destroyed. Release hard references and clean up allocations here.
* **Directional Axes (`m_Owner`):** Never read `m_Owner.m_RB.transform.right` or `.up` directly. Always call `m_Owner.GetTransformRight()` and `m_Owner.GetTransformUp()` so the manager can internally flip and orient movement vectors.
* **Dual Speed Scaling (`GetMoveSpeed()`):** `GetMoveSpeed()` automatically multiplies the asset's base **Move Speed** by the runtime speed vector passed into `RB2DMovementManager.FixedUpdate(...)`:
  * **Code-Driven Speed (Stats / Debuffs):** Leave **Move Speed** at `(1, 1)` on the ScriptableObject and pass your entity's runtime speed stat into `FixedUpdate` (e.g., `new Vector2(moveStat, moveStat)`).
  * **Asset-Driven Speed (Fixed / Designer-Tuned):** Set a fixed speed directly on the ScriptableObject (e.g., `(5, 0)`) and pass `Vector2.one` into `FixedUpdate`.
* **Physics Application:** Use `MoveRBLinearVelocity(speed, right, up, timeScale)` for standard velocity-driven movement, or `MoveRBPosition(targetPosition)` when direct positional control is required.


## Minimal Setup & Usage Example

Use this minimal `MonoBehaviour` setup to initialize `RB2DMovementManager`, start a movement sequence, and drive its physics tick:

```csharp
using PixelDot2D.Core.Movement;
using UnityEngine;

public class DocumentationExamples : MonoBehaviour
{
    #region Fields
    [SerializeField] private Base_SO_MovementSequence _sequence = null;
    [SerializeField] private Rigidbody2D _rb = null;

    private RB2DMovementManager _movementManager = null;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void OnDestroy()
    {
        _movementManager?.Destroy();
    }
    //=========================================================================
    private void Awake()
    {
        _movementManager = new();
        _movementManager.Init(_rb);

        Vector2 origin = transform.position;
        _movementManager.Enter(origin, _sequence);
    }
    //=========================================================================
    private void FixedUpdate()
    {
        Vector2 right = new(1.0f, 0.0f);
        Vector2 up = new(0.0f, 1.0f);
        Vector2 moveSpeedMultiplier = Vector2.one;
        float timeScale = 1.0f;

        _movementManager.FixedUpdate(Time.deltaTime, up, right, moveSpeedMultiplier, timeScale);
    }
    #endregion
}
```

### Key Runtime Notes
* **Initialization (`Init`):** Instantiate `RB2DMovementManager` and pass the target `Rigidbody2D` via `_movementManager.Init(_rb)` before entering any sequences.
* **Dynamic Sequence Swapping (`Enter`):** Calling `_movementManager.Enter(origin, _sequence)` is not limited to startup. You can invoke `Enter(...)` at any time—on timers, state transitions, or AI triggers—to interrupt the active sequence and immediately start a new one.
* **Physics Tick (`FixedUpdate`):** Drive the manager inside Unity's `FixedUpdate()`, supplying your custom orientation axes (`up`, `right`), runtime speed scaling (`moveSpeedMultiplier`), and optional `timeScale`.
















> [!NOTE]
> For instructions on creating and configuring **Movement Sequence Blueprints** in the Editor, see the [RB2D Movement Designer Documentation](../../Designer/Core/RB2DMover.md).

