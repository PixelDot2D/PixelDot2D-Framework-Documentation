# WeaponManager

`WeaponManager` is the high-level orchestration wrapper built on top of `WeaponizedModule`. While `WeaponizedModule` exposes granular, per-part control over a single weapon, `WeaponManager` is designed for **plug-and-play ergonomics and macro-level loadout management**.

It consolidates multiple active weapons, overlapping weapon stacks, and unified lifecycle ticks into a single entry point. During initialization, you simply supply an `IWeaponizable` owner and a standard Unity `Transform` firepoint—`WeaponManager` internally manages the `IVirtualTransform` adapter and underlying module lifecycles for you, eliminating boilerplate setup.

## Primary Use Cases

* **Multi-Weapon Loadouts & Stacking:** Equip, manage, and fire multiple weapons simultaneously (such as a primary gun paired with an automated shoulder turret or passive aura weapon).
* **Streamlined Entity Integration:** Rapidly wire combat into players, enemies, or bosses by passing a `Transform` firepoint rather than manually implementing and managing `IVirtualTransform` bindings.
* **Full-Blueprint Swapping:** Equip or replace complete weapon blueprints at runtime without managing individual module states.

## Choosing Between `WeaponManager` and `WeaponizedModule`

`WeaponManager` intentionally encapsulates its internal `WeaponizedModule` instances to optimize for whole-weapon loadout management and deliberately omits APIs for hot-swapping individual parts inside an active weapon.

| Use Case | Recommended Entry Point |
| :--- | :--- |
| Standard loadouts, multi-weapon stacking, swapping whole blueprints | **`WeaponManager`** |
| Rogue-lite part upgrades, procedural weapons, or hot-swapping single cogs (e.g., swapping bullets for a laser mid-run) | **`WeaponizedModule`** *(see [WeaponizedModule](WeaponizedModule.md))* |

## Core Public API

This section covers the primary top-level public API for `WeaponManager`. For the complete method surface and detailed architectural notes, inspect `WeaponManager.cs` and its inline XML documentation directly.

