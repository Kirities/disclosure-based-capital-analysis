# Disclosure-Based Capital Adequacy Analysis

*Capital ratio decomposition and reverse stress testing at Affin Hwang Investment Bank, 2024–2025*

[中文](../zh-CN/report.md) · [Project overview](../../README.md)

**Keywords**  CET1 · Risk-weighted assets · Reverse stress testing

## Abstract

Affin Hwang Investment Bank Berhad (AHIBB) reported a consolidated common equity tier 1 (CET1) ratio of 37.573% at year-end 2025, up from 35.273% a year earlier. A decomposition of the comparative balances in the 2025 Pillar 3 disclosure attributes about 95% of the increase to a decline in risk-weighted assets (RWA). Market and operational RWA fell by a combined RM394.3 million, more than offsetting a RM215.3 million increase in credit RWA. Credit risk consequently accounted for 64.5% of consolidated RWA in 2025, up from 53.7% in 2024. Across all 24 replacement orders, lower market RWA more than offsets the drag from higher credit RWA in both perimeters. Operational RWA contributes 1.491 percentage points to the group’s lead over the bank in ratio improvement, with the other inputs jointly offsetting about 0.062 points. Using the 2025 balance sheet and an illustrative 20% CET1 threshold, a reverse stress test puts loss capacity at RM506.6 million with unchanged RWA and RM218.3 million with 50% RWA growth.

## 1. Research problem and institutional context

Investment banking combines balance-sheet exposures with activities whose revenue depends on transactions, market participation, and client execution. AHIBB's disclosed principal activities include investment banking, stockbroking, options and futures dealing, and related financial services [1]. Its analytical value as a case is the coexistence of a high reported capital ratio and a changing regulatory risk mix. The question is: **what does the improvement in capital adequacy establish, and what additional evidence is needed to support a risk-transformation strategy?**

Issuance advisory, corporate transactions and securities execution expose fee income to market activity and execution quality. Reliable market shares and divisional revenue weights would require consistent industry and segment denominators. The analysis therefore starts from disclosed capital balances.

A decline in RWA can lift the capital ratio even with little new capital. Distinguishing a shift in regulatory measurement from a change in underlying risk requires evidence on exposures, underwriting decisions and loss events.

## 2. Evidence design and entity boundaries

Table 2 of the 2025 Pillar 3 disclosure [1, PDF p. 9] reports separate columns for the AHIBB consolidated group and the standalone bank in 2024 and 2025. These four observations support year-on-year comparisons within each perimeter. The wider AFFIN banking group falls outside both series.

The following hierarchy governs the study:

1. **Public observations** comprise capital and RWA amounts transcribed from Table 2 and cross-checked against the archived financial statement images.
2. **Computed results:** reconciliations, ratio decomposition, changes in risk composition, and conditional loss capacities.
3. **Illustrative inputs** include risk grades and credit parameters used for sensitivity analysis pending internal calibration.
4. **Proposals:** budget allocations and implementation actions, whose benefits and execution are not observed.

The research is a descriptive financial analysis with deterministic sensitivity extensions. There is no panel, counterfactual treatment, return series, internal event log, or loan-level dataset. Statistical significance and causal identification are therefore outside the design. The [evidence audit](evidence-audit.md) records exclusions rather than silently converting uncertain numbers into facts.

## 3. Capital ratio decomposition

Let $C_t$ be CET1 capital and $R_t$ total RWA at year-end $t$, in the same monetary units. The ratio in percent is $q_t=100C_t/R_t$. A two-factor symmetric decomposition averages the two possible orders in which capital and RWA change:

$$
\Delta q_C=50(C_1-C_0)(R_0^{-1}+R_1^{-1}),
$$

$$
\Delta q_R=50(C_0+C_1)(R_1^{-1}-R_0^{-1}).
$$

These contributions, measured in percentage points, sum exactly to $q_1-q_0$. This is an accounting attribution with a symmetric allocation of the interaction; it is not a causal estimate. The computations use disclosed monetary amounts rather than rounded printed ratios.

| Entity | Reported CET1 2024 | Reported CET1 2025 | Capital contribution, pp | RWA contribution, pp | Total change, pp |
|---|---:|---:|---:|---:|---:|
| AHIBB consolidated group | 35.273% | 37.573% | 0.108 | 2.193 | 2.300 |
| AHIBB standalone bank | 36.701% | 37.573% | 0.138 | 0.734 | 0.872 |

Source inputs: [1, Table 2]; contributions computed in this project. Small differences between displayed totals and rounded contributions are rounding effects.

The consolidated interpretation is dominated by denominator contraction. The standalone improvement is smaller because its 2024 starting ratio was already higher. Substituting the consolidated 2024 ratio for the standalone ratio materially exaggerates the standalone improvement.

