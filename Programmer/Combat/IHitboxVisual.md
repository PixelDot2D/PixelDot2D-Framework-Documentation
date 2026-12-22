# IHitboxVisual

**Namespace:** `PixelDot2D.Combat.Interfaces`

> [!NOTE]
> If you wish to dive deeper and read the XML header documentation and implementation details, please inspect `IHitboxVisual.cs`, `Base_SO_HitBoxVisual.cs`, and `PooledObject_HitBoxVisual_Sprite.cs` directly in your IDE.

`IHitboxVisual` and `Base_SO_HitBoxVisual` form a two-tier decoupling bridge between the hitbox physics simulation (`State_WeaponizedModule_Execution_HitBox`) and your visual rendering layer:

1. **`Base_SO_HitBoxVisual` (Configuration & Factory Gateway):** Exposes Inspector settings on a ScriptableObject and spawns/initializes your visual via `Init(State_WeaponizedModule_Execution_HitBox)`.
2. **`IHitboxVisual` (Runtime Visual Bridge):** Receives lightweight, one-way lifecycle notifications (`IHitboxVisual_OnSuccessfulDamageDone`, `IHitboxVisual_OnHitboxEnded`) while your visual object drives its own update loop and cleanup independently.

> [!WARNING]
> **One-Way Data Boundary:** Concrete visual implementations must **never** attempt to read, override, or mutate the physics execution parameters of `State_WeaponizedModule_Execution_HitBox`. Feed all required visual configuration through your `Base_SO_HitBoxVisual` / `Base_Data_HitBoxVisual` asset so physics geometry and rendering stay strictly decoupled.

---

## Two Ways to Extend

Because `Base_SO_HitBoxVisual.Init(...)` returns an `IHitboxVisual`, you can extend visuals in two ways depending on your project's architecture:

### Option 1: Standalone Custom Implementation (Custom `.asmdef` / Own Pattern)

Implement `IHitboxVisual` directly on your own `MonoBehaviour`, particle controller, or pooled object inside your own assembly definition, and pair it with a lightweight `Base_SO_HitBoxVisual` subclass that spawns and configures it inside `Init(...)`.

```csharp
using UnityEngine;

namespace PixelDot2D.Combat.Interfaces
{
    public interface IHitboxVisual
    {
        public void IHitboxVisual_OnHitboxEnded();
        public void IHitboxVisual_OnSuccessfulDamageDone(Vector2 ContactPoint);
    }
}
```

* **`IHitboxVisual_OnHitboxEnded()`:** Called when the hitbox finishes its active cycle. Note that a hitbox can re-execute circularly—if its gate immediately permits re-execution, the hitbox persists to form continuous hazard areas (see `PixelDot2D -> Combat -> Demos -> Combat Demo` and press **E** to cycle to **Hazard Multi Weapon** to see this behavior in action).
* **`IHitboxVisual_OnSuccessfulDamageDone(Vector2 ContactPoint)`:** Called whenever the hitbox deals damage, passing only the world-space `ContactPoint`. Combat details (such as damage values or element types) are intentionally omitted so designers can configure visual variations (e.g., a fire slash vs. an ice slash) directly on your `Base_SO_HitBoxVisual` asset in the Inspector.
* **Ignoring `GetHitBoxVisualType()`:** `GetHitBoxVisualType()` on `Base_SO_HitBoxVisual` exists strictly to support the framework's internal state-dictionary pattern (Option 2). If your custom visual does not use the framework's state-dictionary pooling, you can safely ignore this method and return any existing `Enum_HitBoxVisualType` value.

### Option 2: Framework 3-Tier Pattern (`PooledObject_HitBoxVisual_Sprite`)

Extend the framework's built-in 3-tier triad (`Base_SO_HitBoxVisual`, `Base_Data_HitBoxVisual`, and `Base_State_HitBoxVisual`) to plug directly into `PooledObject_HitBoxVisual_Sprite`:
1. Add a new key to `Enum_HitBoxVisualType` (note: enum keys are loose-coupling identifiers and can be reused across custom rendering shells without creating duplicate enums).
2. Register your state driver inside your shell's state dictionary (see `PooledObject_HitBoxVisual_Sprite.InitDictionaries` for the reference pattern).
3. Inspect `SO_HitBoxVisual_SpriteDefault`, `Data_HitBoxVisual_SpriteDefault`, and `State_HitBoxVisual_SpriteDefault` for complete built-in reference implementations.




