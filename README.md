# Power-BI-Project
# 📊 South African Retail Sales & Data Governance Dashboard (Power BI)

Page 1: Executive<img width="1600" height="900" alt="Page 1_Executive" src="https://github.com/user-attachments/assets/28a42247-1279-4d0b-a98e-170e2d8b2263" />

Page 2: Audit<img width="1600" height="900" alt="Page 2_Audit" src="https://github.com/user-attachments/assets/946bb68e-28e5-4976-a93a-017eb43dfb5b" />

Star Schema<img width="1600" height="900" alt="Star Schema" src="https://github.com/user-attachments/assets/11d9d64b-e127-4a8b-a7ee-9b510babf045" />


## 📌 Project Overview
An end-to-end Business Intelligence solution designed to track retail sales performance, profit margins, and regional store operations across South Africa (Western Cape, Gauteng, KwaZulu-Natal, and Eastern Cape). 

Beyond standard executive KPI reporting, this project incorporates a dedicated **Data Quality & Exception Audit** pipeline and **Row-Level Security (RLS)** to demonstrate real-world BI governance, discrepancy investigation, and stakeholder reporting accuracy.

---

## 🎯 Business Objectives
1. **Executive Performance Tracking:** Monitor Net Revenue (ZAR), Gross Profit Margin %, Order Volume, and Average Order Value (AOV) across stores, channels (`In-Store` vs. `Online`), and customer segments.
2. **Time Intelligence & Trend Analysis:** Evaluate Month-over-Month (MoM) and Year-over-Year (YoY) revenue growth alongside margin fluctuations to identify the impact of promotional discounting.
3. **Data Discrepancy & Exception Auditing:** Automatically clean raw transactional data in Power Query while flagging returns, missing catalog prices, and below-cost margin anomalies for operational sign-off.
4. **Data Security & Governance:** Enforce regional access controls using Dynamic Row-Level Security (RLS) so provincial managers only view stores within their jurisdiction.

---

## 🏗️ Data Architecture & Star Schema
The semantic model follows dimensional modeling best practices using a **Star Schema** (`1:*` single-direction relationships) to ensure fast query performance and accurate DAX evaluation:

* **`Fact_Sales`:** Core transactional grain containing order quantities, unit prices, discounts, sales channels, and payment methods (550+ records).
* **`Dim_Store`:** Store locations across South African provinces (including Somerset West, Cape Town, Johannesburg, and Durban) and regional `Manager_Email` mappings for RLS.
* **`Dim_Product`:** Product catalog containing categories, sub-categories, brands, `Unit_Cost`, and `List_Price`.
* **`Dim_Customer`:** Customer segments (`Retail`, `Online`, `Corporate`, `SME`), loyalty tiers, and acquisition dates.
* **`Dim_Date`:** Dedicated DAX calendar table supporting YoY and MoM time intelligence calculations.

*(Tip: Upload a screenshot of your Model View here using `![Star Schema](screenshots/star_schema.png)`)*

---

## 🧹 ETL & Data Cleaning Pipeline (Power Query)
Raw transactional data contained intentional real-world anomalies that were resolved and documented during ingestion:
* **Deduplication:** Identified and removed duplicate `Transaction_ID` entries to prevent revenue inflation.
* **Standardization:** Applied `Trim` and `Capitalize Each Word` transformations on `Sales_Channel` to merge inconsistent text strings (e.g., `"  in-store "` → `"In-Store"`).
* **Missing Value Imputation:** Performed a Left Outer Merge between `Fact_Sales` and `Dim_Product` to impute missing `Unit_Price` records using catalog `List_Price` values.
* **Return Classification:** Created a conditional `Record_Type` flag (`Sale` vs. `Return`) for negative quantities to separate gross sales from return deductions.

---

## 📐 Key DAX Measures
Key business logic engineered in a dedicated `_Measures` table:

```dax
Net Revenue = 
SUMX (
    Fact_Sales,
    ( Fact_Sales[Quantity] * Fact_Sales[Unit_Price] ) - Fact_Sales[Discount_Amount]
)

Gross Margin % = 
DIVIDE ( [Net Revenue] - [Total Cost], [Net Revenue], 0 )

YoY Revenue Growth % = 
DIVIDE ( [Net Revenue] - [Revenue PY], [Revenue PY], 0 )

Negative Margin Orders = 
CALCULATE (
    COUNTROWS ( Fact_Sales ),
    FILTER (
        Fact_Sales,
        ( ( Fact_Sales[Quantity] * Fact_Sales[Unit_Price] ) - Fact_Sales[Discount_Amount] ) 
        < ( Fact_Sales[Quantity] * RELATED ( Dim_Product[Unit_Cost] ) )
        && Fact_Sales[Quantity] > 0
    )
)
```

---

## 🖥️ Report Pages & Visual Walkthrough

### 1. Executive Sales & Performance Overview
* **KPI Cards:** High-level summary of Net Revenue, Gross Margin %, Total Orders, and AOV with YoY variance indicators.
* **Monthly Revenue & Margin Combo Chart:** Tracks monthly revenue bars against a Gross Margin % trend line.
* **Regional Drill-Down:** Interactive hierarchy allowing stakeholders to drill from `Province` → `City` → `Store_Name`.
* **Product Performance Matrix:** Conditional data bars and color scales highlighting top revenue generators and low-margin items.

*(Tip: Upload a screenshot of Page 1 here using `![Executive Overview](screenshots/page1_executive.png)`)*

### 2. Data Quality & Exception Audit Log
* **Exception KPIs:** Tracks valid orders vs. flagged return transactions and below-cost discount anomalies.
* **Discount vs. Margin Scatter Plot:** Plots `Discount_Amount` against `Gross Margin %` to isolate transactions where heavy discounting eroded profitability.
* **Exportable Audit Log:** Detailed transaction-level table filtered to exceptions for finance and store operations review.

*(Tip: Upload a screenshot of Page 2 here using `![Data Quality Audit](screenshots/page2_audit.png)`)*

---

## 🔒 Row-Level Security (RLS) Implementation
Configured a `Regional_Manager` security role on `Dim_Store` using:
```dax
[Manager_Email] = USERPRINCIPALNAME()
```
Tested via Power BI Desktop's **View as Role** feature (`wc.manager@company.co.za`) to verify that Western Cape managers only view Somerset West and Cape Town store metrics.

---

## 🚀 How to Run This Project
1. Clone this repository or download the `.pbix` file and `/data` CSV files.
2. Open the `.pbix` file in **Power BI Desktop**.
3. If refreshing data locally, update the CSV file path parameter under **Transform Data** > **Data source settings**.
4. Test RLS permissions via **Modeling** > **View as**.

---

## 👤 Author
**Siphesihle Ntwanambi**  
*Certified Microsoft Power BI Data Analyst & Power Platform Fundamentals (PL-900)*  
* 📍 Cape Town / Somerset West, South Africa  
* 🔗 [LinkedIn Profile](https://www.linkedin.com/in/siphesihle-ntwanambi-281196188/)  
* 💻 [GitHub Portfolio](https://github.com/siphesihle252)
