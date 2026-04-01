# Beads Experiment Notebook Workflow

Complete reference for using beads (`bd`) as the experiment tracking backbone in the autonomous experiment loop.

## Issue Lifecycle

Each experiment maps to a beads issue with this lifecycle:

```
open (planned) → in_progress (running) → closed (keep/discard/crash)
```

## Labeling Conventions

Use labels to categorize experiments for later querying:

| Label | Meaning |
|---|---|
| `experiment` | All experiment issues |
| `epic` | Campaign-level parent issue |
| `keep` | Experiment was kept (metric improved) |
| `discard` | Experiment was discarded (no improvement) |
| `crash` | Experiment crashed |
| `baseline` | The initial baseline run |

Apply labels when closing:
```bash
# On keep
bd label <id> --add keep
bd close <id> --reason "keep: metric improved 0.997 -> 0.993"

# On discard
bd label <id> --add discard
bd close <id> --reason "discard: metric worse 0.997 -> 1.005"

# On crash
bd label <id> --add crash
bd close <id> --reason "crash: OOM at 45GB"
```

## Creating Experiment Issues

### Campaign Epic

Create one epic per experiment campaign. All experiments are children of this epic:

```bash
bd create "Ad copy optimization campaign" \
  -p 0 \
  --labels experiment,epic \
  -d "Goal: minimize CPA while maintaining CTR > 1.2%"
```

### Baseline

```bash
bd create "Baseline" \
  -p 0 \
  --parent <epic-id> \
  --labels experiment,baseline \
  -d "Unmodified starting point. Establishes reference metric."
```

### Hypothesis

```bash
bd create "Hypothesis: increase learning rate to 0.04" \
  -p 1 \
  --parent <epic-id> \
  --labels experiment \
  -d "Current LR=0.02 may be too conservative. Higher LR could reach better minima in the fixed time budget. Risk: instability."
```

### Hypothesis with Dependencies

When one experiment depends on another:

```bash
# "Try LR scheduling" depends on "Increase base LR" being validated first
bd create "Hypothesis: add cosine LR schedule" \
  -p 2 \
  --parent <epic-id> \
  --labels experiment \
  --deps "blocks:<lr-experiment-id>" \
  -d "Once base LR is validated, test if cosine decay improves final metric."
```

### Discovery-Linked Hypothesis

After completing an experiment, link follow-up ideas:

```bash
bd create "Hypothesis: try 0.06 LR since 0.04 helped" \
  --parent <epic-id> \
  --labels experiment \
  --deps "discovered-from:<completed-id>" \
  -d "Increasing LR from 0.02 to 0.04 improved metric by 0.004. Testing if further increase helps."
```

## Dependency Types for Research

| Type | Research meaning | Example |
|---|---|---|
| `blocks` | Experiment B must complete before A can run | "Validate architecture before tuning hyperparams" |
| `discovered-from` | Experiment A was inspired by results of B | "Tried higher LR because lower LR helped" |
| `relates_to` | Experiments are related but independent | "Both explore optimizer changes" |
| `parent-child` | Campaign epic contains experiment | Every experiment is child of the epic |

### Adding Dependencies

```bash
# B blocks A (A depends on B completing first)
bd dep add <experiment-a> <experiment-b>

# A was discovered from B's results
bd dep add <experiment-a> <experiment-b> --type discovered-from

# A and B are related
bd dep relate <experiment-a> <experiment-b>
```

## Querying Results

### List All Experiments

```bash
bd list --status closed                    # All completed
bd list --status open                      # Planned but not yet run
bd list --status in_progress               # Currently running
```

### Filter by Outcome

```bash
bd query "label=keep"                      # All kept improvements
bd query "label=discard"                   # All discarded attempts
bd query "label=crash"                     # All crashes
```

### Search by Content

```bash
bd search "learning rate"                  # Search titles and descriptions
bd search "optimizer"                      # Find optimizer-related experiments
```

### Dependency Visualization

```bash
bd dep tree <epic-id>                      # Full research tree
bd dep list <experiment-id>                # Dependencies of one experiment
bd children <epic-id>                      # Direct children of epic
```

### Campaign Statistics

```bash
bd epic status <epic-id>                   # Completion stats
bd count                                   # Total issue count
bd query "status=closed" --json | ...      # Programmatic analysis
```

### JSON Output

Append `--json` to any command for structured output:

```bash
bd list --status closed --json
bd show <id> --json
bd query "label=keep" --json
```

## Finding Next Work

`bd ready` is the core work-selection command. It returns issues that are:
- Status: `open`
- No unresolved blocking dependencies

This makes it the natural "what should I try next?" command:

```bash
bd ready                                   # What's available to run?
```

Agents should always use `bd ready` rather than manually scanning the issue list. This respects the dependency graph and prevents running experiments whose prerequisites haven't been validated.

## Recording Metrics in Close Reasons

Since beads close reasons are free-text, encode metrics consistently for later parsing:

```
keep: val_bpb 0.9979 -> 0.9932 | vram 44.0GB | params 50.3M
discard: val_bpb 0.9932 -> 0.9950 | vram 44.2GB
crash: OOM at peak 78.3GB, killed after 120s
```

Format: `<status>: <metric_name> <old> -> <new> | <constraint1> | <constraint2>`

This allows grepping close reasons for quantitative analysis:
```bash
bd list --status closed --json | grep "keep:"
```

## Re-Baselining

In non-stationary domains (advertising, social media), the environment changes over time. Periodically re-run the baseline to detect drift:

```bash
bd create "Re-baseline check" \
  -p 0 \
  --parent <epic-id> \
  --labels experiment,baseline \
  -d "Re-run unmodified intervention to check for environment drift since <date>"
```

If the baseline metric has shifted significantly, update the reference point and note the drift in the close reason.

## Multi-Agent Patterns

### Separate Branches

Each agent works on its own branch to avoid git conflicts:
```
autoresearch/<tag>-gpu0    # Agent 1
autoresearch/<tag>-gpu1    # Agent 2
```

### Shared Beads Database

All agents share the same beads database. The workflow:
1. Agent calls `bd ready`
2. Agent claims an experiment: `bd update <id> --status in_progress`
3. Other agents see it as claimed and skip it
4. Agent completes and closes the issue
5. New hypotheses created by one agent become available to all via `bd ready`

### Sync

```bash
bd sync                    # Sync beads database with git
```

Run `bd sync` after completing experiments to ensure other agents see updated state.
