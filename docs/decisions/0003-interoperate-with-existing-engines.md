# 0003: Interoperate With Existing Evaluation Engines

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 20 December 2026 |

## Context

Mature engines already run standard tasks, score outputs and log samples: lm-evaluation-harness logs per-sample inputs and outputs and computes bootstrap statistics; Inspect AI provides scorers with standard errors, agents, tools and sandboxing; HELM provides standardised scenarios. Rebuilding these would duplicate work and fragment results. See [../COMPETITIVE_ANALYSIS.md](../COMPETITIVE_ANALYSIS.md).

## Decision

Eval Forge complements existing engines. It reuses established task definitions and imports sample-level results through adapters into its own manifest and result format, then applies paired comparison, verdicts and attribution. It runs systems directly only where no suitable engine exists (for example application-specific RAG or agent workflows).

The first import adapter will target either Inspect AI logs or lm-evaluation-harness sample logs; the choice is made at the start of Milestone 2 and recorded as a new decision.

## Consequences

- Adapter correctness becomes a test target: imported aggregates must match the engine's own reported values.
- Eval Forge depends on external log formats that can change; adapters pin supported versions.
- Original work concentrates on manifests, statistical verdicts and attribution.
