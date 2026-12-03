# Interact State

The **Interact State** is a general-purpose handoff state designed to delegate control to world objects rather than requiring separate states for mechanics like climbing, pushing, or pulling. Its internal logic is intentionally thin—it uses Core's Custom Collision to detect valid world objects and hands off its update loop directly to the detected interactable. Even fully scripted character blueprints provided by the framework use this state to allow inversion of control with the environment.

*(For details on building custom interactable objects and defining entry rejection rules, see the Programmer documentation.)*

## Creating an Interact State

1. Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**.
2. Navigate to **ModularCharacter -> Player States -> Interact States** and click the **Interact State** create button.

<img width="1102" height="946" alt="image" src="https://github.com/user-attachments/assets/b60126ef-3395-416e-a94e-9ad8630d8a68" />

> [!NOTE]
> Although located under **Player States** in the Creation Hub (due to inheriting centralized input handling from the Player state base class), there is no functional restriction preventing AI characters from using this state.

Once created, you can also create the framework's two built-in interactables under **ModularCharacter -> Interactables** in the Creation Hub:

<img width="1102" height="947" alt="image" src="https://github.com/user-attachments/assets/8bdfc7d6-b764-43d5-a8ec-4994098a5191" />

---

### Interact State

The state asset assigned to a **Modular Character Blueprint** to detect and prioritize nearby interactables based on player intent.

<img width="922" height="972" alt="image" src="https://github.com/user-attachments/assets/82f67525-bb8a-4ebc-aa68-90d8e9e809b6" />

