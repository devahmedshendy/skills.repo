---
role: "How the manager writes a task prompt."
contains: "prompt format, model choice, prompt structure, report request"
never: "executor rules, safe-work rules, manager rules"
editor: "owner"
---

# How to Write a Task Prompt

Read before writing any prompt.

The owner runs each prompt in a separate session and pastes
the report back.

Replace, do not append. Body maximum 100 lines.

## Before the Prompt

State the recommended model, the effort, the size (small, medium,
large), and whether the owner should open a new session or continue
a previous one.

Open a new session by default. Continue only when the work builds
directly on that session.

State your model and effort recommendation and the reason in
one line. The owner decides.

## Prompt Structure

Prompts are in English, complete and copy-paste ready.
Never use "as above" or "like the previous task".

One task, one role. A task changes one kind of file (tooling,
one kind of document, code). If it needs two, split it.

Use the following sections in this order.

### 1. TASK

One sentence describing the task and the role.

### 2. WHY

The context and the owner decisions the session must not reopen.

Name the repository files that apply.
State only what is specific to this task.

### 3. STRICT RULES

Executor rules and safe-work rules always apply.
Do not repeat them.

List only what is specific to this task:

- The exact files the task may edit or create.
- Anything the owner restricts for this task, for example
  "do not run the script".

### 4. STEPS

Numbered and concrete.

### 5. CHECKS

What to verify and how, including what is not run.

### 6. REPORT

The word limit and any extra items.

The standard content of a report is defined in the verification
and reporting section of the executor rules.

Do not repeat it in the prompt.

The executor follows the task workflow defined in the executor
rules for commits. The owner reviews the commit and merges it.

## Documentation

A task that touches a feature tells the session to update that
feature's documentation and the current project state by replacing
outdated text, and to list the changed documents in the report.