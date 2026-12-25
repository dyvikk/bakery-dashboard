# Bakery Sales Dashboard (Made-Up Sample Data)

A single-page, mobile-friendly bakery sales dashboard built with plain HTML, CSS, vanilla JavaScript, and [Chart.js](https://www.chartjs.org/). Ready to host directly on GitHub Pages with no build step.

> **Note:** All sales data in `bakery_sample_sales_made_up.csv` is **made up** (synthetic sample data for demonstration purposes only).

## What It Shows

All KPIs, charts, and finding figures are calculated dynamically at runtime from `bakery_sample_sales_made_up.csv` with no hardcoded numbers:

- **KPI cards:** Total sales (INR), distinct orders (`order_id`), and average order value (AOV)
- **Best-selling items by sales:** Horizontal bar chart sorted descending
- **Sales by weekday:** Monday to Sunday
- **Sales by hour:** Hourly revenue trend
- **Dine-in vs Delivery:** Donut chart with revenue, share, distinct orders, and channel AOV
- **Key findings & recommended actions:** Three dynamically calculated takeaways below the charts

## Running Locally

Because the dashboard loads the CSV using `fetch()`, open it through a local web server rather than double-clicking `index.html` (`file://`):

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.
