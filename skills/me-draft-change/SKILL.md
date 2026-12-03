---
name: me-draft-change
description: Implement the smallest working version of a request, discussion, plan or issue as uncommitted local changes, then provide a concise summary and verification command.
---

## Dependencies

- Git and the project's existing development tools.

## Workflow

1. Use the agreed request and context from the conversation, a plan or an issue, and read the code it touches. If a referenced source is inaccessible, ask for access or its contents. If the intended change remains unclear, ask a focused question. Check the branch and working tree before changing them. If unrelated changes or unpushed work make switching unsafe, ask before switching. Follow the repository's branch instructions.
2. When the user explicitly starts implementation of a linked issue, read its current state and move an unstarted issue to the tracker's in-progress status before editing code. Investigation or drafting alone does not trigger this change. If tracker access fails, report that the status remains unchanged.
   Implement the smallest change that satisfies the agreed request. Never commit.
3. Trim comments, test names, and documentation in the changes. Use the relevant guidance in `me-cleanup-code` if available. Otherwise, remove redundant or stale text using the project conventions.
4. Define what proves the change works. Use the project's actual workflow and existing test resources. Give exact steps, expected results, and who does each step. Run what you can now and state what remains.
5. Summarize what changed, verification results, assumptions, and anything skipped. Include reproducible commands or steps.

## Rules

- Avoid fallbacks, feature gates, compatibility shims and abstractions unless needed for the requested change.
- Add tests for behaviors that need them, using existing fixtures.
- If details are ambiguous, take the simplest reasonable reading and state the assumption. If part is wrong or cannot be completed, say so.
