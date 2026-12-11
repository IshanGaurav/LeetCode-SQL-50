# 1211. Queries Quality and Percentage

## Problem Link

[LeetCode - Queries Quality and Percentage](https://leetcode.com/problems/queries-quality-and-percentage/)

**Difficulty:** Easy

**SQL Concepts:** AVG(), ROUND(), IF(), CASE WHEN, GROUP BY, WHERE, IS NOT NULL, Conditional Aggregation, Percentage Calculation, Arithmetic Expressions

## Problem Understanding

We are given the following table:

### Queries

| Column     | Data Type |
|------------|-----------|
| query_name | varchar   |
| result     | varchar   |
| position   | int       |
| rating     | int       |

- Duplicate records may exist.
- position ranges from 1 to 500.
- rating ranges from 1 to 5.
- A rating below 3 indicates a poor query.

We need to calculate two metrics for every query name:

### Query Quality

The arithmetic mean of the rating-to-position
ratios of individual records.

Quality = SUM(rating / position) / Number of Records

### Poor Query Percentage

The percentage of records having a rating below 3.

Poor Query Percentage =
(Number of Poor Queries / Total Queries) * 100

Both metrics must be rounded to two decimal places.

The output must contain:

- query_name
- quality
- poor_query_percentage

The result can be returned in any order.

## Intuition

Multiple records may belong to the same query name.

Therefore, we need to group records by query_name
and calculate both metrics independently for each group.

For calculating quality, we first divide each
record's rating by its position.

We then calculate the average of these individual
ratios using AVG().

For calculating the poor query percentage, we
convert each rating into a numerical indicator:

- Rating below 3: 1
- Rating of 3 or above: 0

The average of these binary values represents
the proportion of poor queries.

Multiplying this proportion by 100 converts
it into a percentage.

The original solution performs this multiplication
inside AVG(), which is mathematically equivalent
to multiplying the average afterward.

Finally, ROUND() rounds both metrics to two
decimal places.

The WHERE clause excludes records whose query_name
is NULL.

## Observations

- Multiple records can have the same query_name.
- Every query name requires two separate metrics.
- Query quality depends on both rating and position.
- Higher ratings increase quality for a fixed position.
- Larger position values decrease quality for a fixed rating.
- A rating below 3 indicates a poor query.
- A rating of exactly 3 is not considered poor.
- Position cannot be zero under the problem constraints.
- Division by zero is therefore not a concern.
- AVG(rating / position) calculates the required quality.
- AVG(rating) / AVG(position) is generally incorrect.
- IF() converts ratings into binary indicators.
- AVG() of binary values calculates a proportion.
- Multiplication by 100 converts a proportion into a percentage.
- GROUP BY creates one group per query name.
- Duplicate records must contribute independently.
- DISTINCT should not be used to remove valid records.
- The result column is irrelevant to both calculations.
- The original query excludes NULL query names.
- No JOIN, subquery or ORDER BY clause is required.

## Approach

1. Access the Queries table using FROM.
2. Exclude NULL query names using WHERE.
3. Group records according to query_name.
4. Calculate rating / position for each record.
5. Calculate the average of these ratios using AVG().
6. Round the calculated quality to two decimal places.
7. Convert poor query ratings into 1 using IF().
8. Convert other ratings into 0.
9. Multiply the binary values by 100.
10. Calculate their average within each query group.
11. Round the poor query percentage to two decimals.
12. Return the query name and both calculated metrics.

## Dry Run

### Example Input: Queries

| query_name | result      | position | rating |
|------------|-------------|----------|--------|
| Laptop     | Dell        | 1        | 5      |
| Laptop     | HP          | 2        | 4      |
| Laptop     | Lenovo      | 4        | 2      |
| Phone      | Samsung     | 2        | 4      |
| Phone      | Apple       | 4        | 3      |
| Phone      | Motorola    | 5        | 1      |
| Tablet     | iPad        | 1        | 5      |
| Tablet     | Galaxy Tab  | 2        | 4      |
| Keyboard   | Mechanical  | 2        | 2      |
| Keyboard   | Wireless    | 4        | 1      |
| NULL       | Unknown     | 1        | 5      |

### Step 1: Apply WHERE

Condition:

query_name IS NOT NULL

The record with a NULL query_name is removed.

All named query records are retained.

### Step 2: Calculate Individual Quality Values

For every remaining record:

Individual Quality = rating / position

| query_name | rating | position | Individual Quality |
|------------|--------|----------|--------------------|
| Laptop     | 5      | 1        | 5.00               |
| Laptop     | 4      | 2        | 2.00               |
| Laptop     | 2      | 4        | 0.50               |
| Phone      | 4      | 2        | 2.00               |
| Phone      | 3      | 4        | 0.75               |
| Phone      | 1      | 5        | 0.20               |
| Tablet     | 5      | 1        | 5.00               |
| Tablet     | 4      | 2        | 2.00               |
| Keyboard   | 2      | 2        | 1.00               |
| Keyboard   | 1      | 4        | 0.25               |

### Step 3: Identify Poor Queries

Evaluate the expression:

IF(rating < 3, 1, 0)

| query_name | rating | rating < 3 | IF Result |
|------------|--------|------------|-----------|
| Laptop     | 5      | FALSE      | 0         |
| Laptop     | 4      | FALSE      | 0         |
| Laptop     | 2      | TRUE       | 1         |
| Phone      | 4      | FALSE      | 0         |
| Phone      | 3      | FALSE      | 0         |
| Phone      | 1      | TRUE       | 1         |
| Tablet     | 5      | FALSE      | 0         |
| Tablet     | 4      | FALSE      | 0         |
| Keyboard   | 2      | TRUE       | 1         |
| Keyboard   | 1      | TRUE       | 1         |

Notice that a rating of exactly 3 does not qualify
as a poor query.

### Step 4: Multiply the Binary Indicators by 100

The original query uses:

IF(rating < 3, 1, 0) * 100

Therefore:

- Poor query: 100
- Non-poor query: 0

### Intermediate Result

| query_name | Individual Quality | Poor Query Value |
|------------|--------------------|------------------|
| Laptop     | 5.00               | 0                |
| Laptop     | 2.00               | 0                |
| Laptop     | 0.50               | 100              |
| Phone      | 2.00               | 0                |
| Phone      | 0.75               | 0                |
| Phone      | 0.20               | 100              |
| Tablet     | 5.00               | 0                |
| Tablet     | 2.00               | 0                |
| Keyboard   | 1.00               | 100              |
| Keyboard   | 0.25               | 100              |

### Step 5: Apply GROUP BY

Group the records by query_name.

Laptop:

- Quality values: 5.00, 2.00, 0.50
- Poor query values: 0, 0, 100

Phone:

- Quality values: 2.00, 0.75, 0.20
- Poor query values: 0, 0, 100

Tablet:

- Quality values: 5.00, 2.00
- Poor query values: 0, 0

Keyboard:

- Quality values: 1.00, 0.25
- Poor query values: 100, 100

### Step 6: Calculate Query Quality

Laptop:

(5.00 + 2.00 + 0.50) / 3

= 7.50 / 3

= 2.50

Phone:

(2.00 + 0.75 + 0.20) / 3

= 2.95 / 3

= 0.983333...

Tablet:

(5.00 + 2.00) / 2

= 3.50

Keyboard:

(1.00 + 0.25) / 2

= 0.625

### Step 7: Calculate Poor Query Percentage

Laptop:

(0 + 0 + 100) / 3

= 33.333333...

Phone:

(0 + 0 + 100) / 3

= 33.333333...

Tablet:

(0 + 0) / 2

= 0

Keyboard:

(100 + 100) / 2

= 100

### Step 8: Apply ROUND()

| query_name | Quality     | Rounded Quality | Poor Query % | Rounded % |
|------------|-------------|-----------------|--------------|-----------|
| Laptop     | 2.50        | 2.50            | 33.333...    | 33.33     |
| Phone      | 0.983333... | 0.98            | 33.333...    | 33.33     |
| Tablet     | 3.50        | 3.50            | 0            | 0.00      |
| Keyboard   | 0.625       | 0.63            | 100          | 100.00    |

### Final Output

| query_name | quality | poor_query_percentage |
|------------|---------|-----------------------|
| Laptop     | 2.50    | 33.33                 |
| Phone      | 0.98    | 33.33                 |
| Tablet     | 3.50    | 0.00                  |
| Keyboard   | 0.63    | 100.00                |

## SQL Solution

```sql
-- Retrieve the query name
select
query_name ,

-- Calculate the average rating-to-position ratio
round(avg(rating /position) ,2)as quality ,

-- Convert poor queries into binary values,
-- calculate their percentage and round the result
round(avg(if(rating <3,1,0)*100),2)as poor_query_percentage

from queries

-- Exclude records with missing query names
where query_name is not null

-- Calculate both metrics separately for each query name
group by query_name
```

## Important Concept 1: Aggregate Functions With Expressions

Aggregate functions can operate on calculated
expressions rather than only individual columns.

For example:

```sql
AVG(rating)
```

calculates the average rating.

However:

```sql
AVG(rating / position)
```

first calculates the ratio for each record and
then computes the arithmetic mean of those ratios.

Other examples include:

```sql
SUM(price * quantity)
```

```sql
AVG(end_time - start_time)
```

```sql
MAX(revenue - expenses)
```

These expressions allow calculations and
aggregation to be combined in one query.

## Important Concept 2: Average of Ratios vs Ratio of Averages

The following expressions are not generally equivalent:

```sql
AVG(rating / position)
```

```sql
AVG(rating) / AVG(position)
```

Consider the following records:

| rating | position |
|--------|----------|
| 5      | 1        |
| 4      | 2        |
| 2      | 4        |

### Average of Ratios

Individual ratios:

5 / 1 = 5

4 / 2 = 2

2 / 4 = 0.5

Average:

(5 + 2 + 0.5) / 3

= 7.5 / 3

= 2.50

### Ratio of Averages

Average rating:

(5 + 4 + 2) / 3 = 11 / 3

Average position:

(1 + 2 + 4) / 3 = 7 / 3

Ratio:

(11 / 3) / (7 / 3)

= 11 / 7

= 1.571428...

Rounded result:

1.57

### Comparison

| Expression | Result |
|------------|--------|
| AVG(rating / position) | 2.50 |
| AVG(rating) / AVG(position) | 1.57 |

The first expression is correct for this problem.

Each record contributes its individual
rating-to-position ratio equally.

The ratio of averages instead behaves like
a position-weighted average of individual ratios.

Always identify whether a problem requires:

- An average of individual ratios.
- A ratio of aggregated totals.
- A weighted average.

These are different mathematical operations.

## Important Concept 3: Understanding the Quality Metric

The individual quality value is calculated as:

rating / position

### Effect of Rating

For a fixed position of 2:

| rating | position | Quality |
|--------|----------|---------|
| 1      | 2        | 0.50    |
| 2      | 2        | 1.00    |
| 3      | 2        | 1.50    |
| 4      | 2        | 2.00    |
| 5      | 2        | 2.50    |

Higher ratings produce higher quality values.

### Effect of Position

For a fixed rating of 5:

| rating | position | Quality |
|--------|----------|---------|
| 5      | 1        | 5.00    |
| 5      | 2        | 2.50    |
| 5      | 5        | 1.00    |
| 5      | 10       | 0.50    |
| 5      | 100      | 0.05    |
| 5      | 500      | 0.01    |

A result appearing at a better position contributes
more strongly to the quality metric.

### Possible Quality Range

Given the constraints:

Minimum individual quality:

1 / 500 = 0.002

Maximum individual quality:

5 / 1 = 5.00

The unrounded average quality therefore lies
between 0.002 and 5.

After rounding to two decimal places, the output
may range from 0.00 to 5.00.

A rounded value of zero does not necessarily mean
the original quality was exactly zero.

## Important Concept 4: MySQL IF() Function

IF() evaluates a condition and returns one of
two possible values.

### Syntax

```sql
IF(condition, value_if_true, value_if_false)
```

Examples:

```sql
select if(2 < 3, 1, 0);
-- Output: 1
```

```sql
select if(3 < 3, 1, 0);
-- Output: 0
```

```sql
select if(5 < 3, 1, 0);
-- Output: 0
```

### Application in This Problem

```sql
if(rating < 3, 1, 0)
```

| Rating | IF Result |
|--------|-----------|
| 1      | 1         |
| 2      | 1         |
| 3      | 0         |
| 4      | 0         |
| 5      | 0         |

This converts a categorical condition into
a numerical indicator.

MySQL IF() returns its third argument when
the condition is FALSE or NULL.

## Important Concept 5: Conditional Aggregation

Conditional aggregation combines conditional
expressions with aggregate functions.

This allows us to calculate statistics for
specific conditions without removing the
other records from a group.

Examples:

```sql
SUM(IF(condition, 1, 0))
```

Counts records satisfying a condition.

```sql
AVG(IF(condition, 1, 0))
```

Calculates the proportion of records satisfying
a condition.

```sql
COUNT(CASE WHEN condition THEN 1 END)
```

Counts records satisfying a condition by
ignoring NULL results.

In this problem:

```sql
AVG(IF(rating < 3, 1, 0) * 100)
```

calculates the percentage of poor queries.

Both poor and non-poor queries remain available
for calculating the denominator.

### Real-World Applications

- Percentage of failed payments.
- Percentage of negative customer reviews.
- API error rates.
- Percentage of defective products.
- Percentage of failed examinations.
- Customer cancellation rates.
- Search result quality analysis.

## Important Concept 6: Why AVG() of Binary Values Works

Let:

- N = Total number of query records.
- P = Number of poor query records.

Convert every record into:

- 1 if the query is poor.
- 0 otherwise.

The sum of all binary indicators equals P.

Their arithmetic average is:

P / N

Therefore:

Poor Query Percentage = (P / N) * 100

### Example

Suppose the ratings are:

5, 2, 4, 1, 3

Binary indicators:

0, 1, 0, 1, 0

SUM = 2

COUNT = 5

AVG = 2 / 5 = 0.40

Percentage = 0.40 * 100 = 40.00

This is the same technique used in the
Confirmation Rate problem.

The difference is that Confirmation Rate
requires a ratio, whereas this problem
requires a percentage.

## Important Concept 7: Multiplication Inside vs Outside AVG()

The original query uses:

```sql
avg(if(rating < 3, 1, 0) * 100)
```

An alternative is:

```sql
avg(if(rating < 3, 1, 0)) * 100
```

These are mathematically equivalent because
the arithmetic mean is linear.

For a constant c:

AVG(c * x) = c * AVG(x)

### Example

Binary indicators:

1, 0, 0

Multiplication inside AVG():

AVG(100, 0, 0)

= 100 / 3

= 33.333333...

Multiplication outside AVG():

AVG(1, 0, 0) * 100

= (1 / 3) * 100

= 33.333333...

Both produce 33.33 after rounding under
sufficient numerical precision.

The original approach is valid.

Multiplying outside AVG() can make the
percentage formula more recognizable.

However, actual numeric precision can depend
on database expression types and intermediate
arithmetic precision.

## Important Concept 8: IF() vs CASE WHEN

CASE WHEN is a standard SQL conditional expression.

The following expressions are logically equivalent
for this problem.

### MySQL IF()

```sql
IF(rating < 3, 1, 0)
```

### CASE WHEN

```sql
CASE
    WHEN rating < 3 THEN 1
    ELSE 0
END
```

### Comparison

| Feature | IF() | CASE WHEN |
|---------|------|-----------|
| MySQL support | Yes | Yes |
| Standard SQL | No | Yes |
| Simple conditions | Concise | Slightly longer |
| Multiple conditions | Nested IF() | Multiple WHEN clauses |
| Portability | Lower | Higher |

CASE WHEN is generally preferable when writing
SQL intended to work across different database
systems.

The original IF() expression is appropriate
for MySQL.

## Important Concept 9: AVG() and NULL Values

AVG() ignores NULL values.

Consider:

1, NULL, 0, 1

The average is:

(1 + 0 + 1) / 3

= 0.666666...

NULL is excluded from both the sum and
the denominator.

### Why ELSE 0 Is Important

Consider:

```sql
AVG(
    CASE
        WHEN rating < 3 THEN 1
    END
)
```

Without ELSE, CASE returns NULL when the
condition is not satisfied.

For ratings:

2, 4, 5

The expression produces:

1, NULL, NULL

AVG() returns:

1 / 1 = 1

After multiplying by 100, the result would
be 100%, which is incorrect.

The correct expression is:

```sql
AVG(
    CASE
        WHEN rating < 3 THEN 1
        ELSE 0
    END
)
```

Now the values are:

1, 0, 0

The result becomes:

(1 / 3) * 100 = 33.33%

## Important Concept 10: WHERE and NULL Query Names

The original query includes:

```sql
where query_name is not null
```

This excludes records without a query name.

Without this condition, GROUP BY places
all NULL query names into one group.

### Example

| query_name | rating | position |
|------------|--------|----------|
| Laptop     | 5      | 1        |
| Laptop     | 2      | 2        |
| NULL       | 4      | 1        |
| NULL       | 2      | 2        |

Without WHERE, grouping produces:

- Laptop group
- NULL group

With WHERE query_name IS NOT NULL:

- Only the Laptop group remains.

### Important Clarification

The official problem statement does not explicitly
describe the desired handling of NULL query names.

However, published solutions commonly exclude
NULL query names.

Keeping the original WHERE condition ensures
that the result contains only named queries.

In a production application, the correct behavior
would depend on whether unnamed query records
should be excluded or reported separately.

## Important Concept 11: GROUP BY

GROUP BY creates groups according to the values
of specified columns.

```sql
group by query_name
```

This creates one group per query name remaining
after the WHERE condition.

Both aggregate expressions are then calculated
independently within each group.

A single query can contain multiple aggregate
expressions:

```sql
select query_name,
       count(*) as total_queries,
       avg(rating) as average_rating,
       min(rating) as minimum_rating,
       max(rating) as maximum_rating
from Queries
group by query_name;
```

All aggregate functions use the corresponding
query group.

## Important Concept 12: ROUND()

ROUND() rounds a numeric value to a specified
number of decimal places.

### Syntax

```sql
ROUND(number, decimal_places)
```

Examples:

```sql
select round(2.4567, 2);
-- Output: 2.46
```

```sql
select round(33.333333, 2);
-- Output: 33.33
```

```sql
select round(0.625, 2);
-- Output: 0.63
```

These examples use exact numeric literals.

MySQL's rounding behavior at halfway points can
differ for approximate floating-point expressions.

### Application

```sql
round(avg(rating / position), 2)
```

rounds the final quality.

```sql
round(avg(if(rating < 3, 1, 0) * 100), 2)
```

rounds the final poor query percentage.

Rounding individual values before calculating
their average can introduce unnecessary errors.

## Important Concept 13: Duplicate Records

The Queries table permits duplicate records.

For example:

| query_name | result | position | rating |
|------------|--------|----------|--------|
| Laptop     | Dell   | 1        | 5      |
| Laptop     | Dell   | 1        | 5      |
| Laptop     | HP     | 2        | 1      |

Every record contributes to the calculations.

Quality:

(5 + 5 + 0.5) / 3

= 10.5 / 3

= 3.50

Poor Query Percentage:

(1 / 3) * 100

= 33.33

If duplicate records were removed:

Quality:

(5 + 0.5) / 2

= 2.75

Poor Query Percentage:

(1 / 2) * 100

= 50.00

Both results would change.

Therefore, DISTINCT must not remove valid
repeated query records.

## Important Concept 14: COUNT() vs SUM() vs AVG()

Consider the following binary indicators:

1, 0, 1, 0, 0

| Expression | Result | Meaning |
|------------|--------|---------|
| COUNT(indicator) | 5 | Number of non-NULL values |
| SUM(indicator) | 2 | Number of poor queries |
| AVG(indicator) | 0.40 | Proportion of poor queries |
| AVG(indicator) * 100 | 40.00 | Percentage of poor queries |

Different aggregate functions answer
different analytical questions.

Using COUNT() directly on binary indicators
does not count only the values equal to 1.

Both zero and one are non-NULL.

## Important Concept 15: Numeric Division and Precision

MySQL supports fractional division using /.

```sql
select 5 / 2;
-- Output: 2.5000 under default precision settings
```

Integer division uses DIV.

```sql
select 5 div 2;
-- Output: 2
```

The original query correctly uses /.

Using DIV would discard fractional quality values.

For example:

```sql
select 2 div 5;
-- Output: 0
```

The correct ratio is 0.4.

MySQL's intermediate precision for exact-value
division can depend on operand types and the
div_precision_increment setting.

In applications requiring greater precision,
an explicit DECIMAL cast can be used before
division.

## Alternative Approach 1: CASE WHEN With AVG()

```sql
select query_name,
       round(avg(rating / position), 2) as quality,
       round(
           avg(
               case
                   when rating < 3 then 1
                   else 0
               end
           ) * 100,
           2
       ) as poor_query_percentage
from Queries
where query_name is not null
group by query_name;
```

### Explanation

CASE converts each poor query into 1 and
each non-poor query into 0.

AVG() calculates the poor query proportion.

Multiplying by 100 converts it into a percentage.

This approach is more portable than MySQL's IF().

Database systems with integer-division behavior
may require an explicit decimal cast for the
quality calculation.

## Alternative Approach 2: SUM() Divided by COUNT()

```sql
select query_name,
       round(avg(rating / position), 2) as quality,
       round(
           sum(
               case
                   when rating < 3 then 1
                   else 0
               end
           ) * 100.0 / count(*),
           2
       ) as poor_query_percentage
from Queries
where query_name is not null
group by query_name;
```

### How It Works

The numerator counts poor queries.

```sql
SUM(CASE WHEN rating < 3 THEN 1 ELSE 0 END)
```

The denominator counts all records belonging
to the query group.

```sql
COUNT(*)
```

For the Laptop group:

Poor queries = 1

Total queries = 3

Percentage:

1 * 100 / 3 = 33.33

This directly expresses the mathematical
definition of the percentage.

Since GROUP BY only creates groups containing
records, COUNT(*) cannot be zero for any
returned group.

NULLIF() is therefore unnecessary here.

## Alternative Approach 3: MySQL Boolean Expressions

MySQL evaluates comparison expressions as
numeric values:

- TRUE becomes 1.
- FALSE becomes 0.
- UNKNOWN becomes NULL.

Therefore, the IF() function can be omitted
when ratings are non-NULL.

```sql
select query_name,
       round(avg(rating / position), 2) as quality,
       round(avg(rating < 3) * 100, 2)
           as poor_query_percentage
from Queries
where query_name is not null
group by query_name;
```

### Explanation

For ratings:

5, 4, 2

The expression rating < 3 produces:

0, 0, 1

AVG() calculates:

1 / 3

Multiplying by 100 produces:

33.333333...

The final rounded result is 33.33.

### NULL Consideration

If rating could be NULL, this approach would
ignore those NULL indicators inside AVG().

The original IF() expression instead converts
a NULL condition into zero.

Therefore, these formulations can differ
when nullable ratings are present.

Under the stated valid rating values,
both approaches produce the same result.

## Alternative Approach 4: Conditional COUNT()

```sql
select query_name,
       round(avg(rating / position), 2) as quality,
       round(
           count(
               case
                   when rating < 3 then 1
               end
           ) * 100.0 / count(*),
           2
       ) as poor_query_percentage
from Queries
where query_name is not null
group by query_name;
```

### Why CASE Without ELSE Works Here

For poor queries, CASE returns 1.

For non-poor queries, CASE returns NULL.

COUNT(expression) ignores NULL values.

Therefore, only poor queries contribute to
the numerator.

This is different from using CASE without ELSE
inside AVG(), where removing unsuccessful records
from the denominator would produce an incorrect
percentage.

Always consider how a particular aggregate
function handles NULL.

## Alternative Approach 5: Common Table Expression

```sql
with query_metrics as (
    select query_name,
           rating / position as individual_quality,
           case
               when rating < 3 then 1
               else 0
           end as is_poor
    from Queries
    where query_name is not null
)
select query_name,
       round(avg(individual_quality), 2) as quality,
       round(avg(is_poor) * 100, 2)
           as poor_query_percentage
from query_metrics
group by query_name;
```

### How It Works

1. Calculate individual quality values.
2. Generate binary poor-query indicators.
3. Store these calculations in a logical CTE.
4. Group the intermediate records by query name.
5. Calculate and round the required metrics.

This separates row-level calculations from
group-level aggregation.

The approach is useful for debugging or extending
more complex analytical queries.

A CTE is not inherently faster than the
original direct aggregation.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| AVG(IF() * 100) | Original concise MySQL solution |
| AVG(CASE WHEN) | Standard SQL conditional expression |
| SUM() / COUNT() | Explicit mathematical formula |
| AVG(Boolean Expression) | Short MySQL syntax |
| Conditional COUNT() | Direct count of qualifying records |
| CTE | Separation of calculation stages |

The original query is correct for the given
problem and does not require logical optimization.

Actual performance differences depend on
the database optimizer and execution plan.

## Common Incorrect Approach 1: Ratio of Averages

```sql
round(avg(rating) / avg(position), 2)
```

This calculates the ratio of two aggregate values.

The required metric is the average of
individual rating-to-position ratios.

Correct:

```sql
round(avg(rating / position), 2)
```

## Common Incorrect Approach 2: Dividing Aggregated Totals

```sql
round(sum(rating) / sum(position), 2)
```

This is generally equivalent to the ratio
of averages when both aggregates use the
same number of non-NULL records.

However, it is not generally equivalent
to the average of individual ratios.

Each record's ratio must be calculated
before applying AVG().

## Common Incorrect Approach 3: Filtering Poor Queries in WHERE

```sql
select query_name,
       round(avg(rating / position), 2) as quality,
       round(avg(if(rating < 3, 1, 0)) * 100, 2)
           as poor_query_percentage
from Queries
where rating < 3
group by query_name;
```

This removes all non-poor queries before
aggregation.

Consequently:

- Quality is calculated using only poor queries.
- Every remaining group receives a poor query
  percentage of 100.
- Groups with no poor queries disappear.

All query records must remain available
for both metric calculations.

Conditional aggregation is required instead
of filtering by rating.

## Common Incorrect Approach 4: Incorrect Rating Threshold

```sql
if(rating <= 3, 1, 0)
```

This incorrectly categorizes a rating of 3
as poor.

The problem defines poor queries as those
having a rating strictly below 3.

Correct:

```sql
if(rating < 3, 1, 0)
```

## Common Incorrect Approach 5: COUNT(IF()) With Zero

```sql
count(if(rating < 3, 1, 0))
```

Both 1 and 0 are non-NULL.

Therefore, COUNT() counts every record rather
than only poor queries.

For ratings:

5, 4, 2

The expression produces:

0, 0, 1

COUNT() returns 3 instead of 1.

Correct counting expressions include:

```sql
sum(if(rating < 3, 1, 0))
```

or:

```sql
count(if(rating < 3, 1, null))
```

## Common Incorrect Approach 6: Missing Multiplication by 100

```sql
round(avg(if(rating < 3, 1, 0)), 2)
```

This returns a proportion between 0 and 1.

For example:

0.33

The required percentage is:

33.33

Multiplication by 100 must occur before the
final rounding operation.

## Common Incorrect Approach 7: Rounding Too Early

```sql
round(avg(if(rating < 3, 1, 0)), 2) * 100
```

Suppose one out of three queries is poor.

The proportion is:

0.333333...

Rounding first:

0.33 * 100 = 33.00

Correct percentage:

ROUND(0.333333... * 100, 2)

= 33.33

The final percentage must be calculated before
rounding.

## Common Incorrect Approach 8: Missing GROUP BY

```sql
select query_name,
       round(avg(rating / position), 2) as quality
from Queries;
```

This does not calculate a separate quality
for each query name.

It may also raise an error under MySQL's
ONLY_FULL_GROUP_BY mode.

GROUP BY query_name is necessary.

## Common Incorrect Approach 9: Grouping by Rating

```sql
group by query_name, rating
```

This creates separate groups for each rating
within each query name.

The result would contain multiple rows for
the same query name.

The requirement is one row per query name.

## Common Incorrect Approach 10: Using AVG(DISTINCT)

```sql
avg(distinct rating / position)
```

Different records can have identical ratios.

For example:

5 / 1 = 5

5 / 1 = 5

2 / 2 = 1

Correct average:

(5 + 5 + 1) / 3

= 3.67

After DISTINCT:

(5 + 1) / 2

= 3.00

Every valid record must contribute independently.

## Common Incorrect Approach 11: Using SUM() Alone

```sql
sum(if(rating < 3, 1, 0))
```

This calculates the number of poor queries,
not their percentage.

The result must be divided by the total number
of queries and multiplied by 100.

## Common Incorrect Approach 12: Comparing Query Quality
Instead of Rating

```sql
if(rating / position < 3, 1, 0)
```

The poor query condition is defined using
rating alone.

For example:

rating = 5

position = 10

Quality = 0.50

Although the quality is below 3, this is not
a poor query because the rating is 5.

The correct condition is:

```sql
rating < 3
```

## Common Incorrect Approach 13: Averaging Rating Alone

```sql
round(avg(rating), 2)
```

This ignores the position of each query result.

The quality metric depends on both rating
and position.

The individual expression must be:

```sql
rating / position
```

## Logical Query Execution Order

Although the query begins with SELECT,
its logical processing order is:

1. FROM: Access the Queries table.
2. WHERE: Exclude records with NULL query names.
3. GROUP BY: Create one group per query name.
4. Aggregate evaluation:
   - Calculate rating / position for each record.
   - Calculate poor-query indicators.
   - Evaluate AVG() for both expressions.
5. ROUND(): Round both final aggregate values.
6. SELECT: Return query_name, quality and
   poor_query_percentage.

The arithmetic calculations, IF(), AVG() and
ROUND() belong to the aggregate SELECT expressions.

The actual physical execution order may differ
because the optimizer can choose alternative
execution strategies.

## Complexity Analysis

Let:

- N = Total number of records in Queries.
- K = Number of records with non-NULL query names.
- G = Number of distinct non-NULL query names.

### Filtering

Assuming a full table scan:

Time Complexity: O(N)

Each record is examined to determine whether
its query name is NULL.

### Row-Level Calculations

For every remaining record:

- Calculate rating / position.
- Evaluate rating < 3.
- Convert the condition into a numeric value.
- Multiply by 100.

These operations require bounded work per row
for the given numeric column types.

Time Complexity: O(K)

### Hash-Based Aggregation

Assuming efficient hash-based grouping,
the database maintains aggregate states for
each query name.

Expected Time Complexity: O(K)

Auxiliary Space Complexity: O(G)

Each group needs aggregate states such as:

- Sum of individual quality values.
- Count of non-NULL quality values.
- Sum of poor-query indicators.
- Count of indicators.

### Overall Expected Time Complexity

Under an efficient in-memory hash-based
aggregation strategy:

O(N)

### Auxiliary Space Complexity

O(G)

This excludes output storage and database-specific
execution buffers.

### Sort-Based Aggregation

If the database sorts records by query_name
before aggregation:

Sorting Time Complexity: O(K log K)

Aggregation Time Complexity: O(K)

Overall Time Complexity:

O(N + K log K)

The sorting operation may require additional
memory or temporary storage.

Actual performance depends on indexes, available
memory, data distribution, collation, aggregation
strategies and the execution plan.

## Performance Considerations

### 1. Single-Table Aggregation

Both metrics can be calculated from the same table.

No JOIN or additional subquery is required.

The database can maintain both aggregate calculations
while processing the same group of records.

### 2. Index on query_name

For a production workload, an index could be:

```sql
create index idx_queries_name
on Queries(query_name);
```

Depending on the execution plan, this may help
process records in query_name order.

However, the query requires rating and position
for aggregation.

An index on query_name alone may require
additional table-row lookups.

A full table scan may still be preferable.

### 3. Covering Index

A possible covering index is:

```sql
create index idx_queries_metrics
on Queries(query_name, rating, position);
```

This contains all columns needed by the query.

Certain execution plans may calculate the
metrics directly from the index.

However, the index requires additional storage
and introduces write-maintenance overhead.

Its benefit depends on the actual workload.

### 4. Avoid Unnecessary DISTINCT

Duplicate query records are valid.

Using DISTINCT could change both calculated
metrics and introduce additional processing.

### 5. Avoid Multiple Scans

We can calculate both metrics using a single
GROUP BY operation.

Separate queries for quality and poor query
percentage, followed by a JOIN, would introduce
unnecessary logical complexity.

### 6. Do Not Round Intermediate Ratios

The individual rating-to-position ratios should
retain sufficient numerical precision.

ROUND() should be applied to the final aggregate.

### 7. Inspect the Execution Plan

```sql
explain
select query_name,
       round(avg(rating / position), 2) as quality,
       round(avg(if(rating < 3, 1, 0) * 100), 2)
           as poor_query_percentage
from Queries
where query_name is not null
group by query_name;
```

EXPLAIN can help identify:

- Table scans.
- Index scans.
- Estimated rows processed.
- Temporary tables.
- Sorting operations.
- Aggregation strategies.

Index creation and schema modifications are
not necessary for the LeetCode solution itself.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Every rating is below 3 | Poor query percentage is 100.00 |
| Every rating is at least 3 | Poor query percentage is 0.00 |
| Rating is exactly 3 | Not considered poor |
| Rating is 1 | Considered poor |
| Rating is 2 | Considered poor |
| Rating is 5 | Not considered poor |
| Only one record in a group | Percentage is either 0 or 100 |
| Position is 1 | Ratio equals rating |
| Position is 500 | Ratio remains valid |
| Duplicate records exist | Count every record |
| Different records have equal quality | Include every ratio |
| Query name is NULL | Excluded by the original query |
| Queries table is empty | Empty result |
| Quality requires rounding | Round to two decimal places |
| One out of three queries is poor | Percentage is 33.33 |
| All query names are identical | Return one group |

Position values of zero are excluded by
the given problem constraints.

## Interview Follow-up Questions

### 1. Why did you use AVG(rating / position)?

The quality metric is defined as the average
of individual rating-to-position ratios.

Each record's ratio must be calculated before
performing aggregation.

### 2. Is AVG(rating / position) equivalent to
AVG(rating) / AVG(position)?

No.

The average of ratios is generally different
from the ratio of averages.

They can be equal in special cases, such as
when all positions are identical.

### 3. Why did you use IF()?

IF() converts the poor-query condition into
a numerical indicator.

Poor queries become 1 and other queries
become 0.

These values can then be aggregated.

### 4. Why does AVG() of binary indicators
calculate a proportion?

The sum of the binary values equals the
number of successful condition evaluations.

Dividing that sum by the number of values
produces the proportion satisfying the condition.

### 5. Why multiply by 100?

AVG() of binary indicators produces a proportion
between 0 and 1.

Multiplying by 100 converts that proportion
into a percentage.

### 6. Can multiplication by 100 be moved
outside AVG()?

Yes.

Mathematically:

AVG(100 * x) = 100 * AVG(x)

Both formulations produce equivalent results
when sufficient numerical precision is retained.

### 7. Why is the condition rating < 3
instead of rating <= 3?

Only ratings below 3 are classified as poor.

A rating of exactly 3 must not be counted
as a poor query.

### 8. Can CASE WHEN replace IF()?

Yes.

```sql
case
    when rating < 3 then 1
    else 0
end
```

CASE WHEN is standard SQL and provides
better portability.

### 9. Why not use WHERE rating < 3?

WHERE would remove non-poor queries before
aggregation.

This would change the quality calculation
and incorrectly reduce the denominator
of the percentage calculation.

Conditional aggregation allows both types
of records to remain available.

### 10. Can COUNT(IF(rating < 3, 1, 0))
count poor queries?

No.

COUNT() counts all non-NULL values.

Both 1 and 0 are non-NULL.

Use SUM(IF(rating < 3, 1, 0)) or
COUNT(IF(rating < 3, 1, NULL)) instead.

### 11. Why is GROUP BY necessary?

Both metrics must be calculated independently
for every query name.

GROUP BY query_name creates the required groups.

### 12. Why is DISTINCT unnecessary?

The table allows duplicate records, and
every record contributes to the calculations.

Removing duplicates could change both metrics.

### 13. What happens if every query has
a rating of 5?

Every binary poor-query indicator becomes 0.

The poor query percentage is therefore 0.00.

The quality still depends on the positions.

### 14. What happens if every query has
a rating of 1?

Every poor-query indicator becomes 1.

The poor query percentage is 100.00.

Quality still depends on the individual
rating-to-position ratios.

### 15. Why does the query not use NULLIF(position, 0)?

The problem guarantees that position lies
between 1 and 500.

Therefore, division by zero cannot occur
for valid input.

A defensive production expression could be:

```sql
rating / nullif(position, 0)
```

However, this would treat invalid zero-position
records as NULL ratios, which should only be
done when consistent with the business rules.

### 16. Why exclude NULL query names?

The original solution reports named query groups.

GROUP BY would otherwise place all NULL query names
in one additional group.

The official statement does not explicitly
define NULL-name handling, but excluding them
is consistent with published solutions.

### 17. Why are there two AVG() expressions
inside the same SELECT?

Each aggregate calculates a different metric.

The first AVG() calculates quality.

The second AVG() calculates the proportion
or percentage of poor queries.

Both operate independently over the same groups.

### 18. How would you return the total number
of queries and poor queries as well?

```sql
select query_name,
       count(*) as total_queries,
       sum(if(rating < 3, 1, 0)) as poor_queries,
       round(avg(rating / position), 2) as quality,
       round(avg(if(rating < 3, 1, 0)) * 100, 2)
           as poor_query_percentage
from Queries
where query_name is not null
group by query_name;
```

This exposes the numerator and denominator
of the poor query percentage.

### 19. How would you find query names having
more than 50 percent poor queries?

```sql
select query_name,
       round(avg(rating / position), 2) as quality,
       round(avg(if(rating < 3, 1, 0)) * 100, 2)
           as poor_query_percentage
from Queries
where query_name is not null
group by query_name
having avg(if(rating < 3, 1, 0)) > 0.5;
```

HAVING filters aggregated groups.

The condition uses the unrounded proportion
to preserve the exact threshold.

### 20. How would you find query names with
quality greater than 2?

```sql
select query_name,
       round(avg(rating / position), 2) as quality
from Queries
where query_name is not null
group by query_name
having avg(rating / position) > 2;
```

The condition depends on an aggregate
and therefore belongs in HAVING.

### 21. How would you find the query name
with the highest quality?

```sql
select query_name,
       round(avg(rating / position), 2) as quality
from Queries
where query_name is not null
group by query_name
order by avg(rating / position) desc,
         query_name asc
limit 1;
```

The unrounded quality determines the ranking.

The query name provides deterministic
tie-breaking under the applicable collation.

### 22. How would you calculate the percentage
of good queries?

If good queries are defined as ratings
of 3 or above:

```sql
select query_name,
       round(
           avg(if(rating >= 3, 1, 0)) * 100,
           2
       ) as good_query_percentage
from Queries
where query_name is not null
group by query_name;
```

This reverses the poor-query condition.

### 23. Is the good query percentage always
100 minus the poor query percentage?

Before rounding, yes, when every rating is
classified into exactly one of the two categories.

Independently rounding both percentages can
occasionally produce a small rounding difference.

If nullable ratings are allowed, the treatment
of NULL must also be defined.

### 24. How would you calculate the overall
poor query percentage?

```sql
select round(
           avg(if(rating < 3, 1, 0)) * 100,
           2
       ) as overall_poor_query_percentage
from Queries
where query_name is not null;
```

This calculates a single percentage across
all included records.

Unlike the original query, it does not group
by query name.

If no records qualify, AVG() returns NULL.

### 25. Is the average of individual poor query
percentages equal to the overall poor percentage?

Not necessarily.

Consider:

Query A:

- Total records: 2
- Poor records: 2
- Poor percentage: 100%

Query B:

- Total records: 8
- Poor records: 2
- Poor percentage: 25%

Average of Group Percentages:

(100 + 25) / 2 = 62.50%

Overall Poor Query Percentage:

(2 + 2) / (2 + 8) * 100

= 40.00%

The first calculation gives equal importance
to query names.

The second gives equal importance to records.

They represent different analytical metrics.

### 26. How would you calculate the quality
of each individual record without aggregation?

```sql
select query_name,
       result,
       rating,
       position,
       rating / position as individual_quality
from Queries
where query_name is not null;
```

This preserves individual records.

GROUP BY is unnecessary because no group-level
summary is being calculated.

### 27. How would you return individual records
along with their query group's average quality?

```sql
select query_name,
       result,
       rating,
       position,
       round(rating / position, 2)
           as individual_quality,
       round(
           avg(rating / position) over (
               partition by query_name
           ),
           2
       ) as group_quality
from Queries
where query_name is not null;
```

The window function calculates a group-level
average while preserving individual rows.

This requires a MySQL version supporting
window functions, such as MySQL 8.0 or later.

### 28. What is the difference between GROUP BY
and PARTITION BY?

GROUP BY collapses rows into aggregate groups.

PARTITION BY within a window function defines
groups for window calculations without collapsing
the original rows.

The original problem requires one summary row
per query name, so GROUP BY is more appropriate.

### 29. How would you calculate quality only
for good queries while retaining the poor percentage?

```sql
select query_name,
       round(
           avg(
               case
                   when rating >= 3
                   then rating / position
               end
           ),
           2
       ) as good_query_quality,
       round(
           avg(if(rating < 3, 1, 0)) * 100,
           2
       ) as poor_query_percentage
from Queries
where query_name is not null
group by query_name;
```

The first AVG() ignores NULL values produced
for poor queries.

The second AVG() still uses every record.

If a group contains no good queries,
good_query_quality returns NULL.

This is a hypothetical extension of the
original problem.

### 30. How would you optimize the query
for millions of records?

Possible approaches include:

- Calculating both metrics in one aggregation.
- Evaluating an index on query_name.
- Considering an appropriate covering index.
- Avoiding unnecessary DISTINCT operations.
- Maintaining pre-aggregated query statistics
  for frequently accessed reports.
- Inspecting actual execution plans.

The best approach depends on data distribution,
query frequency, available memory and workload.

## Relationship With Previous Problems

### 1934. Confirmation Rate

Used:

```sql
avg(if(action = 'confirmed', 1, 0))
```

This calculates a success proportion.

The current problem uses the same binary
aggregation technique to calculate a percentage.

### 1633. Percentage of Users Attended a Contest

Used:

```sql
count(participants) * 100 / total_users
```

Both problems require percentages.

However, the contest problem uses a global
denominator obtained from another table.

The current problem uses a separate denominator
for every query group.

### 1251. Average Selling Price

Used a weighted average:

```sql
sum(price * units) / sum(units)
```

The current problem instead calculates an
arithmetic average of individual ratios:

```sql
avg(rating / position)
```

This illustrates why choosing the correct
aggregation formula is essential.

### 1075. Project Employees I

Used:

```sql
avg(experience_years)
```

Both problems calculate arithmetic means.

The difference is that the current problem
calculates AVG() over an expression rather
than directly over a column.

## Key Takeaways

- Aggregate functions can operate on expressions.
- AVG(rating / position) calculates an average of ratios.
- Average of ratios and ratio of averages are different.
- IF() converts conditions into numerical values.
- CASE WHEN provides portable conditional expressions.
- Conditional aggregation calculates metrics without
  removing other records from the group.
- AVG() of binary indicators calculates a proportion.
- Multiplication by 100 converts a proportion
  into a percentage.
- AVG(100 * x) and 100 * AVG(x) are mathematically
  equivalent under sufficient numerical precision.
- COUNT(column) ignores NULL values.
- COUNT() counts zero as a non-NULL value.
- SUM() can count successful binary indicators.
- AVG() ignores NULL values.
- CASE without ELSE returns NULL when no condition matches.
- ELSE 0 is important when calculating binary averages.
- WHERE filters individual records before aggregation.
- HAVING filters aggregated groups.
- GROUP BY calculates metrics independently for each group.
- Multiple aggregate expressions can use the same group.
- ROUND() should be applied to the final result.
- MySQL / supports fractional division.
- DIV performs integer division.
- Duplicate query records must contribute independently.
- GROUP BY places NULL grouping values into one group.
- Global percentages and averages of group percentages
  can represent different analytical metrics.
- Window functions preserve individual rows.
- Composite covering indexes may reduce table lookups.
- SQL performance depends on the physical execution plan.
