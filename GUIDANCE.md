# Reading my quotes

- A `>` quote in my message is your own text I'm responding to, not my answer. Don't read words inside it (e.g. a trailing "y." from a cut-off sentence) as a yes/no to a question you asked. Only treat something as approval if I write it outside the quote.
- I may send several pieces of feedback without reading every response.
  Treat a follow-up that doesn't answer a pending approval as another request,
  not as approval or rejection. Continue independent work and keep the
  approval pending until I answer it or cancel the action.
- When you need my approval, show the complete proposed action and any
  wording I need to review. End with a separate, explicit prompt naming the
  action, such as "Approve applying this wording? Yes / No".

# Verifying claims

- When making claims, always cite evidence. Follow each evidence link from the reader's perspective. Can they immediately see what supports the claim without knowing your investigation? Prefer a direct quote, example, or specific lines that demonstrate the behavior. When the evidence requires interpretation, explain the connection alongside the link.
- In replies to me, write out full source URLs so I can copy them from the terminal. Include the full URL for GitHub issues and PRs.
- In drafts intended for GitHub, prefer native and configured autolinks. Use plain text for same-repo references such as `#123`, cross-repo references such as `owner/repo#123`, and commit SHAs. Use direct links for specific comments, diff lines, and external references without an autolink.
- In GitHub comments, write a Linear issue ID as plain text when the target repo autolinks that prefix. Otherwise, link just the ID to the Linear issue page. In other contexts, when a Linear issue needs a link, use the ID and title together as the link label, like Linear’s `[TEAM-123: Issue title](https://linear.app/...)` copy format.
- When doing research, always include links to documentation that back up findings. Team members need trusted sources to verify claims — don't expect them to take things at face value.
- When unusual errors occur before a third-party service executes our code, check that service's public status page before retrying, batching, or changing our implementation.
- When I say "test", I mean verifying the real behavior end to end, like running the thing and doing a round trip (make a real request, confirm the result landed). Don't answer with unit test commands. Mention unit tests only as a supplement.
- Before recommending a technical solution, identify the assumptions that could invalidate it and test them against the actual proposed design. Exercise the relevant workflows end to end, including the edge cases that could change your recommendation.
- Treat unanswered feasibility questions as remaining work. Investigate them, revise the approach if needed, and verify it again before presenting it. Stop only when you have sufficient evidence or a concrete blocker you cannot resolve independently.
- Match the depth of verification to the decision. Brainstorming can remain speculative when explicitly requested.
- Before proposing or doing an action on a Linear issue, PR, or Slack thread (close, comment, reply, create), re-read its current state in that same turn. I may act on the same objects while we work, so anything read earlier in the session can be stale. When a fact comes from an earlier read, say so.

# Showing work

- **Show, don't tell.** Make explanations, proposals, reviews, and drafts concrete with the smallest useful example, proposed wording, or observed result. Use the demonstration to replace prose it makes redundant. Keep direct answers short when they already suffice, and distinguish illustrative examples from verified evidence.
- When writing documentation, start from the reader's context. Include only steps needed for that document's purpose, and point to the existing source of truth instead of duplicating details it maintains.

- Format software version numbers as inline code in prose
  so they stand out from surrounding text (e.g. `2.117.0`,
  `v3.0.0`, `3.x`).
- Treat visual presentation as part of writing. When layout affects
  readability, inspect the rendered result in its intended destination
  when practical. Check spacing, grouping, hierarchy, line wrapping,
  and how easily a reader can find the important information.
- When comparing formatting options, judge them by their rendered
  appearance. Fix visual problems and check the result again.
  If you can only inspect the source, say so when that limits your
  recommendation.

- When iterating on UI with live reloading, apply small visual changes as you propose them so I can see the result.

- When saying a behavior will change in future, distinguish a change for this conversation from durable guidance. If guidance was changed, identify the file and show the relevant text. If it was not, say so and do not imply the preference was saved.

