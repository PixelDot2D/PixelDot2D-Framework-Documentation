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



---

## 1. Extending Sub-Actions

Sub-Actions execute alongside the state's Main Action to handle secondary gameplay behaviors (such as applying passives, triggering animations, or modifying damage).

> [!TIP]
> **Universal Extension Conventions (Applies to All Extension Guides):**
> * **Creation Hub Auto-Discovery:** Keep the `GameStatics.*_PATH` prefix in `[CreateAssetMenu]` and only replace the trailing asset name string. Prefixing your asset name with `[Custom]` makes your custom modules immediately distinguishable inside the **Advanced Creation Hub** (**Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**).
> * **Unwrapping Serialized Data:** Inside `Enter(Base_SO_State data)`, extract your typed configuration payload using `_data = UnwrapData<YourDataClass>(data);`. Because runtime instances are pooled, `Enter` only runs once on initial allocation—use `ReEnter()` for per-entry resets and `OnRecycle()` when an instance returns from the pool.
> * **Evergreen Override Discovery:** The template below shows core lifecycle hooks. Type `override ` inside your `State_` class to trigger IDE autocomplete for every virtual pipeline hook exposed by the base class.

> [!NOTE]
> **`Exit()` vs. `Destroy()` Lifecycle:**
> * **`Exit()`** runs every time the parent Scripted State transitions out to another state. The Sub-Action instance stays alive in memory (or returns to the pool during a blueprint swap)—use `Exit()` to clean up active gameplay effects, remove temporary modifiers, or reset per-use state.
> * **`Destroy()`** runs **only once** when the owning `ModularCharacterController` itself is torn down (`controller.Destroy()`). Use `Destroy()` strictly for final reference cleanup or unsubscribing from external events when the character is permanently destroyed.

```csharp
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using PixelDot2D.ModularCharacter.States.Scripted;
using PixelDot2D.ModularCharacter.States.Scripted.SubActions;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "[Custom] Sub Action YourCustomSubAction",
    menuName = GameStatics.M_MODULAR_CHARACTER_SCRIPTED_SUB_ACTION_PATH + "/[Custom] YourCustomSubAction",
    order = (int)Enum_GameIndexOrders.ModularCharacter_Scripted_SubAction_Index
)]
public class SO_Scripted_SubAction_CustomSubAction : Base_SO_Scripted_SubAction
{
    #region Fields
    [SerializeField] private Data_Scripted_SubAction_CustomSubAction _data = new();
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_State_Scripted_SubAction CreateRuntimeInstance(State_ModularCharacter_Scripted owner, bool enter)
    {
        return GetRuntimeInstance<State_Scripted_SubAction_CustomSubAction, State_ModularCharacter_Scripted>(owner, enter);
    }
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    #endregion
}

[System.Serializable]
public class Data_Scripted_SubAction_CustomSubAction : Base_Data_Scripted_SubAction
{
    #region Fields
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public Data_Scripted_SubAction_CustomSubAction() : base()
    {
    }
    #endregion
}

public class State_Scripted_SubAction_CustomSubAction : Base_State_Scripted_SubAction
{
    #region Fields
    private Data_Scripted_SubAction_CustomSubAction _data;
    #endregion

    //=========================================================================
    protected override void OnStart(State_ModularCharacter_Scripted owner)
    {
    }
    //=========================================================================
    public override void Enter(Base_SO_State data)
    {
        _data = UnwrapData<Data_Scripted_SubAction_CustomSubAction>(data);
    }
    //=========================================================================
    public override void ReEnter()
    {
    }
    //=========================================================================
    public override void OnRecycle()
    {
    }
    //=========================================================================
    public override void FixedUpdate(float deltaTime, float timeScale = 1)
    {
    }
    //=========================================================================
    public override void Update(float deltaTime, float timeScale = 1)
    {
    }
    //=========================================================================
    public override void Exit()
    {
    }
    //=========================================================================
    public override void Destroy()
    {
    }
}
```

> [!NOTE]
> **Combined `using` Directives:** The `using` statements above include every namespace required across all three classes (`SO_`, `Data_`, and `State_`) so you can paste the entire block into a single file and compile immediately. If you split each class into its own `.cs` file, your IDE will safely clean up any unused directives per file.

