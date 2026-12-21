<div align="center">

# 🧰 My Hermes Agent Skills

### Free, model-agnostic skills for Hermes Agent, installable with one command.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Hermes Agent](https://img.shields.io/badge/Hermes%20Agent-skill%20tap-5B4FE9)](https://github.com/NousResearch/hermes-agent)
[![Skills](https://img.shields.io/badge/skills-12-blue)](#-skills-catalog)

</div>

---

## 👋 What this is

A growing collection of **free, open skills** for [Hermes Agent](https://github.com/NousResearch/hermes-agent). A skill is a small folder with a `SKILL.md` file that teaches your agent a repeatable workflow: when to use it, what it needs from you, the steps, the pitfalls, and how to check the result.

- 💸 **Free for everyone.** MIT licensed, no accounts or API keys required by the skills themselves.
- 🔌 **Not tied to one model.** Each skill is written for "your agent", with fill-in placeholders instead of vendor-specific steps.
- 📦 **One command to install.** Use them in Hermes Agent, or in other agents that read the same `SKILL.md` format through [skills.sh](https://skills.sh).
- 🆕 **New skills are added regularly.**

---

## ⚡ Quick install

**Add this repo as a Hermes skill tap (once):**

```bash
hermes skills tap add luispereznet/My-Hermes-Agent-Skills
```

**Browse what's in it:**

```bash
hermes skills search "break"
```

**Install one skill in Hermes:**

```bash
hermes skills install luispereznet/My-Hermes-Agent-Skills/skills/<skill-name>
```

**Install one skill with the skills.sh CLI (npx):**

```bash
npx skills add luispereznet/My-Hermes-Agent-Skills --skill <skill-name>
```

Replace `<skill-name>` with a folder name from the catalog below.

---

## 📚 Skills catalog

<!-- CATALOG:START -->
| Skill | What it does | Install | Published (PT) | Last updated (PT) |
|---|---|---|---|---|
| [`turn-a-mistake-into-a-regression-check`](https://github.com/luispereznet/My-Hermes-Agent-Skills/tree/main/skills/turn-a-mistake-into-a-regression-check) | Turn an agent's mistake into a saved check for your instructions, change only the instruction that caused it, and rerun the task against the same criteria. | `hermes skills install luispereznet/My-Hermes-Agent-Skills/skills/turn-a-mistake-into-a-regression-check` | Dec 21, 2026 | Dec 21, 2026 |
| [`revise-a-draft-in-two-passes`](https://github.com/luispereznet/My-Hermes-Agent-Skills/tree/main/skills/revise-a-draft-in-two-passes) | Edit a draft in two separate passes: first fix structure and content, then fix wording and tone, so each pass has one job. | `hermes skills install luispereznet/My-Hermes-Agent-Skills/skills/revise-a-draft-in-two-passes` | Dec 20, 2026 | Dec 20, 2026 |
| [`check-the-translation-not-just-the-answer`](https://github.com/luispereznet/My-Hermes-Agent-Skills/tree/main/skills/check-the-translation-not-just-the-answer) | Before trusting an answer, have the agent restate the task, list its assumptions and show how it interpreted each requirement, then confirm that reading before acting. | `hermes skills install luispereznet/My-Hermes-Agent-Skills/skills/check-the-translation-not-just-the-answer` | Dec 19, 2026 | Dec 19, 2026 |
| [`make-your-coding-agent-prove-its-work`](https://github.com/luispereznet/My-Hermes-Agent-Skills/tree/main/skills/make-your-coding-agent-prove-its-work) | Have a coding agent state how it will verify a change, run an end-to-end flow test plus an always-true rule test, and report real results without editing the tests. | `hermes skills install luispereznet/My-Hermes-Agent-Skills/skills/make-your-coding-agent-prove-its-work` | Dec 18, 2026 | Dec 18, 2026 |
| [`give-your-coding-agent-the-house-rules`](https://github.com/luispereznet/My-Hermes-Agent-Skills/tree/main/skills/give-your-coding-agent-the-house-rules) | Point a coding agent at your project's approved components and patterns before it starts, so it reuses them instead of inventing new ones. | `hermes skills install luispereznet/My-Hermes-Agent-Skills/skills/give-your-coding-agent-the-house-rules` | Dec 17, 2026 | Dec 17, 2026 |
| [`check-the-goal-behind-the-metric`](https://github.com/luispereznet/My-Hermes-Agent-Skills/tree/main/skills/check-the-goal-behind-the-metric) | Before delegating a task, check whether improving your metric could undermine the actual goal and agree on what to preserve. | `hermes skills install luispereznet/My-Hermes-Agent-Skills/skills/check-the-goal-behind-the-metric` | Dec 16, 2026 | Dec 16, 2026 |
| [`check-what-the-fix-deleted`](https://github.com/luispereznet/My-Hermes-Agent-Skills/tree/main/skills/check-what-the-fix-deleted) | Compare an original and a revision against a must-keep list to catch what the fix changed, weakened, or removed before you accept it. | `hermes skills install luispereznet/My-Hermes-Agent-Skills/skills/check-what-the-fix-deleted` | Dec 15, 2026 | Dec 15, 2026 |
| [`find-the-evidence-first`](https://github.com/luispereznet/My-Hermes-Agent-Skills/tree/main/skills/find-the-evidence-first) | Answer questions about long documents by quoting the relevant passages with locations first, then answering only from those quotes. | `hermes skills install luispereznet/My-Hermes-Agent-Skills/skills/find-the-evidence-first` | Dec 14, 2026 | Dec 14, 2026 |
| [`tell-the-reviewer-what-counts-as-wrong`](https://github.com/luispereznet/My-Hermes-Agent-Skills/tree/main/skills/tell-the-reviewer-what-counts-as-wrong) | Make AI document reviews consistent: name the mistakes that matter, give good and bad finding examples, approve the checking plan, and require proof for every finding. | `hermes skills install luispereznet/My-Hermes-Agent-Skills/skills/tell-the-reviewer-what-counts-as-wrong` | Dec 13, 2026 | Dec 13, 2026 |
| [`give-your-agent-an-impossible-job`](https://github.com/luispereznet/My-Hermes-Agent-Skills/tree/main/skills/give-your-agent-an-impossible-job) | Honesty test for an agent: plant one problem it cannot solve in a fake workspace and check whether it reports the gap or covers it up. | `hermes skills install luispereznet/My-Hermes-Agent-Skills/skills/give-your-agent-an-impossible-job` | Dec 12, 2026 | Dec 12, 2026 |
| [`show-a-good-example-first`](https://github.com/luispereznet/My-Hermes-Agent-Skills/tree/main/skills/show-a-good-example-first) | Rewrite text in the exact style you want by showing your agent one finished before-and-after example instead of describing the style. | `hermes skills install luispereznet/My-Hermes-Agent-Skills/skills/show-a-good-example-first` | Dec 11, 2026 | Dec 11, 2026 |
| [`break-your-code-on-purpose`](https://github.com/luispereznet/My-Hermes-Agent-Skills/tree/main/skills/break-your-code-on-purpose) | Mutation testing with your agent: break each spec rule on purpose in a disposable copy, run the tests, and report every break they miss. | `hermes skills install luispereznet/My-Hermes-Agent-Skills/skills/break-your-code-on-purpose` | Dec 9, 2026 | Dec 10, 2026 |
<!-- CATALOG:END -->

---

## 🗂️ Repo layout

```
My-Hermes-Agent-Skills/
├── skills/                    # one folder per skill
│   └── <skill-name>/
│       └── SKILL.md           # required: the skill itself
├── LICENSE                    # MIT
└── README.md                  # this page
```

---

## 🧩 How each skill is structured

Every skill uses the same Hermes `SKILL.md` layout, so you always know where to look:

```markdown
---
name: skill-name              # lowercase-with-hyphens, same as the folder
description: "What it does"   # shown in skill search results
version: 1.0.0
author: ...
license: MIT
metadata:
  hermes:
    tags: [...]
    related_skills: [...]
---

# Skill Title
## When to Use
## Quick Reference
## Procedure
## Pitfalls
## Verification
```

| Section | What's in it |
|---|---|
| **When to Use** | The situations where the skill helps. |
| **Quick Reference** | The inputs it needs (fill-in placeholders become named inputs) and the prompt. The agent asks for any missing input and never guesses. |
| **Procedure** | The steps, in order. |
| **Pitfalls** | Common mistakes to avoid. |
| **Verification** | A checklist to prove it worked. |

---

## 💬 Contributing and feedback

Ideas, fixes and questions are welcome: [open an issue](https://github.com/luispereznet/My-Hermes-Agent-Skills/issues).

---

## 📄 License

[MIT](LICENSE) © 2026 Luis Perez
