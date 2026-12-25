# Visual SFX

**Visual SFX** are pooled, data-driven 2D sprite effects—such as dust bursts, hit sparks, afterimages, broken projectile debris, and floating indicators—powered by Core's animator and unified object pool. Instead of maintaining dozens of separate VFX prefabs, every Visual SFX blueprint shares a single pooled prefab configured on the fly with either a static sprite or an animation sequence alongside four independent behavior channels—**Position**, **Rotation**, **Scale**, and **Exit**—yielding **over 400 unique action combinations** before tuning parameter values or chaining multi-stage effects.

- **4-Channel Composition & Independent Timing:** While the blueprint's main duration runs, its **Position**, **Rotation**, and **Scale** channels manipulate their respective transforms concurrently and independently. Individual channels do not have to match the blueprint's full duration, allowing you to layer timed beats and pauses (for example, shaking in place for `0.3s`, holding still for `0.2s`, and then handing off to an **Exit** action that arcs and shrinks out).
- **Multi-Stage Chaining:** Blueprints can automatically chain into another Visual SFX blueprint upon completion—letting you sequence multi-phase effects (such as shrinking to zero, spawning a second stage that expands and shakes, and then exiting) with zero visual seam.


> [!NOTE]
> Visual SFX rely on **Core Managers** (`Under PixelDot2D -> Core -> Prefabs -> Core Managers`) in your active scene to initialize and serve pooled instances.


> [!TIP]
> **Sprite Pivot Alignment:** Set your sprite's **Pivot** to **Center** in Unity's Sprite Editor so rotations and scale changes expand and spin cleanly from the middle. You can intentionally break this rule when you want an effect to hinge or stretch from a specific anchor—such as setting a **Bottom** pivot so a blade of grass sways or stretches upward from its base.


## Creating a Visual SFX Blueprint

### Single Blueprint

To create a standalone Visual SFX Blueprint asset:

1. Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**.
2. Navigate to **Core -> Visual SFX -> Visual SFX Blueprint**.

<img width="1060" height="771" alt="image" src="https://github.com/user-attachments/assets/07ea64ef-8cc7-4bd1-913e-e85e2c6262dd" />

---

### Bulk Creation (Visual SFX Matrix)

While you can create a standalone blueprint as shown above, the Creation Hub also includes a bulk creation macro that scaffolds an organized folder hierarchy and pre-wired assets for you:

1. Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**.
2. Navigate to **Macros -> Core -> Bulk Creation -> Build Visual SFX Matrix**.

<img width="1280" height="763" alt="image" src="https://github.com/user-attachments/assets/565f12bc-d8f4-4bfa-8b4c-7f5b29d803f6" />

Running the macro generates the following pre-wired structure:

- **Visual SFX Blueprint:** A ready-to-configure blueprint asset.
- **Animation Folder:** Includes a pre-wired `SO_Animation` asset already linked to the blueprint (you can duplicate this asset inside the folder whenever you need additional animations without re-running the macro).
- **Channel Subfolders:** Dedicated empty folders for **PositionAction**, **RotationAction**, **ScaleAction**, and **ExitAction** so you can organize and test action combinations cleanly.

<img width="301" height="201" alt="image" src="https://github.com/user-attachments/assets/4000f83c-239b-47fe-8c53-a30f252487d5" />

---

## Configuration Parameters

The **Visual SFX Blueprint** defines the complete lifecycle of an effect. Unlike most other sub-systems, many parameters on both the blueprint and its individual **action channels** use arrays rather than single values. At runtime, one element is selected at random from each array:

- **Consistent Behavior (`Size = 1`):** Always selects that single value.
- **Curated Randomization (`Size > 1`):** Selects from a hand-picked pool of discrete values rather than a continuous `min`/`max` range—for example, picking strictly between scales `(1, 1)` and `(0.9, 1.1)` without ever rolling unwanted in-between numbers.
- **Zero-Math Probability Weighting:** Duplicating an entry in an array increases its odds of being chosen (for instance, listing a value twice makes it twice as likely to roll) without configuring weight curves or percentages.

<img width="791" height="997" alt="image" src="https://github.com/user-attachments/assets/1b1ed7bd-6c5a-44a3-ae77-22549b8ccd18" />

- **Amount:** An array of spawn counts selected at random each time the blueprint triggers. If left empty (`size = 0`) or if the rolled value is `<= 0`, it defaults to `1` internally.

### Blueprint Data

