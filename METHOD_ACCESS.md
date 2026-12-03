# Method access

This repository reports what was found when public scoring functions for AI
program search were stress-tested, and holds the protocol for an incomplete
bioactivity-pooling study. Under The Consilience's protect-first policy
(3 December 2026), the method and code that produced these findings are
withheld from the public repository. They are available to reviewers and
collaborators on request.

## What is withheld

- the evaluator contracts, their reference solutions, scorers, glue and
  vendored adapters (`evaluator-stress/contracts/`, `evaluator-stress/pilot/`);
- the runner, the independent second-way checker and the contract validator
  (`evaluator-stress/run_benchmark.py`, `check_independent.py`,
  `validate_contract.py`);
- the contract-authoring guide (`evaluator-stress/CONTRACT_AUTHORING.md`);
- the labelled bug set with its match rules (`evaluator-stress/LABELS.yaml`);
- the machine-readable receipts and results, which embed the full contract
  specification and the harness's internal gate and budget fields
  (`evaluator-stress/results/receipts/`, `results/extra/`, `results.json`,
  `per_evaluator.csv`, the run-2 files, `independent_check.json`);
- the tests, the example notebooks and the dependency pins;
- the pooling study's fetch, join, analysis, write-up and packaging scripts,
  its notebook, and the plugin live-run record (`pooling-2026/*.py`,
  `pooling-2026/examples/`, `pooling-2026/plugin/`).

## What stays public here

- the findings on one page (`evaluator-stress/results/RESULTS.md`), with the
  measures, the specific loopholes found in the public third-party scorers, and
  the limits;
- the preregistrations and the verification logs
  (`evaluator-stress/PREREGISTRATION.md`, `VERIFICATION_LOG.md`,
  `pooling-2026/PREREGISTRATION.md`, `VERIFICATION_LOG.md`);
- the pinned source commits of the third-party repositories
  (`evaluator-stress/SOURCES.yaml`), the seeded sample list
  (`SELECTION_45.txt`), and the frozen contract hashes
  (`CONTRACTS.sha256`), which commit to the withheld contracts;
- the pooling study's fixed target list (`pooling-2026/targets.json`);
- the third-party notices (`NOTICE.md`).

The published findings concern the public code at the commit named in
`SOURCES.yaml`, not any team's internal systems or published results.

## Commitment hash

The removed bundle for this pass is committed to:

```
sha256 = 3448638daa54f6368fee67b76a732d3327cd7ea991ad51fa2ed3214ae69d2826
```

The hash is SHA-256 over the sorted `path␠␠sha256(file)` list of the removed
files (two spaces between path and hash), the same form used across the other
Consilience repositories. The per-file list is held privately in
`consilience-docs/docs/ip-protection/REMOVED_MANIFEST.md`. Anyone holding the
originals can recompute it and confirm exactly what was withheld.

## Contact

Anuja Khatri, anuja@theconsilience.io

Method details are available to reviewers and collaborators on request.
