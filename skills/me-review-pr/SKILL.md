---
name: me-review-pr
description: Review a PR, including existing reviewer feedback and its status.
---

## Workflow

1. Read the current diff, reviews, and all review threads with replies and resolution state.
2. Review the code using applicable review guidance. Follow a failure through to what the caller or user sees, including failures inside successful responses. For new work or data repeated per item or step, check how it grows and what justifies the cost. Check unresolved feedback against the current head, even when its lines are marked outdated. Recommend fixes for the state the PR should merge in. Suggest guards or fallbacks only when the merged code needs them. Treat temporary dependencies the author has already acknowledged as review context. Raise a finding only if you can show a separate unresolved problem, and call it a merge blocker only if the evidence supports that.
3. Refresh the head and review state before reporting. Include remaining feedback with thread links, distinguishing unaddressed issues from changes already made. Base the verdict on the substance, not whether conversations are marked resolved.
