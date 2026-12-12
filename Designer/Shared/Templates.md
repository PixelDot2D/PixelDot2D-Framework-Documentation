# Prefabs & Templates

The **Shared** layer provides the **Complete Character** prefab, bringing together **Core**, **Combat**, **Modular Character**, and **Items** into a single ready-to-use character setup.

## Complete Character Prefab

You can find the prefab at `PixelDot2D/Shared/Prefabs/Complete Character` (or inspect it directly inside the demo scene at `PixelDot2D/Shared/Demo/Shared Demo`).

<img width="873" height="958" alt="image" src="https://github.com/user-attachments/assets/34a1056f-8c08-4683-ad0f-7e40a805b7fb" />

> [!TIP]
> **Layer Setup & Physics 2D Collision:** Each GameObject in the demo hierarchy is named after its target layer so you can assign layers accurately. In **Edit -> Project Settings -> Physics 2D -> Layer Collision Matrix**, make sure collisions between the **Player** and **Enemy** layers are disabled so characters do not physically push each other around simply by walking into one another.

## Exploring the Shared Demo

Because the **Combat**, **Modular Character**, and **Items** demos already serve as full playgrounds for their individual systems, the **Shared Demo** is intentionally lightweight. Rather than repeating mechanics covered elsewhere, it gives you a clean, focused sandbox to test cross-system workflows—such as triggering weapon chains from passives or equipping items onto a combat-ready character.

* **Player (`Chain Attack Blueprint`):** Assigned by default on the **Pipeline Tester - Any Layer** component. You can swap this out for any standard Character Blueprint and it will continue functioning normally.
* **Punching Bag:** A secondary character placed in the scene so you can test hit detection, damage, and knockback using the **Chain Attack Blueprint**.

## Pipeline Tester Controls

The **Pipeline Tester - Any Layer** component in the Shared Demo exposes a streamlined set of Inspector buttons for testing blueprints, items, and passives at runtime:


<img width="875" height="902" alt="image" src="https://github.com/user-attachments/assets/1a64118f-e2bd-4592-8ecc-6a09e09a043c" />

* **Swap Blueprints:** Replaces the character's active blueprint with the asset assigned in the **Blueprint** field directly below it.
* **Use Item:** Uses or equips the asset assigned in **Item To Use** (supports consumables, equipment, or any standard item, matching the Items Demo).
* **Clear Inventory:** Empties all items currently stored in the player's inventory.
* **Unequip All Items:** Unequips every currently equipped item back into the player's inventory. Respects inventory capacity—if the inventory runs out of space, remaining items stay equipped.
* **Passives / Add Passives / Remove Passives:** Populates a list of Passive assets and applies or removes all of them on the character when you click **Add Passives** or **Remove Passives**.




> [!NOTE]
> **100% Data-Driven Combat Rules:** You may notice that the demo's **Chain Attack Blueprint** only allows attacking while idle or moving on the ground—and blocks attacking while jumping or dashing. This is not a hardcoded restriction; it is purely the result of how the demo's Scripted States are configured. Because the entire combo chain is built with data-driven Scripted States and zero custom C#, you can customize every aspect of an attack—allowing mid-air attacks, tying weapon executions to specific animation frames, swapping movement behavior via **Main Actions**, or redesigning transitions using **Sub-Actions**, **Gates**, and **Exit Actions**—giving you complete freedom to build any combo flow you can imagine.



