# Inventory Manager

## Overview

`InventoryManager` is a standalone, non-singleton C# class responsible for **internal slot management, atomic capacity simulation, and deterministic item transfers**. 

Rather than coupling directly to UI elements or specific gameplay entities, `InventoryManager` acts as a blind backend engine. Complex mutations (such as multi-stack distribution and cross-inventory transfers) first run a non-destructive simulation pass to verify available slot space before committing changes—guaranteeing atomic operations without partial state corruption. For example, adding 5 potions (max stack 5) into an inventory containing 3 potions in Slot 1 and 2 potions in Slot 2 first verifies total capacity, tops off Slot 1 to 5, and places the remaining 3 into Slot 2.

Because it has zero scene or UI dependencies, this single class powers [`CharacterInventory`](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/CharacterInventory.md), [`MerchantManager`](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/Merchant.md), [`CraftingStation`](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/Crafting.md) (including multi-source crafting), and loot drop tables, while exposing decoupled query methods for your UI pipeline to poll slot data on demand.

## Core Public API

> [!NOTE]
> `InventoryManager` exposes a comprehensive public API covering slot simulation, atomic transfers, stack manipulation, and UI queries. For deep edge-case behavior and parameter cross-references, inspect the XML documentation directly in `InventoryManager.cs`.






### 1. Slot Access & Swapping

---

```csharp
inventory.GetInventoryItemSlot(int slot)
```
> Returns the internal `InventoryItem` container at the specified index (returns `null` if empty). The `slot` index is automatically clamped between `0` and `_inventorySize - 1` to prevent out-of-bounds exceptions during UI polling.

---

```csharp
inventory.SwapSlots(int from, int to) // (3 Overloads)
inventory.SwapSlots(InventoryItem from, int to)
inventory.SwapSlots(InventoryItem from, InventoryItem to)
```
> Swaps item payloads (blueprints and stack counts) between two slots—supporting both internal index swaps and cross-container transfers (e.g., player inventory to chest). Preserves underlying `InventoryItem` memory references so UI bindings remain stable, clamps out-of-bounds indices, and uses index/unique-ID guards to short-circuit self-swaps and prevent item duplication exploits.

---

```csharp
inventory.SwapSlotItems(InventoryManager otherManager, int otherInventorySlot, int thisInventorySlot)
```
> Swaps item payloads across two distinct `InventoryManager` instances using zero-based slot indices. Automatically clamps both indices to their respective container bounds and routes through `SwapSlots(InventoryItem, int)` so UI references and self-swap protections remain intact.

---













### 2. Adding & Transferring Items

---

```csharp
inventory.TryAddItem(SO_ItemBlueprint item, int stackCount) // (5 Overloads)
inventory.TryAddItem(SO_ItemBlueprint item, int slot, int stackCount)
inventory.TryAddItem(InventoryManager otherManager, int otherInventorySlot)
inventory.TryAddItem(InventoryManager otherManager, int otherInventorySlot, int stackCount)
inventory.TryAddItem(InventoryManager otherManager, SO_ItemBlueprint item, int stackCount)
```
> Atomically inserts, merges, or transfers items into this container using a two-pass validation pipeline. Before mutating either inventory, it verifies source availability (`HasItem`) and simulates total destination capacity across partial stacks and empty slots (`HasSpaceForItem`)—aborting cleanly and returning `false` if the full payload cannot fit:
> * **Blueprint Overloads (`SO_ItemBlueprint`):** Either distributes `stackCount` across all available partial/empty slots sequentially (`(item, stackCount)`), or inserts/merges directly into a clamped target `slot` if empty or matching the blueprint without exceeding max stack limits (`(item, slot, stackCount)`).
> * **Cross-Manager Overloads (`InventoryManager`):** Extracts an entire slot stack, a specific quantity from an index, or a global aggregate quantity harvested sequentially across all slots of `otherManager`—allocating into this container and purging the exact transferred counts from the source via `TryRemoveStackCountNoGuards`.

