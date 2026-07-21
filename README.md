# Churn Analysis and Customer Intelligence

Uncovering subscriber behavior, revenue risk, and retention strategies using Python, SQLite, and data visualization.

---

## 📌 Overview
The OTT and subscription entertainment market faces intensifying competition, where customer acquisition costs significantly outpace retention expenses[cite: 2]. This project implements an end-to-end data analytics pipeline to analyze customer churn dynamics, identify high-risk subscriber segments, quantify revenue leakage, and formulate actionable retention strategies.

## 📊 Dataset & Architecture
The project utilizes a relational database architecture consisting of three core tables:
* **`db_customer`**: Customer demographic data (ID, name, country, state, gender, date of birth)].
* **`db_subscription`**: Subscription lifecycle data (plan type, contract type, start/renewal/cancellation dates, monthly charges, CLTV, churn score).
* **`db_support`**: Customer support metrics (complaint dates, escalation flags, CSAT scores).

## 🛠️ Tools & Tech Stack
* **Python**: `Pandas` and `NumPy` for data cleaning, wrangling, and feature engineering; `Matplotlib` and `Seaborn` for Exploratory Data Analysis (EDA).
* **SQL / SQLite**: Multi-table relational queries, data ingestion, and database creation.
* **Reporting & Presentation**: Professional presentation design built via **Gamma** to communicate business insights to stakeholders.

---

## 🔍 Key Steps & Methodology

1. **Data Ingestion & Database Setup**: Loaded raw Excel sheets into an SQLite database (`customer_churn.db`) and queried tables dynamically using Python.
2. **Data Cleaning & Preprocessing**: 
   * Standardized text columns and gender representations.
   * Handled missing values by leveraging relational state-country mappings.
   * Corrected data types for datetime fields (`dob`, `subscription_start_date`, `cancellation_date`).
3. **Feature Engineering**: 
   * Created a binary `churn_flag` based on cancellation records.
   * Derived customer tenure (active days) and categorized `churn_risk` profiles (High, Medium, Low) using churn scores.
4. **Exploratory Data Analysis (EDA)**: 
   * Calculated core business KPIs (Overall Churn Rate, Retention Rate, ARPU, Revenue at Risk, and Escalation Rate).
   * Ran correlation matrices to determine the impact of support escalations and contract types on customer churn.

---

## 📈 Dashboard & Key Insights

* **Overall Churn Rate**: Detected an overall churn rate of **28.6%** against a retention rate of **71.4%**.
* **Contract Disparity**: Monthly contracts exhibit a **55.6%** churn rate compared to just **8.3%** for annual plans (a **6.7x risk multiplier**), proving contract type is a primary controllable churn lever.
* **Plan Vulnerability**: Basic-plan subscribers suffer a **60%** churn rate, making them **4.3x more likely** to cancel than premium tier users.
* **Support Impact**: Unresolved support escalations show a strong positive correlation (**0.77**) with customer churn.

---

## 💡 Results & Business Recommendations

The analysis was synthesized into a strategic retention playbook:
1. **Contract Migration**: Incentivize monthly-to-annual plan conversions through targeted discounts and locked pricing.
2. **Support SLA Enforcement**: Trigger a strict 24-hour resolution SLA for high-risk customers with open support escalations.
3. **Regional Audits**: Investigate localized service/pricing issues in high-churn geographic hotspots (e.g., Karnataka and Meghalaya).
4. **Plan Upgrade Campaigns**: Target Basic-plan subscribers with personalized feature-upgrade offers to improve both retention and ARPU.

---
## 🚀 How to Run the Project

1. **Clone the repository**:
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
   cd your-repo-name
