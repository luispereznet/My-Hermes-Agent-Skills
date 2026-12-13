---
name: tell-the-reviewer-what-counts-as-wrong
description: "Make AI document reviews consistent: name the mistakes that matter, give good and bad finding examples, approve the checking plan, and require proof for every finding."
version: 1.0.0
author: "luispereznet"
license: MIT
metadata:
  hermes:
    tags: [review, quality, documents, verification, prompting]
    related_skills: [find-the-evidence-first]
---

# Tell Your AI Reviewer What Counts as Wrong

Ask an AI to review the same document several times and the list of problems can change every run. The fix is to define the job: name the mistakes that matter, show one useful and one useless finding, approve the reviewer's checking plan before it starts, and demand the draft line and source line that prove each finding.

## When to Use

- Reviewing a report, budget memo or contract summary against its source.
- An AI review gave different results on different runs.
- High-stakes documents where every finding must be provable.

## Quick Reference

**Inputs** (ask the user for any that are missing; never guess):

| Input | Placeholder | What it is |
|---|---|---|
| Mistake list | [MISTAKE LIST] | The only mistake types to hunt for, e.g. wrong dates, wrong totals, claims the source does not support. |
| Useful finding example | [USEFUL EXAMPLE] | One example of a finding you would want. |
| Useless finding example | [USELESS EXAMPLE] | One example of a finding you would not want. |
| Draft | [DRAFT] | The document to review. |
| Source | [SOURCE] | The source material the draft must match. |

**Prompt** (fill in the placeholders, then follow it):

~~~text
Review the draft below against the source below.
Hunt only for these mistakes: [MISTAKE LIST].
A useful finding looks like: [USEFUL EXAMPLE]. A useless one looks like: [USELESS EXAMPLE].
First, tell me how you will check each mistake type. Then stop and wait for my OK.
After I approve, list each finding with the draft line and the source line that proves it.
Mark anything you cannot verify as UNSURE. Do not edit the draft.
DRAFT: [DRAFT]
SOURCE: [SOURCE]
~~~

## Procedure

1. Ask the user for the Mistake list, both example findings, the Draft and the Source if any are missing. Never guess them.
2. Write a checking plan: how each mistake type will be checked against the Source.
3. Show the plan and stop. Wait for the user's OK before reviewing.
4. After approval, review only for the listed mistake types.
5. For each finding give the draft line, the source line that proves it, and the mistake type.
6. Mark anything that cannot be verified from the Source as UNSURE. Do not edit the Draft.
7. Suggest a second pass for high-stakes documents, and remind the user to check the important findings themselves.

## Pitfalls

- Reporting style opinions that are not on the Mistake list.
- Findings without a source line as proof.
- Starting the review before the plan is approved.
- Editing the draft instead of reporting.

## Verification

- [ ] The plan was approved before the review started.
- [ ] Every finding cites a draft line and a source line.
- [ ] Only listed mistake types were reported.
- [ ] Unverifiable items are marked UNSURE.

