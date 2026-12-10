# WeaponManager

`WeaponManager` is the high-level orchestration wrapper built on top of `WeaponizedModule`. While `WeaponizedModule` exposes granular, per-part control over a single weapon, `WeaponManager` is designed for **plug-and-play ergonomics and macro-level loadout management**.

It consolidates multiple active weapons, overlapping weapon stacks, and unified lifecycle ticks into a single entry point. During initialization, you simply supply an `IWeaponizable` owner and a standard Unity `Transform` firepoint—`WeaponManager` internally manages the `IVirtualTransform` adapter and underlying module lifecycles for you, eliminating boilerplate setup.

## Primary Use Cases

* **Multi-Weapon Loadouts & Stacking:** Equip, manage, and fire multiple weapons simultaneously (such as a primary gun paired with an automated shoulder turret or passive aura weapon).
* **Streamlined Entity Integration:** Rapidly wire combat into players, enemies, or bosses by passing a `Transform` firepoint rather than manually implementing and managing `IVirtualTransform` bindings.
* **Full-Blueprint Swapping:** Equip or replace complete weapon blueprints at runtime without managing individual module states.

## Choosing Between `WeaponManager` and `WeaponizedModule`

`WeaponManager` intentionally encapsulates its internal `WeaponizedModule` instances to optimize for whole-weapon loadout management and deliberately omits APIs for hot-swapping individual parts inside an active weapon.

| Use Case | Recommended Entry Point |
| :--- | :--- |
| Standard loadouts, multi-weapon stacking, swapping whole blueprints | **`WeaponManager`** |
| Rogue-lite part upgrades, procedural weapons, or hot-swapping single cogs (e.g., swapping bullets for a laser mid-run) | **`WeaponizedModule`** *(see [WeaponizedModule](WeaponizedModule.md))* |



---

> [!IMPORTANT]
> **Manual Cache Cleanup:** To keep hit detection and target validation fast at runtime, the combat system globally caches evaluated `IDamageable` targets and invalid-layer colliders across all weapon instances. If your game destroys scene objects (such as non-pooled destructibles) or performs level transitions, stale references will linger in memory until purged. Call `Base_State_WeaponizedModule_Execution.CleanCacheOfNulls()` (or `WeaponizedModule.CleanCacheOfNulls()`) **once** during scene transitions to clear destroyed references and reclaim memory across all combat systems.

---



## Core Public API

This section covers the primary top-level public API for `WeaponManager`. For the complete method surface and detailed architectural notes, inspect `WeaponManager.cs` and its inline XML documentation directly.





### Initialization & Loadout Management

---
```csharp
public void Init(IWeaponizable source, Transform firePoint, int preWarmSize = _MIN_PRE_WARM_SIZE);
```
> Initializes the manager with its owning `IWeaponizable` source and a Unity `Transform` firepoint (automatically handling `IVirtualTransform` resolution internally). Pre-warms the internal `WeaponizedModule` pool to `preWarmSize` to prevent runtime allocations when equipping weapons.

---
```csharp
public void CreateWeapons(SO_MultiWeaponizedModule_BluePrint weapons); // (2 Overloads)
public void CreateWeapons(params SO_WeaponizedModule_BluePrint[] weapons);
```
> Fully disarms all currently active weapons and replaces the loadout with the provided blueprint(s). Internally, `WeaponManager` maintains a reusable pool with a high-water mark—shrinking a loadout simply moves the active count cursor without destroying existing `WeaponizedModule` instances, expanding the pool only when a new loadout exceeds its previous peak size.

---
```csharp
public void AddWeapons(SO_MultiWeaponizedModule_BluePrint weapons); // (2 Overloads)
public void AddWeapons(params SO_WeaponizedModule_BluePrint[] weapons);
```
> Stacks additional weapon blueprint(s) onto the **existing** active loadout without replacing it (such as adding an extra laser attachment to an already-equipped gun). Cancels active weapon tasks before appending the new blueprints to the active pool.

---











### Simulation & Execution

---
```csharp
public bool FixedUpdate(float deltaTime, bool shouldTryExecute, float timeScale = 1.0f);
```
> Advances the temporal progression for all active weapons in the loadout. Even when `shouldTryExecute` is `false`, internal weapon systems (such as cooldown gates and aiming) continue updating normally.

---
```csharp
public bool TryExecute();
```
> Manually requests an execution attempt across all active weapons in the loadout. Decoupled from `FixedUpdate` so external drivers can trigger firing intent on command.

---

---
```csharp
public bool ExecuteFirst();
```
> Iterates sequentially through all active weapons in the loadout and fires the first one whose gate permits execution. Returns `true` as soon as a weapon executes; otherwise returns `false`. Useful for priority-ordered attack chains where earlier slots act as primary attacks and later slots act as fallbacks while on cooldown.
>
> > [!TIP]
> > **Sequential Combo / Round-Robin Pattern:** If your weapons use single-shot payloads (such as projectiles or hitscans) that complete in one frame and you omit `FixedUpdate` cooldown ticks, you can step through every weapon in order like a combo chain: call `ExecuteFirst()`, and if it returns `false` (all gates exhausted), call `ResetWeaponGates()` followed by `ExecuteFirst()` to loop back to the first weapon.

---

