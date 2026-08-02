# Horizon Financial Group — Loan Default Risk Analysis

## I- Overview

Horizon Financial Group has issued 600+ personal loans across 2024–2025, with an observed default rate of roughly 1 in 4 loans well above the company's 12% target. This analysis examines the loan book and borrower data to identify the key drivers of default risk and recommend concrete underwriting thresholds.

**Business question:** What is driving defaults, and how should Horizon adjust its credit scoring model and loan approval thresholds?

---

## II- Data

| Dataset | Description | Rows | Key Columns |
|---|---|---|---|
| `borrowers.csv` | Borrower demographics & profile | 500 | `borrower_id`, `age`, `state`, `education_level`, `employment_status`, `years_employed`, `annual_income`, `credit_score`, `home_ownership`, `dependents`, `existing_monthly_debt` |
| `loans.csv` | Loan application & repayment details | 601 | `loan_id`, `borrower_id`, `application_date`, `loan_purpose`, `loan_amount`, `term_months`, `interest_rate`, `monthly_payment`, `dti_ratio`, `loan_status`, `days_delinquent`, `defaulted` |

Note: borrowers can have multiple loans (500 borrowers → 601 loans), so the unit of analysis throughout is **the loan**, not the borrower.

---

## III. Tech Stack

- Python (Pandas, NumPy, Matplotlib, SciPy, Seaborn)
- Jupyter Notebook
- Excel

---

## IV. Methodology

1. **Import & explore**: loaded both CSVs, checked nulls/dtypes/duplicates, ran summary statistics
2. **Join**: merged `loans` and `borrowers` on `borrower_id` (inner join, 601 rows, no unmatched loans)
3. **Segmentation**: default rates by credit score bucket, DTI bucket, employment status, tenure bucket, and loan purpose
4. **Statistical testing**: t-test (loan amount vs. default), chi-square test (tenure <2yrs vs. default)
5. **Correlation analysis**: Pearson correlation of numeric features against `defaulted`
6. **Visualization**: bar charts and scatter plot (see `/images`)
7. **Recommendations**: proposed underwriting thresholds validated against historical data

---

## V. Key Findings

### 1. Overall Default Rate

**Overall: 24.3%** (146 of 601 loans) roughly double the 12% target.

### 2. Default Rate by Credit Score Bucket

| Credit Score Range | Loans | Defaults | Default Rate |
|---|---|---|---|
| 520–599 | 116 | 57 | **49.1%** |
| 600–649 | 93 | 27 | 29.0% |
| 650–699 | 75 | 21 | 28.0% |
| 700–749 | 86 | 14 | 16.3% |
| 750+ | 231 | 27 | 11.7% |

<!-- 📎 INSERT CHART: images/default_rate_by_credit_score.png -->
![alt Default Rate by Credit Score Bucket](images/default_rate_by_credit_score.png)

**Finding:** Highest-risk bucket is **520–599** at 49.1% roughly 4x the rate of the 750+ bucket. Default risk decreases monotonically as credit score rises.

### 3. DTI Ratio vs. Default

| DTI Range | Loans | Defaults | Default Rate |
|---|---|---|---|
| 0–20% | 48 | 8 | 16.7% |
| 20–30% | 78 | 10 | 12.8% |
| 30–40% | 111 | 13 | 11.7% |
| 40–50% | 94 | 22 | 23.4% |
| 50–60% | 99 | 32 | 32.3% |
| 60%+ | 171 | 61 | 35.7% |

Correlation (DTI vs. default): **r = 0.192**

<!-- 📎 INSERT CHART: images/dti_vs_default_scatter.png -->
![alt DTI vs. Credit Score, Colored by Default Status](images/dti_vs_default_scatter.png)

**Finding:** Clear inflection point around **40% DTI** default rates roughly double once DTI crosses this threshold. Loans with DTI > 100% (n=22) default at 36.4%.

**Recommended DTI cutoff: 40%**

### 4. Loan Purpose & Loan Amount

