# 1661. Average Time of Process per Machine

## Problem Link

[LeetCode - Average Time of Process per Machine](https://leetcode.com/problems/average-time-of-process-per-machine/)

**Difficulty:** Easy

**SQL Concepts:** SELF JOIN, INNER JOIN, AVG(), ROUND(), GROUP BY, Aggregate Functions, Composite Primary Keys, Conditional Aggregation

## Problem Understanding

We are given the following table:

### Activity

| Column        | Data Type |
|---------------|-----------|
| machine_id    | int       |
| process_id    | int       |
| activity_type | enum      |
| timestamp     | float     |

- (machine_id, process_id, activity_type) is the
  composite primary key.
- Each machine runs one or more processes.
- activity_type contains either 'start' or 'end'.
- timestamp represents time in seconds.
- Every process has a start and an end record.
- The start timestamp is less than or equal to
  the end timestamp.

We need to calculate the average processing time
for every machine.

Processing Time = End Timestamp - Start Timestamp

Average Processing Time =
Sum of Process Durations / Number of Processes

The result must contain:

- machine_id
- processing_time, rounded to three decimal places.

The result can be returned in any order.

## Intuition

The start and end timestamps of a process are
stored in separate rows of the same table.

To calculate the duration of a process, we need
to bring its start and end timestamps together.

Since both records belong to the Activity table,
we can perform a SELF JOIN.

We create two logical references:

- a1 represents the start activity.
- a2 represents the end activity.

We match records using both machine_id and process_id
to ensure that they belong to the same process
running on the same machine.

After matching the records, we calculate each
process duration by subtracting the start timestamp
from the end timestamp.

Finally, GROUP BY groups the processes by machine,
AVG() calculates their average duration and ROUND()
rounds the result to three decimal places.

## Observations

- Start and end timestamps are stored in different rows.
- SELF JOIN allows us to combine those rows.
- process_id alone is insufficient for matching records.
- Different machines may have the same process_id.
- Both machine_id and process_id must match.
- a1.activity_type = 'start' identifies start records.
- a2.activity_type = 'end' identifies end records.
- The process duration is a2.timestamp - a1.timestamp.
- AVG() calculates the average duration.
- GROUP BY machine_id produces one result per machine.
- ROUND(value, 3) rounds the value to three decimal places.
- Start and end timestamps may be equal.
- A strict timestamp comparison is unnecessary.
- DISTINCT is unnecessary because each process has
  exactly one start and one end record.

## Approach

1. Access the Activity table using the alias a1.
2. Join the same table using the alias a2.
3. Match records having the same machine_id.
4. Match records having the same process_id.
5. Restrict a1 to start activities.
6. Restrict a2 to end activities.
7. Calculate each process duration using:

   a2.timestamp - a1.timestamp

8. Group the resulting records by a1.machine_id.
9. Calculate the average duration using AVG().
10. Round the average to three decimal places.
11. Rename the calculated column to processing_time.

## Dry Run

### Example Input: Activity

| machine_id | process_id | activity_type | timestamp |
|------------|------------|---------------|-----------|
| 0          | 0          | start         | 1.000     |
| 0          | 0          | end           | 2.250     |
| 0          | 1          | start         | 3.000     |
| 0          | 1          | end           | 4.500     |
| 1          | 0          | start         | 2.000     |
| 1          | 0          | end           | 3.000     |
| 1          | 1          | start         | 4.000     |
| 1          | 1          | end           | 5.500     |
| 2          | 0          | start         | 2.000     |
| 2          | 0          | end           | 2.000     |
| 2          | 1          | start         | 3.000     |
| 2          | 1          | end           | 5.000     |

### Step 1: Perform SELF JOIN

Match records using:

a1.machine_id = a2.machine_id

AND

a1.process_id = a2.process_id

Both records must belong to the same machine
and the same process.

### Step 2: Filter Activity Types

Apply the following conditions:

a1.activity_type = 'start'

a2.activity_type = 'end'

This ensures that every joined row contains
one start timestamp and one end timestamp.

### Intermediate Joined Table

| machine_id | process_id | Start Time | End Time |
|------------|------------|------------|----------|
| 0          | 0          | 1.000      | 2.250    |
| 0          | 1          | 3.000      | 4.500    |
| 1          | 0          | 2.000      | 3.000    |
| 1          | 1          | 4.000      | 5.500    |
| 2          | 0          | 2.000      | 2.000    |
| 2          | 1          | 3.000      | 5.000    |

### Step 3: Calculate Individual Process Durations

Duration = End Time - Start Time

| machine_id | process_id | Calculation   | Duration |
|------------|------------|---------------|----------|
| 0          | 0          | 2.250 - 1.000 | 1.250    |
| 0          | 1          | 4.500 - 3.000 | 1.500    |
| 1          | 0          | 3.000 - 2.000 | 1.000    |
| 1          | 1          | 5.500 - 4.000 | 1.500    |
| 2          | 0          | 2.000 - 2.000 | 0.000    |
| 2          | 1          | 5.000 - 3.000 | 2.000    |

### Step 4: Apply GROUP BY

Group the process durations by machine_id.

Machine 0:

- Process 0: 1.250
- Process 1: 1.500

Machine 1:

- Process 0: 1.000
- Process 1: 1.500

Machine 2:

- Process 0: 0.000
- Process 1: 2.000

### Step 5: Calculate Average Processing Time

Machine 0:

(1.250 + 1.500) / 2 = 1.375

Machine 1:

(1.000 + 1.500) / 2 = 1.250

Machine 2:

(0.000 + 2.000) / 2 = 1.000

### Step 6: Apply ROUND()

Round each average to three decimal places.

### Final Output

| machine_id | processing_time |
|------------|-----------------|
| 0          | 1.375           |
| 1          | 1.250           |
| 2          | 1.000           |

## SQL Solution

```sql
-- Calculate the average processing time for each machine
select a1.machine_id , round(avg(a2.timestamp  - a1.timestamp), 3) as processing_time
from activity a1

-- Join the Activity table with itself
join activity a2

-- Match records belonging to the same machine and process
on a1.machine_id = a2.machine_id
and a1.process_id = a2.process_id

#and a1.timestamp  < a2.timestamp

-- Match the start record with the corresponding end record
and a1.activity_type ='start'
and a2.activity_type ='end'

-- Calculate the average separately for each machine
group by a1.machine_id
```

## Important Concept 1: SELF JOIN

A SELF JOIN joins a table with itself using
different table aliases.

It allows us to compare or combine information
stored in different rows of the same table.

In this problem:

- a1 represents the start record.
- a2 represents the end record.

Although we use two aliases, the underlying
Activity table is not physically duplicated.

The SELF JOIN converts separate activity records
into a logical row containing both timestamps.

## Important Concept 2: Joining on Multiple Columns

A joining condition can contain multiple columns.

```sql
on a1.machine_id = a2.machine_id
and a1.process_id = a2.process_id
```

Both conditions must be satisfied.

### Why Is machine_id Necessary?

Consider the following records:

| machine_id | process_id | activity_type | timestamp |
|------------|------------|---------------|-----------|
| 0          | 1          | start         | 1.000     |
| 0          | 1          | end           | 2.000     |
| 1          | 1          | start         | 5.000     |
| 1          | 1          | end           | 8.000     |

Both machines have process_id = 1.

If we join using only process_id, a start record
from machine 0 could incorrectly match an end
record from machine 1.

This would produce incorrect process durations.

Therefore, both machine_id and process_id
must be included in the joining condition.

## Important Concept 3: Composite Primary Key

The Activity table has the following composite key:

```sql
PRIMARY KEY (machine_id, process_id, activity_type)
```

A composite primary key consists of multiple columns
whose combined values uniquely identify a record.

For a particular machine and process, we can have:

- One start record.
- One end record.

However, the same combination of machine_id,
process_id and activity_type cannot appear twice.

This guarantees that our SELF JOIN produces exactly
one start-end pair per process under the given constraints.

## Important Concept 4: ENUM Data Type

ENUM is a MySQL data type that restricts a column
to a predefined set of values.

In this problem:

```sql
activity_type ENUM('start', 'end')
```

The column represents the type of activity
associated with a process.

ENUM is useful for representing a fixed collection
of categories.

Other examples include:

- Order status
- Payment status
- User roles
- Task status

## Important Concept 5: AVG()

AVG() is an aggregate function that calculates
the arithmetic mean of non-NULL values.

### Syntax

```sql
AVG(expression)
```

For example, if the durations are:

| duration |
|----------|
| 2        |
| 4        |
| 6        |

Then:

AVG(duration) = (2 + 4 + 6) / 3 = 4

### Using Expressions Inside AVG()

Aggregate functions can operate on expressions,
not just individual columns.

```sql
avg(a2.timestamp - a1.timestamp)
```

For each joined row, SQL evaluates the difference
between the end and start timestamps.

AVG() then calculates the average of these differences
within each machine's group.

### AVG() and NULL

AVG() ignores NULL values.

For values:

2, NULL, 4

The average is:

(2 + 4) / 2 = 3

It is not divided by the total number of rows
when some expression values are NULL.

If all expression values are NULL, AVG() returns NULL.

## Important Concept 6: ROUND()

ROUND() rounds a numeric value to a specified
number of decimal places.

### Syntax

```sql
ROUND(number, decimal_places)
```

### Examples

```sql
SELECT ROUND(1.23456, 3);
-- Output: 1.235

SELECT ROUND(2.34567, 2);
-- Output: 2.35

SELECT ROUND(5.12345, 0);
-- Output: 5
```

In this problem:

```sql
round(avg(a2.timestamp - a1.timestamp), 3)
```

AVG() first calculates the average processing time.

ROUND() then rounds that average to three
decimal places.

## Important Concept 7: Rounding Before vs After Aggregation

These expressions are not generally equivalent:

```sql
ROUND(AVG(duration), 3)
```

```sql
AVG(ROUND(duration, 3))
```

The first calculates the average using the original
durations and rounds only the final result.

The second rounds individual durations before
calculating their average.

Rounding too early can introduce numerical errors.

### Example

Consider three durations:

- 1.2344
- 1.2344
- 1.2349

Using exact decimal arithmetic:

Average of original durations:

(1.2344 + 1.2344 + 1.2349) / 3

= 1.234566...

Rounded final result:

1.235

If each duration is rounded first:

- 1.234
- 1.234
- 1.235

Average:

(1.234 + 1.234 + 1.235) / 3

= 1.234333...

Rounded final result:

1.234

Therefore, rounding the final average is the
correct approach for this problem.

## Important Concept 8: GROUP BY

GROUP BY divides records into groups based on
one or more columns.

```sql
group by a1.machine_id
```

This creates one group for every machine.

AVG() then calculates the average processing
time independently for each group.

Without GROUP BY, we would calculate a single
average across all machines instead of one
average per machine.

## Important Concept 9: Why the Timestamp Condition Is Unnecessary

The original query contains the commented condition:

```sql
#and a1.timestamp  < a2.timestamp
```

The problem guarantees that every process has
a start and an end record.

It also guarantees that:

start_timestamp <= end_timestamp

Since we explicitly match start and end activities,
there is no need to compare their timestamps.

More importantly, using a strict less-than condition
would incorrectly exclude zero-duration processes.

### Example

| machine_id | process_id | activity_type | timestamp |
|------------|------------|---------------|-----------|
| 0          | 0          | start         | 5.000     |
| 0          | 0          | end           | 5.000     |
| 0          | 1          | start         | 6.000     |
| 0          | 1          | end           | 8.000     |

Process durations:

- Process 0: 5.000 - 5.000 = 0.000
- Process 1: 8.000 - 6.000 = 2.000

Correct average:

(0 + 2) / 2 = 1.000

If we use:

```sql
and a1.timestamp < a2.timestamp
```

Process 0 is excluded.

The calculated average becomes:

2 / 1 = 2.000

This is incorrect.

Therefore, identifying records using activity_type
is more reliable than identifying them through
a strict timestamp comparison.

## Alternative Approach 1: Move Activity Filters to WHERE

```sql
select a1.machine_id,
       round(avg(a2.timestamp - a1.timestamp), 3)
           as processing_time
from activity a1
join activity a2
on a1.machine_id = a2.machine_id
and a1.process_id = a2.process_id
where a1.activity_type = 'start'
and a2.activity_type = 'end'
group by a1.machine_id;
```

This separates the joining conditions from
the activity-type filtering conditions.

For this INNER JOIN, both approaches produce
the same result.

The original solution is equally valid.

## Alternative Approach 2: Conditional Aggregation Using CASE

We can solve the problem without a SELF JOIN.

```sql
select machine_id,
       round(
           sum(
               case
                   when activity_type = 'end'
                   then timestamp
                   else -timestamp
               end
           ) / count(distinct process_id),
           3
       ) as processing_time
from activity
group by machine_id;
```

### Mathematical Intuition

Suppose a machine runs N processes.

Each process has:

- Start timestamp S
- End timestamp E

The sum of all process durations is:

(E1 - S1) + (E2 - S2) + ... + (EN - SN)

Rearranging:

Sum of End Timestamps - Sum of Start Timestamps

Therefore:

Average Processing Time =
(Sum of End Timestamps - Sum of Start Timestamps) / N

The CASE expression makes end timestamps positive
and start timestamps negative.

SUM() calculates the total processing duration.

COUNT(DISTINCT process_id) calculates the number
of processes executed by each machine.

### Dry Run for Machine 0

| process_id | activity_type | timestamp | CASE Result |
|------------|---------------|-----------|-------------|
| 0          | start         | 1.000     | -1.000      |
| 0          | end           | 2.250     | 2.250       |
| 1          | start         | 3.000     | -3.000      |
| 1          | end           | 4.500     | 4.500       |

SUM:

-1.000 + 2.250 - 3.000 + 4.500 = 2.750

COUNT(DISTINCT process_id):

2

Average Processing Time:

2.750 / 2 = 1.375

This avoids the explicit join operation.

Its performance depends on grouping, distinct counting
and the database execution plan.

## Alternative Approach 3: Difference of Averages

```sql
select machine_id,
       round(
           avg(case
                   when activity_type = 'end'
                   then timestamp
               end)
           -
           avg(case
                   when activity_type = 'start'
                   then timestamp
               end),
           3
       ) as processing_time
from activity
group by machine_id;
```

This approach uses the mathematical property:

Average(E - S) = Average(E) - Average(S)

It works here because every process has exactly
one start and one end record.

Therefore, both averages have the same denominator.

### Dry Run for Machine 0

Average End Timestamp:

(2.250 + 4.500) / 2 = 3.375

Average Start Timestamp:

(1.000 + 3.000) / 2 = 2.000

Average Processing Time:

3.375 - 2.000 = 1.375

### Why Does CASE Without ELSE Work?

When the condition is false, CASE without ELSE
returns NULL.

AVG() ignores NULL values.

Therefore:

- The first AVG() considers only end timestamps.
- The second AVG() considers only start timestamps.

Using ELSE 0 would change the denominators
and produce incorrect results.

## Alternative Approach 4: Subquery and Conditional Aggregation

```sql
select machine_id,
       round(avg(duration), 3) as processing_time
from (
    select machine_id,
           process_id,
           max(case
                   when activity_type = 'end'
                   then timestamp
               end)
           -
           max(case
                   when activity_type = 'start'
                   then timestamp
               end) as duration
    from activity
    group by machine_id, process_id
) as process_times
group by machine_id;
```

### Explanation

1. Group records by machine_id and process_id.
2. Extract the end timestamp using conditional MAX().
3. Extract the start timestamp using conditional MAX().
4. Calculate the duration of each process.
5. Use the outer query to group processes by machine.
6. Calculate and round the average duration.

This approach makes the intermediate process-level
calculation explicit.

It is useful when individual process durations
need additional validation or processing.

## Comparison of Approaches

| Approach | Uses JOIN | Main Advantage |
|----------|-----------|----------------|
| SELF JOIN | Yes | Intuitive start-end matching |
| CASE + SUM | No | Direct total duration calculation |
| Difference of AVG | No | Concise conditional aggregation |
| Subquery + MAX | No | Explicit process-level aggregation |

All approaches are mathematically equivalent under
the problem's constraints, subject to floating-point
precision and rounding behavior.

The original SELF JOIN approach is excellent for
understanding relationships between rows.

Conditional aggregation may reduce the work required
for joining records, but actual performance must
be evaluated using the execution plan.

## Common Incorrect Approach 1: Joining Only by Process ID

```sql
select a1.machine_id,
       round(avg(a2.timestamp - a1.timestamp), 3)
           as processing_time
from activity a1
join activity a2
on a1.process_id = a2.process_id
where a1.activity_type = 'start'
and a2.activity_type = 'end'
group by a1.machine_id;
```

Different machines may share the same process_id.

This can incorrectly combine activities belonging
to different machines.

Both machine_id and process_id must be matched.

## Common Incorrect Approach 2: Missing Activity-Type Conditions

```sql
select a1.machine_id,
       avg(a2.timestamp - a1.timestamp)
           as processing_time
from activity a1
join activity a2
on a1.machine_id = a2.machine_id
and a1.process_id = a2.process_id
group by a1.machine_id;
```

For each process, this can generate four combinations:

- Start with Start
- Start with End
- End with Start
- End with End

For a process starting at 2 and ending at 5:

| a1 Type | a2 Type | Difference |
|---------|---------|------------|
| start   | start   | 0          |
| start   | end     | 3          |
| end     | start   | -3         |
| end     | end     | 0          |

Average:

(0 + 3 - 3 + 0) / 4 = 0

The actual process duration is 3.

Explicit activity-type conditions prevent these
incorrect combinations.

## Common Incorrect Approach 3: Reversing Timestamp Subtraction

```sql
avg(a1.timestamp - a2.timestamp)
```

This subtracts the end timestamp from
the start timestamp.

It produces negative durations for processes
with positive execution times.

The correct expression is:

```sql
avg(a2.timestamp - a1.timestamp)
```

## Common Incorrect Approach 4: Grouping by Process ID

```sql
group by a1.machine_id, a1.process_id
```

This produces a separate result for each process
of each machine.

The problem requires one average per machine.

Therefore, the final grouping should use
machine_id only.

## Common Incorrect Approach 5: Using SUM Instead of AVG

```sql
round(sum(a2.timestamp - a1.timestamp), 3)
```

SUM() calculates the total processing duration
for each machine.

The problem requires the average duration.

We must either use AVG() or divide the total
duration by the number of processes.

## Common Incorrect Approach 6: Dividing by Activity Rows

A process has two activity records:

- One start record.
- One end record.

Therefore, the number of activity rows is twice
the number of processes.

When calculating the total duration directly
from the original Activity table, dividing
by COUNT(*) would produce half the correct average.

We must count processes instead of activity records.

After the SELF JOIN, however, COUNT(*) correctly
counts processes because each joined row represents
one complete process.

## Logical Query Execution Order

Although the query starts with SELECT, its logical
processing order is:

1. FROM: Access Activity using alias a1.
2. JOIN: Access Activity again using alias a2.
3. ON: Match machine IDs, process IDs and activity types.
4. GROUP BY: Group matched records by machine_id.
5. AVG(): Calculate the average process duration.
6. ROUND(): Round the calculated average.
7. SELECT: Return machine_id and processing_time.

The database optimizer may choose a different physical
execution strategy while preserving the same result.

## Complexity Analysis

Let:

- N = Total number of rows in Activity.
- P = Total number of processes.
- M = Number of machines.

Every process has two activity records.

Therefore:

N = 2 * P

The SELF JOIN produces P matching start-end pairs.

### Nested Loop Join Without Indexes

If every start record is compared against
every potential end record:

- Time Complexity: O(N^2)
- Hash-based aggregation space: O(M)

This represents a possible inefficient execution plan.

### Indexed Nested Loop Join

The composite primary key contains:

(machine_id, process_id, activity_type)

The database may use this index to locate
the matching end record for each start record.

Assuming B-tree lookups:

- Time Complexity: O(N log N)
- Expected hash-based aggregation time: O(N)
- Aggregation space: O(M)

### Hash Join

A hash structure may be built using matching
machine IDs and process IDs.

Assuming efficient hash lookups and aggregation:

- Expected Time Complexity: O(N)
- Auxiliary Space Complexity: O(N + M)

### Conditional Aggregation

The difference-of-averages approach can process
activity records directly without an explicit join.

Assuming hash-based grouping:

- Expected Time Complexity: O(N)
- Auxiliary Space Complexity: O(M)

The CASE + SUM approach with COUNT(DISTINCT process_id)
may require additional storage or sorting for
distinct process IDs.

Actual MySQL performance depends on indexes,
available memory, table statistics, aggregation
strategies and the execution plan.

## Performance Considerations

### 1. Composite Index

The composite primary key is:

```sql
PRIMARY KEY (machine_id, process_id, activity_type)
```

This index may support efficient retrieval of
a process's corresponding start or end record.

### 2. Avoid Unnecessary Join Conditions

The explicit activity-type conditions are sufficient
to identify the correct start-end pairs.

A strict timestamp condition is unnecessary
and can affect correctness.

### 3. Avoid Early Rounding

Calculate durations and averages before applying
ROUND() to minimize unnecessary rounding errors.

### 4. Floating-Point Precision

The timestamp column uses FLOAT.

Floating-point numbers may not represent every
decimal value exactly.

As a result, mathematically equivalent expressions
can sometimes produce slightly different numerical
results near rounding boundaries.

In production systems requiring exact decimal
arithmetic, DECIMAL or integer-based time units
may be more appropriate.

### 5. Inspect the Execution Plan

Use EXPLAIN to examine the execution strategy.

```sql
explain
select a1.machine_id,
       round(avg(a2.timestamp - a1.timestamp), 3)
           as processing_time
from activity a1
join activity a2
on a1.machine_id = a2.machine_id
and a1.process_id = a2.process_id
and a1.activity_type = 'start'
and a2.activity_type = 'end'
group by a1.machine_id;
```

EXPLAIN can help identify:

- Table scans
- Index lookups
- Join strategies
- Estimated rows processed
- Temporary tables
- Sorting operations

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Machine has one process | Return its duration |
| Machine has multiple processes | Calculate their average |
| Same process ID on different machines | Match separately |
| Start and end timestamps are equal | Include zero duration |
| Every process has the same duration | Return that duration |
| Different machines have different process counts | Average independently |
| Timestamp has decimal values | Preserve precision before rounding |
| Records appear in random order | Join using IDs and activity type |
| Activity table is empty | Empty result |

Missing start or end records and duplicate activity
types for the same process are excluded by the
problem's constraints.

## Interview Follow-up Questions

### 1. Why did you use SELF JOIN?

The start and end timestamps are stored in separate
rows of the same table.

SELF JOIN allows us to combine those rows and
calculate the process duration.

### 2. Why do you join using both machine_id and process_id?

The same process_id may occur on different machines.

Using both columns ensures that start and end records
belong to the same process on the same machine.

### 3. Why are the activity_type conditions necessary?

Without them, start records could match other start
records, and end records could match other end records.

We specifically require a start-end pair.

### 4. Why did you comment out the timestamp comparison?

The activity-type conditions already identify
the start and end records.

A strict less-than condition would additionally
exclude valid zero-duration processes.

### 5. Why is AVG() used instead of SUM()?

SUM() calculates total processing duration.

AVG() calculates the average duration per process.

### 6. Why is GROUP BY required?

We need a separate average for every machine.

Without GROUP BY, AVG() would calculate one
overall average.

### 7. Why is ROUND() applied after AVG()?

Rounding individual process durations before
calculating the average can introduce errors.

The requirement is to round the final average.

### 8. Can this problem be solved without SELF JOIN?

Yes.

Conditional aggregation using CASE with SUM(),
AVG() or MAX() can produce the required result.

### 9. What is conditional aggregation?

Conditional aggregation uses expressions such as
CASE inside aggregate functions to include or
transform values according to specific conditions.

For example:

```sql
avg(case
        when activity_type = 'end'
        then timestamp
    end)
```

This calculates the average of end timestamps only.

### 10. Is AVG(end - start) equivalent to AVG(end) - AVG(start)?

Yes, mathematically, when both averages refer
to the same set of paired processes.

The problem guarantees exactly one start and
one end record per process.

Floating-point arithmetic may introduce small
numerical differences.

### 11. What if a process had multiple start or end records?

The SELF JOIN could produce multiple combinations,
incorrectly affecting the calculated average.

We would need additional information to associate
each start record with its corresponding end record,
such as an execution or attempt identifier.

The current composite primary key prevents
this situation.

### 12. What if we wanted the total processing time?

Replace AVG() with SUM().

```sql
select a1.machine_id,
       round(sum(a2.timestamp - a1.timestamp), 3)
           as total_processing_time
from activity a1
join activity a2
on a1.machine_id = a2.machine_id
and a1.process_id = a2.process_id
and a1.activity_type = 'start'
and a2.activity_type = 'end'
group by a1.machine_id;
```

### 13. What if we wanted the fastest and slowest process?

Use MIN() and MAX().

```sql
select a1.machine_id,
       min(a2.timestamp - a1.timestamp)
           as minimum_processing_time,
       max(a2.timestamp - a1.timestamp)
           as maximum_processing_time
from activity a1
join activity a2
on a1.machine_id = a2.machine_id
and a1.process_id = a2.process_id
and a1.activity_type = 'start'
and a2.activity_type = 'end'
group by a1.machine_id;
```

### 14. What if we wanted machines whose average time
is greater than 2 seconds?

Use HAVING to filter the aggregated result.

```sql
select a1.machine_id,
       round(avg(a2.timestamp - a1.timestamp), 3)
           as processing_time
from activity a1
join activity a2
on a1.machine_id = a2.machine_id
and a1.process_id = a2.process_id
and a1.activity_type = 'start'
and a2.activity_type = 'end'
group by a1.machine_id
having avg(a2.timestamp - a1.timestamp) > 2;
```

HAVING filters groups after aggregation,
whereas WHERE filters individual rows.

The condition uses the unrounded average to
avoid changing the filtering boundary.

### 15. Is conditional aggregation always faster than SELF JOIN?

No.

Conditional aggregation avoids an explicit join,
but performance also depends on indexes,
aggregation strategies, sorting and memory.

The execution plan should be examined before
making performance claims.

## Key Takeaways

- SELF JOIN combines related rows of the same table.
- Multiple columns can be used in a joining condition.
- Composite primary keys uniquely identify combinations
  of column values.
- ENUM represents a predefined collection of categories.
- Aggregate functions can operate on expressions.
- AVG() calculates the mean of non-NULL values.
- SUM() calculates the total.
- GROUP BY calculates aggregates separately for each group.
- ROUND() rounds numeric values to specified precision.
- Rounding should generally be performed after aggregation.
- Zero-duration processes must not be excluded.
- CASE enables conditional aggregation.
- Conditional aggregation can sometimes replace joins.
- Difference of averages works when both sets represent
  the same paired processes.
- Floating-point arithmetic has precision limitations.
- WHERE and HAVING operate at different logical stages.
- SQL performance depends on the physical execution plan.
