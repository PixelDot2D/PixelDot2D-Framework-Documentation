# Merchant Manager

The **Merchant Manager** (`MerchantManager`) is a standalone, engine-agnostic C# class inside the `Items` assembly (`PixelDot2D.Items`) that orchestrates item purchasing, selling, multi-currency validation, and buy-back buffers. Despite its name, `MerchantManager` is **not a singleton**—it is a `[System.Serializable]` plain C# structure designed to be composed directly into NPCs, vending stations, chests, UI controllers, or headless unit tests without `MonoBehaviour` overhead.

## Architecture & Core Capabilities

* **Plain C# Composition:** Because it is decoupled from Unity's scene lifecycle, you can instantiate multiple independent merchant instances across the scene, swap their stock profiles at runtime, or run automated transactions in headless pipelines.
* **Separation of Value & Stock:** Base item vendor pricing is configured on each item's `SO_ItemBlueprint`, while a merchant's available inventory, stock limits, and custom price overrides or multipliers are driven by its assigned `SO_MerchantTable` ScriptableObject.
* **Transactional Safety & Multi-Currency:** Ships with built-in atomic validation across `InventoryManager` and `Currency` containers—verifying funds and inventory slot capacity before committing items, deducting/adding multi-currency denominations, or rolling back safely on failure.
* **Volume-Scaled Buy-Back Buffer:** Tracks sold items in a buy-back history so players can repurchase liquidated items (including partial stack quantities) at scaled prices.
* **World Interaction Contract (`IMerchant`):** When hosting `MerchantManager` on a scene object, implement `PixelDot2D.Items.Interfaces.IMerchant` so interaction rays, physics overlaps, and UI controllers can query and trade with any merchant uniformly.

## Initialization & Stock Assignment

Instantiate `MerchantManager` during your host component's initialization lifecycle (`Awake` or `Start`) and assign its starting `SO_MerchantTable` via `UpdateMerchantTable(...)`:

```csharp
using PixelDot2D.Items.Merchant;
using UnityEngine;

public class MerchantHostExample : MonoBehaviour
{
    #region Fields
    [SerializeField] private SO_MerchantTable _startingTable = null;
    private MerchantManager _merchant = null;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Awake()
    {
        _merchant = new MerchantManager();
        _merchant.UpdateMerchantTable(_startingTable);
    }
    #endregion
}
```

> [!TIP]
> **Runtime Stock Swapping:** Calling `_merchant.UpdateMerchantTable(newTable)` can be done at any point during gameplay—such as refreshing inventory on a day/night cycle, unlocking tier upgrades after a quest, or cycling rotating shop stock—without recreating the `MerchantManager` instance.










## Public API

> [!NOTE]
> **Inspector Debugging:** Because `MerchantManager` is marked `[System.Serializable]`, declaring `[SerializeField] private MerchantManager _merchant;` on your host `MonoBehaviour` exposes the active `SO_MerchantTable`, the live `_buyBackInventory` slots, and an editor-only `_debugMerchantView` directly in the Unity Inspector for runtime inspection.

### Table Configuration & Queries

---
```csharp
public void UpdateMerchantTable(SO_MerchantTable newTable);
```
> Assigns or hot-swaps the active `SO_MerchantTable` profile driving the merchant's available stock and pricing.
---
```csharp
public int GetMerchantSlotCount();
```
> Returns the total number of product slots configured in the merchant's active `SO_MerchantTable`. Use this to bound UI slot generation loops.
---
```csharp
public Data_MerchantItem GetMerchantItemData(int slot);
```
> Retrieves the `Data_MerchantItem` payload (item blueprint, stack count, and multi-currency cost) at `slot`. Incoming indices are safely clamped within `[0, GetMerchantSlotCount() - 1]`.
---
```csharp
public InventoryManager GetBuyBackInventory();
```
> Exposes the underlying `InventoryManager` housing the merchant's buy-back buffer so UI controllers can query slot contents and stack counts directly.
---

