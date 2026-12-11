# Extensions

PixelDot2D provides a comprehensive suite of extension methods tailored specifically for 2D workflows and zero-allocation performance. They turn common Unity pain points—such as bitmask manipulation, gimbal-safe 2D rotations, physics-to-render interpolation, and garbage-free integer parsing from strings—into fast, single-line method calls.

Rather than listing every helper signature in the suite, this page focuses on **how to discover them** and highlights **critical usage rules and edge cases** for extensions that require specific setup patterns.

> [!TIP]
> All extension methods include detailed XML summaries, parameter notes, and inline `<example>` blocks. Add `using PixelDot2D.Core.Extensions;` to surface them directly in IDE IntelliSense on standard Unity and C# types, or inspect the `PixelDot2D -> Core -> Scripts -> Extensions` folder to browse all available extensions.


## Key Edge Cases & Usage Rules

### Bitwise & Enum Conversions

---
```csharp
public static bool HasFlagMatch(this int receiver, int incoming);
```
> Evaluates an explicit bitmask comparison between a filter mask (`receiver`) and an incoming event mask (`incoming`), resolving Unity Inspector `[Flags]` edge cases (`None = 0` on `receiver` acts as a wildcard `true`; `None = 0` on `incoming` returns `false`; `Everything = -1` on either side returns `true`).
> * **Constraint:** Both parameters must be explicitly cast to `int` primitives from the **same** underlying bit-shifted `[Flags]` enum type, or bitwise evaluation behavior is undefined.
---
```csharp
public static int GetEditorLayerBitShifted(this int i, params Enum_EditorLayers[] layer);
```
> Builds a combined Unity layer bitmask from one or more `Enum_EditorLayers` entries.
>
> > [!IMPORTANT]
> > You must manually keep `Enum_EditorLayers.cs` synchronized with the layer indices configured in your Unity **Tags and Layers** settings.
---
```csharp
public static T ToEnum<T>(this int i) where T : struct, Enum;
```
> Zero-allocation integer-to-enum conversion using `Unsafe.As<int, T>` on a local stack copy to bypass `(T)(object)i` boxing overhead and prevent 64-bit IL2CPP register alignment issues.
>
> > [!WARNING]
> > **Strict Type & Bounds Rules:**
> > * Target enum `T` **must** use `int` as its underlying type (default or `: int`). Using `byte`, `short`, or `long` enums causes memory corruption.
> > * This method does **not** call `Enum.IsDefined`. Upstream code must guarantee the integer falls within valid enum bounds.
---
```csharp
public static string ToValidFlagsString<T>(this T flagMask, string multiSeparator = ", ", string twoItemSeparator = " or ", string multiItemFinalSeparator = ", or ") where T : struct, Enum;
```
> Formats a `[Flags]` enum mask into a human-readable list (e.g., `"Fire, Ice, or Air"`) using a static generic cache and raw pointer reinterpretation to avoid reflection and per-call allocations (aside from the final `StringBuilder.ToString()` output).
>
> > [!CAUTION]
> > **Thread Safety & Underlying Type Constraints:**
> > * **Main Thread Only (NOT Thread-Safe):** Uses a shared static internal `StringBuilder` buffer. Never invoke this from worker threads, ECS/DOTS jobs, or background `async` tasks.
> > * **Strict `int` Backing:** Enum `T` **must** use `int` as its underlying type (default or `: int`). Using `byte`, `short`, or `long` enums causes memory corruption.
---

```csharp
public static string AsString<T>(this T enumVal, bool replaceUnderScrollWithSpace = true) where T : struct, Enum;
```
> Zero-allocation alternative to `.ToString()` that caches enum string names in a static generic lookup on first call per enum type and resolves subsequent queries via `Unsafe.As<TFrom, TTo>`. When `replaceUnderScrollWithSpace` is `true`, underscores are converted to spaces in title case (e.g., `Move_Speed` -> `"Move Speed"`).
>
> > [!WARNING]
> > **Strict Type & Uniqueness Rules:**
> > * Enum `T` **must** use `int` as its underlying type (default or `: int`).
> > * Enum `T` **must not** contain duplicate integer values (such as alias members or overlapping `[Flags]`), or cache initialization will throw a duplicate key error.
---
```csharp
public static T GetRandom<T>(this T enumVal) where T : struct, Enum;
```
> Selects a random member from enum `T` with zero allocations by reading cached bounds from `EnumLengthCache<T>` and reinterpreting the integer index via `Unsafe.As<TFrom, TTo>`.
> * **Sequential Constraint:** Requires a contiguous, zero-indexed enum layout (`0, 1, 2, 3...`) with no skipped integers or custom offsets.
---







