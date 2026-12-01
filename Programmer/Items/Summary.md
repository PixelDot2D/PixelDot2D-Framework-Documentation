
---

> [!NOTE]
> **Assembly & Architecture:** Rather than modifying abstract paper concepts in isolation, **Items** operates directly on a **Modular Character** as its functional base. Because of this, **Items** lives in its own `.asmdef` with a one-way dependency chain (`Items` -> `Modular Character` -> `Core`). `Modular Character` knows nothing about `Items` and can be used standalone with `Core`, but `Items` requires `Modular Character`—if you delete `Modular Character`, you must delete `Items` (and **Shared**, which bridges all sub-libraries) as well.


