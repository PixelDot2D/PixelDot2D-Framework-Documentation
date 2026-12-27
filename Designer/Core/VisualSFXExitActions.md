# Visual SFX - Exit Actions

**Exit Actions** control the final act of a Visual SFX once its active duration finishes. Unlike **Position**, **Rotation**, and **Scale** actions—which run concurrently and only touch their own transform property—an Exit Action runs alone as the sole owner of the effect, giving it full freedom to move, rotate, scale, and fade the sprite simultaneously until the effect finishes and returns to the object pool. Once an Exit Action completes, any configured **Sub Visual SFX** is spawned automatically.

> [!NOTE]
> **Curated Array Randomization:** Like the Visual SFX Blueprint itself, most parameters on Exit Actions are arrays rather than single values. At runtime, one element is picked at random from each array—giving you consistent behavior at `size = 1`, curated discrete choices at `size > 1` (never rolling unwanted in-between numbers), and zero-math probability weighting simply by duplicating entries.

## Locating Exit Actions

To create an Exit Action asset:

1. Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**.
2. Navigate to **Core -> Visual SFX -> Exit Actions**.

<img width="1097" height="773" alt="image" src="https://github.com/user-attachments/assets/3c5292ce-d311-4089-bd17-ebfed978378a" />

---

## Included Exit Actions

### Instant

Immediately returns the Visual SFX to the object pool with no transition animation—ideal when a sprite animation already draws its own dissipation frames and needs to disappear the moment its active duration ends. Because it holds no custom parameters, a single **Instant** asset can be shared across every blueprint that needs an immediate despawn.

---

### Arc Drop

Launches the Visual SFX upward to a target apex height and drops it downward under gravity while spinning and optionally fading out—an all-purpose exit for ejected bullet casings, scattering coins, bouncing debris, or rubble that shakes in place before tumbling off-screen. The effect completes and pools itself as soon as it either finishes fading out or falls below the bottom of the 2D camera view.

<img width="747" height="887" alt="image" src="https://github.com/user-attachments/assets/3c853bb0-01e0-4e52-899a-d50df4a3a90e" />

- **Apex Height:** An array of peak upward heights (in world units) picked at random when the exit begins.
- **Horizontal Speed:** An array of horizontal travel speeds (in world units per second) picked at random when the exit begins.
- **Direction Sign:** An array of horizontal direction multipliers (`1` for right, `-1` for left) picked at random when the exit begins.
- **Gravity:** An array of base downward gravity accelerations picked at random when the exit begins.
- **Fall Gravity Multiplier:** An array of gravity multipliers applied once the effect passes its apex and begins falling (`> 1.0` creates a snappier, heavier drop).
- **Rotation Speed:** An array of spin speeds (in degrees per second) picked at random when the exit begins. Set to a single element of `0` (`size = 1`) for no rotation.
- **Fade Speed:** An array of alpha fade-out speeds applied once the effect begins falling. Set to a single element of `0` (`size = 1`) to keep the sprite fully opaque until it falls off-screen.

---

### Collapse

Squeezes the Visual SFX flat along one axis while stretching it outward along the perpendicular axis until it vanishes to zero scale—resembling a shrinking portal, a collapsing black hole, or an old CRT monitor snapping off.

<img width="753" height="563" alt="image" src="https://github.com/user-attachments/assets/fbc30c14-9b03-4742-b03a-58c3a76fcfbb" />

- **Axis:** Chooses which axis collapses to zero (`X` collapses width inward while stretching height vertically; `Y` collapses height into a thin horizontal line while stretching width outward).
- **Duration:** An array of collapse durations (in seconds) picked at random when the exit begins.
- **Stretch Amount:** An array of perpendicular expansion multipliers picked at random when the exit begins (`0.5` stretches the opposite axis to 150% of its starting size as the primary axis collapses to zero).

---

### Dissipate

Drifts the Visual SFX along a direction while smoothly fading its sprite opacity to zero—ideal for lingering smoke puffs, steam, mist, or dissolving magic particles.

<img width="752" height="632" alt="image" src="https://github.com/user-attachments/assets/2dbb74ec-00ba-40a3-a15d-48f66e707900" />

- **Fade Speed:** An array of alpha fade-out rates picked at random when the exit begins, controlling how quickly the sprite dissolves into transparency.
- **Drift Direction:** An array of `Vector2` movement directions picked at random when the exit begins.
- **Drift Speed:** An array of `Vector2` movement speeds (in world units per second along X and Y) picked at random when the exit begins.

---

### Fade

Smoothly fades the Visual SFX's sprite opacity down to zero without altering its position, rotation, or scale, returning the object to the pool once completely transparent.

<img width="742" height="512" alt="image" src="https://github.com/user-attachments/assets/5a5fb29c-080d-4fdb-9d91-6c9c486327fe" />

- **Fade Speed:** An array of alpha fade rates (in alpha units per second, where full opacity is `1.0`) picked at random when the exit begins (for example, `1.0` fades from full opacity to invisible in `1.0` second, `2.0` takes `0.5` seconds, and `0.5` takes `2.0` seconds).

