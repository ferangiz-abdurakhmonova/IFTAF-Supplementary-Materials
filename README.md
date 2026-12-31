# IFTAF-Supplementary-Materials[README_Supplementary_GitHub.md](https://github.com/user-attachments/files/37046348/README_Supplementary_GitHub.md)
# Supplementary Materials: Integrated Financial Transparency Assessment Framework (IFTAF)

This repository archives the online supplementary materials accompanying the CSR2027 / Springer Proceedings manuscript:

> **Expert Evaluation of an Integrated Financial Transparency Framework Followed by the ForensiScore Prototype**  
> Ferangiz Abdurakhmonova (ORCID: `0009-0004-6238-190X`) & Harald Kitzmann (University of Tartu, Narva College; ORCID: `0000-0001-6085-6204`)

## Repository Contents

| File | Description |
|---|---|
| `FigA1_Uzbek_Pilot_Springer.png` *(File S2 / Fig. S1)* | High-resolution (300 dpi) 12-panel 2D trajectory plot across all six capitals with verified `[Min, Max]` bands and midpoint trajectories. |
| `File_S3_Expert_Survey_Instrument.md` *(File S3)* | Complete English wording of the expert evaluation questionnaire (8 Likert-scale items and 5 open-ended prompts) and aggregated response distribution ($n = 5$). |

## Data Ethics & Privacy Notice
* The corporate partner from Uzbekistan is fully anonymized in accordance with the academic confidentiality agreement.
* Raw Google Forms responses containing expert panel names, email addresses, and LinkedIn profiles are **not** published in compliance with research ethics and GDPR; only the blank survey instrument and aggregated item-level statistics ($n = 5$) are provided in File S3.

# Online Supplementary Materials: Integrated Financial Transparency Assessment Framework (IFTAF)

This repository provides the online supplementary materials accompanying the CSR2027 conference manuscript:

> **Expert Evaluation of an Integrated Financial Transparency Framework Followed by the ForensiScore Prototype**  
> Ferangiz Abdurakhmonova (ORCID: `0009-0004-6238-190X`) and Harald Kitzmann (University of Tartu, Narva College; ORCID: `0000-0001-6085-6204`)

---

## Supplementary File S1. Extended Empirical Pilot: Uzbek Partner Enterprise (Erasmus+, Spring 2026)

This historical corporate dataset was collected during a three-month Erasmus+ academic mobility program in the Republic of Uzbekistan (Spring 2026) under a confidentiality agreement permitting anonymized academic publication. The records span 11 full annual reporting periods (2015–2025) and two interim monthly snapshots (January–February 2026) across four sources: statutory financial statements, non-financial disclosures, internal KPIs, and public corporate reports.

In the source summary tables, the central value was computed as the median of the two period bounds (`=MEDIAN(Min:Max)`), mathematically equivalent to the interval midpoint `(Min + Max) / 2`. During the data-hygiene audit (Table S1), 9 local column swaps between `Min` and `Max` were reconciled without altering original numerical values, the empty separator row (`MONTH 2026`) was removed, and two extreme employee engagement entries (`I_engag`: 2024 `Min = 0.022`; Feb-26 `Max = 1.028`) were flagged for primary HR verification.

### Table S1. Verified empirical summary and data-hygiene audit of the 12 IFTAF company-specific indicators (2015–2025 and Jan–Feb 2026)

