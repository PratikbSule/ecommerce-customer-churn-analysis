# E-Commerce Customer Churn & Retention Analysis

An end-to-end data analytics project analyzing **5,630 customer records** to identify churn drivers, quantify revenue/cashback risk, and deliver an actionable retention strategy using **Python (Pandas, NumPy, Matplotlib, Seaborn)** and **Power BI**.

---

## Project Overview

Customer churn directly erodes recurring revenue and increases acquisition costs. This project cleans raw e-commerce transaction data, performs exploratory data analysis (EDA) to uncover behavioral and segment-level churn patterns, and delivers an interactive two-page Power BI dashboard designed for both executives and retention teams.

### Key Business Metrics
| Metric | Value |
| :--- | :--- |
| **Total Customers** | 5,630 |
| **Overall Churn Rate** | 16.84% (948 Churned / 4,682 Retained) |
| **Early-Tenure Churn (0–3 Mo)** | 41.86% (vs. 0% after 2+ years) |
| **Cashback Lost (Churned)** | $152.0K |
| **High-Risk Active Customers** | 1,826 |
| **Cashback at Risk (Active)** | $846K |

---

## Repository Structure

```text
Ecommerce-Customer-Churn-Analysis/
├── Data/
│   ├── E Commerce Raw.xlsx
│   └── E_Commerce_Customer_Churn_Cleaned.csv
├── Images/
│   ├── 01_churn_distribution.png
│   ├── 02_tenure_by_churn.png
│   ├── 03_churn_by_complain.png
│   ├── 04_churn_by_order_category.png
│   ├── 05_churn_by_payment_mode.png
│   ├── 06_churn_by_marital_status.png
│   ├── 07_correlation_heatmap.png
│   ├── 08_powerbi_executive_overview.png
│   └── 09_powerbi_retention_action_list.png
├── Notebooks/
│   ├── 01_data_cleaning.ipynb
│   └── 02_eda_and_visualization.ipynb
├── PowerBI/
│   ├── Customer_Churn_Analysis.pbix
│   └── Ecommerce_Customer_Churn_Dashboard.pdf
└── README.md
```

---

## Dashboard Preview (Power BI)

### 1. Executive Overview
High-level KPIs (5,630 customers, 16.84% churn, $152.0K lost cashback) and churn breakdowns across tenure, category, complaints, and payment modes with interactive slicers.
![Executive Overview](Images/08_powerbi_executive_overview.png)

### 2. Active Customer Risk & Retention Action List
Prioritized table of active customers to contact alongside 1,826 high-risk users, $846K cashback at risk, and concrete retention actions.
![Retention Action List](Images/09_powerbi_retention_action_list.png)

---

## Exploratory Data Analysis (EDA) Visualizations

### Churn Distribution
Shows the overall class split between retained customers (0) and churned customers (1) at a 16.84% baseline churn rate.
![Churn Distribution](Images/01_churn_distribution.png)

### Churn by Tenure
Compares tenure distributions, showing churned users exit much earlier (median 1.0 month) than retained users (median 10.0 months).
![Tenure by Churn](Images/02_tenure_by_churn.png)

### Churn by Complaint Status
Highlights that customers who logged a complaint churn at 31.67%—nearly 3x the rate of those without complaints (10.93%).
![Churn by Complain](Images/03_churn_by_complain.png)

### Churn by Order Category
Ranks churn across product lines, with Mobile Phone (27.40%) and Fashion (15.50%) leading over Grocery (4.88%).
![Churn by Order Category](Images/04_churn_by_order_category.png)

### Churn by Payment Mode
Shows Cash on Delivery (24.90%) and E-wallet (22.80%) carry noticeably higher churn than Credit Card (14.21%).
![Churn by Payment Mode](Images/05_churn_by_payment_mode.png)

### Churn by Marital Status
Compares churn across marital segments, with Single customers (26.73%) more than double the rate of Married customers (11.52%).
![Churn by Marital Status](Images/06_churn_by_marital_status.png)

### Feature Correlation Heatmap
Maps linear relationships across numerical features, highlighting negative churn correlation with Tenure (-0.34) and positive correlation with Complain (0.25).
![Correlation Heatmap](Images/07_correlation_heatmap.png)

---

## Workflow & Methodology

### 1. Data Cleaning (`Notebooks/01_data_cleaning.ipynb`)
* Extracted the raw `E Comm` dataset (**5,630 rows, 20 columns**) from `E Commerce Raw.xlsx`.
* Verified `CustomerID` uniqueness with zero duplicate records.
* Standardized duplicate category labels:
  * `Phone` / `Mobile` → `Mobile Phone`
  * `CC` → `Credit Card`
  * `COD` → `Cash on Delivery`
* Imputed ~5% missing values across 7 numerical columns using leak-free global medians.
* Exported the cleaned dataset to `Data/E_Commerce_Customer_Churn_Cleaned.csv`.

### 2. Exploratory Data Analysis (`Notebooks/02_eda_and_visualization.ipynb`)
* Established the **16.84%** baseline churn rate (948 churned vs. 4,682 retained customers).
* Evaluated behavioral drivers (`Tenure`, `Complain`, `DaySinceLastOrder`, `CashbackAmount`) and segment hotspots (`PreferedOrderCat`, `PreferredPaymentMode`, `CityTier`, `MaritalStatus`).
* Exported 7 publication-ready visualizations to `Images/`.

### 3. Power BI Dashboard (`PowerBI/Customer_Churn_Analysis.pbix`)
Built custom DAX measures (`Churn Rate %`, `Cashback Lost`, `High Risk Active Customers`, `Cashback at Risk`) and calculated columns (`Tenure Stage`, `Risk Tier`) across two interactive pages:
* **Page 1 — Executive Overview:** Tracks core KPIs with interactive `Ordered Category` and `City Tier` slicers to highlight where and why churn is happening.
* **Page 2 — Retention Action List:** Filters strictly to active customers (`Churn = 0`) and segments them by risk tier alongside a concrete retention action plan.

---

## Core Analytical Findings

* **Critical Onboarding Window (`Tenure`):** Churned customers had a median tenure of **1.0 month** (vs. **10.0 months** for retained users). Churn peaks at **41.86%** in months **0–3** and drops to **0%** beyond 2 years.
* **Service Friction (`Complain`):** Customers who logged a complaint churned at **31.67%**—nearly **3x higher** than those without complaints (**10.93%**).
* **Category & Payment Hotspots:**
  * **Mobile Phone buyers:** 27.40% churn
  * **Single customers:** 26.73% churn
  * **Cash on Delivery:** 24.90% churn
  * **E-wallet:** 22.80% churn
  * **Tier 3 cities:** 21.37% churn

---

## Business Recommendations

1. **90-Day Onboarding Program:** Trigger automated check-ins and milestone cashback incentives during months 0–3 to reduce the **41.86%** early-tenure churn spike.
2. **24-Hour Complaint Escalation:** Route any logged complaint (**31.67%** churn risk) to priority support callbacks and service recovery credits.
3. **Prepaid & Card Conversion Offers:** Provide targeted card/UPI cashback discounts to **Mobile Phone** and **Cash on Delivery** shoppers to lower friction and order cancellations.

---

## Tech Stack
* **Languages & Libraries:** Python, Pandas, NumPy, Matplotlib, Seaborn
* **BI & Visualization:** Power BI Desktop, DAX
* **Tools:** Jupyter Notebook, VS Code, Git/GitHub
