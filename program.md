# Experiment Program

Domain-specific configuration for the autonomous experiment loop. Fill in each section before starting experiments. See `skills/experiment-loop/references/domain-examples.md` for complete examples across different domains.

## Domain

<!-- What is being optimized? One sentence. -->

## Intervention Files

<!-- The file(s) the agent modifies. One file is ideal; list all if multiple. -->

-

## Primary Metric

<!-- The single scalar metric to optimize. Specify name and direction. -->

- Metric:
- Direction: <!-- lower is better / higher is better -->

## Evaluation Command

<!-- The shell command to run an experiment. Should write output to run.log. -->

```bash

```

## Metric Extraction

<!-- Command to extract the primary metric from run.log after a run. -->

```bash

```

## Budget

<!-- Fixed resource envelope per experiment: time, cost, impressions, sample size, etc. -->

## Constraints

<!-- Hard limits that must not be violated. Experiments violating constraints are discarded regardless of metric improvement. -->

-

## In-Scope Files

<!-- All files the agent should read for context at the start of each session. -->

- `program.md`
-

## Rules

<!-- What the agent cannot do. List immutable files, forbidden actions, dependency constraints. -->

- Do not modify:
- Do not install:
-
