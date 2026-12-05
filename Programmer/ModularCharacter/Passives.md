# Passives

## UI Decoupling & Dynamic Descriptions

The passive system is strictly decoupled from any UI implementation so the framework enforces zero external UI dependencies. Instead, the framework provides built-in hooks and metadata so you can cleanly plug passives into your own UI pipeline:

- **Pipeline Interception:** Because your hosting character wraps `ModularCharacterController` and routes calls into `AddPassive(...)`, you have a natural interception point to inspect incoming passives (such as checking `IsVisibleInUI`, `Icon`, and `PassiveName`) and forward them to your UI layer.
- **Auto-Generated Descriptions:** Built-in passives automatically assemble human-readable tooltip descriptions from their configured gates, effects, affinities, and exit conditions—including live runtime progress where applicable. You are free to render these generated strings directly in your tooltips or ignore them and supply your own custom UI text.

### Example Auto-Generated Descriptions

> **Passive Name:** Scaredy Cat
> **Description:** When taking Shadow damage from Undead foes, trigger the passive: Increase Move Speed By: 75% For: 5 Second(s).

> **Passive Name:** Painful Dash
> **Description:** After Dashing, Trigger the Passive:  Decrease Health by: 1 (Flat: 1) (With Fire, Water and Lightning Affinity).
> **Exit Condition:** After Dashing 10 times, Remove this passive. (0/10)

> **Passive Name:** Over Charged Mana
> **Description:** Every 1 Second(s), Trigger the passive: Increase Mana by: 10.1 (Flat: 10, +10% of Mana Current Value) (Current time until passive triggers: 0.8 Second(s))
> **Exit Condition:** When current Stamina is Greater Than Or Equal To 10, remove this passive.

> **Passive Name:** Life Steal
> **Description:** After dealing damage, trigger the passive: Gain 25% of the damage as Health (with Shadow Affinity).

