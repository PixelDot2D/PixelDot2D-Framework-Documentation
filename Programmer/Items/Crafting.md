# Crafting Station (`CraftingStation`)

`CraftingStation` is a modular, pure C# crafting system component that can be embedded inside any scene object, NPC, or UI controller. Rather than maintaining physical item storage grids, it exposes an index-mapped **virtual grid** tied directly to its active `SO_CraftingTable` recipe array.

> [!NOTE]
> For deeper implementation details, inspect `CraftingStation.cs` directly to view its full C# XML documentation and commented methods.

## Architecture & Lifecycle

* **Virtual Grid Mapping:** `CraftingStation` maps UI slot indices (`0` through `N`) directly to the underlying recipe array subscripts on its active `SO_CraftingTable`. UI scripts can forward clicked slot indices straight into `CraftingStation` calls without maintaining intermediate lookup tables or data-conversion layers.
* **Pure C# Lifecycle & Initialization:** Because `CraftingStation` is a `[System.Serializable]` non-MonoBehaviour class, instantiate and initialize it during `Awake` or `Start` by assigning an `SO_CraftingTable`:

```csharp
using PixelDot2D.Items.Crafting;
using UnityEngine;

public class CraftingStationExample : MonoBehaviour
{
    #region Fields
    [SerializeField] private SO_CraftingTable _defaultCraftingTable;
    private CraftingStation _craftingStation;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Awake()
    {
        _craftingStation = new CraftingStation();
        _craftingStation.UpdateCraftingTable(_defaultCraftingTable);
    }
    #endregion
}
```

* **Hot-Swapping & Facility Upgrades:** Call `UpdateCraftingTable(SO_CraftingTable)` at any point during gameplay to swap active recipes dynamically (e.g., upgrading a workstation from a Tier 1 Forge to a Tier 2 Forge).
* **Decoupled Scene Discovery (`ICraftingStation`):** When hosting a `CraftingStation` on physical world objects, implement `PixelDot2D.Items.Interfaces.ICraftingStation` on the owning `MonoBehaviour` so raycasts, interaction triggers, and UI panels can retrieve the station without coupling to concrete scripts.

## Public API

### 1. Table Management & Virtual Grid Queries

---
```csharp
craftingStation.UpdateCraftingTable(SO_CraftingTable craftingTable)
```
> Initializes or dynamically hot-swaps the active `SO_CraftingTable` recipe collection loaded on this crafting station.

---
```csharp
craftingStation.GetRecipe(int recipeSlot)
```
> Retrieves the complete `SO_CraftingRecipe` asset at the specified virtual grid index (safely clamped to valid array bounds), exposing the crafted output item, UI graphics, and output stack count.

---
```csharp
craftingStation.GetIngredients(int recipeSlot)
```
> Retrieves the `CraftingIngredient[]` array of required materials and stack quantities for the specified virtual grid index (safely clamped to valid array bounds).

---
```csharp
craftingStation.GetCraftInventorySize()
```
> Returns the total length of the virtual grid based on the number of recipes in the active `SO_CraftingTable`.

---

### 2. Crafting Execution

---
```csharp
craftingStation.TryCraftRecipe(int recipeSlot, InventoryManager targetInventory, params InventoryManager[] inventories) // (4 Overloads)
craftingStation.TryCraftRecipe(int recipeSlot, CharacterInventory targetInventory, params InventoryManager[] inventories)
craftingStation.TryCraftRecipe(SO_ItemBlueprint item, InventoryManager targetInventory, params InventoryManager[] inventories)
craftingStation.TryCraftRecipe(SO_ItemBlueprint item, CharacterInventory targetInventory, params InventoryManager[] inventories)
```
> Validates output space and material availability across all supplied source `inventories` before deducting ingredients and depositing the crafted item into `targetInventory`:
> * **Output Space Check:** Confirms `targetInventory` has enough combined capacity to hold the crafted output stack.
> * **Atomic Two-Pass Deduction:** Performs a dry-run sweep across `inventories` in order to verify total ingredient counts. If any ingredient falls short, the method returns `false` without mutating any slots; once verified, it sequentially drains the required stacks from `inventories` and awards the output item.

> [!IMPORTANT]
> **Source vs. Destination Isolation:** `targetInventory` acts strictly as the receiving container and is **not** searched for crafting materials automatically. If the player's inventory should both supply materials and receive the crafted output, pass it into both `targetInventory` and `inventories` (e.g., `TryCraftRecipe(slot, playerInv, playerInv, nearbyChestInv)`).

---







## Minimal CraftingStation & UI Integration Example

The example below demonstrates hosting a `CraftingStation` on a scene object via `ICraftingStation`, populating UI recipe slots from the virtual grid, and executing a craft across both the player's inventory and a nearby storage chest.

