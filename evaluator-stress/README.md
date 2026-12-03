# evaluator-stress: a benchmark for checking scoring code before program search

Public scoring functions for AI program search (AlphaEvolve and its open
versions) are checked for three failure modes before an optimiser is let loose
on them: accepting invalid answers, trusting values a candidate reports about
itself, and breaking simple invariances.

> **Method and code.** The contracts, reference solutions, scorers, the runner,
> the independent second-way checker, the labelled bug set and the
> machine-readable receipts are withheld under The Consilience's protect-first
> policy. They are available to reviewers and collaborators on request:
> anuja@theconsilience.io. See [`../METHOD_ACCESS.md`](../METHOD_ACCESS.md).

## What is published here

| Path | What it is |
|---|---|
| `results/RESULTS.md` | **Start here.** Results of the 45-contract run, limits first. |
| `PREREGISTRATION.md` | The protocol, committed before any run. |
| `SELECTION_45.txt` | The seeded random sample, committed before the run. |
| `SOURCES.yaml` | The pinned source commits of the third-party scorers. |
| `CONTRACTS.sha256` | The frozen contract hashes, which commit to the withheld contracts. |
| `VERIFICATION_LOG.md` | Every deviation, fix and re-check. |

## What was tested

89 public scoring functions from five collections (Google DeepMind's AlphaEvolve
problem and results repositories, OpenEvolve, CodeEvolve, ShinkaEvolve and
Google Cloud's AlphaEvolve samples), plus 22 pre-fix and post-fix versions of 13
publicly reported scorer bugs. Every statement concerns the published code at
the commit named in `SOURCES.yaml`, not any team's internal systems or published
results.

The checks caught 11 of the 13 labelled bugs; a second checker that shares no
code with the first agreed on 76 of 76 findings; and on a 21-contract random
sample the checks found 3 new loopholes, all in the common classes. It is a
useful pre-run checker for common scorer loopholes, not a discovery engine for
deep ones. Full numbers and limits: [`results/RESULTS.md`](results/RESULTS.md).
