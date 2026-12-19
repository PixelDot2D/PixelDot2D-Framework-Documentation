# Shared Sub-Library Overview

The `Shared` sub-library acts as a **lightweight integration layer and cross-assembly broker** for the PixelDot2D Framework. Rather than duplicating heavy domain logic, it sits above the isolated feature assemblies (`ModularCharacter`, `Items`, `Combat`, and `Core`) to let them communicate cleanly without creating circular `.asmdef` dependencies.

If you have already worked with or extended any other sub-library in the framework, writing custom extensions in `Shared` follows the exact same `SO_` / `Data_` / `State_` patterns—with **one critical requirement** regarding character validation and pooling.

## The "Complete Character" Contract

In `Shared`, states and actions frequently bridge multiple systems at once—such as a `ModularCharacter` entering a combat-influenced state, accessing its inventory during combat for items, or taking damage through the combat pipeline. To guarantee these cross-system references exist without repeated `GetComponent` lookups or null-reference checks, `Shared` operates on the concept of a **Complete Character**.

PixelDot2D considers a character "complete" when its Source implements all five core cross-system interfaces:

* **Modular Character (`ModularCharacter`):** Implements `IModularCharacter` to drive states, movement, and passives.
* **Items & Economy (`Items`):** Implements `ICharacterInventory` and `ICurrency` for item storage, equipment, and currency transactions.
* **Combat (`Combat`):** Implements `IWeaponizable` and `IDamageable` to deal and receive damage.


> [!TIP]
> **Why Enemies and NPCs Use Inventories & Currency**
> Giving non-player characters an inventory and currency container eliminates the need to write custom `int gold` fields or bespoke loot scripts on enemy prefabs. Enemies can reuse the framework's built-in `Inventory` as a live loot container (or rotate items via drop tables) and rely on the standard `Currency` system to drop rewards when defeated.

## Validation & Internal Pooling

Because cross-system extensions rely on multiple assemblies at once, you must validate the target character during your state's initialization (`OnStart` / `Enter`) using the static `Shared` validation helper:

1. **First-Time Verification:** On the initial call for a given character, the static helper verifies that all required cross-system components (`ModularCharacter`, `Items`, `Combat`) are present and properly configured.
2. **Internal Pooling:** Once verified, the helper caches and pools that character's resolved cross-system profile internally.
3. **Instant Subsequent Lookups:** Every subsequent state, passive, or action executed on that character bypasses validation overhead and retrieves the pooled character reference immediately with zero garbage collection.

> [!IMPORTANT]
> **Mandatory Initialization Step**
> Always resolve and validate the character through the static `Shared` helper before attempting cross-system calls. Skipping this step leaves cross-assembly bridges unverified and bypasses the internal character pool.

## Extending the Shared Sub-Library

Because the underlying architecture mirrors the rest of the framework, this section of the documentation stays intentionally lightweight:
* **Identical Extension Workflow:** Custom passives, exit conditions, item components, and scripted states in `Shared` inherit from the same base classes and use the same Creation Hub workflows as standard sub-libraries.
* **Template-Driven:** Rather than re-explaining base framework mechanics, the following pages focus strictly on how to structure your initialization block using the static character validator and how to consume the verified character wrapper in your custom logic.

---


> [!CAUTION]
> **Match the Target Sub-Library's `Enter` Lifecycle Flag**
> Because **Shared** acts purely as cross-assembly glue, it relies on the target sub-library's orchestrator to manage state memory and lifecycle timing. When calling `GetRuntimeInstance<TState, TOwner>(owner, callEnterOnCreate)` inside `CreateRuntimeInstance`, always pass the exact same boolean flag used by that target sub-library's native states:
> * **`true` (e.g., `ModularCharacter`):** Calls `State.Enter(this)` **once** upon initial creation to unpack ScriptableObject data into persistent memory, skipping `Enter` on subsequent pool reuses to avoid GC allocations.
> * **`false` (e.g., `RB2DMovement`):** Skips `Enter` on creation so the orchestrator can pool the instance upfront and manually call `Enter` whenever it needs to pass a fresh payload.
> 
> Mismatching this flag will either unpack data at the wrong time or bypass `Enter` initialization altogether.



---





> [!NOTE]
> **Assembly & Modularity:** **Shared** lives in its own `.asmdef` and bridges every sub-library together (e.g., `CompleteCharacter` implementing interfaces across all modules). Because it references every module, **Shared requires `Core` and all sub-libraries to be present**—if you delete any sub-library from your project, you must delete **Shared** as well.


