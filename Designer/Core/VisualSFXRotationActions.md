# Visual SFX - Rotation Actions

**Rotation Actions** control how a Visual SFX rotates along the Z axis during its active phase—such as spinning continuously, wobbling side to side, or snapping between discrete angles. Because the active channels run concurrently, the Rotation Action is the only channel that modifies the effect's rotation during the active duration (the **Exit** channel takes over once the active phase finishes and may also rotate the object).

> [!NOTE]
> **Curated Array Randomization:** Like the Visual SFX Blueprint itself, most parameters on Rotation Actions are arrays rather than single values. At runtime, one element is picked at random from each array—giving you consistent behavior at `size = 1`, curated discrete choices at `size > 1` (never rolling unwanted in-between numbers), and zero-math probability weighting simply by duplicating entries.

---

## Locating Rotation Actions

To create a Rotation Action asset:

1. Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**.
2. Navigate to **Core -> Visual SFX -> Rotation Actions**.

<img width="985" height="786" alt="image" src="https://github.com/user-attachments/assets/59ef5a07-68fa-440a-b0e8-79e0a2f910cb" />

---

## Included Rotation Actions

### Default

Leaves the Visual SFX at its initial spawn rotation throughout the active phase. Because it holds no custom parameters, a single **Default** asset can be shared across every blueprint that does not require active rotation rather than creating duplicates.

---

### Snap Flicker

Snaps the Visual SFX instantaneously between discrete angle offsets at fixed intervals with no smoothing or interpolation—ideal for comic-style hit sparks, electrical crackles, or stop-motion jitter. When multiple distinct angles are provided, it avoids picking the same angle twice in a row so every step produces a visible snap.

<img width="792" height="756" alt="image" src="https://github.com/user-attachments/assets/0a0a7687-e6a3-494f-b9ef-ce343858f846" />

- **Interval:** An array of step durations (in seconds) picked at random on spawn, controlling how frequently the rotation snaps to a new angle.
- **Angles:** An array of Z-axis angle offsets (in degrees) added to the effect's base spawn rotation. Each step picks an offset at random from this array (automatically avoiding the current angle if more than one unique angle is configured).

---

### Spin

Rotates the Visual SFX continuously with a smooth quadratic ease-out ramp—letting you give spinning blades, coins, or vortexes a natural wind-up or wind-down before settling into their steady spin speed.

<img width="790" height="776" alt="image" src="https://github.com/user-attachments/assets/cb3dffd1-25fb-4ecc-8bec-6cf0741184ec" />

- **Rotation Speed:** An array of base angular velocities (in degrees per second) picked at random on spawn (positive values spin counter-clockwise, negative values spin clockwise).
- **Start Speed Multiplier:** An array of initial speed multipliers picked at random on spawn, scaling **Rotation Speed** at the start of the ramp (for example, `0` starts from a standstill and winds up, while `2` starts at double speed and winds down).
- **End Speed Multiplier:** An array of target speed multipliers picked at random on spawn, scaling **Rotation Speed** once the ramp finishes (typically `1` for full base speed).
- **Duration:** An array of ramp durations (in seconds) picked at random on spawn, controlling how long it takes to ease from **Start Speed Multiplier** to **End Speed Multiplier**.

---

### Wobble

Oscillates the Visual SFX smoothly side to side around its base spawn rotation using a sine wave with optional damping—pairing well with **Drift** to create falling leaves, swaying feathers, or dangling signs.

<img width="797" height="813" alt="image" src="https://github.com/user-attachments/assets/a2bafbda-b986-4f11-b8f2-bc8f653b187d" />

- **Max Angle:** An array of peak swing angles (in degrees) from the base rotation picked at random on spawn.
- **Frequency:** An array of oscillation speeds (in full back-and-forth cycles per second) picked at random on spawn.
- **Damping:** An array of exponential decay rates picked at random on spawn. Set to `0` for continuous, undamped wobbling, or use higher values so the swing gradually settles back to rest.
- **Direction Sign:** An array of initial swing direction multipliers (`1` or `-1`) picked at random on spawn, determining which side the wobble swings toward first.

---

