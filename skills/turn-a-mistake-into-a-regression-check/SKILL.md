---
name: turn-a-mistake-into-a-regression-check
description: "Turn an agent's mistake into a saved check for your instructions, change only the instruction that caused it, and rerun the task against the same criteria."
version: 1.0.0
author: "luispereznet"
license: MIT
metadata:
  hermes:
    tags: [instructions, regression, evaluation, improvement]
    related_skills: [tell-the-reviewer-what-counts-as-wrong]
---

# Turn a Mistake Into a Regression Check

Fixing an agent's mistake once does not stop it from coming back. This skill turns each mistake into a saved check: you write down what a good result must contain, keep the failed case as a test, change only the instruction that caused the problem, and rerun the original task against the same criteria. Over time the saved checks show whether your instructions keep working.

## When to Use

- An agent gives a weak or wrong result on a task you repeat.
- You are improving a prompt or instruction and want proof it helped.
- You want a small set of checks that catch old mistakes coming back.

## Quick Reference

**Inputs** (ask the user for any that are missing; never guess):

| Input | Placeholder | What it is |
|---|---|---|
| Task | [TASK] | The task the agent got wrong. |
| Weak result | [WEAK RESULT] | The output that missed the mark. |
| Criteria | [CRITERIA] | What a good result must contain. |

**Prompt** (fill in the placeholders, then follow it):

~~~text
Here is a task and a weak result. Task: [TASK]. Weak result: [WEAK RESULT]. What a good result must contain: [CRITERIA]. Save this failure as a check. Name the instruction that caused the miss and propose the smallest change to only that instruction. Then rerun the original task and compare the new output against the same criteria, including every saved check.
~~~

## Procedure

1. Ask the user for the Task, the Weak result and the Criteria if any are missing. Never guess them.
2. Write down what a good result must contain if the Criteria are not yet clear, and confirm with the user.
3. Save the failed case and its criteria as a check.
4. Name the instruction that caused the miss and change only that instruction, as little as possible.
5. Rerun the original task with the changed instruction.
6. Compare the new output against the same criteria and all previously saved checks.
7. Report which checks pass and which still fail.

## Pitfalls

- Changing several instructions at once, so you cannot tell what helped.
- Judging the rerun by feel instead of the saved criteria.
- Throwing away old checks, so earlier mistakes can return unnoticed.

## Verification

- [ ] The failure is saved as a check with its criteria.
- [ ] Only the instruction that caused the miss was changed.
- [ ] The rerun was compared against the same criteria and older checks.
- [ ] The results are reported check by check.
