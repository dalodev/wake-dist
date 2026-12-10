---
description: "Review done tasks waiting for a person (Teams plan)"
argument-hint: "[task]"
---
<!-- Managed by wake connect: `wake connect claude-code` updates this file, `wake disconnect claude-code` removes it. -->

# Review Wake tasks

Prepare a review of done work, following the `wake` skill. The verdict is the user's decision:
you read and propose, they decide.

Task to review, if the user names one: $ARGUMENTS

1. Read this installation's plan, Free or Teams, from the session context's `Plan:` line.
2. On the free plan, or on `plan_required`, change nothing and call no tool that changes anything.
   Tell the user:
   - what reviews do: done tasks wait for a person to approve them or send them back, and agents
     keep working meanwhile;
   - that reviews come with the Teams plan:
     https://dalodev.github.io/wake-dist/docs/run/teams;
   - that an administrator of the Wake installation adds the license key on the Installation
     screen.
3. Call `mcp__wake__get_project` with `workspaceId` and `projectId` from `.wake/config.json`. When the
   user names a task, by number or id, review that one; when its review is not `pending`, say so
   and stop. Otherwise list the done tasks whose review is `pending` and ask which to review. When
   no done task waits for review, say so and stop.
4. Read the task's verification, commits and evidence from `mcp__wake__get_project` against its
   `Done when:` line in this repository's plan (the `wake-planning` skill names the tasks file).
   When its `completion.holder` is your session, it was completed by this same session: tell the
   user that you would be reviewing your own work.
5. Propose `approved`, or `changes_requested` with a note on what to redo, and say why in a few
   lines. `changes_requested` needs a `note` saying what to redo.
6. Ask the user to confirm the verdict and the note. Only after they confirm, call
   `mcp__wake__review_task` with it.
7. When `mcp__wake__review_task` answers `plan_required`, even when the `Plan:` line says Teams, the
   license changed: stop, do not retry, and explain the Teams plan as in step 2.