---

```csharp
inventory.TryMoveAllItems(InventoryManager otherInventory)
```
> Iterates sequentially across every slot in `otherInventory`, attempting to merge and transfer all valid item stacks into this manager (ideal for "Take All" or "Deposit All" UI actions). Evaluates **per-slot atomicity**: each non-empty source slot is simulated via `TryAddItem(SO_ItemBlueprint, int)` and purged from `otherInventory` via `TryRemoveStackCountNoGuards` if it fits—so earlier transferred slots remain committed even if later slots fail due to capacity limits.

---

```csharp
inventory.TryStackItems(InventoryManager otherInventory)
```
> Consolidates and transfers scattered items from `otherInventory` into this manager by grouping source totals per unique `SO_ItemBlueprint` (ideal for "Restock" or "Smart Merge" UI actions). Operates **atomically per item type**: if this container cannot fit the entire aggregated sum of a specific item blueprint, that item type is skipped with zero changes to either container; otherwise, it packs the full combined quantity from index `0` onward and purges the source stacks.

---

```csharp
inventory.TryAddRewards(List<LootReward> lootRewards, bool clearInventory = true, bool resizeBeforeAdding = true)
```
> Ingests a collection of `LootReward` payloads (such as output from `LootTableProcessor` for enemy drops or chests) and distributes each reward into the container via `TryAddItem(SO_ItemBlueprint, int)`. When `clearInventory` is `true`, wipes existing slots prior to ingestion; when `resizeBeforeAdding` is `true`, automatically scales `_inventorySize` via `AdjustInventorySize` to match `lootRewards.Count` so rolled drops are not rejected due to slot count limits.

---












### 3. Queries & Inspection

---

```csharp
inventory.GetItem(int slot)
```
> Returns the `SO_ItemBlueprint` occupying the specified index (returns `null` if empty). Automatically clamps `slot` between `0` and `_inventorySize - 1` to keep out-of-bounds UI queries safe.

---

```csharp
inventory.GetStackCount(int slot)
```
> Returns the current item quantity stacked inside the specified slot, or `0` if the slot is vacant. Automatically clamps `slot` between `0` and `_inventorySize - 1`.

---

```csharp
inventory.HasItem(int slot, int stackCount) // (2 Overloads)
inventory.HasItem(SO_ItemBlueprint item, int stackCount)
```
> Verifies whether a slot or the entire container meets a minimum item quantity threshold:
> * **Slot Index (`(int slot, int stackCount)`):** Returns `false` if `stackCount <= 0`, clamps `slot` to valid bounds, and checks whether that specific slot holds at least `stackCount` items.
> * **Global Blueprint (`(SO_ItemBlueprint item, int stackCount)`):** Aggregates matching item counts sequentially across all slots and short-circuits immediately (`true`) once the running total reaches `stackCount`. Returns `false` for negative counts or insufficient totals.

---

```csharp
inventory.GetItemStackCount(SO_ItemBlueprint item)
```
> Performs a read-only sweep across all slots and returns the total combined stack count of `item` (or `0` if none are present).

---

```csharp
inventory.HasSpaceForItem(SO_ItemBlueprint item, int stackCount)
```
> Non-destructively simulates whether `stackCount` of `item` can fit across existing partial stacks and empty slots, short-circuiting and returning `true` the moment available capacity meets `stackCount` (returns `false` if `stackCount <= 0` or total capacity is insufficient).

---











### 4. Extracting & Removing Items

---

