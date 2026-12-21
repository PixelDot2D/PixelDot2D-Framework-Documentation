# Self-Contained (Concrete) States

## Overview

A **Self-Contained (Concrete) State** is a single C# state class that owns its entire lifecycle, physics, input handling, and exit conditions (such as a bespoke `PlayerDash` or custom boss state).

> [!NOTE]
> **Assembly Freedom:** You do **not** need to place custom states inside the PixelDot2D framework folder or `.asmdef`. The framework's factory bridge (`GetRuntimeInstance<TState, TOwner>`) instantiates and injects your state across assembly boundaries (or from the default `Assembly-CSharp` assembly) without coupling `ModularCharacterController` to your game code.

Every custom concrete state uses a three-class triad to separate flyweight editor configuration from pooled runtime execution:

1. **`SO_` (`Base_SO_ModularCharacter`):** The `ScriptableObject` asset created in the editor and assigned to a Character Blueprint.
2. **`Data_` (`Base_Data_ModularCharacter`):** The serialized configuration payload stored inside the `ScriptableObject`.
3. **`State_` (`Base_State_ModularCharacter`):** The pooled runtime instance that executes your gameplay logic.

---

## Lifecycle & Method Contracts

Because the framework pools and reuses state instances across blueprint swaps and state transitions, override the lifecycle hooks below according to their exact execution phase:

### Initialization & Pooling
* **`OnStart(ModularCharacterController owner)`:** Called once when the runtime instance is first allocated internally, before `OnEnter`.
* **`OnEnter(Base_SO_State data)`:** Called once when the state is initialized for the first time. Unwrap your typed configuration via `UnwrapData<TData>(data)` and allocate any runtime collections here. *(Never called again on subsequent entries because the instance is pooled rather than destroyed.)*
* **`ReEnter()`:** Called whenever the controller transitions back into this state while it already lives in the active state table (e.g., `Idle -> Jump -> Idle`). Use this to reset per-entry timers or flags.
* **`OnRecycle()`:** Called when a state was shelved into the internal pool (e.g., swapping from a Mage blueprint to a Warrior blueprint) and is later pulled back out of the pool when swapping back to Mage. Treat this as a "soft constructor" to re-bind references or clean up anything `Exit()` could not reset.
* **`Destroy()`:** Final cleanup called when `ModularCharacterController.Destroy()` runs.

### Execution & Transitions
* **`CanEnter()`:** Gate check evaluated by the controller before entering the state (e.g., checking `JumpStat.Current > 0`). Return `false` to reject the transition.
* **`FixedUpdate(float deltaTime, float timeScale = 1)`:** Physics and deterministic state logic tick.
* **`Update(float deltaTime, float timeScale = 1)`:** Frame-rate logic tick.
* **`Exit()`:** Invoked by the controller only after a state transition is approved and executed—your state never calls `Exit()` on itself directly, ensuring exit logic runs deterministically without guessing whether a transition succeeded.
* **`Reset()`:** External reset hook invoked by other systems or passives (e.g., resetting dash cooldowns when landing or jumping).

---

## Implementation Template

> [!TIP]
> * **Automatic Creation Hub Registration:** Keep the `GameStatics.M_MODULAR_CHARACTER_STATES_*_PATH` prefix in `[CreateAssetMenu]` and only replace the asset name string (for example, `"/[Custom] - Your Custom Concrete Dash Name"`). The framework's editor scanner will automatically pick up your class and surface it inside the **Advanced Creation Hub** (**Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**).
> * **Discovering All Lifecycle & Pipeline Hooks:** The template below only lists core lifecycle overrides. To keep the docs evergreen as new hooks are added, simply type `override ` inside your `State_` class to trigger IDE autocomplete for every virtual hook exposed by `Base_State_ModularCharacter` (such as damage interception, pre/post stat modification, and callbacks).

> [!TIP]
> **State Transition Requests (`ChangeState`):** Calling `m_Owner.ChangeState(...)` inside `FixedUpdate` or `Update` is a transition *request*, not a forced override. It returns a `bool` indicating whether the transition succeeded—if the target state's `CanEnter()` check returns `false` (or lacks priority), the current state remains active. Wrap transitions in an `if` check and `return` early so fallthrough checks only run when a transition is rejected:
> ```csharp
> if (shouldTransition && m_Owner.ChangeState(Enum_ModularCharacterStateCategory.Descend))
> {
>     return;
> }
> ```


```csharp

using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using PixelDot2D.ModularCharacter;
using PixelDot2D.ModularCharacter.Enums;
using PixelDot2D.ModularCharacter.States;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Your Custom Concrete Dash Name",
    menuName = GameStatics.M_MODULAR_CHARACTER_STATES_DASH_PATH + "/[Custom] - Your Custom Concrete Dash Name",
    order = (int)Enum_GameIndexOrders.ModularCharacter_State_Index
)]
public class SO_ModularCharacter_CustomConcreteClass : Base_SO_ModularCharacter
{
    #region Fields
    [SerializeField] private Data_ModularCharacter_CustomConcreteClass _data = new();
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void OnValidate()
    {
        _data?.Validate();
    }
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_State_ModularCharacter CreateRuntimeInstance(ModularCharacterController controller, bool enter)
    {
        return GetRuntimeInstance<State_ModularCharacter_CustomConcreteClass, ModularCharacterController>(controller, enter);
    }
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    //=========================================================================
    public override Enum_ModularCharacterStateCategory GetStateType()
    {
        return Enum_ModularCharacterStateCategory.Dash;
    }
    #endregion
}

[System.Serializable]
public class Data_ModularCharacter_CustomConcreteClass : Base_Data_ModularCharacter
{
    #region Fields
    #endregion

    //=========================================================================
    public Data_ModularCharacter_CustomConcreteClass() : base()
    {
    }
}

public class State_ModularCharacter_CustomConcreteClass : Base_State_ModularCharacter
{
    #region Fields
    private Data_ModularCharacter_CustomConcreteClass _data;
    #endregion

    //=========================================================================
    public State_ModularCharacter_CustomConcreteClass() : base()
    {
        _data = null;
    }
    //=========================================================================
    protected override void OnStart(ModularCharacterController owner)
    {
    }
    //=========================================================================
    protected override void OnEnter(Base_SO_State data)
    {
        _data = UnwrapData<Data_ModularCharacter_CustomConcreteClass>(data);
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
    public override bool CanEnter()
    {
        return true;
    }
    //=========================================================================
    public override void FixedUpdate(float deltaTime, float timeScale = 1)
    {
        if (true)
        {
            m_Owner.ChangeState(Enum_ModularCharacterStateCategory.Descend);
        }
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
    public override void Reset()
    {
    }
    //=========================================================================
    public override void Destroy()
    {
    }
}

```

> [!NOTE]
> **Combined `using` Directives:** The `using` statements at the top of the snippet include every namespace required across all three classes (`SO_`, `Data_`, and `State_`) so you can paste the entire block into a single file and compile immediately. If you split each class into its own `.cs` file, your IDE will safely clean up any unused directives per file.


