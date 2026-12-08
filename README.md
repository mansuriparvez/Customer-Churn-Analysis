# Customer Churn Analysis & Customer Intelligence

## Project Overview
An end-to-end data analytics project using **SQLite, Python (Pandas, NumPy), Matplotlib, and Seaborn** to analyze customer churn, identify high-risk segments, and uncover key drivers behind cancellations.

## Workflow
1. **Data Extraction:** Connected to a SQLite database (`customer_churn.db`) and extracted 3 tables (`db_customer`, `db_subscription`, `db_support`).
2. **Data Cleaning:** Handled missing country values using state-to-country mapping, standardized gender labels, converted date columns, and removed irrelevant columns.
3. **Feature Engineering & Merging:** Created `churn_flag`, `tenure_days`, and `churn_risk` categories. Resolved duplicate support records by aggregating `complaint_count` and keeping the latest complaint before performing left joins.
4. **EDA & Visualization:** Calculated core business KPIs and built trend/correlation visuals using Matplotlib and Seaborn. Exported the clean dataset (`exported_churn_data.csv`) for Power BI dashboarding.

## Key Insights
- **Overall Churn Rate:** 28.57% | **Retention Rate:** 71.43%
- **Plan-wise Churn:** Basic plan has the highest churn rate at **60%**, compared to Standard (22.22%) and Premium (14.29%).
- **Revenue Metrics:** ARPU is **18.85**, with **73.94K** in Revenue at Risk from churned users.
- **Support Impact:** Strong positive correlation (**0.77**) between support escalations and customer churn.

## Tools Used
- Python (Pandas, NumPy, Matplotlib, Seaborn)
- SQLite3 (SQL)
- Jupyter Notebook (VS Code)
