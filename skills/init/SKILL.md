# init — set up EvoWork in a project

Run this once per project, from inside the project's root.

## Steps

1. **Check** the project root is a git repo. If not, stop and tell the user.
2. **Create `.evowork/`** with `issues/`, `runs/`, and `worktrees/` inside it.
3. **Gitignore the worktrees.** Add `.evowork/worktrees/` to the project's
   `.gitignore` if it is not there. Ask the user whether the rest of
   `.evowork/` (map, issues, runs) should be committed (shared with the team)
   or ignored (private). Write the choice down.
4. **Write `.evowork/config.yaml`** from the engine defaults. Set
   `autonomy_level: 1` — new projects always start supervised.
5. **Run the `survey` skill** to write `.evowork/map.md`.
6. **Register the project** in `~/EvoWork/projects.yaml` (name → absolute
   path) and add a line to `~/EvoWork/dashboard.md`.
7. **Add the pointer** to the project's `AGENTS.md` (create it if missing,
   append if it exists):

   ```markdown
   ## EvoWork

   This project uses EvoWork. Read `~/EvoWork/AGENTS.md` before doing
   agent-driven work. Project state lives in `.evowork/`.
   ```

8. **Report** to the user: map summary (5 lines max), where the state lives,
   and the autonomy level.

## Rules

- Never move or copy the project's code. Nothing leaves the project.
- If `.evowork/` already exists, stop — this project is already set up. Say
  so and show its status instead.
