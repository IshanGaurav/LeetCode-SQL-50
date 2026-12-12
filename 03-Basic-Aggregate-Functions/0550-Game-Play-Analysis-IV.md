# 550. Game Play Analysis IV

## Problem Link

[LeetCode - Game Play Analysis IV](https://leetcode.com/problems/game-play-analysis-iv/)

**Difficulty:** Medium

**SQL Concepts:** Window Functions, MIN(), OVER(), PARTITION BY, DATEDIFF(), DATE_ADD(), SUM(), COUNT(), DISTINCT, ROUND(), Derived Tables, CTEs, ROW_NUMBER(), LEAD(), User Retention, First-Occurrence Analysis

## Problem Understanding

We are given the following table:

### Activity

| Column       | Data Type |
|--------------|-----------|
| player_id    | int       |
| device_id    | int       |
| event_date   | date      |
| games_played | int       |

- (player_id, event_date) is the composite primary key.
- A player can log in on multiple dates.
- A player can use different devices.
- A player may log in without playing any games.
- Each player has at most one activity record per day.

We need to calculate the fraction of players who
logged in exactly one day after their first login.

Day-1 Retention Fraction =
Number of Players Returning After Their First Day /
Total Number of Unique Players

The result must be rounded to two decimal places.

The output column must be named fraction.

The required output is a fraction between 0 and 1,
not a percentage between 0 and 100.

## Intuition

The main challenge is identifying the first login
date of every player and determining whether that
player returned on the immediately following day.

A traditional GROUP BY with MIN(event_date) would
identify the first login date of each player.

However, GROUP BY collapses multiple activity
records into a single row per player.

We still need the individual login dates to compare
them with the first login date.

Therefore, we can use a window function:

MIN(event_date) OVER(PARTITION BY player_id)

This calculates the earliest login date independently
for every player while preserving all activity records.

Once the first login date is available alongside
each activity record, we calculate the difference:

DATEDIFF(event_date, first_login_date)

If the difference equals 1, the player logged in
exactly one day after their first login.

MySQL evaluates this comparison numerically:

- TRUE becomes 1.
- FALSE becomes 0.

Summing these indicators gives the number of
players who returned on Day 1.

Since the composite primary key prevents multiple
activity records for the same player on the same day,
each player can contribute at most one successful
Day-1 login indicator.

Finally, we divide by the number of distinct players
and round the result to two decimal places.

## Observations

- The first login date must be identified separately
  for every player.
- MIN(event_date) identifies the earliest login.
- Window functions preserve individual records.
- PARTITION BY player_id separates players logically.
- MIN() OVER() makes the first login date available
  alongside every activity record.
- DATEDIFF() calculates the difference between dates.
- A difference of exactly 1 indicates Day-1 retention.
- A difference of 0 represents the first login itself.
- Returning two or more days later does not qualify.
- Consecutive logins occurring later in a player's
  activity history do not qualify.
- MySQL Boolean expressions can produce numeric
  indicators of 1 and 0.
- SUM(player_login) counts successful Day-1 logins.
- COUNT(DISTINCT player_id) counts unique players.
- COUNT(player_id) would incorrectly count activity rows.
- The composite primary key prevents Day-1 overcounting.
- device_id is irrelevant to the calculation.
- games_played is irrelevant to the calculation.
- A player can qualify even if games_played equals zero.
- Multiplication by 100 is unnecessary.
- No explicit JOIN is required in the original approach.

## Approach

1. Access the Activity table.
2. Partition activity records according to player_id.
3. Calculate the earliest event_date in each partition:

   MIN(event_date) OVER(PARTITION BY player_id)

4. Calculate the difference between each activity date
   and the player's earliest login date.

5. Check whether the difference equals 1.
6. Assign the resulting Boolean value to player_login.
7. Store the intermediate result in a derived table
   named new_table.
8. Calculate SUM(player_login).
9. Calculate COUNT(DISTINCT player_id).
10. Divide the number of returning players by the
    total number of unique players.
11. Round the result to two decimal places.
12. Assign the alias fraction.

## Dry Run

### Example Input: Activity

| player_id | device_id | event_date | games_played |
|-----------|-----------|------------|--------------|
| 1         | 10        | 2025-01-01 | 5            |
| 1         | 10        | 2025-01-02 | 3            |
| 1         | 11        | 2025-01-04 | 2            |
| 2         | 20        | 2025-01-05 | 4            |
| 2         | 20        | 2025-01-07 | 6            |
| 3         | 30        | 2025-01-10 | 0            |
| 3         | 31        | 2025-01-11 | 0            |
| 3         | 31        | 2025-01-12 | 5            |
| 4         | 40        | 2025-01-15 | 2            |
| 5         | 50        | 2025-01-20 | 1            |
| 5         | 50        | 2025-01-23 | 3            |
| 5         | 50        | 2025-01-24 | 4            |

There are:

- 12 activity records.
- 5 unique players.

### Step 1: Calculate the First Login Date

Use the window function:

```sql
min(event_date) over(partition by player_id)
```

Player 1:

MIN(2025-01-01, 2025-01-02, 2025-01-04)

= 2025-01-01

Player 2:

MIN(2025-01-05, 2025-01-07)

= 2025-01-05

Player 3:

MIN(2025-01-10, 2025-01-11, 2025-01-12)

= 2025-01-10

Player 4:

MIN(2025-01-15)

= 2025-01-15

Player 5:

MIN(2025-01-20, 2025-01-23, 2025-01-24)

= 2025-01-20

### Intermediate Result

| player_id | event_date | first_login |
|-----------|------------|-------------|
| 1         | 2025-01-01 | 2025-01-01  |
| 1         | 2025-01-02 | 2025-01-01  |
| 1         | 2025-01-04 | 2025-01-01  |
| 2         | 2025-01-05 | 2025-01-05  |
| 2         | 2025-01-07 | 2025-01-05  |
| 3         | 2025-01-10 | 2025-01-10  |
| 3         | 2025-01-11 | 2025-01-10  |
| 3         | 2025-01-12 | 2025-01-10  |
| 4         | 2025-01-15 | 2025-01-15  |
| 5         | 2025-01-20 | 2025-01-20  |
| 5         | 2025-01-23 | 2025-01-20  |
| 5         | 2025-01-24 | 2025-01-20  |

Notice that the window function preserves
all 12 activity records.

Unlike GROUP BY, it does not reduce the result
to five player-level records.

### Step 2: Calculate the Date Difference

Expression:

```sql
datediff(
    event_date,
    min(event_date) over(partition by player_id)
)
```

| player_id | event_date | first_login | Date Difference |
|-----------|------------|-------------|-----------------|
| 1         | 2025-01-01 | 2025-01-01  | 0               |
| 1         | 2025-01-02 | 2025-01-01  | 1               |
| 1         | 2025-01-04 | 2025-01-01  | 3               |
| 2         | 2025-01-05 | 2025-01-05  | 0               |
| 2         | 2025-01-07 | 2025-01-05  | 2               |
| 3         | 2025-01-10 | 2025-01-10  | 0               |
| 3         | 2025-01-11 | 2025-01-10  | 1               |
| 3         | 2025-01-12 | 2025-01-10  | 2               |
| 4         | 2025-01-15 | 2025-01-15  | 0               |
| 5         | 2025-01-20 | 2025-01-20  | 0               |
| 5         | 2025-01-23 | 2025-01-20  | 3               |
| 5         | 2025-01-24 | 2025-01-20  | 4               |

### Step 3: Evaluate the Boolean Condition

Expression:

```sql
datediff(
    event_date,
    min(event_date) over(partition by player_id)
) = 1
```

The condition produces:

- 1 when the difference equals 1.
- 0 otherwise.

### Derived Table: new_table

| player_id | player_login |
|-----------|--------------|
| 1         | 0            |
| 1         | 1            |
| 1         | 0            |
| 2         | 0            |
| 2         | 0            |
| 3         | 0            |
| 3         | 1            |
| 3         | 0            |
| 4         | 0            |
| 5         | 0            |
| 5         | 0            |
| 5         | 0            |

Only players 1 and 3 have a successful
Day-1 login indicator.

### Step 4: Calculate the Numerator

```sql
sum(player_login)
```

= 0 + 1 + 0 + 0 + 0 + 0 + 1 + 0 + 0 + 0 + 0 + 0

= 2

Two players returned on the day immediately
following their first login.

### Step 5: Calculate the Denominator

```sql
count(distinct player_id)
```

Distinct player IDs:

1, 2, 3, 4, 5

Total unique players = 5

Using COUNT(player_id) instead would return 12,
which represents activity records rather than players.

### Step 6: Calculate the Fraction

Fraction = Returning Players / Total Players

= 2 / 5

= 0.40

### Step 7: Apply ROUND()

ROUND(0.40, 2)

= 0.40

### Final Output

| fraction |
|----------|
| 0.40     |

### Player-Level Summary

| Player | First Login | Required Return Date | Returned? |
|--------|-------------|----------------------|-----------|
| 1      | 2025-01-01  | 2025-01-02           | Yes       |
| 2      | 2025-01-05  | 2025-01-06           | No        |
| 3      | 2025-01-10  | 2025-01-11           | Yes       |
| 4      | 2025-01-15  | 2025-01-16           | No        |
| 5      | 2025-01-20  | 2025-01-21           | No        |

Player 5 logged in on two consecutive days,
January 23 and January 24.

However, those logins did not occur immediately
after the player's first login.

Therefore, player 5 does not qualify.

Player 3 qualifies even though no games were
played on either of the first two login dates.

The problem measures login activity, not gameplay.

## SQL Solution

```sql
# Write your MySQL query statement below

select

-- Calculate the fraction of returning players
-- and round it to two decimal places
round(sum(player_login)/ count(distinct player_id),2) as fraction

from

(
    select player_id ,

    -- Find each player's earliest login using a window function
    -- Compare each login date with the first login date
    -- Return 1 if the difference is exactly one day, otherwise 0
    datediff(event_date, min(event_date) over(partition by player_id ))=1 as player_login

    from activity

) as new_table
```

The original SQL logic is correct and has been
preserved with explanatory comments.

## Important Concept 1: Window Functions

A window function performs calculations across
a collection of rows related to the current row.

Unlike traditional aggregate functions,
window functions preserve individual records.

### General Syntax

```sql
function_name(expression) over (
    partition by column_name
    order by column_name
)
```

The PARTITION BY and ORDER BY clauses are used
when required by the calculation.

### Example Input

| player_id | event_date |
|-----------|------------|
| 1         | 2025-01-01 |
| 1         | 2025-01-03 |
| 2         | 2025-01-05 |
| 2         | 2025-01-07 |

### Traditional Aggregation

```sql
select player_id,
       min(event_date) as first_login
from Activity
group by player_id;
```

Output:

| player_id | first_login |
|-----------|-------------|
| 1         | 2025-01-01  |
| 2         | 2025-01-05  |

Four input rows are reduced to two output rows.

### Window Function

```sql
select player_id,
       event_date,
       min(event_date) over (
           partition by player_id
       ) as first_login
from Activity;
```

Output:

| player_id | event_date | first_login |
|-----------|------------|-------------|
| 1         | 2025-01-01 | 2025-01-01  |
| 1         | 2025-01-03 | 2025-01-01  |
| 2         | 2025-01-05 | 2025-01-05  |
| 2         | 2025-01-07 | 2025-01-05  |

All four input records are preserved.

This allows individual activity dates to be
compared directly with the player-level minimum.

## Important Concept 2: GROUP BY vs PARTITION BY

| Feature | GROUP BY | PARTITION BY |
|---------|----------|--------------|
| Creates logical groups | Yes | Yes |
| Collapses records | Yes | No |
| Preserves individual rows | No, generally | Yes |
| Used with window functions | Not directly | Yes |
| Supports group-level calculations | Yes | Yes |
| Suitable for row-level comparisons | Requires additional steps | Yes |

In this problem:

GROUP BY player_id

would return one row per player.

MIN(event_date) OVER(PARTITION BY player_id)

returns the minimum date alongside every
activity record.

The window function is particularly convenient
because both row-level and player-level information
are needed simultaneously.

## Important Concept 3: MIN() as a Window Function

MIN() can be used in two different ways.

### Aggregate Function

```sql
min(event_date)
```

Returns the minimum value within an aggregate group.

### Window Function

```sql
min(event_date) over (
    partition by player_id
)
```

Returns the minimum value across the player's
partition for every row in that partition.

### Why ORDER BY Is Unnecessary

The requirement is to calculate the minimum
date across the entire player partition.

The order of rows does not affect the minimum.

Therefore:

```sql
min(event_date) over (
    partition by player_id
)
```

is sufficient.

Adding ORDER BY changes the default window frame
in MySQL to a running frame ending at the current
row, rather than the entire partition.

For this particular ascending-date MIN() calculation,
the running minimum would also be the first date.

However, ORDER BY is unnecessary and can introduce
additional processing.

## Important Concept 4: OVER() Clause

The OVER() clause specifies the window over which
a function operates.

### Without PARTITION BY

```sql
min(event_date) over ()
```

Calculates the earliest login date across
the entire Activity table.

Every row receives the same global minimum.

This is incorrect for the original problem because
different players may have different first login dates.

### With PARTITION BY

```sql
min(event_date) over (
    partition by player_id
)
```

Calculates a separate minimum for every player.

This is the required behavior.

### With Explicit Window Frame

```sql
min(event_date) over (
    partition by player_id
    order by event_date
    rows between unbounded preceding
             and unbounded following
)
```

This explicitly includes the entire partition.

However, the simpler original expression
already provides the required result.

## Important Concept 5: DATEDIFF()

DATEDIFF() calculates the number of calendar days
between two date expressions in MySQL.

### Syntax

```sql
DATEDIFF(date1, date2)
```

The calculation is:

date1 - date2

### Examples

```sql
select datediff('2025-01-02', '2025-01-01');
-- Output: 1

select datediff('2025-01-01', '2025-01-01');
-- Output: 0

select datediff('2025-01-05', '2025-01-01');
-- Output: 4

select datediff('2025-01-01', '2025-01-05');
-- Output: -4
```

### Month Boundaries

```sql
select datediff('2025-02-01', '2025-01-31');
-- Output: 1
```

### Year Boundaries

```sql
select datediff('2026-01-01', '2025-12-31');
-- Output: 1
```

### Leap Years

```sql
select datediff('2024-02-29', '2024-02-28');
-- Output: 1
```

DATEDIFF() handles calendar boundaries correctly.

Manually subtracting day-of-month values
would not handle these cases reliably.

## Important Concept 6: DATE_ADD() vs DATEDIFF()

There are two common approaches to checking
whether a date is exactly one day after another.

### DATEDIFF()

```sql
datediff(event_date, first_login) = 1
```

### DATE_ADD()

```sql
event_date = date_add(
    first_login,
    interval 1 day
)
```

Both expressions are equivalent for the
DATE columns in this problem.

### Example

First login:

2025-01-31

Required return date:

2025-02-01

DATEDIFF():

DATEDIFF('2025-02-01', '2025-01-31') = 1

DATE_ADD():

DATE_ADD('2025-01-31', INTERVAL 1 DAY)
= 2025-02-01

DATE_ADD() is particularly useful in join
conditions involving exact target dates.

## Important Concept 7: Boolean Expressions in MySQL

MySQL represents comparison results numerically
when used in a numeric context.

- TRUE = 1
- FALSE = 0
- UNKNOWN = NULL

### Examples

```sql
select 10 > 5;
-- Output: 1

select 10 = 5;
-- Output: 0

select null = 5;
-- Output: NULL
```

The original solution uses:

```sql
datediff(event_date, first_login) = 1
```

This directly produces a binary indicator.

It is equivalent to:

```sql
if(
    datediff(event_date, first_login) = 1,
    1,
    0
)
```

for the valid non-NULL dates in this problem.

### Standard SQL Alternative

```sql
case
    when datediff(event_date, first_login) = 1
    then 1
    else 0
end
```

CASE WHEN provides more portable conditional
syntax, although date-function syntax may
still vary between database systems.

## Important Concept 8: SUM() of Boolean Expressions

Since TRUE and FALSE become 1 and 0 in MySQL,
we can sum comparison results to count
successful condition evaluations.

Consider:

| event_date | Date Difference | Comparison Result |
|------------|-----------------|-------------------|
| Jan 1      | 0               | 0                 |
| Jan 2      | 1               | 1                 |
| Jan 5      | 4               | 0                 |

SUM():

0 + 1 + 0 = 1

The sum represents the number of matching
activity records.

This is another form of conditional aggregation.

However, counting matching rows is equivalent
to counting matching players only because
of the composite primary key in this problem.

## Important Concept 9: Composite Primary Key

The Activity table uses:

```sql
PRIMARY KEY (player_id, event_date)
```

This ensures that the combination of player_id
and event_date is unique.

### Valid Records

| player_id | event_date |
|-----------|------------|
| 1         | 2025-01-01 |
| 1         | 2025-01-02 |
| 2         | 2025-01-02 |

A player can have multiple login dates.

Different players can log in on the same date.

However, the same player cannot have two
records for the same date.

### Why This Matters

Suppose a player's first login is January 1.

Only one activity record can exist for January 2.

Therefore, the player can contribute at most
one successful Day-1 indicator.

Consequently:

SUM(player_login)

correctly counts retained players.

## Important Concept 10: Proof That SUM() Does Not Overcount

Let F(p) represent the first login date
of player p.

For every activity date D belonging to that player,
define:

I(p, D) = 1 if D - F(p) = 1

I(p, D) = 0 otherwise

For a successful match:

D = F(p) + 1 day

There is exactly one calendar date that satisfies
this equation.

Since (player_id, event_date) is unique,
there can be at most one matching record
for each player.

Therefore, for every player:

SUM(I(p, D)) is either 0 or 1.

Summing these indicators across all activity records
is equivalent to counting distinct players who
returned on Day 1.

Hence:

SUM(player_login)
=
Number of Distinct Day-1 Returning Players

This proves why DISTINCT is unnecessary
in the numerator of the original solution.

## Important Concept 11: What If Duplicate Login Records Were Allowed?

Consider the following hypothetical dataset:

| player_id | event_date | session_id |
|-----------|------------|------------|
| 1         | 2025-01-01 | 100        |
| 1         | 2025-01-02 | 101        |
| 1         | 2025-01-02 | 102        |
| 2         | 2025-01-05 | 103        |

Player 1 has two separate sessions on Day 1.

The original indicator calculation produces:

0, 1, 1, 0

SUM(player_login) = 2

COUNT(DISTINCT player_id) = 2

Calculated retention:

2 / 2 = 1.00

However, only one of the two players returned.

Correct retention:

1 / 2 = 0.50

The original approach would overcount returning
players if duplicate daily records were permitted.

A more defensive numerator would be:

```sql
count(
    distinct case
        when player_login = 1 then player_id
    end
)
```

Alternatively, aggregate the indicators
using MAX(player_login) for each player.

This duplicate-session example is a hypothetical
extension and does not violate the correctness
of the original solution under LeetCode's schema.

## Important Concept 12: COUNT(DISTINCT player_id)

The denominator must represent unique players,
not the number of activity records.

Consider:

| player_id |
|-----------|
| 1         |
| 1         |
| 1         |
| 2         |
| 3         |
| 3         |

COUNT(player_id) = 6

COUNT(*) = 6

COUNT(DISTINCT player_id) = 3

There are six activity records but only
three unique players.

Therefore:

```sql
count(distinct player_id)
```

is essential in the original query.

Unlike the earlier contest participation problem,
player_id is not unique within the input table.

DISTINCT cannot simply be removed here.

## Important Concept 13: Why AVG(player_login) Is Incorrect

The previous Confirmation Rate and Immediate Food
Delivery II problems used AVG() of binary indicators.

It may be tempting to write:

```sql
avg(player_login)
```

However, this is incorrect for the original
derived table.

Using the dry-run example:

Successful indicators = 2

Activity records = 12

AVG(player_login) = 2 / 12

= 0.166666...

Rounded result:

0.17

The correct retention fraction is:

2 / 5 = 0.40

The difference exists because the derived table
still contains multiple rows per player.

AVG() would calculate the proportion of activity
records occurring on Day 1.

The problem requires the proportion of players
returning on Day 1.

### When Can AVG() Be Used?

After reducing the dataset to one binary
indicator per player.

For example:

```sql
select round(avg(returned_next_day), 2) as fraction
from (
    select player_id,
           max(player_login) as returned_next_day
    from new_table
    group by player_id
) as player_retention;
```

Each player then contributes exactly one value.

This example assumes new_table has already
been defined as a CTE or accessible table.

## Important Concept 14: Derived Tables

A derived table is a subquery appearing
inside the FROM clause.

### Syntax

```sql
select ...
from (
    select ...
    from table_name
) as derived_table;
```

The original query uses the alias new_table.

The inner query calculates player-level window
information and row-level Day-1 indicators.

The outer query aggregates those indicators
into a single retention fraction.

### Why Two Query Levels Are Used

Window functions and ordinary aggregate functions
cannot generally be nested directly in the way
required by this calculation.

For example, directly placing MIN() OVER()
inside SUM() at the same query level would
be invalid in MySQL.

The derived table separates:

1. Window function evaluation.
2. Final aggregation.

A CTE can provide the same logical separation.

## Important Concept 15: First-Occurrence Analysis

First-occurrence analysis identifies the earliest
event associated with an entity.

In this problem:

- Entity: Player
- Event: Login
- Event date: event_date

The first occurrence is calculated using:

```sql
min(event_date)
```

This technique is commonly used for:

- First purchase analysis.
- First login analysis.
- Customer onboarding metrics.
- First transaction analysis.
- Subscription activation.
- Cohort analysis.
- User retention analysis.

The previous problem, Immediate Food Delivery II,
identified the first order of each customer.

This problem extends that pattern by comparing
later activity with the first occurrence.

## Important Concept 16: Day-1 User Retention

Day-1 retention measures the proportion of users
who return on the calendar day immediately
following their initial activity.

Suppose 100 players log in for the first time.

If 35 of those players return the next day:

Day-1 Retention = 35 / 100

= 0.35

Day-1 Retention Percentage = 35%

### Common Retention Metrics

| Metric | Meaning |
|--------|---------|
| Day-1 Retention | Return exactly one day later |
| Day-7 Retention | Return exactly seven days later |
| Day-30 Retention | Return exactly thirty days later |

These definitions refer to exact-day retention.

Other retention metrics, such as rolling retention,
may use different return conditions.

### Real-World Applications

- Mobile gaming.
- E-commerce applications.
- SaaS platforms.
- Social media applications.
- Streaming services.
- Educational platforms.
- Subscription products.

Retention measures are useful for understanding
whether users continue engaging with a product
after their initial experience.

## Important Concept 17: Exact-Day vs Rolling Retention

### Exact-Day Retention

A player qualifies only if they return on the
specified day after their first login.

For Day 1:

```sql
datediff(event_date, first_login) = 1
```

### Rolling Retention

A player qualifies if they return on or after
the specified day.

For Day 1:

```sql
datediff(event_date, first_login) >= 1
```

Rolling retention must count each qualifying
player only once.

### Example

| Player | First Login | Later Login |
|--------|-------------|-------------|
| 1      | Jan 1       | Jan 2       |
| 2      | Jan 1       | Jan 5       |
| 3      | Jan 1       | No return   |

Exact Day-1 Retention:

1 / 3 = 0.33

Rolling Day-1 Retention:

2 / 3 = 0.67

These metrics answer different questions.

The original problem specifically requires
exact Day-1 retention.

## Important Concept 18: Retention vs Consecutive Login Streak

Consider a player with the following logins:

- January 1
- January 5
- January 6

The player has a two-day consecutive login
streak on January 5 and January 6.

However, the first login occurred on January 1.

The required Day-1 return date is January 2.

Since the player did not log in on January 2,
they do not qualify.

This problem is not asking whether the player
ever logged in on consecutive days.

It asks whether the consecutive activity began
with the first login.

## Important Concept 19: ROUND()

ROUND() rounds a numeric value to the
specified number of decimal places.

```sql
round(
    sum(player_login) /
    count(distinct player_id),
    2
)
```

Examples:

| Returning Players | Total Players | Fraction |
|-------------------|---------------|----------|
| 1                 | 3             | 0.33     |
| 2                 | 3             | 0.67     |
| 2                 | 5             | 0.40     |
| 3                 | 7             | 0.43     |
| 0                 | 5             | 0.00     |
| 5                 | 5             | 1.00     |

ROUND() is applied after division.

Multiplication by 100 would produce a percentage,
which is not required by this problem.

## Alternative Approach 1: GROUP BY and JOIN

```sql
with first_login as (
    select player_id,
           min(event_date) as first_date
    from Activity
    group by player_id
)
select round(
           count(a.player_id) * 1.0 /
           count(f.player_id),
           2
       ) as fraction
from first_login f
left join Activity a
on f.player_id = a.player_id
and a.event_date = date_add(
    f.first_date,
    interval 1 day
);
```

### How It Works

1. Calculate the first login date of every player.
2. Calculate the required Day-1 return date.
3. LEFT JOIN with Activity using player ID and
   the required date.
4. Count matching players.
5. Divide by the total number of players.

### Intermediate Result

| player_id | first_date | Required Date | Matched Player |
|-----------|------------|---------------|----------------|
| 1         | 2025-01-01 | 2025-01-02    | 1              |
| 2         | 2025-01-05 | 2025-01-06    | NULL           |
| 3         | 2025-01-10 | 2025-01-11    | 3              |
| 4         | 2025-01-15 | 2025-01-16    | NULL           |
| 5         | 2025-01-20 | 2025-01-21    | NULL           |

COUNT(a.player_id) = 2

COUNT(f.player_id) = 5

Fraction = 2 / 5 = 0.40

### Advantages

- Explicitly represents the required return date.
- Preserves every player.
- Produces one joined row per player under
  the composite primary key constraint.
- May benefit from indexed lookups on
  (player_id, event_date).

This is a useful alternative for SQL interviews.

## Alternative Approach 2: Tuple Comparison

```sql
select round(
           count(distinct player_id) * 1.0 /
           (
               select count(distinct player_id)
               from Activity
           ),
           2
       ) as fraction
from Activity
where (player_id, event_date) in (
    select player_id,
           date_add(min(event_date), interval 1 day)
    from Activity
    group by player_id
);
```

### How It Works

The subquery returns pairs containing:

(player_id, first_login_date + 1 day)

For the dry-run example:

| player_id | Required Return Date |
|-----------|----------------------|
| 1         | 2025-01-02           |
| 2         | 2025-01-06           |
| 3         | 2025-01-11           |
| 4         | 2025-01-16           |
| 5         | 2025-01-21           |

The outer query selects actual activity records
matching these pairs.

Only players 1 and 3 match.

The scalar subquery counts all distinct players.

Fraction = 2 / 5 = 0.40

### Why Match Both Columns?

Different players may have activity on the same date.

Matching only the required return date could
incorrectly associate one player's login with
another player's first login.

Tuple comparison ensures that both player_id
and event_date correspond to the same player.

This approach retrieves actual Day-1 activity records.

## Alternative Approach 3: CTE With Window Function

```sql
with player_activity as (
    select player_id,
           event_date,
           min(event_date) over (
               partition by player_id
           ) as first_login
    from Activity
)
select round(
           sum(
               case
                   when datediff(event_date, first_login) = 1
                   then 1
                   else 0
               end
           ) * 1.0 /
           count(distinct player_id),
           2
       ) as fraction
from player_activity;
```

This is logically equivalent to the original query.

The CTE makes the first_login calculation
explicit and separately accessible.

### Advantages

- Improves readability.
- Separates window calculations from aggregation.
- Uses CASE WHEN for explicit conditional logic.
- Makes intermediate records easier to inspect.

The original derived-table approach is more concise.

A CTE is not inherently faster than an
equivalent derived table.

## Alternative Approach 4: LEAD() and ROW_NUMBER()

```sql
with ordered_activity as (
    select player_id,
           event_date,
           lead(event_date) over (
               partition by player_id
               order by event_date
           ) as next_login,
           row_number() over (
               partition by player_id
               order by event_date
           ) as rn
    from Activity
)
select round(
           avg(
               case
                   when datediff(next_login, event_date) = 1
                   then 1
                   else 0
               end
           ),
           2
       ) as fraction
from ordered_activity
where rn = 1;
```

### Understanding LEAD()

LEAD() retrieves a value from a subsequent row
within an ordered partition.

```sql
lead(event_date) over (
    partition by player_id
    order by event_date
)
```

For each activity date, this retrieves
the player's next available login date.

### Understanding ROW_NUMBER()

ROW_NUMBER() assigns a sequential number
to every activity record within a player partition.

The earliest activity receives rn = 1.

Filtering rn = 1 ensures that only the
first login of every player is considered.

### Intermediate First-Login Records

| player_id | event_date | next_login | rn |
|-----------|------------|------------|----|
| 1         | 2025-01-01 | 2025-01-02 | 1  |
| 2         | 2025-01-05 | 2025-01-07 | 1  |
| 3         | 2025-01-10 | 2025-01-11 | 1  |
| 4         | 2025-01-15 | NULL       | 1  |
| 5         | 2025-01-20 | 2025-01-23 | 1  |

### Evaluate Conditions

| player_id | Date Difference | Indicator |
|-----------|-----------------|-----------|
| 1         | 1               | 1         |
| 2         | 2               | 0         |
| 3         | 1               | 1         |
| 4         | NULL            | 0         |
| 5         | 3               | 0         |

Average:

(1 + 0 + 1 + 0 + 0) / 5

= 0.40

AVG() is valid here because filtering rn = 1
produces exactly one row per player.

### Advantages

- Demonstrates two important window functions.
- Preserves chronological relationships.
- Useful for analyzing first and second events.
- Can be extended to other sequential login metrics.

Requires MySQL 8.0 or later.

## Alternative Approach 5: EXISTS

```sql
with first_login as (
    select player_id,
           min(event_date) as first_date
    from Activity
    group by player_id
)
select round(
           avg(
               case
                   when exists (
                       select 1
                       from Activity a
                       where a.player_id = f.player_id
                       and a.event_date = date_add(
                           f.first_date,
                           interval 1 day
                       )
                   )
                   then 1
                   else 0
               end
           ),
           2
       ) as fraction
from first_login f;
```

### Intuition

A player qualifies if an activity record exists
on the required return date.

EXISTS checks whether at least one such
record is present.

Since first_login contains one row per player,
AVG() directly calculates the retained fraction.

### Advantages

- Expresses an existence-based requirement.
- Does not multiply player rows.
- Handles multiple matching sessions without
  overcounting players, if the schema were extended.
- May use indexed existence lookups.

Actual performance depends on the execution plan.

## Alternative Approach 6: Two-Level Aggregation Using MAX()

```sql
with login_indicators as (
    select player_id,
           case
               when datediff(
                   event_date,
                   min(event_date) over (
                       partition by player_id
                   )
               ) = 1
               then 1
               else 0
           end as player_login
    from Activity
),
player_retention as (
    select player_id,
           max(player_login) as retained
    from login_indicators
    group by player_id
)
select round(avg(retained), 2) as fraction
from player_retention;
```

### How It Works

First, calculate a binary Day-1 indicator
for every activity record.

Next, group these indicators by player_id
and calculate MAX(player_login).

MAX() returns 1 if any activity record
qualifies for the player.

Otherwise, it returns 0.

### Intermediate Result

| player_id | Indicators | MAX() |
|-----------|------------|-------|
| 1         | 0, 1, 0    | 1     |
| 2         | 0, 0       | 0     |
| 3         | 0, 1, 0    | 1     |
| 4         | 0          | 0     |
| 5         | 0, 0, 0    | 0     |

Final calculation:

AVG(1, 0, 1, 0, 0)

= 0.40

This approach is more defensive when multiple
activity records per player per day are possible.

The original query does not require this
additional aggregation because of the
composite primary key guarantee.

## Alternative Approach 7: Conditional COUNT(DISTINCT)

```sql
with login_indicators as (
    select player_id,
           datediff(
               event_date,
               min(event_date) over (
                   partition by player_id
               )
           ) = 1 as player_login
    from Activity
)
select round(
           count(
               distinct case
                   when player_login = 1
                   then player_id
               end
           ) * 1.0 /
           count(distinct player_id),
           2
       ) as fraction
from login_indicators;
```

The numerator explicitly counts distinct
qualifying players.

Non-qualifying activity records produce NULL.

COUNT(DISTINCT ...) ignores those NULL values.

This approach would remain correct even if
multiple sessions per player per day were allowed.

Under the original constraints, SUM(player_login)
is sufficient and simpler.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| MIN() OVER() + SUM() | Concise original window-based solution |
| GROUP BY + LEFT JOIN | Explicit matching of required dates |
| Tuple IN | Concise multi-column filtering |
| CTE + Window Function | Clear separation of processing stages |
| LEAD() + ROW_NUMBER() | Useful sequential event analysis |
| EXISTS | Natural existence-based calculation |
| Two-Level MAX() | One binary indicator per player |
| Conditional COUNT(DISTINCT) | Defensive duplicate handling |

The original approach is correct and appropriate
for the given schema.

The GROUP BY + LEFT JOIN approach is another
important solution to understand for interviews.

LEAD() and ROW_NUMBER() are useful when the
problem involves the relationship between
successive events.

No approach is universally faster.

Performance depends on the database optimizer,
indexes and execution strategy.

## Common Incorrect Approach 1: Using COUNT(player_id)

```sql
round(
    sum(player_login) / count(player_id),
    2
)
```

This divides by the number of activity records
rather than the number of unique players.

For the dry-run example:

2 / 12 = 0.17

Correct:

2 / 5 = 0.40

Use COUNT(DISTINCT player_id).

## Common Incorrect Approach 2: Using AVG(player_login)

```sql
round(avg(player_login), 2)
```

The original derived table contains multiple
rows per player.

Therefore, AVG() calculates the fraction
of qualifying activity records.

It does not calculate the fraction of players.

AVG() becomes valid only after reducing
the dataset to one indicator per player.

## Common Incorrect Approach 3: Missing PARTITION BY

```sql
min(event_date) over ()
```

This calculates the globally earliest login date.

Different players may have different first
login dates.

The minimum must be calculated independently
for every player.

Correct:

```sql
min(event_date) over (
    partition by player_id
)
```

## Common Incorrect Approach 4: Reversing DATEDIFF() Arguments

```sql
datediff(first_login, event_date) = 1
```

Suppose:

First login = January 1

Later login = January 2

The reversed expression produces:

January 1 - January 2 = -1

Therefore, the condition fails.

Correct:

```sql
datediff(event_date, first_login) = 1
```

## Common Incorrect Approach 5: Checking Any Later Login

```sql
datediff(event_date, first_login) >= 1
```

This includes every login after the first date,
not only the next calendar day.

It may also count the same player multiple times
when used with SUM().

The required comparison is:

```sql
datediff(event_date, first_login) = 1
```

## Common Incorrect Approach 6: Using LAG() Without First-Login Filtering

```sql
datediff(
    event_date,
    lag(event_date) over (
        partition by player_id
        order by event_date
    )
) = 1
```

This identifies any activity occurring one day
after the previous available activity.

It does not necessarily compare the activity
with the first login date.

For example:

January 1, January 5, January 6

The January 6 record would qualify under
the LAG() comparison.

However, the player did not return on January 2.

Additional logic identifying the first and
second activities would be required.

## Common Incorrect Approach 7: Filtering Returning Players Before Counting

```sql
select round(
           sum(player_login) /
           count(distinct player_id),
           2
       )
from new_table
where player_login = 1;
```

WHERE removes non-returning players before
the denominator is calculated.

The numerator and denominator then contain
only retained players.

The result would be 1.00 whenever at least
one qualifying player remains.

The denominator must include all players.

## Common Incorrect Approach 8: Using COUNT(player_login)

```sql
count(player_login)
```

Both 0 and 1 are non-NULL.

COUNT() therefore counts all binary indicators,
including unsuccessful ones.

Use:

```sql
sum(player_login)
```

or an appropriate conditional COUNT() expression.

## Common Incorrect Approach 9: Multiplying by 100

```sql
round(
    sum(player_login) * 100 /
    count(distinct player_id),
    2
)
```

For a retention fraction of 0.40,
this expression returns 40.00.

The problem requires a fraction, not a percentage.

## Common Incorrect Approach 10: Filtering games_played

```sql
where games_played > 0
```

A login remains valid even when no games are played.

Filtering these records could:

- Change a player's first login date.
- Remove valid Day-1 login records.
- Remove players from the denominator.

The number of games played is irrelevant
to the retention calculation.

## Common Incorrect Approach 11: Partitioning by Device

```sql
min(event_date) over (
    partition by player_id, device_id
)
```

This calculates the first login separately
for every player-device combination.

A player may log in using one device and
return the following day using another.

The retention metric is based on players,
not individual devices.

Partition only by player_id.

## Common Incorrect Approach 12: Using an INNER JOIN With the Wrong Denominator

```sql
with first_login as (
    select player_id,
           min(event_date) as first_date
    from Activity
    group by player_id
)
select round(
           count(a.player_id) /
           count(f.player_id),
           2
       ) as fraction
from first_login f
join Activity a
on f.player_id = a.player_id
and a.event_date = date_add(
    f.first_date,
    interval 1 day
);
```

INNER JOIN removes players without matching
Day-1 activity records.

Both counts then represent retained players.

This incorrectly produces 1.00 whenever
matching players exist.

A LEFT JOIN preserves the required denominator.

Alternatively, an INNER JOIN can be used if the
total player count is obtained independently.

## Common Incorrect Approach 13: Comparing Only Day Numbers

```sql
day(event_date) - day(first_login) = 1
```

This ignores month and year boundaries.

For example:

First login = January 31

Return date = February 1

DAY(February 1) - DAY(January 31)

= 1 - 31

= -30

The dates are consecutive, but the calculation
incorrectly rejects them.

Use DATEDIFF() or DATE_ADD().

## Common Incorrect Approach 14: Filtering a Window Function in WHERE

```sql
select player_id,
       min(event_date) over (
           partition by player_id
       ) as first_login
from Activity
where datediff(event_date, first_login) = 1;
```

WHERE is logically processed before window
function results become available.

The first_login alias cannot be used in this
manner at the same query level.

Use a CTE or derived table before filtering.

Additionally, preserve or independently calculate
the total player population for the denominator.

## Logical Query Execution Order

The original solution contains two query levels.

### Inner Query

1. FROM: Access the Activity table.
2. Window partitioning:
   Separate records logically by player_id.
3. Window function evaluation:
   Calculate MIN(event_date) for every partition.
4. DATEDIFF():
   Calculate the difference from the first login.
5. Boolean comparison:
   Determine whether the difference equals one.
6. SELECT:
   Return player_id and player_login.

The window function preserves individual
activity records.

### Outer Query

1. FROM: Access the derived table new_table.
2. SUM():
   Calculate the number of successful Day-1 indicators.
3. COUNT(DISTINCT):
   Calculate the total number of unique players.
4. Division:
   Calculate the retention fraction.
5. ROUND():
   Round the final fraction.
6. SELECT:
   Return fraction.

The physical execution order may differ because
the optimizer can choose alternative strategies.

## Complexity Analysis

Let:

- N = Total number of activity records.
- P = Number of distinct players.
- K = Number of players returning on Day 1.

The inner query logically preserves N records.

The final result contains one aggregate row.

### Window Function Evaluation

The database must identify partitions
according to player_id.

If sorting is required:

Sorting Complexity: O(N log N)

Once records are organized into partitions,
the minimum date calculation and indicator
evaluation require O(N) work.

### Final Aggregation

SUM(player_login):

O(N)

COUNT(DISTINCT player_id):

Expected O(N) with efficient hash-based
distinct tracking.

Additional distinct tracking space:

O(P)

### Overall Time Complexity

If window partitioning requires sorting:

O(N log N)

If an efficient execution strategy can process
already ordered partitions and track distinct
players without additional sorting:

O(N) processing may be possible.

### Auxiliary Space Complexity

Distinct player tracking:

O(P)

Window buffering, sorting and derived-table
materialization may require additional space.

Depending on the execution strategy,
intermediate storage may reach O(N).

Therefore, it would be misleading to claim
that every execution uses only O(P) total space.

### GROUP BY and JOIN Approach

Calculating first login dates:

Expected O(N) using efficient hash aggregation.

With P first-login records and indexed
Day-1 lookups:

O(P log(N + 1))

A possible overall cost is:

O(N + P log(N + 1))

Other join strategies may produce different costs.

### LEAD() and ROW_NUMBER() Approach

If sorting by player_id and event_date
is required:

O(N log N)

Window evaluation:

O(N)

Final player-level aggregation:

O(P)

Overall:

O(N log N)

These estimates describe possible algorithmic
strategies rather than guaranteed MySQL
execution plans.

Actual performance depends on indexes, memory,
data distribution, window execution strategies
and optimizer decisions.

## Performance Considerations

### 1. Existing Composite Primary Key

The Activity table has:

```sql
PRIMARY KEY (player_id, event_date)
```

This index structure is useful because:

- player_id identifies a player's activity.
- event_date orders activity dates within a player.
- Both columns are required by the original calculation.

The leading player_id column may support
player-specific lookups and grouping.

The complete composite key can support
exact player-date lookups.

Creating another identical index is unnecessary.

### 2. Index-Assisted First Login Lookup

A query such as:

```sql
select player_id,
       min(event_date)
from Activity
group by player_id;
```

may benefit from an index beginning with
player_id and containing event_date.

Depending on MySQL's optimizer and query
requirements, efficient index-based grouping
strategies may be available.

However, index availability does not guarantee
that every window function avoids sorting.

### 3. Avoid Unnecessary Columns

The calculation requires only:

- player_id
- event_date

device_id and games_played are unnecessary.

The original query correctly avoids retrieving
these unrelated columns.

### 4. Window Functions vs GROUP BY

The window approach logically preserves
all activity records.

The GROUP BY approach first reduces the
dataset to one record per player.

For players with very large activity histories,
early aggregation may reduce intermediate
processing in some execution plans.

The grouped approach can then perform
exact player-date lookups for Day-1 activity.

However, it also introduces a join.

Neither approach is inherently faster.

### 5. DATE_ADD() for Indexed Matching

Consider:

```sql
a.event_date = date_add(
    f.first_date,
    interval 1 day
)
```

The indexed Activity event_date column is
compared directly with a calculated target date.

Together with player_id, this may support
an efficient composite-key lookup.

A formulation such as:

```sql
datediff(a.event_date, f.first_date) = 1
```

applies a function to the activity date.

This may make direct indexed date matching
more difficult.

Actual optimizer behavior should be verified
rather than assumed.

### 6. Precomputed First Login Dates

For a production analytics system, the first
login date could be stored in a separate
player summary table.

Illustrative schema:

```sql
create table PlayerSummary (
    player_id int primary key,
    first_login_date date not null,
    day_1_retained boolean not null default false
);
```

This is not part of the original problem.

Such a summary can reduce repeated calculations
over large activity histories.

However, maintaining accurate summary data requires
handling:

- Late-arriving activity records.
- Corrected event timestamps.
- Duplicate events.
- Changes to the recorded first login.
- Concurrent updates.
- Data reconciliation.
- Retention cohort maturity.

### 7. Inspect the Execution Plan

```sql
explain
select round(
           sum(player_login) /
           count(distinct player_id),
           2
       ) as fraction
from (
    select player_id,
           datediff(
               event_date,
               min(event_date) over (
                   partition by player_id
               )
           ) = 1 as player_login
    from Activity
) as new_table;
```

EXPLAIN can help identify:

- Table and index scans.
- Window function processing.
- Sorting operations.
- Derived-table processing.
- Estimated rows examined.
- Temporary table usage.
- Aggregation strategies.

Additional indexes and schema changes are not
necessary for submitting the LeetCode solution.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Every player returns on Day 1 | Fraction is 1.00 |
| No player returns on Day 1 | Fraction is 0.00 |
| One player returns on Day 1 | Fraction is 1.00 |
| One player never returns | Fraction is 0.00 |
| Player logs in only once | Include in denominator |
| Player returns two days later | Does not qualify |
| Player returns seven days later | Does not qualify |
| Player returns on Day 1 and later days | Count once |
| Player has a later consecutive streak | Does not qualify unless Day 1 exists |
| Player changes devices | Evaluate normally |
| Player plays zero games | Login still qualifies |
| First login is January 31 | February 1 is valid Day 1 |
| First login is December 31 | January 1 is valid Day 1 |
| First login is February 28 in a leap year | February 29 is valid Day 1 |
| Activity records are unordered | MIN() still finds earliest login |
| Different players share login dates | Evaluate independently |
| Two out of three players return | Fraction is 0.67 |
| Activity table is empty, if allowed | Original aggregate result is NULL |

Duplicate daily activity records for the same
player are prevented by the composite primary key.

If multiple sessions per day were allowed,
the numerator would require duplicate-safe
player counting.

## Interview Follow-up Questions

### 1. What is the main challenge in this problem?

Identifying each player's first login date
and checking whether the player returned
on the immediately following calendar day.

### 2. Why did you use MIN()?

MIN(event_date) identifies the earliest login date
among a player's activity records.

### 3. Why did you use a window function?

The first login date must be available alongside
individual activity records.

A window function preserves those records,
whereas GROUP BY collapses them.

### 4. What does OVER() do?

OVER() defines the window across which
a function is evaluated.

It allows aggregate functions such as MIN()
to operate as window functions.

### 5. What does PARTITION BY player_id do?

It logically separates activity records
according to their players.

The minimum login date is calculated
independently for each player.

### 6. Why is ORDER BY unnecessary inside MIN() OVER()?

The minimum date across an entire partition
does not depend on row ordering.

The original window expression includes
all records belonging to that player.

### 7. What is the difference between GROUP BY
and PARTITION BY?

GROUP BY reduces records into aggregate groups.

PARTITION BY defines groups for window
calculations while retaining individual rows.

### 8. What does DATEDIFF() return?

In MySQL, DATEDIFF(date1, date2) returns the
difference in calendar days between the dates.

The date components are used in the calculation.

### 9. Why compare DATEDIFF() with exactly 1?

The requirement is to identify activity
on the calendar day immediately after
the first login.

Other positive differences do not qualify.

### 10. Can DATE_ADD() replace DATEDIFF()?

Yes.

```sql
event_date = date_add(
    first_login,
    interval 1 day
)
```

This directly compares the activity date
with the required return date.

### 11. Why can a Boolean expression be summed?

MySQL represents TRUE and FALSE as 1 and 0
in numeric expressions.

SUM() adds the successful indicators.

### 12. Why does SUM(player_login) count players
instead of activity records?

The composite primary key guarantees that
a player can have only one record on
the required Day-1 date.

Therefore, each qualifying player contributes
exactly one successful indicator.

### 13. What if multiple sessions per player per day
were allowed?

The original numerator could overcount.

We could instead use:

```sql
count(
    distinct case
        when player_login = 1 then player_id
    end
)
```

Another option is calculating MAX(player_login)
for each player before the final aggregation.

### 14. Why did you use COUNT(DISTINCT player_id)?

The Activity table can contain multiple records
for the same player.

The denominator must represent unique players,
not activity records.

### 15. Why not use COUNT(*)?

COUNT(*) would count every activity record
in the original derived table.

That is not the required denominator.

### 16. Why not use AVG(player_login)?

The derived table still contains multiple
records per player.

AVG() would calculate the proportion of
qualifying activity records.

It would not calculate player retention.

### 17. When can AVG() be used correctly?

When the input contains exactly one binary
retention indicator per player.

For example, after grouping by player_id
and calculating MAX(player_login).

### 18. Why did you use a derived table?

It separates the window function calculation
from the final aggregate calculation.

The outer query can aggregate the calculated
player_login values.

### 19. Can this problem be solved without window functions?

Yes.

Calculate first login dates using GROUP BY
and MIN(), then join or compare the resulting
player-date pairs with Activity.

### 20. Why does the GROUP BY approach use LEFT JOIN?

All players must contribute to the denominator,
including players who never return.

LEFT JOIN preserves those players.

### 21. What is the composite primary key in this problem?

```sql
PRIMARY KEY (player_id, event_date)
```

It uniquely identifies a player's daily
activity record.

### 22. Why is player_id alone not a primary key?

A player can have activity records on
multiple dates.

player_id alone cannot uniquely identify
an individual activity record.

### 23. What is LEAD()?

LEAD() retrieves a value from a subsequent row
within an ordered window partition.

It can be used to retrieve the next available
login date of a player.

### 24. What is LAG()?

LAG() retrieves a value from a previous row
within an ordered window partition.

It can be used to calculate differences
between successive activity dates.

### 25. What is the difference between LEAD()
and DATE_ADD()?

LEAD() retrieves the next existing activity date.

DATE_ADD() calculates a specific calendar date.

For example:

Current login = January 1

Next existing login = January 5

LEAD() returns January 5.

DATE_ADD(current_login, INTERVAL 1 DAY)
returns January 2.

The two dates need not be equal.

### 26. Can consecutive activity records represent
non-consecutive calendar days?

Yes.

A player's next recorded login may occur
several days after the previous login.

Date comparisons are necessary to verify
actual calendar-day continuity.

### 27. Does a player qualify if they return using
a different device?

Yes.

The requirement concerns player identity,
not device identity.

### 28. Does a login count if games_played equals zero?

Yes.

The Activity record still represents a login.

The number of games played does not affect
retention eligibility.

### 29. Why is multiplication by 100 unnecessary?

The problem requests a fraction between 0 and 1.

Multiplying by 100 would convert the fraction
into a percentage.

### 30. How would you calculate Day-7 retention?

Replace the Day-1 comparison with:

```sql
datediff(
    event_date,
    min(event_date) over (
        partition by player_id
    )
) = 7
```

The remaining calculation can stay unchanged
under the same daily uniqueness constraint.

### 31. How would you calculate Day-1, Day-7 and
Day-30 retention in a single query?

```sql
with player_activity as (
    select player_id,
           datediff(
               event_date,
               min(event_date) over (
                   partition by player_id
               )
           ) as days_since_first_login
    from Activity
)
select
    round(
        sum(days_since_first_login = 1) /
        count(distinct player_id),
        2
    ) as day_1_retention,

    round(
        sum(days_since_first_login = 7) /
        count(distinct player_id),
        2
    ) as day_7_retention,

    round(
        sum(days_since_first_login = 30) /
        count(distinct player_id),
        2
    ) as day_30_retention

from player_activity;
```

Multiple retention metrics are calculated
using conditional aggregation.

For real-world analytics, each metric should
also consider whether players have had enough
observation time to reach the corresponding day.

### 32. How would you calculate rolling Day-1 retention?

```sql
with player_activity as (
    select player_id,
           min(event_date) over (
               partition by player_id
           ) as first_login,
           event_date
    from Activity
)
select round(
           count(
               distinct case
                   when event_date > first_login
                   then player_id
               end
           ) * 1.0 /
           count(distinct player_id),
           2
       ) as fraction
from player_activity;
```

This counts players who returned at any point
after their first login date.

DISTINCT prevents multiple later logins from
overcounting the same player.

### 33. How would you find players who never returned
after their first login?

```sql
select player_id
from Activity
group by player_id
having count(*) = 1;
```

Since each player has at most one record per day,
a player with only one activity record never
returned on a later date within the available data.

### 34. How would you retrieve the first and second
login dates of each player?

```sql
with ranked_activity as (
    select player_id,
           event_date,
           row_number() over (
               partition by player_id
               order by event_date
           ) as rn
    from Activity
)
select player_id,
       min(
           case
               when rn = 1 then event_date
           end
       ) as first_login,
       min(
           case
               when rn = 2 then event_date
           end
       ) as second_login
from ranked_activity
group by player_id;
```

Players with only one login receive NULL
as second_login.

### 35. How would you retrieve only Day-1 retained players?

```sql
with first_login as (
    select player_id,
           min(event_date) as first_date
    from Activity
    group by player_id
)
select f.player_id
from first_login f
join Activity a
on a.player_id = f.player_id
and a.event_date = date_add(
    f.first_date,
    interval 1 day
);
```

INNER JOIN is appropriate because this modified
requirement asks only for retained players.

### 36. How would you identify non-retained players?

```sql
with first_login as (
    select player_id,
           min(event_date) as first_date
    from Activity
    group by player_id
)
select f.player_id
from first_login f
left join Activity a
on a.player_id = f.player_id
and a.event_date = date_add(
    f.first_date,
    interval 1 day
)
where a.player_id is null;
```

This uses the anti-join pattern.

It retrieves players with no matching activity
on their required Day-1 return date.

### 37. How would you calculate the average number
of days between the first and second login?

```sql
with player_logins as (
    select player_id,
           event_date,
           lead(event_date) over (
               partition by player_id
               order by event_date
           ) as next_login,
           row_number() over (
               partition by player_id
               order by event_date
           ) as rn
    from Activity
)
select round(
           avg(datediff(next_login, event_date)),
           2
       ) as average_return_days
from player_logins
where rn = 1;
```

Players who never return have NULL next_login.

AVG() ignores those NULL values.

Therefore, the metric represents the average
return time among players who returned.

### 38. How would you calculate Day-1 retention by
first-login date?

```sql
with first_login as (
    select player_id,
           min(event_date) as first_date
    from Activity
    group by player_id
)
select f.first_date,
       count(*) as total_players,
       count(a.player_id) as retained_players,
       round(
           count(a.player_id) * 1.0 / count(*),
           2
       ) as day_1_retention
from first_login f
left join Activity a
on f.player_id = a.player_id
and a.event_date = date_add(
    f.first_date,
    interval 1 day
)
group by f.first_date
order by f.first_date;
```

Players are grouped according to the date
on which they first logged in.

This introduces cohort-based retention analysis.

### 39. What is cohort analysis?

Cohort analysis groups users sharing a common
characteristic or starting event.

For example:

- Users who registered on the same date.
- Customers who made their first purchase
  during the same month.
- Players who installed a game during the
  same week.

Retention can then be measured independently
for every cohort.

This helps compare engagement across
different user populations and periods.

### 40. Is the average of daily cohort retention
rates equal to overall retention?

Not necessarily.

Consider:

Cohort A:

10 players, 8 retained.

Retention = 0.80

Cohort B:

90 players, 18 retained.

Retention = 0.20

Simple average of cohort retention rates:

(0.80 + 0.20) / 2 = 0.50

Overall retention:

(8 + 18) / (10 + 90)

= 26 / 100

= 0.26

Overall retention must account for
different cohort sizes.

This relates directly to weighted averages.

### 41. What is right-censoring in retention analytics?

A newly registered player may not yet have had
enough time to reach the required return day.

For example, a player who first logs in today
cannot be evaluated conclusively for Day-7
retention today.

Including such players as failures can
artificially reduce the measured retention rate.

Production systems often restrict each retention
metric to cohorts with sufficient observation time.

The original LeetCode problem does not require
such an additional eligibility filter.

### 42. How would you optimize this query for
millions of activity records?

Possible approaches include:

- Using the existing composite primary key.
- Aggregating first login dates before joining.
- Using exact player-date index lookups.
- Maintaining a player-level first-login summary.
- Precomputing retention cohort metrics.
- Evaluating window function sorting costs.
- Inspecting actual execution plans.

The appropriate strategy depends on the workload,
data distribution, available memory and reporting
consistency requirements.

## Relationship With Previous Problems

### 1174. Immediate Food Delivery II

Used:

```sql
min(order_date)
```

to identify the first order of every customer.

The current problem uses:

```sql
min(event_date) over (
    partition by player_id
)
```

to identify the first login date while
preserving later activity records.

Both problems demonstrate first-occurrence analysis.

### 197. Rising Temperature

Used:

```sql
datediff(w1.recordDate, w2.recordDate) = 1
```

to compare consecutive calendar dates.

The current problem uses the same date
difference concept to identify next-day activity.

However, the comparison is made against
each player's first login date.

### 1934. Confirmation Rate

Used:

```sql
avg(if(action = 'confirmed', 1, 0))
```

to calculate a proportion of successful events.

The current problem also uses binary indicators.

However, AVG() cannot be applied directly
because the required denominator is the number
of distinct players rather than activity records.

### 1633. Percentage of Users Attended a Contest

Used a participant count divided by the
total user population.

Similarly, this problem divides retained
players by the total player population.

Both demonstrate the importance of choosing
the correct denominator.

### 1211. Queries Quality and Percentage

Used conditional aggregation to calculate
poor-query percentages.

The current problem uses a Boolean condition
inside the intermediate calculation and
aggregates its result using SUM().

### 1193. Monthly Transactions I

Used:

```sql
sum(if(state = 'approved', 1, 0))
```

to count qualifying transaction records.

The current problem uses:

```sql
sum(player_login)
```

to count qualifying next-day activity records.

Both demonstrate conditional counting.

### 1251. Average Selling Price

Introduced weighted averages.

In cohort retention analysis, the overall
retention rate is a weighted average of
individual cohort retention rates, with
cohort sizes acting as weights.

### 1075. Project Employees I

Used GROUP BY and AVG() to produce
one average per project.

The current problem introduces a different
aggregation technique using window functions,
which preserve individual activity records.

## Key Takeaways

- First-occurrence analysis identifies the earliest
  event associated with an entity.
- MIN() identifies the earliest date.
- Window functions preserve individual records.
- OVER() defines the window for a calculation.
- PARTITION BY creates logical window partitions.
- GROUP BY collapses records into aggregate groups.
- MIN() OVER(PARTITION BY ...) calculates a
  group-level minimum alongside individual records.
- ORDER BY is unnecessary for an entire-partition minimum.
- Window frames determine which rows participate
  in window calculations.
- DATEDIFF() calculates calendar-day differences.
- DATE_ADD() calculates a target future date.
- Date functions handle month and year boundaries.
- MySQL Boolean expressions can produce 1 and 0.
- SUM() of binary indicators counts successful conditions.
- COUNT(DISTINCT column) counts unique non-NULL values.
- Composite primary keys can prevent overcounting.
- A correct numerator must represent the intended entity.
- A correct denominator must represent the entire
  relevant population.
- AVG() is appropriate only when its input
  granularity matches the required metric.
- Derived tables separate different calculation stages.
- CTEs improve the readability of complex queries.
- LEAD() retrieves subsequent values.
- LAG() retrieves previous values.
- ROW_NUMBER() identifies sequential records.
- Consecutive rows do not necessarily represent
  consecutive calendar dates.
- Exact-day retention differs from rolling retention.
- Retention is different from login streak analysis.
- Cohort analysis groups users by a shared starting event.
- Overall retention rates must account for cohort sizes.
- Right-censoring matters in production retention analytics.
- Window functions and CTEs require appropriate
  database version support.
- Composite indexes may support efficient
  player-date lookups.
- SQL query performance depends on the actual
  physical execution plan.
