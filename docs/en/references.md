# References and source provenance

[中文](../zh-CN/references.md)

## Verified primary references

1. **AFFIN Hwang Investment Bank Berhad.** *Pillar 3 Disclosures for the Financial Year Ended 31 December 2025*. [Official PDF](https://www.affingroup.com/storage/ahib/financial-information/2025/quarter04/PILLAR-3-DISCLOSURES-For-The-Financial-Year-Ended-31-December-2025.pdf). Key locators: PDF pp.2–3, scope and capital management; pp.4–7, entity-specific RWA; p.9 (printed p.8), Table 2, capital amounts and ratios. Accessed 5 November 2026. The same key financial tables are embedded in source-report pp.25–30. The report is linked, not republished.
2. **Bank Negara Malaysia.** 6 May 2024. *Bank Negara Malaysia imposes Administrative Monetary Penalty on 14 Financial Institutions for non-compliances with the Financial Services Act 2013 and Islamic Financial Services Act 2013*. [Official announcement](https://www.bnm.gov.my/-/ea-strpt). The penalty was imposed on 30 January 2024; Table 1 lists Affin Bank Berhad at RM120,000. This is a separate legal entity from AHIBB. Accessed 5 November 2026.
3. **International Organization for Standardization.** 2018. *ISO 31000:2018 — Risk management — Guidelines*. [Official overview](https://www.iso.org/standard/65694.html). Used only for framework context; the paid standard text was not reviewed, and no exact scoring thresholds or certification claims are inferred. Accessed 5 November 2026.

4. Shapley, L. S. (1953). [A Value for n-Person Games](https://doi.org/10.1515/9781400881970-018). In H. W. Kuhn & A. W. Tucker (Eds.), *Contributions to the Theory of Games*, Vol. II, pp. 307–318. Princeton University Press. Publisher metadata checked. The capital-ratio application is specific to this study.

## Source record

The 38-page AHIBB case report supplies the illustrative risk scores and credit assumptions. The capital and RWA figures come from the Pillar 3 disclosures cited above.

Source SHA-256:

```text
b2451640aa71dd164fac5551ea83b726b5da94b1103b3e723b4604ea80fb743f
```

The complete original, its extracted text, and inspection images are retained under ignored `local/source/` in the working copy. They are not part of the public repository. Pages 1–4 contain administrative material; pp.5–16 contain the main analysis; pp.17–24 contain references, analytical tables and proposals; pp.25–30 contain third-party disclosure screenshots; pp.31–38 contain similarity-check and assessment material. Only research-relevant content is developed here.

The source bibliography contains additional titles and institutional references whose exact publication identity or quantitative claim support was not verified in this project. They are not silently promoted into the verified bibliography. In particular, numerical AI productivity gains, market shares, alleged 2026 enforcement details, and precise industry thresholds are excluded from established findings. General expected-loss arithmetic is derived explicitly in the report; no claim of full MFRS 9 implementation is made.

## Research status

The study is a descriptive financial analysis with conditional extensions. Internal incident calibration and operational implementation are outside the available evidence. External documents retain their original reuse terms and are linked rather than republished.

## Source reconciliation, 18–19 December 2026

The downloaded Pillar 3 PDF has SHA-256 `b21e6c516bd8b8b762789a80ed92af080908aa7c1d8af9875375ddb925e4ea0d`. Table 2 on PDF p. 9 agrees with all 32 numeric observations in [the four entity-year rows](../../data/disclosed_capital.csv). For each column we compared CET1, total capital, credit, market, operational and total RWA in RM thousands, plus the two reported ratios in percent. Both 2025 columns display the same rounded ratios despite different capital and RWA amounts. The BNM announcement confirms Table 1 row 7 and both dates. Row 10 separately names Affin Islamic Bank Berhad with the same amount. Neither entry establishes an AHIBB penalty.

The private PDF fingerprint matches the record above. All 20 credit fields on p. 19, 14 probability and impact scores on p. 22 and six proposed allocations on pp. 23–24 match the CSV files. These 40 checks establish transcription only. No bank ledger or internal calibration was available.

### Disposition of the eight entries on p. 17

The Pillar 3 and ISO records are items 1 and 3 above. The remaining six were checked separately.

- [COSO](https://www.coso.org/guidance-erm) identifies the 2017 enterprise risk management framework. Its overview does not substantiate the numerical cutoffs.
- The [National Energy Transition Roadmap](https://www.ekonomi.gov.my/sites/default/files/2023-08/National%20Energy%20Transition%20Roadmap.pdf) identifies the 2023 policy document. It cannot establish project-specific investment flows.
- [KWAP](https://www.kwap.gov.my/media-centre/kwap-launches-dana-iklim-catalysing-malaysias-sustainable-investment-ecosystem-2) dates the Dana Iklim+ launch to 16 October 2025. The cited 2024 framework title remains unconfirmed.
- A [2014 financial statement note](https://spsetia-cdn-f9hffqarazcwc5fj.a03.azurefd.net/wp-content/uploads/2025/04/annual-report-2014.pdf#page=118) corroborates issuance of MFRS 9 in November 2014. The primary MASB text was not obtained. No compliance conclusion follows.
- The [Securities Commission Malaysia annual report](https://www.sc.com.my/api/documentms/download.ashx?id=3a909f9b-9a95-45ed-8d38-d182b3ccbb53#page=11) is identifiable. The separately titled 2025 Islamic capital market development report remains unconfirmed.
- No exact publisher match was established for the cited 2025 BCG report on generative AI and front-office productivity. Its quantitative claims remain excluded.

The p. 18 Bursa Malaysia attribution lacks an announcement identifier connecting a named default to an AHIBB exposure. No counterparty-level link is established. Other excluded figures remain subject to the [evidence audit](evidence-audit.md).
