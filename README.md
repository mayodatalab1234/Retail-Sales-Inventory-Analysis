# MAYO DATA LAB — Retail Sales & Inventory Analysis

A MySQL portfolio project analysing sales performance, customer behaviour, and inventory health for a small electronics and stationery retailer.

**Author:** MAYO DATA LAB
**Tools:** MySQL 8.0, MySQL Workbench
**Dataset:** Synthetic (self-generated sample data — not real company data)

---

## Project Overview

This project simulates a small retail business operating across three Nigerian cities (Ibadan, Lagos, Abuja) over a five-month period (January–May 2026). The goal was to answer the questions a real retail owner would actually ask:

- How much revenue are we making, and from how many orders?
- Which products and categories drive the most money?
- Who are our best customers, and where do they live?
- How is revenue trending month by month?
- What is our order completion rate?
- Which products are running low on stock?

---

## Dataset Structure

Four related tables:

| Table | Rows | Description |
|---|---|---|
| `customers` | 8 | Customer name, city, email |
| `products` | 10 | Product name, category, unit price, stock quantity |
| `orders` | 20 | Customer reference, order date, status (Completed / Pending / Cancelled) |
| `order_items` | 32 | Order reference, product reference, quantity, price at time of sale |

**Relationships:**
- `orders.customer_id` → `customers.customer_id`
- `order_items.order_id` → `orders.order_id`
- `order_items.product_id` → `products.product_id`

**Important note on the data:** This is a synthetic dataset built for practice and portfolio demonstration. All names, emails, prices and transactions are invented. No real customer or company data is used.

---

## Business Questions & Findings

### 1. Overall Sales Performance

**Question:** How many completed orders, units sold, and total revenue?

**Result:** 14 completed orders, 73 units sold, ₦478,100.00 total revenue.

**Insight:** Average order value is ₦34,150.00. This is a useful baseline — any future month or campaign can be measured against it.

---

### 2. Top 5 Products by Revenue

**Question:** Which products generate the most money?

| Product | Category | Units Sold | Revenue (₦) |
|---|---|---|---|
| Bluetooth Speaker | Electronics | 4 | 88,000.00 |
| Keyboard | Electronics | 5 | 82,500.00 |
| Power Bank | Electronics | 4 | 72,000.00 |
| Wireless Mouse | Electronics | 7 | 59,500.00 |
| Laptop Stand | Accessories | 3 | 45,000.00 |

**Insight:** The Bluetooth Speaker earns the most revenue from only 4 units — high price, low volume. The Wireless Mouse sells more units (7) but earns less. This is the classic high-ticket vs high-volume split, and it matters for how you stock and promote each product.

**Recommendation:** Keep the Bluetooth Speaker well stocked and feature it in promotions — every unit sold is worth a lot. Push the Wireless Mouse as an add-on or bundle item to lift basket size.

---

### 3. Revenue by Category

**Question:** Which product categories bring in the most revenue?

| Category | Orders | Units Sold | Revenue (₦) |
|---|---|---|---|
| Electronics | 12 | 29 | 324,500.00 |
| Accessories | 7 | 15 | 99,000.00 |
| Stationery | 5 | 29 | 54,600.00 |

**Insight:** Electronics accounts for roughly 68% of total revenue. Stationery sells nearly as many units as Electronics (29 vs 29) but earns only about a sixth of the revenue — a very low average price per unit.

**Recommendation:** Electronics is the core of the business and deserves the bulk of marketing spend. Stationery is a volume filler — useful for foot traffic and small add-on sales, but not a growth driver on its own.

---

### 4. Top 5 Customers by Spend

**Question:** Who are the highest-value customers?

| Customer | City | Orders | Total Spent (₦) |
|---|---|---|---|
| Fatima Yusuf | Ibadan | 2 | 88,000.00 |
| Chinedu Okafor | Ibadan | 2 | 71,000.00 |
| Ngozi Eze | Abuja | 2 | 62,000.00 |
| Aisha Bello | Lagos | 2 | 58,500.00 |
| Emeka Nwosu | Abuja | 2 | 54,000.00 |

**Insight:** Every customer in the top 5 placed exactly 2 completed orders. There is no single dominant "whale" customer — the business is not dangerously dependent on one buyer. Ibadan holds the top two spots.

**Recommendation:** Since repeat customers (2 orders each) drive the top of the list, a simple loyalty or follow-up message after a first purchase could convert more one-time buyers into repeat ones.

---

### 5. Monthly Revenue Trend

**Question:** How is revenue moving month to month?

