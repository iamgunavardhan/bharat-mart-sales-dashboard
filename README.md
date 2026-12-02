# Bharat Mart Sales Performance Dashboard

An interactive 2-page **Power BI** dashboard that analyses sales, profit, discounts, customers and shipping for a fictional Indian retailer, **Bharat Mart** (2023-2025).

> **Note:** The dataset is **synthetic**. I generated it to practise a complete analyst workflow: cleaning messy data, building a data model, writing DAX measures, designing a dashboard and turning charts into business insights.

## Dashboard preview

![Overview page](screenshots/page1_overview.png)
![Profitability page](screenshots/page2_profitability.png)

## Business questions

1. How is the business performing overall (sales, profit, margin, orders, average order value) and how did it change year over year?
2. Which regions and states drive sales, and is any region slowing down?
3. Which categories and sub-categories make money, and which lose it?
4. Do discounts help or hurt profit?
5. Which customer segments and customers are the most valuable?
6. When do we sell the most, and how fast do we ship?

## Key insights

_Add 4 insights here, each with a number and a recommendation._

## Tools and skills

- **Power BI Desktop:** data modelling, dashboard design, custom theme and background, synced slicers
- **Power Query:** cleaning and transformation
- **DAX:** measures and a calculated column
- **Data modelling:** star schema with a Calendar table

## Dataset

| Table | Rows | Description |
|---|---|---|
| `sales` | 8,419 (after cleaning) | One row per product line within an order, 4,200 orders |
| `customers` | 900 | Segment, city, state, region |
| `products` | 24 | Category, sub-category, unit price, unit cost |

Raw files are in `data/raw/` and cleaned files in `data/clean/`.

## Data cleaning

| Issue found | Rows affected | Fix |
|---|---|---|
| Duplicate order lines | 45 | Removed (one duplicate only became visible after fixing its blank discount) |
| Blank `discount` values | 60 | Recalculated as `1 - sales_amount / (quantity x unit_price)`. The formula matched every row that already had a discount |
| Ship date earlier than order date | 12 | Kept the rows (sales and profit are valid), blanked the ship date and excluded them from shipping-time metrics |
| Inconsistent region text (for example `NORTH`, `north`, `North `) | 70 customers | Trimmed and standardised to 4 regions |
| Inconsistent name casing | 40 customers | Converted to proper case |

## Data model

Star schema with `sales` as the fact table:

- `customers[customer_id]` to `sales[customer_id]` (one to many)
- `products[product_id]` to `sales[product_id]` (one to many)
- `Calendar[Date]` to `sales[order_date]` (one to many)

## Key DAX measures

```
Total Sales = SUM(sales[sales_amount])
Total Profit = SUM(sales[profit])
Profit Margin % = DIVIDE([Total Profit], [Total Sales])
Total Orders = DISTINCTCOUNT(sales[order_id])
Avg Order Value = DIVIDE([Total Sales], [Total Orders])
Sales LY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Calendar'[Date]))
Sales YoY % = DIVIDE([Total Sales] - [Sales LY], [Sales LY])
Avg Ship Days = AVERAGE(sales[ship_days])
Avg Discount % = AVERAGE(sales[discount])
Active Customers = DISTINCTCOUNT(sales[customer_id])
```

## Repository structure

```
data/raw/         original messy CSV files
data/clean/       cleaned CSV files used in the dashboard
dashboard/        Power BI file (.pbix) and PDF export
screenshots/      dashboard page images
assets/           custom theme and page background images
```

## How to open

Open the `.pbix` file in `dashboard/` with **Power BI Desktop** (Windows). The PDF export shows both pages without Power BI.

## Author

**Vari Guna Vardhan** | [LinkedIn](add-your-linkedin-link)
