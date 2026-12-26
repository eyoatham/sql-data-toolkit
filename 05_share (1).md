# 05 · Share

**Goal:** turn the analysis into clean, ready-to-chart results. SQL doesn't draw charts: it **prepares the tables** that Tableau, Excel or Python turn into visuals. **One query = one chart = one finding.**

---

## 1. Make results readable

```sql
SELECT
  region                                        AS "Region",
  COUNT(*)                                      AS "Orders",
  ROUND(AVG(total), 2)                          AS "Average order",
  TO_CHAR(SUM(total), 'FM999,999,990')          AS "Revenue",
  ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 1) || '%' AS "Share"
FROM clean.orders
GROUP BY region
ORDER BY SUM(total) DESC;
```

| Part | What it does |
|---|---|
| `AS "Region"` | a readable column name (double quotes allow capitals and spaces) |
| `ROUND(x, 2)` | 2 decimals |
| `TO_CHAR(x, 'FM999,999,990')` | formats with thousands commas (`FM` removes extra spaces) |
| `\|\| '%'` | joins text: adds a % sign |
| `ORDER BY` | sorts the way the chart should read |

**Only format for final tables.** For data going to Tableau, keep numbers as numbers (no `TO_CHAR`, no `%` text).

---

## 2. One query per chart

```sql
-- Bar chart: compare groups
SELECT region, SUM(total) AS revenue
FROM clean.orders
GROUP BY region
ORDER BY revenue DESC;

-- Line chart: trend over time
SELECT DATE_TRUNC('month', order_date)::DATE AS month, SUM(total) AS revenue
FROM clean.orders
GROUP BY month
ORDER BY month;

-- Pie / donut: parts of a whole (2–4 groups)
SELECT category, COUNT(*) AS orders
FROM clean.orders
GROUP BY category;

-- Horizontal bar: top 10 ranking
SELECT product, SUM(total) AS revenue
FROM clean.orders
GROUP BY product
ORDER BY revenue DESC
LIMIT 10;
```

| Chart | Query shape |
|---|---|
| Bar | one category + one number, `GROUP BY` |
| Line | a date (by month/week) + one number, ordered by date |
| Pie / donut | one category + count (only 2–4 groups) |
| Ranking | `ORDER BY ... DESC LIMIT 10` |
| Scatter | two number columns, one row per item |
| Heatmap / table | two categories + one number |

---

## 3. KPI numbers (for the top of a dashboard)

```sql
SELECT
  COUNT(DISTINCT customer_id)                         AS customers,
  COUNT(*)                                            AS orders,
  SUM(total)                                          AS revenue,
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY total)  AS median_order
FROM clean.orders;
```

One row with the headline numbers.

---

## 4. Save results as a view

```sql
CREATE VIEW clean.v_revenue_by_region AS
SELECT region, SUM(total) AS revenue, COUNT(*) AS orders
FROM clean.orders
GROUP BY region;

SELECT * FROM clean.v_revenue_by_region;
```

| Part | What it does |
|---|---|
| `CREATE VIEW name AS SELECT ...` | saves the query under a name (no data copied) |
| `SELECT * FROM view` | runs it like a table; always shows the latest data |
| `CREATE OR REPLACE VIEW` | updates an existing view |
| `DROP VIEW name` | deletes it |

Name views `v_...` so you can tell them apart from tables.

```sql
CREATE MATERIALIZED VIEW clean.mv_monthly AS
SELECT DATE_TRUNC('month', order_date)::DATE AS month, SUM(total) AS revenue
FROM clean.orders
GROUP BY month;

REFRESH MATERIALIZED VIEW clean.mv_monthly;
```

| Part | What it does |
|---|---|
| `MATERIALIZED VIEW` | stores the result (fast for big data / dashboards) |
| `REFRESH ...` | recalculates it when the data changes |

---

## 5. Export results

```sql
COPY (SELECT * FROM clean.v_revenue_by_region)
TO 'C:/data/outputs/revenue_by_region.csv'
WITH (FORMAT csv, HEADER true);
```

| Part | What it does |
|---|---|
| `COPY (query) TO 'file'` | writes a query's result to a CSV (on the server) |
| `HEADER true` | adds the column names as the first row |

**On your own computer:**
- **psql:** `\copy (SELECT * FROM clean.v_revenue_by_region) TO 'C:/data/outputs/revenue.csv' WITH (FORMAT csv, HEADER true);`
- **pgAdmin:** run the query → click **Download as CSV** (the download icon above the results)

---

## 6. Connect Tableau directly to PostgreSQL

No export needed: Tableau reads the tables or views live.
1. Tableau → **Connect → To a Server → PostgreSQL**
2. Server: `localhost` · Port: `5432` · Database: `project_db` · your username and password
3. Pick the schema `clean`, then drag a **table or view** onto the canvas

**Tableau Public** can't connect to PostgreSQL: export to CSV instead (section 5).

---

## 7. Dashboard and report checklist

**Dashboard**
- 3–5 charts + 3–4 KPI numbers at the top
- Titles = findings, subtitles = what is measured
- One colour per group, the same on every chart

**Report (1 page)**
- Summary (2–3 sentences)
- Key findings (what + number + why it matters)
- Recommendations
- Limitations

```markdown
## Share
**Views created:** ...
**Exports:** ...
**Dashboard:** link or image
**Report:** summary, findings, recommendations, limitations
```
