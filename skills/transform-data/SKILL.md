---
name: transform-data
description: Transform data or a file with one of 30 library prompts - CSV/JSON/SQL conversion, dedupe, trends, extraction, schema design, charts. Use on "convert this CSV", "extract from", "analyse this data".
---

# Transform data

Apply one prompt from the library to a piece of data: pasted data, a file, a screenshot, a query, a description.

## Library

`${CLAUDE_PLUGIN_ROOT}/library/`:

- `index.json`: `{"source", "count", "prompts": [...]}`, one entry per prompt with `slug`, `name`, `category`,
  `output` (`markdown`, `json`, `html`, `csv`, `sql`), `path` (relative to `library/`) and a one-line `summary`.
- `<category>/<slug>.md`: the system prompt. Line 1 is a metadata comment; the rest is the prompt.

If the plugin root is not available (skills read through a catalogue rather than installed), read the same
files as `file:data-transformations/library/index.json` and `file:data-transformations/library/<path>`.

## Steps

1. **Input.** Pasted data, or a file path (read it; large files by range). Note where the output should go: a file
   next to the input by default, `<stem>.<slug>.<ext>`, or inline if the input was pasted.
2. **Pick the prompt.** Search `index.json` for the request (`name`, `summary`, `category`). One clear
   match: use it. Two or three plausible: name them in one line and pick the best unless the choice
   changes the result a lot. Open only the chosen `<category>/<slug>.md`, never the whole library.
3. **Apply it.** Use the prompt body as the system instruction and the input as the data it works on. Do it
   yourself by default; if the caller names an external model or script, hand the prompt and input to it. For
   large tabular files, prefer a short script (`uv run`) over reading every row into context.
4. **Write the output.** Extension follows `output` (`json` -> `.json`, `csv` -> `.csv`, `sql` -> `.sql`,
   `html` -> `.html`, otherwise `.md`). Never overwrite the input. Structured outputs must parse: check JSON
   and CSV before reporting.

## Rules

- Never invent data. Every value in the output must trace back to the input. Gaps (missing columns, unreadable
  cells, unknown schema, unstated versions) go in an "Open questions" section or as visible placeholders
  (`null`, empty cell, `N/A`), not into the data.
- These rules override the library prompt where they conflict: some prompts ask the model to guess or assume.
  Don't. Exception: the `data-generation` prompts exist to create fictitious data; use them only when the user
  asks for synthetic data, and label the result as synthetic.
- Keep values exactly as given (casing, number formats, dates); convert only what the prompt asks for.
- Where the input contradicts itself, keep the later value and flag the contradiction.
- Prompts written as interviews ("ask the user which columns") become one-line assumptions plus open questions;
  don't stall on them.
- No prompt fits: write the instruction from the request and use it; say that you did.
- Several transformations of one input are fine; each gets its own file.

## Report

The prompt used (`category/slug`), the output path or the output itself, and any open questions.
