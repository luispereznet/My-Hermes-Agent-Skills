---
name: make-your-coding-agent-prove-its-work
description: "Have a coding agent state how it will verify a change, run an end-to-end flow test plus an always-true rule test, and report real results without editing the tests."
version: 1.0.0
author: "luispereznet"
license: MIT
metadata:
  hermes:
    tags: [coding, testing, verification, end-to-end]
    related_skills: [break-your-code-on-purpose]
---

# Make Your Coding Agent Prove Its Work

An agent saying a change is done is not evidence that it works. This skill asks the agent to explain how it will verify the expected behavior before editing, then run a test of the real user flow and a test of one rule that should always hold. It reports the actual results, may fix failures for a limited number of rounds, and never edits the tests to make them pass.

## When to Use

- Handing a code change to a coding agent.
- You want proof beyond the agent's own summary.
- Replacing or refactoring code that must keep existing behavior.

## Quick Reference

**Inputs** (ask the user for any that are missing; never guess):

| Input | Placeholder | What it is |
|---|---|---|
| Change | [CHANGE] | The change you want made. |
| Expected behavior | [EXPECTED BEHAVIOR] | What should be true after the change. |

**Prompt** (fill in the placeholders, then follow it):

~~~text
Make this change: [CHANGE]. Before editing, tell me how you will verify [EXPECTED BEHAVIOR]. After the change, run an end-to-end test of that flow plus a test of one rule that should always hold, and report the actual results. If a check fails, fix it up to three times, then stop and tell me. Do not edit the tests to make them pass, and flag anything you could not test.
~~~

## Procedure

1. Ask the user for the Change and the Expected behavior if either is missing. Never guess them.
2. Before editing, state how the expected behavior will be verified.
3. Make the change.
4. Run an end-to-end test of the affected user flow and a test of one rule that should always hold.
5. Report the actual results, including failures.
6. If a check fails, fix the code up to three times, then stop and report. Never change the tests to make them pass.
7. List anything that could not be tested.

## Pitfalls

- Accepting 'done' without seeing test output.
- Letting the agent weaken or edit tests so they pass.
- Testing only the happy path and skipping the always-true rule.
- Retrying fixes endlessly instead of stopping after three rounds.

## Verification

- [ ] The verification plan was stated before editing.
- [ ] Both the flow test and the rule test were run and their real results reported.
- [ ] The tests themselves were not changed to pass.
- [ ] Untested areas are listed.
