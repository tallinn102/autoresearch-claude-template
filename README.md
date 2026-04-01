# autoresearch

A domain-agnostic workspace for autonomous hypothesis testing. An AI agent runs experiments in an infinite loop — hypothesize, modify, test, measure, keep or discard, repeat — while you sleep.

Originally built for [GPT pretraining optimization](https://x.com/karpathy/status/2029701092347630069) by @karpathy. Generalized into a reusable framework that applies the same method to any domain with a measurable metric: ML training, advertising campaigns, email marketing, pricing optimization, content strategy, and more.

## How It Works

Three things define an experiment:

| Component | What it is | Who controls it |
|---|---|---|
| `program.md` | Domain configuration — metric, intervention files, constraints, budget | Human |
| Intervention file(s) | The thing being optimized (model code, ad copy, email template, etc.) | Agent |
| Beads (`bd`) | Experiment notebook — tracks every hypothesis, result, and research lineage | Agent |

The human writes `program.md` to define the domain. The agent reads it, then runs the experiment loop autonomously using beads to track everything.

## The Method

```
SETUP
  1. Configure program.md for target domain
  2. Create experiment branch + beads epic
  3. Run baseline, record in beads

LOOP FOREVER
  1. Plan    → bd ready (pick next experiment)
  2. Claim   → bd update <id> --status in_progress
  3. Modify  → edit intervention file, git commit
  4. Run     → execute evaluation, capture output
  5. Measure → extract metric from output
  6. Decide  → keep (advance branch) or discard (git reset)
  7. Record  → bd close <id> --reason "keep/discard: metric old -> new"
  8. Discover → create follow-up hypotheses from findings
```

The agent never stops. ~12 experiments/hour for fast domains (ML training). ~2-3/week for slow domains (ad campaigns). You wake up to a dependency graph of experiments and a better system.

## Prerequisites

**[uv](https://docs.astral.sh/uv/)** — Python project manager:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**[beads](https://github.com/steveyegge/beads)** (`bd`) — dependency-aware issue tracker used as the experiment notebook:
```bash
# macOS
brew install steveyegge/tap/beads

# Linux / other
curl -sSL https://raw.githubusercontent.com/steveyegge/beads/main/scripts/install.sh | bash
```

Verify both are available:
```bash
uv --version
bd --version
```

## Quick Start

```bash
# 1. Clone and install Python dependencies
git clone <this-repo> && cd autoresearch
uv sync

# 2. Initialize beads
bd init

# 3. Configure program.md for your domain
#    See skills/experiment-loop/references/domain-examples.md for templates

# 4. Start your agent in this repo and prompt:
#    "Read program.md and let's kick off a new experiment."
```

## Project Structure

```
program.md                          — domain config (human edits this)
skills/experiment-loop/
  SKILL.md                          — the experiment loop method
  references/
    beads-workflow.md               — beads command patterns
    domain-examples.md              — example configs for ML, ads, email, etc.
docs/examples/ml-training/
  train.py                          — reference: GPT model + training loop
  prepare.py                        — reference: data prep + evaluation
  analysis.ipynb                    — reference: experiment analysis notebook
AGENTS.md                           — agent session instructions (from beads)
.beads/                             — experiment database
```

## Design Principles

- **One metric.** Optimize for one scalar. Constrain everything else.
- **Fixed budget.** Every experiment gets the same resource envelope (time, cost, impressions). This makes results directly comparable.
- **Binary ratchet.** Keep or discard. The branch only moves forward.
- **Beads-native.** Every experiment is a trackable issue with dependencies, lineage, and close reasons. No more flat logs.
- **Domain-agnostic.** The method is the same whether you're training a neural network or testing ad copy. Only `program.md` changes.

## ML Training Example

The original use case is preserved in `docs/examples/ml-training/`. It's a single-GPU GPT pretraining setup from [nanochat](https://github.com/karpathy/nanochat) with a fixed 5-minute time budget.

```bash
# One-time data prep
uv run docs/examples/ml-training/prepare.py

# Single training run
uv run docs/examples/ml-training/train.py
```

See `docs/examples/ml-training/README.md` for details and `skills/experiment-loop/references/domain-examples.md` for the ML-specific `program.md` configuration.

## License

MIT
