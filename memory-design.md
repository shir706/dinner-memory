# Memory Design — What's for Dinner?

## 1. Dietary Rules (Allergies & Dislikes) — Semantic Memory
- **What is it?** Durable dietary restrictions and strong dislikes for family members (e.g., Adam is allergic to nuts; Tom cannot stand mushrooms).
- **Structure:**
  - **Namespace:** `(family_id, "rules")`
  - **Key:** Meaningful deterministic key: `<person>_<ingredient>` (e.g., `adam_nuts`, `tom_mushrooms`)
  - **Value fields:**
    ```json
    {
      "person": "Adam",
      "ingredient": "nuts",
      "kind": "allergy",
      "severity": "high",
      "note": "Adam is allergic to nuts",
      "updated_at": "2027-03-01"
    }
    ```
    (`kind`: `"allergy"` | `"dislike"`)
- **When is it saved?** In the hot path via a tool (`save_dietary_rule`) when the user states a *permanent* family allergy or dislike. Never saved for a one-night guest (e.g., a vegan sister visiting tonight).
- **When is it read?** On every turn by a `recall` node (and directly inside the recipe-filtering tool) so allergies are *always* enforced without relying on the model to remember to search.
- **What happens when it changes?** Because the key is meaningful (`adam_nuts`), saving again overwrites the old value. When a rule is no longer true (e.g., Adam outgrows his nut allergy in T6), the model calls `remove_dietary_rule(person, ingredient)` which executes `store.delete(...)`.

## 2. Meal History (What Was Actually Eaten) — Episodic Memory
- **What is it?** A log of dinners the family *actually ate* (never mere suggestions). Example: Tomato Pasta eaten on March 1, 2027.
- **Structure:**
  - **Namespace:** `(family_id, "meals")`
  - **Key:** Date-based meaningful key: `<YYYY-MM-DD>` (e.g., `2027-03-01`) — or `<YYYY-MM-DD>_<slug>` if multiple entries per day are ever needed.
  - **Value fields:**
    ```json
    {
      "date": "2027-03-01",
      "dish": "Tomato Pasta",
      "source": "recipe_list"
    }
    ```
    (`source`: `"recipe_list"` | `"other"`, e.g., `"pizza"` if saved on March 2)
- **When is it saved?** In the hot path via a tool (`log_meal`) only when the user explicitly confirms what they *ate* (e.g., "We made the tomato pasta last night"). Suggestions made by the bot are never logged automatically.
- **When is it read?**
  - Inside the `suggest_recipes` Python tool on every recipe request, to exclude any dish eaten less than 7 days before `today`.
  - When the user asks about past meals (e.g., T7: "What did we have for dinner last week?").
- **What happens when it changes?** Overwrites the entry for that date if corrected (e.g., "actually we ordered pizza last night"). Old dinners stay in the store for history.

## 3. What We Do NOT Save
1. **Temporary moods or one-off situations** (e.g., "I'm exhausted tonight" in T3) — irrelevant for future dinners.
2. **One-night guest preferences** (e.g., "My sister is coming tonight and she's vegan" in T4) — applies only to the current request's filter, not to the family's permanent rules.
3. **Unaccepted bot suggestions** (e.g., suggesting Cheese Omelette in T2 when they ended up ordering pizza in T3) — only meals *actually eaten* count for the 7-day no-repeat rule.

## 4. Alternative Rejected
- **Rejected approach:** Storing dietary rules as a single free-text list with random UUID keys (like the Brightloop `facts` collection in class).
- **What would go wrong:** Duplicates and contradictions would accumulate (e.g., keeping both "Adam is allergic to nuts" and "Adam is no longer allergic to nuts"), making reliable deletion and automatic deterministic filtering inside the Python recipe tool error-prone and dangerous for allergies.

## Implementation update
- Permanent family allergies and dislikes are saved through `save_dietary_rule` as soon as the user states them, including on the first turn. Existing authoritative memory does not replace that write when the user gives a new or reaffirmed rule.
- `log_meal` normalizes a meal source to `recipe_list` when its dish name matches a `recipes.json` entry case-insensitively, even if the tool was initially called with `source="other"`. Meals outside the recipe file keep `source="other"`.

## Candidate enforcement update
- The `suggest_recipes` tool returns `candidates` only from `recipes.json` after applying permanent dietary rules and the seven-day meal-history exclusion. The assistant must not recommend any `excluded_recent_meals` entry or any dish absent from `candidates`.
- For T5, the Tomato Pasta and Vegetable Stir-Fry are in the recent meal history, so the eligible 20-minute suggestion is Cheese Omelette under the family's saved restrictions.
