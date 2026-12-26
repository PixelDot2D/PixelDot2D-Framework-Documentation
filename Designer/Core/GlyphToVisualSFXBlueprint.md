# Glyph To Visual SFX Blueprint

Because this system sits directly on top of the [Visual SFX](VisualSFX.md) pipeline, read that page along with its modular action pages—[Position Actions](VisualSFXPositionActions.md), [Rotation Actions](VisualSFXRotationActions.md), [Scale Actions](VisualSFXScaleActions.md), and [Exit Actions](VisualSFXExitActions.md)—to understand all the behaviors each character can inherit. Be sure to also review the [Glyph To Visual SFX Manager](GlyphToVisualSFXManager.md) page for sprite mapping rules, case-insensitivity, inline `[icon]` tags, and manager setup.

The **Glyph To Visual SFX Blueprint** (`SO_GlyphToVisualSFXBlueprint`) is a reusable ScriptableObject asset that pairs a text string with a `SO_VisualSFXBlueprint` so designers can trigger world-space callouts cleanly from the Editor or via `SpawnGlyphs(position)`.

> [!NOTE]
> **Text-Only Blueprint:** `SO_GlyphToVisualSFXBlueprint` is built strictly for static text and inline `[icon]` callouts. If you need dynamic numeric pop-ups (such as damage numbers or numbers combined with trailing suffixes like `"45.5 Damage[Icon]!"`), see the zero-GC `DigitsToVisualSFX` helper methods on the [Glyph To Visual SFX Manager](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/Core/GlyphToVisualSFXManager.md#quick-tester) page.

## Creating a Glyph To Visual SFX Blueprint

1. Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**.
2. Navigate to **Core -> Visuals -> Glyph To Visual SFX Blueprint**.

<img width="1152" height="783" alt="image" src="https://github.com/user-attachments/assets/d8df77ee-d7f2-4323-99ad-25344f6b5ac9" />

---

### Bulk Creation (Recommended Workflow)

To scaffold a complete, pre-wired folder structure in one step:

1. Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**.
2. Navigate to **Macros -> Core -> Bulk Creation -> Build Glyph To Visual SFX Matrix**.

<img width="1275" height="777" alt="image" src="https://github.com/user-attachments/assets/3b40a235-fe2c-4a67-bacc-bc3cfcea4d95" />

This macro generates a dedicated root folder named `GlyphToVisualSFX` (which you can rename to anything you like) containing empty **Exit**, **Rotation**, **Position**, and **Scale** action subfolders alongside two root assets: `VisualSFX_Blueprint` and `Glyph_To_VisualSFX`—with `VisualSFX_Blueprint` already pre-wired into `Glyph_To_VisualSFX` so your assets stay organized and ready to configure immediately.

<img width="345" height="197" alt="image" src="https://github.com/user-attachments/assets/b77cbf3d-6259-4950-9081-73ffe7c0cba6" />

---

## Blueprint Parameters

### Glyph To Visual SFX Blueprint

<img width="1091" height="795" alt="image" src="https://github.com/user-attachments/assets/8519ab9e-cce2-4986-b8ce-6793dacae3aa" />

- **Text:** The text string rendered in world space (supports inline `[icon]` tags registered in the [Glyph To Visual SFX Manager](GlyphToVisualSFXManager.md), ignoring case).
- **Delay Per Character:** Delay (in seconds) between each consecutive character spawning; space characters (`' '`) do not add to this delay. Pairing a short character delay with **Fade In** enabled, an expanding **Scale Action**, and an oscillating **Position Action** produces a smooth wave effect across the text.
- **Anchor:** Sets the alignment pivot of the full rendered string relative to the spawn position. For example, **Bottom** centers the horizontal width of `"Hello World"` (placing the space between `"Hello"` and `"World"` at the horizontal center) and anchors its bottom edge just above the target position.
- **Offset:** An array of `Vector2` offsets chosen at random each time the blueprint spawns. Leave the array at size `0` or set a single `(0, 0)` entry for no offset or a consistent spawn point.
- **Angle:** An array of angles (in degrees) chosen at random on spawn. Tilts the entire string and expands characters outward along the selected angle.
- **Visual SFX:** The [`SO_VisualSFXBlueprint`](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/Core/VisualSFX.md) used to render and animate each character sprite.

> [!WARNING]
> Set the **Animations** array size to `0` (empty) on the referenced `SO_VisualSFXBlueprint`. The glyph system assigns each character's sprite on spawn, and Visual SFX animations take priority over static sprites—leaving an animation assigned will override the glyph sprite.
---

