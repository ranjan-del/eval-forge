# 0004: Regression Verdicts and Diagnostic Classes

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 20 December 2026 |

## Context

The existing design defines three regression states (pass, fail, inconclusive) for CI gating. The project specification asks the framework to distinguish five situations: statistically supported regression, operationally important regression, inconclusive difference, expected variation, and measurement or evaluator failure. CI needs a small, stable set of outcomes; diagnosis needs finer labels.

## Decision

Keep the three verdicts as the CI contract and attach one diagnostic class to every verdict.

| Diagnostic class | Verdict | Condition (summary) |
|---|---|---|
| Statistically supported regression | Fail | Interval for the paired difference lies beyond the threshold in the harmful direction |
| Operationally important regression | Fail | Latency, cost, error or timeout rates exceed declared operational limits |
| Expected variation | Pass | Adequate coverage and the interval lies within the threshold |
| Inconclusive difference | Inconclusive | Interval spans the threshold, or samples are below the minimum |
| Measurement or evaluator failure | Inconclusive | Invalid run, missing baseline, coverage below minimum, or evaluator errors above limit |

Rules:

1. Inconclusive never becomes pass, in CI or in reports.
2. Every verdict reports the interval, effect size, sample counts and the policy that produced it.
3. Policies are declared in the manifest before results are seen.

## Consequences

- CI integrations need three exit codes.
- Small suites will often be inconclusive; reports must say how many more samples would be needed where this can be estimated.

## Validation

Milestone 3 acceptance criteria: fail rate on simulated null comparisons at most the configured error rate plus 1 percentage point; every below-minimum comparison returns inconclusive.
