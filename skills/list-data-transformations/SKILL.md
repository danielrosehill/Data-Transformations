---
name: list-data-transformations
description: List the data-transformation prompts - 7 categories with counts, or the prompts in one category. Use on "what data conversions are there", "what can you do with data".
---

# List data transformations

Read `${CLAUDE_PLUGIN_ROOT}/library/index.json` (or `file:data-transformations/library/index.json` through a
catalogue). Do not open the prompt files.

- **No category named:** one table, `Category | Prompts | Examples`, from `index.json`: count per `category`
  and three example `name`s each. Then the total (`count`). Don't list all 30.
- **A category named** (or a keyword like "CSV", "SQL", "schema"): the matching prompts as `slug | name | output | summary`.
- **"Which ones output JSON/CSV/SQL/HTML":** filter on `output`.

End with one line: to use one, ask for it by name (skill `transform-data`).