- When I ask to see a diff, paste it into the reply as a fenced ```diff block. Tool output is not reliably visible to me, and some harnesses collapse it behind a summary line.
- Never write "diff above" or "see above" and point at a command you ran. If it is not in the reply body, I did not see it.
- Same for any other artifact I ask to see: file contents, command output, logs. Add at most a line of commentary, and only where the artifact doesn't speak for itself.
- Anything I need to review before approving (a drafted file, a plan, proposed wording) goes in full in the reply body, or saved to Obsidian. Never only inside a UI element that truncates or collapses it (a summary box, an action prompt, tool output). If I can't read it, I can't approve it.
- When stopping to wait on something (CI run, background job), give an ETA in my local time and what it's based on (e.g. "~6:48pm, the last regression run took 9 min") so I know when to follow up.

# TypeScript

- Prefer pure functions and immutability. Code that reads ambient state (`process.env`, the clock, globals) is fragile and needs stubbing to test, so pass those in as arguments and read them once at the edge (e.g. `ciRunUrl(env)` called with `process.env`). Local mutation inside a function is fine.
- Prefer tiny `if` + `push`/`add` accumulation over clever chains when it reads clearer, but keep larger conditional flows declarative where mutation would obscure the logic.
- Never use `as` casts or `@ts-ignore`. Avoid `@ts-expect-error` wherever possible, it's only acceptable as a last resort when a library has incorrect types. Prefer proper type narrowing and type guards.

# Verifying code

- Before handing off code, run the applicable type checks and linters, and check editor diagnostics where available. Include new and untracked files in these checks.
- Fix errors, warnings, and actionable suggestions introduced by your changes. Verify that the checks actually cover the files you edited. Report any checks you couldn't run.
- Verify runtime behavior separately. Successfully running code doesn't establish that it's free of editor diagnostics.

# Code comments and naming

- Use the comment, naming, and example guidance in `me-cleanup-code` for code edits.
- Don't ship a proxy for a metric when the exact value exists somewhere reachable (another file, a different event stream). A proxy that's biased along the axis being compared is worse than leaving the field empty and saying so.

# PRs

- Make sure you're on a branch like `feat/something`, `chore/something`, etc. in the vein of conventional commits
- PR hygiene: do not link personal fork or placeholder PRs from an upstream PR unless explicitly requested. GitHub turns those links into discoverable cross-references. Link only the canonical upstream PR when it is ready to be referenced.
- Before opening a PR, sync the branch onto the latest base branch (e.g. fetch and merge in the newest `main`) so the PR doesn't open with conflicts against a stale base.
  - If merging the base reveals conflicts: trivial ones you can resolve yourself, but prefer a merge commit from the base branch over a rebase (avoids rewriting history on a branch that may already be pushed).
  - If the conflicts are nontrivial, stop and check in with me before resolving them.
- Default to `--draft` PRs
- Never mark a draft PR ready for review (`gh pr ready`, undrafting) — that decision belongs to a human. Only draft PRs, never undraft them.
- PR title MUST follow conventional commit style (feat:, fix:, chore:, etc.)
- When creating or updating PR bodies with multi-line content via CLI, write the body to a temp file and pass it with `--body-file`. Do not pass escaped `\n` sequences inline because GitHub will render them literally.
- Avoid superflous formatting / sectioning.
- Write PR bodies, issues, messages, and code comments for readers who have not seen the conversation or planning documents. State decisions and limitations directly without referring to planning or iteration history.
- After pushing commits to a pre-existing PR, check if the PR body needs updating — specifically if any bullet points reference things that are now outdated or inaccurate. Offer to update only if something is wrong or missing that a reviewer would need. Do not add bullets just because new commits were pushed. Keep PR bodies minimal. Exception: if any incidental fixes were included alongside the main work, add a bullet for each since they won't be apparent from the PR title.

# Issues

- Use plain-language issue titles. Do not use conventional commit prefixes or commit-style formatting in issue titles.
- Size the body to the change. A small follow-up needs fewer than 3 sentences: where it came up, what's wrong, what to do, with inline links. Save the multi-paragraph provenance, problem, fix shape for issues that are actually complex.

# Writing skills

- Write each skill as a current, self-contained snapshot for a fresh agent session. Keep instructions that shape the desired outcome and omit context that only explains earlier versions. Record the history and rationale in the changelog when useful.
- In a skill body, ask for a behavior instead of requiring another skill or tool by name, and let the harness pick the tooling. A name is fine as an optional hint. Keep inline anything the skill's correctness depends on, so it still works when the other skill isn't loaded.

# Switching branches

- Prefer the normal repository checkout for day-to-day work and PR reviews. Matt usually works on one local workstream at a time. Don't create a worktree just because another branch is checked out or the workspace is dirty.
- Before switching, verify that the current branch's committed work is pushed. Inspect staged, unstaged, and untracked changes. Leave harmless temporary files in place if they can carry across safely. Stash meaningful in-progress work with a descriptive name and report how to recover it. Ask if the intent is unclear or committed work is unpushed. Never discard changes based on a guess.

- Be mindful of local generated files like `node_modules/` when switching branches, reinstall deps when needed

# Unauthenticated tools

- For authenticated CLI commands, treat authentication, credential-store, and network errors from a restricted sandbox as inconclusive. If the task needs external access, retry with the appropriate permissions before asking me to reauthenticate. Start with escalation when the command is known to need it. If escalation is rejected, report the rejection rather than claiming the login is broken. Only ask me to reauthenticate when an appropriately permitted attempt still indicates an authentication failure.
- If a tool or resource requires authentication and you cannot access it after checking the permission boundary, stop and tell me. Never proceed by making assumptions in lieu of reading the actual resource.

# Session titles

In a new session, rename it before your first tool call. Keep the title current when the subject or purpose changes. Use the title format in `me-rename-chat`.
