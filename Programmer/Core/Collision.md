# Collision

PixelDot2D's **Collision** system is a lightweight, performance-oriented spatial trigger engine designed for predictable `Enter`, `Stay`, and `Exit` overlap detection. Instead of firing scattered, one-by-one `OnTrigger*` callbacks across random execution orders like Unity's built-in physics messages, this system evaluates all active overlaps in a single pass and delivers the complete payload as a batched list.

## Core Architecture

* **Batched Trigger Payloads:** All `Enter`, `Stay`, and `Exit` results are collected and dispatched together as full lists in a single deterministic step, making multi-target logic (such as area-of-effect checks, aura ticks, or priority target sorting) cleaner and faster to process.
* **Pure Spatial Overlap Detection (Trigger-Only):** By design, this system handles **spatial overlap detection only**—it does not perform rigidbody impulse resolution, depenetration, or solid physical blocking. If an entity requires solid physical collision that prevents objects from passing through walls or floors, pair it with Unity's standard `Collider2D` / `Rigidbody2D` components.
* **Built-In 2D Primitive Shapes:** Ships ready to use with support for **Line**, **Box**, **Circle**, and **Capsule** spatial queries.

## Public API




### Events & Delegates

---
```csharp
public delegate void OnTriggerEnterDelegate(List<RaycastHit2D> obstacles, List<RaycastHit2D> validTargets);
public delegate void OnTriggerStayDelegate(List<RaycastHit2D> obstacles, List<RaycastHit2D> validTargets);
public delegate void OnTriggerExitDelegate(List<RaycastHit2D> obstacles, List<RaycastHit2D> validTargets);

public event OnTriggerEnterDelegate m_OnTriggerEnterEvent;
public event OnTriggerStayDelegate m_OnTriggerStayEvent;
public event OnTriggerExitDelegate m_OnTriggerExitEvent;
```
> **Events & Delegates.** Dispatched automatically during `FixedUpdate()` with batched `List<RaycastHit2D>` collections for all `obstacles` and `validTargets` that entered, remained inside, or exited the active collision shape during that physics tick.
>
> > [!NOTE]
> > Always consume overlap payloads through these three events—do not invoke the internal `OnTriggerEnter`, `OnTriggerStay`, or `OnTriggerExit` gateway methods manually.
---

### Lifecycle & Execution

---
```csharp
public void Init(IVirtualTransform virtualTransform);
```
> Initializes the collision controller and binds it to the provided `IVirtualTransform` origin. Call this **once** during startup (see the Minimal Setup Example below).
---
```csharp
public void FixedUpdate();
```
> Evaluates spatial overlap queries for the active collision shape and dispatches any `Enter`, `Stay`, and `Exit` event payloads. Invoke this inside your host `MonoBehaviour`'s `FixedUpdate()`.
---
```csharp
public void Exit();
```

> Clears active overlap tracking collections on the current shape and immediately flushes any currently tracked overlaps through `m_OnTriggerExitEvent`.

> [!IMPORTANT]
> **Deterministic Exit Guarantee:** Calling `Exit()`—or hot-swapping via `ChangeCollisionShape(...)`—synchronously dispatches `m_OnTriggerExitEvent` for every currently tracked obstacle and target before clearing state. This ensures active buffs, debuffs, or state locks tied to exit callbacks are never orphaned during pooling, deactivation, or shape transitions.

> [!WARNING]
> Always invoke `Exit()` before parking, pooling, or disabling the host `GameObject`. Skipping it leaves stale entries inside tracking collections, causing out-of-order `m_OnTriggerExitEvent` payloads on the next physics tick after reactivation.
---
```csharp
public void Destroy();
```
> Performs end-of-life cleanup by unsubscribing all listeners from `m_OnTriggerEnterEvent`, `m_OnTriggerStayEvent`, and `m_OnTriggerExitEvent` (`= null`) to prevent memory leaks.
---

### Shape & Filter Configuration

---
```csharp
public void ChangeCollisionShape(Base_SO_CollisionShape data);
```

> Switches to a new collision shape configuration at runtime (for example, swapping from a `Box` to a `Circle`). Internally calls `Exit()` on the outgoing shape—synchronously firing `m_OnTriggerExitEvent` for any active overlaps—before activating the new shape.

```csharp
public void OverrideFilter(int validTargetMask, int obstacleMask);
```
> Overrides the active runtime bitshifted layer masks for `validTargets` and `obstacles` without mutating the underlying `Base_SO_CollisionShape` asset.
---





## Minimal Setup Example

Attach this script to a `GameObject` implementing `IVirtualTransform` and assign any `Base_SO_CollisionShape` asset (`Line`, `Box`, `Circle`, or `Capsule`) in the Inspector. Each `OnEnter`, `OnStay`, and `OnExit` callback receives all active `obstacles` and `validTargets` batched together in a single payload per physics tick.

> [!TIP]
> To inspect all `Base_SO_CollisionShape` Inspector parameters and shape dimensions in detail, see the [Collision](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/Core/Collision.md#creating-a-collision-shape-asset) section of the Designer documentation.

---

```csharp
using System.Collections.Generic;
using PixelDot2D.Core.Extensions;
using PixelDot2D.Core.Interfaces;
using PixelDot2D.Core.Physics;
using UnityEngine;

public class DocumentationExample : MonoBehaviour, IVirtualTransform
{
    #region Fields
    [SerializeField] private Base_SO_CollisionShape _collisionShape = null;

    [Header("Hot-Swapping")]
    [SerializeField] private bool _changeShape = false;

    private CollisionManager _collision;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Awake()
    {
        _collision = new();

        _collision.Init(this);

        if (_collisionShape != null)
        {
            _collision.ChangeCollisionShape(_collisionShape);
        }

        _collision.m_OnTriggerEnterEvent -= OnEnter;
        _collision.m_OnTriggerEnterEvent += OnEnter;

        _collision.m_OnTriggerStayEvent -= OnStay;
        _collision.m_OnTriggerStayEvent += OnStay;

        _collision.m_OnTriggerExitEvent -= OnExit;
        _collision.m_OnTriggerExitEvent += OnExit;
    }
    //=========================================================================
    private void FixedUpdate()
    {
        HotSwapCollisionShape();

        _collision?.FixedUpdate();
    }
    //=========================================================================
    private void OnDisable()
    {
        _collision?.Exit();
    }
    //=========================================================================
    private void OnDestroy()
    {
        _collision?.Destroy();
    }
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    private void HotSwapCollisionShape()
    {
        if (!_changeShape)
        {
            return;
        }

        _changeShape = false;

        if (_collision == null || _collisionShape == null)
        {
            return;
        }

        _collision.ChangeCollisionShape(_collisionShape);
    }
    //=========================================================================
    private void OnExit(List<RaycastHit2D> obstacles, List<RaycastHit2D> validTargets)
    {
    }
    //=========================================================================
    private void OnStay(List<RaycastHit2D> obstacles, List<RaycastHit2D> validTargets)
    {
    }
    //=========================================================================
    private void OnEnter(List<RaycastHit2D> obstacles, List<RaycastHit2D> validTargets)
    {
    }
    //=========================================================================
    public float IVirtualTransform_GetRotation()
    {
        return transform.GetLocalRotation2D();
    }
    //=========================================================================
    public Vector2 IVirtualTransform_GetWorldPosition()
    {
        return transform.position;
    }
    #endregion
}
```

