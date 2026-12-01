
> [!NOTE]
> **Assembly & Modularity:** **Combat** lives in its own isolated `.asmdef` and depends **only on Core** (`Core` has zero knowledge of `Combat`). If you only need `Combat`, you can safely delete the other sub-libraries from your project. However, because **Shared** bridges every sub-library together, removing any sub-library requires deleting the **Shared** folder as well.
