# Projectile (`IProjectileHook`)

`PooledObject_Projectile` drives multi-step projectile sequences, recursive weapon triggers, and combat-tailored collision detection. Rather than requiring you to modify framework source files inside the Combat assembly definition, `IProjectileHook` provides an external extension bridge so custom hit reactions, obstacle side effects, and homing target resolution live safely inside your own `.asmdef`.

---


> [!IMPORTANT]
> **Side-Effects Only (Damage & Pooling Are Already Handled):** `IProjectileHook` is purely an event bridge for custom side effects—such as spawning blood particles when entering a valid target, emitting wall sparks on an obstacle hit, or supplying custom homing coordinates. Core hit detection, damage routing to `IDamageable`, pierce counting, and pool cleanup are all executed internally by `PooledObject_Projectile`, so you never need to re-implement or manually resolve damage inside these hooks.


## Core Architecture

* **Combat-Tailored Collision Pass:** Unlike `Core.Physics.CollisionManager`, which dispatches an entire collision payload at once, `PooledObject_Projectile` evaluates valid `IDamageable` targets before environmental obstacles and terminates early once the projectile's pierce limit is reached—dispatching valid hits one by one so grazing shots are not prematurely eaten by walls.
* **Child Prefab Bridge (`IProjectileHook`):** Attach a `MonoBehaviour` implementing `IProjectileHook` to a child `GameObject` on a projectile prefab (or prefab variant) and assign it to the projectile's hook slot in the Inspector. `PooledObject_Projectile` resolves `TryGetComponent<IProjectileHook>()` once during `Awake()`, incurring zero per-frame lookup overhead.
* **Automatic Unity Pool Lifecycle:** Because your hook lives on a child `MonoBehaviour` of a pooled projectile, standard Unity `OnEnable()` and `OnDisable()` callbacks fire automatically whenever the projectile activates from or returns to the pool—ideal for resetting per-shot state (such as tracked targets or hit counters).
* **Seamless Homing Target Fallback:** When `RB2DMovementManager` requests target coordinates during a homing movement step, `PooledObject_Projectile` queries `IProjectileHook_GetTargetCoordinates()` first. Returning `(false, Vector2.zero)` automatically falls back to the firing owner's (`m_Source`) default `IWeaponizable_GetTargetCoordinates()` implementation.
* **Upgrade-Safe `.asmdef` Isolation:** All custom gameplay logic resides in your project's `.asmdef`. If a framework update ever resets a base projectile prefab reference, you only need to re-attach your child object without resolving source merge conflicts.

> [!TIP]
> See the [Projectiles Designer Documentation](../../Designer/Combat/Projectiles.md) for configuring projectile blueprints, `Projectile_Sequence` steps, and multi-shot formations in the editor.

---

## `IProjectileHook` Contract

### Lifecycle & Setup

---
```csharp
public void IProjectileHook_OnFirstTimeSetUp(PooledObject_Projectile projectile);
```
> Invoked once when the pooled `PooledObject_Projectile` is instantiated in `Awake()`. Cache the `projectile` reference here to inspect runtime fields on later spawns (such as `projectile.m_Source` and `IWeaponizable.IWeaponizable_GetValidTargetLayers`).
>
> > [!WARNING]
> > Do **not** read live firing state inside `IProjectileHook_OnFirstTimeSetUp`, as the projectile has not been fired yet. Use Unity's `OnEnable()` on your child `MonoBehaviour` to read `projectile.m_Source` per spawn.

---

### Collision & Obstacle Callbacks

---
```csharp
public void IProjectileHook_OnTriggerEnterValidTarget(RaycastHit2D validTarget, IDamageable damageable);
```
> Invoked when the projectile initially contacts a valid `IDamageable` target within its allowed pierce budget.

---
```csharp
public void IProjectileHook_OnTriggerStayValidTarget(RaycastHit2D validTarget, IDamageable stayingTarget);
```
> Invoked on subsequent physics steps while the projectile remains overlapping a valid `IDamageable` target.

---
```csharp
public void IProjectileHook_OnTriggerExitValidTarget(IDamageable stayingTarget);
```
> Invoked when the projectile exits overlap with a previously tracked `IDamageable` target.

---
```csharp
public void IProjectileHook_OnObstacleObjectHitOnly();
```
> Invoked when the projectile strikes an environmental obstacle without hitting a prioritized `IDamageable` target.

---

### Custom Target Resolution

---
```csharp
public (bool isValidCoordinates, Vector2 coordinates) IProjectileHook_GetTargetCoordinates();
```
> Queries custom target coordinates when the projectile executes a homing movement step. Return `(true, targetWorldPos)` to steer toward a custom target, or `(false, Vector2.zero)` to fall back to the firing weapon owner's default target coordinates.

---

## Minimal Setup

Create a `MonoBehaviour` implementing `IProjectileHook` inside your project's `.asmdef`, attach it to a child `GameObject` on your projectile prefab (or prefab variant), and assign that child `GameObject` to the projectile's hook field in the Inspector.

```csharp
using PixelDot2D.Combat.Interfaces;
using PixelDot2D.Combat.Projectiles;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Extensions;
using UnityEngine;

public class CustomProjectileHook : MonoBehaviour, IProjectileHook
{
    #region Fields
    private PooledObject_Projectile _projectile;
    private bool _canTargetEnemies;

    private const int _ENEMIES_MASK = (1 << (int)Enum_EditorLayers.Enemy);
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void OnEnable()
    {
        if (_projectile != null && _projectile.m_Source != null)
        {
            _canTargetEnemies = _projectile.m_Source.IWeaponizable_GetValidTargetLayers().HasBitShiftMatch(_ENEMIES_MASK);
        }
    }
    //=========================================================================
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public void IProjectileHook_OnFirstTimeSetUp(PooledObject_Projectile projectile)
    {
        _projectile = projectile;
    }
    //=========================================================================
    public void IProjectileHook_OnTriggerEnterValidTarget(RaycastHit2D validTarget, IDamageable damageable)
    {
    }
    //=========================================================================
    public void IProjectileHook_OnTriggerStayValidTarget(RaycastHit2D validTarget, IDamageable stayingTarget)
    {
    }
    //=========================================================================
    public void IProjectileHook_OnTriggerExitValidTarget(IDamageable stayingTarget)
    {
    }
    //=========================================================================
    public void IProjectileHook_OnObstacleObjectHitOnly()
    {
    }
    //=========================================================================
    public (bool isValidCoordinates, Vector2 coordinates) IProjectileHook_GetTargetCoordinates()
    {
        if (_canTargetEnemies)
        {
        }
        else
        {
        }

        return (false, Vector2.zero);
    }
    //=========================================================================
    #endregion
}

```

