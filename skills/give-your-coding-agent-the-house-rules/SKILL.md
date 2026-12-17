---
name: give-your-coding-agent-the-house-rules
description: "Point a coding agent at your project's approved components and patterns before it starts, so it reuses them instead of inventing new ones."
version: 1.0.0
author: "luispereznet"
license: MIT
metadata:
  hermes:
    tags: [coding, context, reuse, conventions]
    related_skills: [show-a-good-example-first]
---

# Give Your Coding Agent the House Rules

A coding agent can read a whole repository and still not know which files are the approved ones. Without that guidance it may build a new component from scratch or pull in an outside one, even when an internal version already exists. This skill has you name the approved components, patterns and conventions up front, tell the agent to reuse them, and check the result for anything it reinvented.

## When to Use

- Asking a coding agent to add a feature to an existing project.
- Working in a codebase with established components, styles or conventions.
- Reviewing agent-written code that may have duplicated something already there.

## Quick Reference

**Inputs** (ask the user for any that are missing; never guess):

| Input | Placeholder | What it is |
|---|---|---|
| Approved files | [APPROVED FILES] | The files or folders that hold the approved components, patterns or style rules. |
| Task | [TASK] | The change or feature you want the agent to make. |

**Prompt** (fill in the placeholders, then follow it):

~~~text
Before you start, read the approved components and patterns in [APPROVED FILES]. Reuse them for this task instead of creating new ones: [TASK]. If nothing approved fits, stop and ask me before adding anything new. When you finish, list every existing piece you reused and anything new you added.
~~~

## Procedure

1. Ask the user for the Approved files and the Task if either is missing. Never guess them.
2. Have the agent read the approved components, patterns and conventions before it edits anything.
3. Tell the agent to reuse approved pieces and to stop and ask before adding a new component or dependency.
4. After the change, ask for a list of what was reused and what was newly added.
5. Check each new item: does an approved equivalent already exist? If so, ask the agent to switch to it.

## Pitfalls

- Assuming repository access means the agent knows which files are approved.
- Letting the agent add a new component without asking first.
- Skipping the reuse list, so duplicates slip into review.

## Verification

- [ ] The agent read the approved files before editing.
- [ ] The change reuses approved components where they exist.
- [ ] Every newly added piece was either approved by the user or has no approved equivalent.
