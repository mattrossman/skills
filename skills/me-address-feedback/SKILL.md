---
name: me-address-feedback
description: Work through review feedback on the user's PR. Verify open threads, fix items one at a time, and draft a short reply for each fix. Use when the user asks to go through PR feedback or address review comments.
---

# PR feedback

## Workflow

1. Read the PR's review threads, review bodies, and the user's existing replies (default: current branch). Build the worklist from open threads and explicit requests in review bodies. Skip threads the user already resolved or answered. Skip AI-generated findings marked unverified or presented as optional unless the user asks to investigate them.
2. Verify each worklist item before rating it. Check the code at the PR head, and real data (CI artifacts, traces, rollouts) where the claim is about runtime behavior. Diff against the base branch to tell new issues from existing ones.
3. Show an inventory table, most important first:

   | # | Comment | Verified? | New in this PR? | Priority |

   - Comment: one sentence with a direct link to the inline thread or review body.
   - Verified: ✅ with the evidence (file:line, trace, run), or ⚠️ Plausible when not reproduced.
   - New in this PR: New, Not new (exists on base), or Partly (made stale by this PR).
   - Priority: 🔴 High, 🟠 Medium, 🟡 Low, ⚪ Trivial. Note the reviewer's own blocker/nit label.

   Offer to save the table to the user's daily notes if configured.
4. Work items one at a time, in the user's order. For each one:
   - Explain the issue with proof from a real run or trace where possible, not only code reading.
   - Say what a fix involves and which affected workflows or variants it covers.
   - Wait for the user's approval before changing code unless they already asked you to fix it. "Next #N" means explain, not fix.
   - Then make the minimal fix plus a test that fails on the old code and passes on the new.
   - Show the diff. For runtime changes, rerun the affected workflow and link the result when available.
   - If a full fix needs more than a small diff, or would only cover some cases, propose a follow-up issue instead.
5. Commit and push only when the user asks. Put the destination thread's full URL immediately before each reply draft in a code block. Before sending the handoff, check that every draft has its destination beside it.
6. End each step with what's left in the inventory.

## Replies

- Confirm a fix in one or two sentences. Lead with what changed and link the short commit SHA. For example, "Updated the example to set `option: false` explicitly in [SHORT_SHA](COMMIT_URL)."
- If the thread already makes the fix clear, "Addressed in [SHORT_SHA](COMMIT_URL)." is enough. When verification answers the reviewer's concern, name what you checked and what happened. For example, "I reran the import with an empty file. It now returns a validation error." Link the evidence when available.
- Use a clearly marked commit-link placeholder while the fix is local. If you're unsure how to phrase a reply, check a few of the user's previous replies.
- Say why when declining or deferring, and link the follow-up issue.
- Never post. The user posts the replies.
- For a new comment on a diff line (not a reply), use the `me-draft-review-comment` format: deep link to the line, then the draft.

## Scope

- Out-of-scope findings go into a follow-up issue draft, not this PR.
- Call out incidental fixes (formatting, misplaced comments) as separate commits.
