# EvoWork

An engine for agent-driven development, installed once, run from inside any
project. It maps the project before touching it, splits work into issues,
hands each one to a subagent in its own git worktree, has an independent agent
verify the result, loops on failures, and asks you before anything leaves your
machine.

**EvoWork holds no project code and no project state.** Each project keeps its
own memory in a `.evowork/` folder next to its code.

---

## Quick start

Open an agent session inside any project and say:

```
evowork init
```

This creates `.evowork/` in the project, writes the one-page map, registers
the project in the engine, and adds a two-line pointer to the project's
`AGENTS.md`. From then on, in that project:

```
evowork: fix the timeout bug in the API client (Jira 1456)
```

That starts the loop.

---

## The loop

```
SURVEY (once per project, refreshed at every handoff)
   │
   ▼
INTAKE ─→ LOCATE ─→ ORGANISE ─→ DELEGATE ─→ EXECUTE ─→ VERIFY ──pass──→ RECONCILE ─→ HANDOFF
              ↑                                          │                            │
              └────────────── rework (max 3) ────────────┘                      ask the user
```

| phase | who | what happens |
| --- | --- | --- |
| **Survey** | `surveyor` | reads the repo, writes a one-page map: entry points, modules, data flow, conventions, build/test commands |
| **Intake** | orchestrator | which issue, which external ref, what does done look like |
| **Locate** | orchestrator | reads the map, writes "Where this lands": which modules the task touches, what depends on them, what must not break |
| **Organise** | orchestrator (or `decomposer`) | split into issues with acceptance criteria; group into parallel waves |
| **Delegate** | orchestrator | one worktree + branch + written brief per issue; model sized to the work |
| **Execute** | `implementer` × N | code, commit locally, log progress, report. Never pushes |
| **Verify** | `verifier` | reads the real diff, runs the tests, checks the ways of working, returns PASS/FAIL with numbered findings |
| **Rework** | both | findings appended to the brief, same worktree, go again. **3 attempts max**, then `blocked` |
| **Reconcile** | orchestrator | one integration branch or several; full test suite on the merged result |
| **Handoff** | you | the agent shows what it has, refreshes the map, updates the dashboard, and asks. Nothing is pushed without your yes |

Full detail: [`skills/work-loop/SKILL.md`](skills/work-loop/SKILL.md).

---

## Map before move

EvoWork never starts a task blind. The first thing it does in a project is
**survey** it and write `.evowork/map.md` — one page, bird's eye:

- what the project is for, in one sentence
- entry points
- the main modules and what each one is for
- how data flows between them
- conventions and build/test commands

The map is reused on every later task. Before any issue is worked, the
orchestrator writes a short **"Where this lands"** section into the issue:
which modules the task touches, what depends on them, what it must not break.
That is how a new task is fitted into the global architecture before anyone
writes code.

The map is refreshed at every handoff: if the merged work changed the shape of
the project, the affected lines are updated and the diff is shown to you.

---

## The dashboard

`dashboard.md` in this repo shows one line per registered project: issues by
status, last run, health. It is a **view**, written at run close. If it
disagrees with a project's `.evowork/`, the project wins.

---

## Autonomy

Autonomy is a per-project setting with four levels, from **1 — supervised**
(asks twice) to **3 — autonomous local** (grinds through the issue board on
its own, asks only for pushes and blocked issues). New projects start at 1.
Guardrails never shrink: independent verifier, 3-cycle cap, full integration
test, and nothing pushed without your yes — at every level.

See the autonomy table in [AGENTS.md](AGENTS.md).

---

## Ways of working

Enforced on every project, checked by the verifier:

- **External refs.** Every issue keeps its Jira/GitHub ticket (`1456-001` is
  ticket 1456, first split).
- **Tests.** Enough to cover the change and its edge cases — no more. No
  repetition, short and readable.
- **Comments.** Explain the *why*, one or two lines, simple words. Never
  restate the code.
- **Documentation.** For someone who has never seen the project. Simple
  language, concrete examples, no abstract formulations.

---

## Layout

```
EvoWork/
├── AGENTS.md           the operating contract
├── README.md           you are here
├── config.yaml         engine defaults
├── projects.yaml       registry of known projects
├── dashboard.md        cross-project view
├── skills/             init · survey · work-loop · issue-board · worktree · verify · reconcile
├── agents/             surveyor · implementer · verifier · decomposer
└── templates/          map · issue · brief · verdict · run-log
```
