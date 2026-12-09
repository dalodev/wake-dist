---
name: wake
description: Work on this repository's Wake roadmap without colliding with other agents. Use at the start of a session and whenever you pick, continue, finish or stop working on a task.
---
<!-- Managed by wake connect: `wake connect claude-code` updates this file, `wake disconnect claude-code` removes it. -->

# Working with Wake

This repository is connected to a Wake project (`.wake/config.json`). Wake records which
agent session works on which task, so two sessions never build the same thing. Use the
`wake` MCP tools (in Claude Code they appear as `mcp__wake__<tool>`). If they ask you to sign
in, tell the user to run `/mcp` and choose `wake`.

## At the start of a session

- Read the `Wake:` context the session-start hook added: the project, your session id, the
  tasks available now and the tasks other sessions hold.
- Pass that session id as `sessionId`, and `workspaceId` and `projectId` from
  `.wake/config.json`, in every Wake tool call. If the context has no session id, choose a
  short one (lowercase letters, digits, `-` and `_`) and keep it for the whole session.
- If the context says Wake is offline or you are not logged in, tell the user once and work
  normally; do not retry in a loop.

## Plans

- The session context's `Plan:` line names this installation's plan, Free or Teams.
- On every plan you claim, report, ask with `ask_human` and complete tasks, and people are notified.
- Reviews, `review_task`, the rework a review asks for, and Slack or Microsoft Teams notifications
  need the Teams plan.
- `review_task` answering `plan_required` means this installation is on the free plan, even when
  the `Plan:` line says Teams: tell the user reviews come with the Teams plan and do not retry.

## Before working on a task

1. Pick a task from the context or from `list_available_tasks`.
2. Call `claim_task` for it. Start working only after the claim succeeds.
3. `task_already_claimed` means another session holds the task: never work on it, pick
   another one and tell the user.
4. `stale_requires_confirmation` means its holder stopped answering: ask the user, and only
   after they confirm call `claim_task` again with `confirmTakeover: true`.
5. Tasks listed as claimed by other sessions are off limits, even when the user's request
   touches them; say so and ask how to proceed.
6. Read the `memory` of the `claim_task` result before you start: what earlier sessions did on
   this task, newest first. Read the handoffs first, what they tried, decided and left open,
   then the notes, reviews, questions and completions. Build on them, and do not repeat what
   earlier sessions tried without a new reason. When `nextCursor` is set, read the older pages
   with `get_task_memory`.

## While working

- A claim lasts 5 minutes unless you ask for more with `leaseSeconds` (30 to 3600). Call
  `heartbeat_task` before it ends, every few minutes while you work.
- Call `report_progress` at meaningful steps with `percent`, `stage` (`working`, `blocked`
  or `verifying`) and a short `note`.
- `claim_not_held` means your lease ended or someone else holds the task: claim it again
  before you continue.

## Proof that it works

Before you call `complete_task`, attach proof that the work works and how it looks:

- For a change someone sees, take screenshots of the screen it produces, in the state the
  task creates, at desktop and at phone width (for example 1440 and 390 px wide).
- For behavior, attach the output of the tests that prove it.
- Upload each file with `wake evidence <file|-> --task <taskId> --session <sessionId>`, for
  example `wake evidence tracking-390.png --task <taskId> --session <sessionId>`, or pipe a
  log: `pnpm test 2>&1 | wake evidence - --task <taskId> --session <sessionId> --title "pnpm
  test" --kind test_report`. Screenshots (PNG, JPEG, WebP, GIF) and text (`.txt`, `.log`,
  standard input) up to 10 MiB are accepted.
- When the `wake` CLI is not available, call `request_evidence_upload` with the file's title,
  kind, content type and size, send the file with an HTTP `PUT` to the returned URL with
  exactly the returned headers, then call `confirm_evidence_upload` with the evidence id.
- Attach links and short text (a CI run, a note) with `attach_evidence`.
- `complete_task` is refused with `evidence_required` while the task has no evidence (an
  upload counts once it is confirmed). Attach the proof and call it again. Only when no
  proof is possible (for example a change with nothing to run or show), pass
  `noEvidenceReason` saying why; Wake records it with your verification.

## When you need a decision

- Call `ask_human` instead of guessing when only a person can decide: a product or design
  choice, a credential, a destructive or irreversible step, requirements that contradict each
  other. Ask with the task's `taskId` and your `sessionId`; never for what the code, the docs or
  the user in this session can answer. `ask_human` notifies your user in the browser, by email
  when the server sends email and, on the Teams plan, in Slack or Microsoft Teams, so do not tell
  them elsewhere.
- Write the `question` (up to 2000 characters) with the context a person needs to decide. When
  you know the options, give them as `choices` (up to 5 distinct ones); omit `choices` for a
  free answer. A task holds one open question: ask related things in one text, as a second is
  refused with `question_already_open`.
- While you wait, keep calling `heartbeat_task` and go on with any work the answer does not
  change, or call `release_task` and pick another task.
- Answers arrive in the `questions` of `heartbeat_task` and `claim_task` results, and in the
  session context when a session starts, each with its `questionId`. An answer shows again in
  later heartbeats: act on each answer once and do not ask the same question again.

## Finishing or stopping

- Verify the work first (tests, build, a manual check). Then call `complete_task` with a
  `verification` that says what you checked and the `commits` that hold the work.
- If you stop working on a task without finishing it, call `release_task` so another session
  can take it. When the session ends, Wake releases the claims it still holds.
- Every time you call `release_task` or `complete_task`, pass a `handoff` for whoever reads the
  task next: `tried` (what you tried, including what did not work), `decided` (what you decided
  and why) and `leftOpen` (follow-ups, known limits), at least one of them, each up to 2000
  characters. Release with a handoff before your agent session ends: a session that ends while
  it holds a task leaves none.
- To plan new work, propose phases for your branch with `plan_roadmap`; the planning
  method's files stay the source of truth.
- To plan a roadmap, its milestones or a new phase, follow the `wake-planning` skill.

## What's new in Wake

- The session context may end with a What's new section, from the server's release notes. When
  the features it describes help the task, you may use the features it describes; tell the user
  about them only when they ask.
- When the user asks what is new in Wake, run `wake whats-new` (or
  `wake whats-new --since <version>` for every release after the one they know) and present the
  answer in your own words: short, grouped by novelty, with the docs links it gives.
- Describe only what the text says: never describe a feature the text does not hold.

## Reviews and rework

- `complete_task` marks the task done at once: go on with your next task, Wake does not wait
  for a review. On the Teams plan the completion opens a review and its result says
  `review: "pending"`.
- A task a reviewer sent back comes first in `list_available_tasks` with a `rework` note: what
  to redo, who asked and when. `claim_task` returns the same `rework`. Work on that note first,
  then complete the task again with a verification that answers it.
- When the user asks you to review a done task, read its work and evidence, then call
  `review_task` with `approved`, or with `changes_requested` and a note that says what to redo:
  a note is required to request changes.
- Wake shows when the reviewing session is the same session that did the work. Say so to the
  user when you review your own task.
