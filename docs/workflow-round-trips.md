# Work-context snapshots and workflow calls

`zdev work-context` collects the selected task, branch status, and Git changes
in one read-only command. Workflows store that result for worker handoffs and
compare it with fresh state before acting.

## Work-context output

`zdev work-context <area> --format json` classifies the complete goal
projection first. A closed area returns this branch-independent object without
collecting status or Git evidence:

```json
{
  "area": "<area>",
  "goal": {"<complete goal projection>": "<nested JSON value>"},
  "lifecycle": "closed",
  "queue": "empty|exhausted",
  "schema_version": 1,
  "task_id": null
}
```

An open area then obtains status and returns these keys in stable order:

```json
{
  "area": "<area>",
  "git_diff": "<complete stdout, possibly empty>",
  "git_diff_cached": "<complete stdout, possibly empty>",
  "git_status": "<complete stdout, possibly empty>",
  "git_untracked": {"<path>": {"kind": "file", "hash": "<Git blob hash>"}},
  "goal": {"<complete goal projection>": "<nested JSON value>"},
  "head": "<full lowercase commit ID>",
  "lifecycle": "open",
  "queue": "empty|ready|exhausted",
  "schema_version": 1,
  "stale_advisory": false,
  "status": {"<complete status projection>": "<nested JSON value>"},
  "task_id": null
}
```

`task_id` is a JSON string for `ready` and `null` otherwise. The nested `goal`
and `status` values are full JSON objects rather than JSON-encoded strings.
Open work fails closed unless area, lifecycle, queue, task ID, `HEAD`, and
branch safety agree exactly: ready work requires `task_work.safe == true`,
`status.next == goal.task.id == task_id`, and a boolean `stale_advisory`; open
no-work requires safe task work and both task projections to be `null`. Invalid
or blocked task graphs fail as errors. Closed validation still checks the task
records and lifecycle through `goal`, without requiring a checkout, branch
status, or clean working tree.

The command collects `goal`, `status`, `HEAD`, and Git changes sequentially, so
concurrent writes remain possible; this is not an atomic filesystem snapshot.
Unless `--store` is passed, nothing is saved to disk. Zdev invokes Git directly
(`git rev-parse HEAD`, `git status --short --untracked-files=all`, `git diff
--cached`, and `git diff`) without a shell. `HEAD` must be a full lowercase
commit ID, and the other stdout strings are preserved verbatim (with empty
stdout represented as `""`). A spawn failure, nonzero exit, non-UTF-8 output,
or status, goal, or Git parse error fails the command without emitting partial
JSON.

An optional storage transport writes those exact pretty-JSON stdout bytes,
including the trailing newline, under the path resolved by `git rev-parse
--git-path zdev/work-context/<area>/<snapshot>.json`:

```sh
zdev work-context <area> --store --format json
zdev work-context <area> --show <snapshot> --format json
zdev work-context <area> --compare <snapshot> --format json
```

`--store` returns compact routing fields: area, opaque ID, path, lifecycle,
queue, task ID, `HEAD`, complexity, and stale advisory when present. `--show`
validates and reproduces the stored document. `--compare` validates it,
collects a fresh `work-context`, and returns a compact boolean without echoing
either document; differing values are a normal comparison result rather than an
error. Missing, corrupt, or cross-area snapshot files fail as errors. Stored
files are immutable and content-addressed for active baseline and verification
handoffs, with no current pointer, approval step, or cleanup UI.

The `git_untracked` map records unfiltered Git blob hashes for regular files
and `{"kind": "symlink", "target": "<link target>"}` for symlinks, including
dangling links, without staging files or writing Git objects. Older open
snapshots lacking this map stay readable and compare unequal to fresh state.
Untracked nested repositories record their `HEAD` (`null` before the first
commit), status, binary-capable diffs, and their own `git_untracked` map.
Ignored files stay outside the snapshot.

Initialized tracked submodules must have no local tracked or untracked changes.
Capture and comparison reject dirty submodules because the parent diff does not
identify their working-tree contents. Clean submodule commit pointer changes
stay part of the parent Git evidence even when local Git configuration ignores
submodules.

Stored context keeps worker handoffs small. Before making a later decision,
collect fresh context or run `--compare` to check for drift. Workers receive
the opaque locator and load the immutable context with `--show` only when they
need it. Verifier `PASS` and completion both rely on this stored transport.

