# Explore an objective

Use explore (also triggered by "shape" or "wayfind") when you know the outcome
you want but still need to pin down scope, behavior, or validation. It creates
or revises the area's `brief.md`.

## Examples

```text
Use zdev to explore area greeting: add --name to hello.py so that
python hello.py --name Ada prints Hello, Ada! Preserve the default greeting.
Keep the change small and agree on the necessary validation before making tasks.
```

```text
Use zdev to shape area greeting from its existing brief. Add support
for names containing spaces and settle how an empty name should behave.
```

## What happens

The agent reads the relevant code and project guidance, checks what it can from
the repository itself (such as the current default greeting), and asks about
choices that need your judgment (such as how an empty `--name` should behave).

The finished `.zdev/greeting/brief.md` records the observable outcome,
boundaries, settled decisions, open questions, testing level, and validation.
Validation matches the size of the change: existing checks or a focused manual
run are fine when a small script does not warrant a new test framework.

Exploration stops after checking and presenting the brief, leaving you to
[discuss](discuss.md) any open trade-off or [create tasks](tasks.md). If you
want both in one turn, ask to "explore greeting, then create tasks." Edits to
project documentation outside `.zdev` require an explicit request.

See [planning and task creation](../workflow.md#planning-and-task-creation) for
the full workflow and [setup](setup.md) for initializing a repository.