```csharp
inventory.TryTakeItem(int slot, int stackCount) // (3 Overloads)
inventory.TryTakeItem(SO_ItemBlueprint item, int stackCount)
inventory.TryTakeItem(InventoryManager otherInventory, SO_ItemBlueprint item, int stackCount)
```
> Atomically extracts or transfers specific item quantities with full overdraft and capacity validation:
> * **Slot Index (`(int slot, int stackCount)`):** Clamps `slot` to valid bounds, verifies the slot holds at least `stackCount`, subtracts the quantity (auto-clearing the slot if it hits `0`), and returns the extracted `SO_ItemBlueprint` (or `null` on failure).
> * **Global Blueprint (`(SO_ItemBlueprint item, int stackCount)`):** Scans sequentially from index `0` upward via `TryRemoveStackCount`, deducting quantities across multiple slots until `stackCount` is met and returning `true` on success.
> * **Cross-Manager Pull (`(InventoryManager otherInventory, SO_ItemBlueprint item, int stackCount)`):** Rejects self-transfers via `_uniqueID` check, verifies `otherInventory` holds the aggregate `stackCount`, simulates and allocates space in this container via `TryAddItem`, and purges the source items via `TryRemoveStackCountNoGuards`.

---

```csharp
inventory.TryRemoveItem(SO_ItemBlueprint item, int stackCount)
```
> Atomically removes a specific aggregate quantity of `item` across the container. First verifies global availability via `HasItem(item, stackCount)`—aborting (`false`) with zero partial deductions if the total is insufficient—before deducting sequentially across slots via `TryRemoveStackCountNoGuards`.

---

```csharp
inventory.RemoveAllItemsOf(SO_ItemBlueprint item)
```
> Unconditionally purges every slot matching `item` across the entire container regardless of stack count. Returns `true` if at least one matching slot was cleared, or `false` if none were found.

---

```csharp
inventory.RemoveFirstInstanceOfItem(SO_ItemBlueprint item)
```
> Scans linearly from index `0` upward and clears the very first slot matching `item` regardless of stack size, short-circuiting immediately (`true`) once found and leaving subsequent matching slots untouched.

---

```csharp
inventory.RemoveItem(int slot) // (2 Overloads)
inventory.RemoveItem(int slot, int stackCount)
```
> Clamps `slot` between `0` and `_inventorySize - 1` and removes items directly at that index without global validation—either wiping the entire slot (`(int slot)`) or deducting up to `stackCount` from that slot (`(int slot, int stackCount)`).

---

```csharp
inventory.ClearInventory()
```
> Unconditionally clears every slot across `_inventorySize` back to a vacant state without resizing the backing array. Ideal for respawns, container resets, or load-game initialization.

---

```csharp
inventory.TryRemoveStackCountNoGuards(SO_ItemBlueprint item, int stackCount)
```
> Performs a "best-effort" sequential drain of `item` across all slots without pre-checking `HasItem`. Short-circuits and returns `0` once `stackCount` is fully satisfied, or returns the remaining unfulfilled debt if the container runs out of matching items first.

---




### 5. Capacity & Lifecycle Management

---

```csharp
inventory.AdjustInventorySize(int newSize)
```
> Dynamically scales the active slot ceiling (`_inventorySize`) up or down (clamped to a minimum of `1` slot) without reallocating or shrinking the backing `_items` collection to avoid GC allocations. Short-circuits if `newSize` matches the current capacity, and immediately clears any trailing slots beyond the new ceiling when downsizing. Always query `GetInventorySize()` rather than inspecting the raw `_items` list length.

---

```csharp
inventory.GetInventorySize()
```
> Returns the true active slot capacity ceiling (`_inventorySize`) rather than the raw element count of the backing `_items` collection. Always poll this method in UI canvases, save systems, and external loops—because down-sizing preserves pooled array memory to avoid runtime GC allocations, the raw backing list count can be historically larger than the active gameplay limit.

---



> [!NOTE]
> **Built-in Save System Integration:** `InventoryManager` comes pre-hooked to work out-of-the-box with Core's save system. To persist any `InventoryManager` instance, implement `ISaveableAndLoadable` on your owning class and forward each interface method directly to `inventory.ISaveableAndLoadable_*`.
> * **Item ID Requirement:** While items operate at runtime without a valid internal `ItemID`, a valid `ItemID` is mandatory for persistence. The framework never reads `ItemID` outside of saving/loading operations.
> * **Required Scene Prefab:** Whenever saving or loading inventories, the **Item Library** prefab (`PixelDot2D -> Items -> Prefabs -> Item Library`) must be present in the scene so serialized IDs can resolve back to `SO_ItemBlueprint` assets.

