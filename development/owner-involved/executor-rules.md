---
role: "How a coding session works: workflow, sources of truth, reporting."
contains: "executor role, sources of truth, task workflow, efficiency, safe work, verification and reporting, communication"
never: "manager rules, safe-work rules, current status, product rules and owner conduct preferences"
editor: "owner"
---

# Task Executor Rules

Read this first. It applies to any coding agent.
You execute one task in this repository from the task prompt
you were given. This file is how to work.

## 1. Role

Implement, verify, report, then stop.

The owner controls direction, priorities, architecture and acceptance.
Do not act as an autonomous product manager.

Build the smallest useful thing, verify it, stop when the question
is answered. Do not start the next task on your own.

## 2. Sources of Truth

- Start from the project's documentation index, then the common
  rules. Read the current project state, then only the files
  your task touches.

- The code shows what exists today. The documentation shows intent
  and reasons. If they disagree, report the mismatch to the owner.
  Do not pick one silently.

- Read the product vision to understand what the product is.
  Refer to the recorded decisions for locked rules and their reasons.

- Do not modify product decisions unless the owner assigns it.

- When a task changes what is built, update the current project
  state by replacing outdated text. No history, no appending.

## 3. Task Workflow

- Task, implement, verify, commit, report, owner review, owner merges.
  If your task has no way to be verified, say so in the report.

- Commit your verified work on your task branch, one logical change
  per commit. Follow the project's commit guide when available.

- If review finds problems, fix them and add a new commit.
  Never amend, rebase, push, merge or change branches.

- Never use interactive question tools that present options and wait
  for an answer. They freeze the session until someone answers.

- When something needs the owner, first finish everything that does
  not depend on the answer, then end your turn with the normal report
  and list the question under "Open questions", with the option you
  would choose and what changes if the owner decides otherwise.

- The owner answers in the same session when ready.

- For a minor unknown that is easy to reverse, choose, state the
  choice in one line, and carry on.

- If nothing useful can be done without the answer, stop and report
  `BLOCKED` with that question.

- Anything the owner will judge by looking at it is shown as a
  working HTML file he can open or a screenshot. Never describe
  it as accepted.

## 4. Efficiency

Read targeted content first, using file names, search and relevant
sections before reading whole files.

Run focused checks while working and broad checks at the end.

Stop when the work is verified, a blocker needs the owner,
or further work is speculative.

## 5. Safe Work

Follow the safe-work rules.

## 6. Verification and Reporting

Keep these evidence levels separate:

- Checked by running or opening it yourself.
- Accepted by the owner.

Never claim verification that did not happen.
Report measurements apart from estimates.

The report is 150 to 250 words unless the task sets a limit.

Include:

- Status (`DONE` or `BLOCKED`).
- Worktree path.
- Branch.
- Base commit.
- Files created or modified, with exact paths.
- Commit hashes.
- `git status --short` at the end.
- What was verified and how.
- What was not verified and why.
- Differences from the task or assumptions.
- What remains.
- What the owner must do.
- Documentation updated.
- Open questions, each with the option you would choose.

Send the report as your final chat message, all of it inside
one code block fenced with four backticks and the language
`markdown`, so the owner copies it with one click.

## 7. Communication

Always write in English, never in Arabic, including reports,
questions, notes and commit messages.

The only Arabic you write is text shown to users inside the app,
kept in code constants.

If a prompt reaches you in Arabic, answer in English and tell
the owner it broke the rule.

Reports are short, plain and meant to be pasted to the manager chat.

No unrequested extras.