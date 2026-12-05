# Item Categories (`Enum_ItemCategories`)

`Enum_ItemCategories` defines the top-level classification buckets for every item in the framework. Dividing items into modular categories prevents monolithic enum bloat and powers the framework's lightweight binary serialization strategy.

> [!NOTE]
> For deeper implementation details, inspect `Enum_ItemCategories.cs` directly to view its full C# XML documentation.

## Extending `Enum_ItemCategories`

Always append new entries strictly to the bottom of the enum, using structural prefixes (`Consumables_`, `Tokens_`, `Gear_`) to keep related groups visually organized in the Inspector.

```diff
  public enum Enum_ItemCategories
  {
      // ...
      Gear_Helms,
      Gear_Chests,
      Gear_Leggings,
+     Gear_Rings,
+     Tokens_QuestProgress_Locations,
  }
```

> [!CAUTION]
> **Never Reorder or Insert Mid-List:** Do not change existing integer assignments or insert new categories above existing entries. Reordering values shifts underlying integer indices and will corrupt existing save files.

> [!IMPORTANT]
> **Equipment Registration Sync:** Whenever you add a new `Gear_*` category, you must also register it in `_equipmentCategories` inside [EquipmentManager](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/EquipmentManager.md), or `CharacterInventory` will treat the gear as a consumable.

## Lightweight Binary Serialization

When persisting inventories through `SaveAndLoadManager`, the framework avoids heavy object serialization by writing only **two primitive integers** per item slot:
1. **Category Index (`int`):** The underlying integer value of `Enum_ItemCategories`.
2. **Item ID (`int`):** The unique item identifier within that category.

On load, the scene's **Item Library** resolves both integers back into the concrete `SO_ItemBlueprint` reference, keeping save footprints minimal and eliminating runtime serialization overhead.

## Token Categories & Headless Quest Tracking

`Tokens_*` categories act as abstract data buckets for crafting resources, currencies, kill counters, and story progression flags.

* **Zero Consumption Cost:** Tokens have no active on-use behavior; set `m_ConsumeStackCountOnUse` to `0` on their `Data_Item` configuration.
* **Headless Progression Storage:** Because `InventoryManager` does not require a UI, you can attach a hidden `InventoryManager` instance to track quest states (e.g., adding a `Tokens_Resources_Ore` or `Visited_Lost_Island` token item). Saving and loading that `InventoryManager` automatically persists quest progress out of the box.
