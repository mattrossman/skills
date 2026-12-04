---
name: me-draft-review-comment
description: Draft pull request review comments and handoffs. Use to turn review findings into comments, find where to comment, or hand off the next step on a PR.
---

## Scope

Draft comments for the requested findings or handoff. Never post a comment without explicit authorization.

## Dependencies

- Access to the pull request. If access is unavailable, explain what is missing.
- For review comments, use findings the user has already reviewed and check the head revision, base revision, and relevant code.

## Review comments

1. Identify the requested findings. Ask if it is unclear which ones to draft.
2. For each finding, compare the PR head with its base and trace a realistic scenario. Distinguish newly introduced issues from pre-existing ones and link prior behavior when useful. Prefer an inline comment for a new issue. Use a separate note for a pre-existing issue unless asked otherwise.
3. For an inline comment, choose a line shown in the PR diff where the fix belongs. Verify its line number against the PR head, not the local working tree. Link the nearest shown line and say so if the exact line is outside the diff.
4. For each finding, give a separate link and concise draft in a fenced block. For a non-inline note, give the draft without a diff-line link.

For GitHub, a diff anchor uses the SHA-256 of the repository-relative path: `#diff-<hash>R<line>` for the new side or `L<line>` for the old side. Compute the hash with `printf %s "$path" | shasum -a 256` and verify the chosen line is in the displayed diff.

## PR handoffs

For a PR handoff, verify the current PR state and draft the update where the recipient can take the next step. Use their verified `@username` when you need their attention. If a second PR needs its own update, give that comment a distinct purpose. Show the destination and the complete draft in a fenced block.

## Writing

State the problem, impact or request plainly. Give a concrete user scenario and suggest a fix when useful. Cite evidence for factual claims and mark unverified assumptions. Keep comments short and avoid repetitive openings.

Ask for the result you want to see and say what it would help you verify. When unsure, start with what makes sense and ask about the gap. Put secondary ideas in their own paragraph and lead with your reason in first person. When the user gives a merge caveat for an idea, include it briefly in the same sentence as the idea. Keep only context that explains the ask.
