# Implement one ready task

Use implement when an area has approved tasks and you want one implemented,
independently reviewed and verified, and committed. Inside an active zdev
conversation, "continue" and "next task" select the same route.

## Examples

```text
Use zdev to implement the next task in greeting.
```

```text
Use zdev to implement the next task in greeting in this checkout.
Stop after the verified commit.
```

## What happens

The agent picks the next ready task, reads the brief and task file, and checks
branch safety and local edits. Under the default `workspace.branching` setting
(`on-request`), a single task runs in the current checkout unless you ask for a
branch or worktree (or set `workspace.branching` to `isolated`). Advanced tasks
receive a read-only planning pass before any edit. The implementer makes the
changes and runs the agreed validation.

A separate verifier then reviews the code and verifies the full result and
required validation in a fresh context. Confirmed findings get one correction
pass and a focused recheck. Once verification passes, the coordinator marks the
task done, stages the task's changes, and commits them—adding a
`Zdev-Change-Id` trailer under `project` and `pull-request` records, while
`personal` and `shadow` records keep zdev out of main history.

The report names the task, changed files, validation, verification result, and
commit, and stops there. If the task turns out to need an in-scope split, the
coordinator may commit the updated task graph instead and leave the original
task open. Missing decisions, unsafe Git state, or unresolved required
corrections stop with the work preserved.

Validation stays at the level agreed in the brief and task. Existing local
edits outside the task stay protected; if ownership is unclear and overlaps the
task, the agent stops and asks.

Use [loop](loop.md) to work through the rest of the queue, [plan](plan.md) for
a read-only plan first, or [recover](recover.md) after an interruption. See
[implementation](../workflow.md#implementation) and
[completion and commit](../workflow.md#completion-and-commit) for the full
rules.
