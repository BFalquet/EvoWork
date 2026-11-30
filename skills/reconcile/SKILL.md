# reconcile — merge verified work and test the whole

Merged ≠ tested. Two green branches can merge into a red result.

## Steps

1. **Collect** the issues that passed verification this run.
2. **Decide the shape.** One integration branch for issues that belong
   together (same feature, same ticket); separate branches for unrelated
   work. Default: one integration branch per external ref.
   - Integration branch name: `evo/int-<ref>` (e.g. `evo/int-1456`).
3. **Merge** each issue branch into the integration branch, in dependency
   order. Conflicts: resolve the obvious ones; anything ambiguous goes to the
   user with both sides shown.
4. **Run the full test suite** on the merged result — the project's real test
   command, from `map.md`. Paste the output.
   - Red → the merge broke something. Fix forward if the cause is obvious and
     small; otherwise mark the newest merged issue `rework` with the failing
     output as the finding.
5. **Mark issues `done`** only after the merged suite is green.
6. **Clean up** worktrees of done issues (see `worktree` skill). Keep the
   branches until the user approves the push.

## Rules

- Never merge to `main`. Never push. The integration branch is the handoff
  artifact; the user decides what happens to it.
- Local merges are free — no approval needed.
- If nothing passed verification this run, skip this skill and say why.
