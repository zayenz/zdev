# Plan one ready task

Use plan when you want to inspect an implementation approach before editing
code. The exact phrase "plan next task with advanced planner" selects this
route even for routine or standard tasks.

## Examples

```text
Use zdev to plan next task with advanced planner in area greeting.
```

```text
Use zdev to plan next task with advanced planner in area greeting.
Focus on compatibility with the current command-line behavior. Do not implement it.
```

## What happens

The agent picks the next ready task and sends a fresh planner the brief, task,
repository guidance, and current checkout context. For `--name`, the plan would
cover where argument parsing belongs, how to preserve the default greeting, and
which checks prove the behavior.

The reply names the task, the proposed approach, likely files, validation, any
open findings, and the planner settings used. Everything stays in the
conversation: source files, `.zdev`, Git state, and task status remain
untouched.

When you follow up with [implement](implement.md), the agent checks that the
task and surrounding code still match before reusing the plan. Asking for the
advanced planner once does not alter the task's stored complexity or change
which models run implementation and verification.

Use [create tasks](tasks.md) to split an objective into tasks in the first
place. See [task complexity routing](../task-complexity-routing.md) and
[worker profiles](../worker-profiles.md) for how planning and worker selection
work.
