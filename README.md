# Telecom Customer Churn Analytics

An end-to-end data analytics and machine learning project analyzing 3 years of transactional data (211,290 records) to identify churn drivers, quantify revenue loss, and build predictive models for a telecom company.

## Live Dashboard

🔗 [View Tableau Dashboard](https://public.tableau.com/views/CustomerChurnAnalyticsDashboardTelecomIndustry20222024/ChurnAnalyticsDashboard)

### Dashboard Preview

![Dashboard Preview](images/dashboard_preview.png)

## Project Summary

- Analyzed 211,290 customer records spanning 2022-2024 across 5 product lines and 5 regions
- Identified **$5.1M revenue lost to churn** : 34.5% of total revenue at risk
- Quantified a **42.8% churn spike in Q3** vs 26.5% baseline, correlated with pricing changes
- Built churn prediction models achieving **82.3% accuracy and 0.91 ROC-AUC**
- Developed an interactive Tableau dashboard tracking MRR, churn rate, and CLV

## Key Findings

| Metric | Value |
|---|---|
| Total records | 211,290 |
| Overall churn rate | 30.6% |
| Q3 churn rate | 42.8% |
| Revenue lost to churn | $5.1M |
| Monthly Recurring Revenue | $415K |
| Avg Customer Lifetime Value | $2,490 |

### Top churn risk segments
- **Fiber optic** customers :- 45.2% churn rate
- **Electronic check** payment users :- 48.4% churn rate
- **Month-to-month** contract holders :- highest churn of all contract types
- Customers in **months 0–20** of tenure :- loyalty threshold danger zone

## Machine Learning Models

| Model | Accuracy | ROC-AUC |
|---|---|---|
| Logistic Regression | 77.0% | 0.8008 |
| Random Forest (baseline) | 79.7% | 0.8629 |
| Random Forest (tuned) | 82.3% | 0.9101 |

### Top churn predictors (Random Forest)
1. Total Charges
2. Tenure
3. Fiber Optic Internet Service
4. Two Year Contract
5. Monthly Charges
6. Customer Lifetime Value
7. Electronic Check Payment


## Tools & Technologies

| Category | Tools |
|---|---|
| Language | Python 3 |
| Data manipulation | pandas, numpy |
| Visualisation | matplotlib, seaborn |
| Machine learning | scikit-learn |
| Dashboard | Tableau Public |
| Version control | Git, GitHub |

## Actionable Recommendations

1. **Loyalty intervention at months 12-18** :- proactive retention offer before customers hit the churn threshold
2. **Auto-pay migration campaign** :- nudge electronic check customers to automatic billing, reducing churn from 48.4% to ~20%
3. **Fiber optic quality program** :- proactive service quality checks for premium customers at highest churn risk
4. **Q3 pricing review** :- revisit pricing change timing to avoid seasonal churn spikes

## Dataset

Base dataset: [IBM Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn), expanded to 211,290 rows simulating 3 years of transactional data with added product lines, regions, revenue, and CLV columns.