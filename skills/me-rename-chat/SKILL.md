---
name: me-rename-chat
description: Give chats recognizable titles when starting work, after linked context reveals the subject, when the purpose changes, or when asked to rename a chat.
---

## Workflow

1. Identify the concrete subject and purpose from the conversation. If the request is only a link or attachment, read enough context to identify its subject before naming the chat.
2. Choose a title that helps the user recognize the work in a sidebar. Name what is being investigated, built, reviewed, or discussed. Source labels such as “shared Slack thread” or “GitHub issue” are too generic on their own.
3. Rename the current chat using an available chat-management tool. If renaming is unavailable, say so and provide the proposed title without claiming it was applied.
4. Revisit the title after reading context that reveals the subject and before starting work that changes the subject or category.
5. Before the final reply, check whether the title still describes the actual work and distinguishes it from other chats using the same source or workflow. Rename it if needed.

## Completed chats

Keep the leading ✅ when renaming a completed chat. If the user resumes work, remove it and name the active task. Leave the chat unpinned unless asked to pin it.

## Title format

Use a short, plain subject in sentence case. Add a qualifier only when it helps distinguish related chats, such as a PR number or a review phase. Use sidebar sections for grouping. Omit category labels and category emojis from titles.

Prefix only ranked priorities with 🥇, 🥈, or 🥉 for first, second, or third. Follow the user's ranking and leave unranked chats plain. Keep a medal when adapting the subject unless the priority changes or the task is complete.

Examples:

- 🥇 Offline cache rollout
- 🥈 Retry behavior review - PR 123
- Search results pagination
