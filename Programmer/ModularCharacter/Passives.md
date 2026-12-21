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

---

> **Important — Extension Conventions & Passive Lifecycle Contract:**
>
> All modular passive extensions (Gates, Exits, and Executions) share the following Creation Hub, pooling, and runtime lifecycle rules:
>
> - **Automatic Creation Hub Registration:** Keeping `GameStatics.*_PATH` in `[CreateAssetMenu]` and prefixing your `menuName` with `[Custom]` automatically exposes your custom assets inside the **Advanced Creation Hub** without extra editor wiring.
> - **Zero-Setup Pooling (`GetRuntimeInstance`):** Calling `GetRuntimeInstance<TState, TPassive>(passive)` inside `CreateRuntimeInstance(...)` automatically wires your custom state into the framework's internal object pool, recycling pipeline, and memory management—no manual pool setup is required.
> - **Discovering Broker Hooks (`override`):** To keep this documentation evergreen, individual broker callbacks are not listed here. Type `override ` inside your `State_*` class (or inspect its base class directly) to view and implement the full list of available broker hooks.
> - **Tooltip Description Methods:** Every runtime state class exposes description hooks (`GetDescription()`, `GetAfterDescriptionText()`, etc.). Inspect the framework's built-in passives to see how dynamic strings are assembled, or simply return `string.Empty` if your UI pipeline generates descriptions externally.
> - **Why Method Prefixes Differ (`Enter` vs. `OnEnter`):** Executions inherit direct lifecycle methods (`Enter`, `ReEnter`, `Exit`, `Destroy`, `OnRecycle`), whereas Gates and Exits expose `protected override On*` hooks (`OnEnter`, `OnReEnter`, `OnExit`, `OnDestroy`, `Recycle`). This is intentional: the base Gate and Exit classes wrap the core lifecycle internally so the execution always receives a fair, deterministic lifecycle, allowing your custom Gate or Exit subclass to focus strictly on its trigger or exit condition.
> - **Runtime Lifecycle & Pooling Hooks:**
>   - `OnStart(Base_State_Passive owner)` — Called once when the runtime instance is first instantiated.
>   - `Enter` / `OnEnter` — Called on initial allocation into the pool. Use this to unwrap data (`UnwrapData<TData>(data)`), allocate buffers, and cache references.
>   - `OnRecycle` / `Recycle` — Called when a pooled instance is prepped to return. **Note:** This does not mean the passive is active yet—passives are queued until the end of the `FixedUpdate` tick. If an edge-case call such as `ForceImmediateRemoveAllPassives()` clears passives before the queue flushes, a recycled instance may be aborted before `ReEnter` / `OnReEnter` ever runs.
>   - `ReEnter` / `OnReEnter` — Called whenever the passive becomes active and begins running—firing both on initial activation and every subsequent activation from the pool.
>   - `OnDuplicateApplication` / `DuplicateApplication` — Called when an already-active passive is reapplied. Note that `m_Applier` follows a **last-writer-wins** rule and updates across initial allocation, recycling, and duplicate applications.
>   - `Reset` / `OnReset` — Called when an external system explicitly resets an active passive via `appliedPassive.Reset()` (retrieved via `_controller.GetPassive(...)`).
>   - `Exit` / `OnExit` — Called when the passive turns off and returns to the internal pool. Use this for runtime state cleanup.
>   - `Destroy` / `OnDestroy` — Called when the hosting `ModularCharacterController` is destroyed or torn down. Use this for final resource cleanup.

---

### Custom Passive Gates

A Gate controls **when** a passive triggers. Override the broker hook your gate listens to, evaluate your condition, and forward the call to `m_Execution` when the condition passes:

