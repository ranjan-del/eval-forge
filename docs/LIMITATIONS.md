# Limitations

## Current State

- No code, tests, packages or experiments exist. Every capability is a design or proposal.
- The competitive analysis is partial; several claims about existing tools are pending verification, so the project's differentiation is a hypothesis.
- No licence has been chosen.

## Methodological Limitations

| Limitation | Consequence |
|---|---|
| Hosted providers do not guarantee deterministic execution | Reproducibility is statistical; repeated runs cost more |
| Providers may change a model behind the same identifier | Provenance records the identifier but cannot detect a silent change |
| Small evaluation sets | Many comparisons will correctly return inconclusive; this can frustrate users who expect pass or fail |
| Bootstrap assumes samples represent the target distribution | Biased or narrow datasets give confident but unrepresentative intervals |
| Multiple slices and metrics | Without correction, false regressions multiply; with correction, power falls |
| LLM judges are imperfect measurements | Judge-scored metrics inherit judge bias and error; calibration needs human labels |
| Failure attribution relies on traces | Systems without traces get coarse attribution; correlation is not causation |
| Synthetic validation | Success on injected faults may not transfer to real failures |

## Scope Limitations

- RAG-specific internals belong to RagFabric and speech diagnostics to Indic Voice Bench; Eval Forge evaluates their outputs only.
- Eval Forge does not maintain benchmark task collections or leaderboards.
- Guardrail evaluation measures behaviour on supplied test cases; it is not a security audit.

## Compute and Cost

- Early phases are designed for CPU-only machines; LLM judge calibration and agent evaluation at scale may need paid APIs or a GPU, which require an approved cost estimate.

## Privacy

- Sample-level outputs can contain sensitive data. Results store references and hashes, and sensitive content stays in approved storage.
