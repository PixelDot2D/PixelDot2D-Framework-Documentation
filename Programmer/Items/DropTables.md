# Loot Table Processor

The Drop Table system delegates compound probability math directly to the Unity Inspector rather than relying on weighted tables or item-quality awareness in code. Drop tables are structured as layered, blind containers (`SO_LootTable` -> `LootChanceGroup` -> `LootReward`) that can be diluted with filler items and stacked with rare jackpot pools—multiplying probabilities across each layer visually in the editor.

Evaluation is driven by `LootTableProcessor`, a lightweight, reusable C# class that can be invoked from any gameplay system (such as enemies, chests, or destructibles) and natively integrates with the inventory architecture.

> [!NOTE]
> For Inspector configuration and stacking workflows, refer to the Designer documentation.

---

## Architecture & Evaluation Lifecycle

Rather than evaluating a flat list of weighted items, `SO_LootTable` compounds probabilities across multiple nested layers:

1. **Table Selection Layer:** Gameplay scripts can hold an array of `SO_LootTable` assets (selecting one at random via `_lootTable.GetRandom()`) or assign a specific sub-table deterministically based on enemy level, difficulty tier, or world state.
2. **Guaranteed Drops (`m_GuaranteedLootDrops`):** Evaluated first and added unconditionally before any RNG rolls occur. Guaranteed drops do not count toward `m_MaxLootDrops`.
3. **Sequential `LootChanceGroup` Array (`m_LootEntries`):** Evaluated sequentially from index `0` upward until `m_MaxLootDrops` is reached.
4. **Dual-Tiered Group RNG (`LootChanceGroup.GetItem()`):** Each `LootChanceGroup` runs two passes:
   * **Gatekeeper Pass:** Rolls `Random.value <= _lootChance` (`0.001` to `1.0`) to determine if the group triggers at all.
   * **Uniform Selection Pass:** If the gatekeeper succeeds, picks **one** `LootReward` uniformly at random from the group's internal `_lootEntries` array (`_lootEntries.GetRandom()`).

### Compound Probability & Short-Circuiting
* **Diluting Jackpot Pools:** Because a `LootChanceGroup` selects one `LootReward` uniformly after passing `_lootChance`, designers can set a low gatekeeper chance (such as `0.01`) and fill the group's array with common filler items alongside a single rare item—compounding the odds without custom math in code.
* **Hard Cap Exit:** As soon as successful `LootChanceGroup` rolls reach `m_MaxLootDrops`, `LootTableProcessor` immediately short-circuits and exits the loop. Entries placed near index `0` have first claim on drop slots, while entries near the bottom act as fallback or survival-probability drops that only evaluate if earlier groups fail their gatekeeper rolls.

> [!NOTE]
> You can inspect a live setup under **PixelDot2D -> Items -> Demos -> Item Demos** using the **Loot Table Pipeline Tester**, which exposes a roll toggle to test how filler tiers and nested jackpot pools evaluate in real time.


---

## Public API

---
```csharp
public void UpdateLootTable(SO_LootTable lootTable);
```
> Assigns or hot-swaps the active `SO_LootTable` configuration asset evaluated by the processor.
---
```csharp
public void GetLootDrops(ref List<LootReward> lootDrops);
```
> Clears `lootDrops`, appends all `m_GuaranteedLootDrops`, and sequentially rolls `m_LootEntries` until `m_MaxLootDrops` is reached. Logs an error and exits early if no `SO_LootTable` has been assigned via `UpdateLootTable`.
---

## Runtime Evaluation & Inventory Pipeline

`LootTableProcessor` is completely state-blind and holds no internal item buffers—it writes resolved `LootReward` entries directly into a caller-owned `List<LootReward>` to avoid per-roll heap allocations once pre-sized. Those rewards can then be passed straight into `InventoryManager.TryAddRewards`.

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









# Loot Table Processor

The Drop Table system delegates compound probability math directly to the Unity Inspector rather than relying on weighted tables or item-quality awareness in code. Drop tables are structured as layered, blind containers (`SO_LootTable` -> `LootChanceGroup` -> `LootReward`) that can be diluted with filler items and stacked with rare jackpot pools—multiplying probabilities across each layer visually in the editor.

Evaluation is driven by `LootTableProcessor`, a lightweight, reusable C# class that can be invoked from any gameplay system (such as enemies, chests, or destructibles) and natively integrates with the inventory architecture.

> [!NOTE]
> For Inspector configuration and stacking workflows, refer to the Designer documentation.

---
