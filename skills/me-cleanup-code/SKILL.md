---
name: me-cleanup-code
description: Make code easier to read, trim redundant comments, test names, and docs, and remove duplicate tests when requested. Use for code cleanup or a focused readability pass.
---

## Scope

Use the requested code, files, or diff as the scope. If no target is named, work on unstaged changes. Honor narrower requests such as a pass on comments only.

## Code

Read the code and its callers. Use comparable examples the user supplies, or look at nearby code in the repo. Follow the main path and find where a reader would have to stop and untangle it.

Treat blank lines as paragraph breaks. Group operations that serve one purpose and separate them from the next step. Keep a sequence together when readers need to follow it. Give dense expressions names that make the next line easier to read. Extract a helper when its name conveys enough for the caller to make sense on its own.

Preserve control flow, side effects, and error handling. Run the repo's formatter on edited code and use a focused check for the affected behavior. Show a short before and after for a focused readability pass.

## Comments

Comments in code are for humans first. Read the comments and imagine what an unfamiliar human would think.
Respect the reader's time and attention. Readers are intelligent but busy. Comments should be concise, clear, and relevant.

Trim or remove comments that are:

- redundant with the code itself
- regurgitating context from a chat session
- serving no impact for a human reviewer
- explaining basic concepts or going overly in depth on implementation details
- in the pattern of "A, not B". just say "A" if "B" naturally follows
- already explained by the name of the function (and if unclear, consider renaming the function instead of adding a comment)
- restating a value that already lives in code or config, such as a hotkey, folder name, plugin list, version, or default
- likely to go stale or be misleading in the future

If a comment excuses a workaround, check whether the code needs fixing. Flag a follow-up if the fix is outside scope. Keep any explanation a maintainer needs until the workaround is removed.

If you can say it in one sentence, do it.

If code makes a claim about external behavior, demonstrate proof with a docs link or code permalink for the system you actually run or test.
Don't go overboard on references, if you can prove it in one citation, do that.

Comments are useful when code is doing something unusual or difficult to parse. For example:

- Regex
- Bug workarounds
- Test assertions that seem counterintuitive

## When a comment earns an example

A concept with edge cases (parallel vs sequential, empty items, boundaries) is clearer as one compact example than as a rule. Shape it as a flow with kind labels and the resulting values:

```ts
// One turn per model response, brackets group parallel tool calls:
//   text → [Read, Read] → Edit → reasoning → text
//   turnCount 5, toolCallCount 3
```

Rules for the example:

- Two or three lines. If it needs a table, it belongs in a doc, not a comment.
- Label kinds (`text`, `reasoning`, `Read`), don't quote invented speech.
- Put it once, at the canonical definition (schema or type). Other sites say what they return in one line and point there.
- Iterate for clarity first (does the reader still have a question?), then trim.

## One source of truth

Two copies of a fact drift apart. Before keeping a specific value in a comment or doc, check whether a file already holds it.

- If a file holds it, name that file and drop the value.
- If no file holds it, the doc is the source of truth and may state it.
- A doc should not need an edit when a config value changes.

```md
Bad:  Requests time out after 30 seconds.
Good: Request timeout settings are in `config.json`.
```

This applies to README and doc prose in the diff, not only to code comments.

## Naming

If a comment exists only to say what a name should have said, rename instead. A count is `fooCount`, not `foos`.

## Test cases

Test names should communicate only what the test does in minimal language. Avoid multiple sentence / phrase descriptions.

If more context is needed to explain "why", add a minimal comment.

When asked to remove redundant tests, compare the inputs, setup, assertions, and failure paths. Remove a case only when the remaining tests check the same behavior and edge cases. Run the affected tests after changing coverage.

## Writing style

Avoid colons. Use simple sentences.
