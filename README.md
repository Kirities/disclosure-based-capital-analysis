# A stronger capital ratio as credit risk-weighted assets rise

*Capital decomposition and reverse stress testing at Affin Hwang Investment Bank*

[中文](README.zh-CN.md) · [Full report](docs/en/report.md) · [Python analysis](scripts/analyze.py)

The consolidated common equity tier 1 (CET1) ratio at Affin Hwang Investment Bank Berhad (AHIBB) rose **230 basis points** in 2025, even as credit risk-weighted assets rose by **RM215.3 million**. The CET1 ratio climbed from 35.273% to 37.573%.

The bank’s Pillar 3 disclosures explain the apparent paradox. Market and operational risk-weighted assets (RWA) fell by a combined RM394.3 million. The resulting decline in total RWA accounts for **about 95%** of the ratio improvement. At year-end 2025, credit risk represented 64.5% of RWA, up from 53.7% a year earlier.

![RWA composition](results/figures/rwa-composition.svg)

Across all 24 orders of replacing CET1 and the three RWA components, lower market RWA adds **3.468 percentage points** to the consolidated ratio on average. Higher credit RWA offsets **2.665 points**. Operational RWA accounts for most of the difference between the group and bank improvements. [Component estimates](results/component-effects.csv) report means and ranges.

![CET1](results/figures/component-effects.svg)

## Research findings

| Analysis | Result | Evidence status |
|---|---|---|
| Consolidated CET1 ratio | 35.273% in 2024 to 37.573% in 2025 | Public disclosure |
| Symmetric ratio decomposition | +0.108 percentage points from capital and +2.193 from RWA | Computed from disclosed amounts |
| Consolidated risk composition | Total RWA −5.84%; credit RWA +13.10% | Computed from public disclosure |
| Standalone comparison | CET1 improvement +0.872 percentage points; total RWA −1.96% | Computed from disclosed amounts |
| Reverse stress at a 20% analytical reference | Consolidated loss capacity falls from RM506.6m to RM218.3m when RWA rises by 50% | Stress scenario |
| Joint loss–RWA boundary at a 30% analytical reference | After an assumed RM100m loss, consolidated RWA expansion is limited to 13.68% at that reference | Stress scenario |
| Credit sensitivity | RM9.025m gross-basis expected loss; RM8.017m net-basis sensitivity | Illustrative exposure assumptions |

RWA accounts for most of the increase under either order of decomposition. At a 20% reference ratio, each additional RM100 million of RWA reduces loss capacity by RM20 million. See [the report](docs/en/report.md#41-the-joint-lossrwa-frontier) for the equation, signed shortfalls and assumptions.

## Read the study

- [Research report and methods](docs/en/report.md): business model, entity comparison, capital decomposition and path robustness, reverse stress and capital frontiers, ordinal risk sensitivity, and implementation design.
- [Evidence audit and material corrections](docs/en/evidence-audit.md): sources, rejected interpretations, and unresolved claims.
- [References and source provenance](docs/en/references.md): primary sources and traceable input records.
- [Data dictionary](data/README.md) and [machine-readable results](results/summary.json).

## Reproduce

Use Python 3.10 or later. There are **no third-party runtime dependencies**, and the analysis runs offline from the included CSV files.

```bash
python scripts/analyze.py
python -m unittest discover -s tests -v
```

The first command regenerates `results/summary.json` and five SVG figures and six result CSV tables. To preserve committed outputs while verifying a new run:

```bash
python scripts/analyze.py --output local/reproduction
```

Checks reconcile RWA components, compare calculated and published ratios, verify the ratio decomposition identity, and reconcile the proposed RM26.5m budget. Independent tests cover decomposition identities, reverse-stress boundaries, and classification thresholds. See [validation](docs/en/validation.md) for actual execution status.

## Scenario assumptions and sources

The risk matrix and credit calculations use illustrative inputs. The transformation proposal includes a RM26.5 million budget estimate. Its operating benefits remain unmeasured.

The input record and source-document fingerprint are documented in [source provenance](docs/en/references.md#source-record). Public data are research-relevant derived tables; the original PDF and administrative attachments remain outside the repository.
