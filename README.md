# Loan Default Risk Analysis

**Dataset:** [Loan Default Dataset on Kaggle](https://www.kaggle.com/datasets/yasserh/loan-default-dataset) (148,670 records)

## Problem Statement
Reduce loan default risk by identifying the top borrower and loan characteristics linked to default, and segmenting borrowers into risk tiers using SQL, within a 2-week project timeline.

## Key Findings

1. **Data Quality Issue Found:** Three columns (`rate_of_interest`, `Interest_rate_spread`, `Upfront_charges`) are null in 99–100% of defaulted loans but 0–3% of non-defaulted loans — indicating these fields are populated only after a loan performs normally, not before an outcome is known. Excluded from analysis to avoid data leakage.

2. **Credit Score is not a meaningful predictor in this dataset.** Default rate stayed flat at 24–25% across every credit score band, from "Poor" to "Excellent" — contrary to conventional lending assumptions.

3. **Loan-to-Value (LTV) ratio is the strongest risk driver.** Default rate nearly doubled from the lowest LTV tier (13.33%) to the highest (26.79%) — borrowers with less equity cushion in their property default significantly more often.

4. **Loan purpose shows a moderate signal.** One loan purpose category (p2) defaulted at 33.08%, notably higher than the other three categories (23–26%), though the sample size for this group was smaller and the underlying purpose category wasn't labeled in the source data.

## Risk Tier Segmentation (built on LTV)

| Tier | Default Rate |
|---|---|
| Low Risk (LTV < 80%) | 13.33% |
| Medium Risk (LTV 80–95%) | 18.40% |
| High Risk (LTV 95%+) | 26.79% |

## Visualization
![Default Rate Findings](default_rate_findings.png)

## Tools Used
SQL (SQLite), Python (pandas, matplotlib, seaborn)
