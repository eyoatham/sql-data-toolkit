# SQL Data Toolkit

A reusable SQL reference for data analysis, organised by the six phases of the data analysis process: **Ask → Prepare → Process → Analyze → Share → Act**.

Each file explains the steps of one phase, with copy-paste queries and a short description of every part, so it works for any project and any database.

All queries are written in **PostgreSQL**.

---

## Contents

| # | Phase | What it covers |
|---|---|---|
| 01 | [Ask](01_ask.md) | Exploring what tables and columns exist, checking the size, time period and scope of the data |
| 02 | [Prepare](02_prepare.md) | Creating tables, importing CSV files, first look at the data |
| 03 | [Process](03_process.md) | Fixing types, cleaning text, missing values, duplicates, new columns |
| 04 | [Analyze](04_analyze.md) | Aggregations, group comparisons, joins, window functions, trends |
| 05 | [Share](05_share.md) | Building summary tables and views, exporting results for Tableau or Excel |
| 06 | [Act](06_act.md) | Measuring results before and after, tracking KPIs, reusable queries |

---

## How to use it

1. Start a new project and follow the files **in order**, from 01 to 06
2. Copy the queries you need into your SQL editor
3. Replace the example names (`orders`, `sales`, `region`) with your own
4. Use only the steps your data needs: not every project needs every query

Every file follows the same layout:

```
Goal of the phase
  → Query
  → Table: Part | What it does
```

---

## Tools

| Tool | Used for |
|---|---|
| PostgreSQL | the database |
| pgAdmin or psql | running queries (pgAdmin = visual, psql = terminal) |
| VS Code (optional) | writing queries with an SQL extension |
| Tableau Public | dashboards from exported results |

---

## Quick syntax reminders

| Rule | Example |
|---|---|
| Text values in single quotes | `WHERE region = 'North'` |
| Double quotes only for names with capitals or spaces | `"Order Date"` |
| End each query with a semicolon | `SELECT * FROM orders;` |
| Comments | `-- this is a comment` |

---

## About

Built by **Eyoatham Shiferaw** as a personal reference from real projects. Updated as I learn new methods.

[GitHub](https://github.com/eyoatham) · [LinkedIn](https://www.linkedin.com/in/eyoatham-shiferaw)
