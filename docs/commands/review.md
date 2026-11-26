# Review a change

Use standalone review when you want feedback on local changes, a commit range,
a branch, or a named code boundary. (If an older installed integration predates
standalone review, refresh it with `zdev skill install <harness> --force` or
use [audit](audit.md) for a bounded inspection.)

## Examples

```text
Use zdev review to check the local changes for area greeting.
```

```text
Use zdev review to check hello.py against the greeting brief.
Report required corrections separately from optional suggestions.
```

## What happens

By default, the agent inspects staged, unstaged, and relevant untracked local
changes, or whichever file, boundary, or commit range you name. It states the
scope up front; if there are no local changes and no other target was named, it
reports that and stops.

A fresh reviewer checks the diff, callers, requirements, naming, and
responsibility boundaries, with substantive findings verified independently
before the report is delivered. Expect a verdict of `PASS zdev-review`,
`FINDINGS zdev-review`, or `BLOCKER zdev-review`, followed by the inspected
scope, locations and consequences, validation, and limitations. Optional
suggestions stay separate from required corrections.

Review is read-only: it works without `.zdev` and makes no edits, tasks,
acceptances, or commits. Naming an area supplies its brief as context without
requiring a ready task.

Use [verify](verify.md) for acceptance checks on the current ready task, or
[implement](implement.md) to carry an authorized task through implementation,
verification, and commit. See
[Review and verification](../review-and-verification.md) and the
[coding guidelines](../coding-guidelines.md) for how these checks relate.