---

## 2. Extending Exit Actions

Exit Actions evaluate conditions that end the active Scripted State and route the controller to its next state, blueprint, or state chain.

### How Framework Routing & `TryExit()` Work

* **Built-In Routing & Fallbacks:** You do **not** write state-switching or blueprint-swapping code inside custom Exit Actions. `Base_Data_Scripted_Exit` exposes all standard routing fields (`Categories to Swap To`, `Fall Back To Master Blueprint`, `Blueprint to Swap To`, `State to Inject on Exit`, etc.), and `Base_State_Scripted_Exit` executes that top-to-bottom priority routing automatically whenever `TryExit()` succeeds. See [Scripted State — Exit Actions](../../Designer/ModularCharacter/ScriptedExitActions.md) or the `Base_Data_Scripted_Exit.cs` XML header for the full routing priority rules.
* **`OnValidate()` Is Mandatory:** Always call `_data?.Validate();` inside `OnValidate()` on your `SO_` class so `Base_Data_Scripted_Exit` can validate mutually exclusive blueprint/state override flags in the Inspector.
* **`OnEnter(Base_SO_State data)` vs. `Enter`:** Unlike Sub-Actions, `Base_State_Scripted_Exit` performs mandatory internal setup inside `Enter` before delegating to `protected override void OnEnter(Base_SO_State data)`. Treat `OnEnter` identically to `Enter` and unwrap your configuration via `UnwrapData<TData>(data)`.
* **Short-Circuit Execution in `TryExit()`:** `TryExit()` is evaluated top-to-bottom in Inspector order during `FixedUpdate`. The moment your `TryExit()` returns `true`, all remaining Exit Actions, Main Actions, and Sub-Actions for that tick immediately stop executing while the state awaits transition on the deferred queue.
* **Lifecycle & `using` Directives:** `Exit()` vs. `Destroy()` follows the exact same pooled lifecycle described in [Extending Sub-Actions](#1-extending-sub-actions), and the `using` block below includes all namespaces needed across all three classes (`SO_`, `Data_`, and `State_`) for single-file copy-pasting.

```csharp
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using PixelDot2D.ModularCharacter.States.Scripted;
using PixelDot2D.ModularCharacter.States.Scripted.Exits;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "[Custom] Exit Action YourCustomExitAction",
    menuName = GameStatics.M_MODULAR_CHARACTER_SCRIPTED_EXIT_ACTION_PATH + "/[Custom] YourCustomExitAction",
    order = (int)Enum_GameIndexOrders.ModularCharacter_Scripted_ExitAction_Index
)]
public class SO_Scripted_ExitAction_CustomExitAction : Base_SO_Scripted_Exit
{
    #region Fields
    [SerializeField] private Data_Scripted_ExitAction_CustomExitAction _data = new();
    #endregion

    #region Monobehaviour
    //=========================================================================
    private void OnValidate()
    {
        _data?.Validate();
    }
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_State_Scripted_Exit CreateRuntimeInstance(State_ModularCharacter_Scripted owner, bool enter)
    {
        return GetRuntimeInstance<State_Scripted_ExitAction_CustomExitAction, State_ModularCharacter_Scripted>(owner, enter);
    }
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    #endregion
}

[System.Serializable]
public class Data_Scripted_ExitAction_CustomExitAction : Base_Data_Scripted_Exit
{
    #region Fields
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public Data_Scripted_ExitAction_CustomExitAction() : base()
    {
    }
    #endregion
}

public class State_Scripted_ExitAction_CustomExitAction : Base_State_Scripted_Exit
{
    #region Fields
    private Data_Scripted_ExitAction_CustomExitAction _data;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public State_Scripted_ExitAction_CustomExitAction() : base()
    {
        _data = null;
    }
    //=========================================================================
    protected override void OnStart(State_ModularCharacter_Scripted owner)
    {
    }
    //=========================================================================
    protected override void OnEnter(Base_SO_State data)
    {
        _data = UnwrapData<Data_Scripted_ExitAction_CustomExitAction>(data);
    }
    //=========================================================================
    public override void ReEnter()
    {
    }
    //=========================================================================
    public override void OnRecycle()
    {
    }
    //=========================================================================
    public override void FixedUpdate(float deltaTime, float timeScale = 1)
    {
    }
    //=========================================================================
    public override void Update(float deltaTime, float timeScale = 1)
    {
    }
    //=========================================================================
    protected override bool TryExit()
    {
        return true;
    }
    //=========================================================================
    public override void Exit()
    {
    }
    //=========================================================================
    public override void Destroy()
    {
    }
    #endregion
}
```




---

## 3. Extending Gates

Gates act as entry preconditions (`CanEnter`) that determine whether the controller is allowed to transition into a Scripted State.

### How Background Evaluation & `CanEnter()` Work

* **`UpdateBackgroundLogic(...)` Replaces `Update` / `FixedUpdate`:** Because a Gate must track conditions *before* its state becomes active (such as cooldown timers or coyote-time windows), standard `Update` and `FixedUpdate` methods are **sealed** on `Base_State_Scripted_Gate`. Instead, the framework provides a single, hyper-focused `UpdateBackgroundLogic(...)` hook that runs continuously on every `FixedUpdate` tick regardless of whether the owning state is active—leaving `CanEnter()` to perform a clean, lightweight check (e.g., `return _timer <= 0f;`).
* **`CanEnter()` Execution Timing:** `CanEnter()` is evaluated immediately whenever `ChangeState` is called on the controller from any system, state, or external caller.
* **`Reset()` Support:** Override `Reset()` to clear cooldowns or timers externally when another system resets the state (e.g., resetting an air-dash gate upon landing).
* **Lifecycle & `using` Directives:** `Enter(Base_SO_State data)` (`UnwrapData<TData>`), `ReEnter()`, `OnRecycle()`, `Exit()` vs. `Destroy()`, and the combined `using` block follow the exact same conventions covered in [Extending Sub-Actions](#1-extending-sub-actions).

```csharp
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using PixelDot2D.ModularCharacter.Enums;
using PixelDot2D.ModularCharacter.States.Scripted;
using PixelDot2D.ModularCharacter.States.Scripted.Gates;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "[Custom] Scripted Gate YourCustomGate",
    menuName = GameStatics.M_MODULAR_CHARACTER_SCRIPTED_GATE_PATH + "/[Custom] YourCustomGate",
    order = (int)Enum_GameIndexOrders.ModularCharacter_Scripted_Gate_Index
)]
public class SO_Scripted_Gate_CustomGate : Base_SO_Scripted_Gate
{
    #region Fields
    [SerializeField] private Data_Scripted_Gate_CustomGate _data = new();
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_State_Scripted_Gate CreateRuntimeInstance(State_ModularCharacter_Scripted scriptedState, bool enter)
    {
        return GetRuntimeInstance<State_Scripted_Gate_CustomGate, State_ModularCharacter_Scripted>(scriptedState, enter);
    }
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    #endregion
}

[System.Serializable]
public class Data_Scripted_Gate_CustomGate : Base_Data_Scripted_Gate
{
    #region Fields
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public Data_Scripted_Gate_CustomGate() : base()
    {
    }
    #endregion
}

public class State_Scripted_Gate_CustomGate : Base_State_Scripted_Gate
{
    #region Fields
    private Data_Scripted_Gate_CustomGate _data;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public State_Scripted_Gate_CustomGate() : base()
    {
        _data = null;
    }
    //=========================================================================
    protected override void OnStart(State_ModularCharacter_Scripted owner)
    {
    }
    //=========================================================================
    public override void Enter(Base_SO_State data)
    {
        _data = UnwrapData<Data_Scripted_Gate_CustomGate>(data);
    }
    //=========================================================================
    public override void ReEnter()
    {
    }
    //=========================================================================
    public override void OnRecycle()
    {
    }
    //=========================================================================
    public override void UpdateBackgroundLogic(float deltaTime, Enum_ModularCharacterStateCategory currentState, float timeScale = 1)
    {
    }
    //=========================================================================
    public override bool CanEnter()
    {
        return true;
    }
    //=========================================================================
    public override void Reset()
    {
    }
    //=========================================================================
    public override void Exit()
    {
    }
    //=========================================================================
    public override void Destroy()
    {
    }
    #endregion
}
```



