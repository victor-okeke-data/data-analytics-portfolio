# 2016–2018 Multi-Year Sales Intelligence Dashboard

![Executive Dashboard](Sales_Dashboard.png)

An automated, end-to-end Business Intelligence pipeline built in **Microsoft Excel** and **Power Query** analyzing **9,402 multi-currency sales transactions** across 2016–2018.

* **🎥 1-Minute Technical Walkthrough:** [Watch Video on Google Drive](https://drive.google.com/file/d/14rgDCzscBLwup-mA9dHOmUa9SQeTy1O3/view?usp=drivesdk)
* **🔗 LinkedIn Project Showcase:** [View Launch Post](https://lnkd.in/p/e5N3_ZFq)

---

## Executive Summary & Headline KPIs

*Note: Source transactions span five currencies (USD, EUR, GBP, AUD, NZD) without historical FX conversion rates; all monetary figures are reported in currency-neutral nominal units.*

| KPI Metric | 3-Year Total / Overall | Analytical Takeaway |
| :--- | :--- | :--- |
| **Total Revenue** | **180,413,700.60** | Flat annual trajectory (`60,137,900.20`/year across 2016–2018) |
| **Total Gross Profit** | **67,431,890.64** | Consistent annual gross profit of `22,477,296.88` (`0.00%` YoY) |
| **Gross Profit Margin** | **37.38%** | Healthy, stable unit economics across all three operating years |
| **Total Orders** | **9,402** | Exactly `3,134` processed orders per calendar year |
| **Average Order Value (AOV)** | **19,188.86** | Anchored by high-volume Wholesale orders |
| **Total Units Sold** | **79,290** | `26,430` units moved annually across 14 active SKUs |

---

## Technical Architecture & Engineering

### 1. Automated Power Query ETL Pipeline
![Power Query Applied Steps](ConsolidatedSales_PowerQuery.png)

Rather than relying on manual copy-pasting across annual spreadsheets, three raw tables (`Sales 2016`, `Sales 2017`, `Sales 2018`) were ingested and transformed via **Power Query**:
* **Text Standardization:** Applied `Text.Trim`, `Text.Clean`, `Text.Proper`, and `Text.Upper` to eliminate mixed casing and trailing spaces (e.g., `wHoLeSaLE ` → `Wholesale`) that fragment PivotTable groupings.
* **Schema Enforcement:** Locked strict data types (`Date`, `Text`, `Whole Number`, `Decimal Number`) at ingestion.
* **Dynamic Append & Calculated Fields:** Appended all 9,402 records into `Consolidated Sales Data` and automated `Total Cost`, `Gross Profit`, and chronological `Month Name` calculations.
* **Stress-Tested Automation:** Validated one-click `Data → Refresh All` propagation by injecting and removing test records inside structured Excel Table boundaries.

### 2. Pareto 80/20 & Product Performance Index
![Pareto Analysis and Product Performance Index](Analytics%20Pareto%20&%20Product%20Performance%20Index.png)

To evaluate SKU value beyond raw sales volume alone, I engineered a composite **Product Performance Index (0–100 scale)** inside the `Analytics` calculation layer:
* **Formula Logic:** Combines normalized **Revenue Share (60% weight)** and normalized **Gross Margin % (40% weight)**.
* **Top Ranked SKUs:** **Product 1** leads at **`99.9`** (`29.40M` revenue, `40.74%` gross margin), followed by **Product 7** at **`93.9`** (`28.54M` revenue).

### 3. Interactive Executive Dashboard
* Connected **6 dynamic PivotTables/Charts** and **5 real-time slicers** (`Year`, `Month Name`, `Channel`, `Product ID`, `Delivery Region ID`) for self-service executive filtering.
* Built grid-aligned, cell-linked KPI cards (eliminating floating shape drift across zoom levels) with locked number formatting that survives full data refreshes.

---

## Key Business Insights

1. **Stagnant YoY Trajectory:** Annual revenue (`60.14M`), gross profit (`22.48M`), and order volume (`3,134`) remained identical across 2016–2018 (`0.00%` YoY growth), signaling a mature steady state with no organic expansion.
2. **Wholesale Concentration:** **Wholesale** generates **`54.25%` (`97.88M`)** of total revenue, followed by **Distributor** (`31.04%` / `56.00M`) and **Export** (`14.71%` / `26.53M`).
3. **Pareto 80/20 Dominance:** Just **6 of 14 active SKUs** (`Products 1, 7, 2, 11, 5, 13`) generate **`78.22%` (`141.1M`)** of total company revenue.
4. **Top Account Dependency:** **Customer 12** (`6.42M`) generates **`45.2%` more revenue** than the second-largest account, **Customer 50** (`4.42M`). Regional volume is evenly spread across 86 territories, led by **Delivery Region 3** (`4.84M`).

---

## Strategic Recommendations

1. **Protect Core Pareto Inventory:** Enforce strict safety-stock buffers for the top 6 SKUs (`1, 7, 2, 11, 5, 13`) driving nearly four-fifths of revenue, while reviewing low-scoring long-tail SKUs for bundling or repricing.
2. **Launch Key-Account Retention for Customer 12:** Assign dedicated account management to mitigate single-buyer churn risk and replicate its ordering cadence across mid-tier Wholesale accounts (`Customers 50, 34, 18`).
3. **Stimulate Export Expansion:** Deploy part of the `37.38%` gross margin cushion toward targeted Export volume incentives (`14.71%` share) to break the `0.00%` YoY growth plateau.

---

## Repository Contents

* `2016_2018_Sales_Intelligence_VictorOkeke.xlsx` — Full automated Excel workbook (`Dashboard`, `Analytics`, `Consolidated Sales Data`, `Project Reflection`, and raw annual tables).
* `dashboard.png` — Executive Dashboard overview.
* `pareto_index.png` — Pareto 80/20 & Product Performance Index calculation layer.
* `power_query.png` — Power Query ETL transformation pipeline.

---

## Tools & Skills Demonstrated
`Microsoft Excel` • `Power Query (ETL)` • `PivotTables & Slicers` • `Pareto 80/20 Analysis` • `KPI Modeling` • `Executive Data Visualization`

---

### Connect With Me
* **LinkedIn:** [Victor Okeke](https://www.linkedin.com/in/victor-okeke-eng)
* **Notion Portfolio:** [Victor Okeke](https://app.notion.com/p/Victor-Okeke-3f765294b195801fa151fcff48660661?source=copy_link)
