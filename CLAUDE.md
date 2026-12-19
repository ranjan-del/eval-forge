# Claude Instructions for Eval Forge

Read [AGENTS.md](AGENTS.md) and [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md) in full before starting any work. AGENTS.md is the authoritative instruction file; this file only restates the key rules.

## Key Rules

- The repository is documentation only. No capability is implemented; never describe a `Designed` or `Proposed` capability as implemented.
- Current phase: Phase 0, Milestone 0. Do not skip the baseline and reproducible benchmark milestones.
- Never fabricate citations, tool capabilities, benchmark scores or results. Unverified claims go in a pending verification list.
- Every early phase must run on a CPU-only machine; never start paid APIs or cloud resources without explicit owner approval.
- Inconclusive regression verdicts must never become pass.
- Record decisions in `docs/decisions/` and experiments in `docs/experiments/`; update `docs/PROJECT_STATUS.md` after every meaningful task.
- Do not redesign the project from scratch; extend the recorded design.
- UK English, no contractions, no em or en dashes. Do not name the owning organisation or individuals in repository files.