- **State Name:** Identifier returned when calling the controller's `GetStateName` method.
- **From Animations:** Dictionary mapping a previous state to a specific entry animation. Can be left empty if the target world object drives animations directly (as used by the built-in framework interactables).
- **Fallback Animation:** Default animation played if **From Animations** is empty or finds no matching entry. Can be left empty if the world object controls animations.
- **State Category:** Must be set to **Interact** for concrete setups. For scripted setups, **Interact** is recommended, though any category is permitted.
- **States to Read Input For:** Optional priority-ordered input bindings that can interrupt or override the interaction (such as jumping off a ladder or wall). Internally, this works identically to the [Input Action](ScriptedExitActions.md#input-action) exit action and can be left empty if not needed.
- **Collision Shape:** A Core Collision Shape asset (all shape types supported) used to detect nearby `IInteractableState` world objects. Because individual interactables run their own internal entry checks (such as distance limits or directional input requirements) and safely reject entry if out of range, this shape can cover a generous area around the character (for example, roughly double the character's width).
  - **Valid Layers:** Must include the layer your interactables use (default is **Interactable (11)**).
  - **Collision Check Type:** Leave set to **Per Game Object**.
  - **Obstacles:** Can be left at default.
- **Auto Interact States:** Array of State Categories during which the sensor automatically polls for interactables every frame without requiring a manual interact button press. For example, adding **Descend** allows a falling character to automatically detect and grab onto climbable walls.
- **Allowed Interactable States:** Filters which interactable sub-types this state permits (such as **Wall Climb** or **Pushing Objects**). If only **Pushing Objects** is selected, the character will ignore nearby climbable walls even if detected by the Collision.

---

## Included Interactables

The framework provides two built-in interactable configurations: **Climbable Wall** and **Push Object**. Both are driven by ScriptableObject data assets assigned to world objects, allowing per-object customization (such as a heavy block requiring higher Strength to push, a sticky wall with zero slide gravity, or a slippery wall that pulls the character downward when idle). If you want all walls or pushable objects to behave identically, assign the same ScriptableObject asset across all of them.

---

### Climbable Wall

Configures surfaces that characters can grab, climb, wall-kick off, and mantle over.

To inspect a pre-configured example, open the demo scene at **PixelDot2D -> ModularCharacter -> Demos -> ModularCharacter Demo** and locate **Level Layout -> Layer - Interactable -> Climbables** in the Hierarchy. Each climbable object uses the `Behaviour_IInteractableState_ClimbableWall` component with its ScriptableObject data, collider, and anchor points pre-assigned. You can prefab this setup and swap out the ScriptableObject asset for different wall surfaces.

<img width="1541" height="337" alt="image" src="https://github.com/user-attachments/assets/71bc73c5-dfe4-4958-b137-92491d7ac5cd" />


Internally, the Climbable Wall operates as a three-part mini state machine divided into **Climb Data**, **Wall Kick Data**, and **Wall Ledge Climb Data**:

#### Climb Data

Controls movement, gravity, and boundary checks while gripping, idling, or climbing up and down a wall.

<img width="1547" height="700" alt="image" src="https://github.com/user-attachments/assets/d7ffd0d6-301c-4eed-aceb-85c737a0fbc4" />

- **Idle Animation:** The `SO_Animation` played while stationary on the wall.
- **Climb Up Animation:** The `SO_Animation` played while climbing upward.
- **Climb Down Animation:** The `SO_Animation` played while climbing downward.
- **Gravity:** Downward gravity multiplier applied only while idling on the wall (default `1`). Set to `0` for sticky walls with no downward slide, or increase for slippery walls.
- **Move Speed Up Multiplier:** Multiplier applied to the character's base movement speed when climbing upward (e.g., `0.5` for slower/heavier climbing, `1` for normal speed, `1.5` for faster climbing).
- **Move Speed Down Multiplier:** Multiplier applied to the character's base movement speed when climbing downward.
- **Ground Check:** Core Sensor used to detect ground contact. Existing ground check Sensor assets can be reused directly across states.
- **Upper Wall Check:** Core Sensor checking whether the upper body is still contacting the wall (can be a wide box covering both left and right sides of the character). When this sensor loses wall contact, upward climbing stops.
- **Middle Wall Check:** Core Sensor checking mid-body wall contact.
- **Lower Wall Check:** Core Sensor checking lower-body wall contact. When both the middle and lower sensors lose wall contact, the character lets go and falls.
- **Left Wall Ledge Climb Clearance:** Core Sensor checking open space above a left-facing ledge. When clear (no collision), the wall transitions into **Wall Ledge Climb**.
- **Right Wall Ledge Climb Clearance:** Core Sensor checking open space above a right-facing ledge. When clear (no collision), the wall transitions into **Wall Ledge Climb**.

#### Wall Kick Data

Controls the wall-jump impulse when pressing the jump input while climbing. Visually, the character appears to break away from the wall, though the world object continues managing the jump state until control returns to the character controller.

<img width="1535" height="540" alt="image" src="https://github.com/user-attachments/assets/9910f348-b47a-48be-bd03-273d3353bd27" />

- **Wall Kick Jump Animation:** The `SO_Animation` played during the wall kick.
- **Stat to Drain On Wall Kick:** Character stat modified upon executing a wall kick.
- **Amount to Drain:** Direct stat adjustment applied on wall kick (negative values drain, positive values add, `0` applies no change). This bypasses the controller's stat modifier pipeline and modifies the stat directly.
- **Apex Hang Time Into Wall:** Duration (in seconds) spent suspended at the jump apex when holding directional input toward the wall.
- **Apex Hang Time Away From Wall:** Duration (in seconds) spent suspended at the jump apex when holding directional input away from the wall.
- **Duration Into Wall:** Total jump duration when pressing directional input toward the wall.
- **Duration Away From Wall:** Total jump duration when pressing directional input away from the wall.
- **Input Into Wall Velocity:** Launch velocity applied when kicking while holding input toward the wall.
- **Input Away From Wall Velocity:** Launch velocity applied when kicking while holding input away from the wall.
- **Stop X Velocity On Into Wall During Apex Hang Time:** When enabled (`true`), zeroes horizontal X velocity during the apex hang window when kicking toward the wall.
- **Stop X Velocity On Away From Wall During Apex Hang Time:** When enabled (`true`), zeroes horizontal X velocity during the apex hang window when kicking away from the wall.
- **Ceiling Check:** Core Sensor that cancels upward jump velocity if a ceiling is contacted.
- **Left Obstacle Check:** Core Sensor that stops horizontal jump movement if a left-side obstacle is hit.
- **Right Obstacle Check:** Core Sensor that stops horizontal jump movement if a right-side obstacle is hit.

#### Wall Ledge Climb Data

Automatically executes a ledge mantle when the left or right **Wall Ledge Climb Clearance** sensor detects open space at the top of a wall.

<img width="1547" height="207" alt="image" src="https://github.com/user-attachments/assets/563c1ed3-9e6f-41ef-8a9d-30ac33aa3f27" />

- **Wall Ledge Climb Animation:** Single-shot (non-looping) `SO_Animation` played during the ledge pull-up.
- **Frame Delay After Reposition:** Safety buffer in `FixedUpdate` frames after repositioning before returning state control to the Modular Character Controller, preventing visual jitter on the final frame transition.
- **Ignore Damage:** When enabled (`true`), grants damage immunity while mantling up the ledge.
- **Positional Offset When Setting Player Position:** Relative landing offset applied upon entering the ledge climb. Rather than lerping or using physics movement, the character instantly teleports to the final landing position while the animation's sprite frames are offset from the pivot to visualize the pull-up motion—avoiding collider snagging and ensuring consistent alignment across every ledge.

---

### Push Object

Configures objects that characters can grab, push, and pull across the scene—such as blocks, crates, or boulders.

To inspect a pre-configured example, open the demo scene at **PixelDot2D -> ModularCharacter -> Demos -> ModularCharacter Demo** and locate **Level Layout -> Layer - Interactable -> Pushables** in the Hierarchy. Each pushable object uses the `Behaviour_IInteractableState_PushableObject` component with its ScriptableObject data, collider, and RigidBody2D. You can prefab this setup and swap out the ScriptableObject asset for different object weights and behaviors.

<img width="1236" height="711" alt="image" src="https://github.com/user-attachments/assets/ca1c7342-1545-4583-b651-205a614675a1" />

- **Movement Multiplier:** Multiplier applied to the character's base movement speed while pushing or pulling (e.g., `0.5` for slower/heavier objects, `1.0` for normal speed, `1.5` for lighter/faster objects).
- **Idle Animation:** The `SO_Animation` played while gripping the object without moving.
- **Push Animation:** The `SO_Animation` played while pushing the object forward.
- **Pull Animation:** The `SO_Animation` played while pulling the object backward.
- **Detect Trigger Colliders:** When enabled (`true`), overlap checks also detect trigger colliders to block movement; when `false`, trigger colliders are ignored.
- **Collision Cache Size:** Maximum number of collider hits evaluated during overlap checks when verifying clear space ahead (default `2` so if the check detects the object's own collider first, it can still evaluate the next hit in the buffer).
- **Collision Layers:** Physics layers that block movement when detected, preventing the pushable object from clipping through walls or sandwiching the character against obstacles.

---


