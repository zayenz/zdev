# Reference

The [Working with zdev guide](areas-and-briefs.md) introduces areas, tasks,
discussion, research, and orchestration before you dive into command details.
For a worked example, try the [tutorial](getting-started.md); to see how to ask
your agent for specific actions, check the [command guide](commands/index.md).
The pages listed here document the underlying commands, file formats, and
coordination rules in detail.

## Terminal commands

The [CLI reference](cli/index.md) has a page for each command, with invocation
examples and options. The `zdev` binary manages planning records and local Git
operations, while planning and agent execution stay in your coding harness (for
example, `zdev next` only selects a ready task rather than launching an
implementation).

| Command | Purpose |
| --- | --- |
| `zdev init` | Initialize the work record and choose its storage policy. |
| `zdev skill` | Install or check a harness integration. |
| `zdev area` | Create, inspect, bind, close, or reopen an area. |
| `zdev tasks` | List, review, and import task bundles. |
| `zdev slice` | Create a short brief for a related increment within an area. |
| `zdev task` | Inspect or update one task and record completion. |
| `zdev status` | Inspect an area's state and branch relationship. |
| `zdev goal` | Inspect continuation state without starting agent work. |
| `zdev next` | Select a ready task without implementing it. |
| `zdev config` | Inspect and change project or worker settings. |
| `zdev check` | Check the planning record for inconsistencies. |
| `zdev work-context` | Collect the current task, branch, and working-tree context. |
| `zdev area rebase` | Start or recover a managed area rebase. |
| `zdev commit` | Commit staged changes, with a stable change ID for project and pull-request records. |
| `zdev change` | Inspect or find a logical change by its stable ID. |
| `zdev research` | Manage local research runs and experiments. |
| `zdev cleanup squash` | Remove a pull-request planning record before squash merge. |
| `zdev shadow` | Inspect, commit, push, integrate, or adopt a shadow record. |

For exact options in your installed version, run:

```sh
zdev --help
zdev area --help
zdev tasks --help
zdev config --help
```

Most inspection commands accept `--format json` for agent use. Complete setup
and task-import examples are in the [user guide](user-guide.md).

## Tasks and workflow

- [Workflow](workflow.md) explains selection, independent verification, completion, change IDs, and recovery.
- [Task format](task-format.md) defines task fields, dependencies, priority, and completion conditions.
- [Area lifecycle](area-lifecycle.md) covers opening and closing objectives.
- [Goal and loop](area-loop.md) describes continuation and when work stops.
- [Derived work](derived-work-handoffs.md) explains follow-up tasks and splits discovered during work.

## Branches and configuration

- [Trunk areas](trunk-area-mode.md) explains how several areas can share project trunk.
- [Configuration](config-command.md) lists settings, scopes, precedence, and change commands.
- [Worker profiles](worker-profiles.md) defines model and harness choices for delegated work.
- [Task complexity](task-complexity-routing.md) explains routine, standard, and advanced task routing.

## Harnesses and research

- [Harness support](user-guide.md#harness-notes) describes what each integration can do.
- [Orchestration](harness-orchestration.md) compares native delegation mechanisms.
- [Harness goals](harness-goals.md) covers continuation limits and recovery.
- [T3 Code](t3-code.md) explains the default coordination across Codex and Claude Code inside T3 Code.
- [Research and experiments](research.md) covers measured runs, budgets, and accepted or discarded candidates.
- [Area reports](area-reports.md) describes reports of completed work.

Upgrade notes for existing installations are in
[Upgrade to 2.3](upgrading-to-2.3.md), [Upgrade to 2.2](upgrading-to-2.2.md),
[Upgrade to 2.1](upgrading-to-2.1.md), and [Upgrade to 2.0](upgrading-to-2.0.md).
Contributor setup and release operations live in the Project section of the
sidebar.
