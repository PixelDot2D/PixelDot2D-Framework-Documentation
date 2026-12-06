# Loot Table Processor

The Drop Table system delegates probability distribution directly to the Unity Inspector rather than relying on weight-based math or item-quality awareness in code. Drop tables function as blind, stackable containers that hold entries—such as filler items, prize items, or nested sub-tables—and randomize across each layer to produce complex drop curves visually in the editor.

Evaluation is driven by a lightweight, reusable C# processor class that can be invoked from any gameplay system (such as enemies, chests, or destructibles) and natively integrates with the inventory architecture.

> [!NOTE]
> For Inspector configuration and stacking workflows, refer to the Designer documentation.




## Architecture & Evaluation Lifecycle

Under the hood, each `SO_LootTable` defines an ordered array of loot entries, where each entry wraps a nested array of `LootReward` definitions (`_name`, `_minStackCount`, `_maxStackCount`, and `_item` `SO_ItemBlueprint`). Because entries can reference nested reward pools or sub-tables, designers can dilute common drops with filler tiers while layering rare jackpot pools—without custom weighting math in code.

### Sequential Priority & Short-Circuiting
`LootTableProcessor` evaluates entries sequentially starting from index `0`:
* **Hard Cap Exit:** If preceding entries pass their roll checks and reach `_maxLootDrops`, evaluation short-circuits immediately and exits the loop.
* **Order Matters:** Entries placed earlier in the array have first claim on available drop slots, while entries near the bottom act as fallback or survival-probability drops that only evaluate if earlier rolls fail.

### Deterministic & Difficulty-Scaled Sub-Tables
Drop tables do not have to be selected randomly. Because `UpdateLootTable(SO_LootTable)` accepts any table asset directly at runtime, gameplay scripts can swap or target specific sub-tables deterministically—such as stepping up to higher-tier `SO_LootTable` assets as enemy level, zone difficulty, or world state escalates.

> [!NOTE]
> You can inspect a live setup under **PixelDot2D -> Items -> Demos -> Item Demos** using the **Loot Table Pipeline Tester**, which exposes a roll toggle to test how filler tiers and nested jackpot pools evaluate in real time.





## Runtime Evaluation & Inventory Pipeline

`LootTableProcessor` is a decoupled, plain C# evaluator that pre-warms its internal buffers once and evaluates `SO_LootTable` assets with zero per-roll heap allocations. Rather than storing inventory state itself, the processor resolves nested table layers into a caller-owned `List<LootReward>` buffer, which can then be transferred directly into any [`InventoryManager`](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/Inventory.md) instance.

### Typical Use Cases
* **Dynamic Enemy Drops:** Rolling loot tables on entity defeat and populating spatial drop containers or world pickups.
* **Chests & World Containers:** Generating randomized stash contents on interaction or initialization.
* **Runtime Difficulty & Event Scaling:** Hot-swapping `SO_LootTable` references mid-session to adapt drops to difficulty tiers or active world modifiers.

### Complete Integration Example

The following `LootTableExample` component demonstrates the full pipeline: binding an `SO_LootTable`, evaluating drops into a staging `InventoryManager`, and transferring the resolved items into a target `IInventory` holder (such as a chest or player).

```csharp
using PixelDot2D.Core.Extensions;
using PixelDot2D.Items.Interfaces;
using PixelDot2D.Items.Inventory;
using PixelDot2D.Items.LootTables;
using System.Collections.Generic;
using UnityEngine;

public class LootTableExample : MonoBehaviour
{
    #region Fields
    [SerializeField] private bool _rollDroppedLoot = false;
    [Header
    (
        "Loot table can be changed during run time " +
        "\nand will be automatically swapped when Roll Dropped " +
        "Loot is set to true."
    )]
    [SerializeField] private SO_LootTable[] _lootTable;
    [SerializeField] private InventoryManager _droppedItemsInventory;
    [SerializeField] private GameObject _targetInventoryObject;

    [SerializeField] private InventoryManager _targetInventory;
    private LootTableProcessor _lootProcessor;
    private List<LootReward> _droppedLoot;

    private int _PRE_WARM_SIZE = 1;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Start()
    {
        _lootProcessor = new();
        _droppedItemsInventory = new();
        _droppedLoot = new(_PRE_WARM_SIZE);
        _droppedItemsInventory.Init(_PRE_WARM_SIZE);

        if (_targetInventoryObject.TryGetComponent(out IInventory inventory))
        {
            _targetInventory = inventory.IInventory_GetInventory();
        }
    }
    //=========================================================================
    private void FixedUpdate()
    {
        if (_rollDroppedLoot)
        {
            _rollDroppedLoot = false;

            if (_lootTable == null)
            {
                return;
            }

            FillDroppedInventoryItems();
        }
    }
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    private void FillDroppedInventoryItems()
    {
        _lootProcessor.UpdateLootTable(_lootTable.GetRandom());
        _lootProcessor.GetLootDrops(ref _droppedLoot);

        _droppedItemsInventory.TryAddRewards(_droppedLoot, true, true);

        _targetInventory.ClearInventory();
        _targetInventory.AdjustInventorySize(_droppedItemsInventory.GetInventorySize());

        _targetInventory.TryMoveAllItems(_droppedItemsInventory);
    }
    #endregion
}
```



> [!TIP]
> Calling `ClearInventory` and `AdjustInventorySize` on `_targetInventory` is only used here to reset and match a dynamic container (such as a chest) for demonstration purposes. If you omit resizing—for example, when transferring rewards directly into a fixed-size player inventory—`TryMoveAllItems` safely transfers only what fits into the available slots.

