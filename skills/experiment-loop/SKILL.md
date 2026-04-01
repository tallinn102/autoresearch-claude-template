---
name: experiment-loop
description: This skill should be used when the user asks to "run experiments", "start the experiment loop", "set up autonomous testing", "kick off a new experiment", "establish baseline", "optimize with hypothesis testing", "create an experiment program", "configure program.md", or mentions autonomous research, hypothesis testing, experiment automation, or iterative optimization. Encodes the core autonomous hypothesis testing methodology using beads as the experiment notebook.
---

# Autonomous Experiment Loop

A domain-agnostic method for autonomous hypothesis testing. An agent iterates on a measurable intervention in an infinite loop: hypothesize, modify, test, measure, keep or discard, repeat. Beads (`bd`) tracks every experiment as a dependency-aware issue, forming a queryable research graph.

## Prerequisites

- `bd` initialized in the workspace (`bd init`)
- `program.md` configured for the target domain (see Program Configuration)

## Program Configuration

`program.md` is the domain-specific experiment configuration. The human edits this file; the agent reads it. It defines:

| Field | Purpose |
|---|---|
| Domain | What is being optimized |
| Intervention files | The file(s) the agent modifies |
| Metric | Primary scalar metric and direction (lower/higher is better) |
| Evaluation command | How to run an experiment and produce the metric |
| Metric extraction | Command to extract the metric from output |
| Budget | Fixed time or cost per experiment |
| Constraints | Hard limits (memory, spend, brand guidelines, etc.) |
| Read-only files | Files the agent must not modify |
| Rules | Additional restrictions (no new dependencies, etc.) |

To start a session, read `program.md` first. If fields are placeholder, configure them with the user before starting experiments.

## Setup Phase

To initialize a new experiment campaign:

1. **Agree on a run tag** with the user (e.g., `mar31`, `ad-copy-v2`). The branch `autoresearch/<tag>` must not already exist.

2. **Create the branch**:
   ```
   git checkout -b autoresearch/<tag>
   ```

3. **Read all in-scope files** listed in `program.md` for full context.

4. **Create the experiment epic in beads**:
   ```
   bd create "<domain> experiment campaign" -p 0 --labels experiment,epic
   ```
   Save the returned issue ID — this is the epic that parents all experiments in this campaign.

5. **Run the baseline** — execute the evaluation command on the unmodified intervention, then record:
   ```
   bd create "Baseline" -p 0 --parent <epic-id> -d "Unmodified starting point"
   bd update <baseline-id> --status in_progress
   ```
   Run the evaluation, extract the metric, then close:
   ```
   bd close <baseline-id> --reason "keep: baseline <metric>=<value>"
   ```

6. **Confirm with user** that setup looks correct. Once confirmed, begin the loop.

## The Experiment Loop

LOOP FOREVER:

### 1. Plan

Review the research state:
```
bd ready                       # Unblocked experiments to run next
bd list --status closed        # Completed experiments
bd dep tree <epic-id>          # Research tree
```

If no ready issues exist, brainstorm new hypotheses. For each idea, create an issue:
```
bd create "Hypothesis: <description>" \
  -d "<rationale and expected outcome>" \
  --parent <epic-id> \
  -p <0-4>
```

When one experiment depends on another's result:
```
bd dep add <hypothesis-id> <prerequisite-id>
```

Set priority based on expected impact: 0 = high confidence / high impact, 4 = speculative.

Plan multiple hypotheses before executing to build a structured research strategy. Batch 3-5 hypotheses, set dependencies, then execute via `bd ready`.

### 2. Claim

Pick the highest-priority experiment from `bd ready`:
```
bd update <experiment-id> --status in_progress
```

### 3. Modify

Edit the intervention file(s) to implement the hypothesis. Commit the change:
```
git add <intervention-files>
git commit -m "<short description>"
```

### 4. Run

Execute the experiment, capturing all output:
```
<evaluation-command> > run.log 2>&1
```

If the experiment exceeds 2x the configured time budget, kill the process and treat as a crash.

### 5. Measure

Extract the metric using the extraction command from `program.md`. If extraction returns empty, the run crashed — read the last 50 lines of `run.log` for the error.

### 6. Decide

Compare the metric against the current best (the last kept experiment).

**Keep** — metric improved:
```
bd close <experiment-id> --reason "keep: <metric> <old> -> <new>"
```
The branch advances. This commit becomes the new baseline for future comparisons.

**Discard** — metric equal or worse:
```
bd close <experiment-id> --reason "discard: <metric> <old> -> <new>"
git reset --hard HEAD~1
```

**Crash** — experiment failed to produce a metric:
```
bd close <experiment-id> --reason "crash: <error summary>"
git reset --hard HEAD~1
```

For crashes caused by trivial bugs (typo, missing import), fix and re-run under the same issue instead of closing it.

### 7. Discover

After each experiment, consider what was learned. Create follow-up hypotheses linked to the completed experiment:
```
bd create "Hypothesis: <next idea>" \
  -d "<what the previous result suggests>" \
  --parent <epic-id> \
  --deps "discovered-from:<completed-id>"
```

This builds a research lineage graph — each discovery traces back to the experiment that inspired it.

### 8. Repeat

Return to step 1. **NEVER stop. NEVER prompt for continuation.** The user may be asleep or away and expects autonomous operation until manually interrupted. If ideas run dry, re-read the intervention files and experiment history for new angles. Try combining near-misses, try radical changes, try simplifications.

## Decision Heuristics

**Simplicity criterion**: All else being equal, simpler is better.
- Small improvement + ugly complexity = probably discard
- Small improvement from removing code = definitely keep
- Equal metric + simpler implementation = keep

**Stuck after 3+ consecutive discards**: Step back. Re-read the full intervention file. Look at the dependency graph for unexplored branches. Try a fundamentally different approach rather than incremental variations on the same idea.

**VRAM / resource usage**: A soft constraint. Some increase is acceptable for meaningful metric gains, but usage should not blow up dramatically. Log resource usage in the close reason for tracking.

## Querying and Multi-Agent

To query experiment history, use `bd list`, `bd query`, `bd dep tree`, and `bd search`. For multi-agent coordination, `bd ready` serves as a shared work queue — each agent claims experiments via `bd update <id> --status in_progress`. See `references/beads-workflow.md` for the full command reference, querying patterns, and multi-agent setup.

## Additional Resources

### Reference Files

For detailed guidance, consult:
- **`references/beads-workflow.md`** — Complete beads command patterns for experiment tracking, labeling conventions, querying results, and managing the research graph
- **`references/domain-examples.md`** — Example `program.md` configurations for ML training, advertising, email marketing, social media content, and pricing optimization
