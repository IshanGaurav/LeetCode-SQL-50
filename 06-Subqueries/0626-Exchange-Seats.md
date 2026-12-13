# 626. Exchange Seats

## Problem Link

[LeetCode - Exchange Seats](https://leetcode.com/problems/exchange-seats/)

**Difficulty:** Medium

**SQL Concepts:** CASE WHEN, IF(), MOD(), Modulo Operator, Scalar Subqueries, MAX(), COUNT(), Conditional Selection, Odd-Even Positions, SELF JOIN, LEFT JOIN, COALESCE(), LAG(), LEAD(), ROW_NUMBER(), Window Functions, Bitwise XOR, Boundary Conditions, Query Optimization

## Problem Understanding

We are given the following table:

### Seat

| Column  | Data Type |
|---------|-----------|
| id      | int       |
| student | varchar   |

- id is the primary key.
- Each record represents a student and their seat ID.
- Seat IDs form a continuous sequence beginning at 1.

We need to exchange the seats of adjacent pairs
of students.

The required swaps are:

- Seat 1 with Seat 2.
- Seat 3 with Seat 4.
- Seat 5 with Seat 6.
- And so on.

If the total number of students is odd,
the final student remains in their original seat.

Return the result ordered by id in ascending order.

## Intuition

Consider the following seating arrangement:

| id | student |
|----|---------|
| 1  | Amit    |
| 2  | Rahul   |
| 3  | Priya   |
| 4  | Neha    |
| 5  | Karan   |

We need to exchange students in adjacent pairs.

Amit exchanges seats with Rahul.

Priya exchanges seats with Neha.

Karan remains unchanged because there is
no sixth student.

Instead of swapping the student names directly,
we can modify their seat IDs.

Observe the ID transformation:

| Original ID | New ID |
|-------------|--------|
| 1           | 2      |
| 2           | 1      |
| 3           | 4      |
| 4           | 3      |
| 5           | 5      |

There is a clear mathematical pattern.

### Case 1: Odd Seat ID

If the current seat ID is odd,
the student moves to the following seat.

New ID = id + 1

Examples:

1 -> 2

3 -> 4

### Case 2: Even Seat ID

If the current seat ID is even,
the student moves to the previous seat.

New ID = id - 1

Examples:

2 -> 1

4 -> 3

### Case 3: Last Seat With an Odd ID

If the last seat ID is odd,
there is no following student available
for the exchange.

Therefore:

New ID = id

We can identify the last seat using:

```sql
select max(id)
from Seat
```

We can identify odd seat IDs using:

```sql
id % 2 = 1
```

Combining these conditions inside CASE WHEN
allows us to calculate the new seat ID
for every student.

Finally, sorting by the calculated ID
produces the required seating arrangement.

## Observations

- Every student must appear exactly once.
- The number of output rows must equal the
  number of input rows.
- Student names must remain unchanged.
- Only the seat assignment changes.
- Seat IDs start from 1.
- Seat IDs increase continuously without gaps.
- Every complete pair contains one odd
  seat ID and one even seat ID.
- Odd IDs normally increase by one.
- Even IDs decrease by one.
- The last odd ID must remain unchanged.
- MAX(id) identifies the last seat.
- COUNT(*) equals MAX(id) for nonempty input
  under the original continuous-ID guarantee.
- The modulo operator identifies odd and even IDs.
- CASE WHEN evaluates conditions in order.
- The special boundary condition must be checked first.
- The MAX(id) subquery is a non-correlated
  scalar subquery.
- No JOIN is required in the original solution.
- No GROUP BY is required.
- DISTINCT is unnecessary.
- ORDER BY id sorts the transformed IDs.
- The query changes only the output, not
  the underlying database records.

## Approach

1. Access the Seat table.
2. Calculate the largest seat ID using MAX(id).
3. For every student, evaluate their current seat ID.
4. If the ID is odd and equals the maximum ID,
   retain the original ID.
5. Otherwise, if the ID is odd, add one.
6. If the ID is even, subtract one.
7. Assign the calculated expression the alias id.
8. Preserve the student column.
9. Sort by the transformed seat ID in ascending order.

## Dry Run

### Example Input: Seat

| id | student |
|----|---------|
| 1  | Amit    |
| 2  | Rahul   |
| 3  | Priya   |
| 4  | Neha    |
| 5  | Karan   |
| 6  | Riya    |
| 7  | Arjun   |

There are seven students.

Since seven is odd, the last student's
seat must remain unchanged.

### Step 1: Calculate the Maximum Seat ID

```sql
select max(id)
from Seat;
```

Result:

MAX(id) = 7

The last seat ID is 7.

### Step 2: Identify Odd and Even IDs

```sql
id % 2
```

| id | id % 2 | Type |
|----|--------|------|
| 1  | 1      | Odd  |
| 2  | 0      | Even |
| 3  | 1      | Odd  |
| 4  | 0      | Even |
| 5  | 1      | Odd  |
| 6  | 0      | Even |
| 7  | 1      | Odd  |

### Step 3: Evaluate the First WHEN Condition

```sql
when id = (select max(id) from Seat)
and id % 2 = 1
then id
```

| id | Is Last ID? | Is Odd? | First Condition |
|----|-------------|---------|-----------------|
| 1  | No          | Yes     | FALSE           |
| 2  | No          | No      | FALSE           |
| 3  | No          | Yes     | FALSE           |
| 4  | No          | No      | FALSE           |
| 5  | No          | Yes     | FALSE           |
| 6  | No          | No      | FALSE           |
| 7  | Yes         | Yes     | TRUE            |

Only seat 7 satisfies the first condition.

Therefore, Arjun remains in seat 7.

### Step 4: Evaluate the Remaining Conditions

```sql
when id % 2 = 1 then id + 1
else id - 1
```

Every other odd ID increases by one.

Every even ID decreases by one.

### Intermediate Result

| Original ID | Student | Calculation | New ID |
|-------------|---------|-------------|--------|
| 1           | Amit    | 1 + 1       | 2      |
| 2           | Rahul   | 2 - 1       | 1      |
| 3           | Priya   | 3 + 1       | 4      |
| 4           | Neha    | 4 - 1       | 3      |
| 5           | Karan   | 5 + 1       | 6      |
| 6           | Riya    | 6 - 1       | 5      |
| 7           | Arjun   | Unchanged   | 7      |

### Step 5: Apply ORDER BY id

The calculated seat IDs are sorted
in ascending order.

### Final Output

| id | student |
|----|---------|
| 1  | Rahul   |
| 2  | Amit    |
| 3  | Neha    |
| 4  | Priya   |
| 5  | Riya    |
| 6  | Karan   |
| 7  | Arjun   |

All complete pairs have been exchanged.

The final student remains unchanged.

## Dry Run 2: Even Number of Students

### Input

| id | student |
|----|---------|
| 1  | A       |
| 2  | B       |
| 3  | C       |
| 4  | D       |

MAX(id) = 4

The last seat is even.

Therefore, the special first condition
does not apply to any record.

### ID Transformation

| Original ID | New ID |
|-------------|--------|
| 1           | 2      |
| 2           | 1      |
| 3           | 4      |
| 4           | 3      |

### Final Output

| id | student |
|----|---------|
| 1  | B       |
| 2  | A       |
| 3  | D       |
| 4  | C       |

Every student participates in an exchange.

## Original SQL Solution

```sql
# Write your MySQL query statement below

select

-- Calculate the new seat ID
case

-- Keep the last student unchanged if the ID is odd
when id = (select max(id) from seat)
     and id % 2=1 then id

-- Move other odd-positioned students forward
when id % 2=1 then id+1

-- Move even-positioned students backward
else id-1

end as id,

-- Preserve the student name
student

from seat

-- Sort by the new seat IDs
order by id
```

The original SQL logic has been preserved.

The solution is correct under the original
problem constraints.

The official table name is Seat.

Exact table-name capitalization is preferable
on case-sensitive MySQL installations.

## Formatted SQL Solution

```sql
select
    case
        when id = (select max(id) from Seat)
             and id % 2 = 1
        then id

        when id % 2 = 1
        then id + 1

        else id - 1
    end as id,

    student

from Seat
order by id;
```

No logical changes have been made.

## Important Concept 1: Modulo Operator

The modulo operator returns the remainder
after integer division.

Examples:

```sql
select 7 % 2;
-- Output: 1

select 8 % 2;
-- Output: 0
```

For positive integer seat IDs:

id % 2 = 0 indicates an even ID.

id % 2 = 1 indicates an odd ID.

MySQL also supports the MOD() function.

```sql
mod(id, 2)
```

Both formulations are equivalent here.

### Applications of Modulo

- Odd-even position classification.
- Alternating records.
- Pair formation.
- Cyclic scheduling.
- Round-robin assignment.
- Periodic operations.
- Grouping sequential records into batches.

## Important Concept 2: CASE WHEN Evaluation Order

CASE evaluates WHEN conditions in order.

The result associated with the first
TRUE condition is returned.

This is why the special boundary condition
must appear before the general odd-ID condition.

### Incorrect Ordering

```sql
case
    when id % 2 = 1 then id + 1

    when id = (select max(id) from Seat)
         and id % 2 = 1
    then id

    else id - 1
end
```

For the final odd ID, such as 7:

The first condition is already TRUE.

The expression returns 8.

The special boundary condition is never selected.

This produces an invalid seat assignment.

### Correct Ordering

```sql
case
    when id = (select max(id) from Seat)
         and id % 2 = 1
    then id

    when id % 2 = 1 then id + 1

    else id - 1
end
```

Always check specific exceptions before
more general matching conditions.

## Important Concept 3: Scalar Subqueries

A scalar subquery produces at most one
row containing one column.

The original solution uses:

```sql
(select max(id) from Seat)
```

MAX(id) without GROUP BY returns one
aggregate row.

For seven students, the value is 7.

The value can be used directly inside
a comparison or arithmetic expression.

### Additional Examples

Find employees earning above average:

```sql
select employee_id
from Employees
where salary > (
    select avg(salary)
    from Employees
);
```

Find products having the highest price:

```sql
select product_id
from Products
where price = (
    select max(price)
    from Products
);
```

These queries use aggregate scalar subqueries.

If a scalar subquery unexpectedly produces
multiple rows, MySQL raises an error.

If a scalar subquery produces no rows,
its result is NULL.

## Important Concept 4: Non-Correlated Subqueries

The original MAX(id) subquery does not
reference the current outer record.

```sql
select max(id)
from Seat
```

Its result is independent of which student
the outer query is evaluating.

Therefore, it is a non-correlated subquery.

The database can evaluate its result
independently and potentially reuse it.

This does not mean every physical execution
plan is guaranteed to evaluate it exactly once.

## Important Concept 5: MAX(id) vs COUNT(*)

The original problem guarantees that IDs
form a sequence:

1, 2, 3, ..., N

Therefore, for nonempty input:

MAX(id) = N

COUNT(*) = N

Both can identify the last seat.

However, consider a different table:

| id |
|----|
| 1  |
| 2  |
| 5  |

MAX(id) = 5

COUNT(*) = 3

The values are no longer equivalent.

The original problem's continuous-ID
guarantee is therefore essential.

For an empty table:

MAX(id) returns NULL.

COUNT(*) returns zero.

The original outer query returns no rows
when Seat is empty.

## Important Concept 6: Output Alias and ORDER BY

The calculated seat ID is assigned:

```sql
end as id
```

The original solution then uses:

```sql
order by id
```

In this MySQL SELECT query, ORDER BY id
resolves to the output column alias.

Consequently, it sorts by the transformed
seat ID rather than the original seat ID.

For clarity, an intermediate alias could
also be used:

```sql
with exchanged as (
    select
        case
            when id % 2 = 0 then id - 1
            when id = (select max(id) from Seat)
                then id
            else id + 1
        end as new_id,
        student
    from Seat
)
select new_id as id, student
from exchanged
order by new_id;
```

This makes the distinction between original
and calculated IDs explicit.

## Important Concept 7: SELECT vs UPDATE

The original query is a SELECT statement.

It calculates a new seating arrangement
in the result set.

It does not modify the Seat table.

Executing the query multiple times against
unchanged data produces the same transformed
arrangement.

By contrast, UPDATE would permanently change
stored values.

Directly updating primary-key IDs can also
cause duplicate-key conflicts during swaps.

The original LeetCode problem requires
query output, not permanent data modification.

## Important Concept 8: Pair Formation

For a one-based sequence, adjacent pairs are:

(1, 2), (3, 4), (5, 6), ...

A pair identifier can be calculated using:

```sql
floor((id - 1) / 2)
```

| id | Pair Identifier |
|----|-----------------|
| 1  | 0               |
| 2  | 0               |
| 3  | 1               |
| 4  | 1               |
| 5  | 2               |
| 6  | 2               |
| 7  | 3               |

The modulo operation determines the
position within a pair.

The division operation determines
which pair contains the record.

This is a useful pattern for grouping
ordered records into fixed-size batches.

## Alternative Approach 1: Check Even IDs First

```sql
select
    case
        when id % 2 = 0 then id - 1

        when id = (select max(id) from Seat)
        then id

        else id + 1
    end as id,
    student
from Seat
order by id;
```

### Explanation

The first condition handles all even IDs.

Any row reaching the second condition
must therefore have an odd ID.

The explicit odd-ID check is no longer
necessary in the second condition.

This is a concise variation of the
original approach.

## Alternative Approach 2: COUNT(*) Instead of MAX()

```sql
select
    case
        when id % 2 = 1
             and id = (select count(*) from Seat)
        then id

        when id % 2 = 1 then id + 1

        else id - 1
    end as id,
    student
from Seat
order by id;
```

Since IDs are continuous and begin at 1,
COUNT(*) equals the final seat ID
for nonempty input.

Both MAX(id) and COUNT(*) are valid
under the original constraints.

MAX(id) may benefit from the existing
primary-key index more directly,
depending on the execution plan.

## Alternative Approach 3: Nested IF()

```sql
select
    if(
        id % 2 = 0,
        id - 1,
        if(
            id = (select max(id) from Seat),
            id,
            id + 1
        )
    ) as id,
    student
from Seat
order by id;
```

The outer IF checks whether the ID is even.

The inner IF handles the final odd ID.

This is a MySQL-specific solution.

CASE WHEN is generally more readable
and portable across database systems.

## Alternative Approach 4: CROSS JOIN With Aggregate

```sql
select
    case
        when s.id % 2 = 0 then s.id - 1
        when s.id = m.max_id then s.id
        else s.id + 1
    end as id,
    s.student
from Seat s
cross join (
    select max(id) as max_id
    from Seat
) m
order by id;
```

The derived table contains one row
with the maximum seat ID.

CROSS JOIN attaches that value to
every original record.

For N students:

N x 1 = N rows

Therefore, this CROSS JOIN does not
cause quadratic row growth.

This approach separates the aggregate
calculation from the row-level transformation.

## Alternative Approach 5: LEFT SELF JOIN

Instead of changing seat IDs, we can
preserve the IDs and retrieve the student
belonging to the corresponding partner seat.

```sql
select s1.id,
       case
           when s2.id is null then s1.student
           else s2.student
       end as student
from Seat s1
left join Seat s2
on s2.id = case
               when s1.id % 2 = 1
               then s1.id + 1
               else s1.id - 1
           end
order by s1.id;
```

### Intermediate Result

| s1.id | Original Student | Partner ID | Partner Student |
|-------|------------------|------------|-----------------|
| 1     | Amit             | 2          | Rahul           |
| 2     | Rahul            | 1          | Amit            |
| 3     | Priya            | 4          | Neha            |
| 4     | Neha             | 3          | Priya           |
| 5     | Karan            | NULL       | NULL            |

For seat 5, the expected partner seat 6
does not exist.

LEFT JOIN preserves the unmatched record.

The CASE expression retrieves the original
student when the partner is absent.

### Why Check s2.id Instead of s2.student?

id is a non-NULL primary key.

Checking the partner's key distinguishes
an absent record from an existing partner
whose student value might be NULL.

If student is guaranteed non-NULL,
COALESCE can be used as a shorter version:

```sql
select s1.id,
       coalesce(s2.student, s1.student) as student
from Seat s1
left join Seat s2
on s2.id = case
               when s1.id % 2 = 1
               then s1.id + 1
               else s1.id - 1
           end
order by s1.id;
```

The key-based CASE formulation is more robust
if nullable student values are permitted.

## Alternative Approach 6: LAG() and LEAD()

```sql
with neighbors as (
    select id,
           student,

           lag(student) over (
               order by id
           ) as previous_student,

           lead(student) over (
               order by id
           ) as next_student,

           lead(id) over (
               order by id
           ) as next_id
    from Seat
)
select id,
       case
           when id % 2 = 0 then previous_student

           when next_id is null then student

           else next_student
       end as student
from neighbors
order by id;
```

### Intuition

For odd seat IDs, retrieve the next student.

For even seat IDs, retrieve the previous student.

For the final odd seat, there is no next row.

Therefore, preserve the original student.

### Intermediate Result

| id | student | previous_student | next_student |
|----|---------|------------------|--------------|
| 1  | Amit    | NULL             | Rahul        |
| 2  | Rahul   | Amit             | Priya        |
| 3  | Priya   | Rahul            | Neha         |
| 4  | Neha    | Priya            | Karan        |
| 5  | Karan   | Neha             | NULL         |

The CASE expression selects the required
neighbor according to the seat's parity.

This approach uses neighboring-row analysis
rather than transforming seat IDs.

It requires MySQL 8.0 or later.

## Alternative Approach 7: Window MAX()

```sql
with seat_details as (
    select id,
           student,
           max(id) over () as max_id
    from Seat
)
select
    case
        when id = max_id and id % 2 = 1
        then id

        when id % 2 = 1 then id + 1

        else id - 1
    end as id,
    student
from seat_details
order by id;
```

MAX(id) OVER() calculates the largest ID
while preserving every original row.

Unlike ordinary aggregate MAX(), it does not
collapse the input into one result row.

No scalar subquery is required.

However, this formulation introduces
window processing that the original
solution does not need.

## Alternative Approach 8: Bitwise XOR

Using zero-based positions, adjacent
positions can be exchanged by toggling
the least significant bit.

Zero-based positions:

0, 1, 2, 3, 4, 5

Applying XOR with 1:

0 XOR 1 = 1

1 XOR 1 = 0

2 XOR 1 = 3

3 XOR 1 = 2

The least significant bit determines parity.

Since seat IDs are one-based, we first
subtract one, apply XOR, and add one.

Partner ID:

((id - 1) XOR 1) + 1

MySQL uses ^ as the bitwise XOR operator.

```sql
select
    case
        when id = (select max(id) from Seat)
             and id % 2 = 1
        then id

        else ((id - 1) ^ 1) + 1
    end as id,
    student
from Seat
order by id;
```

### Binary Dry Run

| id | Zero-Based ID | Binary | XOR 1 | New ID |
|----|---------------|--------|-------|--------|
| 1  | 0             | 000    | 1     | 2      |
| 2  | 1             | 001    | 0     | 1      |
| 3  | 2             | 010    | 3     | 4      |
| 4  | 3             | 011    | 2     | 3      |
| 5  | 4             | 100    | 5     | 6      |
| 6  | 5             | 101    | 4     | 5      |

The last odd ID still requires special handling.

This approach demonstrates the relationship
between parity and bit manipulation.

The original CASE WHEN approach is easier
to read in ordinary production SQL.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| Original CASE + MAX() | Simple and correct |
| Even IDs first | Removes a redundant condition |
| COUNT(*) | Uses total student count |
| Nested IF() | MySQL-specific conditional expression |
| CROSS JOIN | Separates aggregate calculation |
| LEFT SELF JOIN | Exchanges student values directly |
| LAG() + LEAD() | Demonstrates adjacent-row analysis |
| Window MAX() | Avoids scalar subquery |
| Bitwise XOR | Demonstrates parity through binary operations |

The original solution is preferable for
clarity and its minimal query structure.

LEFT JOIN and window functions are useful
alternatives for interview preparation.

## Advanced Extension: Non-Consecutive Seat IDs

The original solution depends on the
continuous-ID guarantee.

Consider a different problem with:

| id | student |
|----|---------|
| 10 | Amit    |
| 20 | Rahul   |
| 35 | Priya   |
| 40 | Neha    |
| 90 | Karan   |

If adjacent existing seats must be exchanged,
ID parity is no longer appropriate.

We must first establish logical positions
using ROW_NUMBER().

```sql
with numbered_seats as (
    select id,
           student,
           row_number() over (
               order by id
           ) as rn
    from Seat
)
select s1.id,
       case
           when s2.rn is null then s1.student
           else s2.student
       end as student
from numbered_seats s1
left join numbered_seats s2
on s2.rn = case
               when s1.rn % 2 = 1
               then s1.rn + 1
               else s1.rn - 1
           end
order by s1.id;
```

### Intermediate Positions

| id | student | rn |
|----|---------|----|
| 10 | Amit    | 1  |
| 20 | Rahul   | 2  |
| 35 | Priya   | 3  |
| 40 | Neha    | 4  |
| 90 | Karan   | 5  |

### Final Output

| id | student |
|----|---------|
| 10 | Rahul   |
| 20 | Amit    |
| 35 | Neha    |
| 40 | Priya   |
| 90 | Karan   |

This preserves the existing seat IDs
while exchanging adjacent students.

This is a hypothetical extension, not
a correction required by LeetCode 626.

## Common Incorrect Approaches

### 1. Forgetting the Last Odd Seat

```sql
case
    when id % 2 = 1 then id + 1
    else id - 1
end
```

For seven students, seat 7 becomes seat 8.

The final student must remain unchanged.

### 2. Keeping the Last Seat Unchanged Regardless of Parity

```sql
case
    when id = (select max(id) from Seat)
    then id

    when id % 2 = 1 then id + 1

    else id - 1
end
```

For six students:

Seat 5 becomes 6.

Seat 6 remains 6.

This creates two output rows with ID 6
and leaves ID 5 missing.

Only an odd final seat should remain unchanged.

### 3. Checking the General Odd Condition First

The special exception would never be selected
for the final odd seat.

CASE ordering matters.

### 4. Reversing the Odd-Even Transformation

```sql
case
    when id % 2 = 1 then id - 1
    else id + 1
end
```

Seat 1 would become seat 0.

The required pairs are (1,2), (3,4), etc.

### 5. Omitting ORDER BY

SQL does not guarantee the required
ascending output order without ORDER BY.

### 6. Using INNER JOIN for Partner Matching

An INNER JOIN removes the final odd student
because that student has no partner.

Use LEFT JOIN if the unmatched row must remain.

### 7. Assuming Names Are Unique

Two students may have the same name.

Seat IDs, not student names, identify
individual records.

### 8. Using DISTINCT Unnecessarily

The transformation already produces
one row per original student.

DISTINCT is unnecessary.

Using DISTINCT on student alone could
incorrectly remove students with identical names.

### 9. Assuming MAX(id) Always Equals COUNT(*)

This equivalence depends on IDs being
continuous and beginning at 1.

It does not hold for arbitrary database tables.

### 10. Partitioning LAG() or LEAD() by student

This would compare occurrences of identical
names rather than adjacent seats.

The relevant sequence is established by id.

### 11. Using Bitwise XOR Directly on One-Based IDs

```sql
id ^ 1
```

For id = 1, the result is zero.

Convert to zero-based positions first.

### 12. Using UPDATE Instead of SELECT

The task requires a transformed result set.

It does not require permanent modification
of the original seating records.

## Logical Query Execution Order

Conceptually, the original query performs:

1. FROM:
   Access the Seat table.

2. Scalar subquery:
   Determine the maximum seat ID.

3. SELECT expression evaluation:
   Calculate the new ID for every student.

4. Alias assignment:
   Name the calculated column id.

5. ORDER BY:
   Sort the result using the calculated IDs.

This describes the logical calculation.

The actual physical execution strategy
is determined by the database optimizer.

## Mathematical Proof of Correctness

Let N represent the total number of students.

Because IDs are continuous and start at 1:

The valid seat IDs are 1 through N.

Define the transformation f(i):

- If i = N and N is odd, f(i) = i.
- Otherwise, if i is odd, f(i) = i + 1.
- Otherwise, f(i) = i - 1.

### Case 1: Complete Adjacent Pair

Consider a complete pair:

(2k - 1, 2k)

The first ID is odd.

Therefore:

f(2k - 1) = 2k

The second ID is even.

Therefore:

f(2k) = 2k - 1

The two students exchange their seat IDs.

### Case 2: Unpaired Final Student

If N is odd, the last seat has no partner.

The first CASE condition evaluates to TRUE.

Therefore:

f(N) = N

The final student remains unchanged.

### Uniqueness of Result IDs

Every complete pair is mapped onto
the same two seat IDs in reverse order.

Different pairs do not overlap.

The unpaired final seat, if present,
is mapped to itself.

Therefore, every valid seat ID appears
exactly once in the output.

### Additional Mathematical Property

The exchange is an involution.

Applying the same transformation twice
restores the original arrangement.

f(f(i)) = i

For example:

1 -> 2 -> 1

2 -> 1 -> 2

An unpaired final ID remains unchanged
after either application.

### Conclusion

Every complete adjacent pair is exchanged.

The final odd student remains unchanged.

Every student appears exactly once.

ORDER BY ensures ascending seat IDs.

Hence, the original solution is correct.

## Complexity Analysis

Let N represent the number of students.

### Step 1: Calculate MAX(id)

Without an appropriate index,
finding the maximum ID requires O(N) work.

Because id is the primary key, MySQL
may retrieve the maximum using an
efficient index access strategy.

A B-tree endpoint lookup can have
an illustrative O(log N) search cost.

### Step 2: Calculate New IDs

Each row requires a fixed number of:

- Comparisons.
- Modulo operations.
- Arithmetic operations.

Assuming the scalar MAX result is reused:

Time Complexity: O(N)

Algorithmic Working Space: O(1)

### Step 3: Sort the Transformed IDs

The query requires ascending output IDs.

Because the IDs are transformed using CASE,
an ordinary scan of the original primary-key
index may not provide the required order.

A comparison-based sort may require:

O(N log N) time

Depending on the database's sorting and
materialization strategy, additional storage
may be required.

### Overall Complexity

A typical evaluation involving a table scan,
constant-time row transformations and sorting
may require:

Time Complexity: O(N log N)

Transformation Working Space: O(1)

Possible Sorting or Intermediate Storage: O(N)

Output Space: O(N)

These are algorithmic estimates, not guaranteed
physical execution costs.

### LEFT SELF JOIN Approach

Each seat has at most one partner because
id is unique.

With indexed partner lookups, an illustrative
processing bound is O(N log N).

The optimizer may use a different strategy.

### Window Function Approach

LAG() and LEAD() require ordered processing.

If sorting is required:

Possible Time Complexity: O(N log N)

After ordering, fixed-offset neighbor
calculations can be performed in linear work.

Window processing may require additional
buffering or materialization.

## Performance Considerations

### 1. Existing Primary-Key Index

```sql
primary key (id)
```

This index can support:

- MAX(id) lookup.
- Ordered original-seat access.
- Partner-ID lookup in the SELF JOIN approach.

Creating an identical additional index
would be redundant.

### 2. MAX(id) vs COUNT(*)

In suitable indexed plans, MAX(id) may
retrieve the final index entry efficiently.

COUNT(*) generally needs to determine
the number of visible records.

However, actual performance depends on
the storage engine and execution plan.

### 3. Non-Correlated Scalar Subquery

The maximum ID does not depend on
the outer student.

The optimizer may compute it independently
rather than scanning the entire table
for every student.

Do not automatically classify the original
solution as O(N²) because it contains a subquery.

### 4. Sorting a Calculated Expression

ORDER BY id refers to the transformed ID.

Sorting a CASE expression may require
an additional sort operation.

The LEFT JOIN alternative preserves original
IDs, which may allow ordered access through
the primary-key index under a suitable plan.

### 5. Avoid Unnecessary Window Processing

The original query solves the problem
without ROW_NUMBER(), LAG() or LEAD().

Window functions are useful for generalized
requirements, but they are not mandatory here.

### 6. Inspect the Execution Plan

```sql
explain
select
    case
        when id = (select max(id) from Seat)
             and id % 2 = 1
        then id

        when id % 2 = 1 then id + 1

        else id - 1
    end as id,
    student
from Seat
order by id;
```

EXPLAIN can help inspect:

- Table access.
- Primary-key usage.
- Subquery execution.
- Sorting operations.
- Estimated row counts.

EXPLAIN ANALYZE, where supported,
provides actual execution statistics.

No schema changes are necessary for
the original LeetCode submission.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| One student | Remains unchanged |
| Two students | Both exchange seats |
| Three students | First pair exchanges; third remains |
| Even number of students | Every student participates |
| Odd number of students | Last student remains unchanged |
| Duplicate student names | Preserve all student records |
| Input displayed in arbitrary order | Use IDs to establish pairs |
| Large continuous ID sequence | Apply the same transformation |
| Empty table, if permitted | Empty result |
| Non-consecutive IDs | Outside original guarantee |
| IDs starting from zero | Requires a different parity rule |
| NULL seat ID | Prohibited by the primary key |

## Connection With DSA and Competitive Programming

The same problem can be solved by swapping
adjacent elements in an array.

### C++ Approach 1: In-Place Swapping

```cpp
#include <bits/stdc++.h>
using namespace std;

void exchangeSeats(vector<string>& students) {

    // Process one adjacent pair at a time
    for (size_t i = 0; i + 1 < students.size(); i += 2) {

        // Exchange the students
        swap(students[i], students[i + 1]);
    }
}
```

### Dry Run

Initial array:

[Amit, Rahul, Priya, Neha, Karan]

First iteration:

Swap index 0 and index 1.

[Rahul, Amit, Priya, Neha, Karan]

Second iteration:

Swap index 2 and index 3.

[Rahul, Amit, Neha, Priya, Karan]

The final student has no partner.

The loop condition prevents an
out-of-bounds access.

### Complexity

Time Complexity: O(N)

Auxiliary Space Complexity: O(1)

This assumes constant-time swaps of the
stored string objects.

Unlike the SQL query, the vector already
has a defined positional ordering.

Therefore, no final sorting is required.

### C++ Approach 2: ID Transformation

This approach reproduces the original
SQL logic more directly.

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<pair<int, string>> exchangeSeats(
    vector<pair<int, string>> seats
) {
    int maxId = static_cast<int>(seats.size());

    for (auto& [id, student] : seats) {

        // Preserve the final odd seat
        if (id == maxId && id % 2 == 1) {
            continue;
        }

        // Move odd IDs forward
        if (id % 2 == 1) {
            id++;
        }

        // Move even IDs backward
        else {
            id--;
        }
    }

    // Sort by the transformed IDs
    sort(
        seats.begin(),
        seats.end(),
        [](const auto& a, const auto& b) {
            return a.first < b.first;
        }
    );

    return seats;
}
```

This implementation assumes the original
continuous one-based ID sequence.

It requires C++17 for structured bindings.

Time Complexity: O(N log N)

The transformation itself takes O(N).

The final sort dominates the time complexity.

The input is copied by value, requiring O(N)
record storage in addition to sorting overhead.

## SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| CASE WHEN | if-else |
| id % 2 | Modulo operator |
| MAX(id) | Maximum element |
| COUNT(*) | Container size |
| id + 1 | Next position |
| id - 1 | Previous position |
| LAG() | Previous array element |
| LEAD() | Next array element |
| ROW_NUMBER() | Sequential array position |
| ORDER BY | std::sort() |
| Bitwise XOR | ^ operator |
| Seat exchange | std::swap() |

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

Conditional record transformation using
odd-even position classification.

### 2. Why use id % 2?

It determines whether the seat ID is odd or even.

### 3. Why add one to odd IDs?

Every non-final odd seat must exchange
with its following even seat.

### 4. Why subtract one from even IDs?

Every even seat exchanges with its
preceding odd seat.

### 5. Why is the last odd seat special?

It has no partner seat.

Moving it forward would create an invalid ID.

### 6. Why do we use MAX(id)?

It identifies the final seat in the
continuous one-based sequence.

### 7. Can COUNT(*) replace MAX(id)?

Yes, for nonempty input under the original
continuous-ID guarantee.

### 8. Does this equivalence hold for arbitrary IDs?

No.

Deleted records or gaps can cause
MAX(id) and COUNT(*) to differ.

### 9. What type of subquery is used?

A non-correlated scalar subquery.

It returns one aggregate value and
does not reference the outer row.

### 10. Why does CASE condition order matter?

CASE returns the result associated with
the first matching WHEN condition.

Specific exceptions must be handled
before general conditions.

### 11. Can the problem be solved without CASE WHEN?

Yes.

Nested IF() expressions or appropriately
structured joins can implement the same logic.

### 12. Why is ORDER BY necessary?

The calculated IDs may appear in a
different order from the original records.

The required result is sorted by new ID.

### 13. Does ORDER BY id use the calculated alias?

Yes, in the original MySQL SELECT query.

It refers to the output expression named id.

### 14. Does the original query change stored IDs?

No.

SELECT generates a result set without
modifying the original table.

### 15. Why is DISTINCT unnecessary?

The transformation is one-to-one.

Every student produces exactly one output row.

### 16. Can duplicate student names cause problems?

No.

The pairing is determined by unique seat IDs,
not student names.

### 17. Can a SELF JOIN solve the problem?

Yes.

Join every seat with its partner seat,
then retrieve the partner's student name.

### 18. Why use LEFT JOIN instead of INNER JOIN?

LEFT JOIN preserves the final odd student
when no partner exists.

INNER JOIN would remove that student.

### 19. Why check the joined primary key for NULL?

A NULL joined key reliably identifies
an unmatched partner record.

A nullable student field cannot always
distinguish absence from stored NULL data.

### 20. What does LAG() do?

It retrieves an earlier row's value
within an ordered window.

### 21. What does LEAD() do?

It retrieves a later row's value
within an ordered window.

### 22. How can window functions exchange seats?

For odd positions, retrieve the next student.

For even positions, retrieve the previous student.

Preserve the final student if the next
record does not exist.

### 23. How would you handle missing seat IDs?

Use ROW_NUMBER() to create continuous
logical positions.

Exchange records according to those positions
instead of the original ID parity.

### 24. What happens if IDs start at zero?

The parity rules reverse.

Even zero-based positions move forward.

Odd zero-based positions move backward.

The final unpaired position must still
remain unchanged.

### 25. How does XOR help with swapping?

XOR with 1 toggles the least significant bit.

For zero-based positions, this exchanges:

0 with 1, 2 with 3, 4 with 5, etc.

### 26. What is an involution?

A transformation that becomes the identity
when applied twice.

Adjacent pair swapping is an involution.

### 27. How would you identify the unpaired student?

```sql
select id, student
from Seat
where id = (select max(id) from Seat)
and id % 2 = 1;
```

An even-sized seating arrangement returns
no unpaired student.

### 28. How would you assign a pair number to every student?

```sql
select id,
       student,
       floor((id - 1) / 2) + 1 as pair_number
from Seat;
```

Seats 1 and 2 belong to pair 1.

Seats 3 and 4 belong to pair 2.

An unpaired final seat receives its own
incomplete pair number.

### 29. How would you reverse every group of three students?

For a complete group of size three,
the first and third positions exchange.

The middle position remains unchanged.

For continuous one-based IDs:

Group start = FLOOR((id - 1) / 3) * 3 + 1

Group end = Group start + 2

Reversed ID = Group start + Group end - id

If incomplete groups must remain unchanged:

```sql
with seat_groups as (
    select id,
           student,
           floor((id - 1) / 3) * 3 + 1
               as group_start,
           max(id) over () as max_id
    from Seat
)
select
    case
        when group_start + 2 > max_id then id
        else 2 * group_start + 2 - id
    end as id,
    student
from seat_groups
order by id;
```

This generalizes adjacent pair exchange
to fixed-size group reversal.

### 30. How would you reverse every group of K students?

For positive integer K:

Group start = FLOOR((id - 1) / K) * K + 1

Group end = Group start + K - 1

Reversed ID = Group start + Group end - id

Handle incomplete final groups according
to the specified business requirement.

### 31. How would you exchange seats independently in each classroom?

Assume:

ClassroomSeat(classroom_id, id, student)

Seat IDs are continuous within each classroom.

```sql
with seat_details as (
    select classroom_id,
           id,
           student,
           max(id) over (
               partition by classroom_id
           ) as max_id
    from ClassroomSeat
)
select classroom_id,
       case
           when id = max_id and id % 2 = 1
           then id

           when id % 2 = 1 then id + 1

           else id - 1
       end as id,
       student
from seat_details
order by classroom_id, id;
```

PARTITION BY calculates the maximum seat
independently for each classroom.

Students from different classrooms
must never exchange seats.

### 32. What is the time complexity of the original query?

The transformation itself takes O(N) work
assuming the maximum ID is reused.

The final sorting step may require
O(N log N) time.

Actual execution depends on the database plan.

### 33. Is a scalar subquery necessarily expensive?

No.

This subquery is independent of the outer
row and may be evaluated efficiently.

Its MAX(id) operation may also benefit
from the primary-key index.

### 34. Is the window-function approach always faster?

No.

Window functions can require sorting
and intermediate buffering.

The original CASE expression may be
simpler and more efficient.

### 35. How is this problem related to DSA?

It demonstrates adjacent-element swapping,
parity, boundary conditions and permutations.

For an already ordered array, adjacent
swapping takes O(N) time and O(1) space.

### 36. How would you permanently swap two students in a database?

Avoid directly exchanging primary-key IDs.

A better approach is to keep seat identities
fixed and exchange their assigned student IDs.

Use a transaction and protect the affected
records from concurrent changes.

Unique assignment constraints must also
be considered when performing the swap.

## Production System Design: Seat Assignment Management

This is a hypothetical production extension,
not part of the original LeetCode requirement.

Suppose we are building a classroom seating
or event seating management system.

A production system should distinguish:

- Seat identity.
- Student or attendee identity.
- Seat assignment.
- Assignment history.

### Example Schema

```sql
create table Students (
    student_id bigint primary key,
    student_name varchar(100) not null
);

create table Seats (
    seat_id bigint primary key,
    classroom_id bigint not null,
    seat_number int not null,

    unique key uq_classroom_seat (
        classroom_id,
        seat_number
    )
);

create table SeatAssignments (
    seat_id bigint primary key,
    student_id bigint not null unique,

    foreign key (seat_id)
        references Seats(seat_id),

    foreign key (student_id)
        references Students(student_id)
);
```

Separating Seats and SeatAssignments
allows physical seat identities to remain stable.

A student can change seats without changing
the seat's primary key.

### Why Not Swap Primary Keys Directly?

Suppose the existing seat IDs are:

1 and 2

Executing an update that changes ID 1 to 2
can conflict with the existing ID 2.

Primary-key changes may also affect
referencing foreign keys.

Stable entity identities make database
relationships easier to maintain.

### Transactional Seat Exchange

A production swap operation could:

1. Start a transaction.
2. Lock both relevant seat records and assignments
   using a consistent locking order.
3. Validate that both assignments still exist.
4. Verify authorization and classroom membership.
5. Save both student IDs.
6. Remove or temporarily release the two existing
   assignments within the transaction.
7. Insert the exchanged assignments.
8. Record the assignment history if required.
9. Commit the transaction.

Removing and reinserting both assignments
can avoid temporary uniqueness conflicts
when student_id is also unique.

All related write operations must follow
a consistent concurrency protocol.

On failure, roll back the entire operation.

### Concurrency Concerns

Suppose two requests attempt to perform:

Request A: Swap seats 1 and 2.

Request B: Swap seats 2 and 3.

Both operations involve seat 2.

Without appropriate concurrency control,
the final assignments may be inconsistent.

Relevant production techniques include:

- Database transactions.
- Row-level locking.
- Optimistic concurrency control.
- Consistent locking order.
- Idempotency keys.
- Audit logging.

A retried swap must be handled carefully.

Because swapping twice restores the original
arrangement, accidentally executing a request
twice can undo the intended operation.

This is why an idempotency mechanism matters
for a production swap API.

## Relationship With Previous Problems

### 1978. Employees Whose Manager Left the Company

Used a non-correlated multi-row subquery
inside NOT IN.

The current problem uses a non-correlated
scalar subquery inside CASE WHEN.

This demonstrates different subquery
result types.

### 610. Triangle Judgement

Used CASE WHEN to classify records according
to mathematical conditions.

The current problem uses CASE WHEN to
calculate a transformed numerical value.

CASE expressions can return both
textual and numerical results.

### 180. Consecutive Numbers

Used SELF JOIN, LAG() and LEAD() to compare
neighboring records.

These same concepts can exchange adjacent
students in the current problem.

### 1164. Product Price at a Given Date

Used MAX(change_date) to identify the
latest eligible record.

The current problem uses MAX(id) to
identify a boundary record.

### 1204. Last Person to Fit in the Bus

Used ordered processing and sequential
positions to identify a boundary.

The current problem also depends on
a well-defined sequence.

### 1789. Primary Department for Each Employee

Used conditional expressions to implement
multiple business rules.

The current problem demonstrates why
the order of CASE conditions matters
when a specific exception overlaps
a general condition.

## Key Takeaways

- Adjacent pairs can be identified using parity.
- Modulo distinguishes odd and even positions.
- Odd seat IDs normally increase by one.
- Even seat IDs decrease by one.
- The last odd seat must remain unchanged.
- CASE evaluates WHEN conditions in order.
- Specific exceptions should precede general rules.
- MAX(id) identifies the final seat.
- Scalar subqueries return at most one value.
- Non-correlated subqueries are logically independent.
- MAX(id) equals COUNT(*) only under appropriate
  sequence constraints and nonempty input.
- Output aliases can be referenced in ORDER BY.
- SELECT transformations do not modify stored data.
- LEFT JOIN preserves unmatched partner records.
- LAG() retrieves previous-row values.
- LEAD() retrieves next-row values.
- ROW_NUMBER() can create logical positions
  when original IDs contain gaps.
- Bitwise XOR can exchange zero-based adjacent positions.
- Pair swapping is an involution.
- The ID transformation preserves uniqueness.
- Row transformation takes linear work.
- Required result sorting may add O(N log N) work.
- Database execution costs depend on the actual plan.
- Stable primary keys are preferable in production systems.
- Permanent seat exchanges require transactional consistency.
- Retried swap operations require idempotency protection.

## References

- [LeetCode Problem](https://leetcode.com/problems/exchange-seats/)
- [MySQL Flow Control Functions](https://dev.mysql.com/doc/refman/8.4/en/flow-control-functions.html)
- [MySQL Window Functions](https://dev.mysql.com/doc/refman/8.4/en/window-functions.html)
