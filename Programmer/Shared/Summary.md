> [!NOTE]
> **Assembly & Modularity:** **Shared** lives in its own `.asmdef` and bridges every sub-library together (e.g., `CompleteCharacter` implementing interfaces across all modules). Because it references every module, **Shared requires `Core` and all sub-libraries to be present**—if you delete any sub-library from your project, you must delete **Shared** as well.


