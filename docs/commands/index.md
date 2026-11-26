# Agent commands

Use these guides when you know what you want done and need the right request
for your coding agent. Each page gives example chat prompts and explains where
that interaction stops.

Zdev exposes two interfaces: the installed skill responds to chat requests such
as `Use zdev to implement the next task in greeting.`, while the `zdev` CLI
runs terminal commands such as `zdev status greeting`. You can run CLI commands
yourself or ask the agent to run them and summarize the output. Agent workflows
go a step further and coordinate planning, implementation, and review—for
example, `zdev goal greeting` only prints continuation context, whereas asking
the agent to loop through `greeting` starts execution.

## Examples

Send requests like these in your coding-agent chat:

```text
Use zdev to explore area greeting: add --name to hello.py so that
python3 hello.py --name Ada prints Hello, Ada! Keep the current default greeting.
```

```text
Use zdev to implement the next task in greeting.
```

For terminal subcommands, see the [CLI reference](../cli/index.md).

## Start with a small objective

The examples across these pages use an area named `greeting` that adds `--name`
to `hello.py`, storing its objective, decisions, and tasks under
`.zdev/greeting/`. If you have not initialized a repository yet, start with
[setup](setup.md).

In a typical flow, [Explore](explore.md) drafts the brief,
[Create tasks](tasks.md) splits the agreed brief into reviewable work, and
[Implement](implement.md) completes and commits one task. You can stop after
any step and resume in a later session.

## Pick the interaction

| What you need | Request guide | Result |
| --- | --- | --- |
| Save an idea for later | [Notes](notes.md) | A note or folder under `.zdev/_notes/` |
| Define the outcome and scope | [Explore](explore.md) | An area brief |
| Challenge an existing brief | [Discuss](discuss.md) | Clearer decisions in the brief |
| Find worthwhile changes | [Improve](improve.md) | Prioritized candidate work |
| Review a change or code boundary | [Review](review.md) | Independently checked feedback |
| Inspect a boundary for defects | [Audit](audit.md) | Independently checked findings |
| Answer one uncertain question | [Investigate](investigate.md) | Evidence and a conclusion |
| Split agreed work | [Create tasks](tasks.md) | A reviewed task bundle and imported tasks |
| Finish one ready task | [Implement](implement.md) | A verified commit |
| Run compatible tasks together | [Parallel](parallel.md) | Separate verified task commits |
| Think through one task first | [Plan](plan.md) | A plan in the conversation |
| Review and verify the current ready task | [Verify](verify.md) | A task review and verification result |
| Continue through approved work | [Loop or goal](loop.md) | One verified commit per completed task |
| Resume interrupted work | [Recover](recover.md) | Resumed work or a precise recovery decision |
| Change settings | [Configure](configure.md) | The requested setting |
| Run measured experiments | [Research](research.md) | Measurements, decisions, and retained lessons |
| Initialize or install | [Setup](setup.md) | A repository record and harness integration |

Name the area whenever a repository has more than one; zdev asks if the choice
is ambiguous. You can also chain steps in one message when you want to waive an
intermediate stop:

```text
Use zdev to create and import tasks for greeting without asking me to approve
the bundle, then implement the first task.
```

That delegates bundle approval and authorizes one implementation, whereas
asking to create tasks alone stops after import. For a full first run, follow
[Your first zdev task](../getting-started.md); for Git rules, verification, and
completion semantics, see the [workflow reference](../workflow.md).

See [Review and verification](../review-and-verification.md) for how standalone
review differs from task verification; both check the
[coding guidelines](../coding-guidelines.md) alongside behavior.
