---
name: empirical-research
description: "Decide whether a new ask or idea is worth doing: check it against the project's principles, goals, and skills, then run the cheapest test that could prove it wrong. Use for /empirical-research, 'should we do X', 'is this idea any good', or a borrowed technique nobody has tried here."
disable-model-invocation: true
---

# Empirical research

Answer "should we do this?" with something you ran.

## 1. State the claim

Rewrite the ask as a claim that can fail: this change moves this measure for these users, and doesn't break this guard. Doing nothing is always one of the options.

## 2. Check it against what's settled

Read the project's principles and goals, by default `docs/PRINCIPLES.md` and `docs/GOALS.md`. Then read its skills, past research notes, and reverts. The idea may already exist here, or have failed here.

- An accepted principle rules it out → the answer is no. Name the principle and stop. If the case against the principle is strong, say so, and let the operator decide.
- It moves no goal → say so. That is a reason to say no, or a sign that a goal is missing.
- No principles or goals exist → judge by the outcome the ask states, and say that nothing agreed covers it. Offer **design-principles** or **project-goals**. Don't write them here.

## 3. Set the bar first

Before running anything, write down the result that means yes, the result that means no, and a limit on time or cost. If every result leads to the same answer, skip the test and give the answer.

## 4. Run the cheapest test that could say no

Aim at the riskiest assumption. Stop at the first of these that settles it:

1. Read data, logs, or source that already exist.
2. Measure how things work today.
3. Prototype only the risky part, per the [Prototype playbook](../poteto-mode/playbooks/prototype.md), in a scratch copy.
4. Run today's version and the change on the same inputs. For a prompt, skill, or model change, use the [Eval playbook](../poteto-mode/playbooks/eval.md).

- A post, a doc, or another project gives you a claim, not evidence. Test the part your answer rests on, on this project.
- A test that failed to run is evidence for nothing.
- Before you accept a yes, try once to break it with the input most likely to, or beat it with a cheaper alternative.

## 5. Answer

- **Yes:** it met the bar and survived the attempt to break it.
- **No:** it missed the bar, or a principle rules it out. Name a cheaper fix if the problem is real.
- **Not yet:** name the missing fact and the cheapest way to get it.

If what's left is taste, strategy, or appetite for risk, give the evidence and your recommendation, and ask. Never ask the operator a question that a test could answer.

Save a short note where the project keeps them, by default `docs/research/<date>-<slug>.md`, with the claim, the bar, the commands, the results, and the answer. A no is worth saving most, because it stops the idea from being researched again. When the evidence contradicts a principle or goal, propose the edit in your reply.

A yes doesn't authorize the build unless the operator already asked for it. Remove the scratch work.

**Reply:** the answer first, then the principle or goal that decided it, the bar you set, what you ran and saw, how you tried to break it, and what you didn't check.
