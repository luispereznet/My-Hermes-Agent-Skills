---
name: show-a-good-example-first
description: "Rewrite text in the exact style you want by showing your agent one finished before-and-after example instead of describing the style."
version: 1.0.0
author: "luispereznet"
license: MIT
metadata:
  hermes:
    tags: [writing, rewriting, few-shot, style, prompting]
    related_skills: []
---

# Show a Good Example First (Few-Shot Rewrite)

Words like "clearer" can mean shorter, friendlier, simpler or more formal, and the model picks one. A single finished example of the before and after you liked teaches the level of detail, length and tone better than any description. This skill rewrites new text by following your example, keeps every fact, and flags gaps instead of filling them.

## When to Use

- You want a rewrite (email, summary, explanation) in a specific style and descriptions keep missing.
- You have one past piece you liked and want new text to match it.
- Translating jargon into plain language for a named audience.

## Quick Reference

**Inputs** (ask the user for any that are missing; never guess):

| Input | Placeholder | What it is |
|---|---|---|
| Audience | [AUDIENCE] | Who the rewritten text is for. |
| Example input | [EXAMPLE INPUT] | An original piece of text. |
| Example output | [EXAMPLE OUTPUT] | Your preferred rewritten version of that original. |
| New text | [NEW TEXT] | The text to rewrite now. |

**Prompt** (fill in the placeholders, then follow it):

~~~text
Use the examples below to learn the level of detail and tone I want. Rewrite the new text for [AUDIENCE]. Preserve all facts and flag anything unclear instead of filling in gaps.
Example input: [EXAMPLE INPUT]
Example output: [EXAMPLE OUTPUT]
New text: [NEW TEXT]
~~~

## Procedure

1. Ask the user for the Audience, Example input, Example output and New text if any are missing. Never guess them or invent an example.
2. Study the example pair: note the length change, reading level, tone, structure and what was simplified or dropped.
3. Rewrite the New text for the Audience following that same pattern.
4. Keep every fact, number, name and date from the New text. Do not add facts.
5. Flag anything unclear in the New text as a question instead of filling the gap.
6. Return the rewrite, then a short list of flags and any place where following the example meant simplifying a detail.

## Pitfalls

- Copying the example's content instead of its style.
- Dropping a condition, number or date because the example was shorter.
- Inventing details to make the text flow.
- Using an example the user does not actually like; ask which version they preferred.

## Verification

- [ ] Every fact in the New text appears in the rewrite.
- [ ] Length and tone are close to the Example output.
- [ ] Unclear points are listed as flags, not guessed.
- [ ] The user checked the rewrite against the original before sending.

