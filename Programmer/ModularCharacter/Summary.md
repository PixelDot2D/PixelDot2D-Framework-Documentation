
# Modular Character — Programmer Summary

## Architectural Vision

`ModularCharacterController` is a genre-agnostic runtime engine built to power every entity across your 2D games—whether that is a player character, side-scroller platformer, top-down twin-stick shooter, AI enemy, simple NPC, or multi-phase boss.

> [!NOTE]
> **2D-First Architecture:** All physics assumptions, spatial math, sprite orientation (`+X` facing), and animation hooks are built specifically for 2D. The controller holds a direct reference to `PixelDot2D.Core`'s `AnimationPlayer2D`—a lightweight sprite animator that exposes frame-accurate playback details so custom states and passives can query or drive animation logic directly.

### Open for Extension, Closed for Modification

The core controller is designed to be **crystallized**—expanded only when new engine-level capabilities are required, so you never have to modify controller source code to implement game-specific mechanics.

* **Gameplay Injection via Passives:** Instead of hardcoding combat rules, stat scaling, or status interactions inside the controller, custom mechanics are injected at runtime through the [Passive System](Passives.md) and routed through the controller's broker pipeline.
* **Framework-Managed Infrastructure:** The framework absorbs all memory management, deferred frame queuing, dictionary safety, flyweight `ScriptableObject` data sharing, and internal runtime object pooling. You implement small, isolated C# classes containing only your gameplay logic while the framework orchestrates lifecycle execution and cleanup.

---

## Two Ways to Build Character States

When extending `ModularCharacter` in code, you can author states using two distinct patterns—and freely mix both inside the same [Character Blueprint](../../Designer/ModularCharacter/CharacterBlueprint.md):

| Approach | Architecture | Best For |
| :--- | :--- | :--- |
| **Self-Contained (Concrete) States** | A single C# state class that owns its entire lifecycle, physics, input handling, and exit conditions (e.g., a custom `PlayerDash` state). | Bespoke, tightly coupled mechanics or specialized player controllers that benefit from unified code in one class. |
| **Composable Scripted States** | A modular state assembled from isolated, reusable building blocks—**Main Actions**, **Sub-Actions**, **Exit Actions**, and **Gates**. | Data-driven behaviors, shared AI/player actions, and rapid designer iteration without writing monolithic state classes. |

---

## What You Will Cover in This Track

* **[Modular Character Controller](ModularCharacterController.md):** Core public API, `FixedUpdate` vs. `Update` execution drivers, `Queue*` vs. `ForceImmediate*` safety contracts, and minimal `IModularCharacter` boilerplate.
* **Extending States:** Creating custom **Self-Contained States** as well as modular **Main Actions**, **Sub-Actions**, **Exit Actions**, and **Gates** (`SO_` / `Data_` / `State_` pattern).
* **Extending Passives:** Writing custom **Passive Gates**, **Passive Executions**, and **Passive Exits** to inject decoupled gameplay rules into any character.
* **Cross-Assembly Enum Syncing:** Keeping `School`, `Mechanic`, and `Stat` flags synchronized across `ModularCharacter`, `Combat`, and `Shared`.

---
> [!NOTE]
> **Assembly & Modularity:** **ModularCharacter** lives in its own isolated `.asmdef` and depends **only on Core** (`Core` has zero knowledge of `ModularCharacter`). If you only need `ModularCharacter`, you can safely delete the other sub-libraries from your project. However, because **Shared** bridges every sub-library together, removing any sub-library requires deleting the **Shared** folder as well.
