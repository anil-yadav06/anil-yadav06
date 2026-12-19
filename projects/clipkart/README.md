# ClipKart Sales Dashboard | 2024

A Power BI portfolio project using a **practice e-commerce dataset**. The dashboard answers three questions: How did revenue change over the year? Which products generated the most revenue? Which cities and categories contributed most?

![ClipKart Power BI dashboard for 2024, showing sales KPIs, comparisons by product, city and category, and a monthly revenue line chart](clipkart-dashboard.png)

## What the dashboard shows

| Metric | Value shown |
| --- | ---: |
| Total revenue | 6.16M |
| Orders | 1,000 |
| Units sold | 2,469 |
| Average order value | 6.16K |

- **August was the highest-revenue month** at about **0.64M**. June was the lowest at about **0.40M**.
- **Phone** ranked first in the product table, with **837,621** in revenue. The table’s **3,750,146** total is the subtotal for the five products shown, not the full dashboard revenue.
- **Chennai** led the cities shown, at about **1.4M**. Category revenue was relatively balanced, with each category contributing roughly a third of the total.

## How I built it

- Prepared the order data in **Power Query**.
- Used **DAX** for KPI calculations, including average order value.
- Grouped order dates by month to show the 2024 revenue trend and sorted the product table by revenue.

## Download the Power BI report

[Download clipkart.pbix](https://raw.githubusercontent.com/anil-yadav06/anil-yadav06/main/projects/clipkart/clipkart.pbix) and select **File → Open** in Power BI Desktop. You can explore the report and measures using the imported practice data already in the file; you do not need to refresh it to view the report.

The original source CSV is not included. If you already have it and want to refresh the data, update the report’s source path to your local copy first.

Figures are from the practice dataset; amounts are shown without an assumed currency.

[Back to my GitHub portfolio](https://github.com/anil-yadav06)
