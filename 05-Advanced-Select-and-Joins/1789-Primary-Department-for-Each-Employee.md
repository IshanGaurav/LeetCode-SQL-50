# 1789. Primary Department for Each Employee

## Problem Link

[LeetCode - Primary Department for Each Employee](https://leetcode.com/problems/primary-department-for-each-employee/)

**Difficulty:** Easy

**SQL Concepts:** UNION, UNION ALL, GROUP BY, HAVING, COUNT(), MAX(), MIN(), CASE WHEN, IF(), COALESCE(), Conditional Aggregation, Functional Dependency, ONLY_FULL_GROUP_BY, Composite Primary Keys, Window Functions, Set Operations, Business Rule Handling

## Problem Understanding

We are given the following table:

### Employee

| Column        | Data Type |
|---------------|-----------|
| employee_id   | int       |
| department_id | int       |
| primary_flag  | varchar   |

- (employee_id, department_id) is the composite primary key.
- An employee may belong to multiple departments.
- primary_flag contains either 'Y' or 'N'.
- 'Y' identifies an employee's primary department.
- 'N' identifies a department not explicitly marked as primary.
- An employee belonging to only one department has
  primary_flag = 'N'.
- An employee belonging to multiple departments must
  designate one primary department.

We need to retrieve the primary department of every
employee.

There are two conditions:

1. If an employee belongs to multiple departments,
   retrieve the department marked 'Y'.

2. If an employee belongs to only one department,
   retrieve that department regardless of the absence
   of a 'Y' flag.

The required output columns are:

- employee_id
- department_id

The result can be returned in any order.

## Intuition

At first glance, it may appear that the following
condition is sufficient:

```sql
where primary_flag = 'Y'
```

However, employees belonging to only one department
have their primary_flag set to 'N'.

Therefore, filtering only records marked 'Y'
would incorrectly exclude those employees.

The problem contains two independent business rules.

### Case 1: Employees With Multiple Departments

An employee belonging to multiple departments
has one explicitly designated primary department.

We can retrieve that record using:

```sql
select employee_id, department_id
from Employee
where primary_flag = 'Y';
```

### Case 2: Employees With Only One Department

An employee belonging to only one department
does not need an explicitly designated primary
department.

Their only department is automatically considered
their primary department.

We can identify such employees using:

```sql
group by employee_id
having count(*) = 1
```

Once these employees are identified, their only
department must be retrieved.

### Combine Both Cases

Both queries return the same output columns:

employee_id and department_id.

Therefore, UNION or UNION ALL can combine
their results.

This produces one primary department for
every employee under the given business rules.

## Observations

- An employee can belong to multiple departments.
- A department can contain multiple employees.
- The table represents a many-to-many relationship.
- Each employee-department combination is unique.
- employee_id alone is not unique.
- department_id alone is not unique.
- Employees with multiple departments have one
  explicitly designated primary department.
- Employees with one department have an 'N' flag.
- Filtering only primary_flag = 'Y' is insufficient.
- Filtering only primary_flag = 'N' is incorrect.
- GROUP BY employee_id creates one group per employee.
- COUNT(*) determines the number of departments
  associated with an employee.
- COUNT(DISTINCT department_id) is unnecessary
  because the composite primary key guarantees
  unique employee-department combinations.
- HAVING COUNT(*) = 1 identifies employees
  belonging to exactly one department.
- MIN(department_id) and MAX(department_id)
  return the same value for a one-row group.
- UNION combines the results of separate queries.
- UNION ALL preserves all rows without deduplication.
- The two cases are mutually exclusive under
  the original problem constraints.
- Therefore, UNION ALL is sufficient.
- ORDER BY is unnecessary.
- No JOIN is required in the original approach.
- Selecting an ungrouped department_id may violate
  ONLY_FULL_GROUP_BY.

## Approach

1. Access the Employee table.
2. Retrieve employees whose primary_flag is 'Y'.
3. Separately group all records by employee_id.
4. Calculate the department count for each employee.
5. Use HAVING COUNT(employee_id) = 1 to retain
   employees belonging to exactly one department.
6. Retrieve their department using MAX(department_id).
7. Combine both result sets using UNION.
8. Return employee_id and department_id.

## Dry Run

### Example Input: Employee

| employee_id | department_id | primary_flag |
|-------------|---------------|--------------|
| 101         | 10            | N            |
| 102         | 10            | N            |
| 102         | 20            | Y            |
| 103         | 30            | N            |
| 104         | 10            | Y            |
| 104         | 20            | N            |
| 104         | 30            | N            |
| 105         | 40            | N            |
| 106         | 20            | N            |
| 106         | 40            | Y            |

There are ten employee-department associations
belonging to six employees.

### Step 1: Identify Explicit Primary Departments

Execute:

```sql
select employee_id, department_id
from Employee
where primary_flag = 'Y';
```

Evaluate the flag of every record.

Only records explicitly marked 'Y' are retained.

### First Result Set

| employee_id | department_id |
|-------------|---------------|
| 102         | 20            |
| 104         | 10            |
| 106         | 40            |

Employees 101, 103 and 105 are missing because
their only departments have an 'N' flag.

### Step 2: Group All Records by Employee

```sql
group by employee_id
```

The original records are divided into
six employee-level groups.

| employee_id | Departments |
|-------------|-------------|
| 101         | 10          |
| 102         | 10, 20      |
| 103         | 30          |
| 104         | 10, 20, 30  |
| 105         | 40          |
| 106         | 20, 40      |

### Step 3: Calculate Department Counts

```sql
count(employee_id)
```

| employee_id | Department Count |
|-------------|------------------|
| 101         | 1                |
| 102         | 2                |
| 103         | 1                |
| 104         | 3                |
| 105         | 1                |
| 106         | 2                |

### Step 4: Apply HAVING

```sql
having count(employee_id) = 1
```

| employee_id | Department Count | Qualifies? |
|-------------|------------------|------------|
| 101         | 1                | Yes        |
| 102         | 2                | No         |
| 103         | 1                | Yes        |
| 104         | 3                | No         |
| 105         | 1                | Yes        |
| 106         | 2                | No         |

Only employees 101, 103 and 105 remain.

### Step 5: Retrieve Their Only Department

```sql
max(department_id)
```

For employee 101:

MAX(10) = 10

For employee 103:

MAX(30) = 30

For employee 105:

MAX(40) = 40

Because every qualifying group contains
exactly one row, MAX() returns the only
department associated with the employee.

### Second Result Set

| employee_id | department_id |
|-------------|---------------|
| 101         | 10            |
| 103         | 30            |
| 105         | 40            |

### Step 6: Apply UNION

Combine the two result sets.

First result set:

(102, 20)
(104, 10)
(106, 40)

Second result set:

(101, 10)
(103, 30)
(105, 40)

No employee appears in both result sets
under the original problem constraints.

### Final Output

| employee_id | department_id |
|-------------|---------------|
| 101         | 10            |
| 102         | 20            |
| 103         | 30            |
| 104         | 10            |
| 105         | 40            |
| 106         | 40            |

The output above is displayed in employee ID
order for readability.

The original problem does not require sorting.

## Original SQL Solution

```sql
# Write your MySQL query statement below

select employee_id , department_id
from employee
where primary_flag='Y'
group by employee_id

UNION

select employee_id , department_id
from employee
group by employee_id
having count(employee_id) =1
```

The original solution correctly identifies
the two required business cases.

However, both SELECT statements retrieve
department_id without aggregating it or
including it in GROUP BY.

Since employee_id alone is not a unique key,
MySQL may reject this query when
ONLY_FULL_GROUP_BY is enabled.

## Corrected SQL Solution

```sql
# Write your MySQL query statement below

-- Retrieve explicitly designated primary departments
select employee_id, department_id
from Employee
where primary_flag = 'Y'

UNION

-- Retrieve employees belonging to exactly one department
select employee_id,
       max(department_id) as department_id
from Employee

-- Group department associations by employee
group by employee_id

-- Retain employees having only one department
having count(employee_id) = 1;
```

The original two-branch UNION logic
has been preserved.

Only the grouping-related issues
have been corrected.

## Optimized SQL Solution

```sql
select employee_id, department_id
from Employee
where primary_flag = 'Y'

union all

select employee_id,
       max(department_id) as department_id
from Employee
group by employee_id
having count(*) = 1;
```

This version replaces UNION with UNION ALL.

Since employees belonging to only one department
always have primary_flag = 'N', the two result
sets cannot contain the same employee.

Duplicate elimination is therefore unnecessary.

COUNT(*) is equivalent to COUNT(employee_id)
because employee_id is part of the primary key
and cannot be NULL.

## Important Concept 1: UNION

UNION combines the results of two or more
SELECT statements and removes duplicate
output rows.

### Syntax

```sql
select column1, column2
from Table1

union

select column1, column2
from Table2;
```

For UNION to work:

- Each SELECT must return the same number of columns.
- Corresponding columns must have compatible data types.
- Corresponding column positions must represent
  the intended information.

The final output column names are determined
by the first SELECT statement.

### Example

First Result Set:

| employee_id | department_id |
|-------------|---------------|
| 1           | 10            |
| 2           | 20            |

Second Result Set:

| employee_id | department_id |
|-------------|---------------|
| 2           | 20            |
| 3           | 30            |

UNION Result:

| employee_id | department_id |
|-------------|---------------|
| 1           | 10            |
| 2           | 20            |
| 3           | 30            |

The duplicate pair (2, 20) appears only once.

UNION eliminates duplicate complete rows,
not duplicates based on one column alone.

## Important Concept 2: UNION ALL

UNION ALL combines result sets without
removing duplicate rows.

### Syntax

```sql
select column1, column2
from Table1

union all

select column1, column2
from Table2;
```

Using the previous example:

| employee_id | department_id |
|-------------|---------------|
| 1           | 10            |
| 2           | 20            |
| 2           | 20            |
| 3           | 30            |

The duplicate pair is preserved.

### UNION vs UNION ALL

| Feature | UNION | UNION ALL |
|---------|-------|-----------|
| Combines result sets | Yes | Yes |
| Removes duplicate rows | Yes | No |
| Preserves repeated rows | No | Yes |
| Requires duplicate elimination | Yes, logically | No |
| Appropriate for disjoint sets | Yes | Yes |
| Preferred when duplicates must remain | No | Yes |

UNION ALL generally avoids the additional
duplicate-elimination work required by UNION.

Actual performance depends on the optimizer
and execution plan.

## Important Concept 3: Why UNION ALL Works Here

Define two sets:

A = Employees with primary_flag = 'Y'

B = Employees belonging to exactly one department

Under the problem constraints:

- Employees belonging to multiple departments
  have exactly one explicitly marked primary department.
- Employees belonging to only one department
  have primary_flag = 'N'.

Therefore, an employee belonging to B
cannot also belong to A.

The two sets are mutually exclusive.

Their intersection is empty.

Consequently:

UNION and UNION ALL produce the same
logical result for this problem.

UNION ALL is sufficient and avoids
unnecessary duplicate elimination.

### Hypothetical Modified Constraint

Suppose employees belonging to one department
were also permitted to have primary_flag = 'Y'.

Such an employee would appear in both branches.

UNION would remove the duplicate output pair.

UNION ALL would preserve it.

This demonstrates why query optimization
must depend on actual schema constraints
and business rules.

## Important Concept 4: UNION vs JOIN

UNION and JOIN combine data in different ways.

### UNION

Combines result rows vertically.

```text
Result Set A

employee_id | department_id
---------------------------
101         | 10
102         | 20

           +

Result Set B

employee_id | department_id
---------------------------
103         | 30

           =

Combined Result

101         | 10
102         | 20
103         | 30
```

### JOIN

Combines related columns horizontally.

```text
Employees             Departments

employee_id | name    department_id | department_name
------------------------------------------------------
101         | Raj     10            | Engineering

Combined Row:

employee_id | name | department_id | department_name
```

### Comparison

| Feature | UNION | JOIN |
|---------|-------|------|
| Main purpose | Combine result rows | Combine related records |
| Combination direction | Vertical | Horizontal |
| Same number of selected columns required | Yes | No |
| Matching relationship required | No | Depends on join type |
| Duplicate removal | UNION removes duplicate rows | Not automatic |

The original problem contains two independent
selection rules producing identical output schemas.

Therefore, UNION is a natural choice.

## Important Concept 5: Functional Dependency

A functional dependency exists when one
attribute or set of attributes determines
another attribute.

In the Employee table:

```sql
primary key (employee_id, department_id)
```

The complete composite key determines
primary_flag.

However:

employee_id does not necessarily determine department_id.

### Example

| employee_id | department_id |
|-------------|---------------|
| 102         | 10            |
| 102         | 20            |

Knowing employee_id = 102 does not uniquely
identify a department.

There are two possible department IDs.

Therefore:

```sql
select employee_id, department_id
from Employee
group by employee_id;
```

is ambiguous for employees belonging
to multiple departments.

This differs from LeetCode 1731, where
employee_id alone was the primary key and
uniquely determined the employee name.

## Important Concept 6: ONLY_FULL_GROUP_BY

ONLY_FULL_GROUP_BY is a MySQL SQL mode that
rejects ambiguous grouped SELECT statements.

Generally, selected non-aggregate columns
must either:

- Appear in GROUP BY.
- Be functionally dependent on grouping columns.
- Satisfy another recognized single-value rule.

The original second query is:

```sql
select employee_id, department_id
from Employee
group by employee_id
having count(employee_id) = 1;
```

Logically, every surviving group contains
exactly one department.

However, MySQL does not generally infer
the required functional dependency from
HAVING COUNT(employee_id) = 1.

Therefore, this query can be rejected
under strict grouping rules.

The solution is:

```sql
select employee_id,
       max(department_id) as department_id
from Employee
group by employee_id
having count(employee_id) = 1;
```

Now department_id is explicitly aggregated.

The intended result remains unchanged.

## Important Concept 7: Why GROUP BY Is Unnecessary
in the First Query

The original first branch is:

```sql
select employee_id, department_id
from Employee
where primary_flag = 'Y'
group by employee_id;
```

The problem guarantees that employees with
multiple departments have one primary department.

Therefore, filtering primary_flag = 'Y'
already produces the required records.

There is no need to group them again.

The simpler and valid version is:

```sql
select employee_id, department_id
from Employee
where primary_flag = 'Y';
```

Unnecessary aggregation can make queries
harder to understand and may introduce
additional execution work.

## Important Concept 8: Why MAX() Works

Consider:

```sql
select employee_id,
       max(department_id)
from Employee
group by employee_id
having count(*) = 1;
```

HAVING ensures that every qualifying employee
has exactly one department association.

For a group containing only department 30:

MAX(30) = 30

MIN(30) = 30

Therefore, both MIN() and MAX() are valid.

MAX() is not being used to select the
largest department as the primary department.

It is being used to retrieve the sole value
from an already qualified one-row group.

### Important Distinction

For an employee belonging to departments:

10, 20, 30

MAX(department_id) = 30

However, department 10 might be the
explicit primary department.

Therefore, MAX(department_id) alone cannot
solve the complete problem.

## Important Concept 9: Composite Primary Key

The Employee table has:

```sql
primary key (employee_id, department_id)
```

The complete employee-department combination
must be unique.

### Valid Records

| employee_id | department_id |
|-------------|---------------|
| 101         | 10            |
| 101         | 20            |
| 102         | 10            |

Employee 101 can belong to multiple departments.

Department 10 can contain multiple employees.

However, another (101, 10) record would
violate the primary key constraint.

### Effect on COUNT()

Within each employee group:

COUNT(*) = COUNT(employee_id)

COUNT(*) = COUNT(department_id)

COUNT(*) = COUNT(DISTINCT department_id)

These expressions are equivalent because
both key columns are non-NULL and department
IDs cannot repeat within an employee group.

## Important Concept 10: Many-to-Many Relationships

The Employee table conceptually represents
a many-to-many association.

One employee may belong to many departments.

One department may contain many employees.

A normalized production system could use
three tables:

```sql
create table Employees (
    employee_id int primary key,
    name varchar(100)
);

create table Departments (
    department_id int primary key,
    department_name varchar(100)
);

create table EmployeeDepartment (
    employee_id int not null,
    department_id int not null,
    primary_flag char(1) not null,

    primary key (employee_id, department_id),

    foreign key (employee_id)
        references Employees(employee_id),

    foreign key (department_id)
        references Departments(department_id),

    check (primary_flag in ('Y', 'N'))
);
```

EmployeeDepartment acts as a junction table.

The primary_flag belongs to the relationship,
rather than to the department itself.

This is an illustrative production schema,
not the original LeetCode schema.

## Important Concept 11: Conditional Selection

The problem can be expressed as:

Return an employee-department association
when either:

- The primary flag is 'Y'.
- The employee belongs to exactly one department.

This means the two independent conditions
can also be connected using OR.

```sql
select employee_id, department_id
from Employee
where primary_flag = 'Y'
or employee_id in (
    select employee_id
    from Employee
    group by employee_id
    having count(*) = 1
);
```

Instead of combining two result sets,
this approach filters the original table
using a combined condition.

## Important Concept 12: Conditional Aggregation

Conditional aggregation uses expressions
such as CASE WHEN or IF() inside aggregate
functions.

For example:

```sql
max(
    case
        when primary_flag = 'Y'
        then department_id
    end
)
```

For an employee with:

| department_id | primary_flag | CASE Result |
|---------------|--------------|-------------|
| 10            | N            | NULL        |
| 20            | Y            | 20          |
| 30            | N            | NULL        |

MAX(NULL, 20, NULL) returns 20.

If an employee has no department marked 'Y',
the conditional MAX() returns NULL.

We can then use the employee's only department
as a fallback under the problem constraints.

## Important Concept 13: COALESCE()

COALESCE() returns the first non-NULL
expression from its arguments.

### Syntax

```sql
coalesce(expression1, expression2, ...)
```

Examples:

```sql
select coalesce(null, 20, 30);
-- Output: 20

select coalesce(10, 20);
-- Output: 10
```

For this problem:

```sql
coalesce(
    max(case
            when primary_flag = 'Y'
            then department_id
        end),
    max(department_id)
)
```

The first expression retrieves an explicitly
marked primary department.

If no such department exists, the second
expression retrieves the employee's only
department.

The fallback is correct because valid
multi-department employees have one 'Y' flag.

## Alternative Approach 1: UNION ALL

```sql
select employee_id, department_id
from Employee
where primary_flag = 'Y'

union all

select employee_id,
       max(department_id) as department_id
from Employee
group by employee_id
having count(*) = 1;
```

This is the closest optimized version
of the original solution.

It preserves the two independent branches
while avoiding unnecessary deduplication.

## Alternative Approach 2: OR With IN Subquery

```sql
select employee_id, department_id
from Employee
where primary_flag = 'Y'
or employee_id in (
    select employee_id
    from Employee
    group by employee_id
    having count(*) = 1
);
```

### How It Works

The subquery identifies employees belonging
to exactly one department.

Using the dry-run example, it returns:

101, 103, 105

The outer query retrieves records satisfying
either condition.

| employee_id | department_id | Flag = Y? | Single Department? | Retain? |
|-------------|---------------|-----------|--------------------|---------|
| 101         | 10            | No        | Yes                | Yes     |
| 102         | 10            | No        | No                 | No      |
| 102         | 20            | Yes       | No                 | Yes     |
| 103         | 30            | No        | Yes                | Yes     |
| 104         | 10            | Yes       | No                 | Yes     |
| 104         | 20            | No        | No                 | No      |
| 104         | 30            | No        | No                 | No      |
| 105         | 40            | No        | Yes                | Yes     |
| 106         | 20            | No        | No                 | No      |
| 106         | 40            | Yes       | No                 | Yes     |

This approach avoids UNION and also avoids
selecting an ungrouped department_id.

It directly retrieves the original
qualifying employee-department records.

## Alternative Approach 3: Conditional Aggregation With CASE

```sql
select employee_id,
       case
           when count(*) = 1
           then max(department_id)
           else max(
               case
                   when primary_flag = 'Y'
                   then department_id
               end
           )
       end as department_id
from Employee
group by employee_id;
```

### How It Works

Each employee is processed as one group.

For one-department employees:

MAX(department_id) retrieves the only department.

For multiple-department employees:

The conditional MAX() retrieves the department
explicitly marked 'Y'.

### Intermediate Result

| employee_id | COUNT(*) | MAX(department_id) | Conditional MAX |
|-------------|----------|--------------------|-----------------|
| 101         | 1        | 10                 | NULL            |
| 102         | 2        | 20                 | 20              |
| 103         | 1        | 30                 | NULL            |
| 104         | 3        | 30                 | 10              |
| 105         | 1        | 40                 | NULL            |
| 106         | 2        | 40                 | 40              |

Notice employee 104.

The maximum department ID is 30.

However, the explicitly marked primary
department is 10.

Conditional aggregation correctly returns 10.

## Alternative Approach 4: COALESCE With Conditional MAX

```sql
select employee_id,
       coalesce(
           max(
               case
                   when primary_flag = 'Y'
                   then department_id
               end
           ),
           max(department_id)
       ) as department_id
from Employee
group by employee_id;
```

This formulation performs both business
rules within a single grouped query.

The explicitly designated primary department
is preferred.

If it does not exist, the only department
is selected.

### MySQL-Specific Version Using IF()

```sql
select employee_id,
       coalesce(
           max(if(primary_flag = 'Y',
                  department_id, null)),
           max(department_id)
       ) as department_id
from Employee
group by employee_id;
```

This is a concise alternative under the
given constraints.

However, if invalid multi-department records
contained no 'Y' flag, this formulation would
select their maximum department ID.

Its correctness depends on the stated
business rules.

## Alternative Approach 5: Window Function

```sql
with employee_departments as (
    select employee_id,
           department_id,
           primary_flag,
           count(*) over (
               partition by employee_id
           ) as department_count
    from Employee
)
select employee_id, department_id
from employee_departments
where primary_flag = 'Y'
or department_count = 1;
```

### How It Works

COUNT(*) OVER(PARTITION BY employee_id)
calculates the department count while
preserving every original record.

### Intermediate Result

| employee_id | department_id | primary_flag | department_count |
|-------------|---------------|--------------|------------------|
| 101         | 10            | N            | 1                |
| 102         | 10            | N            | 2                |
| 102         | 20            | Y            | 2                |
| 103         | 30            | N            | 1                |
| 104         | 10            | Y            | 3                |
| 104         | 20            | N            | 3                |
| 104         | 30            | N            | 3                |
| 105         | 40            | N            | 1                |
| 106         | 20            | N            | 2                |
| 106         | 40            | Y            | 2                |

The outer query retains:

- Records whose primary flag is 'Y'.
- Records whose department_count is 1.

This approach demonstrates how window functions
preserve individual rows while calculating
group-level statistics.

It requires MySQL 8.0 or later.

## Alternative Approach 6: ROW_NUMBER()

```sql
with ranked_departments as (
    select employee_id,
           department_id,
           row_number() over (
               partition by employee_id
               order by
                   case
                       when primary_flag = 'Y'
                       then 0
                       else 1
                   end,
                   department_id
           ) as rn
    from Employee
)
select employee_id, department_id
from ranked_departments
where rn = 1;
```

### Intuition

The primary department is given priority
over non-primary departments.

For employee 104:

| department_id | primary_flag | Priority | rn |
|---------------|--------------|----------|----|
| 10            | Y            | 0        | 1  |
| 20            | N            | 1        | 2  |
| 30            | N            | 1        | 3  |

The primary department receives row number 1.

For an employee having only one department,
that department automatically receives
row number 1.

Unlike Product Sales Analysis III,
this problem requires exactly one result
per employee.

Therefore, ROW_NUMBER() is suitable here.

The secondary department_id ordering makes
selection deterministic if hypothetical
invalid data contains multiple primary flags.

It does not validate whether such data
satisfies the business rules.

## Alternative Approach 7: Correlated Subquery

```sql
select e.employee_id, e.department_id
from Employee e
where e.primary_flag = 'Y'
or (
    select count(*)
    from Employee e2
    where e2.employee_id = e.employee_id
) = 1;
```

For every candidate record, the correlated
subquery calculates the number of departments
associated with that employee.

The record qualifies if either:

- It is marked as primary.
- The employee has only one department.

This approach directly expresses the rules.

However, repeated subquery evaluations
may be expensive without appropriate indexes
or optimizer transformations.

## Alternative Approach 8: NOT EXISTS

```sql
select e.employee_id, e.department_id
from Employee e
where e.primary_flag = 'Y'
or not exists (
    select 1
    from Employee e2
    where e2.employee_id = e.employee_id
    and e2.department_id <> e.department_id
);
```

The NOT EXISTS condition checks whether
another department exists for the employee.

If no other department exists,
the employee belongs to exactly one department.

If another department exists, the record
qualifies only when marked 'Y'.

The composite primary key makes this
existence test equivalent to checking
whether the employee has exactly one
department association.

## Alternative Approach 9: INNER JOIN With Department Counts

```sql
with department_counts as (
    select employee_id,
           count(*) as department_count
    from Employee
    group by employee_id
)
select e.employee_id, e.department_id
from Employee e
join department_counts d
on e.employee_id = d.employee_id
where e.primary_flag = 'Y'
or d.department_count = 1;
```

First, calculate department counts.

Then attach the group-level statistics
to the original employee-department records.

Finally, apply the two selection rules.

This is logically similar to the
COUNT() window-function approach.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| UNION + MAX() | Preserves original approach |
| UNION ALL + MAX() | Avoids unnecessary deduplication |
| OR + IN | Direct combined filtering |
| CASE + Aggregation | Explicit business-rule handling |
| COALESCE + MAX() | Concise grouped formulation |
| COUNT() OVER() | Preserves original records |
| ROW_NUMBER() | Priority-based record selection |
| Correlated Subquery | Direct per-employee calculation |
| NOT EXISTS | Checks absence of other departments |
| JOIN + CTE | Separates calculation and filtering |

The corrected UNION approach is simple
and appropriate.

UNION ALL avoids unnecessary duplicate
elimination under the given constraints.

The conditional aggregation approach is
another useful formulation because it
expresses the requirement using one
grouped query.

No alternative is guaranteed to be faster
without evaluating its execution plan.

## Common Incorrect Approaches

### 1. Filtering Only Primary Flags

```sql
select employee_id, department_id
from Employee
where primary_flag = 'Y';
```

This misses employees belonging to only
one department.

Their flag is 'N'.

### 2. Filtering Only Non-Primary Flags

```sql
where primary_flag = 'N'
```

This includes non-primary departments
of employees belonging to multiple departments.

### 3. Selecting Ungrouped Columns

```sql
select employee_id, department_id
from Employee
group by employee_id;
```

employee_id does not functionally determine
department_id.

This query may be rejected under
ONLY_FULL_GROUP_BY.

Even in permissive SQL modes, the selected
department is not guaranteed to be primary.

### 4. Using HAVING COUNT(*) = 1 After Filtering 'Y'

```sql
select employee_id,
       max(department_id)
from Employee
where primary_flag = 'Y'
group by employee_id
having count(*) = 1;
```

The WHERE clause removes all non-primary
department records before grouping.

The resulting count measures the number
of 'Y' records, not the employee's
total number of departments.

### 5. Grouping by Both Columns

```sql
select employee_id, department_id
from Employee
group by employee_id, department_id
having count(*) = 1;
```

Every employee-department combination
is unique because of the primary key.

Therefore, every group contains one row.

This incorrectly returns all departments.

### 6. Selecting MAX(department_id) Alone

```sql
select employee_id,
       max(department_id) as department_id
from Employee
group by employee_id;
```

The largest department ID is not
necessarily the primary department.

The primary_flag must also be considered.

### 7. Selecting MIN(department_id) Alone

The smallest department ID is also not
necessarily the primary department.

Department identifiers do not express
department priority.

### 8. Using DISTINCT Instead of Business Rules

```sql
select distinct employee_id, department_id
from Employee;
```

DISTINCT removes duplicate output pairs.

It does not decide which department
is the primary department.

### 9. Assuming UNION Guarantees One Row Per Employee

UNION removes duplicate complete rows.

Suppose two branches return:

(101, 10)

(101, 20)

Both records remain after UNION because
their department IDs differ.

UNION does not enforce uniqueness
of employee_id independently.

### 10. Using ELSE 0 in Conditional MAX()

```sql
max(
    case
        when primary_flag = 'Y'
        then department_id
        else 0
    end
)
```

For an employee with no 'Y' flag,
this returns zero instead of NULL.

COALESCE would then not activate
the intended fallback.

Use NULL for non-matching records.

### 11. Applying a Global LIMIT

```sql
select employee_id, department_id
from Employee
order by primary_flag desc
limit 1;
```

This returns only one employee-department
record across the entire table.

The problem requires one department
for every employee.

Use partitioned ranking if choosing
one record independently per employee.

### 12. Using UNION With Incompatible Columns

```sql
select employee_id, department_id
from Employee

union

select employee_id
from Employee;
```

Both SELECT statements must return
the same number of columns.

The corresponding columns must also
have compatible data types.

## Logical Query Execution Order

The corrected original solution contains
two independent SELECT statements.

### First Branch

1. FROM: Access Employee.
2. WHERE: Filter primary_flag = 'Y'.
3. SELECT: Return employee_id and department_id.

### Second Branch

1. FROM: Access Employee.
2. GROUP BY: Create one group per employee.
3. Aggregate evaluation: Calculate COUNT() and MAX().
4. HAVING: Retain employees having exactly one department.
5. SELECT: Return employee_id and the sole department.

### Set Operation

UNION combines the branch results
and removes duplicate output rows.

If UNION ALL is used, the results
are combined without duplicate elimination.

The actual physical execution strategy
depends on database optimizer decisions.

## Mathematical Proof of Correctness

Let D(e) represent the set of departments
associated with employee e.

Let P(e) represent the primary department
required by the problem.

There are two possible cases.

### Case 1: Employee Belongs to One Department

If:

|D(e)| = 1

Then the only department in D(e)
must be P(e).

The primary_flag is 'N' according
to the problem constraints.

Therefore, the first UNION branch
does not return this employee.

The second branch retains the employee
because COUNT(*) = 1.

MAX(department_id) returns their
only department.

Thus, P(e) is correctly returned.

### Case 2: Employee Belongs to Multiple Departments

If:

|D(e)| > 1

Then exactly one department is marked 'Y'.

The first UNION branch retrieves
that explicitly designated primary department.

The second branch excludes the employee
because COUNT(*) is greater than one.

Thus, P(e) is correctly returned.

### Conclusion

Every represented employee belongs to
exactly one of these two cases.

Both branches collectively cover all employees.

The branches do not overlap under the
original constraints.

Each employee receives exactly one
primary department.

Therefore, both the corrected UNION
and UNION ALL solutions are correct.

## Complexity Analysis

Let:

- N = Total employee-department records.
- E = Number of distinct employees.
- P = Number of explicit primary department records.
- S = Number of employees with one department.

Under the given business rules:

P + S = E

E <= N

### First Branch

The first branch filters records
whose primary_flag is 'Y'.

With a full table scan:

Time Complexity: O(N)

It returns P records.

### Second Branch

Assuming efficient hash-based grouping,
the database can maintain employee-level
statistics.

For every employee group, maintain:

- Department count.
- Maximum department ID.

Each input record updates the corresponding
group.

Expected Time Complexity: O(N)

Auxiliary Space Complexity: O(E)

The HAVING filter examines E groups.

Time Complexity: O(E)

### UNION

The result sets contain a combined
total of E records under valid data.

Duplicate elimination may use hashing
or sorting.

Possible hash-based deduplication:

Expected Time: O(E)

Auxiliary Space: O(E)

Possible sort-based deduplication:

Time: O(E log E)

### UNION ALL

UNION ALL does not require duplicate
elimination.

Combining the result sets requires
processing E output records.

Possible Time Complexity: O(E)

### Overall Complexity

Under efficient hash aggregation and
hash-based UNION processing:

Expected Time Complexity:

O(N + E)

Since E <= N:

O(N)

Auxiliary Space Complexity:

O(E)

With UNION ALL, duplicate-elimination
storage and processing can be avoided.

### Sort-Based Grouping

If the database must sort employee records
before aggregation:

Time Complexity may be:

O(N log N)

### Conditional Aggregation

Under efficient hash aggregation:

Expected Time Complexity: O(N)

Auxiliary Space Complexity: O(E)

This formulation needs only one logical
grouped pass over the input table.

However, fewer logical table references
do not automatically guarantee better
physical execution performance.

### Correlated Subquery

Without appropriate indexes or optimizer
transformations, a correlated subquery
could scan the table for each candidate row.

Possible worst-case time:

O(N^2)

These are possible algorithmic strategies,
not guaranteed MySQL execution plans.

## Performance Considerations

### 1. Existing Composite Primary Key

```sql
primary key (employee_id, department_id)
```

The existing key begins with employee_id.

This ordering may support:

- Employee-level grouping.
- Department membership lookups.
- Correlated subqueries.
- NOT EXISTS checks.

Creating an identical index would be redundant.

### 2. Index on Primary Flag

A potential production index is:

```sql
create index idx_employee_primary
on Employee(primary_flag);
```

This could help retrieve records
marked 'Y'.

However, primary_flag has only two
possible values.

Its low cardinality may limit the
usefulness of a standalone index.

Index selectivity depends on the
distribution of 'Y' and 'N' records.

### 3. Covering Index

A possible covering index is:

```sql
create index idx_primary_employee_department
on Employee(primary_flag, employee_id, department_id);
```

This contains every column required
by the first UNION branch.

It may support filtering and retrieving
primary departments directly from the index.

For InnoDB, secondary indexes also include
primary-key columns, so a narrower index
may already provide coverage.

Existing indexes and the actual storage
engine should be inspected before adding
potentially redundant indexes.

### 4. Prefer UNION ALL When Sets Are Disjoint

The original business rules guarantee
that the two result sets cannot overlap.

UNION ALL therefore avoids logically
unnecessary duplicate elimination.

### 5. Avoid Unnecessary GROUP BY

The first branch does not require grouping.

Filtering primary_flag = 'Y' is sufficient.

Removing redundant operations improves
query clarity and may reduce execution work.

### 6. Avoid Unnecessary DISTINCT

The composite primary key guarantees
one record per employee-department pair.

COUNT(DISTINCT department_id) is unnecessary
when counting departments per employee.

### 7. Consider Conditional Aggregation

A single grouped query can calculate:

- Department count.
- Explicit primary department.
- Fallback department.

This may avoid repeated table scans.

However, actual performance should
be verified rather than assumed.

### 8. Inspect the Execution Plan

```sql
explain
select employee_id, department_id
from Employee
where primary_flag = 'Y'

union all

select employee_id,
       max(department_id) as department_id
from Employee
group by employee_id
having count(*) = 1;
```

EXPLAIN can help inspect:

- Table scans.
- Index scans.
- Selected indexes.
- Estimated rows examined.
- Grouping strategies.
- Temporary tables.
- UNION processing.

EXPLAIN ANALYZE, where supported,
can provide actual execution statistics.

Additional indexes are unnecessary for
the LeetCode submission.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Employee belongs to one department with flag N | Return the only department |
| Employee belongs to two departments | Return the one marked Y |
| Employee belongs to many departments | Return the one marked Y |
| Primary department has smallest ID | Return it |
| Primary department has largest ID | Return it |
| Primary department has neither smallest nor largest ID | Return it |
| Every employee belongs to one department | Return all associations |
| Every employee belongs to multiple departments | Return all explicitly marked primary departments |
| Multiple employees share a department | Evaluate independently |
| Employee IDs are non-consecutive | Process normally |
| Department IDs are unordered | Process normally |
| Employee table is empty | Empty result |
| Duplicate employee-department pair | Prohibited by the primary key |
| NULL employee_id | Prohibited by the primary key |
| NULL department_id | Prohibited by the primary key |

### Invalid Production Data

The following scenarios violate the
stated business rules:

- Multiple departments but no primary flag.
- Multiple departments marked as primary.
- Single department explicitly marked 'Y'
  under the original problem convention.

Different query formulations may behave
differently on such invalid data.

Production systems should validate these
conditions instead of silently treating
arbitrary department selections as correct.

## Connection With DSA and Competitive Programming

The problem can be solved using a hash map
that maintains the department count and
explicit primary department for each employee.

### C++ Equivalent

```cpp
#include <bits/stdc++.h>
using namespace std;

struct EmployeeDepartment {
    int employeeId;
    int departmentId;
    char primaryFlag;
};

struct EmployeeInfo {
    int departmentCount = 0;
    int lastDepartment = 0;
    optional<int> primaryDepartment;
};

vector<pair<int, int>> findPrimaryDepartments(
    const vector<EmployeeDepartment>& records
) {
    unordered_map<int, EmployeeInfo> employees;

    // Collect department information for each employee
    for (const auto& record : records) {
        auto& info = employees[record.employeeId];

        info.departmentCount++;
        info.lastDepartment = record.departmentId;

        if (record.primaryFlag == 'Y') {
            info.primaryDepartment = record.departmentId;
        }
    }

    vector<pair<int, int>> result;

    // Apply the two business rules
    for (const auto& [id, info] : employees) {

        // The only department is automatically primary
        if (info.departmentCount == 1) {
            result.push_back({
                id,
                info.lastDepartment
            });
        }

        // Otherwise retrieve the explicit primary department
        else if (info.primaryDepartment.has_value()) {
            result.push_back({
                id,
                info.primaryDepartment.value()
            });
        }
    }

    return result;
}
```

This implementation requires C++17 or later.

It assumes the original uniqueness and
primary-department constraints.

### Complexity

Expected Time Complexity: O(N)

Auxiliary Space Complexity: O(E)

Hash operations are assumed to be efficient.

### SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| GROUP BY employee_id | unordered_map |
| COUNT(*) | Department counter |
| WHERE primary_flag = 'Y' | Conditional statement |
| HAVING COUNT(*) = 1 | Counter equality check |
| MAX() on a one-row group | Retrieve the only value |
| UNION ALL | Combine disjoint result sets |
| NULL | Empty optional |

The underlying pattern is grouping,
conditional selection and business-rule
evaluation.

## Interview Follow-up Questions

### 1. What is the main challenge in this problem?

The primary department is determined by
two different rules.

Explicit primary flags must be respected,
while employees belonging to only one
department must also be included.

### 2. Why is primary_flag = 'Y' insufficient?

Employees belonging to only one department
have their flag set to 'N'.

Filtering only 'Y' records would omit them.

### 3. Why did you use UNION?

The problem has two independent conditions.

Both queries return the same output columns,
so UNION can combine their results.

### 4. What is the difference between UNION and UNION ALL?

UNION removes duplicate complete rows.

UNION ALL preserves all rows.

### 5. Which is preferable for this problem?

UNION ALL is sufficient because the two
result sets are mutually exclusive.

It avoids unnecessary duplicate elimination.

### 6. Is UNION ALL always faster?

No absolute guarantee can be made.

However, UNION ALL does not require
duplicate-elimination work.

Actual performance depends on the
database execution plan.

### 7. Does UNION remove duplicate employee IDs?

Not independently.

UNION removes duplicate complete result rows.

Two records having the same employee ID
but different department IDs remain distinct.

### 8. Why is GROUP BY unnecessary in the first query?

Filtering primary_flag = 'Y' already identifies
the explicitly designated primary department.

Valid data contains only one such record
per multi-department employee.

### 9. Why does the original GROUP BY cause a potential error?

The query selects department_id without
aggregating it or grouping by it.

employee_id alone does not uniquely
determine department_id.

### 10. What is ONLY_FULL_GROUP_BY?

A MySQL SQL mode that prevents ambiguous
selection of non-aggregate values
in grouped queries.

### 11. Does HAVING COUNT(*) = 1 fix the SQL-mode issue?

It guarantees that surviving groups have
one row logically.

However, MySQL does not generally infer
the required functional dependency
from that HAVING condition.

Use an aggregate such as MAX(department_id)
or retrieve the original record using
a separate filtering query.

### 12. Why is MAX(department_id) valid?

Every qualifying group contains exactly
one department.

MAX() simply returns that department.

### 13. Can MIN(department_id) replace MAX(department_id)?

Yes.

For a one-row group, MIN() and MAX()
return the same value.

### 14. Can MAX(department_id) alone solve the problem?

No.

A department with the largest identifier
may not be the primary department.

The primary flag must be considered
for employees having multiple departments.

### 15. What is the composite primary key?

```sql
primary key (employee_id, department_id)
```

The combination uniquely identifies
an employee's association with a department.

### 16. Is employee_id individually unique?

No.

An employee can belong to multiple departments.

### 17. Is department_id individually unique?

No.

A department can contain multiple employees.

### 18. Is COUNT(DISTINCT department_id) necessary?

No.

The composite primary key already guarantees
unique department IDs within an employee group.

### 19. Can COUNT(*) replace COUNT(employee_id)?

Yes.

employee_id is part of the primary key
and cannot be NULL.

### 20. Can the problem be solved without UNION?

Yes.

```sql
select employee_id, department_id
from Employee
where primary_flag = 'Y'
or employee_id in (
    select employee_id
    from Employee
    group by employee_id
    having count(*) = 1
);
```

This combines both conditions using OR.

### 21. Can the problem be solved using conditional aggregation?

Yes.

```sql
select employee_id,
       coalesce(
           max(case
                   when primary_flag = 'Y'
                   then department_id
               end),
           max(department_id)
       ) as department_id
from Employee
group by employee_id;
```

The explicit primary department is preferred,
with the only department used as a fallback.

### 22. Why does CASE without ELSE return NULL?

When none of the WHEN conditions matches
and no ELSE expression is provided,
CASE evaluates to NULL.

MAX() ignores those NULL values.

### 23. What does COALESCE() do?

It returns the first non-NULL value
from its arguments.

### 24. What is the difference between COALESCE() and IFNULL()?

IFNULL() accepts two arguments.

COALESCE() accepts multiple arguments.

Both can provide a fallback value when
an expression evaluates to NULL.

COALESCE() is standard SQL.

IFNULL() is supported by MySQL and
some other databases.

### 25. Can ROW_NUMBER() solve this problem?

Yes.

Rank department associations separately
for each employee, giving primary flags
the highest priority.

Then retain row number 1.

Exactly one department is required
per employee.

### 26. Why was ROW_NUMBER() incorrect for Product Sales Analysis III?

That problem required all records sharing
the earliest selling year.

ROW_NUMBER() = 1 retained only one record.

The current problem requires exactly
one primary department per employee,
making ROW_NUMBER() appropriate.

### 27. How would you find employees belonging
to multiple departments?

```sql
select employee_id
from Employee
group by employee_id
having count(*) > 1;
```

### 28. How would you find employees belonging
to exactly three departments?

```sql
select employee_id
from Employee
group by employee_id
having count(*) = 3;
```

### 29. How would you count departments
for every employee?

```sql
select employee_id,
       count(*) as department_count
from Employee
group by employee_id;
```

### 30. How would you count employees
associated with every department?

```sql
select department_id,
       count(*) as employee_count
from Employee
group by department_id;
```

The grouping direction is reversed.

The primary key guarantees one association
per employee within a department.

### 31. How would you count explicitly marked
primary employees per department?

```sql
select department_id,
       count(*) as primary_employee_count
from Employee
where primary_flag = 'Y'
group by department_id;
```

This counts explicit 'Y' flags only.

It does not include employees whose
only department is implicitly primary.

### 32. How would you count all effective primary
employees per department?

```sql
with primary_departments as (
    select employee_id, department_id
    from Employee
    where primary_flag = 'Y'

    union all

    select employee_id,
           max(department_id) as department_id
    from Employee
    group by employee_id
    having count(*) = 1
)
select department_id,
       count(*) as primary_employee_count
from primary_departments
group by department_id;
```

First resolve the effective primary
department for every employee.

Then aggregate by department.

### 33. How would you find employees having
more than one explicit primary department?

```sql
select employee_id
from Employee
where primary_flag = 'Y'
group by employee_id
having count(*) > 1;
```

This identifies a business-rule violation.

### 34. How would you find employees belonging
to multiple departments without a primary flag?

```sql
select employee_id
from Employee
group by employee_id
having count(*) > 1
and sum(
    case
        when primary_flag = 'Y' then 1
        else 0
    end
) = 0;
```

This identifies employees whose primary
department has not been designated.

### 35. How would you validate all primary
department rules together?

```sql
with employee_summary as (
    select employee_id,
           count(*) as department_count,
           sum(
               case
                   when primary_flag = 'Y' then 1
                   else 0
               end
           ) as primary_count
    from Employee
    group by employee_id
)
select employee_id,
       department_count,
       primary_count
from employee_summary
where
    (department_count = 1 and primary_count <> 0)
or
    (department_count > 1 and primary_count <> 1);
```

The result contains employees violating
the original primary-department convention.

### 36. Can a composite primary key prevent
multiple primary departments?

No.

It prevents duplicate employee-department
associations.

It does not enforce the number of
records having primary_flag = 'Y'.

Additional business validation is required.

### 37. How would you enforce at most one primary
department per employee in MySQL?

One possible production technique uses
a generated nullable column and a unique index.

```sql
alter table Employee
add column primary_employee_id int
generated always as (
    case
        when primary_flag = 'Y'
        then employee_id
        else null
    end
) stored,

add unique key uq_primary_employee
(primary_employee_id);
```

The generated column contains employee_id
only for explicitly marked primary records.

The unique index prevents multiple 'Y'
records for the same employee.

MySQL unique indexes permit multiple NULL
values, so non-primary associations
are unaffected.

This enforces at most one explicit primary
department, not the requirement that a
multi-department employee must have one.

The complete business rule requires
additional validation.

### 38. What index would you recommend?

The existing composite primary key:

(employee_id, department_id)

already supports employee-level grouping.

An additional primary_flag-based index
might help frequent primary-department
lookups, depending on selectivity and workload.

### 39. Does UNION guarantee sorted output?

No.

Neither UNION nor UNION ALL guarantees
a particular result ordering.

ORDER BY is required when sorting matters.

### 40. How would you sort the combined result?

```sql
select employee_id, department_id
from Employee
where primary_flag = 'Y'

union all

select employee_id,
       max(department_id) as department_id
from Employee
group by employee_id
having count(*) = 1

order by employee_id;
```

The final ORDER BY applies to the
combined result set.

### 41. What happens if the table is empty?

Both branches return zero rows.

The combined result is empty.

Unlike an ungrouped MAX() query,
the grouped branch cannot produce
an aggregate row when no groups exist.

### 42. How would you optimize this problem
for millions of employees?

Possible approaches include:

- Using UNION ALL for disjoint result sets.
- Removing redundant grouping.
- Evaluating conditional aggregation.
- Using appropriate composite indexes.
- Maintaining validated primary-department records.
- Inspecting EXPLAIN ANALYZE.
- Enforcing business rules during writes.

Performance depends on data distribution,
query frequency and database execution strategies.

## Production System Design: Primary Department Management

This section describes a hypothetical
production extension.

### Problem

An enterprise employee management system
allows employees to belong to multiple departments.

The system must maintain exactly one
effective primary department per employee.

### Approach 1: Store a Flag in the Junction Table

```text
EmployeeDepartment

employee_id
department_id
primary_flag
```

Advantages:

- Simple relationship-based representation.
- Primary department is stored alongside
  department membership.
- Supports multiple departmental associations.

Disadvantages:

- Requires cross-row business-rule validation.
- Multiple records could be incorrectly marked 'Y'.
- An employee might have multiple departments
  but no primary department.

### Approach 2: Store the Primary Department Separately

A production schema could explicitly store:

```text
Employees

employee_id
name

Departments

department_id
department_name

EmployeeDepartment

employee_id
department_id

EmployeePrimaryDepartment

employee_id
department_id
```

The EmployeePrimaryDepartment table can use:

```sql
create table EmployeePrimaryDepartment (
    employee_id int primary key,
    department_id int not null,

    foreign key (employee_id, department_id)
        references EmployeeDepartment(
            employee_id,
            department_id
        )
);
```

The primary key ensures at most one primary
department record per employee.

The composite foreign key ensures that
the selected primary department is one
of the employee's actual memberships.

However, additional validation is still
required to ensure every employee has
a primary-department record.

### Approach 3: Transactional Primary Department Changes

Suppose an employee changes their primary
department from 10 to 20.

A flag-based implementation could use:

```sql
start transaction;

-- Serialize membership changes for this employee
select employee_id
from Employees
where employee_id = 101
for update;

-- Verify the requested department is a valid membership
select department_id
from EmployeeDepartment
where employee_id = 101
and department_id = 20
for update;

-- Clear the previous primary flag
update EmployeeDepartment
set primary_flag = 'N'
where employee_id = 101
and primary_flag = 'Y';

-- Set the new primary flag
update EmployeeDepartment
set primary_flag = 'Y'
where employee_id = 101
and department_id = 20;

commit;
```

This example assumes that employee 101
has multiple departments and department 20
is a valid membership.

The application must verify the membership
before proceeding.

If validation fails, the transaction
must be rolled back.

Every relevant concurrent membership operation
must follow the same locking protocol.

Transactions and appropriate constraints
help prevent inconsistent primary flags.

### Approach 4: Department Removal

If an employee's current primary department
is removed, the system must decide what
happens next.

Possible business rules:

- Require the employee to select a new primary.
- Automatically select their remaining department
  if only one membership remains.
- Reject the removal until another primary
  department has been assigned.

These operations must preserve consistency
between membership and primary-department records.

The original LeetCode problem assumes
that the business rules have already
been satisfied.

## Relationship With Previous Problems

### 1731. The Number of Employees Which Report
to Each Employee

The previous problem demonstrated:

```sql
group by employee_id
```

while selecting employee name.

That was valid because employee_id alone
was the primary key and determined the name.

In the current problem, the primary key is:

(employee_id, department_id)

Therefore, employee_id alone does not determine
department_id.

This is an important functional dependency
comparison.

### 596. Classes With at Least 5 Students

Used:

```sql
having count(student) >= 5
```

The current problem uses:

```sql
having count(employee_id) = 1
```

Both filter groups using aggregate counts.

### 2356. Number of Unique Subjects Taught
by Each Teacher

Required COUNT(DISTINCT subject_id)
because subjects could repeat across
departments.

The current problem does not require DISTINCT
when counting departments because the
employee-department pair is unique.

### 1070. Product Sales Analysis III

Used RANK() and DENSE_RANK() to preserve
all earliest-year records.

The current problem can use ROW_NUMBER()
because exactly one record is required
per employee.

### 619. Biggest Single Number

Used:

```sql
having count(num) = 1
```

to identify numbers occurring exactly once.

The current problem applies the same
single-occurrence pattern to identify
employees having exactly one department.

### 1045. Customers Who Bought All Products

Used grouped counting to evaluate
set coverage.

The current problem similarly relies
on group cardinality, but its condition
is exactly one associated department.

### 1174. Immediate Food Delivery II

Combined multiple business conditions
with aggregate calculations.

The current problem can also use
conditional aggregation to evaluate
different rules within each employee group.

## Key Takeaways

- UNION combines result sets vertically.
- UNION removes duplicate complete rows.
- UNION ALL preserves all result rows.
- UNION ALL is sufficient for disjoint result sets.
- UNION does not enforce uniqueness of one column.
- UNION and JOIN serve different purposes.
- UNION branches require compatible output columns.
- GROUP BY creates independent employee groups.
- HAVING filters groups using aggregate conditions.
- COUNT(*) can determine department membership counts.
- Composite primary keys prevent duplicate associations.
- Functional dependency must be considered before
  selecting non-grouped columns.
- ONLY_FULL_GROUP_BY prevents ambiguous grouped queries.
- HAVING COUNT(*) = 1 does not automatically make
  every ungrouped column valid under strict MySQL rules.
- MIN() and MAX() retrieve the same value from
  a one-row group.
- Department IDs do not express primary-department priority.
- CASE WHEN enables conditional aggregation.
- COALESCE() retrieves the first non-NULL value.
- MAX() ignores NULL values.
- OR can combine independent selection conditions.
- Window functions preserve original records.
- ROW_NUMBER() can implement priority-based selection.
- NOT EXISTS can identify employees having no
  additional department membership.
- Many-to-many relationships can use junction tables.
- Composite keys alone cannot enforce all business rules.
- Production systems require validation of primary flags.
- Transactions help maintain consistency during
  primary-department changes.
- GROUP BY and UNION do not guarantee sorted output.
- SQL performance depends on the physical execution plan.
