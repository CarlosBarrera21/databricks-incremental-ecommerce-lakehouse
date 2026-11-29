# End-to-End E-Commerce Data Pipeline (Medallion Architecture on Databricks)

An end-to-end data engineering pipeline built on **Databricks** leveraging **Unity Catalog**, **Delta Lake**, **PySpark**, and **Databricks SQL**. The project ingests semi-structured data from a REST API (DummyJSON), processes it through the **Landing -> Bronze -> Silver -> Gold** layers, and models it into an analytics-ready **Star Schema** automated via **Databricks Workflows**.

---


## Technical Decisions & Engineering Best Practices

* **Data Governance with Unity Catalog:** Environment isolation under the `ecommerce_dev` catalog, dedicated schemas per layer (`landing`, `bronze`, `silver`, `gold`)
* **Idempotency & Incremental Loads (`MERGE INTO`):** All Silver layer tables (`users`, `products`, `cart_items`) implement *Upsert* operations (`WHEN MATCHED` / `WHEN NOT MATCHED`) paired with deterministic deduplication using window functions
* **Data Quality & Lineage Tracking:** Safe type casting (`TRY_CAST`), string standardization (`TRIM`, `LOWER`), null handling (`COALESCE`), and audit metadata columns (`_ingested_at`, `_bronze_loaded_at`, `_silver_updated_at`, `_gold_updated_at`) across every stage.
* **Dimensional Modeling (Gold Layer):**
  * `gold.dim_users`: Customer dimension containing demographic and geographic attributes.
  * `gold.dim_products`: Product catalog dimension with pricing, discounts, inventory stock, and ratings.
  * `gold.fact_sales`: Transactional fact table containing foreign keys and pre-calculated business metrics (`line_total`, `line_discounted_total`, `discount_amount`).

## Sample Analytical Query (Gold Layer)

```sql
SELECT 
    p.category,
    SUM(f.line_discounted_total) AS total_revenue,
    SUM(f.quantity) AS total_units_sold,
    COUNT(DISTINCT u.user_id) AS unique_buyers
FROM ecommerce_dev.gold.fact_sales AS f
LEFT JOIN ecommerce_dev.gold.dim_products AS p
    ON f.product_id = p.product_id
LEFT JOIN ecommerce_dev.gold.dim_users AS u
    ON f.user_id = u.user_id
WHERE p.category IS NOT NULL
GROUP BY p.category
ORDER BY total_revenue DESC
LIMIT 10;
```

---

## Execution Evidence (Databricks Workflows)

<img width="1711" height="839" alt="image" src="https://github.com/user-attachments/assets/6aa9bd8a-287f-4eed-9077-47c1a5685da6" />

---
