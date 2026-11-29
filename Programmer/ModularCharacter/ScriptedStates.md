# Composable Scripted States

## Overview

A **Composable Scripted State** flips traditional state-machine design on its head. Rather than writing a monolithic class for every behavior (such as a dedicated `DashState` or `AttackState`), you decompose a behavior down into small, reusable primitive building blocks.

For example, instead of thinking *"I need a Dash state,"* you break a dash down into its atomic parts:
* **Movement** (launching forward along a vector)
* **Side Effects** (granting damage mitigation or applying a temporary buff)
* **Exit Conditions** (ending on a max-duration timer, upon colliding with a wall, or when a player input interrupts the state)

You never modify the underlying `ScriptedState` container directly. Instead, you author small, single-responsibility modules that plug into it—allowing behaviors to scale exponentially through reuse. To see how the built-in states are assembled using this compositional approach, inspect the example assets under **`PixelDot2D -> ModularCharacter -> SO -> MasterScriptedInputStates`**.

---

## The Four Pillars of a Scripted State

Every Scripted State is driven by four modular components:

| Pillar | Cardinality | Role & Examples |
| :--- | :--- | :--- |
| **Main Action** | Single slot (non-array) | Drives the primary spatial or core behavior (e.g., scripted directional movement, input-driven locomotion, or combat execution). *(Because the framework already covers scripted, input-based, and combat movement primitives, Main Action extension is omitted here—though it follows the exact same `SO_` / `Data_` / `State_` pattern as the modules below.)* |
| **Sub-Actions** | Array (`0..N`) | Handles the secondary mechanics that define the state's behavior—such as modifying incoming damage, applying/removing passives, or driving `AnimationPlayer2D` playback. |
| **Exit Actions** | Array (`0..N`) | Evaluates exit conditions and determines which state category the controller transitions into next (e.g., timers, wall impacts, or input buffers). |
| **Gates** | Array (`0..N`) | Validates whether the state is allowed to enter (`CanEnter`), such as checking stat thresholds or querying `PixelDot2D.Core`'s custom collision system without relying on Unity physics colliders. |

