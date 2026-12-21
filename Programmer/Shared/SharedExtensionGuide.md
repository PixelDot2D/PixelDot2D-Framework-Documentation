# Shared Extension Guide

To extend the `Shared` assembly, your hosting class must satisfy the **Complete Character** contract. Below is a reusable template (`CompleteCharacter`) demonstrating how to wire `ModularCharacter`, `Combat`, and `Items` together into a unified entity without creating cross-assembly dependencies.





## Architectural Rules

> [!IMPORTANT]
> **Pure C# Compatibility & Single-Instance Reference Rule**
> Inheriting from `MonoBehaviour` in this template is strictly for Unity scene convenience—your hosting entity can be a plain C# class or a `MonoBehaviour`. However, **every required interface** (`IModularCharacter`, `IWeaponizable`, `IDamageable`, `ICharacterInventory`, and `ICurrency`) **must be implemented on that exact same hosting object instance**.
> 
> You cannot split these interfaces across separate classes or components—even via composition (for example, implementing `IModularCharacter` on `ClassA` while placing `ICharacterInventory` on a nested `ClassB` field inside `ClassA`). `SharedAssemblyValidator` tracks and pools characters by **direct object reference identity** (`ReferenceEquals` / `RuntimeHelpers.GetHashCode`) and casts that single root object to resolve sibling contracts. Because `ClassA` and `ClassB` occupy distinct memory addresses, splitting interfaces across separate objects will fail validation and break pooled lookups. You can still delegate internal logic to separate sub-classes, provided the single root object implements all five interfaces and forwards the calls.

* **Minimal Entry-Point Subset:** The wrapper methods exposed in this template represent only a baseline entry point. Both `ModularCharacterController` and `CharacterInventory` expose dozens of additional lifecycle, runtime state-swapping, teardown/rebuild, item query, and UI helper methods directly on their underlying controllers.
* **Initialization Order (`Awake` vs. `Start`):**
  * **Stats Before Controller:** `_stats.Init()` must run before instantiating or initializing `ModularCharacterController`.
  * **Early Controller Instantiation:** Instantiate `_characterController = new()` in `Awake()` so external managers can safely cache this entity's `IModularCharacter` contract without null references.
  * **Delayed Cross-System Init:** Initialize `_inventory`, `_currency`, and `_characterController.Init(...)` in `Start()` to avoid race conditions with global managers that require a fully awake scene before cross-system processing begins.
* **Non-Character Damage Routing:** Character-to-character damage reporting is processed internally. However, you must forward `IWeaponizable_OnSuccessfulDamageDone` to `_characterController.OnSuccessfulDamageDone(...)` so hits against raw `IDamageable` world targets (such as breakable crates or environmental props) still trigger your character's passives and lifesteal traits.
* **Universal Targeting Pipeline:** `IWeaponizable_GetTargetCoordinates()` matches the exact `(bool isValidCoordinates, Vector2 coordinates)` tuple signature of `_characterController.GetHostileTargetsCenter()`, letting the top-level integration layer route target tracking between `ModularCharacter` and `Combat` without breaking `.asmdef` boundaries.

## Complete Character Template

