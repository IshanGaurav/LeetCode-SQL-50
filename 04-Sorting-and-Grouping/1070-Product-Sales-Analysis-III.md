# 1070. Product Sales Analysis III

## Problem Link

[LeetCode - Product Sales Analysis III](https://leetcode.com/problems/product-sales-analysis-iii/)

**Difficulty:** Medium

**SQL Concepts:** MIN(), GROUP BY, IN Operator, Tuple Comparison, Subqueries, Correlated Subqueries, INNER JOIN, CTEs, Window Functions, RANK(), DENSE_RANK(), ROW_NUMBER(), NOT EXISTS, Composite Primary Keys, First-Occurrence Analysis

## Problem Understanding

We are given the following table:

### Sales

| Column     | Data Type |
|------------|-----------|
| sale_id    | int       |
| product_id | int       |
| year       | int       |
| quantity   | int       |
| price      | int       |

- (sale_id, year) is the composite primary key.
- Each record represents a product sale in a particular year.
- A product may have multiple sales in the same year.
- price represents the price per unit.

For every product, we need to identify its earliest
selling year and retrieve the sales records belonging
to that year.

The output must contain:

- product_id
- first_year
- quantity
- price

If a product has multiple sales in its first year,
all those sales must appear in the result.

The result can be returned in any order.

## Intuition

The Sales table contains historical sales records
for different products across multiple years.

We first need to identify the earliest year in
which each product was sold.

This can be achieved using:

```sql
select product_id, min(year)
from sales
group by product_id;
```

However, this query only returns the product ID
and its earliest selling year.

It does not retrieve the quantity and price
of the individual sales.

Therefore, we need another query that accesses
the original Sales table and retrieves records
matching the product ID and earliest year.

Matching only the year would be insufficient
because different products may have different
first selling years.

We must match both values together:

(product_id, year)

SQL supports multi-column comparisons using
the IN operator.

The inner query generates valid product-year
combinations.

The outer query retrieves every sales record
matching one of those combinations.

This preserves all sales occurring during
each product's first selling year.

## Observations

- A product may have sales records across multiple years.
- A product may have multiple sales in the same year.
- MIN(year) identifies the earliest selling year.
- GROUP BY product_id calculates the minimum year
  independently for each product.
- The inner query returns one product-year pair
  for every product.
- The outer query retrieves actual sales records.
- Tuple comparison matches product_id and year together.
- Matching only year may produce incorrect results.
- MIN(year) returns a value rather than a complete row.
- Quantity and price must come from the original records.
- Quantity must not be aggregated using SUM().
- Price must not be aggregated using AVG() or MIN().
- Multiple first-year sales must be retained.
- DISTINCT is unnecessary in the outer query.
- ROW_NUMBER() = 1 may incorrectly discard valid sales.
- RANK() and DENSE_RANK() preserve earliest-year ties.
- No explicit JOIN is necessary in the original approach.
- No ORDER BY clause is required.
- The result contains one row per qualifying sale,
  not necessarily one row per product.

## Approach

1. Access the Sales table inside a subquery.
2. Group records according to product_id.
3. Calculate MIN(year) for every product.
4. Return the product ID and its minimum selling year.
5. Access the original Sales table in the outer query.
6. Compare each (product_id, year) combination
   with the pairs returned by the subquery.
7. Retain only matching sales records.
8. Retrieve product_id, year, quantity and price.
9. Rename year to first_year.
10. Return all qualifying records.

## Dry Run

### Example Input: Sales

| sale_id | product_id | year | quantity | price |
|---------|------------|------|----------|-------|
| 1       | 100        | 2020 | 10       | 500   |
| 2       | 100        | 2020 | 15       | 550   |
| 3       | 100        | 2021 | 20       | 600   |
| 4       | 100        | 2022 | 25       | 650   |
| 5       | 200        | 2021 | 5        | 900   |
| 6       | 200        | 2021 | 8        | 950   |
| 7       | 200        | 2022 | 12       | 1000  |
| 8       | 300        | 2019 | 7        | 1200  |
| 9       | 300        | 2020 | 10       | 1300  |
| 10      | 400        | 2022 | 3        | 2000  |

There are ten sales records belonging to
four distinct products.

This example includes multiple sales within
the first selling year of products 100 and 200.

### Step 1: Execute the Subquery

```sql
select product_id, min(year)
from sales
group by product_id;
```

Group the records according to product_id.

Product 100:

2020, 2020, 2021, 2022

Minimum Year = 2020

Product 200:

2021, 2021, 2022

Minimum Year = 2021

Product 300:

2019, 2020

Minimum Year = 2019

Product 400:

2022

Minimum Year = 2022

### Intermediate Result

| product_id | min(year) |
|------------|-----------|
| 100        | 2020      |
| 200        | 2021      |
| 300        | 2019      |
| 400        | 2022      |

The subquery produces four valid combinations:

(100, 2020)

(200, 2021)

(300, 2019)

(400, 2022)

### Step 2: Apply Tuple Comparison

The outer WHERE condition is:

```sql
where (product_id, year) in (
    select product_id, min(year)
    from sales
    group by product_id
)
```

Conceptually, the condition checks membership
in the following set:

```sql
where (product_id, year) in (
    (100, 2020),
    (200, 2021),
    (300, 2019),
    (400, 2022)
)
```

### Step 3: Evaluate Every Sales Record

| sale_id | product_id | year | Tuple Matches? |
|---------|------------|------|----------------|
| 1       | 100        | 2020 | Yes            |
| 2       | 100        | 2020 | Yes            |
| 3       | 100        | 2021 | No             |
| 4       | 100        | 2022 | No             |
| 5       | 200        | 2021 | Yes            |
| 6       | 200        | 2021 | Yes            |
| 7       | 200        | 2022 | No             |
| 8       | 300        | 2019 | Yes            |
| 9       | 300        | 2020 | No             |
| 10      | 400        | 2022 | Yes            |

Notice that product 100 has two qualifying
sales records in 2020.

Product 200 also has two qualifying sales
records in 2021.

Both records must be retained for each product.

### Step 4: Filter the Sales Records

| sale_id | product_id | year | quantity | price |
|---------|------------|------|----------|-------|
| 1       | 100        | 2020 | 10       | 500   |
| 2       | 100        | 2020 | 15       | 550   |
| 5       | 200        | 2021 | 5        | 900   |
| 6       | 200        | 2021 | 8        | 950   |
| 8       | 300        | 2019 | 7        | 1200  |
| 10      | 400        | 2022 | 3        | 2000  |

### Step 5: Select the Required Columns

Retrieve:

- product_id
- year AS first_year
- quantity
- price

### Final Output

| product_id | first_year | quantity | price |
|------------|------------|----------|-------|
| 100        | 2020       | 10       | 500   |
| 100        | 2020       | 15       | 550   |
| 200        | 2021       | 5        | 900   |
| 200        | 2021       | 8        | 950   |
| 300        | 2019       | 7        | 1200  |
| 400        | 2022       | 3        | 2000  |

There are four distinct products but six
qualifying sales records.

This is expected because the required output
granularity is a first-year sale rather than
a single row per product.

## SQL Solution

```sql
# Write your MySQL query statement below

select

-- Retrieve the product ID
product_id ,

-- Retrieve the selling year and individual sale details
year  as first_year , quantity , price

from sales

-- Match each sale with its product's earliest selling year
where ((product_id, year) IN (

    -- Calculate the earliest selling year for every product
    select product_id, min(year)
    from sales
    group by product_id

))
```

The original SQL logic has been preserved.

The unnecessary outer parentheses can be removed
for readability without changing the result.

## Important Concept 1: MIN()

MIN() is an aggregate function that retrieves
the smallest non-NULL value from its input.

### Syntax

```sql
MIN(expression)
```

### Example

| year |
|------|
| 2022 |
| 2020 |
| 2021 |
| 2020 |

```sql
select min(year)
from Sales;
```

Result:

2020

MIN() identifies the earliest year regardless
of the physical ordering of records.

### Application in This Problem

```sql
select product_id, min(year)
from Sales
group by product_id;
```

The minimum year must be calculated separately
for every product.

MIN() alone, without GROUP BY, would calculate
the earliest year across the entire table.

## Important Concept 2: GROUP BY

GROUP BY divides records into groups according
to specified column values.

```sql
group by product_id
```

This creates a separate group for every product.

Within each group:

```sql
min(year)
```

calculates that product's first selling year.

### Group-Level vs Global Minimum

Using the dry-run example:

| Expression | Result |
|------------|--------|
| MIN(year) across all sales | 2019 |
| MIN(year) for product 100 | 2020 |
| MIN(year) for product 200 | 2021 |
| MIN(year) for product 300 | 2019 |
| MIN(year) for product 400 | 2022 |

A global minimum would only identify the
earliest year across all products.

The problem requires a separate minimum
for every product.

## Important Concept 3: MIN() Does Not Retrieve Complete Rows

Consider the following records:

| product_id | year | quantity | price |
|------------|------|----------|-------|
| 100        | 2020 | 10       | 500   |
| 100        | 2020 | 15       | 550   |
| 100        | 2021 | 20       | 600   |

The query:

```sql
select product_id,
       min(year)
from Sales
group by product_id;
```

returns:

| product_id | min(year) |
|------------|-----------|
| 100        | 2020      |

However, this does not automatically retrieve
the quantity and price from the matching sales.

An aggregate function returns an aggregate value,
not the complete record associated with that value.

The original table must be accessed again
to retrieve the matching sales.

Common solutions include:

- Tuple comparison.
- INNER JOIN with aggregated results.
- Correlated subqueries.
- Window functions.

This is a common SQL interview pattern
known as the group-wise minimum problem.

## Important Concept 4: Tuple Comparison

A tuple is an ordered collection of values.

SQL allows multiple column values to be
compared together.

For example:

```sql
where (product_id, year) = (100, 2020)
```

For non-NULL values, this is equivalent to:

```sql
where product_id = 100
and year = 2020
```

### Tuple Comparison With IN

```sql
where (product_id, year) in (
    (100, 2020),
    (200, 2021)
)
```

This is equivalent to:

```sql
where (product_id = 100 and year = 2020)
or (product_id = 200 and year = 2021)
```

Both values must match the same tuple.

### Application in This Problem

```sql
where (product_id, year) in (
    select product_id, min(year)
    from Sales
    group by product_id
)
```

The subquery returns two columns.

The outer tuple also contains two columns.

Their corresponding positions must match:

- product_id with product_id.
- year with the minimum year.

This preserves the relationship between
a product and its earliest selling year.

## Important Concept 5: Why Matching Only Year Is Incorrect

Consider the following dataset:

| product_id | year |
|------------|------|
| 100        | 2020 |
| 100        | 2021 |
| 200        | 2021 |

The first selling years are:

Product 100: 2020

Product 200: 2021

Consider the incorrect query:

```sql
select *
from Sales
where year in (
    select min(year)
    from Sales
    group by product_id
);
```

The subquery returns:

2020, 2021

All three sales records satisfy the condition.

However, the sale of product 100 in 2021
is not a first-year sale.

The query incorrectly includes it because
2021 is the first year of product 200.

### Correct Approach

```sql
where (product_id, year) in (
    select product_id, min(year)
    from Sales
    group by product_id
)
```

Valid pairs:

(100, 2020)

(200, 2021)

The pair (100, 2021) does not match.

This demonstrates why related columns
must be compared together.

## Important Concept 6: IN Operator

IN checks whether a value or tuple
matches an element in a specified set.

### Single-Column IN

```sql
where product_id in (100, 200, 300)
```

### Multi-Column IN

```sql
where (product_id, year) in (
    (100, 2020),
    (200, 2021)
)
```

### IN With a Subquery

```sql
where (product_id, year) in (
    select product_id, min(year)
    from Sales
    group by product_id
)
```

The valid combinations are generated
dynamically from the database.

### IN vs Equality

The equality operator compares a value
with a single value.

IN can compare against multiple values
or multiple tuples.

Since the subquery returns several
product-year pairs, IN is appropriate.

## Important Concept 7: Non-Correlated Subqueries

The original subquery is:

```sql
select product_id, min(year)
from Sales
group by product_id;
```

It does not reference any column
from the outer query.

Therefore, it is a non-correlated subquery.

It can be executed independently.

The database optimizer may materialize
its result, use a semi-join or apply
another suitable transformation.

We should not assume that the subquery
is executed separately for every outer row.

### Correlated Subquery

```sql
select s.product_id,
       s.year as first_year,
       s.quantity,
       s.price
from Sales s
where s.year = (
    select min(s2.year)
    from Sales s2
    where s2.product_id = s.product_id
);
```

The inner query references s.product_id
from the outer query.

Therefore, it is correlated.

### Comparison

| Feature | Non-Correlated | Correlated |
|---------|----------------|------------|
| References outer query | No | Yes |
| Can run independently | Yes | Not as written |
| Original solution | Yes | No |
| May return multiple rows | Yes | Depends on context |

Actual performance depends on the optimizer
and available indexes.

## Important Concept 8: Semi-Join

A semi-join returns records from one
relation when a matching record exists
in another relation.

It does not need to return the matching
right-side columns.

The original IN condition behaves like
a semi-join for the relevant non-NULL keys.

Conceptually:

Sales
    |
    | Match against first-year pairs
    v
Qualifying Sales Records

Unlike an ordinary INNER JOIN, IN does
not multiply outer rows merely because
multiple matching values exist in the
subquery result.

In this problem, the subquery produces
one pair per product anyway.

MySQL may transform eligible IN subqueries
into semi-join execution strategies.

The precise implementation depends on
the query and optimizer decisions.

## Important Concept 9: Composite Primary Key

The Sales table has the composite primary key:

```sql
PRIMARY KEY (sale_id, year)
```

The combination of sale_id and year
must be unique.

Neither component needs to be unique
independently.

### Valid Records

| sale_id | product_id | year |
|---------|------------|------|
| 1       | 100        | 2020 |
| 2       | 100        | 2020 |
| 1       | 200        | 2021 |

Every (sale_id, year) combination is unique.

Therefore, the records satisfy the
primary key constraint.

However, (product_id, year) is not unique.

A product may have multiple sales
during the same year.

This is why selecting only one record
per product would be incorrect.

## Important Concept 10: Data Granularity

Data granularity describes what one row
represents at a particular query stage.

### Original Table

One row represents an individual sale.

### Inner Subquery

One row represents a product and its
first selling year.

### Final Output

One row represents an individual sale
occurring during a product's first year.

The transformation is:

```text
Original Sales
      |
      | GROUP BY product_id + MIN(year)
      v
First Selling Year Per Product
      |
      | Match with original Sales
      v
All First-Year Sales Records
```

The inner query reduces the granularity.

The outer query restores the original
sale-level information for qualifying rows.

Understanding granularity is essential
when combining aggregation and filtering.

## Important Concept 11: Window Functions

Window functions calculate values across
related records without collapsing rows.

We can calculate each product's minimum year
alongside every sale:

```sql
select product_id,
       year,
       quantity,
       price,
       min(year) over (
           partition by product_id
       ) as earliest_year
from Sales;
```

### Intermediate Result

| product_id | year | quantity | earliest_year |
|------------|------|----------|---------------|
| 100        | 2020 | 10       | 2020          |
| 100        | 2020 | 15       | 2020          |
| 100        | 2021 | 20       | 2020          |
| 200        | 2021 | 5        | 2021          |
| 200        | 2022 | 12       | 2021          |

The original sales records remain available.

Filtering:

```sql
where year = earliest_year
```

in an outer query retrieves every
first-year sale.

This approach is related to the
MIN() window function used in
Game Play Analysis IV.

## Important Concept 12: ROW_NUMBER() vs RANK() vs DENSE_RANK()

This is one of the most important
interview concepts in this problem.

Consider a product with these selling years:

2020, 2020, 2021, 2022, 2022

Apply the three ranking functions:

| year | ROW_NUMBER() | RANK() | DENSE_RANK() |
|------|--------------|--------|--------------|
| 2020 | 1            | 1      | 1            |
| 2020 | 2            | 1      | 1            |
| 2021 | 3            | 3      | 2            |
| 2022 | 4            | 4      | 3            |
| 2022 | 5            | 4      | 3            |

### ROW_NUMBER()

Assigns a unique sequential number to each row.

Even when two records have the same year,
they receive different row numbers.

Filtering ROW_NUMBER() = 1 retains
only one earliest-year sale.

This is incorrect for the original problem.

### RANK()

Assigns equal ranks to tied values.

Gaps appear after ties.

Filtering RANK() = 1 retains both
sales from 2020.

This is correct.

### DENSE_RANK()

Assigns equal ranks to tied values
without leaving gaps.

Filtering DENSE_RANK() = 1 also
retains both sales from 2020.

This is correct.

### Comparison

| Function | Preserves Earliest-Year Ties? |
|----------|-------------------------------|
| ROW_NUMBER() = 1 | No |
| RANK() = 1 | Yes |
| DENSE_RANK() = 1 | Yes |
| MIN(year) comparison | Yes |

Use ROW_NUMBER() when exactly one record
is required.

Use RANK(), DENSE_RANK() or a minimum-value
comparison when all earliest records are required.

## Important Concept 13: DISTINCT and Valid Duplicate Output

Consider two different sales:

| sale_id | product_id | year | quantity | price |
|---------|------------|------|----------|-------|
| 1       | 100        | 2020 | 10       | 500   |
| 2       | 100        | 2020 | 10       | 500   |

Both are valid records because their
primary key combinations differ.

After selecting only the required columns:

| product_id | first_year | quantity | price |
|------------|------------|----------|-------|
| 100        | 2020       | 10       | 500   |
| 100        | 2020       | 10       | 500   |

The projected rows appear identical.

However, they represent two separate sales.

Using:

```sql
select distinct product_id,
       year as first_year,
       quantity,
       price
```

would remove one of those sales.

The problem requires every qualifying sale.

Therefore, DISTINCT should not be added
to the outer query.

This demonstrates the difference between
duplicate output values and duplicate
underlying records.

## Important Concept 14: Price vs Revenue

The price column represents the price
per unit rather than the total sale value.

For example:

Quantity = 10

Price = 500

Total Sale Value:

10 * 500 = 5000

The original problem asks for quantity
and price separately.

It does not require total revenue.

However, a hypothetical revenue calculation
would use:

```sql
quantity * price
```

For multiple sales, total revenue is:

```sql
sum(quantity * price)
```

This relates to the weighted calculations
covered in Average Selling Price.

## Alternative Approach 1: INNER JOIN With MIN()

```sql
select s.product_id,
       s.year as first_year,
       s.quantity,
       s.price
from Sales s
inner join (
    select product_id,
           min(year) as first_year
    from Sales
    group by product_id
) f
on s.product_id = f.product_id
and s.year = f.first_year;
```

### How It Works

First, calculate the earliest year
for every product.

Then join the aggregated result with
the original Sales table.

Both conditions are required:

```sql
s.product_id = f.product_id
```

```sql
s.year = f.first_year
```

The first condition matches the product.

The second condition matches the
earliest selling year.

### Advantages

- Explicitly represents the matching relationship.
- Retains every qualifying sales record.
- Can easily retrieve additional sales columns.
- May benefit from composite indexes.

The original tuple-IN solution is more concise.

Both are logically equivalent for valid
non-NULL product identifiers and selling years.

## Alternative Approach 2: Common Table Expression

```sql
with first_sales as (
    select product_id,
           min(year) as first_year
    from Sales
    group by product_id
)
select s.product_id,
       s.year as first_year,
       s.quantity,
       s.price
from Sales s
join first_sales f
on s.product_id = f.product_id
and s.year = f.first_year;
```

The CTE separates the minimum-year
calculation from the final matching stage.

This improves readability when
queries become more complex.

A CTE is not inherently faster than
a derived table.

MySQL 8.0 and later supports CTEs.

## Alternative Approach 3: MIN() Window Function

```sql
with sales_details as (
    select product_id,
           year,
           quantity,
           price,
           min(year) over (
               partition by product_id
           ) as earliest_year
    from Sales
)
select product_id,
       year as first_year,
       quantity,
       price
from sales_details
where year = earliest_year;
```

### How It Works

1. Partition sales according to product_id.
2. Calculate the minimum year for every partition.
3. Preserve all individual sales records.
4. Compare each sale's year with its minimum year.
5. Retain every matching record.

This approach does not require a second
logical reference to the Sales table.

However, window buffering and partition
processing may require additional resources.

Actual performance depends on the
physical execution plan.

## Alternative Approach 4: RANK()

```sql
with ranked_sales as (
    select product_id,
           year,
           quantity,
           price,
           rank() over (
               partition by product_id
               order by year
           ) as sales_rank
    from Sales
)
select product_id,
       year as first_year,
       quantity,
       price
from ranked_sales
where sales_rank = 1;
```

### Intermediate Result

| product_id | year | quantity | sales_rank |
|------------|------|----------|------------|
| 100        | 2020 | 10       | 1          |
| 100        | 2020 | 15       | 1          |
| 100        | 2021 | 20       | 3          |
| 100        | 2022 | 25       | 4          |

Both sales from 2020 receive rank 1.

Filtering rank 1 preserves both records.

### Important Observation

Do not add sale_id as a tie-breaker
inside the RANK() ordering:

```sql
order by year, sale_id
```

Different sale IDs would no longer be tied,
even if their selling years were identical.

For this problem, ties must be defined
using year alone.

## Alternative Approach 5: DENSE_RANK()

```sql
with ranked_sales as (
    select product_id,
           year,
           quantity,
           price,
           dense_rank() over (
               partition by product_id
               order by year
           ) as sales_rank
    from Sales
)
select product_id,
       year as first_year,
       quantity,
       price
from ranked_sales
where sales_rank = 1;
```

DENSE_RANK() assigns the same rank
to all sales from the same year.

Unlike RANK(), it does not leave gaps.

For selecting rank 1, both functions
produce equivalent results.

DENSE_RANK() becomes particularly useful
when finding the second or third
distinct selling year.

## Alternative Approach 6: Correlated Subquery

```sql
select s.product_id,
       s.year as first_year,
       s.quantity,
       s.price
from Sales s
where s.year = (
    select min(s2.year)
    from Sales s2
    where s2.product_id = s.product_id
);
```

For every candidate sales record,
the subquery determines the earliest
selling year of the corresponding product.

The outer record qualifies when
its year equals that minimum.

This formulation directly expresses
the problem's requirement.

Without appropriate indexes or optimizer
transformations, repeated evaluations
may be expensive.

## Alternative Approach 7: NOT EXISTS

```sql
select s.product_id,
       s.year as first_year,
       s.quantity,
       s.price
from Sales s
where not exists (
    select 1
    from Sales s2
    where s2.product_id = s.product_id
    and s2.year < s.year
);
```

### Intuition

A sale belongs to the first selling year
if no sale of the same product occurred
in an earlier year.

For product 100:

2020:

No earlier selling year exists.

The records qualify.

2021:

A sale exists in 2020.

The record does not qualify.

This is an example of an anti-join pattern.

Multiple sales in the same earliest year
are preserved because the comparison
uses a strict less-than operator.

## Alternative Approach 8: LEFT JOIN Anti-Join

```sql
select s.product_id,
       s.year as first_year,
       s.quantity,
       s.price
from Sales s
left join Sales earlier
on s.product_id = earlier.product_id
and earlier.year < s.year
where earlier.sale_id is null;
```

The LEFT JOIN searches for earlier
sales of the same product.

If no earlier sale exists, the
right-side columns become NULL.

The WHERE clause retains those records.

Since sale_id is part of the primary key,
it cannot be NULL in a matching row.

This provides a reliable unmatched-row check.

Although logically valid, this approach
may generate many intermediate matches
for products with long sales histories.

NOT EXISTS is often clearer for expressing
the same absence-of-earlier-record condition.

## Comparison of Approaches

| Approach | Preserves First-Year Ties | Main Advantage |
|----------|---------------------------|----------------|
| Tuple IN + MIN() | Yes | Original concise solution |
| INNER JOIN + MIN() | Yes | Explicit matching |
| CTE + JOIN | Yes | Readable processing stages |
| MIN() OVER() | Yes | Preserves individual rows |
| RANK() | Yes | Tie-aware ranking |
| DENSE_RANK() | Yes | Ranking distinct selling years |
| Correlated Subquery | Yes | Direct minimum-year comparison |
| NOT EXISTS | Yes | Absence-of-earlier-record logic |
| LEFT JOIN Anti-Join | Yes | Alternative unmatched-row pattern |
| ROW_NUMBER() = 1 | No | Incorrect for this requirement |

The original solution is correct,
concise and appropriate.

No alternative is guaranteed to be faster
without evaluating the execution plan.

## Common Incorrect Approach 1: Selecting Ungrouped Columns

```sql
select product_id,
       min(year) as first_year,
       quantity,
       price
from Sales
group by product_id;
```

quantity and price are neither aggregated
nor functionally dependent on product_id.

A product may have multiple sales
with different quantities and prices.

MySQL may reject this query when
ONLY_FULL_GROUP_BY is enabled.

Even with that mode disabled, the
returned quantity and price are not
guaranteed to belong to a first-year sale.

Additionally, GROUP BY would return
only one row per product.

The problem requires all first-year sales.

## Common Incorrect Approach 2: Matching Only the Minimum Year

```sql
where year in (
    select min(year)
    from Sales
    group by product_id
)
```

This loses the relationship between
each product and its minimum year.

A later sale of one product may match
the first selling year of another product.

Both product_id and year must be matched.

## Common Incorrect Approach 3: Using the Global Minimum

```sql
select product_id,
       year as first_year,
       quantity,
       price
from Sales
where year = (
    select min(year)
    from Sales
);
```

This retrieves sales from the earliest
year across the entire table.

In the dry-run example, that year is 2019.

Only product 300 would appear.

Products whose first sales occurred
in later years would be incorrectly omitted.

## Common Incorrect Approach 4: Using ROW_NUMBER()

```sql
with ranked_sales as (
    select *,
           row_number() over (
               partition by product_id
               order by year
           ) as rn
    from Sales
)
select product_id,
       year as first_year,
       quantity,
       price
from ranked_sales
where rn = 1;
```

This retains exactly one sale per product.

However, multiple sales can occur
during the earliest year.

Use RANK(), DENSE_RANK() or MIN()
instead.

## Common Incorrect Approach 5: Using DISTINCT

```sql
select distinct product_id,
       year as first_year,
       quantity,
       price
from Sales
where (product_id, year) in (
    select product_id, min(year)
    from Sales
    group by product_id
);
```

DISTINCT may collapse two separate sales
having identical projected values.

Both sales must be returned.

## Common Incorrect Approach 6: Using SUM(quantity)

```sql
select product_id,
       min(year) as first_year,
       sum(quantity) as quantity
from Sales
group by product_id;
```

This aggregates quantities across
all selling years.

Even if the records were first filtered
to the earliest year, summing quantities
would change the output granularity.

The problem requests individual
sale quantities.

## Common Incorrect Approach 7: Independent MIN() Functions

```sql
select product_id,
       min(year) as first_year,
       min(quantity) as quantity,
       min(price) as price
from Sales
group by product_id;
```

Each MIN() is evaluated independently.

The minimum year, minimum quantity
and minimum price may come from
different records.

The resulting combination may not
represent any actual sale.

The actual first-year records must
be retrieved instead.

## Common Incorrect Approach 8: Grouping by Product and Year

```sql
select product_id,
       min(year)
from Sales
group by product_id, year;
```

Each group represents a particular
product-year combination.

Since all records in a group have
the same year, MIN(year) returns
that group's year.

This produces every selling year
rather than only the earliest year.

The inner query must group
by product_id alone.

## Common Incorrect Approach 9: Using MAX(year)

```sql
select product_id,
       max(year)
from Sales
group by product_id;
```

MAX(year) identifies the latest selling
year rather than the earliest.

Use MIN(year) for the original requirement.

## Common Incorrect Approach 10: Joining Only on product_id

```sql
select s.product_id,
       s.year,
       s.quantity,
       s.price
from Sales s
join (
    select product_id,
           min(year) as first_year
    from Sales
    group by product_id
) f
on s.product_id = f.product_id;
```

Every sale of a product matches its
aggregated product record.

Without the year comparison, later
sales are not excluded.

The complete join condition must include:

```sql
on s.product_id = f.product_id
and s.year = f.first_year
```

## Common Incorrect Approach 11: Ranking in Descending Order

```sql
rank() over (
    partition by product_id
    order by year desc
)
```

Filtering rank 1 would return all
sales from the latest selling year.

Ascending order is required for
the earliest year.

## Common Incorrect Approach 12: Using <= in NOT EXISTS

```sql
where not exists (
    select 1
    from Sales s2
    where s2.product_id = s.product_id
    and s2.year <= s.year
)
```

The inner query can match the current
record itself.

As a result, NOT EXISTS becomes false
even for the earliest-year sale.

Use a strict comparison:

```sql
and s2.year < s.year
```

Only genuinely earlier sales
should disqualify a record.

## Common Incorrect Approach 13: Filtering Historical Data Too Early

Suppose product 100 was first sold
in 2020 and also sold in 2022.

Applying:

```sql
where year >= 2022
```

before calculating MIN(year) would
make 2022 appear to be the first year.

However, that is only the earliest
year within the filtered data.

It is not the product's actual
first selling year.

The original problem requires the
minimum across the complete Sales table.

## Logical Query Execution Order

The original solution contains
two query levels.

### Inner Query

1. FROM:
   Access the Sales table.

2. GROUP BY:
   Create a separate group for each product.

3. Aggregate evaluation:
   Calculate MIN(year) for each group.

4. SELECT:
   Return product ID and minimum year.

### Outer Query

1. FROM:
   Access the original Sales table.

2. WHERE:
   Check whether each product-year pair
   belongs to the subquery result.

3. SELECT:
   Return product_id, year, quantity
   and price.

4. Alias assignment:
   Rename year to first_year.

This describes the logical result
of the query.

The physical execution strategy may
differ because the optimizer can
reorder operations or transform
the subquery.

## Mathematical Proof of Correctness

Let S(p) represent the set of sales
belonging to product p.

Define:

F(p) = MIN(year of every sale in S(p))

F(p) represents the first selling
year of product p.

The subquery produces the set:

T = {(p, F(p)) for every product p}

For an arbitrary sale s, let:

p(s) = Product ID of sale s

y(s) = Selling year of sale s

The outer WHERE condition retains
sale s exactly when:

(p(s), y(s)) belongs to T

By the definition of T, this is
equivalent to:

y(s) = F(p(s))

Therefore, every retained sale belongs
to the earliest selling year of
its corresponding product.

Conversely, every sale occurring
in its product's earliest year
matches a pair in T and is retained.

Since IN filters records without
collapsing qualifying rows, all
first-year sales are preserved.

Hence, the original query is correct
for the intended product and year data.

## Complexity Analysis

Let:

- N = Total number of sales records.
- P = Number of distinct products.
- K = Number of qualifying first-year sales.

The inner query produces P records.

The final query produces K records.

For valid nonempty product groups:

P <= K <= N

### Step 1: Calculate First Selling Years

Assuming a full scan and efficient
hash-based aggregation:

Expected Time Complexity: O(N)

Auxiliary Space Complexity: O(P)

A conceptual hash map could maintain:

```text
100 -> 2020
200 -> 2021
300 -> 2019
400 -> 2022
```

For each sale, update the stored
minimum year if necessary.

### Step 2: Match Original Sales

If the first-year results are stored
in an efficient hash structure,
every sales record can be checked
against its product's minimum year.

Expected Matching Time: O(N)

Auxiliary Space: O(P)

### Overall Expected Complexity

Under a suitable hash-based aggregation
and matching strategy:

Time Complexity: O(N)

Auxiliary Space Complexity: O(P)

Output Storage: O(K)

These estimates exclude database-specific
buffers and temporary storage.

### Sort-Based Aggregation

If the database must sort records
before grouping:

Sorting Complexity: O(N log N)

Aggregation Complexity: O(N)

The final matching stage depends
on the chosen join or membership strategy.

### Window Function Approach

If records must be sorted according
to product_id and year:

Sorting Complexity: O(N log N)

Window Evaluation: O(N)

Filtering: O(N)

Overall Time Complexity:

O(N log N)

Additional buffering or materialization
may require O(N) space.

### Correlated Subquery Approach

Without suitable indexes or optimizer
transformations, a subquery may scan
many sales records for each outer row.

Possible Worst-Case Time:

O(N^2)

An appropriate composite index can
substantially improve lookups.

### Important Clarification

These are possible algorithmic strategies,
not guaranteed MySQL execution plans.

Actual performance depends on:

- Indexes.
- Data distribution.
- Number of products.
- Sales records per product.
- Available memory.
- Aggregation strategy.
- Subquery transformations.
- Database optimizer decisions.

## Performance Considerations

### 1. Existing Primary Key

The existing primary key is:

```sql
PRIMARY KEY (sale_id, year)
```

This ensures the uniqueness of sales
identified by sale_id and year.

However, product_id is not the leading
column of this index.

Therefore, this key does not directly
provide the desired product-year ordering.

### 2. Composite Index on Product and Year

A useful production index could be:

```sql
create index idx_sales_product_year
on Sales(product_id, year);
```

This index organizes records primarily
by product and then by year.

It may support:

- Grouping by product_id.
- Minimum-year lookups.
- Product-year tuple matching.
- JOIN conditions.
- Correlated subqueries.
- NOT EXISTS checks.

Certain MySQL execution plans may also
benefit from index-based MIN() optimizations.

### 3. Covering Index

A possible covering index is:

```sql
create index idx_sales_first_year
on Sales(product_id, year, quantity, price);
```

This contains every column required
by the original query.

Depending on the execution plan,
the database may retrieve the required
data directly from the index.

However, larger indexes increase:

- Storage requirements.
- Insert overhead.
- Update overhead.
- Index maintenance costs.

They should only be introduced when
the workload justifies them.

### 4. Leftmost Prefix Principle

Compare:

```sql
(product_id, year)
```

with:

```sql
(year, product_id)
```

The first index is primarily ordered
by product_id.

This more directly supports grouping
and minimum-year lookups per product.

The second index may be useful for
queries primarily filtering by year.

Index column order should reflect
the intended access patterns.

### 5. Avoid Unnecessary DISTINCT

DISTINCT introduces duplicate-elimination
work and may incorrectly discard
valid first-year sales.

The original query correctly avoids it.

### 6. Avoid Unnecessary Sorting

The problem allows any output order.

Therefore, ORDER BY is unnecessary.

Adding it could introduce sorting work
without satisfying an additional requirement.

### 7. IN vs JOIN Performance

Neither IN nor JOIN is universally faster.

MySQL may transform an eligible IN
subquery into an efficient semi-join
or materialize its result.

An INNER JOIN may benefit from
appropriate indexed lookups.

The execution plan should determine
which strategy is preferable.

### 8. Inspect the Execution Plan

```sql
explain
select product_id,
       year as first_year,
       quantity,
       price
from Sales
where (product_id, year) in (
    select product_id, min(year)
    from Sales
    group by product_id
);
```

EXPLAIN can help identify:

- Table scans.
- Index scans.
- Subquery materialization.
- Join strategies.
- Estimated rows examined.
- Temporary table usage.
- Grouping operations.

Where supported, EXPLAIN ANALYZE
can provide actual execution statistics.

Additional indexes and schema modifications
are not required for the LeetCode submission.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Product has only one sale | Return that sale |
| Product has multiple selling years | Return sales from earliest year |
| Product has multiple first-year sales | Return all of them |
| Every sale occurs in the same year | Return every sale |
| Different products have different first years | Evaluate independently |
| Different products share first year | Return matching sales for both |
| Later sale matches another product's first year | Exclude the later sale |
| Sales records are unordered | MIN(year) still works |
| sale_id is not chronological | Use year instead |
| Selling years are non-consecutive | Process normally |
| Multiple sales have identical quantity and price | Preserve every qualifying sale |
| Product has different prices in its first year | Preserve each individual price |
| Sales table is empty | Empty result |
| Product has never been sold | Cannot appear using Sales alone |

The composite primary key prevents
duplicate (sale_id, year) combinations.

It does not prevent multiple sales
for the same product and year.

For a hypothetical production dataset
containing NULL product IDs, additional
NULL-handling rules would be necessary
because ordinary equality and IN
comparisons do not match NULL values
in the usual way.

## Interview Follow-up Questions

### 1. What is the main challenge in this problem?

Identifying the first selling year
of each product and retrieving all
actual sales records from that year.

### 2. Why did you use MIN(year)?

MIN(year) identifies the earliest
selling year within each product group.

### 3. Why did you use GROUP BY product_id?

Every product may have a different
earliest selling year.

Grouping ensures that MIN() is
calculated independently for each product.

### 4. Why is GROUP BY alone insufficient?

GROUP BY produces one aggregate row
per product.

The problem requires individual
sales records containing quantity
and price.

There may be multiple qualifying
records per product.

### 5. What is tuple comparison?

Tuple comparison matches ordered
combinations of multiple values.

For example:

```sql
(product_id, year) = (100, 2020)
```

Both corresponding values must match.

### 6. Why must product_id and year be matched together?

A later sale of one product might occur
during another product's first year.

Matching both columns prevents
incorrect cross-product matches.

### 7. Is the original subquery correlated?

No.

It does not reference any value
from the outer query.

It can be evaluated independently.

### 8. Does the subquery execute once for every sale?

Not necessarily.

The optimizer may calculate the
first-year pairs once, materialize them
or transform the query.

The physical execution plan determines
the actual behavior.

### 9. Can INNER JOIN replace IN?

Yes.

First calculate the earliest year
for every product.

Then join the aggregated result with
Sales using both product_id and year.

### 10. Why is DISTINCT unnecessary?

Multiple sales may legitimately have
identical output values.

The requirement is to return all
first-year sales, including such records.

### 11. What is the composite primary key?

```sql
PRIMARY KEY (sale_id, year)
```

The combination uniquely identifies
a sales record.

### 12. Is (product_id, year) unique?

No.

A product may be sold multiple times
during the same year.

### 13. Why can't we use MIN(sale_id)?

A sale ID is an identifier.

It is not guaranteed to reflect
the chronological order of sales.

The earliest year must be identified
using the year column.

### 14. Does MIN(year) retrieve the corresponding quantity?

No.

MIN() returns only the minimum
value of its expression.

The original sales record must
be retrieved separately.

### 15. What is ONLY_FULL_GROUP_BY?

It is a MySQL SQL mode that prevents
ambiguous aggregate queries involving
non-aggregated columns that are not
properly grouped or functionally
dependent on the grouping columns.

### 16. Can ROW_NUMBER() solve this problem?

Filtering ROW_NUMBER() = 1 cannot
solve the original requirement in general.

It selects only one record per product.

Multiple earliest-year sales may exist.

RANK(), DENSE_RANK() or MIN()
comparison preserves those ties.

### 17. Why does RANK() work?

Sales with identical earliest years
receive the same rank.

All earliest-year sales receive rank 1.

### 18. What is the difference between RANK()
and DENSE_RANK()?

RANK() leaves gaps after tied ranks.

DENSE_RANK() does not leave gaps.

Both preserve ties and produce the
same result when filtering rank 1.

### 19. What is the difference between GROUP BY
and PARTITION BY?

GROUP BY collapses records into groups.

PARTITION BY defines groups for window
calculations while preserving the
individual input rows.

### 20. How would you retrieve the latest
selling year of every product?

```sql
select product_id,
       max(year) as latest_year
from Sales
group by product_id;
```

MAX() identifies the latest year.

### 21. How would you retrieve all sales
from each product's latest selling year?

```sql
select product_id,
       year as latest_year,
       quantity,
       price
from Sales
where (product_id, year) in (
    select product_id, max(year)
    from Sales
    group by product_id
);
```

The original pattern remains unchanged.

Only MIN() is replaced with MAX().

### 22. How would you find all sales from
the second distinct selling year?

```sql
with ranked_sales as (
    select *,
           dense_rank() over (
               partition by product_id
               order by year
           ) as year_rank
    from Sales
)
select product_id,
       year as second_year,
       quantity,
       price
from ranked_sales
where year_rank = 2;
```

DENSE_RANK() assigns consecutive ranks
to distinct selling years.

A product with sales in:

2020, 2020, 2023, 2025

receives ranks:

1, 1, 2, 3

Therefore, 2023 is selected.

Products sold in only one distinct year
do not appear.

### 23. Why not use RANK() = 2 to find
the second distinct selling year?

Consider:

| year | RANK() | DENSE_RANK() |
|------|--------|--------------|
| 2020 | 1      | 1            |
| 2020 | 1      | 1            |
| 2023 | 3      | 2            |

RANK() skips rank 2 because the
earliest year has two tied records.

DENSE_RANK() correctly identifies
the second distinct selling year.

### 24. How would you find the first three
distinct selling years of each product?

```sql
with ranked_sales as (
    select *,
           dense_rank() over (
               partition by product_id
               order by year
           ) as year_rank
    from Sales
)
select product_id,
       year,
       quantity,
       price
from ranked_sales
where year_rank <= 3;
```

This preserves all sales belonging
to each product's first three
distinct selling years.

### 25. How would you calculate the total
quantity sold in the first year?

```sql
select product_id,
       year as first_year,
       sum(quantity) as total_quantity
from Sales
where (product_id, year) in (
    select product_id, min(year)
    from Sales
    group by product_id
)
group by product_id, year;
```

First filter the relevant sales.

Then aggregate their quantities.

Unlike the original problem, this
modified requirement needs one
summary row per product.

### 26. How would you calculate first-year revenue?

```sql
select product_id,
       year as first_year,
       sum(quantity * price) as total_revenue
from Sales
where (product_id, year) in (
    select product_id, min(year)
    from Sales
    group by product_id
)
group by product_id, year;
```

For product 100 in the dry-run example:

Sale 1:

10 * 500 = 5000

Sale 2:

15 * 550 = 8250

Total first-year revenue:

5000 + 8250 = 13250

### 27. How would you calculate the average
selling price during the first year?

```sql
select product_id,
       year as first_year,
       round(
           sum(quantity * price) /
           nullif(sum(quantity), 0),
           2
       ) as average_price
from Sales
where (product_id, year) in (
    select product_id, min(year)
    from Sales
    group by product_id
)
group by product_id, year;
```

This calculates the quantity-weighted
average selling price.

For product 100:

Total Revenue = 13250

Total Quantity = 25

Average Selling Price:

13250 / 25 = 530.00

Using AVG(price) would instead return:

(500 + 550) / 2 = 525.00

That gives equal weight to sales records
rather than individual units.

### 28. How would you find products having
multiple sales in their first year?

```sql
select product_id,
       year as first_year,
       count(*) as sale_count
from Sales
where (product_id, year) in (
    select product_id, min(year)
    from Sales
    group by product_id
)
group by product_id, year
having count(*) > 1;
```

The WHERE clause identifies
first-year sales.

HAVING filters the resulting
aggregate groups.

### 29. How would you find products sold
in only one distinct year?

```sql
select product_id
from Sales
group by product_id
having count(distinct year) = 1;
```

A product can have multiple sales
within that single year.

COUNT(DISTINCT year) measures selling
years rather than individual sales.

### 30. How would you calculate the number
of distinct selling years per product?

```sql
select product_id,
       count(distinct year) as selling_years
from Sales
group by product_id;
```

This counts years in which sales
actually occurred.

It does not count missing years
between the first and last sale.

### 31. What is the difference between selling
years and selling lifespan?

Suppose a product has sales in:

2020, 2022, 2025

Distinct Selling Years:

3

Inclusive Selling-Year Span:

2025 - 2020 + 1 = 6

The first measures actual years
containing sales.

The second measures the complete
calendar span between first and last
selling years.

```sql
select product_id,
       count(distinct year) as selling_years,
       max(year) - min(year) + 1 as selling_year_span
from Sales
group by product_id;
```

### 32. How would you retrieve each product's
first-year revenue and latest-year revenue?

```sql
with year_bounds as (
    select product_id,
           min(year) as first_year,
           max(year) as latest_year
    from Sales
    group by product_id
)
select s.product_id,
       sum(
           case
               when s.year = y.first_year
               then s.quantity * s.price
               else 0
           end
       ) as first_year_revenue,
       sum(
           case
               when s.year = y.latest_year
               then s.quantity * s.price
               else 0
           end
       ) as latest_year_revenue
from Sales s
join year_bounds y
on s.product_id = y.product_id
group by s.product_id;
```

This combines grouped minimum and
maximum calculations with conditional
aggregation.

If a product was sold in only one year,
both revenue metrics are identical.

### 33. How would you identify products with
no sales?

Assume an additional product master table:

Product(product_id, product_name)

```sql
select p.product_id,
       p.product_name
from Product p
where not exists (
    select 1
    from Sales s
    where s.product_id = p.product_id
);
```

This is an anti-join pattern.

It requires a separate product table
because products without sales cannot
be discovered from Sales alone.

### 34. What index would you recommend?

A composite index on:

```sql
(product_id, year)
```

may support grouping, minimum-year
lookups and product-year matching.

The actual benefit must be confirmed
using the execution plan.

### 35. Is a window function always faster
than an aggregate subquery?

No.

A window function may require sorting,
buffering and processing every sales row.

A grouped subquery may benefit from
efficient index-based aggregation.

Performance depends on data distribution,
indexes, optimizer decisions and memory.

### 36. How would you optimize this query
for millions of sales records?

Possible approaches include:

- Evaluating a composite product-year index.
- Considering a covering index.
- Avoiding unnecessary DISTINCT operations.
- Avoiding unnecessary output sorting.
- Inspecting EXPLAIN ANALYZE.
- Maintaining first-selling-year summary
  data for frequently accessed reports.

Precomputed summaries introduce additional
consistency and maintenance requirements.

The appropriate solution depends
on the database workload.

## Relationship With Previous Problems

### 1068. Product Sales Analysis I

Used an INNER JOIN to retrieve
product information alongside sales.

The current problem focuses on
filtering sales by each product's
earliest selling year.

Both problems require understanding
the relationship between product-level
and sale-level information.

### 1174. Immediate Food Delivery II

Used:

```sql
min(order_date)
```

to identify the earliest order
of each customer.

The current problem uses:

```sql
min(year)
```

to identify the earliest selling
year of each product.

The important difference is that
Immediate Food Delivery II guarantees
one earliest order per customer.

The current problem permits multiple
sales in the earliest year.

All ties must be preserved.

### 550. Game Play Analysis IV

Used:

```sql
min(event_date) over (
    partition by player_id
)
```

to calculate the earliest login date
while preserving activity records.

The window-function alternative
in this problem uses:

```sql
min(year) over (
    partition by product_id
)
```

Both demonstrate group-level minimums
without collapsing individual rows.

### 1251. Average Selling Price

Used:

```sql
sum(price * units) / sum(units)
```

The first-year weighted average
extension of the current problem uses:

```sql
sum(price * quantity) / sum(quantity)
```

Both correctly account for different
quantities sold at different prices.

### 2356. Number of Unique Subjects Taught
by Each Teacher

Used:

```sql
count(distinct subject_id)
```

DISTINCT was necessary because the
required entity was a unique subject.

In the current problem, DISTINCT may
incorrectly eliminate separate sales.

This illustrates that duplicate handling
depends on the analytical requirement.

### 1141. User Activity for the Past 30 Days I

Used WHERE to restrict records to
a specific date range.

The current problem also filters
records according to time.

However, the relevant time boundary
is calculated separately for each
product rather than being globally fixed.

### 1193. Monthly Transactions I

Used grouped and conditional aggregation
to produce monthly transaction summaries.

The first-year and latest-year revenue
extension combines similar conditional
aggregation with earliest and latest
selling-year analysis.

## Key Takeaways

- MIN() identifies the smallest non-NULL value.
- GROUP BY calculates aggregates independently
  for every group.
- MIN(year) identifies the earliest selling year.
- Aggregate functions return values rather
  than complete associated records.
- Tuple comparison matches multiple columns together.
- IN supports multi-column subqueries in MySQL.
- Product ID and earliest year must remain associated.
- Matching only year can produce incorrect results.
- Non-correlated subqueries can run independently.
- Correlated subqueries reference outer-query values.
- IN can express semi-join-style filtering.
- Composite primary keys guarantee uniqueness
  of complete key combinations.
- Product-year combinations are not necessarily unique.
- Multiple earliest-year records must be preserved.
- Data granularity determines the correct output.
- DISTINCT can incorrectly discard valid sales.
- Window functions preserve individual rows.
- MIN() OVER() calculates group-level minimums
  alongside original records.
- ROW_NUMBER() assigns unique sequential numbers.
- RANK() preserves ties but leaves ranking gaps.
- DENSE_RANK() preserves ties without gaps.
- RANK() and DENSE_RANK() can retrieve
  all earliest-year sales.
- DENSE_RANK() is useful for identifying
  the nth distinct selling year.
- NOT EXISTS can identify records without
  an earlier matching record.
- LEFT JOIN can implement anti-join patterns.
- Quantity and unit price must not be confused
  with total revenue.
- Weighted average prices account for quantities.
- Composite indexes may improve product-year lookups.
- Covering indexes can reduce table-row lookups.
- SQL query performance depends on the
  actual physical execution plan.
