# Items Overview

The Items sub-library manages every item-driven system in the framework. Built directly on top of the `ModularCharacter` architecture, it delegates stat mutations, passive lifecycles, and state machine transitions to `ModularCharacterController`—keeping the item layer lightweight and highly extensible.

## Architectural Reach & Entity Agnosticism

* **Full Character Transformation:** Because items compose modular components and passives, equipping or consuming an item can modify base stats, grant new movement or combat states (such as glide), radiate area-of-effect slow auras, or completely rebuild a character's active state machine.
* **Player, AI & Boss Parity:** Items and inventories are not restricted to player characters. The exact same `CharacterInventory` and `SO_ItemBlueprint` pipeline can be attached to AI enemies, elites, or bosses to drive gear loadouts, stat variants, and conditional item behaviors.

## Core Pillars

The Items sub-library is organized around four foundational pillars:
* **Items & Equipment:** Blueprint configuration (`SO_ItemBlueprint`), category-scoped IDs, modular components/requirements, decoupled storage (`InventoryManager`), and character-bound usage/equipment orchestration (`CharacterInventory` & `EquipmentManager`).
* **Crafting:** Recipe validation, material consumption, and deterministic item output pipelines.
* **Loot Tables:** Data-driven, multi-stage drop resolution for enemies, chests, and world containers.
* **Merchants:** Decoupled buy/sell transactions, currency exchange, and vendor stock management.

## What You Will Learn in This Section

* **Extending Items:** Add new item categories, sub-enums, custom `Base_SO_ItemComponent` behaviors, and custom `Base_SO_ItemRequirement` gates outside the framework `.asmdef`.
* **Inventory & UI Decoupling:** Operate `InventoryManager` and `CharacterInventory` at runtime and bind them to any UI framework without tight coupling.
* **Sub-Systems Integration:** Wire up merchants, crafting stations, and loot tables using lightweight, complexity-absorbing API calls.






---

> [!NOTE]
> **Assembly & Architecture:** Rather than modifying abstract paper concepts in isolation, **Items** operates directly on a **Modular Character** as its functional base. Because of this, **Items** lives in its own `.asmdef` with a one-way dependency chain (`Items` -> `Modular Character` -> `Core`). `Modular Character` knows nothing about `Items` and can be used standalone with `Core`, but `Items` requires `Modular Character`—if you delete `Modular Character`, you must delete `Items` (and **Shared**, which bridges all sub-libraries) as well.


