# 1731. The Number of Employees Which Report to Each Employee

## Problem Link

[LeetCode - The Number of Employees Which Report to Each Employee](https://leetcode.com/problems/the-number-of-employees-which-report-to-each-employee/)

**Difficulty:** Easy

**SQL Concepts:** SELF JOIN, INNER JOIN, GROUP BY, COUNT(), AVG(), ROUND(), ORDER BY, Functional Dependency, ONLY_FULL_GROUP_BY, Hierarchical Relationships, Adjacency List, Recursive CTEs, Pre-Aggregation

## Problem Understanding

We are given the following table:

### Employees

| Column      | Data Type |
|-------------|-----------|
| employee_id | int       |
| name        | varchar   |
| reports_to  | int       |
| age         | int       |

- employee_id uniquely identifies an employee.
- reports_to contains the ID of the employee's manager.
- reports_to can be NULL when an employee does not
  report to anyone.
- An employee can be both a manager and a subordinate.
- An employee is considered a manager if at least
  one other employee reports directly to them.

We need to retrieve:

- employee_id: Manager's employee ID.
- name: Manager's name.
- reports_count: Number of direct reports.
- average_age: Average age of direct reports,
  rounded to the nearest integer.

The result must be sorted by employee_id
in ascending order.

Only direct reports must be considered.
Indirect reports and the manager's own age
must not contribute to the calculations.

## Intuition

The Employees table contains information about
both managers and their subordinates.

There is no separate Managers table.

Instead, the reports_to column establishes
the relationship between employees.

For example:

| employee_id | name  | reports_to |
|-------------|-------|------------|
| 1           | Raj   | NULL       |
| 2           | Amit  | 1          |
| 3           | Priya | 1          |

Amit and Priya report directly to Raj.

To obtain both the manager's information and
the subordinate's information, we must access
the Employees table in two different roles.

We can achieve this using a SELF JOIN.

The first alias, e1, represents managers.

The second alias, e2, represents subordinates.

The relationship between them is:

e1.employee_id = e2.reports_to

Using an INNER JOIN ensures that only employees
having at least one direct report are retained.

After joining, each row represents one manager
and one of their direct reports.

We then group by the manager's employee ID.

COUNT(e2.reports_to) calculates the number
of employees reporting to that manager.

AVG(e2.age) calculates their average age.

ROUND() rounds the result to the nearest integer.

Finally, ORDER BY employee_id produces the
required ascending ordering.

## Observations

- Managers and subordinates belong to the same table.
- A SELF JOIN is appropriate for this relationship.
- e1 represents the manager.
- e2 represents the subordinate.
- e1.employee_id must match e2.reports_to.
- INNER JOIN excludes employees with no direct reports.
- Employees with NULL reports_to can still be managers.
- Employees who themselves report to someone can
  also manage other employees.
- The query must count direct reports only.
- Indirect reports must not be counted.
- The manager's own age is irrelevant.
- AVG(e2.age) calculates the average subordinate age.
- AVG(e1.age) would incorrectly use the manager's age.
- COUNT(e2.reports_to) counts matching subordinate rows.
- Matching reports_to values cannot be NULL.
- COUNT(*) and COUNT(e2.employee_id) are equivalent
  to COUNT(e2.reports_to) in this INNER JOIN.
- DISTINCT is unnecessary because employee IDs are unique.
- GROUP BY creates one aggregate group per manager.
- Grouping by employee_id avoids combining managers
  who happen to have the same name.
- MySQL recognizes functional dependencies involving
  primary keys.
- ROUND(value) is equivalent to ROUND(value, 0).
- ORDER BY is necessary for the required result ordering.
- HAVING is unnecessary because INNER JOIN already
  guarantees at least one matching subordinate.

## Approach

1. Access the Employees table using alias e1.
2. Access the same table again using alias e2.
3. Perform an INNER JOIN using:

   e1.employee_id = e2.reports_to

4. Group the joined records by e1.employee_id.
5. Retrieve the manager's employee_id and name.
6. Count the manager's direct reports using
   COUNT(e2.reports_to).
7. Calculate the average age using AVG(e2.age).
8. Round the average using ROUND().
9. Assign the required column aliases.
10. Sort the result by manager employee ID.

## Dry Run

### Example Input: Employees

| employee_id | name   | reports_to | age |
|-------------|--------|------------|-----|
| 1           | Raj    | NULL       | 50  |
| 2           | Amit   | 1          | 35  |
| 3           | Priya  | 1          | 42  |
| 4           | Neha   | 2          | 25  |
| 5           | Rahul  | 2          | 28  |
| 6           | Karan  | 3          | 30  |
| 7           | Riya   | NULL       | 40  |
| 8           | Arjun  | 2          | 29  |

### Employee Hierarchy

```text
Raj (1)
|
|-- Amit (2)
|   |-- Neha (4)
|   |-- Rahul (5)
|   |-- Arjun (8)
|
|-- Priya (3)
    |-- Karan (6)

Riya (7)
```

Raj has two direct reports.

Amit has three direct reports.

Priya has one direct report.

Riya does not report to anyone and has
no direct reports.

Notice that Amit and Priya are both managers
and subordinates.

### Step 1: Perform the SELF JOIN

```sql
from Employees e1
inner join Employees e2
on e1.employee_id = e2.reports_to
```

The database logically matches every manager
with employees reporting directly to them.

### Intermediate Joined Table

| Manager ID | Manager Name | Employee ID | Employee Name | Employee Age |
|------------|--------------|-------------|---------------|--------------|
| 1          | Raj          | 2           | Amit          | 35           |
| 1          | Raj          | 3           | Priya         | 42           |
| 2          | Amit         | 4           | Neha          | 25           |
| 2          | Amit         | 5           | Rahul         | 28           |
| 2          | Amit         | 8           | Arjun         | 29           |
| 3          | Priya        | 6           | Karan         | 30           |

Six joined records are generated.

Employees who have no direct reports
do not appear in the manager role.

### Step 2: Apply GROUP BY

```sql
group by e1.employee_id
```

The joined records are divided into
three manager-level groups.

| Manager ID | Manager Name | Direct Reports | Ages |
|------------|--------------|----------------|------|
| 1          | Raj          | 2, 3           | 35, 42 |
| 2          | Amit         | 4, 5, 8        | 25, 28, 29 |
| 3          | Priya        | 6              | 30 |

### Step 3: Calculate reports_count

```sql
count(e2.reports_to)
```

Raj:

COUNT = 2

Amit:

COUNT = 3

Priya:

COUNT = 1

### Step 4: Calculate Average Age

```sql
avg(e2.age)
```

Raj:

Average = (35 + 42) / 2

= 77 / 2

= 38.5

Amit:

Average = (25 + 28 + 29) / 3

= 82 / 3

= 27.3333...

Priya:

Average = 30 / 1

= 30

### Step 5: Apply ROUND()

```sql
round(avg(e2.age))
```

| Manager | Original Average | Rounded Average |
|---------|------------------|-----------------|
| Raj     | 38.5             | 39              |
| Amit    | 27.3333          | 27              |
| Priya   | 30               | 30              |

### Step 6: Apply ORDER BY

```sql
order by e1.employee_id
```

Sort the manager-level records in ascending
order of employee ID.

### Final Output

| employee_id | name  | reports_count | average_age |
|-------------|-------|---------------|-------------|
| 1           | Raj   | 2             | 39          |
| 2           | Amit  | 3             | 27          |
| 3           | Priya | 1             | 30          |

### Important Observation

Raj has six employees below him in the
complete organizational hierarchy.

However, only Amit and Priya report
directly to him.

Therefore, Raj's reports_count is 2,
not 6.

The query does not calculate the size
of the entire management hierarchy.

## SQL Solution

```sql
# Write your MySQL query statement below

select

-- Retrieve manager information
e1.employee_id ,e1.name ,

-- Count employees reporting directly to each manager
count(e2.reports_to) as reports_count,

-- Calculate and round the average age of direct reports
round(avg(e2.age)) as average_age

from employees e1

-- Match managers with their direct reports
inner join employees e2
on e1.employee_id = e2.reports_to

-- Aggregate independently for each manager
group by e1.employee_id

-- Return managers in ascending employee ID order
order by e1.employee_id
```

The original SQL logic has been preserved.

For portability, we can explicitly group by
both e1.employee_id and e1.name.

The official table name is Employees.
Using the exact capitalization is preferable
on case-sensitive MySQL installations.

## Important Concept 1: SELF JOIN

A SELF JOIN occurs when a table is joined
with itself.

SELF JOIN is not a separate SQL keyword.

It can be implemented using ordinary
INNER JOIN or LEFT JOIN operations
with different table aliases.

### General Syntax

```sql
select a.column_name,
       b.column_name
from TableName a
join TableName b
on a.related_column = b.column_name;
```

### Why Use Aliases?

Both references contain the same column names.

Aliases distinguish the roles played by
each table reference.

In this problem:

| Alias | Role |
|-------|------|
| e1    | Manager |
| e2    | Direct report |

Therefore:

e1.name represents the manager's name.

e2.name represents the subordinate's name.

e2.age represents the subordinate's age.

### Real-World Applications

- Employee-manager relationships.
- Social network relationships.
- Comparing transactions within the same table.
- Finding duplicate records.
- Comparing consecutive dates.
- Product-category hierarchies.
- Parent-child relationships.

## Important Concept 2: INNER JOIN

INNER JOIN returns records satisfying
the join condition on both sides.

In this problem:

```sql
on e1.employee_id = e2.reports_to
```

An employee appears in the manager role
only if another record references that
employee's ID through reports_to.

Consequently, employees without direct
reports are excluded automatically.

There is no need for:

```sql
having count(e2.employee_id) >= 1
```

because every resulting manager group
already contains at least one joined row.

## Important Concept 3: Direction of the SELF JOIN

The original join condition is:

```sql
e1.employee_id = e2.reports_to
```

This means:

e1 = Manager

e2 = Subordinate

We could reverse the roles:

```sql
e1.reports_to = e2.employee_id
```

Now:

e1 = Subordinate

e2 = Manager

Both join directions can solve the problem,
provided that the SELECT, GROUP BY and
aggregate expressions use the correct aliases.

Reversing the join condition without
adjusting the remaining query would
produce incorrect results.

## Important Concept 4: Direct vs Indirect Reports

Consider this hierarchy:

```text
A
|
B
|
C
```

B reports directly to A.

C reports directly to B.

C reports indirectly to A.

A single SELF JOIN retrieves only one
level of this relationship.

Therefore:

A's direct reports = {B}

B's direct reports = {C}

To retrieve all descendants across
multiple levels, a recursive query
would be required.

The original problem does not require
recursive traversal.

## Important Concept 5: COUNT()

The original query uses:

```sql
count(e2.reports_to)
```

COUNT(column) counts non-NULL values.

Because e2.reports_to must equal a
valid manager ID for an INNER JOIN
match, it cannot be NULL in the
joined result.

Therefore, the following are equivalent
for this query:

```sql
count(e2.reports_to)
```

```sql
count(e2.employee_id)
```

```sql
count(*)
```

COUNT(DISTINCT e2.employee_id) also
produces the same result because
employee_id is unique and each matching
employee appears once per manager.

### When Would DISTINCT Be Necessary?

Suppose another table were joined that
contained multiple projects per employee.

An employee with three projects could
then appear three times in the joined result.

In that situation:

COUNT(DISTINCT e2.employee_id)

could prevent overcounting employees.

However, the average age would also need
protection against duplicated employee rows.

Pre-aggregating or deduplicating the employee
records before calculating both metrics
would be a better approach.

## Important Concept 6: AVG()

AVG() calculates the arithmetic mean
of non-NULL values.

Formula:

Average = Sum of values / Number of non-NULL values

For ages:

25, 28, 29

Average:

(25 + 28 + 29) / 3

= 27.3333...

The original query correctly uses:

```sql
avg(e2.age)
```

Using AVG(e1.age) would calculate the
manager's age repeatedly instead of
the average age of subordinates.

### AVG() and NULL

Consider a hypothetical group containing:

25, 30, NULL

AVG(age) = (25 + 30) / 2

= 27.5

COUNT(*) = 3

COUNT(age) = 2

AVG() ignores NULL ages.

Therefore, the number of direct reports
and the number of known employee ages
can differ in a nullable production schema.

If every age in a group is NULL,
AVG(age) returns NULL.

## Important Concept 7: ROUND()

ROUND() rounds a numerical value to
the specified number of decimal places.

### Syntax

```sql
round(number, decimal_places)
```

When decimal_places is omitted,
MySQL uses zero decimal places.

Examples:

```sql
select round(38.5);
-- Output: 39

select round(27.3333);
-- Output: 27

select round(29.6667);
-- Output: 30

select round(29.6667, 2);
-- Output: 29.67
```

The problem requires rounding to the
nearest integer.

Therefore:

```sql
round(avg(e2.age))
```

is equivalent to:

```sql
round(avg(e2.age), 0)
```

Because age is an integer column,
MySQL's AVG() uses exact-value arithmetic
for this calculation.

MySQL rounds exact halfway values away
from zero. Approximate floating-point
values can have different tie behavior.

### ROUND() vs FLOOR() vs CEIL()

| Value | ROUND() | FLOOR() | CEIL() |
|-------|---------|---------|--------|
| 38.2  | 38      | 38      | 39     |
| 38.5  | 39      | 38      | 39     |
| 38.8  | 39      | 38      | 39     |

FLOOR() always rounds toward negative infinity.

CEIL() always rounds toward positive infinity.

ROUND() selects the nearest value according
to the database's rounding rules.

## Important Concept 8: Functional Dependency

This is one of the most important
technical interview concepts in this solution.

The original query selects:

```sql
select e1.employee_id, e1.name
```

but groups only by:

```sql
group by e1.employee_id
```

Why is this valid?

employee_id uniquely identifies an employee.

For any particular employee_id,
there is only one associated name.

Therefore:

employee_id -> name

This relationship is called a
functional dependency.

The arrow means that employee_id
functionally determines name.

### Example

| employee_id | name  |
|-------------|-------|
| 1           | Raj   |
| 2           | Amit  |
| 3           | Priya |

Knowing employee_id = 1 is sufficient
to determine that the name is Raj.

After the SELF JOIN, the manager's
information may appear multiple times.

However, the repeated manager rows
still contain the same name.

| employee_id | name | subordinate |
|-------------|------|-------------|
| 1           | Raj  | Amit        |
| 1           | Raj  | Priya       |

Every record in the employee_id = 1
group has the same manager name.

Modern MySQL detects this dependency
when employee_id is declared as a
primary key or another suitable
unique NOT NULL key.

Therefore, name can be selected
without explicitly adding it to GROUP BY.

### More Portable Form

```sql
group by e1.employee_id, e1.name
```

Both versions produce the same result
under the problem's uniqueness constraint.

The explicit version is easier to
understand and more portable across
SQL implementations.

### Connection With Database Normalization

Functional dependencies are fundamental
to database normalization.

They help determine:

- Candidate keys.
- Primary keys.
- Partial dependencies.
- Transitive dependencies.
- Second Normal Form.
- Third Normal Form.
- Boyce-Codd Normal Form.

The primary key of a relation
functionally determines its remaining
attributes.

## Important Concept 9: ONLY_FULL_GROUP_BY

ONLY_FULL_GROUP_BY is a MySQL SQL mode
that rejects ambiguous aggregate queries.

For example:

```sql
select reports_to, name, count(*)
from Employees
group by reports_to;
```

This query attempts to retrieve an
employee name from a manager group.

However, several employees with
different names may report to
the same manager.

Therefore:

reports_to does not functionally
determine name.

MySQL can reject this query when
ONLY_FULL_GROUP_BY is enabled.

In the original solution:

e1.employee_id functionally
determines e1.name.

Therefore, the selected name
is not ambiguous under the
declared key constraint.

### Important Distinction

The fact that values happen to be
identical in a particular dataset
is not sufficient for the database
to infer functional dependency.

The database needs an appropriate
constraint or another recognized
dependency rule.

Disabling ONLY_FULL_GROUP_BY is
not a recommended way to fix
an ambiguous aggregate query.

## Important Concept 10: Why Grouping by Name Is Incorrect

Different employees can have the same name.

Consider:

| employee_id | name  |
|-------------|-------|
| 10          | Rahul |
| 20          | Rahul |

Suppose employee 10 has two reports
and employee 20 has three reports.

Grouping by name would combine
both managers into a single group.

The resulting count would be five,
which is incorrect.

Grouping by employee_id preserves
their separate identities.

Identifiers should generally be used
for entity-level grouping rather
than potentially non-unique names.

## Important Concept 11: Adjacency List Model

The Employees table represents
hierarchical data using an adjacency
list model.

Each record contains a reference
to its parent entity.

In this problem:

- Node: Employee.
- Parent: Manager.
- Parent reference: reports_to.

An illustrative production schema is:

```sql
create table Employees (
    employee_id int primary key,
    name varchar(100) not null,
    reports_to int,
    age int,

    foreign key (reports_to)
        references Employees(employee_id),

    check (
        reports_to is null
        or reports_to <> employee_id
    )
);
```

The foreign key references the
same table.

This is a self-referencing
foreign key.

The CHECK constraint prevents
an employee from reporting directly
to themselves in database versions
that enforce CHECK constraints.

However, it does not prevent
longer cycles such as:

A reports to B.

B reports to C.

C reports to A.

Additional validation would be
required to maintain an acyclic
organizational hierarchy.

This schema is a hypothetical
production extension, not an
additional LeetCode constraint.

## Important Concept 12: Data Granularity

The query operates across three
logical levels.

### Original Table

One row represents one employee.

### After SELF JOIN

One row represents a manager and
one of their direct reports.

### After GROUP BY

One row represents one manager
and their aggregated statistics.

```text
Employees
    |
    v
SELF JOIN
    |
    v
Manager-Subordinate Pairs
    |
    v
GROUP BY Manager ID
    |
    v
COUNT() + AVG() + ROUND()
    |
    v
Manager-Level Summary
```

Understanding this transformation
helps prevent counting the wrong
entity or aggregating the wrong column.

## Alternative Approach 1: Explicit GROUP BY

```sql
select e1.employee_id,
       e1.name,
       count(e2.employee_id) as reports_count,
       round(avg(e2.age), 0) as average_age
from Employees e1
join Employees e2
on e1.employee_id = e2.reports_to
group by e1.employee_id, e1.name
order by e1.employee_id;
```

### Advantages

- Explicitly groups both selected
  non-aggregate columns.
- Uses the subordinate's employee ID
  as the counting expression.
- Avoids depending on database-specific
  functional dependency recognition.
- Preserves the original logic.

This is a good interview-friendly
version of the original solution.

## Alternative Approach 2: Reverse the SELF JOIN

```sql
select m.employee_id,
       m.name,
       count(*) as reports_count,
       round(avg(e.age)) as average_age
from Employees e
join Employees m
on e.reports_to = m.employee_id
group by m.employee_id, m.name
order by m.employee_id;
```

Here:

e represents the subordinate.

m represents the manager.

The aliases communicate their roles
more explicitly than e1 and e2.

The logical relationship remains
identical.

## Alternative Approach 3: Pre-Aggregation With Derived Table

```sql
select e.employee_id,
       e.name,
       r.reports_count,
       r.average_age
from Employees e
join (
    select reports_to,
           count(*) as reports_count,
           round(avg(age)) as average_age
    from Employees
    where reports_to is not null
    group by reports_to
) r
on e.employee_id = r.reports_to
order by e.employee_id;
```

### How It Works

First, aggregate the subordinate records
according to reports_to.

### Intermediate Result

| reports_to | reports_count | average_age |
|------------|---------------|-------------|
| 1          | 2             | 39          |
| 2          | 3             | 27          |
| 3          | 1             | 30          |

At this stage, we have all required
statistics but not the manager names.

The outer JOIN retrieves manager
information from Employees.

### Advantages

- Aggregates reports before joining.
- Produces a smaller manager-level
  intermediate dataset.
- Avoids grouping manager name.
- Can be useful when managers have
  many direct reports.

Whether it is faster depends on
the database's execution plan.

## Alternative Approach 4: Common Table Expression

```sql
with report_summary as (
    select reports_to,
           count(*) as reports_count,
           round(avg(age)) as average_age
    from Employees
    where reports_to is not null
    group by reports_to
)
select e.employee_id,
       e.name,
       r.reports_count,
       r.average_age
from Employees e
join report_summary r
on e.employee_id = r.reports_to
order by e.employee_id;
```

This uses the same pre-aggregation
strategy as the derived table approach.

The CTE improves separation between:

1. Reporting-statistics calculation.
2. Manager-information retrieval.

A CTE does not automatically improve
execution performance.

## Alternative Approach 5: LEFT JOIN and HAVING

```sql
select m.employee_id,
       m.name,
       count(e.employee_id) as reports_count,
       round(avg(e.age)) as average_age
from Employees m
left join Employees e
on m.employee_id = e.reports_to
group by m.employee_id, m.name
having count(e.employee_id) > 0
order by m.employee_id;
```

LEFT JOIN initially preserves
every employee.

Employees without direct reports
receive NULL-padded subordinate rows.

COUNT(e.employee_id) returns zero
for those employees.

HAVING removes the zero-report groups.

The result is equivalent to the
original INNER JOIN solution.

### Important Warning

Using:

```sql
having count(*) > 0
```

would be incorrect here.

COUNT(*) counts the NULL-padded
LEFT JOIN row, so employees without
reports would incorrectly qualify.

The original INNER JOIN is simpler
because zero-report employees are
not required.

## Alternative Approach 6: Correlated Subqueries

```sql
select m.employee_id,
       m.name,
       (
           select count(*)
           from Employees e
           where e.reports_to = m.employee_id
       ) as reports_count,
       (
           select round(avg(e.age))
           from Employees e
           where e.reports_to = m.employee_id
       ) as average_age
from Employees m
where exists (
    select 1
    from Employees e
    where e.reports_to = m.employee_id
)
order by m.employee_id;
```

Each scalar subquery calculates
one metric for the current manager.

EXISTS checks whether the manager
has at least one direct report.

This approach is logically correct,
but repeated subordinate lookups
may be expensive without suitable
indexes or optimizer transformations.

## Alternative Approach 7: Window Functions

```sql
with report_details as (
    select reports_to,
           count(*) over (
               partition by reports_to
           ) as reports_count,
           round(avg(age) over (
               partition by reports_to
           )) as average_age
    from Employees
    where reports_to is not null
)
select distinct m.employee_id,
       m.name,
       r.reports_count,
       r.average_age
from Employees m
join report_details r
on m.employee_id = r.reports_to
order by m.employee_id;
```

Window functions calculate report
statistics while preserving the
individual subordinate records.

DISTINCT then removes repeated
manager-level output rows.

This demonstrates the difference
between GROUP BY and window functions.

However, retaining every subordinate
row is unnecessary for this problem.

The original grouped aggregation
is more direct.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| Original SELF JOIN | Concise and correct |
| Explicit GROUP BY | Portability and clarity |
| Reversed SELF JOIN | Descriptive aliases |
| Derived Table | Pre-aggregation |
| CTE | Readable processing stages |
| LEFT JOIN + HAVING | Demonstrates zero-report handling |
| Correlated Subqueries | Independent per-manager calculations |
| Window Functions | Preserves individual records |

The original approach is appropriate
and requires no logical optimization.

No alternative is universally faster.

## Common Incorrect Approaches

### 1. Calculating the Manager's Average Age

```sql
round(avg(e1.age)) as average_age
```

e1 represents the manager.

The manager's age is repeated
for every joined subordinate.

For Raj, this would return 50
instead of 39.

Correct:

```sql
round(avg(e2.age))
```

### 2. Using the Wrong Join Condition

```sql
on e1.employee_id = e2.employee_id
```

This matches employees with themselves.

It does not identify reporting
relationships.

Correct:

```sql
on e1.employee_id = e2.reports_to
```

### 3. Grouping by Subordinate ID

```sql
group by e2.employee_id
```

This creates one group per subordinate.

The problem requires one group
per manager.

### 4. Grouping by Manager Name

```sql
group by e1.name
```

Different managers can have
identical names.

Their records could be incorrectly
combined.

Use employee_id as the grouping key.

### 5. Filtering Managers Using reports_to IS NOT NULL

```sql
where e1.reports_to is not null
```

This excludes top-level managers
who do not report to anyone.

A manager can have NULL reports_to
and still have several subordinates.

### 6. Using LEFT JOIN Without Filtering

A LEFT JOIN without HAVING would
include employees with zero reports.

The problem only asks for managers
with at least one direct report.

### 7. Using COUNT(*) Incorrectly After LEFT JOIN

COUNT(*) counts unmatched
NULL-padded rows.

Use COUNT(e2.employee_id) when
zero-report employees are preserved.

### 8. Using SUM(age)

```sql
round(sum(e2.age))
```

This calculates the total age,
not the average age.

Use AVG().

### 9. Rounding Individual Ages Before Averaging

```sql
avg(round(e2.age))
```

Rounding must be applied to the
calculated average.

The original ages are integers
already, so rounding each one
does not satisfy the final
rounding requirement.

Correct:

```sql
round(avg(e2.age))
```

### 10. Counting Indirect Reports

A recursive query that counts
every descendant would incorrectly
include indirect reports.

The problem explicitly requires
direct reports only.

### 11. Missing ORDER BY

GROUP BY does not guarantee
sorted output.

The final ORDER BY employee_id
must be present.

### 12. Adding a Five-Report Threshold

```sql
having count(*) >= 5
```

This condition belongs to a different
problem: Managers With at Least
5 Direct Reports.

Here, even one direct report is
sufficient for an employee to
qualify as a manager.

## Logical Query Execution Order

The simplified logical order is:

1. FROM:
   Access the manager-side Employees table.

2. INNER JOIN:
   Match managers and their direct reports.

3. ON:
   Establish employee_id = reports_to.

4. GROUP BY:
   Create one group per manager.

5. Aggregate evaluation:
   Calculate COUNT() and AVG().

6. Scalar expression evaluation:
   Apply ROUND() to the average.

7. SELECT:
   Return manager information and statistics.

8. ORDER BY:
   Sort by employee_id.

The ON condition is part of the join
operation, not an independent physical
processing phase.

The optimizer may choose a different
physical execution strategy.

## Mathematical Proof of Correctness

Let E represent the set of employees.

For every manager m, define:

R(m) = {e belonging to E such that
        e.reports_to = m.employee_id}

R(m) contains exactly the employees
reporting directly to manager m.

The INNER JOIN generates one record
for each employee in R(m).

Because employee_id uniquely identifies
each employee, no subordinate is
duplicated within the joined group
under the original schema.

If R(m) is empty, the INNER JOIN
generates no records for manager m.

Therefore, only employees with at least
one direct report appear in the result.

After grouping by manager ID:

COUNT(e2.reports_to) = |R(m)|

For non-NULL employee ages:

AVG(e2.age) =
Sum of known report ages /
Number of reports with known ages

ROUND() produces the required
integer-rounded average.

Finally, ORDER BY sorts the results
by manager employee ID.

Hence, the query returns the correct
manager information, direct-report
count and rounded average age.

## Complexity Analysis

Let:

- N = Total number of employees.
- M = Number of employees having direct reports.
- R = Number of valid direct-report relationships.

Each employee has at most one
reports_to value.

Therefore:

R <= N

M <= R

### Naive Nested-Loop SELF JOIN

If the database compares every manager
candidate against every employee:

Time Complexity: O(N²)

This is a possible naive execution
strategy without suitable indexing.

### Indexed Nested-Loop Join

The employee_id primary key can support
indexed manager lookups.

For each employee with a non-NULL
reports_to value, the database may
look up the corresponding manager.

A possible cost is:

O(N log(N + 1))

before additional grouping and sorting.

### Hash-Based Join and Aggregation

Under an efficient hash-join strategy:

- Build employee lookup: O(N)
- Match reporting relationships: O(N)
- Group and aggregate: O(R)

Expected processing time:

O(N)

Sorting the final M managers:

O(M log M)

Possible overall time:

O(N + M log M)

### Auxiliary Space

A hash join may require O(N)
lookup storage.

Manager-level aggregation may
require O(M) storage.

Additional intermediate buffers
depend on the execution strategy.

### Important Clarification

These are possible algorithmic
execution strategies, not guaranteed
MySQL execution complexities.

Actual performance depends on:

- Indexes.
- Join algorithms.
- Data distribution.
- Number of managers.
- Number of direct reports.
- Available memory.
- Database optimizer decisions.

## Performance Considerations

### 1. Existing Employee Primary Key

```sql
primary key (employee_id)
```

The primary key supports efficient
employee lookups.

It can help retrieve a manager
from the reports_to value.

### 2. Index on reports_to

A possible production index is:

```sql
create index idx_employees_reports_to
on Employees(reports_to);
```

This index may support:

- Finding a manager's direct reports.
- Employee-manager joins.
- Grouping subordinate records.
- Hierarchical traversal.

If a self-referencing foreign key
already exists, check whether the
database has created a suitable
supporting index before adding another.

### 3. Covering Index

For report-statistics queries,
a possible covering index is:

```sql
create index idx_reports_to_age
on Employees(reports_to, age);
```

This contains both columns required
for the pre-aggregation approach.

It may support calculating report
counts and average ages using
index entries.

Manager names still require retrieval
from the manager-side Employees record.

Indexes increase storage usage
and write-maintenance costs.

### 4. Pre-Aggregation Before Joining

The original query joins individual
employee records before aggregation.

The derived table alternative first
reduces subordinate records into
manager-level statistics.

This may reduce the number of rows
participating in the final JOIN.

However, the optimizer may choose
similar or different strategies
for both formulations.

Performance must be measured.

### 5. Avoid Unnecessary DISTINCT

Each subordinate has a unique employee_id
and at most one reports_to value.

Under the original join, each employee
contributes at most one matching
manager-subordinate pair.

DISTINCT is unnecessary for counting.

### 6. Inspect the Execution Plan

```sql
explain
select e1.employee_id,
       e1.name,
       count(e2.reports_to) as reports_count,
       round(avg(e2.age)) as average_age
from Employees e1
join Employees e2
on e1.employee_id = e2.reports_to
group by e1.employee_id
order by e1.employee_id;
```

EXPLAIN can help inspect:

- Table access methods.
- Selected indexes.
- Join order.
- Estimated rows examined.
- Grouping operations.
- Temporary table usage.
- Sorting operations.

EXPLAIN ANALYZE, where supported,
provides actual execution statistics.

Additional indexes are not required
for the original LeetCode submission.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Manager has exactly one report | Included |
| Manager has multiple reports | Count all direct reports |
| Employee has no direct reports | Excluded |
| Top-level manager has NULL reports_to | Included if they have reports |
| Manager reports to another manager | Evaluate normally |
| Multiple managers have the same name | Keep separate by employee_id |
| Average age is 38.5 | Round to 39 |
| Average age is already an integer | Preserve that integer |
| Average age is 27.33 | Round to 27 |
| Manager has indirect reports | Do not count them |
| Every employee has NULL reports_to | Empty result |
| Employees table is empty | Empty result |
| Employee records are unordered | ORDER BY sorts the output |
| Employee IDs are non-consecutive | Process normally |
| A report has NULL age, if permitted | Count the report but ignore age in AVG() |
| Every report age is NULL, if permitted | average_age is NULL |

In a production hierarchy, orphan manager
references, self-reporting and cycles should
also be validated.

## Connection With DSA and Competitive Programming

The problem can be modeled using a
directed graph or adjacency list.

Each employee points to their
immediate manager.

We can maintain a mapping from
manager IDs to their report statistics.

### C++ Equivalent

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Employee {
    int id;
    string name;
    optional<int> reportsTo;
    int age;
};

struct ReportStats {
    int count = 0;
    long long totalAge = 0;
};

struct ManagerResult {
    int id;
    string name;
    int reportsCount;
    int averageAge;
};

vector<ManagerResult> managerSummary(
    const vector<Employee>& employees
) {
    unordered_map<int, string> names;
    unordered_map<int, ReportStats> stats;

    // Store employee information
    for (const auto& e : employees) {
        names[e.id] = e.name;
    }

    // Aggregate direct reports by manager ID
    for (const auto& e : employees) {
        if (!e.reportsTo.has_value()) {
            continue;
        }

        int managerId = e.reportsTo.value();

        // Ignore invalid manager references
        if (!names.count(managerId)) {
            continue;
        }

        stats[managerId].count++;
        stats[managerId].totalAge += e.age;
    }

    vector<ManagerResult> result;

    // Calculate manager-level summaries
    for (const auto& [managerId, s] : stats) {
        int averageAge = static_cast<int>(
            round(
                static_cast<double>(s.totalAge)
                / s.count
            )
        );

        result.push_back({
            managerId,
            names.at(managerId),
            s.count,
            averageAge
        });
    }

    // Sort by manager ID
    sort(
        result.begin(),
        result.end(),
        [](const ManagerResult& a,
           const ManagerResult& b) {
            return a.id < b.id;
        }
    );

    return result;
}
```

This example requires C++17 or later
and assumes all employee ages are known.

Expected Time Complexity:

O(N + M log M)

Auxiliary Space Complexity:

O(N + M)

Hash operations are assumed to
be efficient.

### SQL vs C++ Mapping

| SQL | C++ |
|-----|-----|
| SELF JOIN | Manager ID lookup |
| GROUP BY | unordered_map |
| COUNT() | Increment counter |
| SUM(age) | Accumulate ages |
| AVG() | Total age / count |
| ROUND() | std::round() |
| ORDER BY | std::sort() |

No BFS or DFS is required for
direct-report counting.

BFS or DFS becomes useful when
calculating all descendants across
multiple hierarchy levels.

## Interview Follow-up Questions

### 1. Why did you use a SELF JOIN?

Managers and their subordinates
are stored in the same table.

The SELF JOIN allows the table to
be accessed in both roles.

### 2. Is SELF JOIN a separate SQL keyword?

No.

It is an ordinary join operation
where the same table is referenced
using different aliases.

### 3. What do e1 and e2 represent?

e1 represents the manager.

e2 represents the direct report.

### 4. Why does the join condition work?

e2.reports_to contains the employee ID
of the manager to whom e2 reports.

Matching it with e1.employee_id
establishes the relationship.

### 5. Why INNER JOIN instead of LEFT JOIN?

Only employees with at least one
direct report should be included.

INNER JOIN automatically excludes
employees without matching reports.

### 6. Can an employee with NULL reports_to
be a manager?

Yes.

NULL reports_to means that employee
does not report to anyone.

It does not mean other employees
cannot report to them.

### 7. Can an employee be both a manager
and a subordinate?

Yes.

An employee may report to a manager
while also managing other employees.

### 8. Why not use AVG(e1.age)?

e1 represents the manager.

The required calculation concerns
the ages of e2 records.

### 9. Why use COUNT(e2.reports_to)?

Every matching subordinate row
contains a non-NULL reports_to
value equal to the manager ID.

Counting those values gives the
number of direct reports.

### 10. Can COUNT(*) replace it?

Yes, in the original INNER JOIN.

Every joined row represents one
valid manager-subordinate pair.

### 11. Is COUNT(DISTINCT) necessary?

No.

Employee IDs are unique and the
join does not multiply a subordinate
within the same manager group.

### 12. Why group by employee_id?

It uniquely identifies the manager.

Grouping by name could combine
different employees sharing a name.

### 13. Why is name allowed in SELECT
without being included in GROUP BY?

The employee_id primary key
functionally determines name.

Modern MySQL recognizes this
dependency.

### 14. What is functional dependency?

Attribute A functionally determines
attribute B when each value of A
corresponds to exactly one value of B.

For example:

employee_id -> name

### 15. What is ONLY_FULL_GROUP_BY?

A MySQL mode that prevents ambiguous
selection of non-aggregate columns
in grouped queries unless appropriate
dependency or single-value rules apply.

### 16. How can the original GROUP BY
be made more portable?

```sql
group by e1.employee_id, e1.name
```

Explicitly grouping both columns
produces the same result.

### 17. Why is HAVING unnecessary?

INNER JOIN guarantees that every
resulting manager group has at
least one subordinate.

### 18. Does AVG() include NULL values?

No.

AVG() ignores NULL input values.

COUNT(employee_id) can therefore
differ from the number of ages
used in the average.

### 19. What is the difference between
ROUND() and FLOOR()?

ROUND() calculates the nearest
rounded value.

FLOOR() always rounds toward
negative infinity.

For 38.5:

ROUND() = 39

FLOOR() = 38

### 20. How would you return the average
age rounded to two decimal places?

```sql
round(avg(e2.age), 2)
```

### 21. How would you find managers with
at least five direct reports?

```sql
select m.employee_id,
       m.name,
       count(e.employee_id) as reports_count
from Employees m
join Employees e
on m.employee_id = e.reports_to
group by m.employee_id, m.name
having count(e.employee_id) >= 5;
```

This is closely related to LeetCode 570.

### 22. How would you include every employee,
including those with zero direct reports?

```sql
select m.employee_id,
       m.name,
       count(e.employee_id) as reports_count,
       round(avg(e.age)) as average_age
from Employees m
left join Employees e
on m.employee_id = e.reports_to
group by m.employee_id, m.name
order by m.employee_id;
```

LEFT JOIN preserves every employee.

Employees without reports have
reports_count = 0 and average_age = NULL.

NULL correctly represents the absence
of an average unless a different
business convention is specified.

### 23. How would you find employees
who do not manage anyone?

```sql
select m.employee_id,
       m.name
from Employees m
where not exists (
    select 1
    from Employees e
    where e.reports_to = m.employee_id
);
```

This is an anti-join pattern.

### 24. How would you find employees
who do not report to anyone?

```sql
select employee_id, name
from Employees
where reports_to is null;
```

These employees are roots in a
valid organizational hierarchy.

### 25. How would you display every employee
along with their manager's name?

```sql
select e.employee_id,
       e.name as employee_name,
       m.name as manager_name
from Employees e
left join Employees m
on e.reports_to = m.employee_id;
```

LEFT JOIN retains top-level employees
even when they have no manager.

### 26. How would you find employees
older than their managers?

```sql
select e.employee_id,
       e.name,
       e.age,
       m.name as manager_name,
       m.age as manager_age
from Employees e
join Employees m
on e.reports_to = m.employee_id
where e.age > m.age;
```

The SELF JOIN provides access to
both ages for direct comparison.

### 27. How would you calculate the youngest,
oldest and average subordinate ages?

```sql
select m.employee_id,
       m.name,
       min(e.age) as youngest_age,
       max(e.age) as oldest_age,
       round(avg(e.age), 2) as average_age
from Employees m
join Employees e
on m.employee_id = e.reports_to
group by m.employee_id, m.name;
```

Multiple aggregate functions operate
independently over the same group.

### 28. How would you find the manager
with the most direct reports?

```sql
select m.employee_id,
       m.name,
       count(e.employee_id) as reports_count
from Employees m
join Employees e
on m.employee_id = e.reports_to
group by m.employee_id, m.name
order by reports_count desc,
         m.employee_id asc
limit 1;
```

The secondary ordering provides
deterministic tie-breaking.

### 29. How would you return all managers
tied for the highest report count?

```sql
with manager_counts as (
    select reports_to,
           count(*) as reports_count
    from Employees
    where reports_to is not null
    group by reports_to
),
valid_managers as (
    select e.employee_id,
           e.name,
           m.reports_count
    from Employees e
    join manager_counts m
    on e.employee_id = m.reports_to
)
select employee_id,
       name,
       reports_count
from valid_managers
where reports_count = (
    select max(reports_count)
    from valid_managers
)
order by employee_id;
```

Unlike LIMIT 1, this preserves
all maximum-count ties.

### 30. How would you find managers whose
reports have an average age above 35?

```sql
select m.employee_id,
       m.name,
       round(avg(e.age), 2) as average_age
from Employees m
join Employees e
on m.employee_id = e.reports_to
group by m.employee_id, m.name
having avg(e.age) > 35;
```

Use the unrounded average for filtering
unless the requirement explicitly
specifies comparison after rounding.

### 31. How would you calculate the age
difference between each manager and
their average subordinate age?

```sql
select m.employee_id,
       m.name,
       round(
           m.age - avg(e.age),
           2
       ) as average_age_difference
from Employees m
join Employees e
on m.employee_id = e.reports_to
group by m.employee_id, m.name, m.age;
```

A positive difference means the manager
is older than the average subordinate.

### 32. How would you retrieve employees
reporting directly to manager 1?

```sql
select employee_id, name, age
from Employees
where reports_to = 1;
```

No SELF JOIN is required because
the manager ID is already known.

### 33. How would you retrieve all direct
and indirect reports of manager 1?

Use a recursive CTE.

The following assumes a valid,
acyclic reporting hierarchy.

```sql
with recursive hierarchy as (
    select employee_id,
           name,
           reports_to,
           1 as depth
    from Employees
    where reports_to = 1

    union all

    select e.employee_id,
           e.name,
           e.reports_to,
           h.depth + 1
    from Employees e
    join hierarchy h
    on e.reports_to = h.employee_id
)
select employee_id,
       name,
       reports_to,
       depth
from hierarchy
order by depth, employee_id;
```

The anchor query retrieves direct reports.

The recursive query retrieves reports
of previously discovered employees.

For the dry-run example, Raj has:

- Depth 1: Amit, Priya
- Depth 2: Neha, Rahul, Karan, Arjun

This produces six descendants.

The original problem requires only
the two employees at depth 1.

### 34. How would you calculate total
direct and indirect reports for every manager?

```sql
with recursive descendants as (
    select m.employee_id as manager_id,
           e.employee_id as subordinate_id,
           1 as depth
    from Employees m
    join Employees e
    on m.employee_id = e.reports_to

    union all

    select d.manager_id,
           e.employee_id,
           d.depth + 1
    from descendants d
    join Employees e
    on e.reports_to = d.subordinate_id
)
select manager_id,
       count(*) as total_reports
from descendants
group by manager_id
order by manager_id;
```

For the dry-run example:

| manager_id | total_reports |
|------------|---------------|
| 1          | 6             |
| 2          | 3             |
| 3          | 1             |

This assumes an acyclic hierarchy
with one manager per employee.

A production implementation must
handle cycles and recursion limits.

### 35. What is the complexity of recursive
hierarchy traversal?

Traversing the descendants of one
manager visits each reachable employee
once under a valid tree structure.

For all managers, however, the same
employee may appear as a descendant
of multiple ancestors.

A chain of N employees can contain
O(N²) ancestor-descendant pairs.

Computing every manager's full
descendant list can therefore be
substantially more expensive than
counting direct reports.

### 36. Can a foreign key prevent reporting cycles?

No.

A self-referencing foreign key ensures
that referenced managers exist.

It does not ensure that the hierarchy
is acyclic.

Cycle prevention requires additional
business validation.

### 37. What is an adjacency list?

An adjacency list represents hierarchical
or graph relationships using references
between nodes.

The reports_to column is a parent
reference in this database model.

### 38. What other database models can
represent hierarchical data?

Common approaches include:

- Adjacency list.
- Materialized path.
- Closure table.
- Nested set model.

Each provides different trade-offs
between storage, traversal performance
and hierarchy-update complexity.

### 39. What index would you recommend
for the original problem?

An index beginning with reports_to
may support subordinate lookups.

The existing employee_id primary key
supports manager lookups.

A composite index on (reports_to, age)
may also help pre-aggregated reporting.

### 40. Is pre-aggregation always faster
than joining first?

No.

Pre-aggregation may reduce intermediate
join rows, but performance depends on
indexes, data distribution and the
database optimizer.

### 41. How would you maintain reporting
statistics for millions of employees?

Possible approaches include:

- Appropriate indexes.
- Manager-level summary tables.
- Incremental aggregation.
- Transactional updates when employees
  change managers.
- Periodic reconciliation.
- Execution-plan analysis.

The design depends on reporting
frequency and consistency requirements.

## Production System Design: Employee Hierarchies

This section is a hypothetical
system design extension.

### Approach 1: Adjacency List

```text
Employees(employee_id, reports_to, ...)
```

Advantages:

- Simple schema.
- Easy to update an employee's manager.
- Efficient direct-report queries.

Disadvantages:

- Recursive traversal is required
  for deep hierarchical queries.

This is the model used by the
original problem.

### Approach 2: Closure Table

```sql
create table EmployeeHierarchy (
    ancestor_id int not null,
    descendant_id int not null,
    depth int not null,
    primary key (ancestor_id, descendant_id)
);
```

A closure table stores ancestor-descendant
relationships explicitly.

Illustrative records:

| ancestor_id | descendant_id | depth |
|-------------|---------------|-------|
| 1           | 2             | 1     |
| 1           | 3             | 1     |
| 1           | 4             | 2     |
| 1           | 5             | 2     |
| 2           | 4             | 1     |
| 2           | 5             | 1     |

Advantages:

- Efficient descendant queries.
- Efficient ancestor queries.
- Supports depth-based filtering.

Disadvantages:

- Additional storage.
- More complicated hierarchy updates.
- Potential quadratic storage in
  deeply nested hierarchies.

### Approach 3: Precomputed Manager Statistics

```sql
create table ManagerSummary (
    employee_id int primary key,
    reports_count bigint not null,
    known_age_count bigint not null,
    total_report_age bigint not null
);
```

Store the total age and known-age count
rather than only the rounded average.

The current average can be calculated as:

```sql
round(
    total_report_age /
    nullif(known_age_count, 0)
)
```

This avoids accumulating rounding
errors when employees are added,
removed or reassigned.

If age is derived from date of birth,
the summary must also account for
age changes over time.

### Approach 4: Manager Reassignment

Suppose an employee moves from
manager A to manager B.

A production transaction may need to:

1. Update the employee's reports_to.
2. Decrement manager A's report count.
3. Increment manager B's report count.
4. Update both managers' age summaries.
5. Validate that the new hierarchy
   does not introduce a cycle.

The operation should preserve
consistency across all affected records.

## Relationship With Previous Problems

### 570. Managers With at Least 5 Direct Reports

Both problems use a SELF JOIN to
establish employee-manager relationships.

LeetCode 570 additionally filters
manager groups using:

```sql
having count(*) >= 5
```

The current problem returns managers
with at least one report and calculates
both count and average age.

### 1075. Project Employees I

Used AVG() and ROUND() to calculate
average employee experience.

The current problem applies the same
aggregation pattern to subordinate ages.

### 1729. Find Followers Count

Used GROUP BY and COUNT() to calculate
directional relationship statistics.

Employee-manager relationships are
also directional.

However, each employee has at most
one immediate manager in this schema.

Follower relationships can be
many-to-many.

### 596. Classes With at Least 5 Students

Used GROUP BY and HAVING to filter
aggregate counts.

The current problem does not require
HAVING because INNER JOIN already
excludes zero-report managers.

### 1280. Students and Examinations

Used LEFT JOIN and COUNT(column)
to preserve entities without
matching records.

The zero-report extension of the
current problem uses the same technique.

### 197. Rising Temperature

Used a SELF JOIN to compare records
from different dates.

The current problem uses a SELF JOIN
to establish hierarchical relationships.

### 1070. Product Sales Analysis III

Demonstrated the risks of selecting
non-grouped columns in aggregate queries.

In that problem, product_id does not
determine individual sale quantity
or price.

In the current problem, employee_id
does determine the employee name.

This distinction demonstrates why
functional dependency matters.

## Key Takeaways

- SELF JOIN joins a table with itself.
- Table aliases distinguish logical roles.
- INNER JOIN returns matching relationships.
- Employee-manager relationships are directional.
- Direct reports and indirect reports differ.
- NULL reports_to does not prevent management.
- COUNT() calculates the number of matching records.
- AVG() calculates the arithmetic mean of non-NULL values.
- ROUND() rounds the final average.
- ROUND(value) is equivalent to ROUND(value, 0).
- COUNT(*) is equivalent to COUNT(column) when
  the counted column cannot be NULL.
- LEFT JOIN requires careful NULL-aware counting.
- Group entities using stable unique identifiers.
- Functional dependencies determine whether
  selected non-grouped columns are unambiguous.
- Primary keys functionally determine other attributes.
- ONLY_FULL_GROUP_BY prevents ambiguous aggregation.
- GROUP BY does not guarantee result ordering.
- ORDER BY is required for deterministic key ordering.
- Pre-aggregation can reduce intermediate join rows.
- Adjacency lists represent parent-child relationships.
- Recursive CTEs support multi-level hierarchy traversal.
- Self-referencing foreign keys do not prevent cycles.
- Closure tables trade storage for traversal efficiency.
- Direct-report statistics do not require BFS or DFS.
- Indexes on reports_to may improve hierarchy queries.
- SQL performance depends on the physical execution plan.
