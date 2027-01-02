# review-team

Reviews a change with two agents in parallel, one for correctness and one for security, then merges and checks their findings.

```
/review-team:review [branch, commit range, or path]
```

With no argument it reviews the current branch against the default branch.

The reviewers run as an agent team when agent teams are enabled (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`, interactive sessions only). Otherwise they run as ordinary subagents.
