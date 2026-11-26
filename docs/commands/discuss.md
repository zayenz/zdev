# Discuss the brief

Use discuss (or "grill the brief") to stress-test decisions in an existing
brief before splitting it into tasks.

## Examples

```text
Use zdev to discuss the greeting brief. Challenge the --name behavior with
concrete examples, especially empty input and names containing spaces.
Keep the testing effort proportionate to this small script.
```

```text
Use zdev to grill the greeting brief, then create tasks once the
behavior and validation are settled.
```

## What happens

The agent reads the brief and relevant code first, verifies repository facts on
its own, and brings you only the choices about intended behavior or trade-offs.
Questions arrive in small rounds, each with a recommendation and its cost.

As you settle each point, the agent updates `.zdev/greeting/brief.md` with the
decision (for instance, whether `--name ""` is an error) so a later implementer
does not have to reconstruct the conversation.

Discussion ends once no unresolved choice would materially change the objective
or task split, leaving minor implementation details for the task itself. After
presenting the updated brief, it waits unless you chained the next step (for
example, "discuss the greeting brief, then create tasks," which reuses any
prior import authority).

Use [explore](explore.md) if you do not have a brief yet, or
[create tasks](tasks.md) if the brief is already settled. See
[planning and task creation](../workflow.md#planning-and-task-creation) for how
briefs feed into tasks.