```csharp
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using PixelDot2D.ModularCharacter;
using PixelDot2D.ModularCharacter.Passives.States;
using PixelDot2D.ModularCharacter.Passives.States.Gates;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Modular Passive Gate Your Custom Gate",
    menuName = GameStatics.M_MODULAR_CHARACTER_MODULAR_PASSIVES_GATE_PATH + "/[Custom] Your Custom Gate",
    order = (int)Enum_GameIndexOrders.ModularCharacter_Modular_Passives_Gate_Index
)]
public class SO_ModularGate_CustomGate : Base_SO_ModularGate
{
    #region Fields
    [SerializeField] private Data_ModularGate_CustomGate _data = new();
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_State_ModularGate CreateRuntimeInstance(Base_State_Passive passive, bool enter)
    {
        return GetRuntimeInstance<State_ModularGate_CustomGate, Base_State_Passive>(passive, enter);
    }
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    #endregion
}

[System.Serializable]
public class Data_ModularGate_CustomGate : Base_Data_ModularGate
{
    #region nonMonoBehaviour
    //=========================================================================
    public Data_ModularGate_CustomGate() : base()
    {
    }
    #endregion
}

public class State_ModularGate_CustomGate : Base_State_ModularGate
{
    #region Fields
    private Data_ModularGate_CustomGate _data;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public State_ModularGate_CustomGate() : base()
    {
        _data = null;
    }
    //=========================================================================
    public override void OnDamageTaken(DamageData damageData)
    {
        // Evaluate gate condition, then forward to m_Execution if met:
        m_Execution.OnDamageTaken(damageData);
    }
    //=========================================================================
    protected override void DuplicateApplication()
    {
    }
    //=========================================================================
    protected override string GetAfterDescriptionText()
    {
        return string.Empty;
    }
    //=========================================================================
    protected override string GetDescription()
    {
        return string.Empty;
    }
    //=========================================================================
    protected override void OnDestroy()
    {
    }
    //=========================================================================
    protected override void OnEnter(Base_SO_State data)
    {
        _data = UnwrapData<Data_ModularGate_CustomGate>(data);
    }
    //=========================================================================
    protected override void OnExit()
    {
    }
    //=========================================================================
    protected override void OnFixedUpdate(float deltaTime, float timeScale)
    {
    }
    //=========================================================================
    protected override void OnReEnter()
    {
    }
    //=========================================================================
    protected override void OnReset()
    {
    }
    //=========================================================================
    protected override void OnStart(Base_State_Passive owner)
    {
    }
    //=========================================================================
    protected override void OnUpdate(float deltaTime, float timeScale)
    {
    }
    //=========================================================================
    protected override void Recycle()
    {
    }
    #endregion
}

```

> [!Caution]
> Gates only determine **when** a passive triggers—they do not run the effect themselves. Once your gate condition succeeds, you **must** forward the call to `m_Execution` (for example, calling `m_Execution.OnDamageTaken(damageData)` or triggering the relevant execution hook). If you omit forwarding to `m_Execution`, the passive's execution will never fire.

---