### 3.1 Robustness to the order of attribution

Symmetric attribution is a convention for distributing the interaction between changing capital and changing RWA. Its interpretation can be checked against both sequential paths. Changing capital first assigns $100(C_1-C_0)/R_0$ to capital and $100C_1(1/R_1-1/R_0)$ to RWA. Changing RWA first uses $R_1$ in the capital term and $C_0$ in the RWA term. Each path exhausts the same total ratio change; their component-wise mean is the symmetric decomposition.

| Entity | Capital contribution across paths, pp | RWA contribution across paths, pp |
|---|---:|---:|
| AHIBB consolidated group | 0.1045–0.1110 | 2.1895–2.1959 |
| AHIBB standalone bank | 0.1366–0.1393 | 0.7322–0.7350 |

RWA contraction dominates under both orders. The ranges measure how the choice of sequence allocates the interaction between capital and RWA. [Path estimates](../../results/decomposition-paths.csv) give the unrounded contributions.

### 3.2 Risk composition and the limits of aggregate de-risking

| Entity and component | 2024, RM million | 2025, RM million | Change, RM million |
|---|---:|---:|---:|
| Group: credit RWA | 1,643.511 | 1,858.823 | +215.312 |
| Group: market RWA | 832.279 | 550.666 | −281.613 |
| Group: operational RWA | 586.099 | 473.450 | −112.649 |
| Group: total RWA | 3,061.889 | 2,882.939 | −178.950 |
| Bank: credit RWA | 1,640.688 | 1,856.994 | +216.306 |
| Bank: market RWA | 832.279 | 550.666 | −281.613 |
| Bank: operational RWA | 463.531 | 471.398 | +7.867 |
| Bank: total RWA | 2,936.498 | 2,879.058 | −57.440 |

Inputs from [1, Table 2]; changes computed. Figure 1 visualizes the consolidated pattern.

![Figure 1. Stacked bars show lower consolidated total RWA but higher credit RWA in 2025 than 2024.](../../results/figures/rwa-composition.svg)

The consolidated total declines by 5.84%, while credit RWA rises by 13.10%. At standalone level, total RWA falls by 1.96%, credit RWA rises by 13.18%, and operational RWA increases. Distinguishing changes in position size from changes in counterparty mix, collateral or risk measurement would require portfolio-level disclosures.

### 3.3 Component attribution across reporting perimeters

The two-factor split conceals offsetting changes within the denominator. Both perimeters record the same decline in market RWA and their credit RWA increases differ by less than RM1 million. Why, then, does the group ratio improve by approximately 1.43 percentage points more than the bank ratio?

Let C denote CET1 and D, M and O denote credit, market and operational RWA in common currency units. Define the percentage ratio

$$
f(C,D,M,O)=100C/(D+M+O).
$$

Starting from 2024 amounts, replace one input at a time with its 2025 amount and assign the resulting change in the ratio to that input. Four inputs yield 24 orders. The increments telescope to the observed change on every path. The table gives each input’s mean increment with equal weight on all orders. The reciprocal denominator makes a given monetary change worth different numbers of percentage points at different intermediate balances. The figure shows the minimum and maximum increments to measure this ordering sensitivity. This average gives the Shapley value [4] for a game whose coalition value is the change in CET1 ratio after updating just the inputs in that coalition.

| Contribution, percentage points | Group | Bank | Group less bank |
|---|---:|---:|---:|
| CET1 amount | +0.108 | +0.138 | −0.030 |
| Credit RWA | −2.665 | −2.786 | +0.120 |
| Market RWA | +3.468 | +3.620 | −0.152 |
| Operational RWA | +1.390 | −0.101 | +1.491 |
| Total | +2.300 | +0.872 | +1.429 |

![Means and ordering ranges for four CET1 ratio contributions by perimeter](../../results/figures/component-effects.svg)

*Figure 1 supplement. Differences use unrounded estimates. Entries round independently. See [48 paths](../../results/component-paths.csv) and [eight component summaries](../../results/component-effects.csv).*

Operational RWA fell RM112.649 million at group level and rose RM7.867 million at the bank. The resulting 1.491-point difference in contributions exceeds the observed gap in improvements. The other three components jointly offset about 0.062 points. The same market RWA decline generates a larger average percentage-point effect at the bank with its smaller opening denominator. The disclosures locate the divergence but cannot assign it to a particular subsidiary or control intervention.

