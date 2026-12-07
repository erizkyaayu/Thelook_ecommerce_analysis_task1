# Thelook_ecommerce_analysis_task1
SQL data analysis tasks using Google BigQuery dataset on the public thelook_ecommerce dataset. Includes data filtering, sorting, aggregations (COUNT, SUM, GROUP BY), and table joins (INNER JOIN) to solve business scenarios.

## Analysis from the look ecommerce

---
Nama: Erizkya <br>
Project: The look ecommerce
---
## Analysis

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
## 💡 Key Business Insights

### 📦 Product Catalog Distribution (Task #3)
* **Dominance of Everyday Basics:** Daily essentials lead the catalog—led by **Intimates (2,363)**, **Jeans (1,999)**, and **Tops & Tees (1,868)**, making up over **21%** of total inventory (29,120 SKUs).
* **Limited Niche Inventory:** **Clothing Sets (37)** and **Jumpsuits & Rompers (162)** have the fewest variations, reflecting cautious stocking for slower-moving items.
* **Category Overlap:** Similar categories are fragmented (e.g., *Socks* vs. *Socks & Hosiery*, *Pants* vs. *Pants & Capris*) and should be consolidated for cleaner navigation.

### 💰 Sales Revenue Performance (Task #5)
* **High-Ticket Items Drive Revenue:** **Outerwear & Coats ($1.34M)** and **Jeans ($1.25M)** are the top revenue generators, proving that higher price points outweigh sheer catalog volume.
* **High Efficiency in Formalwear:** **Suits & Sport Coats ($641.7K)** ranks in the top 5 for revenue despite ranking 18th in product count (739 SKUs).
* **Catalog vs. Revenue Gap in Intimates:** Despite having the largest catalog (2,363 SKUs), **Intimates** ranks 11th in revenue (**$457.4K**), signaling a need to optimize inventory allocation toward higher-margin categories.
