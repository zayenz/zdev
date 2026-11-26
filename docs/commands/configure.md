# Configure zdev

Use configure to inspect or update project settings and worker preferences.
Name the area and harness when changing an area profile, or the setting key
when updating a project value.

## Examples

```text
Use zdev to show the Codex execution profile for area greeting.
```

```text
Use zdev to make greeting the default area for this project.
```

## What happens

The agent runs the read or update and reports the new value, without starting
tasks or altering task complexity. Worker preferences control the subagents
used for implementation and verification rather than the model running your
coordinating chat session.

The same operations are available directly from the terminal:

```sh
zdev config show
zdev config get project.default-area
zdev config set project.default-area greeting
zdev area profile greeting codex
```

Project settings belong to the initialized repository, while worker preferences
support global defaults with repository-local overrides. Named profiles can be
chosen for an area, a run, or an individual role (see
[runtime selection](../worker-profiles.md#runtime-selection) for precedence).

Whenever a worker-setting change needs an integration refresh to take effect,
zdev prints the exact `zdev skill install` command rather than overwriting
installed files silently. Changing an area's profile mapping takes effect
without reinstalling.

See the [configuration reference](../config-command.md) for all keys, scopes,
and commands, or [setup](setup.md) to install an integration.
