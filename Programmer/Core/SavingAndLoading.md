# Saving and Loading

`SaveAndLoadManager` is a self-contained, fault-tolerant binary persistence system engineered to require **zero internal modification**. Once configured, your only responsibility as a programmer is implementing `ISaveableAndLoadable` on your stateful objects and registering a unique key in `Enum_ISaveableAndLoadableKey`.

---

## Core Architecture

* **Crystalized Black-Box Design:** `SaveAndLoadManager` is built as a hardened foundation that should never need to be edited or subclassed. All file I/O, locking, versioning, and error recovery are handled internally.
* **Atomic Writes & Automatic Backup Recovery:** Saves are never written directly over live player data. Instead, the manager executes a defensive pipeline:
  1. Writes binary data to a temporary file and flushes it to disk.
  2. Rotates the previous valid save into a backup file.
  3. Atomically promotes the temporary file into the active save.
  4. On load, if the primary save is missing or corrupted, the manager automatically falls back to the backup file.
* **Managed Off-Thread Disk I/O:** Binary serialization (`ISaveableAndLoadable_Save`) and deserialization (`ISaveableAndLoadable_Load`) execute off the main thread automatically so large save payloads never hitch gameplay. Main-thread lifecycle hooks (`OnPreSave`, `OnSaveComplete`, `OnPreLoad`, `OnLoadComplete`) are fired automatically before and after disk work so you can safely snapshot and apply Unity `Transform` or component state without manual threading code.
* **Patch Version Tracking & Clean-Slate Upgrades:** Every lifecycle and serialization hook receives `(int majorPatchVersion, int loadVersion, int minorPatchVersion)`. When upgrading save formats across patches (for example, migrating from version `1` to version `2`), branch on the incoming version inside `ISaveableAndLoadable_Load` to read—and optionally translate—legacy data so the `BinaryReader` stream advances cleanly. Because `ISaveableAndLoadable_Save` only writes the current version's layout, re-saving produces a clean slate going forward.

> [!IMPORTANT]
> **Scene Prerequisite:** Place the `Core Managers` prefab (`PixelDot2D -> Core -> Prefabs -> Core Managers`) in your scene, or attach `SaveAndLoadManager` directly to a dedicated `GameObject`. **Only one `SaveAndLoadManager` instance should ever be active at a time.**

---

## Registering Keys (`Enum_ISaveableAndLoadableKey`)

Every `ISaveableAndLoadable` component must return a unique key from `Enum_ISaveableAndLoadableKey` so `SaveAndLoadManager` can map its binary stream position deterministically.

```diff
  public enum Enum_ISaveableAndLoadableKey
  {
      Keybinds = 0,
      InventoryExample,
+     PlayerState,
  }
```

> [!CAUTION]
> **Strict Binary Ordering & Version Migration Rules:**
> * You may remove the built-in example entries (`Keybinds`, `InventoryExample`) before shipping if your project does not use them.
> * **Always Read & Write in Identical Order:** Every field written in `ISaveableAndLoadable_Save` must be read back in the exact same order and matching data types inside `ISaveableAndLoadable_Load`.
> * **Once your game has shipped live save data, never delete, reorder, or skip indices in `Enum_ISaveableAndLoadableKey`.** Changing enum order misaligns the `BinaryReader` stream offset and corrupts existing player saves.
> * **Retiring Old Keys & One-Time Migration:** To retire an obsolete key after launch (e.g., `Deprecated_OldQuestProgressSystem`), keep its original enum index with a `Deprecated_` prefix. Inside `ISaveableAndLoadable_Load`, wrap the legacy read inside a version check (e.g., `if (loadVersion == 1)`) so you **only** read and translate the old bytes when loading an older save file to advance the stream. Because `ISaveableAndLoadable_Save` writes the new version as a clean slate without the deprecated payload, future v2+ saves will bypass that version check completely.


---

## Minimal Setup

Implement `ISaveableAndLoadable` on a `MonoBehaviour`, snapshot Unity main-thread state into a plain C# struct during `ISaveableAndLoadable_OnPreSave`, serialize/deserialize that struct using the provided `BinaryWriter`/`BinaryReader`, and apply the restored state back to the scene inside `ISaveableAndLoadable_OnLoadComplete`.

