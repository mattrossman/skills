# Changelog

## 2026-12-17

### Attribute decisions accurately

Avoid implying team consensus on independent implementation decisions. Make ownership clear from the reviewer's perspective.

### Verify rendered Markdown

Check GitHub's rendered output because a correct source diff can still introduce unintended formatting.

### Preserve independent edits to published PRs and saved drafts

Update each version independently and flag differences in the affected passage so manual edits remain visible.

## 2026-12-03

### Keep routine CI checks out of PR drafts

Use observed behavior as verification evidence and omit standard test and typecheck results that CI already reports.

## 2026-11-19

### Format review prerequisites as a checklist

Use Markdown task-list items for actions remaining before review so GitHub renders checkboxes.

## 2026-11-16

### Verify the changed behavior

Tie verification claims to relevant observations instead of treating passing tests or eval checks as proof of any change.

### Link screenshot labels to sources

Link screenshot labels and grid headings to their source views so reviewers can open the underlying evidence directly.

## 2026-11-12

### Check readability before review

Keep verification concise and explain unfamiliar bugs or limitations in the text so readers can understand the point before opening its evidence links.

### Separate distinct changes

Organize PR descriptions by change rather than total size so separate changes are easy to see.

### Mark pending attachments before publication

Check agreed evidence and attachments before approval or publication. Keep their intended placement visible with TODO placeholders, including when the author will supply them.

### Distinguish changes from reassurance

Check behavior claims against the diff. Keep relevant new behavior and mention unchanged behavior only when it helps explain the change or a plausible regression concern.

### Cite existing patterns

Name the specific field or function and cite its pinned definition when an existing pattern helps explain a design choice.

### Resolve evidence TODOs

Resolve evidence TODOs as verification arrives so the published PR stays current with the work.

### Show what remains to finish a draft

Distinguish missing evidence from prerequisite actions using bracketed TODO placeholders and quoted TODO Before review instructions.

## 2026-11-10

### Consolidate PR writing guidance

Keep PR body conventions in the drafting skill so agents use one source for formatting and evidence. GitHub pull request and issue URLs remain inline and unlabelled so GitHub can render its short references.

### Describe the change without commands

Make the present-tense instruction explicit so the opening describes the PR instead of asking the reviewer to perform the change.

## 2026-11-06

### Explain what changed

Describe the change in behavior or workflow, not just the resulting code. Include the prior behavior when it makes the change clear. Present tense alone does not establish what changed.

### Lead with the change

Make the opening identify the change and new behavior. A statement of capability can leave it unclear whether the behavior already existed.

## 2026-11-04

### Preserve GitHub attachments when publishing

Preserve draft attachments when publishing. A chart was omitted from an issue even though GitHub CLI supports [attachments](https://cli.github.com/manual/gh_issue_edit).

## 2026-11-03

### Describe the change

Write PR bodies in present tense rather than as instructions, which can read like a request instead of a description of the change.

## 2026-11-02

### Follow configured draft conventions

Use the user's existing draft destination instead of asking for a folder already configured elsewhere.

## 2026-10-29

### Use the conversation and current changes

A PR draft can follow implementation without restating the change. Use the conversation to identify the scope, inspect the relevant diff, and honor a request to draft in chat.


## 2026-10-26

### Preserve existing PR content

Require targeted edits to a freshly read PR body. Replacing a broad section can remove images or text added by someone else.
