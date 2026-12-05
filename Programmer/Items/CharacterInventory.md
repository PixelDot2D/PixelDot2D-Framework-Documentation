# Character Inventory

## Overview

`CharacterInventory` is a high-level orchestrator for a `ModularCharacterController`, wrapping and coordinating both an `InventoryManager` and an `EquipmentManager`.

Rather than duplicating storage or equipment logic, `CharacterInventory` bridges raw, decoupled item storage with character-specific gameplay rules. It validates entity requirements before routing item usage into either structural equipment slots or consumable stack consumption pipelines.

When hosting `CharacterInventory` on physical world entities (such as players or scene NPCs), implement `IInventory` on the character and return `GetInventory()` so external systems (such as chests, merchants, or interaction rays) can query or transfer items without coupling to concrete character scripts.

## Core Public API

> [!NOTE]
> **Full `InventoryManager` API Access:** `CharacterInventory` wraps around an internal `InventoryManager` instance and exposes its complete public API. Every slot manipulation, simulation, query, and cross-container transfer method documented in [InventoryManager](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/Inventory.md) is also available directly on `CharacterInventory` (or via `GetInventory()`), in addition to the character-specific usage and equipment methods below.




### 1. Item Usage & Consumption

---

```csharp
characterInventory.TryUseItem(int slot) // (2 Overloads)
characterInventory.TryUseItem(SO_ItemBlueprint item)
```
> Validates character requirements and executes item usage—prioritizing equipment slots first via `EquipmentManager.TryEquip` before falling back to consumable application (`SO_ItemBlueprint.ApplyNoRequirementCheck`) and stack deduction (`m_ConsumeStackCountOnUse`):
> * **Slot Index (`(int slot)`):** Clamps `slot` to active inventory bounds, checks that specific slot's stack count, equips or applies the item, and deducts the consumed quantity directly from that index.
> * **Global Blueprint (`(SO_ItemBlueprint item)`):** Scans the entire inventory via `HasItem(item, ...)` to verify aggregate stock, equips or applies the item, and drains the required stack count sequentially across matching slots.

---










### 2. Equipment Management

---

```csharp
characterInventory.UnEquipSlot(int slot) // (2 Overloads)
characterInventory.UnEquipSlot(Enum_ItemCategories slot)
```
> Unequips the item occupying the specified equipment category index or `Enum_ItemCategories` token, returning it to the inventory and reverting its applied effects. Safely short-circuits with no state changes if an invalid or non-equipment category ID (such as a potion category) is passed.

---

```csharp
characterInventory.UnEquipAllGear()
```
> Safely unequips all currently equipped gear across every equipment slot, returning items to the inventory and reverting their active effects.

---

```csharp
characterInventory.ClearEquippedGear()
```
> Destructively flushes all equipped gear slots to `null` without returning items to the inventory or calling `SO_ItemBlueprint.Revert`. Reserved strictly for full character rebuilds, profile save deserialization, or hard resets.

---












### 3. Queries & Sub-Manager Access

---

```csharp
characterInventory.GetInventory()
```
> Returns the underlying `InventoryManager` instance managed by this character for direct slot manipulation, transfers, and inventory UI polling.

---

```csharp
characterInventory.GetEquippedItem(int item) // (2 Overloads)
characterInventory.GetEquippedItem(Enum_ItemCategories item)
```
> Returns the equipped `SO_ItemBlueprint` in the specified equipment slot category (or `null` if empty or unrecognized in `_equipmentCategories`). Ideal for UI equipment slots and hover tooltips reading `Data_Item` details.

---

```csharp
characterInventory.HasGearSlotEquipped(Enum_ItemCategories category) // (2 Overloads)
characterInventory.HasGearSlotEquipped(int category)
```
> Returns `true` if an item is currently equipped in the specified equipment category slot; otherwise, returns `false`.

---


> [!NOTE]
> **Built-in Save System Integration:** `CharacterInventory` comes pre-hooked to work out-of-the-box with Core's save system. To persist any `CharacterInventory` instance, implement `ISaveableAndLoadable` on your owning class and forward each interface method directly to `CharacterInventory.ISaveableAndLoadable_*`. This Automatically saves Equipped gear as well.
> * **Item ID Requirement:** While items operate at runtime without a valid internal `ItemID`, a valid `ItemID` is mandatory for persistence. The framework never reads `ItemID` outside of saving/loading operations.
> * **Required Scene Prefab:** Whenever saving or loading inventories, the **Item Library** prefab (`PixelDot2D -> Items -> Prefabs -> Item Library`) must be present in the scene so serialized IDs can resolve back to `SO_ItemBlueprint` assets.

## Minimal CharacterInventory Setup (Testing & Isolation)

To spin up a `CharacterInventory` bound to a character controller for testing item consumption, equipment slots, and UI gear polling, use the setup below.

> [!IMPORTANT]
> **Valid `ModularCharacterController` Required:** You must pass an initialized, non-null `ModularCharacterController` into `_inventory.Init(controller, _startingSize)` so item requirements and stat/passive effects can resolve properly. For a pre-wired character template and Demo Scene Pipeline Tester, refer to [InventoryManager](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/Inventory.md#demo-scene-pipeline-tester).

> [!WARNING]
> **Inspector Manual Editing Rules:** Because `_inventory` is serialized for rapid drag-and-drop testing in the Inspector without runtime guards:
> * Whenever you drag an item blueprint into an Inspector slot, you **must** manually set its stack count greater than `0`.
> * Whenever you clear or delete an item from an Inspector slot, you **must** reset its stack count back to `0` to prevent unintended behavior.

```csharp
using PixelDot2D.Items.Components;
using PixelDot2D.Items.Enums;
using PixelDot2D.Items.Inventory;
using PixelDot2D.ModularCharacter;
using System.Collections.Generic;
using UnityEngine;

public class CharacterInventoryExample : MonoBehaviour
{
    #region Fields
    public CharacterInventory m_CharacterInventory => _inventory;

    [SerializeField] private CharacterInventory _inventory;
    [SerializeField] private int _startingSize = 10;
    [SerializeField] private bool _testUseItem = false;
    [SerializeField] private int _inventorySlotToTest;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Start()
    {
        ModularCharacterController yourReference = new();

        _inventory = new();
        _inventory.Init(yourReference, _startingSize);
    }
    //=========================================================================
    private void FixedUpdate()
    {
        if (_testUseItem)
        {
            _testUseItem = false;
            TestUseItem();
        }
    }
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    private bool TestUseItem()
    {
        return _inventory.TryUseItem(_inventorySlotToTest);
    }
    #endregion
}

public class CharacterGearUIExample : MonoBehaviour
{
    #region Fields
    [SerializeField] private CharacterInventoryExample _targetCharacterForUI;
    private CharacterInventory _characterInventory => _targetCharacterForUI.m_CharacterInventory;
    private Enum_ItemCategories _itemToDisplay;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    private void DisplaySlotOnUI(SO_ItemBlueprint itemToDisplay)
    {
        if (itemToDisplay == null)
        {
            return;
        }

        Data_Item itemData = itemToDisplay.m_ItemData;

        string itemName = itemData.m_Name;
        string description = itemData.m_Description;
        Sprite icon = itemData.m_Icon;
        Enum_ItemQuality quality = itemData.m_ItemQuality;
        Dictionary<Enum_Currency, uint> sellPrice = itemData.m_MerchantSellCost;
    }
    //=========================================================================
    private void DisplayGear()
    {
        DisplaySlotOnUI(_characterInventory.GetEquippedItem(_itemToDisplay));
    }
    #endregion
}
```


