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

### 3.4 Convergence in reported ratios and the role of consolidation

At the precision of the published figures, both perimeters end 2025 with exactly the same CET1 and total capital ratios. The [four underlying records](../../data/disclosed_capital.csv) show why convergence is possible even though the legal reporting boundaries differ. In 2024 consolidated RWA exceeded standalone RWA by RM125.391 million. Operational risk accounted for RM122.568 million of that difference, credit for RM2.823 million and market risk for zero. The corresponding differences a year later were RM2.052 million, RM1.829 million and zero. Operational risk therefore explains RM120.516 million of the RM121.510 million narrowing in the denominator gap.

The narrower denominator difference also changes the capital arithmetic. The group held RM2.279 million more CET1 than the bank in 2024 and RM1.469 million more in 2025. To see whether this additional amount offsets the larger denominator, let $c_b$ denote the bank's ratio as a fraction and let $\delta C$ and $\delta R$ denote consolidated amounts less bank amounts within a year. Then the consolidated ratio less the bank ratio is

$$
c_g-c_b=\frac{\delta C-c_b\delta R}{R_g}.
$$

This comparison prices the difference in RWA at the standalone capital intensity. At the 2024 standalone ratio, the larger denominator required about RM46.02 million of additional CET1 to achieve parity. The observed difference in capital covered only about one twentieth of that sum. At the 2025 standalone ratio the corresponding requirement fell to roughly RM1.458 million. The difference between actual and parity capital was then only about RM11,000. Dividing by consolidated RWA gives a spread of approximately 0.00037 percentage points, small enough to disappear at the reported precision.

A subtraction across perimeters is a net quantity. Consolidation can involve elimination of internal balances and differences in the scope of recognized risks. A separate business cannot be assigned the difference between the consolidated and bank columns without a reconciliation of those entries. For the same reason, the amount required for parity describes a comparison of capital intensity. Treating it as a capital transfer available between entities would require independent evidence on which entity holds the resources and on restrictions governing their use.

### 3.5 The composition of the capital base

Total regulatory capital provides a second way to test whether changes in the numerator explain much of the improvement. At group level the excess of total capital over CET1 increased from RM20.544 million to RM23.235 million. The increase of RM2.691 million accounts for about 46% of the RM5.892 million increase in total capital, even though the excess represented only about 2.1% of closing total capital. This contrast between a share of the change and a share of the stock is pronounced because the underlying common equity balance changed so little.

The total capital ratio rose from 35.944% to 38.379%, or 2.435 percentage points. Its margin over the CET1 ratio widened from 0.671 to 0.806 percentage points using the printed figures. In money terms the extra margin depends on the eligibility of the instruments for the ratio being tested. An exercise requiring a specified level of CET1 cannot automatically count the entire RM23.235 million excess as resources for satisfying that requirement. In particular, adding the excess to a CET1 reverse stress boundary would shift every loss limit upward by the same amount regardless of the RWA scenario.

A cross-check using the standalone bank gives an increase in total capital of RM6.714 million, including RM4.011 million in CET1 and RM2.703 million in the residual. The changes in this residual differ by just RM12,000 across perimeters. The difference between the two total capital ratio improvements therefore has a similar economic origin to the difference observed for common equity. The numerator comparison supplies little support for interpreting the stronger consolidated ratio increase as a large addition to the group's stock of capital.

### 3.6 Credit concentration within the regulatory measure

Credit's rising share can be decomposed without passing through the capital ratio. Divide closing credit RWA by opening total RWA to obtain 60.71%. Relative to the opening share of 53.68%, the increase in the credit amount contributes about 7.03 percentage points under this order. Replacing the denominator with the actual closing total adds another 3.77 points to reach 64.48%. This intermediate ratio is an arithmetic device. Keeping total RWA fixed while credit rises would implicitly require an equal reduction elsewhere.

The monetary comparison makes the offset visible. The combined decline in market and operational RWA could have accommodated RM394.262 million of additional credit RWA with no change in total RWA. Credit absorbed about 54.6% of that decline. At the bank, the operational increase reduced the corresponding room to RM273.746 million, of which credit absorbed about 79.0%. These percentages compare changes in regulatory units. They do not require assigning a price or a probability of default to any individual asset.

