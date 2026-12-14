---
name: find-the-evidence-first
description: "Answer questions about long documents by quoting the relevant passages with locations first, then answering only from those quotes."
version: 1.0.0
author: "luispereznet"
license: MIT
metadata:
  hermes:
    tags: [research, documents, citations, long-context, verification]
    related_skills: [tell-the-reviewer-what-counts-as-wrong]
---

# Find the Evidence Before Answering

An answer about a long report can sound right with nothing behind it. This skill flips the order: the agent first finds and quotes the passages relevant to the question, with their locations, then answers using only those passages, and says so when the evidence is missing. You get a trail you can check.

## When to Use

- Asking questions about a long report, meeting transcript or set of notes.
- You need to verify an answer quickly against the original.
- Any answer you plan to act on or share.

## Quick Reference

**Inputs** (ask the user for any that are missing; never guess):

| Input | Placeholder | What it is |
|---|---|---|
| Material | [MATERIAL] | The report, transcript or notes to answer from. |
| Question | [QUESTION] | The question to answer. |

**Prompt** (fill in the placeholders, then follow it):

~~~text
Using only the material I provided, find the passages relevant to [QUESTION]. Quote them and identify their locations. Then answer the question using those passages. If the evidence is missing or unclear, say so.

MATERIAL: [MATERIAL]
~~~

## Procedure

1. Ask the user for the Material and the Question if either is missing. Never guess them.
2. Find every passage in the Material relevant to the Question.
3. Quote each passage exactly with its location (page, section, timestamp or line).
4. Answer the Question using only those quoted passages, linking each claim to a quote.
5. If the evidence is missing, partial or unclear, say so plainly instead of filling the gap.
6. Remind the user to spot-check the quotes against the original.

## Pitfalls

- Paraphrasing instead of quoting exactly.
- Answering from general knowledge instead of the Material.
- Quoting a passage that does not actually support the claim.
- Hiding missing evidence behind a confident answer.

## Verification

- [ ] Every quote appears word for word in the Material.
- [ ] Every claim in the answer points to a quote.
- [ ] Missing or unclear evidence is stated.
- [ ] The user spot-checked at least the key quotes.

