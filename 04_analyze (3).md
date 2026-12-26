# 04 · Analyze

**Goal:** answer the research questions from Ask. The 10 steps are always the same; the queries change with the **type of question**.

---

## Step 1. Go back to the business task

No query. Re-read the business task: what must the analysis answer?

---

## Step 2. List the research questions

No query. Copy the questions from Ask and note which columns answer each one.

| Question type | Example | SQL tool |
|---|---|---|
| How many? | Orders per region? | `COUNT(*)` + `GROUP BY` |
| What is typical? | Usual order value? | `PERCENTILE_CONT(0.5)`, `AVG()` |
| Compare groups | Do regions differ in sales? | `GROUP BY` |
| Two categories | Region vs payment method? | `COUNT(*) FILTER (WHERE ...)` |
| Relationship | Price vs quantity? | `CORR()` |
| Ranking | Top 5 products? | `ORDER BY ... LIMIT`, `RANK()` |
| Trend | Sales by month? | `DATE_TRUNC()`, `LAG()` |

---

## Step 3. Decide metrics and dimensions

No query. Test: *"I want to see* **[metric]** *by* **[dimension]**."

| | Meaning | In SQL |
|---|---|---|
| **Metric** | a number you measure | inside `SUM()`, `AVG()`, `COUNT()` |
| **Dimension** | a category you group by | in `GROUP BY` |

---

## Step 4. Big picture (descriptive)

```sql
SELECT
  COUNT(*)                                             AS orders,
  ROUND(AVG(price), 2)                                 AS mean_price,
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY price)   AS median_price,
  MIN(price)                                           AS min_price,
  MAX(price)                                           AS max_price,
  ROUND(STDDEV(price), 2)                              AS std_price,
  PERCENTILE_CONT(0.25) WITHIN GROUP (ORDER BY price)  AS q1,
  PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY price)  AS q3
FROM clean.orders;
```

| Part | What it does |
|---|---|
| `AVG(col)` | the mean (pulled by outliers) |
| `PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY col)` | the **median** (PostgreSQL has no `MEDIAN()`) |
| `PERCENTILE_CONT(0.25)` / `(0.75)` | Q1 / Q3 |
| `STDDEV(col)` | how spread out the values are |

```sql
SELECT
  region,
  COUNT(*) AS orders,
  ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 1) AS pct
FROM clean.orders
GROUP BY region
ORDER BY orders DESC;

SELECT MODE() WITHIN GROUP (ORDER BY region) AS most_common_region
FROM clean.orders;
```

| Part | What it does |
|---|---|
| `GROUP BY region` + `COUNT(*)` | how many rows per value (like `value_counts()`) |
| `SUM(COUNT(*)) OVER ()` | the grand total across all groups (a window function) |
| `100.0 * ... / ...` | percentage (`100.0` avoids integer division) |
| `MODE() WITHIN GROUP` | the most common value |

---

## Step 5. Compare groups (segmentation)

```sql
SELECT *
FROM clean.orders
WHERE category IN ('A', 'B');

SELECT
  region,
  COUNT(*)                                            AS orders,
  ROUND(AVG(total), 2)                                AS avg_total,
  PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY total)  AS median_total,
  SUM(total)                                          AS revenue
FROM clean.orders
GROUP BY region
HAVING COUNT(*) >= 10
ORDER BY revenue DESC;
```

| Part | What it does |
|---|---|
| `WHERE ... IN (...)` | filters to one segment |
| `GROUP BY col` | one row per group |
| `HAVING COUNT(*) >= 10` | keeps only groups with enough rows |
| `ORDER BY ... DESC` | biggest first |

```sql
SELECT
  region,
  COUNT(*) FILTER (WHERE payment = 'card') AS card,
  COUNT(*) FILTER (WHERE payment = 'cash') AS cash
FROM clean.orders
GROUP BY region;

SELECT region, STRING_AGG(product, ', ' ORDER BY product) AS products
FROM clean.orders
GROUP BY region;
```

| Part | What it does |
|---|---|
| `COUNT(*) FILTER (WHERE ...)` | counts only matching rows (a crosstab of two categories) |
| `STRING_AGG(col, ', ')` | lists the values of each group on one line |

---

## Step 6. Distribution and outliers

```sql
SELECT order_id, price
FROM clean.orders
ORDER BY price DESC
LIMIT 5;

WITH stats AS (
  SELECT
    PERCENTILE_CONT(0.25) WITHIN GROUP (ORDER BY price) AS q1,
    PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY price) AS q3
  FROM clean.orders
)
SELECT o.order_id, o.price
FROM clean.orders AS o, stats AS s
WHERE o.price < s.q1 - 1.5 * (s.q3 - s.q1)
   OR o.price > s.q3 + 1.5 * (s.q3 - s.q1);
```

