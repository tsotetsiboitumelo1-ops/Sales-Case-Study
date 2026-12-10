# Sales-Case-Study
# Retail Sales Case Study: Pricing, Margin & Promotion Analysis

An end-to-end data analyst case study built on three years of daily sales data for a single product at a large retail store. The project cleans the data in **Databricks SQL**, derives pricing and margin metrics, measures **Price Elasticity of Demand (PED)** across promotional periods, and publishes the results to dashboards in several BI tools.

---

## Table of Contents

1. [Business Problem](#business-problem)
2. [Dataset](#dataset)
3. [Tools Used](#tools-used)
4. [Project Planning](#project-planning)
5. [Methodology](#methodology)
6. [Key Metrics & Definitions](#key-metrics--definitions)
7. [Key Insights](#key-insights)
8. [Dashboards](#dashboards)
9. [Repository Structure](#repository-structure)
10. [How to Reproduce](#how-to-reproduce)
11. [Limitations & Next Steps](#limitations--next-steps)

---

## Business Problem

The store wants to understand how one of its products behaves commercially. The brief asks for:

1. The daily sales price per unit
2. The average unit sales price
3. The daily % gross profit
4. The daily % gross profit per unit
5. The Price Elasticity of Demand across three promotional periods, and whether the product performs better or worse on promotion
6. Any further insights, visuals, reports, dashboards or KPIs

## Dataset

Daily, store-level data for one product, aggregated by day.

| Field | Description |
|---|---|
| `Date` | Day on which the sales occurred |
| `Sales` | Total Rand value of sales |
| `Cost of Sales` | Total Rand value of cost of sales |
| `Quantity Sold` | Total units sold |

- **Coverage:** 30 Dec 2013 to 16 Nov 2016
- **Size:** 1,053 daily records

### Data quality checks

Every check below was run in SQL before any analysis. The dataset passed all of them.

| Check | Result |
|---|---|
| Null / blank values | None |
| Duplicate dates | None |
| Missing calendar days | None (1,053 rows across a 1,053-day range) |
| Negative sales, cost or quantity | None |
| Zero-quantity days (divide-by-zero risk) | None |

The checks stay in the notebook as defensive steps, so the pipeline can be re-run safely on a messier extract.

## Tools Used

| Purpose | Tool |
|---|---|
| Data cleaning, transformation & metrics | **Databricks SQL** |
| Dashboard | **Power BI** |
| Dashboard | **Looker Studio** |
| Dashboard | **Lovable** |
| Dashboard | **Excel** |
| Planning & brainstorming | **Miro** |
| Project timeline (Gantt chart) | **Canva** |

## Project Planning

- **Miro** was used to map out the questions in the brief, the metrics needed to answer each one, and the flow from raw data to dashboards.
- **Canva** was used to build a Gantt chart that scheduled the work against the two-day deadline: data inspection and cleaning, metric development, promo analysis, dashboards, and write-up.


## Methodology

The work follows a layered approach: **raw → clean → analysis → gold (BI-ready)**.

### 1. Load
The source Excel file was exported to CSV, uploaded to a Databricks Volume, and loaded into a Delta table with `COPY INTO`. Columns were loaded as strings first, so the raw layer is never force-cast.

### 2. Inspect
Profiling queries checked for nulls, duplicates, negatives and calendar gaps (see the table above).

### 3. Clean
A typed `sales_clean` table casts dates and numerics and adds guards (for example `quantity_sold > 0`). All downstream queries read from this table only.

### 4. Derive metrics
Unit price, unit cost, gross profit (Rand and %) and per-unit equivalents were calculated per day using SQL views.

### 5. Detect promotional periods
The dataset has no promo flag, so promotions were inferred from price behaviour:

- Compute a centred **31-day rolling average** of unit price (15 days either side) as the "normal price" baseline.
- Flag a day as a likely promo day when its price falls more than **1.3 standard deviations below** that baseline.
- Group consecutive flagged days into promo windows and choose the three clearest, longest runs.

### 6. Measure elasticity
For each promo window, average price and average daily quantity were compared with an **equal-length window immediately before it**. Comparing against the immediately preceding period separates the promo effect from the long-run upward drift in price.

### 7. Publish a gold layer
Gold tables (daily metrics, promo flags, elasticity, monthly trend, day-of-week pattern, year-on-year summary) were created for the BI tools to connect to. If the cleaning logic changes, every dashboard picks it up without being rebuilt.

## Key Metrics & Definitions

| Metric | Formula |
|---|---|
| Daily unit price | `Sales ÷ Quantity Sold` |
| Average unit price (simple) | Mean of the daily unit prices |
| Average unit price (weighted) | `Total Sales ÷ Total Quantity` |
| Daily % gross profit | `(Sales − Cost of Sales) ÷ Sales × 100` |
| Daily % gross profit per unit | `(Unit Price − Unit Cost) ÷ Unit Price × 100` |
| Gross profit per unit (Rand) | `Unit Price − Unit Cost` |
| Price Elasticity of Demand | `% change in quantity ÷ % change in price` |

**Note on metrics 3 and 4:** the daily % gross profit and the daily % gross profit per unit are mathematically identical, because Quantity Sold cancels out of both the numerator and the denominator. The Rand gross profit per unit is the genuinely new information, so it is reported alongside them.

**Note on the average unit price:** the simple average treats a quiet day and a busy day equally. The weighted average reflects what a typical unit actually sold for, so both are reported.

## Key Insights

### Pricing
- The simple average unit price is **R37.07**, while the quantity-weighted average is **R35.40**. The weighted figure is lower because high-volume days tend to be lower-priced days, which is an early sign that price drives volume.
- Unit price rose from roughly **R33 in early 2014 to R40+ by 2016**, an increase of about 20–25% over three years.

### Profitability
- The product earns an overall gross margin of about **-3.8%** across the full period.
- It sold **below cost on 607 of 1,053 days (about 58%)**. This is not explained by promotions alone, since promo days are a minority. It suggests either a deliberate loss-leader strategy or a costing issue (for example, overheads loaded into cost of sales). Either way it deserves a conversation with the product or finance owner.

### Promotions and price elasticity

| Promo period | Price change | Quantity change | PED | Gross margin: baseline → promo |
|---|---|---|---|---|
| 23 Sep – 6 Oct 2015 | -14.7% | +503.9% | **-34.4** | +5.4% → -13.6% |
| 20 Jan – 8 Feb 2016 | -12.5% | +101.4% | **-8.1** | -0.5% → -8.1% |
| 27 Jun – 6 Jul 2016 | -4.7% | +26.1% | **-5.6** | -6.1% → -8.0% |

- **Demand is highly elastic.** All three PED values are negative and far beyond -1, so small price cuts produce much larger jumps in units sold.
- **Promotions win on volume but lose on margin.** Gross margin worsened in every promo window.
- **Verdict (the brief's question 5b):** the product performs *better* on promotion for volume and footfall, and *worse* for per-product profitability. Promotions are justified only if the commercial goal is traffic, basket size on other items, or clearing stock.

### Caveat on the elasticity figures
PED values this large (especially -34.4) should be read as "very elastic" rather than as precise estimates. The baseline windows are short, and other factors such as seasonality, paydays and in-store marketing are not controlled for.

## Dashboards

The same gold-layer data feeds dashboards in several tools, which allowed a comparison of how each handles the same story.

| Tool | Role |
|---|---|
| **Power BI** | Primary dashboard, connected to Databricks (Import or DirectQuery) |
| **Looker Studio** | Shareable web dashboard |
| **Lovable** | Web-app style dashboard |
| **Excel** | Pivot-based dashboard for stakeholders who prefer spreadsheets |

**Suggested visuals (consistent across tools):**
- KPI cards: overall gross profit %, total units, weighted average unit price
- Line chart: monthly sales and weighted average unit price
- Line chart: daily unit price with promo days highlighted
- Bar chart: average daily sales by day of week
- Table: elasticity results for the three promo periods

```

## Limitations & Next Steps

- **Promo detection is inferred**, not observed. Confirming promo dates against the store's actual promotional calendar would sharpen the elasticity estimates.
- **Elasticity is a simple before/after comparison.** A regression controlling for day of week, month and trend would give more defensible estimates.
- **The 1.3 standard deviation threshold is a judgement call.** Testing sensitivity to other thresholds would show how stable the promo windows are.
- **Single product only.** Cross-product effects (such as basket uplift from a loss-leader) cannot be measured with this data.
- **Next steps:** add a forecasting view, test other promo-detection methods, and join to basket-level data if available.

```


## 👩🏽‍💻 Author

**Boitumelo Tsotetsi**



