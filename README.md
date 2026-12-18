# Intercultural Friendships and Student Sense of Belonging: A Statistical Study

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE)
[![Report PDF](https://img.shields.io/badge/Report-PDF-blue.svg)](report/intercultural-friendship-belonging-report.pdf)

> **Individual Empirical Statistics Project (UWC Changshu China, 2025):** Cohort-stratified survey and linear regression analysis examining the relationship between close intercultural friendships and self-reported sense of belonging ($n = 50$).

## Research Question & Motivation

United World College Changshu China (UWC CSC) brings together Chinese and international students around a mission of intercultural understanding, yet cultural and language gaps often create distinct friend groups on campus. This project tests whether that mission shows up quantitatively in student life: **Is there a positive linear association between how many of a student's five closest friends come from different cultural backgrounds and their self-reported sense of belonging at UWC CSC?**

## Key Findings

Across $n = 50$ surveyed students (drawn proportionally from the 631-student population: 13 FP, 18 DP1, 19 DP2), close intercultural friendships showed a strong positive linear association with sense of belonging:

- **Least Squares Regression Line (LSRL):** $\hat{y} = 1.1157x + 3.6789$
- **Pearson Correlation:** $r = 0.9011$
- **Coefficient of Determination:** $R^2 = 0.812$ (81.2% of variance in belonging scores accounted for by the linear model in this sample)

| Variable | Scale | Mean | Median | Mode | Std. Dev. |
|---|---|---:|---:|---:|---:|
| Close Intercultural Friends ($x$) | 0–5 (out of 5 closest friends) | 3.12 | 4 | 5 | 2.05 |
| Sense of Belonging ($y$) | 1–10 self-rating | 7.16 | 7 | 7 | 2.53 |

Each additional close intercultural friend corresponds to a **+1.12-point** increase in predicted belonging score on the 1–10 scale, from an intercept baseline of **3.68** at $x = 0$. Open-ended responses highlighted specific campus contexts where these friendships formed—common room conversations, cultural weeks, *Zhixing* activities, and cooking in the International Kitchen.

## Approach & Methodology

```mermaid
flowchart LR
    A["Population Framing<br/>UWC CSC (N = 631)<br/>FP ~170, DP1 &gt;200, DP2 &gt;200"] --> B["Proportional Cohort Quotas<br/>13 FP + 18 DP1 + 19 DP2<br/>(n = 50, convenience recruitment)"]
    B --> C["Microsoft Form Survey<br/>x: intercultural friends (0–5)<br/>y: belonging (1–10) + open prompt"]
    C --> D["Bivariate Analysis (Excel)<br/>Summary stats, histograms, LSRL,<br/>r, R², residual diagnostics"]
```

- **Sampling Design:** Cohort quotas were sized proportionally to the three grade strata (FP, DP1, DP2) using admissions office enrollment counts. Because a full student roster was unavailable for probability sampling, participants within each stratum were recruited via convenience sampling, intentionally reaching beyond the most vocal students.
- **Diagnostics:** Computed univariate summaries, frequency histograms, scatter plot with LSRL, Pearson $r$, $R^2$, and a residual plot in Excel to inspect linearity and error spread.
- **Privacy:** Raw individual form responses are not published to preserve student anonymity.

## Repository Structure & Reading Guide

If you have 2 minutes, open **`report/intercultural-friendship-belonging-report.pdf`**:
- **Pages 1–3:** Research motivation, sampling design, and cohort allocation.
- **Pages 4–5:** Summary table, histograms, scatter plot with LSRL, residual plot, and qualitative response table.
- **Pages 6–8:** Statistical interpretation, limitations (confounding & self-report bias), and campus applications.

```text
.
├── README.md
├── LICENSE
└── report/
    └── intercultural-friendship-belonging-report.pdf   # Full 9-page report
```

## Context & Contribution

Completed independently by **Iris Liu** as the Semester 1 **FP Mathematics** project (*Mathematical Project for Peace and Sustainability*) at **United World College Changshu China (UWC CSC)**, Fall 2025. All survey design, data collection, Excel analysis, and writing were carried out individually.

## Limitations & Open Questions

1. **Correlation, Not Causation:** Unmeasured confounders—such as extroversion, pre-existing social skills, or bilingual fluency—may independently drive both intercultural friendships and a stronger sense of belonging.
2. **Non-Probability Recruitment:** Although cohort sizes were proportionally stratified, convenience recruitment within strata can still introduce selection bias relative to true stratified random sampling.
3. **Discrete Bounded Scales & Residual Outliers:** Both variables are discrete and bounded ($x \in \{0,\dots,5\}$, $y \in \{1,\dots,10\}$), causing overlapping points on the scatter plot and ceiling effects at $x = 5$. The residual plot also shows two large outliers (around $+4.3$ at $x = 0$ and $-3.8$ at $x = 1$), indicating meaningful individual variation not captured by a single predictor.
4. **Next Steps:** Testing Spearman's rank correlation alongside Pearson $r$, disaggregating by local vs. international student status, and controlling for language fluency or time spent on campus.

## Key References

- Pettigrew, T. F., & Tropp, L. R. (2006). A meta-analytic test of intergroup contact theory. *Journal of Personality and Social Psychology*, 90(5), 751–783.

## License

Report and documentation are released under [CC-BY-4.0](LICENSE).
