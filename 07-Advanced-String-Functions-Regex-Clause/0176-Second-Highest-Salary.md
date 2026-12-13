# 176. Second Highest Salary

## Problem Link

[LeetCode - Second Highest Salary](https://leetcode.com/problems/second-highest-salary/)

**Difficulty:** Medium

**SQL Concepts:** MAX(), MIN(), NOT IN, Scalar Subqueries, Non-Correlated Subqueries, DISTINCT, ORDER BY, LIMIT, OFFSET, NULL Handling, IFNULL(), COALESCE(), DENSE_RANK(), ROW_NUMBER(), Ranking, Three-Valued Logic, Aggregate Functions, Indexing, Nth Highest Salary, Query Optimization

## Problem Understanding

We are given the following table:

### Employee

| Column | Data Type |
|--------|-----------|
| id     | int       |
| salary | int       |

- id is the primary key.
- Each record represents an employee and their salary.
- Multiple employees may earn the same salary.

We need to find the second-highest distinct salary.

If there is no second-highest distinct salary, return NULL.

The required output column is:

SecondHighestSalary

The output must contain one row, even when a second-highest salary does not exist.

## Intuition

Consider the following salaries:

50000, 80000, 100000, 100000, 80000

After removing duplicate salary values:

50000, 80000, 100000

The highest salary is:

100000

The second-highest salary is:

80000

Instead of sorting all distinct salary values, we can solve the problem using two MAX() operations.

### Step 1: Find the Highest Salary

```sql
select max(salary)
from Employee;
```

Result:

100000

### Step 2: Exclude the Highest Salary

```sql
where salary not in (
    select max(salary)
    from Employee
)
```

This removes every employee earning the maximum salary.

The remaining salaries are:

50000, 80000, 80000

### Step 3: Find the Maximum Remaining Salary

```sql
select max(salary)
```

Result:

80000

The maximum value after excluding the original maximum is necessarily the second-highest distinct salary.

### What Happens When No Second-Highest Salary Exists?

Suppose every employee earns 100000.

After excluding the maximum, no records remain.

MAX() over an empty input returns NULL.

Therefore, the original query automatically satisfies the missing-salary requirement without using IFNULL() or COALESCE().

## Observations

- The problem requires the second-highest distinct salary.
- The second employee in descending salary order does not necessarily earn the second-highest distinct salary.
- Multiple employees may earn the highest salary.
- Every occurrence of the highest salary must be excluded.
- MAX() identifies the largest non-NULL value.
- The inner MAX() returns one scalar value.
- The outer MAX() calculates the largest remaining value.
- DISTINCT is unnecessary in the original approach.
- MAX() is unaffected by repeated equal values.
- NOT IN can exclude the highest salary.
- A strict less-than comparison expresses the same requirement more directly.
- An ungrouped MAX() returns one row even when its input is empty.
- NULL must be returned instead of an empty result.
- Zero is not a valid replacement for a missing second-highest salary.
- No JOIN is required.
- No GROUP BY is required.
- No ORDER BY is required in the original solution.
- DENSE_RANK() provides a generalized ranking alternative.
- DISTINCT combined with LIMIT and OFFSET is another valid approach.
- The inner subquery is non-correlated.
- An index on salary may improve maximum-value retrieval.

## Approach

1. Access the Employee table.
2. Calculate the maximum salary using a scalar subquery.
3. Exclude employees earning that maximum salary.
4. Calculate MAX(salary) over the remaining employees.
5. Return the result using the alias SecondHighestSalary.
6. If no qualifying salary exists, MAX() automatically returns NULL.

## Dry Run

### Custom Example: Employee

| id | salary |
|----|--------|
| 1  | 50000  |
| 2  | 100000 |
| 3  | 80000  |
| 4  | 100000 |
| 5  | 80000  |
| 6  | 60000  |

### Step 1: Execute the Inner Subquery

```sql
select max(salary)
from Employee;
```

Result:

| MAX(salary) |
|-------------|
| 100000      |

The highest salary is earned by employees 2 and 4.

### Step 2: Apply NOT IN

```sql
where salary not in (100000)
```

| id | salary | Retain? |
|----|--------|---------|
| 1  | 50000  | Yes     |
| 2  | 100000 | No      |
| 3  | 80000  | Yes     |
| 4  | 100000 | No      |
| 5  | 80000  | Yes     |
| 6  | 60000  | Yes     |

Both employees earning the highest salary are excluded.

### Step 3: Remaining Records

| id | salary |
|----|--------|
| 1  | 50000  |
| 3  | 80000  |
| 5  | 80000  |
| 6  | 60000  |

### Step 4: Calculate the Outer MAX()

```sql
select max(salary)
```

MAX(50000, 80000, 80000, 60000)

= 80000

The repeated salary of 80000 does not affect MAX().

### Final Output

| SecondHighestSalary |
|---------------------|
| 80000               |

## Dry Run 2: All Salaries Are Identical

### Employee

| id | salary |
|----|--------|
| 1  | 50000  |
| 2  | 50000  |
| 3  | 50000  |

Inner MAX():

50000

Apply the condition:

```sql
where salary not in (50000)
```

No records remain.

The outer MAX() returns NULL.

### Final Output

| SecondHighestSalary |
|---------------------|
| NULL                |

Notice that the result contains one row.

It is not an empty result set.

## Original SQL Solution

```sql
# Write your MySQL query statement below

-- Find the largest salary remaining after excluding the maximum
select max(salary) as SecondHighestSalary
from Employee

-- Exclude every occurrence of the highest salary
where salary not in (
    select max(salary)
    from Employee
)
```

The original SQL logic has been preserved.

No logical correction is required.

## Recommended SQL Solution

```sql
SELECT MAX(salary) AS SecondHighestSalary
FROM Employee
WHERE salary < (
    SELECT MAX(salary)
    FROM Employee
);
```

### Improvements

- Uses a direct scalar comparison.
- Expresses the second-highest salary requirement naturally.
- Automatically handles duplicate salaries.
- Automatically returns NULL when no second-highest salary exists.
- Avoids unnecessary membership syntax.

Both queries produce the same result because no non-NULL salary can be greater than the maximum salary.

Therefore, excluding the maximum is equivalent to retaining salaries strictly below it.

## Important Concept 1: MAX()

MAX() returns the largest non-NULL value in a collection.

```sql
select max(salary)
from Employee;
```

For the salaries:

100, 200, 300, 300

The result is:

300

Repeated maximum values do not affect the result.

### MAX() and NULL

For:

100, NULL, 200

MAX() returns 200.

For an empty input or an input containing only NULL values:

MAX() returns NULL.

This property is central to the original solution.

## Important Concept 2: Scalar Subqueries

A scalar subquery returns at most one row containing one column.

Example:

```sql
select max(salary)
from Employee
```

Because MAX() is used without GROUP BY, the subquery always produces exactly one aggregate row.

Its value may be NULL.

The result can be used directly in a comparison:

```sql
where salary < (
    select max(salary)
    from Employee
)
```

If a subquery used as a scalar expression returns multiple rows, MySQL reports an error.

If a scalar subquery returns no rows, its scalar value is NULL.

## Important Concept 3: Correlated vs Non-Correlated Subqueries

The original inner query is:

```sql
select max(salary)
from Employee
```

It does not reference any column from the outer query.

Therefore, it is non-correlated.

Its result is independent of the employee currently being examined.

### Correlated Example

```sql
select e1.id,
       e1.salary
from Employee e1
where e1.salary > (
    select avg(e2.salary)
    from Employee e2
    where e2.id <> e1.id
);
```

The inner query references e1.id from the outer query.

Its result can depend on the current employee.

The original second-highest salary solution does not need this type of dependency.

## Important Concept 4: NOT IN

NOT IN checks whether a value is absent from a specified collection.

```sql
select 200 not in (100, 300);
-- 1

select 300 not in (100, 300);
-- 0
```

In the original solution, the collection contains one maximum salary.

```sql
salary not in (
    select max(salary)
    from Employee
)
```

When the maximum salary is 300, this is equivalent to:

```sql
salary <> 300
```

Because no salary can exceed the maximum, it is also equivalent to:

```sql
salary < 300
```

## Important Concept 5: NULL and NOT IN

NOT IN requires care when its right-hand side contains NULL.

For example:

```sql
select 200 not in (100, null);
```

Result:

NULL, representing UNKNOWN.

Conceptually:

200 <> 100 AND 200 <> NULL

TRUE AND UNKNOWN

= UNKNOWN

WHERE retains only rows whose predicates evaluate to TRUE.

### Why Is the Original Solution Still Correct?

MAX(salary) returns NULL only when no non-NULL salary exists.

In that situation, a second-highest salary cannot exist.

The WHERE predicate retains no rows, and the outer MAX() returns NULL.

Therefore, the original query handles this particular NULL scenario correctly.

However, NOT IN should not be assumed safe for arbitrary nullable subqueries.

## Important Concept 6: DISTINCT

DISTINCT removes repeated result values.

```sql
select distinct salary
from Employee;
```

For:

100, 200, 300, 300, 200

The distinct values are:

100, 200, 300

The original solution does not require DISTINCT because MAX() is unaffected by repeated equal values.

However, DISTINCT becomes important when solving the problem using row positions and LIMIT/OFFSET.

## Important Concept 7: LIMIT and OFFSET

LIMIT restricts the number of result rows.

OFFSET skips a specified number of rows.

```sql
select distinct salary
from Employee
order by salary desc
limit 1 offset 1;
```

Execution:

1. Remove duplicate salary values.
2. Order salaries from highest to lowest.
3. Skip the first salary.
4. Return the next salary.

For:

300, 200, 100

OFFSET 1 skips 300.

LIMIT 1 returns 200.

MySQL also supports:

```sql
limit 1, 1
```

The first argument is the offset.

The second argument is the maximum number of returned rows.

The explicit OFFSET syntax is often easier to read.

## Important Concept 8: Empty Result vs NULL Result

Consider a table containing only one salary.

```sql
select distinct salary
from Employee
order by salary desc
limit 1 offset 1;
```

This returns zero rows.

However, the required result is:

| SecondHighestSalary |
|---------------------|
| NULL                |

These outputs are not equivalent.

Wrapping the query inside a scalar SELECT solves the problem:

```sql
select (
    select distinct salary
    from Employee
    order by salary desc
    limit 1 offset 1
) as SecondHighestSalary;
```

The inner query returns no rows.

Its scalar value becomes NULL.

The outer SELECT still produces one row.

## Alternative Approach 1: DISTINCT + LIMIT + OFFSET

```sql
SELECT (
    SELECT DISTINCT salary
    FROM Employee
    WHERE salary IS NOT NULL
    ORDER BY salary DESC
    LIMIT 1 OFFSET 1
) AS SecondHighestSalary;
```

### Dry Run

Original salaries:

300, 300, 200, 200, 100

After DISTINCT:

300, 200, 100

After ORDER BY salary DESC:

300, 200, 100

After OFFSET 1:

200, 100

After LIMIT 1:

200

The outer scalar SELECT ensures one output row.

This is particularly useful for generalized Nth-highest salary questions.

## Alternative Approach 2: IFNULL()

```sql
SELECT IFNULL(
    (
        SELECT DISTINCT salary
        FROM Employee
        WHERE salary IS NOT NULL
        ORDER BY salary DESC
        LIMIT 1 OFFSET 1
    ),
    NULL
) AS SecondHighestSalary;
```

IFNULL(expression, fallback) returns the expression when it is non-NULL and the fallback otherwise.

In this particular solution, IFNULL(..., NULL) is redundant.

The scalar subquery already returns NULL when no matching row exists.

The function is included to demonstrate its syntax, not as a necessary optimization.

## Alternative Approach 3: DENSE_RANK()

```sql
WITH ranked_salaries AS (
    SELECT salary,
           DENSE_RANK() OVER (
               ORDER BY salary DESC
           ) AS salary_rank
    FROM Employee
    WHERE salary IS NOT NULL
)
SELECT MAX(salary) AS SecondHighestSalary
FROM ranked_salaries
WHERE salary_rank = 2;
```

### Intermediate Result

| salary | salary_rank |
|--------|-------------|
| 100000 | 1           |
| 100000 | 1           |
| 80000  | 2           |
| 80000  | 2           |
| 60000  | 3           |
| 50000  | 4           |

Filter salary_rank = 2:

80000, 80000

MAX(salary) returns one row containing 80000.

If rank 2 does not exist, MAX() returns NULL.

This approach requires MySQL 8.0 or later.

## Important Concept 9: Ranking Function Comparison

Consider these salaries:

100000, 100000, 80000, 80000, 60000

| Salary | ROW_NUMBER | RANK | DENSE_RANK |
|--------|------------|------|------------|
| 100000 | 1          | 1    | 1          |
| 100000 | 2          | 1    | 1          |
| 80000  | 3          | 3    | 2          |
| 80000  | 4          | 3    | 2          |
| 60000  | 5          | 5    | 3          |

ROW_NUMBER assignments among ties are illustrative.

### ROW_NUMBER() = 2

Returns an employee earning 100000.

Incorrect because 100000 is still the highest distinct salary.

### RANK() = 2

Returns no rows because the second rank is skipped.

Incorrect because a second-highest salary exists.

### DENSE_RANK() = 2

Returns employees earning 80000.

Correct because dense ranking assigns consecutive ranks to distinct salary levels.

This is the same principle used in Department Top Three Salaries.

## Alternative Approach 4: Correlated COUNT(DISTINCT)

```sql
SELECT MAX(e1.salary) AS SecondHighestSalary
FROM Employee e1
WHERE e1.salary IS NOT NULL
AND (
    SELECT COUNT(DISTINCT e2.salary)
    FROM Employee e2
    WHERE e2.salary > e1.salary
) = 1;
```

### Intuition

The second-highest distinct salary has exactly one distinct salary value greater than it.

For salaries:

100000, 100000, 80000, 80000, 60000

| Salary | Higher Distinct Salaries | Count |
|--------|--------------------------|-------|
| 100000 | None                     | 0     |
| 80000  | 100000                   | 1     |
| 60000  | 80000, 100000            | 2     |

Only 80000 has exactly one distinct higher salary.

The outer MAX() ensures the required single-row output.

This solution works without window functions but can be more expensive under a naive execution strategy.

## Alternative Approach 5: SELF JOIN

```sql
SELECT MAX(e1.salary) AS SecondHighestSalary
FROM Employee e1
JOIN Employee e2
    ON e1.salary < e2.salary;
```

### Intuition

An employee's salary participates in the join only if another employee earns more.

The maximum salary cannot appear on the e1 side of a matching pair.

Every non-NULL salary below the maximum can appear.

MAX(e1.salary) therefore returns the largest nonmaximum salary.

### Example

| e1.salary | e2.salary |
|-----------|-----------|
| 50000     | 80000     |
| 50000     | 100000    |
| 80000     | 100000    |

MAX(e1.salary) = 80000

This table illustrates distinct salary pairs; actual employee-level joins may contain repeated pairs.

The approach is logically correct but may generate a quadratic number of matching employee pairs.

## Alternative Approach 6: Rank Distinct Salaries First

```sql
WITH distinct_salaries AS (
    SELECT DISTINCT salary
    FROM Employee
    WHERE salary IS NOT NULL
),
ranked_salaries AS (
    SELECT salary,
           ROW_NUMBER() OVER (
               ORDER BY salary DESC
           ) AS rn
    FROM distinct_salaries
)
SELECT MAX(salary) AS SecondHighestSalary
FROM ranked_salaries
WHERE rn = 2;
```

ROW_NUMBER() is now correct because duplicate salary values were removed before ranking.

The ranking input contains one row per salary level.

This demonstrates that the correctness of a ranking function depends on the granularity of its input.

## Alternative Approach 7: MIN() of the Top Two Salaries

```sql
SELECT CASE
           WHEN COUNT(*) = 2 THEN MIN(salary)
           ELSE NULL
       END AS SecondHighestSalary
FROM (
    SELECT DISTINCT salary
    FROM Employee
    WHERE salary IS NOT NULL
    ORDER BY salary DESC
    LIMIT 2
) AS top_two;
```

### Intuition

Retrieve the two highest distinct salaries.

The smaller of those two is the second-highest salary.

However, we must verify that two distinct values actually exist.

If the table contains only one distinct salary, MIN() alone would incorrectly return that salary.

COUNT(*) = 2 prevents this error.

## Comparison of Approaches

| Approach | Main Advantage | Limitation |
|----------|----------------|------------|
| Original MAX + NOT IN | Correct and concise | Membership syntax unnecessary |
| MAX + scalar comparison | Direct expression of requirement | Specifically designed for second highest |
| DISTINCT + OFFSET | Easy to generalize to Nth highest | Must preserve one-row output |
| IFNULL() | Demonstrates NULL handling | Redundant with scalar subquery |
| DENSE_RANK() | Flexible ranking | Requires window functions |
| Correlated COUNT(DISTINCT) | Mathematical rank definition | Potentially repeated comparisons |
| SELF JOIN | Demonstrates relational comparison | Potentially quadratic matches |
| Rank distinct salaries | Correct use of ROW_NUMBER() | Additional query stages |
| MIN of top two | Alternative aggregate formulation | Requires explicit cardinality check |

The MAX() with a strict less-than comparison is the recommended approach for the specific second-highest salary requirement.

DENSE_RANK() and DISTINCT with OFFSET are valuable generalized interview patterns.

## Common Incorrect Approaches

### 1. Using LIMIT and OFFSET Without DISTINCT

```sql
select salary
from Employee
order by salary desc
limit 1 offset 1;
```

For salaries 300, 300, 200:

This returns 300 instead of 200.

### 2. Omitting the Scalar Wrapper

```sql
select distinct salary as SecondHighestSalary
from Employee
order by salary desc
limit 1 offset 1;
```

Returns an empty result when no second-highest salary exists.

The required result contains one NULL value.

### 3. Using ROW_NUMBER() on Raw Employee Records

Employees with equal salaries receive different positions.

The second position is not necessarily the second distinct salary.

### 4. Using RANK() = 2

RANK() can skip the second rank following a tie at rank one.

### 5. Using MIN(salary)

MIN() returns the lowest salary, not the second-highest salary.

It only happens to work when exactly two distinct non-NULL salaries exist.

### 6. Subtracting One From the Maximum

```sql
select max(salary) - 1
from Employee;
```

Salary values need not be consecutive.

For salaries 100, 200, 300, the answer is 200, not 299.

### 7. Using MAX(DISTINCT salary) Alone

DISTINCT does not change the maximum value.

This still returns the highest salary.

### 8. Using Less Than or Equal To

```sql
where salary <= (
    select max(salary)
    from Employee
)
```

The highest salary remains eligible.

The outer MAX() returns the original maximum.

### 9. Excluding Only One Highest-Paid Employee

If multiple employees earn the highest salary, deleting or filtering one of them is insufficient.

The highest salary value must be excluded entirely.

### 10. Returning Zero Instead of NULL

```sql
coalesce(max(salary), 0)
```

This changes the required missing-value behavior.

Zero and NULL represent different information.

### 11. Grouping by Salary in the Original Query

Adding GROUP BY salary changes the aggregate granularity and may return multiple rows.

The final result must contain one aggregate value.

### 12. Filtering NULL After Ranking

If NULL salaries are allowed, ranking them as a salary level can introduce incorrect rankings.

Exclude unknown salaries before computing ranks when the requirement concerns actual salary values.

## Logical Query Execution Order

### Inner Query

1. FROM: Access Employee.
2. Aggregate calculation: Calculate MAX(salary).
3. SELECT: Return one maximum salary value.

### Outer Query

1. FROM: Access Employee.
2. WHERE: Exclude the maximum salary value.
3. Aggregate calculation: Find MAX(salary) over the remaining rows.
4. SELECT: Return SecondHighestSalary.

The inner subquery is logically independent of the outer rows.

The optimizer may evaluate, cache or transform the scalar subquery according to the execution plan.

## Mathematical Proof of Correctness

Let S be the set of distinct non-NULL salaries.

Assume S contains at least two elements.

Arrange its values in descending order:

s1 > s2 > s3 > ... > sk

The inner MAX() returns s1.

The WHERE condition removes every occurrence of s1.

The remaining distinct salary set is:

S' = {s2, s3, ..., sk}

The largest element of S' is s2.

Therefore, the outer MAX() returns s2, which is the second-highest distinct salary.

### Case 1: Exactly One Distinct Salary

The inner MAX() returns the only available salary.

The WHERE condition removes every occurrence of that salary.

No qualifying rows remain.

The outer MAX() returns NULL.

### Case 2: No Non-NULL Salaries

The inner MAX() returns NULL.

No row satisfies the original NOT IN predicate.

The outer MAX() returns NULL.

### Conclusion

The query returns:

- The second-highest distinct salary when it exists.
- NULL otherwise.

Hence, the original solution is correct.

## Mathematical Relationship With Dense Ranking

For a non-NULL salary s:

DenseRank(s) = 1 + Number of distinct salaries greater than s

For the highest salary:

Number of higher distinct salaries = 0

Dense rank = 1

For the second-highest salary:

Number of higher distinct salaries = 1

Dense rank = 2

For the third-highest salary:

Number of higher distinct salaries = 2

Dense rank = 3

This relationship explains both the DENSE_RANK() solution and the correlated COUNT(DISTINCT) solution.

## Complexity Analysis

Let:

- N = Number of employees.
- U = Number of distinct non-NULL salaries.

### Original MAX() Approach

Under a straightforward scan-based execution strategy:

First scan:

Find the maximum salary.

Time: O(N)

Second scan:

Exclude the maximum and find the largest remaining salary.

Time: O(N)

Overall illustrative time complexity:

O(N)

Conceptual auxiliary space:

O(1)

Only maximum-value accumulators are required.

The database may use indexes or other execution strategies instead of two full scans.

### DISTINCT + OFFSET Approach

Deduplication may require expected O(N) work with hash-based processing.

Sorting U distinct values may require:

O(U log U)

Possible overall complexity:

O(N + U log U)

An ordered salary index may allow a more efficient execution strategy without sorting every distinct value.

### DENSE_RANK() Approach

If employee records require sorting:

O(N log N)

After sorting, assigning dense ranks requires O(N) processing.

Conceptual ranking state is constant, but sorting and intermediate storage may require O(N) additional memory.

### Correlated Subquery Approach

Under naive execution, every employee may be compared against all employees.

Possible worst-case comparison cost:

O(N²)

Distinct-value aggregation may introduce additional processing.

### SELF JOIN Approach

The logical number of matched employee pairs can be quadratic.

Worst-case matching cardinality:

O(N²)

Actual execution depends on optimizer transformations and access methods.

### Important Clarification

SQL complexity depends on:

- Available indexes.
- Optimizer decisions.
- Data distribution.
- Duplicate frequency.
- Sorting and aggregation algorithms.
- Intermediate materialization.
- Available memory.

The above estimates describe possible execution strategies rather than guaranteed MySQL plans.

## Performance Considerations

### 1. Index on Salary

```sql
CREATE INDEX idx_employee_salary
ON Employee(salary);
```

A suitable salary index may help:

- Retrieve the maximum salary.
- Locate salaries below the maximum.
- Retrieve salary values in descending order.
- Evaluate ordered distinct-salary queries.

MySQL can sometimes optimize MIN() and MAX() using index access.

The exact benefit depends on the query structure and execution plan.

### 2. Avoid Unnecessary DISTINCT

The original MAX() approach does not need to deduplicate salaries.

Repeated equal values cannot change the maximum.

### 3. Avoid Unnecessary Sorting

The original approach expresses the requirement using aggregate calculations.

It does not logically require ordering the entire employee collection.

### 4. Avoid Unnecessary SELF JOIN

A pairwise join is not necessary when the problem can be expressed using two simple maximum calculations.

### 5. Use EXPLAIN

```sql
EXPLAIN
SELECT MAX(salary) AS SecondHighestSalary
FROM Employee
WHERE salary < (
    SELECT MAX(salary)
    FROM Employee
);
```

EXPLAIN helps inspect:

- Table access methods.
- Selected indexes.
- Estimated rows examined.
- Subquery execution.
- Range access.
- Sorting and temporary processing.

EXPLAIN ANALYZE, where supported, provides actual execution statistics.

No schema changes are required for LeetCode.

## Edge Cases

| Input Salaries | Expected Output |
|----------------|-----------------|
| 100, 200, 300 | 200 |
| 300, 300, 200 | 200 |
| 300, 200, 200, 100 | 200 |
| 100 | NULL |
| 100, 100, 100 | NULL |
| Empty table | NULL |
| NULL, NULL | NULL |
| 100, NULL | NULL |
| 100, 50, NULL | 50 |
| 0, 100 | 0 |
| -10, -20, -30 | -20 |
| 1000000, 100 | 100 |
| Unordered salaries | Second-highest distinct value |

NULL and negative salaries are useful robustness examples if permitted by a modified schema.

The algorithm does not require consecutive or positive salary values.

## Generalization: Nth Highest Salary

The same concept appears in LeetCode 177, Nth Highest Salary.

### Approach 1: DENSE_RANK()

```sql
WITH ranked AS (
    SELECT salary,
           DENSE_RANK() OVER (
               ORDER BY salary DESC
           ) AS salary_rank
    FROM Employee
    WHERE salary IS NOT NULL
)
SELECT MAX(salary) AS NthHighestSalary
FROM ranked
WHERE salary_rank = 3;
```

This example returns the third-highest distinct salary.

Replace 3 with the desired positive rank.

### Approach 2: DISTINCT and OFFSET

```sql
SELECT (
    SELECT DISTINCT salary
    FROM Employee
    WHERE salary IS NOT NULL
    ORDER BY salary DESC
    LIMIT 1 OFFSET 2
) AS ThirdHighestSalary;
```

For the Nth-highest distinct salary:

OFFSET = N - 1

N must be a valid positive integer.

## Advanced Extension: MySQL Stored Function

The following demonstrates the related Nth Highest Salary problem.

```sql
CREATE FUNCTION getNthHighestSalary(N INT)
RETURNS INT
READS SQL DATA
BEGIN

    DECLARE salary_offset INT;

    IF N IS NULL OR N < 1 THEN
        RETURN NULL;
    END IF;

    SET salary_offset = N - 1;

    RETURN (
        SELECT DISTINCT salary
        FROM Employee
        WHERE salary IS NOT NULL
        ORDER BY salary DESC
        LIMIT 1 OFFSET salary_offset
    );

END
```

### Example

```sql
SELECT getNthHighestSalary(2);
```

Returns the second-highest distinct salary.

The scalar return expression evaluates to NULL if the requested rank does not exist.

This is an extension, not the required solution for LeetCode 176.

When creating this function in a MySQL command-line client, delimiter configuration may also be needed.

## Advanced Extension: Second-Highest Salary Per Department

Assume Employee also contains departmentId.

```sql
WITH ranked AS (
    SELECT departmentId,
           salary,
           DENSE_RANK() OVER (
               PARTITION BY departmentId
               ORDER BY salary DESC
           ) AS salary_rank
    FROM Employee
    WHERE salary IS NOT NULL
)
SELECT departmentId,
       MAX(
           CASE
               WHEN salary_rank = 2 THEN salary
           END
       ) AS SecondHighestSalary
FROM ranked
GROUP BY departmentId;
```

This returns one result for every department represented in ranked.

If a represented department has no second distinct salary, conditional MAX() returns NULL.

Departments with no non-NULL employee salaries are not represented in the CTE.

To include every department, start from a separate Department table and LEFT JOIN the calculated results.

This combines:

- DENSE_RANK().
- PARTITION BY.
- Conditional aggregation.
- NULL preservation.
- GROUP BY.

## Advanced Extension: Retrieve Employees Earning the Second-Highest Salary

The original problem requests only the salary value.

A modified problem may request employee details.

Assume Employee also contains name.

```sql
SELECT id,
       name,
       salary
FROM Employee
WHERE salary = (
    SELECT MAX(salary)
    FROM Employee
    WHERE salary < (
        SELECT MAX(salary)
        FROM Employee
    )
);
```

Every employee earning the second-highest distinct salary is returned.

Unlike the original problem, multiple output records may be appropriate.

## Connection With DSA and Competitive Programming

The problem is equivalent to finding the second-largest distinct element in an array.

Possible techniques include:

- Sorting.
- Ordered sets.
- Two-pass maximum calculation.
- Single-pass tracking.
- Min-heaps for generalized Top-K problems.

## C++ Approach 1: Two-Pass Maximum Calculation

```cpp
#include <bits/stdc++.h>
using namespace std;

optional<int> secondHighestSalary(
    const vector<int>& salaries
) {
    if (salaries.empty()) {
        return nullopt;
    }

    int highest = *max_element(
        salaries.begin(),
        salaries.end()
    );

    optional<int> secondHighest;

    // Find the largest value below the maximum
    for (int salary : salaries) {

        if (salary < highest) {

            if (!secondHighest.has_value() ||
                salary > secondHighest.value()) {

                secondHighest = salary;
            }
        }
    }

    return secondHighest;
}
```

This implementation reproduces the recommended SQL approach.

optional<int> represents the possibility that a second-highest salary does not exist.

C++17 or later is required.

### Complexity

Time Complexity: O(N)

Auxiliary Space Complexity: O(1)

## C++ Approach 2: Single-Pass Optimization

```cpp
#include <bits/stdc++.h>
using namespace std;

optional<int> secondHighestSalary(
    const vector<int>& salaries
) {
    optional<int> highest;
    optional<int> secondHighest;

    for (int salary : salaries) {

        // A new highest distinct salary is discovered
        if (!highest.has_value() ||
            salary > highest.value()) {

            secondHighest = highest;
            highest = salary;
        }

        // Update the second highest distinct salary
        else if (
            salary < highest.value() &&
            (
                !secondHighest.has_value() ||
                salary > secondHighest.value()
            )
        ) {
            secondHighest = salary;
        }
    }

    return secondHighest;
}
```

### Dry Run

Input:

50000, 100000, 80000, 100000, 80000, 60000

| Salary | Highest | Second Highest |
|--------|---------|----------------|
| 50000  | 50000   | None           |
| 100000 | 100000  | 50000          |
| 80000  | 100000  | 80000          |
| 100000 | 100000  | 80000          |
| 80000  | 100000  | 80000          |
| 60000  | 100000  | 80000          |

Final answer:

80000

### Why Use optional<int>?

Using -1 as a sentinel is unsafe if -1 is a valid input value.

Using INT_MIN as a sentinel can also be ambiguous if that value is permitted.

optional<int> explicitly distinguishes an existing integer value from an absent result.

This resembles SQL's distinction between a salary value and NULL.

### Complexity

Time Complexity: O(N)

Auxiliary Space Complexity: O(1)

Only one pass through the input is required.

## C++ Approach 3: Sorting

```cpp
optional<int> secondHighestBySorting(
    vector<int> salaries
) {
    sort(
        salaries.begin(),
        salaries.end(),
        greater<int>()
    );

    for (size_t i = 1; i < salaries.size(); i++) {

        if (salaries[i] < salaries[0]) {
            return salaries[i];
        }
    }

    return nullopt;
}
```

Sorting places the highest salaries first.

The first value strictly below the maximum is the second-highest distinct salary.

Time Complexity: O(N log N)

The input is passed by value, so copying the vector requires O(N) additional storage.

## C++ Approach 4: Ordered Set

```cpp
optional<int> secondHighestUsingSet(
    const vector<int>& salaries
) {
    set<int, greater<int>> distinctSalaries(
        salaries.begin(),
        salaries.end()
    );

    if (distinctSalaries.size() < 2) {
        return nullopt;
    }

    auto it = distinctSalaries.begin();

    ++it;

    return *it;
}
```

The ordered set removes duplicates and maintains descending ordering.

The second element is the second-highest distinct salary.

Time Complexity: O(N log(U + 1))

Auxiliary Space Complexity: O(U)

## SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| MAX(salary) | max_element() |
| salary < maximum | Conditional comparison |
| NOT IN | Membership exclusion |
| DISTINCT | set or unordered_set |
| ORDER BY salary DESC | Descending comparator |
| LIMIT 1 | Retrieve one element |
| OFFSET 1 | Skip first element |
| DENSE_RANK() | Consecutive distinct-value ranking |
| NULL | nullopt with optional<int> |
| Scalar subquery | Intermediate calculated value |
| MAX over filtered rows | Running maximum accumulator |

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

Finding the maximum value after excluding the original maximum.

### 2. Why does your query use two MAX() operations?

The inner MAX() identifies the highest salary.

The outer MAX() identifies the highest remaining salary.

### 3. Why is DISTINCT unnecessary in the original solution?

MAX() is unaffected by duplicate equal values.

### 4. What happens when multiple employees earn the highest salary?

Every occurrence of the highest salary is excluded.

### 5. What happens when only one distinct salary exists?

No rows remain after filtering, so MAX() returns NULL.

### 6. What happens when Employee is empty?

Both maximum calculations return NULL.

The final result still contains one row.

### 7. Why is salary < MAX preferable to NOT IN here?

The subquery returns one maximum value.

A strict less-than comparison directly expresses the required salary range.

### 8. Is the original subquery correlated?

No.

It does not reference any outer query column.

### 9. What is a scalar subquery?

A subquery producing at most one row and one column, usable as a single value.

### 10. What happens if a scalar subquery returns multiple rows?

MySQL reports an error because multiple values cannot be used as one scalar value.

### 11. What happens if a scalar subquery returns no rows?

Its scalar value becomes NULL.

### 12. What is the difference between an empty result and a NULL result?

An empty result contains zero records.

A one-row NULL result contains one record whose value is missing.

The problem requires the latter.

### 13. What is SQL three-valued logic?

Predicates can evaluate to TRUE, FALSE or UNKNOWN.

NULL comparisons commonly produce UNKNOWN.

### 14. Why can NOT IN be dangerous when NULL exists?

A NULL in the comparison collection can cause otherwise nonmatching values to evaluate to UNKNOWN rather than TRUE.

### 15. Why is NOT IN safe in your particular solution?

MAX() is NULL only when no non-NULL salary exists.

There cannot be a valid second-highest salary in that situation.

### 16. Does MAX() count NULL values?

No.

MAX() ignores NULL values and returns NULL when no non-NULL value exists.

### 17. Does COUNT(*) behave the same way as MAX() on empty input?

No.

COUNT(*) returns zero.

MAX() returns NULL.

Both ungrouped aggregates return one result row.

### 18. What is the difference between COUNT(*) and COUNT(salary)?

COUNT(*) counts all records.

COUNT(salary) counts only records with non-NULL salaries.

### 19. How would you find the number of distinct salaries?

```sql
SELECT COUNT(DISTINCT salary)
FROM Employee;
```

COUNT(DISTINCT salary) ignores NULL values.

### 20. How would you check whether a second-highest salary exists?

```sql
SELECT COUNT(DISTINCT salary) >= 2
       AS second_salary_exists
FROM Employee;
```

### 21. Can LIMIT and OFFSET solve this problem?

Yes.

Use DISTINCT, descending salary order, LIMIT 1 and OFFSET 1 inside a scalar subquery.

### 22. Why is DISTINCT important in the OFFSET approach?

OFFSET counts rows, not distinct salary levels.

Without DISTINCT, repeated maximum values can occupy multiple positions.

### 23. Why is the scalar wrapper necessary?

It converts an empty inner result into a NULL scalar while preserving one outer result row.

### 24. What is the difference between LIMIT 1 OFFSET 1 and LIMIT 1, 1?

They are equivalent in MySQL.

The comma syntax uses offset first and row count second.

### 25. Can IFNULL() solve the missing-salary requirement?

Yes, but it is unnecessary when an empty scalar subquery already evaluates to NULL.

### 26. What is the difference between IFNULL() and COALESCE()?

IFNULL() accepts two arguments in MySQL.

COALESCE() returns the first non-NULL argument from a list of expressions.

### 27. Why should you not return zero instead of NULL?

Zero is an actual numerical value.

NULL indicates that a second-highest distinct salary does not exist.

### 28. Can DENSE_RANK() solve this problem?

Yes.

Rank salaries in descending order and select rank 2.

Use an outer aggregate or scalar formulation to preserve one-row output.

### 29. Why is RANK() = 2 potentially incorrect?

Repeated maximum salaries may cause rank 2 to be skipped.

### 30. Why is ROW_NUMBER() = 2 potentially incorrect?

It may select another employee earning the highest salary.

### 31. When can ROW_NUMBER() correctly identify the second-highest distinct salary?

When duplicate salaries have been removed before assigning row numbers.

### 32. How can you calculate dense rank without window functions?

Count distinct salary values greater than the current salary and add one.

### 33. How would you find the third-highest distinct salary?

Use DENSE_RANK() = 3 or DISTINCT with LIMIT 1 OFFSET 2.

### 34. How would you find the Nth-highest distinct salary?

Use DENSE_RANK() = N or OFFSET N - 1 with ordered distinct salary values.

### 35. How would you retrieve employees earning the second-highest salary?

First calculate the second-highest distinct salary.

Then filter employees whose salary equals that value.

### 36. How would you find the second-highest salary independently for each department?

Use DENSE_RANK() with PARTITION BY departmentId.

Then extract rank 2 for every department.

### 37. How would you find the second-lowest distinct salary?

```sql
SELECT MIN(salary) AS SecondLowestSalary
FROM Employee
WHERE salary > (
    SELECT MIN(salary)
    FROM Employee
);
```

This reverses the original maximum-based logic.

### 38. What index can help this query?

An index on salary may support maximum-value retrieval and salary-range access.

### 39. Is the MAX() solution always faster than sorting or window functions?

Not necessarily.

Performance depends on indexes, query plans, data size and value distribution.

### 40. Can the same problem be solved in one pass in C++?

Yes.

Maintain the largest and second-largest distinct values while scanning the input.

### 41. How would you handle millions of employee records?

Possible techniques include salary indexing, efficient maximum-value lookups, cached analytical summaries and execution-plan analysis.

For generalized departmental rankings, consider a composite index on departmentId and salary.

### 42. Why should salary ranking queries be access-controlled?

Salary information is sensitive.

A production compensation system must restrict access according to authorization and reporting requirements.

## Important DBMS Concept: Aggregate Cardinality

Consider an empty Employee table.

```sql
SELECT MAX(salary)
FROM Employee;
```

Result:

One row containing NULL.

```sql
SELECT COUNT(*)
FROM Employee;
```

Result:

One row containing zero.

```sql
SELECT salary
FROM Employee;
```

Result:

Zero rows.

```sql
SELECT salary, MAX(id)
FROM Employee
GROUP BY salary;
```

Result:

Zero rows because no salary groups exist.

An ungrouped aggregate query is particularly useful when a fixed one-row output is required.

This pattern applies to many interview problems involving missing maximum, minimum, average or ranked values.

## Production Extension: Compensation Analytics

This section is hypothetical and is not part of the original LeetCode solution.

A compensation-reporting system may need to calculate:

- Highest departmental salaries.
- Second-highest distinct salary levels.
- Top-N salary levels.
- Salary distributions.
- Compensation ranges.
- Historical salary rankings.

For monetary values, a production schema might use:

```sql
salary DECIMAL(15, 2)
```

An appropriate DECIMAL type avoids many floating-point approximation problems.

A frequently queried compensation system may benefit from maintaining department-level salary summaries.

Example:

```sql
CREATE TABLE DepartmentSalaryLevels (
    department_id BIGINT NOT NULL,
    salary DECIMAL(15, 2) NOT NULL,
    employee_count BIGINT NOT NULL,

    PRIMARY KEY (
        department_id,
        salary
    ),

    CHECK (employee_count > 0)
);
```

Instead of scanning every employee for each ranking query, the system can query distinct salary levels.

However, employee salary changes must update the summaries consistently.

### Security Considerations

Compensation data should be protected using:

- Authentication.
- Role-based access control.
- Least-privilege database permissions.
- Department-specific authorization.
- Encryption.
- Appropriate auditing.

Even an aggregate query may reveal sensitive information in a small department.

Access to salary-ranking reports should follow the organization's authorized reporting policies.

## Relationship With Previous Problems

### 185. Department Top Three Salaries

Introduced DENSE_RANK() for ranking distinct salary levels.

The current problem selects the second distinct rank globally.

The previous problem selects the top three distinct ranks independently per department.

### 602. Friend Requests II

Used MAX-like selection through ORDER BY and LIMIT.

The current problem adds distinct-value ranking and explicit NULL preservation.

### 619. Biggest Single Number

Used MAX() after filtering qualifying values.

Both problems demonstrate how an ungrouped aggregate naturally returns NULL when no qualifying value remains.

### 1164. Product Price at a Given Date

Used MAX() within a restricted historical population.

The current problem calculates MAX() within a restricted salary population.

### 1978. Employees Whose Manager Left the Company

Introduced NOT IN and membership-based exclusion.

The current problem reinforces the importance of understanding NULL behavior in NOT IN.

### 1907. Count Salary Categories

Discussed aggregate behavior when matching records are absent.

The current problem relies directly on the empty-input behavior of MAX().

### 196. Delete Duplicate Emails

Used a strict inequality to preserve a particular ordered value.

The current problem also relies on a strict inequality to exclude the highest salary without incorrectly excluding lower values.

## Key Takeaways

- The second-highest salary means the second-highest distinct value.
- Duplicate maximum salaries must all be excluded.
- MAX() ignores repeated equal values.
- MAX() ignores NULL values.
- MAX() over an empty input returns NULL.
- Ungrouped aggregates return one result row.
- Scalar subqueries can return NULL when their input is empty.
- NOT IN requires careful NULL handling.
- A strict less-than comparison directly expresses this problem.
- DISTINCT is necessary before position-based salary selection.
- LIMIT and OFFSET operate on result rows.
- DENSE_RANK() ranks distinct value levels without gaps.
- RANK() may skip ranks following ties.
- ROW_NUMBER() assigns individual row positions.
- ROW_NUMBER() works for distinct salary levels after deduplication.
- COUNT(DISTINCT higher salaries) can implement dense ranking.
- NULL is different from zero and an empty result.
- IFNULL(..., NULL) is redundant.
- The original query does not require sorting.
- Appropriate indexes may improve MAX() and range queries.
- SQL execution complexity depends on the actual plan.
- The Nth-highest salary generalizes this problem.
- Single-pass maximum tracking provides an efficient DSA equivalent.
- optional<int> safely represents a missing integer result in C++.
- Salary analytics requires appropriate data-access controls.

## References

- [LeetCode Problem](https://leetcode.com/problems/second-highest-salary/)
- [MySQL Aggregate Functions](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html)
- [MySQL Scalar Subqueries](https://dev.mysql.com/doc/refman/8.4/en/scalar-subqueries.html)
- [MySQL Comparison Operators](https://dev.mysql.com/doc/refman/8.4/en/comparison-operators.html)
- [MySQL Window Functions](https://dev.mysql.com/doc/refman/8.4/en/window-function-descriptions.html)
