# Data Science Interview Guide

[← Roles](./README.md) · [← README](../README.md)

> Statistics, SQL, experimentation, modeling, and case studies for DS/Analytics roles.

---

## Interview rounds

| Round | Weight | Topics |
|-------|--------|--------|
| SQL | 30% | Joins, window functions, optimization |
| Statistics & probability | 25% | Hypothesis testing, distributions |
| ML modeling | 20% | Feature engineering, model selection |
| Case study / product | 15% | Metrics, A/B tests, business impact |
| Coding (Python) | 10% | Pandas, NumPy basics |
| Behavioral | — | [Behavioral](../behavioral/README.md) |

---

## SQL (40 questions)

| # | Question |
|---|----------|
| 1 | Write a query to find the 2nd highest salary |
| 2 | Find duplicate emails in a table |
| 3 | Calculate running total with window functions |
| 4 | ROW_NUMBER vs RANK vs DENSE_RANK |
| 5 | Self-join use cases |
| 6 | LEFT JOIN vs INNER JOIN — when to use each |
| 7 | Find customers who never ordered |
| 8 | Cohort retention query |
| 9 | Month-over-month growth calculation |
| 10 | Pivot rows to columns (CASE WHEN) |
| 11 | Unpivot columns to rows |
| 12 | Find consecutive login days |
| 13 | Sessionization of event data |
| 14 | Funnel analysis query |
| 15 | DAU/MAU calculation |
| 16 | Rolling 7-day average |
| 17 | Percentile calculation |
| 18 | Nth highest value per group |
| 19 | Delete duplicates keeping one row |
| 20 | Find gaps in sequential IDs |
| 21 | Recursive CTE for hierarchies |
| 22 | EXISTS vs IN — performance |
| 23 | HAVING vs WHERE |
| 24 | Index impact on query performance |
| 25 | Explain a slow query optimization |
| 26 | Normalize vs denormalize for analytics |
| 27 | Star schema vs snowflake |
| 28 | Fact vs dimension tables |
| 29 | SCD Type 1 vs Type 2 |
| 30 | Data quality checks in SQL |
| 31 | Handle NULL in aggregations |
| 32 | String parsing in SQL |
| 33 | Date/time manipulation |
| 34 | Cross join use cases |
| 35 | Anti-join pattern |
| 36 | Semi-join pattern |
| 37 | Approximate count distinct |
| 38 | Sampling techniques in SQL |
| 39 | Query to detect data anomalies |
| 40 | Write a query for A/B test results |

→ Deep dive: [Database/SQL guide](./database-sql.md)

---

## Statistics & Probability (35 questions)

| # | Question |
|---|----------|
| 1 | Mean vs median vs mode — when to use each |
| 2 | Variance and standard deviation |
| 3 | Normal distribution properties |
| 4 | Central Limit Theorem |
| 5 | Confidence intervals |
| 6 | p-value interpretation |
| 7 | Type I vs Type II errors |
| 8 | Statistical power |
| 9 | t-test vs z-test |
| 10 | Chi-square test use cases |
| 11 | ANOVA |
| 12 | Correlation vs causation |
| 13 | Pearson vs Spearman correlation |
| 14 | Simpson's paradox |
| 15 | Bayes theorem with example |
| 16 | Conditional probability |
| 17 | Expected value calculation |
| 18 | Law of large numbers |
| 19 | Sampling bias types |
| 20 | Survivorship bias |
| 21 | Multiple testing correction |
| 22 | Bonferroni correction |
| 23 | Bootstrap method |
| 24 | Permutation tests |
| 25 | Effect size vs statistical significance |
| 26 | Logistic regression interpretation |
| 27 | Odds ratio |
| 28 | Poisson distribution use cases |
| 29 | Exponential distribution |
| 30 | Maximum likelihood estimation |
| 31 | MLE vs MAP |
| 32 | Bias in estimators |
| 33 | Outlier detection methods |
| 34 | Missing data mechanisms (MCAR, MAR, MNAR) |
| 35 | Imputation strategies |

