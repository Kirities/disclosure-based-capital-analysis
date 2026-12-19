# Disclosure-Based Capital Adequacy Analysis

*Capital ratio decomposition and reverse stress testing at Affin Hwang Investment Bank, 2024–2025*

[中文](README.zh-CN.md) · [Full report](docs/en/report.md) · [Python analysis](scripts/analyze.py)

A bank’s capital ratio can rise through retained capital, a change in risk exposures, or both. Using Pillar 3 disclosures, the study separates these channels for the consolidated group and the bank. Reverse stress tests then quantify how much loss each balance sheet could absorb as risk-weighted assets expand.

![Contributions to the 2.30 percentage point increase in consolidated CET1](overview.svg)

[Figure data](results/component-effects.csv) · [Figure code](tools/render_overview.py)

## Capital structure and risk exposures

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

## Convergence of group and bank capital ratios

At the start of the comparison, the consolidated group carried RM125.391 million more RWA than the standalone bank. Of that difference RM122.568 million came from operational risk. By December 2025 the difference in total RWA had narrowed to just RM3.881 million. At the bank's closing capital ratio, a denominator that much larger would require about RM1.458 million of extra CET1 to keep the ratios equal. The actual difference in CET1 was RM1.469 million. The two ratios consequently coincide at the three decimal places shown in the disclosure.

The [balance sheet comparison](data/disclosed_capital.csv) gives the same result from another angle. Capital increased by RM3.201 million for the group and RM4.011 million for the bank. The group achieved a larger improvement in its ratio despite adding less common equity. The difference reflects the sharper reduction in consolidated RWA, particularly the movement in operational risk. Allocating the net difference to a specific subsidiary would require details of consolidation adjustments.

Credit now accounts for nearly two thirds of consolidated RWA. This changes the consequences of a shock confined to credit. A 10% increase in that component would have added about 5.37% to total RWA at the earlier mix. The same proportional increase adds 6.45% at the closing mix. Both comparisons hold the market and operational amounts fixed. They measure sensitivity to the size of the credit component without assuming anything about the distribution of borrowers within it.

## Capital headroom under a rebound in market risk-weighted assets

Restoring market RWA to the 2024 balance while leaving the other closing amounts intact takes the consolidated ratio down to **34.23%**. That is already below its 2024 level. Only about two thirds of the market decline needs to reverse to bring the ratio back to the opening level. The [full analysis](docs/en/report.md) uses the original monetary amounts to find this point and examines what happens if credit expansion continues.

Consider a further increase of RM215.312 million in credit RWA after the full market reversal. This repeats the previous year's absolute credit increase. The consolidated ratio would stand at 32.05% before any loss. At a hypothetical 30% reference, RM69.26 million of immediate loss would exhaust the remaining capacity. At 20% the same balance sheet could absorb RM407.24 million before reaching the reference. These choices express different capital objectives under the same shock.

A second experiment restores both market and operational RWA to their earlier balances, with credit fixed at its closing value. A RM100 million loss then leaves about RM54,700 above the 30% reference. Raising that reference by just one basis point consumes more than RM327,000. The signed amount remaining conveys information about proximity to the boundary that disappears if the outcome is reduced to a pass or fail.

## From exposure amounts to expected losses

The [illustrative credit schedule](data/scenario_credit.csv) permits a separate examination of how default and recovery assumptions interact. Corporate clients account for about 42% of gross exposure and 59% of baseline modeled loss. Retail clients carry the highest assumed probability of default. Per additional RM1 million of exposure, the model assigns RM12,800 in expected loss to retail and RM12,600 to corporates. The ranking for pricing new volume therefore differs from the ranking for reviewing losses on the existing book.

A ten percentage point increase in loss severity adds RM2.194 million to modeled loss at baseline probabilities. If probabilities have already doubled, the same deterioration in recoveries adds RM4.388 million. The [scenario grid](results/credit-sensitivity.csv) captures both changes together. The assumptions describe an illustrative portfolio. Linking losses to the disclosed capital balances would require matching exposures to the reporting entity and accounting for existing allowances and changes in regulatory weights.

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

To refresh the overview chart after rebuilding the tables, run `python tools/render_overview.py`.
