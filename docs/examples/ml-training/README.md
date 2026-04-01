# ML Training Example

The original autoresearch domain: autonomous GPT pretraining optimization on a single GPU.

This is the reference implementation that demonstrates the experiment loop methodology. See [Karpathy's original tweet](https://x.com/karpathy/status/2029701092347630069) for context.

## Files

- **`train.py`** — GPT model, Muon/AdamW optimizer, training loop. The intervention file.
- **`prepare.py`** — Data prep, tokenizer, dataloader, evaluation harness. Read-only.
- **`analysis.ipynb`** — Jupyter notebook for analyzing experiment results.
- **`progress.png`** — Example progress visualization.

## Setup

```bash
# From repo root
uv sync
uv run docs/examples/ml-training/prepare.py
uv run docs/examples/ml-training/train.py
```

## Using This Example

To run the experiment loop with this domain, copy the ML training configuration from `skills/experiment-loop/references/domain-examples.md` into `program.md` at the repo root, then adjust file paths to point to `docs/examples/ml-training/`.

Requires a single NVIDIA GPU (tested on H100). See the main README for platform alternatives.
