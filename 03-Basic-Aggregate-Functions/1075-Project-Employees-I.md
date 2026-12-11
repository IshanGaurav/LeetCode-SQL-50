# 1075. Project Employees I

## Problem Link

[LeetCode - Project Employees I](https://leetcode.com/problems/project-employees-i/)

**Difficulty:** Easy

**SQL Concepts:** LEFT JOIN, INNER JOIN, AVG(), ROUND(), GROUP BY, Aggregate Functions, Composite Primary Keys, Foreign Keys, Many-to-Many Relationships

## Problem Understanding

We are given two tables:

### Project

| Column      | Data Type |
|-------------|-----------|
| project_id  | int       |
| employee_id | int       |

- (project_id, employee_id) is the composite primary key.
- employee_id references the Employee table.
- Each record represents an employee's assignment
  to a particular project.
- A project can have multiple employees.
- An employee can work on multiple projects.

### Employee

| Column           | Data Type |
|------------------|-----------|
| employee_id      | int       |
| name             | varchar   |
| experience_years | int       |

- employee_id is the primary key.
- Each record contains information about an employee.
- experience_years is guaranteed to be non-NULL.

We need to calculate the average years of experience
of employees working on each project.

The average must be rounded to two decimal places.

The output must contain:

- project_id
- average_years

The result can be returned in any order.

## Intuition

The Project table contains information about which
employees are assigned to each project.

However, their experience is stored in the Employee
table.

Since both tables contain employee_id, we can join
them using this common column.

After joining, every project assignment will have
the corresponding employee's experience.

We can then group the records according to project_id
and use AVG() to calculate the average experience
of employees within each project.

Finally, ROUND() rounds the calculated average
to two decimal places.

Unlike the previous problem, Average Selling Price,
this problem requires a simple arithmetic average
rather than a weighted average.

Every employee assigned to a project contributes
equally to that project's average.

## Observations

- project_id identifies a particular project.
- employee_id connects the two tables.
- A project may contain multiple employees.
- An employee may participate in multiple projects.
- Employee experience is available in the Employee table.
- Every project assignment references an existing employee.
- LEFT JOIN and INNER JOIN produce equivalent results
  under the given foreign key relationship.
- AVG() calculates the arithmetic mean.
- GROUP BY calculates the average independently
  for each project.
- ROUND(value, 2) rounds the result to two decimal places.
- experience_years is guaranteed to be non-NULL.
- The employee name is unnecessary for the calculation.
- DISTINCT is unnecessary because each project-employee
  combination is unique.
- Employees with equal experience must both be counted.
- Employees not assigned to any project do not contribute
  to the result.
- No WHERE or ORDER BY clause is required.

## Approach

1. Access the Project table and assign the alias p.
2. Access the Employee table and assign the alias e.
3. Perform a LEFT JOIN between the two tables.
4. Match records using e.employee_id = p.employee_id.
5. Group the resulting records by p.project_id.
6. Calculate the average employee experience using AVG().
7. Round the calculated average to two decimal places.
8. Rename the calculated column to average_years.
9. Return the result for every project.

## Dry Run

### Example Input: Project

| project_id | employee_id |
|------------|-------------|
| 1          | 101         |
| 1          | 102         |
| 1          | 103         |
| 2          | 101         |
| 2          | 104         |
| 3          | 102         |
| 3          | 103         |
| 3          | 104         |

### Example Input: Employee

| employee_id | name    | experience_years |
|-------------|---------|------------------|
| 101         | Alice   | 3                |
| 102         | Bob     | 2                |
| 103         | Charlie | 5                |
| 104         | David   | 4                |
| 105         | Emily   | 8                |

Emily is not assigned to any project.

Alice works on projects 1 and 2.

### Step 1: Perform LEFT JOIN

Joining condition:

e.employee_id = p.employee_id

Each project assignment is matched with its
corresponding employee.

### Intermediate Joined Table

| project_id | employee_id | name    | experience_years |
|------------|-------------|---------|------------------|
| 1          | 101         | Alice   | 3                |
| 1          | 102         | Bob     | 2                |
| 1          | 103         | Charlie | 5                |
| 2          | 101         | Alice   | 3                |
| 2          | 104         | David   | 4                |
| 3          | 102         | Bob     | 2                |
| 3          | 103         | Charlie | 5                |
| 3          | 104         | David   | 4                |

Emily does not appear because she has no
corresponding project assignment.

Alice appears twice because she is assigned
to two different projects.

This is expected behavior.

### Step 2: Apply GROUP BY

Group records according to p.project_id.

Project 1:

- Alice: 3 years
- Bob: 2 years
- Charlie: 5 years

Project 2:

- Alice: 3 years
- David: 4 years

Project 3:

- Bob: 2 years
- Charlie: 5 years
- David: 4 years

### Step 3: Calculate AVG()

Formula:

Average Experience =
Total Years of Experience / Number of Employees

Project 1:

(3 + 2 + 5) / 3

= 10 / 3

= 3.333333...

Project 2:

(3 + 4) / 2

= 7 / 2

= 3.5

Project 3:

(2 + 5 + 4) / 3

= 11 / 3

= 3.666666...

### Step 4: Apply ROUND()

| project_id | Total Experience | Employees | Average | Rounded Average |
|------------|------------------|-----------|---------|-----------------|
| 1          | 10               | 3         | 3.333...| 3.33            |
| 2          | 7                | 2         | 3.5     | 3.50            |
| 3          | 11               | 3         | 3.666...| 3.67            |

### Final Output

| project_id | average_years |
|------------|---------------|
| 1          | 3.33          |
| 2          | 3.50          |
| 3          | 3.67          |

## SQL Solution

```sql
-- Retrieve the project ID and calculate average experience
select p.project_id  , round(avg(e.experience_years ),2) as average_years

from Project p

-- Combine project assignments with employee details
left join Employee e

-- Match employees using their unique employee IDs
on e.employee_id =p.employee_id

-- Calculate the average experience separately for each project
group by p.project_id
```

## Important Concept 1: AVG()

AVG() is an aggregate function that calculates
the arithmetic mean of non-NULL numeric values.

### Syntax

```sql
AVG(expression)
```

Mathematically:

AVG(x) = SUM(x) / Number of Non-NULL Values

### Example

| experience_years |
|------------------|
| 2                |
| 4                |
| 6                |

```sql
select avg(experience_years)
from Employee;
```

For these illustrative values:

(2 + 4 + 6) / 3 = 4

### AVG() and NULL

Consider:

| experience_years |
|------------------|
| 2                |
| NULL             |
| 6                |

The average is:

(2 + 6) / 2 = 4

It is not:

(2 + 0 + 6) / 3

AVG() ignores NULL values rather than treating
them as zero.

If every input value is NULL, AVG() returns NULL.

In the original problem, experience_years is
guaranteed to be non-NULL, so additional NULL
handling is unnecessary.

## Important Concept 2: ROUND()

ROUND() rounds a numeric value to a specified
number of decimal places.

### Syntax

```sql
ROUND(number, decimal_places)
```

### Examples

```sql
select round(3.333333, 2);
-- Output: 3.33

select round(3.666666, 2);
-- Output: 3.67

select round(5.125, 2);
-- Output: 5.13
```

The final example uses an exact decimal value.

In MySQL, approximate floating-point values can
have different rounding behavior at halfway points.

### Application in This Problem

```sql
round(avg(e.experience_years), 2)
```

The average is calculated first.

The final result is then rounded to two decimal
places.

ROUND() performs numeric rounding rather than
converting the result into a formatted string.

## Important Concept 3: LEFT JOIN vs INNER JOIN

| Feature | LEFT JOIN | INNER JOIN |
|---------|-----------|------------|
| Matching records | Included | Included |
| Unmatched left rows | Included | Excluded |
| Unmatched right rows | Excluded | Excluded |
| NULL padding | Yes | No |
| Correct for this problem | Yes | Yes |

The original solution uses:

```sql
from Project p
left join Employee e
on e.employee_id = p.employee_id
```

LEFT JOIN preserves all project assignment records.

However, the problem establishes a foreign key
relationship between Project.employee_id and
Employee.employee_id.

Therefore, every assignment has a corresponding
employee under the problem constraints.

No unmatched project assignments are expected.

Consequently, INNER JOIN produces the same result.

### INNER JOIN Version

```sql
select p.project_id,
       round(avg(e.experience_years), 2) as average_years
from Project p
inner join Employee e
on p.employee_id = e.employee_id
group by p.project_id;
```

INNER JOIN is a natural choice because only valid
employee assignments need to be considered.

The original LEFT JOIN remains correct.

Neither join type is guaranteed to be faster in
every execution plan.

## Important Concept 4: GROUP BY

GROUP BY divides records into groups based on
specified column values.

```sql
group by p.project_id
```

This creates one group for each project.

AVG() then calculates a separate average for
each group.

### Without GROUP BY

```sql
select round(avg(e.experience_years), 2) as average_years
from Project p
join Employee e
on p.employee_id = e.employee_id;
```

This calculates a single average across all
project assignments.

Using the dry-run example:

(3 + 2 + 5 + 3 + 4 + 2 + 5 + 4) / 8

= 28 / 8

= 3.50

However, the problem requires separate averages
for projects 1, 2 and 3.

Therefore, GROUP BY is essential.

## Important Concept 5: Arithmetic Mean vs Weighted Average

In the previous problem, Average Selling Price,
different quantities were sold at different prices.

The calculation required a weighted average:

SUM(price * units) / SUM(units)

In this problem, every assigned employee
contributes equally to the project's average.

Therefore, we can directly use:

AVG(experience_years)

### Comparison

| Feature | Arithmetic Mean | Weighted Average |
|---------|-----------------|------------------|
| Importance of each value | Equal | Depends on weight |
| SQL expression | AVG(value) | SUM(value * weight) / SUM(weight) |
| Previous problem: Average Selling Price | No | Yes |
| Current problem: Project Employees I | Yes | No |

### When Would Weighted Average Be Required Here?

Suppose employees contribute different numbers
of working hours to a project.

A different analytical requirement might ask
for experience weighted by working hours.

| Employee | Experience | Hours Worked |
|----------|------------|--------------|
| Alice    | 3          | 90           |
| Bob      | 7          | 10           |

Arithmetic Average:

(3 + 7) / 2 = 5.00

Hours-Weighted Average:

(3 * 90 + 7 * 10) / (90 + 10)

= 340 / 100

= 3.40

The results are different.

The original problem does not provide working
hours or require weighting.

## Important Concept 6: Composite Primary Key

The Project table uses the following composite
primary key:

```sql
PRIMARY KEY (project_id, employee_id)
```

The combination of project_id and employee_id
must be unique.

Neither column is necessarily unique independently.

For example:

| project_id | employee_id |
|------------|-------------|
| 1          | 101         |
| 1          | 102         |
| 2          | 101         |

All three records are valid.

Employee 101 can work on multiple projects.

Project 1 can contain multiple employees.

However, another record containing:

(1, 101)

would violate the composite primary key constraint.

This prevents an employee from being counted
multiple times within the same project because
of duplicate assignments.

## Important Concept 7: Foreign Key

A foreign key establishes a relationship between
tables and helps maintain referential integrity.

The relationship can be represented as:

```sql
FOREIGN KEY (employee_id)
REFERENCES Employee(employee_id)
```

This ensures that project assignments refer to
existing employees.

### Illustrative Schema

```sql
CREATE TABLE Employee (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    experience_years INT NOT NULL
);

CREATE TABLE Project (
    project_id INT,
    employee_id INT,
    PRIMARY KEY (project_id, employee_id),
    FOREIGN KEY (employee_id)
        REFERENCES Employee(employee_id)
);
```

The example illustrates the keys and relationships
used in the problem.

## Important Concept 8: Many-to-Many Relationships

An employee can work on multiple projects.

A project can contain multiple employees.

This represents a many-to-many relationship
between conceptual Project and Employee entities.

```text
Projects (1) ---- (N) ProjectAssignments
                           |
                           N
                           |
                           1
                       Employees
```

In the LeetCode schema, the Project table itself
acts as the assignment or junction table.

A separate project master table is not provided.

### Example

```text
Project 1
    |-- Employee 101
    |-- Employee 102
    |-- Employee 103

Project 2
    |-- Employee 101
    |-- Employee 104
```

Employee 101 belongs to both projects.

The junction table represents this relationship
without duplicating employee details.

### Real-World Applications

- Students enrolled in multiple courses.
- Users assigned multiple roles.
- Products belonging to multiple categories.
- Actors appearing in multiple movies.
- Employees working on multiple projects.
- Authors contributing to multiple publications.

## Important Concept 9: Database Normalization

The Project table stores employee_id rather than
repeating employee names and experience values.

Employee information is maintained separately
in the Employee table.

This design helps:

- Reduce data redundancy.
- Maintain consistent employee information.
- Avoid update anomalies.
- Improve referential integrity.

For example, suppose Employee 101 works on
five projects.

If their experience increases from 3 to 4 years,
only the corresponding Employee record needs
to be updated.

The project assignments remain unchanged.

JOIN operations allow normalized data to be
combined when required.

## Important Concept 10: COUNT(*) vs AVG()

COUNT() determines how many rows or non-NULL
values are present.

AVG() determines their arithmetic mean.

Consider a project with employees having:

3, 2, 5 years of experience.

```sql
COUNT(*) = 3

SUM(experience_years) = 10

AVG(experience_years) = 10 / 3
```

All three aggregate functions provide different
information.

We could calculate the average manually using:

```sql
sum(e.experience_years) / count(e.experience_years)
```

However, AVG() is simpler and directly
expresses the requirement.

## Alternative Approach 1: INNER JOIN

```sql
select p.project_id,
       round(avg(e.experience_years), 2) as average_years
from Project p
inner join Employee e
on p.employee_id = e.employee_id
group by p.project_id;
```

This is logically equivalent to the original
solution under the problem's foreign key constraint.

It directly expresses the requirement of matching
project assignments with their employees.

## Alternative Approach 2: USING Clause

Since both tables contain employee_id, we can
simplify the join using USING.

```sql
select p.project_id,
       round(avg(e.experience_years), 2) as average_years
from Project p
join Employee e
using (employee_id)
group by p.project_id;
```

USING(employee_id) matches rows based on the
identically named employee_id column.

ON is more flexible because it also supports:

- Columns with different names.
- Multiple conditions.
- Range-based comparisons.
- More complex expressions.

Both approaches are suitable here.

## Alternative Approach 3: SUM() and COUNT()

```sql
select p.project_id,
       round(
           sum(e.experience_years) /
           count(e.experience_years),
           2
       ) as average_years
from Project p
join Employee e
on p.employee_id = e.employee_id
group by p.project_id;
```

This explicitly implements the arithmetic mean.

Average = SUM(values) / COUNT(non-NULL values)

### Dry Run

| project_id | SUM(experience_years) | COUNT(experience_years) |
|------------|-----------------------|-------------------------|
| 1          | 10                    | 3                       |
| 2          | 7                     | 2                       |
| 3          | 11                    | 3                       |

The averages are:

- Project 1: 10 / 3 = 3.33
- Project 2: 7 / 2 = 3.50
- Project 3: 11 / 3 = 3.67

In MySQL, the / operator supports fractional
division.

Some other database systems may require an
explicit decimal cast to avoid integer division.

AVG() is generally preferable because it is
more concise and communicates the intended
aggregation directly.

## Alternative Approach 4: Common Table Expression

```sql
with project_experience as (
    select p.project_id,
           e.experience_years
    from Project p
    join Employee e
    on p.employee_id = e.employee_id
)
select project_id,
       round(avg(experience_years), 2) as average_years
from project_experience
group by project_id;
```

### How It Works

1. Join project assignments with employee details.
2. Store the logical intermediate result in a CTE.
3. Group the intermediate records by project_id.
4. Calculate the average experience.

This separates data retrieval from aggregation.

It may improve readability for more complex reports,
but is unnecessary for a simple query like this one.

A CTE is not inherently faster than a direct join.

## Alternative Approach 5: Window Function

```sql
select distinct p.project_id,
       round(
           avg(e.experience_years) over (
               partition by p.project_id
           ),
           2
       ) as average_years
from Project p
join Employee e
on p.employee_id = e.employee_id;
```

### How It Works

The window function calculates the average
experience for every project partition.

Unlike GROUP BY, a window function does not
collapse the original rows.

### Intermediate Result

| project_id | employee_id | experience_years | average_years |
|------------|-------------|------------------|---------------|
| 1          | 101         | 3                | 3.33          |
| 1          | 102         | 2                | 3.33          |
| 1          | 103         | 5                | 3.33          |
| 2          | 101         | 3                | 3.50          |
| 2          | 104         | 4                | 3.50          |
| 3          | 102         | 2                | 3.67          |
| 3          | 103         | 5                | 3.67          |
| 3          | 104         | 4                | 3.67          |

DISTINCT removes repeated project-average pairs
from the final selected columns.

This produces one row per project.

Window functions are useful when both individual
employee details and project-level averages
are needed simultaneously.

For this problem, GROUP BY is simpler because
only project-level results are required.

Window functions require MySQL 8.0 or later.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| LEFT JOIN + AVG() | Original correct solution |
| INNER JOIN + AVG() | Directly expresses matched assignments |
| JOIN + USING | Concise join syntax |
| SUM() / COUNT() | Explicit arithmetic calculation |
| CTE | Separates logical processing stages |
| Window Function | Preserves row-level details when required |

The original approach is correct.

INNER JOIN is a useful equivalent alternative
under the given relationship constraints.

Actual performance depends on the optimizer,
indexes and execution plan.

## Common Incorrect Approach 1: Missing GROUP BY

```sql
select p.project_id,
       round(avg(e.experience_years), 2) as average_years
from Project p
join Employee e
on p.employee_id = e.employee_id;
```

This does not calculate a separate average
for every project.

It may also produce a validation error under
MySQL's ONLY_FULL_GROUP_BY mode because project_id
is selected alongside an aggregate function
without appropriate grouping.

## Common Incorrect Approach 2: Grouping by Employee ID

```sql
group by p.employee_id
```

This creates separate groups for employees rather
than projects.

The problem requires a separate average for
each project.

The grouping column must be project_id.

## Common Incorrect Approach 3: Using SUM() Alone

```sql
round(sum(e.experience_years), 2)
```

SUM() calculates the total experience.

For Project 1:

3 + 2 + 5 = 10

However, the required average is:

10 / 3 = 3.33

AVG() must be used, or the total must be divided
by the number of relevant employees.

## Common Incorrect Approach 4: Using AVG(DISTINCT)

```sql
avg(distinct e.experience_years)
```

Different employees may have the same experience.

Consider three employees having:

2, 2, 8 years of experience.

Correct average:

(2 + 2 + 8) / 3 = 4.00

After DISTINCT:

(2 + 8) / 2 = 5.00

The result is incorrect because employees with
equal experience must still contribute independently.

## Common Incorrect Approach 5: Joining on Project ID

```sql
on p.project_id = e.employee_id
```

project_id and employee_id represent different
entities.

Numerically equal identifiers do not imply
a valid relationship.

The correct join condition is:

```sql
on p.employee_id = e.employee_id
```

## Common Incorrect Approach 6: Missing Join Condition

```sql
select p.project_id,
       round(avg(e.experience_years), 2) as average_years
from Project p
cross join Employee e
group by p.project_id;
```

CROSS JOIN combines every project assignment
with every employee.

This incorrectly includes employees who are
not assigned to the corresponding project.

For the dry-run data, every project would
receive the average of all five employees:

(3 + 2 + 5 + 4 + 8) / 5 = 4.40

This is not the correct project-specific average.

## Common Incorrect Approach 7: Grouping by Employee Name

```sql
group by e.name
```

This groups records according to employee names.

Different employees can also have the same name.

Neither grouping by employee ID nor employee name
satisfies the project-level aggregation requirement.

## Common Incorrect Approach 8: Rounding Individual Values

```sql
avg(round(e.experience_years, 2))
```

The problem requires rounding the final average.

Rounding individual integer experience values
does not affect those values and does not guarantee
that the average is rounded to two decimal places.

The correct expression is:

```sql
round(avg(e.experience_years), 2)
```

## Common Incorrect Approach 9: Using FORMAT()

```sql
format(avg(e.experience_years), 2)
```

FORMAT() converts a number into a formatted string.

It may also add locale-dependent separators.

ROUND() returns a numeric result and is more
appropriate when the required output is numeric.

## Common Incorrect Approach 10: Incorrect Handling of NULL

In a hypothetical database where employee experience
can be NULL:

```sql
avg(coalesce(e.experience_years, 0))
```

would treat unknown experience as zero.

This is not equivalent to AVG(), which ignores
NULL values.

For example:

3, NULL, 6

AVG() = (3 + 6) / 2 = 4.50

AVG(COALESCE(value, 0)) = (3 + 0 + 6) / 3 = 3.00

The appropriate behavior depends on the business
requirement.

The original problem guarantees non-NULL experience,
so COALESCE() is unnecessary.

## Logical Query Execution Order

Although the query starts with SELECT, its logical
processing order is:

1. FROM: Access the Project table.
2. JOIN and ON: Match project assignments with employees.
3. LEFT JOIN preservation: Preserve unmatched project
   assignments, if any exist.
4. GROUP BY: Group records according to project_id.
5. AVG(): Calculate the average experience within each group.
6. ROUND(): Round the average to two decimal places.
7. SELECT: Return project_id and average_years.

AVG() and ROUND() are parts of the aggregate
SELECT expression.

The physical execution order may differ because
the database optimizer can choose different
execution strategies.

## Complexity Analysis

Let:

- N = Number of project assignment records.
- M = Number of employees.
- P = Number of distinct projects.

Since Employee.employee_id is unique, every
project assignment can match at most one employee.

Under the problem constraints, the join produces
exactly N matched records.

The final output contains P records.

### Nested Loop Join Without Indexes

If every project assignment is compared with
every employee:

- Join Time Complexity: O(N * M)
- Expected hash-based aggregation: O(N)
- Aggregation Space Complexity: O(P)

This represents a possible inefficient execution plan.

### Indexed Nested Loop Join

The primary key index on Employee.employee_id
can support efficient employee lookups.

Assuming B-tree index lookups:

- Join Time Complexity: O(N log(M + 1) + N)
- Expected hash-based aggregation: O(N)
- Aggregation Space Complexity: O(P)

Additional auxiliary space depends on the
execution strategy.

### Hash Join and Hash Aggregation

Assuming a hash table is built from Employee records:

- Hash Table Construction: O(M) expected
- Join Processing: O(N) expected
- Aggregation: O(N) expected

Overall Expected Time Complexity:

O(N + M)

Auxiliary Space Complexity:

O(M + P)

This assumes efficient in-memory hash operations.

Sort-based aggregation or disk spilling may
introduce additional processing costs.

Actual performance depends on indexes, statistics,
available memory, join algorithms, aggregation
strategies and the execution plan.

## Performance Considerations

### 1. Primary Key Index on Employee

The Employee table has:

```sql
PRIMARY KEY (employee_id)
```

In MySQL, the primary key is indexed.

This index can support efficient lookups of
employee details during the join.

Creating another identical index is unnecessary.

### 2. Composite Primary Key on Project

The Project table has:

```sql
PRIMARY KEY (project_id, employee_id)
```

The leading column is project_id.

Under the leftmost prefix principle, this index
can support certain operations involving project_id.

It may also help execution strategies that process
project assignments in project order.

However, an index beginning with project_id does
not automatically provide an efficient direct
lookup using employee_id alone.

A separate employee_id index may be useful for
other queries, depending on the existing indexes
and database workload.

### 3. Avoid Unnecessary DISTINCT

The composite primary key prevents duplicate
project-employee assignments.

Therefore, DISTINCT is unnecessary.

Using DISTINCT on experience values would
also change the result incorrectly.

### 4. Select Only Required Columns

The calculation requires:

- project_id
- employee_id for joining
- experience_years for aggregation

Employee names are not needed in the final output.

Retrieving unnecessary columns can increase data
transfer and intermediate processing requirements.

### 5. GROUP BY vs Window Functions

GROUP BY reduces assignment records into
one result per project.

Window functions preserve individual assignment
records until a subsequent operation removes them.

When only a project-level average is required,
GROUP BY is generally the more direct formulation.

### 6. EXPLAIN

The execution plan can be inspected using:

```sql
explain
select p.project_id,
       round(avg(e.experience_years), 2) as average_years
from Project p
join Employee e
on p.employee_id = e.employee_id
group by p.project_id;
```

EXPLAIN helps identify:

- Join order.
- Index utilization.
- Table scans.
- Estimated rows processed.
- Temporary tables.
- Aggregation strategies.

Additional indexes are not necessary for
submitting the LeetCode solution.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Project has one employee | Return that employee's experience |
| Project has multiple employees | Calculate their average |
| Employees have equal experience | Count every employee |
| Employee works on multiple projects | Include in each assigned project |
| Employee has no project | Exclude from project averages |
| Employee has zero experience | Include zero in the average |
| All employees have zero experience | Return 0.00 |
| Average has more than two decimal places | Round to two decimal places |
| Multiple employees have the same name | Treat them separately using IDs |
| Project IDs are non-consecutive | Process normally |
| Project table is empty | Empty result |
| Multiple projects have identical averages | Return each project separately |

Duplicate project-employee assignments are
prevented by the composite primary key.

Missing employee references and NULL experience
values are excluded by the problem constraints.

A project with no assignments cannot be represented
using the provided Project table alone.

A separate project master table would be needed
to report such projects.

## Interview Follow-up Questions

### 1. Why did you use JOIN?

Project assignments and employee experience are
stored in separate tables.

JOIN combines these records using employee_id.

### 2. Why did you use LEFT JOIN?

LEFT JOIN preserves all project assignment records.

However, the problem guarantees valid employee
references, so INNER JOIN is equally correct.

### 3. What is the difference between LEFT JOIN and INNER JOIN?

INNER JOIN returns only matching records.

LEFT JOIN also preserves unmatched rows from
the left table, using NULL values for missing
right-table columns.

### 4. Why did you use AVG()?

The requirement is to calculate the arithmetic
mean of employee experience for each project.

AVG() directly performs this calculation.

### 5. Why is a weighted average unnecessary?

Every employee contributes equally to the
project's average experience.

The problem does not specify different weights
such as working hours or contribution percentages.

### 6. Why do you use GROUP BY project_id?

The problem requires one average for every project.

GROUP BY project_id separates employees into their
corresponding project groups.

### 7. What would happen without GROUP BY?

The aggregate would calculate a single average
across all joined records.

Selecting project_id alongside that aggregate may
also cause a validation error in strict SQL modes.

### 8. Can SUM() and COUNT() replace AVG()?

Yes.

```sql
sum(e.experience_years) /
count(e.experience_years)
```

This calculates the arithmetic mean.

AVG() is more concise and already handles NULL
values appropriately.

### 9. Does AVG() include NULL values?

No.

AVG() ignores NULL values in both the numerator
and denominator.

If all input values are NULL, it returns NULL.

### 10. Why is IFNULL() unnecessary in this problem?

Employee experience is guaranteed to be non-NULL.

Every project assignment references an existing
employee.

Therefore, every represented project has experience
values available for aggregation.

### 11. What is a composite primary key?

A composite primary key consists of multiple columns
whose combined values uniquely identify a record.

Here:

```sql
PRIMARY KEY (project_id, employee_id)
```

prevents duplicate assignments of the same
employee to the same project.

### 12. Why is employee_id alone not the primary key
of the Project table?

An employee can work on multiple projects.

Making employee_id the sole primary key would
prevent multiple assignments for the same employee.

### 13. What relationship exists between employees
and projects?

A many-to-many relationship.

An employee can work on multiple projects, and
each project can contain multiple employees.

The Project table acts as the junction table.

### 14. Why is DISTINCT unnecessary?

The composite primary key ensures that each
project-employee assignment is unique.

Different employees may have identical experience,
but both must contribute to the average.

### 15. How would you retrieve the number of employees
along with the average experience?

```sql
select p.project_id,
       count(*) as employee_count,
       round(avg(e.experience_years), 2) as average_years
from Project p
join Employee e
on p.employee_id = e.employee_id
group by p.project_id;
```

COUNT(*) calculates the number of valid employee
assignments within each project.

### 16. How would you retrieve the minimum and maximum
experience for every project?

```sql
select p.project_id,
       min(e.experience_years) as minimum_experience,
       max(e.experience_years) as maximum_experience
from Project p
join Employee e
on p.employee_id = e.employee_id
group by p.project_id;
```

MIN() retrieves the least experience.

MAX() retrieves the greatest experience.

### 17. How would you find projects having an average
experience of at least five years?

```sql
select p.project_id,
       round(avg(e.experience_years), 2) as average_years
from Project p
join Employee e
on p.employee_id = e.employee_id
group by p.project_id
having avg(e.experience_years) >= 5;
```

HAVING filters groups after aggregation.

The unrounded average is used in the condition
to preserve the exact threshold.

### 18. How would you find projects having at least
three employees?

```sql
select project_id,
       count(*) as employee_count
from Project
group by project_id
having count(*) >= 3;
```

The Employee table is unnecessary because the
Project table already contains the assignment records.

### 19. How would you find the project with the highest
average employee experience?

```sql
select p.project_id,
       round(avg(e.experience_years), 2) as average_years
from Project p
join Employee e
on p.employee_id = e.employee_id
group by p.project_id
order by avg(e.experience_years) desc,
         p.project_id asc
limit 1;
```

The unrounded average determines the ranking.

project_id provides deterministic tie-breaking.

If every project tied for first place must be
returned, DENSE_RANK() can be used instead.

### 20. How would you retrieve all employees whose
experience exceeds their project's average?

```sql
with project_details as (
    select p.project_id,
           e.employee_id,
           e.name,
           e.experience_years,
           avg(e.experience_years) over (
               partition by p.project_id
           ) as project_average
    from Project p
    join Employee e
    on p.employee_id = e.employee_id
)
select project_id,
       employee_id,
       name,
       experience_years
from project_details
where experience_years > project_average;
```

The window function calculates the project average
without collapsing employee-level records.

The outer query then compares individual experience
with the corresponding project average.

### 21. Is the average of project averages equal
to the average across all project assignments?

Not necessarily.

Consider:

Project A:

- Average Experience = 2 years
- Number of Employees = 10

Project B:

- Average Experience = 8 years
- Number of Employees = 2

Average of Project Averages:

(2 + 8) / 2 = 5

Overall Assignment-Based Average:

(2 * 10 + 8 * 2) / 12

= 36 / 12

= 3

The first gives equal weight to projects.

The second gives equal weight to assignments.

Furthermore, if employees work on multiple projects,
an assignment-based average may differ from the
average across unique employees.

These are three distinct analytical metrics.

### 22. How would you calculate the average experience
of all unique employees assigned to any project?

```sql
select round(avg(e.experience_years), 2) as average_years
from Employee e
where exists (
    select 1
    from Project p
    where p.employee_id = e.employee_id
);
```

EXISTS checks whether an employee belongs to
at least one project.

Each qualifying Employee record is aggregated
only once, even if the employee works on multiple
projects.

### 23. How would you calculate average experience
weighted by working hours?

Assume the Project table additionally contains
a working_hours column.

```sql
select p.project_id,
       round(
           sum(e.experience_years * p.working_hours) /
           nullif(sum(p.working_hours), 0),
           2
       ) as weighted_average
from Project p
join Employee e
on p.employee_id = e.employee_id
group by p.project_id;
```

This is a hypothetical extension, not part of
the original schema.

Each employee's experience is weighted by their
working hours.

NULLIF() prevents division by a zero total weight.

### 24. What is the difference between GROUP BY
and PARTITION BY?

GROUP BY collapses records into aggregate groups.

PARTITION BY within a window function defines
groups for window calculations while preserving
individual rows.

GROUP BY is more appropriate when only one
summary row per project is required.

### 25. How would you optimize the query for large tables?

Possible approaches include:

- Using the existing Employee primary key index.
- Evaluating appropriate indexes on Project.
- Retrieving only necessary columns.
- Avoiding unnecessary DISTINCT operations.
- Inspecting actual execution plans.
- Maintaining project-level summary statistics
  when frequent reporting justifies the overhead.

The appropriate optimization depends on the
database workload and execution strategy.

## Key Takeaways

- JOIN combines data stored in separate tables.
- LEFT JOIN preserves unmatched left-table records.
- INNER JOIN returns only matching records.
- Both join types are equivalent here because of
  the valid employee references.
- AVG() calculates the arithmetic mean.
- AVG() ignores NULL values.
- Arithmetic mean and weighted average are different.
- SUM() divided by COUNT(non-NULL values) can
  reproduce the arithmetic mean.
- ROUND() rounds the final numeric result.
- GROUP BY calculates aggregates independently
  for each project.
- HAVING filters groups after aggregation.
- Composite primary keys uniquely identify
  combinations of column values.
- Foreign keys establish relationships between tables.
- Junction tables represent many-to-many relationships.
- Normalization reduces repeated data.
- DISTINCT must not remove equal experience values
  belonging to different employees.
- Window functions preserve individual rows.
- GROUP BY reduces rows into aggregate groups.
- EXISTS can select unique employees without
  multiplying their records through joins.
- Average of averages requires attention to weights.
- Assignment-based averages and unique-employee
  averages can represent different metrics.
- Primary key indexes can improve join performance.
- Composite indexes follow leftmost prefix principles.
- EXPLAIN helps evaluate execution plans.
- SQL query performance depends on the physical
  execution strategy.
