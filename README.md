# Churn Analysis and Customer Intelligence: OTT Streaming Domain

> **Uncovering subscriber behavior, revenue risk, and retention strategies using Python & SQL.**

---

## 1. Project Title & Catchy Subtitle
### **Churn Analysis & Customer Intelligence: Maximizing Subscriber Lifetime Value in the OTT Streaming Domain**
In the hyper-competitive OTT streaming landscape (e.g., Netflix, Hotstar, Prime Video), subscriber acquisition costs **5x to 7x** more than retention. This project builds an end-to-end data analytics pipeline to uncover hidden churn drivers, quantify financial leakage, and deliver an actionable retention playbook.

---

## 2. Executive Summary / Business Challenge
Subscriber churn directly threatens recurring revenue and long-term profitability. This analysis evaluates multi-table subscriber databases to isolate behavioral and structural vulnerabilities:
* **Overall Churn Rate:** **28.6%**
* **Overall Retention Rate:** **71.4%**
* **Core Problem Statement:** High-frequency churn among specific plan tiers and contract types creates recurring MRR leakage and customer lifetime value (CLTV) erosion.

---

## 3. Tech Stack & Architecture
The solution relies on an optimized, reproducible data stack:
* **Programming Languages:** Python 3 (Pandas, NumPy, Matplotlib, Seaborn)
* **Database Management:** SQLite3
* **Architecture:** Multi-table relational schema integration spanning customer demographics (`db_customer`), subscription details (`db_subscription`), and support ticket logs (`db_support`)[cite: 3].

---

## 4. End-to-End Analytical Workflow (The Roadmap)
1. **Data Ingestion & SQL Database Connection:** Loaded raw Excel sheets into an SQLite database (`customer_churn.db`) and executed SQL queries via Pandas `read_sql`[cite: 3].
2. **Data Cleaning & Standardization:** Handled missing values (mapping missing countries via state relationships), standardized string attributes (such as gender formatting), and converted date columns into structured datetime data types[cite: 3].
3. **Feature Engineering:** Engineered `tenure_days` (active duration before cancellation or current date), binary `churn_flag`, composite `churn_risk` tiers (Low, Medium, High based on `churn_score`), and aggregated support escalations per customer[cite: 3].
4. **Exploratory Data Analysis (EDA) & Visualizations:** Conducted multidimensional grouping, pivot tables, and correlation analyses backed by Matplotlib and Seaborn charts[cite: 3].

---

## 5. Key Insights & Findings (Slide-by-Slide Breakdown with Code & Graphs)

### **Slide 1: Industry Context & Core KPIs**
* **Context:** OTT streaming markets face immense competition where customer acquisition greatly outweighs retention costs[cite: 3].
* **Key Metric:** **28.6%** overall churn rate vs **71.4%** retention rate[cite: 3].

### **Slide 2: End-to-End Analytics Roadmap**
* Pipeline structured cleanly from **Data Ingestion** (`customer_churn`, `db_subscription`, `db_support` tables) to **Feature Engineering** (`tenure_days`, `churn_flag`, `churn_score`), **Exploratory Data Analysis**, and final **Insight Delivery**[cite: 3].

### **Slide 3: Monthly Churn Time-Series Trend**
* **Python Script / Code Snippet (from Script):**
```python
# 4.1 Monthly Churn Trend (Time Series KPI)
df_visual['cancellation_month'] = df_visual['cancellation_date'].dt.to_period('M')

churn_trend = df_visual[df_visual['churn_flag'] == 1].groupby('cancellation_month').size()

plt.figure(figsize=(8,3))
plt.plot(churn_trend.index.astype(str), churn_trend.values, color='green', marker='o', linestyle='dashed', linewidth=2, markersize=12)

plt.title('Monthly Churn Trend')
plt.xlabel('Month')
plt.ylabel('Churned Customers')
plt.show()



Monthly Churn Trend
        ▲
    2.0 │           ● (2024-09)
        │          / \
    1.0 │    ●----●   ●----● (2024-11)
        └──────────────────────►
         2024-02  05  09  10  11
                   Month
