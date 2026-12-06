
# Item Requirements (`Base_SO_ItemRequirement`)

`Base_SO_ItemRequirement` defines modular, reusable usage and equip conditions for an `SO_ItemBlueprint`. Instead of hardcoding prerequisite checks inside individual items, `SO_ItemBlueprint` evaluates every attached requirement before allowing consumption or equipment transactions.

> [!NOTE]
> For deeper implementation details, inspect `Base_SO_ItemRequirement.cs`, `SO_ItemRequirement_Stat.cs`, and `SO_ItemRequirement_Passive.cs` directly to view their full C# XML documentation.

## Architecture & Built-in Archetypes

* **Reusable Validation Assets:** A single requirement asset can be shared across any number of weapons, armor pieces, or consumables.
* **Stat Prerequisites (`SO_ItemRequirement_Stat`):** Validates character stat thresholds (e.g., minimum strength, intelligence, or current mana) before allowing item execution.
* **Passive & State Prerequisites (`SO_ItemRequirement_Passive`):** Evaluates active passives (including `MustNotHave` conditions). For example, consuming a mana potion can apply a temporary "Mana Sickness" passive that blocks subsequent potion usage until the debuff expires.
* **Non-Null Character Guarantee:** `CharacterInventory` requires a valid `ModularCharacterController` to operate, so `HasRequirement(ModularCharacterController character)` receives an initialized character reference without needing redundant null guards during standard execution.

## Creating a Custom Item Requirement

Subclass `Base_SO_ItemRequirement` inside your own project assembly and override `HasRequirement`:

```csharp
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Items.Components;
using PixelDot2D.ModularCharacter;
using PixelDot2D.ModularCharacter.Enums;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Component - Custom Requirement",
    menuName = GameStatics.M_ITEM_REQUIREMENT_PATH + "/[Custom] Custom Requirement",
    order = (int)Enum_GameIndexOrders.Item_Components
)]
public class SO_ItemRequirement_CustomExample : Base_SO_ItemRequirement
{
    #region Fields
    [SerializeField] private Enum_MechanicFlags _passiveRequirement;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override bool HasRequirement(ModularCharacterController character)
    {
        return character.HasPassiveType(_passiveRequirement);
    }
    #endregion
}
```

> [!TIP]
> **Automatic Creation Hub Discovery:** Using `GameStatics.M_ITEM_REQUIREMENT_PATH` with the `/[Custom]` prefix automatically registers your requirement ScriptableObject in the Creation Hub. Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub** to instantiate the asset and assign it to an `SO_ItemBlueprint`.
