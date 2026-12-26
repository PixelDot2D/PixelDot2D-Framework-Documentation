# Input ( KeybindManager )

`KeybindManager` acts as a scene singleton wrapper over Unity's Input System, letting gameplay scripts poll action states and movement vectors without scattering input events. It safely handles device hot-swapping and disconnections by returning `false` for actions and `Vector2.zero` for movement when no hardware is active.

## Core Architecture

- **Polling-Based Evaluation:** Scripts query `KeybindManager` directly with `(Enum_PlayerKeybinds, Enum_InputState)` rather than subscribing to fragmented hardware callbacks.
- **Data-Driven Input Sources:** Input devices are defined via `Base_SO_InputSource` ScriptableObject assets and instantiated at runtime, eliminating hardcoded device registration in `KeybindManager`.
- **"No Magic" Explicit Mapping:** Keybind profiles are mapped explicitly per source without reflection, avoiding runtime allocations and cross-context conflicts.
- **Built-In Save Integration:** `KeybindManager` implements `ISaveableAndLoadable` for binary persistence out of the box.


## Public API

### Action & Movement Queries

---
```csharp
public bool IsKeybindBeingUsed(Enum_PlayerKeybinds keybind, Enum_InputState inputState);
```
> Evaluates whether `keybind` satisfies the requested `Enum_InputState` (`Pressed` this frame, `Held`, or `Released` this frame) across all registered input sources, returning `false` if no device is active.
---
```csharp
public Vector2 GetMovementInputNormalized();
```
> Polls registered input sources in order and returns the first non-zero normalized movement `Vector2`, or `Vector2.zero` if no movement input or device is detected.
---
```csharp
public Vector2 GetMovementInputNormalizedWithToleranceSnap(float tolerance = M_INPUT_TOLERANCE);
```
> Evaluates each movement axis against `tolerance` (zeroing out inputs below the deadzone threshold and locking active axes to `-1.0f` / `1.0f`) before normalizing, producing uniform-speed 8-way cardinal and diagonal movement.
---

### Rebinding & Defaults

---
```csharp
public bool ChangeKeybind(Enum_PlayerKeybinds keybind);
```
> Listens for the first valid input across active devices and rebinds `keybind` exclusively on the device that received the input (e.g., pressing a gamepad button rebinds the gamepad mapping while leaving the keyboard bind untouched).

> [!IMPORTANT]
> You must poll `ChangeKeybind(...)` inside `Update()` (or a controlled rebinding loop) while waiting for player input. Once it returns `true`, stop calling it to end the rebind listener.
---
```csharp
public void SetDefaultBinds();
```
> Resets all registered input sources back to the default key mappings defined by the Input Source ScriptableObject.
---

### UI Formatting & Tooling Helpers

---
```csharp
public string GetKeybindAsString(string deviceSeparator, string bindingSeparator, params Enum_PlayerKeybinds[] keybind);
```
> Formats the current bindings for one or more keybinds across all registered devices into a single UI-ready string. For example, passing `deviceSeparator = " / "`, `bindingSeparator = ", "`, and `(Jump, Interact)` outputs `"Space / A, E / Circle"`.
---
```csharp
public string GetKeybindAsStringWithKeybindName(string deviceSeparator, string bindingSeparator, params Enum_PlayerKeybinds[] keybind);
```
> Works identically to `GetKeybindAsString(...)`, prepending each formatted keybind's readable name (via `AsString()`), such as `"Jump: Space / A, Interact: E / Circle"`.
---
```csharp
public Vector2 GetMousePosition(Camera camera);
```
> Helper primarily used by editor tooling and debug utilities. Returns the mouse cursor's world-space position via `camera.ScreenToWorldPoint(...)`, falling back to `camera`'s center anchor point if `Mouse.current` is `null`.
---


## Adding Keybinds

Append new actions to `Enum_PlayerKeybinds` (`PixelDot2D -> Scripts -> Core -> Input -> Enums`) and assign their defaults inside each active Input Source asset:

```diff
  public enum Enum_PlayerKeybinds
  {
      // ...
      Jump,
      Interact,
      Attack,
+     SpecialAttack,
  }
```

