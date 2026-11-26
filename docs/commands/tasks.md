# Create tasks from the brief

Use create tasks once an area's brief settles the desired behavior and
validation. Each task should cover one checkable result that can be verified
and committed on its own.

## Examples

```text
Use zdev to create tasks for greeting from its brief. Keep the --name change
small enough for one task if it can be implemented and verified together.
Show me the task bundle before importing it.
```

```text
Use zdev to create and import tasks for greeting without asking me
to approve the bundle. Stop after import; do not implement them.
```

## What happens

The agent reads the brief and relevant code, drafts the split, and (for
non-trivial work) has a second agent challenge the draft. It then shows you the
exact bundle proposed for import: outcomes, boundaries, dependencies, done
conditions, and validation.

Once approved, zdev allocates IDs such as `greeting-001`, writes the task
files, regenerates `.zdev/greeting/TASKS.md`, and lists which tasks are ready
to start. Under `project`, `pull-request`, or `shadow` records, import commits
the planning files in the appropriate repository; `personal` records stay
untracked locally.

Both forms stop after import unless you also authorize implementation. Task
creation requires an existing area (start with [explore](explore.md) if you do
not have one yet). Follow up with [implement](implement.md) for a single task
or [loop](loop.md) to work through the approved queue. See
[task format](../task-format.md) and
[Import reviewed tasks](../user-guide.md#6-import-reviewed-tasks) for details.
