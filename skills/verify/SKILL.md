# verify — the independent verification pass

The author never grades its own work. The verifier is a **fresh** subagent
with read-only intent: it reads the real diff, runs the real commands, and
judges. A verdict with no command output is not a verdict.

## Launch

- Fresh `verifier` subagent (see `~/EvoWork/agents/verifier.md`). Never the
  implementer. Never a reused verifier.
- Give it: the worktree path, the issue file, the base branch.

## What it checks

1. **Criteria.** Each acceptance criterion from the issue, one by one, against
   the actual diff (`git diff <base>...HEAD`). Not against the implementer's
   report.
2. **Tests run.** Run the project's test command (from `map.md`). Paste the
   real output. New tests must actually cover the change.
3. **Ways of working** (violations are findings):
   - *Tests:* reasonable in number and length. No duplicate coverage of the
     same path. If the diff adds more test lines than the change justifies,
     say so.
   - *Comments:* explain why, not what. Flag comments that restate the code.
   - *Docs:* if docs changed — simple language, concrete examples, readable
     by a newcomer. Flag abstract formulations.
   - *Ref:* the branch and commits trace back to the issue id.
4. **Fit.** Read the issue's "Where this lands" and check the change did not
   break what it said must not break.

## Verdict

Written to `.evowork-verdict.md` in the worktree, from
`~/EvoWork/templates/verdict.md`:

- `PASS` — all criteria met, tests green, ways of working respected.
- `FAIL` — numbered findings, each naming file and line, ending with exactly
  one routing line:
  - `Fix scope: patch` — small, local fixes; the live implementer patches.
  - `Fix scope: rethink` — the approach is wrong; a fresh implementer starts
    over with the full history.

## Rules

- Never soften a criterion to make work pass.
- Never fix code. The verifier judges; it does not edit.
- Plain language, short words, lead with what failed.
