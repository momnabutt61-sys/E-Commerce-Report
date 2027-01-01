# E-Commerce-Report
# 💄 Skincare & Beauty E-Store: Sales & Profitability Analysis (Power BI)

> **Sales grew 91% in four years. In 2023, profit fell 12%.**
> A 3-page Power BI report that tracks a global beauty e-store against its four business targets, shows where profit is made and lost, and recommends what to change.

Executive Overview <img width="670" height="374" alt="1  Executive Overview" src="https://github.com/user-attachments/assets/15641a3f-bf51-4fdd-a532-40356b6d01d4" />
---
## 📌 Table of contents
1. [The business problem](#-the-business-problem)
2. [Key insights](#-key-insights)
3. [Recommendations](#-recommendations)
4. [Report pages](#-report-pages)
5. [How I built it](#%EF%B8%8F-how-i-built-it)
6. [Data model](#-data-model)
7. [DAX highlights](#-dax-highlights)
8. [Design decisions (UI/UX)](#-design-decisions-uiux)
9. [About me](#-about-me)
---

## 🎯 The business problem
A global skincare & beauty e-store sells in **164 countries** across **5 markets**: **51,290 order lines**, **17,415 customers**, **2020–2023**.
Management set four targets but had no single place to check them, and no explanation of why profit fell while sales kept rising.

| Business target | Result (2020–2023) | Status |
|---|---|---|
| Average annual **profit margin ≥ 15%** in every product group | 16.8% overall, but only **3 of 5 categories** meet it, and **2023 fell to 12.8%** | ⚠️ At risk |
| **20% annual sales growth** | **24.1%** average (22% · 26% · 24%) | ✅ Met |
| **30% annual growth** for the Corporate segment | **23.8%** average, missed every year | ❌ Missed |
| **≥ $400K annual sales** in every market | Only **Asia Pacific** on average; **Africa ($122K/yr)** has never reached it | ❌ Missed |

**Who uses this report**
| Page | Audience | Decision it supports |
|---|---|---|
| Executive Overview | CEO, Head of E-commerce, CFO | Are we on track? Where should we look first? |
| Products & Markets | Category and market managers | Which categories and products to grow, re-price or drop, in each market |
| Discounts & Customers | Pricing, marketing and key-account teams | Which discounts destroy profit? Who are our top customers per country and year? |

---

## 🔍 Key insights
1. **Growth without profit.** 2023 sales grew **+23.8%**, but profit fell **−12.2%** and margin dropped from 18.0% to **12.8%**, the first year below target.
2. **Not only a discount problem.** The weighted average discount stayed flat at **14.2–14.8%** every year, yet even **full-price orders** lost about 5 margin points in 2023, and margin fell in **all 9 profitable subcategories**. This points to rising costs or price cuts.
3. **Discounts above 30% are pure loss.** They are **21% of sales** and lost **$295,689**, equal to **28% of total profit**. Discounts of 11–20% already fall below target (11.9% margin).
4. **Two categories earn almost nothing.** Hair care (**0.4%**) and Home & Accessories (**−4.6%**) are **35% of sales**. Fragrances lose **22¢ on every $1** sold.
5. **Blanket discounting by country.** **Turkey** (60% off every order, −$47.8K) and **Nigeria** (70%, −$40.4K) are the biggest loss-makers.
6. **Corporate is the profit engine** (**57%** of profit), but it grows 23.8% a year, short of its 30% target. The top 10 customers in 2023 are all Corporate.
7. **Europe has the best margin (22.3%)**. Asia Pacific sells the most, but its margin fell to **7.2%** in 2023.

## ✅ Recommendations
| # | Action | Expected impact |
|---|---|---|
| 1 | **Stop discounts above 30%**; require approval above 10% | Modelled margin **16.3% → 26.3%** |
| 2 | Review **2023 unit costs and pricing** with suppliers | Recover the margin lost even at full price |
| 3 | **Re-price or rationalise** Hair care, Home & Accessories and Fragrances | Bring 35% of sales above break-even |
| 4 | **Remove blanket discounts in Turkey and Nigeria** | Stop about $88K of losses |
| 5 | **Key-account programme** for top Corporate customers (service, not deeper discounts) | Close the gap to the 30% growth target |
| 6 | **Africa:** invest (local assortment, marketing) or reset its target | $400K is 3× its current run-rate |

---

## 📊 Report pages
### 1 · Executive Overview: *"Are we hitting the 4 targets?"*
[Executive Overview]  <img width="670" height="374" alt="1  Executive Overview" src="https://github.com/user-attachments/assets/7b9d0250-ac51-4e32-a35a-b9b705bcf18a" />

- 6 KPI cards with a **value, a status sentence (▲/▼ vs target) and a context line**, all dynamic DAX
- Sales by year, and profit margin by year with a 15% target line (two charts, no dual axis)
- Average annual sales by market vs the $400K target (green/red by status)
- Profit margin **map** by country (Shape Map with a custom world TopoJSON)
- Profit by customer segment, plus a written **"What this page tells us"** panel

### 2 · Products & Markets: *"What sells, what earns, where?"*
[Products & Markets]  <img width="670" height="375" alt="2  Products   Markets" src="https://github.com/user-attachments/assets/023a627e-4525-49a4-b9d0-a4654e492c07" />

- **Metric selector** (Sales / Profit / Margin % / Quantity) drives every chart on the page
- **Small multiples**: trend by market on one shared scale, with a dynamic target line
- Category › Subcategory **matrix** with margin coloured vs the 15% target
- **Top N best sellers** (Ranked by the selected metric)
- Subcategory profit margin vs target

### 3 · Discounts & Customers: *"What should we change?"*
[Discounts & Customers]  <img width="670" height="375" alt="3  Discounts   Customers" src="https://github.com/user-attachments/assets/58575677-1e79-4cfa-b029-59945cab879f" />

- 4 discount KPIs, including a **what-if**: margin without discounts above 30%
- Profit margin by **discount band** (6 bands, from No Discount to Above 50%)
- **Scatter**: average discount vs margin per country (shows the blanket-discount countries)
- **Top 10 customers** per country per year (dynamic RANKX)
- **Top 3 profit countries** per category
- **"What we should do"** recommendations panel
---

## 🛠️ How I built it

### 1. Power Query: data cleaning
- **Staging query** (`TBL_E-Commerce`, not loaded) referenced by every table
- Cleaning applied **inside each fact and dimension table**, with the **same text rules on both sides** so that merges match exactly:

| Issue found | Evidence | Fix |
|---|---|---|
| Exact duplicate order lines | 2 rows identical in every column except Row ID | Remove Duplicates on all columns **except Row ID** → 51,288 rows |
| Floating-point discounts | `0.15` and `0.15000000000000002` counted as different values (29 distinct) | Round to **3** decimals → 27 values (0.002 / 0.202 are real LATAM discounts, so not 2 decimals) |
| Inconsistent casing | "Nail care products" vs "shampoos and conditioners" | Capitalize Each Word |
| Hidden spaces / characters | Risk to relationships and slicers | Trim + Clean on all text columns |
| Product name not unique | 3,492 product names appear in more than one subcategory | Surrogate key **Product_ID** on Category + Subcategory + Product |
| Countries in several regions | United States → 4 regions, Sudan → 2 | **Geography_ID** on Market + Region + Country + State + City |
| Order ID year ≠ Order Date | "US-**2015**-…" dated **2023** | Time analysis uses Order Date only |
| Money stored as decimals | Rounding noise in totals | Sales and Profit set to Fixed Decimal |

- **Surrogate keys** added to the fact with **Merge Queries** (left outer join, verified 51,288 of 51,288 rows matched), then text columns removed from the fact
- **Dim_Date**: a dynamic calendar built in M from the first to the last order year (1,461 days, no gaps)
- **Dim_DiscountBand**: 6 business-friendly bands, assigned to each order line with a Conditional Column

### 2. Validation
Every step was checked with DAX queries (row counts vs unique keys, zero blank keys, totals unchanged):
`Fact 51,288 rows · Dim_Customer 17,415 · Dim_Product 28,365 · Dim_Geography 3,828 · Sales $6,517,641 · Profit $1,065,426`

---
## 🧩 Data model
![Data model] <img width="693" height="366" alt="Data Model " src="https://github.com/user-attachments/assets/bac2f399-fa27-4390-82b9-f63a4555a587" />

**Star schema:** 1 fact table, 5 dimensions, plus 3 helper tables.

| Table | Type | Key | Rows |
|---|---|---|---|
| `Fact_E-Com` | Fact | Customer ID, Product_ID, Geography_ID, Order Date, Discount Band Key | 51,288 |
| `Dim_Customer` | Dimension | Customer ID (natural key) | 17,415 |
| `Dim_Product` | Dimension | Product_ID (surrogate key) | 28,365 |
| `Dim_Geography` | Dimension | Geography_ID (surrogate key) | 3,828 |
| `Dim_Date` | Dimension (marked date table) | Date | 1,461 |
| `Dim_DiscountBand` | Dimension | Discount Band Key | 6 |
| `Metric Selector` | Disconnected (slicer) | none | 4 |
| `Top N` | What-if parameter | none | 4 |
| `Measures_Table` | Measures only | none | 72 measures |

- All relationships are **many-to-one, single direction**
- Key columns hidden; sort-by columns for Month, Quarter, Discount Band and Metric
- Geographic data categories set; latitude and longitude summarised by Average
- Auto date/time turned off
---

## 🧮 DAX highlights
**Measures organised in display folders**:

| Folder | Measures | Examples |
|---|---|---|
| 1. Core KPIs | 6 | Total Sales, Total Profit, Profit Margin %, Total Orders |
| 2. Time Intelligence | 7 | Sales PY, Sales YoY %, Avg Annual Sales Growth %, Avg Annual Profit Margin % |
| 3. Targets | 9 | Target measures, Growth Target (Segment-aware), Markets Meeting Sales Target |
| 4. Formatting | 2 | CF Margin Colour, CF Market Target Colour |
| 5. Metric Selector | 3 | Selected Metric (with a **dynamic format string**), Target Line |
| 6. Ranking | 5 | Product Rank, Product Top N Flag, Customer Rank, Country Profit Rank |
| 7. Discount Analysis | 5 | Weighted Avg Discount %, Deep Discount Profit, Margin Excl. Deep Discounts % |
| 8. Dynamic Titles | 6 | Insight titles that rewrite themselves with the slicers |
| 9. KPI Card Text | 28 | Status and context sentences, plus their colours, for all KPI cards |

**Average annual growth.** The targets are yearly, so each year's growth is calculated and then averaged:
```dax
Avg Annual Sales Growth % =
AVERAGEX (
    FILTER ( VALUES ( Dim_Date[Year] ), NOT ISBLANK ( [Sales YoY %] ) ),
    [Sales YoY %]
)
```

**One chart, four metrics.** A disconnected table feeds a slicer, and the format follows the metric:
```dax
Selected Metric =
VAR _metric = SELECTEDVALUE ( 'Metric Selector'[Metric], "Sales" )
RETURN
    SWITCH ( _metric,
        "Sales", [Total Sales],
        "Profit", [Total Profit],
        "Profit Margin %", [Profit Margin %],
        "Quantity", [Total Quantity] )
```

**KPI status sentences.** The arrow and the colour come from the same logic, so they can never disagree:
```dax
Card Sales Status =
VAR _yr = YEAR ( MAX ( 'Fact_E-Com'[Order Date] ) )
VAR _g  = CALCULATE ( [Sales YoY %], Dim_Date[Year] = _yr )
RETURN
    IF ( ISBLANK ( _g ), "No prior year to compare",
        IF ( _g >= 0, "▲ ", "▼ " ) & FORMAT ( ABS ( _g ), "0.0%" )
            & " in " & _yr & " vs " & ( _yr - 1 ) )
```
---
## 🎨 Design decisions (UI/UX)
- **1920 × 1080 canvas**, as the brief requires
- **Background images designed outside Power BI**: one image instead of dozens of shape, a faster report
- **Custom theme JSON** with a colour-blind-tested palette
- **Status colours only for targets** (green ≥ target · amber below target · red loss), always with ▲/▼ or text, never colour alone
- **Left navigation rail** with the active page highlighted, built with transparent page-navigation buttons
- **Edit interactions** configured so the Year and Country slicers on.
- **Synced Market slicer** across all pages
---

**Tools:** Power BI Desktop · Power Query (M) · DAX ·

## 👩‍💻 About me
**Momna Sajid**: Power BI Developer & Data Analyst
- 🏅 Microsoft Certified: **Power BI Data Analyst Associate (PL-300)**
- 🎓 BBA, Gold Medalist, Namal University
- 📫 momnabutt61@gmail.com · 🔗 [LinkedIn] https://www.linkedin.com/in/momna-butt-power-bi-developer/

*Open to remote Power BI Developer and Data Analyst roles.*
