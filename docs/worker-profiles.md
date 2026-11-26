# Worker profiles

Zdev resolves worker models and effort settings from repository preferences,
user preferences, and built-in defaults. This reference explains the roles,
harness controls, built-in mappings, and overrides.

## Roles

Zdev exposes five worker roles. `implementer` and `verifier` are the standard
defaults. Routine and advanced implementers provide explicit implementation
tiers, and the planner prepares advanced work.

- `routine-implementer` handles authored routine tasks: tightly specified,
  low-risk mechanical work. It may edit only the selected task's exact
  implementation paths and collect narrow read-only evidence. It never performs
  final verification, coordinates lifecycle, stages, commits, or makes product
  decisions. Routine is never inferred or selected by default.
- `implementer` handles normal implementation and uses the standard profile.
- `verifier` independently reads the brief, task, baseline, diff, and relevant
  source; runs required checks; and returns `PASS`, `REWORK`, or `BLOCKER`. It
  needs careful requirement accounting, defect finding, and evidence handling.
  Its main risks are confirmation bias, trusting the implementer's summary, and
  accepting tests as a substitute for inspecting the change.
- `advanced-implementer` handles authored advanced implementation and explicit
  advanced rework.
- `planner` performs read-only advanced-task planning. When omitted, it uses
  the selected profile's `advanced-implementer` row.

The coordinator is not another worker profile. It owns task selection, user
decisions, branch safety, dispatch, rework, completion, and commits. A verifier
must remain a fresh, read-only worker even when both roles use the same model.

## Harness controls

