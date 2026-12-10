---
description: "Propose the next Wake task and claim it once you confirm"
---
<!-- Managed by wake connect: `wake connect claude-code` updates this file, `wake disconnect claude-code` removes it. -->

# Next Wake task

Pick the task this session works on next, following the `wake` skill.

1. Call `mcp__wake__list_available_tasks` with `workspaceId` and `projectId` from
   `.wake/config.json`. It lists only the tasks free now. Never propose a task that
   another session holds, even when the user asks for it.
2. A task whose `rework` is set was sent back by a reviewer, and rework comes before new work:
   propose it first, and quote its note and who sent it back.
3. Otherwise propose one task: prefer the open milestone (in the milestones file the
   `wake-planning` skill names for this repository's method), and among its tasks the ones whose
   dependencies are done, in plan order. Say in one or two lines why it comes next, and name
   one alternative when there is one. When the proposed task has `memory` (its entries, from
   `mcp__wake__list_available_tasks`), mention its memory: how many entries and what its last
   handoff left open.
4. Ask the user to confirm it. Only after they confirm, call `mcp__wake__claim_task` with your
   session id. On `task_already_claimed`, say so and propose another task.
5. Read the claim result's `memory` and say in a few lines what earlier sessions tried, decided
   and left open before you start; read older entries with `mcp__wake__get_task_memory` when its
   `nextCursor` is set.
6. When no task is available, say so, name the tasks other sessions hold, and suggest planning
   new work with `/wake:plan`.
