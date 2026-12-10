# Retail Sales & Inventory Analysis
## A SQL Case Study by MAYO DATA LAB

---

## The Brief

A small electronics and stationery retailer sells across three Nigerian cities — Ibadan, Lagos and Abuja. The owner has five months of transaction data sitting in a database and no clear picture of what it says. They want to know where the money comes from, who their best customers are, and what to do next.

This case study walks through how I approached that problem using MySQL.

---

## The Problem

The business had raw data but no answers. Specifically, the owner could not answer:

- Which products actually make money, and which just move units?
- Is revenue growing, flat, or falling?
- Are we losing orders before they convert?
- Who are the customers worth keeping?
- What needs restocking before it runs out?

Without these answers, decisions about stock, pricing and marketing were being made on instinct.

---

## The Approach

### Step 1 — Understand the data model

The database had four tables: `customers`, `products`, `orders`, and `order_items`. Before writing a single query, I mapped the relationships:

- A customer places many orders
- An order contains many order items
- Each order item points to one product

The `order_items` table is the bridge — it is where revenue actually lives, because it holds both quantity and the price at the time of sale. Any revenue calculation has to start there.

### Step 2 — Define the business questions

Rather than querying everything, I narrowed to nine questions that map to real decisions:

1. What is total revenue and order volume?
2. Which products earn the most?
3. Which categories earn the most?
4. Who are the top customers?
5. How is revenue trending by month?
6. What is the order status split?
7. What is the average order value?
8. Which products have never sold?
9. Which products are low on stock?

### Step 3 — Write the queries

The core revenue query joins `orders` to `order_items` and filters to completed orders only:

```sql
SELECT
    COUNT(DISTINCT o.order_id) AS total_orders,
    SUM(oi.quantity)           AS total_units_sold,
    ROUND(SUM(oi.quantity * oi.unit_price), 2) AS total_revenue
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.order_status = 'Completed';
```

The `COUNT(DISTINCT o.order_id)` matters — without `DISTINCT`, an order with multiple line items would be counted more than once. This is a common trap and it would have inflated the order count.

For the category breakdown, I grouped by `p.category` and ordered by revenue descending, which surfaces Electronics immediately as the dominant category.

For the monthly trend, `DATE_FORMAT(o.order_date, '%Y-%m')` collapses individual dates into month buckets, making the trend readable at a glance.

For the percentage-of-total query, a subquery pulls the overall order count so each status row can be expressed as a share:

```sql
SELECT
    order_status,
    COUNT(*) AS order_count,
    ROUND(COUNT(*) * 100.0 / (SELECT COUNT(*) FROM orders), 2) AS pct_of_orders
FROM orders
GROUP BY order_status
ORDER BY order_count DESC;
```

For products absent from all order items, a `LEFT JOIN` from `products` to `order_items` with `WHERE oi.product_id IS NULL` finds catalogue entries with no order-item records. This dataset returns no rows. Because the query does not filter order status, an appearance in a pending order also counts; it does not prove that every product has a completed sale.

### Step 4 — Validate the numbers

Before writing up any finding, I hand-checked the revenue total by summing each completed order's line items independently. The manual sum came to ₦478,100.00 — exactly matching the query output. That check confirmed both the data and the query logic were sound.

---

## The Findings

### Revenue is concentrated in one category

Electronics generated ₦324,500.00 of the ₦478,100.00 total — about 68%. Accessories brought in ₦99,000.00 and Stationery just ₦54,600.00.

The striking detail is Stationery: it sold 29 units, the same as Electronics, but earned only a sixth of the revenue. The category is busy but low-value.

### High-ticket products beat high-volume products

The Bluetooth Speaker earned ₦88,000.00 from just 4 units. The Wireless Mouse earned ₦59,500.00 from 7 units. Revenue ranking and unit ranking tell different stories, and both matter — one informs pricing and promotion, the other informs stocking.

### The customer base is evenly spread

The top five customers each placed exactly 2 completed orders. There is no single customer whose departure would sink the business, which is a healthy position for a small retailer. Ibadan holds the top two spots.

### Revenue peaked in March, then fell

Revenue climbed from ₦76,500.00 in January to ₦155,000.00 in March, then dropped to ₦106,100.00 in April — a 32% decline. The five-month window is too short to call it seasonality, but it is worth watching.

### Three in ten orders do not convert

14 of 20 orders were completed (70%), 4 are pending (20%) and 2 were cancelled (10%). The 10% cancellation rate represents revenue that was within reach and lost.

### Inventory is mostly healthy

Only the Desk Lamp fell below the 15-unit reorder threshold, at 12 units. Every other product is at or above the 15-unit threshold. No product is absent from all order-item records; this does not necessarily mean every product has a completed sale.

---

## The Recommendations

**1. Concentrate marketing on Electronics.** It is 68% of revenue. Spend where the money already is, then use the other categories to lift basket size.

**2. Bundle low-price items with high-ticket ones.** A USB-C Cable or Pen Pack added to a Bluetooth Speaker sale raises the average order value with almost no extra selling effort.

**3. Follow up after the first purchase.** Every top customer placed exactly 2 orders. A simple post-purchase message could convert more first-time buyers into repeat ones.

**4. Investigate the April drop.** Find out what drove March's peak and whether it can be repeated. If May continues to fall, treat it as a trend, not noise.

**5. Review why orders are cancelled.** Recovering even half of the 10% cancelled orders is revenue that costs nothing to acquire.

**6. Replace the flat reorder threshold with product-specific points.** A 15-unit threshold makes sense for the Desk Lamp but is meaningless for the Pen Pack, which starts at 300 units.

---

## What I Learned

**`COUNT(DISTINCT)` is not optional.** The first version of the revenue query counted order items rather than orders. On a small dataset the error was easy to spot; on a real one it would have quietly produced wrong numbers.

**Revenue lives in the line items, not the orders table.** The `orders` table tells you an order happened. Only `order_items` tells you what it was worth.

**A result grid is not an insight.** The query returning ₦478,100.00 is not a finding. "Electronics is 68% of revenue and Stationery sells the same volume for a sixth of the money" is a finding. The gap between the two is the actual work.

**Validate before you publish.** Hand-checking the total against the query output took two minutes and removed any doubt about the headline number.

**State your limitations.** The dataset is synthetic and only five months long. Saying so plainly is more credible than pretending the findings are definitive.

---

## Limitations

- The dataset is synthetic — 8 customers, 10 products, 20 orders. It demonstrates method, not market reality.
- Revenue calculations include completed orders only. Orders 15 and 16 are pending but have line items; orders 17–20 (pending/cancelled) have no line items. Pending and cancelled orders are excluded from reported revenue.
- Five months is too short to establish seasonality.
- No cost data is available, so margins cannot be calculated — only revenue.

---

## Tools Used

- **MySQL 8.0** — database engine
- **MySQL Workbench** — query development and result review
- **Git & GitHub** — version control and portfolio hosting

---

*MAYO DATA LAB — Making Data Make Sense.*
