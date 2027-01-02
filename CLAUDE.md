# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

This repository is a Claude Code plugin marketplace. It is all JSON and Markdown: there is no build step and no test suite.

## Commands

Validate the marketplace, then a single plugin. Run both, and keep both free of warnings:

```bash
claude plugin validate --strict .
claude plugin validate --strict plugins/<name>
```

Try a plugin from the working tree without installing it:

```bash
claude --plugin-dir plugins/<name>
```

## Structure

- `.claude-plugin/marketplace.json` lists every plugin. `source` paths resolve from the repository root, not from `.claude-plugin/`.
- `plugins/<name>/` is one self-contained plugin. Only `plugin.json` goes in its `.claude-plugin/`; `skills/`, `agents/`, `hooks/hooks.json` and `.mcp.json` sit at the plugin root and are discovered automatically.
- A plugin installed from GitHub is copied into a cache on its own, so it cannot reference files outside its own directory. Hooks and MCP configs must use `${CLAUDE_PLUGIN_ROOT}` for paths.

To add a plugin, create its directory, add an entry to `marketplace.json`, and add a row to the table in `README.md`.

Set `version` only in `plugin.json`, never in the marketplace entry. Users get no update until it changes, so bump it with every change to a plugin.

## Agent team constraints

- Skills refer to a plugin's agents by their namespaced type, e.g. `review-team:security-reviewer`.
- Agent teams are experimental (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`) and unavailable with `-p`, so skills need a fallback to ordinary subagents.
- Agents shipped in a plugin ignore the `permissionMode`, `hooks`, `mcpServers` and `initialPrompt` frontmatter. `skills` frontmatter is not applied when an agent runs as a teammate, so put what a teammate needs in the agent body.
- Teammates cannot spawn teammates, and a session has one team.
