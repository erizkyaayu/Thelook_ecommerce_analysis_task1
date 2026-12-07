# Thelook_ecommerce_analysis_task1
SQL data analysis tasks using Google BigQuery dataset on the public thelook_ecommerce dataset. Includes data filtering, sorting, aggregations (COUNT, SUM, GROUP BY), and table joins (INNER JOIN) to solve business scenarios.

## Analysis from the look ecommerce

---
Nama: Erizkya <br>
Project: The look ecommerce
---
##Analysis

### 1. Product Analysis
```
SELECT order_id, status, created_at
FROM `bigquery-public-data.thelook_ecommerce.products`
LIMIT 20;
```

### 2. Identify Premium Product
```
SELECT
*name,
*category,
*brand,
*retail_price
FROM `bigquery-public-data.thelook_ecommerce.products`
WHERE retail_price > 100
ORDER BY retail_price DESC;
```

### 3. Evaluation Product Category
```
SELECT
*category,
COUNT(id) AS total_produk
FROM `bigquery-public-data.thelook_ecommerce.products`
GROUP BY category
ORDER BY total_produk DESC;
```

### 4. Getting to Know Customers and Orders
```
SELECT
*o.order_id,
*o.status,
*o.created_at,
*u.first_name,
*u.last_name
FROM `bigquery-public-data.thelook_ecommerce.orders` AS o
INNER JOIN `bigquery-public-data.thelook_ecommerce.users` AS u
ON o.user_id = u.id;
```

### 5. Sales Analysis by Category
```
SELECT
*p.category,
SUM(oi.sale_price) AS total_penjualan
FROM `bigquery-public-data.thelook_ecommerce.order_items` AS oi
INNER JOIN `bigquery-public-data.thelook_ecommerce.products` AS p
ON oi.product_id = p.id
GROUP BY p.category
ORDER BY total_penjualan DESC;
```
