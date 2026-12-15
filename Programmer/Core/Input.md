# Input (`KeybindManager`)

`KeybindManager` is a centralized singleton service provider built as a high-level abstraction wrapper around Unity's Input System. Living on a single scene `GameObject`, it unifies input polling across multiple hardware devices—returning simple `bool` states for actions and `Vector2` values for movement without requiring scattered event callbacks across gameplay scripts.

The system handles hardware hot-swapping automatically: whether a player uses a single device, plays with multiple devices connected simultaneously, unplugs all controllers mid-session, or plugs a new device in later, `KeybindManager` never throws errors or crashes—it safely falls back to `false` for keybind queries and `Vector2.zero` for movement vectors whenever no active device is available.

## Core Architecture

* **Polling-Based Evaluation (`IsKeybindBeingUsed`):** Gameplay systems query `KeybindManager` directly using `(Enum_PlayerKeybinds, Enum_InputState)` (e.g., pressed this frame, held, or released this frame) rather than subscribing to fragmented input events.
* **Explicit Hardware Registration:** `InputSource_Keyboard` and `InputSource_Gamepad` are pre-wired out of the box. Any custom physical or virtual input sources you create later must be explicitly registered inside `KeybindManager.Init()` in `KeybindManager.cs`—unregistered hardware sources are intentionally ignored.
* **"No Magic" Explicit Mapping:** Keybind profiles are manually mapped in code rather than discovered via reflection. This eliminates runtime allocation overhead and prevents accidental cross-contamination between contexts (such as an in-game `Jump` bind unintentionally triggering a UI toggle).
* **Built-In Save System Integration (`ISaveableAndLoadable`):** `KeybindManager` comes pre-wired with Core's binary persistence system out of the box so custom player keybinds can be saved and loaded automatically. If your project does not use Core's save system, you can safely remove `ISaveableAndLoadable` and its interface methods from `KeybindManager` and `Base_InputSource`.

> > [!TIP]
> > To add custom keybinds, append the new entry to `Enum_PlayerKeybinds` (`PixelDot2D -> Scripts -> Core -> Input -> Enums`) and map it inside each active hardware source (such as `InputSource_Keyboard` or `InputSource_Gamepad`). To add a brand-new hardware device type, use `InputSource_Keyboard` as your baseline reference.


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
> Resets all registered input sources back to the default key mappings defined inside each source's `SetDefaultBinds()` implementation.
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
    private KeybindManager _keybindManager => KeybindManager.m_Instance;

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
            Debug.Log(\$"Successfully changed key! {updatedBind}");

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

public class KeybindRebindMenu : MonoBehaviour
{
    #region Fields
    [SerializeField] private KeybindListener _keybindListener;

