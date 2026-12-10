# Sequence CombatManager

`Sequence_CombatManager` is a pure C# class (not a singleton) that bridges Core's `RB2DMovementManager` and `AnimationPlayer2D` with Combat's weapon system. It allows developers to drive multi-phase, data-driven combat routines—such as moving right, moving up, and then moving diagonally down while firing before looping—using `SO_Sequence_CombatMovement` blueprints authored directly in the Inspector.

Because it is self-contained, you can instantiate and run `Sequence_CombatManager` inside any MonoBehaviour, state machine, boss controller, or projectile.

---

## Core Architecture

`Sequence_CombatManager` pairs outer movement phases with weapon loadouts and executes inner movement steps sequentially within each phase:

```text
Movement Data [Outer Index 0] -> Weapon Loadout 1
 ├── Inner 0: [Regular, Sin]
 └── Inner 1: [Wait, Regular]
Movement Data [Outer Index 1] -> Weapon Loadout 2
 ├── Inner 0: [Regular]
 └── Inner 1: [FollowPoints]
Movement Data [Outer Index 2] -> No Weapon
 └── Inner 0: [Wait]
```

* **Phase-Driven Weapon Swaps:** Entering a new outer index (`m_OnOuterIndexChange`) automatically disarms and clears the previous loadout before equipping the new phase's weapon setup.
* **Sequential Step Execution:** Inner movement steps run back-to-back within the active outer phase while sharing that phase's equipped weapons.
* **Direct Movement Access:** Exposes `public RB2DMovementManager m_Movement` so you can subscribe directly to `m_OnOuterIndexChange`, `m_OnInnerIndexChange`, `m_GetTargetCoordinates`, and `m_GetMultiGameObjectPath` (see [RB2DMovementManager](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Core/RB2DMover.md) for full API).

---

> [!NOTE]
> **Animation Ticking:** The `AnimationPlayer2D` passed into `Init(...)` is **not** automatically ticked by `Sequence_CombatManager`. You must call its update method manually in your update loop to match your frame timing requirements.

> [!IMPORTANT]
> **Manual Cache Cleanup:** To keep hit detection and target validation fast at runtime, the combat system globally caches evaluated `IDamageable` targets and invalid-layer colliders across all weapon instances. If your game destroys scene objects (such as non-pooled destructibles) or performs level transitions, stale references will linger in memory until purged. Call `Base_State_WeaponizedModule_Execution.CleanCacheOfNulls()` (or `WeaponizedModule.CleanCacheOfNulls()`) **once** during scene transitions to clear destroyed references and reclaim memory across all combat systems.

---

## Core Public API

> [!NOTE]
> If you wish to dive deeper and read the XML header documentation and implementation details, please inspect `Sequence_CombatManager.cs` directly in your IDE.


### Lifecycle & Update Loop

---
```csharp
public void Init(IWeaponizable source, Transform firePoint, AnimationPlayer2D animator, Rigidbody2D rb);
```
> Initializes the internal `RB2DMovementManager` and `WeaponManager` instances and binds your combat source, fire point, `Rigidbody2D`, and optional `AnimationPlayer2D` (can be `null`). Must be called once before entering a sequence.
>
> > [!NOTE]
> > The `AnimationPlayer2D` passed into `Init(...)` is **not** automatically ticked by `Sequence_CombatManager`. You must call its update method manually to match your frame timing requirements.

---
```csharp
public void Enter(SO_Sequence_CombatMovement data); // (2 Overloads)
public void Enter(Vector2 origin, SO_Sequence_CombatMovement data);
```
> Immediately halts any active sequence, equips the initial phase's weapon loadout, and begins executing the provided `SO_Sequence_CombatMovement` blueprint from either the `Rigidbody2D`'s current position or an explicit `origin`. Can be invoked at any time to hot-swap movement and weapon behaviors with zero frame latency.

