# Vrinda Store Retail Analysis | 2022

An Excel portfolio project that compares order activity, fulfillment, and sales across months and channels. The original Excel analysis used PivotTables, PivotCharts, and slicers. The screenshot shows the original Excel dashboard. The downloadable workbook contains **aggregate data only** and does not include the slicers shown below.

![Vrinda Store 2022 Excel dashboard with order and sales KPIs, filters, and charts by month, gender, state, channel, and status](vrinda-store-excel-dashboard-2022.png)

## Key findings

| Metric | 2022 result |
| --- | ---: |
| Distinct orders | 28,471 |
| Order lines | 31,047 |
| Delivered sales | ₹1,97,10,544 |
| Total order value, all statuses | ₹2,11,76,377 |

- **March** had the highest delivered sales, at about **₹18.26 lakh**.
- **Amazon** accounted for **35.5% of order lines**, followed by Myntra (23.4%) and Flipkart (21.6%). These percentages are not shares of unique orders or revenue.

## How I checked the figures

- Counted distinct order IDs separately from order lines. Status charts count lines, because **214 orders** have different statuses across their lines.
- Separated delivered sales (amount on lines marked Delivered) from total order value (amount on all lines, including cancelled, returned, and refunded lines).
- Corrected 29 misspelled channel entries and consolidated them into the existing channel names.

## Download the public workbook

[Download the aggregate-only Excel workbook](https://raw.githubusercontent.com/anil-yadav06/anil-yadav06/main/projects/vrinda-store/vrinda-store-public.xlsx) for the KPI formulas, monthly and channel charts, and summary tables. The public workbook does not include customer IDs, postal codes, individual orders, or the original workbook’s slicers.

[Back to my GitHub portfolio](https://github.com/anil-yadav06)
