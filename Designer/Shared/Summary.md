# Shared Summary

The **Shared** layer represents what PixelDot2D considers a **Complete Character**. While **Core**, **Combat**, **Modular Character**, and **Items** are completely decoupled sub-libraries that can be used independently, **Shared** bridges them together so a single character can seamlessly interact with every system without tight code coupling.

By unifying five core capabilities on a single character—**Modular Character behavior**, **Combat & Weapon execution**, **Damage reception**, **Inventory management**, and **Currency handling**—the Shared layer enables complete gameplay loops out of the box:

* **Full Combat & Loadouts:** Equip items as weapon loadouts, fire weapons, and take damage.
* **Economy & Loot:** Pick up, store, consume, and drop items and currency.
* **Cross-System Reactions:** Trigger weapon attacks from passives, apply passives from consumables, or gate actions based on inventory and currency states.

## The Complete Character Prefab

The **CompleteCharacter** prefab packages all of the framework's major sub-libraries into a single, ready-to-use character setup. Rather than wiring separate controllers together manually, you can drop the CompleteCharacter prefab into a scene and immediately configure its stats, passives, weapon loadouts, inventory, and currency in the Inspector.

## Exploring the Shared Demo

Because the dedicated **Core**, **Combat**, **Modular Character**, and **Items** demos already cover their respective features in depth (such as full inventory management and consumable usage), the **Shared** demo is intentionally streamlined as a sandbox for testing how these systems interact together.

You are free to add items, passives, or equipment onto the demo character to test any combination, while the pre-configured showcase highlights **data-driven combat combos** built entirely with ScriptableObjects and zero custom C#:

1. **Opening Dash Attack (Default Left Mouse Button to attack):** The character dashes forward while holding a spiky mace out in front.
2. **Input Buffer & Lockout:** Input locks briefly for `0.1` seconds before opening an input-reading window.
3. **Chained Follow-Up:** Pressing the attack input chains into a second upward strike surrounded by four spinning maces, then cleanly resets back to neutral.

Using this same modular setup, designers can build frame-specific attacks, multi-hit combo chains, mid-air weapon triggers, randomized weapon executions, and reactive passive-to-weapon interactions without writing extra code.




> [!NOTE]
> **Assembly & Modularity:** **Shared** lives in its own `.asmdef` and bridges every sub-library together (e.g., `CompleteCharacter` implementing interfaces across all modules). Because it references every module, **Shared requires `Core` and all sub-libraries to be present**—if you delete any sub-library from your project, you must delete **Shared** as well.

