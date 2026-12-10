USE mayo_retail_project_2;

INSERT INTO customers (customer_name, city, email) VALUES
('Chinedu Okafor','Ibadan','chinedu.okafor@mail.com'),
('Aisha Bello','Lagos','aisha.bello@mail.com'),
('Emeka Nwosu','Abuja','emeka.nwosu@mail.com'),
('Fatima Yusuf','Ibadan','fatima.yusuf@mail.com'),
('Tunde Adeyemi','Lagos','tunde.adeyemi@mail.com'),
('Ngozi Eze','Abuja','ngozi.eze@mail.com'),
('Samuel Ojo','Ibadan','samuel.ojo@mail.com'),
('Blessing Ade','Ibadan','blessing.ade@mail.com');

INSERT INTO products (product_name, category, unit_price, stock_quantity) VALUES
('Wireless Mouse','Electronics',8500.00,40),
('USB-C Cable','Electronics',2500.00,120),
('Bluetooth Speaker','Electronics',22000.00,25),
('Laptop Stand','Accessories',15000.00,18),
('Phone Case','Accessories',3000.00,200),
('Power Bank','Electronics',18000.00,35),
('Notebook Set','Stationery',4500.00,90),
('Pen Pack','Stationery',1200.00,300),
('Desk Lamp','Accessories',12000.00,12),
('Keyboard','Electronics',16500.00,22);

INSERT INTO orders (customer_id, order_date, order_status) VALUES
(1,'2026-01-05','Completed'),
(2,'2026-01-12','Completed'),
(3,'2026-01-18','Completed'),
(4,'2026-02-02','Completed'),
(5,'2026-02-09','Completed'),
(6,'2026-02-14','Completed'),
(7,'2026-02-21','Completed'),
(8,'2026-03-03','Completed'),
(1,'2026-03-10','Completed'),
(2,'2026-03-15','Completed'),
(3,'2026-03-22','Completed'),
(4,'2026-04-01','Completed'),
(5,'2026-04-08','Completed'),
(6,'2026-04-15','Completed'),
(7,'2026-04-22','Pending'),
(8,'2026-05-02','Pending'),
(1,'2026-05-09','Pending'),
(2,'2026-05-16','Pending'),
(3,'2026-05-23','Cancelled'),
(4,'2026-05-30','Cancelled');

INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
(1,1,2,8500.00),(1,2,3,2500.00),
(2,3,1,22000.00),(2,5,2,3000.00),
(3,6,1,18000.00),(3,8,5,1200.00),
(4,10,2,16500.00),(4,4,1,15000.00),
(5,2,4,2500.00),(5,7,2,4500.00),
(6,1,1,8500.00),(6,9,1,12000.00),
(7,3,2,22000.00),(7,5,3,3000.00),
(8,6,2,18000.00),(8,8,10,1200.00),
(9,10,1,16500.00),(9,4,2,15000.00),
(10,1,3,8500.00),(10,2,2,2500.00),
(11,7,4,4500.00),(11,9,1,12000.00),
(12,3,1,22000.00),(12,6,1,18000.00),
(13,5,5,3000.00),(13,8,8,1200.00),
(14,10,2,16500.00),(14,1,1,8500.00),
(15,2,3,2500.00),(15,7,1,4500.00),
(16,4,1,15000.00),(16,9,2,12000.00);




SELECT
    COUNT(DISTINCT o.order_id)                 AS total_orders,
    SUM(oi.quantity)                           AS total_units_sold,
    ROUND(SUM(oi.quantity * oi.unit_price), 2) AS total_revenue
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.order_status = 'Completed';

SELECT
    p.product_name,
    p.category,
    SUM(oi.quantity)                           AS units_sold,
    ROUND(SUM(oi.quantity * oi.unit_price), 2) AS revenue
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
JOIN orders o   ON oi.order_id = o.order_id
WHERE o.order_status = 'Completed'
GROUP BY p.product_id, p.product_name, p.category
ORDER BY revenue DESC
LIMIT 5;

SELECT
    p.category,
    COUNT(DISTINCT o.order_id)                 AS orders,
    SUM(oi.quantity)                           AS units_sold,
    ROUND(SUM(oi.quantity * oi.unit_price), 2) AS revenue
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
JOIN orders o   ON oi.order_id = o.order_id
WHERE o.order_status = 'Completed'
GROUP BY p.category
ORDER BY revenue DESC;

SELECT
    c.customer_name,
    c.city,
    COUNT(DISTINCT o.order_id)                 AS orders,
    ROUND(SUM(oi.quantity * oi.unit_price), 2) AS total_spent
FROM customers c
JOIN orders o       ON c.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.order_status = 'Completed'
GROUP BY c.customer_id, c.customer_name, c.city
ORDER BY total_spent DESC
LIMIT 5;

SELECT
    DATE_FORMAT(o.order_date, '%Y-%m')         AS sales_month,
    COUNT(DISTINCT o.order_id)                 AS orders,
    ROUND(SUM(oi.quantity * oi.unit_price), 2) AS revenue
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.order_status = 'Completed'
GROUP BY sales_month
ORDER BY sales_month;

SELECT
    order_status,
    COUNT(*) AS order_count,
    ROUND(COUNT(*) * 100.0 / (SELECT COUNT(*) FROM orders), 2) AS pct_of_orders
FROM orders
GROUP BY order_status
ORDER BY order_count DESC;

SELECT
    COUNT(DISTINCT o.order_id)                 AS completed_orders,
    ROUND(SUM(oi.quantity * oi.unit_price), 2) AS total_revenue,
    ROUND(SUM(oi.quantity * oi.unit_price)
          / COUNT(DISTINCT o.order_id), 2)     AS avg_order_value
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.order_status = 'Completed';

SELECT
    p.product_id,
    p.product_name,
    p.category,
    p.stock_quantity
FROM products p
LEFT JOIN order_items oi ON p.product_id = oi.product_id
WHERE oi.product_id IS NULL;

SELECT
    product_name,
    category,
    stock_quantity,
    unit_price
FROM products
WHERE stock_quantity < 15
ORDER BY stock_quantity ASC;
