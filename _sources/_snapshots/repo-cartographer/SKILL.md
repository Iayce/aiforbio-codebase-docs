---
name: repo-cartographer
description: >
  Produces or updates expert-level repository documentation (README, ARCHITECTURE.md,
  ADR, onboarding, runbook, API docs, OpenAPI) with doc drift detection and compliance
  overlay. Source repo GitHub raw unavailable at snapshot time; content synthesized
  from SkillsMP listing (copperlang2007/firstCALLnew).
author: copperlang2007
snapshot_note: SkillsMP-only synthesis — verify against live repo if accessible
---

# Repo Cartographer (snapshot synthesis)

## Fused into aiforbio-codebase-docs

- Every factual claim links to `path/to/file` or `path/to/file:line`
- Brownfield: compare existing docs to code before rewrite
- Doc drift: flag CLI flags, default paths, env vars that diverge from README
- Never write ad-hoc READMEs from memory without reading manifests and entry points
- Expert-level structure compressed into 4 AI4S docs instead of separate ARCHITECTURE/ADR/runbook trees

## Doc taxonomy (reference only — not default output)

| Artifact | When |
|----------|------|
| README | Project entry |
| ARCHITECTURE.md | System map |
| ADR | Non-obvious decisions |
| Runbook | Ops / how to run |
| OpenAPI | HTTP APIs (skip for pure ML repos) |

## Drift signals

- Documented CLI subcommand missing in `--help`
- Env var in docs not read in code
- Default path in README differs from constant in source
- Protocol/config name in docs not in `configs/` or argparse

## Evidence format

```
- `src/boltzgen/cli/run.py:42` — `boltzgen run` entry
```
