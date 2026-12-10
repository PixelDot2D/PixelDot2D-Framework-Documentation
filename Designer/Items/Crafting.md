# Crafting

The Crafting system allows you to build modular **Crafting Tables** that can be assigned to any station or object in your game (such as anvils, campfires, or alchemy benches). It sits directly on top of your existing Items and Inventory setups, keeping recipe creation straightforward with zero limits on how many recipes a table can hold or how many ingredients a recipe can require.

You can also set up **multi-step crafting chains**—crafting intermediate materials (such as smelting ore into an unobtainable iron bar) that are then used as ingredients in higher-tier recipes.

## Creating Crafting Assets

Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**, then navigate to **Items -> Crafting**.

<img width="1102" height="713" alt="image" src="https://github.com/user-attachments/assets/b878a0fa-04fd-4e62-8246-33595453519e" />

From here, you can create assets individually or generate a complete station folder setup at once:

- **Manual Creation:** Select **Crafting Recipe** or **Crafting Table** to create standalone assets wherever you need them.

- **Bulk Creation:** Generates a pre-organized folder structure containing a root **CraftingStation** folder (which you can rename to match your station, such as *Blacksmith* or *Forge*), a **Recipes** subfolder, one blank **Recipe** ScriptableObject (which you can duplicate whenever you need a new recipe), and the **Crafting Table** asset.

<img width="1107" height="737" alt="image" src="https://github.com/user-attachments/assets/72b79bda-0f4b-41d8-bff2-7b873fd12c71" />

<img width="332" height="137" alt="image" src="https://github.com/user-attachments/assets/d3a9c689-a9de-4a7a-81ca-8fb47ce14dd4" />

---

### Crafting Recipe

Defines the required ingredients and the resulting item for a single craftable entry. Recipes can produce standard inventory items or intermediate crafting materials to deepen your progression.

<img width="986" height="667" alt="image" src="https://github.com/user-attachments/assets/44ef0b99-e681-458a-a29c-f25a6b279018" />

**Parameters:**
- **Remove Duplicates:** Clicking this button cleans up your ingredients list by removing empty (`null`) slots and merging duplicate item entries. For example, if *Iron Wood (x1)* is in Element 0 and *Iron Wood (x5)* is in Element 4, clicking **Remove Duplicates** automatically condenses them into a single *Iron Wood (x6)* entry.
- **Item:** Read-only display name of the crafted item. This auto-fills directly from the **Craftable Item** asset for quick visual scanning in the Inspector.
- **Craftable Item:** The Item Blueprint ScriptableObject produced when the recipe is crafted.
- **Crafted Amount:** How many units of the **Craftable Item** are produced per craft (for example, turning 6 *Wood* into 2 *Iron Wood*).
- **Ingredients:** An unlimited list of items required to complete the craft. Each ingredient entry contains:
  - **Ingredient Name:** Auto-filled display name pulled from the assigned **Ingredient** asset.
  - **Ingredient:** The Item Blueprint ScriptableObject required for this slot.
  - **Stack Count Requirement:** The minimum quantity of this ingredient needed to satisfy the recipe.

---


### Crafting Table

Holds the complete collection of recipes available at a given station. You can add as many or as few recipes to a table as your station requires.

<img width="980" height="542" alt="image" src="https://github.com/user-attachments/assets/2df70823-2e17-4d52-8a7b-1544e42a50b7" />

**Parameters:**
- **Recipes:** An unlimited list of **Crafting Recipe** ScriptableObjects. Drag and drop any recipes you want this table to offer into the list.

---



## Testing with the Crafting Station Demo

To test crafting setups without building a UI, open the demo scene at **PixelDot2D -> Items -> Demos -> Crafting Station Demo**.

The scene contains a single **Crafting Station** object. Enter Play Mode and toggle the boolean checkboxes in the Inspector to trigger crafts, watch crafted items appear in your inventory, and observe how multi-inventory crafting automatically pulls the required ingredients across any linked chests (**Other Inventories**).

For rapid testing, you can manually drag items into **Other Inventories** in the Inspector to spread ingredients across multiple containers and verify how the system pulls from them.

> [!WARNING]
> **Manual Inspector Inventory Rules**
> Because the test inventory is serialized directly in the Inspector for debugging, manually editing slots bypasses runtime validation. If you modify inventory slots by hand during testing, you must follow these two rules:
> - **Adding an item:** Always set the stack count to at least `1` (`> 0`) and never higher than that item's **Max Stack Count**.
> - **Removing an item:** Always reset the stack count back to `0` when clearing an item reference.
>
> Leaving a mismatched item reference and stack count (such as an assigned item with a `0` stack, or a cleared slot with a stack above `0`) will cause undefined behavior and does not reflect how the inventory system operates in-game.