```csharp
using PixelDot2D.Items.Crafting;
using PixelDot2D.Items.Interfaces;
using PixelDot2D.Items.Inventory;
using UnityEngine;
using UnityEngine.UI;

public class CraftingStationWorldObject : MonoBehaviour, ICraftingStation
{
    #region Fields
    [SerializeField] private SO_CraftingTable _craftingTable;
    private CraftingStation _craftingStation;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Awake()
    {
        _craftingStation = new CraftingStation();
        _craftingStation.UpdateCraftingTable(_craftingTable);
    }
    #endregion

    #region ICraftingStation
    //=========================================================================
    public CraftingStation ICraftingStation_GetCraftingStation()
    {
        return _craftingStation;
    }
    #endregion
}

public class CraftingWindowUI : MonoBehaviour
{
    #region Fields
    [SerializeField] private GameObject _stationObject;
    [SerializeField] private GameObject _playerObject;
    [SerializeField] private GameObject _nearbyChestObject;
    [SerializeField] private Image[] _recipeSlotIcons;
    [SerializeField] private Text[] _recipeOutputCounts;
    [SerializeField] private Image[] _selectedIngredientIcons;
    [SerializeField] private Text[] _selectedIngredientCounts;

    private CraftingStation _craftingStation;
    private InventoryManager _playerInventory;
    private InventoryManager _nearbyChestInventory;
    private int _selectedRecipeSlot;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Start()
    {
        if (_stationObject.TryGetComponent(out ICraftingStation stationProvider))
        {
            _craftingStation = stationProvider.ICraftingStation_GetCraftingStation();
            RefreshRecipeGrid();
            SelectRecipeSlot(0);
        }

        if (_playerObject.TryGetComponent(out IInventory playerInventoryProvider))
        {
            _playerInventory = playerInventoryProvider.IInventory_GetInventory();
        }

        if (_nearbyChestObject != null && _nearbyChestObject.TryGetComponent(out IInventory chestInventoryProvider))
        {
            _nearbyChestInventory = chestInventoryProvider.IInventory_GetInventory();
        }
    }
    #endregion

    #region UI Callbacks
    //=========================================================================
    public void SelectRecipeSlot(int slotIndex)
    {
        _selectedRecipeSlot = slotIndex;
        CraftingIngredient[] ingredients = _craftingStation.GetIngredients(slotIndex);

        for (int i = 0; i < _selectedIngredientIcons.Length; i++)
        {
            if (i < ingredients.Length)
            {
                Data_Item ingredientData = ingredients[i].m_Ingredient.m_ItemData;
                _selectedIngredientIcons[i].sprite = ingredientData.m_Icon;
                _selectedIngredientIcons[i].enabled = true;
                _selectedIngredientCounts[i].text = ingredients[i].m_StackCountRequirement.ToString();
            }
            else
            {
                _selectedIngredientIcons[i].enabled = false;
                _selectedIngredientCounts[i].text = string.Empty;
            }
        }
    }
    //=========================================================================
    public void OnCraftButtonClicked()
    {
        bool crafted =
        _craftingStation.TryCraftRecipe
        (
            _selectedRecipeSlot,
            _playerInventory,
            _playerInventory,
            _nearbyChestInventory
        );

        if (crafted)
        {
            RefreshRecipeGrid();
        }
    }
    #endregion

    #region Helpers
    //=========================================================================
    private void RefreshRecipeGrid()
    {
        int recipeCount = _craftingStation.GetCraftInventorySize();

        for (int i = 0; i < _recipeSlotIcons.Length; i++)
        {
            if (i < recipeCount)
            {
                SO_CraftingRecipe recipe = _craftingStation.GetRecipe(i);
                Data_CraftingRecipe recipeData = recipe.m_CraftingRecipe;
                Data_Item outputItemData = recipeData.m_CraftableItem.m_ItemData;

                _recipeSlotIcons[i].sprite = outputItemData.m_Icon;
                _recipeSlotIcons[i].enabled = true;
                _recipeOutputCounts[i].text = recipeData.m_CraftedAmount.ToString();
            }
            else
            {
                _recipeSlotIcons[i].enabled = false;
                _recipeOutputCounts[i].text = string.Empty;
            }
        }
    }
    #endregion
}
```


> [!NOTE]
> **Headless Crafting Demo & Pipeline Tester:** A UI-less pipeline tester is included at **PixelDot2D -> Items -> Demos -> Crafting Station Demo**. It demonstrates how `CraftingStation` searches across multiple source containers under **Other Inventories** to craft the configured default recipe—allowing you to swap recipes, adjust required material counts, and tweak inventory setups directly in the Inspector for rapid testing.


