# Modular Character Controller

## Overview

`ModularCharacterController` is a lightweight runtime C# class designed to do one thing well: **deterministic lifecycle orchestration and runtime character assembly/teardown**.

It follows the **Open/Closed Principle**—open to extension, closed to modification. Rather than hardcoding game-specific mechanics inside the controller and duplicating that logic across every stat or character type, external modules and **Passives** inject gameplay rules directly through the controller's broker pipeline.

For example, instead of writing hardcoded armor or elemental resistance formulas into your character code, a passive like [Stat Step Damage Scaling](../../Designer/ModularCharacter/PassiveExecutions.md#stat-step-damage-scaling) dynamically injects stepped mitigation or vulnerability for *any* stat and configuration at runtime. Because all behavioral rules live outside the controller, `ModularCharacterController` stays lean—allowing you to safely tear down a character's active state and rebuild it from a basic NPC into a multi-phase boss within the next frame.

---

## Core Public API

> [!NOTE]
> `ModularCharacterController` exposes 50+ public methods so internal subsystems and passives can query and mutate state without tight coupling. The methods below cover standard gameplay usage. To extend passives, states, or mechanics, inspect the `ModularCharacterController` source directly—its internal methods include deep XML documentation with `<see cref="..."/>` cross-references pointing to every underlying subsystem.


### 1. Lifecycle & Execution Drivers

---

```csharp
controller.Init(IModularCharacter character, ModularCharacterBluePrint masterBlueprint)
```
> Initializes the controller during cold start, linking components and the character interface to the Master Blueprint.

---

```csharp
controller.FixedUpdate(float deltaTime, float timeScale)
```
> Physics-step and state-machine driver handling active state ticks and queue flushes inside FixedUpdate.

---

```csharp
controller.Update(float deltaTime, float timeScale)
```
> Per-frame update driver invoked within the character's Update loop.

---

```csharp
controller.Exit()
```
> Parks the controller by wiping active states while retaining the blueprint reference for safe pre-re-initialization calls.

---

```csharp
controller.Destroy()
```
> Cleans up resources upon character GameObject destruction.

---

```csharp
ModularCharacterController.GetModularCharacter(GameObject gameObject)
```
> Looks up an IModularCharacter bound to a target GameObject via the internal registry.

---


### 2. Master Blueprint & State Management

> [!IMPORTANT]
> **Deferred (`Queue*`) vs. Immediate (`ForceImmediate*`) Safety Contract:**
> * **`Queue*` methods** schedule mutations to flush deterministically at the end of the current `FixedUpdate` tick. Always prefer `Queue*` methods when reacting to broker callbacks, combat events, or active state logic.
> * **`ForceImmediate*` methods** mutate the active state dictionary immediately. Only invoke them when the controller is inactive/parked (`Exit()`), or from inside a passive's `FixedUpdate` (which runs strictly *after* the active state tick and deferred queue flush have settled). Calling them mid-tick from an active state or external callback can cause dictionary invalidation or desynchronized transitions.

---

```csharp
controller.QueueMasterBluePrintSwap(ModularCharacterBluePrint blueprint)
```
> Schedules a full character overhaul. Replaces the current Master Blueprint and flushes/re-initializes all active states during the deferred resolution phase of `FixedUpdate`.

---

```csharp
controller.QueueMasterBluePrintReInit()
```
> Queues a reset of the current Master Blueprint, clearing active state overrides and reverting to the baseline blueprint configuration at the end of `FixedUpdate`.

---

```csharp
controller.ForceImmediateMasterBluePrintSwap(ModularCharacterBluePrint bluePrint)
```
> Sets a new Master Blueprint (overriding the saved default) and immediately initializes its states. Use for inactive or pooled characters; use `QueueMasterBluePrintSwap` for active characters.

---

```csharp
controller.ForceImmediateMasterBluePrintReInit()
```
> Immediately exits the active state and re-initializes all state instances from the current Master Blueprint. Ideal for object pooling or resetting parked entities.

---

```csharp
controller.ChangeMasterBlueprintState(Base_SO_ModularCharacter state)
```
> Immediately overrides a state slot inside `_masterBluePrintStates` without waiting for the `FixedUpdate` deferred queue.

---

```csharp
controller.ChangeState(Enum_ModularCharacterStateCategory category)
```
> Transitions the controller into the target state category (used internally by states). Rejects the transition if the target state's `CanEnter` check returns `false`.

---

```csharp
controller.ForceImmediateSetStatesWithoutBluePrint(params Base_SO_ModularCharacter[] newState) // (2 Overloads)
```
> Immediately injects ad-hoc, non-Master-Blueprint states into the active state dictionary, bypassing the deferred queue.

---

```csharp
controller.ForceRemoveImmediateStateFallBack(Enum_ModularCharacterStateCategory state, Enum_RemoveStateType removeType)
```
> Immediately removes an active state override or reverts the slot back to its Master Blueprint fallback, bypassing the deferred queue.

---

```csharp
controller.GetStateFactory(Enum_ModularCharacterStateCategory category)
```
> Returns the `Base_SO_ModularCharacter` factory currently occupying the active state category, or `null` if inactive. Use this when applying temporary state overrides (e.g., timed power-ups or gear) to verify whether your cached factory ID is still active before reverting—if the active factory ID no longer matches, a higher-priority state took over and your effect should clean up without overwriting it.

---

```csharp
controller.GetStateName(Enum_ModularCharacterStateCategory state)
```
> Returns the display name configured inside the active state's ScriptableObject.

---


```csharp
controller.QueueRemoveState(Enum_ModularCharacterStateCategory state, Enum_RemoveStateType removeType);
```

> Schedules the removal or Master Blueprint restoration of a specific state category during the deferred resolution phase of `FixedUpdate` (using override logic so only the most recent request for a category within a single frame is kept):
> * **`Enum_RemoveStateType.Remove`:** Permanently strips the category from the active state dictionary (prohibited for `Idle`).
> * **`Enum_RemoveStateType.FallBackToMasterBluePrint`:** Clears any override and restores the baseline state from the Master Blueprint—even if the category was previously stripped from the active dictionary (no-ops if the Master Blueprint does not define that category).

---

```csharp
controller.QueueSafeRemoveWithFallBack(params Base_SO_ModularCharacter[] states); // (2 Overloads)
```

> Queues state removal with fallback to the Master Blueprint, validating that the active state's `EntityId` still matches the requesting asset (or `ModularCharacterBluePrint`) before reverting. Prevents unequipped gear or expired temporary effects from dismantling a state slot that was subsequently claimed by another "last-writer-wins" source.

---

```csharp
controller.QueueSafeRemoveNoFallBack(params Base_SO_ModularCharacter[] states); // (2 Overloads)
```

> Queues permanent removal (`Enum_RemoveStateType.Remove`) of the specified states—or all states inside a `ModularCharacterBluePrint`—only if the active state's `EntityId` still matches the requesting asset, preventing out-of-order cleanup bugs when multiple sources override the same category.

---

```csharp
controller.ResetState(Enum_ModularCharacterStateCategory state);
```

> Invokes `Reset()` on the active runtime instance occupying `state` and returns `true` if the category is currently present in `_activeStates` (otherwise returns `false`). Behavior is defined by the concrete state implementation (e.g., resetting an internal cooldown timer on a dash state).





---

### 3. Passives & Immunities

> [!IMPORTANT]
> **Never Pass Raw `0` to Flag Overloads:** In C#, the literal `0` implicitly converts to *any* enum type. Because methods like `QueueRemovePassives`, `HasPassiveType`, and `AddImmunities` provide multiple overloads accepting `Enum_SchoolFlags`, `Enum_MechanicFlags`, and `Enum_PassiveAuraFlags`, passing `0` makes the overload resolution ambiguous—either failing to compile or silently binding to an unintended overload and causing hard-to-track bugs. Always pass explicit `.None` enum values (e.g., `Enum_SchoolFlags.None`).

---

```csharp
controller.QueueAddPassives(IModularCharacter applier, params Base_SO_Passive[] passives)
```
> The singular gateway for applying passives. Queues uninitialized passives for the next `FixedUpdate` tick using a deterministic **"last-writer-wins"** rule for initial ownership when queued on the same frame. Once a passive is active, duplicate applications bypass the queue and route directly to the active instance to resolve stacking/refresh behavior. `applier` is optional (`null` is valid for environmental hazards).

---

```csharp
controller.QueueRemovePassives(...) // (8 Overloads)
```
> Queues passive removal by flag criteria, direct `EntityId` reference, or `Base_SO_Passive` asset.

---

```csharp
controller.ForceImmediateRemoveAllPassives() // (2 Overloads)
```
> Performs an immediate, unfiltered purge of all active passives, bypassing the removal queue and safety flags. Call `controller.Exit()` so no active logic ticks attempt to read the passive collection mid-purge.

---

```csharp
controller.GetPassive(...) // (2 Overloads)
```
> Retrieves the active runtime passive instance by `Base_SO_Passive` or `EntityId` (returns `null` if inactive). Allows UI systems to read icons, descriptions, and durations directly without coupling the Passive Manager to UI code.

---

```csharp
controller.GetPassiveCount()
```
> Returns the total number of active passives currently on the character.

---

```csharp
controller.HasPassive(EntityId passive)
```
> Returns `true` if the passive is currently active or pending activation in the current frame's queue.

---

```csharp
controller.HasPassiveType(...) // (6 Overloads)
```
> Checks whether the character has any active passive matching the specified flag criteria. Uses **AND** logic across flag categories and **OR** logic within a category (`None` acts as a wildcard for that category).

---

```csharp
controller.AddImmunities(...) // (2 Overloads)
```
> Registers or refreshes school/mechanic flag immunities tied to a specific tracking `EntityId` source:
> * **Short-Circuit Delta Optimization:** If the tracking source already exists with identical flags, the call exits immediately with zero recalculation. If flags changed, it safely downgrades the old entry via `RemoveImmunities` before committing.
> * **Blank State Guard:** Aborts immediately if both `schoolFlags` and `mechanicFlags` are `None`.

---

```csharp
controller.RemoveImmunities(EntityId source)
```
> Unregisters an immunity source and rebuilds active immunity bitmasks via a non-destructive cache sweep (`|=`). If overlapping sources grant the same immunity (e.g., permanent boots + a temporary potion), removing the expired potion preserves the boots' immunity intact.

---

```csharp
controller.ResetImmunities()
```
> Destructively purges all immunity tracking nodes and resets `_schoolImmunities` and `_mechanicImmunities` to zero. Reserved strictly for full character rebuilds or teardown—never use for temporary status expiration.

---

```csharp
controller.GetPassiveSchoolFlagImmunities()
controller.GetPassivesMechanicFlagImmunities()
```
> Returns the active school or mechanic immunity bitmasks currently protecting the character.

---

### 4. Combat, Stats & Pipeline Routing

---

```csharp
controller.DamageCharacter(DamageData data)
```
> Routes incoming damage through the full state and passive broker pipeline (accounting for mitigation, vulnerability, iframes, and damage reactions) before mutating stats.

---

```csharp
controller.GetDamage(ref DamageData data)
```
> Evaluates outgoing damage through the character's active passive pipeline before dispatching it to a target.

---

```csharp
controller.ModifyCurrentStat(float amount, Enum_Stat stat, Enum_SchoolFlags flags, IModularCharacter modifierSource)
```
> The standard, interceptable channel for stat mutations—routing changes through pre-calculation and post-gain passive/state hooks.

> [!TIP]
> **When to Bypass `ModifyCurrentStat`:** States or passives may mutate stats directly via `IModularCharacter_GetStat(Enum_Stat)` *only* in two cases:
> 1. **Infinite Feedback Loop Prevention:** Reactive passives (e.g., *"Gain Health when gaining Stamina"*) must mutate the target stat directly to prevent circular call stacks.
> 2. **Absolute State Authority:** Core state mechanics (such as a jump state decrementing `Enum_Stat.Number_Of_Jumps`) mutate directly so external passives cannot corrupt movement invariants.

---

```csharp
controller.ResetAllStatCurrentValues()
```
> Restores all stat current values to their maximum limits while preserving active buffs, debuffs, and immunities. (Use `QueueMasterBluePrintSwap` for a full attribute reset.)

---


### 5. Spatial, Filters & Identity

---

```csharp
controller.LookAt(...) // (2 Overloads)
```
> Flips the character's sprite along the X-axis to face a target position or entity.

---

```csharp
controller.GetFilter(Enum_ModularCharacterFilter filter)
controller.AddToFilter(Enum_ModularCharacterFilter filter, params Enum_EditorLayers[] layers) // (2 Overloads)
```
> Reads or modifies runtime layer bitmask filters (Friendlies, Enemies, Obstacles).

> [!WARNING]
> **Filter Lifecycle Reset:** Runtime filters are bound to the active Master Blueprint. Any Master Blueprint swap, override, or re-initialization resets all custom runtime filter changes (`AddToFilter`, `RemoveFilter`, `OverrideFilter`) back to the blueprint's default layer masks.

---

```csharp
controller.IsEqualTo(IModularCharacter otherCharacter)
```
> Compares two character controllers using their internal framework-assigned entity IDs.

---


## Minimal Controller Setup (Testing & Isolation)

To spin up an isolated `ModularCharacterController` for testing new states or custom character setups outside your main game loop, implement `IModularCharacter` using the minimal boilerplate below.

> [!IMPORTANT]
> **Mandatory Blueprint & Scene Requirements:**
> * **Idle State Is Required:** While all other state categories in a [Character Blueprint](../../Designer/ModularCharacter/CharacterBlueprint.md) are optional, the **Idle** state category is mandatory—the controller uses it as the default parking and fallback state during `Init()`.
> * **Core Managers in Scene:** If you use any pre-made player states included with the framework, place the **Core Managers** prefab (`PixelDot2D -> Core -> Prefabs -> Core Managers`) in your scene so input bindings resolve properly.
> * **Two-Phase Initialization (`Awake` vs. `Start`):** Initialize `_stats.Init()` and instantiate `_controller = new()` in `Awake()`, then call `_controller.Init(...)` in `Start()`. This prevents `NullReferenceException` issues when external managers cache the controller reference during `Start()`, while avoiding race conditions with singletons/managers that finish waking up in `Awake()`.

```csharp
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using PixelDot2D.ModularCharacter;
using PixelDot2D.ModularCharacter.Interfaces;
using UnityEngine;

public class ModularCharacterTemplate : MonoBehaviour, IModularCharacter
{
    #region Fields
    [SerializeField] private ModularCharacterBluePrint _characterBlueprint = null;
    [SerializeField] private Collider2D _CollisionCollider = null;
    [SerializeField] private Rigidbody2D _rb = null;
    [SerializeField] private SpriteRenderer _sr = null;
    [SerializeField] private EnumToArrayOfClasses<Enum_Stat, Stat> _stats = new();
    [SerializeField] private ModularCharacterController _controller;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void OnDestroy()
    {
        _controller?.Destroy();
    }
    //=========================================================================
    private void OnValidate()
    {
        _stats.Validate();
    }
    //=========================================================================
    private void Awake()
    {
        _stats.Init();
        _controller = new();
    }
    //=========================================================================
    private void Start()
    {
        _controller.Init(this, _characterBlueprint);
    }
    //=========================================================================
    private void Update()
    {
        _controller.Update(Time.deltaTime);
    }
    //=========================================================================
    private void FixedUpdate()
    {
        _controller.FixedUpdate(Time.deltaTime);
    }
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public Collider2D IModularCharacter_GetCollisionCollider()
    {
        return _CollisionCollider;
    }
    //=========================================================================
    public ModularCharacterController IModularCharacter_GetController()
    {
        return _controller;
    }
    //=========================================================================
    public GameObject IModularCharacter_GetOrigin()
    {
        return gameObject;
    }
    //=========================================================================
    public Rigidbody2D IModularCharacter_GetRigidbody()
    {
        return _rb;
    }
    //=========================================================================
    public SpriteRenderer IModularCharacter_GetSR()
    {
        return _sr;
    }
    //=========================================================================
    public Stat IModularCharacter_GetStat(Enum_Stat stat)
    {
        return _stats[stat];
    }
    #endregion
}
```

---

## Registering New State Categories & Weights

When adding a new custom state category to the framework, you must register it in two places so the controller can resolve state transitions deterministically:

1. **Add the Enum Entry:** Open `Enum_ModularCharacterStateCategory.cs` and add your new category value.
2. **Assign a Priority Weight:** Open `ModularCharacterController.cs`, search (`Ctrl + F`) for `_stateWeights`, and map your new category to an integer priority weight.

### How State Priority Works

When multiple states request entry on the same frame—or when an interrupt occurs mid-action—the controller compares `_stateWeights` to determine which state wins:

* **Higher `int` = Higher Priority:** For example, if a character transitions from `Idle` (`-1000`) into `MainAttack` (`200`), and gets hit on the same frame by an attack requesting `Hitstun`, `Hitstun` must have a weight higher than `200` to interrupt the attack.
* **`Idle` Must Remain the Lowest Weight:** `Enum_ModularCharacterStateCategory.Idle` (`-1000`) serves as the default parking and fallback state for the entire controller. Never lower another category below `Idle` or alter `Idle`'s baseline weight, as doing so will break fallback resolution.

```csharp
private static readonly Dictionary<Enum_ModularCharacterStateCategory, int> _stateWeights = new()
{
    { Enum_ModularCharacterStateCategory.Idle, -1000 },
    { Enum_ModularCharacterStateCategory.Ascend, 0 },
    { Enum_ModularCharacterStateCategory.Descend, 0 },
    { Enum_ModularCharacterStateCategory.Movement, 1 },
    { Enum_ModularCharacterStateCategory.Interact, 1 },
    { Enum_ModularCharacterStateCategory.Aerial, 1 },
    { Enum_ModularCharacterStateCategory.Dash, 100 },
    { Enum_ModularCharacterStateCategory.MainAttack, 200 },
};
```



