# WeaponizedModule

`WeaponizedModule` is the lowest-level runtime orchestrator in the **PixelDot2D Combat** sub-library. It drives the underlying execution pipeline for a single weapon instance—coordinating gates, aiming, virtual transforms, and execution payloads directly.

Unlike [`WeaponManager`](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Combat/WeaponManager.md) (which abstracts multi-weapon stacking and lifecycle boilerplate), `WeaponizedModule` shifts wiring and lifecycle management onto your custom code in exchange for granular, per-part runtime control.

## Primary Use Cases

* **Runtime Part Swapping:** Initialize a baseline weapon from a designer-authored blueprint, then dynamically swap individual modules (e.g., changing the aiming logic, gate condition, or execution payload) on the fly via `UpdateWeapon(...)`.
* **Procedural & Randomized Weapons:** Feed a generic baseline weapon template into the module at runtime and override specific parts programmatically to construct randomized or modularly generated weapons.
* **Custom Combat Pipelines:** Embed low-level weapon execution directly inside bespoke controllers, turrets, or custom state machines without adopting `WeaponManager`.

## Baseline Initialization Requirement

A weapon **must have an established baseline** before individual parts can be modified at runtime:

1. **Initialize Baseline:** Supply a valid weapon blueprint (created via the Designer workflow or a generic base template) to establish the module's active configuration.
2. **Tweak Parts:** Once initialized, call `UpdateWeapon(...)` to hot-swap or reconfigure specific modular components without rebuilding the entire weapon from scratch.

> [!IMPORTANT]
> Because `WeaponizedModule` operates at the lowest level of the combat stack, you are responsible for wiring its owner context, update ticks, and cleanup lifecycle manually. If you need multi-weapon stacking or plug-and-play management out of the box, use `WeaponManager` instead.

## Core Public API

This section covers the primary top-level public API for `WeaponizedModule`. For the complete method surface, edge-case hooks, and detailed architectural notes, inspect `WeaponizedModule.cs` and its inline XML documentation directly.



### Simulation & Execution

---
```csharp
public bool FixedUpdate(float deltaTime, bool shouldTryExecute, float timeScale = 1.0f);
```
> Advances the temporal progression for all active cogs (cooldowns, aiming transforms, and timers). Because it accepts an explicit `deltaTime` and `timeScale` rather than relying on global engine time, it supports localized time-dilation effects such as haste, slow-mo debuffs, or temporal stasis. Optionally processes execution intent when `shouldTryExecute` is `true`.

---
```csharp
public bool TryExecute();
```
> Manually requests a weapon execution attempt if the weapon is fully built, not currently executing, and cleared by the active execution gate. Decoupled from `FixedUpdate` so external drivers (such as a character state machine) can poll triggers on command without duplicating background simulation ticks.

---










### Lifecycle & State Control

---
```csharp
public void Disarm();
```
> Deconstructs the active weapon logic and places the module into a safe parked state. Cancels active tasks, runs `Exit()` across all cogs, and nullifies all active blueprints—halting `FixedUpdate` processing until a new baseline blueprint is supplied. Use this for disarming effects, entity death, or non-combat states without destroying the `WeaponizedModule` instance.

---

```csharp
public void CancelExecution();
```
> Cancels all active tasks strictly on the current execution cog (e.g., interrupting a multi-burst firing sequence) without resetting aiming, gates, or virtual transforms.

---
```csharp
public void CancelAllCurrentTasks();
```
> Performs a soft reset across every active cog by invoking `CancelAllCurrentTasks()` on Aiming, Execution, Execution Gate, and Virtual Transform. Depending on how each cog is wired, this halts active sequences (such as multi-fire bursts) and resets internal timers while keeping the weapon equipped and armed.

---
```csharp
public void ResetGate();
```
> Resets the state of the active execution gate cog (for example, clearing a cooldown timer or refilling ammunition capacity, depending on the gate implementation). Early-exits safely if the weapon is incomplete or parked.

---