| Part | What it does |
|---|---|
| `ORDER BY ... DESC LIMIT 5` | the 5 highest values |
| `WITH name AS (...)` | a CTE: a temporary named result to reuse in the next query |
| IQR rule | outlier = below Q1 − 1.5×IQR or above Q3 + 1.5×IQR |

```sql
SELECT
  WIDTH_BUCKET(price, 0, 500, 10) AS bucket,
  COUNT(*) AS orders
FROM clean.orders
GROUP BY bucket
ORDER BY bucket;
```

| Part | What it does |
|---|---|
| `WIDTH_BUCKET(col, min, max, n)` | splits values into n equal ranges (a text histogram) |

**Keep or remove?** Remove only **errors**. Real extreme values stay: use medians and note them.

---

## Step 7. Trends

```sql
SELECT
  DATE_TRUNC('month', order_date)::DATE AS month,
  SUM(total) AS revenue
FROM clean.orders
GROUP BY month
ORDER BY month;

WITH monthly AS (
  SELECT DATE_TRUNC('month', order_date)::DATE AS month, SUM(total) AS revenue
  FROM clean.orders
  GROUP BY month
)
SELECT
  month,
  revenue,
  LAG(revenue) OVER (ORDER BY month) AS prev_month,
  ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month))
        / LAG(revenue) OVER (ORDER BY month), 1) AS growth_pct,
  SUM(revenue) OVER (ORDER BY month) AS running_total
FROM monthly;
```

| Part | What it does |
|---|---|
| `DATE_TRUNC('month', date)` | groups dates by month (`'week'`, `'quarter'`, `'year'`) |
| `::DATE` | shows it as a plain date |
| `LAG(col) OVER (ORDER BY ...)` | the value from the previous row (last month) |
| growth % | (this − last) / last × 100 |
| `SUM(col) OVER (ORDER BY ...)` | running (cumulative) total |

---

## Step 8. Relationships

```sql
SELECT ROUND(CORR(price, quantity)::NUMERIC, 2) AS correlation
FROM clean.orders;

SELECT
  region,
  ROUND(100.0 * COUNT(*) FILTER (WHERE payment = 'card') / COUNT(*), 1) AS pct_card
FROM clean.orders
GROUP BY region;
```

| Part | What it does |
|---|---|
| `CORR(x, y)` | Pearson correlation from −1 to +1 |
| `::NUMERIC` | needed so `ROUND` works on the result |
| `% FILTER / COUNT(*)` | share of each group with a feature (category vs category in %) |

**Ranking (who's on top in each group):**
```sql
SELECT *
FROM (
  SELECT
    region, product, SUM(total) AS revenue,
    RANK() OVER (PARTITION BY region ORDER BY SUM(total) DESC) AS rnk
  FROM clean.orders
  GROUP BY region, product
) AS ranked
WHERE rnk <= 3;
```

| Part | What it does |
|---|---|
| `RANK() OVER (...)` | numbers rows by rank (ties share a rank) |
| `PARTITION BY region` | restarts the ranking for each region |
| `WHERE rnk <= 3` | top 3 per region |

**Joining tables for analysis:**
```sql
SELECT c.segment, ROUND(AVG(o.total), 2) AS avg_order
FROM clean.orders AS o
JOIN clean.customers AS c ON o.customer_id = c.customer_id
GROUP BY c.segment;
```

| Part | What it does |
|---|---|
| `JOIN ... ON` | combines tables on a shared column (only matching rows) |

---

## Step 9. Are the differences real?

PostgreSQL has no built-in statistical tests (Mann-Whitney, Kruskal-Wallis, Chi-square).
**Do this step in Python** (see `python-data-toolkit`, Analyze, Step 9):

```sql
COPY (SELECT region, total FROM clean.orders) TO 'C:/data/for_tests.csv' WITH (FORMAT csv, HEADER true);
```

In psql use `\copy (...) TO 'file.csv' WITH (FORMAT csv, HEADER true);`, or in pgAdmin run the query and click **Download as CSV**.

**p < 0.05** → real · **p ≥ 0.05** → could be chance

---

## Step 10. Turn numbers into findings

No query. Formula: **what you found + the number + why it matters**

- ❌ "Median sales in region A: 120."
- ✅ "Region A sells the most (median 120, vs 80 elsewhere), so it should get more stock."

Mark each finding: ✅ significant · ⚠️ pattern only.

```markdown
## Analyze
**Key findings:**
1. ...
2. ...
```
