# 610. Triangle Judgement

## Problem Link

[LeetCode - Triangle Judgement](https://leetcode.com/problems/triangle-judgement/)

**Difficulty:** Easy

**SQL Concepts:** CASE WHEN, IF(), AND, OR, NOT, Boolean Expressions, Comparison Operators, Arithmetic Operators, Conditional Selection, Triangle Inequality Theorem, GREATEST(), LEAST(), NULL Handling, CHECK Constraints

## Problem Understanding

We are given the following table:

### Triangle

| Column | Data Type |
|--------|-----------|
| x      | int       |
| y      | int       |
| z      | int       |

- (x, y, z) is the composite primary key.
- Every row represents the lengths of three line segments.

We need to determine whether the three line segments
can form a valid triangle.

The output must contain:

- x
- y
- z
- triangle

The triangle column must contain:

- 'Yes' if the three sides can form a triangle.
- 'No' otherwise.

Every original record must appear in the output.

The result can be returned in any order.

## Intuition

The problem is based on the triangle inequality theorem.

For three lengths x, y and z to form a valid,
non-degenerate triangle, the sum of any two sides
must be strictly greater than the remaining side.

Therefore, the following three conditions must hold:

1. x + y > z
2. y + z > x
3. x + z > y

If any one of these conditions fails,
the three sides cannot form a valid triangle.

For example:

x = 3, y = 4, z = 5

3 + 4 > 5 -> TRUE

4 + 5 > 3 -> TRUE

3 + 5 > 4 -> TRUE

All three conditions are satisfied.

Therefore, the result is 'Yes'.

Now consider:

x = 2, y = 3, z = 5

2 + 3 > 5 -> FALSE

3 + 5 > 2 -> TRUE

2 + 5 > 3 -> TRUE

The first condition fails.

Therefore, the result is 'No'.

We can combine all three conditions using AND.

Since the required output is a textual label,
CASE WHEN can convert the Boolean result into
either 'Yes' or 'No'.

## Observations

- Each row can be evaluated independently.
- The triangle inequality theorem determines validity.
- All three inequalities must be satisfied.
- AND is required instead of OR.
- The comparisons must use > rather than >=.
- Equality produces a degenerate triangle.
- The original x, y and z columns must be preserved.
- CASE WHEN creates the required triangle column.
- CASE WHEN classifies records without removing them.
- WHERE would filter records instead of classifying them.
- The sides do not need to be sorted.
- The sides do not need to have different lengths.
- Equilateral and isosceles triangles are valid.
- The Pythagorean theorem is not the validity condition.
- No GROUP BY or aggregate function is necessary.
- No JOIN, subquery or window function is necessary.
- No ORDER BY clause is required.
- Checking the two smaller sides against the largest
  side is mathematically sufficient.
- The composite primary key prevents duplicate
  ordered triples of side lengths.

## Approach

1. Access the Triangle table.
2. Retrieve x, y and z.
3. Evaluate whether x + y > z.
4. Evaluate whether y + z > x.
5. Evaluate whether x + z > y.
6. Combine all three conditions using AND.
7. Use CASE WHEN to return 'Yes' if the combined
   condition is TRUE.
8. Otherwise, return 'No'.
9. Assign the alias triangle to the calculated column.
10. Return every original record with its classification.

## Dry Run

### Example Input: Triangle

| x  | y  | z  |
|----|----|----|
| 3  | 4  | 5  |
| 2  | 3  | 5  |
| 1  | 2  | 8  |
| 5  | 5  | 5  |
| 5  | 5  | 8  |
| 10 | 2  | 3  |
| 2  | 10 | 3  |
| 0  | 4  | 4  |
| 7  | 8  | 9  |

This custom example covers valid triangles,
degenerate triangles, equal sides, zero-length
segments and different positions of the largest side.

### Step 1: Evaluate Arithmetic Expressions

| x  | y  | z  | x+y | y+z | x+z |
|----|----|----|-----|-----|-----|
| 3  | 4  | 5  | 7   | 9   | 8   |
| 2  | 3  | 5  | 5   | 8   | 7   |
| 1  | 2  | 8  | 3   | 10  | 9   |
| 5  | 5  | 5  | 10  | 10  | 10  |
| 5  | 5  | 8  | 10  | 13  | 13  |
| 10 | 2  | 3  | 12  | 5   | 13  |
| 2  | 10 | 3  | 12  | 13  | 5   |
| 0  | 4  | 4  | 4   | 8   | 4   |
| 7  | 8  | 9  | 15  | 17  | 16  |

### Step 2: Evaluate All Three Conditions

| x  | y  | z  | x+y > z | y+z > x | x+z > y |
|----|----|----|---------|---------|---------|
| 3  | 4  | 5  | TRUE    | TRUE    | TRUE    |
| 2  | 3  | 5  | FALSE   | TRUE    | TRUE    |
| 1  | 2  | 8  | FALSE   | TRUE    | TRUE    |
| 5  | 5  | 5  | TRUE    | TRUE    | TRUE    |
| 5  | 5  | 8  | TRUE    | TRUE    | TRUE    |
| 10 | 2  | 3  | TRUE    | FALSE   | TRUE    |
| 2  | 10 | 3  | TRUE    | TRUE    | FALSE   |
| 0  | 4  | 4  | FALSE   | TRUE    | FALSE   |
| 7  | 8  | 9  | TRUE    | TRUE    | TRUE    |

### Step 3: Apply AND

The AND operator returns TRUE only when
all three conditions are TRUE.

| x  | y  | z  | Combined Condition |
|----|----|----|--------------------|
| 3  | 4  | 5  | TRUE               |
| 2  | 3  | 5  | FALSE              |
| 1  | 2  | 8  | FALSE              |
| 5  | 5  | 5  | TRUE               |
| 5  | 5  | 8  | TRUE               |
| 10 | 2  | 3  | FALSE              |
| 2  | 10 | 3  | FALSE              |
| 0  | 4  | 4  | FALSE              |
| 7  | 8  | 9  | TRUE               |

### Step 4: Apply CASE WHEN

```sql
case
    when x + y > z
     and y + z > x
     and x + z > y
    then 'Yes'
    else 'No'
end
```

Every TRUE result becomes 'Yes'.

Every FALSE result becomes 'No'.

### Final Output

| x  | y  | z  | triangle |
|----|----|----|----------|
| 3  | 4  | 5  | Yes      |
| 2  | 3  | 5  | No       |
| 1  | 2  | 8  | No       |
| 5  | 5  | 5  | Yes      |
| 5  | 5  | 8  | Yes      |
| 10 | 2  | 3  | No       |
| 2  | 10 | 3  | No       |
| 0  | 4  | 4  | No       |
| 7  | 8  | 9  | Yes      |

All nine original records are preserved.

Only an additional calculated column is generated.

## SQL Solution

```sql
# Write your MySQL query statement below

-- Retrieve the three side lengths
select x,y,z,

-- Check whether all triangle inequalities are satisfied
case when x+y > z and y+z >x and x+z > y

-- Return the appropriate classification
then 'Yes'
else 'No'

end as triangle

from triangle
```

The original SQL logic has been preserved.

The official table name is Triangle.

Using its exact capitalization is preferable
on case-sensitive MySQL installations.

## Important Concept 1: Triangle Inequality Theorem

Three lengths a, b and c form a non-degenerate
triangle if and only if:

a + b > c

b + c > a

a + c > b

The theorem ensures that the three line segments
can connect to form a closed triangle with
positive area.

### Valid Triangle

Sides: 3, 4, 5

3 + 4 = 7 > 5

Therefore, the two shorter sides can connect
the endpoints of the longest side.

### Invalid Triangle

Sides: 2, 3, 8

2 + 3 = 5 < 8

The shorter sides cannot reach across
the longest side.

### Degenerate Triangle

Sides: 2, 3, 5

2 + 3 = 5

The three segments can lie along a straight line,
but they cannot form a triangle with positive area.

Therefore, equality is not sufficient.

## Important Concept 2: Why Strict Inequality Is Necessary

The original query uses:

```sql
x + y > z
```

Using:

```sql
x + y >= z
```

would incorrectly accept cases where
the shorter sides sum exactly to the longest side.

| Sides | Strict Comparison | Non-Strict Comparison |
|-------|-------------------|-----------------------|
| 3, 4, 5 | Valid | Accepted |
| 2, 3, 5 | Invalid | Incorrectly accepted |
| 1, 2, 8 | Invalid | Rejected |

A degenerate triangle has zero area.

The problem requires ordinary valid triangles.

Therefore, all three comparisons must be strict.

## Important Concept 3: Checking Only the Largest Side

Suppose the sides are sorted such that:

a <= b <= c

For positive side lengths, the only condition
that needs to be explicitly checked is:

a + b > c

The remaining inequalities automatically hold.

### Mathematical Proof

Assume:

a + b > c

Since c >= b:

a + c >= a + b > c >= b

Therefore:

a + c > b

Similarly, since c >= a:

b + c >= b + a > c >= a

Therefore:

b + c > a

Thus, checking the sum of the two smaller sides
against the largest side is sufficient.

### SQL Implementation

We do not need to physically sort the side lengths.

GREATEST(x, y, z) retrieves the largest side.

The sum of the remaining two sides is:

x + y + z - GREATEST(x, y, z)

Therefore, the triangle condition becomes:

```sql
x + y + z - greatest(x, y, z)
    > greatest(x, y, z)
```

It can be simplified further to:

```sql
x + y + z > 2 * greatest(x, y, z)
```

Both expressions are mathematically equivalent
to the original inequalities for non-NULL lengths,
assuming arithmetic does not overflow.

The original three-condition solution is
more explicit and easier to understand.

## Important Concept 4: CASE WHEN

CASE is a conditional expression in SQL.

It evaluates conditions and returns
the corresponding result.

### General Syntax

```sql
case
    when condition_1 then result_1
    when condition_2 then result_2
    else default_result
end
```

SQL evaluates WHEN conditions in order
and returns the result associated with
the first TRUE condition.

If no condition is TRUE, the ELSE result
is returned.

If ELSE is omitted and no condition matches,
CASE returns NULL.

### Example: Salary Classification

```sql
select employee_id,
       salary,
       case
           when salary < 20000 then 'Low'
           when salary <= 50000 then 'Medium'
           else 'High'
       end as salary_category
from Employees;
```

CASE WHEN can classify records without
changing the original number of rows.

### Application in This Problem

```sql
case
    when x + y > z
     and y + z > x
     and x + z > y
    then 'Yes'
    else 'No'
end as triangle
```

The CASE expression generates a textual
classification for every row.

## Important Concept 5: Searched CASE vs Simple CASE

SQL supports two common CASE formulations.

### Simple CASE

```sql
case status
    when 'A' then 'Active'
    when 'I' then 'Inactive'
    else 'Unknown'
end
```

Simple CASE compares a single expression
against specified values.

### Searched CASE

```sql
case
    when age >= 18 then 'Adult'
    else 'Minor'
end
```

Searched CASE evaluates Boolean conditions.

The original triangle solution uses
searched CASE because it must evaluate
multiple mathematical inequalities.

## Important Concept 6: CASE WHEN vs IF()

MySQL provides the IF() function as another
way to perform conditional evaluation.

### Syntax

```sql
if(condition, true_result, false_result)
```

Example:

```sql
select if(10 > 5, 'Yes', 'No');
-- Output: Yes
```

The original CASE expression can be written as:

```sql
if(
    x + y > z
    and y + z > x
    and x + z > y,
    'Yes',
    'No'
)
```

### Comparison

| Feature | CASE WHEN | IF() |
|---------|-----------|------|
| Conditional evaluation | Yes | Yes |
| Multiple conditions | Yes | Through nested expressions |
| Standard SQL | Yes | No |
| Readability for complex rules | Generally better | Can become difficult |
| Conciseness for binary decisions | Good | Very good |
| Supported in MySQL | Yes | Yes |

CASE WHEN is generally more portable.

IF() is convenient for simple MySQL-specific
binary classifications.

## Important Concept 7: Logical Operators

SQL provides three fundamental logical operators:

- AND
- OR
- NOT

### AND

Returns TRUE when all conditions are TRUE,
assuming two-valued inputs.

| A | B | A AND B |
|---|---|---------|
| TRUE | TRUE | TRUE |
| TRUE | FALSE | FALSE |
| FALSE | TRUE | FALSE |
| FALSE | FALSE | FALSE |

### OR

Returns TRUE when at least one condition is TRUE,
assuming two-valued inputs.

| A | B | A OR B |
|---|---|--------|
| TRUE | TRUE | TRUE |
| TRUE | FALSE | TRUE |
| FALSE | TRUE | TRUE |
| FALSE | FALSE | FALSE |

### NOT

Reverses a Boolean condition.

| A | NOT A |
|---|-------|
| TRUE | FALSE |
| FALSE | TRUE |

The original problem requires every inequality
to hold simultaneously.

Therefore, AND is the appropriate operator.

## Important Concept 8: Why OR Would Be Incorrect

Consider:

x = 1, y = 2, z = 8

x + y > z -> FALSE

y + z > x -> TRUE

x + z > y -> TRUE

Using AND:

FALSE AND TRUE AND TRUE = FALSE

Using OR:

FALSE OR TRUE OR TRUE = TRUE

OR would incorrectly classify the sides
as a valid triangle.

A single failed inequality is enough
to invalidate the triangle.

## Important Concept 9: De Morgan's Laws

The original condition is:

A AND B AND C

Using De Morgan's laws:

NOT(A AND B AND C)
=
NOT A OR NOT B OR NOT C

Therefore, instead of checking whether
all triangle inequalities hold, we can
check whether any inequality fails.

```sql
case
    when x + y <= z
      or y + z <= x
      or x + z <= y
    then 'No'
    else 'Yes'
end
```

This formulation reverses the decision:

- If any inequality fails, return 'No'.
- Otherwise, return 'Yes'.

It is equivalent for the original non-NULL
primary-key columns.

For nullable production data, additional
NULL handling may be required.

## Important Concept 10: Comparison Operators

| Operator | Meaning |
|----------|---------|
| > | Greater than |
| >= | Greater than or equal to |
| < | Less than |
| <= | Less than or equal to |
| = | Equal to |
| <> | Not equal to |
| != | Not equal to in MySQL |

The original problem requires strict
greater-than comparisons.

When translating mathematical or business
requirements into SQL, choosing the correct
comparison operator is essential.

## Important Concept 11: Operator Precedence

Consider:

```sql
x + y > z and y + z > x
```

The expressions are logically evaluated as:

```sql
(x + y > z) and (y + z > x)
```

Arithmetic addition has higher precedence
than comparison operators.

Comparison operators have higher precedence
than AND.

Therefore, the original query does not
require additional parentheses.

However, explicit parentheses can improve
readability in complicated expressions.

### AND vs OR Precedence

AND has higher precedence than OR in MySQL.

For example:

```sql
A or B and C
```

is interpreted as:

```sql
A or (B and C)
```

Use explicit parentheses whenever combining
multiple logical operators could create ambiguity.

Operator precedence determines how an expression
is interpreted. It does not necessarily determine
the physical order of every calculation.

## Important Concept 12: CASE WHEN vs WHERE

Both CASE and WHERE can evaluate conditions,
but they serve different purposes.

### WHERE

```sql
select x, y, z
from Triangle
where x + y > z
and y + z > x
and x + z > y;
```

This returns only valid triangles.

Invalid records are removed.

### CASE WHEN

```sql
select x, y, z,
       case
           when x + y > z
            and y + z > x
            and x + z > y
           then 'Yes'
           else 'No'
       end as triangle
from Triangle;
```

This returns every original record
with its classification.

### Comparison

| Feature | WHERE | CASE WHEN in SELECT |
|---------|-------|---------------------|
| Filters records | Yes | No |
| Creates calculated labels | No | Yes |
| Preserves invalid records | No | Yes |
| Can change output row count | Yes | No |
| Appropriate for this problem | No | Yes |

The original requirement is classification,
not filtering.

## Important Concept 13: GREATEST() and LEAST()

GREATEST() returns the greatest value among
the supplied expressions.

```sql
select greatest(3, 4, 5);
-- Output: 5
```

LEAST() returns the smallest value.

```sql
select least(3, 4, 5);
-- Output: 3
```

### GREATEST() vs MAX()

GREATEST() compares multiple expressions
within a row.

MAX() aggregates values across multiple rows
or within a window.

Example:

| x | y | z |
|---|---|---|
| 3 | 4 | 5 |
| 8 | 2 | 1 |

```sql
select greatest(x, y, z)
from Triangle;
```

Result:

| greatest(x,y,z) |
|-----------------|
| 5               |
| 8               |

However:

```sql
select max(x)
from Triangle;
```

returns one aggregate value:

8

The original problem requires row-level
comparisons, not table-level aggregation.

## Important Concept 14: NULL and Three-Valued Logic

SQL supports three logical states:

- TRUE
- FALSE
- UNKNOWN

A comparison involving NULL generally
evaluates to UNKNOWN.

For example:

```sql
select null > 5;
-- Output: NULL
```

Some important logical combinations are:

| Expression | Result |
|------------|--------|
| TRUE AND UNKNOWN | UNKNOWN |
| FALSE AND UNKNOWN | FALSE |
| TRUE OR UNKNOWN | TRUE |
| FALSE OR UNKNOWN | UNKNOWN |
| NOT UNKNOWN | UNKNOWN |

CASE WHEN selects a branch only when its
condition evaluates to TRUE.

A FALSE or UNKNOWN condition does not
activate the THEN branch.

Consider a hypothetical nullable record:

x = NULL, y = 4, z = 5

The combined triangle condition is UNKNOWN.

The original CASE expression returns 'No'.

However, the original Triangle table has
a composite primary key containing all three
columns.

Consequently, NULL side lengths are prohibited
by the original schema.

### Production Extension

If missing measurements must be distinguished
from invalid measurements:

```sql
case
    when x is null
      or y is null
      or z is null
    then 'Unknown'

    when x + y > z
     and y + z > x
     and x + z > y
    then 'Yes'

    else 'No'
end
```

This is a hypothetical extension.

The original problem only requests
'Yes' and 'No'.

## Important Concept 15: Composite Primary Key

The Triangle table has:

```sql
primary key (x, y, z)
```

The complete ordered triple must be unique.

For example:

(3, 4, 5)

cannot appear twice.

However, the following records are distinct:

(3, 4, 5)

(5, 4, 3)

Even though these triples describe triangles
with the same side lengths, their ordered
database values differ.

The composite primary key does not enforce
uniqueness under permutations of the sides.

The original query correctly evaluates
and preserves both records.

## Important Concept 16: Triangle Inequality vs Pythagorean Theorem

The triangle inequality theorem determines
whether three lengths can form any valid triangle.

The Pythagorean theorem characterizes
right-angled triangles.

For sorted valid sides a <= b <= c:

a² + b² = c²

indicates a right triangle.

However, many valid triangles do not
satisfy this equation.

For example:

Sides 5, 5, 5 form an equilateral triangle.

But:

25 + 25 != 25

Therefore, the Pythagorean theorem cannot
replace the triangle inequality theorem
in the original problem.

## Alternative Approach 1: IF()

```sql
select x, y, z,
       if(
           x + y > z
           and y + z > x
           and x + z > y,
           'Yes',
           'No'
       ) as triangle
from Triangle;
```

This is a concise MySQL-specific version
of the original solution.

It evaluates the same three inequalities.

## Alternative Approach 2: GREATEST()

```sql
select x, y, z,
       case
           when x + y + z >
                2 * greatest(x, y, z)
           then 'Yes'
           else 'No'
       end as triangle
from Triangle;
```

This solution checks whether the sum
of the two smaller sides exceeds
the largest side.

### Dry Run

For sides 3, 4, 5:

Total Sum = 12

Largest Side = 5

12 > 2 * 5

12 > 10

Result = Yes

For sides 2, 3, 5:

Total Sum = 10

Largest Side = 5

10 > 2 * 5

10 > 10 is FALSE.

Result = No

## Alternative Approach 3: Check Invalid Conditions

```sql
select x, y, z,
       case
           when x + y <= z
             or y + z <= x
             or x + z <= y
           then 'No'
           else 'Yes'
       end as triangle
from Triangle;
```

Instead of checking all valid conditions,
this solution checks whether any condition fails.

This is equivalent under the original
non-NULL schema.

## Alternative Approach 4: LEAST()

```sql
select x, y, z,
       case
           when least(
               x + y - z,
               y + z - x,
               x + z - y
           ) > 0
           then 'Yes'
           else 'No'
       end as triangle
from Triangle;
```

Every triangle inequality can be rearranged.

x + y > z becomes:

x + y - z > 0

All three differences must be positive.

If their minimum is positive, every
inequality must be satisfied.

## Alternative Approach 5: Absolute Difference

```sql
select x, y, z,
       case
           when z > abs(x - y)
            and z < x + y
           then 'Yes'
           else 'No'
       end as triangle
from Triangle;
```

The triangle inequalities can also be
expressed as:

|x - y| < z < x + y

### Mathematical Derivation

From:

x + z > y

we obtain:

z > y - x

From:

y + z > x

we obtain:

z > x - y

Combining both conditions gives:

z > |x - y|

The third condition remains:

z < x + y

Therefore, the two comparisons are
equivalent to the original three conditions.

Do not write the chained mathematical
comparison directly as SQL:

```sql
abs(x - y) < z < x + y
```

SQL does not interpret this as the
intended mathematical interval test.

Use two comparisons connected with AND.

## Alternative Approach 6: Common Table Expression

```sql
with triangle_validation as (
    select x, y, z,
           (
               x + y > z
               and y + z > x
               and x + z > y
           ) as is_valid
    from Triangle
)
select x, y, z,
       case
           when is_valid = 1 then 'Yes'
           else 'No'
       end as triangle
from triangle_validation;
```

The CTE separates mathematical validation
from textual classification.

This may be useful when the validation
result is reused in additional calculations.

However, the original problem does not
require a separate query level.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| CASE WHEN + AND | Original clear solution |
| IF() | Concise MySQL syntax |
| GREATEST() | Checks largest side directly |
| Invalid conditions + OR | Demonstrates De Morgan's laws |
| LEAST() | Minimum inequality margin |
| ABS() | Expresses valid side-length interval |
| CTE | Separates validation and classification |

The original CASE WHEN approach is preferable
for clarity and SQL portability.

The GREATEST() formulation is an interesting
mathematical alternative, but fewer explicit
comparisons do not guarantee faster execution.

## Common Incorrect Approaches

### 1. Using OR Instead of AND

```sql
case
    when x + y > z
      or y + z > x
      or x + z > y
    then 'Yes'
    else 'No'
end
```

This accepts records even when one or more
required inequalities fail.

### 2. Using >= Instead of >

```sql
case
    when x + y >= z
     and y + z >= x
     and x + z >= y
    then 'Yes'
    else 'No'
end
```

This incorrectly accepts degenerate triangles,
such as sides 2, 3 and 5.

### 3. Checking Only x + y > z

```sql
case
    when x + y > z then 'Yes'
    else 'No'
end
```

This is insufficient because z is not
guaranteed to be the largest side.

For example:

x = 10, y = 2, z = 3

10 + 2 > 3 is TRUE.

However:

2 + 3 > 10 is FALSE.

The correct answer is 'No'.

### 4. Filtering Using WHERE

```sql
select x, y, z
from Triangle
where x + y > z
and y + z > x
and x + z > y;
```

This removes invalid triangles.

The problem requires both valid and invalid
records with their classifications.

### 5. Using the Pythagorean Theorem

```sql
case
    when x*x + y*y = z*z then 'Yes'
    else 'No'
end
```

This only checks a particular right-triangle
relationship.

It rejects valid non-right triangles.

It also assumes z is the hypotenuse.

### 6. Omitting ELSE

```sql
case
    when x + y > z
     and y + z > x
     and x + z > y
    then 'Yes'
end
```

Invalid triangles would receive NULL
instead of 'No'.

### 7. Using DISTINCT Unnecessarily

```sql
select distinct x, y, z
from Triangle;
```

This does not perform triangle validation.

The composite primary key already
guarantees unique ordered triples.

### 8. Assuming All Sides Must Be Different

```sql
x <> y and y <> z and x <> z
```

This incorrectly rejects equilateral and
isosceles triangles.

Equal side lengths are allowed.

### 9. Checking Positive Lengths Alone

```sql
x > 0 and y > 0 and z > 0
```

Positive side lengths are necessary but
not sufficient.

For example, sides 1, 2 and 8 are positive
but cannot form a triangle.

### 10. Using an Aggregate Function

```sql
select max(x), max(y), max(z)
from Triangle;
```

This aggregates different records.

The resulting values may not even belong
to the same original row.

Triangle validity must be evaluated
independently for every record.

## Logical Query Execution Order

The original query is relatively simple.

1. FROM:
   Access the Triangle table.

2. SELECT expression evaluation:
   Retrieve x, y and z.

3. Arithmetic evaluation:
   Calculate the sums of side pairs.

4. Comparison evaluation:
   Evaluate the three inequalities.

5. Logical evaluation:
   Combine the conditions using AND.

6. CASE evaluation:
   Return 'Yes' or 'No'.

7. Alias assignment:
   Name the calculated expression triangle.

These are conceptual evaluation steps.

The actual physical execution strategy
is determined by the database engine.

## Mathematical Proof of Correctness

Consider an arbitrary record containing
side lengths x, y and z.

Define the conditions:

A: x + y > z

B: y + z > x

C: x + z > y

According to the triangle inequality theorem,
the three lengths form a valid non-degenerate
triangle if and only if:

A AND B AND C is TRUE.

### Case 1: The Sides Form a Valid Triangle

All three triangle inequalities hold.

Therefore, the combined AND condition
evaluates to TRUE.

The CASE expression returns 'Yes'.

### Case 2: The Sides Do Not Form a Valid Triangle

At least one triangle inequality fails.

Therefore, the combined AND condition
evaluates to FALSE.

The CASE expression returns 'No'.

Since the query evaluates every original
record independently without filtering,
grouping or deduplication, every record
receives exactly one correct classification.

Hence, the original query is correct.

## Complexity Analysis

Let N represent the number of records
in the Triangle table.

For every record, the query performs:

- Three arithmetic additions.
- Three comparisons.
- A fixed number of logical operations.
- One conditional classification.

The amount of computation per row
is constant.

### Time Complexity

O(N)

Every input record must be processed
because every record must appear
in the output.

### Auxiliary Space Complexity

O(1)

Under a streaming row-by-row execution,
the classification requires only
constant additional working space.

### Output Space Complexity

O(N)

The final result contains N records.

These estimates describe the logical
algorithm and exclude database-specific
execution buffers.

Unlike grouped aggregation or window functions,
the original query does not require
sorting, grouping or intermediate partitions.

## Performance Considerations

### 1. Full Result Processing

The problem requires every input record.

An index cannot generally eliminate
the need to process all N records.

### 2. Existing Composite Primary Key

The existing primary key is:

```sql
primary key (x, y, z)
```

It ensures uniqueness of ordered triples.

Additional indexes are unnecessary
for the original solution.

### 3. Avoid Unnecessary Operations

There is no need for:

- GROUP BY.
- DISTINCT.
- JOIN.
- ORDER BY.
- Window functions.
- Recursive CTEs.

These operations would introduce unnecessary
logical complexity.

### 4. Arithmetic Overflow

The original columns have type INT.

MySQL generally uses BIGINT precision
for addition and multiplication involving
integer operands, so adding ordinary INT
side lengths is not expected to overflow
that wider intermediate range.

However, a production schema using very
large BIGINT values could encounter overflow.

A defensive implementation could cast
operands to an appropriate DECIMAL type
before arithmetic.

### 5. Generated Columns

If a production system frequently needs
triangle classifications, it could maintain
a generated column.

```sql
alter table Triangle
add column is_valid tinyint
generated always as (
    x + y > z
    and y + z > x
    and x + z > y
) stored;
```

This stores a numerical validity indicator.

An index on is_valid may help queries
that retrieve only valid or invalid rows,
depending on selectivity and workload.

It would not eliminate the need to return
every row in the original problem.

### 6. Inspect the Execution Plan

```sql
explain
select x, y, z,
       case
           when x + y > z
            and y + z > x
            and x + z > y
           then 'Yes'
           else 'No'
       end as triangle
from Triangle;
```

EXPLAIN can help inspect the selected
table-access strategy.

No schema modifications are required
for the LeetCode submission.

## Edge Cases

| Sides | Expected Result | Reason |
|-------|-----------------|--------|
| 3, 4, 5 | Yes | All inequalities hold |
| 1, 1, 1 | Yes | Equilateral triangle |
| 5, 5, 8 | Yes | Isosceles triangle |
| 7, 8, 9 | Yes | Scalene triangle |
| 2, 3, 5 | No | Degenerate triangle |
| 1, 2, 8 | No | Largest side is too long |
| 10, 2, 3 | No | Largest side is x |
| 2, 10, 3 | No | Largest side is y |
| 0, 4, 4 | No | Zero-length side |
| 0, 0, 0 | No | All lengths are zero |
| -1, 4, 4 | No | Negative length |
| 5, 4, 3 | Yes | Side ordering is irrelevant |
| 100000, 100000, 100000 | Yes | Large valid lengths |
| Empty table | Empty result | No records to classify |

Zero and negative lengths are useful
defensive test cases.

NULL lengths are prohibited by the
original composite primary key.

## Connection With DSA and Competitive Programming

The same mathematical validation can be
implemented directly in C++.

### Approach 1: Check All Three Inequalities

```cpp
#include <bits/stdc++.h>
using namespace std;

bool isTriangle(int x, int y, int z) {

    return 1LL * x + y > z
        && 1LL * y + z > x
        && 1LL * x + z > y;
}
```

Using 1LL promotes the arithmetic
to long long and prevents overflow
when adding ordinary int values.

Time Complexity: O(1)

Space Complexity: O(1)

### Approach 2: Check the Largest Side

```cpp
bool isTriangle(int x, int y, int z) {

    long long largest = max({x, y, z});

    long long total = 1LL * x + y + z;

    return total > 2LL * largest;
}
```

This uses the same mathematical simplification
as the SQL GREATEST() approach.

Time Complexity: O(1)

Space Complexity: O(1)

### SQL vs C++ Mapping

| SQL | C++ |
|-----|-----|
| AND | && |
| OR | logical OR operator |
| NOT | ! |
| CASE WHEN | if-else or ternary operator |
| IF() | Ternary operator |
| GREATEST() | max() |
| LEAST() | min() |
| ABS() | abs() |
| Row-level evaluation | Iteration over input records |

The underlying algorithm is identical.

SQL evaluates a mathematical condition
over every table record, while C++
can evaluate it over individual values
or an array of triples.

## Advanced DSA Extension: Valid Triangle Number

A related competitive programming problem
is LeetCode 611 - Valid Triangle Number.

In that problem, we are given an array
and must count how many index triplets
can form valid triangles.

Unlike the current SQL problem, the
triplets are not provided in advance.

A brute-force solution checks every
possible combination of three indices.

Time Complexity: O(N^3)

An optimized solution sorts the array
and uses two pointers.

```cpp
#include <bits/stdc++.h>
using namespace std;

long long triangleNumber(vector<int>& nums) {

    sort(nums.begin(), nums.end());

    long long count = 0;
    int n = static_cast<int>(nums.size());

    for (int k = n - 1; k >= 2; k--) {

        int left = 0;
        int right = k - 1;

        while (left < right) {

            if (1LL * nums[left] + nums[right]
                > nums[k]) {

                count += right - left;
                right--;

            } else {

                left++;
            }
        }
    }

    return count;
}
```

### Intuition

After sorting:

nums[left] <= nums[right] <= nums[k]

Only the following condition needs to hold:

nums[left] + nums[right] > nums[k]

If this condition holds, every element
between left and right - 1 can also form
a valid triangle with nums[right] and nums[k].

Therefore, we count right - left valid
combinations together.

### Complexity

Time Complexity: O(N^2)

Additional Working Space: O(1), excluding
the implementation's sorting stack.

The current SQL problem requires only O(N)
processing because each triple is already
present as a separate record.

This extension demonstrates how a mathematical
observation from SQL can also optimize
a DSA algorithm.

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

Translating mathematical conditions into
SQL Boolean expressions and using CASE WHEN
for row-level classification.

### 2. What is the triangle inequality theorem?

The sum of any two side lengths must be
strictly greater than the remaining side.

### 3. Why are all three conditions necessary
in the original solution?

The side lengths are not guaranteed to
be sorted.

Any of the three sides could be the largest.

### 4. Can we check only one inequality?

Yes, if we first identify the largest side.

The sum of the other two sides must
exceed that largest side.

### 5. Why is AND used instead of OR?

All inequalities must hold simultaneously.

OR would accept records for which only
some inequalities hold.

### 6. Why use > instead of >=?

Equality permits degenerate triangles
with zero area.

The problem requires a valid,
non-degenerate triangle.

### 7. What does CASE WHEN do?

It evaluates conditions and returns
a corresponding result.

It can create calculated columns
without filtering original records.

### 8. Is CASE WHEN a statement or an expression?

In this SELECT query, CASE is an expression
that returns a value.

MySQL stored programs also support a separate
CASE statement for procedural control flow.

### 9. What is the difference between simple
CASE and searched CASE?

Simple CASE compares an expression
against specified values.

Searched CASE evaluates Boolean conditions.

The original query uses searched CASE.

### 10. What happens when ELSE is omitted?

If no WHEN condition is TRUE,
the CASE expression returns NULL.

### 11. Can IF() replace CASE WHEN?

Yes, in MySQL.

```sql
if(condition, 'Yes', 'No')
```

CASE is generally more portable across
different SQL implementations.

### 12. Why is WHERE inappropriate here?

WHERE removes records that do not
satisfy its condition.

The problem requires every record
with a Yes or No classification.

### 13. Is GROUP BY necessary?

No.

Every record can be processed independently.

### 14. Is ORDER BY necessary?

No.

The problem permits any result ordering.

### 15. What does GREATEST() do?

It returns the greatest value among
its supplied expressions.

### 16. What is the difference between
GREATEST() and MAX()?

GREATEST() compares multiple expressions
within a row.

MAX() is an aggregate that compares values
across records or a window.

### 17. What does LEAST() do?

It returns the smallest of its
supplied expressions.

### 18. What is De Morgan's law?

It transforms logical negation across
AND and OR expressions.

For example:

NOT(A AND B) = NOT A OR NOT B

It allows the triangle condition
to be expressed by checking failures.

### 19. What happens when one side is zero?

The strict triangle inequalities
cannot all be satisfied.

The result is 'No'.

### 20. Can negative side lengths qualify?

No.

If all three inequalities hold, each
side must be positive.

For example, adding:

x + y > z

and:

x + z > y

gives:

2x > 0

Therefore:

x > 0

The same reasoning applies to y and z.

### 21. Can equal sides form a valid triangle?

Yes.

Equilateral and isosceles triangles
contain equal side lengths.

### 22. Can we use the Pythagorean theorem
to determine whether any triangle is valid?

No.

It characterizes right triangles,
not all possible triangles.

### 23. What happens when a comparison
involves NULL?

It generally evaluates to UNKNOWN.

A CASE WHEN branch is selected only
if its condition is TRUE.

### 24. Can x, y or z contain NULL in
the original table?

No.

All three columns participate in
the composite primary key.

### 25. Does the composite primary key
prevent permutations of the same sides?

No.

(3, 4, 5) and (5, 4, 3) are different
ordered key combinations.

### 26. How would you return only valid triangles?

```sql
select x, y, z
from Triangle
where x + y > z
and y + z > x
and x + z > y;
```

The modified requirement is filtering,
so WHERE is appropriate.

### 27. How would you return only invalid triangles?

```sql
select x, y, z
from Triangle
where x + y <= z
or y + z <= x
or x + z <= y;
```

This checks whether any triangle
inequality fails.

### 28. How would you count valid and
invalid triangles together?

```sql
select
    count(
        case
            when x + y > z
             and y + z > x
             and x + z > y
            then 1
        end
    ) as valid_triangles,

    count(
        case
            when x + y <= z
              or y + z <= x
              or x + z <= y
            then 1
        end
    ) as invalid_triangles

from Triangle;
```

COUNT() ignores the implicit NULL values
produced by non-matching CASE expressions.

Both counts return zero on empty input.

### 29. How would you calculate the percentage
of valid triangles?

```sql
select round(
           avg(
               case
                   when x + y > z
                    and y + z > x
                    and x + z > y
                   then 100
                   else 0
               end
           ),
           2
       ) as valid_percentage
from Triangle;
```

Every valid record contributes 100.

Every invalid record contributes 0.

The average produces the valid percentage.

An empty input produces NULL.

### 30. How would you classify triangles
by their side lengths?

```sql
select x, y, z,
       case
           when x + y <= z
             or y + z <= x
             or x + z <= y
           then 'Invalid'

           when x = y and y = z
           then 'Equilateral'

           when x = y or y = z or x = z
           then 'Isosceles'

           else 'Scalene'
       end as triangle_type
from Triangle;
```

Validation must occur first.

The classification uses mutually exclusive
output categories, treating equilateral
triangles separately from isosceles triangles.

### 31. Why check equilateral before isosceles?

An equilateral triangle satisfies the condition
that at least two sides are equal.

If that isosceles condition is checked first,
equilateral triangles would be assigned
the earlier label.

CASE returns the result of the first
matching condition.

### 32. How would you identify right triangles?

First validate the triangle.

Then compare the square of its largest side
with the sum of the squares of the other sides.

The following example uses DECIMAL casts
to avoid integer multiplication overflow.

```sql
with sides as (
    select x, y, z,
           cast(x as decimal(20,0)) as a,
           cast(y as decimal(20,0)) as b,
           cast(z as decimal(20,0)) as c
    from Triangle
),
metrics as (
    select x, y, z,
           a*a + b*b + c*c as square_sum,
           greatest(a,b,c) * greatest(a,b,c)
               as largest_square
    from sides
)
select x, y, z,
       case
           when x + y > z
            and y + z > x
            and x + z > y
            and square_sum = 2 * largest_square
           then 'Yes'
           else 'No'
       end as right_triangle
from metrics;
```

The equality is equivalent to the
Pythagorean theorem.

### 33. How would you classify triangles
by their angles?

For a valid triangle with sorted sides:

a <= b <= c

The following relationships apply:

- a² + b² > c²: Acute triangle.
- a² + b² = c²: Right triangle.
- a² + b² < c²: Obtuse triangle.

A SQL CASE expression can classify
these three cases after validation.

### 34. How would you calculate a triangle's perimeter?

```sql
select x, y, z,
       x + y + z as perimeter
from Triangle
where x + y > z
and y + z > x
and x + z > y;
```

Only valid triangles are included
in this modified query.

### 35. How would you calculate a triangle's area
using its three side lengths?

Use Heron's formula.

Semiperimeter:

s = (x + y + z) / 2

Area:

sqrt(s * (s-x) * (s-y) * (s-z))

```sql
with valid_triangles as (
    select x, y, z,
           (x + y + z) / 2.0 as s
    from Triangle
    where x + y > z
    and y + z > x
    and x + z > y
)
select x, y, z,
       round(
           sqrt(
               s * (s-x) * (s-y) * (s-z)
           ),
           2
       ) as area
from valid_triangles;
```

Invalid triangles must be excluded before
calculating their geometric area.

### 36. How would you prevent invalid triangles
from being inserted into a production database?

Use a CHECK constraint.

```sql
alter table Triangle
add constraint chk_valid_triangle
check (
    x > 0
    and y > 0
    and z > 0
    and x + y > z
    and y + z > x
    and x + z > y
);
```

This requires a MySQL version that enforces
CHECK constraints.

It would change the original problem's
data model, so it should not be added
to the LeetCode solution.

### 37. Can a primary key enforce triangle validity?

No.

A primary key enforces uniqueness
and non-NULL key values.

It does not enforce arbitrary mathematical
relationships between column values.

CHECK constraints or application-level
validation are needed.

### 38. What is the time complexity?

O(N), where N is the number of records.

Every record requires constant
mathematical and logical work.

### 39. Can indexing reduce the query to O(1)?

No.

The problem requires returning
every input record.

The output alone contains N records.

### 40. How is this problem related to
conditional aggregation?

The original CASE expression performs
row-level classification.

If the CASE expression is placed inside
SUM(), AVG() or COUNT(), it can be used
to calculate category-level statistics.

This is the basis of conditional aggregation.

## Real-World Applications of CASE WHEN

### 1. Expense Classification

A hypothetical expense-sharing application
could classify expenses according to amount.

```sql
select expense_id,
       amount,
       case
           when amount >= 10000 then 'High'
           when amount >= 1000 then 'Medium'
           else 'Low'
       end as expense_category
from Expenses;
```

### 2. E-Commerce Inventory Status

```sql
select product_id,
       stock,
       case
           when stock = 0 then 'Out of Stock'
           when stock <= 5 then 'Low Stock'
           else 'Available'
       end as inventory_status
from Products;
```

### 3. Transaction Validation

```sql
select transaction_id,
       amount,
       case
           when amount > 0 then 'Valid'
           else 'Invalid'
       end as validation_status
from Transactions;
```

### 4. Product Quality Classification

```sql
select product_id,
       quality_score,
       case
           when quality_score >= 90 then 'Excellent'
           when quality_score >= 70 then 'Good'
           when quality_score >= 50 then 'Fair'
           else 'Poor'
       end as quality_category
from Products;
```

These examples are hypothetical extensions.

They demonstrate how SQL can translate
business rules into calculated labels.

## Relationship With Previous Problems

### 1789. Primary Department for Each Employee

Used conditional logic to select
the effective primary department.

One alternative combined:

CASE WHEN, MAX() and COALESCE().

The current problem uses CASE WHEN
without aggregation.

This demonstrates the difference between
row-level conditional selection and
conditional aggregation.

### 1193. Monthly Transactions I

Used conditional aggregation to calculate
approved transaction statistics.

The current problem introduces a simpler
row-level conditional classification.

### 1174. Immediate Food Delivery II

Used IF() to convert immediate-order
conditions into binary indicators.

The current problem converts Boolean
conditions into textual labels.

### 550. Game Play Analysis IV

Used a Boolean comparison to determine
whether a player logged in one day
after their first login.

Both problems demonstrate how SQL can
evaluate mathematical or logical conditions
within SELECT expressions.

### 596. Classes With at Least 5 Students

Used HAVING to filter aggregate groups.

The current problem uses CASE WHEN
to preserve all records while classifying them.

### 1729. Find Followers Count

Used a composite primary key to prevent
duplicate follower relationships.

The current problem uses a three-column
composite primary key.

Both illustrate how uniqueness applies
to the complete key combination.

### 619. Biggest Single Number

Demonstrated the importance of returning
NULL according to the problem requirement.

The current problem explicitly requires
'Yes' or 'No'.

Omitting ELSE would incorrectly return NULL
for invalid triangles.

## Key Takeaways

- Triangle validity requires strict triangle inequalities.
- The sum of any two sides must exceed the third.
- Equality creates a degenerate triangle.
- AND requires every condition to be satisfied.
- OR requires at least one condition to be satisfied.
- De Morgan's laws transform equivalent logical conditions.
- CASE WHEN converts conditions into calculated results.
- Searched CASE evaluates Boolean expressions.
- Simple CASE compares an expression against values.
- CASE returns the first matching result.
- CASE without a matching branch or ELSE returns NULL.
- IF() provides concise MySQL conditional evaluation.
- CASE WHEN is generally more portable than IF().
- WHERE filters records.
- CASE WHEN in SELECT classifies records.
- GREATEST() compares multiple expressions within a row.
- LEAST() retrieves the smallest supplied expression.
- MAX() aggregates values across records or windows.
- The largest-side inequality is sufficient for validation.
- Mathematical chained inequalities must be expressed
  using separate SQL comparisons.
- SQL uses three-valued logic when NULL is involved.
- Composite primary keys prohibit NULL key values.
- Primary keys enforce uniqueness, not arbitrary
  mathematical business rules.
- CHECK constraints can enforce row-level validation.
- The Pythagorean theorem is not a general triangle
  validity condition.
- Operator precedence matters in logical expressions.
- Row-level processing does not require GROUP BY.
- The original solution processes N records in O(N) time.
- Auxiliary working space can be O(1).
- Mathematical observations can optimize both SQL
  queries and competitive programming algorithms.