---

### Pop and Vanish

Quickly swells the Visual SFX outward into a brief burst before rapidly shrinking it down to zero scale—giving disappearing bubbles, magic sparks, or UI icons a punchy, elastic vanish.

<img width="747" height="638" alt="image" src="https://github.com/user-attachments/assets/58915a17-eea2-4ea1-9399-7826962adf14" />

- **Duration:** An array of total exit durations (in seconds) picked at random when the exit begins.
- **Burst Amount:** An array of outward swell multipliers picked at random when the exit begins (`0.4` swells up to 40% larger during the initial pop before collapsing down to zero).

---

### Scale Shrink

Smoothly shrinks the Visual SFX down to zero scale along a quadratic ease-in curve—starting gently and accelerating into a crisp vanish before returning to the object pool.

<img width="748" height="471" alt="image" src="https://github.com/user-attachments/assets/74808667-ab7c-4409-bda5-1a57f8fca4a1" />

- **Duration:** An array of shrink durations (in seconds) picked at random when the exit begins.

---

### Wind Up Spin Out

Performs a two-beat anticipation exit: first swelling outward while briefly recoiling in the opposite spin direction to build momentum, then snapping into a fast forward spin as it shrinks down to zero scale—ideal for cartoon hits, vanishing pickups, or dramatic spell dismissals.

<img width="747" height="1093" alt="image" src="https://github.com/user-attachments/assets/dc4f157e-1517-4c88-a2a9-8061403ed1af" />

- **Duration:** An array of total exit durations (in seconds) picked at random when the exit begins.
- **Wind Up Ratio:** An array of normalized time splits (`0.0` to `1.0`) picked at random when the exit begins, controlling what fraction of **Duration** is spent in the initial recoil/growth phase before the forward spin-out begins (for example, `0.3` spends the first 30% winding up and the remaining 70% spinning out).
- **Wind Up Speed Multiplier:** An array of reverse spin speed multipliers picked at random when the exit begins, scaling **Spin Speed** during the initial wind-up recoil (for example, `0.5` recoils backward at half the main spin speed while decelerating to a stop at the peak of the wind-up).
- **Peak Growth:** An array of maximum scale swell amounts reached at the peak of the wind-up phase, picked at random when the exit begins (`0.3` grows to 30% larger than starting size before shrinking down to zero).
- **Spin Speed:** An array of forward spin velocities (in degrees per second) during the collapse phase, picked at random when the exit begins.
- **Direction Sign:** An array of spin direction multipliers (`1` or `-1`) picked at random when the exit begins, setting the final spin direction (the wind-up automatically recoils in the opposite sign).

---




### Wind Up Dash

Pulls the Visual SFX backward along the opposite launch direction while squashing and leaning back, then accelerates forward, tumbling off-screen with a speed stretch—ideal for kinetic callouts, or departing effects. The effect pools itself once it clears all four 2D camera edges if enabled, or reaches **Max Duration**. Because **Max Duration** can cut the dash short mid-flight (such as dashing left-to-right for `0.5s`) and automatically trigger **Sub Visual SFX**, chaining **Wind Up Dash** into **Arc Drop** makes the effect look like it slammed into an invisible wall and tumbled down.

<img width="1137" height="603" alt="image" src="https://github.com/user-attachments/assets/9a31a1c7-79cb-4980-9aa1-64408097cec1" />

* **Disable When Out Of Camera View:** Automatically disables the effect and returns it to the pool once all four bounds of the sprite leave the main camera's view. Note that this check runs immediately—including during the initial wind-up recoil—so leave this disabled if the effect spawns near a screen edge and needs to finish its full wind-up and tumble duration uninterrupted.
* **Launch Direction:** An array of `Vector2` travel directions picked at random when the exit starts (normalized automatically; the wind-up recoils along the opposite vector).
* **Recoil Distance:** An array of pullback distances (in world units) picked at random when the exit starts, controlling how far backward the sprite coils before reversing direction.
* **Dash Acceleration:** An array of forward accelerations (in world units per second squared) picked at random when the exit starts, governing both the initial recoil speed and how rapidly the sprite rockets off-screen.
* **Tilt Angle:** An array of lean-back angles (in degrees) picked at random when the exit starts; the lean direction automatically flips away from the horizontal launch direction.
* **Squash Amount:** An array of compression multipliers picked at random when the exit starts, flattening the sprite along its dominant travel axis while expanding perpendicular during the wind-up.
* **Stretch Amount:** An array of elongation multipliers picked at random when the exit starts, stretching the sprite along its dominant travel axis as it launches forward.
* **Tumble Speed:** Rotational spin speed (in degrees per second) applied after the initial lean-back tilt completes, making the effect look as though it wound up before rolling along its launch direction. Supports both positive (counter-clockwise / left) and negative (clockwise / right) values to control the tumble direction.
* **Max Duration:** An array of maximum lifetimes (in seconds) picked at random when the exit starts, acting as both an off-screen failsafe and an intentional cut-off point for chaining mid-flight impacts into **Sub Visual SFX**.


