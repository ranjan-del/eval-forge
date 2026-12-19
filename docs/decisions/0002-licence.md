# 0002: Licence

| Field | Value |
|---|---|
| Status | Pending owner decision |
| Date | 20 December 2026 |

## Context

The repository has no licence file. Without one, others have no right to use, copy, modify or distribute the work, and contributions cannot be accepted on clear terms. No existing code is being relicensed because none exists.

## Options Considered

| Option | Assessment |
|---|---|
| Apache 2.0 | Permissive; explicit patent grant; contribution terms built in; matches HELM, DeepEval, Ragas and MLflow |
| MIT | Permissive and short; no explicit patent grant; matches lm-evaluation-harness, Inspect AI and promptfoo |
| Copyleft (for example GPL 3.0) | Restricts adoption inside proprietary CI pipelines, which are a main target use |
| No licence | Blocks reuse and contributions |

## Recommendation

Apache 2.0, for its explicit patent grant and contribution terms, and its compatibility with the permissive licences of the engines Eval Forge plans to import from.

## Decision

Pending. The owner must choose a licence before external contributions are accepted or code is released. Until then the README states that no licence has been chosen.

## Consequences

- No `LICENSE` file is added until the owner decides.
- When decided, add the `LICENSE` file, update the README licence section and CITATION.cff, and mark this record Accepted.
