# 📊 Customer Behavior Analysis

A full-funnel, data-driven analysis of customer purchasing behavior — built to uncover revenue drivers, customer segments, and hidden growth opportunities from raw transactional data.

>  Analyzed 3,900 customers and $233K in revenue to find that female customers have a **0% subscription rate** — the single biggest untapped revenue opportunity in the dataset.


---

## ⭐ Project Overview

### 🔹 Situation
Retailers and D2C brands generate large volumes of customer transaction data, but raw data alone rarely answers the questions leadership actually needs: *Who are our most valuable customers? Where is revenue concentrated? What's holding growth back?* This project started with a raw customer transactions dataset (3,900 customers, $233,081 in aggregate purchase value) with no existing structure for segmentation, KPI tracking, or trend analysis.

### 🔹 Task
The objective was to turn that raw data into a decision-ready Business Intelligence report by:
- Defining and calculating core KPIs (revenue, repeat purchase rate, subscription rate, discount adoption)
- Segmenting customers by behavior (New / Returning / Loyal), gender, and age group
- Identifying which product categories, seasons, and shipping types actually drive revenue
- Surfacing any critical gaps or risks hiding in the data
- Packaging findings into a dashboard and report that non-technical stakeholders could act on

### 🔹 Action
1.  **Python** — Data Cleaning & EDA — Used Python (Pandas) to clean the raw CSV dataset — handling missing values, duplicates, and data type issues — then ran exploratory data analysis to understand distributions, outliers, and initial trends before moving into SQL.
2. **SQL Analysis** — Wrote SQL queries to aggregate revenue, calculate repeat-purchase and subscription rates, and break down performance by gender, age group, category, season, and shipping type.
3. **Power BI Dashboard** — Built an interactive dashboard to visualize KPIs, customer segments, and category/seasonal trends in one place for ongoing monitoring.
4. **Insight Synthesis** — Cross-referenced segments (e.g., gender × subscription, category × season) to find patterns a single-table view would miss.
5. **Reporting** — Compiled findings into a Business Intelligence report (PPTX) with clear visuals, key insights per slide, and prioritized strategic recommendations.

### 🔹 Result
- **Identified a critical, previously invisible gap:** 0% of female customers (1,248 of them) are subscribed, vs. mixed subscription rates among male customers — flagged as the single biggest untapped revenue opportunity.
- **Quantified the loyalty base:** 79.9% of customers are "Loyal" (10+ purchases), with an 89.13% repeat buyer rate — strong retention, but a signal of a thin acquisition funnel (only 2.1% "New" customers).
- **Pinpointed the revenue engine:** Clothing alone drives 45% of revenue ($104,254); Males drive 68% of revenue by volume despite ratings staying flat (3.72–3.79) across categories, showing volume/visibility — not quality — is the real differentiator.
- **Delivered 7 prioritized, actionable recommendations** (e.g., closing the female subscription gap, expanding Young Adult targeting, defaulting to Free Shipping) ranked by potential business impact.

---

## 📈 Key Metrics at a Glance

| Metric | Value |
|---|---|
| Total Customers | 3,900 |
| Total Revenue | $233,081 |
| Avg. Purchase Amount | $59.76 |
| Avg. Review Rating | 3.75 / 5 |
| Repeat Buyer Rate | 89.13% |
| Discount Adoption | 43% of orders |
| Subscriber Revenue Share | 26.88% |
| **Critical Finding** | **0% female subscription rate** |


---

## 🖥️ Dashboard Preview

<img width="1682" height="920" alt="Image" src="https://github.com/user-attachments/assets/12316b13-d201-4f44-abff-81ed8745eeb3" />
---
