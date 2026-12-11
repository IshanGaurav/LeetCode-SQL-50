# 1633. Percentage of Users Attended a Contest

## Problem Link

[LeetCode - Percentage of Users Attended a Contest](https://leetcode.com/problems/percentage-of-users-attended-a-contest/)

**Difficulty:** Easy

**SQL Concepts:** COUNT(), DISTINCT, ROUND(), GROUP BY, ORDER BY, Scalar Subqueries, Percentage Calculation, Composite Primary Keys, Multi-Column Sorting

## Problem Understanding

We are given two tables:

### Users

| Column    | Data Type |
|-----------|-----------|
| user_id   | int       |
| user_name | varchar   |

- user_id is the primary key.
- Contains information about registered users.

### Register

| Column     | Data Type |
|------------|-----------|
| contest_id | int       |
| user_id    | int       |

- (contest_id, user_id) is the composite primary key.
- Each row represents a user's registration for a contest.
- A user can register for multiple contests.

We need to calculate the percentage of all users
registered for each contest.

Percentage =
(Number of Users Registered for Contest / Total Users) * 100

The result must contain:

- contest_id
- percentage, rounded to two decimal places.

The output must be sorted by:

1. Percentage in descending order.
2. Contest ID in ascending order when percentages are equal.

## Intuition

The Register table contains information about which
users registered for each contest.

The Users table contains the entire population
of registered users.

To calculate the participation percentage for each
contest, we need two quantities:

- Numerator: Number of users registered for that contest.
- Denominator: Total number of users in the Users table.

We can calculate the numerator by grouping the
Register table according to contest_id and applying COUNT().

Since the denominator is the same for every contest,
we can calculate it using a scalar subquery.

Dividing the contest-specific count by the global
user count and multiplying by 100 gives the required
participation percentage.

Finally, ROUND() rounds the percentage to two decimal
places, and ORDER BY provides the required sorting.

## Observations

- The denominator must include all users, not just
  users who participated in contests.
- Each contest requires a separate participation count.
- GROUP BY contest_id creates one group per contest.
- COUNT(DISTINCT user_id) counts unique participants.
- DISTINCT is unnecessary under the composite
  primary key constraint but remains valid.
- The total number of users is constant across all contests.
- A scalar subquery can retrieve this global count.
- Multiplying by 100 converts a ratio into a percentage.
- ROUND(value, 2) rounds the percentage to two decimals.
- ORDER BY can reference the percentage alias.
- Higher participation percentages must appear first.
- Ties must be resolved using ascending contest_id.
- A user may contribute to multiple contest percentages.
- No explicit JOIN is required.
- The sum of all contest percentages may exceed 100.

## Approach

1. Access the Register table.
2. Group the records by contest_id.
3. Count the distinct users registered in each contest.
4. Use a scalar subquery to count all users:

   SELECT COUNT(user_id) FROM Users

5. Multiply the contest-specific count by 100.
6. Divide it by the total number of users.
7. Round the result to two decimal places.
8. Rename the calculated column to percentage.
9. Sort percentages in descending order.
10. Sort contest IDs in ascending order for equal percentages.

## Dry Run

### Example Input: Users

| user_id | user_name |
|---------|-----------|
| 1       | Alice     |
| 2       | Bob       |
| 3       | Charlie   |
| 4       | David     |
| 5       | Emily     |
| 6       | Frank     |

Frank has not registered for any contest.

However, he must still contribute to the denominator
because he is present in the Users table.

### Example Input: Register

| contest_id | user_id |
|------------|---------|
| 101        | 1       |
| 101        | 2       |
| 101        | 3       |
| 101        | 4       |
| 101        | 5       |
| 102        | 1       |
| 102        | 3       |
| 102        | 5       |
| 103        | 2       |
| 103        | 4       |
| 104        | 1       |
| 104        | 2       |
| 104        | 3       |
| 104        | 4       |
| 104        | 5       |
| 105        | 1       |

### Step 1: Calculate Total Users

Execute the scalar subquery:

```sql
select count(user_id)
from users;
```

Result:

| count(user_id) |
|----------------|
| 6              |

Total registered users = 6

This value is used as the denominator for every contest.

### Step 2: Apply GROUP BY

Group registration records according to contest_id.

| contest_id | Registered User IDs |
|------------|---------------------|
| 101        | 1, 2, 3, 4, 5       |
| 102        | 1, 3, 5             |
| 103        | 2, 4                |
| 104        | 1, 2, 3, 4, 5       |
| 105        | 1                   |

### Step 3: Apply COUNT(DISTINCT user_id)

| contest_id | Registered Users |
|------------|------------------|
| 101        | 5                |
| 102        | 3                |
| 103        | 2                |
| 104        | 5                |
| 105        | 1                |

### Step 4: Calculate Percentage

Contest 101:

(5 * 100) / 6 = 83.333333...

Contest 102:

(3 * 100) / 6 = 50.00

Contest 103:

(2 * 100) / 6 = 33.333333...

Contest 104:

(5 * 100) / 6 = 83.333333...

Contest 105:

(1 * 100) / 6 = 16.666666...

### Step 5: Apply ROUND()

| contest_id | Calculated Percentage | Rounded Percentage |
|------------|-----------------------|--------------------|
| 101        | 83.333333...          | 83.33              |
| 102        | 50                    | 50.00              |
| 103        | 33.333333...          | 33.33              |
| 104        | 83.333333...          | 83.33              |
| 105        | 16.666666...          | 16.67              |

### Step 6: Apply ORDER BY

Sort using:

```sql
order by percentage desc, contest_id asc
```

Contests 101 and 104 have identical percentages.

Since contest_id must be sorted in ascending order
when percentages are equal, contest 101 appears first.

### Final Output

| contest_id | percentage |
|------------|------------|
| 101        | 83.33      |
| 104        | 83.33      |
| 102        | 50.00      |
| 103        | 33.33      |
| 105        | 16.67      |

## SQL Solution

```sql
-- Retrieve the contest ID
select contest_id ,

-- Count contest participants, divide by the total number
-- of registered users and convert the result to a percentage
round(count(distinct user_id)*100 / (select count(user_id) from users),2) as percentage

from Register

-- Calculate the participation percentage for each contest
group by contest_id

-- Sort by percentage and resolve ties using contest ID
order by percentage  desc, contest_id asc
```

## Important Concept 1: Percentage Calculation

A percentage expresses a proportion on a scale
from 0 to 100.

Formula:

Percentage = (Part / Whole) * 100

In this problem:

- Part = Number of users registered for a contest.
- Whole = Total number of users.

For example, if 30 out of 50 users register
for a contest:

Percentage = (30 / 50) * 100

= 60%

The SQL expression becomes:

```sql
count(user_id) * 100 /
(select count(user_id) from Users)
```

Multiplying by 100 is necessary because the problem
requires a percentage rather than a fractional rate.

This differs from the earlier Confirmation Rate
problem, where the output was a ratio between 0 and 1.

### Ratio vs Percentage

| Successful Events | Total Events | Ratio | Percentage |
|-------------------|--------------|-------|------------|
| 1                 | 2            | 0.50  | 50.00      |
| 2                 | 3            | 0.67  | 66.67      |
| 3                 | 4            | 0.75  | 75.00      |
| 5                 | 5            | 1.00  | 100.00     |

The ratio and percentage columns are independently
rounded from their original values.

## Important Concept 2: Scalar Subquery

A scalar subquery is a subquery that returns
at most one row containing exactly one column.

It can be used wherever a single scalar value
is expected, subject to SQL syntax restrictions.

### Application in This Problem

```sql
(select count(user_id) from users)
```

COUNT() without GROUP BY returns one aggregate row.

Therefore, this subquery returns a single numeric
value representing the total number of users.

For the dry-run example, that value is 6.

The outer expression can be understood as:

```sql
round(count(distinct user_id) * 100 / 6, 2)
```

The denominator is obtained dynamically from
the database instead of being hardcoded.

### What Happens if a Scalar Subquery Returns Multiple Rows?

MySQL raises an error when a scalar subquery
returns more than one row.

For example:

```sql
select (
    select user_id
    from Users
);
```

If Users contains multiple records, this
subquery cannot provide a single scalar value.

COUNT() avoids this issue because it returns
one aggregate result.

A scalar subquery returning no rows evaluates to NULL.

However, COUNT() without GROUP BY returns a row
containing zero when its input is empty.

## Important Concept 3: Correlated vs Non-Correlated Subqueries

### Non-Correlated Subquery

A non-correlated subquery does not reference
columns from its outer query.

Example:

```sql
select count(user_id)
from Users
```

This query can be evaluated independently.

The original solution uses a non-correlated
scalar subquery.

Its result is logically constant for every contest.

The optimizer may evaluate it once and reuse
the result.

### Correlated Subquery

A correlated subquery references values
from the outer query.

Example:

```sql
select u.user_id,
       (
           select count(*)
           from Register r
           where r.user_id = u.user_id
       ) as contests_registered
from Users u;
```

Here, the inner query depends on u.user_id
from the outer query.

It calculates the number of contests for each user.

### Comparison

| Feature | Non-Correlated | Correlated |
|---------|----------------|------------|
| Depends on outer query | No | Yes |
| Can run independently | Yes | Not as written |
| Result depends on outer row | No | Generally yes |
| Used in original solution | Yes | No |

The physical number of subquery executions depends
on optimizer transformations and the execution plan.

## Important Concept 4: COUNT(*) vs COUNT(column)

| Expression | Description |
|------------|-------------|
| COUNT(*) | Counts every row |
| COUNT(column) | Counts non-NULL values |
| COUNT(DISTINCT column) | Counts unique non-NULL values |
| COUNT(1) | Counts every row |

In the Users table, user_id is a primary key.

Primary key values cannot be NULL.

Therefore:

```sql
select count(user_id)
from Users;
```

is equivalent to:

```sql
select count(*)
from Users;
```

Both return the total number of registered users.

## Important Concept 5: COUNT(DISTINCT user_id)

COUNT(DISTINCT column) counts unique non-NULL
values within a group.

Consider the following hypothetical registrations:

| contest_id | user_id |
|------------|---------|
| 101        | 1       |
| 101        | 1       |
| 101        | 2       |
| 101        | 3       |

COUNT(user_id) = 4

COUNT(DISTINCT user_id) = 3

However, duplicate contest-user combinations
are prevented in the actual problem by the
composite primary key.

Therefore, within each contest:

```sql
count(distinct user_id)
```

is equivalent to:

```sql
count(user_id)
```

and:

```sql
count(*)
```

Your original DISTINCT expression is correct
but unnecessary under the given schema.

## Important Concept 6: Composite Primary Key

The Register table has the composite primary key:

```sql
PRIMARY KEY (contest_id, user_id)
```

The combination of contest_id and user_id
must be unique.

For example:

| contest_id | user_id | Valid |
|------------|---------|-------|
| 101        | 1       | Yes   |
| 101        | 2       | Yes   |
| 102        | 1       | Yes   |

User 1 can register for both contests 101 and 102.

Contest 101 can contain users 1 and 2.

However, inserting another record containing:

(101, 1)

would violate the primary key constraint.

This guarantees that a user cannot appear
more than once within the same contest.

It also explains why COUNT(DISTINCT user_id)
is unnecessary after grouping by contest_id.

## Important Concept 7: GROUP BY

GROUP BY divides records into groups based on
the specified column values.

```sql
group by contest_id
```

This creates one group for every contest
represented in Register.

COUNT() then calculates the number of users
within each contest independently.

Without GROUP BY, the aggregate would calculate
a global registration count instead of separate
contest participation counts.

### Group-Level vs Global Aggregation

The original query combines two aggregation scopes.

Group-level aggregation:

```sql
count(distinct user_id)
```

This changes according to the contest.

Global aggregation:

```sql
(select count(user_id) from Users)
```

This remains constant for all contests.

Combining local aggregates with global aggregates
is a common analytical SQL pattern.

## Important Concept 8: ROUND()

ROUND() rounds a numeric value to a specified
number of decimal places.

### Syntax

```sql
ROUND(number, decimal_places)
```

Examples:

```sql
select round(83.333333, 2);
-- Output: 83.33

select round(16.666666, 2);
-- Output: 16.67
```

Rounding must be performed after calculating
the complete percentage.

Correct:

```sql
round(count(*) * 100 / total_users, 2)
```

Incorrect:

```sql
round(count(*) / total_users, 2) * 100
```

For example:

1 / 6 = 0.166666...

Rounding the ratio first:

ROUND(0.166666..., 2) * 100

= 0.17 * 100

= 17.00

Rounding the final percentage:

ROUND((1 / 6) * 100, 2)

= 16.67

Early rounding can lose useful precision.

## Important Concept 9: Integer Division

MySQL supports fractional division using /.

```sql
select 5 / 2;
-- Output: 2.5000
```

It also supports integer division using DIV.

```sql
select 5 div 2;
-- Output: 2
```

The original query correctly uses /.

In some other database systems, dividing two
integer expressions can produce an integer result.

A common portable technique is to use a decimal
operand or an explicit decimal cast.

For example:

```sql
count(*) * 100.0 / total_users
```

Using 100.0 helps ensure fractional arithmetic
in systems with integer-division behavior.

## Important Concept 10: Column Aliases

The original query assigns an alias:

```sql
as percentage
```

This gives the calculated expression the required
output column name.

An alias does not permanently create or rename
a column in the database.

It applies to the query result.

### Using Aliases in ORDER BY

MySQL allows SELECT aliases to be referenced
inside ORDER BY.

Therefore:

```sql
order by percentage desc
```

is valid.

We do not need to repeat the entire percentage
calculation.

### Using Aliases in WHERE

A SELECT alias generally cannot be referenced
directly inside WHERE at the same query level.

WHERE is logically evaluated before SELECT
assigns output aliases.

For filtering calculated percentages, HAVING
in MySQL or an outer query can be used,
depending on the query structure.

## Important Concept 11: Multi-Column Sorting

The original query uses:

```sql
order by percentage desc, contest_id asc
```

The first sorting column has higher priority.

The second sorting column resolves ties.

### Example

Before sorting:

| contest_id | percentage |
|------------|------------|
| 104        | 83.33      |
| 102        | 50.00      |
| 101        | 83.33      |
| 103        | 33.33      |

After sorting:

| contest_id | percentage |
|------------|------------|
| 101        | 83.33      |
| 104        | 83.33      |
| 102        | 50.00      |
| 103        | 33.33      |

Since contests 101 and 104 have the same
percentage, contest_id determines their
relative ordering.

ASC is the default sorting direction.

Therefore:

```sql
order by percentage desc, contest_id
```

is equivalent to:

```sql
order by percentage desc, contest_id asc
```

Explicitly writing ASC improves clarity.

### Sorting Rounded Percentages

The percentage alias represents the rounded result.

Therefore, the original ORDER BY sorts using the
displayed percentages.

If two different unrounded percentages become
equal after rounding, contest_id resolves the tie.

This matches the required result ordering.

## Important Concept 12: Choosing the Correct Denominator

One of the most important concepts in this problem
is identifying the correct population.

Suppose Users contains six users:

1, 2, 3, 4, 5, 6

Only five users have registered for any contest.

Contest 101 has five registered users.

The correct percentage is:

5 / 6 * 100 = 83.33%

An incorrect denominator would be:

```sql
select count(distinct user_id)
from Register;
```

This counts only users who registered for
at least one contest.

The resulting percentage would be:

5 / 5 * 100 = 100%

This is incorrect because the problem requires
the percentage of all users.

Users who have never registered for a contest
must still contribute to the denominator.

## Important Concept 13: Why Percentages Can Sum to More Than 100

A user can register for multiple contests.

Therefore, contest participation groups are not
necessarily mutually exclusive.

Suppose there are two users and both register
for three contests.

| contest_id | percentage |
|------------|------------|
| 101        | 100.00     |
| 102        | 100.00     |
| 103        | 100.00     |

Total percentage:

100 + 100 + 100 = 300%

This is not an error.

Each contest independently measures participation
relative to the same user population.

Individual percentages cannot exceed 100 when
all registration user IDs belong to Users and
each user registers at most once per contest.

The sum of percentages across overlapping
groups can exceed 100.

## Alternative Approach 1: Remove Unnecessary DISTINCT

```sql
select contest_id,
       round(
           count(*) * 100 /
           (select count(*) from Users),
           2
       ) as percentage
from Register
group by contest_id
order by percentage desc, contest_id asc;
```

### Explanation

The composite primary key ensures that each
contest-user combination is unique.

Therefore, COUNT(*) is sufficient to count
participants in each contest.

The Users table also has a non-NULL primary key,
so COUNT(*) correctly calculates the denominator.

### Advantages

- Shorter query.
- Avoids explicitly requesting duplicate elimination.
- Directly expresses the number of registration records.
- Produces the same result under the problem constraints.

This is the recommended simplified version.

However, the optimizer may already recognize
that DISTINCT is redundant.

A performance improvement is not guaranteed
without inspecting the execution plan.

## Alternative Approach 2: CROSS JOIN With Total Users

```sql
select r.contest_id,
       round(
           count(*) * 100.0 / u.total_users,
           2
       ) as percentage
from Register r
cross join (
    select count(*) as total_users
    from Users
) u
group by r.contest_id, u.total_users
order by percentage desc, r.contest_id asc;
```

### How It Works

First, calculate the total number of users:

| total_users |
|-------------|
| 6           |

The derived table contains exactly one row.

CROSS JOIN attaches this total to every registration.

For example:

| contest_id | user_id | total_users |
|------------|---------|-------------|
| 101        | 1       | 6           |
| 101        | 2       | 6           |
| 102        | 1       | 6           |
| 103        | 2       | 6           |

Since the derived table contains only one row,
the CROSS JOIN does not multiply the number
of registration records.

GROUP BY then calculates contest-specific
participation counts.

This approach explicitly represents the global
denominator as a joined value.

The original scalar subquery is more concise.

## Alternative Approach 3: Common Table Expressions

```sql
with total_users as (
    select count(*) as user_count
    from Users
),
contest_counts as (
    select contest_id,
           count(*) as participant_count
    from Register
    group by contest_id
)
select c.contest_id,
       round(
           c.participant_count * 100.0 /
           u.user_count,
           2
       ) as percentage
from contest_counts c
cross join total_users u
order by percentage desc, c.contest_id asc;
```

### How It Works

The first CTE calculates the global user population.

total_users:

| user_count |
|------------|
| 6          |

The second CTE calculates participants per contest.

contest_counts:

| contest_id | participant_count |
|------------|-------------------|
| 101        | 5                 |
| 102        | 3                 |
| 103        | 2                 |
| 104        | 5                 |
| 105        | 1                 |

The final query combines the two intermediate
results and calculates percentages.

### Advantages

- Separates numerator and denominator calculations.
- Makes the intermediate results easier to inspect.
- Improves readability in larger analytical queries.
- Aggregates registrations before the final join.
- Can be extended to return participant counts
  and total users alongside percentages.

The original query is simpler for this problem.

A CTE is not inherently faster than a scalar
subquery or a derived table.

MySQL 8.0 or later supports CTEs.

## Alternative Approach 4: Defensive Division With NULLIF()

```sql
select contest_id,
       round(
           count(*) * 100.0 /
           nullif(
               (select count(*) from Users),
               0
           ),
           2
       ) as percentage
from Register
group by contest_id
order by percentage desc, contest_id asc;
```

NULLIF() converts a zero denominator into NULL.

This explicitly prevents division by zero.

If the business requirement defines the percentage
as zero when the population is empty, COALESCE()
can be applied:

```sql
coalesce(
    round(
        count(*) * 100.0 /
        nullif((select count(*) from Users), 0),
        2
    ),
    0
)
```

This is a defensive extension.

The original problem does not specify an
additional empty-population policy.

In production applications, undefined ratios
should only be replaced with zero when that
behavior matches the business requirement.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| Original COUNT(DISTINCT) | Correct and explicit unique counting |
| COUNT(*) + Scalar Subquery | Concise and avoids redundant DISTINCT |
| CROSS JOIN | Makes the global denominator explicit |
| CTEs | Separates logical calculation stages |
| NULLIF() | Defensive zero-denominator handling |

The simplified COUNT(*) solution is appropriate
under the given primary key constraints.

Actual performance differences depend on
indexes, optimizer behavior and execution plans.

## Common Incorrect Approach 1: Counting Registrations as Total Users

```sql
select contest_id,
       round(
           count(*) * 100 /
           (select count(*) from Register),
           2
       ) as percentage
from Register
group by contest_id;
```

The denominator counts registration records,
not the total user population.

A user can register for multiple contests.

Therefore, the number of registration records
is generally different from the number of users.

The denominator must come from Users.

## Common Incorrect Approach 2: Counting Only Participating Users

```sql
select contest_id,
       round(
           count(*) * 100 /
           (select count(distinct user_id) from Register),
           2
       ) as percentage
from Register
group by contest_id;
```

This excludes users who have never registered
for a contest from the denominator.

It calculates participation relative to users
who participated in at least one contest.

That is a different analytical requirement.

## Common Incorrect Approach 3: Forgetting GROUP BY

```sql
select contest_id,
       round(
           count(*) * 100 /
           (select count(*) from Users),
           2
       ) as percentage
from Register;
```

This does not calculate a separate percentage
for each contest.

It may also cause a validation error under
MySQL's ONLY_FULL_GROUP_BY mode because contest_id
is selected alongside an aggregate without
appropriate grouping.

## Common Incorrect Approach 4: Grouping by User ID

```sql
group by user_id
```

This creates one group for each user.

It would count registrations per user rather
than participants per contest.

The correct grouping column is contest_id.

## Common Incorrect Approach 5: Forgetting to Multiply by 100

```sql
round(
    count(*) / (select count(*) from Users),
    2
)
```

This calculates a ratio between 0 and 1.

The problem requires a percentage between
0 and 100.

For example:

Ratio = 0.75

Percentage = 75.00

Multiplication by 100 is required.

## Common Incorrect Approach 6: Using SUM(user_id)

```sql
sum(user_id)
```

User IDs identify users.

Their numeric values do not represent quantities.

Adding IDs together does not calculate
the number of participants.

COUNT() must be used.

## Common Incorrect Approach 7: Incorrect Sorting Direction

```sql
order by percentage asc, contest_id asc
```

This places the lowest participation
percentages first.

The problem requires descending percentages.

Correct:

```sql
order by percentage desc, contest_id asc
```

## Common Incorrect Approach 8: Missing Tie-Breaker

```sql
order by percentage desc
```

This does not guarantee the order of contest IDs
when two contests have identical percentages.

The secondary contest_id sorting is required.

## Common Incorrect Approach 9: Reversing Sorting Priority

```sql
order by contest_id asc, percentage desc
```

This primarily sorts by contest ID rather
than participation percentage.

The percentage must be the first sorting key.

## Common Incorrect Approach 10: Using Integer Division

```sql
count(*) * 100 div
(select count(*) from Users)
```

DIV truncates the fractional component.

For example:

500 DIV 6 = 83

The correct percentage is 83.33.

Using ROUND() afterward cannot recover
the discarded fractional precision.

## Common Incorrect Approach 11: Applying DISTINCT to the Wrong Column

```sql
count(distinct contest_id)
```

Each group already represents one contest.

Therefore, COUNT(DISTINCT contest_id) returns
one for every nonempty contest group.

It does not count registered users.

## Common Incorrect Approach 12: Using an Unnecessary JOIN

```sql
select r.contest_id,
       round(count(*) * 100 /
           (select count(*) from Users), 2) as percentage
from Register r
cross join Users u
group by r.contest_id;
```

This combines every registration record
with every user.

If there are N registration records and
M users, the intermediate result contains N * M rows.

This incorrectly inflates the participant count.

A CROSS JOIN with an aggregated one-row user
count is valid, but joining the entire Users
table without a matching condition is not.

## Logical Query Execution Order

Although the original query starts with SELECT,
its logical processing can be understood as:

1. FROM: Access the Register table.
2. GROUP BY: Create one group per contest.
3. COUNT(): Calculate the number of distinct
   registered users within each group.
4. Scalar subquery: Obtain the total user count.
5. Arithmetic calculation: Convert the contest
   participation ratio into a percentage.
6. ROUND(): Round the percentage to two decimal places.
7. SELECT: Return contest_id and percentage.
8. ORDER BY: Sort by percentage descending,
   followed by contest_id ascending.

The scalar subquery is an independent query expression,
not a fixed physical execution stage.

The database optimizer may evaluate it before
processing the outer groups and reuse its result.

## Complexity Analysis

Let:

- N = Number of rows in Register.
- M = Number of rows in Users.
- C = Number of distinct contests.

The final result contains C rows.

### Step 1: Counting Total Users

Assuming a full scan of Users:

Time Complexity: O(M)

Depending on the storage engine, indexes and
transaction visibility rules, the actual counting
strategy may differ.

### Step 2: Grouping Registration Records

Assuming efficient hash-based grouping:

Expected Time Complexity: O(N)

Grouping Space Complexity: O(C)

With COUNT(DISTINCT user_id), additional structures
may be required to track distinct users.

In the worst case, this can require O(N)
additional storage unless uniqueness is exploited.

### Step 3: Percentage Calculation

One calculation is performed for every contest.

Time Complexity: O(C)

### Step 4: Sorting

Assuming comparison-based sorting of C contest groups:

Time Complexity: O(C log C)

Sorting may require additional memory or
temporary storage.

### Overall Time Complexity

Under a strategy that evaluates the scalar
subquery once and uses efficient hash aggregation:

O(M + N + C log C)

### Auxiliary Space Complexity

For the simplified COUNT(*) version:

O(C)

This assumes hash-based grouping and in-memory sorting,
excluding output storage and database-specific buffers.

The COUNT(DISTINCT) version may require O(N + C)
space if additional distinct-value tracking is used.

These are conditional algorithmic estimates.

Actual performance depends on indexes, available memory,
aggregation strategies and the execution plan.

## Performance Considerations

### 1. Avoid Unnecessary DISTINCT

The Register table guarantees uniqueness of:

(contest_id, user_id)

Therefore:

```sql
count(*)
```

is sufficient after grouping by contest_id.

This may avoid redundant duplicate-elimination work.

However, the optimizer may already exploit
the primary key constraint.

### 2. Composite Primary Key Index

The Register table has:

```sql
PRIMARY KEY (contest_id, user_id)
```

contest_id is the leading column.

Under the leftmost prefix principle, the index
can support operations involving contest_id.

Depending on the execution strategy, the database
may process registration records in contest order,
which can help grouping.

Creating another identical composite index
is unnecessary.

### 3. Global Aggregate Reuse

The scalar subquery:

```sql
select count(*) from Users
```

does not depend on contest_id.

A suitable execution plan can calculate the total
once and reuse it across contest groups.

It should not automatically be assumed that
the subquery scans Users once for every contest.

### 4. COUNT(*) Is Not Always Constant Time

In transactional storage engines such as InnoDB,
the exact number of visible rows can depend on
the current transaction's snapshot.

Therefore, COUNT(*) is not universally an O(1)
metadata operation.

The database may need to scan an appropriate
index or table to obtain the exact count.

### 5. Sorting Aggregated Results

The final sorting expression depends on the
calculated participation percentage.

A normal index on Register.contest_id cannot
generally provide the complete required ordering
by calculated percentage.

An additional sorting operation may be necessary.

### 6. Precomputed Statistics

In production systems with frequent analytics,
maintaining summary statistics may reduce
repeated aggregation work.

For example:

- Total registered users.
- Participant count for each contest.
- Historical contest participation rates.

Such designs introduce synchronization and
consistency considerations.

They are unnecessary for the LeetCode problem.

### 7. Inspect the Execution Plan

```sql
explain
select contest_id,
       round(
           count(*) * 100 /
           (select count(*) from Users),
           2
       ) as percentage
from Register
group by contest_id
order by percentage desc, contest_id asc;
```

EXPLAIN can help identify:

- Table and index scans.
- Subquery execution strategies.
- Estimated rows processed.
- Grouping operations.
- Temporary tables.
- Additional sorting operations.

Actual performance should be measured rather
than inferred solely from query length.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Every user registers for a contest | Percentage is 100.00 |
| One out of six users registers | Percentage is 16.67 |
| Two contests have equal percentages | Smaller contest_id appears first |
| User registers for multiple contests | Count independently in each contest |
| Some users never register | Include them in the denominator |
| Only one user exists | Registered contests have 100.00 |
| Register table is empty | Empty result |
| Contest IDs are non-consecutive | Process normally |
| Percentages require rounding | Round to two decimal places |
| Different percentages become equal after rounding | Resolve ties using contest_id |

Duplicate contest-user combinations are prevented
by the composite primary key.

A contest with zero registrations cannot be
identified from Register alone because no
separate Contests table is provided.

Reporting contests with zero registrations would
require an additional contest master table.

## Interview Follow-up Questions

### 1. Why did you use a scalar subquery?

The total number of users is stored in a
different table and is constant for every contest.

A scalar subquery retrieves this value directly.

### 2. Is the subquery correlated or non-correlated?

Non-correlated.

It does not reference any column from the
outer Register query.

### 3. Why is GROUP BY necessary?

The percentage must be calculated independently
for every contest.

GROUP BY contest_id creates one group per contest.

### 4. Why did you use COUNT(DISTINCT user_id)?

It explicitly counts unique users within each contest.

However, it is redundant under the composite
primary key constraint.

### 5. Can COUNT(*) replace COUNT(DISTINCT user_id)?

Yes.

The composite primary key prevents duplicate
contest-user combinations, and primary key
columns cannot be NULL.

Therefore, each row represents one participant
within that contest.

### 6. What is a composite primary key?

A primary key consisting of multiple columns.

Here:

```sql
PRIMARY KEY (contest_id, user_id)
```

ensures that each user can register only
once for a particular contest.

### 7. Why count all users instead of users in Register?

The denominator must represent the entire
user population.

Counting users only from Register would exclude
people who have not participated in contests.

### 8. Why multiply by 100?

Dividing the number of participants by the
total number of users produces a ratio.

Multiplying by 100 converts it into a percentage.

### 9. What is the difference between this problem
and Confirmation Rate?

Confirmation Rate requires a ratio between 0 and 1.

This problem requires a percentage between
0 and 100.

Both involve calculating proportions, but
their output scales are different.

### 10. Why is ROUND() applied after multiplication
and division?

Rounding intermediate results can lose precision.

The requirement is to round the final percentage
to two decimal places.

### 11. Can we use a SELECT alias in ORDER BY?

Yes.

MySQL supports referring to SELECT aliases
inside ORDER BY.

```sql
order by percentage desc
```

is valid.

### 12. Why do we need contest_id in ORDER BY?

Different contests can have identical percentages.

The secondary sorting column ensures
ascending contest ID ordering for those ties.

### 13. Is ASC required after contest_id?

No.

ASC is the default sorting direction.

However, explicitly specifying it improves clarity.

### 14. Can the sum of participation percentages
be greater than 100?

Yes.

A single user may participate in multiple contests.

Each contest percentage is calculated independently
relative to the entire user population.

### 15. Can an individual contest percentage exceed 100?

Not when every registration references a valid user
and each user appears at most once within that contest.

The number of participants cannot exceed the
total number of users under those assumptions.

### 16. Does the scalar subquery execute once
for every contest?

Not necessarily.

It is independent of the outer query.

The optimizer may calculate its result once
and reuse it.

The actual behavior depends on the execution plan.

### 17. Can we solve this problem without a scalar subquery?

Yes.

A CROSS JOIN with a derived table containing
the total user count is another valid approach.

A CTE-based implementation is also possible.

### 18. How would you return participant count and
total users along with the percentage?

```sql
with user_total as (
    select count(*) as total_users
    from Users
)
select r.contest_id,
       count(*) as participants,
       u.total_users,
       round(
           count(*) * 100.0 /
           nullif(u.total_users, 0),
           2
       ) as percentage
from Register r
cross join user_total u
group by r.contest_id, u.total_users
order by percentage desc, r.contest_id asc;
```

This exposes both components of the
percentage calculation.

### 19. How would you find contests having
at least 50 percent participation?

```sql
select contest_id,
       round(
           count(*) * 100.0 /
           (select count(*) from Users),
           2
       ) as percentage
from Register
group by contest_id
having count(*) * 100.0 /
       (select count(*) from Users) >= 50
order by percentage desc, contest_id asc;
```

HAVING filters contest groups after aggregation.

The unrounded percentage is used for filtering
so that rounding does not alter the threshold.

### 20. How would you find the contest with
the highest participation percentage?

```sql
select contest_id,
       round(
           count(*) * 100.0 /
           (select count(*) from Users),
           2
       ) as percentage
from Register
group by contest_id
order by count(*) desc, contest_id asc
limit 1;
```

Since every contest has the same denominator,
the contest with the highest participant count
also has the highest unrounded participation rate.

The contest ID provides deterministic tie-breaking.

### 21. How would you retrieve all contests tied
for the highest participation?

```sql
with contest_counts as (
    select contest_id,
           count(*) as participants
    from Register
    group by contest_id
)
select contest_id,
       round(
           participants * 100.0 /
           (select count(*) from Users),
           2
       ) as percentage
from contest_counts
where participants = (
    select max(participants)
    from contest_counts
)
order by contest_id asc;
```

This returns every contest sharing the
maximum participant count.

Unlike LIMIT 1, it preserves all first-place ties.

### 22. How would you calculate the percentage of
users who registered for at least one contest?

```sql
select round(
           (
               select count(*)
               from Users u
               where exists (
                   select 1
                   from Register r
                   where r.user_id = u.user_id
               )
           ) * 100.0 /
           nullif((select count(*) from Users), 0),
           2
       ) as overall_participation_percentage;
```

This measures unique participating users
relative to the entire user population.

Each user is counted once regardless of
how many contests they registered for.

### 23. How would you find users who never
registered for a contest?

```sql
select u.user_id,
       u.user_name
from Users u
where not exists (
    select 1
    from Register r
    where r.user_id = u.user_id
);
```

This uses the anti-join pattern.

It retrieves users with no matching
registration records.

### 24. How would you include contests having
zero participants?

Assume an additional Contests table exists
with contest_id as its primary key.

```sql
select c.contest_id,
       coalesce(
           round(
               count(r.user_id) * 100.0 /
               nullif((select count(*) from Users), 0),
               2
           ),
           0
       ) as percentage
from Contests c
left join Register r
on c.contest_id = r.contest_id
group by c.contest_id
order by percentage desc, c.contest_id asc;
```

LEFT JOIN preserves contests without registrations.

COUNT(r.user_id) ignores NULL-padded rows
and correctly returns zero.

This is a hypothetical extension because the
original problem does not provide a Contests table.

### 25. How would you calculate participation
percentage within a specific group of users?

Assume Users additionally contains a country column.

For example, to calculate contest participation
among users from India:

```sql
select r.contest_id,
       round(
           count(*) * 100.0 /
           nullif(
               (
                   select count(*)
                   from Users
                   where country = 'India'
               ),
               0
           ),
           2
       ) as percentage
from Register r
join Users u
on r.user_id = u.user_id
where u.country = 'India'
group by r.contest_id
order by percentage desc, r.contest_id asc;
```

Both the numerator and denominator must refer
to the same target population.

This is a hypothetical extension of the schema.

### 26. How would you optimize this query for
millions of registrations?

Possible approaches include:

- Removing unnecessary DISTINCT operations.
- Exploiting the existing composite primary key.
- Pre-aggregating contest participant counts.
- Reusing the global user count where appropriate.
- Maintaining summary tables for frequent reports.
- Inspecting actual execution plans.

The best approach depends on data distribution,
query frequency, consistency requirements and
database workload.

## Key Takeaways

- Percentages are calculated using (part / whole) * 100.
- The numerator and denominator must represent
  the correct populations.
- Scalar subqueries return a single scalar value.
- Non-correlated subqueries do not depend on
  their outer query.
- Correlated subqueries reference outer-query values.
- COUNT(*) counts every row.
- COUNT(column) ignores NULL values.
- COUNT(DISTINCT column) counts unique non-NULL values.
- Composite primary keys can make DISTINCT redundant.
- GROUP BY calculates aggregates independently
  for each group.
- Group-level and global aggregates can be
  combined in the same query.
- ROUND() should be applied to the final calculation.
- MySQL / supports fractional division.
- DIV performs integer division.
- SELECT aliases can be referenced inside ORDER BY.
- ORDER BY supports multiple sorting columns.
- Secondary sorting columns resolve ties.
- ASC is the default sorting direction.
- Participation percentages across overlapping
  groups can sum to more than 100.
- CROSS JOIN with a one-row aggregate can attach
  a global value to other query results.
- CTEs can separate calculation stages.
- NULLIF() helps handle zero denominators.
- HAVING filters aggregated groups.
- Composite indexes can support grouping and lookups.
- COUNT(*) is not universally a constant-time operation.
- SQL performance depends on the physical execution plan.
