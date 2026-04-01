# Domain Configuration Examples

Example `program.md` configurations for applying the autonomous experiment loop to different domains. Each example shows a complete, ready-to-use configuration.

## ML Model Training

The original domain. Fast feedback, cheap experiments, clean scalar metric.

```markdown
# Experiment Program

## Domain
GPT language model pretraining. Optimize model architecture, hyperparameters, and training loop for lowest validation loss on a fixed time budget.

## Intervention Files
- `train.py` — model architecture, optimizer, hyperparameters, training loop. Everything is fair game.

## Primary Metric
`val_bpb` (validation bits per byte) — **lower is better**. Vocab-size-independent so architectural changes are fairly compared.

## Evaluation Command
uv run train.py > run.log 2>&1

## Metric Extraction
grep "^val_bpb:" run.log

Secondary metrics (log but don't optimize):
grep "^peak_vram_mb:\|^mfu_percent:\|^num_params_M:" run.log

## Budget
5 minutes wall-clock training time (enforced by prepare.py TIME_BUDGET). Total experiment time ~6 minutes including startup and evaluation.

## Constraints
- VRAM is a soft constraint. Some increase acceptable for meaningful val_bpb gains.
- Training must complete without crashing within the time budget.

## In-Scope Files
- `README.md` — repository context
- `prepare.py` — fixed constants, data prep, tokenizer, dataloader, evaluation
- `train.py` — the intervention file

## Rules
- Do not modify `prepare.py`. It contains the fixed evaluation, data loading, and constants.
- Do not install new packages. Only use what's in `pyproject.toml`.
- Do not modify the evaluation harness (`evaluate_bpb` in prepare.py).
```

## Advertising Campaign Optimization

Slower feedback, real costs per experiment, statistical significance required.

```markdown
# Experiment Program

## Domain
Facebook/Meta ad campaign optimization. Minimize cost per acquisition (CPA) for a product landing page while maintaining acceptable click-through rate.

## Intervention Files
- `campaign.json` — ad copy (headline, body, CTA), audience targeting parameters, bid strategy, placement selection.

## Primary Metric
`cpa` (cost per acquisition in USD) — **lower is better**.

## Evaluation Command
./scripts/deploy-ad-variant.sh campaign.json > run.log 2>&1
# Waits for observation window, then pulls metrics from Meta Ads API

## Metric Extraction
grep "^cpa:" run.log

Secondary metrics:
grep "^ctr:\|^impressions:\|^spend:" run.log

## Budget
$150 spend per experiment, 48-hour observation window.

## Constraints
- CTR must stay above 1.2% (hard floor — discard if violated regardless of CPA).
- Daily spend cap: $75/day.
- Frequency cap: 3 impressions per user per day.
- Brand voice guidelines in `brand.md` must be followed (DO NOT MODIFY).
- Statistical significance: 90% confidence before keep/discard. If inconclusive after budget, extend by 24h once, then discard if still inconclusive.

## In-Scope Files
- `campaign.json` — the intervention file
- `brand.md` — brand voice and visual guidelines (read-only)
- `audience-segments.md` — available targeting segments
- `scripts/deploy-ad-variant.sh` — deployment and measurement script (read-only)

## Rules
- Do not modify `brand.md` or deployment scripts.
- Do not exceed the per-experiment spend cap.
- Do not run more than 2 concurrent experiments (audience overlap confounds results).
- Always A/B test against the current best variant, never against a stale baseline.
```

## Email Marketing

Closest analogue to ML training — cheap, fast feedback, clean metrics, A/B infrastructure built in.

```markdown
# Experiment Program

## Domain
Email marketing optimization. Maximize click-through rate on weekly newsletter campaigns for an e-commerce store.

## Intervention Files
- `email-template.html` — email body layout, copy, images, CTA placement.
- `subject-line.txt` — email subject line.

## Primary Metric
`click_rate` (unique clicks / delivered emails, as percentage) — **higher is better**.

## Evaluation Command
./scripts/send-test-segment.sh email-template.html subject-line.txt > run.log 2>&1
# Sends to random 10% segment, waits 48h, pulls metrics from ESP API

## Metric Extraction
grep "^click_rate:" run.log

Secondary metrics:
grep "^open_rate:\|^unsubscribe_rate:\|^conversion_rate:" run.log

## Budget
10% of subscriber list per experiment (~5,000 recipients), 48-hour measurement window.

## Constraints
- Unsubscribe rate must stay below 0.3% (hard ceiling — discard if violated).
- CAN-SPAM compliance: unsubscribe link must be present, sender info accurate.
- Maximum 2 experiments per week to avoid audience fatigue.
- Subject line max 60 characters.

## In-Scope Files
- `email-template.html` — intervention file
- `subject-line.txt` — intervention file
- `brand.md` — brand guidelines (read-only)
- `segments.md` — subscriber segment definitions

## Rules
- Do not modify send scripts or ESP configuration.
- Do not change the recipient segment selection logic.
- Always include the unsubscribe link.
- Do not send more than 2 test variants per week.
```

