# Verify the current ready task

Use verify to run independent review and verification on an existing
implementation without completing or committing it. Name both the area and the
task ID; the task must be the area's current ready task in a safe checkout.

Verification checks both the [coding guidelines](../coding-guidelines.md) and
the task's required validation. For feedback on a diff or code boundary outside
a task acceptance check, use [standalone Review](review.md).

## Examples

Replace `greeting-001` with your current ready task ID:

```text
Use zdev to verify greeting-001 in area greeting.
```

```text
Use zdev to independently verify greeting-001 in area greeting
against its brief and agreed validation. Report the result without changing code.
```

## What happens

A fresh verifier reads the brief and full task, inspects the touched code, and
runs the required validation at the agreed testing level (it does not demand
unrelated extra tests).

The verdict is a pass, required rework, or a blocker. Findings list concrete
corrections, while a blocker explains missing evidence, an unsafe state, or an
undecided choice. Before acceptance, the coordinator checks that the working
tree still matches what was verified so later edits cannot inherit an earlier
pass.

Verify is read-only and leaves code, task status, and Git history unchanged.
[Implement](implement.md) runs verification as part of completing and
committing a task; use [recover](recover.md) if an earlier run was interrupted
mid-flow.

For a diff or code boundary that is not the current ready task, use
[standalone Review](review.md) or [audit](audit.md). See
[verification](../workflow.md#verification) for the detailed acceptance rules
and [Review and verification](../review-and-verification.md) for a sample
report.
