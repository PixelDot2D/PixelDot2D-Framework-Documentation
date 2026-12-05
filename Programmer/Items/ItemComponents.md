# Item Components (`Base_SO_ItemComponent`)

`Base_SO_ItemComponent` defines the modular actions executed when an `SO_ItemBlueprint` is used, equipped, or unequipped. `SO_ItemBlueprint` iterates sequentially through its attached component array, letting designers combine reusable behaviors in any order without modifying core framework code.

> [!NOTE]
> For deeper implementation details, inspect `Base_SO_ItemComponent.cs` and `SO_ItemComponent_PassiveModifier.cs` directly to view their full C# XML documentation.

## Stateless Design & Passive Delegation

* **Strictly Stateless:** Item components are shared ScriptableObject assets and must never store per-character runtime state.
* **Delegating Complex Lifecycles to Passives:** When an item requires ongoing timers, ticking logic, or complex runtime state, keep the `Base_SO_ItemComponent` lightweight and delegate the work into a custom passive via `ModularCharacterPassiveManager` (see [Passives](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/ModularCharacter/Passives.md)). Pairing `SO_ItemComponent_PassiveModifier` with custom passives allows the framework's built-in components to drive virtually any mechanic—from elemental immunities to swapping state machines (e.g., unarmed to sword stances or glide to hover).

## Built-in Component Archetypes

* **`SO_ItemComponent_ModifyStatCurrent`:** Modifies instant or current resource values (e.g., healing potions, mana restoratives).
* **`SO_ItemComponent_ModifyStatMax`:** Mutates baseline maximum stat thresholds (e.g., armor and stat-boosting gear).
* **`SO_ItemComponent_PassiveModifier`:** Applies or removes structural runtime passives (e.g., long-term flasks, dynamic status buffs, or stance swaps).

## Lifecycle Hooks (`Apply` & `Revert`)

* **`Apply(ModularCharacterController character)`:** Invoked automatically once all `Base_SO_ItemRequirement` checks on the blueprint pass.
* **`Revert(ModularCharacterController character)`:** Invoked when an item's effects need to be stripped (such as unequipping gear). Implementing `Revert` is **optional**—leave it empty for one-shot consumables, or make it conditional (see `SO_ItemComponent_PassiveModifier.cs` for an example of conditional reversion).

## Creating a Custom Item Component

Subclass `Base_SO_ItemComponent` inside your own project assembly:

```csharp
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Items.Components;
using PixelDot2D.ModularCharacter;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Component - Custom Effect",
    menuName = GameStatics.M_ITEM_COMPONENTS_PATH + "/[Custom] Custom Effect",
    order = (int)Enum_GameIndexOrders.Item_Components
)]
public class SO_ItemComponent_CustomExample : Base_SO_ItemComponent
{
    #region Fields
    [SerializeField] private float _effectValue;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override void Apply(ModularCharacterController character)
    {
    }
    //=========================================================================
    public override void Revert(ModularCharacterController character)
    {
    }
    #endregion
}
```

> [!TIP]
> **Automatic Creation Hub Discovery:** Using `GameStatics.M_ITEM_COMPONENTS_PATH` with the `/[Custom]` prefix automatically surfaces your component inside the Creation Hub. Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub** to create instances and assign them to an `SO_ItemBlueprint`.

