
# Drop Tables

Drop Tables connect directly to the Inventory system and let you build layered, probability-driven loot pools directly in the Unity Inspector—without having to calculate or rebalance complex weight math every time you add a new item.

Instead of managing a single flat table where adding one item shifts the percentages of everything else, Drop Tables organize loot into clear visual tiers:

- **Guaranteed Drops:** Always awarded when the table rolls, and **do not count** toward the maximum random drop limit.
- **Loot Entries (`LootChanceGroup`):** Probability buckets (such as *Common*, *Rare*, or *Boss Materials*) that each roll against their own drop chance.
- **Rewards (`LootReward`):** The pool of candidate items inside a Loot Entry. When a Loot Entry succeeds its roll, it selects **one** reward from its list before moving on to the next entry.



## Creating a Loot Table

Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**, then navigate to **Items -> Loot Tables**.

<img width="1017" height="737" alt="image" src="https://github.com/user-attachments/assets/0b967381-b5fb-4a81-9ee5-08c4871c8164" />

---

### Loot Table

Defines the guaranteed rewards, drop cap, and ordered probability groups for a single loot roll. Because a Loot Table is a standalone ScriptableObject, you can also combine multiple Loot Tables into higher-level lists in your game—for example, diluting a chest pool with "junk" tables alongside a rare "jackpot" table that itself contains low-odds buckets guarding a single legendary item.

<img width="1088" height="1096" alt="image" src="https://github.com/user-attachments/assets/3902a4d3-e0cc-4c73-bee8-c18b74e76660" />

**Parameters:**
- **Max Loot Drops:** The maximum number of random items that can drop from **Loot Entries**. Guaranteed drops do **not** count toward this limit. This acts as a ceiling rather than a fixed target—setting **Max Loot Drops** to `10` means a roll will award all guaranteed drops plus anywhere from `0` to `10` random items.
- **Guaranteed Loot Drops:** An unlimited list of items that are always awarded on every roll. Each entry contains:
  - **Name:** Auto-filled from the assigned item asset for readability in the Inspector.
  - **Item:** The Item Blueprint ScriptableObject to award.
  - **Min Stack Count:** The minimum quantity awarded.
  - **Max Stack Count:** The maximum quantity awarded. The Inspector automatically clamps this value so it never exceeds that item's **Max Stack Count**.
- **Loot Entries:** An ordered list of probability buckets evaluated sequentially from top to bottom (`Element 0` through `N`). Evaluation stops early as soon as **Max Loot Drops** is reached—meaning `Element 0` is always rolled, while entries near the bottom may never be reached if earlier buckets already fill your drop cap. You can use this order intentionally: place high-value, low-chance jackpot entries at the top for a more generous table where they always get a roll, or place common filler entries first to dilute the pool. Each entry contains:
  - **Loot Entry Name:** A custom label (for example, *Rare Weapons* or *Common Junk*) so you can identify buckets at a glance instead of reading *Element 0*.
  - **Loot Chance:** A probability value between `0` (`0%`) and `1` (`100%`).
  - **Loot Entries (Rewards):** An unlimited list of candidate items inside this bucket. If the **Loot Chance** roll succeeds, **only one** item is selected from this list before moving on to the next bucket. Each reward entry contains:
    - **Name:** Auto-filled from the assigned item asset for readability in the Inspector.
    - **Item:** The Item Blueprint ScriptableObject that can drop.
    - **Min Stack Count:** The minimum quantity awarded when selected.
    - **Max Stack Count:** The maximum quantity awarded when selected (automatically clamped in the Inspector to that item's **Max Stack Count**).


---

## Testing with the Loot Table Pipeline Tester

To test layered loot setups without building a UI, open the demo scene at **PixelDot2D -> Items -> Demos -> Items Demo** and select the **Loot Table Pipeline Tester - Any Layer** object.

- **Layered Table Testing:** The tester holds a list of **Loot Tables** and randomly picks one per roll (demonstrating how you can layer multiple tables—such as junk tables alongside a rare jackpot table—to shape overall drop odds visually in the editor).
- **Live Inventory Preview:** Triggering a roll clears and refreshes the **Dropped Items** inventory in the Inspector so you can immediately inspect the exact items and stack counts produced by each roll.

> [!TIP]
> **Scaling Loot with World Difficulty**
> Structuring loot into separate **Loot Table** assets makes progression easy to manage: instead of editing one massive table mid-project, you can create tiered tables (such as *Tier 1 Forest*, *Tier 2 Dungeon*, or *Hard Mode*) and swap which table an enemy or chest uses as the player progresses.
