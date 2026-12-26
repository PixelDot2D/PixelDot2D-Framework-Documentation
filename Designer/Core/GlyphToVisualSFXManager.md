# Glyph To Visual SFX Manager

The **Glyph To Visual SFX Manager** acts as a service provider that bridges world-space sprite glyphs (characters, numbers, and inline icons) with the [Visual SFX](VisualSFX.md) pooling pipeline.

Because it sits as a decoupled layer on top of **Visual SFX**, every glyph spawned through this manager automatically inherits all 4-channel Visual SFX behaviors and chaining—allowing single-line world-space callouts like `"Hello"`, `"CRIT!"`, `"40000"`, or `"40000 [Icon]"` to wave, drift, shake, bounce, or fall off-screen without any Unity UI `Canvas` or `TextMeshPro` rebuild overhead. Whenever you create a new `SO_VisualSFX` Blueprint or add custom Visual SFX sub-actions, the Glyph To Visual SFX Manager can use them immediately with zero code changes—making it effortless to build expressive triggers (such as spawning `"Run away"` that shakes and drops off-screen when a character enters a danger zone).

> [!NOTE]
> **Single-Line Typography Design:** Line breaks are intentionally omitted to keep world-space layout fast and predictable, matching punchy arcade and modern 2D action typography. If you need multi-line callouts, trigger the manager once per line at offset positions, or use a standard UI `Canvas` for dense dialogue blocks.

## How Glyphs, Case, and Inline Icons Work

- **Case-Insensitive Matching:** By default, uppercase and lowercase characters resolve to the same glyph sprite (`'a'` and `'A'` map identically), matching bold, readable action-game lettering.
- **Inline Icons & Bracket Escape Sequences:** Square brackets (`[]`) act as an escape sequence for multi-character icon tags. Any tag registered in the glyph map—such as `[Smile]` or `[Little Guy]`—is parsed as a single sprite glyph inline with surrounding text (for example, `"40000 [CritIcon]"`).
- **Standalone Brackets & Fallback Sprites:** Unpaired `[` or `]` characters still render normally as single glyphs, while empty `[]` tags or unrecognized keys log an error and render using the configured **Invalid Key Default Sprite**.
- **Pre-Build Sanitization:** Use the Inspector validation toggle before building to verify that your glyph entries are clean and properly mapped (validation logic is stripped from runtime builds).

---

## Setup & Inspector Parameters

---
### Glyph To Visual SFX Manager
To locate the **Glyph To Visual SFX Manager**, open the **Core Managers** prefab at `PixelDot2D -> Core -> Prefabs -> Core Managers`. Using this prefab is recommended because **Glyph To Visual SFX Manager** relies on the **Visual SFX** object pool, and **Core Managers** houses both systems together.

<img width="1091" height="598" alt="image" src="https://github.com/user-attachments/assets/047767a1-892d-4c9a-8857-96ec8ef79337" />

- **Validate:** Toggles pre-build dictionary sanitization in the Inspector (stripped from runtime builds). Validation strips invalid multi-character keys that are not wrapped in `[...]` and automatically appends a closing `]` if you enter an unclosed bracket tag (such as `[Smile`).
- **Padding:** Extra spacing added between consecutive rendered glyphs when text spawns.
- **Space Padding:** The horizontal width applied whenever an actual space character (`' '`) is read in the input text.
- **Glyphs:** The dictionary mapping keys to glyph sprites:
  - **Single Characters:** Enter a single character for standard letters, numbers, or punctuation keys (e.g., `A`, `0`, `!`, `.`). Do not add both uppercase and lowercase entries for the same letter (enter only `A` or `a`, not both), as casing is ignored across the system.
  - **Inline Icon Tags:** Wrap multi-character icon keys in square brackets (e.g., `[Smile]`, `[CritIcon]`). Unbracketed multi-character keys cannot be parsed and will be stripped when **Validate** runs.
  - **Case-Insensitive Matching:** Keys ignore casing everywhere—an icon registered as `[ICON]` can be written as `[icon]` in any blueprint text field and will resolve identically.
  - **Sprite Sizing & Defaults:** Glyphs are standard Unity `Sprite` assets and can be any resolution or size you want. The framework includes a default glyph map covering `A–Z`, `0–9`, and common punctuation (`!`, `.`, etc.) that you can replace with your own sprites.
  - **Hash Collision Safety:** Custom icon tags use an internal hash with roughly a 1-in-36-trillion collision chance. If two tags ever collide at runtime (e.g., `[Icon1]` and `[Icon2]`), the console logs the conflicting keys and overrides with the newer entry so the game continues running—simply rename one tag slightly (e.g., `[Icon2.]`) to resolve it.
  - **Hash Collision Safety:** Custom icon tags use an internal hash with roughly a 1-in-36-trillion collision chance. If two tags ever collide at runtime (e.g., `[Icon1]` and `[Icon2]`), the console logs the conflicting keys and overrides with the newer entry so the game continues running—simply rename one tag slightly (e.g., `[Icon2.]`) to resolve it.
- **Invalid Key Default Sprite:** Fallback sprite rendered whenever an unrecognized character or tag is encountered (defaults to a `?` sprite included with the framework). In the Editor, missing keys also log the exact unrecognized key to the console while still displaying this fallback sprite so issues are easy to spot during playtesting.
---


## Quick Tester

Attach this test component to any GameObject in your scene to preview `SO_GlyphToVisualSFXBlueprint` callouts (`F1`), integer damage pop-ups with an inline suffix and icon (`F2`), and floating-point damage pop-ups (`F3`) at your cursor position.

> [!IMPORTANT]
> **Scene Prerequisite:** Ensure the **Core Managers** prefab is present in your scene before entering Play Mode, as this example relies on `GlyphToVisualSFX_Manager`, `KeybindManager`, and the **Visual SFX** object pool.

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
    [SerializeField] private string _digitSuffix = " Crit! [smile]";
    [SerializeField] private float _angleForDamageTest = 0.0f;
    [SerializeField] private float _delayBetweenDamageText = 0.0f;
    [SerializeField] private float _damageFloatTest = 25.5f;
    [SerializeField] private int _damageIntTest = 100;
    [SerializeField] private SO_VisualSFXBlueprint _damageNumbers;

    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Awake()
    {

    }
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

> [!TIP]
> Replace `[smile]` in **Digit Suffix** with any `[Tag]` registered in your **Glyph To Visual SFX Manager**'s **Glyphs** dictionary (or leave **Digit Suffix** blank for plain numbers).

