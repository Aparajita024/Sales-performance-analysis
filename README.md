# Sales Performance Analysis & Business Insights Dashboard

An interactive Power BI project for exploring sales performance, profitability, and the impact of different business scenarios. The report is organized into two pages: a sales performance overview and a What-If scenario analysis.

## Project Overview

The dashboard helps users monitor key business metrics, compare performance across business dimensions, identify sales trends, and evaluate how changes in sales growth, discounts, and costs may affect profitability.

## Dashboard Pages

### 1. Sales Performance Overview

This page provides a high-level view of business performance through:

- **KPI cards:** Total Sales, Total Profit, Total Quantity, Profit Margin, and ROI.
- **Regional analysis:** Compares total sales across regions.
- **Category analysis:** Shows the contribution of product categories to total sales.
- **Monthly trend:** Displays sales movement over time.
- **Interactive filters:** Region, category, customer segment, and month.

### 2. What-If Scenario Analysis

This page allows users to explore hypothetical business changes using adjustable parameters:

- **Sales Growth (%):** Tests the effect of changes in sales.
- **Discount (%):** Evaluates the impact of discount assumptions.
- **Cost Increase (%):** Tests the effect of changing costs.
- **Adjusted KPIs:** Displays adjusted sales, adjusted cost, adjusted profit, and adjusted ROI.
- **Scenario visuals:** Compares adjusted sales over time and adjusted profit across regions, as well as adjusted sales by category.

The What-If page is intended for scenario exploration and decision support. Its outputs depend on the selected parameter values and the calculations defined in the Power BI model; they should not be interpreted as guaranteed future results.

## Key Metrics

| Metric | Purpose |
|---|---|
| Total Sales | Measures overall sales value |
| Total Profit | Measures profit generated |
| Total Quantity | Tracks units sold |
| Profit Margin | Indicates profit relative to sales |
| ROI | Tracks return on investment |
| Adjusted Sales | Scenario-based sales value |
| Adjusted Cost | Scenario-based cost value |
| Adjusted Profit | Scenario-based profit value |
| Adjusted ROI | Scenario-based return on investment |

*Exact formulas and business definitions should be checked in the measures and calculations in the Power BI model.*

## Tools & Technologies

- **Microsoft Power BI** — report development, interactive visuals, slicers, and What-If parameters.
- **Power BI data model** — KPI measures and scenario calculations.

## How to Use

1. Download or clone this repository.
2. Open `Sales_performance_analysis.pbix` using Power BI Desktop.
3. Use the filters on the Sales Performance Overview page to explore regions, categories, segments, and months.
4. Navigate to the What-If Scenario Analysis page.
5. Adjust the Sales Growth, Discount, and Cost Increase parameters.
6. Review the updated KPI cards and charts to understand how the assumptions affect the business metrics.

## Repository Structure

```text
.
├── Sales_performance_analysis.pbix
└── README.md
```

## Business Value

The dashboard supports:

- Monitoring of key sales and profitability indicators.
- Comparison of regional and category-level performance.
- Identification of monthly sales patterns.
- Evaluation of hypothetical growth, discount, and cost scenarios.
- Communication of business performance through interactive visual reporting.

## Notes & Limitations

- The report uses a sales table named `Sales_data (1)` in its Power BI model.
- The original dataset source, refresh process, and detailed data dictionary are not documented in the report file inspected for this README.
- Scenario outputs are assumption-driven What-If calculations, not a predictive machine-learning model.
- Results should be interpreted in the context of the underlying dataset and the assumptions used.

---

**Project:** Sales Performance Analysis & Business Insights Dashboard  
**File:** `Sales_performance_analysis.pbix`
