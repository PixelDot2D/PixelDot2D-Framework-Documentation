# Object Pooling

PixelDot2D's Object Pooling system abstracts away repetitive pool boilerplate into a reusable generic base class, eliminating runtime Garbage Collection (GC) spikes. Developers only need to implement the object's active runtime behavior and invoke a single lifecycle method (`DisablePooledObject()`) when finished to cleanly recycle the instance back into the pool.

## Core Architecture

* **Compile-Time Type Safety (F-Bounded Polymorphism / CRTP):** `Base_ObjectPoolManager<TManager, TObject>` pairs with `Base_PooledObject<TManager, TObject>` via F-bounded generics (`where TManager : Base_ObjectPoolManager<TManager, TObject>`). This guarantees at compile time and in the Unity Inspector that a pool manager can only reference its matching pooled prefab type—preventing cross-wired prefabs or invalid pool assignments.
* **FIFO Temporal Buffering (Ghost-Data Prevention):** Recycled instances are inserted at the back of the inactive collection (`0`) while active requests pull from the front (`^1`). Maximizing the rest window between deactivation and reuse ensures lingering physics contacts, timers, or trailing sub-logic (such as an in-flight projectile referencing its spawner) settle completely before the instance is reassigned.
* **Explicit Activation Control (`GetPooledObject()`):** Retrieving an object detaches it from the pool hierarchy and marks it active internally, but **does not** automatically call `gameObject.SetActive(true)`. Callers retain full control over positioning, initializing state, and enabling the `GameObject` when ready.
* **Self-Managed Recycling (`DisablePooledObject()`):** External scripts must never call `RepoolObject(...)` directly. Instead, pooled objects signal completion by calling `DisablePooledObject()`, which handles deactivation, notifies the manager, and reparents the `GameObject` back under the pool container to keep the scene hierarchy clean.
* **Safe Bulk Cleanup (`DisableAllPooledObjects()`):** Iterates over a defensive snapshot of all active instances to disable and recycle them safely without collection-modification exceptions—ideal for scene transitions, player deaths, or stage resets.

---
## Creating a Custom Object Pool

Because Unity requires each `MonoBehaviour` component to live in its own `.cs` file matching its class name, create separate scripts for your pool manager, pooled object, and consumer.

> * **`SetInstance()` & `#if UNITY_EDITOR` Domain Reload Guard:** Override `SetInstance()` to assign your singleton `m_Instance`. Include the `[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]` `ClearInstance()` reset so `m_Instance` does not hold a stale reference when entering Play Mode with Unity's Fast Domain Reload enabled.
> * **`[NoAutoStaticsCleanup]` Attribute (Unity 6.7+):** Decorate your custom pool manager class with `[NoAutoStaticsCleanup]` (from `Unity.Scripting.LifecycleManagement`). Because `ClearInstance()` already resets `m_Instance` manually, this attribute satisfies Unity 6.7+'s static lifecycle analyzer (`UAL0010`) without forcing you to declare the class as `partial`.
> * **`OnFirstTimeSetUp()`:** Lifecycle hook invoked automatically after base initialization when the pool instantiates the prefab for the first time—use it for one-time component caching or setup.
> * **`OnDisablePooledObject()`:** Lifecycle hook invoked automatically when `DisablePooledObject()` is called—use it to reset timers, clear state, or stop active effects. Internally, `DisablePooledObject()` treats the object as a stray instance and automatically calls `gameObject.SetActive(false)` and reparents it back under the pool container.


### 1. Pool Manager (`ObjectPoolManager_Example.cs`)

```csharp
using PixelDot2D.Core.ObjectPooling;
using UnityEngine;
using Unity.Scripting.LifecycleManagement;

[NoAutoStaticsCleanup]
public class ObjectPoolManager_Example : Base_ObjectPoolManager<ObjectPoolManager_Example, PooledObject_Example>
{
    #region Fields
    public static ObjectPoolManager_Example m_Instance
    {
        private set;
        get;
    }
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    protected override void SetInstance()
    {
        m_Instance = this;
    }
    //=========================================================================
#if UNITY_EDITOR
    [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]
    private static void ClearInstance()
    {
        m_Instance = null;
    }
#endif
    #endregion
}
```

### 2. Pooled Object (`PooledObject_Example.cs`)

```csharp
using PixelDot2D.Core.ObjectPooling;

public class PooledObject_Example : Base_PooledObject<ObjectPoolManager_Example, PooledObject_Example>
{
    #region nonMonoBehaviour
    //=========================================================================
    public override void OnFirstTimeSetUp()
    {
    }
    //=========================================================================
    protected override void OnDisablePooledObject()
    {
    }
    #endregion
}
```


### 3. Minimal Usage Example (`ExamplePoolUsage.cs`)

Retrieve an instance via `GetPooledObject()`, activate its `GameObject` when ready, and call `DisablePooledObject()` when finished to return it to the pool:

```csharp

using UnityEngine;

public class ExamplePoolUsage : MonoBehaviour
{
    #region Fields
    private float _timer = 1.0f;
    private PooledObject_Example _exampleObject;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Start()
    {
        _exampleObject = ObjectPoolManager_Example.m_Instance.GetPooledObject();

        if (_exampleObject != null)
        {
            _exampleObject.gameObject.SetActive(true);
        }
    }
    //=========================================================================
    private void FixedUpdate()
    {
        _timer -= Time.fixedDeltaTime;

        if (_timer <= 0.0f)
        {
            if (_exampleObject != null)
            {
                _exampleObject.DisablePooledObject();
            }

            gameObject.SetActive(false);
        }
    }
    #endregion
}
```



> [!WARNING]
> **Pool Exhaustion Returns `null`:** Calling `GetPooledObject()` returns `null` if every instance in the pool is currently active. This is intentional by design—the pool will never dynamically instantiate new `GameObject`s at runtime to prevent Garbage Collection (GC) spikes and frame hitches. Always null-check the returned reference before activating it; if exhaustion occurs during gameplay, increase the pool's initial pre-warm size in the Inspector or throttle how frequently `GetPooledObject()` is requested.