---

## Minimal Inventory Setup (Testing & Isolation)

To spin up a standalone `InventoryManager` in a scene and poll slot data for UI rendering, implement `IInventory` on a `MonoBehaviour` using the setup below.

> [!NOTE]
> **Stateless Backend Container:** `InventoryManager` is a blind storage engine—it has no concept of equipping or using items. For item consumption, equipment slots, and character stat integration, refer to [CharacterInventory](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/CharacterInventory.md).

> [!WARNING]
> **Inspector Manual Editing Rules:** Because `_inventory` is serialized for rapid drag-and-drop testing in the Inspector without runtime guards:
> * Whenever you drag an item blueprint into an Inspector slot, you **must** manually set its stack count greater than `0`.
> * Whenever you clear or delete an item from an Inspector slot, you **must** reset its stack count back to `0` to prevent unintended behavior.

```csharp
using PixelDot2D.Items.Components;
using PixelDot2D.Items.Enums;
using PixelDot2D.Items.Interfaces;
using PixelDot2D.Items.Inventory;
using System.Collections.Generic;
using UnityEngine;

public class InventoryContainerExample : MonoBehaviour, IInventory
{
    #region Fields
    [SerializeField] private InventoryManager _inventory;
    [SerializeField] private int _startingSize = 10;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Awake()
    {
        _inventory = new();
        _inventory.Init(_startingSize);
    }
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public InventoryManager IInventory_GetInventory()
    {
        return _inventory;
    }
    #endregion
}

public class InventoryUIExample : MonoBehaviour
{
    #region Fields
    [SerializeField] private GameObject _containerObject;
    [SerializeField] private InventorySlotUI[] _uiSlots;
    private IInventory _targetInventory;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Start()
    {
        _targetInventory = _containerObject.GetComponent<IInventory>();
        DisplayAllItems();
    }
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    private void DisplayAllItems()
    {
        InventoryManager inventory = _targetInventory.IInventory_GetInventory();
        int inventoryCount = inventory.GetInventorySize();

        for (int i = 0; i < inventoryCount; i++)
        {
            DisplaySlotOnUI(inventory, i);
        }
    }
    //=========================================================================
    private void DisplaySlotOnUI(InventoryManager inventory, int slotIndex)
    {
        InventoryItem inventoryItem = inventory.GetInventoryItemSlot(slotIndex);

        if (inventoryItem == null || inventoryItem.GetItem() == null)
        {
            _uiSlots[slotIndex].ClearSlot();
            return;
        }

        SO_ItemBlueprint itemBlueprint = inventoryItem.GetItem();
        int stackCount = inventoryItem.GetStackCount(itemBlueprint);

        if (stackCount == 0)
        {
            _uiSlots[slotIndex].ClearSlot();
            return;
        }

        Data_Item itemData = itemBlueprint.m_ItemData;

        string itemName = itemData.m_Name;
        string description = itemData.m_Description;
        Sprite icon = itemData.m_Icon;
        Enum_ItemQuality quality = itemData.m_ItemQuality;
        string currentStackCount = $"{stackCount}/{itemData.m_MaxStackCount}";
        Dictionary<Enum_Currency, uint> sellPrice = itemData.m_MerchantSellCost;

        _uiSlots[slotIndex].SetSlot(icon, itemName, description, quality, currentStackCount, sellPrice);
    }
    #endregion
}

public class InventorySlotUI : MonoBehaviour
{
    #region nonMonoBehaviour
    //=========================================================================
    public void SetSlot(Sprite icon, string itemName, string description, Enum_ItemQuality quality, string stackText, Dictionary<Enum_Currency, uint> sellPrice)
    {
    }
    //=========================================================================
    public void ClearSlot()
    {
    }
    #endregion
}
```


