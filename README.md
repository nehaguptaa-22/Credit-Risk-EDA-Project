# Credit-Risk-EDA-Project
Exploratory Data Analysis on loan application and credit history data to identify key default drivers.
# Credit-Risk-EDA-Project
Exploratory Data Analysis (EDA) and statistical hypothesis testing on **307,511** consumer loan applications and historical loan records to identify the key drivers of loan default and recommend data-backed underwriting rules.

---

## Project Overview

Financial institutions face a core lending trade-off: approving high-risk applicants leads to financial losses through loan defaults, while rejecting reliable borrowers results in missed business opportunities. This project analyzes applicant demographics, income, loan terms, employment history, housing stability, external credit bureau scores, and prior loan application outcomes to distinguish low-risk borrowers from high-risk segments.

---

## Repository Structure

```text
Credit-Risk-EDA-Project/
├── notebooks/
│   └── credit_risk_analysis.ipynb        # End-to-end Google Colab EDA & hypothesis testing notebook
├── reports/
│   ├── Credit Risk EDA Report.pdf        # Complete project report (datasets, cleaning, insights & recommendations)
│   └── Credit Risk EDA Charts Report.pdf # Compiled visual report with all 14 EDA charts & descriptions
└── README.md                             # Project overview, methodology, and findings
```
- (Note: Raw CSV files exceed GitHub's 100 MB file size limit and are excluded from the repository.)
  
# Dataset Details:
- credit_risk_applicants.csv (app_df): 307,511 rows × 122 columns containing current loan applications, applicant demographics, financial amounts, employment details, housing type, external credit scores, and the binary target (TARGET: 0 = Repaid on time, 1 = Defaulted).
- credit_risk_previous_loans.csv (prev_df): Historical loan application records linked via SK_ID_CURR showing prior contract statuses (Approved, Refused, Canceled, Unused offer).
- credit_risk_metadata.csv (meta_df): Data dictionary defining column names across both tables.
  
# Methodology & Data Cleaning 
- Missing Value Audit: Dropped columns missing more than 50% of their values to prevent distortion.
- Anomaly & Placeholder Handling: Replaced the +365,243 system placeholder code in DAYS_EMPLOYED (used for retired/unemployed applicants) with NaN prior to analysis.
- Feature Engineering: Converted negative day counts (DAYS_BIRTH, DAYS_EMPLOYED) into positive years (AGE_YEARS, EMPLOYED_YEARS) and categorized AMT_INCOME_TOTAL into four brackets.
- Univariate & Bivariate Visual Analysis: Generated 14 visualizations covering target class distribution, income/credit/annuity distributions, demographic breakdowns, occupation and housing risk rates, external credit score boxplots, a 9-feature correlation heatmap, and historical application status comparisons.
- Statistical Hypothesis Testing (scipy.stats): Validated findings using Welch's two-sample T-tests and a Chi-Square test of independence.
# Key Findings
Key Findings
- Class Balance: 91.9% (282,686) of customers repaid on time, while 8.1% (24,825) defaulted.
- Outside Credit Scores Matter Most: EXT_SOURCE_2 and EXT_SOURCE_3 have the strongest link to repayment. Defaulters had much lower median scores (~0.44 and ~0.38) than good payers (~0.57 and ~0.55).
-Income & Loan Size: High earners (>225k) defaulted the least (6.5%). Very large loans did not cause higher defaults because banks screen big borrowers more strictly.
-Housing & Demographics: Younger applicants, people with lower education levels, renters (12.3%), and those living with parents (11.7%) defaulted more than homeowners (7.8%).
- Job Type: Low-skill Laborers (17.2%) and Drivers (11.3%) defaulted more than twice as often as Accountants (4.8%) and Managers (6.2%).
- Past Loan History: Applicants whose earlier loans were Refused defaulted 12.0% of the time on new loans, compared to 7.6% for previously Approved clients.
# Tools Used
- Language: Python 3
- Libraries: Pandas, NumPy, Matplotlib, Seaborn, SciPy
- Environment: Google Colab & Google Drive
