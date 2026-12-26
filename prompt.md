Build the Google Colab notebook for the "What's for Dinner?" homework assignment in this folder (`dinner-memory`), following `memory-design.md`, `recipes.json`, and `starter.py`.

Requirements:
- Use a LangGraph graph (chatbot + tools + graph visualization via `draw_mermaid_png()`).
- Keep the LLM model name in one place and use a low-cost model.
- Load `OPENAI_API_KEY` and `SUPABASE_DB_URI` (Session pooler) from Colab Secrets / environment without hardcoding any keys, passwords, or connection strings.
- Use `PostgresStore` and `PostgresSaver` in Supabase under the `dinner_homework` schema (using `starter.py` helpers: `ask`, `show_store`, `clear_store`) so memories survive a runtime restart.
- Do not use RAG, embeddings, or semantic search.
- Read and filter `recipes.json` in plain Python inside a tool; never paste all recipes into the system prompt and never suggest a dish not in `recipes.json`.
- Enforce allergies/dislikes and the 7-day no-repeat rule (only counting meals actually eaten, never unaccepted suggestions or one-night guest diets).
- Take `family_id` and `today` from the call context (the model never chooses the family).
- Include a test runner cell for `T1`–`T8` (2027 dates, fresh `thread_id` per test, `clear_store` before `T1`, `show_store` after each test, runtime restart between `T5` and `T6`, and `dan` in `T8`).
Final fixes summary:
The notebook explicitly saves and removes permanent family dietary rules, normalizes meal sources for recipe-list dishes, and filters recommendations to safe recipes not eaten in the previous seven days. It retains retry/fallback for recipes.json and isolates Dan's T8 store.
T5 fix: on 2027-03-05, log yesterday's stir-fry as 2027-03-04 and exclude it for seven days; store recipe-matched meal names canonically.
