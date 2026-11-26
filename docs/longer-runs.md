# Longer runs and orchestration

Once an area has several approved tasks, a coordinating agent tracks what is
ready, dispatches workers, checks results, and commits accepted changes. That
coordination is what orchestration means in zdev: the area and task files hold
the durable record, while your coding harness supplies the workers and
continuation mechanism.

Terms such as *goal*, *loop*, and *workflow* refer to how a harness keeps work
moving across tasks, rather than separate kinds of planning records.

## Choose what should continue

| What you want | Use |
| --- | --- |
| Complete one ready task and inspect the result | [Implement](commands/implement.md) |
| Continue through one area, several areas, or all open areas | [Goal or loop](commands/loop.md) |
| Work on compatible ready tasks at the same time | [Parallel tasks](commands/parallel.md), standalone or inside a loop |
| Generate and evaluate hypotheses within an experimental scope | [A research run](research-walkthrough.md) |

In an active zdev conversation, asking for a *goal* or a *loop* selects the
same continuation route. After each accepted commit, the loop reads fresh task
state and stops once the approved queue is empty or a blocker requires your
input (where the harness supports it, such as Codex, a confirmed blocker pauses
the goal so you can resume it later). An ordinary loop works only through
approved tasks and never invents new ones when the queue drains; a research run
is what carries authority to propose scoped work within a budget.

Ordinary implement, loop, and parallel routes stop if the next ready task is a
hypothesis. In an area that mixes supporting tasks and hypotheses, use the
research route so both are coordinated together.

## Ask for a run with a clear stopping point

To run through the `evaluation` area's ordinary supporting tasks, ask in chat:

```text
Use zdev to loop through evaluation's approved ordinary tasks. Stop when
they are finished or a blocker needs my input.
```

You can add a focus, such as prioritizing benchmark usability; focus guides
selection among ready tasks without bypassing dependencies or changing the
area's scope.

For compatible tasks, authorize parallel execution and set its limits
explicitly:

```text
Use zdev to loop through evaluation's approved ordinary tasks using
compatible parallel batches. Use at most two task slots and keep the
worktrees for inspection when the run stops.
```

Parallel tasks run in separate source worktrees, while integration,
verification, and accepted commits still proceed one task at a time. Tasks that
touch a shared changing interface or validation resource may still need to run
sequentially even when their declared dependencies are independent.

Every task keeps its agreed validation and independent review and verification
regardless of how the loop starts it.

## How the harness carries the run

Continuation depends on the harness. Codex and Oh My Pi use native goal tools,
Claude Code packages continuation in installed workflows, and inside T3 Code
both Codex and Claude Code coordinate through T3's MCP and visible `/goal` by
default. OpenCode and Pi stop after one task and report `CONTINUE` when more
ready work remains, waiting for another prompt.

The CLI itself is never a background agent service. Running
`zdev goal evaluation` prints the continuation context and condition; starting
actual execution always happens through the installed skill in chat. Check the
[harness support notes](user-guide.md#harness-notes) before relying on
unattended continuation.

## Return to a longer run

Progress reports name the selected task, accepted commit, validation, and any
blocker. You can check the durable state from the terminal at any time:

```sh
zdev status evaluation
zdev tasks list evaluation
```

If a run is interrupted, ask the agent to recover unfinished work before
picking up another task so it can tell apart a partial implementation, a
finished verification, and an incomplete commit. Research recovery likewise
preserves measured evidence and the run's consumed allowance.

When the queue empties, the area stays open until you decide whether the
objective is met, approve more tasks, or close it. For the full rules, see the
[workflow reference](workflow.md), [continuation](area-loop.md), and
[research](research.md).
