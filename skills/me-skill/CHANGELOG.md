# Changelog

## 2026-12-17

### Test changes to agent behavior

Use fresh agents for judgment and writing changes because reading the instructions alone cannot show how an agent will apply them.

## 2026-12-04

### Verify proposed changes before approval

Check the draft against a realistic request before asking for approval. Use a fresh-context trial when requested or when inspection is insufficient.

### Verify skill behavior in fresh context

Use a single trial to check workflow changes that are hard to verify by inspection. Reuse an observed failure as the baseline and retry once after a focused revision to keep verification lightweight.

## 2026-12-03

### Reuse the consolidated documentation guidance

Keep the prose and source-of-truth checks for skill drafts, and point to `me-cleanup-code` for documentation guidance.

## 2026-11-22

### Choose the destination by audience

Check configured private and shared destinations before drafting. A shared-repo default could put a personal workflow in a public repository.

## 2026-11-19

### Reuse writing guidance

Recommend the existing writing and documentation skills when drafting or revising skills. Continue when they are unavailable. This keeps writing preferences in one place without making polish a blocker.

## 2026-11-11

### Check naming before proposing a skill

Inspect destination names before proposing a skill name and use the `me-` prefix for personal skills. This keeps draft names consistent with the skills they will join.

## 2026-11-09

### Apply portability before drafting

Check the destination conventions before drafting, including the shared repository when the destination is unclear. Default to portable instructions so private context does not become part of a reusable skill.

## 2026-11-04

### Preserve working details when migrating

Check that generalized instructions retain the concrete information needed to carry out the workflow. Removing a location without a usable replacement can make a migrated skill less functional.

### Generalize private context

Keep the rationale for changes without exposing details of the work that prompted them. Examples and evidence can reveal private context even when names are omitted.

## 2026-11-02

### Document migration and source discovery

Resolve installed links before editing and back up a complete personal skill before replacing it with a repo link. Verify discovery so the maintained source is also the active one.

### Edit the maintained source

Find the maintained source before tuning an installed skill so changes do not create a separate drifting copy.

### Respect the destination's changelog convention

Follow the destination's contribution instructions when they exist, including its changelog policy. Default to recording substantive changes when there is no convention. This keeps the skill usable outside this repository.

### Start changelogs with substantive changes

New skills do not need a creation-only entry. Create a changelog when a substantive change needs its rationale recorded. Revisit if the initial rationale is needed and cannot be recovered elsewhere.

## 2026-10-16

### Avoid redundant invocation instructions

Descriptions should explain when a skill applies without telling the user to invoke its slash command. Revisit if invocation names become necessary for discovery.

## 2026-10-09

### Keep skills independent

Describe required behavior and keep correctness-critical instructions available without depending on another skill. Optional dependencies can be recommended with a fallback. Revisit if a workflow genuinely requires another skill.

### Preserve decisions when tuning

Record the reason for substantive changes so later tuning does not reverse prior decisions without understanding them. Revisit if the changelog stops being useful for that purpose.
