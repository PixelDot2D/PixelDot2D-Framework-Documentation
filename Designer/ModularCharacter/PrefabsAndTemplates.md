
# Prefabs & Templates

The Modular Character framework ships with a single universal character prefab: **ModularCharacterTemplate** (located under `PixelDot2D/ModularCharacter/Prefabs/ModularCharacterTemplate`).

Because all character identity, stats, and behaviors are driven by data rather than hardcoded classes, this single prefab can represent a **Player**, **AI enemy**, **NPC**, or **multi-phased boss** simply by swapping out its **Character Blueprint**. You can inspect this prefab directly in the Demo Scene, where every character reuses this exact same component setup.

> [!NOTE]
> `ModularCharacterTemplate` includes additional Inspector visualization and debugging tools tailored for designers. If you want to build a custom character wrapper or extend its behavior in C#, refer to the **Programmer** and **Shared** sections of the documentation after reviewing this setup.

## ModularCharacterTemplate Parameters

Select the `ModularCharacterTemplate` prefab (or a character instance in the Demo Scene) to configure its core references and debugging tools in the Inspector:

<img width="907" height="721" alt="image" src="https://github.com/user-attachments/assets/f07f41d9-f5db-4438-b13a-bd957dbb3ca3" />

### Core Setup
* **Character Blue Print:** The **Character Blueprint** ScriptableObject that defines this character's identity, stats, immunities, and state machine. Swap this asset to transform the prefab into a completely different character.
* **RB:** The `Rigidbody2D` component driving physics movement for the character.
* **SR:** The `SpriteRenderer` component used to display the character's animations and sprites.
* **Collision Collider:** The primary `Collider2D` used by Unity's physics engine for world geometry collision and boundary checks. The framework uses this collider strictly to determine the character's physical bounds—it is never used for `OnTriggerEnter` event logic.
* **Stats:** The local stat array for this character instance. Be sure to click **Validate** after modifying `Enum_Stat.cs`—see [Character Blueprint: Stats & Validation](CharacterBlueprint.md#2-stats--validation) for full setup rules.

### Layer & Physics 2D Setup

All PixelDot2D demo scenes follow a consistent layer naming convention in the Hierarchy so designers can immediately identify an object's assigned layer (for example, `ModularCharacterTemplate - Player Layer`).

* **Assign Respectable Hierarchy Layers:** Set each `ModularCharacterTemplate` instance to its corresponding gameplay layer (e.g., `Player`, `Enemy`, or `NPC`) so blueprint **Filters** and Core sensor queries resolve targets accurately.
* **Configure the Physics 2D Layer Collision Matrix:** Open **Edit > Project Settings > Physics 2D** and uncheck collisions between `Player` and `Enemy` layers in the **Layer Collision Matrix**. Because combat and hit detection are driven by Core physics queries rather than `Rigidbody2D` contact, disabling physical collisions between factions prevents characters from pushing or snagging on one another during combat.


### Debugging & Visualization
> [!IMPORTANT]
> The fields under the **Debugging** header are read-only runtime snapshots for inspection only. Reordering, removing, or swapping entries in these lists during Play Mode has no effect on the active character.

<img width="895" height="910" alt="image" src="https://github.com/user-attachments/assets/b6621806-2de1-4f8f-ab50-356c0172a38b" />


* **Controller:** Reference to the underlying `ModularCharacterController` instance, exposing runtime data such as **Passives** (the list of currently active Passive ScriptableObjects on the character).
* **Debug View Current State:** Displays the state currently being executed by the controller.
* **Debug View Current Active States:** Displays the active working state layer. Passives and temporary state swaps modify this working layer without altering the underlying master blueprint unless explicitly called through the `ModularCharacterController` API.
* **Debug View Master Blueprint:** Displays the baseline states defined by the **Character Blueprint**. These can differ from **Current Active States** during temporary overrides—such as progressive jumps or combo attack chains that swap the top state layer and automatically revert back to the master blueprint when interrupted or finished.
* **Debug Draw States:** When enabled (with Scene Gizmos active), draws the character's current active state name directly in the Scene view.
  * **Font Size:** Controls the text size of the drawn state label.
  * **Offset:** Controls the world-space offset where the state label renders relative to the character.
* **Re Create Debug Physics Cast:** Refreshes scene debug physics casts so designers can tweak and verify sensor shapes in real time.

> [!TIP]
> **Visualizing Custom Sensors & Collision Shapes:** If you need to inspect or adjust custom sensors and collision volumes at edit time or runtime, attach the **PhysicsDrawer** component (`PixelDot2D/Core/Scripts/Physics/PhysicsDrawer.cs`) to any GameObject in your scene to draw both sensors and collision shapes from the Core Physics systems.


## Demo Scene Pipeline Tester

The Demo Scene includes a runtime testing GameObject named **Pipeline Tester - Any Layer - Press H For Commands**. You can select this object in the Hierarchy to populate its test arrays (such as passives, states, or blueprints) and press the corresponding hotkeys during Play Mode to test character behaviors in real time:

| Key | Method | Description |
| :--- | :--- | :--- |
| **0** | `AddPassives` | Applies the configured passives to the character. |
| **1** | `DisplayPassives` | Logs active passives matching the **Passives To Add** array (the character must currently have them active to display). |
| **2** | `RemovePassives` | Removes the specified passives from the character. |
| **3** | `RemovePassivesByFlags` | Strips active passives matching the configured Aura, School, or Mechanic flags. |
| **4** | `AddImmunities` | Grants the configured passive or stat immunities to the character. |
| **5** | `RemoveImmunities` | Removes the specified immunities from the character. |
| **6** | `ResetImmunities` | Resets the character's immunities back to its baseline blueprint configuration. |
| **7** | `InjectStates` | Dynamically injects states into the character's active state layer. |
| **8** | `RemoveStates` | Removes the specified states from the character. |
| **9** | `RemoveStatesByID` | Removes states matching the specified state IDs. |
| **F1** | `ChangeBluePrint` | Swaps the character's active **Character Blueprint** at runtime. |
| **F2** | `ReInitPlayerBluePrint` | Re-initializes the character using its baseline blueprint. |
| **F3** | `DamagePlayer` | Applies test damage to the player character. |
| **F4** | `DamageOther` | Applies test damage to the target/other character. |
| **F5** | `ModifyStat` | Applies a direct stat modification to the character. |
| **H** | `HelperDisplayMethodsAndKeyBindsForUser` | Prints the full list of available test methods and keybinds to the Unity Console. |

