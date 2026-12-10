# Mandatory Upkeep & Assembly Sync

Because the PixelDot2D framework avoids reflection in favor of runtime performance and deterministic execution, cross-assembly data translation relies on explicit, compile-time contracts rather than runtime guesswork or silent fallbacks. When extending shared enums or damage payloads across sub-libraries, developers must maintain strict parity in a few key files.

---

## Mirrored Enums (`Enum_SchoolFlags` & `Enum_EntityType`)

To preserve assembly isolation without circular dependencies, `PixelDot2D.Combat` and `PixelDot2D.ModularCharacter` each maintain their own definitions of `Enum_SchoolFlags` and `Enum_EntityType`. Because `PixelDot2D.Shared` translates values between the two via direct integer casting, **both enums must remain a strict 1:1 mirror across both assemblies**.

* **Exact Bit-Shift Parity:** Every entry added, removed, or reordered in one assembly must match the exact name and bit-shift value in the other. For example, if `Fire = 1 << 5` in `PixelDot2D.Combat.Enums`, it must also be `Fire = 1 << 5` in `PixelDot2D.ModularCharacter.Enums`. The same rule applies when adding new creature or object categories to `Enum_EntityType`.
* **Silent Misalignment Risk:** Mismatched bit positions will not trigger compiler errors; instead, elemental flags, damage types, or entity classifications will silently resolve to the wrong values at runtime.

```csharp
// Must remain 1:1 identical in both PixelDot2D.Combat.Enums and PixelDot2D.ModularCharacter.Enums
[System.Flags]
public enum Enum_SchoolFlags : int
{
    None      = 0,
    Fire      = 1 << 0,
    Ice       = 1 << 1,
    Water     = 1 << 2,
    Air       = 1 << 3,
    Lightning = 1 << 4,
    Shadow    = 1 << 5,
    Poison    = 1 << 6,
}

[System.Flags]
public enum Enum_EntityType : int
{
    None             = 0,
    Human            = 1 << 0,
    Elf              = 1 << 1,
    Dwarf            = 1 << 2,
    Orc              = 1 << 3,
    Beast            = 1 << 4,
    Undead           = 1 << 5,
    Inanimate_Object = 1 << 6,
}
```

---

## Bridged Payloads (`DamageData` & `DamageReport`)

Both `PixelDot2D.Combat` and `PixelDot2D.ModularCharacter` define their own `DamageData` and `DamageReport` structs. While their built-in interface references differ by domain, **any custom payload field you add to one side must be mirrored on the other and manually mapped inside `DamageBridgeExtensions.cs`** (located in `PixelDot2D.Shared`).

- **Custom Field Parity & When to Bridge:** Reserve payload changes strictly for data that must cross between assemblies (such as a weapon's scaling type defined on a `Combat` ScriptableObject that `ModularCharacter` needs during stat evaluation). General character-driven mechanics—such as critical strike chance, evasion/miss rolls, or damage mitigation—do not belong in the bridge payloads, as passives can inject that logic directly into `ModularCharacterController` without modifying framework source files. Whenever you do add a cross-boundary field to one side's `DamageData` or `DamageReport`, you must mirror it on the other side and map it in both directions inside `DamageBridgeExtensions.cs` so it is not dropped across the boundary.

* **Domain-Specific References & Lossless Round-Trips:** The two structs are intentionally not 1:1 in their built-in target references—`Combat` tracks `IDamageable`, whereas `ModularCharacter` tracks `IModularCharacter` (while `Enum_EntityType` transfers across via `IDamageable_GetEntityType()`). When hitting non-character world objects (such as breakable props or doors), casting `IDamageable` to `IModularCharacter` evaluates to `null`. To prevent losing that target during damage resolution, `ToCombatDamageData` accepts the `original` `Combat.DamageData` struct and restores `original.m_IDamageable` on the return trip:




```csharp
public Combat.DamageData IWeaponizable_GetDamage(Combat.DamageData damageData)
{
    DamageData characterDamage = damageData.ToCharacterDamageData();
    _characterController.GetDamage(ref characterDamage);

    return characterDamage.ToCombatDamageData(damageData);
}
```

> [!TIP]
> Inspect `DamageBridgeExtensions.cs` directly when modifying payload structs. Its XML remarks and method summaries document the exact execution flow, round-trip constraints, and field-by-field mapping steps.








---

## Pre-Wired Out of the Box

All cross-assembly translation is already pre-wired and ready for production out of the box. Unless you add custom fields to `DamageData` or `DamageReport`, **expanding `Enum_SchoolFlags` or `Enum_EntityType` requires only mirroring the enum entries**—no edits to `DamageBridgeExtensions.cs` or any translation upkeeps are necessary.

For a full example of how lightweight and direct the cross-assembly wiring is in practice, see the [Complete Character Template](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Shared/SharedExtensionGuide.md#complete-character-template).












