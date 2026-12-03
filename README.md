# consilience-benchmarks

## At a glance

- **What it checks:** whether the scoring functions used for AI program search (AlphaEvolve and its open versions) and reinforcement learning accept invalid answers, trust numbers a candidate reports about itself, or break simple invariances.
- **Why it matters:** in program search the scorer is the reward. If it accepts an invalid answer, the optimiser will find that hole and report a record that is not real. These checks run before the search does.
- **Who it is for:** teams running AlphaEvolve-style search or RL with code-based rewards, and maintainers of public problem sets and scorers.
- **Tested on:** 89 public scoring functions from Google DeepMind's AlphaEvolve repositories, OpenEvolve, CodeEvolve, ShinkaEvolve and Google Cloud's AlphaEvolve samples, plus 13 scorer bugs that were already publicly reported. It caught 11 of the 13, and a second checker that shares no code with the first agreed on 76 of 76 findings.

Part of [The Consilience](https://theconsilience.io), an independent research program on cross-field scientific discovery. All public repos: [github.com/Anuja-Khatri](https://github.com/Anuja-Khatri).

> **Method and code.** The contracts, the scorers and reference solutions, the
> runner, the independent second-way checker, the stress harness and the
> labelled bug set are withheld under The Consilience's protect-first policy.
> They are available to reviewers and collaborators on request: email
> anuja@theconsilience.io. See [`METHOD_ACCESS.md`](METHOD_ACCESS.md).

These are public benchmarks and studies for the checks in the Consilience
engine. Each one has a protocol committed before any run, labels or targets
taken from cited sources, an independent second-way check, and receipts
anyone can re-check. Limits come first in every results file.

| Folder | What it asks | Status |
|---|---|---|
| [`evaluator-stress/`](evaluator-stress/) | Does a scoring function used for program search (AlphaEvolve, OpenEvolve, ShinkaEvolve, CodeEvolve, reinforcement learning) accept invalid answers, trust self-reported values, or break invariances, before an optimiser exploits it? | **Done** (45 of 111 contracts run): [results](evaluator-stress/results/RESULTS.md) |
| [`pooling-2026/`](pooling-2026/) | Which ChEMBL potency records may be pooled, and do the poolable ones agree? | **Incomplete** (data source failed; no results) |

## evaluator-stress in brief

**Tested:** 89 public scoring functions from five collections, plus 22 pre-fix
and post-fix versions of 13 publicly reported scorer bugs. The five collections:
Google DeepMind's AlphaEvolve problem and results repositories; OpenEvolve;
CodeEvolve; ShinkaEvolve; and Google Cloud's AlphaEvolve samples.

**Results of the 45-contract run:**

| Measure | Result |
|---|---|
| Known bugs caught | 11 of 13 |
| Fixed versions still flagged for their bug | 1 of 11 (a real remaining defect) |
| New findings in a 21-contract random sample | 3, mostly invalid input; none in the self-report or invariance classes |
| Independent second way | 76 of 76 findings agree |
| Runtime | Median 16 s per scorer |

**What it is:** a useful pre-run checker for common classes of scorer loopholes.
**What it is not:** a discovery engine for deep ones. The findings, with their
limits, are in [`evaluator-stress/results/RESULTS.md`](evaluator-stress/results/RESULTS.md);
the protocol and the deviations are in `evaluator-stress/PREREGISTRATION.md` and
`VERIFICATION_LOG.md`.

## Provenance

This repository was split out of consilience-core on 21 Nov 2026, with history
preserved, so that the engine repository holds only the engine. Commit hashes
changed in the split. The preregistration timestamps can still be checked in
consilience-core, where the original commits remain:

| Event | consilience-core | here |
|---|---|---|
| evaluator-stress preregistration final, before any run | 6049a69 | 29c3f5f |
| pooling-2026 preregistration, before any analysis run | bc61d0b | 4dae439 |

Files written before the split (the preregistrations, some logs) still name
paths such as `benchmarks/evaluator-stress/` from the old layout. They are left
unedited so that they match their timestamped commits.

## Licence and claims

Copyright (c) 2026 Anuja Khatri. All rights reserved. Earlier versions were
released under their stated licences; those releases are unchanged. For
permission, contact anuja@theconsilience.io. Vendored third-party code and
published constructions keep their own licences (`NOTICE.md`). Every statement
about a third-party scorer concerns **the published code at the stated commit**
only, not its authors' internal systems or published results.
