# Weapon Execution

Executions act as the terminal payload and outcome engine for a `WeaponizedModule`. While commonly used to deal damage, an execution is completely agnostic to combat math—it can spawn warning telegraphs, trigger UI text, or perform any custom action with any Virtual Transform, Aiming, and Execution Gates.

The framework includes three built-in execution modules:
* **[Projectiles](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/Combat/Projectiles.md) & [Hitboxes](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/Combat/Hitbox.md):** Feature-rich, general-purpose modules capable of complex spatial patterns, multi-hit behaviors, and custom visuals (see the Designer documentation for full configuration options).
* **[Hitscans](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/Combat/Hitscans.md):** A more specialized, direct module built for fast, linear raycast queries.

Because weapons are modular, you are not restricted to a single behavior or even damage-dealing outcomes. A weapon can reuse the same base configuration to fire a telegraph or warning execution first, and then swap into an attacking execution via no-code sequencing systems like [Sequence CombatManager](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Combat/Sequence_CombatManager.md).

## Core Architecture

All custom execution states inherit from `Base_State_WeaponizedModule_Execution`, which enforces several critical contracts:

* **Dual-Layered Execution Loop (`IsExecuting()` & `Execute()`):** Before evaluating Execution Gates or triggering a new shot, `WeaponizedModule` queries `IsExecuting()`. Returning `true` signals that a multi-step timeline (such as a burst fire, multi-raycast sweep, or channeled beam) is actively running and blocks external interrupts from breaking the sequence. Once clear, `Execute()` runs as the terminal endpoint for the weapon's payload.
* **Damage & Telemetry Pipeline (`TryDamage`):** Built-in impact resolution routes through `TryDamage(GameObject, Vector2)` to evaluate hits against `IDamageable` contracts. When damage succeeds, telemetry flows back up to the firing host via `IWeaponizable.IWeaponizable_OnSuccessfulDamageDone(IDamageable, float)` for hooks like lifesteal, combo counters, or damage popups.
* **Physics-Timeline Processing:** Execution states run strictly on the physics timeline via `FixedUpdate()`. Standard `Update()` and `LateUpdate()` hooks throw a `NotImplementedException` by default to prevent frame-rate-dependent desyncs. If a specialized execution requires per-frame visual interpolation (e.g., procedural material fading or scaling), override those methods directly and remove the exception.
* **Immediate Interruption Kill-Switch (`CancelAllCurrentTasks()`):** Acts as the structural abort hook. `WeaponizedModule` invokes this method when disabled, swapped, or forcibly interrupted to immediately halt active burst timers, Fixedupdate Logic, or lingering visual effects.

> [!TIP]
> Inspect `Base_State_WeaponizedModule_Execution.cs` directly to review all available helper methods, damage calculation wrappers, and `IWeaponizable` callbacks before building a custom execution.

