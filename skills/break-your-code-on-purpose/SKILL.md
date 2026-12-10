---
name: break-your-code-on-purpose
description: "Mutation testing with your agent: break each spec rule on purpose in a disposable copy, run the tests, and report every break they miss."
version: 1.0.0
author: "X Skill Scout (idea via Paolo Perrone, spotted in The Neuron)"
license: MIT
metadata:
  hermes:
    tags: [testing, mutation-testing, quality, agents, verification]
    related_skills: [test-driven-development, systematic-debugging]
---

# Break Your Code on Purpose (Mutation Testing)

A passing test suite only proves that the checks you wrote passed. This skill has the agent break the code on purpose, one spec rule at a time, to find the breaks the tests fail to catch. Programmers call this mutation testing.

## When to Use

- The tests pass but you are not sure they actually check the rules that matter.
- After an agent wrote or changed code and its own tests, before you trust the result.
- Before a release, to find blind spots in a test suite.
- When you have written rules (a spec, README section, or requirements list) and a command that runs the tests.

## Quick Reference

**Inputs** (ask the user for any that are missing; never guess):

| Input | Placeholder | What it is |
|---|---|---|
| Spec file | [SPEC FILE] | Path to the written rules the code must follow (spec, requirements, or README section). |
| Test command | [TEST COMMAND] | The exact command that runs the test suite, e.g. the project's usual test runner command. |

**Prompt** (fill in the placeholders, then follow it):

~~~text
Work in a disposable copy of this project. For each rule in [SPEC FILE], make one small change that breaks it, run [TEST COMMAND], record pass or fail, then undo the change. Do not edit the tests. Report every break the tests missed and how to reproduce it.
~~~

## Procedure

1. Ask the user for the Spec file and Test command if either is missing. Never guess them.
2. Run the Test command once on the untouched project. If it does not pass cleanly, stop and report that first; mutation results mean nothing on a failing suite.
3. Make a disposable copy of the project (a temporary folder or a throwaway branch/worktree). Never mutate the user's working copy.
4. Read the Spec file and list each rule as a short numbered item.
5. For each rule: make one small change that breaks only that rule, run the Test command, record PASS (break missed) or FAIL (break caught), then undo the change before the next rule.
6. Do not edit, skip, or delete any tests while mutating.
7. Report a table: rule, the break you made, tests result, and exact steps to reproduce each missed break.
8. Suggest tests for the misses that matter. After the user (or you, if asked) adds them, rerun the same breaks to confirm they are now caught.
9. Delete the disposable copy when done, or tell the user where it is.

## Pitfalls

- Mutating the real working copy instead of a disposable one.
- Making one change that breaks several rules at once; the result then cannot be traced to a rule.
- Forgetting to undo a break before the next one, so later results are polluted.
- Editing tests to make them pass; that hides exactly the gaps this skill looks for.
- Treating a green suite as proof; rules outside the spec can still slip through, so say so in the report.

## Verification

- [ ] The baseline test run passed before any break.
- [ ] Every rule in the Spec file has exactly one recorded break and result.
- [ ] The original project is unchanged (no diff in the user's working copy).
- [ ] Each missed break has reproduction steps.
- [ ] After new tests are added, rerunning the same breaks shows them caught.

## Source

Idea via Paolo Perrone, spotted in The Neuron (2026-12-08): https://www.theneurondaily.com/p/current-november-19-2026-template-duplicate-dont-replace-1
