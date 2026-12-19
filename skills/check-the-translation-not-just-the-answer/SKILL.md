---
name: check-the-translation-not-just-the-answer
description: "Before trusting an answer, have the agent restate the task, list its assumptions and show how it interpreted each requirement, then confirm that reading before acting."
version: 1.0.0
author: "luispereznet"
license: MIT
metadata:
  hermes:
    tags: [requirements, clarification, verification, planning]
    related_skills: [check-the-goal-behind-the-metric]
---

# Check the Translation, Not Just the Answer

A wrong answer often starts with a wrong reading of the request. This skill adds a step before the work: the agent restates the task in its own words, lists the assumptions it is making, and shows how it interprets each requirement. You confirm or correct that reading, and only then does the agent do the task. It catches misunderstandings while they are still cheap to fix.

## When to Use

- Giving an agent a task with several requirements or constraints.
- A request that could reasonably be read in more than one way.
- Work that is costly to redo if the agent misunderstands.

## Quick Reference

**Inputs** (ask the user for any that are missing; never guess):

| Input | Placeholder | What it is |
|---|---|---|
| Task | [TASK] | The task or request you want the agent to carry out. |

**Prompt** (fill in the placeholders, then follow it):

~~~text
Before doing anything, restate this task in your own words: [TASK]. List every requirement you see, how you interpret each one, and any assumptions you are making. Point out anything ambiguous and ask me about it. Wait for my confirmation before you start.
~~~

## Procedure

1. Ask the user for the Task if it is missing. Never guess it.
2. Restate the task in your own words.
3. List each requirement and how you interpret it.
4. List assumptions, and flag anything ambiguous as a question.
5. Wait for the user to confirm or correct the reading.
6. Do the task using the confirmed reading, and note any place where you had to interpret.

## Pitfalls

- Starting the work before the reading is confirmed.
- Restating the task word for word instead of showing your interpretation.
- Hiding assumptions instead of listing them.

## Verification

- [ ] The restatement shows an interpretation, not a copy.
- [ ] Every requirement and assumption is listed.
- [ ] Ambiguities were asked about.
- [ ] The user confirmed the reading before work began.
