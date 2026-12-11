# 570. Managers with at Least 5 Direct Reports

## Problem Link

[LeetCode - Managers with at Least 5 Direct Reports](https://leetcode.com/problems/managers-with-at-least-5-direct-reports/)

**Difficulty:** Medium

**SQL Concepts:** SELF JOIN, INNER JOIN, GROUP BY, HAVING, COUNT(), Subqueries, CTEs, Functional Dependencies, Hierarchical Relationships

## Problem Understanding

We are given the following table:

### Employee

| Column     | Data Type |
|------------|-----------|
| id         | int       |
| name       | varchar   |
| department | varchar   |
| managerId  | int       |

- id is the primary key.
- managerId identifies the employee's direct manager.
- If managerId is NULL, the employee has no manager.
- An employee cannot be their own manager.

We need to retrieve the names of managers who have
at least five employees directly reporting to them.

Only direct reports must be counted, not indirect
reports through other employees.

The result can be returned in any order.

## Intuition

The Employee table stores information about both
employees and managers.

A manager is also an employee whose id appears
in the managerId column of other employees.

Since both employees and their managers are stored
in the same table, we can perform a SELF JOIN.

We create two logical references to the Employee table:

- e1 represents the manager.
- e2 represents the employee reporting to the manager.

We match the manager's id with the employee's managerId.

After joining the records, we group employees according
to their manager and count the number of direct reports.

Since the filtering condition depends on an aggregated
count, we use HAVING instead of WHERE.

Finally, we retrieve the names of managers having
at least five direct reports.

## Observations

- Both managers and employees belong to the same table.
- SELF JOIN connects employees with their managers.
- e1.id represents the manager's employee ID.
- e2.managerId represents the employee's direct manager.
- Multiple employees can report to the same manager.
- Employees with NULL managerId do not produce a match
  as direct reports in the INNER JOIN.
- Such employees can still qualify as managers if
  other employees report to them.
- GROUP BY creates a separate group for each manager.
- COUNT() calculates the number of direct reports.
- HAVING filters managers based on their aggregated count.
- A manager with exactly five direct reports qualifies.
- Department information is irrelevant to this problem.
- Employees may report to managers in other departments.
- Managers with identical names must be treated separately.
- DISTINCT is unnecessary and could remove valid results.
- ORDER BY is unnecessary because any output order
  is accepted.

## Approach

1. Access the Employee table and assign the alias e1.
2. Join the same Employee table using the alias e2.
3. Match records using e1.id = e2.managerId.
4. Group the joined records by the manager's ID.
5. Count the employees reporting to each manager.
6. Use HAVING to retain managers with at least
   five direct reports.
7. Retrieve the names of qualifying managers.

## Dry Run

### Example Input: Employee

| id  | name    | department | managerId |
|-----|---------|------------|-----------|
| 101 | John    | A          | NULL      |
| 102 | Dan     | A          | 101       |
| 103 | James   | A          | 101       |
| 104 | Amy     | A          | 101       |
| 105 | Anne    | A          | 101       |
| 106 | Ron     | B          | 101       |
| 107 | David   | B          | NULL      |
| 108 | Alice   | B          | 107       |
| 109 | Bob     | B          | 107       |
| 110 | Charlie | B          | 107       |

### Step 1: Perform SELF JOIN

Joining condition:

e1.id = e2.managerId

The manager's employee ID must match the managerId
of the employee reporting to them.

### Intermediate Joined Table

| Manager ID | Manager Name | Employee ID | Employee Name |
|------------|--------------|-------------|---------------|
| 101        | John         | 102         | Dan           |
| 101        | John         | 103         | James         |
| 101        | John         | 104         | Amy           |
| 101        | John         | 105         | Anne          |
| 101        | John         | 106         | Ron           |
| 107        | David        | 108         | Alice         |
| 107        | David        | 109         | Bob           |
| 107        | David        | 110         | Charlie       |

John appears five times because five employees
directly report to him.

David appears three times because three employees
directly report to him.

### Step 2: Apply GROUP BY

Group records using e2.managerId.

Manager 101:

- Dan
- James
- Amy
- Anne
- Ron

Manager 107:

- Alice
- Bob
- Charlie

### Step 3: Apply COUNT()

| Manager ID | Manager Name | Direct Reports |
|------------|--------------|----------------|
| 101        | John         | 5              |
| 107        | David        | 3              |

### Step 4: Apply HAVING

Condition:

COUNT(e2.managerId) >= 5

| Manager | Direct Reports | Condition |
|---------|----------------|-----------|
| John    | 5              | TRUE      |
| David   | 3              | FALSE     |

Only John satisfies the condition.

### Step 5: Select Required Column

Retrieve e1.name from the qualifying group.

### Final Output

| name |
|------|
| John |

## Original SQL Solution

```sql
# Write your MySQL query statement below
select e1.name
from employee e1
inner join employee e2
on e1.id =e2.managerid
group by e2.managerid
having count(e2.managerid) >=5
```

## SQL Solution With Comments

```sql
-- Retrieve the names of qualifying managers
select e1.name
from employee e1

-- Join managers with their direct reports
inner join employee e2
on e1.id =e2.managerid

-- Create one group for each manager
group by e2.managerid

-- Retain managers having at least five direct reports
having count(e2.managerid) >=5
```

## Recommended Portable Version

```sql
select e1.name
from Employee e1
inner join Employee e2
on e1.id = e2.managerId
group by e1.id, e1.name
having count(*) >= 5;
```

This version explicitly groups by the manager's ID
and name.

It avoids relying on database-specific functional
dependency detection for non-aggregated columns.

COUNT(*) is equivalent to COUNT(e2.managerId) here
because every successfully joined employee has a
non-NULL managerId.

The original approach remains logically correct.

## Important Concept 1: SELF JOIN

A SELF JOIN combines records from the same table
using different aliases.

It is not a separate SQL keyword.

It can be implemented using INNER JOIN, LEFT JOIN
or other suitable join operators.

In this problem:

- e1 represents managers.
- e2 represents employees.

```sql
from Employee e1
inner join Employee e2
on e1.id = e2.managerId
```

The underlying Employee table is not physically
duplicated.

The aliases simply allow SQL to reference the table
from two different logical perspectives.

### Common Applications

- Finding employees and their managers.
- Comparing employee salaries with manager salaries.
- Representing organizational hierarchies.
- Comparing records from consecutive dates.
- Finding related records within the same table.

## Important Concept 2: Self-Referencing Relationships

The managerId column references the id of another
employee within the same table.

This is known as a self-referencing relationship.

The relationship can be represented in a production
database using a self-referencing foreign key.

```sql
CREATE TABLE Employee (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    department VARCHAR(50),
    managerId INT,
    FOREIGN KEY (managerId) REFERENCES Employee(id)
);
```

This is an illustrative production schema.

The problem describes the relationship through
managerId, but does not explicitly require a declared
foreign key constraint.

### Organizational Hierarchy Example

```text
John (101)
|
|-- Dan (102)
|-- James (103)
|-- Amy (104)
|-- Anne (105)
|-- Ron (106)

David (107)
|
|-- Alice (108)
|-- Bob (109)
|-- Charlie (110)
```

John has five direct reports.

David has three direct reports.

A manager can also report to another manager.

## Important Concept 3: Direct Reports vs Indirect Reports

Consider the following hierarchy:

```text
CEO
|
|-- Manager A
|   |-- Employee 1
|   |-- Employee 2
|   |-- Employee 3
|
|-- Manager B
    |-- Employee 4
    |-- Employee 5
```

CEO:

- Direct reports: 2
- Indirect reports: 5
- Total employees below CEO: 7

Manager A:

- Direct reports: 3

Manager B:

- Direct reports: 2

No manager qualifies for the original problem.

Although the CEO has seven employees below them,
only two directly report to the CEO.

The problem specifically requires direct reports.

A single SELF JOIN identifies immediate relationships.

Counting employees across multiple hierarchy levels
would require additional joins or a recursive CTE.

## Important Concept 4: GROUP BY

GROUP BY combines rows having identical values
in the specified grouping columns.

```sql
group by e2.managerid
```

All employees reporting to the same manager
are placed in one group.

For example:

Manager 101:

102, 103, 104, 105, 106

Manager 107:

108, 109, 110

Each group is aggregated independently.

Without GROUP BY, COUNT() would calculate a single
count across the entire joined result rather than
one count per manager.

## Important Concept 5: HAVING

HAVING filters groups after aggregation.

### General Syntax

```sql
SELECT grouping_column, aggregate_function(column)
FROM table_name
GROUP BY grouping_column
HAVING aggregate_condition;
```

In this problem:

```sql
having count(e2.managerid) >=5
```

The COUNT() function calculates the number of
employees belonging to each manager's group.

HAVING then removes groups with fewer than
five employees.

### Boundary Condition

| Direct Reports | COUNT >= 5 |
|----------------|------------|
| 0              | FALSE      |
| 1              | FALSE      |
| 4              | FALSE      |
| 5              | TRUE       |
| 6              | TRUE       |
| 10             | TRUE       |

The greater-than-or-equal-to operator is necessary
because managers having exactly five reports qualify.

## Important Concept 6: WHERE vs HAVING

| Feature | WHERE | HAVING |
|---------|-------|--------|
| Filters individual rows | Yes | Not its primary purpose |
| Filters aggregated groups | No | Yes |
| Executes before GROUP BY | Yes | No |
| Executes after GROUP BY | No | Yes |
| Supports aggregate conditions directly | No | Yes |

### WHERE Example

```sql
select *
from Employee
where department = 'A';
```

This filters individual employees before aggregation.

### HAVING Example

```sql
select managerId, count(*)
from Employee
group by managerId
having count(*) >= 5;
```

This first groups employees by managerId and then
filters the resulting groups.

### Using WHERE and HAVING Together

Suppose we need managers having at least five
direct reports belonging to department A.

```sql
select e1.name
from Employee e1
join Employee e2
on e1.id = e2.managerId
where e2.department = 'A'
group by e1.id, e1.name
having count(*) >= 5;
```

WHERE filters employees by department.

HAVING filters managers based on the number
of remaining employees.

## Important Concept 7: COUNT(*) vs COUNT(column)

| Expression | Description |
|------------|-------------|
| COUNT(*) | Counts all rows |
| COUNT(column) | Counts non-NULL values |
| COUNT(DISTINCT column) | Counts unique non-NULL values |
| COUNT(1) | Counts all rows |

In the original query:

```sql
count(e2.managerid)
```

Every successfully joined employee has a managerId
matching e1.id.

Since e1.id is a non-NULL primary key, matched
e2.managerId values cannot be NULL.

Therefore, these expressions are equivalent here:

```sql
COUNT(e2.managerId)
COUNT(e2.id)
COUNT(*)
COUNT(1)
```

Each expression counts the direct reports belonging
to the manager's group.

### Why COUNT(DISTINCT managerId) Is Incorrect

Within a manager's group, managerId is identical
for every employee.

For example:

101, 101, 101, 101, 101

COUNT(managerId) = 5

COUNT(DISTINCT managerId) = 1

Using DISTINCT on managerId would count the number
of unique managers within a single manager's group.

That is not the number of direct reports.

COUNT(DISTINCT e2.id) would be correct because
each reporting employee has a unique employee ID,
but DISTINCT is unnecessary for this join.

## Important Concept 8: Functional Dependency

A functional dependency exists when one attribute
uniquely determines another attribute.

Since id is the primary key of Employee:

id -> name

This means that a particular employee ID determines
exactly one employee name.

The original query uses:

```sql
select e1.name
group by e2.managerid
```

The joining condition establishes:

e1.id = e2.managerId

Therefore, within each matched managerId group,
e1.name has a single corresponding value.

Modern MySQL can detect functional dependencies
through primary keys and equality-based INNER JOIN
conditions.

However, other database systems or SQL configurations
may require more explicit grouping.

### ONLY_FULL_GROUP_BY

MySQL's ONLY_FULL_GROUP_BY SQL mode restricts
the use of non-aggregated selected columns that
are neither grouped nor functionally dependent
on the grouping columns.

A more portable formulation is:

```sql
group by e1.id, e1.name
```

This explicitly includes the selected manager name
and its unique identifier.

Avoid disabling ONLY_FULL_GROUP_BY merely to make
an ambiguous aggregation query execute.

## Important Concept 9: Why Grouping by Name Is Unsafe

Different managers can have identical names.

Consider:

| Manager ID | Manager Name | Direct Reports |
|------------|--------------|----------------|
| 101        | John         | 3              |
| 107        | John         | 3              |

If we group only by name:

```sql
group by e1.name
```

Both managers may be combined into one group.

Combined count:

3 + 3 = 6

The query would incorrectly return John, although
neither manager individually has five direct reports.

Therefore, grouping must distinguish managers
using their unique IDs.

## Alternative Approach 1: Subquery With IN

```sql
select name
from Employee
where id in (
    select managerId
    from Employee
    where managerId is not null
    group by managerId
    having count(*) >= 5
);
```

### How It Works

1. Retrieve manager IDs from Employee.
2. Exclude employees without a manager.
3. Group employees according to managerId.
4. Count the direct reports for each manager.
5. Retain manager IDs having at least five reports.
6. Use the outer query to retrieve their names.

### Dry Run

Intermediate subquery result:

| managerId | count |
|-----------|-------|
| 101       | 5     |
| 107       | 3     |

After HAVING:

| managerId |
|-----------|
| 101       |

The outer query retrieves the employee name
corresponding to ID 101.

Output:

| name |
|------|
| John |

This approach separates the counting logic
from retrieving manager details.

Modern optimizers may transform suitable IN
subqueries into efficient semi-join operations.

## Alternative Approach 2: Pre-Aggregation and JOIN

```sql
select e.name
from Employee e
join (
    select managerId
    from Employee
    where managerId is not null
    group by managerId
    having count(*) >= 5
) m
on e.id = m.managerId;
```

### How It Works

1. Aggregate Employee records by managerId.
2. Identify managers having at least five reports.
3. Join the qualifying manager IDs with Employee.
4. Retrieve their names.

The derived table contains at most one row
per qualifying manager.

This approach can reduce the number of rows
involved in the final join because aggregation
and filtering occur before manager details are
retrieved.

Its actual performance depends on the optimizer,
indexes and the distribution of direct reports.

## Alternative Approach 3: Common Table Expression

```sql
with manager_counts as (
    select managerId,
           count(*) as direct_reports
    from Employee
    where managerId is not null
    group by managerId
    having count(*) >= 5
)
select e.name
from Employee e
join manager_counts m
on e.id = m.managerId;
```

A CTE is a named query result that can be
referenced within the same SQL statement.

Here, manager_counts contains qualifying manager IDs
and their corresponding direct report counts.

### Advantages

- Separates logical stages.
- Improves readability for complex queries.
- Makes intermediate results easier to understand.
- Can be extended to return additional manager metrics.

A CTE is not necessarily faster than an equivalent
derived table.

The database may merge or materialize query results
depending on the execution plan.

## Alternative Approach 4: Correlated Subquery

```sql
select e1.name
from Employee e1
where (
    select count(*)
    from Employee e2
    where e2.managerId = e1.id
) >= 5;
```

### How It Works

For each candidate manager:

1. Find employees whose managerId matches their ID.
2. Count those employees.
3. Include the manager if the count is at least five.

The inner query references e1.id from the outer query.

This makes it a correlated subquery.

An index on managerId can help locate the direct
reports of each candidate manager.

Without efficient indexing or optimizer transformations,
repeated subquery evaluation may be expensive.

## Alternative Approach 5: LEFT JOIN

```sql
select e1.name
from Employee e1
left join Employee e2
on e1.id = e2.managerId
group by e1.id, e1.name
having count(e2.id) >= 5;
```

LEFT JOIN initially preserves all employees,
including employees having zero direct reports.

COUNT(e2.id) ignores NULL values for unmatched rows.

HAVING subsequently removes employees with
fewer than five direct reports.

The final result is equivalent to the INNER JOIN
solution.

However, INNER JOIN is more direct because managers
without reports are not required in the output.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| SELF JOIN + HAVING | Direct relationship and aggregation |
| Subquery + IN | Separates counting from name retrieval |
| Pre-Aggregation + JOIN | Potentially smaller final join |
| CTE + JOIN | Readability and maintainability |
| Correlated Subquery | Direct count for each candidate manager |
| LEFT JOIN + HAVING | Can also represent managers with zero reports |

The original SELF JOIN approach is appropriate
for this problem.

Pre-aggregation is worth considering when the
Employee table is large and relatively few managers
satisfy the required count.

No approach is universally faster.

## Common Incorrect Approach 1: Using WHERE Instead of HAVING

```sql
select e1.name
from Employee e1
join Employee e2
on e1.id = e2.managerId
where count(e2.id) >= 5
group by e1.id, e1.name;
```

This is invalid because WHERE operates before
grouping and aggregate calculation.

The aggregate condition must be placed in HAVING.

## Common Incorrect Approach 2: Grouping by Employee ID

```sql
group by e2.id
having count(*) >= 5
```

e2.id uniquely identifies an individual reporting
employee.

Each employee would form a separate group.

Since every employee has at most one direct manager,
each matching group would contain only one row.

The query must group by the manager's ID instead.

## Common Incorrect Approach 3: Grouping Only by Manager Name

```sql
group by e1.name
```

Different managers may have the same name.

Grouping by name can combine their reports and
produce incorrect counts.

Use a unique manager identifier when grouping.

## Common Incorrect Approach 4: Using Greater Than Five

```sql
having count(*) > 5
```

This incorrectly excludes managers having exactly
five direct reports.

The correct condition is:

```sql
having count(*) >= 5
```

## Common Incorrect Approach 5: Selecting the Employee Name

```sql
select e2.name
```

e2 represents the reporting employee, not the manager.

The problem requires the manager's name.

Therefore, select e1.name.

## Common Incorrect Approach 6: Reversing the Relationship

```sql
select e1.name
from Employee e1
join Employee e2
on e1.managerId = e2.id
group by e1.id, e1.name
having count(*) >= 5;
```

With this joining condition:

- e1 represents the reporting employee.
- e2 represents the manager.

Grouping by e1.id would count managers per employee,
rather than employees per manager.

A reversed join can be correct if the aliases,
selected columns and grouping are adjusted accordingly.

## Common Incorrect Approach 7: Counting Indirect Reports

Suppose a manager has three direct reports, and
each of those reports manages two other employees.

The manager has:

- 3 direct reports.
- 6 indirect reports.
- 9 total employees below them.

The manager does not qualify because the problem
requires at least five direct reports.

Do not include employees from deeper hierarchy levels.

## Common Incorrect Approach 8: Filtering Out Top-Level Managers

```sql
where e1.managerId is not null
```

This incorrectly excludes managers who do not
report to anyone.

A top-level manager can still have five or more
employees directly reporting to them.

A manager's own managerId is irrelevant to the
number of employees they manage.

## Logical Query Execution Order

Although the query starts with SELECT, its logical
processing order is:

1. FROM: Access Employee using alias e1.
2. JOIN: Access Employee again using alias e2.
3. ON: Match managers with their direct reports.
4. GROUP BY: Group records by manager ID.
5. COUNT(): Calculate the direct report count.
6. HAVING: Retain groups having at least five reports.
7. SELECT: Retrieve qualifying manager names.

The database optimizer may choose a different physical
execution strategy while preserving the logical result.

## Complexity Analysis

Let:

- N = Total number of employees.
- R = Number of employees having a matching manager.
- M = Number of distinct managers.
- Q = Number of qualifying managers.

Since each employee has at most one direct manager
and manager IDs are unique:

R <= N

The SELF JOIN produces at most N matching rows.

### Nested Loop Join Without Indexes

If every employee is compared with every other
employee:

- Join Time Complexity: O(N^2)
- Expected hash-based grouping: O(R)
- Grouping Space Complexity: O(M)

This represents a possible inefficient execution plan.

### Indexed Nested Loop Join

The primary key index on Employee.id may allow
efficient lookup of an employee's manager.

Assuming B-tree lookups:

- Join Time Complexity: O(N log(N + 1))
- Expected hash-based grouping: O(R)
- Grouping Space Complexity: O(M)

The optimizer may choose a different join order
depending on available indexes.

### Hash Join and Hash Aggregation

Assuming efficient hash-based matching and grouping:

- Expected Join Time Complexity: O(N)
- Expected Aggregation Time Complexity: O(R)
- Auxiliary Space Complexity: O(N + M)

Since R <= N, the overall expected time is O(N)
under these assumptions.

### Pre-Aggregation Approach

Aggregate employee records by managerId first.

Assuming hash-based aggregation:

- Aggregation: O(N) expected
- Aggregation Space: O(M)

After filtering, Q managers remain.

If their details are retrieved through primary
key index lookups:

- Manager lookup cost: O(Q log(N + 1))

Overall expected time under this strategy:

O(N + Q log(N + 1))

Actual complexity depends on indexes, aggregation
strategies, memory, sorting and database execution plans.

## Performance Considerations

### 1. Primary Key Index

Employee.id is the primary key.

An index on this column can support efficient
retrieval of manager details.

### 2. Index on managerId

An additional index may help queries that retrieve
or count employees reporting to a particular manager.

```sql
CREATE INDEX idx_employee_manager
ON Employee(managerId);
```

This index can also support certain grouping
and correlated subquery execution strategies.

The index must not be UNIQUE because multiple
employees can report to the same manager.

### 3. Aggregate Before Joining

Instead of joining every employee with their manager,
we can first calculate direct report counts.

Only qualifying manager IDs then need to be joined
with the Employee table.

This may reduce intermediate processing.

### 4. Avoid Unnecessary DISTINCT

Employee IDs are unique.

The INNER JOIN matches each reporting employee
to at most one manager.

DISTINCT is not required for counting direct reports.

### 5. Inspect the Execution Plan

```sql
explain
select e1.name
from Employee e1
join Employee e2
on e1.id = e2.managerId
group by e1.id, e1.name
having count(*) >= 5;
```

EXPLAIN helps inspect:

- Join order.
- Index utilization.
- Estimated rows processed.
- Table scans.
- Temporary tables.
- Aggregation strategies.

Additional indexes are not necessary for submitting
the LeetCode solution itself.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Manager has 4 direct reports | Exclude |
| Manager has exactly 5 direct reports | Include |
| Manager has more than 5 direct reports | Include |
| Employee has no manager | Does not count as a direct report |
| Top-level manager has 5 reports | Include |
| Manager has no direct reports | Exclude |
| Multiple managers have the same name | Evaluate independently |
| Reports belong to different departments | Count normally |
| Manager has many indirect reports but fewer than 5 direct reports | Exclude |
| No manager qualifies | Empty result |
| Employee table is empty | Empty result |
| Every employee has NULL managerId | Empty result |

## Interview Follow-up Questions

### 1. Why did you use SELF JOIN?

Both employees and managers are stored in the
same Employee table.

SELF JOIN allows us to connect each reporting
employee with their corresponding manager.

### 2. Why do you use INNER JOIN?

Only employees having matching managers are
relevant to calculating direct report counts.

Managers with zero reports cannot satisfy the
minimum count requirement.

### 3. Why is GROUP BY necessary?

A manager can have multiple direct reports.

GROUP BY combines those reporting employees
into a single manager-specific group.

### 4. Why use HAVING instead of WHERE?

The filtering condition depends on COUNT(),
which is an aggregate function.

HAVING filters groups after aggregation.

### 5. Can COUNT(*) replace COUNT(e2.managerId)?

Yes.

Every matching e2.managerId is non-NULL because
it matches a valid primary key value.

Both expressions count the joined direct reports.

### 6. Why not use COUNT(DISTINCT managerId)?

Each group contains only one distinct managerId.

Therefore, COUNT(DISTINCT managerId) would return
one rather than the number of reporting employees.

### 7. Why should we group by manager ID instead of name?

Manager IDs uniquely identify managers.

Different managers may have identical names.

Grouping by name alone could combine unrelated
employees into the same group.

### 8. What happens when managerId is NULL?

The equality comparison with e1.id does not
evaluate to TRUE.

Therefore, the employee does not produce
a matching row as a direct report.

### 9. Can an employee with NULL managerId qualify
as a manager?

Yes.

Their own managerId does not determine how many
employees report to them.

Other employees may reference their ID.

### 10. Can this problem be solved without a SELF JOIN?

Yes.

We can aggregate manager IDs in a subquery
and use IN to retrieve qualifying manager names.

A correlated subquery is another alternative.

### 11. Why does the original query work even though
e1.name is not included in GROUP BY?

The joining condition connects e2.managerId
with the primary key e1.id.

The primary key uniquely determines e1.name.

MySQL can recognize this functional dependency.

For portability, explicitly grouping by
e1.id and e1.name is recommended.

### 12. Is SELF JOIN always more efficient than a subquery?

No.

Performance depends on the database optimizer,
indexes, join order, aggregation strategy and
the distribution of records.

### 13. What is a self-referencing foreign key?

A foreign key that references a key within the
same table.

For example:

```sql
FOREIGN KEY (managerId) REFERENCES Employee(id)
```

It is useful for representing hierarchical
relationships such as employee-manager structures.

### 14. How would you retrieve the number of direct reports
along with each manager's name?

```sql
select e1.name,
       count(*) as direct_reports
from Employee e1
join Employee e2
on e1.id = e2.managerId
group by e1.id, e1.name
having count(*) >= 5;
```

The COUNT() expression is included in SELECT
to display the calculated number of direct reports.

### 15. How would you retrieve every employee and their
direct report count, including zero?

```sql
select e1.id,
       e1.name,
       count(e2.id) as direct_reports
from Employee e1
left join Employee e2
on e1.id = e2.managerId
group by e1.id, e1.name;
```

LEFT JOIN preserves employees without direct reports.

COUNT(e2.id) returns zero for unmatched employees.

Using COUNT(*) would incorrectly return one for
employees with no matching reports.

### 16. How would you find managers having exactly
five direct reports?

Replace the HAVING condition with:

```sql
having count(*) = 5
```

### 17. How would you retrieve the manager with the
highest number of direct reports?

```sql
select e1.id,
       e1.name,
       count(*) as direct_reports
from Employee e1
join Employee e2
on e1.id = e2.managerId
group by e1.id, e1.name
order by direct_reports desc, e1.id
limit 1;
```

ORDER BY sorts managers according to their report counts.

LIMIT 1 retrieves the first manager.

The additional ID ordering provides deterministic
selection when multiple managers have equal counts.

If every tied manager must be returned, a ranking
function such as DENSE_RANK() can be used instead.

### 18. How would you count direct and indirect reports?

A recursive CTE can traverse multiple levels
of the organizational hierarchy.

```sql
with recursive hierarchy as (
    select managerId as manager_id,
           id as employee_id
    from Employee
    where managerId is not null

    union all

    select h.manager_id,
           e.id
    from hierarchy h
    join Employee e
    on e.managerId = h.employee_id
)
select manager_id,
       count(distinct employee_id) as total_reports
from hierarchy
group by manager_id;
```

This recursively discovers employees below
each manager.

Unlike the original problem, it includes employees
from multiple levels of the hierarchy.

This example assumes an acyclic organizational
hierarchy.

Production implementations must also consider
cycle detection and recursion depth limits.

## Key Takeaways

- SELF JOIN relates different rows of the same table.
- Table aliases distinguish logical table references.
- Managers and employees can belong to the same table.
- Self-referencing relationships represent hierarchies.
- Direct reports and indirect reports are different.
- INNER JOIN retrieves matching records.
- LEFT JOIN preserves unmatched records.
- GROUP BY aggregates rows according to grouping keys.
- HAVING filters aggregated groups.
- WHERE filters individual rows before aggregation.
- COUNT(*) counts all rows.
- COUNT(column) ignores NULL values.
- COUNT(DISTINCT column) counts unique non-NULL values.
- Manager IDs should be used instead of manager names
  when uniquely identifying groups.
- Functional dependencies can influence GROUP BY behavior.
- ONLY_FULL_GROUP_BY helps prevent ambiguous aggregation.
- Subqueries and CTEs can provide alternative solutions.
- Pre-aggregation can reduce intermediate join processing.
- Indexes on relationship columns can improve performance.
- Recursive CTEs can traverse organizational hierarchies.
- Boundary conditions such as >= 5 must be handled carefully.
- SQL performance depends on the physical execution plan.