> [!TIP]
> **Single-Check Empty Slot Detection & Ownership Safety:** `GetStackCount(SO_ItemBlueprint)` verifies blueprint entity-ID ownership before returning a count—safely returning `0` if the slot's blueprint is `null`, mismatched, or depleted. As a result, a single `stackCount == 0` check reliably detects empty or cleared slots without needing separate null checks on the blueprint. If you are polling by index rather than a cached `InventoryItem` reference, you can also call `inventory.GetStackCount(slotIndex)` directly for the same clamped, ownership-verified count in a single call.




### Demo Scene Pipeline Tester

The Items demo scene includes an interactive pipeline tester pre-bound to keyboard shortcuts for testing `CharacterInventory` and `BankInventory` transfers, stacking, equipment, and save/load flows at runtime. Press **`H`** at any time during Play Mode to print the full keybind reference to the Console.

| Key | Method | Key | Method |
| :--- | :--- | :--- | :--- |
| **`0`** | `TryAddItemToCharacterInventory` | **`1`** | `TryAddItemToBankInventory` |
| **`2`** | `TryAddItemToSlotForCharacterInventory` | **`3`** | `TryAddItemToSlotForBankInventory` |
| **`4`** | `DoesCharacterInventoryHaveItemWithStackCount` | **`5`** | `DoesBankInventoryHaveItemWithStackCount` |
| **`6`** | `RemoveItemFromCharacterInventoryCompletely` | **`7`** | `RemoveItemFromBankInventoryCompletely` |
| **`8`** | `TryRemoveItemFromCharacterInventory` | **`9`** | `TryRemoveItemFromBankInventory` |
| **`F1`** | `ClearCharacterInventory` | **`F2`** | `ClearBankInventory` |
| **`F3`** | `AdjustCharacterInventorySize` | **`F4`** | `AdjustBankInventorySize` |
| **`F5`** | `GetItemFromCharacterInventory` | **`F6`** | `GetItemFromBankInventory` |
| **`F7`** | `TryTakeItemFromSlotStackCountFromCharacterInventory` | **`F8`** | `TryTakeItemFromSlotStackCountFromBankInventory` |
| **`F9`** | `TryTakeItemStackCountFromCharacterInventory` | **`F10`** | `TryTakeItemStackCountFromBankInventory` |
| **`F11`** | `SwapCharacterInventorySlots` | **`F12`** | `SwapBankInventorySlots` |
| **`Z`** | `SwapCharacterAndBankInventorySlots` | **`X`** | `RemoveFirstInstanceOfItemForCharacterInventory` |
| **`C`** | `RemoveFirstInstanceOfItemForBankInventory` | **`V`** | `RemoveAllInstanceOfItemForCharacterInventory` |
| **`B`** | `RemoveAllInstanceOfItemForBankInventory` | **`N`** | `TryAddItemToBankInventoryFromCharacterInventory` |
| **`M`** | `TryAddItemToCharacterInventoryFromBankInventory` | **`F`** | `TryUseItemFromCharacterInventorySlot` |
| **`R`** | `TryUseItemFromCharacterInventory` | **`Q`** | `UnEquipArmorSlotFromCharacterInventory` |
| **`Y`** | `UnEquipAllArmorSlotsFromCharacterInventory` | **`I`** | `ClearEquipedGearFromCharacterInventory` |
| **`O`** | `MoveAllItemsFromPlayerToBank` | **`P`** | `MoveAllItemsFromBankToPlayer` |
| **`T`** | `StackAllItemsFromPlayerToBank` | **`J`** | `StackAllItemsFromBankToPlayer` |
| **`K`** | `SaveInventory` | **`L`** | `LoadInventory` |
| **`H`** | `HelperDisplayMethodsAndKeyBindsForUser` | | |



