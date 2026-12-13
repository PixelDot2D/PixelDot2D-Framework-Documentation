# PixelDot2D Framework Documentation

Official documentation for the PixelDot2D modular Unity framework (available on the [Unity Asset Store](https://assetstore.unity.com/packages/tools/utilities/pixeldot2d-core-framework-370674)).
For patch notes and upcoming changes, view the [Changelog](https://github.com/PixelDot2D/PixelDot2D-Framework-Patch-Notes).

> [!IMPORTANT]
> **Documentation Overhaul (Work in Progress)**
> 
> These docs are currently undergoing a major rewrite and **do not reflect the current live version on the Unity Asset Store**. 
> 
> The upcoming update restructures the framework internally and introduces breaking changes with two main goals:
> - **Designer-First Workflows:** Build complete 2D characters, AI, weapons, items, and reactive behaviors directly in the Unity Editor by assembling modular, "Lego-like" ScriptableObjects—without writing code.
> - **Decoupled Factory & Flyweight Extensions:** Core extension points have been refactored from assembly-bound registries into Factory and Flyweight patterns, allowing programmers to create custom modules inside their own `.asmdef` boundaries while keeping full visibility of their game code without modifying framework files.

## Required Setup & Critical Rules

Before configuring any modules, ensure your project meets these foundational requirements (also located in `REQUIRED_SETUP.txt` inside the package root):

- **Unity Version (`Unity 6.7+` Required):** This framework requires **Unity 6.7 or newer** and is not compatible with earlier Unity releases.
- **Layer & Enum Sync (`Enum_EditorLayers.cs`):** Enum integer values must match your Unity Project Settings layer indices exactly (e.g., if `Player` is Layer `8`, `Enum_EditorLayers.Player = 8`) and remain sequential (`0, 1, 2, 3...`) with no gaps so bit-shifting and array indexing stay deterministic.
- **Right-Facing Vector Orientation (`+X` Origin):** All sprites, sprite sheets, and animations must be authored facing **Right** (`0°` along the positive X-axis) with `SpriteRenderer.flipX = false` by default. Directional flipping is handled purely as a visual inversion so underlying physics and angle math remain undisturbed.

---

## Designer Documentation

*Setup, Inspector configuration, and minimal copy-paste wiring.*


* **Core**
  * [Summary](Designer/Core/Summary.md)
  * [Animation](Designer/Core/Animation.md)
  * [Input](Designer/Core/Input.md)
  * [Collision](Designer/Core/Collision.md)
  * [Line Of Sight](Designer/Core/LineOfSight.md)
  * [Sensor](Designer/Core/Sensor.md)
  * [RB2DMover](Designer/Core/RB2DMover.md)
  * [RB2D Movements](Designer/Core/RB2DMovements.md)
  * [SaveAndLoading](Designer/Core/SaveAndLoading.md)
* **Combat**
  * [Summary](Designer/Combat/Summary.md)
  * [Weapon Modules Virtual Transform](Designer/Combat/WeaponModules.md)
  * [Weapon Modules Aiming](Designer/Combat/WeaponModulesAiming.md)
  * [Weapon Modules Gates](Designer/Combat/WeaponModulesGates.md)
  * [Weapon Modules Executions - Projectiles](Designer/Combat/Projectiles.md)
  * [Weapon Modules Executions - Hitbox](Designer/Combat/Hitbox.md)
  * [Weapon Modules Executions - Hitscans](Designer/Combat/Hitscans.md)
  * [Template Combat Entity and Prefabs](Designer/Combat/TemplateCombatEntityAndPrefabs.md)
* **Modular Character**
  * [Summary](Designer/ModularCharacter/Summary.md)
  * [Character Blueprint](Designer/ModularCharacter/CharacterBlueprint.md)
  * [States](Designer/ModularCharacter/States.md)
  * [Interact State](Designer/ModularCharacter/InteractState.md)
  * [Scripted Main Actions](Designer/ModularCharacter/ScriptedMainActions.md)
  * [Scripted Sub Actions](Designer/ModularCharacter/ScriptedSubActions.md)
  * [Scripted Exit Actions](Designer/ModularCharacter/ScriptedExitActions.md)
  * [Scripted Gates](Designer/ModularCharacter/Gates.md)
  * [Passives](Designer/ModularCharacter/Passives.md)
  * [Passive Gates](Designer/ModularCharacter/PassiveGates.md)
  * [Passive Executions](Designer/ModularCharacter/PassiveExecutions.md)
  * [Passive Exits](Designer/ModularCharacter/PassiveExits.md)
  * [Prefabs and Templates](Designer/ModularCharacter/PrefabsAndTemplates.md)
* **Items**
  * [Summary](Designer/Items/Summary.md)
  * [Items Blueprint](Designer/Items/ItemsBlueprint.md)
  * [Item Components](Designer/Items/ItemComponents.md)
  * [Item Requirements](Designer/Items/ItemRequirements.md)
  * [Crafting](Designer/Items/Crafting.md)
  * [Drop Tables](Designer/Items/DropTables.md)
  * [Merchant](Designer/Items/Merchant.md)
* **Shared**
  * [Summary](Designer/Shared/Summary.md)
  * [Templates](Designer/Shared/Templates.md)

---

## Programmer Documentation
*Architecture internals, lifecycle contracts, extension points.*

* **Core**
  * [Summary](Programmer/Core/Summary.md)
  * [Animation](Programmer/Core/Animation.md)
  * [Extensions](Programmer/Core/Extensions.md)
  * [Input](Programmer/Core/Input.md)
  * [Object_Pool](Programmer/Core/Object_Pool.md)
  * [Collision](Programmer/Core/Collision.md)
  * [Line Of Sight](Programmer/Core/LineOfSight.md)
  * [Sensors](Programmer/Core/Sensors.md)
  * [RB2DMover](Programmer/Core/RB2DMover.md)
  * [SavingAndLoading](Programmer/Core/SavingAndLoading.md)
  * [ComponentCache](Programmer/Core/ComponentCache.md)
* **Combat**
  * [Summary](Programmer/Combat/Summary.md)
  * [WeaponizedModule](Programmer/Combat/WeaponizedModule.md)
  * [WeaponManager](Programmer/Combat/WeaponManager.md)
  * [Sequence CombatManager](Programmer/Combat/Sequence_CombatManager.md)
  * [Weapons - Virtual Transform](Programmer/Combat/WeaponsVirtualTransform.md)
  * [Weapons - Aiming](Programmer/Combat/WeaponsAiming.md)
  * [Weapons - Gates](Programmer/Combat/WeaponsGates.md)
  * [Weapons - Execution](Programmer/Combat/WeaponsExecution.md)
  * [IHitboxVisual](Programmer/Combat/IHitboxVisual.md)
  * [HitScanVisual](Programmer/Combat/HitScanVisual.md)
  * [Projectile (IProjectileHook)](Programmer/Combat/Projectile.md)
* **Modular Character**
  * [Summary](Programmer/ModularCharacter/Summary.md)
  * [ModularCharacterController](Programmer/ModularCharacter/ModularCharacterController.md)
  * [Self-Contained (Concrete) States](Programmer/ModularCharacter/ConcreteStates.md)
  * [Composable Scripted States](Programmer/ModularCharacter/ScriptedStates.md)
  * [Passives](Programmer/ModularCharacter/Passives.md)
  * [Interact State & Inversion of Control](Programmer/ModularCharacter/InteractState.md)
* **Items**
  * [Summary](Programmer/Items/Summary.md)
  * [Inventory](Programmer/Items/Inventory.md)
  * [Character Inventory](Programmer/Items/CharacterInventory.md)
  * [EquipmentManager](Programmer/Items/EquipmentManager.md)
  * [Crafting](Programmer/Items/Crafting.md)
  * [Loot Tables](Programmer/Items/LootTables.md)
  * [Item Categories](Programmer/Items/ItemCategories.md)
  * [Item Blueprint](Programmer/Items/ItemBlueprint.md)
  * [Item IDs](Programmer/Items/ItemIDs.md)
  * [Item Components](Programmer/Items/ItemComponents.md)
  * [Item Requirements](Programmer/Items/ItemRequirements.md)
  * [Merchant](Programmer/Items/Merchant.md)
  * [Currency Ledger](Programmer/Items/Currency.md)
* **Shared**
  * [Summary](Programmer/Shared/Summary.md)
  * [Shared Extension Guide](Programmer/Shared/SharedExtensionGuide.md)
  * [Mandatory Upkeep & Assembly Sync](Programmer/Shared/MandatoryUpkeep.md)







## Feedback, Bugs & Requests

Spot a typo, broken link, or unclear setup step—or want to see deeper coverage on a specific part of the framework?

* **Report Documentation Issues:** Let me know the page name and details so I can get it fixed.
* **Request Examples or Guides:** Tell me which workflows, extension points, or sample setups you would like added next.

Reach out anytime at **PixelDot2D@gmail.com**.
















---

# Proprietary License & Copyright Notice

Copyright © 2026–Present PixelDot2D. All Rights Reserved.

All PixelDot2D products, software frameworks, trademarks, and all documentation, text, code examples, architectural diagrams, and associated materials in this repository (`PixelDot2D-Framework-Documentation`) are the exclusive intellectual property of PixelDot2D.

## Permitted Use
- **Documentation Access:** You may view and reference this documentation for evaluating, learning, or developing projects with PixelDot2D products.
- **Code Snippets:** Integration snippets provided in this documentation may be used strictly within projects licensed to use the corresponding PixelDot2D product(s) under the applicable Unity Asset Store End User License Agreement (EULA).

## Restrictions
- Unauthorized reproduction, redistribution, mirroring, scraping, or commercial resale of this documentation repository, its contents, or any PixelDot2D products is strictly prohibited without prior written permission from PixelDot2D.
- Viewing or accessing this repository does not grant any ownership rights or software license to any PixelDot2D products.

Contact: PixelDot2D@gmail.com