### Transform & 2D Interpolation

---
```csharp
public static void RotateInterpolated(this Transform t, float previousAngle, float currentAngle);
public static void InterpolateTo(this Transform t, Vector2 previousPosition, Vector2 currentPosition);
```
> Smoothly interpolates Z-axis rotation or 2D position inside `Update()` across the physics time-slice (`Time.time - Time.fixedTime`) to eliminate visual stuttering on high-refresh-rate monitors.
> * **Snapshot Pattern:** Track `previous` and `current` state snapshots in `FixedUpdate()`—copy `current` into `previous` **before** running movement/rotation math, then capture the updated value into `current` **afterward**.
> * **Unparented Requirement:** For `RotateInterpolated`, the visual `Transform` **must be unparented** (`transform.SetParent(null)`), or it will inherit the raw, stepped physics rotation of its parent.
---
```csharp
public static float GetLocalRotation2D(this Transform t);
```
> Extracts a normalized `0`–`360` degree local Z-axis angle directly from the `Quaternion`, bypassing `Transform.localEulerAngles` to avoid 3D gimbal lock and multi-axis flipping.
> * **Constraint:** Assumes a pure 2D rotation; if the X or Y axes are rotated, this 2D simplification produces invalid results.
---
```csharp
public static void LookAt2D(this Transform self, Vector3 target);
```
> Orients `Transform.right` (the red local X-axis arrow) toward `target` while keeping the Z-axis stable—ideal for 2D projectiles or aiming limbs toward a cursor.
> * **Editor Alignment Tip:** If the orientation appears offset in the Scene View, verify that your Unity Scene View handle toggles are set to **Pivot** and **Local** (rather than **Center** and **Global**).
---






### Camera & Collider2D Spatial Queries

---
```csharp
public static bool IsWithSceneView2D(this Camera c, SpriteRenderer sprite);
```
> Checks whether a `SpriteRenderer` falls within the camera's viewport bounds.
> * **Constraints:** Requires an **Orthographic** camera (`c.orthographic == true`); returns `false` otherwise. Evaluates the renderer's world-space **AABB** (Axis-Aligned Bounding Box) rather than a rotated OBB, avoiding Unity's internal bounds inflation on `Tiled` sprite modes.
---
```csharp
public static Vector2 GetClosestSnappingPointForOther(this Collider2D c, Collider2D other); // (2 Overloads)
public static Vector2 GetClosestSnappingPointForOther(this Collider2D c, Collider2D other, Enum_ColliderSnappingStyle snappingStyle, int xDirection, int yDirection);
```
> Computes a world-space anchor position that aligns `other`'s outer extents flush against `c`'s surface—useful for wall-cling snapping, range validation, or directional blind-spot teleports.
> * **2-Parameter Overload (Side-Scroller Horizontal):** Snaps horizontally against `c`'s left/right edges while preserving `other`'s current Y height.
> * **5-Parameter Overload (4-Directional Intent):** Evaluates `other`'s entry side alongside `(xDirection, yDirection)` intent vectors and `Enum_ColliderSnappingStyle` to snap across Top, Bottom, Left, or Right faces.
> * **Shape Constraint:** Relies on axis-aligned rectangular extents. Use `BoxCollider2D` or `CapsuleCollider2D`—irregular shapes (`CircleCollider2D`, `PolygonCollider2D`) will yield inaccurate offsets.
---



> [!CAUTION]
> **Framework Enum Indexing Rules:** Across PixelDot2D, non-flag enums used for indexing, caching, and extension utilities (such as `GetRandom<T>` and `AsString<T>`) must follow a strict sequential, zero-indexed layout (`0 -> 1 -> 2 -> ...`) with **no skipped integer gaps** and **no duplicate values**. Breaking sequential ordering or defining duplicate enum values will cause index misalignment or cache initialization failures.



---



## Minimal Usage Example

All framework extension methods live under the `PixelDot2D.Core.Extensions` namespace. Import the namespace at the top of your script to call them directly on standard Unity components and C# primitives:

```csharp
using PixelDot2D.Core.Extensions;
using UnityEngine;

public class DocumentationExample : MonoBehaviour
{
    #region Fields
    [SerializeField] private float _rotationSpeed = 25.0f;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void FixedUpdate()
    {
        transform.Rotate2D(_rotationSpeed, Time.fixedDeltaTime);
    }
    #endregion
}
```

