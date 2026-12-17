# Skills

A collection of [agent skills](https://agentskills.io/home) I use to speed up common workflows and improve the output of agents.

My workflow revolves around writing drafts that I can directly or indirectly refine before sharing with other humans. Mostly this means using Obsidian to organize drafts as documents in daily folders, but I also use surfaces like Linear documents or draft PRs to iterate depending on where it's more ergonimic to review. One of my main goals is reducing human-facing noise.

In addition to the work itself, I also use skills for self-improvement to various layers "guidance" like local or shared memory files and skills.

## Skills

### Draft

- [/me-draft-issue](skills/me-draft-issue/SKILL.md): Draft an evidence-backed issue for review.
- [/me-draft-change](skills/me-draft-change/SKILL.md): Implement a plan as uncommitted local changes.
- [/me-draft-pr](skills/me-draft-pr/SKILL.md): Draft a pull request title and description for review.
- [/me-draft-review-comment](skills/me-draft-review-comment/SKILL.md): Draft a review comment or handoff and identify where it belongs.
- [/me-docs](skills/me-docs/SKILL.md): Write and review READMEs, contributor guides, and other repository docs.

### Review and refine

- [/me-review-pr](skills/me-review-pr/SKILL.md): Review a PR and assess existing reviewer feedback.
- [/me-address-feedback](skills/me-address-feedback/SKILL.md): Work through review feedback on a PR and draft replies.
- [/me-explain-why](skills/me-explain-why/SKILL.md): Explain the purpose and rationale behind technical changes.
- [/me-cleanup-code](skills/me-cleanup-code/SKILL.md): Improve code readability and trim redundant comments, test names, and docs.
- [/me-prepare-diff](skills/me-prepare-diff/SKILL.md): Clean up code, simplify prose, and get independent review of uncommitted changes.
- [/me-second-opinion](skills/me-second-opinion/SKILL.md): Get an independent assessment from another coding agent.
- [/me-workshop-names](skills/me-workshop-names/SKILL.md): Brainstorm and review names with a fresh agent.
- [/me-simplify-writing](skills/me-simplify-writing/SKILL.md): Draft, revise, or trim prose in clear, simple English.
- [/me-show-dont-tell](skills/me-show-dont-tell/SKILL.md): Make drafts concrete and cut prose the example makes redundant.
- [/me-prepare-commits](skills/me-prepare-commits/SKILL.md): Prepare local changes for commits and push them after approval.

### Workflow

- [/me-dispatch-chat](skills/me-dispatch-chat/SKILL.md): Start a separate chat with context in the right project.
- [/me-finish-chat](skills/me-finish-chat/SKILL.md): Finish a chat, update linked follow-ups, and clean up its sidebar state.
- [/me-catchup](skills/me-catchup/SKILL.md): Recap where a session left off using current work state.
- [/me-rename-chat](skills/me-rename-chat/SKILL.md): Give chats recognizable titles and keep them current.
- [/me-obsidian](skills/me-obsidian/SKILL.md): Read, write, and link notes using your Obsidian vault conventions.
- [/me-sync](skills/me-sync/SKILL.md): Sync the current repository while preserving local work.
- [/me-unblock](skills/me-unblock/SKILL.md): Find and take the next concrete action on a stalled task.
- [/me-work-backwards](skills/me-work-backwards/SKILL.md): Work backwards from the ideal outcome to the smallest useful fix.

### Integrations

- [/me-twitter](skills/me-twitter/SKILL.md): Read and search public X/Twitter posts, threads, and profiles.
- [/me-youtube-transcript](skills/me-youtube-transcript/SKILL.md): Fetch captions and optional video metadata.

### Agent guidance

- [/me-dry-run](skills/me-dry-run/SKILL.md): See how an agent approaches a request before tuning its skills, instructions or tools.
- [/me-remember](skills/me-remember/SKILL.md): Save instructions in the right agent memory file.
- [/me-self-correct](skills/me-self-correct/SKILL.md): Diagnose an agent mistake and propose a correction to its guidance. Uses `me-remember` when updating an agent memory file.
- [/me-skill](skills/me-skill/SKILL.md): Create or improve a reusable skill.

## Install

```sh
npx skills add mattrossman/skills
```

## Develop locally

Clone the repo. To link one skill for Codex and Claude Code, use this example.

```sh
gh repo clone mattrossman/skills
cd skills
mkdir -p ~/.agents/skills ~/.claude/skills
ln -s "$PWD/skills/me-cleanup-code" ~/.agents/skills/me-cleanup-code
ln -s ~/.agents/skills/me-cleanup-code ~/.claude/skills/me-cleanup-code
```

To link all skills, run the sync script after cloning or pulling.

```sh
./scripts/sync-skills.sh
```

The script reports conflicts and preserves existing copies and links.

To load [GUIDANCE.md](GUIDANCE.md) at startup, follow the [dotfiles guidance setup](https://github.com/mattrossman/dotfiles#agent-guidance).

See [CONTRIBUTING.md](CONTRIBUTING.md) for maintenance guidance.
