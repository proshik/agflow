---
name: orchestration
description: Use when assigning, supervising or integrating development work across separate sessions or subagents.
---

# Orchestration

The parent session owns assignments, shared resources, dependencies and
integration. Each worker owns the implementation and checks assigned to it.
Name who can publish and carry forward the user's authorization limits.

## Assign

Give each worker the agreed outcome, worktree and branch, owned and excluded
paths, acceptance checks and applicable budgets or action limits. Name the
integration owner. Use absolute worktree paths when workers share the parent's
starting directory. Read-only helpers can inspect the same checkout.

Give concurrent writers separate worktrees. If they must share a worktree,
run them in sequence with explicit file ownership. Sequence dependent changes
such as an interface and its callers. Keep decisions about shared environments,
credentials and locks with the parent.

## Supervise and integrate

Use completion events or bounded waits. When a turn ends, inspect the report
and verify the branch, diff and required checks before integrating. Check the
current branch state before sending instructions because the user can also
direct a worker in its own session.

Send follow-ups to the same worker and worktree. Surface worker questions to
the user and identify the session awaiting input. When a result is ready,
integrate it or advance its dependencies. Check coupled changes together
before reporting completion.

## Guild

Read `guild instructions parallel`, `guild instructions worktrees` and
`guild help` for current commands. Pass the agreed assignment as a file and
select the harness explicitly. Confirm both that the worktree exists and that
the worker started. A worker waiting for user input, or a closed or exited
session, needs inspection before the parent can report a result.
