# worktree — create and tear down per-issue worktrees

One issue = one branch = one worktree. Worktrees live inside the project's
`.evowork/worktrees/` (gitignored at init), created from the project's own
repo — several subagents edit the same project in parallel without touching
each other's files, sharing one object store.

## Create

```bash
git -C <project-root> worktree add -b evo/<issue-id> \
    <project-root>/.evowork/worktrees/<issue-id> <base-branch>
```

Then protect the target repo from control files:

```bash
cd <project-root>/.evowork/worktrees/<issue-id>
cat >> .git/info/exclude <<'EOF'
.evowork-brief.md
.evowork-report.md
.evowork-progress.md
.evowork-verdict.md
EOF
```

Without this, control files get committed into the branch and show up in the
PR.

## Rules

- Never share a worktree between issues or agents.
- Branch prefix is `evo/`. Base branch: the repo's default branch unless the
  issue says otherwise.
- The implementer commits locally as it goes. It never pushes.
- A `blocked` issue keeps its worktree for inspection. A `done` issue's
  worktree is torn down only after its branch is merged.

## Tear down

After merge (or after the user has inspected a blocked issue):

```bash
git -C <project-root> worktree remove <project-root>/.evowork/worktrees/<issue-id>
```

Branches are kept until the user approves the push; delete them only when
asked.
