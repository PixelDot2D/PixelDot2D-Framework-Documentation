# Component Cache

`ComponentCache<T>` is a generic, layer-aware lookup cache that eliminates repetitive `GetComponent<T>()` calls on `GameObject` instances by storing resolved references for instant future retrieval.

---

## Core Architecture

* **Positive & Negative Lookup Caching:** Stores resolved `T` components or interfaces in an internal dictionary while recording confirmed misses in a `HashSet`, preventing repeated `GetComponent` allocations on `GameObject`s that do not implement `T`.
* **Optional Layer Filtering:** Supports bit-shifted `LayerMask` / `Enum_EditorLayers` filtering on lookup, or layer-free queries (`TryGetT_NoFilter`) when upstream systems such as `CollisionManager` have already filtered layers—allowing you to skip `Init(...)` entirely in those cases.
* **Unity Pseudo-Null Memory Management:** Accounts for Unity's destroyed-object lifecycle via `CleanNulls()` to prune destroyed entries or `PurgeCache()` for full scene/state resets.

> [!TIP]
> Inspect `ComponentCache.cs` directly for full source context and `<see cref="..."/>` cross-references.




## Public API

### Initialization & Layer Configuration

---
```csharp
public void Init(params Enum_EditorLayers[] targetLayers); // (2 Overloads)
public void Init(int targetLayers);
```
> Sets the default bit-shifted layer mask used by `TryGetT(GameObject)`. Can be omitted completely if you exclusively call `TryGetT_NoFilter(GameObject)` or pass explicit masks to `TryGetT(GameObject, int)`.

---
```csharp
public void UpdateLayers(params Enum_EditorLayers[] targetLayers); // (2 Overloads)
public void UpdateLayers(int targetLayers);
```
> Replaces the active default layer mask at runtime without clearing previously cached components.

---

### Component Resolution

---
```csharp
public T TryGetT(GameObject target); // (2 Overloads)
public T TryGetT(GameObject target, int layer);
```
> Validates `target` against the configured (or explicitly passed) bit-shifted layer mask, then returns the cached `T` instance or resolves and caches it via `TryGetComponent<T>`. Returns `null` if the layer check fails, the entity is blacklisted, or a prior miss was recorded.

---
```csharp
public T TryGetT_NoFilter(GameObject target);
```
> Bypasses layer mask validation to query or populate the cache directly. Ideal when upstream systems (such as `CollisionManager`) have already filtered layers, avoiding redundant bit-shift checks.

---

### Blacklist Management

---
```csharp
public void AddToBlackList(EntityId entityID);
```
> Excludes `entityID` from future lookups so `TryGetT` / `TryGetT_NoFilter` immediately return `null` without inspecting the cache or calling `TryGetComponent<T>`.

---
```csharp
public void RemoveFromBlackList(EntityId entityID);
```
> Re-enables component resolution for a previously blacklisted `entityID`.

---
```csharp
public void PurgeBlackList();
```
> Clears all entries from the internal blacklist while preserving cached components and negative lookup records.

---

### Cache Maintenance & Cleanup

---
```csharp
public void CleanNulls();
```
> Sweeps the cache for destroyed Unity `GameObject` instances (pseudo-null references), removes stale entries, and clears the negative lookup set.

---
```csharp
public void PurgeCache(bool clearBlackList);
```
> Clears all cached components and negative lookup records, optionally clearing the blacklist as well when `clearBlackList` is `true`.

---







## Minimal Setup

Instantiate `ComponentCache<T>` in `Awake()`, configure its target layer mask with `Init(...)`, and query `TryGetT(...)` inside high-frequency callbacks like `OnTriggerStay2D` so `TryGetComponent` only runs once per unique `GameObject`.

```csharp
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using UnityEngine;

public class WindZoneExample : MonoBehaviour
{
    #region Fields
    [SerializeField] private Vector2 _windForce = new Vector2(15f, 0f);

    private ComponentCache<IWindAffectable> _windCache;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Awake()
    {
        _windCache = new();
        _windCache.Init(Enum_EditorLayers.Actors, Enum_EditorLayers.Interactable);
    }
    //=========================================================================
    private void OnTriggerStay2D(Collider2D other)
    {
        IWindAffectable target = _windCache.TryGetT(other.gameObject);

        if (target != null)
        {
            target.ApplyWindForce(_windForce);
        }
    }
    //=========================================================================
    private void OnDestroy()
    {
        _windCache?.PurgeCache(true);
    }
    //=========================================================================
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public void OnSceneTransition()
    {
        _windCache.CleanNulls();
    }
    #endregion
}

public interface IWindAffectable
{
    public void ApplyWindForce(Vector2 force);
}


```

