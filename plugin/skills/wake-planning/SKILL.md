---
name: wake-planning
description: Plan this repository's Wake roadmap as milestones and phases with its planning method (OpenSpec, Spec Kit or ODD). Use when the user asks for a roadmap, a new feature or change, or when a milestone's tasks are all done.
---
<!-- Managed by wake connect: `wake connect claude-code` updates this file, `wake disconnect claude-code` removes it. -->

# Planning with Wake

The plan lives in the repository, written with its planning method: each phase holds tasks,
and an optional milestones file groups phases into milestones. Wake only reads these files:
`wake sync` sends them one way and the web app never edits milestones. To change the plan,
edit the files and run `wake sync`.

## The repository's planning method

Read the method from `plan` in `.wake/config.json` (no `plan` means OpenSpec), or from the
`Plan method:` line of `wake doctor`. Then use its files:

| Method | A phase | Its tasks | The milestones file | Plan a new phase |
|--------|---------|-----------|---------------------|------------------|
| OpenSpec (`openspec`) | a change | `openspec/changes/<change>/tasks.md` | `openspec/milestones.yaml` | `/opsx:propose` (`/opsx-propose` in OpenCode and Pi, `$openspec-propose` in Codex) |
| Spec Kit (`spec-kit`) | a feature | `specs/<feature>/tasks.md` | `specs/milestones.yaml` | `/speckit.specify`, then `/speckit.plan`, then `/speckit.tasks` |
| ODD (`odd`) | a feature document | the `## Tasks` section of `odd/tasks/<feature>.md` | `odd/milestones.yaml` | a new `odd/tasks/<feature>.md` with `## Specs`, `## Tasks` and `## Log` |

Wake never writes into the plan files. A task without a `<!-- wake:<id> -->` marker gets an id
derived from its phase and number, so renumbering it or moving it to another phase makes it a
new task; add a marker by hand to keep its identity.

## The milestones file

```yaml
milestones:
  - id: mvp            # a-z, 0-9, - and _; up to 64 characters
    name: MVP          # up to 200 characters
    goal: One person plans and tracks a project end to end.  # one line, up to 500
    version: v1.0.0    # optional target version tag
    changes:           # optional phase names
      - repo-sync
      - web-gantt
  - id: teams
    name: Teams
    goal: Several people share a workspace.
```

- List milestones in delivery order, at most 100. Every key is one of `id`, `name`, `goal`,
  `version` and `changes`.
- `changes` lists phase names whatever the method: OpenSpec change directories, Spec Kit
  feature directories (`001-user-auth`) or ODD document names without `.md` (`login`).
- The order of `changes` is the order of the milestone's phases on the Roadmap and in its
  schedule, whatever day each phase started, so list them in the order they will be worked.
  A finished milestone keeps its order.
- An archived OpenSpec change keeps its name: `repo-sync` still names
  `archive/2026-10-17-repo-sync`; the dated name works too.
- A phase listed in no milestone is Unplanned. Leave it out of the file; it needs nothing else.

## Creating a roadmap

1. For a single feature or a first slice, ask nothing: plan the phase with the method and
   skip the milestones file.
2. When the scope goes beyond a first slice ("an MVP, and later..."), propose milestones (id,
   name, a one-line `goal`, an optional target `version`, `changes`) and confirm them with the
   user before you write the milestones file.
3. Detail only the current milestone into phases. Later milestones hold only their `goal`;
   never invent phases for them.
4. `mcp__wake__plan_roadmap` proposes provisional phases and tasks for your branch; it never
   sets milestones. Membership comes only from the milestones file.

## Adding a phase

- Put a new phase in the open milestone (the first one not finished) when it fits that
  milestone's `goal`, without asking.
- Ask the user only when it does not fit that goal or would delay that milestone; offer a
  later milestone or Unplanned.
- Create the phase before you list it under `changes`: its change directory, feature
  directory or document (one without tasks yet is fine).
- Milestone definitions reach Wake only from the default branch. On a feature branch, list
  your phase under an existing milestone and it shows there at once; a milestone defined on
  the branch shows after the merge and the default branch's next `wake sync`.

## Writing tasks

Every task gets indented lines under it saying what it includes, and a line starting with
`Done when:` that names a check anyone can observe (a test that passes, a command's output, a
screen that shows something). Wake shows them as the task's Includes and Done when; without
them both stay empty.

```markdown
- [ ] 1.2 Store the session token
  - The token goes to the session store, keyed by its hash; the plain token is never stored.
  - Done when: a stored token is found again after a restart, and its test passes.
```

- Keep a task's title short, one sentence; the detail goes in the indented lines.
- The method's own planning command may write bare checkbox lines. After `/opsx:propose`,
  `/speckit.tasks` or a new ODD document, read the tasks file it wrote and add any missing
  description or `Done when:` line before `wake sync`. A row of an ODD `## Tasks` table has no
  room for them; use checkbox lines when a task needs them.
- `wake sync` counts the open tasks without a `Done when:` line and `wake doctor` lists them.
- Wake keeps up to 500 characters of a title, 2,000 of the description and 1,000 of the
  done-when. Longer text is not an error: `wake sync` shortens it (a title to its first
  sentence or with `…`, its full text moved to the description), sends the plan and prints
  how many tasks it shortened. `wake doctor` lists them as `path:line`; the file keeps the
  full text.

## When a milestone is done

1. When every task of the open milestone is done, suggest tagging its target `version`
   (`git tag -a v1.0.0 -m "v1.0.0"`, then `wake sync`); with the tag, Wake shows the
   milestone delivered.
2. Move to the next milestone and detail it into phases now, not before.

## When `wake sync` refuses the milestones file

Long task text never makes `wake sync` refuse a file (see Writing tasks); the milestones
file can. Its errors read `<milestones file>:<line>: <message>`, such as
`openspec/milestones.yaml:4: <message>`: a listed phase that does not exist (no directory
under `openspec/changes/` or its `archive/`, no feature directory under `specs/`, no document
under `odd/tasks/`), a milestone id or phase listed twice, an invalid `version`
(`v<major>.<minor>.<patch>`, optional `-prerelease`), an unknown key, a missing or too long
field, or a goal with a line break. Nothing is sent until the file is valid: fix the named
line and run `wake sync` again.

## When `wake sync` refuses the whole plan

Each `wake sync` sends the whole plan the branch owns, archived changes included, so a sync can
be refused because the whole plan is over the server's limit. Nothing is synced and Wake keeps
the last plan. The line `wake sync` prints names the limit and what to do: the plan's size and the
server's, an older server to upgrade, or a proxy in front of it to configure.

Tell the user, quoting that line, and let them decide. Never delete, archive or shorten plan files
to fit: the plan in the repository is theirs, and what Wake shows follows it.
