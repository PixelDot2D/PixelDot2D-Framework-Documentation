# HitScanVisual

> [!NOTE]
> If you wish to dive deeper and read the XML header documentation and implementation details, please inspect `Base_SO_HitScanVisual.cs`, `SO_HitScanVisual_Default.cs`, and `PooledObject_HitScanVisual.cs` directly in your IDE.

`Base_SO_HitScanVisual` serves as a fire-and-forget decoupling gateway between the hitscan physics raycast/boxcast execution layer and your visual beam or tracer rendering. Because a hitscan resolves instantaneously from point A to point B, the execution layer simply passes `startPos`, `endPos`, and `size` into `Init(...)` and lets the visual manage its own fade-out and lifecycle independently.

> [!WARNING]
> **One-Way Data Boundary:** Visual implementations are purely presentational and receive only the resolved raycast endpoints (`startPos`, `endPos`, `size`). Feed all visual styling (colors, widths, fade durations, materials) through your `Base_SO_HitScanVisual` / `Base_Data_HitScanVisual` asset rather than coupling visuals to combat damage logic.

---

## Two Ways to Extend

Because `Base_SO_HitScanVisual.Init(Vector2 startPos, Vector2 endPos, float size)` returns `void` and acts as a standalone factory trigger, you can extend hitscan visuals in two ways depending on your project's architecture:

### Option 1: Standalone Custom Implementation (Custom `.asmdef` / Own Pattern)

Subclass `Base_SO_HitScanVisual` directly inside your own assembly definition and spawn or trigger your own `LineRenderer`, VFX Graph beam, particle trail, or custom object pool inside `Init(Vector2 startPos, Vector2 endPos, float size)`.

* **Ignoring `GetHitScanVisualType()`:** `GetHitScanVisualType()` exists strictly to support the framework's internal state-dictionary pattern (Option 2). If your custom visual does not route through `PooledObject_HitScanVisual`, you can safely ignore this method and return `Enum_HitScanVisualType.Default`.

### Option 2: Framework 3-Tier Pattern (`PooledObject_HitScanVisual`)

Extend the framework's built-in 3-tier triad (`Base_SO_HitScanVisual`, `Base_Data_HitScanVisual`, and `Base_State_HitScanVisual`) to plug directly into `PooledObject_HitScanVisual` and its `LineRenderer` pool:
1. Add a new key to `Enum_HitScanVisualType` (enum keys act as loose-coupling identifiers and can be shared across custom rendering shells).
2. Register your state driver inside `PooledObject_HitScanVisual.InitVisuals()`.
3. Inspect `SO_HitScanVisual_Default`, `Data_HitScanVisual_Default`, and `State_HitScanVisual_Default` for complete built-in reference implementations.

---

## Option 1 Example: Standalone Custom HitScan Visual

When implementing Option 1 outside the framework's `Base_State` hierarchy, your visual class is a standalone `MonoBehaviour` (or pooled object) rather than a `Base_State` subclass. Because `UnwrapData<TData>(...)` is a `protected` helper exclusive to `Base_State`, extract your serialized payload directly via `data.GetData() as Data_HitScanVisual_Custom` inside your visual's `Init(...)` method.



> [!TIP]
> **Creation Hub Auto-Discovery:** Keeping `GameStatics.M_HITSCAN_PATH` and `Enum_GameIndexOrders.HitScanVisual_Data_Index` inside `[CreateAssetMenu]` automatically registers your custom hitscan visual asset with the **Advanced Creation Hub** (`Ctrl + E`).



```csharp
using PixelDot2D.Combat.Enums;
using PixelDot2D.Combat.Visuals;
using PixelDot2D.Core;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Utility;
using UnityEngine;

[CreateAssetMenu
(
    fileName = "Custom HitScan Visual",
    menuName = GameStatics.M_HITSCAN_PATH + "/[Custom] HitScan Visual",
    order = (int)Enum_GameIndexOrders.HitScanVisual_Data_Index
)]
public class SO_HitScanVisual_Custom : Base_SO_HitScanVisual
{
    #region Fields
    [SerializeField] private CustomHitScanVisual _visualPrefab = null;
    [SerializeField] private Data_HitScanVisual_Custom _data = new();
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public override Base_Data_State GetData()
    {
        return _data;
    }
    //=========================================================================
    public override Enum_HitScanVisualType GetHitScanVisualType()
    {
        return Enum_HitScanVisualType.Default;
    }
    //=========================================================================
    public override void Init(Vector2 startPos, Vector2 endPos, float size)
    {
        if (_visualPrefab == null)
        {
            return;
        }

        CustomHitScanVisual instance = Instantiate(_visualPrefab);
        instance.Init(startPos, endPos, size, this);
    }
    #endregion
}

[System.Serializable]
public class Data_HitScanVisual_Custom : Base_Data_HitScanVisual
{
    #region Fields
    [SerializeField] private float _fadeDuration;
    #endregion

    #region Accessors
    public float m_FadeDuration => _fadeDuration;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public Data_HitScanVisual_Custom() : base()
    {
        _fadeDuration = 0.15f;
    }
    #endregion
}

public class CustomHitScanVisual : MonoBehaviour
{
    #region Fields
    [SerializeField] private LineRenderer _lineRenderer = null;

    private Data_HitScanVisual_Custom _data;
    private float _elapsedTime;
    #endregion

    #region MonoBehaviour
    //=========================================================================
    private void Update()
    {
        if (_data == null)
        {
            return;
        }

        _elapsedTime += Time.deltaTime;

        if (_elapsedTime >= _data.m_FadeDuration)
        {
            Destroy(gameObject);
        }
    }
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public void Init(Vector2 startPos, Vector2 endPos, float size, Base_SO_HitScanVisual data)
    {
        _data = data.GetData() as Data_HitScanVisual_Custom;
        _elapsedTime = 0.0f;

        if (_lineRenderer != null)
        {
            _lineRenderer.positionCount = 2;
            _lineRenderer.SetPosition(0, startPos);
            _lineRenderer.SetPosition(1, endPos);
            _lineRenderer.startWidth = size;
            _lineRenderer.endWidth = size;
        }

        transform.position = startPos;
        gameObject.SetActive(true);
    }
    #endregion
}

```

