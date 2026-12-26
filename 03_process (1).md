# 03 · Process

**Goal:** fix the problems found in Prepare, so the data is clean and trustworthy. Never change the `raw` table: build a new table in the `clean` schema.

---

## 1. Work on a copy

```sql
CREATE TABLE clean.orders AS
SELECT * FROM raw.orders;
```

| Part | What it does |
|---|---|
| `CREATE TABLE new AS SELECT ...` | creates a new table from a query's result |
| `clean.orders` | the copy lives in the `clean` schema; `raw.orders` stays untouched |

**Safety net:** wrap risky changes in a transaction:
```sql
BEGIN;
-- your UPDATE / DELETE here
ROLLBACK;   -- undo   (or COMMIT; to keep)
```

| Part | What it does |
|---|---|
| `BEGIN` | starts a group of changes |
| `ROLLBACK` | cancels all changes since BEGIN |
| `COMMIT` | saves them permanently |

---

## 2. Fix column names

```sql
ALTER TABLE clean.orders RENAME COLUMN "Order Date" TO order_date;
```

| Part | What it does |
|---|---|
| `ALTER TABLE ... RENAME COLUMN a TO b` | renames a column |
| `"Order Date"` | double quotes for names with capitals or spaces |

Use lowercase names with `_`: no quotes needed later.

---

## 3. Fix data types

```sql
ALTER TABLE clean.orders
  ALTER COLUMN price TYPE NUMERIC(10, 2)
  USING NULLIF(REPLACE(price, ',', ''), '')::NUMERIC;

ALTER TABLE clean.orders
  ALTER COLUMN order_date TYPE DATE
  USING TO_DATE(order_date, 'MM/DD/YYYY');
```

| Part | What it does |
|---|---|
| `ALTER COLUMN col TYPE type` | changes a column's data type |
| `USING ...` | how to convert each value |
| `REPLACE(col, ',', '')` | removes commas: `'3,579'` → `'3579'` |
| `NULLIF(col, '')` | turns empty text `''` into NULL (empty) |
| `::NUMERIC` | converts to a number (same as `CAST(x AS NUMERIC)`) |
| `TO_DATE(text, 'MM/DD/YYYY')` | text → date, using the given format |

Date formats: `'YYYY-MM-DD'`, `'DD/MM/YYYY'`, `'MM/DD/YYYY'`.

---

## 4. Clean text

```sql
UPDATE clean.orders
SET region = INITCAP(TRIM(region));

SELECT DISTINCT region FROM clean.orders ORDER BY region;
```

| Part | What it does |
|---|---|
| `UPDATE table SET col = ...` | changes values in a column |
| `TRIM(col)` | removes spaces at the start/end |
| `LOWER()` / `UPPER()` / `INITCAP()` | lowercase / UPPERCASE / Title Case |
| `SELECT DISTINCT` | check: each value once, to spot typos |

---

## 5. Fix values

```sql
UPDATE clean.orders
SET region = 'North'
WHERE region IN ('Nth', 'N', 'north');

UPDATE clean.orders
SET status = CASE
  WHEN status = 'old_value_1' THEN 'new_value_1'
  WHEN status = 'old_value_2' THEN 'new_value_2'
  ELSE status
END;
```

| Part | What it does |
|---|---|
| `WHERE` | only changes rows that match (**always** use it with UPDATE) |
| `IN (...)` | matches any value in the list |
| `CASE WHEN ... THEN ... ELSE ... END` | if / then / otherwise (several replacements at once) |
| `ELSE status` | keeps other values as they are |

---

## 6. Handle missing values

```sql
SELECT COUNT(*) FROM clean.orders WHERE price IS NULL;

UPDATE clean.orders SET price = NULL WHERE price = 0;

DELETE FROM clean.orders WHERE order_id IS NULL;

SELECT COALESCE(region, 'Unknown') AS region FROM clean.orders;
```