The smallest group market contribution (+3.098 points) exceeds even the largest absolute credit drag (3.033). The corresponding bank figures are 3.335 and 3.070. Market RWA relief therefore covers the credit increase under every ordering. Component extrema can occur on different paths and cannot be added into an interval for the observed total. Section 3.1 changes RWA as a single block, whereas the component approach allows capital to change at intermediate RWA balances. The two methods can allocate interactions slightly differently. The next section asks how much capacity remains if the denominator expands again.

## 4. Reverse stress and conditional capital capacity

For an analytical reference ratio $k$, expressed as a fraction, an RWA multiplier $m$, and an immediate CET1 loss $L$, impose:

$$
\frac{C-L}{mR}=k \quad\Longrightarrow\quad L^*=C-kmR.
$$

The model assumes loss reduces CET1 one-for-one, without tax relief, earnings replenishment, dividends, management actions, or additional regulatory adjustments. RWA are exogenously fixed within each scenario. This is a partial-equilibrium accounting boundary; a real stress could jointly change capital, RWA, liquidity, and franchise value. A negative value is an initial shortfall relative to the chosen reference, not a negative economic loss.

The grid evaluates 7%, 20%, and 30% references against RWA multipliers of 1.00, 1.25, and 1.50 for both entities. The 7% reference is the CET1 requirement described in the FY2025 disclosure [1, section 2.2]; it is not a claim about every applicable present-day institution-specific requirement. The 20% and 30% references are research assumptions, not regulatory minima or disclosed internal targets.

![Figure 2. At a 20% reference, loss capacity decreases from approximately RM507m to RM218m as RWA expands by 50%, for both entities.](../../results/figures/reverse-stress.svg)

At the 20% reference, consolidated capacity is RM506.6m with unchanged RWA, RM362.5m at 25% expansion, and RM218.3m at 50% expansion. The corresponding standalone amounts are RM505.9m, RM362.0m, and RM218.0m. At a 30% reference and 50% expansion, the consolidated result is a RM214.1m shortfall. These scenarios demonstrate that apparent capital headroom is conditional on the denominator and selected reference; they do not estimate the likelihood of such stresses or imply distributable capital.

### 4.1 The joint loss–RWA frontier

Rearranging the same inequality gives the maximum RWA multiplier consistent with a selected reference after an assumed immediate loss:

$$
m_{\max}(L,k)=\frac{C-L}{kR}.
$$

For positive $k$ and $R$, feasible positive multipliers satisfy $0<m\le m_{\max}$. If $m_{\max}\le0$, no positive RWA level satisfies the reference under the assumed loss. The slope $\partial m_{\max}/\partial L=-1/(kR)$ measures the trade-off between loss absorption and denominator expansion in this accounting scenario. It does not identify how actual RWA would respond to a loss.

At the 30% analytical reference, the consolidated zero-loss boundary is 1.2524 times starting RWA, equivalent to 25.24% expansion. After an assumed RM100m loss it is 1.1368 times, or 13.68% expansion; after RM200m, only 2.12% expansion remains. At exactly 25% expansion, only RM2.113m of additional loss fits that reference. Thus seemingly separate loss and growth tolerances cannot be added as independent buffers. The 30% reference is hypothetical throughout.

![Figure 3. Accounting frontiers at 20% and 30% references fall as RWA expands; the 30% frontier crosses zero near 1.252 times RWA.](../../results/figures/capital-frontier.svg)

The figure retains signed values: below-zero capacity is a reference-ratio shortfall, not zero loss capacity. It shows the consolidated group because the 2025 standalone frontier is nearly coincident; both entities are retained in [capital-frontier.csv](../../results/capital-frontier.csv). The 18 loss-capacity scenarios are available in [reverse-stress.csv](../../results/reverse-stress.csv). Lines evaluate the stated accounting identity; they do not interpolate unobserved historical data or constitute forecast paths.

### 4.2 Capital capacity under balance sheet expansion

At an illustrative 20% CET1 floor, every RM100 million of additional risk-weighted assets requires RM20 million in capital. A 25% increase in group RWA therefore reduces the loss capacity from RM506.63 million to RM362.48 million. Another increase of the same absolute size brings it to RM218.33 million. This linear relationship gives a capital planning team a way to compare proposed growth with the buffer it would consume before any losses occur. [Underlying estimates](../../results/reverse-stress.csv)

## 5. Risk prioritization under uncertain ordinal inputs

The source framework multiplies impact $I$ and likelihood grade $P$, each from 1 to 5. Its thresholds are retained as project conventions: Low 1–4, Medium 5–9, High 10–25. These exact cutoffs are not attributed to ISO 31000 or COSO. The official ISO overview describes a principles-and-process framework [3]; it does not substantiate the source's claim that these numerical cutoffs are mandated.

