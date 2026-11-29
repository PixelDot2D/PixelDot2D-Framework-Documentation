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
    public override Base_State_Scripted_SubAction CreateRuntimeInstance(State_ModularCharacter_Scripted owner)
    {
        return GetRuntimeInstance<State_Scripted_SubAction_CustomSubAction, State_ModularCharacter_Scripted>(owner);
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
>
> **`Exit()` vs. `Destroy()` Lifecycle:**
> * **`Exit()`** runs every time the parent Scripted State transitions out to another state. The Sub-Action instance stays alive in memory (or returns to the pool during a blueprint swap)—use `Exit()` to clean up active gameplay effects, remove temporary modifiers, or reset per-use state.
> * **`Destroy()`** runs **only once** when the owning `ModularCharacterController` itself is torn down (`controller.Destroy()`). Use `Destroy()` strictly for final reference cleanup or unsubscribing from external events when the character is permanently destroyed.



