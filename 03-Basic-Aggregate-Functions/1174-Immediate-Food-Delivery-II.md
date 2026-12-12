# 1174. Immediate Food Delivery II

## Problem Link

[LeetCode - Immediate Food Delivery II](https://leetcode.com/problems/immediate-food-delivery-ii/)

**Difficulty:** Medium

**SQL Concepts:** MIN(), SUM(), COUNT(), AVG(), IF(), ROUND(), GROUP BY, Derived Tables, Subqueries, Tuple Comparison, CTEs, ROW_NUMBER(), RANK(), Conditional Aggregation, First-Occurrence Analysis

## Problem Understanding

We are given the following table:

### Delivery

| Column                      | Data Type |
|-----------------------------|-----------|
| delivery_id                 | int       |
| customer_id                 | int       |
| order_date                  | date      |
| customer_pref_delivery_date | date      |

- delivery_id uniquely identifies an order.
- A customer may place multiple orders.
- The preferred delivery date cannot precede the order date.
- Each customer has exactly one earliest order.

An order is classified as:

### Immediate Order

order_date = customer_pref_delivery_date

### Scheduled Order

customer_pref_delivery_date > order_date

We need to identify the first order of every customer
and calculate the percentage of those orders that
are immediate.

Immediate Percentage =
(Customers With Immediate First Orders / Total Customers) * 100

The result must be rounded to two decimal places.

The output column must be named immediate_percentage.

## Intuition

The problem does not require calculating the percentage
of immediate orders across the entire Delivery table.

Instead, we must consider only the first order
placed by each customer.

Therefore, the solution involves two logical stages.

### Stage 1: Identify First Orders

We group records according to customer_id and use
MIN(order_date) to identify each customer's earliest
order date.

The original approach also calculates:

MIN(customer_pref_delivery_date)

Under the problem's date constraints, comparing these
two minimum dates is sufficient to determine whether
the first order was immediate.

### Stage 2: Calculate Immediate Percentage

Once each customer is represented by one record,
we compare their minimum order date and minimum
preferred delivery date.

Using IF():

- Equal dates contribute 1.
- Different dates contribute 0.

The sum of these indicators represents the number
of customers whose first order was immediate.

Dividing this count by the total number of customers
and multiplying by 100 gives the required percentage.

Finally, ROUND() rounds the result to two decimal places.

## Observations

- A customer may have multiple delivery records.
- Only the earliest order of each customer matters.
- delivery_id does not necessarily represent chronological order.
- MIN(order_date) identifies the earliest order date.
- GROUP BY customer_id produces one row per customer.
- Every customer has exactly one first order.
- A preferred delivery date cannot precede its order date.
- The minimum preferred date may come from a different order.
- Comparing the two minimum dates is nevertheless valid
  under the stated date constraints.
- An immediate first order contributes 1.
- A scheduled first order contributes 0.
- SUM() calculates the number of immediate first orders.
- COUNT() calculates the number of customers after grouping.
- AVG() of binary indicators can replace SUM() / COUNT().
- Multiplying by 100 converts a proportion into a percentage.
- ROUND() should be applied to the final result.
- delivery_id is unnecessary inside the grouped subquery.
- The output contains one aggregate row.
- No final GROUP BY or ORDER BY clause is required.

## Approach

1. Access the Delivery table.
2. Group the records according to customer_id.
3. Calculate MIN(order_date) for each customer.
4. Calculate MIN(customer_pref_delivery_date).
5. Store the grouped result in a derived table
   named new_table.
6. Compare min_order_date with
   min_customer_pref_delivery_date.
7. Use IF() to assign 1 for immediate first orders
   and 0 otherwise.
8. Multiply each indicator by 100.
9. Use SUM() to calculate the numerator.
10. Use COUNT(min_order_date) to calculate the denominator.
11. Divide the numerator by the denominator.
12. Round the result to two decimal places.
13. Assign the alias immediate_percentage.

## Dry Run

### Example Input: Delivery

| delivery_id | customer_id | order_date | customer_pref_delivery_date |
|-------------|-------------|------------|-----------------------------|
| 1           | 101         | 2025-01-01 | 2025-01-05                  |
| 2           | 101         | 2025-01-03 | 2025-01-03                  |
| 3           | 102         | 2025-01-02 | 2025-01-02                  |
| 4           | 102         | 2025-01-10 | 2025-01-12                  |
| 5           | 103         | 2025-01-04 | 2025-01-06                  |
| 6           | 103         | 2025-01-08 | 2025-01-08                  |
| 7           | 104         | 2025-01-05 | 2025-01-05                  |
| 8           | 105         | 2025-01-06 | 2025-01-06                  |
| 9           | 105         | 2025-01-09 | 2025-01-11                  |

There are nine orders belonging to five customers.

However, only five first orders must contribute
to the final percentage.

### Step 1: Apply GROUP BY

Group records according to customer_id.

Customer 101:

- Delivery 1
- Delivery 2

Customer 102:

- Delivery 3
- Delivery 4

Customer 103:

- Delivery 5
- Delivery 6

Customer 104:

- Delivery 7

Customer 105:

- Delivery 8
- Delivery 9

### Step 2: Calculate Minimum Dates

For every customer, calculate:

MIN(order_date)

MIN(customer_pref_delivery_date)

### Intermediate Derived Table

| customer_id | min_order_date | min_customer_pref_delivery_date |
|-------------|----------------|---------------------------------|
| 101         | 2025-01-01     | 2025-01-03                      |
| 102         | 2025-01-02     | 2025-01-02                      |
| 103         | 2025-01-04     | 2025-01-06                      |
| 104         | 2025-01-05     | 2025-01-05                      |
| 105         | 2025-01-06     | 2025-01-06                      |

Notice that customer 101's minimum preferred
delivery date comes from delivery 2 rather than
the first order.

However, the comparison still correctly identifies
customer 101's first order as scheduled.

This works because no later order can have a
preferred delivery date equal to the earliest
order date.

### Step 3: Evaluate IF()

Expression:

IF(min_order_date = min_customer_pref_delivery_date, 1, 0)

| customer_id | Dates Equal | IF Result | First Order Type |
|-------------|-------------|-----------|------------------|
| 101         | FALSE       | 0         | Scheduled        |
| 102         | TRUE        | 1         | Immediate        |
| 103         | FALSE       | 0         | Scheduled        |
| 104         | TRUE        | 1         | Immediate        |
| 105         | TRUE        | 1         | Immediate        |

### Step 4: Multiply Indicators by 100

| customer_id | IF Result | IF Result * 100 |
|-------------|-----------|-----------------|
| 101         | 0         | 0               |
| 102         | 1         | 100             |
| 103         | 0         | 0               |
| 104         | 1         | 100             |
| 105         | 1         | 100             |

### Step 5: Apply SUM()

SUM(0, 100, 0, 100, 100)

= 300

This is equivalent to:

Number of Immediate First Orders * 100

= 3 * 100

= 300

### Step 6: Apply COUNT()

COUNT(min_order_date) = 5

The derived table contains one record per customer.

Therefore, the denominator represents the number
of customers rather than the number of orders.

### Step 7: Calculate Percentage

Immediate Percentage:

300 / 5

= 60

### Step 8: Apply ROUND()

ROUND(60, 2)

= 60.00

### Final Output

| immediate_percentage |
|----------------------|
| 60.00                |

Three out of five customers placed an immediate
first order.

## Original SQL Query

```sql
# Write your MySQL query statement below
select
round(sum(if(min_order_date=min_customer_pref_delivery_date,1,0)*100)/ count(min_order_date),2) as immediate_percentage
from
(select delivery_id ,
customer_id ,
min(order_date) as min_order_date,
min(customer_pref_delivery_date) as min_customer_pref_delivery_date
from delivery
group by customer_id) as new_table
```

The calculation is logically valid under the
problem's date constraints.

However, delivery_id is neither grouped nor aggregated
inside the subquery.

Since one customer can have multiple delivery IDs,
customer_id does not uniquely determine delivery_id.

This can cause a validation error when MySQL's
ONLY_FULL_GROUP_BY mode is enabled.

The delivery_id column is also unused by the outer query.

Therefore, it should be removed.

## Corrected SQL Solution

```sql
select

-- Calculate and round the immediate first-order percentage
round(sum(if(min_order_date=min_customer_pref_delivery_date,1,0)*100)/ count(min_order_date),2) as immediate_percentage

from
(
    select customer_id ,

    -- Find each customer's earliest order date
    min(order_date) as min_order_date,

    -- Find each customer's earliest preferred delivery date
    min(customer_pref_delivery_date) as min_customer_pref_delivery_date

    from delivery

    -- Produce one record per customer
    group by customer_id

) as new_table
```

The original calculation has been preserved.

Only the unnecessary delivery_id column has
been removed.

## Important Concept 1: First-Occurrence Analysis

First-occurrence analysis identifies the earliest
event associated with each entity.

In this problem:

- Entity: Customer
- Event: Food delivery order
- Event time: order_date

We identify the earliest event using:

```sql
select customer_id,
       min(order_date) as first_order_date
from Delivery
group by customer_id;
```

### Real-World Applications

- Finding a customer's first purchase.
- Identifying a user's first login.
- Finding an employee's first attendance record.
- Identifying the first transaction of an account.
- Calculating first-order conversion rates.
- Customer acquisition analysis.
- User retention analysis.
- Cohort analysis.

This pattern frequently appears in analytical
SQL interview questions.

## Important Concept 2: MIN()

MIN() is an aggregate function that returns
the smallest non-NULL value within a group.

### Syntax

```sql
MIN(expression)
```

MIN() can operate on numeric values, dates
and strings.

### Numeric Example

| value |
|-------|
| 15    |
| 8     |
| 20    |

MIN(value) = 8

### Date Example

| order_date |
|------------|
| 2025-01-10 |
| 2025-01-01 |
| 2025-01-15 |

MIN(order_date) = 2025-01-01

MIN() identifies the earliest date regardless
of the physical order of records.

### MIN() and NULL

MIN() ignores NULL values.

If all input values are NULL, MIN() returns NULL.

## Important Concept 3: Independent MIN() Aggregations

This is the most important observation regarding
the original solution.

Consider:

```sql
select customer_id,
       min(order_date),
       min(customer_pref_delivery_date)
from Delivery
group by customer_id;
```

Each MIN() function is evaluated independently.

The two minimum values are not guaranteed to
come from the same record.

### Example

| delivery_id | customer_id | order_date | preferred_date |
|-------------|-------------|------------|----------------|
| 1           | 101         | 2025-01-01 | 2025-01-10     |
| 2           | 101         | 2025-01-03 | 2025-01-03     |

The aggregate result is:

| customer_id | MIN(order_date) | MIN(preferred_date) |
|-------------|-----------------|---------------------|
| 101         | 2025-01-01      | 2025-01-03          |

The minimum order date comes from delivery 1.

The minimum preferred date comes from delivery 2.

Therefore, the aggregate result does not represent
an actual delivery record.

Nevertheless, the date comparison correctly
determines that the first order is scheduled.

## Important Concept 4: Mathematical Proof of the Original Approach

Let:

T = Earliest order date of a customer.

For every order i:

Oi = Order date of order i.

Pi = Preferred delivery date of order i.

The problem guarantees:

Pi >= Oi

Since T is the earliest order date:

Oi >= T

Combining the inequalities:

Pi >= Oi >= T

Therefore, every preferred delivery date
must be greater than or equal to T.

Consequently:

MIN(Pi) >= T

### Case 1: First Order Is Immediate

For the first order:

O1 = T

P1 = T

Since no preferred delivery date can be smaller
than T and at least one preferred delivery date
equals T:

MIN(Pi) = T

Therefore:

MIN(order_date) = MIN(preferred_delivery_date)

The customer's first order is classified as immediate.

### Case 2: First Order Is Scheduled

For the first order:

O1 = T

P1 > T

Every later order has:

Oi > T

Because:

Pi >= Oi

It follows that:

Pi > T

Therefore, every preferred delivery date is
strictly greater than T.

Consequently:

MIN(Pi) > T

The equality comparison evaluates to FALSE.

The customer's first order is classified as scheduled.

### Conclusion

Under the problem's constraints:

MIN(order_date) = MIN(customer_pref_delivery_date)

if and only if the first order is immediate.

Therefore, the original aggregation technique
is logically correct.

However, retrieving the actual first-order row
is generally a more intuitive and reusable approach.

## Important Concept 5: When Independent MIN() Can Fail

The original solution depends on the guarantee
that preferred delivery dates cannot precede
their corresponding order dates.

Consider a hypothetical invalid dataset:

| delivery_id | customer_id | order_date | preferred_date |
|-------------|-------------|------------|----------------|
| 1           | 101         | 2025-01-01 | 2025-01-05     |
| 2           | 101         | 2025-01-03 | 2025-01-01     |

The first order is scheduled.

However:

MIN(order_date) = 2025-01-01

MIN(preferred_date) = 2025-01-01

The original comparison would incorrectly
classify the first order as immediate.

This example violates the actual problem constraints.

It demonstrates why the approach must not be
applied blindly to other datasets.

For general first-occurrence analysis, retrieving
the complete earliest record is safer.

## Important Concept 6: GROUP BY

The original subquery uses:

```sql
group by customer_id
```

This produces one aggregate group per customer.

For example:

| customer_id | Number of Orders |
|-------------|------------------|
| 101         | 2                |
| 102         | 2                |
| 103         | 2                |
| 104         | 1                |
| 105         | 2                |

After grouping, the derived table contains
five records instead of nine.

This is important because the percentage must
give equal weight to every customer.

A customer placing 100 orders should not contribute
more weight than a customer placing one order.

Only their first order is relevant.

## Important Concept 7: Derived Tables

A derived table is a subquery used inside
the FROM clause.

Its result acts as a temporary logical table
within the surrounding SQL statement.

### General Syntax

```sql
select column_name
from (
    select column_name
    from table_name
) as temporary_result;
```

In the original solution:

```sql
from (
    select customer_id,
           min(order_date) as min_order_date,
           min(customer_pref_delivery_date)
               as min_customer_pref_delivery_date
    from Delivery
    group by customer_id
) as new_table
```

The inner query creates customer-level records.

The outer query calculates an aggregate percentage
over those records.

A derived table is not necessarily physically
materialized as a temporary table.

The optimizer determines how it will be executed.

### Derived Table vs Scalar Subquery

| Feature | Derived Table | Scalar Subquery |
|---------|---------------|-----------------|
| Returns | Multiple rows and columns possible | Single value |
| Common location | FROM | SELECT, WHERE and expressions |
| Requires table alias in MySQL | Yes | No |
| Used in original solution | Yes | No |

## Important Concept 8: ONLY_FULL_GROUP_BY

MySQL's ONLY_FULL_GROUP_BY mode prevents ambiguous
selection of non-aggregated columns.

Consider:

```sql
select delivery_id,
       customer_id,
       min(order_date)
from Delivery
group by customer_id;
```

A customer may have multiple delivery IDs.

For example:

| delivery_id | customer_id | order_date |
|-------------|-------------|------------|
| 1           | 101         | 2025-01-01 |
| 2           | 101         | 2025-01-03 |

Grouping by customer_id produces one group.

However, which delivery_id should be selected?

- Delivery 1?
- Delivery 2?

MIN(order_date) does not automatically instruct SQL
to retrieve the delivery_id from that same record.

The query is ambiguous.

With ONLY_FULL_GROUP_BY enabled, MySQL may reject it.

With the mode disabled, MySQL may return an arbitrary
delivery_id from the group.

That value is not guaranteed to belong to the
earliest order.

### Correct Solution

Remove the unused column:

```sql
select customer_id,
       min(order_date)
from Delivery
group by customer_id;
```

### Why Not Add delivery_id to GROUP BY?

```sql
group by customer_id, delivery_id
```

Since delivery_id uniquely identifies each order,
this would create one group per delivery.

It would destroy the intended one-row-per-customer
aggregation.

Removing the unnecessary column is the correct fix.

## Important Concept 9: Aggregate Functions Do Not Return Complete Rows

A common misconception is that:

```sql
select customer_id,
       min(order_date),
       customer_pref_delivery_date
from Delivery
group by customer_id;
```

automatically retrieves the preferred delivery date
belonging to the earliest order.

This is not guaranteed.

MIN() returns the minimum value of its expression.

It does not automatically return other column
values from the record that produced that minimum.

To retrieve the actual earliest record, use:

- A JOIN with the minimum order date.
- Tuple comparison.
- ROW_NUMBER().
- RANK(), when appropriate.
- A correlated subquery.

This distinction is important in SQL interviews.

## Important Concept 10: Conditional Aggregation

The original solution uses:

```sql
if(min_order_date = min_customer_pref_delivery_date, 1, 0)
```

This converts a condition into a binary indicator.

| First Order Type | Indicator |
|------------------|-----------|
| Immediate        | 1         |
| Scheduled        | 0         |

Summing the binary values counts immediate
first orders.

For example:

1, 0, 1, 1, 0

SUM = 3

COUNT = 5

Immediate Percentage:

3 / 5 * 100 = 60.00

Conditional aggregation calculates selected metrics
without removing the other records needed for
the denominator.

## Important Concept 11: SUM() / COUNT() vs AVG()

The original expression is:

```sql
sum(if(condition, 1, 0) * 100) / count(min_order_date)
```

We can also calculate the percentage using:

```sql
avg(if(condition, 1, 0)) * 100
```

When every customer has a non-NULL minimum order date
and every indicator is non-NULL:

AVG(indicator) =
SUM(indicator) / COUNT(indicator)

Therefore, both approaches are equivalent
under the given constraints.

### Example

Binary values:

0, 1, 0, 1, 1

SUM() / COUNT():

3 / 5 = 0.60

AVG():

(0 + 1 + 0 + 1 + 1) / 5

= 0.60

Percentage:

0.60 * 100 = 60.00

AVG() provides a more concise solution.

## Important Concept 12: COUNT(*) vs COUNT(min_order_date)

The outer query uses:

```sql
count(min_order_date)
```

This counts non-NULL minimum order dates.

Since every customer has a valid first order,
it represents the total number of customers.

We could also write:

```sql
count(*)
```

Both expressions are equivalent under the problem
constraints.

### Important Distinction

Inside the original Delivery table:

COUNT(*) counts orders.

Inside the grouped derived table:

COUNT(*) counts customers.

The meaning of COUNT() depends on what each
input row represents at the current query level.

## Important Concept 13: Tuple Comparison

SQL supports comparisons involving multiple columns.

For example:

```sql
where (customer_id, order_date) in (
    select customer_id,
           min(order_date)
    from Delivery
    group by customer_id
)
```

The subquery returns one pair per customer:

(customer_id, earliest_order_date)

The outer query retains records matching both values.

This retrieves actual first-order records rather
than independently aggregated column values.

### Why Both Columns Are Required

Different customers may place their first orders
on different dates.

A later order belonging to one customer might occur
on another customer's first-order date.

Checking only order_date would incorrectly
include that later order.

The customer ID and order date must be matched
together.

## Important Concept 14: ROW_NUMBER()

ROW_NUMBER() is a window function that assigns
a sequential number to each row within a partition.

### Syntax

```sql
row_number() over (
    partition by customer_id
    order by order_date
)
```

PARTITION BY customer_id separates customers.

ORDER BY order_date arranges each customer's
orders chronologically.

ROW_NUMBER() assigns:

- 1 to the earliest order.
- 2 to the second order.
- 3 to the third order.
- And so on.

### Example

| delivery_id | customer_id | order_date | row_number |
|-------------|-------------|------------|------------|
| 1           | 101         | 2025-01-01 | 1          |
| 2           | 101         | 2025-01-03 | 2          |
| 3           | 102         | 2025-01-02 | 1          |
| 4           | 102         | 2025-01-10 | 2          |

Filtering row_number = 1 retrieves the first
order of every customer.

Unlike GROUP BY, window functions preserve
individual records.

This makes ROW_NUMBER() particularly useful
when complete first-order details are required.

## Important Concept 15: ROW_NUMBER() vs RANK() vs DENSE_RANK()

Consider the following hypothetical order dates:

| order_date | ROW_NUMBER | RANK | DENSE_RANK |
|------------|------------|------|------------|
| 2025-01-01 | 1          | 1    | 1          |
| 2025-01-01 | 2          | 1    | 1          |
| 2025-01-03 | 3          | 3    | 2          |
| 2025-01-05 | 4          | 4    | 3          |

ROW_NUMBER():

Assigns a unique sequential number to each row.

RANK():

Assigns equal ranks to ties and leaves gaps.

DENSE_RANK():

Assigns equal ranks to ties without leaving gaps.

The original problem guarantees a unique
first order per customer.

Therefore, filtering rank = 1 using any of these
three functions would retrieve the first order.

If earliest dates could tie, their behavior
would differ.

For deterministic ROW_NUMBER() behavior,
an additional unique tie-breaking column
could be included:

```sql
order by order_date, delivery_id
```

Whether that is the correct tie-breaking rule
would depend on the business requirement.

## Alternative Approach 1: Simplify the Original Query Using AVG()

```sql
select round(
           avg(
               if(
                   min_order_date =
                   min_customer_pref_delivery_date,
                   1,
                   0
               )
           ) * 100,
           2
       ) as immediate_percentage
from (
    select customer_id,
           min(order_date) as min_order_date,
           min(customer_pref_delivery_date)
               as min_customer_pref_delivery_date
    from Delivery
    group by customer_id
) as new_table;
```

This preserves the original independent MIN()
technique while replacing SUM() / COUNT()
with AVG().

The result is mathematically equivalent under
the given constraints, subject to numeric
precision and rounding behavior.

## Alternative Approach 2: Tuple Comparison With IN

```sql
select round(
           avg(
               if(
                   order_date = customer_pref_delivery_date,
                   1,
                   0
               )
           ) * 100,
           2
       ) as immediate_percentage
from Delivery
where (customer_id, order_date) in (
    select customer_id,
           min(order_date)
    from Delivery
    group by customer_id
);
```

### How It Works

1. Calculate the earliest order date for every customer.
2. Return customer ID and earliest order date pairs.
3. Filter Delivery using those pairs.
4. Compare the actual first-order dates.
5. Calculate the percentage using AVG().

### Intermediate Subquery Result

| customer_id | min_order_date |
|-------------|----------------|
| 101         | 2025-01-01     |
| 102         | 2025-01-02     |
| 103         | 2025-01-04     |
| 104         | 2025-01-05     |
| 105         | 2025-01-06     |

### Filtered Delivery Records

| delivery_id | customer_id | order_date | preferred_date |
|-------------|-------------|------------|----------------|
| 1           | 101         | 2025-01-01 | 2025-01-05     |
| 3           | 102         | 2025-01-02 | 2025-01-02     |
| 5           | 103         | 2025-01-04 | 2025-01-06     |
| 7           | 104         | 2025-01-05 | 2025-01-05     |
| 8           | 105         | 2025-01-06 | 2025-01-06     |

Binary indicators:

0, 1, 0, 1, 1

Average:

3 / 5 = 0.60

Percentage:

60.00

### Advantages

- Retrieves actual first-order records.
- Does not depend on independent minimum
  preferred delivery dates.
- Clearly expresses the first-order requirement.
- Can be extended to retrieve additional order details.

This is a useful general-purpose first-order solution.

## Alternative Approach 3: JOIN With First Order Dates

```sql
select round(
           avg(
               if(
                   d.order_date =
                   d.customer_pref_delivery_date,
                   1,
                   0
               )
           ) * 100,
           2
       ) as immediate_percentage
from Delivery d
inner join (
    select customer_id,
           min(order_date) as first_order_date
    from Delivery
    group by customer_id
) f
on d.customer_id = f.customer_id
and d.order_date = f.first_order_date;
```

### How It Works

The derived table calculates the first-order date
of every customer.

The INNER JOIN retrieves the corresponding
delivery record.

The outer query calculates the immediate percentage.

Both customer_id and order_date are required
in the joining condition.

Since the first order is unique for each customer,
the join produces one record per customer.

### Advantages

- Explicit relationship between customers
  and their first orders.
- Retrieves complete first-order records.
- Can be extended to include more delivery columns.
- Can benefit from suitable composite indexes.

## Alternative Approach 4: ROW_NUMBER() With CTE

```sql
with ranked_orders as (
    select delivery_id,
           customer_id,
           order_date,
           customer_pref_delivery_date,
           row_number() over (
               partition by customer_id
               order by order_date
           ) as rn
    from Delivery
)
select round(
           avg(
               case
                   when order_date =
                        customer_pref_delivery_date
                   then 1
                   else 0
               end
           ) * 100,
           2
       ) as immediate_percentage
from ranked_orders
where rn = 1;
```

### How It Works

1. Partition orders according to customer_id.
2. Arrange each partition by order_date.
3. Assign sequential row numbers.
4. Retain only records with rn = 1.
5. Compare actual order and preferred dates.
6. Calculate and round the percentage.

### Intermediate Result

| delivery_id | customer_id | order_date | rn |
|-------------|-------------|------------|----|
| 1           | 101         | 2025-01-01 | 1  |
| 2           | 101         | 2025-01-03 | 2  |
| 3           | 102         | 2025-01-02 | 1  |
| 4           | 102         | 2025-01-10 | 2  |
| 5           | 103         | 2025-01-04 | 1  |
| 6           | 103         | 2025-01-08 | 2  |
| 7           | 104         | 2025-01-05 | 1  |
| 8           | 105         | 2025-01-06 | 1  |
| 9           | 105         | 2025-01-09 | 2  |

After filtering rn = 1:

Delivery IDs 1, 3, 5, 7 and 8 remain.

The final percentage is 60.00.

### Advantages

- Highly reusable for first and last record analysis.
- Preserves complete order information.
- Easily extended to second or third orders.
- Supports deterministic tie-breaking.

Requires MySQL 8.0 or later.

## Alternative Approach 5: Correlated Subquery

```sql
select round(
           avg(
               if(
                   d.order_date =
                   d.customer_pref_delivery_date,
                   1,
                   0
               )
           ) * 100,
           2
       ) as immediate_percentage
from Delivery d
where d.order_date = (
    select min(d2.order_date)
    from Delivery d2
    where d2.customer_id = d.customer_id
);
```

### How It Works

For every candidate delivery record, the subquery
finds the earliest order date of the corresponding
customer.

The outer WHERE clause retains the record if
its order date matches that earliest date.

The inner query references d.customer_id from
the outer query.

Therefore, it is a correlated subquery.

Without suitable indexes or optimizer transformations,
repeated subquery evaluation can be expensive.

## Alternative Approach 6: NOT EXISTS

```sql
select round(
           avg(
               if(
                   d.order_date =
                   d.customer_pref_delivery_date,
                   1,
                   0
               )
           ) * 100,
           2
       ) as immediate_percentage
from Delivery d
where not exists (
    select 1
    from Delivery d2
    where d2.customer_id = d.customer_id
    and d2.order_date < d.order_date
);
```

### Intuition

An order is the first order of a customer if
there is no other order belonging to that customer
with an earlier order date.

NOT EXISTS directly expresses this requirement.

This is another example of an anti-join pattern.

The unique first-order guarantee ensures that
only one order per customer qualifies.

## Alternative Approach 7: MySQL Boolean Expression

```sql
select round(
           avg(
               order_date = customer_pref_delivery_date
           ) * 100,
           2
       ) as immediate_percentage
from Delivery
where (customer_id, order_date) in (
    select customer_id,
           min(order_date)
    from Delivery
    group by customer_id
);
```

MySQL represents Boolean comparison results as:

- TRUE -> 1
- FALSE -> 0
- UNKNOWN -> NULL

Therefore, the equality expression itself
can be passed directly into AVG().

For valid non-NULL dates, this produces the
same result as AVG(IF(condition, 1, 0)).

This is a concise MySQL-specific solution.

## Comparison of Approaches

| Approach | Retrieves Actual First Order | Main Advantage |
|----------|------------------------------|----------------|
| Original Independent MIN() | No | Compact grouped calculation |
| Independent MIN() + AVG() | No | Simpler percentage expression |
| Tuple IN | Yes | Concise first-record selection |
| JOIN + MIN() | Yes | Explicit relationship |
| ROW_NUMBER() | Yes | Flexible first-occurrence analysis |
| Correlated Subquery | Yes | Direct earliest-date comparison |
| NOT EXISTS | Yes | Direct absence-of-earlier-order logic |
| Boolean AVG() | Yes | Concise MySQL syntax |

The corrected original solution is valid
under the problem constraints.

For general first-occurrence problems, tuple
comparison, JOIN or ROW_NUMBER() is more reusable.

No approach is universally faster.

Performance depends on the execution plan.

## Common Incorrect Approach 1: Selecting Ungrouped delivery_id

```sql
select delivery_id,
       customer_id,
       min(order_date)
from Delivery
group by customer_id;
```

delivery_id is not functionally dependent
on customer_id.

MySQL may reject the query under
ONLY_FULL_GROUP_BY.

Even if the query executes, the selected delivery_id
is not guaranteed to belong to the earliest order.

Remove the unused column or explicitly retrieve
the first-order record.

## Common Incorrect Approach 2: Adding delivery_id to GROUP BY

```sql
group by customer_id, delivery_id
```

This creates a separate group for every delivery.

It does not reduce orders to one record per customer.

The percentage would no longer be based solely
on each customer's first order.

## Common Incorrect Approach 3: Calculating Percentage Across All Orders

```sql
select round(
           avg(
               if(
                   order_date = customer_pref_delivery_date,
                   1,
                   0
               )
           ) * 100,
           2
       ) as immediate_percentage
from Delivery;
```

This calculates the percentage of immediate orders
across the entire Delivery table.

It does not identify first orders.

Using the dry-run example:

Immediate orders = 5

Total orders = 9

Percentage = 55.56

Correct first-order percentage:

3 / 5 * 100 = 60.00

These are different analytical metrics.

## Common Incorrect Approach 4: Filtering Immediate Orders Too Early

```sql
select customer_id,
       min(order_date)
from Delivery
where order_date = customer_pref_delivery_date
group by customer_id;
```

This finds each customer's earliest immediate order.

However, the earliest immediate order is not
necessarily the customer's first order.

For example:

| customer_id | order_date | preferred_date |
|-------------|------------|----------------|
| 101         | 2025-01-01 | 2025-01-05     |
| 101         | 2025-01-03 | 2025-01-03     |

The customer's first order is scheduled.

Filtering immediate orders first removes that record
and incorrectly selects the later immediate order.

The correct sequence is:

1. Identify the first order.
2. Classify that order.

## Common Incorrect Approach 5: Using MIN(delivery_id)

```sql
select customer_id,
       min(delivery_id)
from Delivery
group by customer_id;
```

Delivery IDs uniquely identify orders.

They are not guaranteed to correspond to
chronological ordering.

Consider:

| delivery_id | customer_id | order_date |
|-------------|-------------|------------|
| 10          | 101         | 2025-01-05 |
| 20          | 101         | 2025-01-01 |

MIN(delivery_id) = 10

But delivery 20 is the actual first order.

The first order must be identified using order_date.

## Common Incorrect Approach 6: Matching Only order_date

```sql
where order_date in (
    select min(order_date)
    from Delivery
    group by customer_id
)
```

This does not associate each minimum date
with its corresponding customer.

Consider:

| customer_id | order_date |
|-------------|------------|
| 101         | 2025-01-01 |
| 101         | 2025-01-02 |
| 102         | 2025-01-02 |

The minimum dates are January 1 and January 2.

All three rows would qualify.

However, customer 101's second order
must be excluded.

Use tuple comparison or a multi-column join.

## Common Incorrect Approach 7: Using COUNT(IF()) With Zero

```sql
count(if(order_date = customer_pref_delivery_date, 1, 0))
```

COUNT() counts non-NULL values.

Both 1 and 0 are non-NULL.

Consequently, every first order would be counted.

Correct alternatives:

```sql
sum(if(order_date = customer_pref_delivery_date, 1, 0))
```

```sql
count(if(order_date = customer_pref_delivery_date, 1, null))
```

## Common Incorrect Approach 8: Using DISTINCT customer_id Alone

```sql
select distinct customer_id,
       order_date,
       customer_pref_delivery_date
from Delivery;
```

DISTINCT operates on the entire selected row.

Different orders belonging to the same customer
can have different dates.

Therefore, this does not guarantee one row
per customer.

DISTINCT is not a substitute for identifying
the earliest order.

## Common Incorrect Approach 9: Missing Multiplication by 100

```sql
round(
    avg(if(order_date = customer_pref_delivery_date, 1, 0)),
    2
)
```

This returns a proportion rather than a percentage.

For three immediate first orders out of five:

Proportion = 0.60

Percentage = 60.00

The problem requires the percentage.

## Common Incorrect Approach 10: Using All Orders as Denominator

Suppose:

Immediate First Orders = 3

Total Customers = 5

Total Orders = 9

Incorrect calculation:

3 / 9 * 100 = 33.33

Correct calculation:

3 / 5 * 100 = 60.00

The numerator and denominator must refer
to the same first-order population.

## Common Incorrect Approach 11: Using ROW_NUMBER() Without PARTITION BY

```sql
row_number() over (
    order by order_date
)
```

This assigns row numbers across the entire table.

Filtering row_number = 1 would retrieve only
the globally earliest order.

We need one first order for every customer.

Correct:

```sql
row_number() over (
    partition by customer_id
    order by order_date
)
```

## Common Incorrect Approach 12: Sorting in Descending Order

```sql
row_number() over (
    partition by customer_id
    order by order_date desc
)
```

Filtering row_number = 1 would identify each
customer's most recent order.

The problem requires the earliest order.

Ascending order must be used.

## Common Incorrect Approach 13: Filtering a Window Function Directly

```sql
select customer_id,
       row_number() over (
           partition by customer_id
           order by order_date
       ) as rn
from Delivery
where rn = 1;
```

WHERE is logically evaluated before
window functions and SELECT aliases.

Therefore, the window function result cannot
be filtered this way at the same query level.

Use a CTE or derived table:

```sql
with ranked_orders as (
    select *,
           row_number() over (
               partition by customer_id
               order by order_date
           ) as rn
    from Delivery
)
select *
from ranked_orders
where rn = 1;
```

## Logical Query Execution Order

The original solution contains two query levels.

### Inner Query

1. FROM: Access Delivery.
2. GROUP BY: Group orders according to customer_id.
3. MIN(): Calculate the two minimum dates.
4. SELECT: Produce one record per customer.

### Outer Query

1. FROM: Access the derived table new_table.
2. IF(): Evaluate whether the minimum dates match.
3. SUM(): Calculate the scaled immediate-order count.
4. COUNT(): Calculate the number of customers.
5. Division: Calculate the percentage.
6. ROUND(): Round the percentage to two decimal places.
7. SELECT: Return immediate_percentage.

The scalar expressions and aggregate calculations
are parts of the corresponding SELECT expressions.

The optimizer may use a different physical
execution strategy while preserving the logical result.

## Complexity Analysis

Let:

- N = Total number of delivery records.
- C = Number of distinct customers.

The original table contains N records.

The grouped derived table contains C records.

The final output contains one record.

### Original GROUP BY Approach

Assuming a full table scan and efficient
hash-based aggregation:

- Scan Time: O(N)
- Expected Grouping Time: O(N)
- Outer Aggregation Time: O(C)
- Auxiliary Space: O(C)

Since C <= N:

Overall Expected Time Complexity:

O(N)

Auxiliary Space Complexity:

O(C)

Each customer group needs to maintain two
minimum date values.

### Sort-Based GROUP BY

If records are sorted by customer_id
before aggregation:

- Sorting: O(N log N)
- Aggregation: O(N)
- Outer Aggregation: O(C)

Overall Time Complexity:

O(N log N)

Additional memory or temporary storage
may be required for sorting.

### Tuple Comparison or JOIN Approach

First calculate the earliest order date
of every customer.

Expected aggregation cost using hashing:

O(N)

The matching step may use an efficient hash join,
indexed lookups or another optimizer strategy.

With a suitable hash-based strategy:

Expected Overall Time:

O(N + C)

Additional memory may be required for
aggregated results and matching structures.

### ROW_NUMBER() Approach

The database may need to organize records
according to:

(customer_id, order_date)

Assuming comparison-based sorting:

- Sorting: O(N log N)
- Window Function Evaluation: O(N)
- Final Aggregation: O(C)

Overall Time Complexity:

O(N log N)

If an appropriate index supplies the required
ordering, some sorting work may be avoided.

### Correlated Subquery

Without efficient indexes or optimizer
transformations, an earliest-date lookup
may scan the Delivery table for each candidate row.

Possible Worst-Case Time:

O(N^2)

A suitable composite index may substantially
reduce the lookup cost.

Actual complexity depends on the optimizer,
indexes, available memory, aggregation strategies
and execution plan.

## Performance Considerations

### 1. Remove Unnecessary Columns

The original subquery selects delivery_id even
though the outer query does not use it.

Removing it:

- Avoids ambiguous aggregation.
- Improves query clarity.
- Reduces unnecessary intermediate information.

### 2. Composite Index

A useful production index could be:

```sql
create index idx_delivery_customer_date
on Delivery(customer_id, order_date);
```

This index follows the structure of the
first-occurrence calculation.

customer_id identifies the customer.

order_date provides chronological ordering.

The index may support:

- Grouping orders by customer.
- Earliest-order lookup.
- Correlated subqueries.
- NOT EXISTS checks.
- JOIN conditions.
- Some window function ordering strategies.

The optimizer determines whether and how
the index is used.

### 3. Covering Index

Another possible index is:

```sql
create index idx_delivery_customer_dates
on Delivery(
    customer_id,
    order_date,
    customer_pref_delivery_date
);
```

This includes the columns required for many
first-order percentage queries.

It may allow some execution plans to avoid
additional table-row lookups.

However, a larger index requires additional
storage and write-maintenance overhead.

### 4. Aggregate Only Required Records

When complete first-order records are selected,
the final percentage calculation processes
only one row per customer.

This prevents later orders from influencing
the final metric.

### 5. Avoid Unnecessary DISTINCT

The problem guarantees a unique first order.

Once actual first orders are identified,
additional duplicate elimination is unnecessary.

### 6. AVG() Instead of Explicit SUM() / COUNT()

Using AVG() can simplify the percentage expression.

However, a shorter query does not automatically
guarantee faster execution.

The database may maintain similar aggregate states
for both formulations.

### 7. EXPLAIN

The execution plan can be inspected using:

```sql
explain
select round(
           avg(
               if(order_date = customer_pref_delivery_date, 1, 0)
           ) * 100,
           2
       ) as immediate_percentage
from Delivery
where (customer_id, order_date) in (
    select customer_id,
           min(order_date)
    from Delivery
    group by customer_id
);
```

EXPLAIN can help identify:

- Table scans.
- Index utilization.
- Subquery execution strategies.
- Materialization.
- Join strategies.
- Grouping operations.
- Estimated rows examined.

Additional indexes and schema modifications
are not necessary for the LeetCode submission.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Every first order is immediate | 100.00 |
| Every first order is scheduled | 0.00 |
| One customer with immediate first order | 100.00 |
| One customer with scheduled first order | 0.00 |
| First order is scheduled but later order is immediate | Customer contributes 0 |
| First order is immediate but later orders are scheduled | Customer contributes 1 |
| Customer places multiple orders | Consider only earliest order |
| Delivery IDs are not chronological | Identify earliest using order_date |
| Multiple customers have the same first-order date | Evaluate independently |
| Minimum preferred date comes from a later order | Original equality test remains valid |
| Two out of three first orders are immediate | 66.67 |
| One out of three first orders is immediate | 33.33 |
| Delivery table is empty, if allowed | Aggregate percentage is NULL unless a default is defined |

The original problem excludes ambiguity from
multiple earliest orders belonging to one customer.

If a production dataset allowed first-order ties,
a tie-handling policy would be required.

## Interview Follow-up Questions

### 1. What is the main challenge in this problem?

Identifying the first order of each customer
before calculating the immediate-order percentage.

Calculating the percentage across all orders
would produce a different metric.

### 2. Why did you use MIN(order_date)?

MIN(order_date) identifies the earliest order
date within each customer's group.

### 3. Why is GROUP BY customer_id necessary?

The earliest order date must be calculated
independently for each customer.

### 4. Why is delivery_id invalid in the original GROUP BY?

A customer can have multiple delivery IDs.

Therefore, customer_id does not uniquely
determine delivery_id.

The selected column is neither grouped,
aggregated nor functionally dependent on
the grouping column.

### 5. What is ONLY_FULL_GROUP_BY?

It is a MySQL SQL mode that rejects ambiguous
aggregate queries containing non-aggregated columns
that are not appropriately grouped or functionally
dependent on the grouping columns.

### 6. Does MIN(order_date) automatically retrieve the
corresponding delivery_id?

No.

MIN() returns the smallest value of its expression.

It does not automatically retrieve other attributes
from the record containing that minimum.

### 7. Can the two independent MIN() values come from
different records?

Yes.

Each aggregate function is evaluated independently.

### 8. Why does the original MIN() comparison still work?

Every preferred delivery date is at least as late
as its corresponding order date.

Every later order occurs after the first order date.

Therefore, only the first order can have a preferred
delivery date equal to the earliest order date.

The two minimum dates are equal if and only if
the first order is immediate.

### 9. Would this approach work if preferred delivery dates
could precede order dates?

Not necessarily.

A later order might contain a preferred date equal
to or earlier than the customer's first order date.

The independent MIN() comparison could then
produce an incorrect classification.

### 10. Why not group by both customer_id and delivery_id?

delivery_id uniquely identifies an order.

Grouping by it would produce one group per order
instead of one group per customer.

### 11. What is a derived table?

A subquery used inside the FROM clause.

Its result can be referenced as a logical table
by the surrounding query.

### 12. Why do we need new_table?

It provides an alias for the derived table
in the FROM clause.

MySQL requires derived tables to have aliases.

### 13. Can AVG() replace SUM() / COUNT()?

Yes.

When immediate orders are represented as 1
and scheduled orders as 0, their average
represents the immediate-order proportion.

### 14. Why multiply by 100?

The average of binary indicators is a ratio
between 0 and 1.

Multiplication by 100 converts it into a percentage.

### 15. Why not use WHERE to filter immediate orders first?

Doing so would remove scheduled first orders
before the earliest-order calculation.

It could incorrectly select later immediate orders.

### 16. What is tuple comparison?

Tuple comparison matches combinations of
multiple column values.

For example:

```sql
where (customer_id, order_date) in (...)
```

This ensures the order date is associated
with the correct customer.

### 17. Why must tuple comparison include customer_id?

Different customers may have identical order dates.

Matching only dates could include later orders
belonging to other customers.

### 18. What is ROW_NUMBER()?

A window function assigning sequential row numbers
within an ordered partition.

It can identify the first, second or last
record for each customer.

### 19. What is the difference between GROUP BY
and PARTITION BY?

GROUP BY collapses records into aggregate groups.

PARTITION BY defines groups for window calculations
while preserving individual records.

### 20. Why use a CTE with ROW_NUMBER()?

Window function results cannot generally be
filtered directly using WHERE at the same query level.

A CTE makes the calculated row number available
to the outer query.

### 21. Is ROW_NUMBER() always faster than MIN()?

No.

ROW_NUMBER() may require sorting and window processing.

MIN() may benefit from efficient grouped aggregation
or suitable indexes.

Performance depends on the execution plan.

### 22. How would you retrieve the actual first-order
details of every customer?

```sql
select *
from Delivery
where (customer_id, order_date) in (
    select customer_id,
           min(order_date)
    from Delivery
    group by customer_id
);
```

This preserves all columns belonging to
the actual first orders.

### 23. How would you retrieve only customers whose
first order was immediate?

```sql
select customer_id,
       delivery_id,
       order_date
from Delivery
where (customer_id, order_date) in (
    select customer_id,
           min(order_date)
    from Delivery
    group by customer_id
)
and order_date = customer_pref_delivery_date;
```

The first-order selection is determined
from all delivery records.

The additional equality condition retains
only immediate first orders.

### 24. How would you count immediate and scheduled
first orders separately?

```sql
select
    sum(
        if(order_date = customer_pref_delivery_date, 1, 0)
    ) as immediate_count,

    sum(
        if(order_date <> customer_pref_delivery_date, 1, 0)
    ) as scheduled_count

from Delivery
where (customer_id, order_date) in (
    select customer_id,
           min(order_date)
    from Delivery
    group by customer_id
);
```

This calculates both categories using
conditional aggregation.

### 25. How would you calculate the scheduled
first-order percentage?

```sql
select round(
           avg(
               if(
                   order_date <> customer_pref_delivery_date,
                   1,
                   0
               )
           ) * 100,
           2
       ) as scheduled_percentage
from Delivery
where (customer_id, order_date) in (
    select customer_id,
           min(order_date)
    from Delivery
    group by customer_id
);
```

The classification condition is reversed.

### 26. How would you find the latest order
of every customer?

```sql
select *
from Delivery
where (customer_id, order_date) in (
    select customer_id,
           max(order_date)
    from Delivery
    group by customer_id
);
```

MAX(order_date) identifies the latest order date.

If multiple orders share that date, this query
returns every matching latest-order record.

### 27. How would you retrieve exactly one latest
order per customer?

```sql
with ranked_orders as (
    select *,
           row_number() over (
               partition by customer_id
               order by order_date desc,
                        delivery_id desc
           ) as rn
    from Delivery
)
select *
from ranked_orders
where rn = 1;
```

The delivery_id provides a deterministic
secondary ordering rule.

### 28. How would you retrieve the second order
of every customer?

```sql
with ranked_orders as (
    select *,
           row_number() over (
               partition by customer_id
               order by order_date,
                        delivery_id
           ) as rn
    from Delivery
)
select *
from ranked_orders
where rn = 2;
```

Customers with fewer than two orders
do not appear in the result.

### 29. How would you calculate the average delivery delay
of each customer's first order?

```sql
select round(
           avg(
               datediff(
                   customer_pref_delivery_date,
                   order_date
               )
           ),
           2
       ) as average_preferred_delay
from Delivery
where (customer_id, order_date) in (
    select customer_id,
           min(order_date)
    from Delivery
    group by customer_id
);
```

DATEDIFF() calculates the number of days between
the order and preferred delivery dates.

This measures the preferred delay, not actual
delivery performance, because the schema does
not contain the actual delivery date.

### 30. How would you calculate first-order immediate
percentage for each month?

```sql
with first_orders as (
    select *
    from Delivery
    where (customer_id, order_date) in (
        select customer_id,
               min(order_date)
        from Delivery
        group by customer_id
    )
)
select date_format(order_date, '%Y-%m') as month,
       round(
           avg(
               if(
                   order_date = customer_pref_delivery_date,
                   1,
                   0
               )
           ) * 100,
           2
       ) as immediate_percentage
from first_orders
group by month
order by month;
```

This groups customers according to the month
in which they placed their first order.

It combines first-occurrence analysis with
monthly reporting.

### 31. What if a customer has multiple orders
on their earliest date?

The actual problem guarantees exactly one first order.

If ties were allowed, we would need to define
whether to:

- Select one order using a deterministic tie-breaker.
- Include every tied first order.
- Classify the customer based on whether any
  of the tied orders was immediate.

These interpretations can produce different results.

### 32. How would you optimize this query for millions
of orders?

Possible approaches include:

- A composite index on customer_id and order_date.
- Appropriate covering indexes.
- Efficient grouped aggregation.
- Retrieving only required columns.
- Maintaining first-order summary data for
  frequently accessed analytics.
- Inspecting actual execution plans.

The best strategy depends on data distribution,
query frequency, storage costs and consistency
requirements.

## Relationship With Previous Problems

### 1934. Confirmation Rate

Used:

```sql
avg(if(action = 'confirmed', 1, 0))
```

This calculates the proportion of confirmed requests.

The current problem uses the same binary aggregation
technique to calculate an immediate-order percentage.

The additional challenge is identifying the
correct first-order population.

### 1633. Percentage of Users Attended a Contest

Used:

```sql
count(participants) * 100 / total_users
```

Both problems require identifying the correct
denominator.

In the current problem, the denominator is the
number of customers, not the number of orders.

### 1211. Queries Quality and Percentage

Used:

```sql
avg(if(rating < 3, 1, 0) * 100)
```

Both problems convert conditions into numerical
indicators and calculate percentages.

The current problem requires an additional
first-occurrence selection stage.

### 1193. Monthly Transactions I

Used conditional aggregation to calculate
multiple transaction metrics.

The current problem extends conditional aggregation
by first reducing the source records to a
specific analytical population.

### 197. Rising Temperature

Introduced date comparisons and the importance
of using actual dates instead of assuming
consecutive identifiers.

Similarly, the current problem uses order_date
rather than delivery_id to identify chronology.

## Key Takeaways

- First-occurrence analysis identifies the earliest
  event for each entity.
- MIN(order_date) identifies the earliest order date.
- MIN() returns a value, not an entire record.
- Independent aggregate values can originate
  from different records.
- Comparing independent minimum dates is valid
  here because preferred delivery dates cannot
  precede order dates.
- The original solution's correctness depends
  on the problem's date constraints.
- GROUP BY customer_id produces customer-level groups.
- Unnecessary ungrouped columns can cause SQL errors.
- ONLY_FULL_GROUP_BY prevents ambiguous aggregation.
- Adding a unique order ID to GROUP BY changes
  the grouping granularity.
- Derived tables allow multiple aggregation stages.
- SUM(IF(condition, 1, 0)) counts qualifying records.
- AVG() of binary indicators calculates a proportion.
- Multiplication by 100 converts a ratio into
  a percentage.
- COUNT() depends on what each input record represents.
- The numerator and denominator must refer to
  the same analytical population.
- Filtering qualifying events before identifying
  first occurrences can produce incorrect results.
- Tuple comparison matches multiple column values.
- JOIN with MIN() can retrieve actual earliest records.
- ROW_NUMBER() is useful for first and last record
  analysis.
- RANK() and DENSE_RANK() handle ties differently.
- Window functions preserve individual records.
- GROUP BY collapses records into aggregate groups.
- CTEs can separate logical processing stages.
- Correlated subqueries reference outer-query values.
- NOT EXISTS can identify records without
  an earlier matching event.
- Date columns should determine chronological order,
  not arbitrary identifiers.
- ROUND() should be applied to the final calculation.
- Composite indexes may support first-order lookups.
- SQL performance depends on the physical execution plan.
