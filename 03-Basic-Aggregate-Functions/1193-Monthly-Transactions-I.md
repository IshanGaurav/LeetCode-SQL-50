# 1193. Monthly Transactions I

## Problem Link

[LeetCode - Monthly Transactions I](https://leetcode.com/problems/monthly-transactions-i/)

**Difficulty:** Medium

**SQL Concepts:** DATE_FORMAT(), COUNT(), SUM(), IF(), CASE WHEN, GROUP BY, Conditional Aggregation, Date Functions, Multi-Column Grouping, ENUM

## Problem Understanding

We are given the following table:

### Transactions

| Column     | Data Type |
|------------|-----------|
| id         | int       |
| country    | varchar   |
| state      | enum      |
| amount     | int       |
| trans_date | date      |

- id is the primary key.
- Each row represents an incoming transaction.
- state contains either 'approved' or 'declined'.
- amount represents the transaction value.
- trans_date represents the transaction date.

For every combination of year-month and country,
we need to generate a transaction summary containing:

1. Total number of transactions.
2. Number of approved transactions.
3. Total amount of all transactions.
4. Total amount of approved transactions.

The output must contain:

- month
- country
- trans_count
- approved_count
- trans_total_amount
- approved_total_amount

The month must follow the YYYY-MM format.

The result can be returned in any order.

## Intuition

Every transaction contains a complete date.

However, the requirement is to generate monthly
reports rather than daily reports.

Therefore, we first extract the year and month
from trans_date using DATE_FORMAT().

Next, transactions must be grouped according to
both month and country because each country needs
its own monthly transaction summary.

Within each group, we calculate four metrics.

### Metric 1: Total Transactions

COUNT(id)

This counts every transaction in the group.

### Metric 2: Approved Transactions

SUM(IF(state = 'approved', 1, 0))

Every approved transaction contributes 1,
whereas every declined transaction contributes 0.

The sum represents the approved transaction count.

### Metric 3: Total Transaction Amount

SUM(amount)

This adds the amounts of all transactions,
regardless of their state.

### Metric 4: Approved Transaction Amount

SUM(IF(state = 'approved', amount, 0))

Approved transactions contribute their amount,
whereas declined transactions contribute zero.

This allows all four metrics to be calculated
using a single GROUP BY operation.

## Observations

- Transactions are stored with complete dates.
- DATE_FORMAT() extracts the year and month.
- Both year and month must be preserved.
- Grouping only by month number would incorrectly
  combine transactions from different years.
- Each month-country combination requires its own group.
- COUNT(id) counts all transactions because id
  is a non-NULL primary key.
- COUNT(*) is equivalent to COUNT(id) here.
- Approved transactions must be counted conditionally.
- Declined transactions still contribute to trans_count.
- Declined transactions still contribute to
  trans_total_amount.
- Declined transactions do not contribute to
  approved_count or approved_total_amount.
- SUM(IF()) enables conditional aggregation.
- A group containing only declined transactions
  must still appear in the result.
- Such a group must have zero approved_count
  and zero approved_total_amount.
- Filtering approved transactions using WHERE
  would produce incorrect totals.
- MySQL supports SELECT aliases in GROUP BY.
- DISTINCT is unnecessary because id is unique.
- No JOIN, subquery or ORDER BY clause is required.

## Approach

1. Access the Transactions table.
2. Convert trans_date into YYYY-MM format using
   DATE_FORMAT(trans_date, '%Y-%m').
3. Assign the alias month to the formatted date.
4. Retrieve the country column.
5. Count all transactions using COUNT(id).
6. Count approved transactions using:

   SUM(IF(state = 'approved', 1, 0))

7. Calculate the total transaction amount using:

   SUM(amount)

8. Calculate the total approved transaction amount using:

   SUM(IF(state = 'approved', amount, 0))

9. Group transactions by month and country.
10. Return the calculated monthly summary.

## Dry Run

### Example Input: Transactions

| id | country | state    | amount | trans_date |
|----|---------|----------|--------|------------|
| 1  | US      | approved | 1000   | 2025-01-05 |
| 2  | US      | declined | 500    | 2025-01-10 |
| 3  | US      | approved | 1500   | 2025-01-20 |
| 4  | IN      | approved | 2000   | 2025-01-12 |
| 5  | IN      | declined | 800    | 2025-01-18 |
| 6  | US      | declined | 700    | 2025-02-03 |
| 7  | US      | declined | 300    | 2025-02-15 |
| 8  | IN      | approved | 2500   | 2025-02-10 |
| 9  | IN      | approved | 1500   | 2025-02-25 |
| 10 | US      | approved | 900    | 2026-01-05 |

This example covers:

- Multiple transactions in the same month.
- Multiple countries.
- Approved and declined transactions.
- A group containing only declined transactions.
- A group containing only approved transactions.
- The same calendar month in different years.

### Step 1: Apply DATE_FORMAT()

Expression:

```sql
date_format(trans_date, '%Y-%m')
```

| id | trans_date | month   |
|----|------------|---------|
| 1  | 2025-01-05 | 2025-01 |
| 2  | 2025-01-10 | 2025-01 |
| 3  | 2025-01-20 | 2025-01 |
| 4  | 2025-01-12 | 2025-01 |
| 5  | 2025-01-18 | 2025-01 |
| 6  | 2025-02-03 | 2025-02 |
| 7  | 2025-02-15 | 2025-02 |
| 8  | 2025-02-10 | 2025-02 |
| 9  | 2025-02-25 | 2025-02 |
| 10 | 2026-01-05 | 2026-01 |

Notice that January 2025 and January 2026 remain
separate because the formatted value includes
both the year and month.

### Step 2: Calculate Conditional Values

Evaluate the following expressions for every row:

```sql
if(state = 'approved', 1, 0)
```

```sql
if(state = 'approved', amount, 0)
```

| id | state    | amount | Approved Indicator | Approved Amount |
|----|----------|--------|--------------------|-----------------|
| 1  | approved | 1000   | 1                  | 1000            |
| 2  | declined | 500    | 0                  | 0               |
| 3  | approved | 1500   | 1                  | 1500            |
| 4  | approved | 2000   | 1                  | 2000            |
| 5  | declined | 800    | 0                  | 0               |
| 6  | declined | 700    | 0                  | 0               |
| 7  | declined | 300    | 0                  | 0               |
| 8  | approved | 2500   | 1                  | 2500            |
| 9  | approved | 1500   | 1                  | 1500            |
| 10 | approved | 900    | 1                  | 900             |

Every transaction remains available for aggregation.

Declined transactions simply contribute zero to
the approved-specific metrics.

### Step 3: Apply GROUP BY

```sql
group by month, country
```

The following groups are created:

| month   | country | Transaction IDs |
|---------|---------|-----------------|
| 2025-01 | US      | 1, 2, 3         |
| 2025-01 | IN      | 4, 5            |
| 2025-02 | US      | 6, 7            |
| 2025-02 | IN      | 8, 9            |
| 2026-01 | US      | 10              |

Each group is aggregated independently.

### Step 4: Calculate Metrics for January 2025, US

Transactions:

| id | state    | amount |
|----|----------|--------|
| 1  | approved | 1000   |
| 2  | declined | 500    |
| 3  | approved | 1500   |

Total Transaction Count:

COUNT(id) = 3

Approved Transaction Count:

SUM(1, 0, 1) = 2

Total Transaction Amount:

1000 + 500 + 1500 = 3000

Approved Transaction Amount:

1000 + 0 + 1500 = 2500

Result:

| month   | country | trans_count | approved_count | trans_total_amount | approved_total_amount |
|---------|---------|-------------|----------------|--------------------|-----------------------|
| 2025-01 | US      | 3           | 2              | 3000               | 2500                  |

### Step 5: Calculate Metrics for January 2025, IN

Total Transaction Count:

2

Approved Transaction Count:

1 + 0 = 1

Total Transaction Amount:

2000 + 800 = 2800

Approved Transaction Amount:

2000 + 0 = 2000

### Step 6: Calculate Metrics for February 2025, US

Both transactions are declined.

Total Transaction Count:

2

Approved Transaction Count:

0 + 0 = 0

Total Transaction Amount:

700 + 300 = 1000

Approved Transaction Amount:

0 + 0 = 0

Notice that this group still appears in the output,
even though it contains no approved transactions.

### Step 7: Calculate Metrics for February 2025, IN

Both transactions are approved.

Total Transaction Count:

2

Approved Transaction Count:

1 + 1 = 2

Total Transaction Amount:

2500 + 1500 = 4000

Approved Transaction Amount:

2500 + 1500 = 4000

### Step 8: Calculate Metrics for January 2026, US

Total Transaction Count:

1

Approved Transaction Count:

1

Total Transaction Amount:

900

Approved Transaction Amount:

900

### Final Output

| month   | country | trans_count | approved_count | trans_total_amount | approved_total_amount |
|---------|---------|-------------|----------------|--------------------|-----------------------|
| 2025-01 | US      | 3           | 2              | 3000               | 2500                  |
| 2025-01 | IN      | 2           | 1              | 2800               | 2000                  |
| 2025-02 | US      | 2           | 0              | 1000               | 0                     |
| 2025-02 | IN      | 2           | 2              | 4000               | 4000                  |
| 2026-01 | US      | 1           | 1              | 900                | 900                   |

The output order may vary because the problem
does not require sorting.

## SQL Solution

```sql
-- Retrieve the required monthly transaction metrics
select

-- Extract the year and month from the transaction date
date_format(trans_date, '%Y-%m') as month  ,

-- Retrieve the country
country ,

-- Count all transactions
count(id) as trans_count ,

-- Count only approved transactions
sum(if(state='approved',1,0)) as approved_count ,

-- Calculate the total amount of all transactions
sum(amount) as trans_total_amount ,

-- Calculate the total amount of approved transactions
sum(if(state='approved',amount,0)) as approved_total_amount

from transactions

-- Generate a separate summary for each month and country
group by month, country
```

## Important Concept 1: DATE_FORMAT()

DATE_FORMAT() is a MySQL function that converts
a date or datetime value into a formatted string.

### Syntax

```sql
DATE_FORMAT(date, format)
```

### Examples

```sql
select date_format('2025-01-15', '%Y-%m');
-- Output: 2025-01
```

```sql
select date_format('2025-01-15', '%d-%m-%Y');
-- Output: 15-01-2025
```

```sql
select date_format('2025-01-15', '%M %Y');
-- Output: January 2025
```

### Common Format Specifiers

| Specifier | Description | Example |
|-----------|-------------|---------|
| %Y | Four-digit year | 2025 |
| %y | Two-digit year | 25 |
| %m | Numeric month, zero-padded | 01 |
| %c | Numeric month | 1 |
| %M | Full month name | January |
| %b | Abbreviated month name | Jan |
| %d | Day of month, zero-padded | 05 |
| %e | Day of month | 5 |
| %W | Full weekday name | Wednesday |
| %a | Abbreviated weekday name | Wed |
| %H | Hour in 24-hour format | 14 |
| %i | Minutes | 30 |
| %s | Seconds | 45 |

### Application in This Problem

```sql
date_format(trans_date, '%Y-%m') as month
```

The format combines:

- Four-digit year using %Y.
- Two-digit month using %m.

For example:

2025-01-05 -> 2025-01

2025-01-25 -> 2025-01

2025-02-10 -> 2025-02

Transactions belonging to the same calendar month
receive the same formatted grouping value.

## Important Concept 2: DATE_FORMAT() vs YEAR() and MONTH()

MySQL also provides separate functions for
extracting date components.

```sql
select year('2025-01-15');
-- Output: 2025
```

```sql
select month('2025-01-15');
-- Output: 1
```

### Comparison

| Function | Example Output | Purpose |
|----------|----------------|---------|
| YEAR() | 2025 | Extract year |
| MONTH() | 1 | Extract numeric month |
| MONTHNAME() | January | Extract month name |
| DATE_FORMAT() | 2025-01 | Generate formatted representation |
| EXTRACT(YEAR_MONTH FROM date) | 202501 | Extract combined year-month |

DATE_FORMAT() is convenient because it directly
produces the required YYYY-MM output.

## Important Concept 3: Why Year and Month Are Both Required

Consider the following transactions:

| id | trans_date | amount |
|----|------------|--------|
| 1  | 2025-01-10 | 1000   |
| 2  | 2026-01-15 | 2000   |

If we group using:

```sql
group by month(trans_date)
```

Both records are grouped under month number 1.

This incorrectly combines transactions occurring
in different years.

The resulting total would be:

1000 + 2000 = 3000

However, January 2025 and January 2026 must
be treated separately.

Correct grouping:

```sql
group by date_format(trans_date, '%Y-%m')
```

Result:

| month   | amount |
|---------|--------|
| 2025-01 | 1000   |
| 2026-01 | 2000   |

Including the year prevents unrelated months
from being combined.

## Important Concept 4: GROUP BY Multiple Columns

GROUP BY can group records using multiple columns.

### Syntax

```sql
SELECT column1,
       column2,
       aggregate_function(column3)
FROM table_name
GROUP BY column1, column2;
```

In this problem:

```sql
group by month, country
```

The database groups records based on the combination
of month and country.

For example:

- 2025-01, US
- 2025-01, IN
- 2025-02, US
- 2025-02, IN

Each combination is a separate group.

### Grouping Only by Month

```sql
group by month
```

This would combine transactions from different
countries within the same month.

### Grouping Only by Country

```sql
group by country
```

This would combine transactions from different
months belonging to the same country.

### Grouping by Both

```sql
group by month, country
```

This creates the required monthly country-level
transaction summaries.

Grouping by country and month in the reverse order
would create the same logical groups.

Neither grouping order guarantees sorted output.

## Important Concept 5: COUNT()

COUNT() is an aggregate function used to count rows
or non-NULL values.

| Expression | Description |
|------------|-------------|
| COUNT(*) | Counts all rows |
| COUNT(column) | Counts non-NULL values |
| COUNT(DISTINCT column) | Counts unique non-NULL values |
| COUNT(1) | Counts all rows |

In the original solution:

```sql
count(id) as trans_count
```

Since id is the primary key, it cannot be NULL.

Therefore:

```sql
COUNT(id)
```

and:

```sql
COUNT(*)
```

produce the same result.

COUNT(*) is commonly used when the intention is
to count transaction records.

Neither formulation is universally faster.

## Important Concept 6: SUM()

SUM() calculates the total of non-NULL numeric values.

### Syntax

```sql
SUM(expression)
```

Example:

| amount |
|--------|
| 1000   |
| 500    |
| 1500   |

```sql
select sum(amount)
from Transactions;
```

Result:

3000

### SUM() With NULL Values

Consider:

100, NULL, 200

SUM() returns:

300

If every value is NULL, SUM() returns NULL.

SUM() does not automatically convert missing values
into zero.

In this problem, SUM(amount) calculates the total
transaction amount within every group.

## Important Concept 7: Conditional Aggregation

Conditional aggregation combines conditional
expressions with aggregate functions.

Common patterns include:

```sql
SUM(IF(condition, 1, 0))
```

```sql
SUM(IF(condition, amount, 0))
```

```sql
COUNT(CASE WHEN condition THEN 1 END)
```

```sql
AVG(CASE WHEN condition THEN 1 ELSE 0 END)
```

These expressions calculate metrics for selected
records without removing other rows from the group.

In this problem, we need both:

- Metrics involving all transactions.
- Metrics involving only approved transactions.

Conditional aggregation allows both types of
metrics to be calculated within a single query.

### Real-World Applications

- Payment processing dashboards.
- Monthly revenue reports.
- Successful and failed API requests.
- E-commerce order analytics.
- Bank transaction reports.
- Employee attendance summaries.
- Customer conversion reports.
- Subscription payment analytics.

## Important Concept 8: Conditional Counting Using SUM(IF())

The original solution uses:

```sql
sum(if(state='approved',1,0))
```

The IF() function converts approved transactions
into 1 and declined transactions into 0.

| state    | IF Result |
|----------|-----------|
| approved | 1         |
| declined | 0         |
| approved | 1         |
| approved | 1         |
| declined | 0         |

SUM():

1 + 0 + 1 + 1 + 0 = 3

There are three approved transactions.

This pattern is useful whenever the number of rows
satisfying a condition must be calculated.

## Important Concept 9: Conditional Sum

The following expression calculates the total
amount of approved transactions:

```sql
sum(if(state='approved',amount,0))
```

Consider:

| state    | amount | IF Result |
|----------|--------|-----------|
| approved | 1000   | 1000      |
| declined | 500    | 0         |
| approved | 1500   | 1500      |

SUM():

1000 + 0 + 1500 = 2500

The approved transaction amount is 2500.

Unlike conditional counting, we return the
transaction amount instead of 1.

### Conditional Count vs Conditional Sum

| Expression | Purpose |
|------------|---------|
| SUM(IF(condition, 1, 0)) | Count matching records |
| SUM(IF(condition, amount, 0)) | Sum matching amounts |
| AVG(IF(condition, 1, 0)) | Calculate matching proportion |

These are three important conditional
aggregation patterns.

## Important Concept 10: IF() vs CASE WHEN

MySQL provides the IF() conditional function.

### Syntax

```sql
IF(condition, value_if_true, value_if_false)
```

CASE WHEN provides a standard SQL alternative.

### Conditional Count Using IF()

```sql
sum(if(state = 'approved', 1, 0))
```

### Conditional Count Using CASE WHEN

```sql
sum(
    case
        when state = 'approved' then 1
        else 0
    end
)
```

### Conditional Amount Using IF()

```sql
sum(if(state = 'approved', amount, 0))
```

### Conditional Amount Using CASE WHEN

```sql
sum(
    case
        when state = 'approved' then amount
        else 0
    end
)
```

### Comparison

| Feature | IF() | CASE WHEN |
|---------|------|-----------|
| MySQL support | Yes | Yes |
| Standard SQL | No | Yes |
| Simple conditions | Concise | More verbose |
| Multiple conditions | Nested IF() | Multiple WHEN clauses |
| Portability | Lower | Higher |

Both produce equivalent conditional values
for this problem.

CASE WHEN is generally preferred when queries
need to work across multiple database systems.

## Important Concept 11: COUNT(IF()) vs SUM(IF())

Consider the following states:

approved, declined, approved

The expression:

```sql
if(state = 'approved', 1, 0)
```

produces:

1, 0, 1

### Using SUM()

```sql
sum(if(state = 'approved', 1, 0))
```

Result:

1 + 0 + 1 = 2

Correct approved transaction count.

### Using COUNT()

```sql
count(if(state = 'approved', 1, 0))
```

Result:

3

This is incorrect because COUNT() counts
all non-NULL values, including zero.

### Correct Conditional COUNT()

```sql
count(if(state = 'approved', 1, null))
```

The values become:

1, NULL, 1

COUNT() returns:

2

Therefore, conditional counting can be implemented
using either:

- SUM() with 1 and 0.
- COUNT() with a non-NULL value and NULL.

## Important Concept 12: Why ELSE 0 Is Important

Consider a group containing only declined transactions.

```sql
sum(
    case
        when state = 'approved' then amount
    end
)
```

CASE without ELSE returns NULL when
the condition is not satisfied.

For amounts 500 and 700, both declined:

CASE values:

NULL, NULL

SUM(NULL, NULL) returns NULL.

However, the expected approved_total_amount is zero.

Correct version:

```sql
sum(
    case
        when state = 'approved' then amount
        else 0
    end
)
```

The values become:

0, 0

SUM() returns zero.

The original IF() expression correctly handles
this case because the false branch returns 0.

## Important Concept 13: WHERE vs Conditional Aggregation

WHERE removes records before aggregation.

Conditional aggregation controls the contribution
of each record without removing it.

### Incorrect Approach

```sql
select date_format(trans_date, '%Y-%m') as month,
       country,
       count(*) as trans_count,
       sum(amount) as trans_total_amount
from Transactions
where state = 'approved'
group by month, country;
```

Consider:

| state    | amount |
|----------|--------|
| approved | 1000   |
| declined | 500    |
| approved | 1500   |

After WHERE:

| state    | amount |
|----------|--------|
| approved | 1000   |
| approved | 1500   |

Total count becomes 2 instead of 3.

Total amount becomes 2500 instead of 3000.

Groups containing only declined transactions
would also disappear completely.

Therefore, WHERE cannot be used to filter approved
transactions when both overall and approved-only
metrics are required.

Conditional aggregation is the correct technique.

## Important Concept 14: SELECT Aliases in GROUP BY

The original query creates the alias:

```sql
date_format(trans_date, '%Y-%m') as month
```

It then uses:

```sql
group by month, country
```

MySQL allows SELECT aliases to be referenced
in GROUP BY.

The following version is also valid:

```sql
group by date_format(trans_date, '%Y-%m'), country
```

The explicit expression avoids depending on
GROUP BY alias support, which varies across
database systems.

However, DATE_FORMAT() itself is MySQL-specific,
so additional syntax changes would be required
for full portability.

## Important Concept 15: ENUM Data Type

ENUM is a MySQL data type that represents values
from a predefined collection.

In this problem:

```sql
state ENUM('approved', 'declined')
```

The state column represents the status of a transaction.

Other examples include:

```sql
ENUM('pending', 'completed', 'cancelled')
```

```sql
ENUM('active', 'inactive')
```

```sql
ENUM('admin', 'user', 'moderator')
```

ENUM is useful when a column has a limited set
of expected categories.

An application must also consider how NULL values
and invalid input are handled by the schema
and SQL configuration.

## Important Concept 16: Monthly Reporting

Monthly reporting summarizes individual events
at a month-level granularity.

The same reporting pattern can be applied to:

- Daily reports.
- Weekly reports.
- Quarterly reports.
- Yearly reports.

### Daily Reporting

```sql
group by trans_date, country
```

### Monthly Reporting

```sql
group by date_format(trans_date, '%Y-%m'), country
```

### Quarterly Reporting

```sql
group by year(trans_date),
         quarter(trans_date),
         country
```

### Yearly Reporting

```sql
group by year(trans_date), country
```

The appropriate grouping depends on the required
reporting granularity.

## Alternative Approach 1: CASE WHEN

```sql
select date_format(trans_date, '%Y-%m') as month,
       country,
       count(*) as trans_count,

       sum(
           case
               when state = 'approved' then 1
               else 0
           end
       ) as approved_count,

       sum(amount) as trans_total_amount,

       sum(
           case
               when state = 'approved' then amount
               else 0
           end
       ) as approved_total_amount

from Transactions
group by month, country;
```

This replaces MySQL IF() with standard SQL
conditional expressions.

The logic remains the same.

The original solution is more concise for MySQL,
while CASE WHEN is useful for portability and
more complicated conditional calculations.

## Alternative Approach 2: Conditional COUNT()

```sql
select date_format(trans_date, '%Y-%m') as month,
       country,
       count(*) as trans_count,

       count(
           case
               when state = 'approved' then 1
           end
       ) as approved_count,

       sum(amount) as trans_total_amount,

       sum(
           case
               when state = 'approved' then amount
               else 0
           end
       ) as approved_total_amount

from Transactions
group by month, country;
```

CASE without ELSE produces NULL for
declined transactions.

COUNT() ignores those NULL values.

Therefore, only approved transactions are counted.

The approved amount calculation retains ELSE 0
because SUM() would otherwise return NULL for
groups with no approved transactions.

## Alternative Approach 3: MySQL Boolean Expressions

MySQL evaluates Boolean comparisons numerically:

- TRUE -> 1
- FALSE -> 0
- UNKNOWN -> NULL

Therefore, when transaction states are non-NULL,
we can write:

```sql
select date_format(trans_date, '%Y-%m') as month,
       country,
       count(*) as trans_count,
       sum(state = 'approved') as approved_count,
       sum(amount) as trans_total_amount,
       sum(if(state = 'approved', amount, 0))
           as approved_total_amount
from Transactions
group by month, country;
```

For the states:

approved, declined, approved

The expression:

```sql
state = 'approved'
```

produces:

1, 0, 1

SUM() returns 2.

This approach is concise but relies on MySQL's
numeric treatment of Boolean expressions.

If NULL states were permitted, SUM(state = 'approved')
could return NULL for an entirely NULL group.

A defensive formulation would be:

```sql
sum(coalesce(state = 'approved', 0))
```

The original IF() approach explicitly returns
zero when the condition is false or unknown.

## Alternative Approach 4: YEAR(), MONTH() and CONCAT()

```sql
select concat(
           year(trans_date),
           '-',
           lpad(month(trans_date), 2, '0')
       ) as month,

       country,
       count(*) as trans_count,
       sum(if(state = 'approved', 1, 0))
           as approved_count,
       sum(amount) as trans_total_amount,
       sum(if(state = 'approved', amount, 0))
           as approved_total_amount

from Transactions
group by month, country;
```

### How It Works

For the date:

2025-01-15

YEAR():

2025

MONTH():

1

LPAD():

01

CONCAT():

2025-01

The final formatted value matches DATE_FORMAT().

However, DATE_FORMAT() is simpler and directly
expresses the intended output format.

## Alternative Approach 5: Common Table Expression

```sql
with transaction_details as (
    select date_format(trans_date, '%Y-%m') as month,
           country,
           amount,

           case
               when state = 'approved' then 1
               else 0
           end as is_approved,

           case
               when state = 'approved' then amount
               else 0
           end as approved_amount

    from Transactions
)
select month,
       country,
       count(*) as trans_count,
       sum(is_approved) as approved_count,
       sum(amount) as trans_total_amount,
       sum(approved_amount) as approved_total_amount
from transaction_details
group by month, country;
```

### How It Works

1. Format transaction dates.
2. Calculate approved indicators.
3. Calculate conditional approved amounts.
4. Store the logical intermediate result in a CTE.
5. Aggregate the calculated values by month and country.

This separates row-level transformations from
group-level aggregation.

It can improve readability in complex reports
but is unnecessary for this particular query.

A CTE is not inherently faster than the original
direct aggregation approach.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| DATE_FORMAT() + SUM(IF()) | Concise original MySQL solution |
| SUM(CASE WHEN) | Portable conditional aggregation |
| Conditional COUNT() | Direct counting of qualifying rows |
| Boolean SUM() | Short MySQL-specific expression |
| YEAR() + MONTH() + CONCAT() | Explicit date component formatting |
| CTE | Separates transformations and aggregation |

The original solution is appropriate because
it calculates all required metrics directly
without unnecessary joins or subqueries.

No alternative is guaranteed to be faster.

Actual performance depends on the execution plan.

## Common Incorrect Approach 1: Using WHERE

```sql
where state = 'approved'
```

This removes declined transactions before
aggregation.

As a result, total transaction count and
total transaction amount become incorrect.

Groups containing only declined transactions
also disappear.

Use conditional aggregation instead.

## Common Incorrect Approach 2: Grouping Only by Month

```sql
group by month
```

This combines transactions belonging to different
countries within the same month.

The requirement is to calculate separate summaries
for each month-country combination.

Correct:

```sql
group by month, country
```

## Common Incorrect Approach 3: Grouping Only by Country

```sql
group by country
```

This combines transactions from different months.

The result becomes a country-level summary rather
than a monthly country-level summary.

## Common Incorrect Approach 4: Ignoring the Year

```sql
month(trans_date)
```

This returns only the numeric month.

January 2025 and January 2026 would both produce 1.

These transactions would be incorrectly grouped
together if only the numeric month and country
were used as grouping keys.

Correct:

```sql
date_format(trans_date, '%Y-%m')
```

## Common Incorrect Approach 5: Grouping by the Complete Date

```sql
group by trans_date, country
```

This creates separate groups for each day.

The problem requires monthly summaries.

All days within the same calendar month must
share the same grouping value.

## Common Incorrect Approach 6: Using COUNT(IF()) With Zero

```sql
count(if(state = 'approved', 1, 0))
```

Both 1 and 0 are non-NULL.

COUNT() therefore counts all transactions.

Correct:

```sql
sum(if(state = 'approved', 1, 0))
```

Alternatively:

```sql
count(if(state = 'approved', 1, null))
```

## Common Incorrect Approach 7: Counting Approved Amounts

```sql
count(if(state = 'approved', amount, null))
```

This counts approved transactions with
non-NULL amounts.

It does not calculate their monetary total.

For approved amounts of 1000 and 1500:

COUNT() returns 2.

SUM() returns 2500.

Correct:

```sql
sum(if(state = 'approved', amount, 0))
```

## Common Incorrect Approach 8: Summing Transaction IDs

```sql
sum(if(state = 'approved', id, 0))
```

Transaction IDs are identifiers.

Adding their numeric values does not calculate
either the number or monetary amount of transactions.

Use 1 for conditional counting and amount for
conditional monetary aggregation.

## Common Incorrect Approach 9: Missing ELSE 0

```sql
sum(case when state = 'approved' then amount end)
```

A group without approved transactions would
contain only NULL conditional values.

SUM() would return NULL instead of zero.

Correct:

```sql
sum(
    case
        when state = 'approved' then amount
        else 0
    end
)
```

## Common Incorrect Approach 10: Grouping by State

```sql
group by month, country, state
```

This generates separate rows for approved and
declined transactions.

The problem requires one row per month and country
containing both overall and approved metrics.

Therefore, state must be used inside conditional
aggregate expressions rather than as an
additional grouping column.

## Common Incorrect Approach 11: Incorrect Date Format

```sql
date_format(trans_date, '%y-%m')
```

The lowercase %y returns a two-digit year.

For example:

25-01

The required format is:

2025-01

Therefore, uppercase %Y must be used.

Similarly:

```sql
date_format(trans_date, '%Y-%M')
```

would return a month name instead of the required
numeric month.

Correct:

```sql
date_format(trans_date, '%Y-%m')
```

## Common Incorrect Approach 12: Using DISTINCT on Amount

```sql
sum(distinct amount)
```

Different transactions can have identical amounts.

Consider:

| id | amount |
|----|--------|
| 1  | 1000   |
| 2  | 1000   |
| 3  | 500    |

Correct total:

1000 + 1000 + 500 = 2500

SUM(DISTINCT amount):

1000 + 500 = 1500

Every individual transaction must contribute
to the total amount.

DISTINCT would incorrectly remove repeated values.

## Logical Query Execution Order

Although the query starts with SELECT, its logical
processing can be understood as:

1. FROM: Access the Transactions table.

2. Grouping expression:
   Determine the year-month value for each transaction.

3. GROUP BY:
   Create groups based on year-month and country.

4. Aggregate evaluation:
   - COUNT(id) calculates total transaction count.
   - SUM(IF(...)) calculates approved transaction count.
   - SUM(amount) calculates total transaction amount.
   - SUM(IF(...)) calculates approved transaction amount.

5. SELECT:
   Return the grouping columns and calculated metrics.

DATE_FORMAT() is part of the grouping expression.

The IF() expressions are evaluated as inputs
to their respective aggregate functions.

The database optimizer may choose a different
physical execution strategy while preserving
the same logical result.

## Complexity Analysis

Let:

- N = Total number of transactions.
- G = Number of distinct month-country combinations.

The final result contains G rows.

### Table Scan

Every transaction must be examined because
the report covers the entire table.

Assuming a full table scan:

Time Complexity: O(N)

### Row-Level Calculations

For every transaction, the query:

- Formats its transaction date.
- Evaluates its approval state.
- Calculates conditional values.

For bounded date and numeric types, these operations
require bounded work per row.

Time Complexity: O(N)

### Hash-Based Aggregation

Assuming efficient hash-based grouping, each
month-country group maintains aggregate states:

- Total transaction count.
- Approved transaction count.
- Total transaction amount.
- Approved transaction amount.

Expected Time Complexity: O(N)

Auxiliary Space Complexity: O(G)

### Overall Expected Complexity

Under efficient in-memory hash-based aggregation:

Time Complexity: O(N)

Auxiliary Space Complexity: O(G)

### Sort-Based Aggregation

If the database sorts transactions according to
their grouping values:

Sorting Time Complexity: O(N log N)

Aggregation Time Complexity: O(N)

Overall Time Complexity:

O(N log N)

Sorting may require additional memory or temporary
storage.

These are possible algorithmic execution strategies,
not guaranteed MySQL execution plans.

Actual performance depends on indexes, memory,
group cardinality, statistics, storage engine
and aggregation strategies.

## Performance Considerations

### 1. Calculate All Metrics in One Aggregation

The original query calculates four aggregate
metrics in a single logical grouping operation.

This avoids writing separate queries for:

- Total count.
- Approved count.
- Total amount.
- Approved amount.

The database can maintain multiple aggregate
states while processing the same transaction records.

### 2. Avoid Unnecessary JOINs

All required information is available in
the Transactions table.

Additional joins would introduce unnecessary
complexity and potentially multiply records.

### 3. Functions on Date Columns

The grouping expression uses:

```sql
date_format(trans_date, '%Y-%m')
```

An ordinary index on trans_date does not directly
store the formatted year-month expression.

Therefore, the optimizer may still require
additional grouping or sorting work.

This does not make the original query incorrect.

### 4. Indexes for Date-Range Reporting

If a production report frequently retrieves
transactions for a particular date range,
an index on trans_date may help.

```sql
create index idx_transactions_date
on Transactions(trans_date);
```

For example:

```sql
select *
from Transactions
where trans_date >= '2025-01-01'
and trans_date < '2025-02-01';
```

This compares the indexed date column directly
against range boundaries.

It may support an efficient range scan.

In contrast:

```sql
where date_format(trans_date, '%Y-%m') = '2025-01'
```

applies a function to the column and may prevent
a straightforward range lookup using an ordinary
date index.

### 5. Generated Year-Month Column

For frequently accessed monthly reports,
a production database could maintain a generated
numeric year-month column.

```sql
alter table Transactions
add column year_month int
generated always as (
    year(trans_date) * 100 + month(trans_date)
) stored;
```

For January 2025:

year_month = 202501

A composite index could then be considered:

```sql
create index idx_transactions_month_country
on Transactions(year_month, country);
```

This may support more efficient grouping
for queries using the generated column.

However, it introduces storage and index
maintenance overhead.

Such schema modifications are unnecessary
for solving the LeetCode problem.

### 6. Pre-Aggregated Summary Tables

For systems processing millions of daily
transactions, repeatedly scanning historical
data may become expensive.

A monthly summary table could store:

```sql
CREATE TABLE MonthlyTransactionSummary (
    year_month CHAR(7),
    country VARCHAR(50),
    trans_count BIGINT,
    approved_count BIGINT,
    trans_total_amount DECIMAL(20, 2),
    approved_total_amount DECIMAL(20, 2),
    PRIMARY KEY (year_month, country)
);
```

The summary could be maintained using:

- Scheduled batch jobs.
- ETL pipelines.
- Stream-processing systems.
- Incremental aggregation.

This is an illustrative production design,
not part of the original problem.

It introduces considerations such as:

- Data consistency.
- Duplicate-event handling.
- Late-arriving transactions.
- Changes in transaction state.
- Summary refresh strategy.
- Reconciliation with source records.

### 7. Financial Precision

The original schema stores transaction amounts
as integers.

In production financial systems, monetary amounts
are often represented using:

- Integer minor units, such as paise or cents.
- DECIMAL with an appropriate precision and scale.

FLOAT and DOUBLE can introduce approximate
representation errors.

Large transaction totals should also use
numeric types capable of storing the resulting
aggregated amounts.

### 8. Inspect the Execution Plan

```sql
explain
select date_format(trans_date, '%Y-%m') as month,
       country,
       count(id) as trans_count,
       sum(if(state = 'approved', 1, 0))
           as approved_count,
       sum(amount) as trans_total_amount,
       sum(if(state = 'approved', amount, 0))
           as approved_total_amount
from Transactions
group by month, country;
```

EXPLAIN helps inspect:

- Table scans.
- Index usage.
- Estimated rows examined.
- Temporary tables.
- Grouping strategies.
- Additional sorting operations.

Performance improvements should be verified using
actual execution plans and representative data.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| All transactions are approved | Approved metrics equal total metrics |
| All transactions are declined | Approved count and amount are zero |
| Only one transaction exists | Produce one group with appropriate metrics |
| Multiple countries in one month | Produce separate country-level groups |
| Same country across multiple months | Produce separate monthly groups |
| Same month in different years | Keep the years separate |
| Transactions occur on different days of the same month | Aggregate into the same monthly group |
| Transactions occur on the last day of a month | Include in the corresponding month |
| Transaction amount is zero | Count the transaction normally |
| Multiple transactions have equal amounts | Include every transaction amount |
| Transactions table is empty | Empty result |
| Country is NULL, if present | Group NULL country values together for each month |
| Month has no transactions | No group is generated |

A month-country combination with no transactions
cannot appear automatically because GROUP BY only
summarizes groups represented in the source table.

A separate calendar and country reporting grid
would be required to include combinations with
zero transactions.

## Interview Follow-up Questions

### 1. Why did you use DATE_FORMAT()?

The transaction dates contain complete calendar dates,
whereas the problem requires monthly reports.

DATE_FORMAT(trans_date, '%Y-%m') converts dates
into the required year-month representation.

### 2. Why not use MONTH(trans_date)?

MONTH() returns only the numeric month.

Transactions from January 2025 and January 2026
would both return 1.

DATE_FORMAT() preserves both the year and month.

### 3. Why did you use GROUP BY with two columns?

The problem requires a separate transaction
summary for every month-country combination.

Grouping by only one column would combine
records that should remain separate.

### 4. Can COUNT(*) replace COUNT(id)?

Yes.

The id column is a non-NULL primary key.

Both expressions count every transaction in
the corresponding group.

### 5. Why did you use SUM(IF()) for approved_count?

IF() converts approved transactions into 1
and declined transactions into 0.

SUM() adds these indicators to calculate
the approved transaction count.

### 6. Why not use COUNT(IF(state = 'approved', 1, 0))?

COUNT() counts all non-NULL values.

Both 1 and 0 are non-NULL.

Therefore, this expression would count every
transaction instead of only approved transactions.

### 7. How can COUNT() be used correctly for
conditional counting?

```sql
count(
    case
        when state = 'approved' then 1
    end
)
```

CASE returns NULL for non-approved records.

COUNT() ignores those NULL values.

### 8. What is the difference between approved_count
and approved_total_amount?

approved_count represents the number of approved
transactions.

approved_total_amount represents the sum of their
monetary values.

They measure different aspects of transaction activity.

### 9. Why not filter approved transactions in WHERE?

The report also requires statistics involving
declined transactions.

Filtering approved transactions would remove
declined transactions from the total count and amount.

Conditional aggregation preserves all transactions
while calculating approval-specific metrics.

### 10. What happens when every transaction in a
month-country group is declined?

The group still appears.

For two declined transactions of 500 and 700:

- trans_count = 2
- approved_count = 0
- trans_total_amount = 1200
- approved_total_amount = 0

### 11. Can CASE WHEN replace IF()?

Yes.

For example:

```sql
sum(
    case
        when state = 'approved' then 1
        else 0
    end
)
```

CASE WHEN is standard SQL and is more portable
than MySQL IF().

### 12. Why is ELSE 0 necessary in conditional SUM()?

Without ELSE 0, non-matching records become NULL.

If all records are non-matching, SUM() returns NULL.

The problem requires zero approved metrics
for groups containing no approved transactions.

### 13. Can we use the month alias in GROUP BY?

Yes, MySQL supports SELECT aliases in GROUP BY.

Alternatively, repeat the expression:

```sql
group by date_format(trans_date, '%Y-%m'), country
```

Other database systems may have different
alias-resolution rules.

### 14. Does GROUP BY guarantee sorting?

No.

GROUP BY determines how records are aggregated.

ORDER BY determines the output ordering.

The original problem permits any output order,
so ORDER BY is unnecessary.

### 15. How would you sort the report chronologically?

```sql
order by month asc, country asc
```

Because the month values use the fixed-width
YYYY-MM format, their chronological order
matches their ordinary lexicographic order.

### 16. How would you calculate declined transaction counts?

```sql
sum(if(state = 'declined', 1, 0))
    as declined_count
```

This converts declined transactions into 1
and other transactions into 0.

### 17. How would you calculate declined transaction amounts?

```sql
sum(if(state = 'declined', amount, 0))
    as declined_total_amount
```

Only declined transaction amounts contribute
to the resulting sum.

### 18. Can declined_count be calculated using
trans_count - approved_count?

Yes, provided every transaction is classified
as either approved or declined.

Formula:

Declined Count = Total Count - Approved Count

If additional states or NULL states exist,
the formula may count records that are neither
approved nor declined.

### 19. How would you calculate the approval rate
for each month and country?

```sql
select date_format(trans_date, '%Y-%m') as month,
       country,
       round(
           avg(if(state = 'approved', 1, 0)),
           2
       ) as approval_rate
from Transactions
group by month, country;
```

AVG() of binary indicators calculates the proportion
of transactions that were approved.

This is the same technique used in Confirmation Rate.

### 20. How would you calculate the approval percentage?

```sql
select date_format(trans_date, '%Y-%m') as month,
       country,
       round(
           avg(if(state = 'approved', 100, 0)),
           2
       ) as approval_percentage
from Transactions
group by month, country;
```

Approved transactions contribute 100.

Other transactions contribute 0.

The average directly represents the percentage
of approved transactions.

### 21. How would you calculate the average amount
of approved transactions?

```sql
select date_format(trans_date, '%Y-%m') as month,
       country,
       round(
           avg(
               case
                   when state = 'approved' then amount
               end
           ),
           2
       ) as average_approved_amount
from Transactions
group by month, country;
```

Declined transactions become NULL and are
ignored by AVG().

Unlike conditional SUM(), ELSE 0 would be
incorrect here because it would include declined
transactions in the average's denominator.

For groups without approved transactions,
this expression returns NULL.

COALESCE() can provide zero if the business
requirement explicitly defines that behavior.

### 22. How would you find months having at least
100 approved transactions?

```sql
select date_format(trans_date, '%Y-%m') as month,
       country,
       sum(if(state = 'approved', 1, 0))
           as approved_count
from Transactions
group by month, country
having sum(if(state = 'approved', 1, 0)) >= 100;
```

HAVING filters groups after aggregation.

This returns month-country combinations with
at least 100 approved transactions.

### 23. How would you find month-country combinations
having no approved transactions?

```sql
select date_format(trans_date, '%Y-%m') as month,
       country,
       count(*) as trans_count
from Transactions
group by month, country
having sum(if(state = 'approved', 1, 0)) = 0;
```

This retains existing groups in which no transaction
was approved.

It does not generate groups with no transactions.

### 24. How would you calculate yearly transaction
statistics for each country?

```sql
select year(trans_date) as transaction_year,
       country,
       count(*) as trans_count,
       sum(if(state = 'approved', 1, 0))
           as approved_count,
       sum(amount) as trans_total_amount,
       sum(if(state = 'approved', amount, 0))
           as approved_total_amount
from Transactions
group by transaction_year, country;
```

The grouping granularity changes from monthly
to yearly.

The aggregate calculations remain unchanged.

### 25. How would you calculate quarterly statistics?

```sql
select year(trans_date) as transaction_year,
       quarter(trans_date) as transaction_quarter,
       country,
       count(*) as trans_count,
       sum(if(state = 'approved', 1, 0))
           as approved_count,
       sum(amount) as trans_total_amount,
       sum(if(state = 'approved', amount, 0))
           as approved_total_amount
from Transactions
group by transaction_year,
         transaction_quarter,
         country;
```

QUARTER() returns a value from 1 to 4.

The year must also be included to distinguish
quarters belonging to different years.

### 26. How would you calculate the cumulative monthly
approved amount for each country?

```sql
with monthly_summary as (
    select date_format(trans_date, '%Y-%m') as month,
           country,
           sum(if(state = 'approved', amount, 0))
               as approved_amount
    from Transactions
    group by month, country
)
select month,
       country,
       approved_amount,
       sum(approved_amount) over (
           partition by country
           order by month
           rows between unbounded preceding
                    and current row
       ) as cumulative_approved_amount
from monthly_summary
order by country, month;
```

The CTE first generates monthly summaries.

The window function then calculates a running
total for each country independently.

This requires window function support,
available in MySQL 8.0 and later.

### 27. How would you calculate month-over-month
changes in total transaction amounts?

```sql
with monthly_summary as (
    select date_format(trans_date, '%Y-%m') as month,
           country,
           sum(amount) as total_amount
    from Transactions
    group by month, country
),
previous_month_data as (
    select month,
           country,
           total_amount,
           lag(month) over (
               partition by country
               order by month
           ) as previous_month,
           lag(total_amount) over (
               partition by country
               order by month
           ) as previous_amount
    from monthly_summary
)
select month,
       country,
       total_amount,
       case
           when period_diff(
               replace(month, '-', ''),
               replace(previous_month, '-', '')
           ) = 1
           then total_amount - previous_amount
       end as monthly_change
from previous_month_data;
```

LAG() retrieves the previous available monthly record.

PERIOD_DIFF() verifies that the two records
represent consecutive calendar months.

This validation is important because a country
may have no transactions in some months.

Without the validation, the query could compare
January with March when February is missing.

This relates to the previous-day validation
covered in Rising Temperature.

### 28. How would you calculate the country with the
highest approved transaction amount in each month?

```sql
with monthly_summary as (
    select date_format(trans_date, '%Y-%m') as month,
           country,
           sum(if(state = 'approved', amount, 0))
               as approved_amount
    from Transactions
    group by month, country
),
ranked_summary as (
    select month,
           country,
           approved_amount,
           dense_rank() over (
               partition by month
               order by approved_amount desc
           ) as country_rank
    from monthly_summary
)
select month,
       country,
       approved_amount
from ranked_summary
where country_rank = 1;
```

DENSE_RANK() ranks countries independently
within each month.

All countries tied for the highest approved
transaction amount are returned.

### 29. How would you include months having zero
transactions?

A separate calendar table containing all required
months would be necessary.

If every country must appear for every month,
we could:

1. Generate all month-country combinations
   using CROSS JOIN.
2. Calculate transaction statistics separately.
3. LEFT JOIN the statistics with the reporting grid.
4. Use COALESCE() to replace missing metrics with zero.

This uses the complete reporting grid technique
covered in Students and Examinations.

### 30. Is calculating all four metrics in one query
better than using four separate queries?

A single conditional aggregation query is generally
simpler and allows the database to calculate
multiple aggregate states from the same input.

Four separate queries could introduce repeated scans,
extra network requests and result-combination work.

However, actual performance must be verified
using execution plans and workload measurements.

### 31. How would you optimize monthly reports for
millions of transactions?

Possible approaches include:

- Appropriate date-range indexes.
- Generated year-month columns.
- Pre-aggregated monthly summary tables.
- Incremental aggregation.
- Partitioning large historical datasets where suitable.
- Caching frequently requested reports.
- Inspecting execution plans.

The best strategy depends on query frequency,
write volume, data distribution, reporting latency
and consistency requirements.

### 32. What if a declined transaction later becomes approved?

The original query calculates statistics using the
transaction's current state.

If state changes from declined to approved:

- trans_count remains unchanged.
- trans_total_amount remains unchanged.
- approved_count increases by one.
- approved_total_amount increases by the
  transaction's amount.

For a pre-aggregated reporting system, the summary
must be updated consistently to reflect this change.

If historical status transitions must be analyzed,
a separate transaction event history may be needed.

## Relationship With Previous Problems

### 1934. Confirmation Rate

Used:

```sql
avg(if(action = 'confirmed', 1, 0))
```

The expression calculates a proportion
using binary indicators.

The current problem uses:

```sql
sum(if(state = 'approved', 1, 0))
```

This calculates the count of successful events
rather than their proportion.

### 1211. Queries Quality and Percentage

Used:

```sql
avg(if(rating < 3, 1, 0) * 100)
```

Both problems demonstrate conditional aggregation.

Queries Quality and Percentage calculates
the percentage of qualifying records.

Monthly Transactions calculates conditional
counts and conditional monetary sums.

### 1251. Average Selling Price

Used:

```sql
sum(price * units) / sum(units)
```

This demonstrated that aggregate functions
can operate on calculated expressions.

The current problem similarly aggregates
expressions produced by IF().

### 1075. Project Employees I

Used:

```sql
group by project_id
```

The current problem extends grouping to
multiple dimensions:

```sql
group by month, country
```

This creates more detailed analytical groups.

### 197. Rising Temperature

Introduced date manipulation using DATEDIFF().

Monthly Transactions introduces date formatting
using DATE_FORMAT().

Both problems demonstrate why understanding
calendar dates is important in SQL.

### 1280. Students and Examinations

Used CROSS JOIN and LEFT JOIN to generate
a complete reporting grid.

The same technique can be used to extend monthly
transaction reports to include countries and months
having no transactions.

## Key Takeaways

- DATE_FORMAT() formats dates into strings.
- %Y represents a four-digit year.
- %m represents a zero-padded numeric month.
- Monthly reporting must distinguish different years.
- GROUP BY can operate on multiple columns.
- Every distinct grouping combination produces
  a separate aggregate group.
- COUNT(*) counts all rows.
- COUNT(column) ignores NULL values.
- COUNT(id) and COUNT(*) are equivalent when
  id is a non-NULL primary key.
- SUM() calculates the total of non-NULL values.
- SUM() returns NULL when all input values are NULL.
- Conditional aggregation calculates selected metrics
  without removing other records.
- SUM(IF(condition, 1, 0)) counts matching records.
- SUM(IF(condition, amount, 0)) sums matching amounts.
- AVG(IF(condition, 1, 0)) calculates a proportion.
- COUNT(IF(condition, 1, 0)) counts both zeros and ones.
- Conditional COUNT() requires NULL for non-matching rows.
- CASE WHEN provides portable conditional expressions.
- ELSE 0 prevents missing conditional sums from
  becoming NULL when no records qualify.
- WHERE filters individual rows before aggregation.
- HAVING filters aggregated groups.
- GROUP BY does not guarantee sorted output.
- MySQL supports SELECT aliases in GROUP BY.
- DISTINCT can incorrectly remove repeated
  transaction amounts.
- Date formatting and date-range filtering serve
  different purposes.
- Functions applied to indexed columns may affect
  index utilization.
- Multiple aggregate metrics can be calculated
  within the same grouping operation.
- Generated columns and summary tables can support
  frequent analytical workloads.
- Window functions enable cumulative reporting
  and month-over-month comparisons.
- Missing calendar periods must be handled carefully.
- SQL performance depends on the physical execution plan.
