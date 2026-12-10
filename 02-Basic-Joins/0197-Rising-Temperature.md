# 197. Rising Temperature

## Problem Link

[LeetCode - Rising Temperature](https://leetcode.com/problems/rising-temperature/)

**Difficulty:** Easy

**SQL Concepts:** SELF JOIN, INNER JOIN, DATEDIFF(), DATE_ADD(), DATE_SUB(), LAG(), Window Functions, Date Manipulation

## Problem Understanding

We are given the following table:

### Weather

| Column      | Data Type |
|-------------|-----------|
| id          | int       |
| recordDate  | date      |
| temperature | int       |

- id uniquely identifies each record.
- No two records have the same recordDate.
- Each record contains the temperature for a particular day.

We need to retrieve the IDs of records whose temperature
is higher than the temperature on the previous calendar day.

The previous calendar day must exist in the table.

The result can be returned in any order.

## Intuition

We need to compare the temperature of one row with
the temperature of another row in the same table.

A normal WHERE condition cannot directly compare
values belonging to two different rows.

Since both the current day's temperature and the
previous day's temperature are stored in the Weather
table, we can join the table with itself.

This operation is known as a SELF JOIN.

We create two logical references to the Weather table:

- w1 represents the current day.
- w2 represents the previous day.

The DATEDIFF() function ensures that the difference
between their dates is exactly one day.

Once consecutive dates are matched, we compare
their temperatures and retain records where the
current day's temperature is higher.

## Observations

- Both temperatures belong to the same table.
- SELF JOIN allows comparison between different rows
  of the same table.
- w1 represents the current day's record.
- w2 represents the previous day's record.
- DATEDIFF(w1.recordDate, w2.recordDate) = 1 ensures
  that the records represent consecutive calendar days.
- The order of arguments in DATEDIFF() matters.
- The temperature must be strictly greater than
  the previous day's temperature.
- Equal temperatures do not qualify.
- IDs are not guaranteed to be consecutive or
  arranged chronologically.
- Dates may be missing from the table.
- Only id from the current day's record is required.
- DISTINCT is unnecessary because recordDate is unique.
- No GROUP BY or ORDER BY clause is required.

## Approach

1. Access the Weather table using the alias w1.
2. Join the same Weather table using the alias w2.
3. Match records whose date difference is exactly one day.
4. Check whether w1.temperature is greater than
   w2.temperature.
5. Retrieve w1.id for every qualifying record.

## Dry Run

### Example Input: Weather

| id | recordDate | temperature |
|----|------------|-------------|
| 1  | 2015-01-01 | 10          |
| 2  | 2015-01-02 | 25          |
| 3  | 2015-01-03 | 20          |
| 4  | 2015-01-04 | 30          |

### Step 1: Create Two Logical Table References

Weather w1 represents the current day.

Weather w2 represents the previous day.

Both aliases refer to the same underlying table.

The table is not physically duplicated.

### Step 2: Match Consecutive Dates

Apply the joining condition:

DATEDIFF(w1.recordDate, w2.recordDate) = 1

The candidate pairs satisfying this date condition are:

| w1.id | w1.recordDate | w2.id | w2.recordDate | DATEDIFF |
|-------|---------------|-------|---------------|----------|
| 2     | 2015-01-02    | 1     | 2015-01-01    | 1        |
| 3     | 2015-01-03    | 2     | 2015-01-02    | 1        |
| 4     | 2015-01-04    | 3     | 2015-01-03    | 1        |

Record 1 has no previous calendar day in the table,
so it does not have a matching record.

### Step 3: Compare Temperatures

Apply the second joining condition:

w1.temperature > w2.temperature

| Current ID | Current Temp | Previous Temp | Condition |
|------------|--------------|---------------|-----------|
| 2          | 25           | 10            | TRUE      |
| 3          | 20           | 25            | FALSE     |
| 4          | 30           | 20            | TRUE      |

- Record 2 qualifies because 25 > 10.
- Record 3 does not qualify because 20 < 25.
- Record 4 qualifies because 30 > 20.

### Step 4: Select Required Column

Retrieve w1.id from the qualifying joined records.

### Final Output

| id |
|----|
| 2  |
| 4  |

## SQL Solution

```sql
-- Retrieve the IDs of days with rising temperatures
select w1.id
from weather w1

-- Join the Weather table with itself
join weather w2

-- Match the current day with its previous calendar day
on datediff(w1.recordDate ,w2.recordDate )=1

-- Retain days with a higher temperature than yesterday
and w1.temperature  > w2.temperature
```

## Important Concept 1: SELF JOIN

A SELF JOIN is a join operation in which a table
is joined with itself.

It is useful when different rows of the same table
need to be compared or related.

SELF JOIN is not a separate SQL join keyword.

It is implemented using existing join types such as
INNER JOIN or LEFT JOIN, with different table aliases.

### General Syntax

```sql
SELECT a.column_name, b.column_name
FROM table_name a
JOIN table_name b
ON a.column_name = b.column_name;
```

In this problem:

- Both aliases refer to the Weather table.
- w1 represents the current day.
- w2 represents the previous day.

### Common Applications of SELF JOIN

- Comparing today's sales with yesterday's sales.
- Finding employees and their managers.
- Comparing salaries between employees.
- Finding consecutive dates.
- Identifying duplicate or related records.
- Comparing historical stock prices.
- Representing hierarchical relationships.

## Important Concept 2: DATEDIFF()

DATEDIFF() is a MySQL date function that returns
the difference between two dates in days.

### Syntax

```sql
DATEDIFF(date1, date2)
```

It calculates:

date1 - date2

### Examples

```sql
SELECT DATEDIFF('2025-01-02', '2025-01-01');
-- Output: 1

SELECT DATEDIFF('2025-01-01', '2025-01-02');
-- Output: -1

SELECT DATEDIFF('2025-01-01', '2025-01-01');
-- Output: 0

SELECT DATEDIFF('2025-01-05', '2025-01-01');
-- Output: 4
```

DATEDIFF() considers the date portions of its
arguments and ignores their time portions.

### Why DATEDIFF() = 1?

```sql
datediff(w1.recordDate, w2.recordDate) = 1
```

This ensures that w1.recordDate is exactly one
calendar day after w2.recordDate.

A difference greater than one would indicate
that one or more calendar dates are missing.

### Month and Year Boundaries

DATEDIFF() automatically handles changes in months
and years.

```sql
SELECT DATEDIFF('2025-02-01', '2025-01-31');
-- Output: 1

SELECT DATEDIFF('2026-01-01', '2025-12-31');
-- Output: 1
```

It also correctly handles leap years.

```sql
SELECT DATEDIFF('2024-03-01', '2024-02-29');
-- Output: 1
```

## Important Concept 3: DATE_ADD() and DATE_SUB()

MySQL provides functions to add or subtract
specific intervals from dates.

### DATE_ADD()

```sql
SELECT DATE_ADD('2025-01-01', INTERVAL 1 DAY);
-- Output: 2025-01-02
```

### DATE_SUB()

```sql
SELECT DATE_SUB('2025-01-02', INTERVAL 1 DAY);
-- Output: 2025-01-01
```

These functions can also be used to match
consecutive calendar dates.

The following three conditions are logically equivalent
for the DATE columns in this problem:

```sql
DATEDIFF(w1.recordDate, w2.recordDate) = 1
```

```sql
w1.recordDate = DATE_ADD(w2.recordDate, INTERVAL 1 DAY)
```

```sql
w2.recordDate = DATE_SUB(w1.recordDate, INTERVAL 1 DAY)
```

## Important Concept 4: ON vs WHERE in INNER JOIN

The original query places both conditions
inside the ON clause.

```sql
on datediff(w1.recordDate, w2.recordDate) = 1
and w1.temperature > w2.temperature
```

We can alternatively place the temperature
comparison inside WHERE.

```sql
select w1.id
from weather w1
join weather w2
on datediff(w1.recordDate, w2.recordDate) = 1
where w1.temperature > w2.temperature;
```

For this INNER JOIN, both queries produce
the same result.

Using ON for the relationship between dates
and WHERE for filtering temperatures can make
the query easier to understand.

However, ON and WHERE are not always interchangeable
when using outer joins such as LEFT JOIN.

## Important Concept 5: Previous Row vs Previous Calendar Day

The previous available record is not necessarily
the previous calendar day.

Consider the following example:

| id | recordDate | temperature |
|----|------------|-------------|
| 1  | 2025-01-01 | 10          |
| 2  | 2025-01-03 | 25          |
| 3  | 2025-01-04 | 30          |

Although record 2 has a higher temperature than
record 1, January 2 is missing.

Therefore, record 2 must not be included.

Record 3 qualifies because:

- January 3 exists in the table.
- January 4 immediately follows January 3.
- 30 > 25.

### Expected Output

| id |
|----|
| 3  |

This distinction is one of the most important
edge cases in the problem.

## Alternative Approach 1: DATE_ADD()

```sql
select w1.id
from weather w1
join weather w2
on w1.recordDate = date_add(w2.recordDate, interval 1 day)
where w1.temperature > w2.temperature;
```

### Explanation

DATE_ADD() adds one day to the previous
record's date.

The result is compared with the current day's date.

If the dates match, the temperatures are compared.

This approach produces the same result as
the original DATEDIFF() solution.

It may also allow the database to use an index
on w1.recordDate for certain execution plans.

## Alternative Approach 2: DATE_SUB()

```sql
select w1.id
from weather w1
join weather w2
on w2.recordDate = date_sub(w1.recordDate, interval 1 day)
where w1.temperature > w2.temperature;
```

### Explanation

For each current day's record, DATE_SUB()
calculates the previous calendar date.

The query then finds the record corresponding
to that date and compares the temperatures.

This is another readable approach and may support
efficient indexed lookups on w2.recordDate.

## Alternative Approach 3: LAG() Window Function

LAG() retrieves a value from a preceding row
within an ordered set of records.

It is available in MySQL 8.0 and later.

```sql
select id
from (
    select id,
           recordDate,
           temperature,
           lag(recordDate) over (
               order by recordDate
           ) as previous_date,
           lag(temperature) over (
               order by recordDate
           ) as previous_temperature
    from weather
) w
where datediff(recordDate, previous_date) = 1
and temperature > previous_temperature;
```

### How It Works

1. Sort records logically by recordDate.
2. Use LAG(recordDate) to retrieve the previous
   available record's date.
3. Use LAG(temperature) to retrieve its temperature.
4. Ensure that the previous record belongs to
   the previous calendar day.
5. Compare the current and previous temperatures.

### Intermediate Result

| id | recordDate | temperature | previous_date | previous_temperature |
|----|------------|-------------|---------------|----------------------|
| 1  | 2015-01-01 | 10          | NULL          | NULL                 |
| 2  | 2015-01-02 | 25          | 2015-01-01    | 10                   |
| 3  | 2015-01-03 | 20          | 2015-01-02    | 25                   |
| 4  | 2015-01-04 | 30          | 2015-01-03    | 20                   |

### Output

| id |
|----|
| 2  |
| 4  |

### Important Observation

Using LAG(temperature) alone is insufficient.

LAG() retrieves the previous available row,
not necessarily the previous calendar day.

Therefore, the additional DATEDIFF() condition
is essential when dates may be missing.

Window functions are evaluated after WHERE in
the logical processing order of a query.

We use a derived table so the calculated LAG()
values can be filtered in the outer query.

## Alternative Approach 4: EXISTS

```sql
select w1.id
from weather w1
where exists (
    select 1
    from weather w2
    where w2.recordDate =
          date_sub(w1.recordDate, interval 1 day)
    and w1.temperature > w2.temperature
);
```

This correlated subquery checks whether a record
exists for the previous calendar day with a lower
temperature.

If such a record exists, the current day's ID
is included.

EXISTS directly expresses the requirement
of finding a qualifying previous-day record.

## Comparison of Approaches

| Approach | Handles Missing Dates | Main Advantage |
|----------|-----------------------|----------------|
| SELF JOIN + DATEDIFF() | Yes | Simple and intuitive |
| SELF JOIN + DATE_ADD() | Yes | Potential indexed date lookup |
| SELF JOIN + DATE_SUB() | Yes | Direct previous-day lookup |
| LAG() | Yes, with date validation | Useful window function technique |
| EXISTS | Yes | Direct existence check |

The original SELF JOIN solution is correct
and suitable for the problem.

The DATE_ADD() and DATE_SUB() approaches may be
preferable for performance when appropriate
date indexes are available.

Actual performance must be evaluated using
the database execution plan.

## Common Incorrect Approach 1: Joining Using ID

```sql
select w1.id
from weather w1
join weather w2
on w1.id = w2.id + 1
where w1.temperature > w2.temperature;
```

This approach assumes that consecutive IDs
represent consecutive dates.

However, IDs may not be chronological or consecutive.

Consider:

| id  | recordDate | temperature |
|-----|------------|-------------|
| 10  | 2025-01-01 | 10          |
| 25  | 2025-01-02 | 20          |

Record 25 should qualify even though its ID
is not one greater than the previous record's ID.

Therefore, comparisons must use recordDate.

## Common Incorrect Approach 2: Reversed DATEDIFF()

```sql
datediff(w2.recordDate, w1.recordDate) = 1
```

This condition makes w2 the day after w1.

Consequently, the query compares the current day
with the following day instead of yesterday.

The correct order is:

```sql
datediff(w1.recordDate, w2.recordDate) = 1
```

## Common Incorrect Approach 3: Using >=

```sql
w1.temperature >= w2.temperature
```

This incorrectly includes days whose temperature
is equal to the previous day's temperature.

The requirement is a strictly higher temperature.

Therefore, the correct operator is:

```sql
w1.temperature > w2.temperature
```

## Common Incorrect Approach 4: LAG() Without Date Validation

```sql
select id
from (
    select id,
           temperature,
           lag(temperature) over (
               order by recordDate
           ) as previous_temperature
    from weather
) w
where temperature > previous_temperature;
```

This query compares temperatures with the previous
available record.

If calendar dates are missing, it may compare
temperatures separated by multiple days.

The previous record's date must also be checked.

## Common Incorrect Approach 5: Comparing Day Numbers

```sql
day(w1.recordDate) - day(w2.recordDate) = 1
```

DAY() returns the day of the month.

This approach fails across month boundaries.

For example:

- January 31 has day number 31.
- February 1 has day number 1.

The difference between their day numbers is -30,
although the dates are consecutive.

DATEDIFF() correctly handles such calendar boundaries.

## Logical Query Execution Order

1. FROM: Access Weather using the alias w1.
2. JOIN: Access Weather again using the alias w2.
3. ON: Match consecutive calendar dates and
   compare their temperatures.
4. SELECT: Retrieve w1.id from matching records.

The database optimizer may choose a different
physical execution strategy while preserving
the same logical result.

## Complexity Analysis

Let N be the total number of rows in Weather.

Since recordDate is unique, each current day's
record can match at most one previous-day record.

### Original SELF JOIN Without Efficient Index Lookups

If the database uses a nested loop join and
compares every possible pair of records:

- Time Complexity: O(N^2)
- Auxiliary Space Complexity: O(1), excluding
  output storage and database execution buffers.

The actual database may use a different strategy.

### Indexed SELF JOIN Using DATE_ADD() or DATE_SUB()

Assuming a B-tree index on recordDate and an
indexed lookup for each current day's record:

- Time Complexity: O(N log N)
- Auxiliary space depends on the execution strategy.

### LAG() Window Function

If the database needs to sort records by recordDate:

- Sorting: O(N log N)
- Processing window values: O(N)
- Overall Time Complexity: O(N log N)

If the required ordering is already available,
sorting may be avoided.

Window execution may require additional memory
or temporary storage.

### Hash-Based Date Lookup

An equality-based date join may also support
a hash-based execution strategy.

Assuming efficient hash lookups:

- Expected Time Complexity: O(N)
- Auxiliary Space Complexity: O(N)

These complexities describe possible execution
strategies, not guaranteed MySQL execution plans.

## Performance Considerations

The original joining condition applies DATEDIFF()
to columns from both table references.

```sql
datediff(w1.recordDate, w2.recordDate) = 1
```

This expression may prevent the optimizer from
performing a straightforward indexed date lookup.

An alternative is to calculate the previous date
and compare it directly with an indexed column.

```sql
w2.recordDate = date_sub(w1.recordDate, interval 1 day)
```

A suitable index could be:

```sql
CREATE INDEX idx_weather_record_date
ON Weather(recordDate);
```

In a production database, a UNIQUE index could also
enforce the requirement that recordDate is unique.

Creating an additional index is not necessary
for submitting the LeetCode solution.

### EXPLAIN

The database execution plan can be inspected using:

```sql
explain
select w1.id
from weather w1
join weather w2
on w2.recordDate =
   date_sub(w1.recordDate, interval 1 day)
where w1.temperature > w2.temperature;
```

EXPLAIN helps determine whether the database is
using indexes, table scans or other join strategies.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Previous calendar day is missing | Exclude |
| Current temperature is higher | Include |
| Current temperature is lower | Exclude |
| Both temperatures are equal | Exclude |
| Only one record exists | Empty result |
| Weather table is empty | Empty result |
| IDs are non-consecutive | Compare using dates |
| Records are inserted out of order | Compare using dates |
| Dates cross a month boundary | Compare normally |
| Dates cross a year boundary | Compare normally |
| Dates include February 29 | Compare normally |
| Temperatures are negative | Compare normally |

For example:

Previous temperature: -10
Current temperature: -5

Since -5 > -10, the current day's record qualifies.

If either temperature is NULL, an ordinary greater-than
comparison evaluates to UNKNOWN and does not produce
a qualifying match.

## Interview Follow-up Questions

### 1. Why did you use SELF JOIN?

Both the current and previous day's temperatures
are stored in the same table.

SELF JOIN allows us to compare different rows
of that table.

### 2. Is SELF JOIN a separate SQL keyword?

No. SELF JOIN is a technique that uses existing
join operators with multiple aliases of the same table.

### 3. Why not compare consecutive IDs?

IDs do not necessarily represent chronological order
or consecutive calendar dates.

### 4. What does DATEDIFF() return?

In MySQL, DATEDIFF() returns the difference between
the date portions of two arguments in days.

### 5. What happens if yesterday's record is missing?

The joining condition cannot find a matching row.

Because the query uses INNER JOIN, that day's record
is excluded.

### 6. Can we use LEFT JOIN instead?

Yes, but we would need to ensure that a qualifying
previous-day record exists.

For example:

```sql
select w1.id
from weather w1
left join weather w2
on datediff(w1.recordDate, w2.recordDate) = 1
where w1.temperature > w2.temperature;
```

The WHERE condition excludes unmatched rows because
their previous temperatures are NULL.

INNER JOIN expresses the requirement more directly.

### 7. Why is DISTINCT unnecessary?

recordDate is unique.

Each current day's record can therefore match at most
one previous calendar day's record.

### 8. Can this problem be solved using window functions?

Yes. LAG() can retrieve the previous record's date
and temperature.

However, the date difference must still be validated.

### 9. Is LAG() always faster than SELF JOIN?

No.

Performance depends on indexing, sorting, memory,
database statistics and execution plans.

### 10. How would you optimize the original query?

An alternative is to use DATE_ADD() or DATE_SUB()
with an equality comparison against recordDate.

With an appropriate index, this may allow efficient
date lookups.

The improvement should be verified using EXPLAIN
or EXPLAIN ANALYZE.

### 11. What if the requirement were to find days
with falling temperatures?

Change the temperature comparison to:

```sql
w1.temperature < w2.temperature
```

### 12. What if we wanted the temperature difference
instead of only the ID?

```sql
select w1.id,
       w1.temperature - w2.temperature as temperature_change
from weather w1
join weather w2
on datediff(w1.recordDate, w2.recordDate) = 1;
```

This calculates the temperature change for every
record having a previous calendar day's record.

## Key Takeaways

- SELF JOIN allows comparison between rows of the same table.
- SELF JOIN is a technique, not a separate SQL keyword.
- Different aliases distinguish logical table references.
- DATEDIFF() calculates the difference between dates.
- The order of DATEDIFF() arguments matters.
- DATE_ADD() and DATE_SUB() perform date arithmetic.
- Date functions correctly handle calendar boundaries.
- Previous available row and previous calendar day
  are different concepts.
- IDs should not be used as substitutes for dates.
- INNER JOIN excludes records without matching counterparts.
- LAG() retrieves values from preceding ordered rows.
- Window functions must be used carefully when dates
  may be missing.
- Functions applied to indexed columns may affect
  index utilization.
- EXPLAIN helps evaluate database execution strategies.
- SQL query performance depends on the physical
  execution plan.
