

---

## Standalone Architecture

Core lives in its own isolated assembly and has **zero dependencies** on any other part of the framework. Every other sub-library (such as Modular Character, Combat, Items, and Shared) depends on Core, never the reverse.

Because of this structure:
- You can delete every other folder in the framework and keep only **Core**—your project will still compile and run cleanly.
- **Core does not include standalone demo scenes.** Instead, the other sub-libraries act as live, production-ready demonstrations of how a single Core foundation can power everything from complex character movement to multi-layered combat systems.
