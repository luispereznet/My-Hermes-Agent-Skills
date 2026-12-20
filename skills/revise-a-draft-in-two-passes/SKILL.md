---
name: revise-a-draft-in-two-passes
description: "Edit a draft in two separate passes: first fix structure and content, then fix wording and tone, so each pass has one job."
version: 1.0.0
author: "luispereznet"
license: MIT
metadata:
  hermes:
    tags: [writing, editing, drafts, review]
    related_skills: [check-what-the-fix-deleted, show-a-good-example-first]
---

# Revise a Draft in Two Passes

When an agent edits everything at once, it often polishes sentences while weak structure or missing points stay in place. This skill splits revision into two passes. The first pass looks only at structure, argument and content. The second pass looks only at wording, clarity and tone. You review the result of each pass before moving on.

## When to Use

- Editing a draft, email, post or document with an agent.
- A draft that reads smoothly but feels weak or incomplete.
- When you want to see what changed at each stage.

## Quick Reference

**Inputs** (ask the user for any that are missing; never guess):

| Input | Placeholder | What it is |
|---|---|---|
| Draft | [DRAFT] | The text to revise. |
| Audience and goal | [AUDIENCE AND GOAL] | Who the text is for and what it should achieve. |

**Prompt** (fill in the placeholders, then follow it):

~~~text
Revise this draft for [AUDIENCE AND GOAL] in two separate passes. Pass 1: fix only structure, order, argument and missing or weak content. Show the result and list those changes. Wait for me. Pass 2: fix only wording, clarity and tone, without changing structure or content. Show the result and list those changes.

DRAFT: [DRAFT]
~~~

## Procedure

1. Ask the user for the Draft and the Audience and goal if either is missing. Never guess them.
2. Pass 1: revise only structure, order, argument and content gaps.
3. Show the pass 1 result and a list of the changes, then wait for the user.
4. Pass 2: revise only wording, clarity and tone.
5. Show the pass 2 result and a list of the changes.
6. Compare the final draft with the original and confirm no needed point was lost.

## Pitfalls

- Mixing content and wording changes in one pass.
- Skipping the pause between passes.
- Letting the wording pass quietly change meaning.

## Verification

- [ ] Pass 1 changed only structure and content.
- [ ] Pass 2 changed only wording and tone.
- [ ] The user saw the result of each pass.
- [ ] No needed point from the original is missing.
