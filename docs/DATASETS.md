# Datasets

*No datasets are stored in or distributed by this repository. No dataset has been selected yet.*

## Policy

- Every dataset is registered with an identifier, version, content hash, source URL, licence, redistribution terms and declared slice dimensions.
- Large datasets are referenced, not committed; retrieval scripts and checksums make them reproducible.
- Private or licence-restricted data never appears in public artefacts; results keep references and hashes only.
- Untrusted datasets are validated before use and never trigger automatic code execution.
- Dataset ambiguity is a failure class; ambiguous items are flagged rather than silently scored.

## Planned Dataset Types

| Type | Purpose | Phase | Status |
|---|---|---|---|
| Synthetic statistical fixtures | Known null and injected effects to test intervals, verdicts and false-positive rates | 1 to 3 | `Proposed` |
| Schema fixtures | Valid and malformed manifests and result records | 1 | `Proposed` |
| Small openly licensed LLM task set | Example suite for a reproducible benchmark | 2 | `Proposed` |
| RAG fixtures with relevance labels | Retrieval metric tests | 2 | `Proposed` |
| Synthetic agent traces with injected faults | Agent metrics and attribution accuracy | 3 to 4 | `Proposed` |
| Human-labelled judge calibration set | Judge-human agreement and bias tests | 4 | `Proposed` |
| Result files from independent projects | Cross-project evaluation | 6 | `Proposed` |

## Candidate Sources

Candidate public tasks will be drawn from task collections already maintained by lm-evaluation-harness or Inspect AI, so that results can be cross-checked against those engines. Each candidate must have its licence and version verified and recorded here before use. None has been verified yet.

## Registration Template

| Field | Value |
|---|---|
| Dataset ID | |
| Version | |
| Content hash | |
| Source URL | |
| Licence | |
| Redistribution allowed | |
| Personal data present | |
| Slice dimensions | |
| Known issues | |
| Date verified | |
