---
name: review
description: Review a change with a correctness reviewer and a security reviewer working in parallel, then merge their findings.
argument-hint: "[branch, commit range, or path]"
disable-model-invocation: true
---

Review this target: $ARGUMENTS

If no target is given, review the current branch against the repository's default branch, including uncommitted changes. If there is nothing to review, say so and stop.

1. Start two reviewers in parallel, using the agent types `review-team:correctness-reviewer` and `review-team:security-reviewer`. Spawn them as teammates if agent teams are available in this session, otherwise as subagents. Give each one the exact target and the command that shows the diff; they do not see this conversation.
2. Wait for both reports. If they are teammates, have each one check the other's findings and try to disprove them.
3. Open the code for every finding yourself. Drop the ones that do not hold up and merge duplicates.
4. Report the remaining findings, most severe first, each with its `file:line`, the failure, and a suggested fix. Do not change any code unless asked.
