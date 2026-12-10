---
description: "Show the Wake tasks held, free and left in the open milestone"
---
<!-- Managed by wake connect: `wake connect claude-code` updates this file, `wake disconnect claude-code` removes it. -->

# Wake status

Show where this repository's Wake work stands. Change nothing:
do not claim, release or complete any task, and do not report progress.

1. Read this installation's plan, Free or Teams, from the session context's `Plan:` line.
2. Call `mcp__wake__get_project` with `workspaceId` and `projectId` from `.wake/config.json` for the
   milestones, phases and tasks.
3. Call `mcp__wake__list_available_tasks` for the tasks free now.
4. Answer in a few lines:
   - the plan;
   - the tasks this session holds, by your session id, each with its open question: one without
     an answer in the `questions` the session context or your last `mcp__wake__claim_task` or
     `mcp__wake__heartbeat_task` showed;
   - the tasks other sessions hold;
   - the open milestone: tasks done out of its total, and the phases left;
   - on the Teams plan, the done tasks whose review is `pending` in `mcp__wake__get_project`, and the
     tasks sent back for rework: those whose `rework` is set in `mcp__wake__list_available_tasks`,
     with its note;
   - the project's cost so far, on every plan, the free plan too: `mcp__wake__get_project`'s `usage`
     as the project's estimated cost in US dollars at list price (`costMicros` is millionths of
     a dollar), approximate when `approximate` is true and partial when `unpriced` is true. Say
     it is an estimate at list price; subscriptions such as Claude Max or ChatGPT plans are
     billed differently. Show "no usage recorded" when every count of `usage` is `0`, never
     `$0.00`; a server that answers no `usage` shows no cost.

On the free plan, show no reviews: say that reviews come with the Teams plan.

Suggest `/wake:next` to pick a task, or `/wake:done` when this session holds one that
is finished.