- Codex supports a spawned agent's explicit model and reasoning effort; these
  override the configured subagent defaults. See the [Codex configuration
  reference](https://developers.openai.com/codex/config-reference/) and [Codex
  model guide](https://developers.openai.com/codex/models/).
- Claude Code agent frontmatter accepts `model` and `effort`. A model can be an
  alias, a full ID, or `inherit`; effort supports `low` through `max` when the
  model supports it. Organization allowlists and provider-specific alias
  resolution can substitute or inherit another model with a warning. See
  [Claude Code subagents](https://code.claude.com/docs/en/sub-agents) and [model
  configuration](https://code.claude.com/docs/en/model-config).
- OpenCode agents accept a `provider/model-id`. With no agent model, a subagent
  inherits the invoking primary agent. Extra model options, including the
  documented OpenAI `reasoningEffort` example, are provider-specific; there is
  no portable effort field across providers. See [OpenCode agent
  configuration](https://opencode.ai/docs/agents/).
- Pi accepts `--model provider/id` and `--thinking`, with levels from `off`
  through `max`. Its model metadata can omit, hide, or clamp unsupported
  levels. Zdev's Pi extension exposes the worker profiles and passes each
  resolved model and thinking level to the isolated child process. See [Pi CLI
  model options](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/README.md)
  and [Pi model controls](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/models.md).
- Oh My Pi agent frontmatter accepts a prioritized model list and
  `thinking-level`. A settings override wins over frontmatter, then the parent
  model is the fallback. Unsupported effort is clamped, or the spawn fails when
  no supported level remains. See [Oh My Pi task-agent
  discovery](https://github.com/can1357/oh-my-pi/blob/main/docs/task-agent-discovery.md).

## Built-in mappings

In the `normal` profile, OpenAI implementation roles use GPT-6.1 Sol: `medium`
effort for routine work, `high` for standard implementation and Sol
verification, and `xhigh` for advanced implementation and planning. Task
complexity selects the role within that profile. Codex's explicit `simple`
profile uses GPT-6 Luna for implementation and planning; marking a task
`routine` alone does not switch to Luna.

Claude Code uses Claude Opus 5.5 for every role. In `normal`, routine work uses
`low` effort, standard implementation and verification use `medium`, and
advanced implementation and planning use `high`. The `advanced` profile raises
standard implementation and verification to `high` and advanced implementation
and planning to `xhigh`. No built-in Claude row uses `max`.

Where a harness can address more than one provider, pairing a different model
family for verification may reduce correlated misses. That is a zdev design
choice rather than a benchmark result. T3 orchestration applies the same idea
across harnesses through `t3.verifier-harness`, described under **Runtime
selection**.

| Harness | Routine implementer | Standard implementer | Standard verifier | Advanced implementer |
| --- | --- | --- | --- | --- |
| Codex | `gpt-6.1-sol`, `medium` | `gpt-6.1-sol`, `high` | `gpt-6.1-sol`, `high` | `gpt-6.1-sol`, `xhigh` |
| Claude Code | `claude-opus-5-5`, `low` | `claude-opus-5-5`, `medium` | `claude-opus-5-5`, `medium` | `claude-opus-5-5`, `high` |
| OpenCode | `openai/gpt-6.1-sol`, `medium` | `openai/gpt-6.1-sol`, `high` | `anthropic/claude-opus-5-5`, effort inherited | `openai/gpt-6.1-sol`, `xhigh` |
| Pi | `openai/gpt-6.1-sol`, `medium` | `openai/gpt-6.1-sol`, `high` | `anthropic/claude-opus-5-5`, `low` | `openai/gpt-6.1-sol`, `xhigh` |
| Oh My Pi | `openai/gpt-6.1-sol:medium` | `openai/gpt-6.1-sol:high` | `anthropic/claude-opus-5-5:low` | `openai/gpt-6.1-sol:xhigh` |

The mixed-provider rows assume both providers are configured. A project that
uses a single provider should override both roles explicitly rather than rely
on a hidden substitution.

## Editable override contract

An optional repository file, `.zdev/workers.toml`, overrides the built-in
defaults for project-scoped integration installation. A global
`zdev/workers.toml` under the user's configuration home supplies user-wide
preferences and acts as the fallback for projects without a local row. Worker
preferences stay separate from `.zdev/config.toml` because `.zdev/config.toml`
records project and branch state rather than harness choices. The exact global
path rules are in [Layered zdev configuration](config-command.md).

```toml
schema_version = 1

[codex.implementer]
model = "gpt-6.1-sol"
effort = "low"

[codex.verifier]
inherit = true

[codex.advanced-implementer]
model = "gpt-6.1-sol"
effort = "high"

[opencode.verifier]
model = "anthropic/claude-opus-5-5"
effort = "inherit"
```

Each optional table is named `<harness>.<role>`, using the harness names
`codex`, `claude`, `opencode`, `pi`, `omp`, and `agy` and the five roles above.
A table contains either `inherit = true` or both a non-empty `model` and an
`effort` (`inherit`, `low`, `medium`, `high`, `xhigh`, or `max`). Setting
`inherit = true` omits both controls; setting `effort = "inherit"` sets the
model while omitting the effort control. Because all role tables are optional,
files that define only `implementer` and `verifier` stay valid under schema
version 1.

Resolution is per harness and role:

1. A table in `.zdev/workers.toml` wins.
2. Otherwise a table in the global worker file wins.
3. Otherwise zdev uses the built-in mapping above.
4. If the selected row says `inherit`, or the harness cannot express a built-in
   field, the generated integration omits that field and lets the harness use
   its native value.

Named profiles use strict tables such as
`[profiles.advanced-max.codex.implementer]`. Local named rows override global
rows. A missing role in a named profile falls back to effective `normal`,
except an omitted `planner`, which first checks that profile's
`advanced-implementer`. The built-in named profiles are Codex `advanced` and
`simple` and Claude `advanced`, as listed by `zdev config profile list`; other
harnesses require user-defined named rows.

Use `zdev config profile list`, `show NAME HARNESS`, and `resolve HARNESS ROLE`
to inspect profiles. `set NAME HARNESS ROLE MODEL EFFORT` (or `inherit`) and
`unset` edit one atomic row, and `set-default NAME` and `unset-default` persist
a default (`--global` selects user scope). `resolve` checks `--profile` for a
role first, then `--run-profile`, then the profile configured for the selected
harness by `--area`, then saved local and global defaults, and finally
`normal`, returning the concrete value, origin, and fallback in JSON.

Harness-native policy still applies after generation. A Claude Code environment
override or an Oh My Pi settings override, for example, can supersede agent
frontmatter; zdev reports the settings it supplies, not the model the runtime
ultimately selects.

The parser rejects an unsupported schema version, an unknown harness, role,
key, or effort, an empty model, `inherit` combined with `model` or `effort`,
and any model-effort pair the target adapter cannot express. `zdev skill
install` and `zdev skill check` report the file, table, and value and stop
before publishing integration files; an explicit unsupported value is never
silently dropped.

Zdev validates syntax and adapter capability without contacting a provider, so
it cannot promise that a model is enabled for a given account. If the harness
later rejects or substitutes the model, its native error or warning is
authoritative and zdev performs no automatic model search. Set the row to
`inherit = true` or choose an available model instead. Missing files and
missing tables are normal fallbacks: they use the built-in row, then native
inheritance where the harness has no control for a field.

## Runtime selection

An installed integration resolves a named profile when an interaction or
authorized run starts and freezes the concrete model and effort for every role
the run can use. A preference edit mid-run cannot change workers during
implementation, verification, continuation, recovery, or a parallel batch.
Selection checks a one-off role profile first, then a run profile, then the
area's profile for the current harness, then saved local and global defaults,
and finally `normal`. It calls `zdev config profile resolve` directly without
rewriting configuration or reinstalling integrations.

Codex and Claude Code support the exact request `"plan next task with advanced
planner"` as a read-only route. It selects and snapshots one ready task,
resolves `advanced` for that planner step alone, returns the validated plan and
concrete planner settings, and stops before implementation, lifecycle changes,
or Git work. Claude's native workflow passes the resolved model and effort to
the planner call. OpenCode, Pi, and Oh My Pi use the same frozen dispatch
specification: Pi passes each concrete selection to its child process, while
OpenCode and Oh My Pi select a matching installed profile-qualified native
agent. Their `zdev-plan` entrypoints stop after one read-only planner.

Under [T3 orchestration](t3-code.md), the coordinator also chooses which
harness runs the verifier role for task verification, standalone review, audit,
and task-bundle challenge. A harness or model named in the user's request wins.
Otherwise the coordinator reads `zdev config get t3.verifier-harness` (default
`codex`): when a single Codex instance is available, a Claude Code coordinator
dispatches verifiers to Codex with the Codex verifier profile (`gpt-6.1-sol`,
`high` in `normal`). Set the key to `claude` to prefer Claude Code, or to
`inherit` to keep verifiers on the coordinator's own provider. If the preferred
harness has no available instance or does not advertise the resolved model, the
coordinator uses its own provider and states the fallback at dispatch. Planners
and implementers stay on the coordinator's provider unless the request names
another target. Native harness routes do not read this key.

Claude's executable task workflows obtain one admitted dispatch specification
at the start of a run containing the concrete five-role map. Planning,
implementation, rework, escalation, and independent verification all use that
frozen map even if a preference file changes later. Coordination helpers use a
fixed Claude Opus 5.5 at low effort. A new workflow run resolves again without
rewriting worker configuration or installed files.