---
```csharp
public void FixedUpdate(float deltaTime, Vector2 worldSpaceUp, Vector2 worldSpaceRight, Vector2 speedMultiplier, float timeScale = 1.0f);
```
> Steps both the movement sequence and internal weapon cooldowns/execution gates forward by one physics frame. If `m_FramesToTryExecute` is empty on the active step, the weapon attempts to fire every call; if populated, execution only triggers on those specific animation frames.

---
```csharp
public void Exit();
```
> Halts active movement, disarms the currently equipped weapon loadout, and resets internal weapon blueprint tracking without destroying the manager.

---
```csharp
public void Destroy();
```
> Unbinds all internal event delegates and releases movement and weapon module references. Must be called inside the host's `OnDestroy()` method to prevent memory leaks.

---



### Configuration & Setup

---
```csharp
public void SetAnimationPlayer(AnimationPlayer2D animationPlayer);
```
> Assigns or replaces the `AnimationPlayer2D` reference used by both the combat sequence frame checks and the underlying `RB2DMovementManager`.

---



## Minimal Setup Example

> [!IMPORTANT]
> Ensure the required **Combat Managers** are present in your scene before running this script (`PixelDot2D -> Combat -> Prefabs -> Combat Managers`). For details about blueprint values and Inspector setup, see the [Designer Combat Documentation](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/Combat/TemplateCombatEntityAndPrefabs.md#creating-entity-movement-patterns).

* **Startup & Continuous Execution:** Assign a valid `SO_Sequence_CombatMovement` blueprint before entering Play Mode (`_combatSequence` cannot be `null` on startup). Once started via `Enter(...)`, the sequence runs continuously until replaced or halted.
* **Runtime Hot-Swapping:** Assign a different `SO_Sequence_CombatMovement` asset in the Inspector during Play Mode and toggle `_updateCombatSequence` to immediately swap to the new sequence via `Enter(...)`.
* **Animation Update Order:** Calling `_animationPlayer.Update(...)` before vs. after `_manager.FixedUpdate(...)` introduces a single-frame difference in when frame-gated triggers (`m_FramesToTryExecute`) evaluate—place `_animationPlayer.Update(...)` first when frame-accurate hitboxes or fast-paced combat require animations to advance before weapon checks.

```csharp
using PixelDot2D.Combat;
using PixelDot2D.Combat.Interfaces;
using PixelDot2D.Combat.Movement;
using PixelDot2D.Core.Animation;
using PixelDot2D.Core.Enums;
using UnityEngine;

public class DocumentationExample : MonoBehaviour, IWeaponizable
{
    #region Fields
    [SerializeField] private SO_Sequence_CombatMovement _combatSequence = null;
    [SerializeField] private Rigidbody2D _rb = null;
    [SerializeField] private Enum_SideScrollerFacingDirection _sideScrollerFacingDirection = Enum_SideScrollerFacingDirection.Right;
    [SerializeField] private GameObject _optionalTarget = null;

    [Header("Hot-Swapping")]
    [SerializeField] private bool _updateCombatSequence = false;

    private Sequence_CombatManager _manager;
    private AnimationPlayer2D _animationPlayer;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Awake()
    {
        _manager = new();
        _animationPlayer = new();
        _manager.Init(this, transform, _animationPlayer, _rb);

        _manager.Enter(_combatSequence);
    }
    //=========================================================================
    private void FixedUpdate()
    {
        Vector2 speedMultiplier = Vector2.one;
        Vector2 worldSpaceUp = new(0.0f, 1.0f);
        Vector2 worldSpaceRight = new(1.0f, 0.0f);

        _animationPlayer.Update(Time.deltaTime);
        _manager.FixedUpdate(Time.deltaTime, worldSpaceUp, worldSpaceRight, speedMultiplier);

        UpdateCombatSequence();
    }
    //=========================================================================
    private void OnDestroy()
    {
        _manager?.Destroy();
        _animationPlayer?.Destroy();
    }
    #endregion

    #region Non-MonoBehaviour
    //=========================================================================
    private void UpdateCombatSequence()
    {
        if (!_updateCombatSequence)
        {
            return;
        }

        _updateCombatSequence = false;

        _manager.Enter(_combatSequence);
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


