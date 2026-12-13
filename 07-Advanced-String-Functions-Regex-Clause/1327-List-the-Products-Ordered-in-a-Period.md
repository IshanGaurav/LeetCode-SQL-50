# 1327. List the Products Ordered in a Period

## Problem Link

[LeetCode - List the Products Ordered in a Period](https://leetcode.com/problems/list-the-products-ordered-in-a-period/)

**Difficulty:** Easy

**SQL Concepts:** INNER JOIN, LEFT JOIN, SUM(), GROUP BY, HAVING, WHERE, EXTRACT(), YEAR(), MONTH(), DATE_FORMAT(), BETWEEN, Date Ranges, Conditional Aggregation, Primary Keys, Foreign Keys, Functional Dependency, ONLY_FULL_GROUP_BY, Sargability, Composite Indexes, Query Optimization

## Problem Understanding

We are given two tables.

### Products

| Column           | Data Type |
|------------------|-----------|
| product_id       | int       |
| product_name     | varchar   |
| product_category | varchar   |

- product_id uniquely identifies each product.
- product_name represents its descriptive name.
- product_category represents its category.

### Orders

| Column     | Data Type |
|------------|-----------|
| product_id | int       |
| order_date | date      |
| unit       | int       |

- product_id references Products.product_id.
- order_date represents the date of an order.
- unit represents the quantity ordered.
- Duplicate order records may exist.

We need to retrieve products whose total ordered
quantity during February 2020 is at least 100.

The required output columns are:

- product_name
- unit

The result can be returned in any order.

## Database Relationships

```mermaid
erDiagram
    Products ||--o{ Orders : receives

    Products {
        int product_id PK
        varchar product_name
        varchar product_category
    }

    Orders {
        int product_id FK
        date order_date
        int unit
    }
```

Products and Orders have a one-to-many relationship.

One product may appear in multiple order records.

Each order references a product.

## Intuition

The problem requires identifying products based on
their total quantity ordered during a particular month.

Consider a product having these orders:

| order_date | unit |
|------------|------|
| 2020-01-25 | 40   |
| 2020-02-01 | 30   |
| 2020-02-15 | 50   |
| 2020-02-29 | 20   |
| 2020-03-01 | 60   |

Only February orders should contribute.

The qualifying quantities are:

30, 50, 20

Total February quantity:

30 + 50 + 20 = 100

The product qualifies because its total is
greater than or equal to 100.

The January and March orders must not contribute.

Therefore, the problem can be divided into four
main operations:

1. Join Products and Orders.
2. Filter orders belonging to February 2020.
3. Calculate total ordered units per product.
4. Retain products whose total is at least 100.

### Step 1: Join Both Tables

```sql
FROM Products p
JOIN Orders o
    ON p.product_id = o.product_id
```

Orders contains product IDs but not product names.

Joining Products provides the required descriptive
information.

### Step 2: Filter February 2020 Orders

The original solution uses:

```sql
WHERE EXTRACT(YEAR_MONTH FROM o.order_date) = 202002
```

EXTRACT(YEAR_MONTH) combines the year and month
into a numerical value.

For example:

2020-02-15 becomes 202002.

### Step 3: Calculate Total Quantity

```sql
SUM(o.unit)
```

We need to add quantities rather than count
the number of order records.

### Step 4: Apply the Minimum Quantity Condition

```sql
HAVING SUM(o.unit) >= 100
```

HAVING filters groups after their aggregate
values have been calculated.

## Observations

- The required month is February 2020.
- Orders outside February must be excluded.
- The year matters as well as the month.
- February 2020 contains 29 days.
- Every product must be aggregated independently.
- Product IDs uniquely identify products.
- Product names are not explicitly guaranteed unique.
- SUM(unit) measures total ordered quantity.
- COUNT(*) measures order-record frequency instead.
- Individual orders do not need to contain 100 units.
- Multiple smaller orders can collectively qualify.
- Exactly 100 units satisfies the requirement.
- Duplicate order records must contribute to SUM().
- SUM(DISTINCT unit) would incorrectly eliminate equal quantities.
- WHERE filters individual order records.
- HAVING filters product-level totals.
- Filtering must occur before aggregation.
- The LEFT JOIN in the original query behaves like
  an INNER JOIN because of the date predicate in WHERE.
- A half-open date range is generally more index-friendly.
- No final ORDER BY is required.
- No window function is necessary.
- Pre-aggregating Orders before joining is also possible.

## Approach

1. Access Products using alias p.
2. Access Orders using alias o.
3. Match their product_id columns.
4. Restrict order_date to February 2020.
5. Group the remaining records by product identity.
6. Calculate SUM(o.unit) for each product.
7. Apply HAVING SUM(o.unit) >= 100.
8. Return product_name and the total quantity as unit.

## Dry Run

### Custom Example: Products

| product_id | product_name | product_category |
|------------|--------------|------------------|
| 1          | Laptop       | Electronics      |
| 2          | Mouse        | Electronics      |
| 3          | Notebook     | Stationery       |
| 4          | Keyboard     | Electronics      |
| 5          | Pen          | Stationery       |

### Orders

| product_id | order_date | unit |
|------------|------------|------|
| 1          | 2020-01-25 | 40   |
| 1          | 2020-02-01 | 30   |
| 1          | 2020-02-15 | 50   |
| 1          | 2020-02-29 | 20   |
| 1          | 2020-03-01 | 60   |
| 2          | 2020-02-05 | 40   |
| 2          | 2020-02-10 | 50   |
| 3          | 2020-02-12 | 60   |
| 3          | 2020-02-12 | 60   |
| 4          | 2020-03-02 | 150  |
| 5          | 2019-02-10 | 200  |

This example covers:

- Orders outside the required month.
- Orders on February 29.
- Exactly 100 units.
- Duplicate order records.
- Products below the threshold.
- February orders belonging to a different year.

### Step 1: Join Products and Orders

```sql
FROM Products p
JOIN Orders o
    ON p.product_id = o.product_id
```

The join associates every order with its product name.

### Step 2: Apply EXTRACT(YEAR_MONTH)

```sql
EXTRACT(YEAR_MONTH FROM o.order_date)
```

| order_date | Extracted Value |
|------------|-----------------|
| 2020-01-25 | 202001          |
| 2020-02-01 | 202002          |
| 2020-02-29 | 202002          |
| 2020-03-01 | 202003          |
| 2019-02-10 | 201902          |

Only records whose extracted value is 202002 qualify.

### Step 3: Apply WHERE

```sql
WHERE EXTRACT(YEAR_MONTH FROM o.order_date) = 202002
```

Remaining records:

| product_id | product_name | order_date | unit |
|------------|--------------|------------|------|
| 1          | Laptop       | 2020-02-01 | 30   |
| 1          | Laptop       | 2020-02-15 | 50   |
| 1          | Laptop       | 2020-02-29 | 20   |
| 2          | Mouse        | 2020-02-05 | 40   |
| 2          | Mouse        | 2020-02-10 | 50   |
| 3          | Notebook     | 2020-02-12 | 60   |
| 3          | Notebook     | 2020-02-12 | 60   |

Keyboard and Pen have no qualifying orders.

### Step 4: Group by Product

```sql
GROUP BY p.product_id, p.product_name
```

| Product  | February Quantities |
|----------|---------------------|
| Laptop   | 30, 50, 20          |
| Mouse    | 40, 50              |
| Notebook | 60, 60              |

### Step 5: Calculate SUM(unit)

| product_name | Calculation  | Total |
|--------------|--------------|-------|
| Laptop       | 30 + 50 + 20 | 100   |
| Mouse        | 40 + 50      | 90    |
| Notebook     | 60 + 60      | 120   |

Both identical Notebook orders must contribute.

They represent separate input records according
to the supplied problem schema.

### Step 6: Apply HAVING

```sql
HAVING SUM(o.unit) >= 100
```

| product_name | Total | Qualifies? |
|--------------|-------|------------|
| Laptop       | 100   | Yes        |
| Mouse        | 90    | No         |
| Notebook     | 120   | Yes        |

### Final Output

| product_name | unit |
|--------------|------|
| Laptop       | 100  |
| Notebook     | 120  |

## Original SQL Solution

```sql
# Write your MySQL query statement below

-- Retrieve product names and total ordered quantities
select p.product_name, sum(o.unit) as unit

from products p

-- Associate orders with their products
left join orders o
on p.product_id = o.product_id

-- Restrict orders to February 2020
where extract(year_month from o.order_date) = 202002

-- Aggregate independently for each product
group by o.product_id

-- Include products with at least 100 units
having sum(o.unit) >=100
```

The original SQL logic has been preserved.

The aggregation and filtering approach is correct.

INNER JOIN, explicit grouping columns and a date
range can improve clarity and portability.

The official table names are Products and Orders.
Exact capitalization is preferable on case-sensitive
MySQL installations.

## Recommended SQL Solution

```sql
SELECT p.product_name,
       SUM(o.unit) AS unit
FROM Products p
INNER JOIN Orders o
    ON p.product_id = o.product_id

-- Include the complete month of February
WHERE o.order_date >= '2020-02-01'
  AND o.order_date < '2020-03-01'

-- Aggregate by unique product identity
GROUP BY p.product_id, p.product_name

-- Filter the calculated product totals
HAVING SUM(o.unit) >= 100;
```

### Improvements

- INNER JOIN directly expresses the required relationship.
- The date range includes the entire month.
- The date column is not wrapped in a function.
- Grouping explicitly includes the selected product name.
- Product identity is preserved even when names repeat.
- The original aggregation algorithm remains unchanged.

## Important Concept 1: INNER JOIN

INNER JOIN returns matching records from both tables.

```sql
SELECT p.product_name,
       o.order_date,
       o.unit
FROM Products p
INNER JOIN Orders o
    ON p.product_id = o.product_id;
```

Products without matching orders do not appear.

This is appropriate because a product without
February orders cannot reach the required threshold.

## Important Concept 2: LEFT JOIN

LEFT JOIN preserves every record from the left table.

```sql
SELECT p.product_name,
       o.order_date,
       o.unit
FROM Products p
LEFT JOIN Orders o
    ON p.product_id = o.product_id;
```

For a product without orders, the columns
from Orders become NULL.

Example:

| product_name | order_date | unit |
|--------------|------------|------|
| Laptop       | 2020-02-01 | 30   |
| Keyboard     | NULL       | NULL |

LEFT JOIN is especially useful when the requirement
includes products having zero orders.

The original problem does not require such products.

## Important Concept 3: How WHERE Changes LEFT JOIN

The original solution uses:

```sql
LEFT JOIN Orders o
    ON p.product_id = o.product_id
WHERE EXTRACT(YEAR_MONTH FROM o.order_date) = 202002
```

For an unmatched product:

o.order_date = NULL

Therefore:

EXTRACT(YEAR_MONTH FROM NULL) = NULL

Comparing NULL with 202002 produces UNKNOWN.

WHERE retains only rows satisfying TRUE.

Consequently, unmatched products are removed.

The LEFT JOIN behaves logically like an INNER JOIN
for this particular query.

This is called a null-rejecting predicate.

MySQL may simplify the outer join into an inner
join during optimization.

Therefore, replacing LEFT JOIN with INNER JOIN
improves clarity but does not necessarily produce
a different physical execution plan.

## Important Concept 4: ON vs WHERE

The placement of a predicate matters for outer joins.

### Date Filter in WHERE

```sql
SELECT p.product_name,
       o.unit
FROM Products p
LEFT JOIN Orders o
    ON p.product_id = o.product_id
WHERE o.order_date >= '2020-02-01'
  AND o.order_date < '2020-03-01';
```

Products without February orders are excluded.

### Date Filter in ON

```sql
SELECT p.product_name,
       o.unit
FROM Products p
LEFT JOIN Orders o
    ON p.product_id = o.product_id
   AND o.order_date >= '2020-02-01'
   AND o.order_date < '2020-03-01';
```

Products without February orders are preserved,
with NULL values for the Orders columns.

This distinction is important when generating
reports that must include zero-order products.

For INNER JOIN, moving an equivalent filtering
predicate between ON and WHERE generally preserves
the logical result.

## Important Concept 5: EXTRACT()

EXTRACT() retrieves a specified component
from a date or time value.

General syntax:

```sql
EXTRACT(component FROM date_value)
```

Examples:

```sql
SELECT EXTRACT(YEAR FROM '2020-02-15');
-- 2020

SELECT EXTRACT(MONTH FROM '2020-02-15');
-- 2

SELECT EXTRACT(DAY FROM '2020-02-15');
-- 15

SELECT EXTRACT(YEAR_MONTH FROM '2020-02-15');
-- 202002
```

The original query uses YEAR_MONTH because
both the year and month must match.

This is a concise MySQL-specific solution.

## Important Concept 6: YEAR() and MONTH()

The date filter can also be expressed using:

```sql
WHERE YEAR(o.order_date) = 2020
  AND MONTH(o.order_date) = 2
```

Both conditions are necessary.

Using only:

```sql
WHERE MONTH(o.order_date) = 2
```

would also include February orders from
2019, 2021 and other years.

The problem specifies February 2020.

## Important Concept 7: DATE_FORMAT()

MySQL DATE_FORMAT() converts a date
into a formatted string.

```sql
SELECT DATE_FORMAT('2020-02-15', '%Y-%m');
-- 2020-02
```

An alternative filter is:

```sql
WHERE DATE_FORMAT(o.order_date, '%Y-%m') = '2020-02'
```

Here:

- %Y represents a four-digit year.
- %m represents a two-digit month.

This formulation is readable but applies
a function to every candidate date.

An ordinary index on order_date is generally
better aligned with a direct date-range predicate.

## Important Concept 8: BETWEEN

BETWEEN performs an inclusive range comparison.

```sql
WHERE o.order_date BETWEEN
      '2020-02-01' AND '2020-02-29'
```

This is correct for the original DATE column.

It includes both boundary dates.

However, if order_date is changed to DATETIME,
the upper boundary may be interpreted as:

2020-02-29 00:00:00

An order placed later on February 29 could
then be excluded incorrectly.

For datetime-based reporting, half-open
intervals are generally safer.

## Important Concept 9: Half-Open Date Intervals

A half-open interval includes its starting
boundary but excludes its ending boundary.

For February 2020:

[2020-02-01, 2020-03-01)

SQL implementation:

```sql
WHERE o.order_date >= '2020-02-01'
  AND o.order_date < '2020-03-01'
```

This includes:

- February 1.
- February 15.
- February 28.
- February 29.
- Every time on February 29 for DATETIME columns.

It excludes:

- January 31.
- March 1.
- All later dates.

### Why This Pattern Is Useful

- No need to calculate the last day of the month.
- Handles leap years naturally.
- Supports DATE and DATETIME values.
- Avoids end-of-day precision problems.
- Adjacent reporting periods do not overlap.
- May support ordinary index-range access.

This is a widely useful production date-filtering pattern.

## Important Concept 10: Leap Years

A Gregorian calendar year is a leap year if:

- It is divisible by 400, or
- It is divisible by 4 but not divisible by 100.

Examples:

| Year | Leap Year? |
|------|------------|
| 1900 | No         |
| 2000 | Yes        |
| 2020 | Yes        |
| 2024 | Yes        |
| 2100 | No         |

February 2020 has 29 days.

Using an upper boundary of March 1 avoids
manually determining February's final date.

## Important Concept 11: SUM() vs COUNT()

Consider the following orders:

| product_id | unit |
|------------|------|
| 1          | 30   |
| 1          | 40   |
| 1          | 50   |

COUNT(*) returns 3.

SUM(unit) returns 120.

The problem asks for ordered units rather
than the number of order records.

### Comparison

| Expression | Meaning |
|------------|---------|
| COUNT(*) | Number of order records |
| COUNT(unit) | Number of non-NULL quantities |
| SUM(unit) | Total quantity |
| AVG(unit) | Average quantity per non-NULL record |
| MAX(unit) | Largest individual order quantity |

Only SUM(unit) satisfies the original requirement.

## Important Concept 12: Why SUM(DISTINCT) Is Incorrect

Consider two orders:

| product_id | order_date | unit |
|------------|------------|------|
| 3          | 2020-02-12 | 60   |
| 3          | 2020-02-12 | 60   |

Correct total:

60 + 60 = 120

However:

```sql
SUM(DISTINCT unit)
```

returns 60.

DISTINCT removes repeated quantity values,
not necessarily duplicate business events.

Two legitimate orders may contain exactly
the same number of units.

Every input order record must contribute
to the original aggregation.

## Important Concept 13: WHERE vs HAVING

WHERE filters individual rows before grouping.

HAVING filters groups after aggregation.

In this problem:

```sql
WHERE o.order_date >= '2020-02-01'
  AND o.order_date < '2020-03-01'
```

determines which orders contribute.

```sql
HAVING SUM(o.unit) >= 100
```

determines which product totals qualify.

### Common Incorrect Formulation

```sql
WHERE o.unit >= 100
```

This filters individual orders.

Suppose a product has two orders:

60 and 50

Total = 110

Both individual orders are below 100.

Filtering them before aggregation would
incorrectly exclude the product.

The threshold must be applied to the group total.

## Important Concept 14: Functional Dependency

An attribute Y is functionally dependent
on attribute X when every value of X determines
exactly one corresponding value of Y.

The Products primary key provides:

product_id -> product_name

product_id -> product_category

For example:

| product_id | product_name |
|------------|--------------|
| 1          | Laptop       |
| 2          | Mouse        |

Knowing product_id determines product_name.

The original query groups by o.product_id
while selecting p.product_name.

For the matching joined records:

o.product_id = p.product_id

Consequently, the grouped product ID determines
the product name.

Modern MySQL supports functional-dependency
detection for suitable grouped queries.

The original expression can therefore be valid
under ONLY_FULL_GROUP_BY when the relevant
dependency is recognized.

It is not automatically incorrect merely because
product_name is absent from GROUP BY.

## Important Concept 15: ONLY_FULL_GROUP_BY

MySQL's ONLY_FULL_GROUP_BY mode prevents
ambiguous grouped queries.

For example:

```sql
SELECT product_category,
       product_name,
       COUNT(*)
FROM Products
GROUP BY product_category;
```

Multiple products may belong to one category.

Therefore, product_category does not necessarily
determine one product_name.

Selecting an arbitrary product_name would
be ambiguous.

For the original problem, the product ID
does determine the corresponding name.

Nevertheless, this explicit grouping is
clear and portable:

```sql
GROUP BY p.product_id, p.product_name
```

It avoids depending on cross-table functional
dependency inference.

Do not disable ONLY_FULL_GROUP_BY merely to
make an ambiguous query execute.

## Important Concept 16: Why Grouping by Product Name Alone Is Risky

Consider:

| product_id | product_name |
|------------|--------------|
| 1          | Notebook     |
| 2          | Notebook     |

Their February order totals are:

| product_id | Total |
|------------|-------|
| 1          | 60    |
| 2          | 50    |

Grouping only by product_name produces:

Notebook = 110

This incorrectly combines two different products.

Neither product individually reaches 100 units.

Grouping by product_id preserves their identities.

The name is a descriptive attribute,
not necessarily a unique identifier.

## Alternative Approach 1: Pre-Aggregate Orders

```sql
SELECT p.product_name,
       monthly_orders.unit
FROM Products p
JOIN (
    SELECT product_id,
           SUM(unit) AS unit
    FROM Orders
    WHERE order_date >= '2020-02-01'
      AND order_date < '2020-03-01'
    GROUP BY product_id
    HAVING SUM(unit) >= 100
) AS monthly_orders
    ON p.product_id = monthly_orders.product_id;
```

### Intuition

We do not need product names to calculate
monthly order totals.

First aggregate Orders independently.

Using the dry-run example:

| product_id | unit |
|------------|------|
| 1          | 100  |
| 3          | 120  |

Only two qualifying product records remain.

Join these records with Products to retrieve
their names.

### Advantages

- Separates numerical aggregation from description lookup.
- Avoids grouping descriptive columns.
- Can reduce the number of records entering the join.
- Preserves product identity.
- Makes functional-dependency inference unnecessary.

Actual performance depends on the optimizer.

## Alternative Approach 2: Common Table Expression

```sql
WITH february_orders AS (
    SELECT product_id,
           SUM(unit) AS total_units
    FROM Orders
    WHERE order_date >= '2020-02-01'
      AND order_date < '2020-03-01'
    GROUP BY product_id
    HAVING SUM(unit) >= 100
)
SELECT p.product_name,
       f.total_units AS unit
FROM february_orders f
JOIN Products p
    ON f.product_id = p.product_id;
```

The CTE makes the two logical stages explicit:

1. Calculate qualifying product totals.
2. Retrieve the product descriptions.

This requires MySQL 8.0 or later.

## Alternative Approach 3: YEAR() and MONTH()

```sql
SELECT p.product_name,
       SUM(o.unit) AS unit
FROM Products p
JOIN Orders o
    ON p.product_id = o.product_id
WHERE YEAR(o.order_date) = 2020
  AND MONTH(o.order_date) = 2
GROUP BY p.product_id, p.product_name
HAVING SUM(o.unit) >= 100;
```

This is logically equivalent to EXTRACT(YEAR_MONTH).

Both date components are checked independently.

The limitation is that functions are applied
to the date column.

## Alternative Approach 4: DATE_FORMAT()

```sql
SELECT p.product_name,
       SUM(o.unit) AS unit
FROM Products p
JOIN Orders o
    ON p.product_id = o.product_id
WHERE DATE_FORMAT(o.order_date, '%Y-%m') = '2020-02'
GROUP BY p.product_id, p.product_name
HAVING SUM(o.unit) >= 100;
```

This converts each candidate date into a
year-month string before comparison.

It is correct but may be less index-friendly
than a direct date range.

## Alternative Approach 5: Conditional Aggregation

```sql
SELECT p.product_name,
       SUM(
           CASE
               WHEN o.order_date >= '2020-02-01'
                AND o.order_date < '2020-03-01'
               THEN COALESCE(o.unit, 0)
               ELSE 0
           END
       ) AS unit
FROM Products p
LEFT JOIN Orders o
    ON p.product_id = o.product_id
GROUP BY p.product_id, p.product_name
HAVING unit >= 100;
```

### Intuition

Instead of removing orders outside February,
assign them a contribution of zero.

For orders inside February, contribute unit.

Example:

| order_date | unit | Contribution |
|------------|------|--------------|
| 2020-01-25 | 40   | 0            |
| 2020-02-01 | 30   | 30           |
| 2020-02-15 | 50   | 50           |
| 2020-02-29 | 20   | 20           |
| 2020-03-01 | 60   | 0            |

Total contribution = 100.

MySQL permits SELECT aliases in HAVING.

Other databases may require repeating the
aggregate expression or using an outer query.

Conditional aggregation is particularly useful
when several time periods must be summarized
in the same report.

For a single month, filtering in WHERE is
generally simpler and can process fewer records.

## Alternative Approach 6: Correlated Subquery

```sql
SELECT product_name,
       unit
FROM (
    SELECT p.product_name,
           (
               SELECT SUM(o.unit)
               FROM Orders o
               WHERE o.product_id = p.product_id
                 AND o.order_date >= '2020-02-01'
                 AND o.order_date < '2020-03-01'
           ) AS unit
    FROM Products p
) AS product_totals
WHERE unit >= 100;
```

The inner scalar subquery calculates the
February quantity for one product.

It references p.product_id from the outer query,
making it correlated.

A product with no matching orders receives NULL.

The outer WHERE excludes that product.

This formulation is correct but may perform
repeated product-specific lookups.

A composite index on (product_id, order_date)
may help this access pattern.

## Comparison of Approaches

| Approach | Main Advantage | Limitation |
|----------|----------------|------------|
| Original EXTRACT | Concise month filtering | Function on date column |
| INNER JOIN + date range | Clear and index-friendly | Explicit boundaries |
| Pre-aggregate Orders | Smaller qualifying join input | Additional query stage |
| CTE | Separates logical operations | Requires MySQL 8.0+ |
| YEAR + MONTH | Easy to understand | Functions on date column |
| DATE_FORMAT | Readable year-month expression | String conversion |
| Conditional aggregation | Supports multiple periods | May process unrelated orders |
| Correlated subquery | Direct product-specific calculation | Potentially repeated lookups |

The recommended solution uses INNER JOIN and
a half-open date range.

Pre-aggregating Orders is another strong
formulation, especially for analytical workloads.

## Common Incorrect Approaches

### 1. Using COUNT(*) Instead of SUM(unit)

Counts order records rather than ordered units.

### 2. Checking Individual Order Quantities

```sql
WHERE o.unit >= 100
```

Misses products that collectively reach 100 units
through multiple smaller orders.

### 3. Using HAVING SUM(unit) > 100

Excludes products having exactly 100 units.

The correct comparison is >= 100.

### 4. Checking Only MONTH(order_date)

Includes February orders from other years.

Both year and month must match.

### 5. Using February 28 as the Final Date

February 2020 has 29 days.

Orders on February 29 would be excluded.

### 6. Including March 1

```sql
WHERE order_date BETWEEN
      '2020-02-01' AND '2020-03-01'
```

BETWEEN includes its upper boundary.

March 1 must not contribute.

### 7. Using SUM(DISTINCT unit)

Eliminates legitimate repeated quantity values.

### 8. Deduplicating Orders Without a Business Rule

The original schema permits duplicate rows.

Removing them changes the total quantity.

### 9. Grouping by Product Name Alone

Different products sharing the same name
may be incorrectly combined.

### 10. Grouping by Product and Order Date

Produces daily product totals rather
than complete monthly product totals.

### 11. Omitting the Date Filter

Calculates lifetime order totals instead
of February totals.

### 12. Using WHERE SUM(unit) >= 100

Aggregate values cannot be filtered directly
using WHERE at the same grouping level.

Use HAVING.

### 13. Joining on Product Name

Orders does not contain product_name.

The relationship is established by product_id.

### 14. Assuming LEFT JOIN Always Preserves Every Product

A null-rejecting predicate in WHERE can
remove unmatched left-side records.

### 15. Comparing EXTRACT(YEAR_MONTH) With 20202

February 2020 is represented as 202002.

The month portion occupies two digits.

## Logical Query Execution Order

The original query conceptually performs:

1. FROM: Access Products and Orders.
2. ON: Match product IDs.
3. JOIN: Construct matching records.
4. WHERE: Retain February 2020 orders.
5. GROUP BY: Create one group per product.
6. SUM(): Calculate total ordered units.
7. HAVING: Retain groups with at least 100 units.
8. SELECT: Return product_name and unit.

The physical execution order may differ
because of optimizer transformations.

For example, MySQL may push the date predicate
closer to the Orders table access operation.

## Mathematical Proof of Correctness

Let O(p) be the collection of all order
records referencing product p.

Define F(p) as the collection of those records
whose dates belong to February 2020.

The required monthly total is:

T(p) = SUM of o.unit for every o in F(p)

### Step 1: Correctness of the JOIN

The equality:

p.product_id = o.product_id

associates every matching order with its
corresponding product.

Because Products.product_id is unique,
an order matches at most one product record.

The join does not multiply an order through
multiple matching product descriptions.

### Step 2: Correctness of the Date Filter

The predicate:

EXTRACT(YEAR_MONTH FROM order_date) = 202002

retains precisely the non-NULL dates
belonging to February 2020.

The recommended half-open date range
expresses the same period.

Therefore, only F(p) contributes.

### Step 3: Correctness of GROUP BY and SUM()

Grouping by product identity collects all
qualifying orders for each product.

SUM(unit) calculates T(p).

Repeated order quantities remain separate
contributions to the total.

### Step 4: Correctness of HAVING

HAVING SUM(unit) >= 100 retains precisely
the products for which T(p) is at least 100.

### Conclusion

The query returns the product name and
monthly ordered quantity for exactly the
products satisfying the required threshold.

Hence, the aggregation and filtering
algorithm is correct.

## Complexity Analysis

Let:

- P = Number of products.
- N = Total number of order records.
- M = Number of February 2020 orders.
- G = Number of distinct products ordered in February.
- R = Number of qualifying products.

### Date Filtering

Without a useful date index, the database
may scan N order records.

Possible time complexity:

O(N)

A suitable B-tree index may allow a range
scan over the relevant month.

An illustrative indexed retrieval cost is:

O(log N + M)

Actual storage-engine and page-access costs
must also be considered.

### JOIN

With an efficient hash-based lookup model,
joining qualifying orders with Products
may require expected O(P + M) work.

With indexed product lookups, each matching
order may require a primary-key lookup.

### Grouping and Aggregation

Using efficient hash-based aggregation:

Expected processing: O(M)

Group storage: O(G)

Sort-based grouping may require
O(M log M) comparisons.

### HAVING

Inspect the aggregated product totals.

Time: O(G)

### Overall Illustrative Complexity

Under full order scanning and efficient
hash-based join and aggregation:

Expected O(N + P)

Conceptual group storage:

O(G)

Additional join lookup structures,
sorting and intermediate materialization
may require more memory.

### Pre-Aggregation Approach

Aggregate M February order records first.

Only R qualifying product totals need
to be joined with Products afterward.

This may reduce join processing, particularly
when many order records belong to relatively
few products.

### Important Clarification

These are illustrative execution models,
not guaranteed MySQL execution plans.

Actual performance depends on indexes,
selectivity, data distribution, join algorithms,
grouping strategies and optimizer decisions.

## Performance Considerations

### 1. Sargability

Sargability concerns whether a search predicate
can effectively use an available index.

Consider:

```sql
WHERE EXTRACT(YEAR_MONTH FROM order_date) = 202002
```

The indexed column is wrapped in a function.

An ordinary B-tree index stores the underlying
date values rather than their extracted year-month.

This can make a direct index-range lookup difficult.

Compare:

```sql
WHERE order_date >= '2020-02-01'
  AND order_date < '2020-03-01'
```

The boundaries directly describe a range
of stored date values.

This is generally more suitable for an
ordinary index on order_date.

A matching functional index may support the
EXTRACT-based formulation, where available.

Sargability does not guarantee index usage.
The optimizer may still prefer a table scan.

### 2. Date-First Composite Index

```sql
CREATE INDEX idx_orders_date_product
ON Orders(order_date, product_id);
```

This aligns with queries that first restrict
orders to a particular date range.

It may help retrieve product IDs from the
qualifying range.

### 3. Product-First Composite Index

```sql
CREATE INDEX idx_orders_product_date
ON Orders(product_id, order_date);
```

This aligns with queries retrieving orders
for a particular product and date range.

It may be especially useful for correlated
subqueries and product-specific reports.

### Index Comparison

| Index | Suitable Access Pattern |
|-------|-------------------------|
| (order_date) | Month-wide date filtering |
| (order_date, product_id) | Date-first reporting |
| (product_id, order_date) | Product-specific date filtering |
| (order_date, product_id, unit) | Potential covering access |

A covering index containing unit may allow
the database to retrieve all necessary
Orders columns from the index.

However, wider indexes increase storage
and write-maintenance costs.

### 4. Leftmost Prefix Principle

An index on:

(product_id, order_date)

naturally supports:

```sql
WHERE product_id = 1
```

and:

```sql
WHERE product_id = 1
  AND order_date >= '2020-02-01'
  AND order_date < '2020-03-01'
```

It is not generally as directly aligned
with a date-only range lookup.

Choose index order according to actual
query access patterns.

### 5. Pre-Aggregate Before Joining

When Orders contains many records per product,
aggregating first may reduce intermediate
join cardinality.

This is useful when product descriptions
are not needed during aggregation.

### 6. Avoid Unnecessary DISTINCT

Neither the original query nor the recommended
query requires duplicate elimination.

DISTINCT can add processing overhead and may
change the intended quantity calculation.

### 7. Use EXPLAIN

```sql
EXPLAIN
SELECT p.product_name,
       SUM(o.unit) AS unit
FROM Products p
JOIN Orders o
    ON p.product_id = o.product_id
WHERE o.order_date >= '2020-02-01'
  AND o.order_date < '2020-03-01'
GROUP BY p.product_id, p.product_name
HAVING SUM(o.unit) >= 100;
```

Inspect:

- Table access method.
- Possible indexes.
- Selected indexes.
- Estimated rows examined.
- Join order.
- Filtering estimates.
- Temporary-table and grouping operations.

EXPLAIN ANALYZE can provide actual execution
statistics on supported MySQL versions.

No additional indexes are required for LeetCode.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Exactly 100 February units | Include |
| More than 100 February units | Include |
| 99 February units | Exclude |
| One order of 100 units | Include |
| Several smaller orders totaling 100 | Include |
| January orders only | Exclude |
| March orders only | Exclude |
| February 2019 orders | Exclude |
| February 29, 2020 order | Include in aggregation |
| March 1, 2020 order | Exclude from aggregation |
| Identical order records | Both contribute |
| Repeated quantity values | All contribute |
| Different products with identical names | Aggregate independently |
| Product without any orders | Exclude |
| Product without February orders | Exclude |
| Empty Orders table | Empty result |
| NULL order_date, if permitted | Exclude |
| NULL unit, if permitted | SUM ignores NULL |
| All qualifying quantities NULL | HAVING excludes NULL total |

## Connection With DSA and Competitive Programming

The same problem can be solved using:

- Hash maps.
- Key-based aggregation.
- Date-range filtering.
- Conditional filtering.
- Lookup tables.

Maintain a mapping:

product_id -> total February units

Then retrieve product names for products
whose accumulated quantity reaches 100.

## C++ Equivalent

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Product {
    int productId;
    string productName;
};

struct Order {
    int productId;
    string orderDate;
    long long unit;
};

vector<pair<string, long long>> qualifyingProducts(
    const vector<Product>& products,
    const vector<Order>& orders
) {
    unordered_map<int, long long> totalUnits;

    // Filter February orders and aggregate quantities
    for (const auto& order : orders) {

        if (order.orderDate >= "2020-02-01" &&
            order.orderDate < "2020-03-01") {

            totalUnits[order.productId] += order.unit;
        }
    }

    vector<pair<string, long long>> result;

    // Retrieve names for qualifying product totals
    for (const auto& product : products) {

        auto it = totalUnits.find(product.productId);

        if (it != totalUnits.end() &&
            it->second >= 100) {

            result.push_back({
                product.productName,
                it->second
            });
        }
    }

    return result;
}
```

### Assumptions

- Dates use fixed-width ISO format: YYYY-MM-DD.
- Product IDs are unique in Products.
- Order quantities are available integer values.
- Date strings represent valid calendar dates.
- long long is sufficient for accumulated totals.

ISO date strings in this fixed-width format
preserve chronological ordering under ordinary
lexicographical comparison.

### Dry Run

Using the custom example:

| Order Processed | Accumulated Total |
|-----------------|-------------------|
| Laptop: Jan 25, 40 | Ignored |
| Laptop: Feb 1, 30 | Laptop = 30 |
| Laptop: Feb 15, 50 | Laptop = 80 |
| Laptop: Feb 29, 20 | Laptop = 100 |
| Laptop: Mar 1, 60 | Ignored |
| Mouse: Feb 5, 40 | Mouse = 40 |
| Mouse: Feb 10, 50 | Mouse = 90 |
| Notebook: Feb 12, 60 | Notebook = 60 |
| Notebook: Feb 12, 60 | Notebook = 120 |
| Keyboard: Mar 2, 150 | Ignored |
| Pen: Feb 2019, 200 | Ignored |

Final qualifying totals:

Laptop -> 100

Notebook -> 120

### Complexity

Order filtering and aggregation:

Expected O(N)

Product lookup and filtering:

Expected O(P)

Overall expected time complexity:

O(N + P)

Auxiliary space complexity:

O(G)

Output storage:

O(R)

These estimates assume efficient hash-map
operations and bounded-length date strings.

## SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| INNER JOIN | Match records by product ID |
| WHERE date range | Conditional date comparison |
| GROUP BY product_id | Hash map keyed by product ID |
| SUM(unit) | Accumulator update |
| HAVING SUM(unit) >= 100 | Filter completed totals |
| Primary key | Unique product identifier |
| Foreign key | Reference to existing product |
| COALESCE() | Default value handling |
| Derived table | Intermediate aggregated collection |

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

Date-based filtering followed by product-level
quantity aggregation and threshold filtering.

### 2. Why is JOIN necessary?

Products contains product names, while Orders
contains dates and quantities.

The join connects both types of information.

### 3. Why use product_id as the join key?

It uniquely identifies products and defines
the relationship between the tables.

### 4. What is the difference between INNER JOIN and LEFT JOIN?

INNER JOIN returns matching records.

LEFT JOIN preserves all left-side records,
including unmatched records with NULL values
for right-side columns.

### 5. Why does the original LEFT JOIN behave like an INNER JOIN?

The WHERE predicate rejects unmatched
rows whose order_date is NULL.

### 6. What is a null-rejecting predicate?

A predicate that cannot evaluate to TRUE
for the relevant NULL-complemented row.

Such a predicate can eliminate unmatched
outer-join records.

### 7. What happens if the date condition is moved into ON?

With LEFT JOIN, products without matching
February orders remain in the intermediate result.

### 8. What does EXTRACT(YEAR_MONTH) return?

A numerical year-month representation.

For February 2020, it returns 202002.

### 9. Why is MONTH(order_date) = 2 insufficient?

It would match February orders from every year.

### 10. Why prefer a date range over EXTRACT()?

A direct date range is generally more suitable
for ordinary index-range access.

### 11. What is sargability?

The suitability of a search predicate for
efficient index-based retrieval.

### 12. Does a sargable predicate guarantee index usage?

No.

The optimizer considers selectivity, cost,
table size and other execution alternatives.

### 13. Why use March 1 as an exclusive upper boundary?

It includes the complete month of February
without requiring its exact final day.

### 14. How many days are in February 2020?

29, because 2020 is a leap year.

### 15. Is BETWEEN inclusive?

Yes.

Both its lower and upper boundaries are included.

### 16. Why can BETWEEN be problematic with DATETIME values?

An upper date literal may represent midnight,
excluding later times on that day.

### 17. What is a half-open date interval?

An interval that includes its starting boundary
and excludes its ending boundary.

### 18. Why use SUM(unit) rather than COUNT(*)?

SUM measures ordered quantity.

COUNT measures the number of order records.

### 19. Why is SUM(DISTINCT unit) incorrect?

Equal quantities may belong to separate
legitimate order records.

All quantities must contribute.

### 20. Why use HAVING rather than WHERE for the 100-unit condition?

The threshold concerns the aggregate total
rather than individual order records.

### 21. What happens if a product has orders of 40 and 60 units?

It qualifies because the combined total is 100.

### 22. Why use >= rather than >?

The requirement includes products having
exactly 100 ordered units.

### 23. Why group by product ID rather than product name?

Product IDs uniquely identify products.

Different products may share the same name.

### 24. Is the original GROUP BY o.product_id necessarily invalid?

No.

For matching records, the product ID
determines the product name.

MySQL can recognize suitable functional
dependencies in grouped queries.

Explicit grouping remains more portable.

### 25. What is functional dependency?

A relationship in which one attribute or set
of attributes determines another attribute.

### 26. What is ONLY_FULL_GROUP_BY?

A MySQL SQL mode that rejects certain grouped
queries containing ambiguous nonaggregated
expressions.

### 27. Is ORDER BY required?

No.

The original problem permits the result
in any order.

### 28. How would you sort products by total quantity?

```sql
ORDER BY unit DESC, p.product_id ASC
```

This can be appended to the recommended query
for deterministic quantity-based ordering.

### 29. How would you retrieve only the highest-selling product?

After grouping the February orders,
order by total quantity descending
and apply LIMIT 1.

Add a deterministic tie-breaker if necessary.

### 30. How would you return all products tied for the highest quantity?

Calculate monthly product totals in a CTE.

Then retain totals equal to their maximum.

Alternatively, use DENSE_RANK() = 1.

### 31. How would you count products qualifying for the threshold?

```sql
SELECT COUNT(*) AS qualifying_products
FROM (
    SELECT product_id
    FROM Orders
    WHERE order_date >= '2020-02-01'
      AND order_date < '2020-03-01'
    GROUP BY product_id
    HAVING SUM(unit) >= 100
) AS qualifying;
```

This relies on the original foreign-key relationship.

### 32. How would you calculate average February order quantity?

```sql
SELECT product_id,
       AVG(unit) AS average_units
FROM Orders
WHERE order_date >= '2020-02-01'
  AND order_date < '2020-03-01'
GROUP BY product_id;
```

This measures average quantity per order record.

It is different from average daily quantity.

### 33. How would you include products having zero February orders?

Start from Products.

Use LEFT JOIN with the date restriction in ON.

Calculate COALESCE(SUM(o.unit), 0).

Do not apply the original 100-unit threshold.

### 34. What happens when SUM() receives only NULL values?

It returns NULL.

A suitable COALESCE expression can replace
the missing total with zero when required.

### 35. What is conditional aggregation?

Calculating an aggregate over conditionally
selected contributions using CASE or similar
expressions.

### 36. Why might conditional aggregation be useful here?

It allows January, February and March
quantities to be calculated in one grouped query.

### 37. How would you calculate the monthly total for every product?

Group by product_id and a year-month expression.

Do not restrict the result to February alone.

### 38. Can the aggregation happen before the JOIN?

Yes.

Aggregate Orders by product_id, filter the
qualifying totals and then join Products.

### 39. Why might pre-aggregation improve performance?

Fewer aggregated records may need to be
joined with product descriptions.

The actual benefit depends on the plan.

### 40. Which indexes could improve this query?

A date-first composite index may support
month-wide reporting.

A product-first composite index may support
product-specific date queries.

### 41. What is a covering index?

An index containing all the columns needed
for a particular table-access operation.

It may avoid additional base-row lookups.

### 42. How would you optimize this report for millions of orders?

Possible techniques include:

- Index-friendly date predicates.
- Suitable composite indexes.
- Pre-aggregation.
- Monthly summary tables.
- Date-based partitioning where appropriate.
- Execution-plan analysis.
- Incremental summary maintenance.

### 43. Why is product_id preferable to product_name for historical reporting?

Product names may change.

A stable product ID preserves identity across
name changes.

Historical names may require separate versioned
product information if reports must reproduce
past descriptions.

### 44. What is the difference between ordered units and sold units?

Ordered units represent requested quantities.

Sold units may depend on payment, fulfillment,
cancellation and return rules.

The original problem measures ordered units.

## Advanced Extension: Include Zero-Order Products

A production report may need every product,
even if it has no orders during February.

```sql
SELECT p.product_id,
       p.product_name,
       COALESCE(SUM(o.unit), 0) AS unit
FROM Products p
LEFT JOIN Orders o
    ON p.product_id = o.product_id
   AND o.order_date >= '2020-02-01'
   AND o.order_date < '2020-03-01'
GROUP BY p.product_id, p.product_name;
```

The date predicate is placed in ON.

This preserves products having no matching
February orders.

COALESCE converts their NULL totals to zero.

Using the dry-run example:

| product_name | unit |
|--------------|------|
| Laptop       | 100  |
| Mouse        | 90   |
| Notebook     | 120  |
| Keyboard     | 0    |
| Pen          | 0    |

This is a modified reporting requirement.

The original problem excludes totals below 100.

## Advanced Extension: Monthly Sales Pivot

Suppose a report requires January, February
and March quantities in separate columns.

```sql
SELECT p.product_name,

       SUM(
           CASE
               WHEN o.order_date >= '2020-01-01'
                AND o.order_date < '2020-02-01'
               THEN COALESCE(o.unit, 0)
               ELSE 0
           END
       ) AS january_units,

       SUM(
           CASE
               WHEN o.order_date >= '2020-02-01'
                AND o.order_date < '2020-03-01'
               THEN COALESCE(o.unit, 0)
               ELSE 0
           END
       ) AS february_units,

       SUM(
           CASE
               WHEN o.order_date >= '2020-03-01'
                AND o.order_date < '2020-04-01'
               THEN COALESCE(o.unit, 0)
               ELSE 0
           END
       ) AS march_units

FROM Products p
LEFT JOIN Orders o
    ON p.product_id = o.product_id
   AND o.order_date >= '2020-01-01'
   AND o.order_date < '2020-04-01'
GROUP BY p.product_id, p.product_name;
```

Conditional aggregation converts multiple
time periods into separate output columns.

This is commonly called pivot-style reporting.

The join is restricted to the first quarter
so unrelated historical orders do not need
to contribute to the calculation.

## Advanced Extension: Monthly Totals for Every Product

```sql
SELECT p.product_name,
       EXTRACT(YEAR_MONTH FROM o.order_date) AS sale_month,
       SUM(o.unit) AS total_units
FROM Products p
JOIN Orders o
    ON p.product_id = o.product_id
WHERE o.order_date IS NOT NULL
GROUP BY p.product_id,
         p.product_name,
         EXTRACT(YEAR_MONTH FROM o.order_date)
ORDER BY sale_month, p.product_id;
```

The grouping granularity changes from:

One row per product

to:

One row per product per month.

This pattern is useful for:

- Monthly dashboards.
- Historical trend reports.
- Demand forecasting.
- Inventory planning.
- Product-performance comparisons.

## Advanced Extension: Top Three Products Per Month

```sql
WITH monthly_totals AS (
    SELECT product_id,
           EXTRACT(YEAR_MONTH FROM order_date) AS sale_month,
           SUM(unit) AS total_units
    FROM Orders
    WHERE order_date IS NOT NULL
    GROUP BY product_id,
             EXTRACT(YEAR_MONTH FROM order_date)
),
ranked_products AS (
    SELECT *,
           DENSE_RANK() OVER (
               PARTITION BY sale_month
               ORDER BY total_units DESC
           ) AS product_rank
    FROM monthly_totals
)
SELECT r.sale_month,
       p.product_name,
       r.total_units
FROM ranked_products r
JOIN Products p
    ON r.product_id = p.product_id
WHERE r.product_rank <= 3;
```

This combines the current problem with the
ranking techniques from Department Top Three Salaries.

DENSE_RANK preserves all products belonging
to the three highest distinct monthly totals.

If exactly three products are required,
ROW_NUMBER with a deterministic tie-breaker
is more appropriate.

## Advanced Extension: Month-over-Month Growth

```sql
WITH monthly_totals AS (
    SELECT product_id,

           CAST(
               DATE_FORMAT(order_date, '%Y-%m-01')
               AS DATE
           ) AS month_start,

           SUM(unit) AS total_units
    FROM Orders
    WHERE order_date IS NOT NULL
    GROUP BY product_id,
             CAST(
                 DATE_FORMAT(order_date, '%Y-%m-01')
                 AS DATE
             )
),
previous_month AS (
    SELECT *,
           LAG(month_start) OVER (
               PARTITION BY product_id
               ORDER BY month_start
           ) AS previous_month_start,

           LAG(total_units) OVER (
               PARTITION BY product_id
               ORDER BY month_start
           ) AS previous_units
    FROM monthly_totals
)
SELECT product_id,
       month_start,
       total_units,
       previous_units,

       CASE
           WHEN previous_month_start =
                DATE_SUB(month_start, INTERVAL 1 MONTH)
           THEN ROUND(
               (total_units - previous_units)
               * 100.0 / NULLIF(previous_units, 0),
               2
           )
           ELSE NULL
       END AS growth_percentage

FROM previous_month;
```

Growth formula:

Growth Percentage =
(Current - Previous) / Previous * 100

For example:

January units = 80

February units = 100

Growth = (100 - 80) / 80 * 100

= 25%

NULLIF prevents division by zero.

The explicit month-adjacency check prevents
LAG from treating a nonconsecutive observed
month as the previous calendar month.

For reports requiring missing months to
appear as zero, generate a complete calendar
series before calculating LAG.

## Production System Design: E-Commerce Order Analytics

This section is a hypothetical production
extension, not part of the original solution.

A production order-management system
typically separates:

- Products.
- Customer orders.
- Individual order items.
- Order status.
- Quantities and historical prices.
- Payments and fulfillment information.

The simplified LeetCode Orders table combines
product, date and quantity information.

A more complete schema can model orders
containing multiple different products.

### Products Table

```sql
CREATE TABLE Products (
    product_id BIGINT PRIMARY KEY,
    product_name VARCHAR(200) NOT NULL,
    product_category VARCHAR(100)
);
```

### Orders Table

```sql
CREATE TABLE Orders (
    order_id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    ordered_at DATETIME NOT NULL,

    status VARCHAR(20) NOT NULL,

    CHECK (
        status IN (
            'PENDING',
            'CONFIRMED',
            'COMPLETED',
            'CANCELLED'
        )
    ),

    INDEX idx_order_date (ordered_at)
);
```

### OrderItems Table

```sql
CREATE TABLE OrderItems (
    order_item_id BIGINT PRIMARY KEY,
    order_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(12,2) NOT NULL,

    FOREIGN KEY (order_id)
        REFERENCES Orders(order_id),

    FOREIGN KEY (product_id)
        REFERENCES Products(product_id),

    CHECK (quantity > 0),
    CHECK (unit_price >= 0),

    INDEX idx_item_order_product (
        order_id,
        product_id
    )
);
```

Each individual order item has its own identity.

The unit_price records the price associated
with that order item.

Historical revenue calculations should not
automatically use the current product price.

### Entity Relationship Diagram

```mermaid
erDiagram
    Products ||--o{ OrderItems : identifies
    Orders ||--o{ OrderItems : contains

    Products {
        bigint product_id PK
        varchar product_name
        varchar product_category
    }

    Orders {
        bigint order_id PK
        bigint customer_id
        datetime ordered_at
        varchar status
    }

    OrderItems {
        bigint order_item_id PK
        bigint order_id FK
        bigint product_id FK
        int quantity
        decimal unit_price
    }
```

Orders and Products have a many-to-many
relationship through OrderItems.

## Query Using the Production Schema

```sql
SELECT p.product_name,
       SUM(oi.quantity) AS total_units,
       SUM(
           oi.quantity * oi.unit_price
       ) AS gross_order_value
FROM Orders o
JOIN OrderItems oi
    ON o.order_id = oi.order_id
JOIN Products p
    ON oi.product_id = p.product_id
WHERE o.ordered_at >= '2020-02-01'
  AND o.ordered_at < '2020-03-01'
  AND o.status IN ('CONFIRMED', 'COMPLETED')
GROUP BY p.product_id, p.product_name
HAVING SUM(oi.quantity) >= 100;
```

The hypothetical report includes confirmed
and completed orders.

The gross order value does not necessarily
represent recognized revenue, because taxes,
discounts, refunds and payment rules may
need separate treatment.

Business requirements determine which order
statuses should contribute.

## Important System Design Concept: Duplicate Events

The original LeetCode schema allows
duplicate order records.

Every record must contribute.

However, a real distributed order-processing
system may receive the same event multiple times.

For example:

Event A:
Order item 123, quantity 60

Retry of Event A:
Order item 123, quantity 60

Blindly processing both events could produce
an incorrect aggregated quantity of 120.

A production system should distinguish:

- Separate legitimate orders.
- Retries of the same business event.

Useful mechanisms include:

- Stable order-item IDs.
- Unique event identifiers.
- Idempotency keys.
- Database uniqueness constraints.
- Transactional event processing.

Do not deduplicate events merely because
their product IDs, dates and quantities match.

Two separate legitimate orders may contain
identical descriptive values.

## Production Extension: Monthly Summary Tables

For frequently requested analytics, a system
may maintain monthly product summaries.

```sql
CREATE TABLE MonthlyProductOrders (
    month_start DATE NOT NULL,
    product_id BIGINT NOT NULL,
    total_units BIGINT NOT NULL,
    gross_order_value DECIMAL(18,2) NOT NULL,

    PRIMARY KEY (
        month_start,
        product_id
    ),

    FOREIGN KEY (product_id)
        REFERENCES Products(product_id)
);
```

A reporting query becomes:

```sql
SELECT p.product_name,
       m.total_units AS unit
FROM MonthlyProductOrders m
JOIN Products p
    ON m.product_id = p.product_id
WHERE m.month_start = '2020-02-01'
  AND m.total_units >= 100;
```

The query no longer needs to aggregate every
raw order record for each report.

### Trade-offs

Advantages:

- Faster repeated analytical reads.
- Smaller reporting datasets.
- Reduced raw-order scanning.

Disadvantages:

- Additional storage.
- Summary-maintenance complexity.
- Potential stale results.
- Historical corrections.
- Need for consistency and reconciliation.

## Hypothetical Analytics Architecture

```mermaid
flowchart TD
    A[Customer Application] --> B[Order API]
    B --> C[(Order Database)]
    C --> D[Committed Order Events]
    D --> E[Aggregation Worker]
    E --> F[(Monthly Product Summaries)]
    F --> G[Analytics API]
    G --> H[Reporting Dashboard]
```

The order database stores authoritative
transactional records.

The aggregation worker processes committed
order changes and maintains derived summaries.

The analytics API serves product-level reports.

Important considerations include:

- Idempotent event handling.
- Duplicate-event detection.
- Late-arriving order records.
- Refund and cancellation adjustments.
- Transaction consistency.
- Historical corrections.
- Summary reconciliation.
- Reporting time zones.
- Cache invalidation.

Asynchronous summary processing may introduce
temporary differences between source orders
and displayed analytics.

## Important Concept: Business Time Zones

The original order_date column is a DATE.

A production system may store timestamps in UTC.

However, reports may define months according
to a particular business time zone.

An order placed near midnight might belong
to different calendar months in different zones.

A production reporting query should:

1. Determine the reporting time zone.
2. Calculate the month's local boundaries.
3. Convert those boundaries into the storage time zone.
4. Apply an appropriate half-open timestamp range.

This avoids incorrect month assignment near
time-zone boundaries.

## Relationship With Previous Problems

### 1068. Product Sales Analysis I

Used a product relationship to retrieve
descriptive product information.

The current problem combines product joins
with date filtering and aggregation.

### 1581. Customer Who Visited but Did Not Make Any Transactions

Demonstrated LEFT JOIN and unmatched-record handling.

The current problem explains how a WHERE
predicate can eliminate unmatched records.

### 570. Managers With at Least 5 Direct Reports

Used GROUP BY and HAVING to filter
aggregate relationship counts.

The current problem filters aggregated quantities.

### 1193. Monthly Transactions I

Used year-month grouping and conditional aggregation.

The current problem restricts a report
to one particular year-month.

### 1341. Movie Rating

Also involved February 2020 date filtering.

The half-open date-range pattern applies
to both problems.

### 1321. Restaurant Growth

Used date-based aggregation and rolling calculations.

The current problem aggregates quantities
over a fixed calendar month.

### 185. Department Top Three Salaries

Introduced independent ranking partitions.

The monthly Top-N extension applies those
techniques to product performance.

### 1484. Group Sold Products By The Date

Used COUNT(DISTINCT product) to calculate
daily product diversity.

The current problem uses SUM(unit) to
calculate monthly ordered quantity.

The distinction between counting distinct
products and summing physical quantities
is particularly important.

## Key Takeaways

- INNER JOIN retrieves matching records.
- LEFT JOIN preserves unmatched left-side records.
- Null-rejecting WHERE predicates can eliminate
  unmatched outer-join records.
- Predicate placement matters for outer joins.
- EXTRACT(YEAR_MONTH) combines year and month.
- February 2020 includes 29 days.
- Half-open date intervals simplify period filtering.
- Direct date predicates are generally more
  suitable for ordinary index-range access.
- SUM(unit) measures quantity, not record count.
- COUNT(*) measures records.
- SUM(DISTINCT unit) may discard legitimate quantities.
- WHERE filters rows before aggregation.
- HAVING filters groups after aggregation.
- Exactly 100 units satisfies the threshold.
- Grouping should preserve product identity.
- Functional dependencies can justify certain
  nonaggregated selected columns.
- Explicit grouping columns improve portability.
- Pre-aggregation can reduce join cardinality.
- Conditional aggregation supports multi-period reports.
- Composite-index order should match access patterns.
- SQL performance depends on execution plans.
- Stable event identifiers distinguish retries
  from legitimate repeated orders.
- Summary tables can improve analytical performance.
- Business reporting requires explicit date,
  time-zone and order-status definitions.

## References

- [LeetCode Problem](https://leetcode.com/problems/list-the-products-ordered-in-a-period/)
- [MySQL Date and Time Functions](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html)
- [MySQL Aggregate Functions](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html)
- [MySQL GROUP BY Handling](https://dev.mysql.com/doc/refman/8.4/en/group-by-handling.html)
- [MySQL Outer Join Simplification](https://dev.mysql.com/doc/refman/8.4/en/outer-join-simplification.html)
- [MySQL Multiple-Column Indexes](https://dev.mysql.com/doc/refman/8.4/en/multiple-column-indexes.html)
