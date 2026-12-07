# Interact State & Inversion of Control

The **Interact State** (`Enum_ModularCharacterStateCategory.Interact`) is a unified **Inversion of Control (IoC)** bridge shared by both hardcoded concrete states and composable scripted states. Rather than bloating the character controller with dozens of specialized mechanics—such as wall climbing, ladder traversal, ledge hanging, lever pulling, object pushing, or mini-games—the character delegates execution authority directly to the world object itself.

## Why Inversion of Control?

* **Prevents State Enum Bloat:** Even when building modular, Lego-like behaviors with Scripted States, environmental interactions route through a single `Enum_ModularCharacterStateCategory.Interact` category instead of polluting `Enum_ModularCharacterStateCategory` with bespoke states like `WallClimb`, `Ladder`, or `PushBlock`.
* **Eliminates Character Sensor Bloat:** The character performs only a single broad collision query via the Core Physics Module to detect nearby `Interactable` objects. Once detected, the world object runs its own specialized contact, angle, or precondition sensors inside `CanEnter()`.
* **Retains Controller Authority:** While the interactable object drives movement, animations, and custom mechanics during the interaction, `ModularCharacterController` retains top-level lifecycle authority—orchestrating update ticks and enforcing clean state exits whenever the character is interrupted, takes damage, or the object signals completion.

> [!NOTE]
> **Example Flow:** A character steps near a climbable wall on the `Interactable` layer. The controller detects the overlap and queries the wall's `CanEnter()` method. The wall runs its own ledge and surface collision via core's collision, returns `true`, and temporarily takes control of the character's movement and animation pipeline until the player jumps off or reaches the top.

## Implementing Custom Interactables

Below is how to implement the interactable interface and hook custom world mechanics—from simple one-shot triggers like levers and doors to continuous traversal systems like ladders and wall climbing—into the framework.






## Adding Custom Interactable Types (`Enum_ModularCharacterIInteractableStateType`)

While every environmental interaction runs through the single `Enum_ModularCharacterStateCategory.Interact` state, individual world objects identify their specific interaction sub-type via `Enum_ModularCharacterIInteractableStateType`.

To register a new interactable type, open `Enum_ModularCharacterIInteractableStateType.cs` inside the framework and append your custom entries:

```diff
namespace PixelDot2D.ModularCharacter.Enums
{
    public enum Enum_ModularCharacterIInteractableStateType
    {
        PushableObject,
        ClimbableWall,
+       MiniGame,
    }
}
```

### Choosing Broad vs. Granular Types

Because `Data_ModularCharacter_Interact.m_AllowedInteractableStates` filters which sub-types a character can enter at runtime, you can size your enum entries to match your progression design:

* **Broad Categories:** Use a single shared tag (such as `MiniGame` or `Switch`) when every object of that kind shares the same interaction permissions across the game.
* **Granular Progression Tags:** Split mechanics into dedicated entries (such as `ClimbableWall` or `HeavyPushable`) when you want to gate abilities behind upgrades—allowing you to [swap the character's State through its public API](ModularCharacterController.md#public-api) once the player unlocks that skill.








## The `IInteractableState` Contract

Any world object (`MonoBehaviour`) that wants to take temporary control of a character implements `IInteractableState`. Notice that every method is prefixed with `IInteractableState_`—this prevents naming collisions if a single world object implements multiple framework interfaces (such as damageable, inventory, or custom UI interfaces) on the same class.

## Example: Custom Interactable with Multi-Rule Entry Gating

Because `IInteractableState_CanEnter` executes inside your world object rather than on the character, **one shared `Interact` state can enforce unlimited custom entry rules** without modifying the character controller. You can gate entry by occupancy, distance, current character state, equipment, stats (e.g., required Strength to push a heavy boulder), quest flags, or custom surface collision via Core's collision or sensors.

The minimal example below implements a world object that validates occupancy, active character state, and collider proximity before taking control and moving the character to the right:

```csharp
using PixelDot2D.Core.Extensions;
using PixelDot2D.ModularCharacter;
using PixelDot2D.ModularCharacter.Enums;
using PixelDot2D.ModularCharacter.Interfaces;
using PixelDot2D.ModularCharacter.States;
using UnityEngine;

public class SimpleRightMoverInteractable : MonoBehaviour, IInteractableState
{
    #region Fields
    private const float _DISTANCE_TO_USE = 1.25f;
    private const float _MOVE_SPEED = 3.0f;

    [SerializeField] private Collider2D _collider = null;
    private Base_State_ModularCharacter_Player _player = null;
    #endregion

    #region IInteractableState
    //=========================================================================
    public Vector2 IInteractableState_GetWorldPosition()
    {
        return transform.position;
    }

    //=========================================================================
    public Enum_ModularCharacterIInteractableStateType IInteractableState_GetInteractableStateType()
    {
        return Enum_ModularCharacterIInteractableStateType.YourCustomType;
    }

    //=========================================================================
    public bool IInteractableState_CanEnter(Base_State_ModularCharacter_Player player)
    {
        if (_player != null)
        {
            return false;
        }

        return CanEnter(player);
    }

    //=========================================================================
    public void IInteractableState_Enter(Base_State_ModularCharacter_Player player)
    {
        _player = player;
    }

    //=========================================================================
    public void IInteractableState_Update(float deltaTime, float timeScale)
    {
    }

    //=========================================================================
    public void IInteractableState_FixedUpdate(float deltaTime, float timeScale)
    {
        if (_player == null)
        {
            return;
        }

        Rigidbody2D rb = _player.m_Owner.GetRB();
        rb.linearVelocity = Vector2.right * (_MOVE_SPEED * timeScale);
    }

    //=========================================================================
    public bool IInteractableState_CanStopInteracting()
    {
        return true;
    }

    //=========================================================================
    public void IInteractableState_Exit()
    {
        _player = null;
    }

    //=========================================================================
    public void IInteractableState_OnDamageTaken(DamageData damageData)
    {
    }

    //=========================================================================
    public void IInteractableState_OnSuccessfulDamageDone(DamageReport damageReport)
    {
    }

    //=========================================================================
    public void IInteractableState_OnPreDamageCalculation(StatModificationContext context, DamageData damageData)
    {
    }
    #endregion

    #region Private Validation Rules
    //=========================================================================
    private bool CanEnter(Base_State_ModularCharacter_Player player)
    {
        if (!IsPlayerInTheRightState(player))
        {
            return false;
        }

        if (!IsWithinDistance(player))
        {
            return false;
        }

        return true;
    }

    //=========================================================================
    private bool IsWithinDistance(Base_State_ModularCharacter_Player player)
    {
        Collider2D playerCollider = player.m_Owner.GetCollisionCollider();
        Vector2 closestPoint = _collider.ClosestPoint(playerCollider.GetCenter());

        return Vector2.Distance(closestPoint, playerCollider.GetCenter()) <= _DISTANCE_TO_USE;
    }

    //=========================================================================
    private bool IsPlayerInTheRightState(Base_State_ModularCharacter_Player player)
    {
        return
            player.m_Owner.m_CurrentState == Enum_ModularCharacterStateCategory.Idle ||
            player.m_Owner.m_CurrentState == Enum_ModularCharacterStateCategory.Movement;
    }
    #endregion
}
```

> [!TIP]
> **Unlimited Entry Freedom:** `CanEnter` is completely open-ended. Because you receive the active `Base_State_ModularCharacter_Player` reference, you can chain any custom requirement you need—such as checking a character's Strength stat before pushing a heavy block, verifying a required key item, or disabling an already-completed switch by returning `false` once its work is done. *(Note: If you want to query a character's inventory from an interactable, you will need the **Shared** assembly bridge—please read the Shared documentation for setup details.)*


