# Item IDs (`Base_SO_ItemID`)

`Base_SO_ItemID` bridges a top-level category from `Enum_ItemCategories` to a category-specific item enum inside an `SO_ItemBlueprint`. This "one class per category" architecture prevents massive monolithic item enums, keeps Inspector dropdowns clean for designers, and allows `ItemLibrary` to organize and resolve every item safely via `Category -> ID`.

> [!NOTE]
> For deeper implementation details, inspect `Base_SO_ItemID.cs`, `Enum_Items_Consumables_Flasks.cs`, and `SO_ItemID_Consumables_Flasks.cs` directly to view their full C# XML documentation.

> [!CAUTION]
> **Mandatory Blueprint Component:** While behavior components and requirements are optional on an `SO_ItemBlueprint`, an assigned `Base_SO_ItemID` is **mandatory**. `SO_ItemBlueprint` halts execution with an error if its ID is missing, and `ItemLibrary` validates and rejects null identifiers on `Awake`.

## Assembly Placement & Designer Isolation

* **Top-Level Category (`Enum_ItemCategories`):** Must be registered inside the framework's `Enum_ItemCategories.cs` (appended strictly to the bottom—see [ItemCategories](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/ItemCategories.md)).
* **Sub-Category Enum & Concrete ID Class:** Your category-specific enum (e.g., `Enum_Items_Gear_Boots`) and concrete `Base_SO_ItemID` subclass can live **anywhere**, including outside the framework inside your own `.asmdef`.
* **Focused Designer Dropdowns:** Because each concrete `Base_SO_ItemID` subclass hardcodes its parent category in `GetCategory()`, designers only see the localized sub-enum in the Inspector (e.g., `Boots_Of_*`) instead of every item in the project.

## Adding a Custom Category & Item ID

1. Append your new category to the bottom of `Enum_ItemCategories.cs` (and register it in `EquipmentManager._equipmentCategories` if it is equippable gear—see [EquipmentManager](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/EquipmentManager.md)).
2. Create a localized sub-enum and a concrete `Base_SO_ItemID` subclass in your project assembly:

```csharp
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Items.Components;
using PixelDot2D.Items.Enums;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Gear - Boots ID",
    menuName = GameStatics.M_ITEM_IDS_PATH + "/[Custom] Boots ID",
    order = (int)Enum_GameIndexOrders.Item_IDs
)]
public class DocumentationExample : Base_SO_ItemID
{
    #region Fields
    [SerializeField] private Enum_Items_Gear_Boots _ID;
    #endregion

    #region MonoBehaviour
    //=========================================================================

    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override int GetCategory()
    {
        return (int)Enum_ItemCategories.YourCustomCategory;
    }
    //=========================================================================
    public override int GetID()
    {
        return (int)_ID;
    }
    #endregion
}

public enum Enum_Items_Gear_Boots
{
    Boots_Of_Speed,
    Boots_Of_Leather,
    Boots_Of_Traveling,
}
```

> [!TIP]
> **Automatic Creation Hub Discovery:** Using `GameStatics.M_ITEM_IDS_PATH` with the `/[Custom]` prefix automatically registers your custom ID ScriptableObject in the Creation Hub. Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub** to generate the asset and assign it to your `SO_ItemBlueprint` assets.