| Capital | Symbol | Observed [Min, Max] | Mid. 2015 | Mid. 2025 | Mid. Feb-26 | Data-Hygiene Audit Note |
|---|---|---|---:|---:|---:|---|
| Natural | $C_{\mathrm{env}}$ | 20.57–58.23 | 41.98 | 32.09 | 50.64 | Clean monotonic order |
| Natural | $R_{o/m}$ | 0.415–0.957 | 0.666 | 0.537 | 0.757 | Clean monotonic order |
| Social | $Q_{\mathrm{ch}}$ | 12.93–51.35 | 29.66 | 29.87 | 34.06 | Swapped Min/Max (2015, 2024) |
| Social | $CSI$ | 62.14–96.46 | 79.44 | 77.82 | 80.87 | Clean monotonic order |
| Social | $d_m$ | 0.080–0.469 | 0.197 | 0.326 | 0.266 | Swapped Min/Max (Jan-26) |
| Intellectual | $Int.\,As.$ | 25,167–55,556 | 41,241 | 44,117 | 54,894 | Swapped Min/Max (2023) |
| Human | $W$ | 159.99–304.36 | 195.63 | 225.63 | 250.72 | Swapped Min/Max (2022) |
| Human | $d_{ss35}$ | 0.235–0.701 | 0.265 | 0.447 | 0.620 | Swapped Min/Max (2015) |
| Human | $I_{\mathrm{engag}}$ | 0.022–1.028 | 0.630 | 0.557 | 0.857 | Swapped (2018, 2024); flagged 0.022 & 1.028 |
| Financial | $IC$ | 32,313–89,279 | 56,165 | 62,634 | 68,201 | Clean monotonic order |
| Financial | $ROIC$ | 0.095–0.250 | 0.209 | 0.192 | 0.213 | Clean monotonic order |
| Manufactured | $\bar{F}$ | 21,940–80,077 | 25,812 | 56,428 | 69,632 | Swapped Min/Max (2018) |

### Fig. S1. Multi-panel 2D trajectories of the 12 IFTAF indicators across six capitals (2015–Feb 2026)

![Fig. S1: Multi-panel 2D trajectories of the twelve IFTAF indicators across six capitals](FigA1_Uzbek_Pilot_Springer.png)

*Note: Shaded bands denote verified `[Min, Max]` ranges after boundary reconciliation; solid lines represent period midpoints; the vertical dashed line separates annual records (2015–2025) from interim monthly snapshots (Jan–Feb 2026).*

---

## Supplementary File S2. Expert Assessment Survey Instrument (n = 5)

### Table S2. Structured Likert-scale items (Section B, 1–5 scale) and open-ended prompts (Section C)

| Section | Item | Exact Survey Statement / Open-Ended Prompt |
|---|---|---|
| Section B (Likert 1–5) | Q1 | The theoretical foundations of the framework are relevant to assessing financial reporting quality in terms of transparency and sustainability. |
| | Q2 | The selected dimensions adequately reflect key aspects of transparency and sustainability in financial reporting. |
| | Q3 | The assessment criteria logically operationalize the conceptual dimensions. |
| | Q4 | The use of analytical indicators (e.g., Benford's Law, M-score) is appropriate for evaluating reporting quality. |
| | Q5 | The inclusion of company-specific sustainability indicators improves the practical relevance of the framework. |
| | Q6 | Mapping results to the six capitals is conceptually sound and practically meaningful. |
| | Q7 | The Integrated Capital Value Index ($I_c$) is a useful synthetic measure for decision-making. |
| | Q8 | Overall, the framework is applicable in professional practice. |
| Section C (Open-ended) | O1 | Which elements of the framework do you find most relevant from a practitioner's perspective? |
| | O2 | Are there any important dimensions, criteria, or indicators missing in the framework? |
| | O3 | Which parts of the framework require clarification or simplification? |
| | O4 | How could the framework be improved to increase its practical applicability? |
| | O5 | Do you see potential use cases for this framework in your professional environment? |

---

## Data Availability & Confidentiality Notice
* **Corporate pilot data:** In accordance with the confidentiality agreement with the partner enterprise in Uzbekistan, the underlying raw Excel workbooks are not publicly released. Anonymized summary statistics, audit records, and multi-panel trajectory plots are provided above.
* **Expert evaluation responses:** In compliance with research ethics and GDPR, raw survey responses containing expert names, email addresses, and LinkedIn profiles are withheld; only the survey instrument and aggregated statistics (reported in the manuscript) are published.
* **Related open-source prototype:** ForensiScore BBAPQ (v0.1.0) — https://github.com/ferangiz-abdurakhmonova/ForensiScore-BBAPQ


## Related Open-Source Software
* **ForensiScore BBAPQ (v0.1.0):** https://github.com/ferangiz-abdurakhmonova/ForensiScore-BBAPQ