| Part | What it does |
|---|---|
| `IS NULL` / `IS NOT NULL` | finds empty / filled cells (never use `= NULL`) |
| `SET price = NULL WHERE price = 0` | turns a fake 0 (meaning "no data") into empty, so it's skipped in averages |
| `DELETE FROM ... WHERE` | removes rows that match |
| `COALESCE(col, 'value')` | shows a replacement value when the cell is empty |

**Rule:** only fill or delete when you can explain why.

---

## 7. Remove duplicates

```sql
SELECT order_id, COUNT(*)
FROM clean.orders
GROUP BY order_id
HAVING COUNT(*) > 1;

DELETE FROM clean.orders
WHERE ctid IN (
  SELECT ctid
  FROM (
    SELECT ctid,
           ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY order_date) AS rn
    FROM clean.orders
  ) AS numbered
  WHERE rn > 1
);
```

| Part | What it does |
|---|---|
| `GROUP BY ... HAVING COUNT(*) > 1` | lists values that appear more than once |
| `HAVING` | a filter on grouped results (WHERE filters rows, HAVING filters groups) |
| `ROW_NUMBER() OVER (PARTITION BY id ...)` | numbers the rows 1, 2, 3… within each id |
| `rn > 1` | every copy after the first |
| `ctid` | PostgreSQL's hidden row address (identifies the exact row) |

Simpler, keeping one row per id when building the table:
```sql
CREATE TABLE clean.orders_unique AS
SELECT DISTINCT ON (order_id) *
FROM clean.orders
ORDER BY order_id, order_date;
```
`DISTINCT ON (col)` keeps the first row for each value (PostgreSQL only).

---

## 8. Remove or filter rows

```sql
DELETE FROM clean.orders WHERE price < 0;
DELETE FROM clean.orders WHERE region NOT IN ('North', 'South', 'East', 'West');
```

| Part | What it does |
|---|---|
| `DELETE FROM ... WHERE` | removes rows that match |
| `NOT IN (...)` | rows whose value is **not** in the list |

---

## 9. Create new columns

```sql
ALTER TABLE clean.orders ADD COLUMN total NUMERIC(12, 2);
UPDATE clean.orders SET total = price * quantity;

ALTER TABLE clean.orders ADD COLUMN price_group TEXT;
UPDATE clean.orders SET price_group = CASE
  WHEN price < 50 THEN 'Low'
  WHEN price < 200 THEN 'Medium'
  ELSE 'High'
END;

SELECT
  order_date,
  EXTRACT(YEAR FROM order_date)   AS year,
  EXTRACT(MONTH FROM order_date)  AS month,
  TO_CHAR(order_date, 'Day')      AS weekday,
  DATE_TRUNC('month', order_date) AS month_start
FROM clean.orders;
```

| Part | What it does |
|---|---|
| `ADD COLUMN name type` | adds an empty column |
| `SET total = price * quantity` | fills it with a calculation |
| `CASE WHEN ...` | puts values into groups (like IF in Excel) |
| `EXTRACT(YEAR FROM date)` | pulls out the year (also `MONTH`, `DAY`, `DOW`) |
| `TO_CHAR(date, 'Day')` | the weekday name |
| `DATE_TRUNC('month', date)` | the first day of the month (handy for grouping) |

---

## 10. Check the result

```sql
SELECT
  COUNT(*)                     AS total_rows,
  COUNT(*) - COUNT(price)      AS price_missing,
  COUNT(DISTINCT order_id)     AS unique_orders,
  MIN(price) AS min_price, MAX(price) AS max_price
FROM clean.orders;
```

`total_rows` = `unique_orders` → no duplicates left.

---

## Document it

```markdown
## Process
**Tools:** PostgreSQL
**Checks:** types, missing values, duplicates, label consistency
**Fixes:** ...
**Removed:** ... (and why)
**Output:** clean.orders (raw.orders unchanged)
```
