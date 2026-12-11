# Core Summary

The **Core** module serves as the low-level foundation for the entire PixelDot2D framework. It is engineered to be **genre- and domain-agnostic**—providing reusable, engine-level infrastructure without coupling to game-specific rules or gameplay mechanics.

## Architectural Vision & Boundaries

* **Strictly Domain-Agnostic:** Gameplay logic (such as dealing damage, managing health, or evaluating combat states) does not belong in Core. Instead, Core houses foundational systems that any game genre requires—such as 2D physics movement, primitive collision detection, object pooling, persistence/saving, and singleton service providers.
* **Zero Upward Dependencies:** Core must never depend on higher-level modules (`Combat`, `Items`, `ModularCharacter`) or game-specific libraries. Any custom utilities or extensions added to Core should maintain this strict one-way dependency boundary.
* **Feature-Complete by Design:** Core subsystems are built to be evergreen and self-contained. For example, Core's collision layer already supports all 2D primitive shapes (`Box`, `Line`, `Capsule`, `Circle`) along with `Enter`, `Stay`, and `Exit` trigger lifecycles—meaning its architectural purpose is complete and rarely needs modification.

## How to Use This Section

Because Core's foundational systems are complete out of the box, this documentation focuses primarily on **how to consume and integrate** Core's utility classes, managers, and runtime structures into your project.

> [!NOTE]
> While Core is designed to work without modification, every project has unique edge cases. If you need to inspect internal mechanics or extend a Core class beyond standard usage, all Core C# source files include thorough XML documentation and architectural remarks to guide safe expansion.




---

## Standalone Architecture

Core lives in its own isolated assembly and has **zero dependencies** on any other part of the framework. Every other sub-library (such as Modular Character, Combat, Items, and Shared) depends on Core, never the reverse.

Because of this structure:
- You can delete every other folder in the framework and keep only **Core**—your project will still compile and run cleanly.
- **Core does not include standalone demo scenes.** Instead, the other sub-libraries act as live, production-ready demonstrations of how a single Core foundation can power everything from complex character movement to multi-layered combat systems.