---
```csharp
public void Destroy();
```
> Performs final lifecycle cleanup when the owning source object is destroyed, releasing all hard references and event delegates to prevent memory leaks.

---
```csharp
public static void CleanCacheOfNulls();
```
> Purges destroyed or stale entity references ("fake nulls") and resets historical miss-tracking lookups across the global static execution cache (equivalent to calling `Base_State_WeaponizedModule_Execution.CleanCacheOfNulls()`).
>
> > [!TIP]
> > If you do not use object pooling—or if your level contains one-shot destructibles (such as crates, vases, or temporary barriers) that get permanently destroyed—invoke `CleanCacheOfNulls()` during scene transitions to reclaim their rooted C# metadata.

---









### Diagnostics & UI Metrics

---
```csharp
public string GetGateContextShortDescription();
```
> Returns a concise string snapshot of the active execution gate's metrics (such as remaining ammo or cooldown), or an empty string if the weapon is parked or incomplete.

---
```csharp
public string GetGateContextLongDescription();
```
> Returns a detailed string snapshot of the active execution gate's metrics, or an empty string if the weapon is parked or incomplete.

---













### Initialization & Weapon Configuration

---
```csharp
public void Init(IWeaponizable source, IVirtualTransform virtualTransform);
```
> Initializes the module with its owning `IWeaponizable` source and `IVirtualTransform` anchor.
>
> > [!IMPORTANT]
> > Call `Init` strictly **once** per `WeaponizedModule` instance. Invoking it multiple times logs an error.

---
```csharp
public void UpdateWeapon(SO_WeaponizedModule_BluePrint bluePrint); // (5 Overloads)
public void UpdateWeapon(Base_SO_WeaponizedModule_VirtualTransform newVirtualTransform);
public void UpdateWeapon(Base_SO_WeaponizedModule_Aiming newAim);
public void UpdateWeapon(Base_SO_WeaponizedModule_ExecutionGate newGate);
public void UpdateWeapon(Base_SO_WeaponizedModule_Execution newExecution);
```
> Establishes or modifies the active weapon configuration.
> * **`SO_WeaponizedModule_BluePrint`:** Serves as the mandatory initialization anchor. You must call this overload first to guarantee the weapon is **fully built** with a valid, deterministic baseline (and again if re-arming after `Disarm()`), preventing incomplete configurations caused by forgetting to assign a required cog.
> * **Part-Specific Overloads:** Hot-swaps an individual cog (`VirtualTransform`, `Aiming`, `ExecutionGate`, or `Execution`) at runtime while preserving all other active parts.
>
> > [!WARNING]
> > Calling any single-part overload before anchoring a baseline via `UpdateWeapon(SO_WeaponizedModule_BluePrint)` (or after `Disarm()`) fails internal null checks and logs an error.

---



## Minimal Setup & Runtime Hot-Swapping Example

The example below includes all required `using` directives and works out of the box when copied and pasted into a new C# script. It is designed to be lightweight and easy to use—ideal for quickly testing and prototyping individual weapon parts in isolation. Attach it to a `GameObject`, assign a baseline `SO_WeaponizedModule_BluePrint` in the Inspector, and toggle the hot-swap booleans during Play Mode to swap individual cogs at runtime.

> [!IMPORTANT]
> Ensure the required **Combat Managers** are present in your scene before running this script (`PixelDot2D -> Combat -> Prefabs -> Combat Managers`).


