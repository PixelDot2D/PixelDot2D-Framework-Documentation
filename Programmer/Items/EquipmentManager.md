# EquipmentManager

Manages runtime equipment slots and actively equipped gear profiles for a character as a tightly coupled subsystem encapsulated inside `CharacterInventory`.

> [!NOTE]
> **No Standalone Public API:** `EquipmentManager` is not exposed directly to gameplay scripts. All equipment actions, queries, and unequipping operations are routed through `CharacterInventory`—refer to [CharacterInventory.md](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/CharacterInventory.md) for the public API. For deeper architectural details and internal lifecycle hooks, inspect `EquipmentManager.cs` directly to view its full C# XML documentation and commented methods.

## Architecture & Lifecycle

* **Parent Dependency (`CharacterInventory`):** `EquipmentManager` is not a standalone component. It is encapsulated inside `CharacterInventory` and requires `Init(CharacterInventory)` to be invoked during `CharacterInventory.Init(...)` to guarantee unified data flow and transactional safety.
* **Inspector Debugging (`_debugEquipment`):** Exposes a read-only runtime snapshot in the Unity Inspector for diagnostic visibility. Its visual order does not reflect internal memory layouts, and modifying, resizing, or deleting entries in the Inspector will not alter live runtime data.

## Mandatory Maintenance: Registering Equipment Categories

The framework cannot automatically guess which categories in `Enum_ItemCategories` represent equippable gear versus standard consumables. Whenever you expand `Enum_ItemCategories` with new gear slots (such as rings, amulets, or weapons), you **must** manually register those categories inside `_equipmentCategories` in `EquipmentManager.cs`.

```csharp
private static readonly HashSet<int> _equipmentCategories = new()
{
    {
        (int)Enum_ItemCategories.Gear_Helms
    },
    {
        (int)Enum_ItemCategories.Gear_Chests
    },
    {
        (int)Enum_ItemCategories.Gear_Leggings
    }
    // Register any new Enum_ItemCategories gear entries here
};
```

> [!WARNING]
> **What Happens If You Forget to Register a Category:**
> 1. `EquipmentManager.TryEquip` rejects the item because its category is missing from `_equipmentCategories`.
> 2. `CharacterInventory.TryUseItem` falls back to treating the item as a standard consumable—immediately executing and draining its stack count (`m_ConsumeStackCountOnUse`) instead of placing it into an equipment slot.
