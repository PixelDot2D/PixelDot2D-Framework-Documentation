
# RB2DMovement Manager

The **RB2DMovement Manager** is the unified physics movement backbone used across the entire PixelDot2D framework. Because characters, projectiles, and entities all share this underlying movement pipeline, any custom movement module you implement automatically becomes available to every system in the framework.

By default, the framework imposes zero third-party dependencies (such as external pathfinding packages). Instead, it provides a clean extension architecture where you can integrate custom steering, spline math, or third-party pathfinding solutions once and immediately reuse them everywhere.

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
    public override Base_State_RB2DMovement GetRuntimeInstance()
    {
        return new State_CustomMovement();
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


## Events, Delegates & Source Documentation

`RB2DMovementManager` is thoroughly documented with XML comments and cross-linked `<see cref="..."/>` tags throughout the source code. Open `RB2DMovementManager.cs` directly in your IDE to explore the full API, including:

* **Target & Path Resolution Delegates:** Subscribe to delegates such as `m_GetTargetCoordinates` and `m_GetMultiPointPath` when running tracking, homing, or multi-point pathing movements. If a movement requests target data without a subscribed handler, the manager logs a clear error identifying the missing delegate.
* **Sequence & Index Callbacks:** Hook into outer and inner index change delegates to react as movement sequences progress or transition between steps.
* **Initialization Overloads & Overrides:** Explore alternative `Init(...)` overloads and other hooks tailored to different entity setups.

**Extensibility by Design:** `RB2DMovementManager` is built to solve movement once across the entire codebase. Every time you add a new `Base_SO_RB2DMovement` module, every character, projectile, and system using the manager immediately gains access to that behavior—without modifying the core manager or refactoring existing movement classes.


> [!NOTE]
> For instructions on creating and configuring **Movement Sequence Blueprints** in the Editor, see the [RB2D Movement Designer Documentation](../../Designer/Core/RB2DMover.md).

