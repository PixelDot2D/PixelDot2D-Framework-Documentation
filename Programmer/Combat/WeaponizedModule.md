# WeaponizedModule

`WeaponizedModule` is the lowest-level runtime orchestrator in the **PixelDot2D Combat** sub-library. It drives the underlying execution pipeline for a single weapon instance—coordinating gates, aiming, virtual transforms, and execution payloads directly.

Unlike `WeaponManager` (which abstracts multi-weapon stacking and lifecycle boilerplate), `WeaponizedModule` shifts wiring and lifecycle management onto your custom code in exchange for granular, per-part runtime control.

## Primary Use Cases

* **Runtime Part Swapping:** Initialize a baseline weapon from a designer-authored blueprint, then dynamically swap individual modules (e.g., changing the aiming logic, gate condition, or execution payload) on the fly via `UpdateWeapon(...)`.
* **Procedural & Randomized Weapons:** Feed a generic baseline weapon template into the module at runtime and override specific parts programmatically to construct randomized or modularly generated weapons.
* **Custom Combat Pipelines:** Embed low-level weapon execution directly inside bespoke controllers, turrets, or custom state machines without adopting `WeaponManager`.

## Baseline Initialization Requirement

A weapon **must have an established baseline** before individual parts can be modified at runtime:

1. **Initialize Baseline:** Supply a valid weapon blueprint (created via the Designer workflow or a generic base template) to establish the module's active configuration.
2. **Tweak Parts:** Once initialized, call `UpdateWeapon(...)` to hot-swap or reconfigure specific modular components without rebuilding the entire weapon from scratch.

> [!IMPORTANT]
> Because `WeaponizedModule` operates at the lowest level of the combat stack, you are responsible for wiring its owner context, update ticks, and cleanup lifecycle manually. If you need multi-weapon stacking or plug-and-play management out of the box, use `WeaponManager` instead.

## Core Public API

