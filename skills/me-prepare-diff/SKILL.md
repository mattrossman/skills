---
name: me-prepare-diff
description: Prepare uncommitted changes for review with code cleanup, simpler writing, and an independent review loop.
---

## Scope

Review staged, unstaged, and untracked changes. Keep edits within the diff. Never stage, commit, or push.

## Workflow

1. Run the code cleanup pass from `me-cleanup-code` and apply `me-simplify-writing` to edited prose. If either skill is unavailable, preserve behavior and coverage while improving readability, and cut padding from the prose while preserving its meaning.
2. Get an independent review of the full diff, including untracked files and relevant surrounding code. Ask the reviewer to follow a failure through to what the caller or user sees and check whether repeated work or data earns its cost at realistic scale. Use `me-second-opinion` if available. Otherwise, ask Claude Code from Codex or Codex from Claude Code. For another host, ask which reviewer to use. Use the reviewer's default model and read-only mode. Save its output to a temporary file outside the repo and read it. If independent review is unavailable, report that and stop.
3. Verify each finding. Fix actionable findings within the diff, explain skipped findings, and report findings outside the diff. Run relevant project checks after fixes.
4. Repeat from step 1 until the reviewer has no actionable findings and the passes make no further changes, or until three review rounds have run. At the cap, report any final fixes that still need independent review.
5. Report the round count, stopping reason, findings fixed or skipped, verification, open items, and diffstat.