A shift toward credit makes the denominator more sensitive to a given proportional shock to that component. With all other components fixed, a 10% credit increase translates into 5.37% more group RWA at the earlier mix and 6.45% at the later one. The effect follows directly from the initial share. Differentiating the capital ratio with respect to proportional credit growth gives a local elasticity equal to the negative of that share. This provides an exposure measure that can be estimated from the two disclosures even when the identities of borrowers are unavailable. It leaves concentration by industry, geography and individual obligor unresolved. Each of those dimensions could change independently of the aggregate credit weight.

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

### 4.3 Restoring market exposures before expanding credit

A uniform multiplier is convenient for mapping the frontier, but it scales every category by the same proportion. A more selective experiment reverses the largest source of denominator relief. Restore group market RWA to its 2024 amount and hold credit and operational RWA at their 2025 balances. This adds RM281.613 million to the closing denominator. With closing CET1 intact the resulting ratio is 34.23%, below the 35.273% reported in 2024. Restoring market RWA alone is therefore sufficient to erase the measured year-on-year improvement, even though the operational reduction remains in place.

The exact reversal point can be located before the full restoration. Let $c_0$ be the opening ratio computed from the monetary balances. The additional RWA needed to return to that ratio at closing capital is $C_1/c_0-R_1$, approximately RM188.0 million. This represents about two thirds of the market reduction. Part of the reversal absorbs the observed contraction in total RWA and the remainder offsets the modest increase in CET1. No assumption about the trading positions giving rise to those regulatory amounts enters the calculation.

At the 30% analytical reference, full market restoration consumes RM84.484 million of the original RM218.333 million capacity. If credit RWA then grow by another RM215.312 million, matching the previous absolute increase, a further RM64.594 million is used. The resulting CET1 ratio before losses is 32.05%, with RM69.256 million of loss capacity. A simultaneous RM100 million loss would leave a shortfall of about RM30.744 million against that reference. Under the 20% comparison the same denominator permits RM407.242 million of losses before reaching the boundary. The economic scenario has stayed fixed while the criterion used to judge it has changed.

The sequence can be reversed to ask how much credit expansion remains after specifying a loss and market recovery. Denote the increments to market and operational RWA by $u$ and $v$ and proportional credit growth by $x$. The feasible credit increment satisfies

$$
xD_1\leq (C_1-L)/k-R_1-u-v.
$$

For a RM100 million loss, a return of market RWA to its earlier level and unchanged operational RWA, the 30% reference leaves RM112.831 million of incremental credit RWA, or 6.07% of closing credit RWA. The historical increase of 13.10% was measured from a smaller opening base. Comparing an absolute repeat and a proportional repeat is useful because the latter would require an even larger addition to the denominator.

### 4.4 A boundary case and its interpretation

Restoring both market and operational components to their earlier levels raises total RWA to RM3,277.201 million. At the 30% reference, loss capacity falls to RM100.0547 million. A RM100 million loss leaves about RM54,700 in the model. The small residual is informative because it shows how a scenario that looks comfortable along any one dimension can end close to the boundary when several conditions coincide. It would take only about RM182,333 of additional RWA to eliminate the residual. Both figures are arithmetic consequences of the inputs and should be read at the scale of the underlying balance sheet.

The sensitivity to reference choice is particularly clear at this point. Increasing the reference by one basis point absorbs one ten-thousandth of the stressed RWA amount, about RM327,720. That change alone exceeds the residual several times over. A decision framed as a binary pass or fail would hide this proximity. Reporting the signed distance in currency and the smallest further change needed to cross the boundary makes the interpretation less dependent on the display precision of the ratio.

The two restorations have different meanings at the standalone bank. Returning operational RWA to the 2024 figure would lower that component by RM7.867 million, whereas it raises the consolidated component by RM112.649 million. The market addition remains identical. Applying the same verbal scenario to each perimeter therefore produces different shocks. At the 30% reference the difference in operational movements alone changes relative capacity by RM36.155 million. This exceeds the original difference in capacity of about RM0.305 million by more than two orders of magnitude. The near coincidence of the proportional frontiers at year-end conceals economically different histories.

