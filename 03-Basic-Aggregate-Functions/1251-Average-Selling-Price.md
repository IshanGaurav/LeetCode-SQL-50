# 1251. Average Selling Price

## Problem Link

[LeetCode - Average Selling Price](https://leetcode.com/problems/average-selling-price/)

**Difficulty:** Easy

**SQL Concepts:** LEFT JOIN, SUM(), ROUND(), IFNULL(), COALESCE(), NULLIF(), BETWEEN, GROUP BY, Weighted Average, Date-Range Join, Composite Primary Keys

## Problem Understanding

We are given two tables:

### Prices

| Column     | Data Type |
|------------|-----------|
| product_id | int       |
| start_date | date      |
| end_date   | date      |
| price      | int       |

- (product_id, start_date, end_date) is the composite
  primary key.
- Each record represents the price of a product
  during a particular date interval.
- Price intervals belonging to the same product
  do not overlap.
- A product's price can change over time.

### UnitsSold

| Column        | Data Type |
|---------------|-----------|
| product_id    | int       |
| purchase_date | date      |
| units         | int       |

- Each record represents a product sale.
- Duplicate records may exist.
- units represents the quantity purchased.
- purchase_date determines which price applies
  to the sale.

We need to calculate the average selling price
of every product, rounded to two decimal places.

Average Selling Price = Total Sales Revenue / Total Units Sold

If a product has no sold units, its average
selling price must be zero.

The result can be returned in any order.

## Intuition

A product may have different prices during
different periods.

Additionally, different quantities of the product
may be sold at different prices.

Therefore, calculating the arithmetic average
of the listed prices would be incorrect.

We need to calculate a weighted average,
where the number of units sold acts as the weight.

For every sale:

Revenue = Price per Unit * Units Sold

For every product:

Average Selling Price =
Sum of Revenue / Sum of Units Sold

However, the selling price and purchase information
are stored in separate tables.

We must join Prices and UnitsSold using:

- The same product_id.
- A purchase_date falling within the applicable
  price interval.

Since products without sales must also appear,
we use LEFT JOIN instead of INNER JOIN.

After joining, we group the records by product_id,
calculate the weighted average and round the result.

Finally, IFNULL() converts missing averages into zero.

## Observations

- A product can have multiple price intervals.
- The price applicable to a sale depends on its date.
- Joining only by product_id is insufficient.
- BETWEEN includes both start_date and end_date.
- Price intervals do not overlap for the same product.
- Each qualifying sale therefore matches at most
  one price interval.
- Duplicate UnitsSold records must be counted.
- LEFT JOIN preserves products without sales.
- price * units calculates the revenue of a sale.
- SUM(price * units) calculates total product revenue.
- SUM(units) calculates total units sold.
- The required result is a weighted average.
- AVG(price) would generally produce incorrect results.
- GROUP BY creates one group per product.
- ROUND() must be applied to the final average.
- IFNULL() converts a missing average into zero.
- No DISTINCT or ORDER BY clause is required.

## Approach

1. Access the Prices table using the alias p.
2. Access UnitsSold using the alias u.
3. Perform a LEFT JOIN between the two tables.
4. Match records with identical product_id values.
5. Ensure purchase_date falls within the applicable
   price interval using BETWEEN.
6. Group the resulting records by p.product_id.
7. Calculate total revenue using SUM(p.price * u.units).
8. Calculate total units sold using SUM(u.units).
9. Divide total revenue by total units sold.
10. Round the result to two decimal places.
11. Use IFNULL() to replace NULL results with zero.
12. Rename the calculated column to average_price.

## Dry Run

### Example Input: Prices

| product_id | start_date | end_date   | price |
|------------|------------|------------|-------|
| 1          | 2025-01-01 | 2025-01-15 | 10    |
| 1          | 2025-01-16 | 2025-01-31 | 20    |
| 2          | 2025-01-01 | 2025-01-31 | 30    |
| 3          | 2025-01-01 | 2025-01-31 | 50    |

### Example Input: UnitsSold

| product_id | purchase_date | units |
|------------|---------------|-------|
| 1          | 2025-01-10    | 100   |
| 1          | 2025-01-15    | 20    |
| 1          | 2025-01-20    | 30    |
| 2          | 2025-01-05    | 40    |
| 2          | 2025-01-25    | 60    |

Product 3 has never been sold.

Product 1 has two different prices during January.

### Step 1: Match Product IDs

Apply the condition:

p.product_id = u.product_id

This associates purchases with the corresponding
products.

However, product 1 has two price intervals.

Matching only by product_id would incorrectly
associate every purchase of product 1 with both
price intervals.

Therefore, another joining condition is required.

### Step 2: Match the Applicable Price Interval

Apply:

u.purchase_date BETWEEN p.start_date AND p.end_date

| Product | Purchase Date | Applicable Interval     | Price |
|---------|---------------|-------------------------|-------|
| 1       | 2025-01-10    | Jan 1 - Jan 15          | 10    |
| 1       | 2025-01-15    | Jan 1 - Jan 15          | 10    |
| 1       | 2025-01-20    | Jan 16 - Jan 31         | 20    |
| 2       | 2025-01-05    | Jan 1 - Jan 31          | 30    |
| 2       | 2025-01-25    | Jan 1 - Jan 31          | 30    |

Notice that the January 15 purchase is included
in the first price interval because BETWEEN
includes both boundary dates.

### Step 3: Preserve Products Without Sales

Because LEFT JOIN is used, product 3 remains
in the joined result.

### Intermediate Joined Table

| product_id | price | purchase_date | units |
|------------|-------|---------------|-------|
| 1          | 10    | 2025-01-10    | 100   |
| 1          | 10    | 2025-01-15    | 20    |
| 1          | 20    | 2025-01-20    | 30    |
| 2          | 30    | 2025-01-05    | 40    |
| 2          | 30    | 2025-01-25    | 60    |
| 3          | 50    | NULL          | NULL  |

### Step 4: Calculate Revenue for Each Sale

Revenue = price * units

| product_id | price | units | Revenue |
|------------|-------|-------|---------|
| 1          | 10    | 100   | 1000    |
| 1          | 10    | 20    | 200     |
| 1          | 20    | 30    | 600     |
| 2          | 30    | 40    | 1200    |
| 2          | 30    | 60    | 1800    |
| 3          | 50    | NULL  | NULL    |

Any multiplication involving NULL produces NULL.

Therefore, product 3 has NULL revenue.

### Step 5: Apply GROUP BY and SUM()

Group records according to product_id.

| product_id | SUM(price * units) | SUM(units) |
|------------|--------------------|------------|
| 1          | 1800               | 150        |
| 2          | 3000               | 100        |
| 3          | NULL               | NULL       |

### Step 6: Calculate Weighted Average

Product 1:

Total Revenue = 1000 + 200 + 600 = 1800

Total Units = 100 + 20 + 30 = 150

Average Price = 1800 / 150 = 12.00

Product 2:

Total Revenue = 1200 + 1800 = 3000

Total Units = 40 + 60 = 100

Average Price = 3000 / 100 = 30.00

Product 3:

Average Price = NULL / NULL = NULL

### Step 7: Apply ROUND() and IFNULL()

| product_id | Average | Rounded Average | IFNULL Result |
|------------|---------|-----------------|---------------|
| 1          | 12      | 12.00           | 12.00         |
| 2          | 30      | 30.00           | 30.00         |
| 3          | NULL    | NULL            | 0.00          |

### Final Output

| product_id | average_price |
|------------|---------------|
| 1          | 12.00         |
| 2          | 30.00         |
| 3          | 0.00          |

## SQL Solution

```sql
-- Retrieve the product ID
select p.product_id ,

-- Calculate the weighted average selling price,
-- round it to two decimal places and handle NULL
ifnull(round(sum(p.price * u.units) / sum(u.units),2),0) as average_price

from prices p

-- Retain products even when they have no sales
left join unitssold u

-- Match purchases with the corresponding product
on p.product_id  =u.product_id

-- Select the price applicable on the purchase date
and u.purchase_date between p.start_date and p.end_date

-- Calculate the weighted average for each product
group by p.product_id
```

## Important Concept 1: Arithmetic Mean vs Weighted Average

### Arithmetic Mean

The arithmetic mean gives equal importance to
every value.

Formula:

Arithmetic Mean = Sum of Values / Number of Values

Consider two listed prices:

- Price 1 = 10
- Price 2 = 20

Arithmetic Mean:

(10 + 20) / 2 = 15

However, this ignores how many units were actually
sold at each price.

### Weighted Average

The weighted average assigns different importance
to values according to their associated weights.

Formula:

Weighted Average = SUM(value * weight) / SUM(weight)

In this problem:

- Value = Product price
- Weight = Number of units sold

Suppose:

| Price | Units Sold | Revenue |
|-------|------------|---------|
| 10    | 90         | 900     |
| 20    | 10         | 200     |

Weighted Average:

(10 * 90 + 20 * 10) / (90 + 10)

= (900 + 200) / 100

= 1100 / 100

= 11.00

The arithmetic mean is 15, but the actual average
selling price is 11.

This happens because more units were sold at
the lower price.

### Comparison

| Feature | Arithmetic Mean | Weighted Average |
|---------|-----------------|------------------|
| Importance of each value | Equal | Depends on weight |
| SQL expression | AVG(price) | SUM(price * units) / SUM(units) |
| Considers sales quantity | No | Yes |
| Suitable for this problem | No | Yes |

### When Are Both Averages Equal?

If equal quantities are sold at every price,
the weighted average and arithmetic mean
of those prices are equal.

When quantities differ, they are not generally equal.

### Real-World Applications

- Average stock purchase price.
- Weighted academic grades.
- Average product selling price.
- Portfolio returns.
- Average inventory acquisition cost.
- Average customer acquisition cost across campaigns.
- Weighted performance metrics.

## Important Concept 2: SUM()

SUM() is an aggregate function that calculates
the total of non-NULL numeric values.

### Syntax

```sql
SUM(expression)
```

### Example

| units |
|-------|
| 100   |
| 20    |
| 30    |

```sql
select sum(units)
from Example;
```

Output:

150

### SUM() With Expressions

Aggregate functions can operate on calculated
expressions rather than only individual columns.

```sql
sum(p.price * u.units)
```

For each matched sale, SQL calculates:

price * units

SUM() then adds these individual revenue values
within the product's group.

### SUM() and NULL

Consider:

100, NULL, 50

SUM() returns:

150

NULL values are ignored.

However, if every value is NULL, SUM() returns NULL,
not zero.

This is why products without sales require
additional NULL handling.

## Important Concept 3: BETWEEN Operator

BETWEEN checks whether a value lies within
a specified range, including both boundaries.

### Syntax

```sql
value between lower_bound and upper_bound
```

It is equivalent to:

```sql
value >= lower_bound
and value <= upper_bound
```

### Numeric Example

```sql
select 10 between 5 and 10;
-- Output: 1 (TRUE)
```

### Date Example

```sql
select '2025-01-15'
between '2025-01-01' and '2025-01-15';
-- Output: 1 (TRUE)
```

### Application in This Problem

```sql
u.purchase_date between p.start_date and p.end_date
```

The sale qualifies for a particular price interval
only when its purchase date lies within that interval.

| Purchase Date | Start Date | End Date | Match |
|---------------|------------|----------|-------|
| Jan 1         | Jan 1      | Jan 15   | Yes   |
| Jan 10        | Jan 1      | Jan 15   | Yes   |
| Jan 15        | Jan 1      | Jan 15   | Yes   |
| Jan 16        | Jan 1      | Jan 15   | No    |

Both boundary dates are included.

## Important Concept 4: Date-Range Join

A date-range join associates records using a
date or timestamp interval rather than only
an equality comparison.

The join in this problem has two conditions:

```sql
on p.product_id = u.product_id
and u.purchase_date between p.start_date and p.end_date
```

The first condition matches the product.

The second condition matches its applicable price.

This is a combination of an equi-join condition
and a range-based join condition.

### Why Joining Only by Product ID Is Incorrect

Consider:

Prices:

| product_id | start_date | end_date | price |
|------------|------------|----------|-------|
| 1          | Jan 1      | Jan 15   | 10    |
| 1          | Jan 16     | Jan 31   | 20    |

UnitsSold:

| product_id | purchase_date | units |
|------------|---------------|-------|
| 1          | Jan 10        | 100   |

If we join only using product_id:

| product_id | price | units |
|------------|-------|-------|
| 1          | 10    | 100   |
| 1          | 20    | 100   |

The same purchase is counted twice and associated
with an incorrect price.

Incorrect weighted average:

(10 * 100 + 20 * 100) / 200 = 15

Correct weighted average:

(10 * 100) / 100 = 10

The date-range condition prevents this error.

### Real-World Applications

- Historical product pricing.
- Employee salary history.
- Subscription plans.
- Tax rates that change over time.
- Currency exchange rates.
- Insurance policies.
- Seasonal discounts.
- Hotel pricing.

These systems often use effective start and end dates
to determine which historical value applies to an event.

## Important Concept 5: LEFT JOIN and Missing Sales

The Prices table contains products that may never
have been sold.

An INNER JOIN would exclude these products.

LEFT JOIN preserves them and fills the missing
UnitsSold columns with NULL.

For example:

| product_id | price | units |
|------------|-------|-------|
| 3          | 50    | NULL  |

The calculations become:

price * units = NULL

SUM(price * units) = NULL

SUM(units) = NULL

NULL / NULL = NULL

ROUND(NULL, 2) = NULL

Finally:

IFNULL(NULL, 0) = 0

This produces the required average selling price.

## Important Concept 6: IFNULL()

IFNULL() is a MySQL function that replaces NULL
with a specified alternative value.

### Syntax

```sql
IFNULL(expression, replacement_value)
```

If expression is not NULL, IFNULL() returns it.

Otherwise, it returns replacement_value.

### Examples

```sql
select ifnull(null, 0);
-- Output: 0
```

```sql
select ifnull(25.50, 0);
-- Output: 25.50
```

```sql
select ifnull(0, 100);
-- Output: 0
```

Zero is not NULL, so it is not replaced.

### Application in This Problem

```sql
ifnull(
    round(sum(p.price * u.units) / sum(u.units), 2),
    0
)
```

The weighted average is calculated first.

If the result is NULL, it is replaced with zero.

Otherwise, the rounded average is returned.

## Important Concept 7: IFNULL() vs COALESCE()

Both can be used to handle NULL values.

### IFNULL()

```sql
ifnull(average_price, 0)
```

### COALESCE()

```sql
coalesce(average_price, 0)
```

| Feature | IFNULL() | COALESCE() |
|---------|----------|------------|
| Number of arguments | Exactly two | Multiple |
| Standard SQL | No | Yes |
| MySQL support | Yes | Yes |
| Purpose | Replace NULL | First non-NULL value |
| Portability | Lower | Higher |

Example:

```sql
select coalesce(null, null, 50, 100);
-- Output: 50
```

COALESCE() returns the first non-NULL argument.

Both functions are suitable for this problem.

IFNULL() is concise for MySQL, while COALESCE()
is useful when SQL portability is important.

## Important Concept 8: NULLIF() and Division by Zero

NULLIF() compares two expressions.

### Syntax

```sql
NULLIF(expression1, expression2)
```

- Returns NULL if both expressions are equal.
- Otherwise, returns expression1.

Examples:

```sql
select nullif(0, 0);
-- Output: NULL
```

```sql
select nullif(150, 0);
-- Output: 150
```

In production applications, division by zero
should be handled explicitly.

A defensive version of the denominator is:

```sql
nullif(sum(u.units), 0)
```

This converts a zero denominator into NULL.

The resulting NULL can then be handled using IFNULL()
or COALESCE().

```sql
coalesce(
    sum(p.price * u.units) / nullif(sum(u.units), 0),
    0
)
```

MySQL normally returns NULL for division by zero
in a SELECT expression, although warnings and
behavior in other statement contexts may depend
on SQL mode.

Explicit NULLIF() makes the intended handling clearer.

## Important Concept 9: ON vs WHERE in LEFT JOIN

The date-range condition must be placed carefully.

### Correct Approach

```sql
from Prices p
left join UnitsSold u
on p.product_id = u.product_id
and u.purchase_date between p.start_date and p.end_date
```

The date condition determines which purchases
match each price interval.

Unmatched price records are preserved.

### Incorrect Approach

```sql
from Prices p
left join UnitsSold u
on p.product_id = u.product_id
where u.purchase_date between p.start_date and p.end_date
```

For a product without sales:

u.purchase_date = NULL

The BETWEEN comparison evaluates to UNKNOWN.

WHERE removes rows whose condition is not TRUE.

Consequently, products without sales disappear
from the result.

This violates the problem requirements.

Conditions that determine eligible right-table
matches generally belong in ON when unmatched
left-table records must be preserved.

## Important Concept 10: Composite Primary Key

The Prices table has the following composite key:

```sql
PRIMARY KEY (product_id, start_date, end_date)
```

The combination of these three columns must be unique.

A product may appear in multiple rows because
its price can change over time.

However, a composite primary key alone does not
prevent overlapping date intervals.

For example, the following intervals have
different composite key values:

| product_id | start_date | end_date |
|------------|------------|----------|
| 1          | Jan 1      | Jan 20   |
| 1          | Jan 10     | Jan 31   |

Both records could satisfy the primary key constraint,
even though their date intervals overlap.

The problem separately guarantees non-overlapping
price intervals.

This guarantee is essential because it prevents
a single purchase from matching multiple prices.

In production systems, overlapping intervals may
need additional validation or database constraints.

## Important Concept 11: Duplicate Sales Records

The UnitsSold table permits duplicate records.

For example:

| product_id | purchase_date | units |
|------------|---------------|-------|
| 1          | 2025-01-10    | 10    |
| 1          | 2025-01-10    | 10    |

These records must both contribute to total units
and total revenue.

At a unit price of 20:

Total Units = 10 + 10 = 20

Total Revenue = 200 + 200 = 400

Using DISTINCT to remove duplicate sales would
change the contribution of those records.

If other sales occur at different prices, removing
duplicates can also change the weighted average.

Therefore, valid repeated sales must be preserved.

## Important Concept 12: Rounding and Numeric Precision

ROUND() should be applied after the complete
weighted average has been calculated.

For example:

Total Revenue = 800

Total Units = 115

Average Price:

800 / 115 = 6.956521739...

Rounded Result:

6.96

### MySQL Division Operators

MySQL supports both fractional division and
integer division.

```sql
select 5 / 2;
-- Output: 2.5000
```

```sql
select 5 div 2;
-- Output: 2
```

The original query correctly uses /.

Using DIV would truncate the fractional component
before rounding and could produce incorrect results.

For production financial systems, DECIMAL is often
preferred over FLOAT or DOUBLE when exact decimal
arithmetic is required.

## Alternative Approach 1: COALESCE() and NULLIF()

```sql
select p.product_id,
       coalesce(
           round(
               sum(p.price * u.units) /
               nullif(sum(u.units), 0),
               2
           ),
           0
       ) as average_price
from Prices p
left join UnitsSold u
on p.product_id = u.product_id
and u.purchase_date between p.start_date and p.end_date
group by p.product_id;
```

This version explicitly handles a possible zero
denominator and replaces missing averages with zero.

COALESCE() and NULLIF() are standard SQL expressions.

The original IFNULL() solution is simpler and
correct for the given MySQL problem.

This alternative is useful when writing more
defensive production SQL.

## Alternative Approach 2: Replace BETWEEN With Comparisons

```sql
select p.product_id,
       ifnull(
           round(sum(p.price * u.units) / sum(u.units), 2),
           0
       ) as average_price
from Prices p
left join UnitsSold u
on p.product_id = u.product_id
and u.purchase_date >= p.start_date
and u.purchase_date <= p.end_date
group by p.product_id;
```

The two explicit comparisons are logically
equivalent to BETWEEN.

Neither formulation is inherently faster.

BETWEEN is generally more concise for an
inclusive date range.

## Alternative Approach 3: Pre-Aggregation Using a CTE

Multiple purchases of the same product on the
same date share the same applicable price.

Therefore, sales can first be grouped by
product_id and purchase_date.

```sql
with daily_sales as (
    select product_id,
           purchase_date,
           sum(units) as total_units
    from UnitsSold
    group by product_id, purchase_date
)
select p.product_id,
       coalesce(
           round(
               sum(p.price * d.total_units) /
               nullif(sum(d.total_units), 0),
               2
           ),
           0
       ) as average_price
from Prices p
left join daily_sales d
on p.product_id = d.product_id
and d.purchase_date between p.start_date and p.end_date
group by p.product_id;
```

### How It Works

1. Group purchases by product and purchase date.
2. Calculate the total units sold on each date.
3. Match these daily totals with applicable prices.
4. Calculate total revenue and total units.
5. Calculate the weighted average.

### Example

Original sales:

| product_id | purchase_date | units |
|------------|---------------|-------|
| 1          | 2025-01-10    | 10    |
| 1          | 2025-01-10    | 20    |
| 1          | 2025-01-10    | 30    |

Pre-aggregated result:

| product_id | purchase_date | total_units |
|------------|---------------|-------------|
| 1          | 2025-01-10    | 60          |

Instead of joining three sales records,
we join one aggregated record.

The total revenue remains unchanged because all
three purchases have the same applicable price.

### Advantages

- Can reduce intermediate join size.
- Preserves the total contribution of duplicate sales.
- Separates daily aggregation from pricing logic.
- May improve performance for large sales datasets
  containing many purchases on the same date.

However, pre-aggregation introduces additional work.

Actual performance depends on data distribution,
indexes and the database execution plan.

## Alternative Approach 4: Aggregate Actual Sales First

```sql
with sales_summary as (
    select p.product_id,
           sum(p.price * u.units) as total_revenue,
           sum(u.units) as total_units
    from Prices p
    inner join UnitsSold u
    on p.product_id = u.product_id
    and u.purchase_date between p.start_date and p.end_date
    group by p.product_id
),
products as (
    select distinct product_id
    from Prices
)
select p.product_id,
       coalesce(
           round(
               s.total_revenue /
               nullif(s.total_units, 0),
               2
           ),
           0
       ) as average_price
from products p
left join sales_summary s
on p.product_id = s.product_id;
```

### Explanation

The first CTE calculates revenue and unit totals
for products with actual matching sales.

The second CTE generates one row per product.

The final LEFT JOIN restores products without sales.

This approach separates sales aggregation from
missing-product handling.

It may be useful for reports that need to reuse
the calculated revenue and unit totals.

The original solution is more concise for this
particular problem.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| Original LEFT JOIN + IFNULL() | Simple and concise |
| COALESCE() + NULLIF() | Explicit zero-denominator handling |
| Explicit date comparisons | Clear boundary conditions |
| Daily sales pre-aggregation | Potentially smaller join result |
| Sales summary + LEFT JOIN | Separates reporting stages |

All approaches are intended to produce the same
result under the problem's constraints.

No approach is universally faster.

## Common Incorrect Approach 1: Using AVG(price)

```sql
select p.product_id,
       round(avg(p.price), 2) as average_price
from Prices p
join UnitsSold u
on p.product_id = u.product_id
and u.purchase_date between p.start_date and p.end_date
group by p.product_id;
```

AVG(price) gives equal weight to each joined
sales record.

However, different sales records can represent
different quantities.

The weight must be the number of units sold.

The correct calculation is:

```sql
sum(p.price * u.units) / sum(u.units)
```

## Common Incorrect Approach 2: Using COUNT() Instead of SUM(units)

```sql
sum(p.price * u.units) / count(u.units)
```

COUNT(u.units) counts the number of sales records
having non-NULL quantities.

It does not count the total number of units sold.

Consider:

| price | units |
|-------|-------|
| 10    | 100   |
| 20    | 20    |

Total Revenue:

1000 + 400 = 1400

COUNT(units) = 2

SUM(units) = 120

Incorrect Result:

1400 / 2 = 700

Correct Result:

1400 / 120 = 11.67

The denominator must be SUM(units).

## Common Incorrect Approach 3: Missing Date-Range Condition

```sql
on p.product_id = u.product_id
```

This associates a sale with every recorded price
interval of the product.

It can count the same sale multiple times and
apply incorrect historical prices.

The purchase date must be matched against the
price's effective interval.

## Common Incorrect Approach 4: Using INNER JOIN

```sql
from Prices p
inner join UnitsSold u
on p.product_id = u.product_id
and u.purchase_date between p.start_date and p.end_date
```

Products without matching sales are excluded.

The problem requires those products to appear
with an average price of zero.

LEFT JOIN is required in the original approach.

## Common Incorrect Approach 5: Missing IFNULL()

```sql
round(sum(p.price * u.units) / sum(u.units), 2)
```

For products without sales, the aggregate
expressions return NULL.

The calculated average is also NULL.

The expected output is zero.

This was the only missing condition in the
initial version of the solution.

The updated solution correctly handles it:

```sql
ifnull(
    round(sum(p.price * u.units) / sum(u.units), 2),
    0
)
```

## Common Incorrect Approach 6: Incorrect NULL Handling

```sql
sum(ifnull(p.price * u.units, 0)) /
sum(ifnull(u.units, 0))
```

For a product without sales:

Numerator = 0

Denominator = 0

The expression attempts to calculate 0 / 0.

Replacing individual NULL values does not resolve
the undefined division.

The final result must be handled, or the denominator
must be protected with NULLIF().

## Common Incorrect Approach 7: Moving Date Conditions Into WHERE

```sql
where u.purchase_date between p.start_date and p.end_date
```

This removes the NULL-padded rows generated
for unmatched price records.

Consequently, products without sales may disappear.

Keep the range condition inside ON to preserve
the required LEFT JOIN behavior.

## Common Incorrect Approach 8: Incorrect GROUP BY

```sql
group by p.product_id, p.price
```

This calculates a separate weighted average
for each distinct price of each product.

The problem requires one overall average
selling price per product.

Therefore:

```sql
group by p.product_id
```

is the correct grouping.

## Common Incorrect Approach 9: Removing Duplicate UnitsSold Rows

```sql
select distinct product_id, purchase_date, units
from UnitsSold
```

The problem permits repeated sales records.

Removing them can change the quantity sold
at each price.

As a result, the calculated weighted average
may become incorrect.

## Common Incorrect Approach 10: Exclusive Date Boundaries

```sql
u.purchase_date > p.start_date
and u.purchase_date < p.end_date
```

This incorrectly excludes purchases occurring
on the start date or end date.

Both boundary dates belong to the price interval.

BETWEEN or inclusive comparisons must be used.

## Common Incorrect Approach 11: Averaging Individual Period Averages

Suppose a product has two periods:

| Period | Average Price | Units Sold |
|--------|---------------|------------|
| 1      | 10            | 100        |
| 2      | 20            | 20         |

Calculating:

(10 + 20) / 2 = 15

is incorrect because it gives equal importance
to periods with different sales quantities.

The overall average must be weighted:

(10 * 100 + 20 * 20) / 120

= 1400 / 120

= 11.67

When combining averages, their original weights
must be preserved.

## Logical Query Execution Order

Although the query begins with SELECT,
its logical processing order is:

1. FROM: Access the Prices table.
2. LEFT JOIN and ON: Match product IDs and
   applicable price intervals.
3. LEFT JOIN preservation: Retain unmatched
   price records with NULL sales columns.
4. GROUP BY: Group records according to product_id.
5. SUM(): Calculate total revenue and total units
   within each product group.
6. Division: Calculate the weighted average.
7. ROUND(): Round the average to two decimal places.
8. IFNULL(): Replace missing averages with zero.
9. SELECT: Return product_id and average_price.

SUM(), division, ROUND() and IFNULL() are parts
of the aggregate SELECT expression.

The database optimizer may use a different physical
execution strategy while preserving the logical result.

## Complexity Analysis

Let:

- N = Number of price interval records.
- M = Number of sales records.
- P = Number of distinct products.
- J = Number of rows produced by the LEFT JOIN.

Because price intervals do not overlap for a product,
each sale can match at most one price interval.

Unmatched price intervals contribute one
NULL-padded row each.

Therefore:

J <= N + M

The final output contains P rows.

### Nested Loop Join Without Indexes

If each price interval is compared with every
sales record:

- Join Time Complexity: O(N * M + J)
- Expected hash-based aggregation: O(J)
- Aggregation Space Complexity: O(P)

This represents a possible inefficient plan.

### Indexed Nested Loop Join

A composite B-tree index on:

UnitsSold(product_id, purchase_date)

may support equality matching on product_id
followed by a date-range lookup.

Under an efficient indexed lookup strategy:

- Join Time Complexity: O(N log(M + 1) + J)
- Expected hash-based aggregation: O(J)
- Additional space depends on the execution plan.

### Product-Based Hash Join

The database may first match records by product_id
using a hash structure.

The date-range condition must still be evaluated
for candidate matches.

Let C be the number of candidate pairs sharing
the same product_id.

A possible cost is:

O(N + M + C)

When many price intervals and sales belong to
the same product, C can be large.

The presence of an equality condition does not
automatically make the entire date-range join linear.

### Pre-Aggregation Approach

Let D be the number of distinct product-date
combinations in UnitsSold.

Daily sales pre-aggregation can reduce M sales
records to D aggregated records.

If D is much smaller than M, fewer records may
need to participate in the date-range join.

The benefit depends on the cost of aggregation
and the subsequent join strategy.

Actual performance depends on indexes, data
distribution, memory, statistics and the
physical execution plan.

## Performance Considerations

### 1. Composite Index on UnitsSold

A suitable production index could be:

```sql
create index idx_units_product_date
on UnitsSold(product_id, purchase_date);
```

The index follows the structure of the join:

- product_id is used for equality matching.
- purchase_date is used for range matching.

This may enable efficient retrieval of sales
within a particular product's price interval.

### 2. Covering Index

For a frequently executed reporting query,
another possible index is:

```sql
create index idx_units_product_date_units
on UnitsSold(product_id, purchase_date, units);
```

Because units is also available from the index,
some execution plans may avoid additional
table-row lookups.

However, the larger index requires additional
storage and write maintenance.

It should be considered according to the workload.

### 3. Composite Primary Key on Prices

The primary key contains:

(product_id, start_date, end_date)

Its leading product_id column can help locate
price intervals belonging to a specific product.

An ordinary B-tree index does not automatically
optimize every combination of interval conditions.

The optimizer must determine an appropriate
access strategy.

### 4. Preserve Non-Overlapping Intervals

Overlapping intervals can produce multiple
matching prices for a single sale.

This can inflate revenue and quantity totals.

Ensuring correct temporal data is important
for both correctness and efficient processing.

### 5. Avoid Unnecessary DISTINCT

Duplicate sales records are valid.

Removing them can alter the weighted average
and introduce unnecessary sorting or hashing.

### 6. Pre-Aggregate Sales When Appropriate

When many transactions occur for the same
product on the same date, pre-aggregation
may reduce the amount of data involved in joining.

This is particularly useful in reporting and
analytical workloads.

### 7. Inspect the Execution Plan

```sql
explain
select p.product_id,
       ifnull(
           round(sum(p.price * u.units) / sum(u.units), 2),
           0
       ) as average_price
from Prices p
left join UnitsSold u
on p.product_id = u.product_id
and u.purchase_date between p.start_date and p.end_date
group by p.product_id;
```

EXPLAIN helps identify:

- Join order.
- Index utilization.
- Table scans.
- Estimated rows processed.
- Access methods.
- Temporary tables.
- Aggregation strategies.

Additional indexes and schema changes are not
necessary for submitting the LeetCode solution.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Product has no sales | Return zero |
| UnitsSold table is empty | Return zero for every product |
| Product has only one sale | Return its applicable unit price |
| Product has a constant price | Return that price if units were sold |
| Price changes over time | Calculate weighted average |
| Purchase occurs on start_date | Include |
| Purchase occurs on end_date | Include |
| Purchase falls outside a price interval | Do not match that interval |
| Duplicate sales records | Count every record |
| Multiple sales on the same date | Count all sold units |
| Some price intervals have no sales | Ignore their NULL sales contributions |
| Prices table is empty | Empty result |
| Total units equal zero | Return zero through NULL handling |
| Average has more than two decimal places | Round final result |

Overlapping intervals are excluded by the
problem constraints.

If they were allowed, additional business rules
would be required to determine the correct price.

## Interview Follow-up Questions

### 1. Why is AVG(price) incorrect?

AVG(price) gives equal importance to every
selected price record.

Different quantities may be sold at different prices.

The problem requires an average per unit sold,
so each price must be weighted by its quantity.

### 2. What is a weighted average?

A weighted average gives each value an importance
proportional to its associated weight.

Formula:

SUM(value * weight) / SUM(weight)

In this problem, the weights are the number
of units sold.

### 3. Why do we multiply price by units?

price represents the price of one unit.

Multiplying price by units calculates the
total revenue generated by that sale.

### 4. Why divide by SUM(units) instead of COUNT(*)?

COUNT(*) counts records.

SUM(units) counts the total quantity purchased.

One sales record can represent multiple units.

### 5. Why did you use LEFT JOIN?

The problem requires products without sales
to appear with an average selling price of zero.

INNER JOIN would exclude those products.

### 6. Why do we join using both product_id and dates?

A product can have different prices during
different periods.

Matching only product_id does not determine
which price applied when a sale occurred.

The purchase date identifies the applicable interval.

### 7. Is BETWEEN inclusive?

Yes.

BETWEEN includes both the lower and upper boundaries.

It is equivalent to:

```sql
purchase_date >= start_date
and purchase_date <= end_date
```

### 8. Why should the date condition remain inside ON?

ON determines which sales records match
a price interval.

WHERE can remove unmatched NULL-padded rows
after LEFT JOIN.

Moving the condition into WHERE may exclude
products without sales.

### 9. Why is IFNULL() required?

For a product without sales, the SUM()
expressions return NULL.

The weighted average consequently becomes NULL.

IFNULL() replaces that value with the required zero.

### 10. Can COALESCE() replace IFNULL()?

Yes.

```sql
coalesce(average_price, 0)
```

Both can handle a missing average.

COALESCE() is standard SQL and supports
multiple arguments.

### 11. What is the purpose of NULLIF()?

NULLIF() can convert a zero denominator into NULL.

```sql
nullif(sum(u.units), 0)
```

This explicitly handles the undefined
division-by-zero case.

### 12. Why is GROUP BY required?

The problem requires a separate average
selling price for every product.

GROUP BY product_id creates one aggregate
group per product.

Without grouping, the calculation would represent
one overall average across all products.

### 13. What happens if price intervals overlap?

A sale may match more than one price record.

This can count the same units multiple times
and apply multiple prices to the same purchase.

The problem avoids this ambiguity by guaranteeing
non-overlapping price intervals.

### 14. Does a composite primary key prevent overlapping dates?

Not by itself.

A composite key prevents duplicate combinations
of its column values.

Different date intervals can overlap while still
having different composite key values.

Additional validation is necessary if
non-overlapping intervals are required.

### 15. Why should duplicate sales records be preserved?

Each record contributes to the quantity sold
and the corresponding revenue.

Removing duplicates can change the weights
used in the average.

### 16. How would you calculate total revenue per product?

```sql
select p.product_id,
       coalesce(sum(p.price * u.units), 0) as total_revenue
from Prices p
left join UnitsSold u
on p.product_id = u.product_id
and u.purchase_date between p.start_date and p.end_date
group by p.product_id;
```

Instead of dividing by total units, return
the sum of sale revenues.

### 17. How would you return total units, total revenue
and average selling price together?

```sql
select p.product_id,
       coalesce(sum(u.units), 0) as total_units,
       coalesce(sum(p.price * u.units), 0) as total_revenue,
       coalesce(
           round(
               sum(p.price * u.units) /
               nullif(sum(u.units), 0),
               2
           ),
           0
       ) as average_price
from Prices p
left join UnitsSold u
on p.product_id = u.product_id
and u.purchase_date between p.start_date and p.end_date
group by p.product_id;
```

This provides three useful metrics for every product.

### 18. How would you find products whose average
selling price exceeds 100?

```sql
select p.product_id,
       round(
           sum(p.price * u.units) /
           nullif(sum(u.units), 0),
           2
       ) as average_price
from Prices p
join UnitsSold u
on p.product_id = u.product_id
and u.purchase_date between p.start_date and p.end_date
group by p.product_id
having sum(p.price * u.units) /
       nullif(sum(u.units), 0) > 100;
```

HAVING filters the aggregated weighted average.

The condition uses the unrounded average to
preserve the exact filtering threshold.

INNER JOIN is sufficient for this modified
requirement because products without sales
cannot satisfy the threshold.

### 19. How would you calculate monthly average
selling prices for each product?

```sql
select p.product_id,
       date_format(u.purchase_date, '%Y-%m') as sale_month,
       round(
           sum(p.price * u.units) /
           nullif(sum(u.units), 0),
           2
       ) as average_price
from Prices p
join UnitsSold u
on p.product_id = u.product_id
and u.purchase_date between p.start_date and p.end_date
group by p.product_id,
         date_format(u.purchase_date, '%Y-%m');
```

This produces one weighted average for each
product and month having matching sales.

To include months without sales, a calendar-based
reporting grid would additionally be required.

### 20. Is the average of product-level averages equal
to the overall selling price across all products?

Not necessarily.

Consider:

Product A:

- Average Price = 10
- Units Sold = 100

Product B:

- Average Price = 30
- Units Sold = 10

Arithmetic average of product averages:

(10 + 30) / 2 = 20

Overall weighted average:

(10 * 100 + 30 * 10) / 110

= 1300 / 110

= 11.82

The first gives equal importance to products.

The second gives equal importance to individual
units sold.

These are different analytical metrics.

### 21. How would you optimize this query for millions
of sales records?

Possible approaches include:

- Composite index on product_id and purchase_date.
- Pre-aggregation of daily sales.
- Appropriate covering indexes.
- Maintaining revenue and quantity summary tables
  for frequently accessed reports.
- Inspecting actual execution plans.

The appropriate strategy depends on the database
workload and data distribution.

### 22. Why use DECIMAL instead of FLOAT in financial systems?

FLOAT and DOUBLE use approximate representations.

They may introduce small precision differences
during monetary calculations.

DECIMAL provides exact decimal representation
within its supported precision and scale.

It is often more appropriate for prices,
balances and financial reporting.

### 23. What is an equi-join versus a range join?

An equi-join uses equality-based matching.

Example:

```sql
p.product_id = u.product_id
```

A range join uses interval-based conditions.

Example:

```sql
u.purchase_date between p.start_date and p.end_date
```

The original query combines both types of conditions.

## Key Takeaways

- Weighted averages account for different quantities.
- AVG(price) is not generally equivalent to
  average selling price.
- SUM(price * units) calculates total sales revenue.
- SUM(units) calculates total units sold.
- COUNT() counts records, not quantities stored in them.
- Aggregate functions can operate on expressions.
- SUM() ignores NULL values.
- SUM() returns NULL when all input values are NULL.
- BETWEEN includes both boundary values.
- Date-range joins associate events with historical data.
- Multiple join conditions prevent incorrect matches.
- LEFT JOIN preserves products without sales.
- INNER JOIN excludes unmatched products.
- ON and WHERE behave differently with outer joins.
- IFNULL() replaces missing values.
- COALESCE() provides portable NULL handling.
- NULLIF() helps prevent division by zero.
- MySQL / performs fractional division.
- DIV performs integer division.
- ROUND() should be applied to the final calculation.
- GROUP BY creates separate product-level aggregates.
- Composite primary keys do not inherently prevent
  overlapping date intervals.
- Duplicate sales records must be preserved.
- Pre-aggregation can reduce intermediate join sizes.
- Composite indexes may support equality and range lookups.
- DECIMAL is useful for exact monetary calculations.
- Averages should not be combined without considering
  their original weights.
- SQL performance depends on the physical execution plan.