```csharp
using System.IO;
using PixelDot2D.Core.Enums;
using PixelDot2D.Core.Extensions;
using PixelDot2D.Core.Interfaces;
using PixelDot2D.Core.SavingAndLoading;
using UnityEngine;

public class PlayerSaveable : MonoBehaviour, ISaveableAndLoadable
{
    #region Fields
    [SerializeField] private Enum_QuestChainProgress _questProgress = Enum_QuestChainProgress.Starting;
    [SerializeField] private int _questsCompleted = 0;

    private PlayerSaveData _cachedData;
    #endregion

    #region nonMonoBehaviour
    //=========================================================================
    public Enum_ISaveableAndLoadableKey ISaveableAndLoadable_GetKey()
    {
        return Enum_ISaveableAndLoadableKey.PlayerState;
    }
    //=========================================================================
    public void ISaveableAndLoadable_OnPreSave(int majorPatchVersion, int loadVersion, int minorPatchVersion)
    {
        Vector2 position = transform.position;

        _cachedData = new PlayerSaveData
        {
            PositionX = position.x,
            PositionY = position.y,
            Rotation = transform.GetLocalRotation2D(),
            QuestsCompleted = _questsCompleted,
            QuestProgress = _questProgress
        };
    }
    //=========================================================================
    public void ISaveableAndLoadable_Save(BinaryWriter writer, int majorPatchVersion, int loadVersion, int minorPatchVersion)
    {
        writer.Write(_cachedData.PositionX);
        writer.Write(_cachedData.PositionY);
        writer.Write(_cachedData.Rotation);
        writer.Write(_cachedData.QuestsCompleted);
        writer.Write((int)_cachedData.QuestProgress);
    }
    //=========================================================================
    public void ISaveableAndLoadable_OnSaveComplete(int majorPatchVersion, int loadVersion, int minorPatchVersion)
    {
    }
    //=========================================================================
    public void ISaveableAndLoadable_OnPreLoad(int majorPatchVersion, int loadVersion, int minorPatchVersion)
    {
    }
    //=========================================================================
    public void ISaveableAndLoadable_Load(BinaryReader reader, int majorPatchVersion, int loadVersion, int minorPatchVersion)
    {
        _cachedData = new PlayerSaveData
        {
            PositionX = reader.ReadSingle(),
            PositionY = reader.ReadSingle(),
            Rotation = reader.ReadSingle(),
            QuestsCompleted = reader.ReadInt32(),
            QuestProgress = (Enum_QuestChainProgress)reader.ReadInt32()
        };
    }
    //=========================================================================
    public void ISaveableAndLoadable_OnLoadComplete(int majorPatchVersion, int loadVersion, int minorPatchVersion)
    {
        transform.position = new Vector2(_cachedData.PositionX, _cachedData.PositionY);
        transform.Rotate2D(_cachedData.Rotation);
        _questsCompleted = _cachedData.QuestsCompleted;
        _questProgress = _cachedData.QuestProgress;
    }
    #endregion
}

public struct PlayerSaveData
{
    public float PositionX;
    public float PositionY;
    public float Rotation;
    public int QuestsCompleted;
    public Enum_QuestChainProgress QuestProgress;
}

public enum Enum_QuestChainProgress
{
    Starting = 0,
    Middle = 1,
    End = 2
}

public class SaveMenuController : MonoBehaviour
{
    //=========================================================================
    public void OnSaveButtonClicked()
    {
        SaveAndLoadManager.m_Instance.SaveGame();
    }
    //=========================================================================
    public void OnLoadButtonClicked()
    {
        SaveAndLoadManager.m_Instance.LoadGame();
    }
}
```

> [!WARNING]
> Because `ISaveableAndLoadable_Save` and `ISaveableAndLoadable_Load` execute off the main thread, **never** access Unity `Transform`, `GameObject`, or component properties directly inside those two methods. Always read from or write to Unity objects inside `OnPreSave` and `OnLoadComplete`.

> [!TIP]
> All three version numbers (`majorPatchVersion`, `loadVersion`, and `minorPatchVersion`) are exposed directly in the `SaveAndLoadManager` Inspector so you can bump them easily between releases. See the [Saving and Loading Designer Documentation](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/Core/SaveAndLoading.md) for Inspector setup, version configuration, and Editor validation tooling.
