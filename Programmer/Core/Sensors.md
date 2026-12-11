# Sensors

`Base_State_Sensor` is the non-generic runtime abstraction for executing high-frequency Unity `Physics2D` spatial queries driven by external `Base_SO_Sensor` configurations.

Sensors act as a binary **Yes / No** check rather than evaluating every possible interaction or running line-of-sight traces—they simply test whether the configured shape collides with at least one target on a bit-shifted `LayerMask` (ideal for ground checks, wall/ceiling detection, and interface queries).

---

## Core Architecture

* **Decoupled Physics Queries:** Separates spatial shape math and layer masks into ScriptableObject assets (`Base_SO_Sensor`), keeping active gameplay controllers free of hardcoded physics parameters.
* **Non-Generic Polymorphism:** Host scripts serialize `Base_SO_Sensor` and interact strictly through `Base_State_Sensor`. You can swap collision geometries (such as Box to Capsule) in the Inspector without changing host code or downcasting.
* **Zero-Allocation Execution:** Allocates its internal hit results buffer once during initialization, making frame-by-frame polling inside `FixedUpdate` completely GC-free.
* **Sub-Layer Filtering:** While the backing `Base_SO_Sensor` defines the broad baseline layer mask (e.g., all ground layers), typed query overloads let you narrow checks to specific sub-layers (such as isolating `IMovingPlatform` from static terrain) without instantiating duplicate sensors.
* **Complete Primitive Coverage:** Ships ready out of the box with support for Line, Box, Circle, and Capsule geometries—covering standard spatial query needs without requiring custom extensions.

> [!TIP]
> If you would like to dive deeper into the internals or explore extending the `Base_SO_Sensor` / `Base_Data_Sensor` / `Base_State_Sensor` triad, inspect `Base_State_Sensor.cs` directly for its comprehensive XML documentation.





## Public API

### Lifecycle & Initialization

---
```csharp
public void Clear();
```
> Resets the internal cached hit count to `0`, causing subsequent calls to `TryGetColliderFromOldResult()` and `TryGetRayCastHitFromOldResult()` to return `null` and `default` until a fresh cast is executed.

---

### Collision & Spatial Queries

> [!NOTE]
> Ensure **Queries Start In Colliders** is enabled under **Edit -> Project Settings -> Physics 2D** so rays or shapes originating inside a collider still register valid hits.

---
```csharp
public abstract bool HasCollision();
```
> Executes a fresh spatial check against the sensor's configured `LayerMask` filter and returns `true` if at least one valid collider is detected.

---
```csharp
public abstract Collider2D TryGetCollider();
```
> Executes a fresh physics cast using the default filter and returns the primary `Collider2D` detected (or `null` if none). When overlapping multiple valid colliders, any match within the filtered scope is valid and the first result is returned.

---
```csharp
public virtual Collider2D TryGetColliderFromOldResult();
```
> Zero-cast cached alternative to `TryGetCollider()` that reads the `Collider2D` directly from the previous physics check (`HasCollision()` or `TryGetRayCastHit()`). Returns `null` if the previous cast missed or has not run yet.

---
```csharp
public abstract RaycastHit2D TryGetRayCastHit();
```
> Executes a fresh physics cast using the default filter and returns the primary `RaycastHit2D` detected (or `default` if none). When overlapping multiple valid colliders, any match within the filtered scope is valid and the first result is returned.

---
```csharp
public virtual RaycastHit2D TryGetRayCastHitFromOldResult();
```
> Zero-cast cached alternative to `TryGetRayCastHit()` that reads the `RaycastHit2D` directly from the previous physics check (`HasCollision()` or `TryGetRayCastHit()`). Returns `default` if the previous cast missed or has not run yet.

---

### Typed Component & Interface Queries

---
```csharp
public T TryGetType<T>(params Enum_EditorLayers[] layers) where T : class; // (2 Overloads)
public abstract T TryGetType<T>(int layerMask) where T : class;
```
> Repurposes an existing sensor (such as a ground or wall check) to query for a specific component or interface contract `T` (e.g., `IDoor`, `IPushable`, `IMovingPlatform`) across an explicit `Enum_EditorLayers` array or bit-shifted `layerMask`. Returns `null` if no matching target is intercepted.

---




## Minimal Setup

Assign any built-in `Base_SO_Sensor` asset (Line, Box, Circle, or Capsule) in the Inspector, implement `IVirtualTransform` on the host component, and initialize the runtime sensor via `CreateRuntimeInstance(this)`. See the [Sensors Designer Documentation](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/Core/Sensor.md) for instructions on creating sensor assets and configuring their Inspector variables.

```csharp
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Extensions;
using PixelDot2D.Core.Interfaces;
using PixelDot2D.Core.Physics;
using UnityEngine;

public class DocumentationExample : MonoBehaviour, IVirtualTransform
{
    #region Fields
    [SerializeField] private Base_SO_Sensor _groundSensorShape = null;
    [SerializeField] private bool _isGrounded = false;

    private Base_State_Sensor _groundSensor;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Awake()
    {
        _groundSensor = _groundSensorShape.CreateRuntimeInstance(this);
    }
    //=========================================================================
    private void FixedUpdate()
    {
        _isGrounded = _groundSensor.HasCollision();

        if (_isGrounded)
        {
            IMovingPlatform platform = _groundSensor.TryGetType<IMovingPlatform>(Enum_EditorLayers.MovingPlatform);

            if (platform != null)
            {
                Vector2 platformVelocity = platform.GetVelocity();
            }
        }
    }
    //=========================================================================
    #endregion

    #region nonMonoBehaviour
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

public interface IMovingPlatform
{
    public Vector2 GetVelocity();
}

```

