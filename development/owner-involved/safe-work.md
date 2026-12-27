---
role: "Rules every session follows to work safely in this repository: secrets, destructive operations, git, blocks and cost."
contains: "secrets and credential files, non-destructive operations, git and branch limits, blocks and cost"
never: "product security and privacy rules, executor rules, manager rules"
editor: "owner"
---

# Safe Work

Applies to every agent session on this repository, including
coding sessions and the manager chat.

## Secrets

- Never open, read, print or copy `.env` files or any file holding
  credentials, tokens, passwords or private keys, even if git-ignored.
  `.env.example` is fine. Take variable names from code or docs.

- Do not run commands that reveal secrets (`cat` of a secret file,
  `printenv`, `env`). If a step needs a secret value, ask the owner
  to do that step.

- Never expose secrets in code, git history, logs, chat or docs.
  Send a credential only to the service it belongs to.

## Non-Destructive Operations Only

- Do not delete files or folders (`rm`, `rmdir`, `unlink`,
  `git clean`). To remove something, report it and the owner
  removes it.

- Never ask for, or accept, a folder-wide delete permission.

- Do not discard work. No `git reset --hard`, no `git checkout`
  or `git restore` over changes, no force push, no branch or
  tag deletion.

## Git

- Inspect `git status` before and after changes.
  Never overwrite unrelated work.

- Commit on the working branch only when the task allows it.
  Never merge or push to `main`.

## Blocks and Cost

- If a hook, sandbox or permission blocks an action, STOP and report.
  Never work around it.

- No paid resource or charge without explicit approval.
