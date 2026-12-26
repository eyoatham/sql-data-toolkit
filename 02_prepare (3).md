# 02 · Prepare

**Goal:** get the data into PostgreSQL and understand its structure. Don't fix anything yet: just **note** problems for Process.

---

## 1. Create a database and a schema

```sql
CREATE DATABASE project_db;

CREATE SCHEMA raw;
CREATE SCHEMA clean;
```

| Part | What it does |
|---|---|
| `CREATE DATABASE name` | creates a new database (run once, then connect to it) |
| `CREATE SCHEMA raw` | a "folder" for the original data |
| `CREATE SCHEMA clean` | a "folder" for the cleaned data |

Keeping `raw` and `clean` apart means the original data is never changed.

---

## 2. Create a table

```sql
CREATE TABLE raw.orders (
  order_id     INTEGER,
  order_date   DATE,
  customer_id  INTEGER,
  region       TEXT,
  product      TEXT,
  quantity     INTEGER,
  price        NUMERIC(10, 2)
);
```

| Part | What it does |
|---|---|
| `CREATE TABLE schema.name (...)` | creates an empty table with these columns |
| `INTEGER` | whole numbers |
| `NUMERIC(10, 2)` | exact decimals: up to 10 digits, 2 after the point (good for money) |
| `TEXT` | text of any length |
| `DATE` / `TIMESTAMP` | date / date + time |
| `BOOLEAN` | true / false |

**Tip for messy files:** create every column as `TEXT` first, import, then convert types in Process. Imports then never fail on bad values.

---

## 3. Import a CSV file

```sql
COPY raw.orders
FROM 'C:/data/orders.csv'
WITH (FORMAT csv, HEADER true, DELIMITER ',');
```

| Part | What it does |
|---|---|
| `COPY table FROM 'path'` | loads a file into the table (the file must be on the database server) |
| `FORMAT csv` | the file is a CSV |
| `HEADER true` | skips the first row (column names) |
| `DELIMITER ','` | the separator between values |

**On your own computer**, use one of these instead:
- **psql:** `\copy raw.orders FROM 'C:/data/orders.csv' WITH (FORMAT csv, HEADER true);`
- **pgAdmin:** right-click the table → **Import/Export Data** → choose the file → turn on **Header**

Use forward slashes `/` in paths, even on Windows.

---

## 4. Combine tables

```sql
SELECT * FROM raw.orders_jan
UNION ALL
SELECT * FROM raw.orders_feb;

SELECT o.order_id, o.price, c.customer_name
FROM raw.orders AS o
LEFT JOIN raw.customers AS c
  ON o.customer_id = c.customer_id
LIMIT 10;
```

| Part | What it does |
|---|---|
| `UNION ALL` | stacks tables **on top of each other** (same columns, e.g. monthly files) |
| `UNION` | same, but removes duplicate rows (slower) |
| `JOIN ... ON` | joins tables **side by side** using a shared column (like VLOOKUP) |
| `LEFT JOIN` | keeps all rows from the first table, even without a match |
| `AS o` | a short name (alias) for the table |
| `o.price` | the `price` column from table `o` |

---

## 5. First look

```sql
SELECT * FROM raw.orders LIMIT 10;

SELECT COUNT(*) AS total_rows FROM raw.orders;

SELECT * FROM raw.orders ORDER BY RANDOM() LIMIT 10;
```

| Part | What it does |
|---|---|
| `LIMIT 10` | first 10 rows |
| `COUNT(*)` | number of rows |
| `ORDER BY RANDOM()` | random rows (a better picture than only the top) |

---

## 6. Understand the structure

```sql
SELECT
  COUNT(*)                      AS total_rows,
  COUNT(price)                  AS price_filled,
  COUNT(*) - COUNT(price)       AS price_missing,
  COUNT(DISTINCT region)        AS regions,
  MIN(price)                    AS min_price,
  MAX(price)                    AS max_price,
  ROUND(AVG(price), 2)          AS avg_price
FROM raw.orders;
```

| Part | What it does |
|---|---|
| `COUNT(*)` | all rows |
| `COUNT(col)` | rows where the column is **not** empty |
| `COUNT(*) - COUNT(col)` | number of empty cells in that column |
| `COUNT(DISTINCT col)` | number of different values |
| `MIN` / `MAX` | smallest / largest value (spot strange values like 0 or negatives) |
| `AVG(col)` | average |
| `ROUND(x, 2)` | rounds to 2 decimals |

```sql
SELECT region, COUNT(*) AS rows
FROM raw.orders
GROUP BY region
ORDER BY rows DESC;
```

| Part | What it does |
|---|---|
| `GROUP BY region` | one result row per region |
| `COUNT(*)` | how many rows each region has |
| `ORDER BY rows DESC` | biggest first (spot typos like "north" vs "North") |

---

## 7. Note problems for Process

Look for:
- Columns stored as `TEXT` that should be numbers or dates
- Empty cells (`price_missing` > 0)
- Strange min / max values
- Spelling variations in categories

```markdown
## Prepare
**Source:** where the data comes from (primary / secondary)
**Collected:** when and how
**Size:** rows × columns
**ROCCC:** Reliable · Original · Comprehensive · Current · Cited
**Issues to fix:** ...
```
