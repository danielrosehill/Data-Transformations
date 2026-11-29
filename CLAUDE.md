# Data-Transformations (agent notes)

Public plugin `data-transformations`, repo `danielrosehill/Data-Transformations`, created 2026-11-29 by merging
the prompts of `danielrosehill/Data-Utilities-System-Prompts` (archived) into a plugin shaped like
`danielrosehill/Text-Transformations`. Listed in the `danielrosehill` marketplace (`danielrosehill/Claude-Code-Plugins`).
Release tier: **small** (tags `v1.0`, `v1.1`...; `plugin.json` keeps semver for the plugin loader).

- `library/`: the prompts and `index.json`. Edit prompts here; the source repo is frozen.
  Adding or renaming a prompt means updating `index.json` (`count` too) in the same commit.
- Skills reference the library as `${CLAUDE_PLUGIN_ROOT}/library/...`, with `file:data-transformations/library/...`
  as the catalogue fallback. Keep that path stable: other plugins may point at it.
