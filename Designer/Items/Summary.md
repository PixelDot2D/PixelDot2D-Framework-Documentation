# Items Overview

Just like every other system in the PixelDot2D framework, **Items** are designed to be assembled like modular building blocks rather than hardcoded classes. Instead of writing a dedicated script for a *Potion of Health* that restores 100 HP, you compose items in the Editor by stacking reusable **Item Components** and **Item Requirements**.

## Composable Building Blocks

Every item is driven by two stackable arrays that you can populate with as few or as many modules as your design requires:

### 1. Item Components (What the Item Does)
Item Components define the effects executed when an item is used, consumed, or equipped. Because components are modular and stackable, adding new components multiplies the combinations you can create without touching existing items.

Out of the box, the framework provides core building blocks such as:
* **Current Stat Modifiers:** Adjusts a character's current stat values (e.g., a health or mana potion restoring current HP/MP).
* **Max Stat Modifiers:** Modifies maximum stat capacities (e.g., armor pieces, rings, or permanent stat upgrades).
* **Passive Modifiers:** Adds or removes **Passives** on the character. Because the **Modular Character** passive system is fully behavior-driven, a single item can grant flight, add or remove knockback, inject new character states, or equip a weapon that replaces the character's current attack with a multi-hit combo chain.

### 2. Item Requirements (Who Can Use or Equip It)
Item Requirements act as conditional gates that restrict when an item can be used or equipped. You can stack multiple requirements on a single item, including:
* **Stat Requirements:** Requires the character to meet a minimum stat threshold (e.g., requiring `200 Strength` to equip a heavy weapon).
* **Passive Requirements:** Requires the character to either have or not have specific active passives (e.g., requiring a specific Curse passive).








---

> [!NOTE]
> **Assembly & Architecture:** Rather than modifying abstract paper concepts in isolation, **Items** operates directly on a **Modular Character** as its functional base. Because of this, **Items** lives in its own `.asmdef` with a one-way dependency chain (`Items` -> `Modular Character` -> `Core`). `Modular Character` knows nothing about `Items` and can be used standalone with `Core`, but `Items` requires `Modular Character`—if you delete `Modular Character`, you must delete `Items` (and **Shared**, which bridges all sub-libraries) as well.

