# Item Requirements

**Item Requirements** (`Base_SO_ItemRequirement`) are reusable ScriptableObject conditions attached to an [Item Blueprint](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/Items/ItemsBlueprint.md) to gate when a character can use a consumable or equip a piece of gear. Because requirements are modular assets, you can reuse the same check—such as requiring a minimum stat threshold or specific passive—across multiple items without duplicating logic.

## Creating an Item Requirement

Press **Ctrl + E** or right-click in the Project window and select **PixelDot2D -> Open Advanced Creation Hub**, then navigate to **Items -> Requirements** to choose from the built-in requirement types.

<img width="1016" height="736" alt="image" src="https://github.com/user-attachments/assets/8add58f5-b1a8-4e9a-9e37-df13412e5861" />


> [!TIP]
> If you used **Macros -> Items -> Bulk Creation -> Build Item Blueprint Matrix**, a dedicated `Requirements` subfolder is already generated for you. You can also inspect pre-made requirement examples under `PixelDot2D -> Items -> SO -> Items`.

## Built-In Item Requirements

### Passive Requirement

Checks whether a character currently has (or does not have) a specific passive ScriptableObject. This is ideal for creating shared item cooldowns without tying cooldown timers directly to individual items—for example, a mana potion can apply a timed *Mana Sickness* passive via a [Passives](https://github.com/PixelDot2D/PixelDot2D-Framework-Documentation/blob/main/Designer/ModularCharacter/Passives.md), while all mana potions require the character **not** to have *Mana Sickness*.

<img width="812" height="330" alt="image" src="https://github.com/user-attachments/assets/4e5d66a5-ada1-48d5-922b-8773d2f37bd1" />

* **Passive Requirement Type:** Determines the check condition:
  * **Must Have:** The character must currently have the specified passive active.
  * **Must Not Have:** The character must not have the specified passive active.
* **Passive:** The target passive ScriptableObject to check for. Because ScriptableObjects are reusable assets, point all related items to a single shared passive asset (such as one *Mana Sickness* passive) rather than creating duplicate passives per item.

---
### Stat Requirement

Checks whether a character's current or maximum stat satisfies a numeric threshold before allowing the item to be used or equipped.

<img width="813" height="497" alt="image" src="https://github.com/user-attachments/assets/f0bda4cc-5022-4306-b8e4-776b9a0a26bd" />

* **Stat Value Type:** Selects which value to evaluate:
  * **Max:** Evaluates the character's maximum stat cap (for example, checking Max Mana before equipping gear that reduces Max Mana).
  * **Current:** Evaluates the character's live, effective stat value—including all active buffs and debuffs. For instance, if a character has a base Move Speed of `10` with an active `-30%` slow passive, the requirement evaluates `7` rather than the raw base value in the Inspector.
* **Comparison Type:** The relational operator used to compare the character's stat against the target **Amount** (such as Greater Than, Greater Than or Equal To, Less Than, Less Than or Equal To, or Equal To).
* **Stat:** The target character stat to evaluate.
* **Amount:** The threshold value that the character's stat is compared against.

> [!WARNING]
> **Avoid Exact `Equal To` Comparisons**
> Because character stats use floating-point numbers and dynamic buff/debuff multipliers, exact equality checks can fail due to tiny floating-point rounding differences. Whenever possible, use **Greater Than or Equal To** or **Less Than or Equal To** instead of **Equal To**.
---


