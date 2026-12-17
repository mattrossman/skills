---
name: me-show-dont-tell
description: Make drafts concrete with examples, diffs, screenshots, or observed results.
---

Don't overuse prose. Leverage the smallest visual example that makes the point instead. Make ideas self-documenting.

When a draft explains how parts interact or how a flow changes, include a small diagram if it makes the point clearer than prose alone. Reuse a visual that helped explain the idea to the user when it also helps the intended reader.

When comparing flows, explain the current behavior and show its diagram in a fenced block. Then introduce the proposal and show it in a second block with matching labels and layout. For a small code edit, a single diff often suffices.

## Good

- Hyperlinks
- Permalinks
- Deep links
- Code snippets
- Comments in code snippets (NOT to be confused with comments in actual code, which are usually bad)
- Screenshots
- Tables
- Diffs
- Links to messages, issues, changes, etc., that establish the claim being made

## Bad

- Long winded paragraphs about what you did
- Descriptions of what you verified, instead of the verifiable evidence
- Descriptions of a visual change
- Descriptions of prior conversations
- Links that are unstable
- Inline links plopped in without context

## Examples

Use recognizable placeholders for values readers supply, such as `<full commit SHA>`. Use exact values when they help readers verify an observed result.

### Link to what you verified

Replace a paragraph about how you checked the change with the result and a link the reader can inspect.

```markdown
The first request timed out. The retry succeeded. [Trace](https://example.com/traces/123)
```

### Put the default next to the setting

Instead of writing “`verbose` defaults to `false`” above the example, put it on the line the reader is looking at.

```yaml
verbose: true  # Default: false
```

### Show the UI change

Show a screenshot in the PR description. Cut the prose that describes what the screenshot already shows.