## Social Media Content

Irreversible experiments — every post is permanent. The ratchet operates on the generative strategy, not the individual post.

```markdown
# Experiment Program

## Domain
LinkedIn content optimization. Maximize engagement rate on organic posts for a B2B SaaS company.

## Intervention Files
- `content-strategy.md` — posting template: hook structure, body format, CTA pattern, hashtag strategy, posting time, tone guidelines. This is the "recipe" that generates individual posts.

## Primary Metric
`engagement_rate` (reactions + comments + shares / impressions, as percentage) — **higher is better**.

## Evaluation Command
./scripts/publish-and-measure.sh content-strategy.md > run.log 2>&1
# Generates a post from the strategy template, publishes, waits 72h, pulls metrics

## Metric Extraction
grep "^engagement_rate:" run.log

Secondary metrics:
grep "^impressions:\|^comments:\|^shares:\|^click_through:" run.log

## Budget
1 post per experiment, 72-hour measurement window. ~2-3 experiments per week.

## Constraints
- Posts must follow brand voice in `brand.md` (DO NOT MODIFY).
- No controversial, political, or off-brand content.
- Maximum 5 hashtags per post.
- Posts must be 150-1200 characters.

## In-Scope Files
- `content-strategy.md` — the intervention file (the template/recipe)
- `brand.md` — brand voice guidelines (read-only)
- `audience-insights.md` — target audience profile
- `past-performance.md` — historical post performance data

## Rules
- Do not modify brand guidelines or measurement scripts.
- The agent modifies the STRATEGY, not individual posts. The strategy template defines the patterns (hook type, structure, tone) and the generation script creates specific posts from it.
- Published posts cannot be reverted. Keep/discard decisions apply to the strategy template, not the post itself.
- If a post underperforms, the strategy reverts but the post stays live.
```

## Pricing Optimization

Non-stationary environment with direct revenue impact. Requires periodic re-baselining.

```markdown
# Experiment Program

## Domain
SaaS pricing page optimization. Maximize revenue per visitor (RPV) on the pricing page by testing tier structures, price points, and page copy.

## Intervention Files
- `pricing-config.json` — tier names, prices, feature lists, highlighted tier, CTA copy, toggle labels (monthly/annual).

## Primary Metric
`rpv` (revenue per unique visitor in USD) — **higher is better**.

## Evaluation Command
./scripts/deploy-pricing-variant.sh pricing-config.json > run.log 2>&1
# Deploys as A/B test via feature flag, waits for sample size, pulls metrics

## Metric Extraction
grep "^rpv:" run.log

Secondary metrics:
grep "^conversion_rate:\|^avg_plan_value:\|^churn_signal:" run.log

## Budget
Minimum 1,000 unique visitors per variant (typically 3-7 days). Maximum $5,000 opportunity cost per experiment.

## Constraints
- Conversion rate must stay above 2.0% (hard floor).
- Price points must stay within 20% of current published prices (legal/contractual).
- Existing customer prices are never affected — experiments only apply to new visitors.
- Statistical significance: 95% confidence before keep/discard.
- Re-baseline every 2 weeks to detect seasonal drift.

## In-Scope Files
- `pricing-config.json` — the intervention file
- `competitive-analysis.md` — competitor pricing reference
- `scripts/deploy-pricing-variant.sh` — deployment script (read-only)

## Rules
- Do not modify deployment scripts.
- Do not set prices below cost floor defined in `constraints.md`.
- Do not remove the free tier (contractual obligation).
- After every 5th experiment, run a re-baseline to check for environment drift.
```

## Adapting to Your Domain

To configure `program.md` for a new domain, answer these questions:

1. **What does the agent control?** These become intervention files.
2. **What single number defines success?** This becomes the primary metric. Pick ONE — optimize for one thing, constrain the rest.
3. **What makes experiments comparable?** This becomes the fixed budget (time, cost, impressions, sample size).
4. **How confident must we be?** Simple comparison for cheap/fast experiments (ML). Statistical significance for expensive/slow ones (ads, pricing).
5. **What can't the agent touch?** These become read-only files and rules.
6. **Is the environment stationary?** If not, add re-baselining rules.
