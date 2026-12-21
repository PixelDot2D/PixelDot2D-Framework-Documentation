# Visual SFX - Scale Actions

**Scale Actions** control how a Visual SFX changes size during its active phase—such as expanding into view, popping with overshoot, pulsing like a heartbeat, squishing, or stretching along individual axes. Because the active channels run concurrently, the Scale Action is the only channel that modifies the effect's scale during the active duration (the **Exit** channel takes over once the active phase finishes and may also scale the object).

> [!NOTE]
> **Curated Array Randomization:** Like the Visual SFX Blueprint itself, most parameters on Scale Actions are arrays rather than single values. At runtime, one element is picked at random from each array—giving you consistent behavior at `size = 1`, curated discrete choices at `size > 1` (never rolling unwanted in-between numbers), and zero-math probability weighting simply by duplicating entries.

## Locating Scale Actions

To create a Scale Action asset:

1. Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**.
2. Navigate to **Core -> Visual SFX -> Scale Actions**.

<img width="1022" height="785" alt="image" src="https://github.com/user-attachments/assets/4638f4e0-1650-41d5-beed-d84f69135d9e" />

---

## Included Scale Actions

### Default

Leaves the Visual SFX at its initial **Start Scale** throughout the active phase. Because it holds no custom parameters, a single **Default** asset can be shared across every blueprint that does not require active scaling rather than creating duplicates.

---

### Expand

Smoothly interpolates the Visual SFX from a scaled starting size to its target **Start Scale** (`1.0x`) using a cubic ease-out curve. Setting the starting multiplier below `1.0` (such as `0.0`) makes the effect grow out of nothing, while setting it above `1.0` (such as `1.5`) makes it slam down from oversized to normal.

<img width="772" height="518" alt="image" src="https://github.com/user-attachments/assets/23881ef9-495d-4a5f-a674-92e9185d2e80" />

- **Start Multiplier:** An array of initial scale multipliers picked at random on spawn (`0.0` starts completely invisible and grows to full size; `1.5` starts at 150% size and settles down to 100%).
- **Duration:** An array of transition durations (in seconds) picked at random on spawn, controlling how quickly the effect settles into its normal scale.

---

### Pop

Quickly overshoots past the Visual SFX's normal scale and snaps back—creating a snappy, elastic pop ideal for loot pickups and UI-style callouts.

<img width="776" height="767" alt="image" src="https://github.com/user-attachments/assets/aefa2713-9d60-44c1-95c6-75c742f2a2d2" />

- **Loop Count:** Total number of pop cycles to perform before settling at normal scale. Set to a very high number (such as `9999`) for continuous looping throughout the effect's lifetime.
- **Duration:** An array of single-pop cycle durations (in seconds) picked at random on spawn.
- **Target Overshoot:** An array of peak scale overshoot amounts picked at random on spawn (`0.4` expands to 40% larger than normal before snapping back; `1.0` expands to 100% larger / double size).

---

### Pulse

Smoothly expands and contracts the Visual SFX in a rhythmic sine wave like a beating heart or glowing aura, automatically returning to normal scale once all cycles complete.

<img width="777" height="605" alt="image" src="https://github.com/user-attachments/assets/b269f4a8-9ec7-45c7-a658-4ec6afe5ce7f" />

- **Pulse Amount:** An array of peak scale expansion offsets picked at random on spawn (`0.2` pulses up to 120% of normal scale and back down to 100%).
- **Frequency:** An array of pulse speeds (in full expand-and-contract cycles per second) picked at random on spawn.
- **Loop Count:** Total number of pulse cycles to perform before stopping at normal scale. Set to a very high number (such as `9999`) for continuous looping throughout the effect's lifetime.

---

### Squish

Applies classic squash-and-stretch deformation by widening the X axis while compressing the Y axis (and vice versa) in a wave, giving impacts, slimes, and landing puffs a soft, tactile bounce.

<img width="778" height="765" alt="image" src="https://github.com/user-attachments/assets/c34a86c6-0222-43c2-a6e1-48ae5d628eec" />

- **Loop Count:** Total number of squish cycles to perform before settling back to normal scale. Set to a very high number (such as `9999`) for continuous looping throughout the effect's lifetime.
- **Duration:** An array of single-cycle durations (in seconds) picked at random on spawn.
- **Squish Amount:** An array of deformation intensities picked at random on spawn (`0.3` widens X by 30% while compressing Y by 30%).
- **Wobble Factor:** An array of wave oscillation counts per cycle picked at random on spawn (`1` produces a single slow squash in one direction, `2` produces a full back-and-forth squash-and-rebound bounce, and higher values create faster, more jelly-like jiggling within each cycle).

---

### Stretch

Smoothly stretches or compresses the Visual SFX independently along the X and Y axes toward a target multiplier using a quadratic ease-out curve—great for speed lines, dash trails, and directional impact smears.

<img width="776" height="633" alt="image" src="https://github.com/user-attachments/assets/7e531eca-2b6f-42b3-a203-4c649a3f0436" />

- **Duration:** An array of stretch durations (in seconds) picked at random on spawn. Setting a value `<= 0` applies the target stretch instantaneously on spawn.
- **Target Multiplier:** An array of `Vector2` target scale multipliers picked at random on spawn (for example, `(2.0, 0.5)` stretches the sprite to twice its width and half its height).

---

