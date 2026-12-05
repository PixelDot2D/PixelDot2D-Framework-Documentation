# Character Inventory

## Overview

`CharacterInventory` is a high-level orchestrator for a `ModularCharacterController`, wrapping and coordinating both an `InventoryManager` and an `EquipmentManager`.

Rather than duplicating storage or equipment logic, `CharacterInventory` bridges raw, decoupled item storage with character-specific gameplay rules. It validates entity requirements before routing item usage into either structural equipment slots or consumable stack consumption pipelines.

When hosting `CharacterInventory` on physical world entities (such as players or scene NPCs), implement `IInventory` on the character and return `GetInventory()` so external systems (such as chests, merchants, or interaction rays) can query or transfer items without coupling to concrete character scripts.

## Core Public API

> [!NOTE]
> `CharacterInventory` coordinates item usage, equipment state, and underlying storage access for a character. For general slot manipulation and transfer methods, refer to [InventoryManager](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Programmer/Items/Inventory.md).

