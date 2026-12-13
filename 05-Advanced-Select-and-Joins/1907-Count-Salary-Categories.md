# 1907. Count Salary Categories

## Problem Link

[LeetCode - Count Salary Categories](https://leetcode.com/problems/count-salary-categories/)

**Difficulty:** Medium

**SQL Concepts:** Conditional Aggregation, SUM(), COUNT(), IF(), CASE WHEN, BETWEEN, UNION, UNION ALL, GROUP BY, LEFT JOIN, CROSS JOIN, COALESCE(), IFNULL(), NULL Handling, CTEs, Derived Tables, Boolean Expressions, Data Categorization, Zero-Count Handling, Data Reporting

## Problem Understanding

We are given the following table:

### Accounts

| Column     | Data Type |
|------------|-----------|
| account_id | int       |
| income     | int       |

- account_id is the primary key.
- Each record represents a bank account and its monthly income.

We need to classify accounts into three salary categories.

| Category       | Condition                     |
|----------------|-------------------------------|
| Low Salary     | income < 20000                |
| Average Salary | 20000 <= income <= 50000      |
| High Salary    | income > 50000                |

The required output contains:

- category
- accounts_count

All three categories must appear in the result.

If no accounts belong to a category, its count
must be zero.

The result can be returned in any order.

## Intuition

At first glance, this problem appears to be
a simple GROUP BY problem.

We could classify accounts using CASE WHEN
and then count the accounts in each category.

However, there is an important complication.

Suppose the Accounts table contains:

| account_id | income |
|------------|--------|
| 1          | 10000  |
| 2          | 75000  |
| 3          | 90000  |

There are no accounts belonging to the
Average Salary category.

A normal GROUP BY would produce:

| category    | accounts_count |
|-------------|----------------|
| Low Salary  | 1              |
| High Salary | 2              |

The Average Salary category would be missing.

But the problem requires:

| category       | accounts_count |
|----------------|----------------|
| Low Salary     | 1              |
| Average Salary | 0              |
| High Salary    | 2              |

Therefore, we must explicitly generate
all three categories.

Our approach uses three independent
aggregate queries.

For every category, evaluate whether
each account satisfies its condition.

Return:

1 if the condition is TRUE.

0 otherwise.

Adding these indicators gives the total
number of accounts belonging to that category.

For example:

```sql
sum(if(income < 20000, 1, 0))
```

counts all low-salary accounts.

Repeat this process for the other
two categories.

Finally, combine the three result rows
using UNION.

Because each SELECT statement performs
aggregation without GROUP BY, it returns
one aggregate row, even if no accounts
satisfy its category condition.

This guarantees that all three category
labels appear in the result.

## Observations

- Every account is classified independently.
- Three predefined categories must be returned.
- Categories with zero accounts must not disappear.
- The salary categories are mutually exclusive
  for non-NULL numerical incomes.
- The salary categories collectively cover all
  non-NULL numerical incomes.
- Exactly 20000 belongs to Average Salary.
- Exactly 50000 belongs to Average Salary.
- BETWEEN includes both endpoints.
- Low Salary requires a strict < comparison.
- High Salary requires a strict > comparison.
- IF() converts a condition into a numerical indicator.
- SUM() adds the numerical indicators.
- Conditional aggregation can count records satisfying
  specific conditions.
- Each aggregate SELECT returns one result row.
- No GROUP BY is required in the original solution.
- UNION combines the three aggregate results.
- UNION ALL is sufficient because category labels
  are different.
- Equal account counts do not make two category
  records duplicates.
- COUNT(CASE WHEN ...) is another way to perform
  conditional counting.
- SUM() returns NULL when the input is empty.
- COUNT() returns zero when no values qualify.
- COALESCE() can replace an empty aggregate result
  with zero.
- No ORDER BY is required.
- account_id is unique, so counting distinct account
  IDs is unnecessary.

## Approach

1. Access the Accounts table.
2. Evaluate income < 20000 for every account.
3. Convert the condition into 1 or 0 using IF().
4. Calculate the Low Salary count using SUM().
5. Repeat for incomes between 20000 and 50000.
6. Repeat for incomes greater than 50000.
7. Assign the required category labels.
8. Combine all three results using UNION.
9. Return category and accounts_count.

## Dry Run

### Example Input: Accounts

| account_id | income |
|------------|--------|
| 101        | 10000  |
| 102        | 19999  |
| 103        | 20000  |
| 104        | 35000  |
| 105        | 50000  |
| 106        | 50001  |
| 107        | 80000  |
| 108        | 120000 |

This custom example includes boundary values
to verify that every condition is correct.

### Step 1: Evaluate Low Salary

```sql
if(income < 20000, 1, 0)
```

| account_id | income | Indicator |
|------------|--------|-----------|
| 101        | 10000  | 1         |
| 102        | 19999  | 1         |
| 103        | 20000  | 0         |
| 104        | 35000  | 0         |
| 105        | 50000  | 0         |
| 106        | 50001  | 0         |
| 107        | 80000  | 0         |
| 108        | 120000 | 0         |

SUM = 1 + 1 + 0 + 0 + 0 + 0 + 0 + 0

SUM = 2

First result:

| category   | accounts_count |
|------------|----------------|
| Low Salary | 2              |

### Step 2: Evaluate Average Salary

```sql
if(income between 20000 and 50000, 1, 0)
```

| account_id | income | Indicator |
|------------|--------|-----------|
| 101        | 10000  | 0         |
| 102        | 19999  | 0         |
| 103        | 20000  | 1         |
| 104        | 35000  | 1         |
| 105        | 50000  | 1         |
| 106        | 50001  | 0         |
| 107        | 80000  | 0         |
| 108        | 120000 | 0         |

SUM = 0 + 0 + 1 + 1 + 1 + 0 + 0 + 0

SUM = 3

Second result:

| category       | accounts_count |
|----------------|----------------|
| Average Salary | 3              |

### Step 3: Evaluate High Salary

```sql
if(income > 50000, 1, 0)
```

| account_id | income | Indicator |
|------------|--------|-----------|
| 101        | 10000  | 0         |
| 102        | 19999  | 0         |
| 103        | 20000  | 0         |
| 104        | 35000  | 0         |
| 105        | 50000  | 0         |
| 106        | 50001  | 1         |
| 107        | 80000  | 1         |
| 108        | 120000 | 1         |

SUM = 0 + 0 + 0 + 0 + 0 + 1 + 1 + 1

SUM = 3

Third result:

| category    | accounts_count |
|-------------|----------------|
| High Salary | 3              |

### Step 4: Combine the Results

UNION combines the three independently
generated rows.

### Final Output

| category       | accounts_count |
|----------------|----------------|
| Low Salary     | 2              |
| Average Salary | 3              |
| High Salary    | 3              |

Total Accounts = 2 + 3 + 3 = 8

Notice that Average Salary and High Salary
both have accounts_count = 3.

UNION preserves both rows because their
category labels are different.

## Dry Run 2: Missing Salary Category

### Input

| account_id | income |
|------------|--------|
| 1          | 15000  |
| 2          | 70000  |
| 3          | 85000  |

### Conditional Indicators

| income | Low | Average | High |
|--------|-----|---------|------|
| 15000  | 1   | 0       | 0    |
| 70000  | 0   | 0       | 1    |
| 85000  | 0   | 0       | 1    |
| Total  | 1   | 0       | 2    |

### Final Output

| category       | accounts_count |
|----------------|----------------|
| Low Salary     | 1              |
| Average Salary | 0              |
| High Salary    | 2              |

The Average Salary category still appears
because its aggregate query returns one row.

This is the main advantage of explicitly
generating the categories.

## Original SQL Solution

```sql
# Write your MySQL query statement below

-- Count accounts belonging to Low Salary
select "Low Salary" as category ,
sum(if(income < 20000,1,0)) as accounts_count
from accounts

union

-- Count accounts belonging to Average Salary
select "Average Salary" as category ,
sum(if(income between 20000 and 50000,1,0)) as accounts_count
from accounts

union

-- Count accounts belonging to High Salary
select "High Salary" as category ,
sum(if(income > 50000,1,0)) as accounts_count
from accounts
```

The original SQL logic has been preserved.

It correctly handles the category conditions
and zero-count categories for nonempty input.

For an entirely empty Accounts table,
SUM() would return NULL instead of zero.

The official table name is Accounts.

Using exact table-name capitalization is
preferable on case-sensitive MySQL installations.

Single quotes are preferable for SQL string
literals because double quotes can denote
identifiers when ANSI_QUOTES is enabled.

## Improved Version Preserving SUM(IF())

```sql
select 'Low Salary' as category,
       coalesce(sum(if(income < 20000, 1, 0)), 0)
           as accounts_count
from Accounts

union all

select 'Average Salary' as category,
       coalesce(
           sum(if(income between 20000 and 50000, 1, 0)),
           0
       ) as accounts_count
from Accounts

union all

select 'High Salary' as category,
       coalesce(sum(if(income > 50000, 1, 0)), 0)
           as accounts_count
from Accounts;
```

### Improvements

- UNION ALL avoids unnecessary duplicate elimination.
- COALESCE() handles an entirely empty input.
- Single quotes improve SQL compatibility.

## Recommended SQL Solution

```sql
select 'Low Salary' as category,
       count(case when income < 20000 then 1 end)
           as accounts_count
from Accounts

union all

select 'Average Salary' as category,
       count(
           case
               when income between 20000 and 50000
               then 1
           end
       ) as accounts_count
from Accounts

union all

select 'High Salary' as category,
       count(case when income > 50000 then 1 end)
           as accounts_count
from Accounts;
```

COUNT() ignores NULL values and returns
zero when no records qualify.

Therefore, this solution does not require
an additional COALESCE() operation.

## Important Concept 1: Conditional Aggregation

Conditional aggregation combines an aggregate
function with a conditional expression.

Instead of aggregating every record equally,
we aggregate records according to a condition.

### Ordinary Aggregation

```sql
select count(*)
from Accounts;
```

Counts all accounts.

### Conditional Aggregation

```sql
select sum(if(income < 20000, 1, 0))
from Accounts;
```

Counts only accounts satisfying a condition.

Conditional aggregation is frequently used
in analytical queries and reporting systems.

### Common Applications

- Count approved and declined transactions.
- Count active and inactive users.
- Count successful and failed payments.
- Count completed and pending orders.
- Calculate product-category statistics.
- Calculate business conversion rates.
- Generate dashboard metrics.

## Important Concept 2: Indicator Functions

The original solution converts Boolean
conditions into numerical values.

Define the indicator function for Low Salary:

I(x) = 1 if x < 20000

I(x) = 0 otherwise

The total number of low-salary accounts is:

I(income_1) + I(income_2) + ... + I(income_N)

SQL implements this using:

```sql
sum(if(income < 20000, 1, 0))
```

This mathematical pattern is called
indicator-based counting.

The same pattern appears in statistics,
probability, competitive programming and
business analytics.

## Important Concept 3: IF()

MySQL provides the conditional IF() function.

### Syntax

```sql
if(condition, true_result, false_result)
```

Example:

```sql
select if(15000 < 20000, 1, 0);
-- Output: 1

select if(35000 < 20000, 1, 0);
-- Output: 0
```

The original solution uses IF() to
generate numerical indicators.

IF() is convenient in MySQL but is
not a standard SQL conditional function.

CASE WHEN is generally more portable.

## Important Concept 4: CASE WHEN

The equivalent standard SQL expression is:

```sql
case
    when income < 20000 then 1
    else 0
end
```

We can place this expression inside SUM():

```sql
sum(
    case
        when income < 20000 then 1
        else 0
    end
)
```

This is logically equivalent to:

```sql
sum(if(income < 20000, 1, 0))
```

for this problem.

Both expressions calculate a numerical
indicator for each input record.

## Important Concept 5: SUM() vs COUNT()

Consider the following indicators:

1, 0, 1, 0

### SUM()

```sql
sum(indicator)
```

Result: 2

SUM() adds the numerical values.

### COUNT()

```sql
count(indicator)
```

Result: 4

COUNT(column) counts every non-NULL value.

Zero is a valid non-NULL numerical value.

Therefore, COUNT() counts both 1 and 0.

### Correct Conditional COUNT

```sql
count(
    case
        when income < 20000 then 1
    end
)
```

This expression produces:

1, NULL, 1, NULL

COUNT() ignores the NULL values.

Result: 2

## Important Concept 6: The COUNT(IF()) Trap

The following expression is incorrect:

```sql
count(if(income < 20000, 1, 0))
```

Both 1 and 0 are non-NULL.

Consequently, COUNT() counts every record.

The correct expression is:

```sql
count(if(income < 20000, 1, null))
```

Alternatively:

```sql
sum(if(income < 20000, 1, 0))
```

### Comparison

| Expression | Indicators | Result |
|------------|------------|--------|
| SUM(IF(condition,1,0)) | 1,0,1,0 | 2 |
| COUNT(IF(condition,1,0)) | 1,0,1,0 | 4 |
| COUNT(IF(condition,1,NULL)) | 1,NULL,1,NULL | 2 |
| COUNT(CASE WHEN condition THEN 1 END) | 1,NULL,1,NULL | 2 |

This is a particularly common SQL interview trap.

## Important Concept 7: BETWEEN

BETWEEN checks whether a value belongs
to an inclusive interval.

```sql
income between 20000 and 50000
```

is equivalent to:

```sql
income >= 20000
and income <= 50000
```

Both boundaries are included.

### Boundary Testing

| Income | Low | Average | High |
|--------|-----|---------|------|
| 19999  | Yes | No      | No   |
| 20000  | No  | Yes     | No   |
| 20001  | No  | Yes     | No   |
| 49999  | No  | Yes     | No   |
| 50000  | No  | Yes     | No   |
| 50001  | No  | No      | Yes  |

The original solution handles every
boundary correctly.

## Important Concept 8: Mutually Exclusive Categories

Two conditions are mutually exclusive
when they cannot both be TRUE.

The three salary conditions are:

L: income < 20000

A: income >= 20000 AND income <= 50000

H: income > 50000

A non-NULL numerical income can satisfy
only one of these conditions.

Therefore, no account is counted in
multiple categories.

The conditions also collectively cover
all possible non-NULL numerical incomes.

Consequently:

Low Count + Average Count + High Count
= Total Accounts With Non-NULL Income

This is a useful validation invariant.

If the production schema permits NULL income,
those records do not belong to any of
the three numerical categories.

## Important Concept 9: UNION vs UNION ALL

UNION combines result sets and removes
duplicate complete rows.

UNION ALL combines result sets without
performing duplicate elimination.

For this problem:

| category       | accounts_count |
|----------------|----------------|
| Low Salary     | 3              |
| Average Salary | 3              |
| High Salary    | 3              |

The three rows are different because
their category values differ.

Therefore, duplicate elimination
is unnecessary.

UNION ALL is sufficient.

### Relationship With Previous Problems

Primary Department for Each Employee:

UNION ALL works because the employee
populations are disjoint and each branch
returns unique results.

Product Price at a Given Date:

UNION ALL requires additional care because
the default-price branch can contain
duplicate product records.

Count Salary Categories:

Each aggregate branch returns exactly
one row with a distinct category label.

Therefore, UNION ALL is directly safe.

## Important Concept 10: Aggregation Without GROUP BY

Consider:

```sql
select count(*)
from Accounts;
```

Without GROUP BY, the aggregate function
operates on the entire input as one group.

It returns exactly one result row,
including when the input is empty.

This makes it possible to generate
a predefined category record:

```sql
select 'Low Salary' as category,
       count(*) as accounts_count
from Accounts
where income < 20000;
```

If no records satisfy the WHERE condition,
COUNT(*) returns zero.

The category label still appears.

## Important Concept 11: Zero vs NULL vs Missing Row

These three results have different meanings.

### Zero

The category exists, but no accounts qualify.

| category       | accounts_count |
|----------------|----------------|
| Average Salary | 0              |

### NULL

The result is unknown or no aggregate
value was available.

| category       | accounts_count |
|----------------|----------------|
| Average Salary | NULL           |

### Missing Row

The category is absent from the result.

The problem requires the first behavior.

Neither NULL nor a missing category
satisfies the zero-count requirement.

## Important Concept 12: Why GROUP BY Alone Fails

Consider:

```sql
select
    case
        when income < 20000 then 'Low Salary'
        when income <= 50000 then 'Average Salary'
        else 'High Salary'
    end as category,
    count(*) as accounts_count
from Accounts
group by category;
```

This correctly classifies non-NULL incomes.

However, GROUP BY creates groups only
for category values represented in the input.

If no average-salary accounts exist,
there is no Average Salary group.

The result would omit that category.

Even the following expression cannot fix it:

```sql
coalesce(count(*), 0)
```

COALESCE() can replace an existing NULL
value, but it cannot generate a missing row.

We must either:

- Explicitly generate each category.
- LEFT JOIN a complete category list
  with the calculated counts.
- Calculate all category counts and
  convert them into separate rows.

## Important Concept 13: COALESCE() and Empty Input

Consider:

```sql
select sum(if(income < 20000, 1, 0))
from Accounts;
```

If Accounts contains records but none
satisfy the condition, SUM() returns zero.

If Accounts contains no records,
SUM() returns NULL.

To make the result robust:

```sql
select coalesce(
           sum(if(income < 20000, 1, 0)),
           0
       )
from Accounts;
```

COALESCE() returns the first non-NULL
argument.

MySQL also provides:

```sql
ifnull(sum(if(income < 20000, 1, 0)), 0)
```

COUNT() does not require this fallback
because it already returns zero for
empty input.

## Alternative Approach 1: COUNT(*) With WHERE

```sql
select 'Low Salary' as category,
       count(*) as accounts_count
from Accounts
where income < 20000

union all

select 'Average Salary' as category,
       count(*) as accounts_count
from Accounts
where income between 20000 and 50000

union all

select 'High Salary' as category,
       count(*) as accounts_count
from Accounts
where income > 50000;
```

### Intuition

Instead of converting every condition
into a numerical indicator, directly
filter the qualifying accounts.

COUNT(*) then counts the remaining records.

### Advantages

- Simple and readable.
- No IF() or CASE WHEN is necessary.
- Empty categories return zero.
- Empty input returns three zero-count rows.
- Range predicates may benefit from an income index.

This is one of the simplest formulations
of the problem.

## Alternative Approach 2: SUM(CASE WHEN)

```sql
select 'Low Salary' as category,
       coalesce(
           sum(case when income < 20000 then 1 else 0 end),
           0
       ) as accounts_count
from Accounts

union all

select 'Average Salary',
       coalesce(
           sum(
               case
                   when income between 20000 and 50000
                   then 1
                   else 0
               end
           ),
           0
       )
from Accounts

union all

select 'High Salary',
       coalesce(
           sum(case when income > 50000 then 1 else 0 end),
           0
       )
from Accounts;
```

This replaces MySQL-specific IF()
with standard SQL CASE expressions.

The underlying conditional-aggregation
strategy remains unchanged.

## Alternative Approach 3: Boolean Aggregation

MySQL can treat Boolean comparison
results as numerical values:

TRUE = 1

FALSE = 0

Therefore, the solution can be shortened:

```sql
select 'Low Salary' as category,
       coalesce(sum(income < 20000), 0)
           as accounts_count
from Accounts

union all

select 'Average Salary',
       coalesce(sum(income between 20000 and 50000), 0)
from Accounts

union all

select 'High Salary',
       coalesce(sum(income > 50000), 0)
from Accounts;
```

This is concise but depends on
MySQL's numerical treatment of Boolean
expressions.

CASE WHEN is preferable when database
portability is important.

## Alternative Approach 4: Single Aggregation
Followed by Row Conversion

```sql
with salary_counts as (
    select
        count(
            case when income < 20000 then 1 end
        ) as low_count,

        count(
            case
                when income between 20000 and 50000
                then 1
            end
        ) as average_count,

        count(
            case when income > 50000 then 1 end
        ) as high_count
    from Accounts
)
select 'Low Salary' as category,
       low_count as accounts_count
from salary_counts

union all

select 'Average Salary',
       average_count
from salary_counts

union all

select 'High Salary',
       high_count
from salary_counts;
```

### Step 1: Calculate All Counts Together

The CTE generates:

| low_count | average_count | high_count |
|-----------|---------------|------------|
| 2         | 3             | 3          |

### Step 2: Convert Columns Into Rows

| category       | accounts_count |
|----------------|----------------|
| Low Salary     | 2              |
| Average Salary | 3              |
| High Salary    | 3              |

This transformation is commonly called
unpivoting.

The query calculates all three metrics
within one logical aggregation of Accounts.

The resulting summary is then converted
into the required three-row structure.

Actual scan and materialization behavior
depends on the database optimizer.

## Alternative Approach 5: Category CTE
With LEFT JOIN

```sql
with categories as (
    select 'Low Salary' as category

    union all

    select 'Average Salary'

    union all

    select 'High Salary'
),
classified_accounts as (
    select account_id,
           case
               when income < 20000 then 'Low Salary'
               when income between 20000 and 50000
                   then 'Average Salary'
               when income > 50000 then 'High Salary'
           end as category
    from Accounts
)
select c.category,
       count(a.account_id) as accounts_count
from categories c
left join classified_accounts a
on c.category = a.category
group by c.category;
```

### How It Works

First, explicitly generate every category.

| category       |
|----------------|
| Low Salary     |
| Average Salary |
| High Salary    |

Next, classify each account.

LEFT JOIN preserves every category,
including those without matching accounts.

COUNT(a.account_id) counts only actual
matching accounts.

### Missing Category Example

| category       | account_id |
|----------------|------------|
| Low Salary     | 1          |
| Average Salary | NULL       |
| High Salary    | 2          |
| High Salary    | 3          |

After aggregation:

| category       | accounts_count |
|----------------|----------------|
| Low Salary     | 1              |
| Average Salary | 0              |
| High Salary    | 2              |

This is a general reporting pattern
for displaying categories with no
associated records.

## Important Concept 14: COUNT(*) After LEFT JOIN

In the previous approach, suppose
Average Salary has no matching accounts.

LEFT JOIN still creates a preserved row:

| category       | account_id |
|----------------|------------|
| Average Salary | NULL       |

Using:

```sql
count(*)
```

returns 1 because one joined row exists.

Using:

```sql
count(a.account_id)
```

returns 0 because the matched account ID
is NULL.

Therefore, when counting matching records
after LEFT JOIN, count a non-NULL key
from the right-hand relation.

This is the same principle used in
LeetCode 1280 - Students and Examinations.

## Alternative Approach 6: Aggregate Before LEFT JOIN

```sql
with categories as (
    select 'Low Salary' as category
    union all
    select 'Average Salary'
    union all
    select 'High Salary'
),
salary_summary as (
    select
        case
            when income < 20000 then 'Low Salary'
            when income between 20000 and 50000
                then 'Average Salary'
            when income > 50000 then 'High Salary'
        end as category,
        count(*) as accounts_count
    from Accounts
    group by category
)
select c.category,
       coalesce(s.accounts_count, 0) as accounts_count
from categories c
left join salary_summary s
on c.category = s.category;
```

This first reduces the Accounts table
to category-level statistics.

It then attaches those statistics to
the complete category list.

Missing category counts are represented
as NULL after LEFT JOIN.

COALESCE() replaces them with zero.

This approach is useful when the summary
is much smaller than the original dataset.

## Alternative Approach 7: Configurable Category Ranges

```sql
with salary_categories as (
    select 'Low Salary' as category,
           null as minimum_income,
           20000 as maximum_income

    union all

    select 'Average Salary', 20000, 50001

    union all

    select 'High Salary', 50001, null
)
select c.category,
       count(a.account_id) as accounts_count
from salary_categories c
left join Accounts a
on (
    c.minimum_income is null
    or a.income >= c.minimum_income
)
and (
    c.maximum_income is null
    or a.income < c.maximum_income
)
group by c.category;
```

### Intuition

Represent each category as a range.

Since income is an integer, the intervals
can be expressed as:

- Low: (-infinity, 20000)
- Average: [20000, 50001)
- High: [50001, infinity)

The lower boundary is inclusive.

The upper boundary is exclusive.

### Advantages

- Categories are represented as data.
- Additional categories can be introduced.
- All categories are preserved using LEFT JOIN.
- The application can maintain configurable ranges.

The integer boundary of 50001 is specific
to integer-valued income.

For fractional monetary amounts, use
explicit boundary rules or appropriately
defined thresholds.

## Alternative Approach 8: CROSS JOIN and CASE

```sql
with categories as (
    select 'Low Salary' as category
    union all
    select 'Average Salary'
    union all
    select 'High Salary'
),
totals as (
    select
        count(case when income < 20000 then 1 end)
            as low_count,
        count(
            case when income between 20000 and 50000
                 then 1
            end
        ) as average_count,
        count(case when income > 50000 then 1 end)
            as high_count
    from Accounts
)
select c.category,
       case c.category
           when 'Low Salary' then t.low_count
           when 'Average Salary' then t.average_count
           when 'High Salary' then t.high_count
       end as accounts_count
from categories c
cross join totals t;
```

The totals CTE contains exactly one row.

The category CTE contains three rows.

CROSS JOIN produces:

3 x 1 = 3 rows.

The CASE expression selects the correct
count for each category.

This is another technique for converting
wide aggregate results into a row-oriented
report.

## Comparison of Approaches

| Approach | Handles Empty Input | Main Advantage |
|----------|---------------------|----------------|
| Original SUM(IF()) | No | Direct conditional aggregation |
| SUM(IF()) + COALESCE | Yes | Preserves original approach |
| COUNT(CASE WHEN) | Yes | NULL-aware counting |
| COUNT(*) + WHERE | Yes | Simple and readable |
| SUM(CASE WHEN) + COALESCE | Yes | Portable conditional aggregation |
| Boolean SUM + COALESCE | Yes | Concise MySQL syntax |
| Single aggregate + UNION ALL | Yes | Shared aggregation |
| Categories + LEFT JOIN | Yes | General zero-count reporting |
| Pre-aggregation + LEFT JOIN | Yes | Small intermediate summary |
| Configurable ranges | Yes | Flexible category definitions |
| CROSS JOIN + CASE | Yes | Explicit row conversion |

The COUNT(*) with WHERE solution is
particularly simple.

The original solution is valuable because
it demonstrates conditional aggregation.

For broader reporting systems, maintaining
a complete category list and using LEFT JOIN
is a more general pattern.

Actual performance depends on the
execution plan and workload.

## Common Incorrect Approaches

### 1. GROUP BY Without Preserving Categories

```sql
select
    case
        when income < 20000 then 'Low Salary'
        when income <= 50000 then 'Average Salary'
        else 'High Salary'
    end as category,
    count(*) as accounts_count
from Accounts
group by category;
```

Missing categories are omitted.

### 2. Incorrect Boundary Conditions

```sql
income <= 20000
```

This incorrectly classifies exactly 20000
as Low Salary.

Similarly:

```sql
income >= 50000
```

incorrectly classifies exactly 50000
as High Salary.

### 3. COUNT(IF(condition, 1, 0))

```sql
count(if(income < 20000, 1, 0))
```

Counts every input record because both
possible results are non-NULL.

### 4. COUNT(CASE WHEN ... ELSE 0 END)

```sql
count(
    case
        when income < 20000 then 1
        else 0
    end
)
```

This has the same problem.

Use NULL for non-matching records.

### 5. SUM(income) Instead of Counting

```sql
sum(if(income < 20000, income, 0))
```

This calculates total income belonging
to the category, not the number of accounts.

### 6. AVG(income)

This calculates the arithmetic mean
of incomes.

The category named Average Salary is
a predefined income interval, not a
category determined by AVG().

### 7. COUNT(DISTINCT income)

Different accounts can have identical incomes.

Counting distinct incomes would undercount
the number of accounts.

### 8. COALESCE() Without a Category List

COALESCE() cannot generate missing rows.

A category absent from a GROUP BY result
must be restored using another technique.

### 9. COUNT(*) After LEFT JOIN

Unmatched category rows are still counted.

Use COUNT(a.account_id) to count only
matching accounts.

### 10. Omitting a Category Branch

All three category labels are mandatory.

Returning only categories with positive
counts does not satisfy the requirement.

### 11. Overlapping Salary Ranges

If Low Salary includes income <= 20000
and Average Salary also includes 20000,
the same account can be counted twice.

Category boundaries must be mutually exclusive.

### 12. Gaps Between Salary Ranges

If Average Salary uses:

```sql
income > 20000 and income < 50000
```

the boundary values may not belong to
any category.

Every non-NULL numerical income must
be covered by exactly one category.

## Logical Query Execution Order

For each branch of the original solution:

1. FROM:
   Access Accounts.

2. Conditional evaluation:
   Evaluate the salary condition for
   every relevant record.

3. Aggregate evaluation:
   SUM() adds the generated indicators.

4. SELECT:
   Return the category label and count.

5. UNION:
   Combine the three aggregate results
   and remove duplicate complete rows.

With UNION ALL, the final duplicate
elimination is unnecessary.

These are conceptual operations.

The database optimizer determines the
actual physical execution strategy.

## Mathematical Proof of Correctness

Let N represent the number of accounts.

Let income_i represent the income
of account i.

Define three indicator functions.

L(i) = 1 if income_i < 20000, otherwise 0.

A(i) = 1 if 20000 <= income_i <= 50000,
       otherwise 0.

H(i) = 1 if income_i > 50000, otherwise 0.

### Low Salary Count

The first query calculates:

L(1) + L(2) + ... + L(N)

Every low-salary account contributes one.

Every other account contributes zero.

Therefore, the sum equals the number
of low-salary accounts.

### Average Salary Count

The second query calculates:

A(1) + A(2) + ... + A(N)

The inclusive BETWEEN condition ensures
that both boundary values are included.

Therefore, the sum equals the number
of average-salary accounts.

### High Salary Count

The third query calculates:

H(1) + H(2) + ... + H(N)

Every high-salary account contributes one.

Therefore, the sum equals the number
of high-salary accounts.

### Category Completeness

For every non-NULL numerical income:

L(i) + A(i) + H(i) = 1

Each account contributes to exactly
one category.

### Output Completeness

Each SELECT statement produces one
aggregate row with its category label.

The three category labels are distinct.

UNION therefore preserves all three rows.

For nonempty input, the original solution
returns the correct count for every category.

The COUNT-based or COALESCE-based versions
also correctly handle entirely empty input.

Hence, the improved solutions satisfy
the complete reporting requirement.

## Complexity Analysis

Let N represent the number of accounts.

Let K represent the number of categories.

For the original problem:

K = 3

### Original Approach

The query contains three independent
aggregate branches.

Under a straightforward full-scan
execution strategy:

Low Salary branch: O(N)

Average Salary branch: O(N)

High Salary branch: O(N)

Total processing:

O(3N)

Since 3 is a constant:

Time Complexity: O(N)

### Generalized Category Count

For K independently evaluated
category branches:

Time Complexity: O(KN)

If K is fixed, the complexity remains
linear in N.

### UNION Processing

Only three aggregate rows are combined.

Duplicate elimination therefore has
constant-sized input.

For this problem, UNION vs UNION ALL
does not change the overall asymptotic
time complexity.

UNION ALL simply avoids unnecessary
duplicate elimination.

### Auxiliary Space Complexity

Each aggregate branch needs only
a running counter conceptually.

For three fixed categories:

Algorithmic Auxiliary Space: O(1)

Database execution buffers and
materialization are implementation-dependent.

### Single Aggregation Approach

All three category counts can be
calculated within one logical scan.

For each account:

1. Evaluate its salary conditions.
2. Update the relevant counters.

Time Complexity: O(N)

Auxiliary Space Complexity: O(1)

This may reduce repeated table-access
work, although the exact execution
strategy must be verified.

### Category Classification Approach

If categories are fixed and mutually
exclusive, a CASE expression can classify
each account into one category.

Expected processing cost under efficient
grouping: O(N)

Category-level storage: O(K)

### Important Clarification

The original and improved approaches
have the same O(N) asymptotic complexity
for three fixed categories.

Reducing the number of scans improves
potential constant-factor costs, not
the asymptotic complexity.

SQL execution depends on indexes,
aggregation strategies, data distribution
and optimizer decisions.

## Performance Considerations

### 1. Avoid Unnecessary UNION Deduplication

UNION ALL is sufficient because
category labels are distinct.

However, only three rows participate
in the final set operation, so the
performance difference may be small.

### 2. Consider Shared Aggregation

The original solution references
Accounts three times.

A shared aggregate CTE can calculate
all three counts together.

This may reduce repeated scanning
for large tables.

### 3. Index on income

A possible production index is:

```sql
create index idx_accounts_income
on Accounts(income);
```

This index may support queries such as:

```sql
select count(*)
from Accounts
where income < 20000;
```

It may also support the other
salary-range predicates.

Because all three categories collectively
cover the numerical income domain,
the total report still needs to account
for every qualifying account.

An index is not guaranteed to improve
performance for the complete report.

### 4. Sargability

Direct range predicates such as:

```sql
where income between 20000 and 50000
```

can be suitable for index-range access.

Applying unnecessary functions to income
may prevent efficient range access.

The COUNT(*) with WHERE formulation
makes each range predicate explicit.

### 5. Covering Index

A narrow income index may allow
category counts to be calculated
without retrieving unrelated account
columns under a suitable execution plan.

In InnoDB, secondary index entries
also contain the primary-key columns.

Additional indexes should be evaluated
against their write and storage costs.

### 6. Avoid Unnecessary DISTINCT

Each record represents one account.

account_id is unique.

Therefore, COUNT(DISTINCT account_id)
is unnecessary for the original table.

### 7. Inspect the Execution Plan

```sql
explain
select 'Low Salary' as category,
       count(*) as accounts_count
from Accounts
where income < 20000

union all

select 'Average Salary',
       count(*)
from Accounts
where income between 20000 and 50000

union all

select 'High Salary',
       count(*)
from Accounts
where income > 50000;
```

EXPLAIN can help inspect:

- Table scans.
- Index-range scans.
- Selected indexes.
- Estimated rows examined.
- Aggregate operations.
- UNION processing.

EXPLAIN ANALYZE, where supported,
provides actual execution statistics.

No additional indexes or schema
changes are required for LeetCode.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Income = 19999 | Low Salary |
| Income = 20000 | Average Salary |
| Income = 50000 | Average Salary |
| Income = 50001 | High Salary |
| Every account has low income | Low count is N, other counts are 0 |
| Every account has average income | Average count is N, other counts are 0 |
| Every account has high income | High count is N, other counts are 0 |
| One category has no accounts | Return category with count 0 |
| Two categories have no accounts | Return both with count 0 |
| All categories have equal counts | Return all three categories |
| Multiple accounts have same income | Count each account |
| Input records are unordered | Results remain correct |
| Empty Accounts table | Improved solution returns three zeros |
| NULL income, if permitted | No numerical category matches |
| Non-consecutive account IDs | Process normally |

For production systems, NULL income
may require an additional Unknown
category or explicit validation.

The original problem requires only
the specified three categories.

## Connection With DSA and Competitive Programming

The problem can be solved using
three independent counters.

### C++ Equivalent

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<pair<string, int>> countSalaryCategories(
    const vector<int>& incomes
) {
    int low = 0;
    int average = 0;
    int high = 0;

    for (int income : incomes) {

        // Low Salary
        if (income < 20000) {
            low++;
        }

        // Average Salary
        else if (income <= 50000) {
            average++;
        }

        // High Salary
        else {
            high++;
        }
    }

    return {
        {"Low Salary", low},
        {"Average Salary", average},
        {"High Salary", high}
    };
}
```

### Dry Run

Input:

10000, 19999, 20000, 35000,
50000, 50001, 80000, 120000

| Income | Low Counter | Average Counter | High Counter |
|--------|-------------|-----------------|--------------|
| 10000  | 1           | 0               | 0            |
| 19999  | 2           | 0               | 0            |
| 20000  | 2           | 1               | 0            |
| 35000  | 2           | 2               | 0            |
| 50000  | 2           | 3               | 0            |
| 50001  | 2           | 3               | 1            |
| 80000  | 2           | 3               | 2            |
| 120000 | 2           | 3               | 3            |

Final Result:

Low Salary = 2

Average Salary = 3

High Salary = 3

### Complexity

Time Complexity: O(N)

Auxiliary Space Complexity: O(1)

The counters are initialized to zero.

Consequently, every category exists
even when no input belongs to it.

## Advanced DSA Extension: Binary Search

Suppose the system frequently receives
different salary classification thresholds.

If all incomes are sorted, binary search
can calculate category sizes.

```cpp
vector<int> countCategories(
    vector<int> incomes
) {
    sort(incomes.begin(), incomes.end());

    auto lowEnd = lower_bound(
        incomes.begin(),
        incomes.end(),
        20000
    );

    auto averageEnd = upper_bound(
        incomes.begin(),
        incomes.end(),
        50000
    );

    int low = lowEnd - incomes.begin();

    int average = averageEnd - lowEnd;

    int high = incomes.end() - averageEnd;

    return {low, average, high};
}
```

lower_bound finds the first income
greater than or equal to 20000.

upper_bound finds the first income
strictly greater than 50000.

### Complexity

Preprocessing: O(N log N)

Classification query after sorting: O(log N)

For a single classification report,
the linear counting approach is preferable.

For repeated threshold queries over
the same sorted dataset, binary search
can be useful.

## SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| IF() | if-else |
| CASE WHEN | Conditional branching |
| SUM(IF()) | Add 1 or 0 |
| COUNT(CASE WHEN) | Conditional counter increment |
| BETWEEN | Inclusive range comparison |
| UNION ALL | Combine category records |
| COALESCE() | Default-value handling |
| Predefined categories | Initialized counters |
| GROUP BY | Grouping map |
| Category dimension | Predefined list of keys |

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

Conditional aggregation combined with
complete category reporting.

Every predefined category must appear
even when no accounts qualify.

### 2. Why did you use SUM(IF())?

IF() produces one for matching records
and zero otherwise.

SUM() adds those indicators to calculate
the number of matching accounts.

### 3. Why not use COUNT(IF(condition,1,0))?

COUNT() counts every non-NULL value.

Both one and zero are non-NULL,
so it would count every account.

### 4. How can COUNT() perform conditional counting?

```sql
count(case when condition then 1 end)
```

Non-matching records produce NULL.

COUNT() ignores them.

### 5. What is the difference between
COUNT(*) and COUNT(column)?

COUNT(*) counts every result row.

COUNT(column) counts only rows where
the specified expression is non-NULL.

### 6. Does COUNT() count zero?

Yes.

Zero is a valid non-NULL value.

### 7. What does SUM() return for empty input?

NULL.

COALESCE() can replace that value
with zero.

### 8. What does COUNT() return for empty input?

Zero when used as an ungrouped aggregate.

A grouped query with no groups returns
no result rows.

### 9. Why is BETWEEN appropriate here?

BETWEEN includes both endpoints.

The Average Salary category includes
incomes of exactly 20000 and 50000.

### 10. Why is GROUP BY alone insufficient?

GROUP BY generates groups for values
that actually occur.

A predefined category with no records
would be absent.

### 11. Can COALESCE() create a missing category row?

No.

COALESCE() replaces a NULL value
within an existing result row.

It does not create additional rows.

### 12. Why does the original query not
require GROUP BY?

Each SELECT calculates one category-level
aggregate over its entire input.

There is no need to create multiple
groups within that branch.

### 13. Why use UNION?

It combines the three independent
category results into one result set.

### 14. Can UNION ALL replace UNION directly?

Yes.

Every branch returns one row with a
different category label.

Duplicate elimination is unnecessary.

### 15. Will UNION remove two categories
having the same count?

No.

UNION compares complete result rows.

Different category labels make the
rows distinct.

### 16. Is UNION ALL always faster?

Not necessarily.

It avoids duplicate elimination, but
actual execution performance depends
on the optimizer.

Here, the difference may be small
because there are only three output rows.

### 17. Can the problem be solved without IF()?

Yes.

Use CASE WHEN or COUNT(*) with WHERE.

### 18. Can the problem be solved without UNION?

Yes.

Create a complete category list
and LEFT JOIN the classified or
pre-aggregated accounts.

### 19. How does LEFT JOIN preserve
zero-count categories?

Every category from the left relation
is retained.

Categories without matching accounts
receive NULL-padded right-side values.

### 20. Why use COUNT(account_id) rather
than COUNT(*) after LEFT JOIN?

COUNT(*) counts the preserved unmatched row.

COUNT(account_id) ignores its NULL key
and correctly returns zero.

### 21. What happens if income is NULL?

Numerical comparisons evaluate to UNKNOWN.

IF() treats a NULL condition as false.

The account contributes zero to the
original three conditional sums.

If NULL income represents meaningful
missing information, a production report
should handle it explicitly.

### 22. What is an indicator function?

A function returning one when a
condition is satisfied and zero otherwise.

Adding indicators counts qualifying records.

### 23. What are mutually exclusive categories?

Categories that cannot simultaneously
contain the same record.

The three income intervals in this
problem are mutually exclusive.

### 24. What are collectively exhaustive categories?

Categories that cover the complete
specified input domain.

The three salary categories cover
all non-NULL numerical incomes.

### 25. How can you validate the category counts?

For non-NULL income data:

low_count + average_count + high_count
= COUNT(*)

For nullable income data, compare
against COUNT(income) instead.

### 26. How can all three counts be calculated
in one result row?

```sql
select
    count(case when income < 20000 then 1 end)
        as low_count,
    count(
        case when income between 20000 and 50000
             then 1
        end
    ) as average_count,
    count(case when income > 50000 then 1 end)
        as high_count
from Accounts;
```

This performs all three aggregate
calculations in one logical query.

However, its output shape differs
from the original requirement.

### 27. What is unpivoting?

Unpivoting transforms values stored
in separate columns into separate rows.

For example:

low_count, average_count, high_count

becomes:

category, accounts_count

UNION ALL is a common way to implement
this transformation in MySQL.

### 28. How would you calculate the total
income of each salary category?

```sql
select 'Low Salary' as category,
       coalesce(sum(income), 0) as total_income
from Accounts
where income < 20000

union all

select 'Average Salary',
       coalesce(sum(income), 0)
from Accounts
where income between 20000 and 50000

union all

select 'High Salary',
       coalesce(sum(income), 0)
from Accounts
where income > 50000;
```

SUM(income) measures income volume,
rather than account count.

### 29. How would you calculate the average
income within each category?

```sql
select 'Low Salary' as category,
       round(avg(income), 2) as average_income
from Accounts
where income < 20000

union all

select 'Average Salary',
       round(avg(income), 2)
from Accounts
where income between 20000 and 50000

union all

select 'High Salary',
       round(avg(income), 2)
from Accounts
where income > 50000;
```

An empty category returns NULL because
the arithmetic mean of an empty group
is undefined.

Unlike a missing count, replacing an
undefined average with zero may be
misleading.

### 30. How would you calculate the percentage
of accounts in each category?

```sql
with totals as (
    select count(*) as total_accounts,
           count(
               case when income < 20000 then 1 end
           ) as low_count,
           count(
               case
                   when income between 20000 and 50000
                   then 1
               end
           ) as average_count,
           count(
               case when income > 50000 then 1 end
           ) as high_count
    from Accounts
)
select 'Low Salary' as category,
       round(
           low_count * 100.0 /
           nullif(total_accounts, 0),
           2
       ) as percentage
from totals

union all

select 'Average Salary',
       round(
           average_count * 100.0 /
           nullif(total_accounts, 0),
           2
       )
from totals

union all

select 'High Salary',
       round(
           high_count * 100.0 /
           nullif(total_accounts, 0),
           2
       )
from totals;
```

NULLIF() prevents division by zero.

For the dry-run example:

| Category       | Percentage |
|----------------|------------|
| Low Salary     | 25.00%     |
| Average Salary | 37.50%     |
| High Salary    | 37.50%     |

This assumes the denominator represents
the intended population.

If only accounts with known income
should be considered, use COUNT(income).

### 31. Can AVG() calculate a conditional percentage?

Yes.

```sql
select round(
           avg(
               case
                   when income < 20000 then 100
                   else 0
               end
           ),
           2
       ) as low_salary_percentage
from Accounts;
```

A binary indicator average represents
the fraction of qualifying records.

Multiplying by 100 converts it
into a percentage.

An empty input returns NULL.

### 32. How would you sort the categories
in a specific business-defined order?

```sql
with salary_summary as (
    select 'Low Salary' as category,
           count(*) as accounts_count
    from Accounts
    where income < 20000

    union all

    select 'Average Salary', count(*)
    from Accounts
    where income between 20000 and 50000

    union all

    select 'High Salary', count(*)
    from Accounts
    where income > 50000
)
select category, accounts_count
from salary_summary
order by
    case category
        when 'Low Salary' then 1
        when 'Average Salary' then 2
        when 'High Salary' then 3
    end;
```

This uses explicit category priorities
instead of alphabetical ordering.

### 33. How would you find the category
with the highest number of accounts?

First calculate the complete salary summary.

Then use:

```sql
select category, accounts_count
from salary_summary
order by accounts_count desc, category
limit 1;
```

This returns one category with a
deterministic tie-breaker.

To retain all tied categories:

```sql
select category, accounts_count
from salary_summary
where accounts_count = (
    select max(accounts_count)
    from salary_summary
);
```

These queries assume salary_summary
is an existing table, view or CTE
containing the category results.

### 34. What is the difference between
equal-width and custom-range categories?

Equal-width categories use intervals
of identical numerical width.

Custom-range categories use thresholds
defined by business requirements.

This problem uses custom salary thresholds.

### 35. How would you implement dynamically
configurable categories?

Store category names and income boundaries
in a separate category-definition table.

Then join accounts to matching ranges.

The category table should be preserved
using LEFT JOIN.

The production system must validate
overlapping ranges and missing boundaries.

### 36. How is this problem related to histograms?

A histogram counts observations within
numerical intervals called bins.

The salary categories are three
business-defined income bins.

The query calculates a categorical
income distribution.

### 37. What index may help this query?

An index on income may support
salary-range counting.

Whether it improves the complete report
depends on data distribution and the
chosen execution plan.

### 38. Is the original query O(3N) or O(N)?

Both describe the same asymptotic
complexity because three is constant.

O(3N) describes three full scans
under a straightforward execution model.

O(N) describes their growth rate.

### 39. Is a single-aggregation approach
always faster than separate queries?

No.

A shared aggregation may reduce scans.

Separate range-filtered queries may
benefit from suitable indexes.

Measure actual performance using
execution plans and representative data.

### 40. How would you calculate salary categories
for every department?

Assume a modified schema containing:

Departments(department_id)

Accounts(account_id, department_id, income)

```sql
with categories as (
    select 'Low Salary' as category
    union all
    select 'Average Salary'
    union all
    select 'High Salary'
),
classified as (
    select account_id,
           department_id,
           case
               when income < 20000 then 'Low Salary'
               when income between 20000 and 50000
                   then 'Average Salary'
               when income > 50000 then 'High Salary'
           end as category
    from Accounts
)
select d.department_id,
       c.category,
       count(a.account_id) as accounts_count
from Departments d
cross join categories c
left join classified a
on a.department_id = d.department_id
and a.category = c.category
group by d.department_id, c.category;
```

CROSS JOIN generates every required
department-category combination.

LEFT JOIN preserves combinations
with no matching accounts.

This extends the zero-count reporting
pattern to multiple dimensions.

### 41. How would you maintain category counts
for a continuously updated Accounts table?

Possible strategies:

- Recalculate counts when requested.
- Periodically refresh summary tables.
- Incrementally update category counters.
- Process account-income change events.
- Reconcile summary data against the
  authoritative Accounts table.

Incremental updates must account for
both the old and new income categories.

### 42. How would you handle an account moving
from Low Salary to High Salary?

For example:

Old income = 15000

New income = 75000

The system should:

- Decrement Low Salary count by one.
- Increment High Salary count by one.
- Leave Average Salary count unchanged.

The account update and summary updates
must remain consistent.

Concurrent updates, retries and failures
must not corrupt the category counters.

## Production System Design: Salary Reporting

This section describes a hypothetical
production extension, not part of the
original LeetCode requirement.

### Problem

A financial reporting system stores
millions of account-income records.

It must display category distributions
on an analytics dashboard.

The report should support:

- Zero-count categories.
- Configurable income thresholds.
- Fast aggregate queries.
- Consistent category counts.
- Historical reporting.
- Concurrent income updates.

## Approach 1: Category Dimension Table

Instead of hardcoding category names
in every query, store them as data.

```sql
create table SalaryCategory (
    category_id int primary key,
    category_name varchar(50) not null unique,
    minimum_income bigint,
    maximum_income bigint,
    display_order int not null,

    check (
        minimum_income is null
        or maximum_income is null
        or minimum_income < maximum_income
    )
);
```

Use inclusive lower boundaries and
exclusive upper boundaries.

For integer incomes:

```sql
insert into SalaryCategory
values
    (1, 'Low Salary', null, 20000, 1),
    (2, 'Average Salary', 20000, 50001, 2),
    (3, 'High Salary', 50001, null, 3);
```

A category report can be generated using
a range-based LEFT JOIN.

Advantages:

- Category definitions are centralized.
- The application can modify category rules.
- Display ordering is configurable.
- Missing categories are preserved.

A production system must additionally
validate that categories do not overlap
or leave unintended gaps.

The CHECK constraint above validates
individual ranges, not relationships
between different category records.

## Approach 2: Precomputed Category Summary

For frequently requested dashboards,
maintain a summary table.

```sql
create table SalaryCategorySummary (
    category_id int primary key,
    accounts_count bigint not null default 0,

    foreign key (category_id)
        references SalaryCategory(category_id),

    check (accounts_count >= 0)
);
```

Initialize a summary row for every category.

The dashboard can then retrieve a small
number of precomputed records instead
of repeatedly scanning millions of accounts.

Advantages:

- Fast reporting queries.
- Predictable result size.
- Zero-count categories remain available.

Disadvantages:

- Additional write operations.
- Consistency requirements.
- Reconciliation complexity.
- Possible counter contention.

## Approach 3: Transactional Incremental Updates

Suppose an account's income changes
from 15000 to 75000.

Its category changes from Low Salary
to High Salary.

A production transaction should:

1. Lock or otherwise protect the account record.
2. Read the authoritative previous income.
3. Determine the old and new categories.
4. Update the account income.
5. Update the relevant summary counters.
6. Commit all changes atomically.

If the old and new categories are
identical, category counters do not
need to change.

The implementation must handle
concurrent updates and retries.

Counters must not become negative.

A consistent locking order can help
reduce deadlock risks.

## Approach 4: Event-Driven Aggregation

An application could publish an event
when an account's income changes.

Example event:

```json
{
    "event_type": "AccountIncomeChanged",
    "account_id": 101,
    "old_income": 15000,
    "new_income": 75000
}
```

A consumer could update the category
summary asynchronously.

Important considerations:

- Idempotent event processing.
- Duplicate event delivery.
- Event ordering.
- Concurrent account updates.
- Consumer failures.
- Event replay.
- Eventual consistency.
- Periodic reconciliation.

An event-driven summary may temporarily
differ from the authoritative account
records.

The appropriate design depends on
the application's consistency requirements.

## Approach 5: Historical Category Reporting

A reporting system may need to answer:

How many accounts belonged to each salary
category at the end of a previous month?

A snapshot table could store:

```sql
create table SalaryCategorySnapshot (
    snapshot_date date not null,
    category_id int not null,
    accounts_count bigint not null,

    primary key (snapshot_date, category_id)
);
```

Example:

| snapshot_date | category_id | accounts_count |
|---------------|-------------|----------------|
| 2026-01-31    | 1           | 12000          |
| 2026-01-31    | 2           | 25000          |
| 2026-01-31    | 3           | 8000           |

Snapshots support trend analysis without
reconstructing every historical income
record for every report.

If category thresholds can change,
category definitions may also need
versioning to make historical reports
reproducible.

## Important Data Engineering Concept:
Dimension and Fact Tables

A fact table stores measurable events
or observations.

A dimension table stores descriptive
entities used to organize those facts.

In this reporting example:

Fact-like data:

Accounts and their incomes.

Dimension:

SalaryCategory.

Measure:

Number of accounts.

The category dimension defines the
complete set of reporting labels.

LEFT JOIN ensures that a dimension
member without matching facts can
still appear in the report.

This is a common pattern in:

- Sales reporting.
- Inventory dashboards.
- Customer segmentation.
- Financial analytics.
- Operational reporting.
- Data warehouses.

## Relationship With Previous Problems

### 1193. Monthly Transactions I

Used conditional aggregation to count
approved transactions and calculate
approved transaction amounts.

The current problem uses the same
indicator-based aggregation pattern.

### 1211. Queries Quality and Percentage

Used conditional expressions and
aggregate functions to calculate
poor-query percentages.

The current problem calculates
category-level counts.

### 1174. Immediate Food Delivery II

Used conditional aggregation to
calculate the percentage of immediate
first deliveries.

Both problems convert conditions
into numerical indicators.

### 1280. Students and Examinations

Used CROSS JOIN and LEFT JOIN to
preserve student-subject combinations
with zero examinations.

The current problem preserves salary
categories with zero accounts.

Both demonstrate complete-domain reporting.

### 610. Triangle Judgement

Used CASE WHEN to classify individual rows.

The current problem combines row-level
classification with aggregation.

### 1789. Primary Department for Each Employee

Demonstrated UNION, UNION ALL
and mutually exclusive conditions.

The current problem combines three
distinct category result rows.

### 1164. Product Price at a Given Date

Used UNION to combine historical
and default-price records.

The current problem also requires
careful default-value handling.

### 1204. Last Person to Fit in the Bus

Used SUM() to calculate cumulative weights.

The current problem uses SUM() to count
records through numerical indicators.

These illustrate two different applications
of the same aggregate function.

## Key Takeaways

- Conditional aggregation combines conditions
  with aggregate functions.
- IF() is a MySQL conditional function.
- CASE WHEN is a portable SQL conditional expression.
- SUM(IF(condition,1,0)) counts matching records.
- COUNT() counts every non-NULL expression.
- COUNT() counts zero.
- COUNT(IF(condition,1,0)) is incorrect for
  conditional counting.
- COUNT(CASE WHEN condition THEN 1 END)
  correctly counts matching records.
- BETWEEN includes both boundaries.
- Salary categories must be mutually exclusive.
- All non-NULL numerical incomes must be covered.
- GROUP BY cannot generate absent category groups.
- Aggregation without GROUP BY returns one summary row.
- SUM() returns NULL for empty input.
- COUNT() returns zero for empty input.
- COALESCE() replaces NULL with a fallback value.
- COALESCE() cannot create missing result rows.
- UNION removes duplicate complete rows.
- UNION ALL preserves all rows.
- Distinct category labels make UNION ALL safe.
- LEFT JOIN preserves predefined categories.
- COUNT(right_table.primary_key) correctly counts
  matching records after LEFT JOIN.
- Shared aggregation can reduce repeated table access.
- Unpivoting converts columns into rows.
- Category tables support configurable business rules.
- Category ranges must avoid gaps and overlaps.
- SQL category reporting resembles histogram counting.
- The original query has O(N) time complexity for
  three fixed categories.
- Incremental summaries can improve dashboard reads.
- Production category counters require consistency
  and idempotency.
- Historical category reporting may require snapshots
  and versioned category definitions.

## References

- [LeetCode Problem](https://leetcode.com/problems/count-salary-categories/)
- [MySQL Aggregate Functions](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html)
