# Save notes for later

Use notes for an idea, unfinished plan, or collection of research that is not
ready to become tasks yet. Notes live outside the task queue and can exist
before any area does.

## Examples

```text
Use zdev to save a note for a future greeting area: hello.py should accept
--name, but I have not decided how an empty name should behave.
```

```text
Use zdev to list my notes.
```

## What happens

The agent writes a plain file under `.zdev/_notes/` and reports its path,
preserving any open questions. Related documents can live together in a folder
(with subfolders if useful); notes have no required template or task status.

When you are ready to promote a note into an area:

```text
Use zdev to make area greeting from the greeting note.
```

That reads the note and starts [exploration](explore.md), drafting an area
brief while keeping the original note intact by default. Saving or listing
notes stops after reporting the files; making an area stops at the brief unless
you also ask for tasks.

Because notes are ordinary files, there is no `zdev note` CLI subcommand. If
the repository has not been initialized yet, saving the first note runs
[setup](setup.md) first. See the [user guide](../user-guide.md#keep-notes-for-future-work)
for how notes fit alongside areas.