```csharp
public bool ExecuteRandom();
```
> Attempts to fire a random weapon from the active loadout. If the chosen weapon fails to execute (such as being on cooldown), its index is shuffled out of the active candidate pool via an in-place Fisher-Yates swap so every remaining weapon is tried at most once with zero GC allocations. Returns `true` if any weapon executes; otherwise returns `false`.
>
> > [!TIP]
> > **Shuffle-Bag Pattern (Random Without Replacement):** Just like `ExecuteFirst()`, omitting `FixedUpdate` cooldown ticks on single-shot weapons turns `ExecuteRandom()` into a zero-allocation shuffle bag. Each call fires a random unspent weapon until every weapon in the loadout has fired once (`false`), at which point you can call `ResetWeaponGates()` followed by `ExecuteRandom()` to start a fresh cycle.

---
















### Lifecycle & State Control

---
```csharp
public void Disarm();
```
> Disarms every active weapon in the loadout and resets the active weapon count to `0` while keeping the pre-warmed internal module pool intact for future `CreateWeapons` calls.

---
```csharp
public void CancelAllWeaponTasks();
```
> Performs a soft reset across all active weapons by invoking `CancelAllCurrentTasks()` on each module, halting active sequences (such as multi-fire bursts) and resetting internal timers without disarming the loadout.

---
```csharp
public void ResetWeaponGates();
```
> Invokes `ResetGate()` across every active weapon in the loadout (such as clearing cooldowns or refilling ammunition).

---
```csharp
public void Destroy();
```
> Performs final lifecycle cleanup when the owning source object is destroyed, calling `Destroy()` on all pooled `WeaponizedModule` instances and clearing internal references.

---





### Diagnostics & UI Metrics

---
```csharp
public string GetGateContextShortDescription(int index); // (2 Overloads)
public void GetGateContextShortDescription(List<string> results);
```
> Retrieves concise string snapshots of active execution gate metrics (such as remaining ammo or cooldown) either for a specific weapon `index` (clamped safely to the active weapon count) or across all active weapons into a pre-allocated `List<string>` (zero-allocation).

---
```csharp
public string GetGateContextLongDescription(int index); // (2 Overloads)
public void GetGateContextLongDescription(List<string> results);
```
> Retrieves detailed, labeled string snapshots of active execution gate metrics either for a specific weapon `index` (clamped safely to the active weapon count) or across all active weapons into a pre-allocated `List<string>` (zero-allocation).
>
> > [!NOTE]
> > Because `WeaponManager` can stack anywhere from `0` to `N` weapons simultaneously, reading individual gate strings by index is best suited for dynamic HUDs that inspect specific sub-weapons (such as tracking ammo on slot `0` and an auxiliary cooldown on slot `1`). If your stacked loadout represents a single cohesive weapon to the player, authoring custom UI descriptions directly in your game layer is often cleaner and entirely supported.

---





## Minimal Setup & Loadout Testing Example

The example below includes all required `using` directives and works out of the box when copied and pasted into a new C# script. It provides a minimal setup for testing new weapon loadouts without writing extra code—allowing you to swap or stack any `SO_MultiWeaponizedModule_BluePrint` in Play Mode and tweak offsets, fire rates, or module values live in the Inspector.

> [!IMPORTANT]
> Ensure the required **Combat Managers** are present in your scene before running this script (`PixelDot2D -> Combat -> Prefabs -> Combat Managers`).

```csharp
using PixelDot2D.Combat;
using PixelDot2D.Combat.Interfaces;
using PixelDot2D.Combat.Weapons;
using PixelDot2D.Combat.Weapons.Modules;
using PixelDot2D.Core.Enums;
using UnityEngine;

public class DocumentationExample : MonoBehaviour, IWeaponizable
{
    #region Fields
    [SerializeField] private SO_MultiWeaponizedModule_BluePrint _blueprint = null;
    [SerializeField] private bool _shouldFire = false;
    [SerializeField] private GameObject _optionalTarget = null;
    [SerializeField] private Enum_SideScrollerFacingDirection _sideScrollerFacingDirection = Enum_SideScrollerFacingDirection.Right;

    [Header("Hot-Swapping")]
    [SerializeField] private bool _updateWeapon = false;
    [SerializeField] private bool _addOnToWeapon = false;

    private WeaponManager _manager;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Awake()
    {
        _manager = new();
        _manager.Init(this, transform);

        if (_blueprint != null)
        {
            _manager.CreateWeapons(_blueprint);
        }
    }
    //=========================================================================
    private void FixedUpdate()
    {
        _manager.FixedUpdate(Time.deltaTime, _shouldFire);

        StackWeapons();
        ReCreateWeapons();
    }
    //=========================================================================
    private void OnDestroy()
    {
        _manager?.Destroy();
    }
    #endregion

    #region Non-MonoBehaviour
    //=========================================================================
    private void ReCreateWeapons()
    {
        if (!_updateWeapon)
        {
            return;
        }

        _updateWeapon = false;

        if (_blueprint == null)
        {
            return;
        }

        _manager.CreateWeapons(_blueprint);
    }
    //=========================================================================
    private void StackWeapons()
    {
        if (!_addOnToWeapon)
        {
            return;
        }

        _addOnToWeapon = false;

        if (_blueprint == null)
        {
            return;
        }

        _manager.AddWeapons(_blueprint);
    }
    //=========================================================================
    public Enum_SideScrollerFacingDirection IWeaponizable_GetFacingDirection()
    {
        return _sideScrollerFacingDirection;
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
