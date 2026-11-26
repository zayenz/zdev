# Review and verification

Review checks whether code meets its requirements and the
[coding guidelines](coding-guidelines.md). Verification applies that same
review to a specific task and confirms the evidence needed to accept it,
combining code review with required validation rather than just running tests.

The three agent commands differ in scope and where they stop:

| Request | What it checks | Where it stops |
| --- | --- | --- |
| [Review](commands/review.md) | Local changes, a commit range, or a named code boundary, optionally with an area brief as context. | Findings or a pass, with no edits or task completion. |
| [Verify](commands/verify.md) | The area's current ready task against its brief, the coding guidelines, and required validation. | A verification result, with no code edits, task completion, or commit. |
| [Implement](commands/implement.md) | One authorized task through implementation and independent review and verification. | A completed task and commit after acceptance, or preserved work and a blocker. |

These are chat requests handled by the installed skill, not `zdev review` or
`zdev verify` CLI subcommands. (If an older integration lacks standalone Review,
refresh it with `zdev skill install <harness> --force`, or use
[Audit](commands/audit.md) for a bounded code inspection.)

## What the agent reports

To verify the current ready task without committing it, ask in chat:

```text
Use zdev to verify result-export-001 in area result-export.
Report the result without changing code or committing it.
```

A fresh verifier reads the brief and task, inspects the diff and affected
callers, and runs the required validation. Any substantive finding is checked
by someone other than its author before it becomes a required correction.

A typical summary looks like:

```text
result-export-001: pass.
Requirements: JSON results, empty results, and default text output checked.
Code review: names and responsibility boundaries fit the existing CLI.
Validation: agreed CLI checks passed.
Task remains open; this request did not authorize completion or a commit.
```

Exact wording varies by harness, but every report should state the inspected
scope, the verdict, the validation run, and any limitation. Required
corrections cite a location and consequence, blockers name the missing decision
or evidence, and optional suggestions stay separate without turning a pass into
a failure.

## How implementation uses the result

Because [Implement](commands/implement.md) already includes independent review
and verification, you do not need separate Review or Verify requests during
ordinary task execution. Both behavior and code quality are checked in the same
acceptance pass.

Confirmed corrections get one correction pass and a focused recheck; anything
still unresolved leaves the task open. Once verification passes, the
coordinator records completion and commits the accepted changes under the
existing implementation request. See the
[feature walkthrough](feature-walkthrough.md) for an end-to-end example and the
[workflow reference](workflow.md#verification) for the full acceptance rules.
