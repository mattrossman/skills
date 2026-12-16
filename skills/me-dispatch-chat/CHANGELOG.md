## 2026-12-07

### File dispatched chats in matching sidebar sections

Use an existing sidebar section that matches the task. Keep Pinned as a fallback so chats are easy to find when no section fits.

## 2026-11-19

### Verify dispatched chats are pinned

Check the pinned list after dispatch. If pinning is unavailable to the agent, give the user a clear handoff.

## 2026-11-18

### Recognize mixed requests

Make the dispatch trigger explicit when a separate chat is requested alongside work in the current conversation.

### Recognize follow-up dispatches

Make the dispatch workflow explicit for separate follow-up investigations so their chats are pinned and handed back for review.

## 2026-11-16

### Reintroduce context in dispatched reports

Require handoffs to request a context-first, glanceable report for users who did not write the dispatch prompt. Preserve thorough research while moving detailed tracking and evidence behind the initial recommendation.

## 2026-11-12

### Keep dispatched results easy to act on

Specify a short initial answer in handoff prompts. Preserve research depth while presenting the user’s decision, next step, and essential evidence first.

### Carry optional capture and queue history preferences

Pass queue history conventions and enabled outcome preferences into dispatched chats. A linked queue no longer implies daily-note capture.

### Make queue dispatch explicit

Use `queue` to select the configured review queue. Bare invocation uses a clear task from the conversation or asks what to dispatch. This replaces the implicit queue default because the skill name does not suggest it.

### Dispatch with minimal input

Accept links without extra wording and use a configured review queue when invoked alone. Keep queue setup optional. Group related sources and reuse existing task chats to avoid duplicates during repeated dispatches. Start each chat with research or inspection that prepares a concrete next step for the user.

### Carry queue context into dispatched chats

Pass the linked entry and completion outcome into chats started from a queue. Include finish instructions so the user can wrap up without naming the queue again. Keep results pinned until reviewed and tasks pending while the user has work left.
