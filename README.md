# Amazon India Sales Dashboard

Excel analysis of the supplied Amazon India sales data, covering transactions from 2024–2026.

## Project files
- `data/Amazon Sales Data India.xlsx` — original dataset workbook copied unchanged from the supplied ZIP.
- `dashboard/Amazon India Dashboard.xlsx` — dashboard workbook with raw data, pivots and charts.
- `screenshots/dashboard.png` and `screenshots/dashboard.pdf` — dashboard screenshot and PDF export (to be added).

## Dataset and preparation
The supplied dataset contains 10,000 order records. The dashboard workbook includes the raw transaction sheet and analysis by product, category, time, status, payment method, fulfillment and state. The source workbook is preserved. The date field spans 2024–2026.

## KPIs and formulas
- Total sales: ₹155,789,893.89 (about ₹15.58 crore)
- Total profit: ₹33,167,008.49 (about ₹3.32 crore)
- Orders: 10,000
- Units sold: 24,926
- Average order value: ₹15,578.99 (sales / orders)
- Profit margin: 21.29% (profit / sales)
- Return rate: 4.85%; cancellation rate: 5% (as reported by the workbook; confirm each rate’s denominator before interpretation)

## Findings
The workbook reports sales of about ₹15.58 crore and profit of about ₹3.32 crore, with a 21.29% overall profit margin. It reports a 4.85% return rate and 5% cancellation rate. Use the pivot tables and charts to compare these results by month, category, product and order attributes.

## Recommendations
Compare product and category profit alongside sales when reviewing assortment. Investigate return and cancellation patterns by category and fulfillment before changing product or delivery policies.

## Limitations
The return and cancellation rate definitions should be verified against the source fields and denominators. The separately supplied data workbook is the original source; the dashboard workbook also contains a raw-data tab.