```csharp
using PixelDot2D.Combat;
using PixelDot2D.Combat.Interfaces;
using PixelDot2D.Combat.Weapons.Aiming;
using PixelDot2D.Combat.Weapons.Execution;
using PixelDot2D.Combat.Weapons.ExecutionGate;
using PixelDot2D.Combat.Weapons.Modules;
using PixelDot2D.Combat.Weapons.VirtualTransform;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Extensions;
using PixelDot2D.Core.Interfaces;
using UnityEngine;

public class DocumentationExample : MonoBehaviour, IVirtualTransform, IWeaponizable
{
    #region Fields
    [Header("Cannot be null, starting baseline.")]
    [SerializeField] private SO_WeaponizedModule_BluePrint _blueprint = null;
    [SerializeField] private bool _shouldFire = false;
    [SerializeField] private GameObject _optionalTarget = null;
    [SerializeField] private Enum_SideScrollerFacingDirection _facingDirection = Enum_SideScrollerFacingDirection.Right;

    [Header("Hot-Swapping")]
    [SerializeField] private bool _swapVirtualTransform = false;
    [SerializeField] private Base_SO_WeaponizedModule_VirtualTransform _weaponizedModuleVirtualTransform = null;
    [SerializeField] private bool _swapAiming = false;
    [SerializeField] private Base_SO_WeaponizedModule_Aiming _weaponizedModuleAiming = null;
    [SerializeField] private bool _swapGate = false;
    [SerializeField] private Base_SO_WeaponizedModule_ExecutionGate _weaponizedModuleExecutionGate = null;
    [SerializeField] private bool _swapExecution = false;
    [SerializeField] private Base_SO_WeaponizedModule_Execution _weaponizedModuleExecution = null;

    private WeaponizedModule _weaponizedModule;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Awake()
    {
        _weaponizedModule = new();
        _weaponizedModule.Init(this, this);
        _weaponizedModule.UpdateWeapon(_blueprint);
    }
    //=========================================================================
    private void FixedUpdate()
    {
        _weaponizedModule.FixedUpdate(Time.deltaTime, _shouldFire);

        SwapVT();
        SwapAim();
        SwapGate();
        SwapExecution();
    }
    //=========================================================================
    private void OnDestroy()
    {
        _weaponizedModule?.Destroy();
    }
    #endregion

    #region Non-MonoBehaviour
    //=========================================================================
    private void SwapAim()
    {
        if (!_swapAiming)
        {
            return;
        }

        _swapAiming = false;

        if (_weaponizedModuleAiming == null)
        {
            return;
        }

        _weaponizedModule.UpdateWeapon(_weaponizedModuleAiming);
    }
    //=========================================================================
    private void SwapVT()
    {
        if (!_swapVirtualTransform)
        {
            return;
        }

        _swapVirtualTransform = false;

        if (_weaponizedModuleVirtualTransform == null)
        {
            return;
        }

        _weaponizedModule.UpdateWeapon(_weaponizedModuleVirtualTransform);
    }
    //=========================================================================
    private void SwapGate()
    {
        if (!_swapGate)
        {
            return;
        }

        _swapGate = false;

        if (_weaponizedModuleExecutionGate == null)
        {
            return;
        }

        _weaponizedModule.UpdateWeapon(_weaponizedModuleExecutionGate);
    }
    //=========================================================================
    private void SwapExecution()
    {
        if (!_swapExecution)
        {
            return;
        }

        _swapExecution = false;

        if (_weaponizedModuleExecution == null)
        {
            return;
        }

        _weaponizedModule.UpdateWeapon(_weaponizedModuleExecution);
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
    //=========================================================================
    public Enum_SideScrollerFacingDirection IWeaponizable_GetFacingDirection()
    {
        return _facingDirection;
    }
    //=========================================================================
    public DamageData IWeaponizable_GetDamage(DamageData damageData)
    {
        return damageData;
    }
    //=========================================================================
    public void IWeaponizable_OnSuccessfulDamageDone(DamageReport damageReport)
    {
    }
    //=========================================================================
    public int IWeaponizable_GetObstacleLayers()
    {
        return 0;
    }
    //=========================================================================
    public int IWeaponizable_GetValidTargetLayers()
    {
        return 0;
    }
    //=========================================================================
    public (bool isValidCoordinates, Vector2 coordinates) IWeaponizable_GetTargetCoordinates()
    {
        if (_optionalTarget == null)
        {
            return (false, Vector2.zero);
        }

        return (true, _optionalTarget.transform.position);
    }
    #endregion
}
```