Multiplication of ordinal labels is a prioritization heuristic. A score of 20 is not a monetary expected loss, twice a score of 10 need not mean twice the risk, and a frequency count is not interchangeable with a probability without an exposure horizon and statistical model. No undocumented distribution has been fitted to internal incidents.

For each supplied pair, the analysis enumerates every valid pair within one grade of both inputs. Market risk remains High over its local score range of 12–25. Compliance spans 9–25, and credit spans 6–20, crossing the High/Medium boundary. Technology and several other categories cross all three classes. These are deterministic perturbation ranges, not sampling confidence intervals.

![Figure 4. Local grade perturbations keep market risk High, while other risk categories can cross classification boundaries.](../../results/figures/risk-sensitivity.svg)

A change in classification after a one-grade adjustment warrants review of the underlying control evidence before allocating resources. Reputational risk receives a qualitative assessment because Appendix B lacks a paired probability and impact score.

## 6. Credit exposure correction and parameter sensitivity

The source table labels RM11.8m, RM4.3m, RM5.3m, and RM0.6m as exposure at default (EAD). Those values approximately match gross exposure multiplied by PD, rather than exposure itself. They neither establish EAD nor include LGD. The public dataset preserves that column under `original_ead_label_rm_million` to make the correction inspectable.

A simplified one-period expected-loss calculation is:

$$
EL=\sum_j EAD_j\,PD_j\,LGD_j.
$$

Expected loss is RM9.025m using gross exposure as EAD and RM8.017m using net exposure. The RM1.008m difference measures sensitivity to exposure definition. Validating collateral offsets requires recovery evidence. A full MFRS 9 analysis would also require staging, lifetime term structures, scenario weights, discounting, forward-looking calibration and off-balance-sheet conversion.

The extended grid scales PD by 0.5, 1.0, 1.5, and 2.0 and shifts LGD by −10, 0, and +10 percentage points, bounding both to [0,1]. Gross-basis results span RM3.416m–RM22.438m; all 12 combinations are exported in [credit-sensitivity.csv](../../results/credit-sensitivity.csv). This range reveals parameter dependence, not an empirical uncertainty interval. It cannot be combined with the verified capital analysis as if it were a measured loss forecast for AHIBB.

## 7. Transformation design and implementation discipline

The proposed RM26.5m budget allocates RM8.5m to technology (32.08%), RM5.5m to compliance, RM4.2m to credit, RM3.5m to market risk, RM2.8m to operational risk and RM2.0m to liquidity. Before approval, each workstream would need cost estimates and measurable targets. Accounting treatment of licensing and staffing costs requires separate review.

The source's strategic themes—digital workflow improvement, reporting automation, credit controls, transition-finance origination, and cross-border advisory—become testable work packages:

| Work package | Required evidence before approval | Evaluation and release gate |
|---|---|---|
| Reporting lineage and validation | Submission inventory, entity ownership, versioned rule mappings, reconciled error baseline | Parallel-run accuracy and exception resolution; accountable compliance sign-off |
| Technology resilience | Incident taxonomy, critical-service mapping, recovery objectives, third-party dependencies | Tested restoration and failover, measured recovery time and data loss, recorded residual risks |
| Analyst assistance | Representative task sample, access boundaries, human-review policy | Compare turnaround time, material errors, and review effort against a documented baseline |
| Credit and market controls | Portfolio concentrations, PD/LGD validation, limit governance, breach history | Independent challenge, escalation tests, and monitoring of overrides and unintended consequences |
| Transition finance and advisory | Client mandate evidence, project economics, eligibility and disclosure criteria | Transaction-level diligence and realized fee contribution after execution costs |

On 6 May 2024 BNM announced a RM120,000 penalty for reporting non-compliance at Affin Bank Berhad [2]. The distinction between that legal entity and AHIBB illustrates why incident registers need an entity identifier alongside each event.

A phased pilot would establish responsibility and baseline metrics, test controls and benefits, then submit the results for independent review and formal acceptance of residual risk. The pilot should measure staff hours, execution losses and revenue changes before any wider rollout.

## 8. Limitations and conclusion

The consolidated CET1 ratio rose 2.300 percentage points against 0.872 at the bank. Operational RWA alone contributed 1.491 points to the difference, slightly exceeding the net gap. Lower market RWA covered the credit drag in every order, yet credit now accounts for 64.5% of group RWA. For capital planning, the next question is how much credit expansion the loss-bearing entity could absorb if market RWA also recovered.

The two year-end disclosures report rounded amounts. The stress test holds management responses and balance-sheet feedback fixed. The risk scores and credit scenarios lack internal sample calibration, and operating benefits would need to be measured in a pilot.

Numbered references and source provenance are listed in [references](references.md). All numerical outputs are generated by [the analysis script](../../scripts/analyze.py) from the documented CSV inputs.