- **Fade In:** When `true`, smoothly fades the sprite in toward full opacity (`1.0`). When `false`, sets alpha to `1.0` immediately—use `false` for seamless visual handoffs (such as replacing a despawning projectile) so the swap is invisible, and `true` when an effect materializes out of thin air. If the blueprint's active duration ends before alpha reaches `1.0`, it automatically snaps to `1.0` before the **Exit** channel begins.
- **Animations:** An ordered array of `SO_Animation` assets played sequentially via Core's animator.
  - **Animation-Driven Duration:** If **Duration** is empty (`size = 0`) or rolls a value `<= 0`, the animation sequence governs the blueprint's active lifetime, advancing to the **Exit** channel only after the final animation in the array finishes according to its loop settings.
  - **Static Sprites & Frame Timing:** When the animation sequence governs lifetime (because **Duration** is empty or `<= 0`), a single-frame `SO_Animation` still uses its **Duration Per Sprite** value before triggering the **Exit** channel. Set **Duration Per Sprite** to `0` on the `SO_Animation` to enter the **Exit** channel immediately, or set a positive value (such as `0.2s`) to hold the static sprite on screen as a deliberate beat before exiting.

  - **Seamless Visual Handoffs:** When a blueprint's **Animations** array is left empty (`size = 0`), supported systems (such as `projectiles` or `PooledObject_HitBoxVisual_Sprite`) automatically pass their current sprite on the exact frame they disappear—letting a single generic blueprint make any projectile or sprite hitbox tumble, bounce, or fade out without creating separate VFX assets for each one.
- **Start Scale:** An array of `Vector2` starting scales selected at random on spawn.
- **Start Rotation:** An array of starting Z-axis angles (in degrees) selected at random on spawn (`0` applies no rotation; both positive and negative angles are supported).
- **Duration:** An array of active lifetimes (in seconds) selected at random on spawn. If empty (`size = 0`) or if a value `<= 0` is rolled, the **Animations** sequence controls when the blueprint transitions to its **Exit** channel.

### Action Channels & Chaining

- **Position Action:** The `ScriptableObject` controlling positional movement during the active phase. Cannot be `null`.
- **Rotation Action:** The `ScriptableObject` controlling rotational movement during the active phase. Cannot be `null`.
- **Scale Action:** The `ScriptableObject` controlling scale changes during the active phase. Cannot be `null`.
- **Exit Action:** The `ScriptableObject` controlling how the effect terminates once the active phase finishes. Cannot be `null`.
- **Sub Visual SFX:** Optional Visual SFX Blueprint spawned automatically at this effect's position once its **Exit Action** completes. Respects the 2D camera view and will not spawn if the effect is off-screen.

> [!TIP]
> **How Active Channels & Duration Interact:** **Position**, **Rotation**, and **Scale** run concurrently while the blueprint's **Duration** counts down, and **Exit** runs only after that active phase finishes (for example, a `0.2s` active duration followed by a `0.5s` Exit action produces a `0.7s` total lifetime). Individual active channels do not have to match the blueprint's **Duration**—setting a channel shorter than **Duration** lets it finish early and hold still (e.g., shaking for `0.2s` and pausing for `0.1s` before exiting), while setting it longer lets it run continuously until **Duration** expires and hands off to **Exit**.


## Testing in a Scene

> [!IMPORTANT]
> **Scene Prerequisite:** Ensure the **Core Managers** prefab (`PixelDot2D -> Core -> Prefabs -> Core Managers`) is placed in your scene so the Visual SFX object pool is initialized.

Attach the following minimal test script to any GameObject in your scene, assign your **Visual SFX Blueprint** in the Inspector, and hold the left mouse button in Play mode to spawn the effect at your cursor:

```csharp
using PixelDot2D.Core.Extensions;
using PixelDot2D.Core.InputSource;
using PixelDot2D.Core.Visuals;
using UnityEngine;
using UnityEngine.InputSystem;

public class DocumentationExample : MonoBehaviour
{
    #region Fields
    [SerializeField] private SO_VisualSFXBlueprint _visualEffect = null;

    private float _cooldown = 0.0f;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Update()
    {
        if (_cooldown > 0.0f)
        {
            _cooldown -= Time.deltaTime;
        }

        if (Mouse.current.leftButton.isPressed && _cooldown <= 0.0f)
        {
            if (_visualEffect == null)
            {
                return;
            }

            Vector2 position = KeybindManager.m_Instance.GetMousePosition(Camera.main);

            if (!Camera.main.IsWithSceneView2D(position))
            {
                return;
            }

            _visualEffect.SpawnSFX(position);

            _cooldown = 0.05f;
        }
    }
    #endregion
}
```




## Modular Action Slots

Each Visual SFX asset can compose up to four independent action phases that execute in parallel during playback and cleanup:

- **[Position Actions](VisualSFXPositionActions.md):** Controls directional movement, drift, or shake offsets while active.
- **[Rotation Actions](VisualSFXRotationActions.md):** Controls spin direction, angular velocity, or angle adjustments while active.
- **[Scale Actions](VisualSFXScaleActions.md):** Controls growth, shrinking, or pulse scaling over time.
- **[Exit Actions](VisualSFXExitActions.md):** Controls how the effect cleans up and returns to the object pool when finished (e.g., fading out or arc-dropping).