### 4.5 Linking a scenario to a capital decision

A useful planning distinction concerns the unit in which a proposed transaction arrives. A request for a nominal facility of RM100 million does not determine its contribution to RWA. A conversion from the committed amount to exposure and from exposure to regulatory weight must precede the frontier calculation. If $A$ is the facility amount and $h$ its incremental RWA per unit of commitment after all relevant adjustments, the immediate cost in reference capital is $khA$. Comparing two facilities by nominal size alone is valid for this purpose only when their incremental intensities coincide.

The timing of the decision matters as well. Suppose management expects future earnings to offset a loss incurred before those earnings are recognized. The year-end equation could include a qualifying addition to CET1, but a boundary tested immediately after the loss would exclude that addition. Evaluating both dates requires keeping the sequence of recognition, drawdown and risk remeasurement explicit. The same final capital and RWA can be reached through paths with different interim shortfalls. The two disclosed dates support a comparison of endpoints. An interim test would need a schedule of changes within the year.

Finally, a proposal to reduce market RWA and use the released amount for credit expansion has an exact exchange rate in this accounting exercise. One unit of lower market RWA can offset one unit of additional credit RWA at unchanged capital. The exchange says nothing about the earnings surrendered, the cost of funding a longer asset, or the joint behavior of the two portfolios in a downturn. A decision to substitute exposures would also require comparing cash receipts, loss timing and funding costs over the intended holding period.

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

### 6.1 Reconstructing the portfolio calculation by counterparty

The [illustrative exposure schedule](../../data/scenario_credit.csv) totals RM995 million gross and RM915 million net. Only the corporate row differs between the two columns. Applying the listed one-period default probabilities to gross amounts produces RM11.760 million for corporates, RM4.275 million for financial institutions, RM5.280 million for retail and high-net-worth clients, and RM0.625 million for sovereign and government-linked names. Their sum of RM21.940 million is the probability-weighted gross exposure before recoveries. The resemblance to the original rounded column explains why multiplying that column by default probabilities again would count the same default event twice.

Multiplying each amount by its corresponding loss severity gives RM5.292 million, RM1.49625 million, RM2.112 million and RM0.125 million. Corporate exposures represent about 42.2% of gross volume and 58.6% of modeled loss. The retail category has the highest assumed default probability, but its smaller base keeps its loss contribution below the corporate amount. Ranking the segments by probability alone would put retail first. Ranking them by portfolio loss contribution gives priority to the much larger corporate exposure.

A third ordering becomes relevant for a marginal decision. At fixed parameters an additional RM1 million in the retail category contributes RM12,800 of modeled loss, compared with RM12,600 for corporates, RM5,250 for financial institutions and RM1,000 for the last category. The retail and corporate marginal costs are close despite the large difference in total contribution. An intervention aimed at reducing existing portfolio losses could therefore focus on corporate accounts, while a pricing exercise for new volume would need nearly the same expected loss allowance per unit for retail and corporate business. Neither ranking incorporates income, operating cost or capital consumption.

The entire gross-to-net adjustment is the product of RM80 million, 2.8% and 45%. If the net column reflects a recovery mechanism already embedded in the severity estimate, applying both reductions would credit the same protection twice. Conversely, if a binding arrangement reduces the claim outstanding before default and the severity estimate applies to the remaining claim, using net exposure can be internally consistent. A useful reconciliation would identify the contractual amount, the amount extinguished before default, collateral proceeds after default, liquidation costs and the dates of receipt. Those details determine which part of the calculation should change.

### 6.2 Interaction effects under joint stress

Let $A$ denote baseline expected loss and $B$ the sum of exposure times default probability. For a common probability multiplier $p$ and additive severity shift $z$ in decimal units, the scenario loss is

$$
E(p,z)=pA+pzB.
$$

The formula applies throughout the existing grid because even the largest scaled probability and the largest shifted severity remain inside the unit interval. Here $A=9.02525$ and $B=21.94$ in RM million. Their ratio gives a severity of 41.14% weighted by exposure times default probability. A simple average of the four severity assumptions would assign the smallest probability-weighted exposure the same importance as the largest.

