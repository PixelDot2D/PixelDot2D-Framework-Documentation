
# Merchant

The Merchant system lets you build reusable shop inventories (**Merchant Tables**) that can be assigned to any vendor, NPC, or shopfront in your game. You can share the same table across multiple vendors or create tailored variations—such as a greedy merchant who sells the exact same sword at a steep markup.

## Creating Merchant Assets

Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**, then navigate to **Items -> Merchant**.

<img width="1002" height="777" alt="image" src="https://github.com/user-attachments/assets/fb6477e4-3ee0-492a-b6d2-dd8f82e5a407" />

---
From here, you can create assets individually or generate a complete shop folder setup at once:

- **Manual Creation:** Select **Merchant Item** or **Merchant Table** to create standalone assets wherever you need them.
- **Bulk Creation:** Generates a pre-organized folder structure containing a root **Merchant** folder (which you can rename to match your vendor, such as *Blacksmith* or *GoblinMerchant*), a **Merchant Item** subfolder with one blank **Merchant Item** ScriptableObject (which you can duplicate to populate your stock), and the **Merchant Table** asset in the root folder.

<img width="1067" height="752" alt="image" src="https://github.com/user-attachments/assets/a2dd5e2b-67b1-4948-a971-3fca58431ce8" />

<img width="376" height="137" alt="image" src="https://github.com/user-attachments/assets/499ac3a2-f1a5-4cb7-9cac-1434d54ae762" />

---

### Merchant Item

Defines a single purchasable stock entry inside a shop, pairing an **Item Blueprint** with a bundle quantity and a custom multi-currency price.

<img width="790" height="522" alt="image" src="https://github.com/user-attachments/assets/ef12e82e-e1f2-4fb5-8592-0b82860d91f3" />

**Parameters:**
- **Item:** The Item Blueprint ScriptableObject sold in this slot.
- **Item Stack Count:** How many units of the item are granted per purchase (for example, setting this to `3` on *Coal* gives the player 3 Coal per purchase).
- **Cost:** The multi-currency price required to buy this entry. Leaving the list empty makes the item free. Because this is a currency-to-amount dictionary, Unity will display a warning if you add duplicate currency keys.

> [!TIP]
> **Decoupled Buying vs. Selling Prices**
> A Merchant Item's **Cost** is completely separate from the base vendor sell price defined on the **Item Blueprint**. For example, a vendor can charge **3 Gems** for an item while its blueprint still sells back for **2 Gold**. This keeps an item's resale value consistent across your entire game while letting individual merchants charge custom currencies or markups—preventing unintended buy-low, sell-high exploits between different shops.

---

### Merchant Table

Holds the complete stock list and buy-back buffer settings for a vendor.

<img width="793" height="512" alt="image" src="https://github.com/user-attachments/assets/e5b357a7-b072-4d92-85bc-cffc20c48804" />

**Parameters:**
- **Buy Back Inventory Size:** Sets how many recently sold items the vendor remembers for buy-back. Sold items fill slots sequentially from first to last (`0` through `N`) and wrap back around to overwrite the oldest slot once full (buying back an item from a middle slot does not rewind the overwrite pointer—it continues advancing sequentially). Setting this to `1` creates a single-slot temporary trash/buy-back space—similar to Terraria—where only the most recently sold item can be recovered before the next sale replaces it.
- **Items:** An uncapped list of **Merchant Item** ScriptableObjects (`1` to `N`) representing the entire stock this vendor has to offer.

---

## Testing with the Merchant Demo

To test buying, selling, and buy-back transactions without building a UI, open the demo scene at **PixelDot2D -> Items -> Demos -> Merchant Demo** and select the **Merchant** object in the Hierarchy.

- **Simulating Transactions:** Enter Play Mode, adjust your test currency balances if needed, and toggle the action checkboxes in the Inspector (such as buying, selling, or buying back) to watch your inventory and currencies update live. Target shop slots are indexed directly by their position inside the active **Merchant Table** list.
- **Debug Merchant View:** Under the **Merchant** header in the Inspector, the merchant controller is serialized so you can inspect live shop and buy-back state during Play Mode.

> [!CAUTION]
> **Live ScriptableObject Edits in Debug View**
> Because **Debug Merchant View** exposes the underlying ScriptableObject references directly in the Inspector, editing stock values there modifies the source ScriptableObject asset itself—not a temporary runtime copy. Treat this view as read-only inspection during Play Mode.

> [!WARNING]
> **Manual Inspector Inventory Rules**
> Because the test inventory is serialized directly in the Inspector for debugging, manually editing slots bypasses runtime validation. If you modify inventory slots by hand during testing, you must follow these two rules:
> - **Adding an item:** Always set the stack count to at least `1` (`> 0`) and never higher than that item's **Max Stack Count**.
> - **Removing an item:** Always reset the stack count back to `0` when clearing an item reference.
>
> Leaving a mismatched item reference and stack count (such as an assigned item with a `0` stack, or a cleared slot with a stack above `0`) will cause undefined behavior and does not reflect how the inventory system operates in-game.
