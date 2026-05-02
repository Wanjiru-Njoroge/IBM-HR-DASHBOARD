# IBM HR Attrition Analysis
**People Analytics | Python | Power BI**

## Overview
Analysis of 1,470 employee records from IBM's HR dataset to identify the key drivers of employee attrition. The goal was to build a profile of the high-risk employee and surface actionable insights for HR decision-makers.

**Overall attrition rate: 16.12% (237 of 1,470 employees)**

---

## Key Findings

### 1. Overtime is the strongest predictor of attrition
Employees working overtime leave at **30.5%** compared to **10.4%** for those who don't nearly 3x the rate. Sustained overtime is not a sign of commitment; it is a retention risk.

### 2. Attrition is an entry-level crisis
Level 1 employees leave at **26%** attrition rate. By Level 4, that drops to **5%**. The organization is losing people before training investment pays off and before they can grow into senior roles.

### 3. The high-risk segment
Level 1 employees who also work overtime have a **52.56% attrition rate**  more than 1 in 2 will leave. This is the most actionable segment for HR intervention.

### 4. Sales department leads attrition by department
Sales attrition rate: **21%** vs R&D at **14%**. However, R&D's rate is drawn from 961 employees making it the most statistically reliable figure.

---

## Tools Used
- **Python (Pandas, Matplotlib)** — data cleaning, EDA, visualization
- **Power BI** — interactive dashboard

---

## Files in This Repository
| File | Description |
|------|-------------|
| `app.ipynb` | Full Python analysis notebook with markdown narrative |
| `IBM_HR_Dashboard.pbix` | Power BI dashboard file |
| `WA_Fn-UseC_-HR-Employee-Attrition.csv` | Source dataset (IBM HR, via Kaggle) |

---

## Dashboard Preview

**Page 1 — Overview:** KPI cards, attrition by department, job level, age group, and tenure
![Attrition Dashboard ](IMAGES\Pages1.png)

**Page 2 — Attrition Drivers:** Overtime impact, job level rates, income comparison, high-risk rate card
![Attrition Drivers ](IMAGES\page2.png)

---

## Data Source
IBM HR Analytics Employee Attrition & Performance dataset — publicly available on [Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

---

## About
Built as part of a People Analytics portfolio targeting HR Data Analyst roles in Kenya and East Africa.

