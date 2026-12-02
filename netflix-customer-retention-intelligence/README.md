# 🎬 Netflix Customer Retention Intelligence

> An interactive Power BI dashboard that identifies **who is churning, why they leave, and which customers to save first** on a Netflix-style subscription dataset.

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4)
![Status](https://img.shields.io/badge/Status-Complete-success)

---

## 📸 Dashboard Preview

![Dashboard Preview](Images/Executive_Overrview.png)

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Problem](#-business-problem)
3. [Dataset](#-dataset)
4. [Dashboard Pages](#-dashboard-pages)
5. [Key Metrics (DAX Measures)](#-key-metrics-dax-measures)
6. [Key Insights](#-key-insights)
7. [Recommendations](#-recommendations)
8. [Tools & Skills](#-tools--skills)
9. [Repository Structure](#-repository-structure)
10. [How to Use](#-how-to-use)
11. [Author](#-author)

---

## 🔎 Project Overview

Subscription businesses live and die by retention. This project analyses a customer churn dataset to give decision-makers a clear view of:

- **How big the churn problem is**: churn rate, churned customers, and revenue at risk.
- **What drives churn**: inactivity, subscription tier, payment method, device, region, and favourite genre.
- **Where to act first**: a prioritised list of at-risk customers with a recommended retention action for each.

The report is built as a four-page, navigable Power BI experience with consistent slicers, KPI cards, and a custom tooltip page for drill-through context.

---

## 🎯 Business Problem

Netflix-style streaming services lose revenue every time a subscriber cancels. Acquiring a new customer costs far more than keeping an existing one, so the key questions are:

1. What percentage of customers are churning, and how much revenue is that putting at risk?
2. Which customer segments (plan, region, device, payment method, genre) churn the most?
3. How does viewing behaviour (watch hours, days since last login) relate to churn?
4. Which customers should the retention team contact first, and with what offer?

---

## 🗂 Dataset

**Source file:** `netflix_customer_churn.csv`

| Field | Description |
|---|---|
| `customer_id` | Unique customer identifier |
| `subscription_type` | Plan tier (e.g. Basic / Standard / Premium) |
| `monthly_fee` | Monthly subscription fee |
| `watch_hours` | Total hours watched |
| `last_login_days` | Days since the customer last logged in |
| `region` | Customer region |
| `device` | Primary viewing device |
| `payment_method` | Payment method used |
| `favorite_genre` | Customer's most-watched genre |
| `churned` | Whether the customer has left (churn flag) |

> 📝 *Column list reflects the fields used in the report. Adjust to match your final data model if you added or renamed columns.*

![Data Model](Images/Data_Model.png)

---

## 📊 Dashboard Pages

### 1️⃣ Executive Overview
A high-level health check of the customer base.

- **KPI cards:** Total Customers, Churned Customers, Churn Rate, Monthly Revenue, Revenue at Risk
- **Churn Rate by Subscription Type** (clustered column chart)
- **Monthly Revenue by Subscription Type** (bar chart)
- **Churn Rate by Region** (bar chart)
- **Scatter chart:** Watch Hours vs Last Login Days, sized by monthly fee and coloured by churn status
- **Subscription type slicer** and page navigation

![Executive Overview](Images/Executive_Overrview.png)

---

### 2️⃣ Churn Drivers
Pinpoints which customer attributes are most associated with leaving.

- Churn Rate by **Login Segment** (recency of activity)
- Churn Rate by **Favourite Genre**
- Churn Rate by **Payment Method**
- Churn Rate by **Device**
- Subscription type slicer for segment-level comparison

<!-- 📷 IMAGE PLACEHOLDER: Churn Drivers page screenshot -->
![Churn Drivers](Images/Churn_Drivers.png)

---

### 3️⃣ Retention Opportunities
An action-oriented page for the retention team.

- **Risk Segment donut chart** showing the customer mix by risk level
- **High Risk Revenue** card quantifying what is at stake
- **Customer-level table** with `customer_id`, subscription type, device, days since last login, **Risk Segment** and a recommended **Retention Action**
- Slicers for subscription type, device, payment method, favourite genre, and region
- **Retention Priority callout:** *Target customers inactive for 30+ days first*

![Retention Opportunities](Images/Retention_Opportunities.png)

---

### 4️⃣ Churn Tooltip (Custom Tooltip Page)
A compact 400×300 tooltip page that appears on hover and shows **Customer Segment Details**: Total Customers, Churned Customers, Churn Rate, Monthly Revenue, and Selected Payment Method.


![Churn Tooltip](Images/Tooltip.png)

---

## 🧮 Key Metrics (DAX Measures)

| Measure | Purpose |
|---|---|
| **Total Customers** | Count of unique customers in the current filter context |
| **Churned Customers** | Count of customers flagged as churned |
| **Churn Rate** | Churned Customers ÷ Total Customers |
| **Monthly Revenue** | Sum of monthly subscription fees |
| **Revenue at Risk** | Monthly revenue tied to churned / at-risk customers |
| **High Risk Revenue** | Monthly revenue from customers in the High Risk segment |
| **Login Segment** | Buckets customers by days since last login |
| **Risk Segment** | Categorises customers into risk tiers |
| **Retention Action** | Maps each risk segment to a recommended action |
| **Churn Chart Title / Selected Payment Method** | Dynamic titles and labels that respond to slicer selections |



## 💡 Key Insights


- Overall churn rate is **50.3%**, putting **$33K** of monthly revenue at risk.
- Customers who have not logged in for **30+ days** show a markedly higher churn rate than recently active users.
- The **Basic plan** tier has the highest churn rate, while **Premium plan** generates the most monthly revenue.
- Churn varies by **region**, **device**, and **payment method**, with **[segment]** the highest.
- Low watch hours combined with long login gaps is the clearest early warning pattern in the scatter analysis.


---

## ✅ Recommendations

1. **Re-engage early:** trigger win-back campaigns for customers inactive for 30+ days.
2. **Prioritise by value:** focus first on High Risk customers on higher-fee plans.
3. **Fix friction points:** investigate payment methods and devices with elevated churn.
4. **Personalise content:** surface recommendations in genres tied to higher retention.
5. **Track continuously:** monitor churn rate and revenue at risk monthly to measure campaign impact.

---

## 🛠 Tools & Skills

| Category | Details |
|---|---|
| **BI Tool** | Microsoft Power BI Desktop |
| **Language** | DAX (calculated columns & measures) |
| **Data Prep** | Power Query |
| **Techniques** | KPI design, segmentation, conditional logic, custom tooltips, page navigation, slicer-driven interactivity |
| **Visuals Used** | Cards, clustered column/bar charts, scatter chart, donut chart, table, slicers, page navigator |

---

## 📁 Repository Structure

```
netflix-customer-retention-intelligence/
│
├── Netflix_Customer_Retention_Intelligence.pbix   # Power BI report
├── netflix_customer_churn.csv                     # Source dataset
├── README.md
│
└── Images/
    ├── Data_Model.png
    ├── Executive_Overview.png
    ├── Churn_Drivers.png
    ├── Retention_Opportunities.png
    ├── Tooltip.png
```

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open `Netflix_Customer_Retention_Intelligence.pbix` in **Power BI Desktop**.
3. If prompted, point the data source to your local copy of `netflix_customer_churn.csv` via **Transform data → Data source settings**.
4. Use the **page navigator** and **slicers** to explore the report.

---

## 👤 Author

**Emmanuel**
Mechanical / Design Engineer | Data Analyst

- 🐙 GitHub: [manuelmuoghalu-prog](https://github.com/manuelmuoghalu-prog)
- 📧 Email: manuelmuoghalu@gmail.com

---

⭐ *If you found this project useful, consider giving it a star!*
