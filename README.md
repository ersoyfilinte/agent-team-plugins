# agent-team-plugins

A [Claude Code](https://code.claude.com/docs) plugin marketplace for working with agent teams.

## Install

```
/plugin marketplace add ersoyfilinte/agent-team-plugins
/plugin install review-team@agent-team-plugins
```

## Plugins

| Plugin | What it does |
| --- | --- |
| [review-team](plugins/review-team) | Reviews a change with a correctness reviewer and a security reviewer in parallel |

Agent teams are experimental and off by default. Set `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` to enable them.
