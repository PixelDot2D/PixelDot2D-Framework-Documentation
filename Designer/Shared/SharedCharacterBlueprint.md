# Shared Character Blueprint

A `[Shared]` wrapper asset that bridges **Modular Character**, **Combat**, and **Items** into a single unified character configuration.

Because **Modular Character** and **Items** remain completely decoupled under the hood, a standard Character Blueprint cannot reference starting gear, items, or currencies directly. **Shared Character Blueprint** wraps a standard **Character Blueprint** and pairs it with starting inventory, pre-equipped/used items, and currencies—allowing passives, equipment, and combat states (such as weapon combos and attack chains) to initialize together cleanly on a **Complete Character**.

> [!IMPORTANT]
> **Shared Character Requirement:** You can only assign a **Shared Character Blueprint** (or any **Character Blueprint** containing `[Shared]` combat or item states) to a **Complete Character** prefab. Assigning combat-enabled states or blueprints to a standalone **Modular Character** without the Shared bridge will fail validation at runtime.

---

## Creating a Shared Blueprint

Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**, then navigate to **ModularCharacter -> [Shared] Character Blueprint**.

<img width="1110" height="777" alt="image" src="https://github.com/user-attachments/assets/1485603f-3f63-47f7-bcba-f1ece074b3c2" />

---

## Shared Character Blueprint

<img width="853" height="1071" alt="image" src="https://github.com/user-attachments/assets/df7f48f1-3425-4f64-bf49-d184d05e5e57" />


* **Character Blueprint:** The core **Modular Character Blueprint** defining the character's states, stats, animations, and starting passives. Because this runs inside the **Shared** bridge, this blueprint can safely include combat states and attack chains.
* **Starting Inventory Size:** The initial slot capacity of the character's inventory (automatically clamped to a minimum of `1` if set to `0` or lower).
* **Starting Used Items:** Items that are automatically used or equipped when the blueprint initializes (such as starting weapons, armor, or active consumables). Each item runs through the standard **Items** validation pipeline—it is added to the inventory, validated against its **Item Requirements**, and used or equipped. If the character fails the requirements (for example, an item requires `10` Strength while the Character Blueprint only grants `4`), the item is rejected and removed from the inventory completely.
* **Starting Inventory Items:** Items placed directly into the character's starting inventory without being automatically used or equipped—ideal for starting consumables like food, healing potions, or temporary buff items.
* **Starting Currencies:** The initial currency types and amounts granted to the character on blueprint initialization. Even if a character starts broke, adding a currency entry with an amount of `0` pre-unlocks that currency on the character so shops, loot pickups, and rewards can interact with it immediately without needing to unlock it at runtime.

---