| Loan Purpose | Loans | Defaults | Default Rate |
|---|---|---|---|
| Wedding | 56 | 18 | 32.1% |
| Home Improvement | 70 | 20 | 28.6% |
| Auto Loan | 59 | 16 | 27.1% |
| Business Loan | 58 | 14 | 24.1% |
| Education | 53 | 12 | 22.6% |
| Vacation | 62 | 14 | 22.6% |
| Major Purchase | 68 | 15 | 22.1% |
| Debt Consolidation | 51 | 11 | 21.6% |
| Moving | 56 | 12 | 21.4% |
| Medical Expenses | 68 | 14 | 20.6% |

<!-- 📎 INSERT CHART: images/default_rate_by_loan_purpose.png -->
![alt Default Rate by Loan Purpose](images/default_rate_by_loan_purpose.png)


**Loan amount:** No significant relationship with default (t-test p = 0.658). Defaulted loans averaged $22,571 vs. $22,013 for paid loans not a meaningful difference.

**Finding:** Wedding, Home Improvement, and Auto loans run 8-12 points above average, but the spread is narrower than credit score or DTI treat as a secondary factor.

### 5. Employment Status & Tenure

**Employment status** narrow spread (22.7%–27.7% across categories), not a strong standalone driver.

| Tenure | Loans | Defaults | Default Rate |
|---|---|---|---|
| 0–1 yr | 84 | 29 | 34.5% |
| 1–2 yrs | 51 | 13 | 25.5% |
| 2–5 yrs | 95 | 11 | 11.6% |
| 5–10 yrs | 110 | 33 | 30.0% |
| 10+ yrs | 261 | 60 | 23.0% |

**<2 years employed vs. 2+ years:**

| Group | Loans | Default Rate |
|---|---|---|
| ≥ 2 years | 517 | 22.6% |
| < 2 years | 84 | **34.5%** |

Chi-square = 4.93, **p = 0.026** (statistically significant)

**Finding:** Employment tenure under 2 years is a confirmed, statistically significant risk factor.

### 6. Correlation Summary

| Variable | Correlation with Default |
|---|---|
| credit_score | -0.286 |
| interest_rate | 0.199 |
| dti_ratio | 0.192 |
| loan_amount | 0.018 |
| years_employed | -0.007 |
| annual_income | -0.082 |

*Note: `interest_rate`'s correlation likely reflects existing risk-based pricing (riskier borrowers already charged more) rather than a new independent driver.*

---

## VI. Recommendations

### Top 3 Risk Factors (ranked by evidence strength)

1. **Credit score**: strongest predictor; monotonic 37-point spread across buckets
2. **DTI ratio**: threshold effect at ~40%; risk roughly doubles above this line
3. **Employment tenure < 2 years**: smaller but statistically confirmed effect (p=0.026)

### Not Meaningful Drivers
Loan amount, employment status type, annual income, loan purpose (secondary at best).

### Proposed Underwriting Thresholds

| Criterion | Threshold |
|---|---|
| Minimum credit score | **700** |
| Maximum DTI | **40%** |
| Manual review trigger | Employment tenure < 2 years |

**Validation:** Applying credit score ≥ 700 AND DTI ≤ 40% to the historical book yields a default rate of **9.93%** (141 of 601 loans) — under the 12% target and less than half the current 24.3% rate.

### Tradeoff to Consider
Tightening to these thresholds would have excluded ~77% of historical applicants (460 of 601). This volume reduction must be weighed against the risk reduction before finalizing policy.

### Next Steps
- Validate thresholds on a holdout sample or newly originated loans
- Monitor approval volume impact of tightened criteria
- Consider a tiered approach (e.g., stricter terms/higher rates for borderline applicants) rather than a hard cutoff, to balance risk and volume

---

## VII. Repository Structure

```
├── data/
│   ├── borrowers.csv
│   └── loans.csv
├── notebooks/
│   └── loan_default_analysis.ipynb
├── images/
│   ├── default_rate_by_credit_score.png
│   ├── default_rate_by_loan_purpose.png
│   └── dti_vs_default_scatter.png
└── README.md
```

---

## 👤 Author
https://github.com/ehampala

