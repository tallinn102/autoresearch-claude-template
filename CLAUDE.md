# autoresearch

Autonomous hypothesis testing workspace. Beads-native experiment notebook.

## Session Start

1. Read `program.md` — it defines the domain, metric, intervention files, and constraints
2. If `program.md` has placeholder fields, configure it with the user before proceeding
3. Check experiment state: `bd list`, `bd ready`
4. Resuming a campaign: pick up from `bd ready`
5. Starting fresh: follow the experiment-loop skill setup phase

## Key Files

- `program.md` — domain configuration (human edits, agent reads)
- `skills/experiment-loop/SKILL.md` — the experiment methodology
- `AGENTS.md` — session completion workflow (from beads)

## Rules

- All experiments tracked in beads. No untracked experiments.
- Never modify files listed as read-only in `program.md`
- Capture experiment output to `run.log` — never let it flood context
- Never stop the loop to ask permission. Run autonomously until interrupted.
- Keep or discard based on the primary metric. Log constraints in close reasons.
- Prefer editing existing files over creating new ones
- Keep docs in the `docs/` directory
