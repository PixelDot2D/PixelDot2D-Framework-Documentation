# Currency Ledger

The **Currency Ledger** (`Currency`) is a standalone, `[System.Serializable]` C# class inside the `Items` assembly (`PixelDot2D.Items`) that tracks multi-currency balances across any gameplay context. Because it is decoupled from `MonoBehaviour`, you can compose `Currency` directly into players, NPCs, banks, vending machines, or headless unit tests.

## Architecture & Core Capabilities

* **Zero-Maintenance Enum Scaling:** Internally backed by an enum-keyed dictionary (`Dictionary<Enum_Currency, uint>`), `Currency` requires **zero modifications** to its class implementation when adding new currencies. Once you add an entry to `Enum_Currency`, every merchant, crafting table, loot drop, and transaction pipeline automatically supports it.
* **Safe Untracked & Locked Currency Handling:** Operations targeting untracked or locked currencies never throw missing-key exceptions—they safely short-circuit and return `false`, or follow your chosen `Enum_CurrencyMissingAction` initialization policy when adding funds.
* **World Interaction Contract (`ICurrency`):** When hosting a `Currency` instance on a scene `MonoBehaviour`, implement `PixelDot2D.Items.Interfaces.ICurrency` so pickups, merchants, and interaction rays can query and transact with the wallet cleanly.
* **Built-In Save System Integration:** `Currency` implements `ISaveableAndLoadable` out of the box. To persist balances using Core's save system, implement `ISaveableAndLoadable` on your owning component and forward each interface call directly to `currency.ISaveableAndLoadable_*`.

## Adding New Currencies (`Enum_Currency`)

To add a new currency type to your game, open `Enum_Currency.cs` inside the framework and append your new entry:

```diff
namespace PixelDot2D.Items.Enums
{
    public enum Enum_Currency
    {
        Gold = 0,
        Gems,
+       Tokens,
    }
}
```

## Standalone Setup & Initialization

Instantiate `Currency` during your host component's initialization lifecycle (`Awake` or `Start`). You can either call `ResetCurrencies(...)` to register baseline unlocked currencies at a zero balance, or call `AddCurrency(..., Enum_CurrencyMissingAction.Unlock)` on a fresh instance to unlock a currency and grant a starting balance in one step:

```csharp
using PixelDot2D.Items;
using PixelDot2D.Items.Enums;
using UnityEngine;

public class WalletHostExample : MonoBehaviour
{
    #region Fields
    [SerializeField] private uint _startingGold = 100;
    private Currency _wallet = null;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Awake()
    {
        _wallet = new Currency();

        // Option 1: Reset and register baseline unlocked currencies at 0
        _wallet.ResetCurrencies(Enum_Currency.Gold, Enum_Currency.Gems);

        // Option 2: Auto-unlock a currency and set a starting balance in one call
        _wallet.AddCurrency(Enum_Currency.Gold, _startingGold, Enum_CurrencyMissingAction.Unlock);
    }
    #endregion
}
```

> [!WARNING]
> **Inspector Serialization:** While `_wallet` can be marked `[SerializeField]` for runtime visualization in the Inspector, avoid mutating its internal values manually at edit-time, as doing so bypasses runtime ledger registration and validation guards.





## Public API

Below are the core public methods for querying, crediting, debiting, and initializing `Currency`. For deeper edge-case details or `ISaveableAndLoadable` forwarding signatures, inspect `Currency.cs` directly in your IDE.

### Queries & Validation

---
```csharp
public uint GetAmount(Enum_Currency currency);
```
> Returns the current balance of `currency`. If the currency is locked or untracked in the ledger, it safely returns `0` without allocating memory or throwing exceptions.
---
```csharp
public bool HasEnoughCurrency(Enum_Currency currency, uint amount);
public bool HasEnoughCurrency(Dictionary<Enum_Currency, uint> currencies); // (2 Overloads)
```
> Validates whether the ledger meets or exceeds the required balance thresholds. Returns `false` immediately if any requested currency is locked, untracked, or below the required amount.
---

### Crediting & Debiting

---
```csharp
public void AddCurrency(Enum_Currency currency, uint amount, Enum_CurrencyMissingAction action);
public void AddCurrency(Dictionary<Enum_Currency, uint> currency, Enum_CurrencyMissingAction action); // (2 Overloads)
```
> Credits `amount` (or a multi-currency dictionary) to the ledger. If a target currency is not yet tracked, `action` determines the fallback behavior:
>
> * **`Enum_CurrencyMissingAction.Ignore`:** Aborts safely without modifying the ledger.
> * **`Enum_CurrencyMissingAction.Unlock`:** Automatically registers and unlocks the currency before applying the credit.
---
```csharp
public bool RemoveCurrency(Enum_Currency currency, uint amount);
public bool RemoveCurrency(Dictionary<Enum_Currency, uint> currency); // (2 Overloads)
```
> Atomically validates sufficiency and deducts funds from the ledger. For multi-currency dictionaries, all requirements are verified up front—if any single currency is locked, untracked, or insufficient, the entire transaction aborts with zero balance changes and returns `false`.
---

### Initialization & Unlocking

---
```csharp
public void UnlockCurrency(Enum_Currency currency, uint amount);
```
> Registers a new `currency` into the ledger with an initial balance of `amount`. If `currency` is already unlocked, this method aborts safely without overwriting or adding to its existing balance.
---
```csharp
public void ResetCurrencies(params Enum_Currency[] defaultUnlocks);
```
> Clears all tracked currencies from the ledger and pre-registers each currency passed in `defaultUnlocks` at a `0` balance. Ideal for fresh player initialization or save/load resets.
---




## Headless Currency & Merchant Demo

To see `Currency` in action alongside live transactions, open the headless simulator scene under **`PixelDot2D -> Items -> Demos -> Merchant Demo`**. Because the scene contains no visuals or UI overhead, you can inspect and manipulate the `Currency` ledger directly in the Inspector during Play Mode:

1. **Test Multi-Currency Balances:** Manually edit the serialized `Currency` dictionary entries in the Inspector to simulate different starting funds, locked currencies, or multi-currency pricing combinations.
2. **Trigger Credits & Debits:** Toggle the tester's buy and sell action checkboxes to watch `Currency` validate sufficiency, deduct purchase costs, and credit item liquidation payouts in real time.
3. **Verify Edge Cases:** Test insufficient funds and untracked currency behaviors live without writing throwaway test scripts.

> [!NOTE]
> **Inspector Inventory Rules:** If you also drag test items into the scene's serialized inventories to sell them, remember to set **Stack Count > 0** when adding an item and reset **Stack Count to 0** when clearing a slot.