```csharp
using PixelDot2D.Combat.Interfaces;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using PixelDot2D.Items.Components;
using PixelDot2D.Items.Enums;
using PixelDot2D.Items.Interfaces;
using PixelDot2D.Items.Inventory;
using PixelDot2D.Items.Merchant;
using PixelDot2D.ModularCharacter;
using PixelDot2D.ModularCharacter.Enums;
using PixelDot2D.ModularCharacter.Interfaces;
using PixelDot2D.ModularCharacter.Passives.States;
using PixelDot2D.Shared;
using PixelDot2D.Shared.Extensions;
using PixelDot2D.Shared.Items;
using PixelDot2D.Shared.ModularCharacter;
using UnityEngine;

public class CompleteCharacter : MonoBehaviour,
IModularCharacter, IWeaponizable, IDamageable, ICharacterInventory, ICurrency
{
    #region Fields
    //SerializeFields
    [SerializeField] private Shared_ModularCharacterBluePrint _characterBlueprint = null;
    [Header("Modular Character")]
    [SerializeField] private Rigidbody2D _rb = null;
    [SerializeField] private SpriteRenderer _sr = null;
    [SerializeField] private Collider2D _collisionCollider = null;
    [SerializeField] private EnumToArrayOfClasses<Enum_Stat, Stat> _stats = new();
    //Accessors
    //Private
    // SerializeField for debugging view
    [Header("Inventory")]
    [SerializeField] private CharacterInventory _inventory;
    [Header("Currencies")]
    // SerializeField for debugging view
    [SerializeField] private Currency _currency;
    [Header("Debugging")]
    //SerializeField for Debug view.
    [SerializeField] private ModularCharacterController _characterController;

    private Shared_CharacterBlueprintData _pendingData;
    private const int _MAX_STACK_COUNT_FOR_ON_USE_ITEMS = 1;
    //Public
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void OnDestroy()
    {
        SharedAssemblyValidator.ForceRemoveCharacterOnDestroy(this);
        _characterController?.Destroy();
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
        _characterController = new();
    }
    //=========================================================================
    private void Start()
    {
        _inventory = new();
        _inventory.
        Init
        (
            _characterController,
            _characterBlueprint.m_SharedCharacterData.m_StartingInventorySize
        );

        _currency = new();

        _characterController.Init(this, _characterBlueprint.m_CharacterBlueprint);
        ApplySharedBlueprintSetup(_characterBlueprint.m_SharedCharacterData);
    }
    //=========================================================================
    private void Update()
    {
        _characterController.Update(Time.deltaTime);
    }
    //=========================================================================
    private void FixedUpdate()
    {
        _characterController.FixedUpdate(Time.deltaTime);
        ApplyPendingSharedData();
    }
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public Collider2D IModularCharacter_GetCollisionCollider()
    {
        return _collisionCollider;
    }
    //=========================================================================
    public ModularCharacterController IModularCharacter_GetController()
    {
        return _characterController;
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
    //=========================================================================
    public float IDamageable_TakeDamage(PixelDot2D.Combat.DamageData damageData)
    {
        DamageData converted = damageData.ToCharacterDamageData();

        return _characterController.DamageCharacter(converted);
    }
    //=========================================================================
    public void IWeaponizable_OnSuccessfulDamageDone(PixelDot2D.Combat.DamageReport damageReport)
    {
        _characterController.OnSuccessfulDamageDone(damageReport.ToCharacterDamageReport());
    }
    //=========================================================================
    public PixelDot2D.Combat.DamageData IWeaponizable_GetDamage(PixelDot2D.Combat.DamageData damageData)
    {
        DamageData characterDamage = damageData.ToCharacterDamageData();
        _characterController.GetDamage(ref characterDamage);

        return characterDamage.ToCombatDamageData(damageData);
    }
    //=========================================================================
    public Enum_SideScrollerFacingDirection IWeaponizable_GetFacingDirection()
    {
        return _characterController.GetFacingDirection();
    }
    //=========================================================================
    public int IWeaponizable_GetObstacleLayers()
    {
        return _characterController.GetFilter(Enum_ModularCharacterFilter.Obstacles);
    }
    //=========================================================================
    public int IWeaponizable_GetValidTargetLayers()
    {
        return _characterController.GetFilter(Enum_ModularCharacterFilter.Enemies);
    }
    //=========================================================================
    public (bool isValidCoordinates, Vector2 coordinates) IWeaponizable_GetTargetCoordinates()
    {
        return _characterController.GetHostileTargetsCenter();
    }
    //=========================================================================
    public PixelDot2D.Combat.Enums.Enum_EntityType IDamageable_GetEntityType()
    {
        Enum_EntityType entityType = _characterController.GetEntityType();

        return (PixelDot2D.Combat.Enums.Enum_EntityType)entityType;
    }
    //=========================================================================
    public bool AddItem(SO_ItemBlueprint item, int stackCount)
    {
        return _inventory.TryAddItem(item, stackCount);
    }
    //=========================================================================
    public bool TryUseItem(int inventorySlot)
    {
        return _inventory.TryUseItem(inventorySlot);
    }
    //=========================================================================
    public bool TryUseItem(SO_ItemBlueprint item)
    {
        return _inventory.TryUseItem(item);
    }
    //=========================================================================
    public void QueueAddPassives(Base_SO_Passive[] passives)
    {
        _characterController.QueueAddPassives(this, passives);
    }
    //=========================================================================
    public void QueueRemovePassives(Base_SO_Passive[] passives)
    {
        _characterController.QueueRemovePassives(passives);
    }
    //=========================================================================
    public void QueueMasterBluePrintSwap(Shared_ModularCharacterBluePrint blueprint)
    {
        _characterController.QueueMasterBluePrintSwap(blueprint.m_CharacterBlueprint);
        _pendingData = blueprint.m_SharedCharacterData;
    }
    //=========================================================================
    public void ForceImmediateMasterBluePrintSwap(Shared_ModularCharacterBluePrint blueprint)
    {
        _characterController.ForceImmediateMasterBluePrintSwap(blueprint.m_CharacterBlueprint);
        _pendingData = blueprint.m_SharedCharacterData;
        ApplyPendingSharedData();
    }
    //=========================================================================
    private void ApplyPendingSharedData()
    {
        if (_pendingData == null)
        {
            return;
        }

        ApplySharedBlueprintSetup(_pendingData);
        _pendingData = null;
    }
    //=========================================================================
    public void ClearInventory()
    {
        _inventory.ClearInventory();
    }
    //=========================================================================
    public void UnequipAllItems()
    {
        _inventory.UnEquipAllGear();
    }
    //=========================================================================
    public void ClearAllEquippedItems()
    {
        _inventory.ClearAllGear();
    }
    //=========================================================================
    public CharacterInventory ICharacterInventory_GetCharacterInventory()
    {
        return _inventory;
    }
    //=========================================================================
    public Currency ICurrency_GetCurrency()
    {
        return _currency;
    }
    //=========================================================================
    public void Exit()
    {
        _characterController.Exit();
        _pendingData = null;
    }
    //=========================================================================
    private void ApplySharedBlueprintSetup(Shared_CharacterBlueprintData data)
    {
        SetInventoryAndCurrency(data);
        TryUseStartingItems(data);
        TryAddStartingItems(data);
    }
    //=========================================================================
    private void SetInventoryAndCurrency(Shared_CharacterBlueprintData data)
    {
        _inventory.ClearAllGear();
        _inventory.ClearInventory();

        _inventory.AdjustInventorySize(data.m_StartingInventorySize);
        _currency.ResetCurrencies();

        foreach (var item in data.m_StartingCurrencies)
        {
            _currency.AddCurrency(item.Key, item.Value, Enum_CurrencyMissingAction.Unlock);
        }
    }
    //=========================================================================
    private void TryUseStartingItems(Shared_CharacterBlueprintData data)
    {
        SO_ItemBlueprint[] startingOnUseItems = data.m_StartingUsedItems;

        for (int i = 0; i < startingOnUseItems.Length; i++)
        {
            if (!_inventory.TryAddItem(startingOnUseItems[i], _MAX_STACK_COUNT_FOR_ON_USE_ITEMS))
            {
                continue;
            }

            if (!_inventory.TryUseItem(startingOnUseItems[i]))
            {
                _inventory.TryRemoveItem(startingOnUseItems[i], _MAX_STACK_COUNT_FOR_ON_USE_ITEMS);
            }
        }
    }
    //=========================================================================
    private void TryAddStartingItems(Shared_CharacterBlueprintData data)
    {
        ItemStackEntry[] entries = data.m_StartingInventoryItems;

        for (int i = 0; i < entries.Length; i++)
        {
            _inventory.TryAddItem(entries[i].m_Item, entries[i].m_StackCount);
        }
    }
    #endregion
}
```







