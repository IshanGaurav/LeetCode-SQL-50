# 1204. Last Person to Fit in the Bus

## Problem Link

[LeetCode - Last Person to Fit in the Bus](https://leetcode.com/problems/last-person-to-fit-in-the-bus/)

**Difficulty:** Medium

**SQL Concepts:** SELF JOIN, INNER JOIN, Non-Equi JOIN, GROUP BY, HAVING, SUM(), ORDER BY, LIMIT, Window Functions, SUM() OVER(), Running Totals, Cumulative Sums, Prefix Sums, Window Frames, ROWS vs RANGE, CTEs, Correlated Subqueries, Recursive CTEs, Functional Dependency, Query Optimization

## Problem Understanding

We are given the following table:

### Queue

| Column      | Data Type |
|-------------|-----------|
| person_id   | int       |
| person_name | varchar   |
| weight      | int       |
| turn        | int       |

- person_id uniquely identifies a person.
- turn represents the boarding position.
- weight represents the person's weight in kilograms.
- Boarding positions range from 1 to N.
- Only one person boards at each turn.
- The maximum bus capacity is 1000 kilograms.
- The first person is guaranteed to fit.

We need to identify the last person who can board
without the total weight exceeding 1000 kilograms.

The required output contains:

- person_name

People must board according to their turn.

We cannot skip a person who does not fit and
allow a lighter person behind them to board.

## Intuition

The problem requires maintaining the total weight
of everyone who has boarded the bus.

Consider the following boarding sequence:

| Turn | Person | Weight |
|------|--------|--------|
| 1    | Amit   | 200    |
| 2    | Rahul  | 300    |
| 3    | Priya  | 250    |
| 4    | Neha   | 250    |
| 5    | Karan  | 150    |

Initially, the bus is empty.

After Amit boards:

Total Weight = 200

After Rahul boards:

Total Weight = 200 + 300 = 500

After Priya boards:

Total Weight = 500 + 250 = 750

After Neha boards:

Total Weight = 750 + 250 = 1000

If Karan boards:

Total Weight = 1000 + 150 = 1150

This exceeds the capacity.

Therefore, Neha is the last person who can board.

The fundamental requirement is to calculate
a cumulative sum of weights in boarding order.

In competitive programming, this operation
is commonly called a prefix sum.

### Implementing Prefix Sum Using SELF JOIN

For every person q1, we need to retrieve all
people q2 whose turns are less than or equal
to q1's turn.

The condition is:

```sql
q1.turn >= q2.turn
```

For example, if q1.turn = 3:

The matching q2 turns are:

1, 2, 3

Summing their weights gives the cumulative
weight after the third person boards.

We can repeat this operation for every turn
using a SELF JOIN and GROUP BY.

After calculating cumulative weights:

1. Retain people whose cumulative weight is
   less than or equal to 1000.
2. Sort their turns in descending order.
3. Select the first record.

This produces the last person who can board.

## Observations

- Boarding order is determined by turn.
- person_id does not necessarily represent boarding order.
- Physical row order is irrelevant.
- The bus has a weight limit of 1000 kilograms.
- A total weight of exactly 1000 is valid.
- The cumulative weight includes the current person.
- Every preceding person's weight must be included.
- The problem does not allow skipping people.
- Individual weight alone cannot determine eligibility.
- The cumulative sum increases as people board,
  assuming positive weights.
- Once the cumulative weight exceeds the capacity,
  subsequent people cannot board.
- SELF JOIN can retrieve every preceding record.
- The join condition uses an inequality.
- Therefore, this is a non-equi SELF JOIN.
- GROUP BY creates one aggregate group per turn.
- SUM(q2.weight) calculates cumulative weight.
- SUM(q1.weight) would calculate the wrong value.
- HAVING filters cumulative weights after aggregation.
- ORDER BY turn DESC identifies the latest feasible turn.
- LIMIT 1 retrieves exactly one person.
- DISTINCT is unnecessary because only one person
  occupies each turn.
- Grouping by person_name alone is unsafe because
  different people can have identical names.
- Window functions can calculate running totals
  without generating all preceding-row pairs.
- SUM() OVER() is the SQL equivalent of prefix sum.
- PARTITION BY is unnecessary because the original
  problem contains only one queue.

## Approach

1. Reference Queue using alias q1.
2. Reference Queue again using alias q2.
3. Perform an INNER JOIN using:

   q1.turn >= q2.turn

4. Group the matching records by q1.turn.
5. Calculate SUM(q2.weight) for each group.
6. Retain groups whose cumulative weight is
   less than or equal to 1000.
7. Sort qualifying turns in descending order.
8. Use LIMIT 1 to retrieve the last eligible person.
9. Return person_name.

For strict SQL compatibility, include person_name
in GROUP BY as well.

## Dry Run

### Example Input: Queue

| person_id | person_name | weight | turn |
|-----------|-------------|--------|------|
| 5         | Amit        | 200    | 1    |
| 2         | Rahul       | 300    | 2    |
| 6         | Priya       | 250    | 3    |
| 1         | Neha        | 250    | 4    |
| 4         | Karan       | 150    | 5    |
| 3         | Riya        | 100    | 6    |

Notice that person_id and turn are different.

The boarding sequence must be determined
using turn, not person_id.

### Step 1: Perform SELF JOIN

```sql
from Queue q1
inner join Queue q2
on q1.turn >= q2.turn
```

For every q1 record, retrieve all q2 records
whose turns are less than or equal to q1.turn.

### Intermediate Joined Table

| q1.turn | q1.person_name | q2.turn | q2.weight |
|---------|----------------|---------|-----------|
| 1       | Amit           | 1       | 200       |
| 2       | Rahul          | 1       | 200       |
| 2       | Rahul          | 2       | 300       |
| 3       | Priya          | 1       | 200       |
| 3       | Priya          | 2       | 300       |
| 3       | Priya          | 3       | 250       |
| 4       | Neha           | 1       | 200       |
| 4       | Neha           | 2       | 300       |
| 4       | Neha           | 3       | 250       |
| 4       | Neha           | 4       | 250       |
| 5       | Karan          | 1       | 200       |
| 5       | Karan          | 2       | 300       |
| 5       | Karan          | 3       | 250       |
| 5       | Karan          | 4       | 250       |
| 5       | Karan          | 5       | 150       |
| 6       | Riya           | 1       | 200       |
| 6       | Riya           | 2       | 300       |
| 6       | Riya           | 3       | 250       |
| 6       | Riya           | 4       | 250       |
| 6       | Riya           | 5       | 150       |
| 6       | Riya           | 6       | 100       |

The six original records generate 21 joined pairs.

The number of pairs is:

1 + 2 + 3 + 4 + 5 + 6 = 21

In general:

N(N + 1) / 2

### Step 2: Apply GROUP BY

```sql
group by q1.turn, q1.person_name
```

| Turn | Person | Matching Weights |
|------|--------|------------------|
| 1    | Amit   | 200              |
| 2    | Rahul  | 200, 300         |
| 3    | Priya  | 200, 300, 250    |
| 4    | Neha   | 200, 300, 250, 250 |
| 5    | Karan  | 200, 300, 250, 250, 150 |
| 6    | Riya   | 200, 300, 250, 250, 150, 100 |

Each group contains the current person's
weight and all preceding weights.

### Step 3: Calculate SUM(q2.weight)

| Turn | Person | Individual Weight | Cumulative Weight |
|------|--------|-------------------|-------------------|
| 1    | Amit   | 200               | 200               |
| 2    | Rahul  | 300               | 500               |
| 3    | Priya  | 250               | 750               |
| 4    | Neha   | 250               | 1000              |
| 5    | Karan  | 150               | 1150              |
| 6    | Riya   | 100               | 1250              |

The values above 1000 are hypothetical prefix sums.

Those people do not actually board the bus.

### Step 4: Apply HAVING

```sql
having sum(q2.weight) <= 1000
```

| Turn | Person | Cumulative Weight | Can Board? |
|------|--------|-------------------|------------|
| 1    | Amit   | 200               | Yes        |
| 2    | Rahul  | 500               | Yes        |
| 3    | Priya  | 750               | Yes        |
| 4    | Neha   | 1000              | Yes        |
| 5    | Karan  | 1150              | No         |
| 6    | Riya   | 1250              | No         |

### Step 5: Sort Qualifying Records

```sql
order by q1.turn desc
```

| Turn | Person | Cumulative Weight |
|------|--------|-------------------|
| 4    | Neha   | 1000              |
| 3    | Priya  | 750               |
| 2    | Rahul  | 500               |
| 1    | Amit   | 200               |

### Step 6: Apply LIMIT 1

```sql
limit 1
```

Only the person with the largest qualifying turn
is retained.

### Final Output

| person_name |
|-------------|
| Neha        |

## Original SQL Solution

```sql
# Write your MySQL query statement below

-- Retrieve the last eligible person's name
select q1.person_name

-- Reference the same table twice
from queue q1
inner join queue q2

-- Match every person with all preceding people
-- including themselves
on q1.turn >= q2.turn

-- Create one group for each boarding position
group by q1.turn

-- Calculate cumulative weight and enforce capacity
having sum(q2.weight) <=1000

-- Retrieve the last qualifying boarding position
order by q1.turn desc limit 1
```

The original cumulative-weight logic is correct.

However, selecting q1.person_name while grouping
only by q1.turn can cause a strict GROUP BY error
if turn is not declared as a suitable unique key.

## Corrected SQL Solution

```sql
select q1.person_name
from Queue q1
inner join Queue q2

-- Include every preceding person's weight
on q1.turn >= q2.turn

-- Explicitly group selected non-aggregate columns
group by q1.turn, q1.person_name

-- Ensure that the cumulative weight fits
having sum(q2.weight) <= 1000

-- Select the last eligible person
order by q1.turn desc
limit 1;
```

The original approach has been preserved.

Only the grouping clause has been made compatible
with strict SQL grouping rules.

The official table name is Queue.

Using its exact capitalization is preferable
on case-sensitive MySQL installations.

## Optimized SQL Solution: Window Function

```sql
with cumulative_weights as (

    select person_name,
           turn,

           -- Calculate the prefix sum of weights
           sum(weight) over (
               order by turn
               rows between unbounded preceding
               and current row
           ) as total_weight

    from Queue
)

-- Retain people whose cumulative weight fits
select person_name
from cumulative_weights
where total_weight <= 1000

-- Retrieve the last eligible person
order by turn desc
limit 1;
```

This approach calculates cumulative weights
without generating a quadratic number of
joined record pairs.

## Important Concept 1: Prefix Sum

A prefix sum stores the cumulative sum of
elements from the beginning of a sequence
through a particular position.

Suppose the weights are:

200, 300, 250, 250, 150, 100

Their prefix sums are:

200, 500, 750, 1000, 1150, 1250

Mathematically:

P[1] = W[1]

P[i] = P[i - 1] + W[i]

Equivalently:

P[i] = W[1] + W[2] + ... + W[i]

The problem asks for the maximum index i
such that:

P[i] <= 1000

Because weights are positive, the prefix sum
is monotonically increasing.

Once the limit is exceeded, no subsequent
prefix sum can satisfy the capacity condition.

### Applications of Prefix Sum

- Cumulative revenue.
- Account balances.
- Inventory tracking.
- Resource allocation.
- Total transaction volume.
- Running sales statistics.
- Budget consumption.
- Sequential capacity constraints.

## Important Concept 2: Non-Equi JOIN

An equi join uses an equality comparison:

```sql
on a.id = b.id
```

A non-equi join uses another comparison
operator, such as:

- Greater than.
- Less than.
- Greater than or equal to.
- Less than or equal to.
- Range conditions.

The original solution uses:

```sql
on q1.turn >= q2.turn
```

This is both:

- A SELF JOIN, because the same table is joined.
- A non-equi JOIN, because the relationship uses
  an inequality instead of equality.

These classifications describe different
properties of the same join.

### Common Applications

- Cumulative totals.
- Salary-grade ranges.
- Historical record matching.
- Time-interval matching.
- Overlapping reservations.
- Finding preceding or subsequent events.

## Important Concept 3: Direction of the Join

The correct condition is:

```sql
q1.turn >= q2.turn
```

For q1.turn = 4, the matching q2 turns are:

1, 2, 3, 4

This produces a prefix sum.

If the condition is reversed:

```sql
q1.turn <= q2.turn
```

The matching turns become:

4, 5, 6

This produces a suffix sum instead.

If we use:

```sql
q1.turn > q2.turn
```

The current person's weight is excluded.

The original greater-than-or-equal comparison
is necessary to include the current person.

## Important Concept 4: Why SUM(q2.weight)?

Consider q1 representing Rahul.

Rahul's weight is 300.

His matching rows are:

| q1.weight | q2.weight |
|-----------|-----------|
| 300       | 200       |
| 300       | 300       |

SUM(q1.weight) = 300 + 300 = 600

SUM(q2.weight) = 200 + 300 = 500

The first expression incorrectly repeats
Rahul's individual weight.

The second expression correctly adds
everyone's weight through Rahul's turn.

Therefore, SUM(q2.weight) is required.

## Important Concept 5: WHERE vs HAVING

WHERE filters individual records before
grouping and aggregation.

HAVING filters aggregate groups.

The required condition depends on:

```sql
sum(q2.weight)
```

Therefore, it belongs in HAVING:

```sql
having sum(q2.weight) <= 1000
```

Using:

```sql
where q2.weight <= 1000
```

would check individual weights rather than
the total weight of all preceding people.

## Important Concept 6: Functional Dependency

The original query selects:

```sql
select q1.person_name
```

while grouping by:

```sql
group by q1.turn
```

The problem guarantees unique turns in
its test data.

Therefore, conceptually:

turn -> person_name

However, MySQL may not recognize this
dependency unless the corresponding
uniqueness constraint is declared.

When ONLY_FULL_GROUP_BY is enabled,
the query can be rejected.

The safe formulation is:

```sql
group by q1.turn, q1.person_name
```

Alternatively, if turn were declared as
a UNIQUE NOT NULL column, MySQL could
recognize the functional dependency.

This is similar to the grouping issue
in Primary Department for Each Employee.

## Important Concept 7: ORDER BY and LIMIT

After filtering, multiple people may
satisfy the cumulative-weight condition.

The problem requires the last one.

```sql
order by q1.turn desc
limit 1
```

ORDER BY places the largest qualifying
turn first.

LIMIT 1 retrieves only that record.

Using ascending order would return
the first eligible person instead.

Using person_id for ordering would
ignore the actual boarding sequence.

## Important Concept 8: Aggregate SUM() vs Window SUM()

### Ordinary SUM()

```sql
select sum(weight)
from Queue;
```

This calculates the total weight of
the entire queue.

For the dry-run example:

1250

The result contains one aggregate row.

### Window SUM()

```sql
select person_name,
       turn,
       sum(weight) over (
           order by turn
       ) as total_weight
from Queue;
```

This calculates the running total while
preserving individual records.

| Person | Turn | Running Total |
|--------|------|---------------|
| Amit   | 1    | 200           |
| Rahul  | 2    | 500           |
| Priya  | 3    | 750           |
| Neha   | 4    | 1000          |
| Karan  | 5    | 1150          |
| Riya   | 6    | 1250          |

### Comparison

| Feature | Aggregate SUM() | Window SUM() |
|---------|-----------------|--------------|
| Preserves input rows | No, when aggregating | Yes |
| Calculates running totals directly | No | Yes |
| Uses GROUP BY for group summaries | Yes | Not required |
| Supports ordered frames | No | Yes |
| Uses OVER() | No | Yes |

## Important Concept 9: OVER()

OVER() defines the collection of rows
used by a window function.

General syntax:

```sql
sum(expression) over (
    partition by column_name
    order by column_name
    rows between unbounded preceding
    and current row
)
```

The main components are:

### PARTITION BY

Divides the input into independent
logical groups.

### ORDER BY

Defines the sequence within each
window partition.

### Window Frame

Defines which rows surrounding the
current row participate in the calculation.

The original problem contains one queue.

Therefore, PARTITION BY is unnecessary.

## Important Concept 10: Window Frames

The optimized solution uses:

```sql
rows between unbounded preceding
and current row
```

UNBOUNDED PRECEDING means the beginning
of the partition.

CURRENT ROW means the current row.

For turn 4, the frame includes:

Turns 1, 2, 3 and 4.

The aggregate result is:

200 + 300 + 250 + 250 = 1000

### Common Window Frames

| Frame | Meaning |
|-------|---------|
| ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW | Running total |
| ROWS BETWEEN 2 PRECEDING AND CURRENT ROW | Current row and previous two rows |
| ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING | Suffix aggregate |
| ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING | Complete partition |
| ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING | Three-row centered window |

Window frames are useful for:

- Cumulative sums.
- Moving averages.
- Rolling revenue.
- Sequential calculations.
- Time-series analysis.

## Important Concept 11: ROWS vs RANGE

ROWS defines frames using row positions.

RANGE defines frames using ordering
values and their associated peers.

Consider a hypothetical transaction table:

| transaction_id | day | amount |
|----------------|-----|--------|
| 1              | 1   | 100    |
| 2              | 1   | 200    |
| 3              | 2   | 300    |

### ROWS With Deterministic Ordering

```sql
sum(amount) over (
    order by day, transaction_id
    rows between unbounded preceding
    and current row
)
```

Results:

100, 300, 600

Each physical position advances the frame.

### RANGE

```sql
sum(amount) over (
    order by day
    range between unbounded preceding
    and current row
)
```

Results:

300, 300, 600

Both transactions with day = 1 belong
to the same peer group.

### Default MySQL Frame

For an aggregate window function with
ORDER BY and no explicit frame, MySQL
normally uses:

```sql
range between unbounded preceding
and current row
```

In the original problem, turn is unique.

Therefore, ROWS and RANGE produce the
same cumulative weights.

Explicit ROWS makes the intended
row-by-row accumulation clearer.

Reference:

[MySQL Window Function Frame Specification](https://dev.mysql.com/doc/refman/8.4/en/window-functions-frames.html)

## Important Concept 12: Filtering Window Functions

The following is invalid in MySQL:

```sql
select person_name
from Queue
where sum(weight) over (
    order by turn
) <= 1000;
```

WHERE is evaluated before window-function
results become available.

The running total must first be calculated
in a CTE or derived table.

The outer WHERE can then filter
the calculated total_weight column.

## Important Concept 13: Monotonicity

A sequence is monotonically increasing
when its values never decrease.

For positive weights:

P[i + 1] = P[i] + W[i + 1]

Since W[i + 1] > 0:

P[i + 1] > P[i]

Consequently, feasible boarding positions
form a continuous prefix of the queue.

For example:

```text
200   500   750   1000   1150   1250
 Yes   Yes   Yes    Yes     No     No
```

Once the condition becomes false,
it remains false for subsequent turns.

This property makes prefix scanning
and binary-search-based extensions possible.

## Alternative Approach 1: Concise Window Function

```sql
with running_weights as (
    select person_name,
           turn,
           sum(weight) over (
               order by turn
           ) as total_weight
    from Queue
)
select person_name
from running_weights
where total_weight <= 1000
order by turn desc
limit 1;
```

Because turn is unique, the default
ordered aggregate frame is sufficient.

This is a concise MySQL 8.0+ solution.

## Alternative Approach 2: Derived Table

```sql
select person_name
from (
    select person_name,
           turn,
           sum(weight) over (
               order by turn
               rows unbounded preceding
           ) as total_weight
    from Queue
) as cumulative_weights
where total_weight <= 1000
order by turn desc
limit 1;
```

A derived table replaces the CTE.

Both formulations perform the same
logical calculation.

Neither is inherently faster.

## Alternative Approach 3: Correlated Subquery

```sql
select q1.person_name
from Queue q1
where (
    select sum(q2.weight)
    from Queue q2
    where q2.turn <= q1.turn
) <= 1000
order by q1.turn desc
limit 1;
```

For every person, the inner query
calculates the cumulative weight
through that person's turn.

The subquery is correlated because
it references q1.turn.

This avoids an explicit grouped join,
but repeated cumulative calculations
may still be expensive.

An optimizer may also transform
or short-circuit parts of the query.

## Alternative Approach 4: Maximum Eligible Turn

```sql
with cumulative_weights as (
    select person_name,
           turn,
           sum(weight) over (
               order by turn
               rows unbounded preceding
           ) as total_weight
    from Queue
)
select person_name
from cumulative_weights
where turn = (
    select max(turn)
    from cumulative_weights
    where total_weight <= 1000
);
```

Instead of ORDER BY and LIMIT,
we calculate the maximum eligible turn.

Because turns are unique, the resulting
turn identifies exactly one person.

## Alternative Approach 5: Recursive CTE

```sql
with recursive boarding as (

    -- The first person is guaranteed to fit
    select person_name,
           turn,
           cast(weight as signed) as total_weight
    from Queue
    where turn = 1
    and weight <= 1000

    union all

    -- Continue boarding only while capacity permits
    select q.person_name,
           q.turn,
           b.total_weight + q.weight
    from boarding b
    join Queue q
    on q.turn = b.turn + 1
    where b.total_weight + q.weight <= 1000
)
select person_name
from boarding
order by turn desc
limit 1;
```

### Intuition

The anchor query retrieves the first person.

The recursive member attempts to board
the next person.

If the next person's weight would exceed
the remaining capacity, recursion stops.

This explicitly simulates the boarding process.

### Advantages

- Models sequential state transitions.
- Stops when the next person cannot fit.
- Demonstrates recursive CTEs.

### Limitations

- Relies on consecutive turn values.
- Requires MySQL 8.0 or later.
- Subject to recursion-depth limits.
- More complex than a running window sum.

## Alternative Approach 6: Prefix Sum Through
Implicit SELF JOIN

```sql
select q1.person_name
from Queue q1, Queue q2
where q1.turn >= q2.turn
group by q1.turn, q1.person_name
having sum(q2.weight) <= 1000
order by q1.turn desc
limit 1;
```

This is logically equivalent to the
corrected explicit INNER JOIN solution.

Explicit JOIN syntax is generally
more readable and maintainable.

## Comparison of Approaches

| Approach | Main Advantage | Limitation |
|----------|----------------|------------|
| Original SELF JOIN | Understandable cumulative aggregation | Quadratic joined pairs |
| Corrected SELF JOIN | Strict grouping compatibility | Quadratic joined pairs |
| Window Function | Direct cumulative calculation | Requires window-function support |
| Derived Table | Avoids CTE syntax | Requires window-function support |
| Correlated Subquery | Concise per-person calculation | May repeat aggregation |
| MAX(turn) | Explicit maximum selection | Additional query stage |
| Recursive CTE | Simulates actual boarding | Recursion limits |
| Implicit SELF JOIN | Equivalent alternative syntax | Less explicit relationships |

The window-function approach is generally
preferable for large analytical datasets.

The original self-join approach remains
valuable for understanding the mathematics
behind cumulative sums.

## Common Incorrect Approaches

### 1. Checking Individual Weight

```sql
select person_name
from Queue
where weight <= 1000
order by turn desc
limit 1;
```

Every individual's weight might be below
1000 while their combined weight exceeds it.

The capacity constraint applies to
the cumulative weight.

### 2. Using SUM(q1.weight)

```sql
having sum(q1.weight) <= 1000
```

This repeats the current person's weight
for every matching preceding row.

Use SUM(q2.weight).

### 3. Using a Strict Join Comparison

```sql
on q1.turn > q2.turn
```

This excludes the current person's weight.

Someone who causes the capacity to be
exceeded might incorrectly qualify.

### 4. Reversing the Join Condition

```sql
on q1.turn <= q2.turn
```

This calculates suffix weights instead
of prefix weights.

### 5. Using a Strict Capacity Comparison

```sql
having sum(q2.weight) < 1000
```

This excludes a valid cumulative weight
of exactly 1000.

Use <=.

### 6. Grouping Only by person_name

Different people may have identical names.

Their joined records would be combined
into one group.

Use turn or another unique identifier.

### 7. Ordering by Individual Weight

```sql
order by q1.weight desc
```

The heaviest eligible person is not
necessarily the last eligible person.

### 8. Ordering by person_id

person_id identifies the person.

turn determines boarding order.

They are not interchangeable.

### 9. Omitting LIMIT 1

This returns every eligible person.

The requirement is to return only
the last eligible person.

### 10. Using ORDER BY turn ASC

This returns the first eligible person
rather than the last one.

### 11. Using SUM() Without Window Ordering

```sql
sum(weight) over ()
```

This calculates the complete partition
total for every row.

It does not produce a running total.

Use ORDER BY turn inside OVER().

### 12. Using PARTITION BY person_id

```sql
sum(weight) over (
    partition by person_id
    order by turn
)
```

Each person has a separate partition.

The sum would effectively contain only
that person's weight.

The entire queue must share one window.

### 13. Filtering Individual Rows Before
Calculating Prefix Sums

Removing people before calculating
the running total changes the sequence.

Calculate cumulative weights over the
complete queue first.

Then filter according to capacity.

### 14. Treating the Problem as Knapsack

The goal is not to maximize the number
of people who can fit by choosing
arbitrary passengers.

Boarding order is fixed.

This is a prefix-sum problem,
not a subset-selection problem.

## Logical Query Execution Order

### Original SELF JOIN Approach

1. FROM:
   Access Queue using alias q1.

2. JOIN and ON:
   Match each person with all preceding
   people, including themselves.

3. GROUP BY:
   Create one group per boarding position.

4. Aggregate evaluation:
   Calculate SUM(q2.weight).

5. HAVING:
   Remove groups exceeding the capacity.

6. SELECT:
   Retrieve the person's name.

7. ORDER BY:
   Sort qualifying turns in descending order.

8. LIMIT:
   Return the first qualifying record.

### Window Function Approach

Inner query:

1. Access Queue.
2. Establish ordering by turn.
3. Calculate running SUM(weight).
4. Produce person_name, turn and total_weight.

Outer query:

1. Access the calculated records.
2. Filter total_weight <= 1000.
3. Sort by turn descending.
4. Retrieve one record.

The actual physical execution plan may
differ from this conceptual sequence.

## Mathematical Proof of Correctness

Let N represent the number of people.

Let W(i) be the weight of the person
at boarding turn i.

Define the prefix sum:

P(i) = W(1) + W(2) + ... + W(i)

A person at turn i can board if and only if:

P(i) <= 1000

### Step 1: Correctness of SELF JOIN

For a fixed q1.turn = i, the join condition:

q1.turn >= q2.turn

matches every q2 record having a turn
between 1 and i.

Thus, the matched weights are exactly:

W(1), W(2), ..., W(i)

Because each boarding position is unique,
every required weight is counted once.

### Step 2: Correctness of Aggregation

Grouping by q1.turn creates one group
for each boarding position.

SUM(q2.weight) calculates:

P(i)

Therefore, the aggregate value is precisely
the hypothetical total weight through turn i.

### Step 3: Correctness of Filtering

HAVING retains a group if and only if:

P(i) <= 1000

Since weights are positive, these groups
form a continuous prefix of the queue.

They represent exactly the people
who can board.

### Step 4: Correctness of Final Selection

ORDER BY q1.turn DESC places the largest
eligible turn first.

LIMIT 1 returns that person's name.

Therefore, the query returns exactly
the last person who can board without
exceeding the capacity.

The window-function solution calculates
the same P(i) values using an ordered
running SUM.

Hence, both approaches are correct.

## Complexity Analysis

Let N be the number of people.

### Original SELF JOIN

For the person at turn i, the query
matches i preceding or current records.

The total number of logical joined pairs is:

1 + 2 + 3 + ... + N

Using the arithmetic-series formula:

N(N + 1) / 2

Therefore, the join has a quadratic
logical result size.

### Example Growth

| Queue Size | Logical Joined Pairs |
|------------|----------------------|
| 10         | 55                   |
| 100        | 5,050                |
| 1,000      | 500,500              |
| 10,000     | 50,005,000           |
| 100,000    | 5,000,050,000        |

A conventional execution plan that
enumerates and aggregates these pairs
requires quadratic pair-processing work.

Time Complexity: O(N²) pair processing,
excluding additional sorting or index costs.

The engine may avoid materializing
all pairs simultaneously.

Therefore, it is incorrect to assume
that the query necessarily uses O(N²)
working memory.

### Window Function Approach

If the rows must first be sorted by turn:

Sorting Complexity: O(N log N)

Running-sum calculation: O(N)

Finding the largest qualifying turn
can be performed in O(N) logically.

A physical plan may also perform
additional sorting or materialization.

Typical overall complexity:

O(N log N)

If the rows can be processed directly
in boarding order, the prefix-sum
calculation itself takes O(N).

### Space Complexity

The running sum needs only one
accumulator in a streaming algorithm.

Algorithmic working space:

O(1)

Database execution may require additional
O(N) sorting, buffering or intermediate
materialization space.

### Correlated Subquery

Without efficient optimization, cumulative
weights may be recalculated for every person.

Possible worst-case processing:

O(N²)

### Recursive CTE

If K people can board, the recursive
member generates K successful boarding rows.

With indexed next-turn lookups, a possible
cost is O(K log N), excluding setup and
other execution overhead.

Without suitable indexing, repeated table
scans may be more expensive.

Recursive materialization may require O(K)
or more intermediate storage.

### Important Clarification

These are algorithmic estimates for possible
execution strategies.

Actual SQL performance depends on indexes,
data distribution, available memory,
execution plans and database optimizations.

## Performance Considerations

### 1. Index on turn

A production database could consider:

```sql
create index idx_queue_turn
on Queue(turn);
```

The index may support:

- Ordered queue access.
- Range-based self-join matching.
- Recursive next-turn lookup.
- Window ordering.

An index does not eliminate the quadratic
number of logical matches in the self join.

### 2. Unique Boarding Positions

If the production business rule guarantees
one person per turn, it can be enforced using:

```sql
create unique index uq_queue_turn
on Queue(turn);
```

The turn column should also be declared
NOT NULL.

This enforces the intended sequence identity
and can help MySQL recognize functional
dependencies.

No such schema change is required
for the LeetCode submission.

### 3. Avoid Repeated Prefix Calculations

The self join repeatedly processes
the same earlier weights.

For example, the first person's weight
contributes to every prefix sum.

A running window sum can reuse
the previously accumulated result.

This is the key algorithmic improvement.

### 4. Avoid User-Defined Variable Tricks

Older MySQL solutions sometimes calculate
running totals using session variables:

```sql
@total := @total + weight
```

Such formulations can depend on
expression-evaluation behavior.

Modern window functions are clearer
and more reliable for this requirement.

### 5. Inspect the Execution Plan

```sql
explain
with cumulative_weights as (
    select person_name,
           turn,
           sum(weight) over (
               order by turn
               rows unbounded preceding
           ) as total_weight
    from Queue
)
select person_name
from cumulative_weights
where total_weight <= 1000
order by turn desc
limit 1;
```

EXPLAIN can reveal:

- Table scans.
- Index access.
- Sorting.
- Join strategies.
- Estimated row counts.
- Intermediate materialization.
- Window processing.

EXPLAIN ANALYZE, where supported,
provides actual execution information.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| First person weighs exactly 1000 | First person is the answer |
| Every person fits | Return the last person |
| Only one person exists | Return that person |
| Exactly 1000 is reached | Include that person |
| Capacity is not exactly filled | Return the last feasible person |
| Second person exceeds remaining capacity | Return the first person |
| A lighter person follows an excluded person | Do not skip the excluded person |
| People have identical names | Keep their turns separate |
| People have identical weights | Process every person independently |
| person_id differs from turn | Use turn |
| Input records are unordered | Use boarding order |
| Queue has many records | Prefer efficient running aggregation |
| First person exceeds capacity | Outside original problem guarantee |
| Empty queue | Outside original problem guarantee |

## Connection With DSA and Competitive Programming

The underlying algorithm is a prefix-sum
calculation with a capacity constraint.

### C++ Approach 1: Running Accumulator

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Person {
    int personId;
    string name;
    int weight;
    int turn;
};

string lastPersonToFit(vector<Person> people) {

    // Establish boarding order
    sort(
        people.begin(),
        people.end(),
        [](const Person& a, const Person& b) {
            return a.turn < b.turn;
        }
    );

    long long totalWeight = 0;
    string answer;

    for (const auto& person : people) {

        // Stop if the next person cannot fit
        if (totalWeight + person.weight > 1000) {
            break;
        }

        // Update cumulative weight
        totalWeight += person.weight;

        // Update the last eligible person
        answer = person.name;
    }

    return answer;
}
```

### Complexity

Sorting: O(N log N)

Boarding simulation: O(N)

Total Time Complexity: O(N log N)

The running accumulator uses O(1)
additional working space, excluding
the copied input, result string and
sorting implementation's stack.

If the input is already ordered,
the boarding simulation takes O(N)
time in the worst case.

### C++ Approach 2: Prefix Sum Array

```cpp
vector<long long> buildPrefixSum(
    const vector<int>& weights
) {
    int n = weights.size();

    vector<long long> prefix(n + 1, 0);

    for (int i = 0; i < n; i++) {
        prefix[i + 1] = prefix[i] + weights[i];
    }

    return prefix;
}
```

For:

```text
Weights: 200  300  250  250  150  100
Prefix:  0  200  500  750  1000  1150  1250
```

The prefix array can be reused for
multiple capacity queries.

### C++ Approach 3: Binary Search

Because the prefix sums are monotonic,
we can use upper_bound to identify
the last feasible prefix.

```cpp
int lastEligibleIndex(
    const vector<long long>& prefix,
    long long capacity
) {
    auto it = upper_bound(
        prefix.begin(),
        prefix.end(),
        capacity
    );

    // prefix[0] represents an empty queue prefix
    // Convert the prefix position to a person index
    return static_cast<int>(
        it - prefix.begin()
    ) - 2;
}
```

This assumes a prefix array containing
an initial zero, non-negative weights
and a non-negative capacity.

An answer of -1 means nobody fits.

For capacity = 1000:

upper_bound finds the first prefix
strictly greater than 1000.

That prefix is 1150.

The preceding prefix is 1000.

The corresponding zero-based person
index is 3, representing Neha.

### Complexity

Prefix construction: O(N)

Each capacity query: O(log N)

Auxiliary Space: O(N)

This is useful when the same queue
must answer many different capacity
queries.

For a single capacity query, a running
accumulator is sufficient.

## SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| ORDER BY turn | Sort by boarding position |
| SELF JOIN | Enumerate preceding elements |
| SUM(q2.weight) | Recalculate prefix sum |
| SUM() OVER() | Running accumulator |
| HAVING | Aggregate condition |
| WHERE total_weight <= 1000 | Capacity check |
| LIMIT 1 | Select one result |
| ROWS UNBOUNDED PRECEDING | Prefix starting at first element |
| MAX(turn) | Largest feasible index |
| Recursive CTE | Sequential state transition |

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

Prefix sums or cumulative aggregation.

We need the last boarding position
whose cumulative weight fits within
the capacity.

### 2. Why did you use a SELF JOIN?

Both the current person and their
preceding people are stored in Queue.

Two aliases allow us to compare their
boarding positions.

### 3. What is a non-equi join?

A join using a relationship other
than equality.

The original solution uses:

q1.turn >= q2.turn

### 4. Why use >= in the join?

The cumulative weight must include
the current person.

Using > would exclude their weight.

### 5. What happens if the join condition is reversed?

It calculates a suffix sum rather
than a prefix sum.

### 6. Why use SUM(q2.weight)?

q2 represents the preceding and
current people whose weights must
be accumulated.

q1 represents the person being evaluated.

### 7. Why use HAVING?

The capacity condition depends on
an aggregate sum.

HAVING filters after grouping.

### 8. Why not use WHERE weight <= 1000?

Individual eligibility is different
from cumulative eligibility.

The bus carries all previously
boarded people as well.

### 9. Why group by turn?

Each turn identifies a separate
boarding position.

The cumulative sum must be calculated
independently for every position.

### 10. Why include person_name in GROUP BY?

It avoids potential strict SQL
grouping errors when turn is not
declared as a suitable unique key.

### 11. Can different people have the same name?

Yes.

Names should not be used as unique
person identifiers.

### 12. Why use ORDER BY turn DESC?

It places the largest feasible
boarding position first.

### 13. Why is LIMIT 1 required?

Only the last eligible person's name
should be returned.

### 14. Why not use person_id for ordering?

person_id identifies the person.

turn determines the boarding sequence.

### 15. What is the complexity of the SELF JOIN?

The logical join contains:

N(N + 1) / 2

matching pairs.

A conventional pair-enumerating
implementation requires O(N²)
pair-processing work.

### 16. Does the SELF JOIN necessarily materialize
N(N + 1) / 2 rows in memory?

No.

The database may process and aggregate
matches incrementally.

Logical cardinality and physical
memory usage are different concepts.

### 17. How can we optimize the solution?

Use an ordered window SUM():

```sql
sum(weight) over (
    order by turn
    rows unbounded preceding
)
```

This calculates cumulative weights
directly.

### 18. What is a window function?

A function that calculates values across
related rows while preserving individual
input records.

### 19. What is the difference between GROUP BY
and window functions?

GROUP BY reduces records into
aggregate groups.

Window functions preserve individual
records and attach calculated values.

### 20. What does OVER() specify?

It defines the partition, ordering
and frame used by the window function.

### 21. What does UNBOUNDED PRECEDING mean?

The frame begins at the first row
of the current partition.

### 22. What does CURRENT ROW mean?

For a ROWS frame, the boundary is
the current row's position.

For RANGE, peer rows with equal
ordering values can also participate.

### 23. What is the difference between ROWS and RANGE?

ROWS uses row positions.

RANGE uses ordering values and peer groups.

They may produce different results
when ordering values contain duplicates.

### 24. Why do ROWS and RANGE produce the same
result in this problem?

The boarding positions are unique.

Therefore, there are no tied turns
within the window ordering.

### 25. Why is PARTITION BY unnecessary?

The problem contains one queue.

All people participate in the same
cumulative calculation.

### 26. Can a window function be used directly
inside WHERE?

Not at the same query level in MySQL.

Calculate its result in a CTE or
derived table first.

### 27. How would you return every person
who can board?

```sql
with cumulative_weights as (
    select person_name,
           turn,
           sum(weight) over (
               order by turn
               rows unbounded preceding
           ) as total_weight
    from Queue
)
select person_name, total_weight
from cumulative_weights
where total_weight <= 1000
order by turn;
```

Remove LIMIT 1 and use ascending
boarding order.

### 28. How would you calculate the remaining
capacity after each successful boarding?

```sql
with cumulative_weights as (
    select person_name,
           turn,
           sum(weight) over (
               order by turn
               rows unbounded preceding
           ) as total_weight
    from Queue
)
select person_name,
       total_weight,
       1000 - total_weight as remaining_capacity
from cumulative_weights
where total_weight <= 1000
order by turn;
```

### 29. How would you count the people who fit?

```sql
with cumulative_weights as (
    select sum(weight) over (
               order by turn
               rows unbounded preceding
           ) as total_weight
    from Queue
)
select count(*) as passengers
from cumulative_weights
where total_weight <= 1000;
```

### 30. How would you find the first person
who cannot board?

```sql
with cumulative_weights as (
    select person_name,
           turn,
           sum(weight) over (
               order by turn
               rows unbounded preceding
           ) as total_weight
    from Queue
)
select person_name
from cumulative_weights
where total_weight > 1000
order by turn
limit 1;
```

If everyone fits, the result is empty.

### 31. How would you calculate the actual
total weight of the boarded passengers?

```sql
with cumulative_weights as (
    select sum(weight) over (
               order by turn
               rows unbounded preceding
           ) as total_weight
    from Queue
)
select max(total_weight) as boarded_weight
from cumulative_weights
where total_weight <= 1000;
```

Positive weights ensure that the largest
feasible cumulative weight corresponds
to the last feasible turn.

### 32. How would you solve this for a
dynamic bus capacity?

Replace 1000 with a bound query parameter.

For example:

```sql
where total_weight <= ?
```

The application supplies the capacity.

Avoid constructing SQL through unsafe
string concatenation.

### 33. How would you solve this for multiple
independent buses?

Assume:

Queue(bus_id, person_name, weight, turn)

Bus(bus_id, capacity)

The turn is unique within each bus.

```sql
with cumulative_weights as (
    select bus_id,
           person_name,
           turn,
           sum(weight) over (
               partition by bus_id
               order by turn
               rows unbounded preceding
           ) as total_weight
    from Queue
),
eligible as (
    select q.bus_id,
           q.person_name,
           row_number() over (
               partition by q.bus_id
               order by q.turn desc
           ) as rn
    from cumulative_weights q
    join Bus b
    on q.bus_id = b.bus_id
    where q.total_weight <= b.capacity
)
select bus_id, person_name
from eligible
where rn = 1;
```

PARTITION BY creates an independent
running total for every bus.

This returns buses having at least
one eligible passenger.

### 34. How would you calculate cumulative revenue
for every transaction date?

First aggregate transactions by date.

Then calculate a running sum.

```sql
with daily_revenue as (
    select transaction_date,
           sum(amount) as revenue
    from Transactions
    group by transaction_date
)
select transaction_date,
       revenue,
       sum(revenue) over (
           order by transaction_date
           rows unbounded preceding
       ) as cumulative_revenue
from daily_revenue
order by transaction_date;
```

This demonstrates combining grouped
aggregation with window aggregation.

### 35. How would you calculate a moving average?

```sql
select turn,
       weight,
       avg(weight) over (
           order by turn
           rows between 2 preceding
           and current row
       ) as moving_average
from Queue;
```

The frame includes the current
person and up to two preceding people.

For the first two turns, the frame
contains fewer than three records.

### 36. What is the difference between cumulative
sum and moving sum?

A cumulative sum includes every preceding
row from the beginning of the partition.

A moving sum includes a limited
window of neighboring rows.

### 37. Can a recursive CTE solve the problem?

Yes.

It can maintain cumulative weight
as recursive state and stop when
the next person cannot fit.

However, a window sum is simpler
for the original requirement.

### 38. Is this a knapsack problem?

No.

Knapsack permits selecting combinations
of items subject to a capacity constraint.

Here, boarding order is fixed and
people cannot be skipped.

### 39. Why is monotonicity important?

Positive weights ensure that cumulative
weight never decreases.

Once the capacity is exceeded,
all subsequent prefix sums are invalid.

### 40. Can binary search solve this problem?

Yes, if the prefix sums have already
been constructed.

Binary search identifies the largest
prefix sum not exceeding the capacity.

It is particularly useful for
repeated capacity queries.

### 41. What if negative weights were allowed?

The cumulative sequence might decrease.

A later prefix could fall below the
capacity after an earlier prefix failed.

The simple maximum-feasible-turn
condition would no longer necessarily
model stopping at the first failure.

The original physical-weight requirement
does not have this complication.

### 42. How would you optimize the query for
millions of records?

Possible approaches include:

- Replacing quadratic self joins with window sums.
- Using appropriate ordering indexes.
- Avoiding unnecessary partitions and sorting.
- Maintaining incremental totals for live queues.
- Inspecting actual execution plans.
- Choosing efficient data representations.

## Production System Design: Capacity Allocation

This is a hypothetical production extension,
not part of the original LeetCode requirement.

A real-time reservation system may need to
allocate a limited resource while ensuring
that concurrent operations do not exceed
its capacity.

Examples include:

- Vehicle loading.
- Inventory reservations.
- Event ticket reservations.
- Storage quotas.
- API usage budgets.

### Example Schema

```sql
create table Bus (
    bus_id bigint primary key,
    capacity_kg int not null,
    current_weight_kg int not null default 0,

    check (
        current_weight_kg >= 0
        and current_weight_kg <= capacity_kg
    )
);

create table BoardingQueue (
    bus_id bigint not null,
    turn int not null,
    person_id bigint not null,
    weight int not null,
    status varchar(20) not null,

    primary key (bus_id, turn),
    unique key uq_bus_person (bus_id, person_id),

    foreign key (bus_id)
        references Bus(bus_id),

    check (weight > 0)
);
```

The composite primary key enforces one
boarding position per bus.

The unique constraint prevents the same
person from receiving multiple positions
on the same bus.

### Atomic Capacity Update

A production system must avoid the race
condition where two requests independently
observe enough remaining capacity and both
reserve it.

For example:

```sql
update Bus
set current_weight_kg = current_weight_kg + 150
where bus_id = 1
and current_weight_kg + 150 <= capacity_kg;
```

An affected-row count of 1 indicates
that this capacity update succeeded.

An affected-row count of 0 indicates
that the update did not succeed.

However, this statement alone does not
enforce queue order or prevent repeated
processing of the same boarding request.

A complete implementation must also:

1. Validate the next boarding position.
2. Lock or serialize relevant queue state.
3. Check that the person has not already boarded.
4. Update the resource capacity.
5. Update the boarding status.
6. Commit both changes atomically.

If any required operation fails,
roll back the transaction.

### Idempotency

A retried boarding request must not
increase current_weight_kg twice.

Use a unique request identifier or a
transactionally checked boarding status.

### Relationship to Ticket Booking Systems

The same capacity-management principle
appears in event ticket booking.

Instead of cumulative passenger weights,
the system maintains available ticket
quantities or individual seat availability.

A reporting query can identify capacity
usage, but a transactionally safe write
operation is necessary to prevent overbooking.

## Relationship With Previous Problems

### 180. Consecutive Numbers

Both problems analyze ordered records.

Consecutive Numbers uses LAG(), LEAD()
and neighboring-record comparisons.

The current problem uses SUM() OVER()
to calculate a running aggregate.

### 1164. Product Price at a Given Date

Both problems identify the latest
qualifying record according to an ordering key.

Product Price uses the latest eligible date.

The current problem uses the latest
eligible boarding turn.

### 1731. Employee Reports

Both solutions use SELF JOIN and aggregation.

Employee Reports uses an equality-based join
to identify manager-subordinate relationships.

The current problem uses an inequality-based
join to identify preceding records.

### 1789. Primary Department for Each Employee

Both original queries require consideration
of strict GROUP BY rules.

The current problem reinforces the difference
between logical uniqueness and declared
database constraints.

### 550. Game Play Analysis IV

Used MIN() OVER(PARTITION BY player_id)
to calculate a player's earliest login date.

The current problem uses SUM() OVER(ORDER BY turn)
to calculate cumulative weight.

Both demonstrate that window functions
can calculate aggregate information
while preserving individual rows.

### 596. Classes With at Least 5 Students

Used HAVING to filter grouped counts.

The current problem uses HAVING
to filter grouped cumulative sums.

## Key Takeaways

- Prefix sum calculates cumulative values.
- Boarding order is determined by turn.
- The current person's weight must be included.
- SELF JOIN can implement cumulative aggregation.
- Non-equi joins use inequality or range conditions.
- SUM(q2.weight) accumulates the correct weights.
- HAVING filters aggregate groups.
- Exactly 1000 kilograms is permitted.
- ORDER BY DESC and LIMIT 1 retrieve the last eligible person.
- Names should not be treated as unique identifiers.
- Logical uniqueness differs from a declared unique constraint.
- Strict GROUP BY rules must be respected.
- The self join generates N(N + 1)/2 logical pairs.
- Logical join cardinality is not the same as memory usage.
- SUM() OVER() calculates running totals directly.
- Window functions preserve individual input records.
- ORDER BY inside OVER() defines window ordering.
- PARTITION BY creates independent calculation groups.
- ROWS defines frames using row positions.
- RANGE uses ordering values and peer groups.
- UNBOUNDED PRECEDING starts at the partition beginning.
- Window results must be calculated before filtering them.
- Positive weights make prefix sums monotonic.
- The problem is not a knapsack problem.
- Binary search can answer repeated capacity queries.
- Indexes may support ordered access.
- SQL performance depends on actual execution plans.
- Concurrent capacity allocation requires atomic updates.
- Idempotency prevents repeated capacity consumption.
