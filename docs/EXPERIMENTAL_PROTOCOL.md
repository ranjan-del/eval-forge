# Experimental Protocol

*Status: `Designed`. This protocol governs every evaluation comparison and every experiment recorded in [experiments/](experiments/README.md).*

## Before a Run

1. Define primary metrics, secondary metrics, slices and regression thresholds, and record them in the manifest policy before any result is seen.
2. Freeze task, dataset and evaluator versions; record the dataset hash.
3. Pin model, prompt, tool and generation settings; record the model version where the provider exposes one.
4. Choose paired sample IDs shared by baseline and candidate, and seeds where supported.
5. Choose the number of repetitions; hosted providers are never assumed to be deterministic.
6. Define cost and latency boundaries; paid runs need an approved cost estimate.
7. For judge-scored metrics, record the rubric, judge prompt, judge model and the human-labelled calibration set.

## During a Run

- Record every sample outcome, including errors, timeouts and skipped samples, with a structured status.
- Record latency, tokens and cost per sample.
- Capture traces where the system produces them.
- Do not change any pinned field mid-run; a change starts a new evaluation ID.

## After a Run

1. Validate sample coverage and failures; a run with coverage below the policy minimum is invalid.
2. Compare baseline and candidate on matched cases only.
3. Report score distributions, paired differences, bootstrap confidence intervals, effect sizes and sample counts.
4. Analyse slices and error categories; apply multiple-comparison correction when several slices or metrics are tested.
5. Classify failures using the taxonomy in [ARCHITECTURE.md](ARCHITECTURE.md).
6. Preserve sample-level results subject to privacy and licence rules.

## Statistical Methods

| Method | Use |
|---|---|
| Paired bootstrap | Interval for the difference between baseline and candidate on identical samples |
| Cluster bootstrap | When samples are grouped (for example several questions per document) |
| Effect size | Magnitude of the paired difference, reported with its interval |
| Repeated evaluation | Variance of non-deterministic systems; repetitions resampled within samples |
| Variance analysis | Separate sample variance from repetition variance |
| Multiple-comparison correction | When several metrics or slices are tested |
| Inter-rater and judge-human agreement | Reliability of human and judge labels |
| Position and verbosity bias tests | Order swapping and length-controlled pairs for judges |
| Stratification | Report results per declared slice |

Assumptions are stated in each report. No significance claim is made with inadequate samples.

## Regression States

| Verdict | Meaning |
|---|---|
| **Pass** | Adequate coverage and no meaningful regression beyond the configured threshold. |
| **Fail** | Evidence of regression beyond the threshold. |
| **Inconclusive** | Insufficient samples, high variance, missing baseline or invalid run. |

Inconclusive must never silently become pass. Each verdict carries one of five diagnostic classes: statistically supported regression, operationally important regression, inconclusive difference, expected variation, or measurement or evaluator failure. See [decisions/0004-regression-verdicts.md](decisions/0004-regression-verdicts.md).

## Human Review

Prioritise large disagreements, judge disagreement, safety impact and high-value cases. Record reviewer instructions and adjudication rules. Measure inter-rater agreement before using human labels to calibrate a judge.

## Failure Attribution

Use execution traces and controlled reruns (changing one component at a time) to support attribution. Report attribution as a likely cause with its evidence. Do not claim causal root cause from correlation alone.

## Reproducibility Requirements

- A run must be reproducible from its manifest and stored artefacts.
- Rescoring stored outputs must reproduce stored metric values exactly.
- Re-execution against non-deterministic systems is reproducible only statistically; report the observed variance.

## Benchmark Hygiene

- Separate setup time from execution time; include warm-up where latency is measured.
- Record hardware and software versions.
- Repeat measurements and preserve raw observations.
- Do not cherry-pick runs, slices or metrics after seeing results.
