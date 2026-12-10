# 🛡️ Insurance Intelligence | Claims & Fraud Analytics

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black) ![DAX](https://img.shields.io/badge/DAX-Analytics-blue) ![Business Intelligence](https://img.shields.io/badge/Business-Intelligence-00897B) ![Records](https://img.shields.io/badge/Records-1000-orange)

## 📌 Project Overview

Insurance Intelligence is an interactive Power BI reporting solution designed to analyze insurance claims, reported fraud patterns, customer demographics, vehicle-related claims and property damage. It transforms insurance records into actionable insights to support claims monitoring and risk management.

## 🎯 Business Problem

Insurance teams need to understand claim volumes, financial exposure and patterns associated with reported fraud. This project consolidates key metrics and visualizations to help stakeholders explore these patterns and prioritize further investigation.

## 📊 Dataset Overview

- 1,000 records and 39 columns
- Customer demographics, policy details and annual premiums
- Incident dates, types, severity and geographic information
- Vehicle details, injury, property and vehicle claim amounts
- Reported fraud status (Y/N)

## 📈 Key Performance Indicators

| Metric | Value |
|---|---:|
| Total claim records | 1,000 |
| Total claim amount | 52,761,940 |
| Average claim amount | 52,761.94 |
| Fraudulent claims | 247 |
| Non-fraudulent claims | 753 |
| Reported fraud rate | 24.7% |
| Fraud-associated claim amount | 14,894,620 |

Values are calculated from the full source CSV. Currency is not explicitly specified.

## 🖥️ Dashboard Pages

### 1. Landing Page
Introduction to the Insurance Intelligence report.

![Landing Page](screenshots/00_landing_page.png)

### 2. Claims Overview
Claim volume, total and average claim amounts, fraud rate, monthly claim trends, customer demographics, education levels and authorities contacted. Includes gender and fraud-status filters.

![Claims Overview](screenshots/01_claims_overview.png)

### 3. Vehicle Claims & Fraud
Explores fraud rates by vehicle make, claim amounts by vehicle year, incident types and policy binding months.

![Vehicle Claims](screenshots/02_vehicle_claims.png)

### 4. Property Claims & Damage
Analyzes property claim amounts by damage status, policy-state geography and claim-related indicators.

![Property Claims](screenshots/03_property_claims.png)

### 5. Fraud Analysis
Compares fraudulent and non-fraudulent claims, fraud counts by policy binding month and claim amounts by incident month.

![Fraud Analysis](screenshots/04_fraud_analysis.png)

## 💡 Key Business Insights

- 24.7% of records are marked as fraudulent, representing approximately 28.23% of the total claim amount.
- Vehicle claims account for approximately 71.89% of total claim value.
- Average fraud-associated claim amount is 60,302.11, approximately 19.9% higher than the non-fraud average of 50,288.61.
- Major damage incidents have a reported fraud rate of approximately 60.5%, suggesting a segment worth further investigation.
- Multi-vehicle collisions are the most frequent incident type, accounting for 419 records (41.9%).

These are descriptive findings from the supplied dataset, not causal conclusions or fraud predictions.

## 🛠️ Tools & Technologies

- Microsoft Power BI Desktop — interactive reports and visualization
- DAX — KPI measures and aggregations
- Power Query — data connection and preparation environment
- CSV — source data

## ⚙️ Project Workflow

CSV Dataset → Data Preparation → KPI Measures → Interactive Visualizations → Business Insights

## 📂 Repository Structure

```text
Insurance-Intelligence-PowerBI/
├── dashboard/
│   └── Insurance_Intelligence.pbix
├── data/
│   └── insurance_dataset.csv
├── screenshots/
│   ├── 00_landing_page.png
│   ├── 01_claims_overview.png
│   ├── 02_vehicle_claims.png
│   ├── 03_property_claims.png
│   └── 04_fraud_analysis.png
└── README.md
```

## 🚀 How to Use

1. Download or clone this repository.
2. Open `dashboard/Insurance_Intelligence.pbix` using Microsoft Power BI Desktop.
3. If refreshing requires a new source path, update the CSV connection under Transform Data / Data Source Settings.
4. Explore the report pages, charts and available filters.

## 📚 Key Learnings

- Translating business requirements into meaningful KPIs
- Building interactive multi-page Power BI reports
- Analyzing insurance claims and reported fraud patterns
- Communicating financial and operational insights through data storytelling

## 🔮 Future Enhancements

- Add drill-through analysis for individual claim segments.
- Develop predictive fraud risk scoring with validated machine learning models.
- Extend reporting with additional historical data and automated refresh.

## 👨‍💻 Author

**Yash Ashok Jadhav**

Computer Engineering Graduate | Data Analytics | Business Intelligence

[GitHub](https://github.com/Yashjadhav50)

---
⭐ If you find this project useful, consider starring the repository.
