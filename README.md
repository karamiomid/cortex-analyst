<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/f/ff/Snowflake_Logo.svg" alt="Snowflake" width="140" />
</p>

<h1 align="center">Cortex Starter: Analysis on SNOWFLAKE_SAMPLE_DATA</h1>

<p align="center">
  A hands-on starter repo to learn <b>Snowflake Cortex</b> (LLM functions + Cortex Analyst) using the built-in <code>SNOWFLAKE_SAMPLE_DATA</code> — no data loading required.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Snowflake-Cortex-29B5E8?logo=snowflake&logoColor=white" />
  <img src="https://img.shields.io/badge/Sample%20Data-SNOWFLAKE__SAMPLE__DATA-6c757d" />
  <img src="https://img.shields.io/badge/SQL-Ready-success" />
</p>

---

## What you’ll learn
- ✅ Use **Cortex AI SQL functions** (`COMPLETE`, `SUMMARIZE`, `TRANSLATE`, etc.) on real text and results
- ✅ Build a **Cortex Analyst** semantic model (YAML) over TPC-H tables
- ✅ Ask natural language questions → get generated SQL → run and validate results

---

## Prerequisites
- A Snowflake account with access to **Snowflake Cortex** features
- Access to the shared database **SNOWFLAKE_SAMPLE_DATA** (read-only)  
  Docs: Snowflake sample DB is provided as `SNOWFLAKE_SAMPLE_DATA`.  
- Optional: Snowsight access to Cortex Analyst UI / Streamlit in Snowflake

References:
- Sample DB: https://docs.snowflake.com/en/user-guide/sample-data-using
- Cortex AI SQL: https://docs.snowflake.com/en/user-guide/snowflake-cortex/aisql
- Cortex Analyst: https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst

---

## Quickstart (5 minutes)

### 1) Confirm sample data exists
```sql
SHOW DATABASES LIKE 'SNOWFLAKE_SAMPLE_DATA';

> Snowflake is a registered trademark of Snowflake Inc.
> This project is an independent, community-driven educational resource.
