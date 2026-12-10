---
description: "Verify, attach evidence and complete the Wake task this session holds"
---
<!-- Managed by wake connect: `wake connect claude-code` updates this file, `wake disconnect claude-code` removes it. -->

# Finish the Wake task

Finish the task this session holds, following the `wake` skill.

1. Find the task you claimed in this session. If this session holds no task, say so, suggest
   `/wake:next`, and stop.
2. Call `mcp__wake__report_progress` with stage `verifying`, then run the checks this repository
   uses (its `AGENTS.md`, `README.md` or CI workflows name them: tests, lint, typecheck,
   build). If a check fails, stop: report the failure and do not complete the task. When you
   give the task back instead, call `mcp__wake__release_task` with a `handoff` saying what you tried,
   what failed and what is left open.
3. Attach evidence that fits the change with `wake evidence <file|-> --task <taskId> --session
   <sessionId>`:
   - behavior: the test output;
   - anything visible: screenshots at desktop and phone width (for example 1440 and 390 px);
   - a CLI change: the command's output.
4. Call `mcp__wake__complete_task` with a `verification` that says what you checked, the `commits`
   that hold the work and a `handoff`: `tried` (what you tried, including what did not work),
   `decided` (what you decided and why) and `leftOpen` (follow-ups, known limits).
5. When `mcp__wake__complete_task` answers `review` `pending`, a person reviews the task in To review:
   tell the user so, do not wait for it, and go on with other work.
6. Report `mcp__wake__complete_task`'s `usage` as the task's estimated cost in US dollars with its
   tokens: `costMicros` is millionths of a dollar, marked approximate when `approximate` is
   true and partial when `unpriced` is true (some usage has no price). Say it is an estimate at
   list price; subscriptions such as Claude Max or ChatGPT plans are billed differently. A
   `null` `usage` means no usage was recorded for the task: say so rather than a cost of zero.
   Report a cost only after `mcp__wake__complete_task` succeeded; a refused completion has none.
