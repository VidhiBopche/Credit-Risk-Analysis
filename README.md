# Consumer Lending Risk Insights Through Data-Driven Analytics

## Project Overview

This project performs an end-to-end credit risk analysis to identify factors associated with loan defaults and generate actionable business insights for financial institutions.

The project combines data preprocessing, exploratory data analysis (EDA), feature engineering, statistical hypothesis testing and business analytics to support informed lending decisions.

Developed as part of the Advanced Analytics using Statistics module at CDAC.

## Project Objectives

- Identify key indicators associated with loan defaults.
- Understand customer financial and borrowing behaviour.
- Analyze the relationship between previous loan rejections and current payment difficulties.
- Validate business hypotheses using statistical tests.
- Develop data-driven credit risk management recommendations.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and programming |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SciPy | Statistical hypothesis testing |
| Statsmodels | Proportion tests and Welch's ANOVA |
| Google Colab | Notebook development |
| Microsoft PowerPoint | Business reporting |
| Git & GitHub | Version control |

## Dataset Overview

| Metric | Value |
|---|---:|
| Current loan applicants | 161,137 |
| Previous loan records | 1,670,214 |
| Defaulters | 13,119 |
| Non-defaulters | 148,018 |
| Overall default rate | 8.14% |
| Final dataset dimensions | 161,137 × 99 |

The datasets contain customer demographics, financial information, employment details, external credit scores and previous loan application records.

## Project Workflow

1. Data Collection
2. Data Profiling
3. Missing Value Analysis
4. Data Cleaning and Preprocessing
5. Anomaly and Outlier Detection
6. Feature Engineering
7. Univariate Analysis
8. Bivariate Analysis
9. Multivariate Analysis
10. Correlation Analysis
11. Previous Loan History Analysis
12. Statistical Hypothesis Testing
13. Business Recommendations
14. Final Dataset Export

## Data Preprocessing

- Identified missing values and duplicate records.
- Removed selected columns with excessive missing values.
- Retained important credit risk indicators.
- Treated anomalous employment duration values.
- Identified financial outliers using the Interquartile Range (IQR) method.
- Aggregated previous loan records at the customer level.
- Combined datasets using a left join.

## Feature Engineering

The following features were created to support credit risk analysis:

- AGE_YEARS
- EMPLOYMENT_YEARS
- CREDIT_INCOME_RATIO
- ANNUITY_INCOME_RATIO
- CREDIT_GOODS_RATIO
- AGE_GROUP
- INCOME_GROUP
- TOTAL_PREVIOUS_LOANS
- TOTAL_REFUSED
- TOTAL_APPROVED
- AVG_PREVIOUS_CREDIT
- HAS_PREVIOUS_HISTORY
- PREVIOUSLY_REFUSED

## Exploratory Data Analysis

### Univariate Analysis

Analyzed income, credit amount, age, annuity, employment duration and education distributions.

### Bivariate Analysis

Examined relationships between loan default and income groups, credit amounts, housing type, occupation and external credit scores.

### Multivariate Analysis

Investigated relationships involving income, credit amount, age, occupation, housing characteristics and default status.

### Correlation Analysis

External credit scores emerged as the strongest individual numerical indicators associated with default.

| Feature | Correlation with TARGET |
|---|---:|
| EXT_SOURCE_3 | -0.1774 |
| EXT_SOURCE_2 | -0.1628 |
| EXT_SOURCE_1 | -0.1538 |

These negative correlations indicate that higher external credit scores are associated with fewer payment difficulties.

## Previous Loan History Analysis

| Customer Category | Default Rate |
|---|---:|
| Without previous rejection | 7.16% |
| With previous rejection | 10.40% |

Among applicants with recorded previous loan history, customers with previous loan rejections exhibited approximately 45% higher observed default rates.

## Statistical Hypothesis Testing

All tests were evaluated using a significance level of 5%.

| Statistical Test | Business Objective | Result |
|---|---|---|
| Independent Welch's T-test | Compare average income | Fail to reject H₀ |
| Two-proportion Z-test | Compare default rates across genders | Reject H₀ |
| Chi-square test | Education and default association | Reject H₀ |
| Chi-square test | Previous rejection and default association | Reject H₀ |
| One-proportion Z-test | Compare default rate with illustrative benchmark | Reject H₀ |
| Welch's ANOVA | Compare credit amounts across education groups | Reject H₀ |
| Robust Levene test | Compare income variability | Fail to reject H₀ |

Welch's ANOVA was used because the equal variance assumption of classical ANOVA was violated.

The robust Levene test was preferred over the classical F-test for interpreting income variability because of highly skewed income distributions.

The 8% benchmark used in the one-proportion Z-test is illustrative and does not represent a verified industry benchmark.

## Key Business Findings

- The overall observed default rate is 8.14%.
- External credit scores are important potential risk indicators.
- Previous loan rejections are significantly associated with current default status.
- Income alone is insufficient to explain loan default risk.
- Average credit amounts differ significantly across education groups.
- Statistical associations do not necessarily establish causation.

## Business Recommendations

- Prioritize repayment capacity and loan affordability.
- Evaluate external credit scores alongside verified financial information.
- Review previous credit and loan application history.
- Improve income and employment verification.
- Monitor customer
