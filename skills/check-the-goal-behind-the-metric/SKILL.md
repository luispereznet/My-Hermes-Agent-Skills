---
name: check-the-goal-behind-the-metric
description: "Before delegating a task, check whether improving your metric could undermine the actual goal and agree on what to preserve."
version: 1.0.0
author: "luispereznet"
license: MIT
metadata:
  hermes:
    tags: [delegation, metrics, verification]
    related_skills: [check-what-the-fix-deleted]
---

# Check the Goal Behind the Metric

A metric is evidence about an outcome, not the outcome itself. Agree on how to tell if a better number would mask a worse result before handing the work to an agent.

## When to Use

- You are delegating a task with a target such as word count, speed, or completion rate.
- A task can meet its target while losing something the recipient needs.

## Quick Reference

**Inputs** (ask the user for any that are missing; never guess):

| Input | Placeholder | What it is |
|---|---|---|
| Goal | [GOAL] | The outcome you want and who it should help. |
| Metric | [METRIC] | The observable measure you intend to use and its target, if any. |

**Prompt** (fill in the placeholders, then follow it):

~~~text
My goal is [GOAL] and my metric is [METRIC]. Before starting, list up to three ways improving the metric could undermine the goal. Suggest a checklist of things to preserve, then wait for my approval before you start the task.
~~~

## Procedure

1. Ask for the goal or metric if either is missing. Never guess.
2. Restate the outcome and the measurement on separate lines. Treat the metric as a signal, not as a replacement for the outcome.
3. Describe up to three plausible cases where the metric could improve without advancing the goal.
4. Translate those cases into observable checks. For a shorter brief, for example, require that its recommendation, caveats, and deadline survive.
5. Wait for the user's approval of the checklist before doing the task. Ask for any missing task materials at that point.
6. After the task, report the metric separately from the checklist results. Point to evidence for each check and label anything you cannot verify.

## Pitfalls

- Treating a higher score as a pass even when a required constraint fails.
- Inventing extra requirements instead of asking the user to confirm the checklist.
- Choosing checks that cannot be verified against the original materials or the final output.

## Verification

- [ ] The goal and metric are stated separately.
- [ ] The checklist covers plausible ways the metric could improve at the expense of the goal.
- [ ] The user approved the checklist before the task began.
- [ ] The final report gives a metric result and evidence for each preservation check separately.