> [!CAUTION]
> **Live Save Compatibility (`Enum_PlayerKeybinds`):** Appending new keybinds at the bottom of `Enum_PlayerKeybinds` is safe—built-in input sources track entry counts internally and only read up to the count written in older save files. However, **never delete, reorder, or shrink** existing enum entries once your game ships with live save data, as removing entries leaves unread bytes in the binary stream and misaligns subsequent data. Instead, repurpose obsolete entries or append a `_Deprecated` suffix to preserve the enum layout.



## Creating a Custom Input Source

Custom input sources follow the framework's `SO_` / `Data_` / `Runtime` extension pattern and can live outside the Core assembly.

1. Add a new identifier for your device in `Enum_InputSources`(Located under `PixelDot2D -> Core -> Scripts -> Input -> Enums)`:

```diff
  public enum Enum_InputSources
  {
      // ...
+     Custom,
  }
```

2. Create a ScriptableObject definition (`Base_SO_InputSource`), a serializable data container (`Base_Data_InputSource`), and a runtime handler (`Base_InputSource`):

> * **Automatic Discovery:** Using `GameStatics.M_SO_INPUT_SOURCE_PATH + "/[Custom] ..."` registers your custom source in the Creation Hub automatically.
> * **Guaranteed Initialization:** `GetRuntimeInstance<T>(_data)` creates the runtime source and automatically invokes `Init(Base_Data_InputSource data)` with your serialized `_data` container, making the cast to `Data_InputSource_Custom` guaranteed.
> * **Reference Blueprint:** Inspect `InputSource_Keyboard.cs` for a complete implementation—including conflict swapping, binary save/load serialization, and handling edge cases like unifying keyboard and mouse inputs via virtual surrogate keys.

```csharp
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.InputSource;
using System.IO;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Input Source Custom",
    menuName = GameStatics.M_SO_INPUT_SOURCE_PATH + "/[Custom] Input source",
    order = (int)Enum_GameIndexOrders.Input_Source
)]
public class SO_InputSource_Custom : Base_SO_InputSource
{
    #region Fields
    [SerializeField] private Data_InputSource_Custom _data = new();
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_InputSource CreateRuntimeInstance()
    {
        return GetRuntimeInstance<InputSource_Custom>(_data);
    }
    //=========================================================================
    public override Enum_InputSources GetInputSourceKey()
    {
        return Enum_InputSources.Custom;
    }
    #endregion
}

[System.Serializable]
public class Data_InputSource_Custom : Base_Data_InputSource
{
    #region nonMonoBehaviour
    //=========================================================================
    public Data_InputSource_Custom() : base()
    {
    }
    #endregion
}

public class InputSource_Custom : Base_InputSource
{
    #region Fields
    private Data_InputSource_Custom _data;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public InputSource_Custom() : base()
    {
        _data = null;
    }
    //=========================================================================
    public override bool ChangeKeybind(Enum_PlayerKeybinds keybind)
    {
        return true;
    }
    //=========================================================================
    public override string GetKeybindAsString(Enum_PlayerKeybinds keybind)
    {
        return "";
    }
    //=========================================================================
    public override Vector2 GetMovementInputNormalized()
    {
        return Vector2.zero;
    }
    //=========================================================================
    public override void Init(Base_Data_InputSource data)
    {
        _data = data as Data_InputSource_Custom;
    }
    //=========================================================================
    public override void ISaveableAndLoadable_Load(BinaryReader reader, int majorPatchVersion, int loadVersion, int minorPatchVersion)
    {
    }
    //=========================================================================
    public override void ISaveableAndLoadable_OnLoadComplete(int majorPatchVersion, int loadVersion, int minorPatchVersion)
    {
    }
    //=========================================================================
    public override void ISaveableAndLoadable_OnPreLoad(int majorPatchVersion, int loadVersion, int minorPatchVersion)
    {
    }
    //=========================================================================
    public override void ISaveableAndLoadable_OnPreSave(int majorPatchVersion, int loadVersion, int minorPatchVersion)
    {
    }
    //=========================================================================
    public override void ISaveableAndLoadable_OnSaveComplete(int majorPatchVersion, int loadVersion, int minorPatchVersion)
    {
    }
    //=========================================================================
    public override void ISaveableAndLoadable_Save(BinaryWriter writer, int majorPatchVersion, int loadVersion, int minorPatchVersion)
    {
    }
    //=========================================================================
    public override bool IsKeybindBeingUsed(Enum_PlayerKeybinds keybind, Enum_InputState inputState)
    {
        return true;
    }
    //=========================================================================
    public override void ResetBinds()
    {
    }
    #endregion
}

```


---

## Runtime Rebinding Example

Attach `KeybindListener` to a UI prompt `GameObject` and wire `KeybindRebindMenu`'s public methods to UI buttons. Once `ChangeKeybind(...)` detects a valid key or button press, it automatically swaps any conflicting keybind in use on that device and disables the listener:

> [!NOTE]
> Ensure `KeybindManager` is active in your scene (`KeybindManager.m_Instance != null`) before invoking `Init(...)` or `ResetAllKeybinds()`.

```csharp

using PixelDot2D.Core.Enums;
using PixelDot2D.Core.InputSource;
using UnityEngine;

public class KeybindListener : MonoBehaviour
{
    #region Fields
    //Accessors
    private KeybindManager _keybindManager => KeybindManager.m_Instance;

    //Private
    private Enum_PlayerKeybinds _keyToChange = Enum_PlayerKeybinds.Interact;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Awake()
    {
        gameObject.SetActive(false);
    }
    //=========================================================================
    private void Update()
    {
        if (_keybindManager == null)
        {
            gameObject.SetActive(false);
            return;
        }

        if (_keybindManager.ChangeKeybind(_keyToChange))
        {
            string updatedBind = _keybindManager.GetKeybindAsStringWithKeybindName(" / ", ", ", _keyToChange);
            Debug.Log($"Successfully changed key! {updatedBind}");

            gameObject.SetActive(false);
        }
    }
    #endregion

    #region Public Methods
    //=========================================================================
    public void Init(Enum_PlayerKeybinds keyToChange)
    {
        _keyToChange = keyToChange;
        gameObject.SetActive(true);
    }
    #endregion
}
```

```csharp
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.InputSource;
using UnityEngine;
using UnityEngine.InputSystem;

public class KeybindRebindMenu : MonoBehaviour
{
    #region Fields
    //SerializeFields
    [SerializeField] private KeybindListener _keybindListener;
    //Accessors
    private KeybindManager _keybindManager => KeybindManager.m_Instance;
    //Private
    private readonly Enum_PlayerKeybinds[] _allKeybinds = new Enum_PlayerKeybinds[]
    {
        Enum_PlayerKeybinds.Jump,
        Enum_PlayerKeybinds.Interact,
        Enum_PlayerKeybinds.Attack,
        Enum_PlayerKeybinds.Dash,
    };
    #endregion

    #region Public Methods
    //=========================================================================
    private void Update()
    {
        if (IsKeyBingUsed(Key.F1))
        {
            RebindJump();
        }
        if (IsKeyBingUsed(Key.F2))
        {
            RebindInteract();
        }
        if (IsKeyBingUsed(Key.F3))
        {
            RebindAttack();
        }
    }
    //=========================================================================
    private bool IsKeyBingUsed(Key key)
    {
        return Keyboard.current[key].wasReleasedThisFrame;
    }
    //=========================================================================
    public void RebindJump()
    {
        StartRebind(Enum_PlayerKeybinds.Jump);
    }
    //=========================================================================
    public void RebindInteract()
    {
        StartRebind(Enum_PlayerKeybinds.Interact);
    }
    //=========================================================================
    public void RebindAttack()
    {
        StartRebind(Enum_PlayerKeybinds.Attack);
    }
    //=========================================================================
    public void ResetAllKeybinds()
    {
        _keybindManager.SetDefaultBinds();

        string formattedBinds = _keybindManager.GetKeybindAsStringWithKeybindName(" / ", ", ", _allKeybinds);
        Debug.Log($"Reset keybinds! {formattedBinds}");
    }
    #endregion

    #region Private Methods
    //=========================================================================
    private void StartRebind(Enum_PlayerKeybinds keyToChange)
    {
        if (_keybindListener.gameObject.activeInHierarchy)
        {
            return;
        }

        _keybindListener.Init(keyToChange);
    }
    #endregion
}
```



