# Item Blueprint (`SO_ItemBlueprint`)

`SO_ItemBlueprint` is the foundational ScriptableObject configuration for every item in the framework. It pairs UI/economy metadata (`Data_Item`) with modular behavior components and usage requirements, and is consumed directly by [CharacterInventory](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/CharacterInventory.md) when equipping or using items.

> [!NOTE]
> If you wish to inspect or extend the blueprint lifecycle, open `SO_ItemBlueprint.cs` directly to view its full C# XML headers and commented methods.

## Architecture & Composition

* **Modular Component Stacking:** Rather than hardcoding item archetypes, `SO_ItemBlueprint` composes reusable `Base_SO_ItemComponent` modules in any order. For example, stacking `SO_ItemComponent_ModifyStatMax` with `SO_ItemComponent_PassiveModifier` builds aura-emitting gear, while pairing `SO_ItemComponent_ModifyStatCurrent` and `SO_ItemComponent_PassiveModifier` creates multi-effect potions with temporary debuffs.
* **Requirement Validation:** Attach `Base_SO_ItemRequirement` modules to gate item usage or equipping behind custom character conditions without modifying core framework classes.
* **Metadata & UI Payload (`Data_Item`):** Houses `m_ItemData` (`Data_Item`), which stores the item's name, description, icon, quality tier, stack rules, and merchant pricing—allowing UI systems (see [Inventory](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/Inventory.md)) to render item details without coupling to gameplay logic.

## Extending Items Without Modifying Core Code

You do not need to edit `SO_ItemBlueprint.cs` to add new item behaviors, IDs, or conditions. Instead, subclass the framework's decoupled extension points:
* **Item Behaviors (`Base_SO_ItemComponent`):** Add custom on-use, equip, or revert effects (see `ItemComponents.md`).
* **Usage Conditions (`Base_SO_ItemRequirement`):** Add custom validation gates before an item can be used or equipped.
* **Serialization Identifiers (`Base_SO_ItemID`):** Define category-scoped item IDs for save/load resolution.

