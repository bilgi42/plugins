---
name: project-goals
description: "Define how success is measured for a whole project and each of its subsystems, with a command that reads each number, then measure again on later runs. Use for /project-goals, starting a project or subsystem, or when nobody can say whether a change helped."
disable-model-invocation: true
---

# Project goals

In Claude Code, read [the Claude Code adapter](../../docs/harness/claude-code.md) once per session before you follow this skill. It maps the Cursor names in pstack skills to Claude Code.

A goal says what success is and how an agent can check it without asking.

Keep the goals in `docs/GOALS.md`, or in the file the project already uses. Add one line to the agent instruction file (`AGENTS.md` or `CLAUDE.md`) that says to read it before choosing or judging work.

## Write them

1. **Start with the project.** Say who it's for and what gets better for them when it works. Three to five goals, in priority order.
2. **Then each subsystem.** Cover the ones whose failure would sink a project goal, and name that goal. If a subsystem serves none, tell the operator. Either a goal is missing or the subsystem isn't needed.
3. **Measure the outcome, not the activity.** Merged PRs, lines, and test counts are activity.
4. **Pair each measure with a guard.** The guard is what a careless push on the number would sacrifice.
5. **Read the number before you write it.** Run the command and record the value and date. If you can't, write `not measured` and what's missing. Never estimate it.

```markdown
### <project or subsystem>: <the outcome, in its user's terms>

- **Status:** proposed | accepted <date>
- **Serves:** <project goal, for a subsystem>
- **Measure:** <one number, or one pass/fail check>
- **Read it:** `<command or query>`
- **Now:** <value, date> | not measured, <what's missing>
- **Target:** <value> | none yet
- **Guard:** <what must not get worse, and the command that reads it>
```

Only the operator accepts a goal, its measure, or its target. A yes to the goal isn't a yes to a target you picked.

## Make them hold

- When no command reads a goal, building that command is the first work the goal creates.
- When a guard is cheap and stable enough, run it in CI, so a regression fails a check before anyone has to notice it.
- Vet performance numbers with the **benchmark-checklist** skill.

## Judge work with them

- Before a change, name the goal it serves. "None" is allowed. Say it.
- After, report the measure and its guard, before and after.
- A change that moves the measure and breaks the guard isn't done. Take the tradeoff to the project's principles, then to the operator.

## Measure again

When the file exists, rerun every `Read it` and update `Now`. Report a command that stopped working as broken, not as unchanged. Never move a target to fit a result. When two readings in a row changed no decision, ask whether the goal still earns its place.

**Reply:** each goal with its value now, its target, and which way it moved, then what isn't measured and what would fix that, then what needs the operator's yes.