---

## Option 1 Example: Standalone Custom Visual

When implementing Option 1 outside the framework's `Base_State` hierarchy, your visual class is a standalone `MonoBehaviour` (or pooled object) rather than a `Base_State` subclass. Because `UnwrapData<TData>(...)` is a `protected` helper exclusive to `Base_State`, extract your serialized payload directly via `data.GetData() as CustomHitBoxVisualData` inside your visual's `Init(...)` method.

* **Custom Enum Bypass:** Because you are not routing through `PooledObject_HitBoxVisual_Sprite`'s state dictionary, `GetHitBoxVisualType()` simply returns `Enum_HitBoxVisualType.Default`.
* **Position & Rotation Tracking:** `State_WeaponizedModule_Execution_HitBox` implements `IVirtualTransform`, allowing your visual to query `_hitBox.IVirtualTransform_GetWorldPosition()` and `_hitBox.IVirtualTransform_GetRotation()` in its own update loop until `IHitboxVisual_OnHitboxEnded()` is called.

> [!TIP]
> **Creation Hub Auto-Discovery:** Keeping `GameStatics.M_HIT_BOX_PATH` and `Enum_GameIndexOrders.HitBoxVisual_Data_Index` inside `[CreateAssetMenu]` automatically registers your custom hitbox visual asset with the **Advanced Creation Hub** (`Ctrl + E`).


```csharp
using PixelDot2D.Combat.Enums;
using PixelDot2D.Combat.Interfaces;
using PixelDot2D.Combat.Visuals;
using PixelDot2D.Combat.Weapons.Execution;
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Extensions;
using PixelDot2D.Core.Utility;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Custom HitBox Visual",
    menuName = GameStatics.M_HIT_BOX_PATH + "/[Custom] HitBox Visual",
    order = (int)Enum_GameIndexOrders.HitBoxVisual_Data_Index
)]
public class SO_HitBoxVisual_Custom : Base_SO_HitBoxVisual
{
    #region Fields
    [SerializeField] private CustomHitBoxVisual _visualPrefab = null;
    [SerializeField] private Data_HitBoxVisual_Custom _data = new();
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    //=========================================================================
    public override Enum_HitBoxVisualType GetHitBoxVisualType()
    {
        return Enum_HitBoxVisualType.Default;
    }
    //=========================================================================
    public override IHitboxVisual Init(State_WeaponizedModule_Execution_HitBox hitBox)
    {
        if (_visualPrefab == null)
        {
            return null;
        }

        CustomHitBoxVisual instance = Instantiate(_visualPrefab);
        return instance.Init(hitBox, this);
    }
    #endregion
}

[System.Serializable]
public class Data_HitBoxVisual_Custom : Base_Data_HitBoxVisual
{
    #region Fields
    [SerializeField] private Color _tintColor;
    #endregion

    #region Accessors
    public Color m_TintColor => _tintColor;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public Data_HitBoxVisual_Custom() : base()
    {
        _tintColor = Color.white;
    }
    #endregion
}

public class CustomHitBoxVisual : MonoBehaviour, IHitboxVisual
{
    #region Fields
    private State_WeaponizedModule_Execution_HitBox _hitBox;
    private Data_HitBoxVisual_Custom _data;
    private bool _isActive;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Update()
    {
        if (!_isActive || _hitBox == null)
        {
            return;
        }

        transform.position = _hitBox.IVirtualTransform_GetWorldPosition();
        transform.Rotate2D(_hitBox.IVirtualTransform_GetRotation());
    }
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public IHitboxVisual Init(State_WeaponizedModule_Execution_HitBox hitBox, Base_SO_HitBoxVisual data)
    {
        _hitBox = hitBox;
        _data = data.GetData() as Data_HitBoxVisual_Custom;
        _isActive = true;

        transform.position = _hitBox.IVirtualTransform_GetWorldPosition();
        gameObject.SetActive(true);

        return this;
    }
    //=========================================================================
    public void IHitboxVisual_OnHitboxEnded()
    {
        _isActive = false;
        Destroy(gameObject);
    }
    //=========================================================================
    public void IHitboxVisual_OnSuccessfulDamageDone(Vector2 contactPoint)
    {
    }
    #endregion
}
```

