---
name: me-remember
description: Choose the right scope and destination for agent memory. Use when saving knowledge or deciding where a memory instruction belongs.
---

## Scope

Choose the source that matches the request. If `~/.agents/AGENTS.md` is assembled, look in `AGENTS.includes` for the configured sources.

- Repository-specific: use the instructions for that repository.
- Shared across projects: use the configured shared guidance source.
- Private and portable: use the private guidance source for that context.
- Machine-specific: use `~/.agents/AGENTS.local.md` if configured. Keep it untracked.

After editing a source, run the configured refresh command.

Ask if the intended scope or configured location is unclear.

Before writing to a repository, check whether the target is tracked or ignored. Treat tracked files as shared and add personal guidance only when the user requests it there. If private repository memory is needed and none exists, create a file ignored locally through `.git/info/exclude`, without changing the repository's shared ignore rules.

## Workflow

1. Identify the scope and target file. Check existing applicable memory and recent changes first. If the requested behavior is already recorded, report where and make no duplicate change.
2. Read the target file. Add only the minimum instruction needed to change behavior. Omit rules already covered and speculative extras. Use a short bullet under an existing heading where one fits.
3. Keep rules reusable and avoid disclosing private work context. If an example helps, generalize it rather than copying details from the conversation.
4. Show the added text in the reply. Commit only when explicitly requested, and follow the user's configured Git workflow. Never stage or commit local-only memory.
