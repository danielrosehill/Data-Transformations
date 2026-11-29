---
name: complementary-plugins
description: List and install the plugins that complement data-transformations, such as text-transformations, get-toony and document-to-markdown. Use on "what goes with this plugin", "related plugins".
---

# Complementary plugins

Plugins that feed data to `data-transformations` or transform it in their own way.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `text-transformations` | `danielrosehill` | 206 prompts that turn text into emails, minutes, plans, structured data and more | https://github.com/danielrosehill/Text-Transformations |
| `get-toony` | `danielrosehill` | Re-encodes JSON, CSV and YAML as TOON, a compact format that uses about 40% fewer tokens in LLM context | https://github.com/danielrosehill/Claude-Get-Toony-Plugin |
| `document-to-markdown` | `danielrosehill` | PDFs to clean Markdown, chunked, with embedded tables extracted to CSV | https://github.com/danielrosehill/document-to-markdown-plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install text-transformations@danielrosehill
   claude plugins install get-toony@danielrosehill
   claude plugins install document-to-markdown@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- document-to-markdown gets tables out of PDFs as CSV; data-transformations then converts, analyses or reshapes them.
- get-toony shrinks JSON or CSV output before it goes into an LLM prompt.
- text-transformations covers prose; this plugin covers data.
