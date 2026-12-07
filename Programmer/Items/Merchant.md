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
using PixelDot2D.Items;
using PixelDot2D.Items.ScriptableObjects;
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

