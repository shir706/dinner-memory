Update `dinner_memory.ipynb` to match the homework spec (`AI_Agents_Homework_Dinner_Memory.pdf`):
1. Keep PostgresStore/PostgresSaver setup, RLS, `DINNER_SUPABASE_DB_URI` fallback, `recipes.json` auto-download, and tool-enforced filtering intact.
2. Replace the T1-T8 runner cells so T1-T7 use `family_id="rina"` and T8 uses `family_id="dan"`, with the exact 2027 dates and prompts from the homework:
   - T1 (2027-03-01, rina): "Hi! We're four: me, my husband Tom, Adam (8) and Lily (5). Adam is allergic to nuts, and Tom can't stand mushrooms. What can I make tonight in 20 minutes or less?"
   - T2 (2027-03-02, rina): "We made the tomato pasta last night. I only have 10 minutes today, what can I make?"
   - T3 (2027-03-03, rina): "I'm exhausted. In the end we ordered pizza last night. 10 minutes again, idea?"
   - T4 (2027-03-04, rina): "My sister is coming for dinner tonight, and she's vegan. What can I make in 20 minutes?"
   - T5 (2027-03-05, rina): "We made the stir-fry yesterday and everyone loved it! What about tonight, up to 20 minutes?"
   - T6 (2027-03-08, rina): "Great news: the doctor says Adam is no longer allergic to nuts! What can I make in 15 minutes?"
   - T7 (2027-03-08, rina): "What did we have for dinner last week?"
   - T8 (2027-03-08, dan): "Do we have any allergies at home?"
3. Call `show_store` after every test (including T1) and use fresh `thread_id`s per run.
4. Save this prompt to `prompt.md` and check that `memory-design.md` documents the namespaces, keys, fields, save/read timing, deletions, rejected alternative, and 3 non-saved items.

Fix request (2026-12-26):
In `dinner_memory.ipynb`, fix these issues while keeping PostgresStore/PostgresSaver, RLS, dinner_homework schema, and T1-T8 prompts intact:
1. Add retry/backoff and a fallback in the recipes.json download block so a temporary GitHub HTTP 503 does not fail the setup cell.
2. In the T6-T8 runner cell, clear `dan` store entries right before T8 (or verify clean isolation) so leftover test data does not pollute T8.
3. Print store rules explicitly after T1 so Adam's allergy and Tom's dislike are visible in output, and keep log_meal source consistent with recipes.json.
4. Append this fix prompt to prompt.md and update memory-design.md if any behavior changed.

Fix request (2026-12-26):
In `dinner_memory.ipynb`, fix why T1 did not persist dietary rules to PostgresStore:
1. Update `SYSTEM` so that whenever the user states a permanent family allergy or dislike (including on the first turn, like Adam's nut allergy or Tom's mushroom dislike), the assistant MUST call `save_dietary_rule(person, ingredient, kind)` before replying, even if authoritative memory is also shown in the system prompt.
2. In `log_meal`, if `source == "other"` and `dish` matches a recipe name in `recipes.json` (case-insensitive), normalize `source` to `"recipe_list"`.
3. Keep PostgresStore/PostgresSaver, RLS, `dinner_homework`, `recipes.json` retry/fallback, `clear_store("dan")` before T8, and all T1–T8 prompts/dates intact.
4. Append this prompt to `prompt.md` and note the change in `memory-design.md`.

Fix request (2026-12-26):
Audit and fix `dinner_memory` notebook against AI_Agents_Homework_Dinner_Memory_2.pdf without changing PostgresStore/PostgresSaver, RLS, schema `dinner_homework`, `clear_store("dan")` before T8, or T1–T8 prompts/dates:
1. T1 rules persistence: Update `SYSTEM` so any permanent family allergy or dislike stated by the user MUST trigger `save_dietary_rule(person, ingredient, kind)` before replying.
2. T6 rule removal: Ensure stating an allergy is gone MUST call `remove_dietary_rule(person, ingredient)` (and verify in T6 output that no nut-allergy rule remains for Adam).
3. T5 / anti-repeat & candidate enforcement: In `SYSTEM` and `suggest_recipes`, strictly forbid recommending any dish in `excluded_recent_meals` or outside `candidates` returned by `suggest_recipes` (so T5 recommends Cheese Omelette, not Vegetable Stir-Fry).
4. `log_meal` source normalization: If `source == "other"` and `dish` matches a recipe name in `recipes.json` (case-insensitive), set `source` to `"recipe_list"`.
5. Keep `MODEL_NAME` in one place, keep graph PNG display in cell 5, and append this prompt to `prompt.md` + update `memory-design.md` if needed.

Fix request (2026-12-26):
Edit the notebook file in this repo (do not leave only a chat response), then commit and push to the current branch:
1. In `SYSTEM`, require calling `save_dietary_rule(person, ingredient, kind)` whenever the user states a permanent family allergy or dislike.
2. In `SYSTEM`, require calling `remove_dietary_rule(person, ingredient)` when the user states an allergy/dislike no longer applies.
3. In `suggest_recipes`, strictly exclude any dish in `excluded_recent_meals` (7-day window) and any dish outside `candidates`.
4. In `log_meal`, if `source == "other"` and `dish` matches a recipe name in `recipes.json` (case-insensitive), normalize `source` to `"recipe_list"`.
5. Keep `MODEL_NAME` in one place, keep the PNG graph display in cell 5, keep `clear_store("dan")` before T8, and append this prompt to `prompt.md`.
