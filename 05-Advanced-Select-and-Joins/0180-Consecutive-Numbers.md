# 180. Consecutive Numbers

## Problem Link

[LeetCode - Consecutive Numbers](https://leetcode.com/problems/consecutive-numbers/)

**Difficulty:** Medium

**SQL Concepts:** SELF JOIN, INNER JOIN, Implicit JOIN, Explicit JOIN, Cartesian Product, DISTINCT, GROUP BY, LAG(), LEAD(), ROW_NUMBER(), Window Functions, OVER(), PARTITION BY, Window Frames, Gaps and Islands, Running SUM(), Sequential Data Analysis, Streak Detection, Indexing

## Problem Understanding

We are given the following table:

### Logs

| Column | Data Type |
|--------|-----------|
| id     | int       |
| num    | varchar   |

- id is the primary key.
- id is an auto-incrementing column starting from 1.
- Each record contains a logged value.
- The same value can occur in multiple records.

We need to identify all values that occur at least
three times consecutively when considering the
sequence of log records.

The output must contain:

- ConsecutiveNums

Each qualifying value should appear only once.

The result can be returned in any order.

## Intuition

Suppose the logged values are:

1, 1, 1, 2, 1, 2, 2

The value 1 occurs consecutively three times
at the beginning of the sequence.

Although 2 also appears three times overall,
its occurrences do not form one consecutive
sequence of length three.

Therefore, simply counting the total number
of occurrences of each value is insufficient.

We need to examine neighboring records.

For three records to qualify, two conditions
must be satisfied.

### Condition 1: Consecutive IDs

The IDs must differ by exactly one.

Using three aliases l1, l2 and l3:

l1.id - l2.id = 1

l2.id - l3.id = 1

For example:

l1.id = 3
l2.id = 2
l3.id = 1

These three records have consecutive IDs.

### Condition 2: Identical Values

The values of all three records must match.

l1.num = l2.num

l2.num = l3.num

If both conditions hold, the value appears
at least three times consecutively.

Since all records are stored in the same table,
we can reference Logs three times using
different aliases.

This forms a three-way SELF JOIN.

Finally, duplicate qualifying values must
be removed because a longer streak can
contain multiple matching triplets.

## Observations

- Consecutive occurrence is different from total frequency.
- A number appearing three times overall may not qualify.
- The id column establishes the sequence.
- Three table aliases allow comparison of three records.
- l1 represents the latest record of a candidate triplet.
- l2 represents the middle record.
- l3 represents the earliest record.
- Consecutive IDs must differ by exactly one.
- All three num values must be equal.
- Equality is transitive for the matching non-NULL values.
- Therefore, l1.num = l3.num is redundant.
- A streak of four records contains two overlapping triplets.
- A streak of five records contains three overlapping triplets.
- GROUP BY num or DISTINCT removes repeated output values.
- No aggregate function is required in the original solution.
- Explicit JOIN syntax is generally easier to maintain.
- ORDER BY is unnecessary in the final result.
- Window functions offer another approach to comparing
  neighboring records.
- Gaps and Islands can identify streaks of arbitrary lengths.
- Auto-incrementing primary keys do not universally
  guarantee gap-free sequences in real databases.

## Approach

1. Reference the Logs table using alias l1.
2. Reference the same table using alias l2.
3. Reference the same table using alias l3.
4. Match records whose IDs differ by exactly one:

   l1.id - l2.id = 1

   l2.id - l3.id = 1

5. Check whether their num values are identical.
6. Retain triplets satisfying both conditions.
7. Group the resulting records by l1.num.
8. Return each qualifying value once.
9. Assign the alias ConsecutiveNums.

## Dry Run

### Example Input: Logs

| id | num |
|----|-----|
| 1  | 7   |
| 2  | 7   |
| 3  | 7   |
| 4  | 7   |
| 5  | 2   |
| 6  | 2   |
| 7  | 5   |
| 8  | 5   |
| 9  | 5   |
| 10 | 2   |
| 11 | 7   |
| 12 | 7   |
| 13 | 7   |

There are 13 records.

Value 7 forms two qualifying streaks.

Value 5 forms one qualifying streak.

Value 2 occurs three times overall, but
its occurrences are not consecutive.

### Step 1: Reference Logs Three Times

```sql
from logs l1, logs l2, logs l3
```

The three aliases represent different
logical references to the same table.

They do not create three permanent copies
of the database table.

Without matching conditions, the comma-separated
FROM clause represents a Cartesian product.

The WHERE clause restricts the combinations
to the required relationships.

The optimizer does not necessarily materialize
the entire Cartesian product.

### Step 2: Match Consecutive IDs

```sql
where l1.id - l2.id = 1
and l2.id - l3.id = 1
```

Only triplets whose IDs are consecutive
are retained.

| l1.id | l2.id | l3.id |
|-------|-------|-------|
| 3     | 2     | 1     |
| 4     | 3     | 2     |
| 5     | 4     | 3     |
| 6     | 5     | 4     |
| 7     | 6     | 5     |
| 8     | 7     | 6     |
| 9     | 8     | 7     |
| 10    | 9     | 8     |
| 11    | 10    | 9     |
| 12    | 11    | 10    |
| 13    | 12    | 11    |

There are 11 candidate triplets.

For a gap-free sequence of N records,
there are N - 2 possible three-record windows
when N is at least three.

### Step 3: Retrieve Their Values

| l1.id | l2.id | l3.id | l1.num | l2.num | l3.num |
|-------|-------|-------|--------|--------|--------|
| 3     | 2     | 1     | 7      | 7      | 7      |
| 4     | 3     | 2     | 7      | 7      | 7      |
| 5     | 4     | 3     | 2      | 7      | 7      |
| 6     | 5     | 4     | 2      | 2      | 7      |
| 7     | 6     | 5     | 5      | 2      | 2      |
| 8     | 7     | 6     | 5      | 5      | 2      |
| 9     | 8     | 7     | 5      | 5      | 5      |
| 10    | 9     | 8     | 2      | 5      | 5      |
| 11    | 10    | 9     | 7      | 2      | 5      |
| 12    | 11    | 10    | 7      | 7      | 2      |
| 13    | 12    | 11    | 7      | 7      | 7      |

### Step 4: Apply Value Comparisons

```sql
and l1.num = l2.num
and l2.num = l3.num
and l1.num = l3.num
```

| IDs | Values | Qualifies? |
|-----|--------|------------|
| 3, 2, 1 | 7, 7, 7 | Yes |
| 4, 3, 2 | 7, 7, 7 | Yes |
| 5, 4, 3 | 2, 7, 7 | No |
| 6, 5, 4 | 2, 2, 7 | No |
| 7, 6, 5 | 5, 2, 2 | No |
| 8, 7, 6 | 5, 5, 2 | No |
| 9, 8, 7 | 5, 5, 5 | Yes |
| 10, 9, 8 | 2, 5, 5 | No |
| 11, 10, 9 | 7, 2, 5 | No |
| 12, 11, 10 | 7, 7, 2 | No |
| 13, 12, 11 | 7, 7, 7 | Yes |

### Step 5: Filtered Result

| l1.id | l2.id | l3.id | ConsecutiveNums |
|-------|-------|-------|-----------------|
| 3     | 2     | 1     | 7               |
| 4     | 3     | 2     | 7               |
| 9     | 8     | 7     | 5               |
| 13    | 12    | 11    | 7               |

Value 7 appears three times in the intermediate
result because several triplets qualify.

The problem requires each qualifying value
only once.

### Step 6: Apply GROUP BY

```sql
group by l1.num
```

The repeated qualifying values are combined
into one group per value.

### Final Output

| ConsecutiveNums |
|-----------------|
| 7               |
| 5               |

The original query correctly excludes 2,
even though it occurs three times overall.

## Original SQL Solution

```sql
# Write your MySQL query statement below

-- Retrieve the value from qualifying triplets
select l1.num as ConsecutiveNums

-- Reference the same table three times
from logs l1, logs l2, logs l3

-- Ensure that the three IDs are consecutive
where l1.id - l2.id =1
and l2.id-l3.id =1

-- Ensure that all three values are identical
and l1.num = l2.num
and l2.num= l3.num
and l1.num= l3.num

-- Remove duplicate qualifying values
group by l1.num
```

The original SQL logic has been preserved.

The third equality condition is redundant,
but it does not make the solution incorrect.

The official table name is Logs.
Using its exact capitalization is preferable
on case-sensitive MySQL installations.

## Improved SQL Solution

```sql
select distinct l1.num as ConsecutiveNums
from Logs l1

-- Match the immediately preceding ID
join Logs l2
on l1.id = l2.id + 1

-- Match another preceding ID
join Logs l3
on l2.id = l3.id + 1

-- Ensure that the values match
where l1.num = l2.num
and l2.num = l3.num;
```

### Improvements

- Explicit JOIN syntax improves readability.
- The redundant equality condition is removed.
- DISTINCT expresses the duplicate-removal requirement.
- Equality conditions may support indexed lookups
  on the primary key under a suitable join plan.

The underlying self-join strategy remains unchanged.

## Important Concept 1: SELF JOIN

A SELF JOIN is a join in which a table is
referenced more than once.

SELF JOIN is not a separate SQL keyword.

Ordinary INNER JOIN, LEFT JOIN and other
join types can be used with the same table.

In this problem:

| Alias | Role |
|-------|------|
| l1 | Latest record of the triplet |
| l2 | Middle record |
| l3 | Earliest record |

The query uses two joins between three
references to the same table.

### Real-World Applications

- Comparing consecutive transactions.
- Comparing current and previous prices.
- Identifying repeated login failures.
- Detecting repeated system errors.
- Employee-manager relationships.
- Comparing measurements over time.
- Identifying sequential activity.

## Important Concept 2: Implicit vs Explicit JOIN

### Implicit JOIN

The original solution uses:

```sql
select *
from Logs l1, Logs l2
where l1.id = l2.id + 1;
```

The tables are listed using commas,
and their relationship is specified in WHERE.

### Explicit JOIN

```sql
select *
from Logs l1
inner join Logs l2
on l1.id = l2.id + 1;
```

The table relationship is expressed in ON.

### Comparison

| Feature | Implicit JOIN | Explicit JOIN |
|---------|---------------|---------------|
| Syntax | Comma-separated tables | JOIN ... ON |
| Join conditions | WHERE | ON |
| INNER JOIN behavior | Equivalent with matching predicates | Explicit |
| Readability with many tables | Often lower | Generally better |
| Risk of missing a relationship condition | Higher | Easier to inspect |

Both can produce the same logical result.

Explicit JOIN is generally preferred
for maintainable production queries.

Neither syntax is inherently faster.

The database optimizer determines
the physical execution strategy.

## Important Concept 3: Cartesian Product

A Cartesian product combines every record
from one relation with every record
from another relation.

If a table has N records, referencing
it three times without matching conditions
produces a logical result of:

N × N × N = N³ combinations.

For example:

N = 13

Maximum unconstrained combinations:

13 × 13 × 13 = 2197

However, the original WHERE conditions
restrict the result to consecutive triplets.

Because id is unique, each row has at most
one matching record with id - 1.

A database optimizer can use these conditions
during join execution.

It does not have to generate all N³ combinations
and then discard them.

This is why the logical Cartesian product
size should not automatically be treated
as the actual execution complexity.

## Important Concept 4: Transitive Equality

The original query checks:

l1.num = l2.num

l2.num = l3.num

l1.num = l3.num

Equality is transitive.

If:

A = B

and:

B = C

then:

A = C

Therefore, the third comparison is redundant
when the first two comparisons are TRUE.

The following conditions are sufficient:

```sql
where l1.num = l2.num
and l2.num = l3.num
```

If a compared value is NULL, ordinary SQL
equality may evaluate to UNKNOWN.

Such records do not pass these WHERE conditions.

The redundant third comparison is not necessary
for handling NULL either.

## Important Concept 5: DISTINCT vs GROUP BY

The original solution uses:

```sql
group by l1.num
```

This produces one row per qualifying value.

An equivalent formulation is:

```sql
select distinct l1.num as ConsecutiveNums
```

### Comparison

| Feature | DISTINCT | GROUP BY |
|---------|----------|----------|
| Removes duplicate selected values | Yes | Yes, when grouped appropriately |
| Supports grouped aggregation | No | Yes |
| Can be used with COUNT() per group | Not by itself | Yes |
| Appropriate for simple deduplication | Yes | Yes |

Since no aggregate calculation is required
in the original query, DISTINCT expresses
the intended operation more directly.

Neither is universally faster.

## Important Concept 6: Overlapping Triplets

Consider a streak:

7, 7, 7, 7, 7

There are five consecutive records.

The qualifying three-record windows are:

- Positions 1, 2, 3
- Positions 2, 3, 4
- Positions 3, 4, 5

A streak of length K contains:

K - 2

qualifying triplets when K >= 3.

For K = 5:

5 - 2 = 3 triplets.

However, the required result contains
the value 7 only once.

This is why duplicate removal is essential.

## Important Concept 7: Consecutive Frequency vs Total Frequency

Consider:

7, 7, 2, 7, 7

The total frequency of 7 is four.

Its longest consecutive streak is two.

Therefore, this query is incorrect:

```sql
select num
from Logs
group by num
having count(*) >= 3;
```

GROUP BY num combines all occurrences
of the value, including separated streaks.

The problem requires sequential information.

Aggregation must either operate on identified
streaks or be combined with neighboring-record
comparisons.

## Important Concept 8: Consecutive IDs vs Consecutive Rows

This distinction is important for interviews.

Consider:

| id | num |
|----|-----|
| 1  | 7   |
| 3  | 7   |
| 5  | 7   |

These records are adjacent when the existing
rows are ordered by id.

However, their ID values are not consecutive.

The original self-join solution returns
no qualifying value because:

3 - 1 = 2

5 - 3 = 2

A LAG() solution that checks values only
would classify them as consecutive existing rows.

### Why Can Auto-Increment IDs Have Gaps?

In production databases, gaps may result from:

- Deleted records.
- Rolled-back transactions.
- Failed insertions.
- Allocation of auto-increment values.

Therefore, an auto-incrementing primary key
does not guarantee a permanently gap-free sequence.

### Selecting the Correct Interpretation

If the requirement is consecutive integer IDs:

Check that neighboring IDs differ by one.

If the requirement is consecutive existing records:

Order records by id and compare neighboring
values using window functions.

The original solution is appropriate for
the standard consecutive-ID interpretation
of the LeetCode problem.

## Important Concept 9: Window Functions

Window functions calculate values across
related rows while preserving the individual
records.

Unlike GROUP BY, they do not automatically
collapse the input into aggregate groups.

Common window functions include:

- ROW_NUMBER()
- RANK()
- DENSE_RANK()
- LAG()
- LEAD()
- SUM() OVER()
- AVG() OVER()
- COUNT() OVER()

For consecutive-record analysis, LAG() and
LEAD() are particularly useful.

MySQL 8.0 and later supports these functions.

## Important Concept 10: LAG()

LAG() retrieves a value from an earlier
row in an ordered window.

### Syntax

```sql
lag(expression, offset, default_value)
over (
    partition by column_name
    order by column_name
)
```

PARTITION BY is optional.

The default offset is 1.

If the requested previous row does not exist,
the default result is NULL unless another
default value is specified.

### Example

```sql
select id,
       num,
       lag(num, 1) over (order by id) as previous_num,
       lag(num, 2) over (order by id) as second_previous_num
from Logs;
```

For the sequence:

7, 7, 7, 7, 2, 2

The result is:

| id | num | previous_num | second_previous_num |
|----|-----|--------------|---------------------|
| 1  | 7   | NULL         | NULL                |
| 2  | 7   | 7            | NULL                |
| 3  | 7   | 7            | 7                   |
| 4  | 7   | 7            | 7                   |
| 5  | 2   | 7            | 7                   |
| 6  | 2   | 2            | 7                   |

Rows 3 and 4 contain values matching
both previous records.

Therefore, 7 qualifies.

## Important Concept 11: LEAD()

LEAD() retrieves a value from a later
row in an ordered window.

### Syntax

```sql
lead(expression, offset, default_value)
over (
    order by column_name
)
```

For example:

```sql
select id,
       num,
       lead(num, 1) over (order by id) as next_num,
       lead(num, 2) over (order by id) as second_next_num
from Logs;
```

For the sequence:

7, 7, 7, 7, 2, 2

| id | num | next_num | second_next_num |
|----|-----|----------|-----------------|
| 1  | 7   | 7        | 7               |
| 2  | 7   | 7        | 7               |
| 3  | 7   | 7        | 2               |
| 4  | 7   | 2        | 2               |
| 5  | 2   | 2        | NULL            |
| 6  | 2   | NULL     | NULL            |

Rows 1 and 2 contain the beginnings
of qualifying triplets.

## Important Concept 12: LAG() vs LEAD()

| Feature | LAG() | LEAD() |
|---------|-------|--------|
| Direction | Earlier rows | Later rows |
| Default offset | 1 | 1 |
| Missing neighbor | NULL by default | NULL by default |
| Common use | Previous value comparison | Next value comparison |
| Consecutive analysis | End of streak window | Beginning of streak window |

Both require a meaningful ordering
for sequential analysis.

For this problem:

```sql
over (order by id)
```

establishes the log sequence.

It does not guarantee the ordering
of the final query output.

## Important Concept 13: Why PARTITION BY num Is Incorrect

Consider this sequence:

| id | num |
|----|-----|
| 1  | 7   |
| 2  | 2   |
| 3  | 7   |
| 4  | 5   |
| 5  | 7   |

Using:

```sql
lag(num, 1) over (
    partition by num
    order by id
)
```

would compare each value only with
previous records containing that same value.

For value 7, the partition contains:

IDs 1, 3 and 5.

These records are not consecutive in
the original sequence.

Partitioning by num removes the context
needed to identify uninterrupted streaks.

Therefore, when comparing adjacent log records,
use:

```sql
lag(num) over (order by id)
```

Partition by an independent sequence identifier,
such as user_id or device_id, only when
the problem requires separate sequences.

## Important Concept 14: Filtering Window Function Results

In MySQL, window functions cannot be used
directly inside WHERE at the same query level.

The following is invalid:

```sql
select num
from Logs
where num = lag(num) over (order by id);
```

The window result must first be calculated
inside a CTE or derived table.

```sql
with log_details as (
    select id,
           num,
           lag(num) over (order by id) as previous_num
    from Logs
)
select num
from log_details
where num = previous_num;
```

The outer WHERE can filter the already
calculated previous_num column.

## Alternative Approach 1: Explicit SELF JOIN

```sql
select distinct l1.num as ConsecutiveNums
from Logs l1
join Logs l2
on l1.id = l2.id + 1
and l1.num = l2.num
join Logs l3
on l2.id = l3.id + 1
and l2.num = l3.num;
```

Both ID and value comparisons are expressed
inside the ON clauses.

Because these are INNER JOIN operations,
the matching conditions can be placed in ON
or WHERE without changing the logical result.

That equivalence does not generally apply
to OUTER JOIN queries.

## Alternative Approach 2: LAG() With Two Previous Rows

```sql
with log_details as (
    select id,
           num,
           lag(num, 1) over (
               order by id
           ) as previous_num,
           lag(num, 2) over (
               order by id
           ) as second_previous_num
    from Logs
)
select distinct num as ConsecutiveNums
from log_details
where num = previous_num
and num = second_previous_num;
```

### Explanation

For every record:

1. Retrieve the immediately preceding value.
2. Retrieve the value two positions earlier.
3. Compare both values with the current value.
4. Return matching values without duplicates.

This checks consecutive existing rows.

It is equivalent to the original approach
when the IDs are gap-free.

## Alternative Approach 3: LEAD() With Two Following Rows

```sql
with log_details as (
    select id,
           num,
           lead(num, 1) over (
               order by id
           ) as next_num,
           lead(num, 2) over (
               order by id
           ) as second_next_num
    from Logs
)
select distinct num as ConsecutiveNums
from log_details
where num = next_num
and num = second_next_num;
```

Instead of detecting the end of a qualifying
triplet, this formulation detects its beginning.

It also uses adjacency among existing rows.

## Alternative Approach 4: Combined LAG() and LEAD()

```sql
with log_details as (
    select id,
           num,
           lag(num) over (
               order by id
           ) as previous_num,
           lead(num) over (
               order by id
           ) as next_num
    from Logs
)
select distinct num as ConsecutiveNums
from log_details
where num = previous_num
and num = next_num;
```

This approach treats the current record
as the middle of a three-record window.

For example:

Previous = 7

Current = 7

Next = 7

The current value qualifies.

This is a concise window-function solution.

## Alternative Approach 5: Gap-Aware LAG()

To preserve the exact consecutive-ID
semantics of the original query:

```sql
with log_details as (
    select id,
           num,

           lag(id, 1) over (
               order by id
           ) as previous_id,

           lag(id, 2) over (
               order by id
           ) as second_previous_id,

           lag(num, 1) over (
               order by id
           ) as previous_num,

           lag(num, 2) over (
               order by id
           ) as second_previous_num

    from Logs
)
select distinct num as ConsecutiveNums
from log_details
where num = previous_num
and num = second_previous_num
and id - previous_id = 1
and previous_id - second_previous_id = 1;
```

This version checks both value equality
and consecutive integer IDs.

It does not treat records separated
by missing IDs as consecutive.

## Alternative Approach 6: Correlated EXISTS

```sql
select distinct l1.num as ConsecutiveNums
from Logs l1
where exists (
    select 1
    from Logs l2
    where l2.id = l1.id - 1
    and l2.num = l1.num
)
and exists (
    select 1
    from Logs l3
    where l3.id = l1.id - 2
    and l3.num = l1.num
);
```

For every candidate record, check whether:

- A matching record exists at id - 1.
- A matching record exists at id - 2.

The primary key ensures that each ID
identifies at most one record.

This implements the same consecutive-ID
logic without explicitly constructing
a three-way joined output.

## Important Concept 15: Gaps and Islands

Gaps and Islands is a common SQL pattern
for identifying uninterrupted sequences.

An island is a continuous group of records
satisfying a particular condition.

A gap is a break between such groups.

For example:

```text
7 7 7 7 | 2 2 | 5 5 5 | 2 | 7 7 7
```

There are five islands.

| Value | Start ID | End ID | Length |
|-------|----------|--------|--------|
| 7     | 1        | 4      | 4      |
| 2     | 5        | 6      | 2      |
| 5     | 7        | 9      | 3      |
| 2     | 10       | 10     | 1      |
| 7     | 11       | 13     | 3      |

Unlike fixed three-row comparisons,
Gaps and Islands can calculate the
complete length of every streak.

It is useful for problems involving:

- Consecutive login days.
- Winning streaks.
- Repeated transaction failures.
- Continuous system availability.
- Uninterrupted attendance.
- Consecutive measurements.
- Continuous periods of inventory shortage.

## Alternative Approach 7: Gaps and Islands Using ROW_NUMBER()

```sql
with numbered_logs as (
    select id,
           num,

           row_number() over (
               order by id
           ) as global_rn,

           row_number() over (
               partition by num
               order by id
           ) as value_rn

    from Logs
),
streaks as (
    select num,
           global_rn - value_rn as island_id,
           count(*) as streak_length
    from numbered_logs
    group by num, global_rn - value_rn
)
select distinct num as ConsecutiveNums
from streaks
where streak_length >= 3;
```

### Intuition

Within an uninterrupted streak of the same value:

- The global row number increases by one.
- The value-specific row number also increases by one.

Therefore, their difference remains constant.

When another value interrupts the sequence,
the global row number advances while the
original value's row number does not.

The difference changes when that value
appears again.

This gives separate identifiers to
separate streaks.

### Detailed Dry Run

| id | num | global_rn | value_rn | Difference |
|----|-----|-----------|----------|------------|
| 1  | 7   | 1         | 1        | 0          |
| 2  | 7   | 2         | 2        | 0          |
| 3  | 7   | 3         | 3        | 0          |
| 4  | 7   | 4         | 4        | 0          |
| 5  | 2   | 5         | 1        | 4          |
| 6  | 2   | 6         | 2        | 4          |
| 7  | 5   | 7         | 1        | 6          |
| 8  | 5   | 8         | 2        | 6          |
| 9  | 5   | 9         | 3        | 6          |
| 10 | 2   | 10        | 3        | 7          |
| 11 | 7   | 11        | 5        | 6          |
| 12 | 7   | 12        | 6        | 6          |
| 13 | 7   | 13        | 7        | 6          |

Group by both num and the difference.

| num | island_id | streak_length |
|-----|-----------|---------------|
| 7   | 0         | 4             |
| 2   | 4         | 2             |
| 5   | 6         | 3             |
| 2   | 7         | 1             |
| 7   | 6         | 3             |

Notice that 5 and 7 can have the
same island_id value.

Therefore, grouping only by island_id
would incorrectly combine unrelated streaks.

Both num and island_id must be included
in GROUP BY.

After applying streak_length >= 3:

| num | streak_length |
|-----|---------------|
| 7   | 4             |
| 5   | 3             |
| 7   | 3             |

DISTINCT returns:

7, 5

This version defines continuity using
existing row positions.

For consecutive integer IDs, replace
global_rn with id in the difference:

id - value_rn

This causes missing IDs to break an island.

## Alternative Approach 8: Gaps and Islands Using Running SUM()

```sql
with previous_values as (
    select id,
           num,
           lag(id) over (
               order by id
           ) as previous_id,
           lag(num) over (
               order by id
           ) as previous_num
    from Logs
),
boundaries as (
    select id,
           num,
           case
               when previous_id is not null
                and id = previous_id + 1
                and num = previous_num
               then 0
               else 1
           end as new_group
    from previous_values
),
islands as (
    select id,
           num,
           sum(new_group) over (
               order by id
               rows between unbounded preceding
               and current row
           ) as island_id
    from boundaries
)
select distinct num as ConsecutiveNums
from islands
where num is not null
group by num, island_id
having count(*) >= 3;
```

### Step 1: Identify Streak Boundaries

A new streak begins when:

- The current value differs from the previous value.
- The current ID is not consecutive to the previous ID.
- The current record is the first record.

Assign:

1 = New streak

0 = Continuation of current streak

### Step 2: Calculate Running SUM()

Using the dry-run example:

| id | num | new_group | island_id |
|----|-----|-----------|-----------|
| 1  | 7   | 1         | 1         |
| 2  | 7   | 0         | 1         |
| 3  | 7   | 0         | 1         |
| 4  | 7   | 0         | 1         |
| 5  | 2   | 1         | 2         |
| 6  | 2   | 0         | 2         |
| 7  | 5   | 1         | 3         |
| 8  | 5   | 0         | 3         |
| 9  | 5   | 0         | 3         |
| 10 | 2   | 1         | 4         |
| 11 | 7   | 1         | 5         |
| 12 | 7   | 0         | 5         |
| 13 | 7   | 0         | 5         |

The cumulative sum increases whenever
a new streak begins.

Every record belonging to the same
streak receives the same island_id.

### Step 3: Group and Filter

Group by num and island_id.

Calculate the length of each streak.

Retain streaks containing at least
three records.

This formulation explicitly breaks streaks
when integer IDs are missing.

To define adjacency using existing rows only,
remove the condition:

id = previous_id + 1

## Important Concept 16: Window Frames

The running SUM() solution uses:

```sql
rows between unbounded preceding
and current row
```

This means the window starts from
the first record of the ordered partition
and extends through the current record.

For boundary indicators:

1, 0, 0, 1, 0, 1

The cumulative sums are:

1, 1, 1, 2, 2, 3

Window frames are important for:

- Running totals.
- Cumulative counts.
- Moving averages.
- Streak identification.

ROW_NUMBER(), LAG() and LEAD() have their
own positional semantics; a running aggregate's
window frame should not be confused with those.

## Alternative Approach 9: Sliding Window Aggregation

For consecutive existing rows, another
approach is to examine a three-row frame.

```sql
with log_windows as (
    select id,
           num,

           count(num) over (
               order by id
               rows between 2 preceding
               and current row
           ) as window_count,

           min(num) over (
               order by id
               rows between 2 preceding
               and current row
           ) as minimum_value,

           max(num) over (
               order by id
               rows between 2 preceding
               and current row
           ) as maximum_value

    from Logs
)
select distinct num as ConsecutiveNums
from log_windows
where window_count = 3
and minimum_value = maximum_value;
```

### Intuition

A three-row window contains three identical
non-NULL values if:

- It contains three non-NULL values.
- Its minimum equals its maximum.

For example:

7, 7, 7

MIN = 7

MAX = 7

COUNT = 3

The window qualifies.

For:

7, 2, 7

MIN and MAX differ.

The window does not qualify.

This formulation assumes the same comparison
and collation semantics for the string values.

It can be extended to windows of arbitrary
fixed lengths by modifying the frame boundaries.

## Comparison of Approaches

| Approach | Consecutive Integer IDs | Main Advantage |
|----------|-------------------------|----------------|
| Original implicit SELF JOIN | Yes | Direct comparison |
| Explicit SELF JOIN | Yes | Readability |
| LAG() | No | Previous-row analysis |
| LEAD() | No | Future-row analysis |
| LAG() + LEAD() | No | Centered comparison |
| Gap-aware LAG() | Yes | Explicit gap validation |
| Correlated EXISTS | Yes | Existence-based checks |
| ROW_NUMBER() difference | Optional | Arbitrary streak lengths |
| Running SUM() | Optional | Flexible island boundaries |
| Sliding window | No | Fixed-length window analysis |

The original self-join approach is appropriate
for a fixed streak length of three.

For arbitrary streak lengths, Gaps and Islands
is more general and maintainable.

No approach is universally faster.

Performance depends on indexes, sorting,
window processing and optimizer decisions.

## Common Incorrect Approaches

### 1. Counting Total Occurrences

```sql
select num as ConsecutiveNums
from Logs
group by num
having count(*) >= 3;
```

This ignores whether occurrences are adjacent.

### 2. Missing Consecutive-ID Conditions

```sql
select distinct l1.num as ConsecutiveNums
from Logs l1, Logs l2, Logs l3
where l1.num = l2.num
and l2.num = l3.num;
```

The same record can match itself across
all three aliases.

Even a value appearing once could qualify.

### 3. Missing Value Comparisons

Matching consecutive IDs alone identifies
triplets regardless of their values.

Both ID adjacency and value equality
are necessary for the original approach.

### 4. Checking Only Two Records

```sql
select distinct l1.num as ConsecutiveNums
from Logs l1
join Logs l2
on l1.id = l2.id + 1
and l1.num = l2.num;
```

This identifies streaks of length at least two,
not three.

### 5. Omitting DISTINCT or GROUP BY

Long streaks generate multiple matching triplets.

Without duplicate removal, the same value
could appear several times.

### 6. Using OR Instead of AND

```sql
where l1.num = l2.num
or l2.num = l3.num;
```

This accepts triplets containing only
two matching values.

All three values must match.

### 7. Partitioning LAG() by num

This compares occurrences of the same value
while ignoring intervening different values.

Use the complete ordered log sequence.

### 8. Using ROW_NUMBER() Alone

ROW_NUMBER() assigns sequential positions.

It does not determine whether adjacent
values are identical.

Additional comparison or island-grouping
logic is required.

### 9. Grouping by island_id Alone

Different values can share the same difference
between global and partitioned row numbers.

Group by both num and island_id.

### 10. Using COUNT(*) = 3 for Complete Streaks

When grouping complete islands:

```sql
having count(*) = 3
```

would exclude streaks of length four or more.

The requirement is at least three.

Correct:

```sql
having count(*) >= 3
```

### 11. Assuming Physical Row Order

A relational table does not have an inherent
guaranteed output order.

Use ORDER BY id inside window functions
when defining log adjacency.

### 12. Filtering Values Before Calculating Adjacency

Consider:

7, 2, 7, 5, 7

Filtering the input with:

```sql
where num = '7'
```

before calculating LAG() removes the interruptions.

The remaining records appear adjacent,
even though they were separated originally.

Calculate adjacency over the complete
relevant sequence before filtering values.

## Logical Query Execution Order

The original query follows this
conceptual processing sequence:

1. FROM:
   Reference Logs using l1, l2 and l3.

2. WHERE:
   Match consecutive IDs and identical values.

3. GROUP BY:
   Group qualifying triplets by l1.num.

4. SELECT:
   Return the value as ConsecutiveNums.

For the improved explicit JOIN version:

1. FROM and JOIN:
   Establish consecutive record relationships.

2. WHERE:
   Check matching values.

3. SELECT:
   Project the required column.

4. DISTINCT:
   Remove duplicate output values.

The actual physical execution plan may
apply predicates earlier or reorder joins.

## Mathematical Proof of Correctness

Consider a non-NULL logged value v.

Suppose three consecutive IDs are:

i, i + 1, i + 2

and all three records contain v.

Assign:

l3.id = i

l2.id = i + 1

l1.id = i + 2

Then:

l1.id - l2.id = 1

l2.id - l3.id = 1

Because all values are v:

l1.num = l2.num = l3.num

Therefore, the original WHERE conditions
are satisfied.

Every qualifying three-record streak
produces at least one matching triplet.

Conversely, suppose the query returns
a matching triplet.

The ID predicates guarantee that:

l1.id = l2.id + 1

l2.id = l3.id + 1

Thus, the records have consecutive integer IDs.

The value predicates guarantee that all
three records contain the same value.

Therefore, every returned value has a
consecutive-ID streak of length at least three.

Finally, GROUP BY l1.num removes repeated
qualifying values.

Hence, the original query is correct
for the consecutive-ID interpretation.

## Complexity Analysis

Let:

- N = Number of log records.
- D = Number of distinct qualifying values.
- T = Number of matching three-record triplets.

Because IDs are unique, each ending record
can match at most one preceding ID pair.

Therefore:

T <= max(0, N - 2)

### Naive Three-Way Join

Without exploiting matching conditions,
a conceptual three-way Cartesian product
has N³ combinations.

A naive implementation could therefore
perform O(N³) work.

However, this is not necessarily the
execution strategy used by MySQL.

### Indexed SELF JOIN

The id column is the primary key.

A suitable indexed execution plan can:

1. Scan candidate records.
2. Look up the preceding ID.
3. Look up the second preceding ID.
4. Compare their values.

With B-tree point lookups, an illustrative
processing bound is:

O(N log N)

before any additional duplicate-elimination cost.

Hash-based duplicate elimination may
require expected O(T) time and O(D) space.

### Hash-Based Matching

If records are indexed conceptually
in an efficient hash map:

Expected lookup construction: O(N)

Expected neighbor comparisons: O(N)

Expected duplicate elimination: O(T)

Overall expected time: O(N)

Auxiliary space: O(N + D)

This describes a possible algorithm,
not a guaranteed MySQL execution plan.

### LAG() and LEAD()

If the database must sort records by id:

Sorting: O(N log N)

Neighbor evaluation: O(N)

Duplicate elimination: Depends on strategy.

If a suitable ordered scan is available,
the ordering cost may be reduced.

Window functions may also require buffering
or intermediate materialization.

### Gaps and Islands

The ROW_NUMBER() solution requires
two window calculations.

They use different ordering arrangements:

- Global ordering by id.
- Partitioned ordering by num and id.

Sorting and grouping may result in
O(N log N) processing.

Additional temporary storage may be O(N).

### Important Clarification

SQL complexity depends on:

- Join algorithms.
- Index availability.
- Window-processing strategies.
- Data distribution.
- String comparison costs.
- Temporary tables.
- Available memory.
- Database optimizer decisions.

It is incorrect to conclude that every
three-way SELF JOIN necessarily runs
in O(N³) time.

## Performance Considerations

### 1. Existing Primary Key

```sql
primary key (id)
```

The existing index supports ID lookups.

This is directly useful when searching
for neighboring records.

Creating an identical additional index
would be redundant.

### 2. Prefer Direct Equality Predicates

Compare:

```sql
l1.id - l2.id = 1
```

with:

```sql
l2.id = l1.id - 1
```

The second form exposes an equality
between a candidate ID and a calculated
lookup value.

This may make indexed access easier
for a suitable join strategy.

The optimizer may also transform
equivalent expressions.

Performance should be verified rather
than assumed.

### 3. Sargability

A sargable predicate allows the database
to make effective use of an index
for searching.

Applying arithmetic or functions directly
to indexed columns can sometimes make
efficient index access harder.

For example:

```sql
where id = 100
```

is generally more directly index-searchable than:

```sql
where id + 1 = 101
```

The actual treatment depends on the
database optimizer.

### 4. Remove Redundant Comparisons

The condition:

```sql
l1.num = l3.num
```

is unnecessary when both adjacent
equality comparisons already hold.

Removing it simplifies the query.

The performance difference may be negligible.

### 5. DISTINCT vs GROUP BY

DISTINCT clearly communicates that
only duplicate elimination is needed.

GROUP BY is useful when additional
aggregate statistics are required.

Actual execution costs may be similar.

### 6. Avoid Large Numbers of SELF JOINs

For three consecutive records,
two joins are sufficient.

For 100 consecutive records,
a fixed self-join formulation would
require 99 joins.

This becomes difficult to maintain
and may exceed database limits.

Gaps and Islands or a suitable window
approach is more general.

### 7. Additional Indexes

A standalone index on num does not
automatically solve the original problem.

The sequence is determined by id,
not by grouping all equal num values.

For InnoDB, the primary-key clustered
index already stores the complete row.

Additional indexes should only be
introduced for demonstrated workload needs.

### 8. Inspect the Execution Plan

```sql
explain
select distinct l1.num as ConsecutiveNums
from Logs l1
join Logs l2
on l2.id = l1.id - 1
and l2.num = l1.num
join Logs l3
on l3.id = l1.id - 2
and l3.num = l1.num;
```

EXPLAIN can help identify:

- Join order.
- Table scans.
- Primary-key lookups.
- Estimated rows examined.
- Temporary tables.
- Duplicate-elimination operations.

EXPLAIN ANALYZE, where supported,
provides actual execution statistics.

No schema modifications are required
for the LeetCode solution.

## Edge Cases

| Scenario | Expected Result |
|----------|-----------------|
| 7, 7, 7 | Return 7 |
| 7, 7 | Empty result |
| 7, 2, 7, 7 | Empty result |
| 7, 7, 7, 7 | Return 7 once |
| 7, 7, 7, 2, 7, 7, 7 | Return 7 once |
| 7, 7, 7, 5, 5, 5 | Return 7 and 5 |
| 1, 2, 3, 4 | Empty result |
| Every record contains the same value | Return it if at least three consecutive records exist |
| Qualifying streak begins at first record | Included |
| Qualifying streak ends at last record | Included |
| IDs contain gaps | Original query requires gap-free triplets |
| Records are inserted in arbitrary display order | IDs establish the sequence |
| Only one record exists | Empty result |
| Empty table | Empty result |
| NULL values, if permitted | Ordinary equality does not treat them as matching |

For string values, comparisons follow
the database's applicable collation rules.

If exact byte-level equality is required
in a different production problem,
the comparison semantics must be specified.

## Connection With DSA and Competitive Programming

This problem is closely related to
linear traversal, sliding windows,
run-length encoding and streak detection.

### C++ Approach 1: Fixed-Size Window

Assume the vector contains the values
in their required sequence.

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<string> consecutiveNumbers(
    const vector<string>& nums
) {
    unordered_set<string> result;

    for (size_t i = 2; i < nums.size(); i++) {

        // Compare three neighboring elements
        if (nums[i] == nums[i - 1] &&
            nums[i - 1] == nums[i - 2]) {

            result.insert(nums[i]);
        }
    }

    return vector<string>(
        result.begin(),
        result.end()
    );
}
```

For the input:

7, 7, 7, 7, 2, 2, 5, 5, 5

The result contains:

7, 5

The unordered_set removes repeated results.

### Complexity

Expected Time Complexity: O(N)

Auxiliary Space Complexity: O(D)

These estimates treat value comparisons
and hashing as constant-cost operations.

For arbitrarily long strings, their
processing costs must also be considered.

### C++ Approach 2: Generalized Streak Counter

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<string> findConsecutiveValues(
    const vector<string>& nums,
    int k
) {
    unordered_set<string> result;

    if (k <= 0) {
        return {};
    }

    int streak = 0;

    for (size_t i = 0; i < nums.size(); i++) {

        // Start a new streak when the value changes
        if (i == 0 || nums[i] != nums[i - 1]) {
            streak = 1;
        } else {
            streak++;
        }

        // Record values meeting the required length
        if (streak >= k) {
            result.insert(nums[i]);
        }
    }

    return vector<string>(
        result.begin(),
        result.end()
    );
}
```

This solution supports arbitrary streak
lengths without increasing the number
of comparisons per position.

For k = 3, it solves the original
consecutive-row version.

If the input also contains IDs,
the streak must reset whenever the
current ID is not the previous ID + 1
to reproduce the original SQL semantics.

### SQL vs C++ Mapping

| SQL | C++ |
|-----|-----|
| l1.num | nums[i] |
| l2.num | nums[i - 1] |
| l3.num | nums[i - 2] |
| LAG(num, 1) | nums[i - 1] |
| LEAD(num, 1) | nums[i + 1] |
| DISTINCT | unordered_set |
| Island boundary | Change of value |
| Island length | Streak counter |
| HAVING COUNT(*) >= K | streak >= k |

## Interview Follow-up Questions

### 1. What is the main challenge?

The problem requires consecutive occurrences,
not merely a total frequency of three.

The order of records must be considered.

### 2. Why did you use three table aliases?

Each alias represents one record
in a candidate three-record sequence.

### 3. How many joins are actually performed?

There are three table references
and two logical joins connecting them.

### 4. Is the original query a SELF JOIN?

Yes.

The same table is referenced multiple
times and related through ID conditions.

### 5. What is implicit JOIN syntax?

It lists table references separated
by commas and places matching conditions
in WHERE.

### 6. Why is explicit JOIN preferable?

It makes relationships between tables
more visible and easier to maintain.

### 7. Why is l1.num = l3.num redundant?

Because equality is transitive.

If l1.num = l2.num and l2.num = l3.num,
then l1.num = l3.num follows.

### 8. Why check IDs as well as values?

Matching values alone does not establish
that their occurrences are consecutive.

### 9. Why not simply use COUNT(*) >= 3?

That counts all occurrences regardless
of intervening different values.

### 10. Why is DISTINCT necessary?

A long streak produces multiple
overlapping matching triplets.

DISTINCT ensures each qualifying value
appears only once.

### 11. Can GROUP BY replace DISTINCT?

Yes, in this query, because the only
selected column is also the grouping column.

### 12. Does a streak of four records qualify?

Yes.

The requirement is at least three,
not exactly three.

### 13. How many qualifying triplets exist
in a streak of length ten?

10 - 2 = 8.

However, the value appears only once
in the final output.

### 14. What is LAG()?

A window function that retrieves a
value from an earlier ordered row.

### 15. What is LEAD()?

A window function that retrieves a
value from a later ordered row.

### 16. What does the second argument
in LAG(num, 2) mean?

It specifies an offset of two rows
before the current record.

### 17. What happens when the previous
row does not exist?

LAG() returns NULL by default.

A different default can be supplied
as its third argument.

### 18. Why use ORDER BY id?

It defines the sequence in which
neighboring records are compared.

### 19. Does ORDER BY inside OVER()
sort the final result?

Not necessarily.

A separate outer ORDER BY is required
for guaranteed final result ordering.

### 20. Why not PARTITION BY num?

It would ignore intervening different
values and could incorrectly classify
separated occurrences as consecutive.

### 21. Can LAG() be used directly in WHERE?

Not at the same query level in MySQL.

Calculate it in a CTE or derived table,
then filter its result.

### 22. What is the difference between
GROUP BY and PARTITION BY?

GROUP BY collapses rows into aggregate groups.

PARTITION BY defines groups for window
calculations while preserving rows.

### 23. What is ROW_NUMBER()?

A window function assigning sequential
row numbers within an ordered partition.

### 24. What is Gaps and Islands?

A SQL technique for identifying
uninterrupted sequences and their boundaries.

### 25. Why subtract two row numbers?

Within a streak of identical values,
both row numbers increase together.

Their difference remains constant,
creating a group identifier.

### 26. Why group by both num and the
ROW_NUMBER() difference?

Different values can share the same
difference.

Both columns are required to distinguish
their streaks.

### 27. How does running SUM() identify islands?

Assign one to each streak boundary
and zero to continuing records.

The cumulative sum remains constant
within each island.

### 28. How would you find values appearing
at least five times consecutively?

Using the numbered_logs approach:

```sql
with numbered_logs as (
    select num,
           row_number() over (
               order by id
           ) -
           row_number() over (
               partition by num
               order by id
           ) as island_id
    from Logs
)
select distinct num as ConsecutiveNums
from numbered_logs
group by num, island_id
having count(*) >= 5;
```

This uses consecutive existing rows.

For consecutive integer IDs, replace
the first ROW_NUMBER() with id.

### 29. How would you find streaks containing
exactly three records?

First identify complete islands.

Then use:

```sql
having count(*) = 3
```

Filtering complete islands distinguishes
exactly three from longer streaks.

### 30. How would you retrieve the start ID,
end ID and length of every streak?

```sql
with numbered_logs as (
    select id,
           num,
           id - row_number() over (
               partition by num
               order by id
           ) as island_id
    from Logs
)
select num,
       min(id) as start_id,
       max(id) as end_id,
       count(*) as streak_length
from numbered_logs
where num is not null
group by num, island_id
order by start_id;
```

This formulation treats gaps in integer
IDs as streak boundaries.

### 31. How would you find the longest
consecutive streak of every value?

```sql
with numbered_logs as (
    select num,
           id - row_number() over (
               partition by num
               order by id
           ) as island_id
    from Logs
),
streaks as (
    select num,
           count(*) as streak_length
    from numbered_logs
    where num is not null
    group by num, island_id
)
select num,
       max(streak_length) as longest_streak
from streaks
group by num;
```

The inner aggregation calculates
individual streak lengths.

The outer aggregation retrieves the
maximum length for each value.

Using the dry-run example:

| num | longest_streak |
|-----|----------------|
| 7   | 4              |
| 2   | 2              |
| 5   | 3              |

### 32. How would you find all streaks
tied for the maximum length?

```sql
with numbered_logs as (
    select id,
           num,
           id - row_number() over (
               partition by num
               order by id
           ) as island_id
    from Logs
),
streaks as (
    select num,
           min(id) as start_id,
           max(id) as end_id,
           count(*) as streak_length
    from numbered_logs
    where num is not null
    group by num, island_id
)
select *
from streaks
where streak_length = (
    select max(streak_length)
    from streaks
);
```

The scalar subquery determines the
maximum streak length.

All matching streaks are retained.

### 33. How would you detect three consecutive
login days for each user?

Assume a table:

Activity(user_id, activity_date)

```sql
with unique_days as (
    select distinct user_id, activity_date
    from Activity
    where activity_date is not null
),
numbered_days as (
    select user_id,
           activity_date,
           date_sub(
               activity_date,
               interval row_number() over (
                   partition by user_id
                   order by activity_date
               ) day
           ) as island_id
    from unique_days
)
select distinct user_id
from numbered_days
group by user_id, island_id
having count(*) >= 3;
```

The date minus row-number pattern
creates a constant island identifier
for uninterrupted daily sequences.

Duplicate activities on the same day
must be removed before numbering.

### 34. How would you find three consecutive
failed login attempts for each user?

Assume:

LoginAttempts(user_id, attempt_id, status)

```sql
with attempt_details as (
    select user_id,
           attempt_id,
           status,

           lag(status, 1) over (
               partition by user_id
               order by attempt_id
           ) as previous_status,

           lag(status, 2) over (
               partition by user_id
               order by attempt_id
           ) as second_previous_status

    from LoginAttempts
)
select distinct user_id
from attempt_details
where status = 'failed'
and previous_status = 'failed'
and second_previous_status = 'failed';
```

Partitioning by user_id is appropriate
because each user has a separate
login-attempt sequence.

Do not filter only failed attempts
before calculating LAG(), because successful
attempts must interrupt the streak.

### 35. Can auto-incrementing IDs have gaps?

Yes.

Deletions, rollbacks and other allocation
behavior can leave gaps.

AUTO_INCREMENT does not guarantee a
permanently continuous integer sequence.

### 36. How would you handle missing IDs?

First establish the business requirement.

For consecutive existing rows, use LAG()
or ROW_NUMBER() based on row positions.

For consecutive integer IDs, retain
explicit ID-difference conditions.

### 37. What is a Cartesian product?

It combines every record from one
relation with every record from another.

Three unconstrained references to
an N-row table have N³ logical combinations.

### 38. Does the original query necessarily
execute in O(N³)?

No.

The optimizer may use primary-key lookups
or other efficient join strategies.

The unconstrained Cartesian product
size is not a guaranteed physical cost.

### 39. What index is useful for this problem?

The existing primary-key index on id
supports neighboring-record lookups
and ordered access.

### 40. Is LAG() always faster than SELF JOIN?

No.

SELF JOIN may benefit from indexed lookups.

LAG() may benefit from ordered processing,
but it can also require sorting and buffering.

Use execution plans to compare them.

### 41. Which approach is best for arbitrary
streak lengths?

Gaps and Islands is generally more
maintainable than adding many self joins.

It also supports start IDs, end IDs
and complete streak lengths.

### 42. How would you process billions
of continuously arriving logs?

Possible approaches include:

- Maintain the latest value per logical stream.
- Maintain the current streak length.
- Process events in the required sequence.
- Persist state across processing failures.
- Handle duplicate event delivery.
- Handle late-arriving or out-of-order events.
- Use indexed historical queries for reconciliation.

These are hypothetical production extensions.

The appropriate design depends on
ordering guarantees, throughput,
latency and consistency requirements.

## Production System Design: Real-Time Streak Detection

This section is a hypothetical extension,
not part of the original LeetCode solution.

Suppose an application receives a continuous
stream of logs and must detect repeated events.

Repeatedly querying the entire historical
Logs table can become expensive.

Instead, maintain incremental state.

### Example State Table

```sql
create table StreamStreakState (
    stream_id bigint primary key,
    last_event_id bigint not null,
    last_value varchar(255),
    streak_length bigint not null
);
```

For every incoming event:

1. Retrieve the current stream state.
2. Verify whether the event is new.
3. Check whether its value matches last_value.
4. Check sequence continuity if required.
5. Increment or reset the streak length.
6. Persist the updated state.
7. Generate an alert when the threshold is reached.

### Example

| Incoming Value | Previous Value | New Streak |
|----------------|----------------|------------|
| Error | None | 1 |
| Error | Error | 2 |
| Error | Error | 3 |
| Success | Error | 1 |
| Error | Success | 1 |

An alert can be generated when the
Error streak reaches three.

### Important Production Considerations

- Atomic state updates.
- Idempotency.
- Duplicate event handling.
- Event ordering.
- Concurrent processing.
- Recovery after failure.
- Late-arriving events.
- Alert deduplication.
- Periodic reconciliation.

A stream-processing system could maintain
this state incrementally rather than
recomputing every historical streak.

However, the sequential state must remain
consistent with the authoritative log history.

## Relationship With Previous Problems

### 197. Rising Temperature

Both problems use SELF JOIN to compare
records at consecutive positions in time
or in an ID sequence.

Rising Temperature compares temperatures
on consecutive dates.

Consecutive Numbers compares logged values
across three consecutive records.

### 550. Game Play Analysis IV

Used MIN() OVER(PARTITION BY player_id)
to calculate each player's first login.

Both problems demonstrate the use of
window functions for sequential analysis.

### 1070. Product Sales Analysis III

Introduced ROW_NUMBER(), RANK() and
DENSE_RANK() as alternative techniques.

The current problem uses ROW_NUMBER()
differences to identify uninterrupted
groups of equal values.

### 619. Biggest Single Number

Used GROUP BY and HAVING COUNT(*) = 1
to identify values occurring once.

That problem operates on global frequency.

The current problem demonstrates why
global frequency is insufficient when
record order matters.

### 1141. User Activity for the Past 30 Days I

Used dates and distinct user counting.

A consecutive-login-day extension
combines date processing, deduplication
and the Gaps and Islands pattern.

### 1731. The Number of Employees Which Report
to Each Employee

Used SELF JOIN to establish a hierarchical
relationship between two employee records.

The current problem uses SELF JOIN to
establish sequential relationships among
three log records.

### 610. Triangle Judgement

Combined multiple Boolean conditions
using AND.

The current problem similarly requires
every adjacency and value-equality
condition to be satisfied.

## Key Takeaways

- Consecutive frequency differs from total frequency.
- SELF JOIN allows multiple references to one table.
- Three table aliases represent a three-record window.
- Implicit JOIN uses comma-separated table references.
- Explicit JOIN improves relationship readability.
- Cartesian product size does not necessarily describe
  physical query execution cost.
- Consecutive integer IDs must differ by exactly one.
- Equality is transitive.
- Redundant equality comparisons can be removed.
- DISTINCT removes repeated qualifying values.
- GROUP BY can also deduplicate selected grouping columns.
- A streak of length K contains K - 2 three-record windows.
- LAG() retrieves previous-row values.
- LEAD() retrieves subsequent-row values.
- Window functions preserve original rows.
- ORDER BY inside OVER() establishes window ordering.
- Window ordering does not guarantee final output ordering.
- PARTITION BY must reflect independent logical sequences.
- Window function results can be filtered in an outer query.
- ROW_NUMBER() differences can identify islands.
- Running SUM() can assign streak-group identifiers.
- Gaps and Islands supports arbitrary streak lengths.
- Complete island lengths distinguish exactly K from at least K.
- Window frames support sliding and cumulative calculations.
- Auto-incrementing IDs can contain gaps.
- Consecutive IDs and consecutive existing rows are different.
- Primary-key indexes may support efficient neighbor lookups.
- Sargable predicates may improve indexed access.
- SQL performance depends on the physical execution plan.
- Sequential SQL patterns relate closely to sliding windows
  and streak counters in DSA.
