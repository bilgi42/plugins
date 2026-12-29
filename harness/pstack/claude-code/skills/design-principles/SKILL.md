---
name: design-principles
description: "Write, use, and test the durable principles a project decides by, so agents can make its judgment calls without asking. Use for /design-principles, starting a project, or a choice the operator keeps being asked to make."
disable-model-invocation: true
---

# Design principles

In Claude Code, read [the Claude Code adapter](../../docs/harness/claude-code.md) once per session before you follow this skill. It maps the Cursor names in pstack skills to Claude Code.

A design principle settles a choice between two good options the way the operator would. It belongs to one project. The `principle-*` skills cover engineering in any project, so don't copy them in.

Keep the list in `docs/PRINCIPLES.md`, or in the file the project already uses. Add one line to the agent instruction file (`AGENTS.md` or `CLAUDE.md`) that says to read it before a design decision. Agents that never load this skill still see that line.

## Find candidates

1. **Read the record.** Look in design docs, reverts, review comments, closed PRs, and the operator's own messages for choices that went one way for a reason that will come up again. Code shows what happened, not why.
2. **Ask about tradeoffs.** Where the record is thin, ask the operator to pick between two options they could both defend. A new project has no record, so start here. Ask a few at a time, on choices the current work needs.
3. **Drop what decides nothing.** Name a plausible proposal the principle would reject. If you can't, cut it.
4. **Encode what a machine can check.** A rule that a type, lint, or test can enforce goes to the **correct** skill, not this list.

## Write each one

List them in priority order. The higher one wins a conflict. Past about ten, merge or cut.

```markdown
### <the rule, in one sentence>

- **Status:** proposed | accepted <date>
- **Gives up:** <what loses when this wins>
- **Rejects:** <a real or plausible proposal it rules out>
- **Source:** <PR, commit, or the operator's words and date>
```

Only the operator accepts a principle. Silence is not acceptance, and neither is approval of other work. Work that doesn't depend on the answer continues meanwhile.

## Decide with them

- Name the one or two principles that decide the choice, and what each one changed.
- An accepted principle binds. If the work must break one, ask whether this is an exception or the principle is wrong.
- A proposed principle informs. Say that you leaned on a guess.
- When none applies, make the call if it's reversible, and propose the missing principle in your reply.

## Test them

A principle can read well and still decide wrong. Run this once there are a few accepted principles, and again after a batch of edits.

1. Collect about ten past decisions the operator made that no principle cites as its source. Write each as the choice that was open, without the outcome.
2. Give each to a fresh subagent with the principles file and no access to the history. It returns a choice and the principle that decided it, or `not covered`.
3. Compare with what the operator chose. A mismatch means the principle is wrong, vague, or ranked wrong. `not covered` means one is missing.
4. Propose the edits, then rerun the misses together with the decisions that passed.

The result shows which kinds of decision agents can make alone. Report it by kind, with the counts. Recommend handing over a kind only when its decisions matched, and leave the choice to the operator.

**Reply:** the principles added or changed with their status, the ones that need the operator's yes with your recommendation for each, and the test result if you ran it.
