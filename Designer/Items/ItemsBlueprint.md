# Item Blueprint

An **Item Blueprint** (`SO_ItemBlueprint`) is the core ScriptableObject that defines an item's identity, stack rules, usage requirements, and functional behavior when used or equipped through a **Character Inventory**. For details on how inventories process items under the hood, see the [Programmer Inventory Documentation](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/Inventory.md).

## Prerequisites & Setup

Every Item Blueprint relies on two essential pieces to function properly:

1. **Item ID (Required):** Every item must be assigned an **Item ID**. Internally, the system uses this ID to determine whether the item is equippable gear or a generic on-use/consumable item.
2. **Item Library Prefab (Save System):** Located at `PixelDot2D -> Items -> Prefabs -> Item Library Prefab`. Add this prefab to your scene if you are using Core's built-in save system so saved item IDs can resolve back to their ScriptableObject assets (you can safely omit this prefab if you are not using the built-in save system). The prefab exposes a single flat **All Items** array in the Inspector so you can drag and drop every Item Blueprint into one list without manually sorting them by category—at runtime, the system automatically indexes them into nested lookup tables for instant retrieval. It also includes an **Error Check All Items** button in the Inspector that validates every entry for a valid, unique Item ID, pings any misconfigured assets, and strips them out to keep the array clean (this validation tool is stripped from final builds, so run it periodically and before making a build).

> [!NOTE]
> When creating brand-new items, you must register their category and ID by following the rules in [Item Categories](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/ItemCategories.md) and [Item IDs](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/ItemIDs.md). Even though those guides live in the Programmer track, expanding an enum and creating a new category asset only takes a few lines. The framework uses enum-backed IDs instead of strings or heavy reflection so item saving and lookups stay fast and lightweight.

> [!WARNING]
> Because the runtime inventory is `[System.Serializable]` for easy Inspector debugging, you can drag an Item Blueprint directly into an inventory slot during testing. Whenever you do this manually in the Inspector, ensure the slot's stack count is set **greater than `0`** when an item is assigned, and reset to **`0`** if you clear the slot.

## Creating an Item Blueprint

You can create a standalone blueprint or generate a complete folder matrix using the Creation Hub. Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**.

### Single Asset Creation
Navigate to **Items -> Item Blueprint** inside the Creation Hub to generate a single `SO_ItemBlueprint` asset.

<img width="1056" height="737" alt="image" src="https://github.com/user-attachments/assets/d9488514-3b1d-4c30-a298-a216d1267b47" />

### Bulk Matrix Creation
Navigate to **Macros -> Items -> Bulk Creation -> Build Item Blueprint Matrix** to automatically scaffold a dedicated item folder containing three organized subfolders (`Components`, `ID`, and `Requirements`) alongside the `SO_ItemBlueprint` asset itself.

<img width="1062" height="740" alt="image" src="https://github.com/user-attachments/assets/1684a45b-1e69-4613-b4aa-6ad566de0b38" />

## Blueprint Overview & Capabilities

An Item Blueprint has no limit on how many **Item Requirements** or **Components** it can hold. Because Item Components can manipulate character stats and inject or swap Modular Character passives, an item can do virtually anything:

* Restore health or permanently increase max stats.
* Grant extra jumps or movement modifiers while equipped as gear.
* Completely overhaul combat or movement abilities—such as swapping an unarmed combo for a sword combo, or replacing an aerial buffer state with a glide state to unlock a new traversal mechanic.

> [!TIP]
> If you haven't explored how passives modify character states and stats, check out the [Designer Passives Guide](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/ModularCharacter/Passives.md) to see everything Item Components can tap into. You can also inspect working examples under `PixelDot2D -> Items -> SO -> Items` and test them live in `PixelDot2D -> Items -> Demos -> Items Demo`, which intentionally starts a Modular Character with a minimal blueprint so you can equip items to unlock dashes, wall climbing, and object pushing.

---
### SO_ItemBlueprint Parameters

<img width="940" height="1013" alt="image" src="https://github.com/user-attachments/assets/e237b996-85f2-4f25-83fd-a0fe3c2ef0b1" />

* **Name:** The display name of the item, exposed for programmers and UI pipelines.
* **Icon:** The sprite icon representing the item in UI slots and tooltips.
* **Quality:** The rarity or quality tier of the item, available for UI styling or custom game logic.
* **Consume Stack Count On Use:** The number of charges consumed each time the item is used (`0` to `n`). Setting this to `0` creates an infinite-use item—such as the included `PixelDot2D -> Items -> SO -> Items -> Potions -> Potion of Infinite Greater Health` asset. If the cost is greater than `1` (for example, requiring `3` Herb Leaves to heal `100` HP), the inventory automatically gathers charges across scattered slots—such as `1` leaf each in slots `1`, `2`, and `3`—and consumes all `3` as a **single** use (healing `100` HP once). If fewer than `3` exist across the entire inventory, usage is rejected. Equippable gear ignores this value and always consumes `1` stack count when equipped.
* **Max Stack Count:** The maximum number of copies that can occupy a single inventory slot before spilling over into a new available slot (for example, `Chest of Infinite Mana` uses a max stack count of `1`).
* **Merchant Sell Cost:** The base value of the item when sold by a player or calculated for vendor buyback. Merchants define their own selling prices per vendor rather than pulling from this field.
* **Description:** Flavor text or functional details exposed for programmers and UI tooltips.
* **Item Requirements:** An uncapped list of condition assets that must be satisfied before the item can be used or equipped. There is no limit to how many requirements you can stack, and no built-in duplicate restrictions—giving designers complete freedom over gating rules.
* **Components:** An uncapped list of effect assets executed when the item is used or equipped. Like requirements, you can combine as many components as needed to build complex multi-effect consumables or gear.
---





## Testing in the Items Demo

Open `PixelDot2D -> Items -> Demos -> Items Demo` to test Item Blueprints, equipment, and inventory interactions in a live scene. Select the **Inventory Pipeline Tester - Any Layer - Press H For Commands** GameObject in the Hierarchy to inspect its serialized test parameters (target Item Blueprints, slot indices, and stack counts), then enter Play Mode and use the hotkeys below:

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


