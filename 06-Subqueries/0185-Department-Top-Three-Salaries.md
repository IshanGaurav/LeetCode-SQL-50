# 185. Department Top Three Salaries

## Problem Link

[LeetCode - Department Top Three Salaries](https://leetcode.com/problems/department-top-three-salaries/)

**Difficulty:** Hard

**SQL Concepts:** DENSE_RANK(), RANK(), ROW_NUMBER(), Window Functions, PARTITION BY, OVER(), Top-N Per Group, INNER JOIN, LEFT JOIN, Derived Tables, CTEs, Correlated Subqueries, COUNT(DISTINCT), Ranking, Tie Handling, Primary Keys, Foreign Keys, Composite Indexes, Query Optimization

## Problem Understanding

We are given two tables.

### Employee

| Column       | Data Type |
|--------------|-----------|
| id           | int       |
| name         | varchar   |
| salary       | int       |
| departmentId | int       |

- id is the primary key.
- departmentId references Department.id.
- Each record represents an employee.

### Department

| Column | Data Type |
|--------|-----------|
| id     | int       |
| name   | varchar   |

- id is the primary key.
- Each record represents a department.

We need to retrieve employees earning one of the
three highest distinct salaries in their department.

The required output contains:

- Department
- Employee
- Salary

Multiple employees earning the same qualifying
salary must all be included.

A department with fewer than three distinct salary
levels should return all its employees.

The result can be returned in any order.

## Database Relationships

```mermaid
erDiagram
    Department ||--o{ Employee : contains

    Department {
        int id PK
        varchar name
    }

    Employee {
        int id PK
        varchar name
        int salary
        int departmentId FK
    }
```

Department and Employee have a one-to-many relationship.

One department can contain multiple employees.

Each employee references a department.

## Intuition

At first glance, the problem appears to require
finding the three highest-paid employees.

However, the actual requirement is different.

We need employees belonging to the three highest
distinct salary levels.

Consider a department containing:

| Employee | Salary |
|----------|--------|
| Amit     | 100000 |
| Rahul    | 100000 |
| Priya    | 90000  |
| Neha     | 80000  |
| Karan    | 80000  |
| Riya     | 70000  |

The distinct salary levels are:

100000, 90000, 80000, 70000

The top three distinct levels are:

100000, 90000, 80000

Therefore, five employees qualify:

Amit, Rahul, Priya, Neha and Karan.

Returning only three employees would be incorrect.

We need a ranking function that:

1. Gives identical salaries the same rank.
2. Does not skip ranks following tied values.
3. Restarts ranking independently for every department.

DENSE_RANK() satisfies all three requirements.

```sql
dense_rank() over (
    partition by departmentId
    order by salary desc
)
```

After ranking employees, retain those whose ranks
are less than or equal to three.

Finally, retrieve the corresponding department names.

## Observations

- Ranking must happen independently per department.
- Department ID is the authoritative department identity.
- Department names are not explicitly guaranteed unique.
- The highest salary must receive rank 1.
- Equal salaries must receive equal ranks.
- Ranking must not skip distinct salary levels.
- DENSE_RANK() is appropriate for this requirement.
- ROW_NUMBER() would assign separate positions to ties.
- RANK() may introduce gaps after tied salaries.
- The result can contain more than three employees per department.
- Departments with fewer than three salary levels return all employees.
- PARTITION BY creates independent ranking groups.
- ORDER BY salary DESC determines salary ranking.
- Employee names must not be included in the ranking
  expression because they would break salary ties.
- Window functions preserve individual employee records.
- GROUP BY salary alone would collapse employee-level details.
- A derived table or CTE is needed to filter window results.
- INNER JOIN retrieves employees with matching departments.
- DISTINCT is unnecessary.
- A final ORDER BY is optional.
- The original query is correct when department names uniquely
  identify departments and all employee references are valid.
- Partitioning by department ID is more robust.

## Approach

1. Access Employee using alias e.
2. Join Department using alias d.
3. Match e.departmentId with d.id.
4. Partition employees by their department ID.
5. Sort salaries in descending order inside each partition.
6. Calculate DENSE_RANK() for every employee.
7. Store the ranked records in a derived table.
8. Filter records whose rank is at most three.
9. Return department name, employee name and salary.

## Dry Run

### Custom Example: Department

| id | name  |
|----|-------|
| 1  | IT    |
| 2  | Sales |
| 3  | HR    |

### Employee

| id | name   | salary | departmentId |
|----|--------|--------|--------------|
| 1  | Amit   | 100000 | 1            |
| 2  | Rahul  | 100000 | 1            |
| 3  | Priya  | 90000  | 1            |
| 4  | Neha   | 80000  | 1            |
| 5  | Karan  | 80000  | 1            |
| 6  | Riya   | 70000  | 1            |
| 7  | Arjun  | 95000  | 2            |
| 8  | Sneha  | 85000  | 2            |
| 9  | Raj    | 85000  | 2            |
| 10 | Anjali | 75000  | 2            |
| 11 | Dev    | 65000  | 2            |
| 12 | Meera  | 60000  | 3            |
| 13 | Vikram | 50000  | 3            |

### Step 1: Join Employee and Department

```sql
from Employee e
join Department d
on e.departmentId = d.id
```

The join attaches the corresponding department
name to each employee.

### Step 2: Partition Employees

```sql
partition by d.id
```

Three independent partitions are created:

- IT
- Sales
- HR

Employees from different departments do not
compete for the same salary ranks.

### Step 3: Order Salaries Within Each Partition

```sql
order by e.salary desc
```

The highest salary appears first inside
each department's logical ordering.

### Step 4: Apply DENSE_RANK()

```sql
dense_rank() over (
    partition by d.id
    order by e.salary desc
)
```

Intermediate result:

| Department | Employee | Salary | ranks |
|------------|----------|--------|-------|
| IT         | Amit     | 100000 | 1     |
| IT         | Rahul    | 100000 | 1     |
| IT         | Priya    | 90000  | 2     |
| IT         | Neha     | 80000  | 3     |
| IT         | Karan    | 80000  | 3     |
| IT         | Riya     | 70000  | 4     |
| Sales      | Arjun    | 95000  | 1     |
| Sales      | Sneha    | 85000  | 2     |
| Sales      | Raj      | 85000  | 2     |
| Sales      | Anjali   | 75000  | 3     |
| Sales      | Dev      | 65000  | 4     |
| HR         | Meera    | 60000  | 1     |
| HR         | Vikram   | 50000  | 2     |

Notice that ranking restarts from 1
for each department.

Equal salaries receive equal ranks.

Ranks increase only when the salary changes.

### Step 5: Filter the Ranked Records

```sql
where ranks <= 3
```

Riya and Dev have rank 4.

They are excluded.

Every employee with rank 1, 2 or 3 remains.

### Final Output

| Department | Employee | Salary |
|------------|----------|--------|
| IT         | Amit     | 100000 |
| IT         | Rahul    | 100000 |
| IT         | Priya    | 90000  |
| IT         | Neha     | 80000  |
| IT         | Karan    | 80000  |
| Sales      | Arjun    | 95000  |
| Sales      | Sneha    | 85000  |
| Sales      | Raj      | 85000  |
| Sales      | Anjali   | 75000  |
| HR         | Meera    | 60000  |
| HR         | Vikram   | 50000  |

Total qualifying employees: 11

The IT department returns five employees,
Sales returns four and HR returns two.

This demonstrates why the problem does not
necessarily return exactly three employees
from each department.

## Original SQL Solution

```sql
# Write your MySQL query statement below

-- Return the required output columns
select department, employee, salary from

(
    select d.name as department,
           e.name as employee,
           e.salary as salary,

           -- Rank salaries independently by department name
           dense_rank() over(
               partition by d.name
               order by e.salary desc
           ) as ranks

    from employee e
    left join department d
    on e.departmentId =d.id

) temp

-- Retain the top three distinct salary levels
where ranks <=3
```

The original algorithm has been preserved.

The choice of DENSE_RANK() is correct.

Partitioning by department name assumes department
names are unique, which the schema does not
explicitly guarantee.

Use department ID instead for robust correctness.

## Recommended SQL Solution

```sql
SELECT Department,
       Employee,
       Salary
FROM (
    SELECT d.name AS Department,
           e.name AS Employee,
           e.salary AS Salary,

           -- Rank distinct salaries within each department
           DENSE_RANK() OVER (
               PARTITION BY d.id
               ORDER BY e.salary DESC
           ) AS salary_rank

    FROM Employee e

    INNER JOIN Department d
        ON e.departmentId = d.id

) AS ranked_employees

-- Include every employee in the top three salary levels
WHERE salary_rank <= 3;
```

### Improvements

- Partitions by the unique department identifier.
- Uses INNER JOIN for employees with valid departments.
- Uses descriptive aliases.
- Matches the requested output column names.
- Preserves the original DENSE_RANK() algorithm.

The official table names are Employee and Department.

Exact capitalization is preferable on case-sensitive
MySQL installations.

## Important Concept 1: Window Functions

Window functions perform calculations across
related rows while preserving individual rows.

Consider:

```sql
select departmentId,
       max(salary)
from Employee
group by departmentId;
```

This returns one record per department.

By contrast:

```sql
select name,
       salary,
       max(salary) over (
           partition by departmentId
       ) as department_max
from Employee;
```

This preserves every employee and attaches
the department's maximum salary.

Window functions are particularly useful for:

- Ranking.
- Running totals.
- Moving averages.
- Previous-row and next-row comparisons.
- Department-level statistics.
- Top-N queries.
- Analytical reporting.

## Important Concept 2: OVER()

The OVER() clause specifies the window
over which a function operates.

General syntax:

```sql
function_name() over (
    partition by partition_columns
    order by ordering_columns
)
```

In this problem:

```sql
dense_rank() over (
    partition by d.id
    order by e.salary desc
)
```

PARTITION BY determines the independent groups.

ORDER BY determines the ranking order.

The window ORDER BY does not guarantee
the final display order of the result set.

Use an outer ORDER BY if that is required.

## Important Concept 3: PARTITION BY

PARTITION BY divides the input into independent
logical groups without collapsing their rows.

Consider:

| Department | Employee | Salary |
|------------|----------|--------|
| IT         | Amit     | 100000 |
| IT         | Priya    | 90000  |
| Sales      | Arjun    | 95000  |
| Sales      | Sneha    | 85000  |

Without PARTITION BY:

| Employee | Global Rank |
|----------|-------------|
| Amit     | 1           |
| Arjun    | 2           |
| Priya    | 3           |
| Sneha    | 4           |

With PARTITION BY departmentId:

| Department | Employee | Department Rank |
|------------|----------|-----------------|
| IT         | Amit     | 1               |
| IT         | Priya    | 2               |
| Sales      | Arjun    | 1               |
| Sales      | Sneha    | 2               |

The problem requires department-level ranking,
not company-wide ranking.

## Important Concept 4: ROW_NUMBER()

ROW_NUMBER() assigns a distinct sequential
position to each record.

```sql
row_number() over (
    partition by departmentId
    order by salary desc
)
```

Consider the salary sequence:

100000, 100000, 90000, 80000, 80000, 70000

ROW_NUMBER() produces:

1, 2, 3, 4, 5, 6

Employees with identical salaries receive
different row numbers.

The ordering within salary ties is unspecified
unless additional tie-breaking columns are supplied.

Filtering ROW_NUMBER() <= 3 returns exactly
three employees when at least three exist.

That does not satisfy the original requirement.

## Important Concept 5: RANK()

RANK() gives identical values the same rank.

However, it introduces gaps after tied values.

```sql
rank() over (
    partition by departmentId
    order by salary desc
)
```

For the same salary sequence:

100000, 100000, 90000, 80000, 80000, 70000

RANK() produces:

1, 1, 3, 4, 4, 6

Two employees occupy the first two positions.

The next salary therefore receives rank 3.

Filtering RANK() <= 3 excludes employees
earning 80000 even though it is the
third-highest distinct salary.

Therefore, RANK() is unsuitable here.

## Important Concept 6: DENSE_RANK()

DENSE_RANK() assigns identical ranks to
identical ordering values.

Unlike RANK(), it does not introduce gaps.

```sql
dense_rank() over (
    partition by departmentId
    order by salary desc
)
```

For the salary sequence:

100000, 100000, 90000, 80000, 80000, 70000

DENSE_RANK() produces:

1, 1, 2, 3, 3, 4

Each distinct salary receives the next
consecutive rank.

Filtering DENSE_RANK() <= 3 preserves
every employee earning one of the three
highest distinct salaries.

This is precisely the original requirement.

## Important Concept 7: Comparison of Ranking Functions

| Employee | Salary | ROW_NUMBER | RANK | DENSE_RANK |
|----------|--------|------------|------|------------|
| Amit     | 100000 | 1          | 1    | 1          |
| Rahul    | 100000 | 2          | 1    | 1          |
| Priya    | 90000  | 3          | 3    | 2          |
| Neha     | 80000  | 4          | 4    | 3          |
| Karan    | 80000  | 5          | 4    | 3          |
| Riya     | 70000  | 6          | 6    | 4          |

ROW_NUMBER assignments among ties are illustrative.

### Choosing the Correct Function

| Requirement | Function |
|-------------|----------|
| Exactly N records | ROW_NUMBER() |
| Competition-style ranking | RANK() |
| Top N distinct value levels | DENSE_RANK() |
| Include everyone tied for first place | RANK() or DENSE_RANK() |
| Unique sequential positions | ROW_NUMBER() |
| Ranking without gaps | DENSE_RANK() |

The distinction between these functions is
one of the most important SQL interview topics.

## Important Concept 8: Why Department ID Is Preferable

Consider the following Department table:

| id | name |
|----|------|
| 1  | IT   |
| 2  | IT   |

The department names are identical.

However, the IDs represent different departments.

Suppose their salaries are:

| departmentId | salary |
|--------------|--------|
| 1            | 100000 |
| 1            | 90000  |
| 1            | 80000  |
| 2            | 60000  |
| 2            | 50000  |
| 2            | 40000  |

Partitioning by d.name combines all six employees
into one logical partition.

The salaries belonging to department 2 receive
ranks 4, 5 and 6.

They are incorrectly excluded.

Partitioning by d.id creates two separate partitions.

Both departments have salary ranks 1, 2 and 3.

Every employee correctly qualifies.

Always distinguish descriptive attributes from
stable entity identifiers.

## Important Concept 9: Ranking Before Filtering

The following query is invalid in MySQL:

```sql
select name,
       salary,
       dense_rank() over (
           partition by departmentId
           order by salary desc
       ) as salary_rank
from Employee
where salary_rank <= 3;
```

WHERE is evaluated before window-function
results are available at that query level.

The salary_rank alias cannot be used
in this WHERE clause.

The correct approach uses an additional query level.

```sql
select *
from (
    select name,
           salary,
           dense_rank() over (
               partition by departmentId
               order by salary desc
           ) as salary_rank
    from Employee
) as ranked
where salary_rank <= 3;
```

The inner query calculates the ranks.

The outer query filters the calculated results.

Some database systems support QUALIFY for this
purpose, but MySQL does not provide that clause.

## Important Concept 10: GROUP BY vs PARTITION BY

Consider:

```sql
select departmentId,
       salary
from Employee
group by departmentId, salary;
```

This returns distinct department-salary combinations.

However, multiple employees earning the same
salary are collapsed into one group.

The original problem requires every qualifying
employee's individual record.

Window functions retain these details.

Alternatively, we can first identify qualifying
salary levels and then join them back to Employee.

## Important Concept 11: INNER JOIN vs LEFT JOIN

The original solution uses:

```sql
left join Department d
on e.departmentId = d.id
```

LEFT JOIN preserves employees without
matching department records.

Their department attributes become NULL.

For the intended problem, we want employees
belonging to actual departments.

INNER JOIN expresses that requirement directly.

```sql
inner join Department d
on e.departmentId = d.id
```

For employees with valid, non-NULL department
references, both joins produce the same matches.

## Important Concept 12: Do Not Break Salary Ties

The following ranking expression changes
the meaning of the required ranks:

```sql
dense_rank() over (
    partition by departmentId
    order by salary desc, name asc
)
```

DENSE_RANK compares the complete ORDER BY tuple.

Two employees with the same salary but different
names would receive different ranks.

For example:

| Employee | Salary |
|----------|--------|
| Amit     | 100000 |
| Rahul    | 100000 |
| Priya    | 90000  |

Ranking by salary and name produces:

1, 2, 3

Ranking by salary alone produces:

1, 1, 2

If alphabetical display order is desired,
apply it in the final outer ORDER BY instead.

## Alternative Approach 1: Common Table Expression

```sql
with ranked_employees as (
    select d.name as Department,
           e.name as Employee,
           e.salary as Salary,

           dense_rank() over (
               partition by d.id
               order by e.salary desc
           ) as salary_rank

    from Employee e
    join Department d
    on e.departmentId = d.id
)
select Department,
       Employee,
       Salary
from ranked_employees
where salary_rank <= 3;
```

The CTE separates ranking from filtering.

It is logically equivalent to the recommended
derived-table solution.

This requires MySQL 8.0 or later.

## Alternative Approach 2: Rank Before Joining

```sql
with ranked_employees as (
    select name,
           salary,
           departmentId,

           dense_rank() over (
               partition by departmentId
               order by salary desc
           ) as salary_rank

    from Employee
    where salary is not null
)
select d.name as Department,
       e.name as Employee,
       e.salary as Salary
from ranked_employees e
join Department d
on e.departmentId = d.id
where e.salary_rank <= 3;
```

Department names are not required to calculate
salary ranks.

We can rank employees using departmentId first
and retrieve descriptive department information later.

This can reduce the width of the records being
processed by the window calculation.

The explicit salary check prevents unknown salaries
from being interpreted as actual salary levels
in a nullable production schema.

Actual performance depends on the optimizer.

## Alternative Approach 3: Correlated Subquery

```sql
select d.name as Department,
       e1.name as Employee,
       e1.salary as Salary
from Employee e1
join Department d
on e1.departmentId = d.id

where e1.salary is not null
and (
    select count(distinct e2.salary)
    from Employee e2
    where e2.departmentId = e1.departmentId
    and e2.salary > e1.salary
) < 3;
```

### Intuition

An employee belongs to the top three distinct
salary levels if fewer than three distinct
salary values in the same department are
greater than their salary.

For salary 100000:

Number of higher distinct salaries = 0

Rank = 1

For salary 90000:

Higher distinct salaries = {100000}

Count = 1

Rank = 2

For salary 80000:

Higher distinct salaries = {100000, 90000}

Count = 2

Rank = 3

For salary 70000:

Higher distinct salaries = {100000, 90000, 80000}

Count = 3

Rank = 4

Therefore:

Dense Rank = Number of higher distinct values + 1

The condition:

```sql
count(distinct e2.salary) < 3
```

is equivalent to selecting dense ranks
less than or equal to three for non-NULL salaries.

### Why COUNT(DISTINCT) Is Essential

Suppose two employees earn 100000.

An employee earning 90000 has two employees
earning more than them, but only one
distinct higher salary level.

COUNT(*) would count both employees separately.

COUNT(DISTINCT salary) correctly counts
the higher salary level once.

This approach works without window functions
and is useful for MySQL 5.7 environments.

## Alternative Approach 4: SELF JOIN

```sql
select d.name as Department,
       e1.name as Employee,
       e1.salary as Salary
from Employee e1

join Department d
on e1.departmentId = d.id

left join Employee e2
on e1.departmentId = e2.departmentId
and e2.salary > e1.salary

where e1.salary is not null

group by e1.id,
         d.name,
         e1.name,
         e1.salary

having count(distinct e2.salary) < 3;
```

### Intuition

For every employee, join all employees
in the same department earning more.

Then count the distinct higher salaries.

LEFT JOIN preserves employees for whom
no higher salary exists.

Those employees receive a count of zero
and correctly qualify.

The e1.id grouping key preserves each
employee's individual identity.

Grouping only by salary could combine
different employees.

### Limitation

The non-equi self join can generate a large
number of intermediate matched rows.

For a department containing N employees,
the number of potential employee comparisons
can be quadratic.

The window-function solution is generally
more direct.

## Alternative Approach 5: Rank Distinct Salaries First

```sql
with distinct_salaries as (
    select distinct departmentId,
                    salary
    from Employee
    where salary is not null
),
ranked_salaries as (
    select departmentId,
           salary,

           row_number() over (
               partition by departmentId
               order by salary desc
           ) as salary_rank

    from distinct_salaries
)
select d.name as Department,
       e.name as Employee,
       e.salary as Salary
from Employee e

join ranked_salaries r
on e.departmentId = r.departmentId
and e.salary = r.salary

join Department d
on e.departmentId = d.id

where r.salary_rank <= 3;
```

### Why ROW_NUMBER Works Here

ROW_NUMBER() is incorrect when applied
directly to raw employee records.

However, distinct_salaries contains only
one record per department-salary combination.

There are no repeated salary values
within a department at this stage.

Consequently, ROW_NUMBER() assigns consecutive
positions to distinct salary levels.

The final join retrieves every employee
earning one of those qualifying salaries.

This illustrates an important principle:

The correctness of a ranking function depends
on the granularity of its input.

## Alternative Approach 6: Join Against Top Salary Levels

For a single department, retrieving the three
highest distinct salaries is straightforward:

```sql
select distinct salary
from Employee
where departmentId = 1
and salary is not null
order by salary desc
limit 3;
```

To solve the complete problem, this operation
must be performed independently for every department.

A global LIMIT 3 would not work.

MySQL window functions provide a clean way
to express this per-department requirement,
as demonstrated in Alternative Approach 5.

## Comparison of Approaches

| Approach | Main Advantage | Limitation |
|----------|----------------|------------|
| DENSE_RANK + derived table | Direct and concise | Requires window functions |
| DENSE_RANK + CTE | Clear separation of stages | Requires MySQL 8.0+ |
| Rank before joining | Avoids ranking descriptive columns | Additional query stage |
| Correlated COUNT(DISTINCT) | Works without window functions | Repeated lookups may be expensive |
| SELF JOIN + HAVING | Demonstrates relational ranking | Potentially large join result |
| Rank distinct salaries first | Smaller ranking input when ties are common | Requires joining back to employees |

The DENSE_RANK() approach is recommended
for the original problem.

The correlated subquery is an especially
valuable alternative for interviews because
it reveals the mathematical definition
of dense ranking.

## Common Incorrect Approaches

### 1. Global LIMIT 3

```sql
select name, salary
from Employee
order by salary desc
limit 3;
```

Returns the three highest-paid employees
across the company.

The requirement is per department.

### 2. ROW_NUMBER() on Employee Records

```sql
row_number() over (
    partition by departmentId
    order by salary desc
)
```

Assigns different positions to equal salaries.

Some qualifying tied employees would be excluded.

### 3. RANK() Instead of DENSE_RANK()

RANK() introduces gaps after ties.

The third-highest distinct salary can receive
rank 4 or higher.

### 4. Omitting PARTITION BY

This calculates a global company-wide ranking.

Each department needs an independent ranking.

### 5. Partitioning by Employee Name

Employees should be grouped by department,
not by their own identity or name.

### 6. Partitioning by Department Name

Department names are not explicitly guaranteed
to be unique.

Use departmentId or Department.id instead.

### 7. Ordering Salaries in Ascending Order

```sql
order by salary asc
```

Ranks the lowest salary first.

Use DESC.

### 8. Filtering Using ranks < 3

This retains only the top two distinct levels.

Use:

```sql
where ranks <= 3
```

### 9. Filtering Window Functions Directly in WHERE

Window results are unavailable in WHERE
at the same query level in MySQL.

Use a derived table or CTE.

### 10. Adding Employee ID to DENSE_RANK Ordering

```sql
order by salary desc, id asc
```

Makes equal salaries with different IDs
different ranking tuples.

This destroys the required salary ties.

### 11. COUNT(*) Instead of COUNT(DISTINCT)

In the correlated approach, counting employees
rather than distinct higher salaries produces
incorrect rankings when salary ties exist.

### 12. Using MAX(salary) Alone

MAX identifies only the highest salary level.

It does not retrieve the second and third levels.

### 13. Using DISTINCT on Salary Without Joining Back

This identifies qualifying salary values
but loses the individual employee names.

Every qualifying employee must be returned.

### 14. Using GROUP BY departmentId

Collapses each department into one group.

The output requires multiple employees per department.

### 15. Using >= in the Higher-Salary Comparison

```sql
e2.salary >= e1.salary
```

Includes the current salary level.

The correlated ranking formula counts only
strictly greater distinct salary values.

Use >.

## Logical Query Execution Order

### Inner Query

1. FROM: Access Employee.
2. JOIN: Match Department records.
3. WHERE: Apply any intended input restrictions.
4. Window calculation: Partition and rank employees.
5. SELECT: Return employee details and calculated rank.

### Outer Query

1. FROM: Access the ranked employee relation.
2. WHERE: Retain salary ranks 1 through 3.
3. SELECT: Return the required output columns.

Window-function ordering is distinct from
final result-set ordering.

The database optimizer determines the
actual physical execution strategy.

## Mathematical Proof of Correctness

Let a department d contain a set of employees E(d).

Let its distinct non-NULL salary values be:

s1 > s2 > s3 > ... > sk

For an employee earning salary si:

Exactly i - 1 distinct salary levels are greater.

DENSE_RANK() assigns that employee rank i.

This holds because:

- Employees with equal salaries receive equal ranks.
- A new distinct salary increases the rank by one.
- Ranking starts at one for each department.

The outer predicate retains an employee if:

i <= 3

This is equivalent to requiring the employee's salary
to belong to the first three distinct salary levels.

If the department contains fewer than three levels,
every salary receives a rank below or equal to three.

All employees sharing a qualifying salary receive
the same qualifying rank and are preserved.

Because PARTITION BY uses the unique department ID,
employees from different departments cannot
affect each other's ranks.

Therefore, the recommended solution retrieves
exactly the employees satisfying the requirement.

## Mathematical Relationship With Correlated Ranking

For employee e, define:

H(e) = Number of distinct salaries in the same
       department strictly greater than e.salary.

Then:

DenseRank(e) = H(e) + 1

Therefore:

DenseRank(e) <= 3

is equivalent to:

H(e) + 1 <= 3

which is equivalent to:

H(e) < 3

This explains the correlated COUNT(DISTINCT)
solution without using window functions.

## Complexity Analysis

Let:

- N = Total number of employees.
- D = Number of departments.
- n_i = Number of employees in department i.
- S = Number of distinct department-salary pairs.
- R = Number of qualifying employee records.

The sum of all n_i equals N.

### DENSE_RANK Approach

Under an efficient indexed or hash-based join,
joining employees with departments can require
approximately O(N + D) processing.

Ranking requires employees to be ordered by
department and descending salary.

A comparison-based sorting strategy may require:

O(N log N)

Alternatively, independent partition sorts
can be expressed as:

Sum of O(n_i log n_i) over all departments.

Once the required ordering is available,
dense ranking can be performed in O(N) work.

Filtering ranks requires another O(N) pass.

Illustrative total time complexity:

O(D + N log N)

If ordered input can be obtained efficiently,
the sorting cost may be reduced.

### Auxiliary Space

Dense ranking itself needs only the previous
salary and the current rank when processing
an already ordered partition.

Conceptual ranking state: O(1)

Database sorting, materialization and window
buffering may require O(N) additional storage.

### Correlated Subquery Approach

A naive implementation can compare every
employee with employees in the same department.

Possible comparison cost:

Sum of O(n_i²) across departments.

If all employees belong to one department:

Worst case: O(N²)

Distinct-value counting may introduce additional
aggregation or sorting costs.

Indexes and optimizer transformations may reduce
the actual work.

### SELF JOIN Approach

The number of intermediate matching employee
pairs can be quadratic in a large department.

Potential intermediate result size:

O(N²)

This makes the window-function solution
particularly attractive for large datasets.

### Distinct Salary Ranking Approach

First reduce the ranking input from N employees
to S distinct department-salary combinations.

Possible ranking cost:

O(S log S)

The initial deduplication and final join
must also be considered.

When salary ties are common, S can be
substantially smaller than N.

### Important Clarification

SQL execution complexity is implementation-dependent.

Actual performance depends on:

- Index availability.
- Department sizes.
- Salary distributions.
- Join algorithms.
- Sorting strategies.
- Window-function implementation.
- Materialization.
- Available database memory.

The estimates above describe illustrative
execution strategies, not guaranteed plans.

## Performance Considerations

### 1. Existing Primary Keys

Employee.id and Department.id identify
their respective records uniquely.

Department.id supports efficient department lookups.

### 2. Composite Salary Index

A possible production index is:

```sql
create index idx_employee_department_salary
on Employee(departmentId, salary desc);
```

This index aligns with the desired department
partitioning and descending salary order.

It may also support the correlated subquery's
department equality and salary-range conditions.

However, the presence of this index does not
guarantee that MySQL will avoid all sorting
during window execution.

### 3. Leftmost Prefix Principle

The composite index begins with departmentId.

It naturally supports department-specific lookups.

A salary-only index is less directly aligned
with independent department ranking.

### 4. Rank Narrower Records

Ranking employee IDs, salaries and department IDs
before joining descriptive department information
may reduce intermediate record width.

The optimizer may perform equivalent transformations.

### 5. Avoid Unnecessary DISTINCT

DENSE_RANK handles ties directly.

There is no need to remove repeated salaries
from the final employee result.

Deduplicating before ranking is useful only
when explicitly using the distinct-salary
approach and joining employees back afterward.

### 6. Use EXPLAIN

```sql
explain
select Department, Employee, Salary
from (
    select d.name as Department,
           e.name as Employee,
           e.salary as Salary,

           dense_rank() over (
               partition by d.id
               order by e.salary desc
           ) as salary_rank

    from Employee e
    join Department d
    on e.departmentId = d.id
) as ranked
where salary_rank <= 3;
```

Inspect:

- Join order.
- Index usage.
- Estimated rows examined.
- Window processing.
- Sorting.
- Intermediate materialization.

EXPLAIN ANALYZE can provide actual execution
statistics on supported MySQL versions.

No additional indexes or schema modifications
are required for the LeetCode solution.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| One employee in a department | Include |
| Two distinct salaries | Include both salary levels |
| Exactly three distinct salaries | Include every employee |
| Four or more distinct salaries | Exclude ranks above three |
| Several employees share highest salary | Include all |
| Several employees share third salary | Include all |
| Every employee earns the same salary | All receive rank 1 |
| Different departments share salaries | Rank independently |
| Different departments share names | Partition by department ID |
| Department has no employees | No output for that department |
| Employee names are repeated | Preserve employee identities |
| Non-consecutive department IDs | Process normally |
| Input records are unordered | Window ordering handles them |
| Empty Employee table | Empty result |
| NULL salary in a nullable schema | Define eligibility explicitly |
| Missing department reference | INNER JOIN excludes unmatched record |

For nullable production salary columns, an
explicit salary IS NOT NULL predicate can
prevent unknown salaries from becoming
a qualifying rank.

## Connection With DSA and Competitive Programming

The same problem can be solved using:

- Hash maps.
- Sorting.
- Distinct-value counting.
- Custom comparators.
- Top-K data structures.

## C++ Approach 1: Grouping and Dense Ranking

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Employee {
    int id;
    string name;
    long long salary;
    int departmentId;
};

vector<Employee> topThreeSalaries(
    const vector<Employee>& employees
) {
    unordered_map<int, vector<Employee>> groups;

    // Group employees by department identity
    for (const auto& e : employees) {
        groups[e.departmentId].push_back(e);
    }

    vector<Employee> result;

    for (auto& [departmentId, members] : groups) {

        // Sort salaries from highest to lowest
        sort(
            members.begin(),
            members.end(),
            [](const Employee& a, const Employee& b) {
                return a.salary > b.salary;
            }
        );

        int rank = 0;
        optional<long long> previousSalary;

        for (const auto& e : members) {

            // Increase rank only for a new salary
            if (!previousSalary.has_value() ||
                e.salary != previousSalary.value()) {

                rank++;
                previousSalary = e.salary;
            }

            // No subsequent salary can qualify
            if (rank > 3) {
                break;
            }

            result.push_back(e);
        }
    }

    return result;
}
```

### Assumptions

- Employee department references are valid.
- Salaries are available non-NULL integer values.
- C++17 or later is used.
- The result contains employee records rather than
  joined department names.

### Dry Run

IT department:

100000, 100000, 90000, 80000, 80000, 70000

| Salary | New Distinct Value? | Rank | Include? |
|--------|---------------------|------|----------|
| 100000 | Yes                 | 1    | Yes      |
| 100000 | No                  | 1    | Yes      |
| 90000  | Yes                 | 2    | Yes      |
| 80000  | Yes                 | 3    | Yes      |
| 80000  | No                  | 3    | Yes      |
| 70000  | Yes                 | 4    | No       |

The algorithm reproduces DENSE_RANK semantics.

### Complexity

Grouping: Expected O(N)

Sorting: O(N log N) worst-case

Ranking: O(N)

Overall Time Complexity: O(N log N)

Auxiliary Space Complexity: O(N)

Output Space Complexity: O(R)

## C++ Approach 2: Maintain Top Three Distinct Salaries

Because only three distinct salary levels are
required, we do not necessarily need to sort
every employee.

Maintain an ordered set containing at most
three distinct salaries for each department.

```cpp
vector<Employee> topThreeUsingSets(
    const vector<Employee>& employees
) {
    const int k = 3;

    unordered_map<int, set<long long>> topSalaries;

    // Maintain the three highest distinct salaries
    for (const auto& e : employees) {

        auto& salaries = topSalaries[e.departmentId];

        salaries.insert(e.salary);

        if (salaries.size() > k) {
            salaries.erase(salaries.begin());
        }
    }

    vector<Employee> result;

    // Retrieve every employee with a qualifying salary
    for (const auto& e : employees) {

        if (topSalaries[e.departmentId].count(e.salary)) {
            result.push_back(e);
        }
    }

    return result;
}
```

The ordered set automatically eliminates
duplicate salary values.

Whenever its size exceeds three, remove
the smallest salary.

After processing all employees, each department
contains its highest three distinct salaries.

### Complexity

For generalized K:

Time Complexity: Expected O(N log(K + 1))

Auxiliary Space Complexity: O(DK)

For fixed K = 3:

Expected Time Complexity: O(N)

Auxiliary Space Complexity: O(D)

Output storage is excluded from auxiliary space.

This approach illustrates how a specialized
Top-K algorithm can avoid full sorting.

It does not imply that MySQL necessarily
implements DENSE_RANK using this algorithm.

## SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| PARTITION BY departmentId | Hash map of employee groups |
| ORDER BY salary DESC | Descending comparator |
| DENSE_RANK() | Increment rank when salary changes |
| ROW_NUMBER() | Sequential array position |
| RANK() | First position of a tied group |
| WHERE salary_rank <= 3 | Conditional filtering |
| DISTINCT salary | Set of unique salaries |
| COUNT(DISTINCT higher salary) | Count higher unique values |
| INNER JOIN | Lookup department by ID |
| Top-N per group | Independent Top-K processing |

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

Top-N distinct value ranking independently
within each group.

### 2. Why use DENSE_RANK()?

It gives equal salaries equal ranks
without skipping subsequent rank values.

### 3. Why not use ROW_NUMBER()?

ROW_NUMBER assigns a unique position
to each employee, even when salaries are equal.

The problem must preserve every qualifying tie.

### 4. Why not use RANK()?

RANK leaves gaps after ties.

The third-highest distinct salary may
receive a rank greater than three.

### 5. What does PARTITION BY do?

It divides records into independent
window groups while preserving rows.

### 6. Why partition by department ID?

Department ID uniquely identifies a department.

Department names can potentially be repeated.

### 7. What happens without PARTITION BY?

The query ranks employees across the
entire company instead of per department.

### 8. What happens if all employees earn the same salary?

Every employee receives dense rank 1.

All employees qualify.

### 9. Can a department return more than three employees?

Yes.

Multiple employees can share the same
qualifying salary level.

### 10. What happens if a department has only two salaries?

Every employee with one of those
salary levels qualifies.

### 11. Why use a derived table?

MySQL cannot filter a window-function
result in WHERE at the same query level.

The derived table calculates ranks first.

The outer query filters them.

### 12. Can HAVING replace the outer WHERE?

Not directly in MySQL for filtering
window-function results.

Use another query level.

### 13. Does MySQL support QUALIFY?

No.

MySQL requires a CTE or derived table
for this window-result filtering pattern.

### 14. What is the difference between GROUP BY and PARTITION BY?

GROUP BY produces aggregate groups.

Window PARTITION BY preserves individual
records while calculating group-aware values.

### 15. Does DENSE_RANK modify the Employee table?

No.

It calculates a ranking value in the query result.

### 16. Why is the final ORDER BY optional?

The problem permits the result in any order.

The window ORDER BY determines rank calculation,
not necessarily final result ordering.

### 17. How would you display the output in department and salary order?

```sql
order by Department, Salary desc, Employee;
```

Apply this to the final outer query.

### 18. Why not include employee name inside DENSE_RANK ordering?

The ranking would use the complete
salary-name combination.

Employees with equal salaries but different
names could receive different ranks.

### 19. Can this be solved without window functions?

Yes.

Count the distinct salaries greater than
the current employee's salary within the
same department.

Include employees having fewer than three
higher distinct salary values.

### 20. Why use COUNT(DISTINCT salary) in the correlated solution?

The problem counts distinct salary levels,
not individual employees.

### 21. What is the mathematical definition of dense rank here?

Dense rank equals one plus the number
of distinct higher salaries in the department.

### 22. Can ROW_NUMBER ever solve this problem correctly?

Yes.

First remove duplicate department-salary
combinations.

Apply ROW_NUMBER to those distinct salary levels.

Join the qualifying levels back to Employee.

### 23. What is a non-equi join?

A join using a comparison other than
simple equality.

For example:

```sql
e2.salary > e1.salary
```

The self-join alternative uses this pattern.

### 24. Why use LEFT JOIN in the self-join alternative?

The highest-paid employees have no
higher-salary matches.

LEFT JOIN preserves them so their
higher-salary count can be zero.

### 25. What happens if COUNT(*) is used after that LEFT JOIN?

An unmatched employee still produces
one preserved result row.

COUNT(*) would count that row.

COUNT(DISTINCT e2.salary) ignores the
NULL-padded salary and returns zero.

### 26. How would you find the highest salary in every department?

```sql
select departmentId,
       max(salary) as highest_salary
from Employee
group by departmentId;
```

This returns the salary values rather
than the corresponding employee records.

### 27. How would you retrieve every employee with the highest departmental salary?

```sql
with ranked as (
    select *,
           dense_rank() over (
               partition by departmentId
               order by salary desc
           ) as salary_rank
    from Employee
    where salary is not null
)
select *
from ranked
where salary_rank = 1;
```

All first-place salary ties are preserved.

### 28. How would you find the second-highest distinct salary in each department?

Use:

```sql
dense_rank() over (
    partition by departmentId
    order by salary desc
)
```

Then filter salary_rank = 2.

Departments without a second distinct
salary produce no matching records.

### 29. How would you find the third-highest distinct salary?

Filter salary_rank = 3 instead of
salary_rank <= 3.

The latter returns the top three levels.

### 30. How would you find the Nth-highest distinct salary?

Calculate DENSE_RANK and filter:

```sql
where salary_rank = N
```

N represents a supplied positive integer.

### 31. How would you find the top five distinct salary levels?

Change the outer condition to:

```sql
where salary_rank <= 5
```

The remaining ranking logic is unchanged.

### 32. How would you retrieve exactly three employees per department?

Use:

```sql
row_number() over (
    partition by departmentId
    order by salary desc, id asc
)
```

Then retain row numbers 1 through 3.

The employee ID provides deterministic
tie-breaking.

This solves a different requirement.

### 33. How would you retrieve the bottom three distinct salary levels?

Use ascending salary order:

```sql
dense_rank() over (
    partition by departmentId
    order by salary asc
)
```

Filter ranks up to three.

Exclude NULL salaries if they are not
considered valid salary values.

### 34. How would you calculate each employee's salary difference from their departmental maximum?

```sql
select name,
       departmentId,
       salary,

       max(salary) over (
           partition by departmentId
       ) - salary as difference_from_max

from Employee;
```

This attaches a departmental aggregate
to every employee.

### 35. How would you find employees earning above their department average?

```sql
with employee_details as (
    select *,
           avg(salary) over (
               partition by departmentId
           ) as department_average
    from Employee
)
select id, name, salary, departmentId
from employee_details
where salary > department_average;
```

This is another example of calculating
group-level information before filtering
individual records.

### 36. How would you calculate salary rankings across the entire company?

Remove PARTITION BY:

```sql
dense_rank() over (
    order by salary desc
)
```

Every employee belongs to one global
ranking population.

### 37. How would you rank salaries independently by department and job role?

Assume Employee also contains job_role.

```sql
dense_rank() over (
    partition by departmentId, job_role
    order by salary desc
)
```

The complete partition key represents
a department-role combination.

### 38. What is PERCENT_RANK()?

A window function that expresses relative
rank within a partition.

For partitions containing more than one row:

PERCENT_RANK = (RANK - 1) / (Row Count - 1)

It is useful for relative ranking but
does not directly solve the top three
distinct salary levels requirement.

### 39. What is NTILE()?

NTILE(N) divides ordered rows into N
approximately equal-sized buckets.

For example:

```sql
ntile(4) over (
    partition by departmentId
    order by salary desc
)
```

Divides employee records into four buckets.

It is different from dense ranking and
may split employees having equal salaries.

### 40. What index may help this problem?

A composite index on:

(departmentId, salary DESC)

It aligns with departmental salary access,
although the actual window execution plan
must still be examined.

### 41. How would you handle departments with identical names?

Partition using departmentId.

Use the name only for display.

### 42. How would you rank historical salaries?

Store salary history with effective
start and end dates.

Retrieve the salary valid at the requested
point in time for every employee.

Then apply departmental ranking to that
historical employee population.

### 43. Is DENSE_RANK always faster than a correlated subquery?

No.

Performance depends on database version,
indexes, data distribution and execution plans.

DENSE_RANK is generally the clearest
formulation for the intended ranking problem.

### 44. How would you optimize the problem for millions of employees?

Possible techniques include:

- Indexing department and salary.
- Ranking narrower employee records.
- Ranking distinct salary levels first.
- Maintaining department-level summaries.
- Precomputing frequently requested rankings.
- Inspecting execution plans.
- Updating summaries consistently after
  salary or department changes.

## Advanced Extension: Different Top-N Values Per Department

Suppose the organization wants a configurable
number of salary levels per department.

Assume a table:

DepartmentRankingPolicy(department_id, top_n)

```sql
with ranked as (
    select e.id,
           e.name,
           e.salary,
           e.departmentId,

           dense_rank() over (
               partition by e.departmentId
               order by e.salary desc
           ) as salary_rank

    from Employee e
    where e.salary is not null
)
select d.name as Department,
       r.name as Employee,
       r.salary as Salary
from ranked r
join Department d
on r.departmentId = d.id
join DepartmentRankingPolicy p
on r.departmentId = p.department_id
where r.salary_rank <= p.top_n;
```

This separates ranking logic from
configurable departmental business rules.

The policy table should contain one
valid positive Top-N setting per department.

## Advanced Extension: Salary Distribution

The same ranking statistics can be used
to analyze compensation distribution.

```sql
select departmentId,
       name,
       salary,

       dense_rank() over w as dense_salary_rank,

       rank() over w as competition_rank,

       percent_rank() over w as relative_rank,

       cume_dist() over w as cumulative_distribution

from Employee

where salary is not null

window w as (
    partition by departmentId
    order by salary desc
);
```

These functions answer different
analytical questions.

DENSE_RANK identifies distinct salary levels.

RANK identifies competition-style positions.

PERCENT_RANK describes relative rank.

CUME_DIST describes the cumulative fraction
of records at or before the current ordering value.

They should not be treated as interchangeable.

## Production System Design: Employee Compensation Analytics

This section is a hypothetical production
extension, not part of the LeetCode solution.

A compensation-reporting system may need to:

- Retrieve departmental salary rankings.
- Compare salaries across job roles.
- Preserve salary history.
- Generate point-in-time reports.
- Support compensation reviews.
- Restrict sensitive payroll information.
- Maintain consistent salary changes.

### Approach 1: Normalized Employee and Department Schema

```sql
create table Department (
    id bigint primary key,
    name varchar(100) not null
);

create table Employee (
    id bigint primary key,
    name varchar(100) not null,
    departmentId bigint not null,
    salary decimal(15, 2) not null,

    foreign key (departmentId)
        references Department(id),

    check (salary >= 0),

    index idx_department_salary (
        departmentId,
        salary desc
    )
);
```

Using DECIMAL supports exact monetary
precision.

Department IDs remain stable even when
department names change.

This is an illustrative production schema.

### Approach 2: Salary History

```sql
create table EmployeeSalaryHistory (
    employee_id bigint not null,
    salary decimal(15, 2) not null,
    effective_from datetime not null,
    effective_to datetime null,

    primary key (
        employee_id,
        effective_from
    ),

    foreign key (employee_id)
        references Employee(id),

    check (
        effective_to is null
        or effective_to > effective_from
    )
);
```

Each record represents the salary valid
during a particular effective period.

Use half-open effective intervals:

[effective_from, effective_to)

A NULL effective_to can represent
an open-ended current salary record.

The system must prevent overlapping
salary periods for an employee.

The CHECK constraint validates individual
intervals but cannot independently prevent
overlap between different records.

### Approach 3: Point-in-Time Compensation Ranking

First retrieve salaries valid at the
requested report timestamp.

Then rank those salaries by department.

For accurate historical department rankings,
department assignments must also be preserved
historically if employees can transfer.

Using current department assignments together
with historical salaries may produce
incorrect historical reports.

### Approach 4: Precomputed Salary Levels

For frequently requested department-level
reports, maintain distinct salary statistics.

```sql
create table DepartmentSalaryLevel (
    department_id bigint not null,
    salary decimal(15, 2) not null,
    employee_count bigint not null,

    primary key (
        department_id,
        salary
    ),

    check (employee_count > 0)
);
```

Instead of ranking every employee,
rank the distinct salary levels.

Join qualifying salary levels back
to Employee when detailed results are needed.

### Approach 5: Incremental Updates

Suppose an employee's salary changes
from 80000 to 95000.

The system may need to:

1. Update the authoritative salary record.
2. Decrement the previous salary-level count.
3. Remove the old salary level if nobody earns it.
4. Insert or increment the new salary level.
5. Invalidate affected department rankings.
6. Commit the related updates consistently.

Salary changes can affect the rank of
other employees within the department.

A department transfer may affect
rankings in both departments.

### Approach 6: Security and Access Control

Salary information is sensitive.

A production system should enforce:

- Authentication.
- Role-based access control.
- Department-specific authorization.
- Least-privilege database access.
- Appropriate audit logging.
- Encryption in transit and at rest.
- Data minimization.
- Retention and privacy policies.

An employee's salary should not become
accessible merely because a ranking query
can retrieve it.

Authorization should be applied to the
reporting workflow and its intended population.

Filtering the population before ranking can
change the ranks, so the business definition
of authorized reporting must be established.

### Hypothetical Architecture

```mermaid
flowchart TD
    A[Authorized HR Client] --> B[Compensation API]
    B --> C[Authentication and Authorization]
    C --> D[(Employee Database)]
    D --> E[Salary Ranking Service]
    E --> F[Department Compensation Reports]
    D --> G[(Salary History)]
    D --> H[Summary Aggregation]
    H --> I[(Department Salary Levels)]
    I --> E
```

The employee database maintains authoritative
compensation information.

The ranking service calculates authorized
department-level reports.

Summary tables may improve repeated queries.

Historical records support point-in-time reporting.

## Relationship With Previous Problems

### 1341. Movie Rating

Used ORDER BY and LIMIT to select independent
winning entities.

The current problem extends ranking to
multiple independent partitions and
distinct-value levels.

### 602. Friend Requests II

Used aggregated counts to select a maximum.

The tied-winners extension introduced
DENSE_RANK() = 1.

The current problem generalizes this to
the top three distinct ranks per department.

### 1321. Restaurant Growth

Used window functions for rolling aggregation.

The current problem uses window functions
for ranking.

### 585. Investments in 2016

Used COUNT(*) OVER(PARTITION BY ...)
to calculate independent frequencies.

Both problems preserve individual records
while attaching group-level information.

### 626. Exchange Seats

Introduced ROW_NUMBER and neighboring-row
window functions.

The current problem clarifies when
ROW_NUMBER is not the appropriate choice.

### 1204. Last Person to Fit in the Bus

Used ordered window calculations
and filtering in an outer query.

The same query-level separation applies
to ranking functions.

### 1164. Product Price at a Given Date

Introduced latest-record selection per group.

Both problems belong to the broader
family of group-wise selection queries.

### 1731. The Number of Employees Which Report
to Each Employee

Used employee relationships and aggregation.

The current problem uses employee-department
relationships and window ranking.

## Key Takeaways

- Top N records and top N distinct values are different.
- DENSE_RANK is appropriate for distinct salary levels.
- Equal salaries must receive equal ranks.
- RANK introduces gaps after ties.
- ROW_NUMBER assigns unique sequential positions.
- PARTITION BY creates independent ranking populations.
- Department IDs are safer partition keys than names.
- ORDER BY salary DESC ranks highest salaries first.
- Window functions preserve individual records.
- Window-function results require an additional query
  level for filtering in MySQL.
- DENSE_RANK <= 3 preserves all qualifying salary ties.
- A department can return more than three employees.
- Do not add employee identity to the dense-ranking
  ordering expression.
- Dense rank equals one plus the number of distinct
  higher values.
- Correlated COUNT(DISTINCT) can implement dense ranking.
- ROW_NUMBER can rank already-deduplicated salary levels.
- Composite indexes may support department-based ranking.
- Actual SQL execution costs depend on the optimizer.
- Top-K sets offer an efficient DSA alternative.
- Salary history is necessary for historical reporting.
- Historical department assignments may also be required.
- Incremental salary summaries must remain consistent.
- Compensation analytics requires strong access control.

## References

- [LeetCode Problem](https://leetcode.com/problems/department-top-three-salaries/)
- [MySQL Window Function Descriptions](https://dev.mysql.com/doc/refman/8.4/en/window-function-descriptions.html)
- [MySQL Window Function Concepts and Syntax](https://dev.mysql.com/doc/refman/8.4/en/window-functions-usage.html)
- [MySQL Aggregate Functions](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html)
