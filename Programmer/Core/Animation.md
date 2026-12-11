# AnimationPlayer2D

`AnimationPlayer2D` is a lightweight, code-first alternative to Unity's `Animator` built specifically for sprite-driven 2D gameplay. Both [RB2DMovementManager](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Core/RB2DMover.md) and [ModularCharacter](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/ModularCharacter/ModularCharacterController.md) depend directly on `AnimationPlayer2D`—and because `Combat` wraps around the Movement Manager, frame-accurate attack synchronization works out of the box without state-machine boilerplate.

## How Sequence Playback Works

`AnimationPlayer2D` operates as a sequential animation queue rather than a node graph:

* **Sequential Chaining (`0` to `n`):** When passed an array of `SO_Animation` assets, `AnimationPlayer2D` plays through each clip in index order from `0` to `n`.
* **Terminal Loop Inheritance:** Once playback reaches the final clip (`n`), it adopts the looping mode configured on that last `SO_Animation` asset and continues repeating it. This lets you chain multi-stage transitions—such as `Landing -> Roll -> Running` when transitioning from a fall into movement—using a single array assignment with zero extra transition code.

## Public API




### Events & Delegates

---
```csharp
public delegate void OnFrameChange(int sequence, int index);
public event OnFrameChange m_OnFrameChange;
```
> **Event & Delegate.** Fires once per sprite index or sequence step change, allowing one-shot reactions without polling `GetCurrentFrame()` or `GetCurrentSequence()` inside `Update()`.
> * **General:** Even on a single-frame looping animation, this event fires on every cycle because the sequence step still advances.
> * **`Enum_AnimationLoopStyle.PingPong`:** In a 3-frame ping-pong loop (`0 -> 1 -> 2 -> 1 -> 0`), the middle index (`1`) fires twice as often as the boundary frames (`0` and `2`) to prevent frame-doubling when direction reverses.
> * **`Enum_AnimationLoopStyle.Single`:** Acts as a one-shot and stops firing after reaching the final frame until a new sequence is loaded via `Play(...)`.
> * **Timing & Cleanup:** Timing across all loop styles is driven by `Data_Animation._durationPerSprite`. You must call `Destroy()` at end-of-life to clear `m_OnFrameChange` and prevent dangling references.
---

### Lifecycle & Initialization

---
```csharp
public void Init(SpriteRenderer spriteRenderer); // (2 Overloads)
public void Init(SpriteRenderer spriteRenderer, params SO_Animation[] animations);
```
> Initializes the player with the target `SpriteRenderer`. Passing `params SO_Animation[] animations` pre-loads the sequence so playback is ready immediately on the first tick.
---
```csharp
public void Destroy();
```
> Performs end-of-life cleanup by unsubscribing all listeners from `m_OnFrameChange` (`= null`) to prevent memory leaks.
---

### Playback Control

---
```csharp
public void Play(params SO_Animation[] animations);
```
> Can be called at any time to immediately override and replace the active queue, playing the provided `SO_Animation` clips in index order (`0` to `n`). All preceding clips (`0` through `n - 1`) play once and immediately hand off to the next; only the final clip (`n`) respects its configured `Enum_AnimationLoopStyle` (e.g., chaining `Yawn -> Stretch -> Sleeping` loop).
---

```csharp
public void Insert(params SO_Animation[] animations);
```
> Prepends a sequence of animations to the front of the queue so they take over immediately in order. Once the inserted sequence finishes, playback naturally falls back to the previously queued animations that were shifted down.
---
```csharp
public bool Update(float deltaTime, float timeScale = 1.0f);
```
> Advances the active animation timeline by `deltaTime * timeScale`.
> * **Looping styles:** Returns `true` each time the final frame's duration expires, signaling that a full cycle has completed.
> * **Non-looping (`Single`):** Holds on the final frame once finished and continues returning `true` on subsequent ticks.
---
```csharp
public void Stop();
```
> Clears the internal animation queue and resets active playback tracking variables.
---

### State Queries

---
```csharp
public bool IsAnimationDonePlaying();
```
> Returns `true` only after the final animation in the active sequence has completed its playback (or completed a cycle, for looping styles).
---
```csharp
public int GetCurrentSequence();
```
> Returns the remaining sequence index in countdown order (`5 -> 4 -> 3 -> 2 -> 1 -> 0`), where `0` represents the final animation in the queue (the clip that holds or loops).
---
```csharp
public int GetCurrentFrame();
```
> Returns the active sprite index within the current clip, or `-1` if `AnimationPlayer2D` is currently stopped.
---







## Minimal Setup Example

Attach this script to a GameObject with a `SpriteRenderer` and assign at least one `SO_Animation` asset to `_animations` before entering Play Mode. While running, you can modify the `_animations` array in the Inspector and toggle `_updateAnimation` to hot-swap the active queue at any time.

> [!NOTE]
> `_animations` must not be `null` or empty when entering Play Mode, as `Init(_sr, _animations)` uses it to prime the initial sequence.

```csharp
using PixelDot2D.Core.Animation;
using UnityEngine;

public class DocumentationExample : MonoBehaviour
{
    #region Fields
    [SerializeField] private SO_Animation[] _animations = null;
    [SerializeField] private SpriteRenderer _sr = null;

    [Header("Hot-Swapping")]
    [SerializeField] private bool _updateAnimation = false;

    private AnimationPlayer2D _animationPlayer;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Awake()
    {
        _animationPlayer = new();
        _animationPlayer.Init(_sr, _animations);
    }
    //=========================================================================
    private void FixedUpdate()
    {
        _animationPlayer.Update(Time.fixedDeltaTime);

        HotSwapAnimation();
    }
    //=========================================================================
    private void OnDestroy()
    {
        _animationPlayer?.Destroy();
    }
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    private void HotSwapAnimation()
    {
        if (!_updateAnimation)
        {
            return;
        }

        _updateAnimation = false;

        if (_animationPlayer == null)
        {
            return;
        }

        _animationPlayer.Play(_animations);
    }
    #endregion
}
```


> [!TIP]
> To view all `SO_Animation` parameters and looping style options in detail, see the [Animation](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/Core/Animation.md#scriptableobject-parameters) section of the Designer documentation.



