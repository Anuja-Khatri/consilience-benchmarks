# pooling-2026: which bioactivity records may be pooled?

A preregistered study of whether ChEMBL potency values (IC50, Ki, Kd, EC50) for
one target may be pooled: when they are, how many pairs of records are
comparable, and do the comparable ones agree?

**Status: incomplete. There are no results to quote.**
- **First full run void:** the ChEMBL web API returned damaged pages under load (80 pages with blank assay and target fields). The first run's numbers are void (`VERIFICATION_LOG.md`).
- **Second run never finished:** the API then failed for hours, and the study was parked.
- **What is here:** the protocol and the fixed target list. The analysis scripts, the notebook and the plugin run record are withheld (see below).

> **Method and code.** The fetch, join, analysis, second-way and packaging
> scripts, the walk-through notebook and the plugin live-run record are withheld
> under The Consilience's protect-first policy. They are available to reviewers
> and collaborators on request: anuja@theconsilience.io. See
> [`../METHOD_ACCESS.md`](../METHOD_ACCESS.md).

| File | What it is |
|---|---|
| `PREREGISTRATION.md` | The protocol, committed before any analysis run (consilience-core bc61d0b, here 4dae439). |
| `targets.json` | EGFR plus the 29 MoleculeACE targets, fixed before any run. |
| `VERIFICATION_LOG.md` | Why the first run is void and the study was parked. |
