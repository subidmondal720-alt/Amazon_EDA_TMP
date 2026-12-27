# Exploratory Data Analysis (EDA): Amazon Sales Dataset (2020–2024)

[![Python Version](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Status-Complete-brightgreen.svg)]()
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](EDA_PROJECT_AMAZON_SALES.ipynb)

---

## 📌 Project Overview & Problem Statement
This project delivers a comprehensive **Exploratory Data Analysis (EDA)** of **100,000 Amazon e-commerce sales transactions** spanning **January 2020 to December 2024** (`$91.83M` cumulative revenue across `20` raw attributes and `9` engineered features).

Framed from the perspective of **E-Commerce Operations & Marketplace Strategy**, the analysis investigates revenue drivers, discount elasticity, fulfillment bottlenecks, seller performance variance, and 5-year seasonal patterns to convert raw transactional logs into actionable margin and operational recommendations.

---

## 📁 Repository Structure & Deliverables

```text
├── EDA_PROJECT_AMAZON_SALES.ipynb         # Master executed Jupyter Notebook (all 9 figures & hypothesis tests)
├── Amazon_Sales_EDA_Presentation.pptx     # 19-slide executive presentation deck
├── README.md                              # Project overview, methodology, key insights & setup
└── Amazon.csv                             # Complete 100,000-row Amazon sales dataset
```

---

## 📊 Dataset Audit & Engineered Features
* **Dataset Scale**: **100,000 rows × 20 columns** (`2020-01-01` to `2024-12-29`).
* **Data Quality**: **0 missing values**, **0 full-row duplicates**, **0 duplicate `OrderID`s**.
* **Catalog Scope**: 6 Categories, 10 Brands, 50 Products, 1,999 Sellers, 43,233 Customers, 5 Countries.
* **Engineered Features**:
  * `Gross_Order_Value` = `UnitPrice * Quantity`
  * `Discount_Amount` = `Gross_Order_Value * Discount`
  * `Net_Product` = `Gross_Order_Value - Discount_Amount`
  * `Shipping_Cost_Ratio` = `ShippingCost / TotalAmount`
  * `Price_Bracket`, `order_year`, `order_month`, `day_of_week`, `is_weekend`

---

## 🔬 Summary of Key Findings

### 1. Univariate Profiling
* **Revenue Skewness (`TotalAmount`)**: Cumulative revenue is **\$91,825,647.92**. Order value is right-skewed (`skew = +0.945`) with **Mean = \$918.26**, **Median = \$714.32**, **Q25 = \$340.89**, **Q75 = \$1,349.76**, and **Max = \$3,534.98**.
* **Catalog Pricing (`UnitPrice`)**: Uniformly distributed from **\$5.00 to \$599.99** (**Mean = \$302.91**, **Median = \$303.07**, `skew = -0.003`).
* **Discount Distribution**: **40.25%** of orders sell at full price (`0%`), while **59.75%** receive discounts between `5%` and `30%`.
* **Fulfillment & Geography**: **89.82%** of orders are successfully fulfilled (`Delivered` 74.63%, `Shipped` 15.19%), while `Pending` (4.10%), `Returned` (3.05%), and `Cancelled` (3.03%) account for 10.18%. **United States (70.06%)** and **India (15.05%)** drive 85.1% of volume.

### 2. Bivariate & Multivariate Insights
* **The Discount Paradox**: `Discount` exhibits **zero correlation with `Quantity` ordered** ($r = -0.0004$, Spearman $\rho = -0.0015, p = 0.633$), while negatively correlating with `TotalAmount` ($r = -0.1081$). Blanket discounting erodes revenue without lifting unit sales.
* **Primary Revenue Drivers**: `UnitPrice` ($r = +0.7158$) and `Quantity` ($r = +0.5949$) drive `TotalAmount`. `ShippingCost` is nearly flat (\$0–\$15, Mean \$7.41, $r = +0.0393$), causing `Shipping_Cost_Ratio` to drop sharply on larger orders ($r = -0.4537$).
* **Category & Brand Leadership**: **Electronics** leads cumulative revenue (**\$15.58M**), while **Clothing** posts the highest AOV (**\$927.88**) and lowest cancellation rate (**2.84%**). Top brands are **CoreTech (\$9.34M)**, **KiddoFun (\$9.32M)**, and **ReadMore (\$9.28M)**.
* **Seller Variance**: Across **1,999 sellers**, mean AOV ranges from **\$587.64 to \$1,231.02** and cancellation rates span **0.0% to 14.29%** (median `2.33%`).

### 3. Temporal & Seasonality Trends (2020–2024)
* **5-Year Stability**: Annual revenue holds steady at **\$18.17M–\$18.53M** (~20,000 orders/year).
* **Monthly & Weekly Peaks**: **August** records peak volume (`8,668` orders) and peak cancellation rate (`3.23%`), while **April** records peak AOV (**\$931.33**). **Tuesday (\$925.75)** and **Friday (\$924.52)** lead weekly AOV.

---

## 🧪 Statistical Hypothesis Testing ($\alpha = 0.05$)

| Hypothesis | Test Applied | Statistic | p-value | Decision |
| :--- | :--- | :--- | :--- | :--- |
| **H1: Revenue Skewness** | D'Agostino-Pearson | `stat = 10,972.5` | `p < 1e-300` | **Reject $H_0$** (Right-skewed) |
| **H2: Discount → Volume** | Spearman Rank | $\rho = -0.0015$ | `p = 0.6330` | **Fail to Reject** (No volume lift) |
| **H3: Payment → AOV** | One-Way ANOVA | `F = 0.9209` | `p = 0.4660` | **Fail to Reject** (Uniform AOV) |
| **H4: Category → AOV** | One-Way ANOVA | `F = 1.5383` | `p = 0.1741` | **Fail to Reject** (Balanced AOV) |
| **H5: Status vs. Payment** | Chi-Square Test | $\chi^2 = 14.99$ | `p = 0.7768` | **Fail to Reject** (Independent) |

---

## 🚀 Strategic Recommendations
1. **Replace Blanket Discounts with Cart Thresholds**: Gate 10%–15% promotions behind minimum basket sizes ($\ge \$1,200$) to recover margin without losing unit volume.
2. **Enforce Seller SLA Governance**: Audit sellers exceeding a 6% cancellation rate (up to 14.29%) and add lightweight verification for Cash on Delivery (`3.17%` cancel rate).
3. **Incentivize Multi-Unit Bundling**: Bundle Budget (`<$150`) items with higher-ticket anchors to dilute flat shipping costs.
4. **Pre-Stage August & March Capacity**: Scale fulfillment QA ahead of August (`3.23%` cancel peak) and March (`3.22%` cancel peak).

---

## 👥 Project Context
* **Team**: The Manhattan Project (Collaborative Group Project)
* **Environment**: Python 3 / Jupyter Notebook (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`)
