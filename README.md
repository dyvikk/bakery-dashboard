# Bakery Sales Dashboard

An interactive portfolio demo showing how point-of-sale exports can become practical sales insights for a bakery or café. The dashboard highlights product mix, order value, busy periods, and sales channel performance.

**Live demo:** https://dyvikk.github.io/bakery-dashboard/

**Portfolio inquiries:** [dyvikashokkumar@gmail.com](mailto:dyvikashokkumar@gmail.com)

> **Sample data:** Every transaction and result in this project is synthetic. It does not represent a real bakery or client.

## What the dashboard shows

- **Key metrics:** Total sales, distinct orders, and average order value
- **Product performance:** Revenue by item, with units available in chart tooltips
- **Demand patterns:** Sales and order counts by weekday and hour
- **Channel mix:** Dine-in and delivery revenue, share, order count, and average order value
- **Generated takeaways:** Menu, timing, and channel observations calculated from the loaded CSV

The page calculates its figures in the browser from `bakery_sample_sales_made_up.csv`. It uses plain HTML, CSS, JavaScript, and Chart.js, so there is no build step or server-side data processing.

## Run locally

Serve the project folder over HTTP because browsers block CSV `fetch()` requests from a `file://` page.

```bash
python -m http.server 8000
```

Open http://localhost:8000 in your browser.

## Data format

The sample CSV contains one row per item on an order, with these columns:

`order_id`, `date`, `day`, `hour`, `channel`, `item`, `category`, `quantity`, `unit_price_inr`, `sales_inr`

To adapt the demo for a real business, map its POS export to the same fields and confirm its currency and channel labels before using the results. Do not treat this synthetic dataset as actual business performance.
