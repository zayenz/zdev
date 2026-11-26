# Find useful improvements

Use improve for a broad survey of worthwhile work before deciding which
objective deserves an area or which findings to tackle next.

## Examples

```text
Use zdev to improve the code around hello.py, using the greeting brief as
context. Look for correctness and usability problems worth fixing in a small
command-line tool. Recommend only changes whose benefit justifies the effort.
```

```text
Use zdev to improve this repository. Look for a small set of changes
that would make it easier to maintain, and explain their likely benefit.
```

## What happens

The agent inspects the target code, tests, and project conventions, verifies
candidate findings before keeping them, and ranks the useful ones by impact.
Each finding cites a source location, effect, estimated effort, risk,
confidence, and a concise recommendation, keeping product ideas separate from
defects.

Improve stays read-only: it names the inspected scope and any gaps, recommends
a short list of changes, and stops without modifying source files or `.zdev`.
It also works in repositories that have not initialized zdev.

Use [investigate](investigate.md) for a single concrete uncertainty or
[audit](audit.md) for a bounded inspection with formal findings. Any
recommendations you want to act on can feed into an [area brief](explore.md)
and [tasks](tasks.md). See
[coding and review guidance](../workflow.md#coding-and-review-guidance) for the
standards used during inspection.
