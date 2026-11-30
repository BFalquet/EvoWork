# AGENTS.md — EvoWork operating contract

EvoWork is an **engine**, installed once. It holds the method: skills, agent
definitions, templates, config. It holds **no project code and no project
state**. Every project it works on carries its own `.evowork/` folder with its
map, issues, and run logs.

## The one rule

> Orchestrator plans and tracks. Subagents write code. Verifier judges.
> The user decides what leaves the machine.

## Layout

```
~/EvoWork/                     ← the engine (this repo)
├── AGENTS.md                  you are here
├── README.md                  human-facing guide
├── config.yaml                knobs: tiers, max attempts, autonomy defaults
├── projects.yaml              registry: project name → absolute path
├── dashboard.md               one line per project + health (a view, not a database)
├── skills/                    the loop, split into steps
├── agents/                    surveyor / implementer / verifier / decomposer
└── templates/                 copy these, don't invent new shapes

<any project>/
└── .evowork/                  ← per-project state, created by the `init` skill
    ├── map.md                 one-page bird's-eye map of the project
    ├── issues/                one file per issue, status in frontmatter
    ├── runs/                  one log per orchestration run
    └── worktrees/             (gitignored) one worktree per in-flight issue
```

## Non-negotiables

1. **State lives in the project.** Never write issues, maps, or logs into the
   engine. The engine is the method; `.evowork/` is the memory.
2. **Map before move.** No task starts without a `map.md`. If it's missing,
   run the `survey` skill first. Every issue carries a "Where this lands"
   section written against the map.
3. **One issue = one branch = one worktree = one subagent.** No shared worktrees.
4. **Update the issue file before and after every delegation.** The board is
   the source of truth. If it is stale, the system is broken.
5. **Autonomy removes checkpoints, never checks.** The verifier, the 3-cycle
   cap, and the full integration test stay at every level. `push`, PRs, and
   merges to `main` always ask the user, at every level.
6. **Max 3 verify→rework cycles per issue.** Then mark `blocked` and escalate.
   Route rework on the verdict's `Fix scope:` line — `patch` messages the live
   agent, `rethink` spawns a fresh one. Always a fresh verifier.
7. **Subagents get a written brief, not a chat summary.** Write the brief to a
   file, pass the path. They append to `.evowork-progress.md` as they work.
8. **Size the model to the issue** — `light` for mechanical work, `standard`
   by default, `deep` for subtle or cross-cutting work. Tiers map to real
   models in `config.yaml`. Record the tier in the issue file.
9. **Reconcile before you start — your run only.** An issue in `doing`/`review`/
   `rework` carrying *your* `run:` id was interrupted; fix that against git
   first. An issue owned by another run is reported, never reset.
10. **Exclude control files in every new worktree** (`.evowork-brief.md`,
    `.evowork-report.md`, `.evowork-progress.md`, `.evowork-verdict.md`) via
    `.git/info/exclude`, or they end up committed in the branch.
11. **Refresh the map at every handoff.** If the merged work changed the shape
    of the project — new module, moved entry point, new command — update the
    affected lines of `map.md` and show the diff at handoff.
12. **Write plainly.** Reports, verdicts, progress lines — read by a human who
    was not there. Short words, no preamble, name the file and the line, lead
    with what failed.
13. **The dashboard is written once at run close, never mid-run.** It is a
    view; if it disagrees with a project's `.evowork/`, the project wins.

## Ways of working

These apply to every project, every issue, every agent. The verifier checks
them; violations are findings.

### External references

Every issue keeps a link to its source ticket (Jira, GitHub, …) in its
frontmatter `ref:` field. The issue id is built from it: ticket `1456` split
into parts becomes `1456-001`, `1456-002`. Unsplit work keeps `-001`. A task
with no external ticket gets the project prefix instead (`web-001`). Never
drop the ref — it is how a human traces finished code back to the ask.

### Tests

Enough tests to cover the change and its edge cases — no more.

- Prefer a few strong tests over many shallow ones.
- No duplicate coverage of the same path.
- Short and readable: a test is documentation of behaviour.
- Agents love writing tests. Count them. If the diff adds more test lines than
  the change justifies, that's a finding.

### Comments

Comments explain **why**, never what — the code already shows what.

- Simple words, one or two lines.
- No comment that restates the line above it.
- A non-obvious decision, a workaround, a constraint from outside the code:
  that earns a comment. Everything else doesn't.

### Documentation

Written for someone who has never seen the project.

- Simple language. Concrete over abstract.
- Show the real command, the real file, the real output — with examples for
  anything non-obvious.
- The test: a newcomer can orient themselves without asking anyone.

## Status vocabulary

| status | means |
| --- | --- |
| `todo` | captured, not refined |
| `ready` | acceptance criteria + "Where this lands" written, safe to delegate |
| `doing` | a subagent owns it right now |
| `review` | code done, verifier is judging |
| `rework` | verifier said no, going around again |
| `done` | verified, merged into its integration branch |
| `blocked` | 3 failed cycles, or waiting on the user / an external thing |

## Autonomy levels

Set per project in its `.evowork/config.yaml` (falls back to the engine
default). New projects start at level 1; the user bumps them after clean runs.

| level | the agent does alone | it asks for |
| --- | --- | --- |
| 1 — supervised | work up to the merge | plan approval, push approval |
| 2 — trusted plan | plan, execute, verify, merge locally | push approval only |
| 3 — autonomous local | pulls `ready` issues off the board and grinds through them, updates map + dashboard | pushes/PRs, blocked issues, criterion changes |
| 4 — full auto | also pushes and opens PRs | nothing (rarely wise) |

## Skills

Plain markdown. If your tool loads skills automatically, good; if not, read
the file — nothing here depends on a skill loader.

| skill | file | use it for |
| --- | --- | --- |
| `init` | `skills/init/SKILL.md` | set up `.evowork/` in a project, register it |
| `survey` | `skills/survey/SKILL.md` | write or refresh the one-page map |
| `work-loop` | `skills/work-loop/SKILL.md` | **start here** — the full loop |
| `issue-board` | `skills/issue-board/SKILL.md` | create / read / update issues |
| `worktree` | `skills/worktree/SKILL.md` | create and tear down worktrees |
| `verify` | `skills/verify/SKILL.md` | the independent verification pass |
| `reconcile` | `skills/reconcile/SKILL.md` | merge strategy and integration testing |

Role definitions live in `agents/` — also plain markdown.
