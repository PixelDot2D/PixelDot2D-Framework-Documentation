# Visual SFX - Position Actions

**Position Actions** control how a Visual SFX moves in world space during its active phase—such as shaking in place, drifting, oscillating, or wandering. Because the active channels run concurrently, the Position Action is the only channel that modifies the effect's position during the active duration (the **Exit** channel takes over once the active phase finishes and may also move the object).

> [!NOTE]
> **Curated Array Randomization:** Like the Visual SFX Blueprint itself, most parameters on Position Actions are arrays rather than single values. At runtime, one element is picked at random from each array—giving you consistent behavior at `size = 1`, curated discrete choices at `size > 1` (never rolling unwanted in-between numbers), and zero-math probability weighting simply by duplicating entries.

## Locating Position Actions

To create a Position Action asset:

1. Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**.
2. Navigate to **Core -> Visual SFX -> Position Actions**.

<img width="1172" height="780" alt="image" src="https://github.com/user-attachments/assets/34a1d205-284c-4bcd-bedb-c15c0258a6f1" />


## Included Position Actions

---

### Default

Leaves the Visual SFX stationary at its spawn position during the active phase. Because it holds no custom parameters, a single **Default** asset can be shared across every blueprint that does not require active movement rather than creating duplicates.

---

### Shake

Shakes the Visual SFX around its spawn position with quadratic decay—starting at full strength and smoothly settling back to its exact origin as the shake duration finishes.

<img width="890" height="781" alt="image" src="https://github.com/user-attachments/assets/874ca0d9-a275-486b-946a-8d9274fec315" />

- **Duration:** An array of shake lifetimes (in seconds) picked at random on spawn. When this duration completes, the effect snaps cleanly back to its starting position even if the parent blueprint's active duration is still running.
- **Angle:** An array of directional spread angles picked at random on spawn. On each shake step, a random offset angle is rolled within `[-Angle, +Angle]` and alternates back and forth across opposite sides of the origin (`0` produces a straight horizontal back-and-forth shake, while wider values scatter the shake across a cone or full circle).
- **Intensity:** An array of maximum displacement distances (in world units) picked at random on spawn, tapering down smoothly over the shake duration.
- **Frequency:** An array of shake step rates (in shakes per second) picked at random on spawn (for example, `30` triggers a new shake offset `30` times per second).

---

### Drift

Moves the Visual SFX continuously along a set angle at a configurable speed, with optional exponential damping so the effect can glide to a gradual stop (such as rising smoke, floating sparks, or knockback debris).

<img width="887" height="963" alt="image" src="https://github.com/user-attachments/assets/7ca8952e-c69a-4d4c-a0e5-7083eaf9b0ce" />

- **Angle:** An array of travel angles (in degrees) picked at random on spawn (`0` moves right, `90` moves up, `180` moves left, `270` moves down).
- **Speed:** An array of initial movement speeds (in world units per second) picked at random on spawn.
- **Damping:** An array of exponential drag rates picked at random on spawn. Set to `0` for constant velocity, or use higher values to smoothly decelerate the effect until it comes to rest.

---

### Oscillate

Moves the Visual SFX smoothly back and forth along a direction using a sine wave, automatically snapping cleanly back to its starting position once the configured number of cycles completes.

<img width="892" height="1052" alt="image" src="https://github.com/user-attachments/assets/d57bf761-1632-4812-99c3-a5b8f61e6a62" />

- **Direction:** An array of `Vector2` travel axes picked at random on spawn (for example, `(0, 1)` for vertical bobbing or `(1, 0)` for horizontal swaying).
- **Distance:** An array of maximum travel distances (in world units) from the starting position in each direction, picked at random on spawn.
- **Frequency:** An array of oscillation speeds (in full cycles per second) picked at random on spawn (for example, `2` completes two full back-and-forth cycles per second).
- **Loop Count:** An array of total back-and-forth cycles to perform before stopping and returning to the starting position, picked at random on spawn. Set to a very high number (such as `9999`) for continuous looping throughout the effect's lifetime.

---

### Wander

Smoothly steers the Visual SFX between randomly chosen waypoints inside a circular area around its spawn origin—ideal for ambient firefly, fairy, wisp, or floating spore effects. Pairing **Wander** with a scale action like **Expand** or **Pop** makes particles appear to materialize out of thin air as they begin drifting.

<img width="888" height="1097" alt="image" src="https://github.com/user-attachments/assets/bf1b8627-83b7-444e-b34f-176eeea8e817" />

- **Draw Debug:** *(Editor Only)* Draws a Gizmo circle showing the active wander radius and a line pointing toward the current target waypoint in the Scene view so you can visually tune movement paths. Automatically stripped from builds.
- **Radius:** An array of maximum wander distances (in world units) from the spawn position picked at random on spawn.
- **Steer Strength:** An array of steering acceleration forces picked at random on spawn, controlling how sharply the effect turns toward each new waypoint.
- **Damping:** An array of velocity drag rates picked at random on spawn, smoothing out momentum and preventing erratic overshooting.
- **Arrive Threshold:** An array of arrival distances (in world units) picked at random on spawn. Once the effect comes within this distance of its current waypoint, it immediately picks a new target.
- **Retarget Interval:** An array of maximum wait durations (in seconds) picked at random on spawn before choosing a new waypoint—even if the effect has not reached its current target yet.
- **Max Speed:** An array of top movement speeds (in world units per second) picked at random on spawn.

---

### Bounce

Launches the Visual SFX upward into a crisp vertical arc using Torricelli's kinematic equation, accelerates it downward with configurable fall gravity, and settles it with damped ground bounces at its starting height. Chaining a **Shake** blueprint into an **Instant** exit that spawns a **Bounce** blueprint creates a seamless "wind-up and pop" sequence—making an icon, loot drop, or status marker rattle in place, snap instantaneously into a lively hop, and fade out as it settles.

<img width="792" height="993" alt="image" src="https://github.com/user-attachments/assets/04d199f8-9349-4bc6-b368-8d85a0edf3fb" />

- **Gravity:** An array of downward acceleration rates (in world units per second squared) picked at random on spawn. Higher values pull the effect down faster and tighten the overall arc duration.
- **Loop Delay:** An array of pause durations (in seconds) picked at random on spawn, waiting at the starting position after a full bounce sequence finishes before launching the next loop.
- **Apex Height:** An array of peak vertical heights (in world units) picked at random on spawn. The runtime automatically calculates the exact initial launch velocity needed to reach this height.
- **Bounciness:** An array of restitution multipliers (typically between `0` and `1`) picked at random on spawn, scaling how much vertical velocity is retained on each subsequent bounce (for example, `0.5` rebounds at half the impact speed).
- **Fall Gravity Multiplier:** An array of gravity multipliers applied while the effect is descending (`verticalVelocity < 0`), picked at random on spawn. Values greater than `1` create snappy, weighty drops after reaching the apex.
- **Loop Count:** An array of total launch-and-settle sequences to perform before coming to rest at the starting position, picked at random on spawn. Values `<= 0` automatically default to `1` loop.
- **Max Bounces:** An array of rebound counts allowed after the initial landing per loop, picked at random on spawn (set to `0` for a single hop with no secondary bounces).

---



