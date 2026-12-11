# Line of Sight

`Base_State_LineOfSight` is the non-generic runtime abstraction for executing high-frequency, inversion-driven Unity `Physics2D` line-of-sight queries configured via `Base_SO_LineOfSight` assets.

Instead of firing a raycast or linecast from Point A to Point B and parsing hits to verify whether the target was struck, PixelDot2D performs the **inverse check**: it casts a line segment from **Point A -> Point B** strictly against environmental obstacle layers and returns `true` only when **zero** obstacles block the path.

---

## Core Architecture

* **Inverted Obstacle Detection:** Queries only static/environmental obstacle layers rather than character or target layers. Because environmental blockers rarely change across entity types, a single `Base_SO_LineOfSight` asset can be shared across players, enemies, and NPCs without maintaining per-faction ignore masks.
* **Single-Hit Short-Circuit & Zero Allocation:** Allocates a fixed `RaycastHit2D[1]` results buffer once at initialization. The `Physics2D` sweep terminates immediately on the first obstacle contact (`hitCount == 1`), eliminating depth sorting and runtime Garbage Collection (GC) pressure.
* **Non-Generic Polymorphism:** Host controllers serialize `Base_SO_LineOfSight` and operate through `Base_State_LineOfSight`, keeping gameplay code decoupled from underlying cast geometry.
* **Complete Line Foundation:** Ships out of the box with a standard linecast implementation (`Data_LineOfSight_Line` / `SO_LineOfSight_Line` / `State_LineOfSight_Line`), as volume-based sweeps (boxes, capsules) introduce edge-case grazing behaviors that break strict binary visibility rules.

> [!CAUTION]
> Because visibility is inverted (`0` obstacle hits = clear line of sight), passing an arbitrary positional or angular offset to target overloads shifts **Point B** away from the actual target. For example, offsetting Point B 90 degrees upward into open air will detect zero obstacles and return a **false positive** (`true`), even if the real target is standing behind a wall. Only apply intentional target-point adjustments (such as aiming at a character's center mass or eye height).

> [!TIP]
> If you would like to dive deeper into the internals or see how custom shape sweeps override `UpdateHitCount`, inspect `Base_State_LineOfSight.cs` directly for its comprehensive XML documentation.





## Public API

### Visibility Checks

---
```csharp
public bool HasLineOfSight(IVirtualTransform target); // (12 Overloads)
public bool HasLineOfSight(Transform target);
public bool HasLineOfSight(GameObject target);
public bool HasLineOfSight(Vector2 target);
public bool HasLineOfSight(IVirtualTransform target, Vector2 targetOffset);
public bool HasLineOfSight(Transform target, Vector2 targetOffset);
public bool HasLineOfSight(GameObject target, Vector2 targetOffset);
public bool HasLineOfSight(Vector2 target, Vector2 targetOffset);
public bool HasLineOfSight(IVirtualTransform target, Vector2 targetOffset, Vector2 virtualTransformOffset);
public bool HasLineOfSight(Transform target, Vector2 targetOffset, Vector2 virtualTransformOffset);
public bool HasLineOfSight(GameObject target, Vector2 targetOffset, Vector2 virtualTransformOffset);
public bool HasLineOfSight(Vector2 target, Vector2 targetPosOffset, Vector2 baseVirtualTransformOffset);
```
> Evaluates whether an unobstructed path exists from the sensor's origin to the specified target (`IVirtualTransform`, `Transform`, `GameObject`, or world `Vector2`). First checks that the target falls within the configured maximum distance threshold using squared-distance math, then casts against environmental obstacle layers and returns `true` only if `m_HitCount == 0`.
>
> > [!NOTE]
> > Overloads without explicit `targetOffset` or `virtualTransformOffset` parameters automatically fall back to `m_PositionalOffsetForTarget` and `m_PositionalOffsetForOrigin` defined in `Base_Data_LineOfSight`.

---

### Runtime Filter Overrides

---
```csharp
public void OverrideFilter(int newFilter);
```
> Replaces the active runtime `ContactFilter2D` layer mask with `newFilter` without mutating the underlying `Base_SO_LineOfSight` asset.

---










## Minimal Setup

Assign a `Base_SO_LineOfSight` asset and a target reference in the Inspector, implement `IVirtualTransform` on the host component, and initialize the runtime checker via `CreateRunTimeInstance(this)`.

```csharp
using PixelDot2D.Core.Extensions;
using PixelDot2D.Core.Interfaces;
using PixelDot2D.Core.Physics;
using UnityEngine;

public class DocumentationExample : MonoBehaviour, IVirtualTransform
{
    #region Fields
    [SerializeField] private Base_SO_LineOfSight _sightConfig = null;
    [SerializeField] private GameObject _target = null;
    [SerializeField] private bool _canSeeTarget = false;

    private Base_State_LineOfSight _sightChecker;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Awake()
    {
        _sightChecker = _sightConfig.CreateRunTimeInstance(this);
    }
    //=========================================================================
    private void FixedUpdate()
    {
        _canSeeTarget = _sightChecker.HasLineOfSight(_target);

        if (_canSeeTarget)
        {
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
```

> [!TIP]
> See the [Line of Sight Designer Documentation](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/Core/LineOfSight.md) for instructions on creating and configuring a Line of Sight asset in the editor.