## Public API (`IInteractableState`)

### Lifecycle & Entry Gating

---
```csharp
bool IInteractableState_CanEnter(Base_State_ModularCharacter_Player player);
```
> Queries whether `player` is allowed to enter this interaction. Use this to gate entry by occupancy, distance, active character state, stats, inventory items, or custom surface checks—or return `false` once a one-time mechanism has finished its job.
---
```csharp
void IInteractableState_Enter(Base_State_ModularCharacter_Player player);
```
> Called once when the character transitions into the interactable state and hands execution control to this object. Cache the `player` reference and initialize interaction state here.
---
```csharp
bool IInteractableState_CanStopInteracting();
```
> Determines whether the character controller is permitted to exit the interaction voluntarily (for example, returning `false` mid-ledge-mantle or during a locked animation frame). Keep in mind that `ModularCharacterController` always retains ultimate authority—if the controller needs to interrupt the interaction (such as hitting a forced state override, changing blueprints, or resetting), it will bypass this check and force an immediate exit.
---
```csharp
void IInteractableState_Exit();
```
> Called when the interaction ends—either because the object completed its work or the controller forced an exit. Always clear cached player references and reset transient state here.
---

### Update Loops & Spatial Queries

---
```csharp
void IInteractableState_Update(float deltaTime, float timeScale);
```
> Frame-rate update tick forwarded from the character controller while this interactable owns execution.
---
```csharp
void IInteractableState_FixedUpdate(float deltaTime, float timeScale);
```
> Physics update tick forwarded from the character controller. Drive `Rigidbody2D` movement, joint forces, or custom physics stepping here.
---
```csharp
Vector2 IInteractableState_GetWorldPosition();
```
> Returns the world-space anchor position used by the character's proximity and facing-direction sorting when multiple interactables overlap.
---
```csharp
Enum_ModularCharacterIInteractableStateType IInteractableState_GetInteractableStateType();
```
> Returns the sub-type identifier describing this interaction (e.g., ladder, ledge, pushable, or custom enum tag). When evaluating nearby interactables, the active Interact state checks this value against its configured `Data_ModularCharacter_Interact.m_AllowedInteractableStates` allowlist—if the returned type is not included in that array, the state immediately treats the object as invalid and skips calling `IInteractableState_CanEnter` altogether.
---


### Combat & Damage Hooks

---
```csharp
void IInteractableState_OnPreDamageCalculation(StatModificationContext context, DamageData damageData);
```
> Intercepts incoming damage before final calculation while the world object controls the character. Useful for granting temporary invulnerability or damage reduction during fair-play animations such as ledge climbs or ladder transitions.
---
```csharp
void IInteractableState_OnDamageTaken(DamageData damageData);
```
> Notifies the interactable when the controlled character takes damage, allowing you to react or force an early exit.
---
```csharp
void IInteractableState_OnSuccessfulDamageDone(DamageReport damageReport);
```
> Notifies the interactable when the controlled character successfully deals damage during the interaction.
---






> [!CAUTION]
> **Collision Layer Alignment:** By default, the framework places all interactable world objects on a single `Interactable` physics layer—relying on `m_AllowedInteractableStates` and each object's `IInteractableState_CanEnter` logic to fine-tune what a character can interact with (such as disabling pushable objects while keeping ladders enabled). When configuring [`Data_ModularCharacter_Interact` in the Inspector](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/ModularCharacter/InteractState.md#interact-state-1), designers must ensure the assigned `Base_SO_CollisionShape` includes the target world object's layer in its layer mask, or the character will never detect it.
