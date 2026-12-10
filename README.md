# Amazon Sales Performance Dashboard | Power BI

An interactive Power BI dashboard built to explore Amazon sales performance across product categories, customer regions, payment methods, and time.

![Amazon Sales Performance Dashboard](Amazon_Sales_Dashboard.png)

## Project Overview

This project presents a two-year sales overview (2022–2023) using an interactive Power BI report. The dashboard brings key business metrics together and allows users to explore results with **Region** and **Category** slicers.

The report focuses on:
- Overall order volume, revenue, and profit
- Monthly revenue movement over time
- Revenue comparison across product categories
- Order and revenue distribution across customer regions
- Payment-method mix
- Geographic representation of regional revenue

## Dashboard KPIs

| KPI | Dashboard value |
|---|---:|
| Total Orders | 50K |
| Total Revenue | 33M |
| Total Profit | 2M |

*Values are displayed in rounded form, as shown on the dashboard.*

## Key Observations

- **Revenue trend:** Monthly revenue generally appears within an approximate 1.2M–1.5M range in the displayed period.
- **Category comparison:** Beauty is the highest displayed category at approximately 5.6M. The other categories are shown close to 5.4M–5.5M.
- **Regional orders:** Order volume is relatively balanced across the four displayed regions, at approximately 12K–13K each.
- **Payment mix:** The five payment methods have a near-even distribution, each representing approximately 19.8%–20.3% of the displayed mix.
- **Interactive exploration:** Region and Category slicers allow users to filter the report and explore different segments.

These observations describe the supplied dashboard view; they are not causal conclusions or forecasts.

## Dataset

The included Excel workbook contains **50,000 rows and 14 columns**, covering **1 January 2022 to 31 December 2023**.

Fields include:
- `order_id`, `order_date`, `product_id`
- `product_category`, `price`, `discount_percent`
- `quantity_sold`, `customer_region`, `payment_method`
- `rating`, `review_count`, `discounted_price`
- `total_revenue`, `profit`

A basic file-level check found no blank cells or exact duplicate rows in the supplied worksheet. The dashboard KPI cards show rounded values; the underlying workbook contains row-level data.

## Tools & Skills

- Microsoft Power BI
- Data analysis and KPI reporting
- Data visualization and dashboard design
- Time-series and category comparisons
- Regional segmentation
- Interactive report filtering

## Repository Contents

| File | Description |
|---|---|
| `Amazon_Sales_Performance.pbix` | Original editable Power BI report |
| `Amazon_Sales_Dashboard.png` | Dashboard preview image |
| `Amazon_Sales_Portfolio.pdf` | Portfolio summary and dashboard insights |
| `Amazon_Sales_Data.xlsx` | Source sales dataset |
| `README.md` | Project documentation |

## How to View the Project

1. Open `Amazon_Sales_Dashboard.png` for a quick preview.
2. Open `Amazon_Sales_Portfolio.pdf` for the portfolio summary.
3. Download `Amazon_Sales_Performance.pbix` and open it in Microsoft Power BI Desktop to explore the report.
4. The Excel workbook is included as the source dataset.

## Note

This is a portfolio analysis project based on the supplied dataset and dashboard. The dashboard's displayed KPIs and observations are reported as presented; no additional business assumptions have been added.