    private KeybindManager _keybindManager => KeybindManager.m_Instance;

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
    public void ResetAllKeybinds()
    {
        _keybindManager.SetDefaultBinds();

        string formattedBinds = _keybindManager.GetKeybindAsStringWithKeybindName(" / ", ", ", _allKeybinds);
        Debug.Log(\$"Reset keybinds! {formattedBinds}");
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





---

## Adding Keybinds & Extending Input Sources (`InputSource_Keyboard` Reference)

When adding a new keybind to `Enum_PlayerKeybinds`, you must open **both** framework-provided input sources (`InputSource_Keyboard` and `InputSource_Gamepad`) and register the new enum inside each source's `SetDefaultBinds()` method. You are also free to customize `_allowedKeybinds` in both sources to control which buttons or keys players are permitted to rebind.

When implementing a brand-new hardware input source (inheriting from `Base_InputSource`), inspect `InputSource_Keyboard.cs` as your primary architectural blueprint. It demonstrates several core patterns:

* **Combining Paired Devices via Surrogate Keys:** Rather than maintaining a separate mouse input source, `InputSource_Keyboard` merges mouse clicks into the same `Key`-based lookup dictionary using surrogate virtual keys (mapping physical mouse buttons to unused `Key` constants like `Key.RightCtrl` and `Key.RightAlt`). This lets mouse actions (such as `Attack`) flow through the exact same rebinding, serialization, and evaluation pipeline as keyboard keys.
* **Rebindable Whitelist (`_allowedKeybinds`) vs. Hardcoded Binds (`SetDefaultBinds`):** The `_allowedKeybinds` whitelist defines only the keys or buttons a player can select during runtime rebinding—blocking critical system keys like `Escape`. However, `_allowedKeybinds` does **not** restrict what `_keybinds` can hold. Fixed structural commands (such as `UI_Left_Click` or menu navigation) should be injected directly inside `SetDefaultBinds()` while being omitted from `_allowedKeybinds`, ensuring players can always navigate menus and never accidentally overwrite UI controls with gameplay actions.
* **Automatic Keybind Conflict Swapping:** The rebinding system automatically handles input swapping out of the box—if Action A is bound to `1` and Action B is bound to `2`, rebinding Action B to `1` automatically swaps Action A to `2` without leaving duplicate or unbound states.
* **Centralized Queries Over Raw Hardware Checks:** Mapping fixed UI and gameplay actions directly into `_keybinds` keeps all input queries routed through `KeybindManager`, avoiding scattered `Mouse.current` or `Keyboard.current` checks inside independent UI or gameplay scripts.


```diff
public enum Enum_PlayerKeybinds
{
    // ...
    Jump,
    Interact,
    Attack,
+   SpecialAttack,
}
```

---

## Creating a Custom Input Source

> [!IMPORTANT]
> **Required Location:** Custom input sources must live inside the framework folder at `PixelDot2D -> Core -> Scripts -> Input -> Input_Sources` (within the Core assembly) so `KeybindManager` can register and manage them directly.

Inherit from `Base_InputSource` and implement its required lifecycle, query, and serialization overrides:

> * **`Init()` & `ResetBinds()`:** Initialize internal binding collections in `Init()` and invoke `ResetBinds()` to populate default key mappings.
> * **`GetMovementInputNormalized()`:** Read directional hardware axes or buttons and return a normalized `Vector2` (returning `Vector2.zero` if the device is disconnected).
> * **`ChangeKeybind(Enum_PlayerKeybinds)` & `GetKeybindAsString(Enum_PlayerKeybinds)`:** Handle runtime key rebinding (including conflict swapping) and format the bound key or button into a UI-friendly string. Inspect `InputSource_Keyboard` for reference implementations.
> * **`IsKeybindBeingUsed(Enum_PlayerKeybinds, Enum_InputState)`:** Required by `Base_InputSource` to evaluate whether a bound key matches the requested `Enum_InputState` (pressed, held, or released).
> * **`ISaveableAndLoadable_*` Hooks:** Binary serialization callbacks used by `KeybindManager` to persist and restore custom bindings. See `InputSource_Keyboard` for a full binary read/write example, or remove these overrides if you strip `ISaveableAndLoadable` from `Base_InputSource`.

```csharp
using System.IO;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Extensions;
using PixelDot2D.Core.InputSource;
using UnityEngine;

public class DocumentationExample : Base_InputSource
{
    #region nonMonoBehaviour
    //=========================================================================
    public override void ResetBinds()
    {
    }
    //=========================================================================
    public override bool ChangeKeybind(Enum_PlayerKeybinds keybind)
    {
        return true;
    }
    //=========================================================================
    public override string GetKeybindAsString(Enum_PlayerKeybinds keybind)
    {
        return keybind.AsString();
    }
    //=========================================================================
    public override Vector2 GetMovementInputNormalized()
    {
        return Vector2.zero;
    }
    //=========================================================================
    public override void Init()
    {
        ResetBinds();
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
        throw new System.NotImplementedException();
    }
    #endregion
}
```

































---
---
---
---
---


> [!IMPORTANT]
> **Upcoming Refactor:** This guide covers the upcoming Input System refactor. Back up your local `.md` file if you want to keep the current docs until the patch ships, as this version will overwrite it once live.

# Input ( KeybindManager )

`KeybindManager` acts as a scene singleton wrapper over Unity's Input System, letting gameplay scripts poll action states and movement vectors without scattering input events. It safely handles device hot-swapping and disconnections by returning `false` for actions and `Vector2.zero` for movement when no hardware is active.

## Core Architecture

- **Polling-Based Evaluation:** Scripts query `KeybindManager` directly with `(Enum_PlayerKeybinds, Enum_InputState)` rather than subscribing to fragmented hardware callbacks.
- **Data-Driven Input Sources:** Input devices are defined via `Base_SO_InputSource` ScriptableObject assets and instantiated at runtime, eliminating hardcoded device registration in `KeybindManager`.
- **"No Magic" Explicit Mapping:** Keybind profiles are mapped explicitly per source without reflection, avoiding runtime allocations and cross-context conflicts.
- **Built-In Save Integration:** `KeybindManager` implements `ISaveableAndLoadable` for binary persistence out of the box. If your project disables persistence, remove `KeybindManager` from the Save/Load Manager list and strip `Keybinds` from `Enum_ISaveableAndLoadableKey`.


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
> Resets all registered input sources back to the default key mappings defined inside each source's `SetDefaultBinds()` implementation.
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
    private KeybindManager _keybindManager => KeybindManager.m_Instance;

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
            Debug.Log(\$"Successfully changed key! {updatedBind}");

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

public class KeybindRebindMenu : MonoBehaviour
{
    #region Fields
    [SerializeField] private KeybindListener _keybindListener;

    private KeybindManager _keybindManager => KeybindManager.m_Instance;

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
    public void ResetAllKeybinds()
    {
        _keybindManager.SetDefaultBinds();

        string formattedBinds = _keybindManager.GetKeybindAsStringWithKeybindName(" / ", ", ", _allKeybinds);
        Debug.Log(\$"Reset keybinds! {formattedBinds}");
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



