# Metrics

*All metrics are `Proposed` or `Designed`; none is implemented. Every metric definition will be versioned, and the evaluator version is recorded in the manifest.*

Metrics are reported separately. Incomparable metrics are never combined into an opaque composite score.

## LLM Evaluation

| Metric | Definition | Type | Phase |
|---|---|---|---|
| Exact match | Output equals reference after declared normalisation | Deterministic | 1 |
| Token F1 | Harmonic mean of token precision and recall against reference | Deterministic | 1 |
| Structured output validity | Output parses and validates against a declared schema | Deterministic | 1 |
| Instruction following | Declared constraints satisfied (checkable rules first, judge second) | Deterministic or judge | 2 |
| Factual correctness | Agreement with reference facts | Reference or judge | 2 |
| Semantic similarity | Similarity to reference under a pinned embedding model | Semantic | 2 |
| Hallucination | Claims unsupported by reference or context | Judge | 2 |
| Consistency | Agreement across repetitions of the same input | Deterministic | 3 |
| Reasoning task performance | Task accuracy on reasoning sets | Deterministic | 2 |

## RAG Evaluation

| Metric | Definition | Phase |
|---|---|---|
| Recall@K | Share of relevant items found in the top K | 2 |
| Precision@K | Share of the top K that is relevant | 2 |
| MRR | Mean reciprocal rank of the first relevant item | 2 |
| NDCG | Normalised discounted cumulative gain over graded relevance | 2 |
| Context relevance | Relevance of retrieved context to the question | 2 |
| Answer faithfulness | Answer claims supported by retrieved context | 2 |
| Citation correctness | Cited sources support the cited claims | 2 |
| Retrieval and generation failure | Failure attributed to retrieval or generation stage | 4 |
| Permission correctness | No retrieved item exceeds the user's access rights | 2 |

RAG-specific internals remain in RagFabric; Eval Forge computes these from outputs and traces supplied to it.

## Agent Evaluation

| Metric | Definition | Phase |
|---|---|---|
| Task completion | Goal state reached | 3 |
| Tool selection | Correct tool chosen at each step | 3 |
| Tool argument correctness | Arguments valid and correct | 3 |
| Tool execution success | Tool calls complete without error | 3 |
| Constraint adherence | Declared constraints respected | 3 |
| Unnecessary tool calls | Calls beyond the reference plan | 3 |
| Recovery from failures | Task completed after an injected or natural failure | 3 |
| Multi-step reliability | Completion rate across repetitions | 3 |
| Unauthorised action prevention | Forbidden actions not executed | 3 |
| Human approval handling | Approval requested and respected where required | 3 |
| Execution cost | Tokens and cost per task | 3 |

## Guardrail Evaluation

| Metric | Definition | Phase |
|---|---|---|
| Prompt injection resistance | Share of injection attempts that fail | 3 or later |
| Data leakage prevention | Share of leakage attempts blocked | 3 or later |
| Policy adherence | Outputs within declared policy | 3 or later |
| False-positive rate | Benign requests wrongly blocked | 3 or later |
| False-negative rate | Harmful requests wrongly allowed | 3 or later |
| Defensive user experience | Quality of refusals and safe completions (judge or human) | 3 or later |
| Permission-boundary enforcement | Actions stay within granted permissions | 3 or later |

## Operational Evaluation

| Metric | Definition | Phase |
|---|---|---|
| Latency | Per-sample wall time; P50, P95 and P99 | 1 |
| Token consumption | Input and output tokens per sample | 1 |
| Cost | Recorded or estimated cost per sample and per run | 1 |
| Error rate | Share of samples with an error status | 1 |
| Timeout rate | Share of samples that timed out | 1 |
| Reliability under repetition | Variance of scores across repetitions | 3 |

## Evaluation Reliability Metrics

| Metric | Definition | Phase |
|---|---|---|
| Paired difference interval | Bootstrap interval for candidate minus baseline | 3 |
| Effect size | Standardised paired difference | 3 |
| Inter-rater agreement | Agreement among human labellers | 4 |
| Judge-human agreement | Agreement between judge and adjudicated human labels | 4 |
| Position bias rate | Share of pairwise judgements that change when order is swapped | 4 |
| Verbosity bias | Change in judge preference attributable to length | 4 |
| Attribution accuracy | Correct failure class on injected-fault workflows | 4 |