Raising severity by ten percentage points at the original probabilities adds RM2.194 million. Doubling probabilities alone adds RM9.02525 million. Adding these two changes to baseline yields RM20.2445 million, below the joint result of RM22.4385 million. The difference of RM2.194 million is the interaction. When more of the exposure is expected to default, a given change in recoveries affects a larger amount. The exact interaction term is $(p-1)zB$. It changes sign when only one parameter moves in the adverse direction.

This interaction also determines which parameters warrant closer validation. At baseline, a one-point absolute change in corporate severity changes portfolio loss by RM117,600. A one-point change in the sovereign and government-linked severity changes it by RM6,250. Equal precision in the two inputs would therefore have very different effects on uncertainty in the aggregate. A review organized around sensitivity could first inspect the basis of the corporate recovery assumption, then compare the plausible size of errors across segments before setting a final order of review.

### 6.3 Expected amounts and the timing of clustered defaults

Linearity permits summing expected losses even when the underlying default events are dependent. It does not follow that dependence is irrelevant to the amount of capital needed in a bad year. Consider two equal claims each losing a fixed amount in default, with the same marginal probability $p$. If default events are independent, the probability of losing both amounts is $p^2$. If the claims always default together, that probability is $p$. Expected loss remains twice the individual expected loss in both cases. The likelihood of a simultaneous demand on capital can differ sharply.

The illustration clarifies the information missing between a credit schedule and a reverse stress result. A linkage would require a common reporting perimeter and horizon, an exposure schedule matched to that perimeter, assumptions about dependence and recognition of provisions, and an estimate of how the same events affect RWA. A gross loss already covered by an existing allowance has a different incremental effect on capital from a newly recognized expense. At the same time, deterioration in surviving exposures may increase their risk weights. Adding an illustrative expected loss to the frontier without reconciling these channels would obscure both effects.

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

### 7.1 A break-even test for the proposed spending

The proposed technology allocation provides a concrete test of what a pilot would have to establish. Assume for illustration that RM8.5 million is spent immediately, that incremental benefits last three years and that annual costs of operation are deducted before measuring the benefit. Even with a zero discount rate, equal annual net benefits must reach RM2.833 million for the project to break even. At a positive discount rate $r$ and with benefits received at each year end, the required annual amount rises to

$$
8.5r/[1-(1+r)^{-3}]
$$

in RM million. If rollout consumes the first year and only two annual receipts remain within the same horizon, the undiscounted requirement rises to RM4.25 million a year. A pilot that measures only processing speed cannot establish whether either amount is attainable.

The measurement design should distinguish released staff time from a realized reduction in expense. Hours saved can support more transactions, reduce paid overtime or permit additional review. Counting all three outcomes for the same hours overstates the benefit. A reconciliation can assign each hour to its actual use and value additional throughput at incremental margin after execution costs. Incident reductions need a comparable baseline of transactions at risk. A fall in error counts during a quieter period otherwise appears to reward the control for a change in volume.

The same discipline applies when technology and compliance teams share a reporting system. A single prevented submission error may appear in both teams' operational measures. Counting its avoided cost once at program level preserves the economics of the investment while allowing each team to monitor its contribution to the process. The spending decision then turns on observed improvements, their durability and the cost of keeping the controls effective.

## 8. Limitations and conclusion

The consolidated CET1 ratio rose 2.300 percentage points against 0.872 at the bank. Operational RWA alone contributed 1.491 points to the difference, slightly exceeding the net gap. Lower market RWA covered the credit drag in every order, yet credit now accounts for 64.5% of group RWA. For capital planning, the next question is how much credit expansion the loss-bearing entity could absorb if market RWA also recovered.

The two year-end disclosures report rounded amounts. The stress test holds management responses and balance-sheet feedback fixed. The risk scores and credit scenarios lack internal sample calibration, and operating benefits would need to be measured in a pilot.

Numbered references and source provenance are listed in [references](references.md). The exported scenario tables are generated by [the analysis script](../../scripts/analyze.py) from the documented CSV inputs. The component reversals, marginal credit calculations and break-even examples follow directly from the equations and assumptions in the text.