| Month | Orders | Revenue (₦) |
|---|---|---|
| 2026-01 | 3 | 76,500.00 |
| 2026-02 | 4 | 140,500.00 |
| 2026-03 | 4 | 155,000.00 |
| 2026-04 | 3 | 106,100.00 |

**Insight:** Revenue peaked in March at ₦155,000.00, then dropped about 32% in April. January was the weakest month.

**Recommendation:** Investigate what drove March — was it a specific product, a promotion, or just order timing? If it was repeatable, repeat it. The April dip is worth watching; if May continues the slide, that is a warning sign rather than a one-off.

---

### 6. Order Status Breakdown

**Question:** What share of orders are completed, pending, or cancelled?

| Status | Orders | % of Total |
|---|---|---|
| Completed | 14 | 70.00% |
| Pending | 4 | 20.00% |
| Cancelled | 2 | 10.00% |

**Insight:** A 70% completion rate with 10% cancellations means roughly 3 in 10 orders do not turn into revenue. That is a meaningful leak.

**Recommendation:** Look at why orders are cancelled — stock-outs, delivery delays, or price issues. Even a small improvement in the completion rate has a direct revenue impact.

---

### 7. Average Order Value

**Question:** What is the average revenue per completed order?

**Result:** ₦34,150.00 across 14 completed orders.

---

### 8. Products Never Ordered

**Question:** Which products do not appear in any order item?

**Result:** No products are returned. Every catalogue product appears at least once in `order_items`. This includes order items attached to pending orders, so it should not be interpreted as proof that every product has a completed sale.

---

### 9. Low Stock Alert

**Question:** Which products are running low?

| Product | Category | Stock | Unit Price (₦) |
|---|---|---|---|
| Desk Lamp | Accessories | 12 | 12,000.00 |

**Insight:** Only the Desk Lamp falls below the 15-unit threshold, with 12 units in stock. It appears in order items for 4 units across completed and pending orders.

**Recommendation:** Set a reorder point at 10 units for the Desk Lamp. For higher-volume products like the Pen Pack and Phone Case (300 and 200 units), the current threshold of 15 is too low to be useful — a percentage-based threshold would be more realistic.

---

## Key Insights Summary

1. **₦478,100.00 in revenue from 14 completed orders** — average order value ₦34,150.00.
2. **Electronics is the engine** — about 68% of revenue from 12 orders.
3. **High-ticket beats high-volume** — the Bluetooth Speaker earns the most from the fewest units.
4. **No single customer dominates** — top 5 all placed 2 orders each, which is healthy.
5. **March was the peak, April dropped 32%** — worth investigating.
6. **70% completion rate** — 30% of orders do not convert to revenue.
7. **Only one product is low on stock**, but the threshold needs tuning for high-volume items.

---

## Recommendations

1. **Double down on Electronics** in marketing and stock planning — it carries the business.
2. **Bundle low-price items** (USB-C Cable, Pen Pack, Phone Case) with high-ticket products to raise basket size.
3. **Follow up after first purchase** to convert single-order customers into repeat buyers.
4. **Investigate the April revenue drop** before it becomes a trend.
5. **Review cancellation reasons** — recovering even half of the 10% cancelled orders is free revenue.
6. **Set product-specific reorder points** instead of one flat threshold of 15.

---

## Limitations

- The dataset is synthetic and small (8 customers, 20 orders). Findings are illustrative, not statistically robust.
- Revenue calculations include completed orders only. Orders 15 and 16 are pending but have line items; orders 17–20 (pending/cancelled) have no line items. Pending and cancelled orders are excluded from reported revenue.
- The analysis covers only five months, which is too short to establish seasonality.
- No cost data is available, so profit margins cannot be calculated — only revenue.

---

## Files in This Repository

| File | Contents |
|---|---|
| `README.md` | This document — overview, findings, recommendations |
| `CASE_STUDY.md` | Portfolio case study narrative |
| `project2.sql` | Dataset INSERT statements and all 9 analysis queries |
| `screenshots/` | Nine MySQL Workbench screenshots showing query results |

---

## Skills Demonstrated

- Relational database design (4 tables, primary and foreign keys)
- Multi-table JOINs (INNER JOIN, LEFT JOIN)
- Aggregate functions: `COUNT`, `COUNT(DISTINCT)`, `SUM`, `ROUND`
- `GROUP BY` and `ORDER BY` for ranking and trending
- Date functions: `DATE_FORMAT` for monthly grouping
- Subqueries for percentage-of-total calculations
- `LEFT JOIN` with `IS NULL` to find products with no sales
- Translating query results into business findings and recommendations

---

*MAYO DATA LAB — Making Data Make Sense.*
