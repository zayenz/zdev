# Continue through an area

Use loop (or "goal" in an active zdev conversation) to work through approved
tasks one verified commit at a time. You can target one area, several named
areas in priority order, or every open area.

## Examples

```text
Use zdev to loop through area greeting until its approved tasks are finished
or a blocker needs my input.
```

```text
Use zdev to set a goal for area greeting: finish its approved tasks,
prioritizing command-line usability.
```

## What happens

After each commit, the agent re-reads the task queue. Tasks marked `afk` come
first, ordered by priority and numeric ID. If you supply a focus (such as
"prioritize command-line usability"), the agent reads all ready tasks and uses
that focus to pick the best fit without bypassing dependencies.

The loop reports each selected task and commit, stopping when the queue is
empty, every remaining open task is blocked on another area, the area is
closed, or a decision or blocker needs your input. Where the harness supports
pausing goals (such as Codex), a confirmed blocker pauses the goal and prints a
`Resume goal:` command so you can continue once it is resolved. Finishing the
queue leaves the area open; an ordinary loop never invents new tasks on its
own.

Continuation depends on the harness. Where native continuation cannot run
safely, the fallback finishes at most one task and hands control back:
`CONTINUE zdev-loop greeting` means more safe work remains for a follow-up
turn (not that a background process is running), `PASS` reports a completed
stop condition, and `BLOCKER` explains what stopped progress.

Running `zdev goal greeting` in the terminal only prints the continuation
context; start the loop from chat. For parallel batches inside a loop, request
[parallel tasks](parallel.md) explicitly; for generating and testing
hypotheses, use [research](research.md). See [area loop](../area-loop.md) for
full harness support and stop rules.
