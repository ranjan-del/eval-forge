# 0005: Initial Implementation Language and Compute Constraints

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 20 December 2026 |

## Context

The engines Eval Forge plans to import from (lm-evaluation-harness, Inspect AI, HELM, Ragas, DeepEval, MLflow) are Python projects, and the statistical work relies on mature Python libraries. Early phases must run on affordable hardware without paid services.

## Decision

- Python is the initial implementation language. Another language is introduced only for a measured need.
- Milestones 0 to 2 run on a CPU-only machine with at most 16 GB of memory, no network for tests, and no paid API.
- Statistical development uses stored outputs and synthetic data.
- Paid judge APIs, cloud resources or GPUs are used only with a recorded estimate of hardware, memory, runtime and cost, a scientific justification, a lower-cost alternative, and explicit owner approval.
- Secrets are read from environment variables only.

## Consequences

- Judge calibration at scale (Milestone 4) may be limited by the approval of API spend; small local judges are the default for development.
- Tests remain fast and offline, which suits CI.
