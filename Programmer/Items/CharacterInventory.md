# Character Inventory

## Overview

`CharacterInventory` is a high-level orchestrator for a `ModularCharacterController`, wrapping and coordinating both an `InventoryManager` and an `EquipmentManager`.

Rather than duplicating storage or equipment logic, `CharacterInventory` bridges raw, decoupled item storage with character-specific gameplay rules. It validates entity requirements before routing item usage into either structural equipment slots or consumable stack consumption pipelines.

When hosting `CharacterInventory` on physical world entities (such as players or scene NPCs), implement `IInventory` on the character and return `GetInventory()` so external systems (such as chests, merchants, or interaction rays) can query or transfer items without coupling to concrete character scripts.

## Core Public API

> [!NOTE]
> **Full `InventoryManager` API Access:** `CharacterInventory` wraps around an internal `InventoryManager` instance and exposes its complete public API. Every slot manipulation, simulation, query, and cross-container transfer method documented in [InventoryManager](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/Inventory.md) is also available directly on `CharacterInventory` (or via `GetInventory()`), in addition to the character-specific usage and equipment methods below.




### 1. Item Usage & Consumption

---

```csharp
characterInventory.TryUseItem(int slot) // (2 Overloads)
characterInventory.TryUseItem(SO_ItemBlueprint item)
```
> Validates character requirements and executes item usage—prioritizing equipment slots first via `EquipmentManager.TryEquip` before falling back to consumable application (`SO_ItemBlueprint.ApplyNoRequirementCheck`) and stack deduction (`m_ConsumeStackCountOnUse`):
> * **Slot Index (`(int slot)`):** Clamps `slot` to active inventory bounds, checks that specific slot's stack count, equips or applies the item, and deducts the consumed quantity directly from that index.
> * **Global Blueprint (`(SO_ItemBlueprint item)`):** Scans the entire inventory via `HasItem(item, ...)` to verify aggregate stock, equips or applies the item, and drains the required stack count sequentially across matching slots.

---










### 2. Equipment Management

---

```csharp
characterInventory.UnEquipSlot(int slot) // (2 Overloads)
characterInventory.UnEquipSlot(Enum_ItemCategories slot)
```
> Unequips the item occupying the specified equipment category index or `Enum_ItemCategories` token, returning it to the inventory and reverting its applied effects. Safely short-circuits with no state changes if an invalid or non-equipment category ID (such as a potion category) is passed.

---

```csharp
characterInventory.UnEquipAllGear()
```
> Safely unequips all currently equipped gear across every equipment slot, returning items to the inventory and reverting their active effects.

---

```csharp
characterInventory.ClearEquippedGear()
```
> Destructively flushes all equipped gear slots to `null` without returning items to the inventory or calling `SO_ItemBlueprint.Revert`. Reserved strictly for full character rebuilds, profile save deserialization, or hard resets.

---












### 3. Queries & Sub-Manager Access

---

```csharp
characterInventory.GetInventory()
```
> Returns the underlying `InventoryManager` instance managed by this character for direct slot manipulation, transfers, and inventory UI polling.

---

```csharp
characterInventory.GetEquippedItem(int item) // (2 Overloads)
characterInventory.GetEquippedItem(Enum_ItemCategories item)
```
> Returns the equipped `SO_ItemBlueprint` in the specified equipment slot category (or `null` if empty or unrecognized in `_equipmentCategories`). Ideal for UI equipment slots and hover tooltips reading `Data_Item` details.

---

```csharp
characterInventory.HasGearSlotEquipped(Enum_ItemCategories category) // (2 Overloads)
characterInventory.HasGearSlotEquipped(int category)
```
> Returns `true` if an item is currently equipped in the specified equipment category slot; otherwise, returns `false`.

---

