# issue-board — create, read, update issues

One file per issue in `.evowork/issues/`. State lives in the frontmatter.
The board is the system's memory — if it's stale, every later decision is
wrong.

## Issue ids

- With an external ticket: `<ticket>-<NNN>`. Ticket `1456` → `1456-001`;
  if it splits, `1456-002`, `1456-003`. Unsplit work keeps `-001`.
- Without one: `<project-prefix>-<NNN>` (prefix = short project name).
- The full ref (e.g. `JIRA-1456`, `github#78`) goes in the `ref:` frontmatter
  field. Never drop it — it traces finished code back to the ask.

## File shape

Use `~/EvoWork/templates/issue.md`. Frontmatter carries: id, ref, status,
tier, run, attempts, branch. The body carries: the ask in plain words,
acceptance criteria, "Where this lands", and a history section appended after
every attempt.

## Status flow

```
todo → ready → doing → review → done
          ↑        │
          └─ rework┘        anything → blocked
```

- `todo` → `ready`: acceptance criteria and "Where this lands" written.
- Update the file **before** launching a subagent and **after** it reports.
- `blocked` always carries a concrete reason a human can act on.

## Rules

- Criteria don't move. If work can't pass, fix the code, not the criterion.
  If a criterion really is wrong, say so and get the user's agreement first —
  record it in the history.
- Splits: when one ticket becomes several issues, each split keeps the same
  `ref:` and gets its own suffix. Cross-reference the siblings in the body.
- Close a run's issues before starting new ones (see work-loop Phase −1).
