<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/f/ff/Snowflake_Logo.svg" alt="Snowflake" width="120"/>
</p>

<h1 align="center"><b>Getting Started with Snowflake Cortex</b></h1>

<p align="center">
  Learn how to use <b>Snowflake Cortex</b> for analysis and natural-language querying using
  built-in <code>SNOWFLAKE_SAMPLE_DATA</code> — no data loading required.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Built%20with-Snowflake-29B5E8?logo=snowflake&logoColor=white" />
  <img src="https://img.shields.io/badge/Cortex-AI%20SQL%20%26%20Analyst-success" />
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" />
</p>

---

## 📌 Overview

This repository is an **educational starter project** that demonstrates how to use
**Snowflake Cortex** for:

- 🧠 AI-powered analysis using **Cortex AI SQL functions**
- 💬 Natural language → SQL using **Cortex Analyst**
- 📊 Real analytics scenarios using **Snowflake’s built-in sample data**

All examples use the shared database:

```
SNOWFLAKE_SAMPLE_DATA.TPCH_SF1
```

This means you can start immediately — **no ingestion, no modeling, no setup overhead**.

---

## 🎯 What you’ll learn

- How to run **Cortex AI SQL functions** such as:
  - `COMPLETE`
  - `SUMMARIZE`
- How to generate analytical insights directly from SQL
- How to define a **semantic model (YAML)** for Cortex Analyst
- How Cortex Analyst converts **natural language questions into SQL**
- How to validate and interpret the generated SQL

---

## ✅ Prerequisites

- A Snowflake account with access to **Snowflake Cortex**
- Access to the shared database `SNOWFLAKE_SAMPLE_DATA`
- A virtual warehouse you can use for queries
- Snowsight access (recommended)

> ℹ️ `SNOWFLAKE_SAMPLE_DATA` is a read-only database provided by Snowflake and is available
> in most Snowflake accounts by default.

---

## ⚙️ Session setup (run once)

Snowflake does not automatically set database or schema context.
Before running the examples, set your session context:

```sql
USE WAREHOUSE <YOUR_WAREHOUSE>;
USE DATABASE SNOWFLAKE_SAMPLE_DATA;
USE SCHEMA TPCH_SF1;
```

---

## 🗂 Repository structure

```text
.
├── README.md
├── LICENSE
├── sql/
│   ├── 00_setup.sql
│   ├── 10_cortex_ai_sql.sql
│   └── 20_cortex_analyst_queries.sql
├── semantic_models/
│   └── tpch_orders.yaml
└── docs/
    └── screenshots/
```

---

## 🤖 **Part 1 — Cortex AI SQL (LLM functions)**

Snowflake Cortex provides AI capabilities directly inside SQL.

### Example: Summarize query results

```sql
WITH revenue_by_customer AS (
  SELECT
    c.c_name,
    SUM(o.o_totalprice) AS total_revenue
  FROM customer c
  JOIN orders o
    ON c.c_custkey = o.o_custkey
  GROUP BY 1
  ORDER BY total_revenue DESC
  LIMIT 10
)
SELECT SNOWFLAKE.CORTEX.SUMMARIZE(
  LISTAGG(
    c_name || ' generated revenue of ' || total_revenue,
    '; '
  )
) AS summary;
```

This query:
- Calculates top customers by revenue  
- Feeds the result into Cortex  
- Returns a natural-language summary  

---

### Example: Generate analytical insights

```sql
WITH metrics AS (
  SELECT
    AVG(o_totalprice) AS avg_order_value,
    COUNT(*) AS order_count
  FROM orders
)
SELECT SNOWFLAKE.CORTEX.COMPLETE(
  'llama3.1-8b',
  ARRAY_CONSTRUCT(
    'You are a data analyst.',
    'Generate 3 insights using these metrics:',
    'Average order value = ' || avg_order_value,
    'Order count = ' || order_count
  )
) AS insights
FROM metrics;
```

---

## 🤖 **Part 2 — Cortex Analyst (Natural language → SQL)**

Cortex Analyst allows business users to ask questions in natural language.
It relies on a **semantic model** defined in YAML.

### Semantic model

```yaml
name: tpch_orders
version: 1
description: Semantic model for TPCH_SF1 orders analytics

tables:
  - name: ORDERS
    fully_qualified_name: SNOWFLAKE_SAMPLE_DATA.TPCH_SF1.ORDERS
    description: Customer orders

    dimensions:
      - name: ORDER_DATE
        expr: O_ORDERDATE
        data_type: date

      - name: ORDER_STATUS
        expr: O_ORDERSTATUS
        data_type: text

    measures:
      - name: TOTAL_REVENUE
        expr: O_TOTALPRICE
        agg: sum
        data_type: number

      - name: ORDER_COUNT
        expr: O_ORDERKEY
        agg: count_distinct
        data_type: number
```

---

### Using Cortex Analyst

1. Upload the YAML file to a Snowflake stage  
2. Open **Snowsight → AI & ML → Cortex Analyst**  
3. Load the semantic model  
4. Ask questions such as:
   - “Total revenue by month”
   - “Top customers by total spend”
   - “Average order value trend over time”

Cortex Analyst will generate SQL, execute it, and return results you can validate.

---

## ❄️ Why use SNOWFLAKE_SAMPLE_DATA?

- ✅ No ingestion required  
- ✅ Consistent schema across accounts  
- ✅ Safe for demos and tutorials  
- ✅ Ideal for learning Cortex concepts  

This makes the repo easy to clone, easy to follow, and easy to reproduce.

---

## 📄 **License**

This project is licensed under the **MIT License**.  
See the LICENSE file for details.

---

## ⚠️ Disclaimer

Snowflake is a registered trademark of Snowflake Inc.  
This project is an independent, community-driven educational resource and is not affiliated with or endorsed by Snowflake.

---

## 🤝 Contributing

Contributions, improvements, and suggestions are welcome.  
Feel free to fork the repo and open a pull request.

---

Happy querying ❄️