---

## A/B Testing & Experimentation (20 questions)

| # | Question |
|---|----------|
| 1 | Design an A/B test from scratch |
| 2 | Sample size calculation |
| 3 | Minimum detectable effect |
| 4 | When to stop an experiment early |
| 5 | Peeking problem |
| 6 | Multiple variant testing (A/B/C) |
| 7 | Guardrail metrics |
| 8 | Novelty effect |
| 9 | Network effects in experiments |
| 10 | Interference between treatment groups |
| 11 | Difference-in-differences |
| 12 | Synthetic control method |
| 13 | Intent-to-treat vs per-protocol |
| 14 | Spillover effects |
| 15 | Holdout groups |
| 16 | Long-term vs short-term metrics |
| 17 | Metric selection for experiments |
| 18 | Bayesian A/B testing |
| 19 | Sequential testing |
| 20 | Post-experiment analysis pitfalls |

---

## ML for Data Science (25 questions)

| # | Question |
|---|----------|
| 1 | Feature engineering for tabular data |
| 2 | Handling categorical variables |
| 3 | Feature scaling importance |
| 4 | Train/test leakage detection |
| 5 | Cross-validation for time series |
| 6 | Random forest feature importance |
| 7 | Gradient boosting intuition |
| 8 | Regularization to prevent overfitting |
| 9 | Class imbalance handling |
| 10 | Model evaluation metric selection |
| 11 | Precision-recall tradeoff |
| 12 | ROC-AUC interpretation |
| 13 | Calibration plots |
| 14 | SHAP for model explainability |
| 15 | Clustering for customer segmentation |
| 16 | RFM analysis |
| 17 | Churn prediction approach |
| 18 | Recommendation system basics |
| 19 | Time series forecasting methods |
| 20 | Anomaly detection techniques |
| 21 | NLP basics for DS: TF-IDF |
| 22 | Topic modeling (LDA) |
| 23 | Causal inference: propensity scores |
| 24 | Uplift modeling |
| 25 | Model deployment considerations |

---

## Product / Case Study (15 questions)

| # | Question |
|---|----------|
| 1 | How would you measure success for feature X? |
| 2 | Design a dashboard for executives |
| 3 | Facebook friend suggestions — approach |
| 4 | Detect fake accounts — features and model |
| 5 | Estimate number of Uber rides in NYC |
| 6 | Spotify shuffle — is it truly random? |
| 7 | YouTube recommendation — key metrics |
| 8 | Define North Star metric for a product |
| 9 | Investigate a sudden metric drop |
| 10 | Design a pricing experiment |
| 11 | How to prioritize data science projects |
| 12 | Build vs buy for ML models |
| 13 | Data pipeline design for analytics |
| 14 | Stakeholder communication of results |
| 15 | Ethical considerations in data science |

---

## Python coding (10 problems)

| # | Task |
|---|------|
| 1 | Load CSV, group by, aggregate with Pandas |
| 2 | Handle missing values in a DataFrame |
| 3 | Merge two DataFrames on key |
| 4 | Apply custom function to column |
| 5 | Pivot table creation |
| 6 | Time series resampling |
| 7 | Calculate correlation matrix |
| 8 | One-hot encode categoricals |
| 9 | Train/test split with sklearn |
| 10 | Plot distribution with matplotlib/seaborn |

---

## Best resources

| Resource | Link |
|----------|------|
| SQL guide | [database-sql.md](./database-sql.md) |
| ML guide | [ml-ai.md](./ml-ai.md) |
| Strata Scratch | [stratascratch.com](https://www.stratascratch.com/) |
| Mode SQL Tutorial | [mode.com/sql-tutorial](https://mode.com/sql-tutorial/) |
| Practical Statistics | [openintro.org](https://www.openintro.org/) |