> [!IMPORTANT]
> **Gate & Execution Broker Compatibility (Zero Reflection):**
>
> The framework performs **zero reflection** and never attempts to guess or auto-wire what your custom passive listens to—everything routes through direct virtual broker callbacks to avoid runtime overhead.
>
> Because a Gate only triggers the specific broker method(s) it forwards to `m_Execution`, **your Gate and Execution are only compatible if they share the exact same broker callback(s)** (and matching reaction enum settings, where applicable). For example, if your custom Execution only overrides `OnDamageTaken(DamageData)`, it will only fire when paired with a Gate that explicitly forwards `m_Execution.OnDamageTaken(...)`—such as the built-in **On Damage Reaction Gate** configured to **On Damage Taken**. See the [Gate & Execution Compatibility Matrix](../../Designer/ModularCharacter/Passives.md#gate--execution-compatibility-matrix) for examples of how built-in Gates and Executions pair up.

---

### Custom Passive Executions

An Execution defines **what** the passive actually does when triggered by a Gate. It has direct access to the Passive Manager, the hosting `ModularCharacterController`, all broker hooks, and—for certain callbacks—external references such as the attacking `IModularCharacter` when taking damage.

> **Tip:** Inspect the built-in passives included with the framework to see how existing executions leverage these built-in references.

```csharp
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using PixelDot2D.ModularCharacter.Passives.States;
using PixelDot2D.ModularCharacter.Passives.States.Executions;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Modular Passive Execution Your Custom Execution",
    menuName = GameStatics.M_MODULAR_CHARACTER_MODULAR_PASSIVES_EXECUTION_PATH + "/[Custom] Your Custom Execution",
    order = (int)Enum_GameIndexOrders.ModularCharacter_Modular_Passives_Execution_Index
)]
public class SO_ModularExecution_CustomExecution : Base_SO_ModularExecution
{
    #region Fields
    [SerializeField] private Data_ModularExecution_CustomExecution _data = new();
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_State_ModularExecution CreateRuntimeInstance(Base_State_Passive passive, bool enter)
    {
        return GetRuntimeInstance<State_ModularExecution_CustomExecution, Base_State_Passive>(passive, enter);
    }
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    #endregion
}

[System.Serializable]
public class Data_ModularExecution_CustomExecution : Base_Data_ModularExecution
{
    //=========================================================================
    public Data_ModularExecution_CustomExecution() : base()
    {

    }
}

public class State_ModularExecution_CustomExecution : Base_State_ModularExecution
{
    #region Fields
    private Data_ModularExecution_CustomExecution _data;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public State_ModularExecution_CustomExecution() : base()
    {
        _data = null;
    }
    //=========================================================================
    public override void Destroy()
    {
    }
    //=========================================================================
    public override void Enter(Base_SO_State data)
    {
        _data = UnwrapData<Data_ModularExecution_CustomExecution>(data);
    }
    //=========================================================================
    public override void Exit()
    {
    }
    //=========================================================================
    public override void FixedUpdate(float deltaTime, float timeScale = 1)
    {
    }
    //=========================================================================
    public override string GetDescription()
    {
        return string.Empty;
    }
    //=========================================================================
    public override void OnDuplicateApplication()
    {
    }
    //=========================================================================
    public override void OnRecycle()
    {
    }
    //=========================================================================
    public override void ReEnter()
    {
    }
    //=========================================================================
    public override void Reset()
    {
    }
    //=========================================================================
    public override void Update(float deltaTime, float timeScale = 1)
    {
    }
    //=========================================================================
    protected override void OnStart(Base_State_Passive owner)
    {
    }
    #endregion
}


```
---
### Custom Passive Exits

An Exit controls **when** an active passive expires and cleans itself up. Override the broker or update hook your exit monitors, evaluate your expiration condition, and call `m_Owner.RemoveSelfFromActivePassives()` once met:

```csharp
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using PixelDot2D.ModularCharacter;
using PixelDot2D.ModularCharacter.Passives.States;
using PixelDot2D.ModularCharacter.Passives.States.Exits;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Modular Passive Exit Your Custom Exit",
    menuName = GameStatics.M_MODULAR_CHARACTER_MODULAR_PASSIVES_EXIT_PATH + "/[Custom] Your Custom Exit",
    order = (int)Enum_GameIndexOrders.ModularCharacter_Modular_Passives_Exit_Index
)]
public class SO_ModularExit_CustomExit : Base_SO_ModularExit
{
    #region Fields
    [SerializeField] private Data_ModularExit_CustomExit _data = new();
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_State_ModularExit CreateRuntimeInstance(Base_State_Passive passive, bool enter)
    {
        return GetRuntimeInstance<State_ModularExit_CustomExit, Base_State_Passive>(passive, enter);
    }
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    #endregion
}

[System.Serializable]
public class Data_ModularExit_CustomExit : Base_Data_ModularExit
{
    #region nonMonoBehaviour
    //=========================================================================
    public Data_ModularExit_CustomExit() : base()
    {
    }
    #endregion
}

public class State_ModularExit_CustomExit : Base_State_ModularExit
{
    #region Fields
    private Data_ModularExit_CustomExit _data;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public State_ModularExit_CustomExit() : base()
    {
        _data = null;
    }
    //=========================================================================
    public override void Destroy()
    {
    }
    //=========================================================================
    public override void Enter(Base_SO_State data)
    {
        _data = UnwrapData<Data_ModularExit_CustomExit>(data);
    }
    //=========================================================================
    public override void OnDamageTaken(DamageData damageData)
    {
        // Evaluate exit condition, then call this so the passive automatically removes and re-pools itself:
        m_Owner.RemoveSelfFromActivePassives();
    }
    //=========================================================================
    public override void Exit()
    {
    }
    //=========================================================================
    public override void FixedUpdate(float deltaTime, float timeScale = 1)
    {
    }
    //=========================================================================
    public override string GetExitCondition()
    {
        return string.Empty;
    }
    //=========================================================================
    public override void OnDuplicateApplication()
    {
    }
    //=========================================================================
    public override void OnRecycle()
    {
    }
    //=========================================================================
    public override void ReEnter()
    {
    }
    //=========================================================================
    public override void Reset()
    {
    }
    //=========================================================================
    public override void Update(float deltaTime, float timeScale = 1)
    {
    }
    //=========================================================================
    protected override void OnStart(Base_State_Passive owner)
    {
    }
    #endregion
}


```
> [!Caution]
> When your exit condition succeeds, you **must** call `m_Owner.RemoveSelfFromActivePassives()`. This routes the removal through the Passive Manager so the passive exits cleanly, notifies polling UI checks via `IsActive()`, and returns to the internal object pool.
---
