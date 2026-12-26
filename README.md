# End-to-End SaaS Business Analytics

## 📌 Overview
A complete **B2B SaaS Business Analytics** solution that consolidates fragmented operational data into an interactive reporting system. Built using **Excel, Python (Pandas), MySQL, and Power BI (DAX)**, this project covers raw data inspection, automated cleaning and validation, relational database modeling, advanced SQL querying, and executive dashboarding.

---

## 🎯 Business Problem
SaaS operations generate interconnected data across customer onboarding, subscription plans, billing, product engagement, and support tickets. When stored in isolated flat files, tracking churn, revenue growth, and product adoption becomes slow and error-prone. This project unifies six core datasets into a validated relational database and delivers a three-page Power BI dashboard for faster, data-backed decisions.

---

## 🛠️ Tech Stack
* **Data Inspection:** Microsoft Excel
* **Data Cleaning & Validation:** Python, Pandas
* **Database & Analytics:** MySQL (Relational Modeling, CTEs, Window Functions, Subqueries, Joins, `CASE WHEN`)
* **BI & Visualization:** Power BI, DAX, Star-Schema Data Modeling

---

## 📂 Dataset
Six interconnected operational tables representing the end-to-end SaaS lifecycle:
* **Customers** – Account demographics, industry, country, and company size
* **Plans** – Subscription tier definitions and pricing
* **Subscriptions** – Active, churned, and renewed subscription records
* **Payments** – Revenue transactions and billing statuses
* **Product Usage** – Feature adoption, login frequency, and session durations
* **Support Tickets** – Issue categories, priorities, statuses, and resolution times

---

## 🔄 Project Workflow

### Phase 1 — Initial Data Inspection (Excel)
* Reviewed raw schemas, column definitions, and cross-table relationships across all six datasets.
* Identified missing values, duplicate entries, inconsistent formats, and data type anomalies to plan the cleaning pipeline.

### Phase 2 — Data Cleaning & Validation (Python)
Built an automated preprocessing notebook (`SaaS_Data_Cleaning.ipynb`) using **Pandas** to:
* Remove duplicate records and handle missing values consistently.
* Standardize categorical values, date formats, and column data types.
* Fix negative payment anomalies and validate referential keys (`Customer ID`, `Subscription ID`, `Plan ID`).
* Export clean, analysis-ready CSVs for database ingestion.

### Phase 3 — Relational Modeling & Advanced SQL (MySQL)
Loaded the cleaned datasets into **MySQL** and enforced referential integrity using **Primary Keys** and **Foreign Keys** across all six tables.

**SQL Techniques Applied:**
* Multi-table `JOIN`s, Conditional Aggregations (`CASE WHEN`), Subqueries
* Common Table Expressions (**CTEs**) for modular business logic
* **Window Functions** (`LAG()`, running totals, and ranking functions)

**Key Business Questions Answered:**
* Revenue breakdown by Country, Plan, and Industry
* Top 10 Customers by Lifetime Revenue and Customer Lifetime Revenue Ranking
* Customers generating above-average revenue and customers with multiple subscriptions
* Monthly revenue trends by plan, **running total revenue**, and **Month-over-Month (MoM) growth using `LAG()`**
* Feature usage by subscription plan, support tickets by industry, and plans with the highest churn

### Phase 4 — Interactive Dashboard & DAX (Power BI)
Designed a three-page interactive dashboard connected to the analytical layer, powered by custom **DAX measures**:

1. **Executive Summary**
   * **KPIs:** Total Customers, Total Revenue, Active Subscriptions, Total Support Tickets, Churn Rate, Average Session Minutes
   * **Visuals:** Monthly Revenue Trend, Revenue by Country / Plan / Industry, Subscription Status Distribution & Comparison
2. **Customer & Subscription Analysis**
   * **KPIs:** Total Customers, Active Customers, Churned Customers, Retention Rate, Average Subscription Duration
   * **Visuals:** Customers by Country / Industry / Company Size, Monthly Signups, Churn Rate by Country & Plan
3. **Product Usage & Support Analysis**
   * **KPIs:** Total Customers, Total Support Tickets, Average Login Count, Average Session Minutes, Average Resolution Time
   * **Visuals:** Monthly Usage Trend, Most Used Features, Ticket Status / Category / Priority Distribution, Support Tickets by Plan

---

## 📊 Key Business Insights
* **Top Revenue Drivers:** The **Enterprise** plan, the **USA** market, and the **Healthcare** industry generated the highest revenue, with total revenue peaking in **December**.
* **Churn Hotspots:** The **Basic** plan recorded the highest churn rate across subscription tiers.
* **Support Demand:** **Pro** plan customers logged the highest number of tickets, with **API-related issues** being the primary driver.
* **Product Engagement:** Usage remained steady across most of the year before dipping in December.

---

## 📸 Dashboard Preview
![Executive Summary](<img width="4100" height="2350" alt="Executive_Summary" src="https://github.com/user-attachments/assets/18987024-e370-4c49-bf5f-db7c22964e25" />)
![Customer & Subscription Analysis](<img width="4100" height="2350" alt="Customer_Subscription_Analysis" src="https://github.com/user-attachments/assets/04636895-ec84-40e1-a9d1-5954afcd1ad4" />)
![Product Usage & Support Analysis](<img width="4100" height="2350" alt="Product_Usage_Support_Analysis" src="https://github.com/user-attachments/assets/150337ef-74ee-4e55-9bfe-4712ae7f0579" />)

---

## 📁 Project Structure
```text
SaaS-Business-Analytics/
├── Dataset/
│   ├── Raw Dataset/
│   └── Cleaned Dataset/
├── Python/
│   └── SaaS_Data_Cleaning.ipynb
├── SQL/
│   └── SaaS_SQL_Analysis.sql
├── Power BI/
│   ├── SaaS_Business_Analytics.pbix
│   └── SaaS_Business_Analytics.pdf
├── Dashboard Images/
│   ├── Executive_Summary.png
│   ├── Customer_Subscription_Analysis.png
│   └── Product_Usage_Support_Analysis.png
├── requirements.txt
└── README.md
