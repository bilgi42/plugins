---
name: bounded-verify
description: "Stop verify and fix cycles on a PR from repeating work. One full independent verification, then fix rounds and re-checks scoped to the findings, time-boxed, with the cycle count reported to the operator. Use for /bounded-verify, a PR going into its second verify cycle, an owner or verifier about to rerun a long test matrix, or 'why is this taking so long'."
disable-model-invocation: true
---

# Bounded verify

In Claude Code, read [the Claude Code adapter](../../docs/harness/claude-code.md) once per session before you follow this skill. It maps the Cursor names in pstack skills to Claude Code.

A PR gets one full verification. Every later cycle checks only what the last fix round changed. A check that passed stays passed unless the new diff touches its path.

Without these limits, each cycle costs the same as the first. Every owner and every verifier reruns hours of matrices. Each new verifier looks a little wider than the last, finds one more old bug, and that bug starts another full cycle.

This skill adds cycle limits to [Autopilot-full](../poteto-mode/playbooks/autopilot-full.md) and [Shipping](../poteto-mode/playbooks/shipping.md). Step 4 of Autopilot-full already sets how the first verification runs, when a change needs a new full swarm, and what blocks a PR. [worker.md](../poteto-mode/worker.md) already holds each agent to the bar in its kickoff. So the limits below reach an agent only through its brief. Put them there.

## Cycles

A cycle is one round of work and the verification of its head. Cycle 1 is the build and its first verification.

1. **Cycle 1 is the only full check.** Verify the code-ready head per Autopilot-full step 4. The verifier did not write the code, gets the PR and the goal but not the owner's conclusions, and runs the full gate and the live lane.
2. **From cycle 2, the fix round fixes the findings and nothing else.** It proves each fix with a focused run. Then it runs a short smoke of what the fix could touch, which the **blast-radius** skill finds. It does not rerun earlier matrices.
3. **From cycle 2, the verifier checks the round's diff.** The scope is `git diff <last verified head>..<new head>`. The verifier reruns only the checks whose inputs that diff changes.
4. **From cycle 2, only three things FAIL a PR.** They are a regression that the diff caused, lost or corrupted data, and a feature that no longer works for its user. This rule replaces the block rule of Autopilot-full step 4. Before you call a find a regression, run it at the last verified head. If it fails there too, it is not a regression.
5. **Everything else becomes a follow-up issue.** File each pre-existing or non-blocking find with its repro, and give the verdict `PASS+NOTES` with the issue links.
6. **Tell the operator before cycle 3 starts.** Give the cycle count, the hours each cycle took, what each cycle found, and your recommendation. The options are to merge now and file follow-ups, to run one more scoped cycle, or to change the approach.

## Time boxes

Write each box into the brief, with the clock time it ends.

| Who | Box |
| --- | --- |
| Fix-round owner, from cycle 2 | About 3 hours of work after setup. |
| Verifier, from cycle 2 | 1 to 1.5 hours. |
| One item that does not converge | 45 minutes. |

- When a verifier's box ends, it gives its verdict from what it checked and lists what it did not reach. An unchecked item is not a FAIL.
- When one item has not converged after 45 minutes, stop work on it. Write what you tried, what you measured, and the next idea on its issue. Then go on to the next item.

## When fixes keep failing

- **Two failed fix rounds on one premise.** Apply [Attack the Premise](../principle-attack-the-premise/SKILL.md) before a third round. The next brief names the premise and the observation that tests it.
- **A failure that the gate passed.** Find why the gate missed it, for example an input driver that never produces the failing timing. Make the tool that caught it part of the gate, per [Encode Lessons in Structure](../principle-encode-lessons-in-structure/SKILL.md). Keep the tool and a README in a durable place, such as the repository, and name it in every later brief.

## Running the agents

- **Give each parallel agent its own lane.** A lane is the files the agent may write, a port block, a device or VM, and a database. Write the lanes in the plan before you spawn, per [Separate Before Serializing Shared State](../principle-separate-before-serializing-shared-state/SKILL.md).
- **Build slow setup once.** Keep a durable copy of the rig, seed data, or device image with a README. Each agent copies it, so a cleanup that deletes its copy costs one restore, not a rebuild.
- **Run long gates in chunks.** A background task stops when the agent that started it ends its turn. Size each chunk to finish inside one turn, write its result to a file, and skip finished chunks on a rerun, per [Make Operations Idempotent](../principle-make-operations-idempotent/SKILL.md).
- **Wait for a delegate's completion notice.** Don't message a running delegate or read its status to see progress. Check an agent only after it passes its stuck-after time, per Autopilot-full step 6.

## What each brief carries

- **Fix-round brief.** The finding ids with their repros, the time box and its end time, the smoke list, "no full matrix reruns", the 45-minute rule, where to file follow-ups, and the agent's lane.
- **Verifier brief.** The last verified head and the new head, the diff scope, the cycle 2 FAIL rule, the time box and its end time, the gate tools to use, and the agent's lane.

**Reply:** each PR's cycle count, the hours and verdict of each cycle, and the follow-up issues filed, with links.
