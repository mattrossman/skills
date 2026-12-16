---
name: me-address-feedback
description: Work through review feedback on the user's PR. Verify open threads, fix items one at a time, and draft a short reply for each fix. Use when the user asks to go through PR feedback or address review comments.
---

# PR feedback

## Workflow

1. Read the PR's review threads, review bodies, and the user's existing replies (default: current branch). Build the worklist from open threads and explicit requests in review bodies. Skip threads the user already resolved or answered. Skip AI-generated findings marked unverified or presented as optional unless the user asks to investigate them.
2. Verify each worklist item before rating it. Check the code at the PR head, and real data (CI artifacts, traces, rollouts) where the claim is about runtime behavior. Diff against the base branch to tell new issues from existing ones.
3. Present one item at a time, in the user's order or most important first. If the user asks for an inventory, show each item's source, verification, whether it is new in the PR, and priority. Keep reply drafts with the individual item.
4. Explain the current comment, link its thread or review body, and show the evidence and proposed diff. Note whether the issue is new in the PR and whether the reviewer called it a blocker or a nit. You may investigate other items and prepare uncommitted fixes when asked to address feedback. When asked only to explain, wait before editing. Make the smallest fix and verify it against the original failure. For runtime changes, rerun the affected workflow and link the result when available. Propose a follow-up if the fix needs a larger change.
5. Commit or push only when the user explicitly asks. Include only the items they approved. After pushing, include the current item's complete copy-ready reply with the actual commit SHA in the same response as the push result. Say how many items remain and wait for the user before presenting the next one.

## Replies

- Put the destination's direct URL immediately before the fenced reply. Use one or two sentences. Lead with what changed and use the short commit SHA as a GitHub autolink. If the fix is already clear from the thread, "Addressed in SHORT_SHA." is enough. Include what you verified if it answers the reviewer's concern.
- If the user asks for a draft while the fix is still local, use a clearly marked SHA placeholder.
- Say why when declining or deferring, and link the follow-up issue.
- Never post. The user posts the replies.
- For a new comment on a diff line (not a reply), use the `me-draft-review-comment` format: deep link to the line, then the draft.

## Scope

- Out-of-scope findings go into a follow-up issue draft, not this PR.
- Call out incidental fixes (formatting, misplaced comments) as separate commits.
