# Data Transformations

30 system prompts that apply one operation to data you give them: convert between CSV, JSON, SQL, markdown tables
and prose, analyse a dataset, extract data from receipts, screenshots and text, design database schemas, generate
synthetic data, and suggest or produce visualisations. Agent skills search the index and load one prompt at a time.

Works as a Claude Code plugin and as plain skills for any agent that reads `SKILL.md` files.

## Skills

- `transform-data`: apply a library prompt to pasted data or a file, writing `<stem>.<slug>.<ext>` next to it.
  Nothing is invented; gaps become open questions.
- `list-data-transformations`: categories with counts, or the prompts in one category or output format.
- `complementary-plugins`: list and install related plugins.

## Library

`library/index.json` has one entry per prompt (`slug`, `name`, `category`, `output`, `path`, `summary`);
`library/<category>/<slug>.md` is the prompt. Layout and provenance: [library/README.md](library/README.md).

| Category | Prompts |
|---|---:|
| data-conversion | 9 |
| data-analysis | 6 |
| data-extraction | 5 |
| database-helpers | 5 |
| data-generation | 2 |
| data-visualization | 2 |
| data-organization | 1 |

Other tools can read the library directly: it is plain Markdown plus one JSON index.

## Installation

```bash
claude plugins marketplace add danielrosehill/Claude-Code-Plugins
claude plugins install data-transformations@danielrosehill
```

## Source

Merged from [Data-Utilities-System-Prompts](https://github.com/danielrosehill/Data-Utilities-System-Prompts) (archived).
The source prompts were chat personas; they were rewritten as apply-to-input prompts, and 15 were not carried over
(see [library/README.md](library/README.md)).

## Complementary plugins

- [`text-transformations`](https://github.com/danielrosehill/Text-Transformations): the same idea for prose.
- [`get-toony`](https://github.com/danielrosehill/Claude-Get-Toony-Plugin): compact TOON encoding of JSON/CSV/YAML.
- [`document-to-markdown`](https://github.com/danielrosehill/document-to-markdown-plugin): PDFs to Markdown and CSV tables.

## License

MIT