### Commercial Transactions & Buy-Back

---
```csharp
public bool BuyItem(InventoryManager targetInventory, Currency currency, int merchantSlot);
```
> Validates destination inventory space and multi-currency funds before transferring the item stack at `merchantSlot` into `targetInventory` and debiting `currency`. Returns `true` if the purchase succeeded; otherwise `false` without mutating either container.
---
```csharp
public void SellItem(InventoryManager inventory, int inventorySlot, Currency currency, Enum_CurrencyMissingAction action);
```
> Liquidates the item stack at `inventorySlot`, credits `currency` with the item's `m_MerchantSellCost` multiplied by the stack count, removes the item from `inventory`, and records it in the buy-back buffer. If the buy-back buffer is full, it acts as a circular queue and overwrites the oldest entry.
---
```csharp
public bool BuyBackItem(InventoryManager targetInventory, Currency currency, int slot);
```
> Validates destination inventory space and volume-scaled sell value before recovering the item stack at `slot` from the buy-back buffer into `targetInventory` and debiting `currency`. Returns `true` if the recovery succeeded; otherwise `false`.
---









## Polling Merchant Data for UI

Because `MerchantManager` is decoupled from UI components, your shop interface only needs to query `GetMerchantSlotCount()` and `GetMerchantItemData(slot)` to extract everything required to render a listing—including the item blueprint, `Data_Item` display metadata, stack volume, and multi-currency cost dictionary:

```csharp
using PixelDot2D.Items.Components;
using PixelDot2D.Items.Enums;
using PixelDot2D.Items.Inventory;
using PixelDot2D.Items.Merchant;
using System.Collections.Generic;
using UnityEngine;

public class MerchantHostExample : MonoBehaviour
{
    #region Fields
    [SerializeField] private SO_MerchantTable _startingTable = null;
    private MerchantManager _merchant = null;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Awake()
    {
        _merchant = new MerchantManager();
        _merchant.UpdateMerchantTable(_startingTable);
    }

    //=========================================================================
    private void GetItem()
    {
        Data_MerchantItem item = _merchant.GetMerchantItemData(0);

        Dictionary<Enum_Currency, uint> cost = item.m_Cost;
        SO_ItemBlueprint itemBlueprint = item.m_Item;
        Data_Item itemData = itemBlueprint.m_ItemData;
        int stackCount = item.m_StackCount;
    }
    #endregion
}
```

> [!TIP]
> **Rendering Slots & Buy-Back Buffers:** For a complete example of binding `Data_Item` fields (icon, name, description, quality, stack text, and currency dictionaries) to UI slot prefabs—or rendering `GetBuyBackInventory()`—refer to [Minimal Inventory Setup](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/Inventory.md#minimal-inventory-setup-testing--isolation).

## Headless Merchant Pipeline Tester

The framework includes a headless simulator scene under **`PixelDot2D -> Items -> Demos -> Merchant Demo`**. The scene contains no visuals or extra scene objects—just a single pipeline tester component designed to exercise the core merchant logic directly in the Inspector:

1. **Adjust Currency:** Tweak the serialized `Currency` values manually in the Inspector to test affordability and multi-currency edge cases.
2. **Trigger Transactions:** Toggle the serialized action checkboxes (`_buyFromMerchant`, `_sellToMerchant`, etc.) during Play Mode to execute transactions (`_merchantInventorySlot` targets items directly by their index inside the active `SO_MerchantTable` array).
3. **Inspect Live State:** Watch the target `InventoryManager`, `Currency` ledger, and `_buyBackInventory` buffer update live in the Inspector.

> [!WARNING]
> **Inspector Drag-and-Drop Rules:** When manually dragging items into serialized inventories inside the tester scene, always set **Stack Count > 0** when adding an item and reset **Stack Count to 0** when clearing a slot. The framework never mutates slots this way at runtime, and skipping this step can cause unintended behavior.

