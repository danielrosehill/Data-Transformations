# Data transformation prompt library

30 system prompts that apply one operation to data you give them: convert between CSV, JSON, SQL, markdown tables
and prose; analyse a dataset; extract data from receipts, screenshots, reviews and text; design database schemas;
generate synthetic data; suggest or produce visualisations. The `transform-data` skill applies them.

## Layout

- `index.json`: one entry per prompt: `slug`, `name`, `category`, `output` (`markdown`, `json`, `html`, `csv`, `sql`),
  `path` (relative to this folder) and a one-line `summary`. Search this file; open a prompt only once you have chosen it.
- `<category>/<slug>.md`: the system prompt. Line 1 is a metadata comment, `<!-- name: ... | category: ... | output: ... -->`;
  the rest is the prompt. The data goes in as the user turn.

Categories: `data-analysis`, `data-conversion`, `data-extraction`, `data-generation`, `data-organization`,
`data-visualization`, `database-helpers`.

## Provenance

Merged on 2026-11-29 from `danielrosehill/Data-Utilities-System-Prompts` (45 prompts plus a README; last commit
2025-04-06; to be archived). Changes made: the source prompts were chat personas written for one named user, so each
kept prompt was rewritten as an instruction applied to the data supplied (the user's name removed, greetings and
interview steps dropped), given a slug and an output type. 15 source prompts were not carried over:

- Persona or advice assistants with no input to transform: `ai_for_data_workloads`, `assistant_ideator_-_data`,
  `data_scientist`, `json_assistance`, `json_response_tester`, `real_time_and_news_data`,
  `context_data_development_helper`, `data_archival_and_preservation`.
- Research or scraping agents that need live web access: `data_scraping_agent`, `data_scraping_-_how_to`,
  `data_source_scout`, `open_access_data_finder`.
- Near-duplicates, merged into a kept prompt: `natural_language_to_csv` (into `text-to-csv`),
  `image_to_markdown_table` (into `screenshot-table-extractor`), `data_visualization_and_storytelling`
  (into `visualization-ideas`).

When a prompt is used through `transform-data`, the skill's rules take precedence: nothing is invented and gaps are
listed as open questions.
