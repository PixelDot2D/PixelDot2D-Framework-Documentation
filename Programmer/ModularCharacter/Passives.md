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




## Intercepting Passives for UI Pipelines

Because your hosting character wraps `ModularCharacterController` (see [ModularCharacterController.md](ModularCharacterController.md) for the minimal controller setup), you can route passive applications through a single wrapper method on your character.

This lets your UI pipeline inspect `m_IsVisibleInUI`, check `m_EntityID` for duplicate or refresh handling, and bind directly to the active runtime passive without coupling the framework to your UI code:

```csharp

using PixelDot2D.ModularCharacter;
using PixelDot2D.ModularCharacter.Interfaces;
using PixelDot2D.ModularCharacter.Passives.States;

//=========================================================================
private void AddPassive(IModularCharacter applier, Base_SO_Passive passive)
{
    _controller.QueueAddPassives(applier, passive);

    Base_State_Passive appliedPassive = _controller.GetPassive(passive);

    if (appliedPassive == null)
    {
        return;
    }

    Base_Data_Passive passiveData = appliedPassive.m_PassiveData;

    if (!passiveData.m_IsVisibleInUI)
    {
        return;
    }

    // Check appliedPassive.m_EntityID in your UI pipeline to handle duplicates
    Sprite sprite = passiveData.m_Icon;
    string passiveName = appliedPassive.GetPassiveName();
    string passiveDescription = appliedPassive.GetDescription();
    string exitCondition = appliedPassive.GetExitCondition();

    bool isActive = appliedPassive.IsActive();
}
```

> **Important:** Do not snapshot `IsActive()`, `GetDescription()`, or `GetExitCondition()` once on application—your UI must **poll and refresh** these values while displaying the passive. Because passive exit conditions can depend on dynamic gameplay events (such as entering a state X times or taking Fire damage from a Beast) rather than a simple timer, `IsActive()` lets the framework notify your UI when the passive has finished so your UI can disable or clean up the element automatically.

## Extending the Passive Pipeline

While standard passive operations are exposed directly on `ModularCharacterController`, you can inspect **`ModularCharacterPassiveManager.cs`** if you need to modify, extend, or introduce custom gameplay mechanics not included out of the box.

The framework intentionally avoids hardcoded, bespoke passives—all built-in passives are modular. `ModularCharacterPassiveManager.cs` is heavily documented with XML `<see cref="..."/>` cross-references covering both paths:
- **Extending the Modular Passive System:** Adding new reusable gates, exits, or modular passive executions that plug into the existing ScriptableObject pipeline.
- **Building Concrete Passives:** Creating standalone, self-contained passives when a specific mechanic calls for a dedicated concrete implementation.

The sections below walk through examples of extending the modular passive pipeline.