Notice how `CompleteCharacter` holds no domain logic of its own—it simply routes calls while keeping the isolated sub-libraries completely blind to one another, which is why the `Shared` assembly stays so lightweight.


---

> [!CAUTION]
> **Memory Cleanup for Non-Pooled Characters (`ForceRemoveCharacterOnDestroy`)**
> The PixelDot2D Framework is architected around object pooling and recycling for persistent runtime entities such as characters and projectiles. If your project destroys character instances at runtime instead of pooling them, you must explicitly evict their cached profile during teardown (e.g., inside `OnDestroy()`):
>
> ```csharp
> SharedAssemblyValidator.ForceRemoveCharacterOnDestroy(this);
> ```
>
> * **Why It Matters:** `SharedAssemblyValidator` holds a static reference-keyed lookup table (`_allValidCharacters`). Failing to evict destroyed characters retains strong references to their interfaces and prevents garbage collection.
> * **Reference Identity Rule:** Pass `this` (the concrete `MonoBehaviour` or C# host instance implementing all five interfaces) or one of its co-hosted interface references. Do **not** pass `gameObject`—a `GameObject` is a separate object with a distinct memory address and will fail the reference-equality check.



---


## Cross-Assembly Extension Example

You can extend any sub-library module (`ModularCharacter`, `Combat`, `Items`, or future additions) using the framework's standard flyweight/factory pattern (`SO_` / `Data_` / `State_`) inside your project's `.asmdef`. Because your custom scripts live outside the core framework assemblies, they can bridge multiple domains together while the sub-libraries themselves remain completely decoupled.

The only extra requirement for cross-assembly extensions is that the hosting entity must satisfy the **Complete Character** contract and resolve through `SharedAssemblyValidator`.

Below is a complete custom modular passive execution (`SO_Shared_ModularExecution_CustomSharedExecution`) demonstrating this pattern across **ModularCharacter**, **Combat**, **Inventory**, and **Currency**: whenever the character takes damage, it deducts gold, removes the first occupied item stack in the inventory, and fires a counter-attack weapon for a set duration.


### Key Integration Rules

* **Creation Hub Auto-Discovery:** Using `GameStatics.M_MODULAR_CHARACTER_MODULAR_PASSIVES_EXECUTION_PATH` (or whichever `GameStatics.*_PATH` constant matches your target category) with `/[Shared]` and the corresponding `Enum_GameIndexOrders.*` order in `[CreateAssetMenu]` automatically registers your custom asset inside the **Advanced Creation Hub** (`Ctrl + E` or right-click in the Project window -> **PixelDot2D -> Open Advanced Creation Hub**).
* **Mandatory Validation in `Enter`:** Call `SharedAssemblyValidator.IsCharacterValid(m_Owner.m_Character)` during `Enter` to retrieve the pooled `Shared_ValidCharacterData` profile. Error logging is handled internally by the validator; if `_validCharacterData.m_Character == null`, exit early.
* **Dominant Origin Reference:** Always treat `m_Character` (`IModularCharacter`) as the dominant root interface. Whenever a sub-system (such as `WeaponManager.Init`) requires a `Transform` or `GameObject` origin reference, pass `_validCharacterData.m_Character.IModularCharacter_GetOrigin().transform`.



```csharp
using PixelDot2D.Combat.Weapons;
using PixelDot2D.Combat.Weapons.Modules;
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using PixelDot2D.Items.Enums;
using PixelDot2D.Items.Inventory;
using PixelDot2D.ModularCharacter;
using PixelDot2D.ModularCharacter.Passives.States;
using PixelDot2D.ModularCharacter.Passives.States.Executions;
using PixelDot2D.Shared;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "[Shared] Modular ModularExecution YourCustomExecution",
    menuName = GameStatics.M_MODULAR_CHARACTER_MODULAR_PASSIVES_EXECUTION_PATH + "/[Shared] ModularExecution YourCustomExecution",
    order = (int)Enum_GameIndexOrders.ModularCharacter_Modular_Passives_Execution_Index
)]
public class SO_Shared_ModularExecution_CustomSharedExecution : Base_SO_ModularExecution
{
    #region Fields
    [SerializeField] private Data_Shared_ModularExecution_CustomSharedExecution _data = new();
    #endregion

    #region MonoBehaviour
    //=========================================================================
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_State_ModularExecution CreateRuntimeInstance(Base_State_Passive passive, bool enter)
    {
        return GetRuntimeInstance<State_Shared_ModularExecution_CustomSharedExecution, Base_State_Passive>(passive, enter);
    }
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    #endregion
}

[System.Serializable]
public class Data_Shared_ModularExecution_CustomSharedExecution : Base_Data_ModularExecution
{
    #region Fields
    [SerializeField] private uint _goldToLoseOnDamageTaken;
    [SerializeField] private SO_MultiWeaponizedModule_BluePrint _weaponToExecuteOnDamageTaken;
    [SerializeField] private float _durationOfWeaponOnDamageTaken;
    [SerializeField] private bool _loseItemInInventoryOnDamageTaken;

    public uint m_GoldToLoseOnDamageTaken => _goldToLoseOnDamageTaken;
    public float m_DurationOfWeaponOnDamageTaken => _durationOfWeaponOnDamageTaken;
    public bool m_LoseItemInInventoryOnDamageTaken => _loseItemInInventoryOnDamageTaken;
    public SO_MultiWeaponizedModule_BluePrint m_WeaponToExecuteOnDamageTaken => _weaponToExecuteOnDamageTaken;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public Data_Shared_ModularExecution_CustomSharedExecution() : base()
    {
        _goldToLoseOnDamageTaken = 1000;
        _weaponToExecuteOnDamageTaken = null;
        _durationOfWeaponOnDamageTaken = 1.0f;
        _loseItemInInventoryOnDamageTaken = true;
    }
    #endregion
}

public class State_Shared_ModularExecution_CustomSharedExecution : Base_State_ModularExecution
{
    #region Fields
    private float _currentTime;
    private WeaponManager _weapon;
    private Shared_ValidCharacterData _validCharacterData;
    private Data_Shared_ModularExecution_CustomSharedExecution _data;

    private const float _PARKED = -1.0f;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public State_Shared_ModularExecution_CustomSharedExecution() : base()
    {
        _data = null;
        _currentTime = _PARKED;
    }
    //=========================================================================
    public override string GetDescription()
    {
        return string.Empty;
    }
    //=========================================================================
    public override void ReEnter()
    {
        _weapon.ResetWeaponGates();
        _currentTime = _PARKED;
    }
    //=========================================================================
    public override void Reset()
    {
        _weapon.ResetWeaponGates();
    }
    //=========================================================================
    public override void OnRecycle()
    {
    }
    //=========================================================================
    public override void OnDuplicateApplication()
    {
    }
    //=========================================================================
    protected override void OnStart(Base_State_Passive owner)
    {
    }
    //=========================================================================
    public override void OnDamageTaken(DamageData damageData)
    {
        _currentTime = _data.m_DurationOfWeaponOnDamageTaken;
        _validCharacterData.m_Currency.ICurrency_GetCurrency().RemoveCurrency(Enum_Currency.Gold, _data.m_GoldToLoseOnDamageTaken);

        if (_data.m_LoseItemInInventoryOnDamageTaken)
        {
            int stackCount;
            InventoryManager inventory = _validCharacterData.m_Inventory.ICharacterInventory_GetCharacterInventory().GetInventory();

            for (int i = 0; i < inventory.GetInventorySize(); i++)
            {
                stackCount = inventory.GetStackCount(i);

                if (stackCount > 0)
                {
                    inventory.RemoveItem(i);
                    break;
                }
            }
        }
    }
    //=========================================================================
    public override void Enter(Base_SO_State data)
    {
        _data = UnwrapData<Data_Shared_ModularExecution_CustomSharedExecution>(data);

        if (_data == null)
        {
            return;
        }

        _validCharacterData = SharedAssemblyValidator.IsCharacterValid(m_Owner.m_Character);

        if (_validCharacterData.m_Character == null)
        {
            return;
        }

        _weapon = new();
        _weapon.Init
        (
            _validCharacterData.m_Weaponizable,
            _validCharacterData.m_Character.IModularCharacter_GetOrigin().transform,
            _data.m_WeaponToExecuteOnDamageTaken.m_BluePrints.Length
        );

        _weapon.CreateWeapons(_data.m_WeaponToExecuteOnDamageTaken);
    }
    //=========================================================================
    public override void Exit()
    {
        _weapon.CancelAllWeaponTasks();
    }
    //=========================================================================
    public override void Destroy()
    {
        _weapon?.Destroy();
    }
    //=========================================================================
    public override void Update(float deltaTime, float timeScale = 1)
    {
    }
    //=========================================================================
    public override void FixedUpdate(float deltaTime, float timeScale = 1)
    {
        bool shouldExecute = _currentTime > _PARKED;

        _weapon.FixedUpdate(deltaTime, shouldExecute, timeScale);

        if (_currentTime > _PARKED)
        {
            _currentTime -= deltaTime * timeScale;

            if (_currentTime <= 0.0f)
            {
                _currentTime = _PARKED;
            }
        }
    }
    #endregion
}
```



> [!NOTE]
> **Combined `using` Directives:** The `using` statements above include every namespace required across all three classes (`SO_`, `Data_`, and `State_`) so you can paste the entire block into a single file and compile immediately. If you split each class into its own `.cs` file, your IDE will safely clean up any unused directives per file.