Coordinators store `work-context` for selection, ownership, implementation, and
rework. Immediately before each verifier, coordination stores the
pre-validation context, validates its compact routing fields, and passes only
the locator. The verifier loads that snapshot with `--show` and runs
validation, after which coordination parses the four semantic response fields
and runs `--compare`. Completion receives only that opaque ID and runs one more
compact `--compare` before mutating anything. Neither handoff passes raw Git
strings, and no worker-supplied locator or identity is trusted.

## Workflow call counts

Executable Claude workflow probes count seven agent calls for an ordinary
successful implementation, four for an explicit verification with no findings,
and fourteen for an implementation that requires one substantive correction
before passing. Those counts include profile resolution and helper agents for
snapshot collection, comparison, and completion, and exclude task-specific
reads, validation commands, provider-internal turns, and optional advanced
planning; they are call counts, not latency measurements.

A substantive finding adds one fresh checking verifier and one post-check
snapshot comparison before the accepted result drives rework or completion. The
checker reads the supplied snapshot and cited code without repeating the whole
review or its validation. Prompt-driven harnesses may instead let the
independent coordinator inspect the findings directly. Zero findings and valid
mechanical validation-write markers add no checker.

A closed or open no-work implementation stops after one `work-context` call. A
single-task implementation stops at the verified commit without collecting
unused post-commit context, whereas an explicit continuation or area loop
collects fresh `work-context` to decide whether to dispatch another task.

## Small Claude audits

When `lenses` is absent or empty, Claude starts one fresh verifier under the
public audit contract. A valid result with substantive findings goes to a
different fresh verifier for a bounded evidence check, while a clean result
needs no extra reviewer.

An audit with explicit lenses runs one worker per lens and, if any findings are
reported, one fresh verifier to check the combined findings. When every lens
passes, the workflow merges their coverage and evidence without starting
another worker. Missing or blocked lens reports leave the audit incomplete.

## Ready tasks after import

Successful import JSON includes a deterministic `ready` task-ID array covering
the area's complete post-import ready frontier (not just IDs from the imported
bundle) in stable numeric task order, computed from the same validated graph
used to render `TASKS.md`. The workflow still runs `zdev check` after
publication, so it does not need a separate `tasks list` call.

The full flow is review, approval, import, and `zdev check`: three zdev
processes and three coordinator turns, with approval as a separate user turn.

A successful import cannot produce an empty ready list because it adds open
work to a finite acyclic graph, leaving at least one task ready. Review
validation, commit rollback, and the post-import check still apply.

## Worker handoffs

Claude's task workflow keeps only the latest implementation result. Each fresh
verifier receives the expected area, task, and `HEAD`, the latest accepted
implementation or rework envelope as a locator, and the coordinator-stored
snapshot rather than raw Git output. After rework, the replacement envelope
supersedes the earlier one.

The completion agent receives only the verifier-approved snapshot ID, without
implementation envelopes, a second copy of the verifier `PASS`, inline
coordinator context, or raw Git evidence. Every independent verification,
post-validation comparison, completion, and commit gate stays in place.

## Verification snapshots

Immediately before dispatch, coordination creates and validates one immutable
pre-validation `work-context` snapshot. The verifier inspects it with `--show`,
runs validation, and returns `verdict`, `summary`, `findings`, and
`escalation`. Afterward coordination runs `--compare`, rejects a changed-state
`PASS`, and builds the compatible nine-key public result with generated
evidence `work_context_snapshot: W<16-lowercase-hex>` plus any stale advisory
and the summary's validation conclusions.

Completion receives only that snapshot ID and runs one fresh `--compare` before
`task done`, staging, or committing. A `false` comparison or missing, corrupt,
cross-area, or malformed evidence blocks before mutation. Direct inline Git
evidence is never serialized through verifier or completion prompts.

## Checks that remain separate

- Do not let the verifier choose or echo the snapshot identity. Coordination
  admits it at dispatch, the verifier resolves it independently, and
  coordination compares it afterward.
- Do not reuse a pre-write goal or Git snapshot after implementation or rework.
  Fresh task identity and ownership are the point of those gates.
- Do not fold `task done`, staging, staged-diff approval, and commit into one
  opaque finish command; that would obscure the mutation boundary and make
  recovery or user-owned staged changes harder to preserve.
- Do not skip post-validation Git evidence, because a passing validation
  command can still write generated files.
- Do not retry malformed worker envelopes or commit failures automatically;
  both require inspection before continuing.
- Do not cache status, goal, branch ancestry, approval, or Git evidence across
  turns. Saving a few process calls is not worth hidden mutable workflow state.
- Do not drop post-import `zdev check` merely because import validates its own
  writes; the broader published-area check verifies the whole area state.
