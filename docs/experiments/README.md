# Experiments

No experiments have been run. This folder holds one file per experiment, named `EF-EXP-NNN-short-name.md`, with a machine-readable manifest alongside where useful. Failed and inconclusive experiments are kept.

## Register

| ID | Question | Hypothesis | Milestone | Status |
|---|---|---|---|---|
| EF-EXP-001 | Does the paired bootstrap verdict keep false regressions at the configured rate on simulated null comparisons? | H3 | 3 | `Not started` |
| EF-EXP-002 | How does the verdict engine compare with a mean-threshold gate on false and missed regressions? | H3 | 5 | `Not started` |
| EF-EXP-003 | How often does an aggregate improvement hide a supported slice regression? | H1 | 3 | `Not started` |
| EF-EXP-004 | Does trace-based attribution localise injected faults better than end-to-end scoring? | H4 | 5 | `Not started` |
| EF-EXP-005 | How often do judge-based conclusions change after calibration and bias correction? | H5 | 5 | `Not started` |

## Experiment Template

```markdown
# EF-EXP-NNN: Title

| Field | Value |
|---|---|
| ID | EF-EXP-NNN |
| Status | Planned, Running, Complete, Failed or Inconclusive |
| Date started | |
| Date finished | |

## Research Question
## Hypothesis
## Baseline
## Independent Variables
## Controlled Variables
## Dataset
Identifier, version, hash and licence (see docs/DATASETS.md).
## Hardware
Processor, memory, GPU if any, operating system.
## Configuration
Manifest path and evaluation IDs.
## Metrics
Primary and secondary metrics, declared before the run.
## Success Criteria
## Failure Criteria
## Execution Instructions
Exact commands to reproduce.
## Raw Results
Location and checksum of raw outputs.
## Statistical Analysis
Intervals, effect sizes, sample counts, corrections applied.
## Conclusion
## Limitations
## Follow-Up Experiments
```
