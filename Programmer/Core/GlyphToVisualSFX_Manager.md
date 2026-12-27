# Glyph To Visual SFX Manager

`GlyphToVisualSFX_Manager` sits as a thin service-provider layer on top of [Visual SFX](VisualSFX.md), bridging world-space text callouts and `PooledObject_VisualSFX`. Rather than instantiating world-space UI Canvases or TextMeshPro objects, each character, number, or inline icon spawns as an independent pooled Visual SFX instance—inheriting full 4-channel behaviors (Scale, Movement, Rotation, Color) and chaining.

This unlocks kinetic, arcade-style typography directly in world space: damage numbers that pop up, squish, dash off to the side, and tumble into a pile of letters (demonstrated in `PixelDot2D -> ModularCharacter -> SO -> Passives -> FloatingCombatText`), or punchy character barks like `"HELLO!"` and `"CRIT!"`.

> [!NOTE]
> **Architectural Philosophy — Static UI vs. Kinetic Callouts:** `GlyphToVisualSFX_Manager` is not a replacement for Unity UI or TextMeshPro. PixelDot2D treats UI Canvases as **static layout layers** best reserved for menus, HUDs, and multi-line dialogue blocks. Whenever numbers, status popups, or short reactive callouts need to burst out of a character in world space, `GlyphToVisualSFX_Manager` acts as a zero-coupling bridge that avoids world-space Canvas rebuilds and TextMeshPro mesh overhead.

## Zero-GC Architecture & Implicit `ReadOnlySpan<char>`

The manager is engineered for **zero runtime garbage collection (0 GC)** across both standard text and multi-character icon tags:

* **Implicit `string` Conversion:** Although the public API accepts `ReadOnlySpan<char>`, C# defines an implicit conversion operator from `string` to `ReadOnlySpan<char>` (`MemoryExtensions.AsSpan`). You can pass standard C# `string` literals or variables directly into any method without manual `.AsSpan()` calls while still benefiting from zero-allocation character slicing under the hood.
* **Single-Character Lookup Cache:** During `Awake()`, all single-character entries registered in `_glyphs` are cached into a dedicated `char`-keyed dictionary (`_internalSingleCharLookup`). Standard character reads resolve directly by `char` without allocating substrings.
* **Zero-GC Multi-Character Tag Hashing:** Multi-character keys (such as `"[Smile]"`) are pre-hashed into a `long`-keyed dictionary (`_internalMultiCharLookup`) using a 64-bit FNV-1a case-insensitive hash (`ComputeCaseInsensitiveHash`). At runtime, bracketed slices are hashed directly from `ReadOnlySpan<char>` without allocating temporary `string` objects.
* **Single-Line Layout:** Multi-line wrapping and line breaks are intentionally omitted to keep layout math fast and allocation-free. If you need multi-line world-space callouts, invoke `StringToVisualSFX` once per line at offset positions (or use a standard UI Canvas for dense text).

## Glyph Resolution, Case Insensitivity & Inline Icons

* **Full Case Insensitivity (Characters & Tags):** `CreateInternalLookUp()` normalizes both single characters and multi-character hashes to be case-insensitive (`'a'` and `'A'` resolve identically, and registering `"[smile]"` in the asset matches `"[SmilE]"` at runtime). Developers who need case-sensitive glyph sets can customize `CreateInternalLookUp()` in `GlyphToVisualSFX_Manager.cs`.
* **Inline Icons & Bracket Escape Sequences:** Square brackets (`[...]`) act as an escape sequence operator for multi-character tags. Any key enclosed in brackets inside `_glyphs` (such as `"[Smile]"` or `"[Little Guy]"`) parses and spawns as a single glyph. Standalone `'['` or `']'` characters remain valid single glyphs, while empty `"[]"` sequences log an error.
* **Fallback, Hash Collision & Editor Validation:** Unrecognized characters or misspelled tags log an error and fall back to `_invalidKeyDefaultSprite`. Enable `_validate` in the Inspector to sanitize `_glyphs` via `ValidateDictionary()` before building; in the Unity Editor, `CreateInternalLookUp()` also logs an error if two multi-character keys produce a 64-bit hash collision so you can rename the conflicting key. All editor validation logic is stripped from runtime builds.

