# 577. Employee Bonus

## Problem Link

[LeetCode - Employee Bonus](https://leetcode.com/problems/employee-bonus/)

**Difficulty:** Easy

**SQL Concepts:** LEFT JOIN, ON Clause, WHERE, OR, IS NULL, Three-Valued Logic, COALESCE(), IFNULL()

## Problem Understanding

We are given two tables:

### Employee

| Column     | Data Type |
|------------|-----------|
| empId      | int       |
| name       | varchar   |
| supervisor | int       |
| salary     | int       |

- empId uniquely identifies each employee.
- supervisor represents the employee's manager.
- salary represents the employee's salary.

### Bonus

| Column | Data Type |
|--------|-----------|
| empId  | int       |
| bonus  | int       |

- empId is unique in the Bonus table.
- empId is a foreign key referencing Employee.
- An employee may not have a corresponding bonus record.

We need to retrieve the name and bonus of employees
whose bonus is below 1000 or who have no bonus.

Employees receiving a bonus of 1000 or more must
be excluded.

The result can be returned in any order.

## Intuition

Employee names are stored in the Employee table,
whereas bonus amounts are stored in the Bonus table.

Since both tables contain empId, we can join them
using this common column.

However, some employees may not have a bonus record.

An INNER JOIN would exclude such employees, even
though they are required in the output.

Therefore, we use LEFT JOIN to preserve all employees.

After joining the tables, we apply two conditions:

- b.bonus < 1000
- b.bonus IS NULL

Since satisfying either condition is sufficient,
we combine them using the OR operator.

## Observations

- Employee contains all employees.
- Bonus contains employee bonus information.
- empId establishes the relationship between both tables.
- Employees without bonuses must be included.
- LEFT JOIN preserves employees without matching records.
- Unmatched right-table columns contain NULL.
- Comparing NULL with 1000 produces UNKNOWN.
- IS NULL explicitly handles missing bonus values.
- OR ensures that either condition can qualify an employee.
- A bonus of exactly 1000 must be excluded.
- A bonus of zero must be included.
- salary and supervisor are irrelevant to this problem.
- DISTINCT is unnecessary because empId is unique
  in both tables.
- No GROUP BY or ORDER BY clause is required.

## Approach

1. Access the Employee table and assign the alias e.
2. Access the Bonus table and assign the alias b.
3. Perform a LEFT JOIN between the two tables.
4. Match employees using e.empId = b.empId.
5. Filter employees whose bonus is less than 1000.
6. Use OR with IS NULL to include employees without bonuses.
7. Retrieve the employee name and bonus amount.

## Dry Run

### Example Input: Employee

| empId | name   | supervisor | salary |
|-------|--------|------------|--------|
| 1     | Alice  | NULL       | 5000   |
| 2     | Bob    | 1          | 3000   |
| 3     | David  | 1          | 4000   |
| 4     | Emily  | 1          | 3500   |
| 5     | John   | 1          | 4500   |
| 6     | Mark   | 1          | 2500   |

### Example Input: Bonus

| empId | bonus |
|-------|-------|
| 2     | 500   |
| 3     | 2000  |
| 4     | 1000  |
| 6     | 0     |

### Step 1: Perform LEFT JOIN

Joining condition:

e.empId = b.empId

All employees are retained, regardless of whether
they have a matching bonus record.

### Intermediate Joined Table

| e.empId | e.name | b.empId | b.bonus |
|---------|--------|---------|---------|
| 1       | Alice  | NULL    | NULL    |
| 2       | Bob    | 2       | 500     |
| 3       | David  | 3       | 2000    |
| 4       | Emily  | 4       | 1000    |
| 5       | John   | NULL    | NULL    |
| 6       | Mark   | 6       | 0       |

Alice and John do not have matching bonus records.

Therefore, their Bonus table columns contain NULL.

### Step 2: Evaluate WHERE Conditions

Conditions:

b.bonus < 1000 OR b.bonus IS NULL

| Name  | Bonus | Bonus < 1000 | IS NULL | OR Result |
|-------|-------|--------------|---------|-----------|
| Alice | NULL  | UNKNOWN      | TRUE    | TRUE      |
| Bob   | 500   | TRUE         | FALSE   | TRUE      |
| David | 2000  | FALSE        | FALSE   | FALSE     |
| Emily | 1000  | FALSE        | FALSE   | FALSE     |
| John  | NULL  | UNKNOWN      | TRUE    | TRUE      |
| Mark  | 0     | TRUE         | FALSE   | TRUE      |

The WHERE clause retains only records whose final
condition evaluates to TRUE.

David and Emily are excluded.

### Step 3: Select Required Columns

Retrieve e.name and b.bonus.

### Final Output

| name  | bonus |
|-------|-------|
| Alice | NULL  |
| Bob   | 500   |
| John  | NULL  |
| Mark  | 0     |

## SQL Solution

```sql
-- Retrieve employee names and their bonus amounts
select e.name , b.bonus
from employee e

-- Retain all employees, including those without bonuses
left join bonus b

-- Match employee records using empId
on e.empId =b.empId

-- Include employees receiving a bonus below 1000
where b.bonus < 1000

-- Also include employees without bonuses
or b.bonus is null
```

## Important Concept 1: LEFT JOIN

LEFT JOIN returns all records from the left table
and matching records from the right table.

If no matching record exists, the right-table
columns are filled with NULL.

### General Syntax

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```

In this problem:

- Left table: Employee
- Right table: Bonus
- Joining condition: e.empId = b.empId

Employees without bonus records remain in the
intermediate result.

## Important Concept 2: INNER JOIN vs LEFT JOIN

| Feature | INNER JOIN | LEFT JOIN |
|---------|------------|-----------|
| Matching records | Included | Included |
| Unmatched left rows | Excluded | Included |
| Unmatched right rows | Excluded | Excluded |
| NULL padding | No | Yes |
| Suitable for this problem | No | Yes |

### INNER JOIN Example

```sql
select e.name, b.bonus
from employee e
inner join bonus b
on e.empId = b.empId
where b.bonus < 1000
or b.bonus is null;
```

Using the dry-run example, this returns:

| name | bonus |
|------|-------|
| Bob  | 500   |
| Mark | 0     |

Alice and John are missing because INNER JOIN
eliminates employees without matching bonus records.

Adding IS NULL after an INNER JOIN cannot recover
rows that were already eliminated by the join.

## Important Concept 3: NULL and Three-Valued Logic

SQL uses three logical truth values:

- TRUE
- FALSE
- UNKNOWN

An ordinary comparison involving NULL returns UNKNOWN.

| Expression | Result |
|------------|---------|
| 500 < 1000 | TRUE |
| 1000 < 1000 | FALSE |
| 2000 < 1000 | FALSE |
| NULL < 1000 | UNKNOWN |
| NULL = NULL | UNKNOWN |
| NULL IS NULL | TRUE |
| NULL IS NOT NULL | FALSE |

The WHERE clause retains only rows whose condition
evaluates to TRUE.

Therefore, simply writing:

```sql
where b.bonus < 1000
```

would exclude employees whose bonus is NULL.

### Why OR Works

For an employee without a bonus:

- b.bonus < 1000 evaluates to UNKNOWN.
- b.bonus IS NULL evaluates to TRUE.

UNKNOWN OR TRUE = TRUE

Therefore, the employee is included.

### OR Truth Table

| Condition A | Condition B | Result |
|-------------|-------------|--------|
| TRUE        | TRUE        | TRUE |
| TRUE        | FALSE       | TRUE |
| TRUE        | UNKNOWN     | TRUE |
| FALSE       | TRUE        | TRUE |
| FALSE       | FALSE       | FALSE |
| FALSE       | UNKNOWN     | UNKNOWN |
| UNKNOWN     | TRUE        | TRUE |
| UNKNOWN     | FALSE       | UNKNOWN |
| UNKNOWN     | UNKNOWN     | UNKNOWN |

## Important Concept 4: ON vs WHERE in LEFT JOIN

The ON clause determines which records match
during the join.

The WHERE clause filters the result after
the join has logically been performed.

This distinction is particularly important
when using outer joins.

### Original Correct Approach

```sql
select e.name, b.bonus
from employee e
left join bonus b
on e.empId = b.empId
where b.bonus < 1000
or b.bonus is null;
```

First, employees are matched with their bonuses.

Then employees with bonuses of 1000 or more
are removed from the result.

### Incorrect Filter Placement

```sql
select e.name, b.bonus
from employee e
left join bonus b
on e.empId = b.empId
and b.bonus < 1000;
```

This does not remove employees whose bonuses
are 1000 or more.

Instead, it prevents their bonus records from
matching.

Because LEFT JOIN preserves all left-table records,
those employees still appear with NULL bonuses.

### Incorrect Output

Using the dry-run example:

| name  | bonus |
|-------|-------|
| Alice | NULL  |
| Bob   | 500   |
| David | NULL  |
| Emily | NULL  |
| John  | NULL  |
| Mark  | 0     |

David and Emily incorrectly appear as if they
did not receive bonuses.

This demonstrates why moving a WHERE condition
into ON can change the meaning of an outer join.

## Important Concept 5: NULL vs Zero

NULL and zero represent different concepts.

- NULL represents a missing or unknown value.
- Zero represents a known numeric value of 0.

Consider:

| Employee | Bonus | Meaning |
|----------|-------|---------|
| Alice    | NULL  | Missing bonus value |
| Bob      | 0     | Recorded bonus of zero |
| David    | 500   | Recorded bonus of 500 |

Both Alice and Bob qualify for this problem,
but their original bonus values must be preserved.

Therefore, we should not replace NULL with zero
in the SELECT clause.

## Important Concept 6: Foreign Keys and Relationships

The Bonus table contains a foreign key referencing
the Employee table.

The relationship can be represented as:

```text
Employee (1) -------- (0 or 1) Bonus
```

Each employee can have zero or one corresponding
bonus record because empId is unique in both tables.

A bonus record references an existing employee
under the foreign key constraint.

Unlike a one-to-many join, this relationship does
not multiply employee rows.

Therefore, DISTINCT is unnecessary.

## Alternative Approach 1: COALESCE()

```sql
select e.name, b.bonus
from employee e
left join bonus b
on e.empId = b.empId
where coalesce(b.bonus, 0) < 1000;
```

### How It Works

COALESCE() returns the first non-NULL argument.

```sql
SELECT COALESCE(NULL, 0);
-- Output: 0

SELECT COALESCE(500, 0);
-- Output: 500

SELECT COALESCE(2000, 0);
-- Output: 2000
```

When b.bonus is NULL, COALESCE() temporarily
substitutes zero while evaluating WHERE.

### Condition Evaluation

| Original Bonus | COALESCE(bonus, 0) | Result |
|----------------|--------------------|--------|
| NULL           | 0                  | TRUE |
| 500            | 500                | TRUE |
| 1000           | 1000               | FALSE |
| 2000           | 2000               | FALSE |
| 0              | 0                  | TRUE |

The SELECT clause still retrieves b.bonus,
so the original NULL values are preserved.

This produces the same result as the original query.

The original approach is preferred for explicitly
expressing the two conditions.

## Alternative Approach 2: IFNULL()

```sql
select e.name, b.bonus
from employee e
left join bonus b
on e.empId = b.empId
where ifnull(b.bonus, 0) < 1000;
```

IFNULL() is a MySQL function that returns
its second argument when the first is NULL.

Otherwise, it returns the first argument.

### COALESCE() vs IFNULL()

| Feature | COALESCE() | IFNULL() |
|---------|------------|----------|
| Number of arguments | Two or more supported | Exactly two |
| NULL handling | Yes | Yes |
| Standard SQL | Yes | No |
| Supported by MySQL | Yes | Yes |
| Database portability | Higher | Lower |

COALESCE() is preferable when writing portable SQL.

IFNULL() is a convenient MySQL-specific alternative.

## Alternative Approach 3: UNION ALL

```sql
select e.name, b.bonus
from employee e
join bonus b
on e.empId = b.empId
where b.bonus < 1000
or b.bonus is null

union all

select e.name, null as bonus
from employee e
where not exists (
    select 1
    from bonus b
    where b.empId = e.empId
);
```

The first query retrieves employees with matching
bonus records whose amounts are below 1000 or NULL.

The second query retrieves employees who do not
have any matching bonus record.

UNION ALL combines both result sets.

The two sets are mutually exclusive because
an employee either has a matching bonus record
or does not.

UNION ALL preserves duplicate output values
belonging to different employees.

Although this approach is correct, it introduces
unnecessary complexity compared with LEFT JOIN.

## Comparison of Approaches

| Approach | NULL Handling | Portability | Readability |
|----------|---------------|-------------|-------------|
| LEFT JOIN + OR IS NULL | Explicit | High | Excellent |
| LEFT JOIN + COALESCE() | Through substitution | High | Good |
| LEFT JOIN + IFNULL() | Through substitution | Lower | Good |
| UNION ALL + NOT EXISTS | Separate result sets | High | More complex |

The original solution is straightforward and
clearly expresses the problem requirements.

## Common Incorrect Approach 1: Using INNER JOIN

```sql
select e.name, b.bonus
from employee e
join bonus b
on e.empId = b.empId
where b.bonus < 1000
or b.bonus is null;
```

Employees without matching bonus records are
removed before WHERE is evaluated.

Therefore, INNER JOIN cannot satisfy the
requirement of retaining employees without bonuses.

## Common Incorrect Approach 2: Ignoring NULL

```sql
select e.name, b.bonus
from employee e
left join bonus b
on e.empId = b.empId
where b.bonus < 1000;
```

For employees without a bonus:

NULL < 1000 evaluates to UNKNOWN.

The WHERE clause excludes these records.

We must explicitly include NULL values.

## Common Incorrect Approach 3: Using = NULL

```sql
where b.bonus < 1000
or b.bonus = null
```

NULL cannot be tested using ordinary equality.

The expression b.bonus = NULL evaluates to UNKNOWN.

The correct syntax is:

```sql
where b.bonus < 1000
or b.bonus is null
```

## Common Incorrect Approach 4: Using AND Instead of OR

```sql
where b.bonus < 1000
and b.bonus is null
```

For a non-NULL bonus below 1000:

TRUE AND FALSE = FALSE

For a NULL bonus:

UNKNOWN AND TRUE = UNKNOWN

Neither condition produces TRUE.

Therefore, the query returns an empty result.

OR is necessary because satisfying either
condition is sufficient.

## Common Incorrect Approach 5: Using <= Instead of <

```sql
where b.bonus <= 1000
or b.bonus is null
```

This incorrectly includes employees receiving
a bonus of exactly 1000.

The correct comparison is strictly less than 1000.

## Common Incorrect Approach 6: Replacing NULL in Output

```sql
select e.name, coalesce(b.bonus, 0) as bonus
from employee e
left join bonus b
on e.empId = b.empId
where coalesce(b.bonus, 0) < 1000;
```

Although the correct employees are selected,
their bonus values may be incorrect.

Employees without bonuses should retain NULL
in the output rather than zero.

Using COALESCE() inside WHERE is acceptable,
but using it in SELECT changes the required output.

## Common Incorrect Approach 7: Checking Salary

```sql
where e.salary < 1000
or b.bonus is null
```

The problem concerns employee bonuses,
not their salaries.

Salary and bonus represent different attributes.

Therefore, the comparison must use b.bonus.

## Logical Query Execution Order

1. FROM: Access the Employee table.
2. JOIN and ON: Match employees with bonus records.
3. LEFT JOIN preservation: Retain unmatched employees
   with NULL right-table columns.
4. WHERE: Filter employees according to bonus conditions.
5. SELECT: Retrieve name and bonus.

The database optimizer may use a different physical
execution strategy while preserving the same result.

## Complexity Analysis

Let:

- N = Number of rows in Employee.
- M = Number of rows in Bonus.
- R = Number of qualifying output rows.

Because empId is unique in Bonus, each employee
can match at most one bonus record.

The LEFT JOIN produces exactly N intermediate rows.

The WHERE clause subsequently removes employees
with bonuses of 1000 or more.

### Nested Loop Join Without Indexes

For each employee, scan the Bonus table
to locate a matching record.

- Time Complexity: O(N * M + N)
- Auxiliary Space Complexity: O(1), excluding
  output storage and database execution buffers.

### Indexed Nested Loop Join

Use an index on Bonus.empId to locate
matching bonus records.

Assuming B-tree lookups:

- Time Complexity: O(N log(M + 1) + N)
- Auxiliary space depends on the execution strategy.

### Hash Join

Build a hash structure containing bonus records
and probe it using employee IDs.

- Expected Time Complexity: O(N + M)
- Auxiliary Space Complexity: O(M)

These estimates represent possible execution
strategies rather than guaranteed execution plans.

Actual performance depends on indexes, database
statistics, available memory and the optimizer.

## Performance Considerations

### 1. Indexing the Joining Column

An index on Bonus.empId can support efficient
lookups during the LEFT JOIN.

If empId is implemented as a primary key or
unique indexed column, an appropriate index
may already exist.

Creating a redundant index is unnecessary.

### 2. Functions Inside WHERE

Alternative expressions such as:

```sql
coalesce(b.bonus, 0) < 1000
```

apply a function to the bonus column.

This may make direct use of a conventional
bonus-column index more difficult.

However, outer join semantics and the requirement
to include unmatched employees also affect
the execution plan.

The original query is generally easier to understand.

Actual performance should be evaluated rather
than assuming one formulation is always faster.

### 3. Select Only Required Columns

The query retrieves:

- e.name
- b.bonus

Retrieving unnecessary columns using SELECT *
can increase data transfer and processing overhead.

### 4. EXPLAIN

The execution plan can be examined using:

```sql
explain
select e.name, b.bonus
from employee e
left join bonus b
on e.empId = b.empId
where b.bonus < 1000
or b.bonus is null;
```

EXPLAIN helps identify:

- Join order
- Index utilization
- Table scans
- Estimated rows processed
- Filtering strategies

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Employee has no bonus record | Include with NULL |
| Bonus is NULL | Include |
| Bonus is 0 | Include |
| Bonus is 500 | Include |
| Bonus is 999 | Include |
| Bonus is 1000 | Exclude |
| Bonus is 1001 | Exclude |
| Bonus is 5000 | Exclude |
| Bonus table is empty | Include all employees with NULL |
| Employee table is empty | Empty result |
| All bonuses are at least 1000 | Exclude all employees if every employee has such a bonus |
| Multiple employees share a name | Preserve qualifying rows |

## Interview Follow-up Questions

### 1. Why did you use LEFT JOIN?

Employees without bonuses must also appear
in the result.

LEFT JOIN preserves these employees, whereas
INNER JOIN would exclude them.

### 2. Why is IS NULL necessary?

Comparing NULL with 1000 returns UNKNOWN.

Without IS NULL, employees with missing bonus
values would be excluded by WHERE.

### 3. Why did you use OR instead of AND?

An employee qualifies if either their bonus
is below 1000 or they have no bonus.

Both conditions do not need to be satisfied.

### 4. What is the difference between NULL and zero?

NULL represents a missing or unknown value.

Zero represents a known numeric value.

Both qualify in this problem, but their values
must remain distinct in the result.

### 5. What happens when Bonus is empty?

LEFT JOIN preserves every employee.

All right-table columns become NULL.

The IS NULL condition evaluates to TRUE
for every employee.

Therefore, all employee names are returned
with NULL bonus values.

### 6. Can we use RIGHT JOIN instead?

Yes, by reversing the table positions.

```sql
select e.name, b.bonus
from bonus b
right join employee e
on e.empId = b.empId
where b.bonus < 1000
or b.bonus is null;
```

Employee is now the right table and is preserved
by RIGHT JOIN.

The original LEFT JOIN is more intuitive because
Employee is the main table.

### 7. Can we use COALESCE() instead of OR?

Yes.

```sql
where coalesce(b.bonus, 0) < 1000
```

This temporarily treats NULL as zero during
condition evaluation.

The SELECT clause should still retrieve the
original bonus value.

### 8. What is the difference between COALESCE()
and IFNULL()?

COALESCE() is a standard SQL expression supporting
multiple arguments.

IFNULL() is supported by MySQL and accepts
exactly two arguments.

Both can handle NULL values in this problem.

### 9. Can the bonus condition be moved into ON?

Not directly.

Moving the bonus condition into ON while retaining
LEFT JOIN can cause employees with high bonuses
to appear with NULL bonus values.

The original WHERE condition correctly removes
those employees.

### 10. Does LEFT JOIN always preserve the final result
of every left-table row?

No.

LEFT JOIN preserves unmatched left rows during
the join operation.

A subsequent WHERE condition may still remove them.

For example:

```sql
select e.name, b.bonus
from employee e
left join bonus b
on e.empId = b.empId
where b.bonus > 1000;
```

Unmatched employees are excluded because their
bonus comparison evaluates to UNKNOWN.

### 11. How would you find employees who have no
matching bonus record?

```sql
select e.name
from employee e
left join bonus b
on e.empId = b.empId
where b.empId is null;
```

Checking b.empId identifies unmatched records
when the matching identifier is non-NULL.

This differs from checking b.bonus IS NULL,
which could also include a matching bonus record
containing a NULL amount.

### 12. How would you count employees satisfying
the original conditions?

```sql
select count(*) as employee_count
from employee e
left join bonus b
on e.empId = b.empId
where b.bonus < 1000
or b.bonus is null;
```

COUNT(*) counts all qualifying employee rows,
including those with NULL bonus amounts.

### 13. What if we used COUNT(b.bonus) instead?

COUNT(b.bonus) ignores NULL values.

Therefore, employees without bonuses would not
contribute to the count.

COUNT(*) is appropriate when counting all
qualifying employees.

### 14. How would you calculate the total bonus
of qualifying employees?

```sql
select coalesce(sum(b.bonus), 0) as total_bonus
from employee e
left join bonus b
on e.empId = b.empId
where b.bonus < 1000
or b.bonus is null;
```

SUM() ignores NULL values.

COALESCE() returns zero if SUM() produces NULL,
such as when there are no non-NULL qualifying bonuses.

### 15. How would you change the query if employees
receiving exactly 1000 should also qualify?

Replace the strict comparison with:

```sql
where b.bonus <= 1000
or b.bonus is null
```

The <= operator includes the boundary value.

## Key Takeaways

- LEFT JOIN preserves unmatched left-table records.
- INNER JOIN returns only matching records.
- Unmatched right-table columns contain NULL.
- ON specifies the relationship between tables.
- WHERE filters the logically joined result.
- ON and WHERE are not interchangeable in outer joins.
- Ordinary comparisons involving NULL return UNKNOWN.
- IS NULL explicitly checks for NULL values.
- OR requires at least one TRUE condition to retain a row.
- NULL and zero represent different concepts.
- COALESCE() and IFNULL() can handle missing values.
- COALESCE() is portable across SQL databases.
- Foreign keys establish relationships between tables.
- Unique joining columns prevent unwanted row multiplication.
- COUNT(*) includes rows with NULL values.
- COUNT(column) ignores NULL values.
- SUM() ignores NULL values.
- Strict comparison operators must respect boundary conditions.
- Selecting only necessary columns improves clarity.
- Query performance depends on the physical execution plan.
