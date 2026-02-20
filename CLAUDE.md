# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Claude Code plugin collection (`joshua-plugins`) containing custom skills for Claude. The plugin registry is defined in `.claude-plugin/marketplace.json`. There is no traditional build system, test suite, or linter -- this is a knowledge/skill package composed of Markdown documentation and JSON configuration.

## Architecture

```
.claude-plugin/marketplace.json    # Plugin registry - lists all plugins and their source paths
.claude/settings.local.json        # Local permissions (WebSearch, WebFetch for elastic.co/opster.com)
plugins/
  esql/                            # ES|QL (Elasticsearch Query Language) plugin
    .claude-plugin/plugin.json     # Plugin metadata (name, version, author)
    skills/
      esql-query/                  # Main skill for writing/understanding ES|QL queries
        SKILL.md                   # Skill definition with frontmatter triggers and full syntax reference
        references/
          functions.md             # Function reference by category (aggregation, date/time, string, etc.)
          advanced-patterns.md     # Real-world query patterns (time-series, security, APM, monitoring)
        examples/
          common-queries.esql      # Ready-to-use query templates across 13 use-case categories
```

## How Plugins Work

- `marketplace.json` registers plugins by name and source path. Each plugin has its own `.claude-plugin/plugin.json` with metadata.
- Skills are activated via frontmatter in `SKILL.md` -- the `description` field defines trigger phrases and keywords that cause Claude to load the skill.
- Skill content (SKILL.md, references, examples) is served as context to Claude when the skill activates.

## Adding a New Plugin

1. Create `plugins/<name>/.claude-plugin/plugin.json` with name, version, description, and author.
2. Add skills under `plugins/<name>/skills/<skill-name>/SKILL.md` with YAML frontmatter (`name`, `description`, `version`).
3. Register the plugin in `.claude-plugin/marketplace.json` under the `plugins` array.

## Adding a New Skill to an Existing Plugin

1. Create `plugins/<plugin>/skills/<skill-name>/SKILL.md` with YAML frontmatter.
2. Add supporting files in `references/` and `examples/` subdirectories as needed.
3. The skill is auto-discovered from the plugin directory -- no additional registration required.
