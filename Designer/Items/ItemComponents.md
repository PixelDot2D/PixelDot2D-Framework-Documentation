
# Item Components

**Item Components** (`Base_SO_ItemComponent`) are modular, reusable ScriptableObject building blocks that define what happens when an [Item Blueprint](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/Items/ItemsBlueprint.md) is used or equipped. Because components are decoupled from individual items, you can create a single component asset—such as restoring `50` health or granting double-jump or a unique passive—and plug it into as many different items or pieces of gear as you like.

## Creating an Item Component

Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**, then navigate to **Items -> Components** to choose from the built-in component types.

<img width="1145" height="732" alt="image" src="https://github.com/user-attachments/assets/7150208a-52f8-4c78-a0ae-31911311d53f" />

> [!TIP]
> If you used **Macros -> Items -> Bulk Creation -> Build Item Blueprint Matrix**, a dedicated `Components` subfolder is already generated for you. You can also browse pre-made component examples under `PixelDot2D -> Items -> SO -> Items`.

> [!CAUTION]
> **Avoid Overriding the Same State Category Across Multiple Equipment Slots**
> Because there are no hard restrictions on how items modify a character, dedicate a single equipment slot to any state-replacing passive (such as changing the character's aerial state). If two different slots replace the same state category—for example, a **Ring of Hovering** and **Boots of Gliding** both overriding the aerial state—the most recently equipped item wins. While the system safely tracks ownership so unequipping an item will not blindly strip an unrelated state, it does **not** automatically roll back to the previous item's state when the newer item is removed. If the player equips the Ring, equips the Boots, and later unequips the Boots, the character loses gliding without regaining hovering—making the Ring appear broken.


## Built-In Item Components

> [!TIP]
> Item Components work on **any** `ModularCharacter`, not just the player—allowing you to equip NPCs, AI enemies, and bosses with randomized gear loadouts or consumables.


---
### Current Stat Change Component

Modifies a character's current stat value (such as current health, mana, stamina, or jump count). 
<img width="925" height="367" alt="image" src="https://github.com/user-attachments/assets/47a33107-d835-4c68-be3e-3042c02d4bc4" />

* **School Flags:** The elemental or magic school tags applied to this stat change (for example, assigning the **Water** school flag to a *Potion of Rejuvenating Water*). Because the change passes through the character's passive pipeline, any active passives reacting to matching school flags—such as boosting Water healing by `+50%`—automatically apply.
* **Stat:** The target character stat to modify.
* **Amount:** The flat value to add or subtract.

---
### Max Stat Change Component

Modifies a character's maximum stat cap by a flat value (for example, an *Elixir of Swiftness* that permanently increases max speed by `+1`). Unlike current stat changes, max stat adjustments bypass the passive pipeline and are applied as absolute values. When attached to equippable gear, the adjustment automatically reverts upon unequipping—for instance, equipping an item that grants `+200` Max Health and `-100` Max Mana will subtract `200` Max Health and restore `100` Max Mana when removed.

<img width="925" height="332" alt="image" src="https://github.com/user-attachments/assets/4e6a9491-6f08-4b46-ba15-50d15edef24e" />

* **Stat:** The target character stat whose maximum cap will be modified.
* **Amount:** The flat value to add or subtract from the stat's maximum cap (can be positive or negative).

> [!CAUTION]
> **Avoid Pushing Max Stats Below Zero**
> Maximum stats are intentionally **not** clamped at `0` so gear unequip deltas stay accurate—for example, if a character with `100` Max Health equips a chest piece that subtracts `300`, their Max Health goes to `-200` so removing the chest piece cleanly restores `100` rather than inflating it to `300`. However, **current** stats are always clamped to a `[0, Max]` floor of `0`. If a character's base Max Mana drops to `-200` while a `+200` flat Max Mana passive is active, the negative base is treated as `0`—leaving them with `200` Mana instead of zeroing out. Always pair negative **Max Stat Change Components** with an [Item Requirement](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/edit/main/Designer/Items/ItemRequirements.md) (such as requiring at least `1,000` Max Mana before subtracting `100`) to keep max stats from dipping negative.


---
### Passive Modifier Component

Adds or removes one or more passives on a character. Because passives can inject or replace entire gameplay mechanics—such as gliding, hovering, dashing, or weapon combos—this single component enables almost any item behavior. See the [Designer Passives Guide](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/ModularCharacter/Passives.md) and the Modular Character sections in the Table of Contents for everything passives can control.

<img width="922" height="471" alt="image" src="https://github.com/user-attachments/assets/21472837-954b-42f2-a247-e837ad156a5a" />

* **Passive Modifier Type:** Determines how the listed passives are applied:
  * **Add:** Applies all passives in the array to the character. When attached to equippable gear, these passives are automatically removed when the gear is unequipped (for example, removing a glide passive when *Boots of Gliding* are taken off).
  * **Remove:** Strips all passives in the array from the character. Unlike **Add**, removing a passive is treated as **permanent** and will not automatically re-apply when gear is unequipped—ideal for consumables like a *Draught of Cleansing* that purges a permanent *Curse of Lethargy* passive.
* **Passives:** The array of passive ScriptableObjects to add or remove.
---