> [!TIP]
> Inspect `GlyphToVisualSFX_Manager.cs` directly to review internal character-spacing math, stagger delay behavior, and `CreateInternalLookUp()` customization hooks.

## Public API

> [!IMPORTANT]
> **Scene Service Provider Requirement:** `GlyphToVisualSFX_Manager` operates as a scene service provider. It is recommended to use Core Managers (`PixelDot2D -> Core -> Prefabs -> Core Managers`) as this needs the object pooler for Visual SFX, which Core Managers has.

> [!WARNING]
> **Leave Visual SFX Blueprint Animations Empty:** Ensure the **Animations** parameter on `visualSFX` is empty. `GlyphToVisualSFX_Manager` overrides each pooled instance's sprite with its resolved glyph; if an animation clip is configured on the blueprint, the Visual SFX system will prioritize and play that animation over the rendered glyphs.

---
```csharp
public static GlyphToVisualSFX_Manager m_Instance
```
> **Property.** Global service-provider singleton reference initialized during `Awake()`.

---
```csharp
public void DigitsToVisualSFX(Vector2 position, int digits, float angle, SO_VisualSFXBlueprint visualSFX, float delayPerCharacter, Enum_AnchorPoint anchor, bool flip = false, ReadOnlySpan<char> suffix = default); // (2 Overloads)
public void DigitsToVisualSFX(Vector2 position, float digits, float angle, SO_VisualSFXBlueprint visualSFX, float delayPerCharacter, Enum_AnchorPoint anchor, bool flip = false, ReadOnlySpan<char> suffix = default, ReadOnlySpan<char> format = default);
```
> Formats an `int` or `float` directly into a stack-allocated `Span<char>` buffer using `CultureInfo.InvariantCulture` (guaranteeing `'.'` as the decimal separator) and spawns it as glyph-based Visual SFX with zero heap allocations.
> * **`visualSFX`:** The `SO_VisualSFXBlueprint` defining the 4-channel Visual SFX behaviors (Scale, Movement, Rotation, Color) and chaining applied to every spawned glyph.
> * **`format` (`float` overload):** Defaults to `"0.##"` when omitted or empty—displaying whole numbers without trailing decimals (`100`) while rounding fractional values up to two decimal places (`12.35`). Pass any standard or custom numeric format string (such as `"F1"` or `"0"`) to override.
> * **`suffix`:** Optional text appended directly after the formatted number (e.g., passing `" Damage![smile]"` for `100` renders `"100 Damage![smile]"`). Include a leading space if separation from the digits is desired, and keep total combined length within the internal stack buffer (`_DIGIT_BUFFER`).
> * **`flip`:** Mirrors horizontal `anchor` alignment (e.g., `BottomLeft` becomes `BottomRight`) without reversing digit order, keeping numbers readable while flipping which side of `position` they extend toward.

