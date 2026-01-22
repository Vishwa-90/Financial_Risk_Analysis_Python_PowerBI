![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-yellow.svg)
![Statistics](https://img.shields.io/badge/Statistics-Hypothesis%20Testing-green.svg)
![PowerBI](https://img.shields.io/badge/Dashboard-Power%20BI-purple.svg)
![Status](https://img.shields.io/badge/Project-Completed-success.svg)


🏦 Banking Risk Analytics & Customer Behavior Analysis

End-to-End Python | Statistics | 

📌 Project Overview

This project presents an end-to-end banking analytics solution using real-world–style transactional data.
The goal is to analyze customer transaction behavior, evaluate risk patterns, perform statistical hypothesis testing, and build a machine learning model to support data-driven risk management decisions.

The project mimics how analytics teams in banks assess customer risk, credit behavior, and transaction trends to improve credit decisioning and proactive monitoring.

## 📊 Dashboard Preview

The project includes an interactive **Power BI dashboard** to visualize transaction trends, customer risk distribution, and regional insights.

### 🔹 Dashboard Overview
![Dashboard Overview](dashboard/dashboard_overview.jpg)

### 🔹 Risk Analysis View
![Risk Analysis](dashboard/risk_analysis_view.jpg)


🎯 Business Objectives

Understand customer transaction behavior across time

Identify key drivers of customer risk

Validate business assumptions using hypothesis testing

Generate actionable insights and recommendations for banks

📂 Dataset Description

Records: 800 banking transactions

Domain: Retail Banking / Financial Services

Key Features:

Customer & Account Information

Transaction Type & Amount

Account Balance

Risk Score & Credit Rating

Region, Product, Firm, and Tenure

🛠️ Tools & Technologies

Python

Pandas, NumPy

Matplotlib, Seaborn

SciPy (Hypothesis Testing)

📊 Exploratory Data Analysis (EDA)

Key analyses performed:

Monthly and yearly transaction trends

Debit vs credit transaction dominance

Risk score distribution across account types

Credit rating behavior by tenure and region

Transaction amount and balance volatility

📌 Key Observation:
Debit transactions dominate over credit transactions across months and years, indicating customer behavior skewed toward spending rather than savings accumulation.

📐 Hypothesis Testing
Hypothesis 1: Risk Score by Account Type

H₀: Average RiskScore of Loan and Non-Loan accounts is equal

Result: No statistically significant difference

Conclusion: Account type alone does not determine customer risk

Hypothesis 2: Credit Rating by Region

H₀: CreditRating is independent of Region

Result: No statistically significant regional variation

Conclusion: Credit quality is consistent across regions

📌 These results highlight the importance of customer-level behavioral features over categorical segmentation.

🔑 Key Insights

Account type and region are weak predictors of risk

Customer behavior and transaction patterns dominate risk outcomes

Debit-heavy transaction behavior may indicate liquidity stress

Longer-tenured customers show more stable financial behavior

📈 Business Recommendations

Move from rule-based risk checks to ML-driven risk assessment

Monitor high debit and withdrawal patterns proactively

Focus on transaction behavior for early risk detection

Apply tighter monitoring for short-tenure customers

Use customer segmentation for targeted credit strategies

Banking-Risk-Analytics/
│
├── data/
│   └── barclays.csv
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_Hypothesis_Testing.ipynb
│
├── dashboard/
│   ├── Banking_Risk_Dashboard.pbix
│   ├── dashboard_overview.jpg
│   └── risk_analysis_view.jpg
│
├── reports/
│   └── Business_Insights.pdf
│
├── README.md
└── requirements.txt

"# Financial_Risk_Analysis_Python_PowerBI" 
