# Churn Analysis and Customer Intelligence: OTT Streaming Domain

> **Uncovering subscriber behavior, revenue risk, and retention strategies using Python & SQL.**

---

## 1. Project Title & Catchy Subtitle
### **Churn Analysis & Customer Intelligence: Maximizing Subscriber Lifetime Value in the OTT Streaming Domain**
In the hyper-competitive OTT streaming landscape (e.g., Netflix, Hotstar, Prime Video), subscriber acquisition costs **5x to 7x** more than retention[cite: 3]. This project builds an end-to-end data analytics pipeline to uncover hidden churn drivers, quantify financial leakage, and deliver an actionable retention playbook[cite: 3].

---

## 2. Executive Summary / Business Challenge
Subscriber churn directly threatens recurring revenue and long-term profitability[cite: 3]. This analysis evaluates multi-table subscriber databases to isolate behavioral and structural vulnerabilities[cite: 3]:
* **Overall Churn Rate:** **28.6%**[cite: 3]
* **Overall Retention Rate:** **71.4%**[cite: 3]
* **Core Problem Statement:** High-frequency churn among specific plan tiers and contract types creates recurring MRR leakage and customer lifetime value (CLTV) erosion[cite: 3].

---

## 3. Tech Stack & Architecture
The solution relies on an optimized, reproducible data stack[cite: 3]:
* **Programming Languages:** Python 3 (Pandas, NumPy, Matplotlib, Seaborn)[cite: 3]
* **Database Management:** SQLite3[cite: 3]
* **Architecture:** Multi-table relational schema integration spanning customer demographics (`db_customer`), subscription details (`db_subscription`), and support ticket logs (`db_support`)[cite: 3].

---

## 4. End-to-End Analytical Workflow (The Roadmap)
1. **Data Ingestion & SQL Database Connection:** Loaded raw Excel sheets into an SQLite database (`customer_churn.db`) and executed SQL queries via Pandas `read_sql`[cite: 3].
2. **Data Cleaning & Standardization:** Handled missing values (mapping missing countries via state relationships), standardized string attributes (such as gender formatting), and converted date columns into structured datetime data types[cite: 3].
3. **Feature Engineering:** Engineered `tenure_days` (active duration before cancellation or current date), binary `churn_flag`, composite `churn_risk` tiers (Low, Medium, High based on `churn_score`), and aggregated support escalations per customer[cite: 3].
4. **Exploratory Data Analysis (EDA) & Visualizations:** Conducted multidimensional grouping, pivot tables, and correlation analyses backed by Matplotlib and Seaborn charts[cite: 3].

---

## 5. Key Insights & Findings (With Numbers)
* **Monthly Churn Time-Series Anomaly:** A significant spike in cancellations occurred in **September 2024**, doubling baseline monthly churn levels[cite: 3].
* **Contract Type Disparity:** Monthly-contract churn sits at **55.6%** compared to just **8.3%** for annual contracts—representing a **6.7x risk multiplier**[cite: 3].
* **Plan Tier Vulnerability:** Basic tier plans suffer a **60% churn rate**, contrasting sharply with Premium plans at **14%** (a **4.3x risk difference**)[cite: 3].
* **Support Intelligence:** A strong positive correlation (**0.77**) was uncovered between support escalations and customer churn[cite: 3].
* **Revenue Impact:** Quantified **$73.94/month in MRR leakage** and **$2,047 in CLTV erosion** stemming directly from churned cohorts[cite: 3].

---

## 6. Actionable Business Recommendations / Playbook
* **Contract Migration Strategy:** Incentivize monthly subscribers to transition to annual contracts through targeted discounts and locked-in pricing to leverage the protective effect of long-term agreements[cite: 3].
* **24-Hour Support SLA Enforcement:** Implement an automated trigger for customers classified as High or Medium risk who log support escalations, enforcing a strict 24-hour resolution window to mitigate the 0.77 escalation-to-churn correlation[cite: 3].
* **Regional Audits:** Prioritize localized investigations into network quality and pricing perceptions in high-churn regions like **Karnataka** (100% cohort churn) and **Meghalaya** (66% cohort churn)[cite: 3].

---

## 7. How to Run the Code
To reproduce the analysis locally:
1. Clone the repository and ensure Python 3.x is installed with required dependencies (`pandas`, `numpy`, `matplotlib`, `seaborn`, `sqlite3`).
2. Place `customer_churn_data_raw.xlsx` in your working directory.
3. Run the setup script or Jupyter Notebook (`churn_analysis.ipynb`) to automatically build the SQLite database, execute cleaning routines, and generate visualizations.
