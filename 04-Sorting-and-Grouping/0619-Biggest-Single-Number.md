# 619. Biggest Single Number

## Problem Link

[LeetCode - Biggest Single Number](https://leetcode.com/problems/biggest-single-number/)

**Difficulty:** Easy

**SQL Concepts:** GROUP BY, HAVING, COUNT(), MAX(), Nested Aggregation, Derived Tables, Subqueries, CTEs, Window Functions, NULL Handling, Frequency Counting, Scalar Subqueries

## Problem Understanding

We are given the following table:

### MyNumbers

| Column | Data Type |
|--------|-----------|
| num    | int       |

- The table does not have a primary key.
- Duplicate numbers are allowed.
- Each record contains an integer.

A single number is a number that occurs exactly
once in the entire table.

We need to identify the largest number among
all numbers that occur exactly once.

If no such number exists, return NULL.

The output must contain a single column:

- num

The result must contain exactly one row.

## Intuition

The MyNumbers table may contain repeated numbers.

Before finding the largest number, we must identify
which numbers appear exactly once.

For example, suppose the table contains:

2, 2, 4, 5, 7, 9, 9

The largest number in the table is 9.

However, 9 appears twice and is therefore invalid.

The numbers occurring exactly once are:

4, 5, 7

Among these numbers, the largest is 7.

Therefore, the problem requires two separate
aggregation stages.

### Stage 1: Frequency Counting

Group the records according to num.

Using COUNT(num), calculate the frequency
of every number.

Apply HAVING COUNT(num) = 1 to retain
only numbers that occur exactly once.

### Stage 2: Find the Maximum

The first query produces all valid single numbers.

We then apply MAX(num) to this intermediate result
to retrieve the largest qualifying number.

An additional advantage of MAX() is that it
returns NULL when its input contains no rows.

Therefore, the original solution automatically
handles the case where no single number exists.

## Observations

- The table allows duplicate numbers.
- There is no primary key.
- A single number must occur exactly once.
- A distinct number is not necessarily a single number.
- DISTINCT removes repetitions but does not check
  how many times a number originally appeared.
- GROUP BY num creates one group per distinct number.
- COUNT(num) calculates the frequency of each number.
- HAVING COUNT(num) = 1 retains single numbers.
- WHERE cannot directly filter aggregate frequencies
  at the same query level.
- MAX() must be applied after frequency filtering.
- The largest number in the original table may be invalid.
- A derived table separates the two aggregation stages.
- MAX() returns NULL when its input is empty.
- ORDER BY and LIMIT alone do not guarantee a NULL row
  when no qualifying number exists.
- Negative numbers can also be valid single numbers.
- Zero can be a valid answer.
- Replacing NULL with zero would violate the requirement.
- No JOIN or window function is necessary.

## Approach

1. Access the MyNumbers table.
2. Group records according to num.
3. Calculate the frequency of each number using COUNT(num).
4. Apply HAVING COUNT(num) = 1.
5. Retain only numbers that appear exactly once.
6. Store the intermediate result in a derived table
   named new_table.
7. Apply MAX(num) to the derived table.
8. Assign the alias num to the maximum value.
9. Return the largest qualifying number.
10. If the derived table is empty, MAX() returns NULL.

## Dry Run

### Example 1: Single Numbers Exist

### Input: MyNumbers

| num |
|-----|
| 12  |
| 5   |
| 12  |
| 8   |
| 3   |
| 5   |
| 15  |
| 15  |
| 10  |
| -2  |
| 0   |
| 0   |

There are 12 records.

This example includes:

- Repeated numbers.
- Multiple single numbers.
- Negative numbers.
- Zero.
- A largest overall number that occurs multiple times.

### Step 1: Apply GROUP BY

```sql
group by num
```

Group all identical numbers together.

| num | Grouped Values |
|-----|----------------|
| -2  | -2             |
| 0   | 0, 0           |
| 3   | 3              |
| 5   | 5, 5           |
| 8   | 8              |
| 10  | 10             |
| 12  | 12, 12         |
| 15  | 15, 15         |

There are eight distinct number groups.

### Step 2: Apply COUNT(num)

Calculate the frequency of each number.

| num | Frequency |
|-----|-----------|
| -2  | 1         |
| 0   | 2         |
| 3   | 1         |
| 5   | 2         |
| 8   | 1         |
| 10  | 1         |
| 12  | 2         |
| 15  | 2         |

### Step 3: Apply HAVING

```sql
having count(num) = 1
```

Evaluate the frequency condition independently
for each group.

| num | Frequency | Qualifies? |
|-----|-----------|------------|
| -2  | 1         | Yes        |
| 0   | 2         | No         |
| 3   | 1         | Yes        |
| 5   | 2         | No         |
| 8   | 1         | Yes        |
| 10  | 1         | Yes        |
| 12  | 2         | No         |
| 15  | 2         | No         |

### Step 4: Generate the Derived Table

The inner query is:

```sql
select num
from Mynumbers
group by num
having count(num) = 1
```

Its result becomes new_table.

| num |
|-----|
| -2  |
| 3   |
| 8   |
| 10  |

Only numbers occurring exactly once remain.

### Step 5: Apply MAX()

The outer query calculates:

MAX(-2, 3, 8, 10)

= 10

Although 15 is the largest number in the original
table, it occurs twice and has already been removed.

### Final Output

| num |
|-----|
| 10  |

## Dry Run 2: No Single Number Exists

### Input: MyNumbers

| num |
|-----|
| 2   |
| 2   |
| 5   |
| 5   |
| 8   |
| 8   |
| 8   |

### Step 1: Calculate Frequencies

| num | Frequency |
|-----|-----------|
| 2   | 2         |
| 5   | 2         |
| 8   | 3         |

### Step 2: Apply HAVING

```sql
having count(num) = 1
```

None of the groups satisfy the condition.

The derived table contains zero rows.

### Step 3: Apply MAX()

```sql
select max(num)
from new_table;
```

MAX() receives no input values.

It returns NULL.

### Final Output

| num  |
|------|
| NULL |

Notice that the final output is not an empty table.

It contains exactly one row with a NULL value.

This is an important reason why the original
solution is correct.

## Dry Run 3: All Numbers Are Negative

### Input

| num |
|-----|
| -10 |
| -5  |
| -5  |
| -3  |
| -1  |
| -1  |

### Frequency Table

| num | Frequency |
|-----|-----------|
| -10 | 1         |
| -5  | 2         |
| -3  | 1         |
| -1  | 2         |

Single numbers:

-10, -3

Maximum:

MAX(-10, -3) = -3

### Final Output

| num |
|-----|
| -3  |

This demonstrates why initializing a hypothetical
maximum to zero would be incorrect.

MAX() handles negative numbers automatically.

## SQL Solution

```sql
# Write your MySQL query statement below

-- Find the largest number among all qualifying single numbers
select max(num) as num from
(

    -- Retrieve numbers appearing exactly once
    select num
    from Mynumbers

    -- Create one group for every distinct number
    group by num

    -- Retain only groups containing exactly one occurrence
    having count(num) =1

) as new_table
```

The original SQL logic has been preserved.

The official table name is MyNumbers.

Using that exact capitalization is preferable
when working with MySQL installations where
table names are case-sensitive.

## Important Concept 1: Frequency Counting in SQL

Frequency counting determines how many times
each value occurs in a dataset.

The general pattern is:

```sql
select column_name,
       count(*) as frequency
from table_name
group by column_name;
```

For this problem:

```sql
select num,
       count(num) as frequency
from MyNumbers
group by num;
```

Consider the following values:

2, 2, 3, 5, 5, 5, 7

The output is:

| num | frequency |
|-----|-----------|
| 2   | 2         |
| 3   | 1         |
| 5   | 3         |
| 7   | 1         |

This is conceptually similar to using a hash map
in competitive programming.

### C++ Equivalent

```cpp
unordered_map<int, int> frequency;

for (int num : nums) {
    frequency[num]++;
}
```

Each number acts as a key.

Its corresponding frequency acts as the value.

SQL GROUP BY with COUNT() performs the same
logical frequency-counting operation.

The database may use hashing, sorting or
index-based processing internally.

### Real-World Applications

- Finding duplicate email addresses.
- Counting purchases of each product.
- Identifying repeated transaction IDs.
- Detecting duplicate account records.
- Finding users who performed an action once.
- Calculating word frequencies.
- Identifying non-repeated events.

## Important Concept 2: DISTINCT vs Single Occurrence

This is one of the most important concepts
in the problem.

Consider:

2, 2, 4, 7, 7, 9

### SELECT DISTINCT

```sql
select distinct num
from MyNumbers;
```

Result:

2, 4, 7, 9

DISTINCT retains one representative of each
different value.

It does not check the original frequency.

### GROUP BY With HAVING

```sql
select num
from MyNumbers
group by num
having count(*) = 1;
```

Result:

4, 9

Only values that originally occurred exactly
once are retained.

### Comparison

| Operation | Result |
|-----------|--------|
| Original values | 2, 2, 4, 7, 7, 9 |
| DISTINCT | 2, 4, 7, 9 |
| Frequency = 1 | 4, 9 |
| Frequency > 1 | 2, 7 |

DISTINCT and frequency-based filtering solve
different problems.

A value can be distinct in the result while
having appeared many times in the original table.

## Important Concept 3: GROUP BY

GROUP BY creates a separate group for
every distinct grouping value.

In this problem:

```sql
group by num
```

creates one group per number.

For input:

4, 4, 4, 7, 9, 9

The groups are:

4 -> 4, 4, 4

7 -> 7

9 -> 9, 9

COUNT() can then calculate the frequency
within each group.

Without GROUP BY, COUNT() would calculate
the total number of records across the table.

## Important Concept 4: COUNT(num) vs COUNT(*)

COUNT() supports several forms.

| Expression | Description |
|------------|-------------|
| COUNT(*) | Counts every row |
| COUNT(1) | Counts every row |
| COUNT(num) | Counts non-NULL num values |
| COUNT(DISTINCT num) | Counts unique non-NULL numbers |

The original problem describes each record
as containing an integer.

For these inputs:

COUNT(num) and COUNT(*) are equivalent
within every number group.

### Hypothetical NULL Example

Suppose a nullable table contains:

5, 5, 8, NULL, NULL

Then:

COUNT(*) = 5

COUNT(num) = 3

COUNT(DISTINCT num) = 2

After grouping by num:

| num  | COUNT(*) | COUNT(num) |
|------|----------|------------|
| 5    | 2        | 2          |
| 8    | 1        | 1          |
| NULL | 2        | 0          |

COUNT(num) ignores NULL values.

COUNT(*) counts records regardless of
whether the num column contains NULL.

## Important Concept 5: HAVING

HAVING filters aggregate groups.

The original solution uses:

```sql
having count(num) = 1
```

This condition is evaluated after grouping.

Depending on the required frequency,
different conditions can be used.

| Requirement | HAVING Condition |
|-------------|------------------|
| Appears exactly once | COUNT(*) = 1 |
| Appears more than once | COUNT(*) > 1 |
| Appears exactly twice | COUNT(*) = 2 |
| Appears at least three times | COUNT(*) >= 3 |
| Appears fewer than five times | COUNT(*) < 5 |

The current problem requires exactly one occurrence.

Using COUNT(*) > 1 would identify repeated
numbers instead of single numbers.

## Important Concept 6: MAX()

MAX() is an aggregate function that returns
the largest non-NULL value in its input.

### Syntax

```sql
MAX(expression)
```

### Positive Numbers

MAX(2, 5, 9) = 9

### Negative Numbers

MAX(-10, -5, -3) = -3

### Mixed Numbers

MAX(-5, 0, 10) = 10

### NULL Values

For the values:

2, NULL, 8

MAX() returns 8.

MAX() ignores NULL values.

If every input value is NULL, MAX() returns NULL.

If there are no input records, an ungrouped
MAX() aggregate also returns NULL.

This behavior is essential to the original solution.

## Important Concept 7: Empty Result vs NULL Result

An empty result and a result containing NULL
are not the same thing.

### Empty Result

The query returns zero rows.

### NULL Result

The query returns one row whose value is NULL.

For example:

| num  |
|------|
| NULL |

The problem specifically requires the second case
when no qualifying number exists.

Consider:

```sql
select num
from MyNumbers
group by num
having count(*) = 1
order by num desc
limit 1;
```

If no single numbers exist, this query
returns zero rows.

Therefore, it does not completely satisfy
the problem requirement.

The original query uses MAX() over the
filtered derived table.

An ungrouped aggregate query returns one
aggregate row even when its input is empty.

Consequently, the required NULL result
is produced automatically.

## Important Concept 8: Aggregate Functions on Empty Input

Consider an empty table containing a numeric column.

| Aggregate Function | Result |
|--------------------|--------|
| COUNT(*) | 0 |
| COUNT(num) | 0 |
| COUNT(DISTINCT num) | 0 |
| SUM(num) | NULL |
| AVG(num) | NULL |
| MIN(num) | NULL |
| MAX(num) | NULL |

COUNT() returns zero because there are
no qualifying records to count.

Other common aggregates return NULL
when there are no non-NULL input values.

These results apply to an ungrouped
aggregate query.

If GROUP BY is used and no groups exist,
the query may return zero rows instead.

## Important Concept 9: Nested Aggregation

Nested aggregation means performing aggregate
calculations across different query levels.

The original solution contains two stages.

### Inner Aggregation

```sql
select num
from MyNumbers
group by num
having count(num) = 1
```

This calculates number-level frequencies
and filters the groups.

### Outer Aggregation

```sql
select max(num)
from new_table;
```

This calculates a single maximum across
the qualifying number groups.

The data transformation is:

```text
Original Number Records
          |
          v
   GROUP BY num
          |
          v
    COUNT(num)
          |
          v
 HAVING COUNT(num) = 1
          |
          v
     Single Numbers
          |
          v
       MAX(num)
          |
          v
 Largest Single Number
```

Each aggregation stage operates at a different
level of data granularity.

## Important Concept 10: Why Two Query Levels Are Needed

An ordinary aggregate cannot generally be
nested directly inside another ordinary aggregate
at the same query level in MySQL.

For example:

```sql
select max(count(num))
from MyNumbers
group by num;
```

This is invalid aggregate nesting.

It also expresses a different calculation:
the largest frequency rather than the largest
number occurring once.

Similarly, placing COUNT() inside a CASE expression
that is itself passed directly to MAX() at the same
aggregation level is not the appropriate solution.

The correct technique is to separate the calculations
using a derived table or CTE.

## Important Concept 11: Derived Tables

A derived table is a subquery appearing
inside the FROM clause.

General syntax:

```sql
select ...
from (
    select ...
    from table_name
) as derived_table;
```

The original query uses:

```sql
from (
    select num
    from MyNumbers
    group by num
    having count(num) = 1
) as new_table
```

The inner query produces a logical intermediate
dataset containing single numbers.

The outer query treats that result as its input.

A derived table is not necessarily stored
as a physical temporary table.

The database optimizer determines how
the query is executed.

## Important Concept 12: Scalar Subqueries

A scalar subquery produces a single value.

If a scalar subquery produces no rows,
its value is NULL.

If it produces multiple rows, it generally
causes an error when used in a scalar context.

This behavior provides another way to
solve the original problem.

```sql
select (
    select num
    from MyNumbers
    group by num
    having count(*) = 1
    order by num desc
    limit 1
) as num;
```

The inner query retrieves the largest
qualifying number.

LIMIT 1 ensures that it returns at most one row.

If no qualifying number exists, the scalar
subquery evaluates to NULL.

The outer SELECT still returns one row.

## Important Concept 13: MAX() vs ORDER BY and LIMIT

Both techniques can identify the largest value.

### MAX()

```sql
select max(num)
from MyNumbers;
```

### ORDER BY and LIMIT

```sql
select num
from MyNumbers
order by num desc
limit 1;
```

However, their behavior differs.

| Feature | MAX() | ORDER BY + LIMIT 1 |
|---------|-------|--------------------|
| Returns largest value | Yes | Yes |
| Empty input | One NULL row | Zero rows |
| Retrieves associated row details | Not automatically | Yes, with selected columns |
| Requires explicit ordering | No | Yes |
| Returns a single aggregate value | Yes | No |

For this problem, MAX() is particularly suitable
because the output must contain NULL when
no qualifying number exists.

Neither technique is universally faster.

Both may benefit from suitable indexes
and optimizer strategies.

## Important Concept 14: Data Granularity

The query operates across three logical levels.

### Original Table

One row represents one occurrence of a number.

### Inner Query

One row represents one number that occurs exactly once.

### Outer Query

One row represents the largest qualifying number.

Understanding these levels helps determine
where each aggregate belongs.

This is especially important in SQL interviews
involving multiple aggregation stages.

## Alternative Approach 1: COUNT(*) Instead of COUNT(num)

```sql
select max(num) as num
from (
    select num
    from MyNumbers
    group by num
    having count(*) = 1
) as single_numbers;
```

This is equivalent to the original solution
for the stated integer inputs.

COUNT(*) directly measures the number of
records within each group.

The original COUNT(num) approach is also correct.

## Alternative Approach 2: Common Table Expression

```sql
with single_numbers as (
    select num
    from MyNumbers
    group by num
    having count(*) = 1
)
select max(num) as num
from single_numbers;
```

### Explanation

The CTE creates a logical intermediate
result containing all single numbers.

The outer query calculates their maximum.

This separates the two aggregation stages
and improves readability.

MySQL 8.0 and later supports CTEs.

A CTE is not inherently faster than
an equivalent derived table.

## Alternative Approach 3: Scalar Subquery With LIMIT

```sql
select (
    select num
    from MyNumbers
    group by num
    having count(*) = 1
    order by num desc
    limit 1
) as num;
```

### How It Works

1. Group numbers.
2. Retain groups containing exactly one occurrence.
3. Sort qualifying numbers in descending order.
4. Retrieve the first number.
5. Return NULL through the scalar subquery
   if no qualifying number exists.

### Important Observation

The outer SELECT is necessary.

Without it, an empty inner result would
produce zero output rows rather than one NULL row.

## Alternative Approach 4: Window Function

```sql
with number_frequency as (
    select num,
           count(*) over (
               partition by num
           ) as frequency
    from MyNumbers
)
select max(num) as num
from number_frequency
where frequency = 1;
```

### How It Works

COUNT(*) OVER(PARTITION BY num) calculates
the frequency of every number while preserving
the original rows.

For the values:

2, 2, 5, 8, 8, 10

The intermediate result is:

| num | frequency |
|-----|-----------|
| 2   | 2         |
| 2   | 2         |
| 5   | 1         |
| 8   | 2         |
| 8   | 2         |
| 10  | 1         |

The WHERE clause retains:

5, 10

MAX() returns:

10

Unlike GROUP BY, window functions
preserve individual records.

However, preserving those records is unnecessary
for the original problem.

## Alternative Approach 5: Conditional Aggregation

```sql
with number_frequency as (
    select num,
           count(*) as frequency
    from MyNumbers
    group by num
)
select max(
           case
               when frequency = 1 then num
           end
       ) as num
from number_frequency;
```

### Explanation

First, calculate the frequency of every number.

Then, use CASE WHEN to return the number
only if its frequency equals one.

Repeated numbers become NULL.

MAX() ignores those NULL values.

### Example

| num | frequency | CASE Result |
|-----|-----------|-------------|
| 2   | 2         | NULL        |
| 5   | 1         | 5           |
| 8   | 2         | NULL        |
| 10  | 1         | 10          |

MAX(NULL, 5, NULL, 10) = 10

If every number is repeated, every CASE
result becomes NULL.

MAX() then returns NULL.

### Why ELSE 0 Would Be Incorrect

Suppose the only single numbers are:

-10, -3

If repeated numbers contribute zero:

MAX(-10, -3, 0) = 0

However, zero may not be a qualifying number.

Therefore, non-qualifying records should
be represented using NULL, not zero.

## Alternative Approach 6: Correlated Subquery

```sql
select max(m.num) as num
from MyNumbers m
where (
    select count(*)
    from MyNumbers m2
    where m2.num = m.num
) = 1;
```

### How It Works

For every candidate number, the inner query
counts how many times that number occurs.

The outer WHERE condition retains numbers
with a frequency of one.

MAX() then retrieves the largest valid number.

The inner query references m.num from
the outer query.

Therefore, this is a correlated subquery.

Without appropriate indexes or optimizer
transformations, repeated frequency calculations
may become expensive.

The original grouped approach is simpler.

## Alternative Approach 7: NOT IN

```sql
select max(num) as num
from MyNumbers
where num not in (
    select num
    from MyNumbers
    group by num
    having count(*) > 1
);
```

### Intuition

Instead of directly finding single numbers,
identify every repeated number.

Exclude those repeated numbers from
the original table.

The remaining numbers occur exactly once.

MAX() retrieves the largest remaining value.

This is correct for the stated integer inputs.

### NULL-Related Limitation

If the subquery could return NULL,
NOT IN may produce UNKNOWN rather than TRUE
for otherwise qualifying values.

For nullable production data, appropriate
NULL handling would be necessary.

The original GROUP BY and HAVING approach
avoids this particular NOT IN complication.

## Comparison of Approaches

| Approach | Handles No Single Numbers | Main Advantage |
|----------|---------------------------|----------------|
| Original MAX() + derived table | Yes | Direct and concise |
| COUNT(*) + MAX() | Yes | Explicit row-frequency counting |
| CTE | Yes | Readable processing stages |
| Scalar subquery + LIMIT | Yes | Demonstrates scalar NULL behavior |
| Window function | Yes | Preserves original records |
| Conditional aggregation | Yes | Demonstrates CASE with MAX() |
| Correlated subquery | Yes | Explicit per-number frequency check |
| NOT IN | Yes, for stated inputs | Excludes repeated numbers |
| ORDER BY + LIMIT alone | No | Returns zero rows on empty input |

The original approach is appropriate because
it directly expresses both required operations.

No additional JOIN, window function or
NULL-replacement function is necessary.

## Common Incorrect Approach 1: MAX() Without Filtering

```sql
select max(num) as num
from MyNumbers;
```

This returns the largest number in the
entire table.

However, that number may occur multiple times.

Using the dry-run example:

Largest overall number = 15

Largest single number = 10

Frequency filtering must happen before
the maximum calculation.

## Common Incorrect Approach 2: Using DISTINCT

```sql
select max(distinct num) as num
from MyNumbers;
```

DISTINCT removes duplicate input values
but does not exclude values that originally
occurred multiple times.

For example:

2, 5, 9, 9

MAX(DISTINCT num) = 9

Correct answer = 5

MAX(DISTINCT num) is logically equivalent
to MAX(num) for finding the maximum value.

It does not solve the frequency requirement.

## Common Incorrect Approach 3: Using COUNT(DISTINCT num)

```sql
select num
from MyNumbers
group by num
having count(distinct num) = 1;
```

Every non-NULL num group already contains
only one distinct number.

Therefore, COUNT(DISTINCT num) returns 1
regardless of how often that number occurs.

For a group:

7, 7, 7

COUNT(num) = 3

COUNT(DISTINCT num) = 1

The incorrect condition would retain 7.

The required condition is:

```sql
having count(num) = 1
```

## Common Incorrect Approach 4: Using WHERE With COUNT()

```sql
select num
from MyNumbers
where count(num) = 1
group by num;
```

WHERE is logically evaluated before
GROUP BY and aggregate calculations.

The frequency has not yet been calculated
at that query stage.

The condition belongs in HAVING.

## Common Incorrect Approach 5: Using ORDER BY and LIMIT Alone

```sql
select num
from MyNumbers
group by num
having count(*) = 1
order by num desc
limit 1;
```

This works when at least one single number exists.

However, when every number is repeated,
the result contains zero rows.

The required output is one NULL row.

Use MAX() or wrap the query inside
a scalar subquery.

## Common Incorrect Approach 6: Missing Outer MAX()

```sql
select num
from MyNumbers
group by num
having count(*) = 1;
```

This retrieves every single number.

The problem requires only the largest one.

For example:

Single numbers = 3, 5, 8

Required result = 8

An additional maximum calculation is necessary.

## Common Incorrect Approach 7: Using COUNT() > 1

```sql
having count(*) > 1
```

This identifies repeated numbers rather
than numbers occurring exactly once.

The condition reverses the problem requirement.

## Common Incorrect Approach 8: Returning Zero Instead of NULL

```sql
select coalesce(max(num), 0) as num
from (
    select num
    from MyNumbers
    group by num
    having count(*) = 1
) as single_numbers;
```

COALESCE() replaces NULL with zero.

However, the problem explicitly requires NULL
when no valid single number exists.

Zero may itself be a valid single number.

Therefore, replacing NULL with zero
loses meaningful information.

## Common Incorrect Approach 9: Using MAX() Within Each Group

```sql
select max(num) as num
from MyNumbers
group by num
having count(*) = 1;
```

Every qualifying group contains one number.

MAX(num) therefore returns that group's number.

The query still returns multiple rows
when several single numbers exist.

The final MAX() must operate across
all qualifying groups.

## Common Incorrect Approach 10: Using SUM() Instead of MAX()

```sql
select sum(num) as num
from (
    select num
    from MyNumbers
    group by num
    having count(*) = 1
) as single_numbers;
```

This calculates the sum of all single numbers.

For single numbers:

3, 5, 8

SUM() = 16

MAX() = 8

The required operation is maximum, not summation.

## Common Incorrect Approach 11: Filtering Positive Numbers

```sql
where num > 0
```

The problem does not require single numbers
to be positive.

Negative numbers and zero can also qualify.

Such a filter would incorrectly remove
valid candidate values.

## Logical Query Execution Order

The original query contains two logical levels.

### Inner Query

1. FROM:
   Access the MyNumbers table.

2. GROUP BY:
   Create one group per distinct number.

3. Aggregate evaluation:
   Calculate COUNT(num) for every group.

4. HAVING:
   Retain groups with frequency equal to one.

5. SELECT:
   Return the qualifying single numbers.

### Outer Query

1. FROM:
   Access the derived table new_table.

2. Aggregate evaluation:
   Calculate MAX(num) across all qualifying numbers.

3. SELECT:
   Return the result under the alias num.

If no groups qualify, the outer aggregate
returns NULL.

The actual physical execution strategy
may differ due to optimizer decisions.

## Mathematical Proof of Correctness

Let S represent the multiset of input integers.

For every number x, define:

f(x) = Number of occurrences of x in S

A number qualifies as a single number if:

f(x) = 1

Define the set of qualifying numbers:

U = {x belonging to S such that f(x) = 1}

The inner query groups the records by num
and calculates the frequency f(x).

The HAVING condition retains a number
if and only if:

f(x) = 1

Therefore, the derived table contains
exactly the elements of U.

### Case 1: U Is Not Empty

The outer query calculates:

MAX(U)

This returns the largest number
that occurs exactly once.

### Case 2: U Is Empty

The derived table contains no rows.

The outer ungrouped MAX() returns NULL.

This satisfies the required output
when no single number exists.

Therefore, the original query is correct
for every valid input.

## Complexity Analysis

Let:

- N = Total number of input records.
- D = Number of distinct numbers.
- S = Number of numbers occurring exactly once.

The relationships are:

S <= D <= N

### Step 1: Frequency Counting

Assume an efficient hash-based aggregation
strategy is used.

For every number:

1. Locate its frequency entry.
2. Increment its frequency.

Expected Time Complexity:

O(N)

Auxiliary Space Complexity:

O(D)

### Step 2: Apply HAVING

Examine the frequency of every distinct number.

Time Complexity:

O(D)

### Step 3: Find the Maximum

The qualifying numbers are scanned to
find their maximum.

Time Complexity:

O(S)

### Overall Expected Time Complexity

O(N + D + S)

Since S <= D <= N:

O(N)

### Auxiliary Space Complexity

O(D)

This represents the logical frequency map
and intermediate grouping information.

Additional database execution buffers
or temporary storage may be required.

### Sort-Based Aggregation

If the database sorts the numbers first,
equal values become adjacent.

Sorting:

O(N log N)

Frequency counting:

O(N)

Maximum calculation:

O(S)

Overall:

O(N log N)

### Correlated Subquery Approach

Without suitable indexes or optimizer
transformations, the table could be scanned
for every candidate record.

Possible worst-case time:

O(N^2)

These complexity estimates describe possible
algorithmic execution strategies.

Actual SQL performance depends on the
database optimizer, indexes, available memory,
data distribution and aggregation strategy.

## Performance Considerations

### 1. Index on num

The original table has no primary key.

A non-unique index could be considered
for a production workload:

```sql
create index idx_mynumbers_num
on MyNumbers(num);
```

This index may help the database process
equal numbers together.

Under a suitable execution strategy,
it may reduce sorting or grouping work.

However, the query must still determine
the frequency of candidate values.

The index does not automatically guarantee
constant-time execution.

### 2. Avoid a UNIQUE Index

The table intentionally permits repeated numbers.

Creating:

```sql
create unique index idx_unique_num
on MyNumbers(num);
```

would prevent duplicate values and change
the intended data model.

A non-unique index preserves the required
duplicate behavior.

### 3. Avoid Unnecessary Sorting

The original solution calculates MAX()
without explicitly sorting all qualifying numbers.

Conceptually, a maximum can be found
using a single pass.

ORDER BY with LIMIT 1 may require additional
sorting or a top-N selection strategy.

However, the optimizer may also exploit
appropriate indexes.

Actual performance must be verified.

### 4. Avoid Unnecessary Window Functions

The original requirement does not need
individual occurrence records after grouping.

GROUP BY reduces the intermediate dataset
to one row per distinct number.

Window functions preserve all original rows
and may require additional processing.

The direct aggregation approach is easier
to understand and maintain.

### 5. Filter Before the Final Maximum

The inner HAVING condition ensures that
only eligible numbers reach the final MAX().

This is essential for correctness.

It may also reduce the number of values
processed during the outer aggregation.

### 6. Inspect the Execution Plan

```sql
explain
select max(num) as num
from (
    select num
    from MyNumbers
    group by num
    having count(num) = 1
) as new_table;
```

EXPLAIN helps inspect:

- Table scans.
- Index scans.
- Estimated rows examined.
- Grouping strategies.
- Temporary tables.
- Derived-table processing.
- Sorting operations.

EXPLAIN ANALYZE, where supported,
can provide actual execution information.

### 7. Precomputed Frequencies

For a production system that repeatedly
queries frequencies over millions of records,
a summary table could be maintained.

```sql
create table NumberFrequency (
    num int primary key,
    frequency bigint not null
);
```

The reporting query becomes:

```sql
select max(num) as num
from NumberFrequency
where frequency = 1;
```

An index on:

(frequency, num)

may support efficient retrieval of the
largest number having frequency one.

However, this design introduces consistency
and maintenance requirements.

Whenever numbers are inserted or deleted,
their stored frequencies must be updated correctly.

This is a hypothetical production optimization,
not part of the LeetCode requirement.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Every number occurs once | Return the largest number |
| Every number is repeated | Return one NULL row |
| Only one number exists | Return that number |
| Only one distinct number occurs repeatedly | Return NULL |
| Multiple single numbers exist | Return the largest |
| Largest overall number is repeated | Exclude it |
| All qualifying numbers are negative | Return largest negative value |
| Zero is the largest qualifying number | Return zero |
| Zero occurs multiple times | Exclude zero |
| Numbers are unordered | Grouping and MAX() still work |
| Numbers have large frequencies | Process normally |
| Input contains no rows | Return one NULL row |
| Multiple numbers share the same frequency | Evaluate each independently |

## Connection With DSA and Competitive Programming

The same problem can be solved using
a frequency hash map in C++.

### C++ Solution

```cpp
#include <bits/stdc++.h>
using namespace std;

optional<int> biggestSingleNumber(vector<int>& nums) {
    unordered_map<int, int> frequency;

    // Count the frequency of every number
    for (int num : nums) {
        frequency[num]++;
    }

    optional<int> answer;

    // Find the largest number occurring exactly once
    for (const auto& [num, count] : frequency) {
        if (count == 1) {
            if (!answer.has_value() || num > answer.value()) {
                answer = num;
            }
        }
    }

    // Empty optional represents the absence of a valid answer
    return answer;
}
```

This example requires C++17 or later.

### Complexity

Expected Time Complexity: O(N)

Auxiliary Space Complexity: O(D)

Where D is the number of distinct numbers.

Worst-case hash-map performance depends on
hash collisions and implementation behavior.

### SQL vs C++ Mapping

| SQL | C++ Equivalent |
|-----|----------------|
| GROUP BY num | Hash-map keys |
| COUNT(num) | Frequency values |
| HAVING COUNT(num) = 1 | frequency[num] == 1 |
| MAX(num) | Maximum candidate comparison |
| NULL | Empty optional |
| Derived table | Intermediate filtered dataset |

Both approaches follow the same logical pattern:

Count frequencies, filter eligible values,
and calculate the maximum.

### Why XOR Is Not Suitable

A common DSA problem asks for one unique number
when every other number appears exactly twice.

That problem can often be solved using XOR.

However, this SQL problem permits:

- Multiple single numbers.
- Numbers appearing three or more times.
- No single numbers at all.

Therefore, XOR cannot generally identify
the largest single number.

Frequency counting is the appropriate pattern.

## Interview Follow-up Questions

### 1. What is a single number?

A number that occurs exactly once
in the original dataset.

### 2. What is the difference between a distinct
number and a single number?

A distinct number represents a different value.

A single number must have a frequency of exactly one.

For:

2, 2, 5, 7, 7

Distinct numbers:

2, 5, 7

Single numbers:

5

### 3. Why did you use GROUP BY num?

It creates a separate group for every number.

This allows its frequency to be calculated
independently.

### 4. Why did you use HAVING instead of WHERE?

The filtering condition depends on COUNT(),
which is an aggregate function.

HAVING filters groups after aggregation.

### 5. Why is COUNT(num) = 1 necessary?

It ensures that only numbers occurring
exactly once are retained.

### 6. Can COUNT(*) replace COUNT(num)?

Yes, for the stated integer inputs.

COUNT(*) counts rows, whereas COUNT(num)
counts non-NULL values.

### 7. Why not use COUNT(DISTINCT num)?

After grouping by num, every non-NULL group
already contains one distinct number.

COUNT(DISTINCT num) would return one even
for numbers appearing multiple times.

### 8. Why did you use MAX()?

After identifying every single number,
MAX() retrieves the largest among them.

It also returns NULL when no qualifying
number exists.

### 9. What happens when MAX() receives an empty table?

An ungrouped MAX() aggregate returns
one row containing NULL.

### 10. What is the difference between an empty
result and a NULL result?

An empty result contains zero rows.

A NULL result contains a row with a
missing or unknown value.

They are not equivalent.

### 11. Why is a derived table necessary
in the original approach?

It separates frequency calculation and filtering
from the final maximum calculation.

The two stages operate at different
aggregation levels.

### 12. Can a CTE replace the derived table?

Yes.

```sql
with single_numbers as (
    select num
    from MyNumbers
    group by num
    having count(*) = 1
)
select max(num) as num
from single_numbers;
```

### 13. Does a derived table always create
a physical temporary table?

No.

The optimizer determines whether the derived
result is materialized or handled through
another execution strategy.

### 14. Can ORDER BY DESC and LIMIT 1 solve this problem?

It identifies the largest single number
when one exists.

However, it returns zero rows if no number
qualifies.

Wrapping it in a scalar subquery fixes
the empty-result behavior.

### 15. Why does a scalar subquery return NULL
when it produces no rows?

SQL defines an empty scalar subquery
as having a NULL value.

The outer SELECT can still return
one row containing that value.

### 16. Why should we avoid COALESCE(MAX(num), 0)?

The required missing-result value is NULL.

Zero can also be a legitimate answer.

Replacing NULL with zero would make those
two situations indistinguishable.

### 17. Can negative numbers qualify?

Yes.

A negative number is valid if it occurs
exactly once.

MAX() correctly compares negative values.

### 18. What happens if every number occurs once?

Every number qualifies in the inner query.

MAX() returns the largest number
in the original table.

### 19. What happens if every number is repeated?

No group satisfies COUNT(num) = 1.

The derived table is empty.

The outer MAX() returns NULL.

### 20. How would you find all repeated numbers?

```sql
select num
from MyNumbers
group by num
having count(*) > 1;
```

### 21. How would you return each repeated
number along with its frequency?

```sql
select num,
       count(*) as frequency
from MyNumbers
group by num
having count(*) > 1;
```

### 22. How would you find the smallest single number?

```sql
select min(num) as num
from (
    select num
    from MyNumbers
    group by num
    having count(*) = 1
) as single_numbers;
```

Replace MAX() with MIN().

The empty-input behavior remains appropriate.

### 23. How would you find the largest number
that appears exactly twice?

```sql
select max(num) as num
from (
    select num
    from MyNumbers
    group by num
    having count(*) = 2
) as qualifying_numbers;
```

Change the required frequency to two.

### 24. How would you find the largest
repeated number?

```sql
select max(num) as num
from (
    select num
    from MyNumbers
    group by num
    having count(*) > 1
) as repeated_numbers;
```

The maximum is calculated only across
numbers that occur more than once.

### 25. How would you find the total number
of single numbers?

```sql
select count(*) as single_number_count
from (
    select num
    from MyNumbers
    group by num
    having count(*) = 1
) as single_numbers;
```

The outer COUNT(*) returns the number
of qualifying groups.

It returns zero if none qualify.

### 26. How would you calculate the sum
of all single numbers?

```sql
select sum(num) as total
from (
    select num
    from MyNumbers
    group by num
    having count(*) = 1
) as single_numbers;
```

SUM() returns NULL when no qualifying
numbers exist.

COALESCE() could be used if a modified
requirement specified zero instead.

### 27. How would you find the second-largest
single number?

```sql
select (
    select num
    from MyNumbers
    group by num
    having count(*) = 1
    order by num desc
    limit 1 offset 1
) as second_largest;
```

OFFSET 1 skips the largest qualifying number.

LIMIT 1 retrieves the second-largest.

If fewer than two single numbers exist,
the scalar subquery returns NULL.

### 28. How would you find the third-largest
single number using a window function?

```sql
with single_numbers as (
    select num
    from MyNumbers
    group by num
    having count(*) = 1
),
ranked_numbers as (
    select num,
           dense_rank() over (
               order by num desc
           ) as number_rank
    from single_numbers
)
select max(num) as third_largest
from ranked_numbers
where number_rank = 3;
```

The initial grouping ensures that the
qualifying numbers are distinct.

ROW_NUMBER(), RANK() and DENSE_RANK()
would therefore produce equivalent ranks
for these numbers.

The final MAX() ensures a NULL row if
the third-largest number does not exist.

### 29. How would you find the top three
single numbers?

```sql
select num
from MyNumbers
group by num
having count(*) = 1
order by num desc
limit 3;
```

This modified requirement returns up
to three qualifying rows.

It does not require the single-row
NULL behavior of the original problem.

### 30. How would you find the most frequent number?

```sql
select num,
       count(*) as frequency
from MyNumbers
group by num
order by frequency desc, num desc
limit 1;
```

This returns one number having the
highest frequency.

If multiple numbers have equal frequencies,
the largest number is selected.

This is different from finding the
largest single number.

### 31. How would you find every number tied
for the highest frequency?

```sql
with frequencies as (
    select num,
           count(*) as frequency
    from MyNumbers
    group by num
)
select num, frequency
from frequencies
where frequency = (
    select max(frequency)
    from frequencies
);
```

The scalar subquery determines the
largest frequency.

Every number matching that frequency
is retained.

### 32. How would you calculate the smallest and
largest single numbers together?

```sql
select min(num) as smallest_single,
       max(num) as largest_single
from (
    select num
    from MyNumbers
    group by num
    having count(*) = 1
) as single_numbers;
```

Both metrics can be calculated across
the same qualifying dataset.

### 33. How would you return the largest number
that occurs an odd number of times?

```sql
select max(num) as num
from (
    select num
    from MyNumbers
    group by num
    having mod(count(*), 2) = 1
) as qualifying_numbers;
```

MOD() checks whether the occurrence count
is odd.

This includes frequencies such as 1, 3 and 5.

### 34. How would you count single numbers
and repeated distinct numbers together?

```sql
with frequencies as (
    select num,
           count(*) as frequency
    from MyNumbers
    group by num
)
select
    count(
        case when frequency = 1 then 1 end
    ) as single_numbers,

    count(
        case when frequency > 1 then 1 end
    ) as repeated_numbers

from frequencies;
```

The CTE produces one row per distinct number.

Conditional COUNT() calculates how many
numbers belong to each frequency category.

Both counts return zero on empty input.

### 35. How would you calculate the percentage
of distinct numbers occurring exactly once?

```sql
with frequencies as (
    select num,
           count(*) as frequency
    from MyNumbers
    group by num
)
select round(
           avg(
               case
                   when frequency = 1 then 100
                   else 0
               end
           ),
           2
       ) as single_percentage
from frequencies;
```

Every distinct number contributes
one binary percentage indicator.

AVG() is appropriate because the CTE
contains one record per distinct number.

An empty input produces NULL.

### 36. What is the difference between COUNT(*)
and COUNT(DISTINCT num) without GROUP BY?

COUNT(*) calculates the total number
of occurrences.

COUNT(DISTINCT num) calculates the number
of different non-NULL values.

Neither directly calculates the number
of values that occur exactly once.

### 37. Can NOT IN solve the original problem?

Yes, for the stated integer inputs.

The subquery can identify repeated numbers,
and NOT IN can exclude them.

However, nullable subquery results require
careful handling because of SQL's
three-valued logic.

### 38. What index would you recommend?

A non-unique index on num may help
grouping and frequency calculations.

Actual performance should be verified
using the execution plan.

A UNIQUE index would be inappropriate
because duplicates are intentionally allowed.

### 39. Why might a window function be less
appropriate than GROUP BY here?

Window functions preserve individual records.

The original problem only needs aggregated
frequencies and a final maximum.

Preserving all records introduces
unnecessary logical complexity.

### 40. How would you solve this problem
without SQL?

Use a hash map to calculate frequencies.

Iterate over the frequency map and maintain
the maximum among numbers with frequency one.

If no such number exists, represent the
missing result explicitly.

### 41. Can XOR solve this problem?

Not in general.

XOR-based solutions usually depend on
specific frequency constraints.

This problem permits arbitrary repeated
frequencies and multiple single numbers.

Frequency counting is required.

### 42. How would you optimize this problem
for a frequently queried production dataset?

Possible techniques include:

- Non-unique indexes.
- Efficient grouped aggregation.
- Precomputed frequency summaries.
- Incremental frequency maintenance.
- Appropriate covering indexes.
- Execution-plan analysis.

The appropriate design depends on query
frequency, write volume and consistency
requirements.

## Real-World Applications

### 1. Find Duplicate Email Addresses

```sql
select email
from Users
group by email
having count(*) > 1;
```

This identifies repeated email values.

### 2. Find Customers Who Placed Exactly One Order

```sql
select customer_id
from Orders
group by customer_id
having count(*) = 1;
```

This identifies one-time customers.

### 3. Find Products Sold Exactly Once

```sql
select product_id
from Sales
group by product_id
having count(*) = 1;
```

This counts sale records, not necessarily
individual units sold.

### 4. Find the Largest Transaction Amount
That Appears Exactly Once

```sql
select max(amount) as amount
from (
    select amount
    from Transactions
    group by amount
    having count(*) = 1
) as unique_amounts;
```

This follows the same nested aggregation
pattern as the original problem.

### 5. Find Users Who Logged In on Exactly One Day

```sql
select user_id
from Activity
group by user_id
having count(distinct activity_date) = 1;
```

DISTINCT is needed here because users
may produce multiple activity records
during the same day.

## Relationship With Previous Problems

### 596. Classes With at Least 5 Students

Used:

```sql
having count(student) >= 5
```

The current problem uses:

```sql
having count(num) = 1
```

Both filter groups according to aggregate counts.

The current problem introduces an additional
aggregation stage after HAVING.

### 2356. Number of Unique Subjects Taught by Each Teacher

Used:

```sql
count(distinct subject_id)
```

That problem required counting different values.

The current problem requires identifying values
whose original frequency is exactly one.

This illustrates the difference between
distinct counting and frequency counting.

### 1070. Product Sales Analysis III

Used MIN(year) to identify the earliest
selling year of each product.

The current problem uses MAX(num) to
identify the largest qualifying number.

Both demonstrate aggregation followed by
additional query processing.

However, the ordering of the stages differs.

### 1174. Immediate Food Delivery II

Used a derived table to calculate
customer-level minimum dates.

The outer query then calculated
the immediate-order percentage.

The current problem similarly uses
two aggregation levels.

### 550. Game Play Analysis IV

Used a derived table containing calculated
login indicators.

The outer query aggregated those indicators.

Both problems demonstrate why separating
calculation stages into different query
levels can be useful.

### 1729. Find Followers Count

Used:

```sql
group by user_id
```

to count follower relationships per user.

The current problem groups by num
to calculate occurrence frequencies.

Unlike the Followers table, MyNumbers
intentionally permits duplicate records.

### 1141. User Activity for the Past 30 Days I

Used COUNT(DISTINCT user_id) to avoid
counting repeated activity records.

The current problem must retain repetitions
during frequency calculation because they
determine whether a number qualifies.

Removing duplicates too early would
destroy essential information.

### 1251. Average Selling Price

Used IFNULL() to replace a missing
average price with zero.

The current problem explicitly requires NULL
when no valid number exists.

This demonstrates that NULL handling
must follow the business requirement.

NULL should not automatically be replaced
with zero.

## Key Takeaways

- GROUP BY creates independent groups.
- COUNT() can calculate value frequencies.
- A single number occurs exactly once.
- A distinct number is not necessarily a single number.
- DISTINCT does not preserve occurrence-frequency information.
- HAVING filters groups using aggregate conditions.
- WHERE filters individual records before grouping.
- COUNT(DISTINCT num) is inappropriate for checking
  the occurrence frequency inside a num group.
- MAX() retrieves the largest non-NULL value.
- MIN() retrieves the smallest non-NULL value.
- An ungrouped MAX() returns NULL on empty input.
- An empty result and a NULL result are different.
- COUNT() returns zero on empty aggregate input.
- Derived tables separate logical calculation stages.
- CTEs can improve readability.
- Nested aggregation operates across query levels.
- ORDER BY with LIMIT may return zero rows.
- Empty scalar subqueries evaluate to NULL.
- NULL and zero have different meanings.
- Negative numbers can be valid maximum values.
- Conditional MAX() should use NULL for
  excluded candidates when appropriate.
- Window functions preserve individual records.
- GROUP BY collapses records into aggregate groups.
- NOT IN requires careful NULL handling.
- Frequency counting is conceptually similar
  to a hash map in DSA.
- XOR is not suitable for arbitrary occurrence frequencies.
- Non-unique indexes preserve duplicate values.
- UNIQUE indexes change the permitted data model.
- Precomputed frequencies introduce maintenance costs.
- SQL performance depends on the physical execution plan.
