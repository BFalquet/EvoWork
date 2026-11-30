# survey — write or refresh the one-page map

The map is how every later task gets oriented. It is deliberately shallow:
one page, bird's eye. A deep audit takes long and rots fast.

## When to run

- At `init` (first survey).
- When a task arrives and `.evowork/map.md` is missing.
- At handoff, to refresh — see below.
- When the user asks.

## First survey

Delegate to a `surveyor` agent (see `~/EvoWork/agents/surveyor.md`). Give it
the project root and the template at `~/EvoWork/templates/map.md`. It writes
`.evowork/map.md` covering exactly:

1. **Purpose** — one sentence.
2. **Entry points** — where execution starts (main files, CLI commands, API
   routes).
3. **Modules** — the main directories/packages, one line each: what it's for.
4. **Data flow** — how data moves between modules, in a few lines.
5. **Conventions** — naming, style, layout rules a newcomer would trip on.
6. **Build and test** — the exact commands.

Hard cap: one page. If it doesn't fit, cut detail. The map is for
orientation, not reference.

## Refresh at handoff

After each run's merges:

1. List what the merged branches changed: new files, deleted files, renamed
   modules, new commands.
2. Compare against the map. Only **shape changes** matter — a new module, a
   moved entry point, a new build command. A changed function body does not.
3. Edit only the affected lines of `map.md`.
4. Show the map diff at handoff along with everything else. If the user
   objects, revert it.

## Rules

- Never document internals function by function. That is what code is for.
- Write for a newcomer: simple language, real paths, real commands.
- The map must stay true. A wrong map is worse than no map — when in doubt,
  check the repo, not your memory.
