# Combat System Overview

The **PixelDot2D Combat** system is a standalone, modular architecture designed to plug directly into custom character controllers or existing gameplay workflows without requiring the Modular Character sub-library.

Instead of relying on rigid inheritance hierarchies (e.g., `BaseWeapon` -> `Sword` -> `FireSword`), weapons and abilities are built through **composition**. Developers create decoupled building blocks once—such as Executions, Gates, Aiming modules, and Virtual Transforms—and combine them in data. Every new module acts as a force multiplier: adding a single custom Execution or Gate immediately makes it compatible with every existing weapon configuration, allowing designers to swap parts freely in the Inspector.

## Core Entry Points

Depending on the level of control and orchestration your entity requires, the combat pipeline offers three primary entry points:

| Entry Point | Role | Primary Use Case |
| :--- | :--- | :--- |
| **`WeaponizedModule`** | **Core Runtime Orchestrator** | The foundational execution engine that drives individual weapon states, aiming, gates, and payload delivery. Use this directly when you need low-level control or want to embed weapon logic inside a custom system. |
| **`WeaponManager`** | **High-Level Weapon Wrapper** | Sits on top of `WeaponizedModule` to manage multiple stacked or slotted weapons, offering streamlined trigger methods and unified lifecycle control for standard player and AI entities. |
| **`Sequence_CombatManager`** | **Movement & Combat Sequencer** | Bridges `WeaponManager` with the Core `RB2DMovementManager` to execute deterministic movement steps paired with timed weapon triggers (such as firing on specific movement phases or animation frames). Powers advanced projectiles and scripted attack patterns under the hood. |

## Architectural Pillars

* **Standalone & Decoupled:** Zero hard dependencies on `ModularCharacter`. Any `GameObject` with a valid owner context can drive weapons or combat sequences.
* **Compositional Force Multiplier:** Behavior is assembled from swappable modules (School flags, Executions, Gates, Aiming, Virtual Transforms) rather than subclassing monolithic weapon scripts.
* **Designer-Friendly Data:** Programmers extend individual module types via `SO_` / `Data_` / `State_` patterns, while designers assemble and tune complete weapons directly in the editor.

> [!TIP]
> If you are integrating combat with `ModularCharacter` stats, passives, or attributes, see the **Shared** bridge documentation for decoupling cross-library dependencies via `SharedAssemblyValidator`.




> [!NOTE]
> **Assembly & Modularity:** **Combat** lives in its own isolated `.asmdef` and depends **only on Core** (`Core` has zero knowledge of `Combat`). If you only need `Combat`, you can safely delete the other sub-libraries from your project. However, because **Shared** bridges every sub-library together, removing any sub-library requires deleting the **Shared** folder as well.