---
```csharp
public void StringToVisualSFX(Vector2 position, ReadOnlySpan<char> text, float angle, SO_VisualSFXBlueprint visualSFX, float delayPerCharacter, Enum_AnchorPoint anchor, bool flip = false);
```
> Parses a character span into individual glyphs, spaces, and case-insensitive `[Tag]` escape sequences, spawning a sequential row of `PooledObject_VisualSFX` instances with zero heap allocations.
> * **`text`:** Accepts `ReadOnlySpan<char>` directly so both standard `string` literals/variables (via C# implicit conversion) and stack-allocated character buffers share a single zero-GC spawning pipeline.
> * **`visualSFX`:** The `SO_VisualSFXBlueprint` defining the 4-channel Visual SFX behaviors (Scale, Movement, Rotation, Color) and chaining applied to every spawned glyph.
> * **`delayPerCharacter`:** Stagger delay (in seconds) accumulated per spawned glyph from left to right. Spaces advance layout position without incrementing the delay multiplier.
> * **`flip`:** Mirrors horizontal `anchor` alignment without reversing character order, keeping text readable while flipping which side of `position` it extends toward.
---





### `SO_GlyphToVisualSFXBlueprint` Entry Point

For fixed, reusable text callouts (such as `"CRIT!"`, `"HELLO!"`, or inline icon barks), you do not need to reference `GlyphToVisualSFX_Manager.m_Instance` directly. Configure a **Glyph To Visual SFX Blueprint** (`SO_GlyphToVisualSFXBlueprint`) asset in the Inspector and call `SpawnGlyphs` directly on the ScriptableObject:

---
```csharp
public void SpawnGlyphs(Vector2 position, bool flip = false);
```
> **Method (`SO_GlyphToVisualSFXBlueprint`).** Convenience wrapper that resolves `GlyphToVisualSFX_Manager.m_Instance`, rolls random position offset and angle ranges configured on the blueprint, and forwards the asset's text, anchor, stagger delay, and `SO_VisualSFXBlueprint` to `StringToVisualSFX`.
> * **`position`:** World-space origin point before applying the blueprint's random offset range.
> * **`flip`:** Mirrors horizontal anchor alignment without reversing character order.
---







## Minimal Setup Example

> [!IMPORTANT]
> **Scene Prerequisite:** Ensure your scene contains the **Core Managers** prefab (providing `VisualSFXManager`, `GlyphToVisualSFX_Manager`, and `KeybindManager`) with your glyph sprites assigned on `GlyphToVisualSFX_Manager`.

The following test component spawns configured `SO_GlyphToVisualSFXBlueprint` callouts (`F1`) alongside zero-GC integer (`F2`) and floating-point (`F3`) damage numbers with an inline `[smile]` icon at the mouse cursor:

```csharp
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.InputSource;
using PixelDot2D.Core.Visuals;
using UnityEngine;
using UnityEngine.InputSystem;

public class DocumentationExample : MonoBehaviour
{
    #region Fields
    [SerializeField] private SO_GlyphToVisualSFXBlueprint _text;
    [SerializeField][TextArea] private string _digitSuffix = " Damage![smile]";
    [SerializeField] private float _angleForDamageTest = 0.0f;
    [SerializeField] private float _delayBetweenDamageText = 0.0f;
    [SerializeField] private float _damageFloatTest = 25.5f;
    [SerializeField] private int _damageIntTest = 100;
    [SerializeField] private SO_VisualSFXBlueprint _damageNumbers;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Update()
    {
        Vector2 mousePosition = KeybindManager.m_Instance.GetMousePosition(Camera.main);

        if (WasKeyUsed(Key.F1))
        {
            SpawnText(mousePosition);
        }

        if (WasKeyUsed(Key.F2))
        {
            SpawnIntDamageTest(mousePosition);
        }

        if (WasKeyUsed(Key.F3))
        {
            SpawnFloatDamageTest(mousePosition);
        }
    }
    #endregion

    #region NonMonoBehaviour
    //=========================================================================
    private bool WasKeyUsed(Key key)
    {
        return Keyboard.current[key].wasReleasedThisFrame;
    }
    //=========================================================================
    private void SpawnText(Vector2 position)
    {
        _text.SpawnGlyphs(position);
    }
    //=========================================================================
    private void SpawnIntDamageTest(Vector2 position)
    {
        GlyphToVisualSFX_Manager.
        m_Instance.
        DigitsToVisualSFX
        (
            position,
            _damageIntTest,
            _angleForDamageTest,
            _damageNumbers,
            _delayBetweenDamageText,
            Enum_AnchorPoint.Bottom,
            false,
            _digitSuffix
        );
    }
    //=========================================================================
    private void SpawnFloatDamageTest(Vector2 position)
    {
        GlyphToVisualSFX_Manager.
        m_Instance.
        DigitsToVisualSFX
        (
            position,
            _damageFloatTest,
            _angleForDamageTest,
            _damageNumbers,
            _delayBetweenDamageText,
            Enum_AnchorPoint.Bottom,
            false,
            _digitSuffix
        );
    }
    #endregion
}
```

