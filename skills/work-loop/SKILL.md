# work-loop — the full loop, start here

Runs inside a project that has been set up with `init`. The orchestrator
(the main session) drives every phase; subagents do the code.

```
RESUME ─→ INTAKE ─→ LOCATE ─→ ORGANISE ─→ DELEGATE ─→ EXECUTE ─→ VERIFY ──pass──→ RECONCILE ─→ HANDOFF
              ↑                                                  │                            │
              └──────────────── rework (max 3) ──────────────────┘                      ask the user
```

## Phase −1 — Resume

Before anything new:

1. Scan `.evowork/issues/` for `doing` / `review` / `rework` issues carrying
   **your** run id. For each, compare the issue file against what git shows
   (branch exists? commits? merged?) and repair the state.
2. Issues owned by another run id: report them, never touch them.
3. Then proceed.

## Phase 0 — Survey check

Does `.evowork/map.md` exist? If not, run the `survey` skill now. No task
starts without a map.

## Phase 1 — Intake

- What is the task? What is the external ref (Jira/GitHub ticket)? Ask if
  missing — every issue keeps its ref.
- Read the project's `.evowork/config.yaml` (fall back to engine defaults) for
  autonomy level, max attempts, tiers.
- Confirm the build/test commands from `map.md` still work.

## Phase 2 — Locate

Read `map.md`. For each candidate issue, write the **"Where this lands"**
section: which modules it touches, what depends on those modules, what must
not break. This is the step that fits the task into the project's global
architecture — never skip it, never write it from memory.

## Phase 3 — Organise

- Split the work into issues (use the `issue-board` skill). One issue = one
  independently verifiable piece. Big or tangled tasks go to a `decomposer`
  subagent.
- Each issue gets: id from the external ref (`1456-001`, `1456-002`, …),
  acceptance criteria, "Where this lands", model tier.
- Group issues into parallel waves: issues in the same wave must not touch
  the same files.
- **Autonomy 1:** present the plan and wait for the user's yes.
  **Autonomy 2+:** proceed.

## Phase 4 — Delegate

For each issue in the wave (use the `worktree` skill):

1. Create branch + worktree under `.evowork/worktrees/<issue-id>/`.
2. Add the control files to the worktree's `.git/info/exclude`.
3. Write the brief from `~/EvoWork/templates/brief.md` to
   `.evowork-brief.md` in the worktree. Include the acceptance criteria,
   "Where this lands", and the ways of working (tests, comments, docs).
4. Update the issue file: status `doing`, run id, tier. **Before** launching.
5. Launch an `implementer` subagent with the brief path.

## Phase 5 — Execute

Implementers work. The orchestrator monitors by reading
`.evowork-progress.md` in each worktree. Intervene only on **two** stale
signals: an old progress entry **and** no new commits. Progress claims are
never evidence of correctness.

## Phase 6 — Verify

When an implementer reports done (use the `verify` skill):

1. Issue → `review`.
2. Launch a **fresh** `verifier` subagent — never the implementer, never a
   reused verifier.
3. On PASS → ready to reconcile. On FAIL → rework.

## Phase 7 — Rework (max 3 cycles)

- Verdict's `Fix scope: patch` → message the live implementer with the
  findings appended to the brief.
- `Fix scope: rethink` → fresh implementer, same worktree, full history is in
  the brief.
- A failed attempt is a reason to move the issue up a model tier.
- After 3 failed cycles: status `blocked`, concrete reason, worktree left
  intact, escalate to the user.

## Phase 8 — Reconcile

Use the `reconcile` skill: merge verified branches into an integration branch,
run the full test suite on the merged result. Merged ≠ tested.

## Phase 9 — Handoff

1. Refresh `map.md` if the merged work changed the project's shape (see
   `survey` skill). Show the diff.
2. Write the run log to `.evowork/runs/`.
3. Update `~/EvoWork/dashboard.md` — once, now.
4. Show the user: what was done, what verified, what is blocked, the map
   diff. Ask before any push, PR, or merge to `main` — at every autonomy
   level.

## Autonomy 3 — board mode

At level 3, instead of intake from the user: pull the oldest `ready` issue
off the board and work it. Refine `todo` issues to `ready` (criteria +
"Where this lands") when the queue runs dry. Still stop and ask for: pushes,
blocked issues, and any criterion that seems wrong.
