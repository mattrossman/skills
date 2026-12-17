---
name: me-skill
description: Create or improve a reusable skill, preserving the reasons behind existing instructions.
---

## Dependencies

- Access to the skill files and any referenced evidence. Follow the destination repository's contribution instructions when present.

## Generalizing

Preserve concrete details needed for the workflow, or verify that the user's configuration supplies them. Do not remove a working step without an equivalent.

When writing or revising a skill, simplify the prose and point readers to facts owned by code or configuration. Use `me-simplify-writing` and the documentation guidance in `me-cleanup-code` if available.

## Create

1. Choose the skill's scope and destination from its intended audience, the user's request, and existing conventions. Check configured private and shared destinations before choosing. Keep a personal workflow in the private destination. Use a shared destination when the workflow is intended for sharing. If the destination remains unclear, ask. Before proposing a name, read the destination's contribution instructions and inspect existing skill names. Prefix the user's personal skills with `me-`. Name the concrete action and match the frontmatter name to the directory.
2. Write a concise description that explains when the skill applies. Avoid redundant invocation instructions.
3. Draft the workflow and its dependencies. Describe the behavior needed, include correctness-critical instructions, and provide fallbacks for optional skills or tools.
4. Show the proposed name, description, and full body before creating the skill. Follow the destination's changelog convention. If there isn't one, create a changelog when the skill first changes substantively.

## Tune

1. Inspect the installed skill path and resolve symlinks to find its maintained source. Edit that source rather than creating another copy. Read the skill and its changelog if present. Find the evidence behind the requested change, including the user's edits or feedback.
2. Check whether the change reverses a recorded decision. If so, explain the original rationale and whether its revisit condition is met. Ask before reversing it unless the user has already authorized the reversal.
3. Generalize the evidence into instructions that address the underlying issue. Keep rationale in the changelog.
4. Add a changelog entry for the substantive change, including what changed and why. Generalize evidence and examples so they do not disclose private work context. Omit them if they cannot be safely generalized. Do not invent missing rationale.
5. Report what changed and show the diff.

## Verify behavior

Verify the proposed skill before asking for approval. Run a fresh-context trial when asked or when a change depends on how an agent interprets a request, makes a decision, or writes a response. Reserve inspection for directly checkable changes such as paths and links.

1. Pick one realistic request and decide what the agent should do or produce. If tuning a reported failure, reuse the observed result or try the current skill first.
2. Give a fresh agent the candidate skill, the request, and the context it would have in normal use. Keep the expected result and edit history out of its prompt. Use fixtures when live tools are unnecessary.
3. Compare the result with the expected behavior. If it misses, revise the skill and retry once with another fresh agent. Add a second scenario only to check a distinct behavior at risk.

Report what happened. If a fresh agent is unavailable, walk through the scenario and say what remains unverified.

## Migrate

Compare the installed skill with any existing repo version, including supporting files and changelog. Preserve useful behavior and decision history while keeping personal settings in the user's configuration. Before replacing an installed directory, archive the complete original outside skill discovery and verify the backup. With authorization, link the installed path to the repo source, preserve working agent links, and verify each link and fresh-session discovery. Restore the original if the swap fails.
