# 1978. Employees Whose Manager Left the Company

## Problem Link

[LeetCode - Employees Whose Manager Left the Company](https://leetcode.com/problems/employees-whose-manager-left-the-company/)

**Difficulty:** Easy

**SQL Concepts:** Subqueries, Non-Correlated Subqueries, Correlated Subqueries, IN, NOT IN, EXISTS, NOT EXISTS, Anti-Joins, Semi-Joins, SELF JOIN, LEFT JOIN, NULL Handling, Three-Valued Logic, Referential Integrity, Foreign Keys, Orphan Records, Indexing, Query Optimization

## Problem Understanding

We are given the following table:

### Employees

| Column      | Data Type |
|-------------|-----------|
| employee_id | int       |
| name        | varchar   |
| manager_id  | int       |
| salary      | int       |

- employee_id uniquely identifies an employee.
- manager_id represents the employee's immediate manager.
- manager_id may be NULL for employees without managers.
- When a manager leaves, their employee record is deleted.
- Their subordinates retain the previous manager_id.

We need to identify employees satisfying both conditions:

1. Their salary is strictly less than 30000.
2. They have a manager ID that no longer exists in Employees.

Return only employee_id, ordered in ascending order.

Employees who never had a manager must not be included.

## Intuition

The Employees table contains both employees
and their managers.

If an employee's manager is still working
at the company, their manager_id must match
an existing employee_id.

However, if their manager has left the company,
that employee_id will no longer exist.

For example:

| employee_id | name  | manager_id |
|-------------|-------|------------|
| 1           | Amit  | 10         |
| 2           | Priya | 15         |
| 10          | Raj   | NULL       |

The existing employee IDs are:

{1, 2, 10}

Amit's manager is 10.

Employee 10 exists in the table.

Therefore, Amit's manager has not left.

Priya's manager is 15.

Employee 15 does not exist in the table.

Therefore, under the problem's business rules,
Priya's manager has left the company.

We can identify existing employee IDs using:

```sql
select employee_id
from Employees;
```

Then use NOT IN to identify manager IDs
absent from that result.

```sql
manager_id not in (
    select employee_id
    from Employees
)
```

Finally, apply the salary restriction
and sort the qualifying employee IDs.

This is an anti-join pattern because
we are interested in records without
a matching relationship.

## Observations

- Employees and managers are stored in the same table.
- employee_id uniquely identifies each employee.
- manager_id represents a self-referencing relationship.
- An existing manager_id can be checked against employee_id.
- A missing manager record represents a departed manager
  under the original problem's business rules.
- NULL manager_id means the employee has no manager.
- NULL manager_id must not be treated as a departed manager.
- NOT IN performs absence-based membership testing.
- The inner subquery is non-correlated.
- employee_id cannot be NULL because it is the primary key.
- Therefore, the NOT IN subquery cannot return NULL values.
- Ordinary comparisons involving NULL produce UNKNOWN.
- WHERE retains only records satisfying TRUE conditions.
- An explicit manager_id IS NOT NULL condition is optional
  in the original NOT IN approach.
- The same condition becomes necessary in the NOT EXISTS
  and LEFT JOIN alternatives unless handled another way.
- Salary must be strictly less than 30000.
- Salary equal to 30000 does not qualify.
- Both salary and manager conditions must be satisfied.
- AND is required instead of OR.
- DISTINCT is unnecessary because employee_id is unique.
- No GROUP BY or aggregate function is required.
- ORDER BY employee_id ensures the required result ordering.
- Only the immediate manager must be checked.
- Recursive hierarchy traversal is unnecessary.

## Approach

1. Access the Employees table.
2. Retrieve all existing employee IDs using a subquery.
3. Filter employees whose salary is less than 30000.
4. Use NOT IN to check whether their manager_id
   is absent from the existing employee IDs.
5. Exclude employees whose manager_id is NULL.
   This happens implicitly in the original query.
6. Retrieve the qualifying employee IDs.
7. Sort them in ascending order.

## Dry Run

### Example Input: Employees

| employee_id | name   | manager_id | salary |
|-------------|--------|------------|--------|
| 1           | Amit   | 10         | 25000  |
| 2           | Priya  | 15         | 28000  |
| 3           | Rahul  | NULL       | 22000  |
| 4           | Neha   | 20         | 35000  |
| 5           | Karan  | 15         | 18000  |
| 6           | Riya   | 30         | 30000  |
| 7           | Arjun  | 5          | 24000  |
| 8           | Sneha  | 99         | 29000  |
| 10          | Raj    | NULL       | 60000  |

This custom example covers existing managers,
departed managers, NULL managers and salary
boundary conditions.

### Step 1: Execute the Subquery

```sql
select employee_id
from Employees;
```

Result:

| employee_id |
|-------------|
| 1           |
| 2           |
| 3           |
| 4           |
| 5           |
| 6           |
| 7           |
| 8           |
| 10          |

The existing employee ID set is:

{1, 2, 3, 4, 5, 6, 7, 8, 10}

Manager IDs 15, 20, 30 and 99 are absent.

### Step 2: Apply the Salary Condition

```sql
where salary < 30000
```

| employee_id | name  | manager_id | salary |
|-------------|-------|------------|--------|
| 1           | Amit  | 10         | 25000  |
| 2           | Priya | 15         | 28000  |
| 3           | Rahul | NULL       | 22000  |
| 5           | Karan | 15         | 18000  |
| 7           | Arjun | 5          | 24000  |
| 8           | Sneha | 99         | 29000  |

Neha is excluded because her salary is 35000.

Riya is excluded because her salary is exactly 30000.

Raj is excluded because his salary is 60000.

### Step 3: Evaluate NOT IN

```sql
manager_id not in (
    select employee_id
    from Employees
)
```

For Amit:

10 NOT IN {1,2,3,4,5,6,7,8,10}

Result: FALSE

His manager still exists.

For Priya:

15 NOT IN {1,2,3,4,5,6,7,8,10}

Result: TRUE

Her manager no longer exists.

For Rahul:

NULL NOT IN {1,2,3,4,5,6,7,8,10}

Result: UNKNOWN

Rahul has no manager and must be excluded.

For Karan:

15 NOT IN {1,2,3,4,5,6,7,8,10}

Result: TRUE

His manager no longer exists.

For Arjun:

5 NOT IN {1,2,3,4,5,6,7,8,10}

Result: FALSE

His immediate manager, Karan, still exists.

For Sneha:

99 NOT IN {1,2,3,4,5,6,7,8,10}

Result: TRUE

Her manager no longer exists.

### Step 4: Combine Both Conditions

| Employee | Salary < 30000 | Manager NOT IN | Include? |
|----------|----------------|----------------|----------|
| Amit     | TRUE           | FALSE          | No       |
| Priya    | TRUE           | TRUE           | Yes      |
| Rahul    | TRUE           | UNKNOWN        | No       |
| Neha     | FALSE          | TRUE           | No       |
| Karan    | TRUE           | TRUE           | Yes      |
| Riya     | FALSE          | TRUE           | No       |
| Arjun    | TRUE           | FALSE          | No       |
| Sneha    | TRUE           | TRUE           | Yes      |
| Raj      | FALSE          | UNKNOWN        | No       |

WHERE retains only TRUE results.

Both FALSE and UNKNOWN are excluded.

### Step 5: Apply ORDER BY

```sql
order by employee_id
```

### Final Output

| employee_id |
|-------------|
| 2           |
| 5           |
| 8           |

### Important Observation

Arjun reports to Karan, whose manager has left.

However, Arjun's immediate manager still exists.

Therefore, Arjun does not qualify.

The problem does not ask whether any manager
higher in the organizational hierarchy has left.

## Original SQL Solution

```sql
# Write your MySQL query statement below

-- Retrieve qualifying employee IDs
select employee_id
from employees

-- Apply the strict salary restriction
where salary < 30000

-- Check whether the manager is absent from Employees
and manager_id not in (
    select employee_id
    from employees
)

-- Sort employee IDs in ascending order
order by employee_id
```

The original SQL logic has been preserved.

The solution is correct under the given schema.

The official table name is Employees.
Using the exact capitalization is preferable
on case-sensitive MySQL installations.

## Improved SQL Solution

```sql
select employee_id
from Employees
where salary < 30000

-- Explicitly exclude employees without managers
and manager_id is not null

-- Identify missing manager records
and manager_id not in (
    select employee_id
    from Employees
)

order by employee_id;
```

The additional NULL check explicitly communicates
the intended business rule.

It is not a necessary logical correction
for the original problem.

## Important Concept 1: Subqueries

A subquery is a query nested inside another query.

The enclosing query is called the outer query.

The nested query is called the inner query.

In this problem:

### Outer Query

```sql
select employee_id
from Employees
where salary < 30000
and manager_id not in (...);
```

### Inner Query

```sql
select employee_id
from Employees;
```

The inner query provides the employee IDs
used by the outer membership condition.

Subqueries can appear in:

- SELECT
- FROM
- WHERE
- HAVING
- JOIN conditions

Depending on context, they may return
a scalar value, a column of values or
a relation containing multiple columns.

## Important Concept 2: Types of Subqueries

### Scalar Subquery

Returns at most one row containing one column.

```sql
select employee_id
from Employees
where salary > (
    select avg(salary)
    from Employees
);
```

The inner query calculates one average salary.

### Multi-Row Subquery

Returns a collection of values.

```sql
select employee_id
from Employees
where manager_id in (
    select employee_id
    from Employees
);
```

The original solution uses a multi-row subquery.

### Non-Correlated Subquery

Does not reference columns from the outer query.

```sql
select employee_id
from Employees;
```

This can be evaluated independently.

### Correlated Subquery

References a column from the outer query.

```sql
select e.employee_id
from Employees e
where exists (
    select 1
    from Employees m
    where m.employee_id = e.manager_id
);
```

The inner query depends on the current
outer employee's manager_id.

## Important Concept 3: Correlated vs Non-Correlated Subqueries

| Feature | Non-Correlated | Correlated |
|---------|----------------|------------|
| References outer query | No | Yes |
| Can execute independently | Yes | Not directly |
| Inner result depends on outer row | No | Yes |
| Common use | Membership testing | Relationship testing |
| Original solution | Yes | No |
| NOT EXISTS alternative | No | Yes |

Conceptually, a correlated subquery can be
evaluated for each outer record.

However, a database optimizer may transform
it into an efficient join or another
equivalent execution strategy.

It is incorrect to assume that correlated
subqueries always execute once per outer row
or are always slower.

## Important Concept 4: IN

IN checks whether a value belongs to
a collection of values.

```sql
select employee_id
from Employees
where manager_id in (
    select employee_id
    from Employees
);
```

This retrieves employees whose managers
still exist in the table.

Example:

10 IN (1, 2, 5, 10)

Result: TRUE

15 IN (1, 2, 5, 10)

Result: FALSE

Duplicate values in the subquery do not
change the membership result.

## Important Concept 5: NOT IN

NOT IN checks whether a value is absent
from a collection.

```sql
15 not in (1, 2, 5, 10)
```

Result: TRUE

```sql
10 not in (1, 2, 5, 10)
```

Result: FALSE

For non-NULL values, NOT IN can be understood
as a sequence of inequality comparisons.

```sql
15 not in (1, 2, 5, 10)
```

is logically equivalent to:

```sql
15 <> 1
and 15 <> 2
and 15 <> 5
and 15 <> 10
```

Every comparison is TRUE.

Therefore, the complete condition is TRUE.

This understanding becomes particularly
important when NULL appears.

## Important Concept 6: SQL Three-Valued Logic

Unlike ordinary two-valued Boolean logic,
SQL supports three logical states:

- TRUE
- FALSE
- UNKNOWN

NULL represents missing or unknown information.

For example:

```sql
select null = 10;
```

Result: NULL, representing UNKNOWN.

```sql
select null <> 10;
```

Result: NULL, representing UNKNOWN.

SQL cannot determine whether an unknown
value is equal to or different from 10.

### AND Truth Table

| A | B | A AND B |
|---|---|---------|
| TRUE | TRUE | TRUE |
| TRUE | FALSE | FALSE |
| TRUE | UNKNOWN | UNKNOWN |
| FALSE | TRUE | FALSE |
| FALSE | FALSE | FALSE |
| FALSE | UNKNOWN | FALSE |
| UNKNOWN | TRUE | UNKNOWN |
| UNKNOWN | FALSE | FALSE |
| UNKNOWN | UNKNOWN | UNKNOWN |

WHERE retains only TRUE.

FALSE and UNKNOWN do not qualify.

## Important Concept 7: The NOT IN NULL Trap

Consider:

```sql
select 15 not in (1, 2, 10, null);
```

Conceptually:

```sql
15 <> 1
and 15 <> 2
and 15 <> 10
and 15 <> null
```

The comparison results are:

TRUE AND TRUE AND TRUE AND UNKNOWN

The final result is UNKNOWN.

Therefore, a record that would otherwise
qualify may be excluded from WHERE.

### Example

Suppose we have:

| employee_id | manager_id |
|-------------|------------|
| 1           | 10         |
| 2           | NULL       |
| 3           | 15         |

The following subquery returns nullable data:

```sql
select manager_id
from Employees;
```

Result:

10, NULL, 15

Now consider:

```sql
20 not in (10, null, 15)
```

The result is UNKNOWN rather than TRUE.

This is a common source of incorrect
NOT IN query results.

## Important Concept 8: Why NOT IN Is Safe Here

The original subquery selects:

```sql
select employee_id
from Employees;
```

employee_id is the primary key.

A primary key cannot contain NULL.

Therefore, the subquery cannot introduce
NULL values into its membership set.

For a non-NULL manager_id:

- A matching employee ID produces FALSE.
- A missing employee ID produces TRUE.

This is why the original solution is safe
from NULL contamination inside the subquery.

### Outer NULL vs Inner NULL

These are two distinct situations.

Outer NULL:

```sql
null not in (1, 2, 10)
```

Result: UNKNOWN

Inner NULL:

```sql
15 not in (1, 2, 10, null)
```

Result: UNKNOWN

The original schema prevents the second
situation but permits the first.

Outer NULL manager IDs are correctly excluded.

### Empty Subquery Nuance

NOT IN against an empty subquery evaluates
to TRUE, including for a NULL outer value.

However, this does not create a problem
in the original query.

Both the inner and outer queries use
the same Employees table.

If the table is empty, there are no outer
employee records to return.

## Important Concept 9: EXISTS

EXISTS checks whether a subquery returns
at least one record.

```sql
select e.employee_id
from Employees e
where exists (
    select 1
    from Employees m
    where m.employee_id = e.manager_id
);
```

For each employee, the subquery searches
for their corresponding manager.

If a matching record exists, EXISTS is TRUE.

Otherwise, EXISTS is FALSE.

The values selected inside the subquery
are irrelevant to the existence test.

That is why SELECT 1 is commonly used.

## Important Concept 10: NOT EXISTS

NOT EXISTS returns TRUE when the subquery
produces no matching records.

```sql
select e.employee_id
from Employees e
where not exists (
    select 1
    from Employees m
    where m.employee_id = e.manager_id
);
```

This identifies employees with no matching
manager record.

However, there is an important complication.

If e.manager_id is NULL, the equality:

```sql
m.employee_id = e.manager_id
```

cannot evaluate to TRUE.

Therefore, the subquery finds no matches.

NOT EXISTS becomes TRUE.

Employees without managers would incorrectly
qualify unless explicitly excluded.

The complete condition is:

```sql
e.manager_id is not null
and not exists (...)
```

## Important Concept 11: NOT IN vs NOT EXISTS

| Situation | NOT IN | NOT EXISTS using equality |
|-----------|--------|---------------------------|
| Existing manager | FALSE | FALSE |
| Missing non-NULL manager | TRUE | TRUE |
| Outer manager_id is NULL | UNKNOWN | TRUE |
| Missing value and inner set contains NULL | UNKNOWN | TRUE |
| Inner relation is empty | TRUE | TRUE |

The NOT IN column assumes the usual
nonempty set except in the final row.

NOT EXISTS is not affected by unrelated
NULL values in the inner relation in
the same way as NOT IN.

However, both formulations require
careful handling of the intended
meaning of outer NULL values.

NOT EXISTS is not automatically a
drop-in replacement for NOT IN.

## Important Concept 12: Semi-Joins and Anti-Joins

### Semi-Join

Returns records from one relation that have
at least one matching record in another.

For example:

```sql
where exists (...)
```

or:

```sql
where manager_id in (...)
```

### Anti-Join

Returns records from one relation that do
not have a matching record in another.

For example:

```sql
where not exists (...)
```

or, with appropriate NULL semantics:

```sql
where manager_id not in (...)
```

Another anti-join implementation uses:

```sql
left join ...
where right_table.primary_key is null
```

The original problem is an anti-join problem.

### Real-World Applications

- Customers who have never placed an order.
- Products that have never been sold.
- Users who have never logged in.
- Employees with missing manager records.
- Accounts without associated transactions.
- Detecting broken data relationships.
- Identifying unmatched records during reconciliation.

## Alternative Approach 1: Correlated NOT EXISTS

```sql
select e.employee_id
from Employees e
where e.salary < 30000
and e.manager_id is not null
and not exists (
    select 1
    from Employees m
    where m.employee_id = e.manager_id
)
order by e.employee_id;
```

### Explanation

For each employee:

1. Check whether their salary qualifies.
2. Ensure they have a non-NULL manager ID.
3. Search for a matching manager record.
4. Include the employee if no manager is found.

### Advantages

- Directly expresses the absence of a relationship.
- Avoids the general inner-NULL problem of NOT IN.
- Can benefit from primary-key lookups.
- Commonly used for anti-join requirements.

The explicit NULL check is necessary
for this formulation.

## Alternative Approach 2: LEFT JOIN

```sql
select e.employee_id
from Employees e
left join Employees m
on e.manager_id = m.employee_id
where e.salary < 30000
and e.manager_id is not null
and m.employee_id is null
order by e.employee_id;
```

### How It Works

The first table alias represents employees.

The second alias represents their managers.

LEFT JOIN preserves every employee,
even when a matching manager is absent.

### Intermediate Joined Result

| Employee ID | Name  | manager_id | m.employee_id | Salary |
|-------------|-------|------------|---------------|--------|
| 1           | Amit  | 10         | 10            | 25000  |
| 2           | Priya | 15         | NULL          | 28000  |
| 3           | Rahul | NULL       | NULL          | 22000  |
| 4           | Neha  | 20         | NULL          | 35000  |
| 5           | Karan | 15         | NULL          | 18000  |
| 6           | Riya  | 30         | NULL          | 30000  |
| 7           | Arjun | 5          | 5             | 24000  |
| 8           | Sneha | 99         | NULL          | 29000  |
| 10          | Raj   | NULL       | NULL          | 60000  |

The condition:

```sql
m.employee_id is null
```

identifies employees without a matching manager.

But this includes Rahul and Raj, who never
had a manager.

Therefore, we must also check:

```sql
e.manager_id is not null
```

After applying both conditions and
the salary restriction, the result is:

2, 5, 8

## Alternative Approach 3: CTE With NOT IN

```sql
with existing_employees as (
    select employee_id
    from Employees
)
select employee_id
from Employees
where salary < 30000
and manager_id is not null
and manager_id not in (
    select employee_id
    from existing_employees
)
order by employee_id;
```

The CTE gives a descriptive name to the
collection of existing employee IDs.

This separates the logical stages of
identifying existing employees and
finding missing manager relationships.

However, a CTE does not automatically
improve query performance.

The original subquery is already concise.

## Alternative Approach 4: Correlated COUNT()

```sql
select e.employee_id
from Employees e
where e.salary < 30000
and e.manager_id is not null
and (
    select count(*)
    from Employees m
    where m.employee_id = e.manager_id
) = 0
order by e.employee_id;
```

The correlated subquery counts matching
manager records.

Because employee_id is the primary key,
the count can only be zero or one.

Zero means the manager does not exist.

This is logically correct, although
NOT EXISTS communicates the intention
more directly.

## Alternative Approach 5: LEFT JOIN and HAVING

```sql
select e.employee_id
from Employees e
left join Employees m
on e.manager_id = m.employee_id
where e.salary < 30000
and e.manager_id is not null
group by e.employee_id
having count(m.employee_id) = 0
order by e.employee_id;
```

COUNT(m.employee_id) returns zero when
there is no matching manager.

The HAVING clause retains those groups.

This approach demonstrates aggregate-based
anti-join logic.

However, grouping is unnecessary here
because employee_id is unique and the
manager relationship has at most one match.

## Comparison of Approaches

| Approach | Main Advantage | Limitation |
|----------|----------------|------------|
| Original NOT IN | Concise and correct | Requires understanding NULL semantics |
| Explicit NOT IN | Clear business conditions | Additional redundant NULL check |
| NOT EXISTS | Natural absence-based query | Must exclude outer NULL managers |
| LEFT JOIN | Easy to inspect missing matches | Requires correct NULL checks |
| CTE + NOT IN | Readable separation | Unnecessary for a simple subquery |
| Correlated COUNT | Demonstrates scalar aggregation | Aggregation is unnecessary |
| LEFT JOIN + HAVING | Demonstrates grouped anti-join | Extra grouping |

The original NOT IN solution is appropriate
because the subquery selects a non-nullable key.

NOT EXISTS and LEFT JOIN are also important
alternatives for technical interviews.

No formulation is universally faster.

## Common Incorrect Approaches

### 1. Using IN Instead of NOT IN

```sql
where manager_id in (
    select employee_id
    from Employees
)
```

This identifies employees whose managers
still exist.

The requirement is the opposite.

### 2. Checking manager_id IS NULL

```sql
where manager_id is null
```

This identifies employees without managers.

A departed manager is represented by a
non-NULL manager ID whose record is absent.

### 3. Using NOT EXISTS Without NULL Handling

```sql
select e.employee_id
from Employees e
where e.salary < 30000
and not exists (
    select 1
    from Employees m
    where m.employee_id = e.manager_id
);
```

This incorrectly includes employees
whose manager_id is NULL.

Add:

```sql
and e.manager_id is not null
```

### 4. Using LEFT JOIN Without Checking the Original Manager ID

```sql
select e.employee_id
from Employees e
left join Employees m
on e.manager_id = m.employee_id
where e.salary < 30000
and m.employee_id is null;
```

This includes both:

- Employees whose managers left.
- Employees who have no manager.

The original manager ID must also be non-NULL.

### 5. Using INNER JOIN

```sql
from Employees e
inner join Employees m
on e.manager_id = m.employee_id
```

INNER JOIN removes employees whose manager
records are missing.

Those are precisely the records we need.

### 6. Using the Wrong Subquery Column

```sql
manager_id not in (
    select manager_id
    from Employees
)
```

The subquery should retrieve existing
employee identities, not references
to managers.

Additionally, manager_id can contain NULL,
introducing the NOT IN NULL trap.

### 7. Using salary <= 30000

The salary restriction is strictly
less than 30000.

Employees earning exactly 30000
must be excluded.

### 8. Filtering Managers by Salary

```sql
manager_id not in (
    select employee_id
    from Employees
    where salary < 30000
)
```

This incorrectly considers managers earning
30000 or more to be absent.

The subquery must contain all existing
employee IDs, regardless of salary.

The salary condition applies to the
employee being evaluated, not their manager.

### 9. Using OR Instead of AND

```sql
where salary < 30000
or manager_id not in (...)
```

This returns employees satisfying either
condition independently.

Both conditions are required.

### 10. Using an Inequality SELF JOIN

```sql
from Employees e
join Employees m
on e.manager_id <> m.employee_id
```

Finding an employee ID different from
manager_id does not prove that the
manager is missing.

A manager can exist while many other
employee IDs differ from that manager.

Absence requires checking that no
matching record exists.

### 11. Checking a Nullable Right-Side Column

```sql
where m.name is null
```

A matching manager could theoretically
have a NULL name in a nullable schema.

Use the non-nullable primary key:

```sql
where m.employee_id is null
```

### 12. Omitting ORDER BY

The problem requires ascending employee IDs.

Relational tables do not guarantee
a particular result ordering.

## Logical Query Execution Order

The original query follows this
conceptual processing sequence:

### Inner Query

1. FROM: Access Employees.
2. SELECT: Retrieve existing employee IDs.

### Outer Query

1. FROM: Access Employees.
2. WHERE: Apply the salary restriction
   and manager absence condition.
3. SELECT: Retrieve employee_id.
4. ORDER BY: Sort the qualifying IDs.

The subquery is logically independent
of the outer query.

The database may materialize its result,
perform indexed membership checks,
or transform the predicate into an
alternative execution strategy.

The logical query structure does not
guarantee a specific physical execution order.

## Mathematical Proof of Correctness

Let E represent the set of existing employees.

Define:

S = {employee_id of every employee in E}

For an arbitrary employee e, define:

SalaryCondition(e):

e.salary < 30000

ManagerCondition(e):

e.manager_id is not NULL
and e.manager_id does not belong to S.

There are three possible manager situations.

### Case 1: Existing Manager

If e.manager_id belongs to S,
the manager exists in Employees.

NOT IN evaluates to FALSE.

The employee is correctly excluded.

### Case 2: Departed Manager

If e.manager_id is non-NULL and absent from S,
NOT IN evaluates to TRUE.

The employee is included exactly when
their salary is less than 30000.

Under the problem's business rules,
the absent manager has left the company.

### Case 3: No Manager

If e.manager_id is NULL, NOT IN evaluates
to UNKNOWN for the nonempty employee ID set.

WHERE excludes that employee.

### Conclusion

The original query returns every employee
satisfying both required conditions and
excludes all employees who do not.

The primary key ensures that qualifying
employee IDs cannot be duplicated.

ORDER BY provides the required ordering.

Therefore, the original query is correct.

## Complexity Analysis

Let:

- N = Total number of employees.
- M = Number of employees satisfying the salary condition.
- R = Number of qualifying result records.

We have:

R <= M <= N

### Non-Correlated Subquery With Hash Membership

One possible execution strategy is:

1. Build a set of all existing employee IDs.
2. Examine employee records.
3. Check manager membership using the set.
4. Sort qualifying employee IDs.

Set construction:

Expected O(N)

Membership checks:

Expected O(M)

Final sorting, if required:

O(R log R)

Possible overall time:

O(N + R log R)

Auxiliary Space:

O(N), excluding output and engine-specific buffers.

This assumes efficient hash-based membership testing.

### Primary-Key Lookup Strategy

The employee_id primary key supports
efficient B-tree lookups.

For each salary-qualified employee,
the engine can search for their manager ID.

Possible Time Complexity:

O(N + M log(N + 1) + R log R)

The final sorting cost may be reduced
if the execution plan already provides
the necessary employee ID ordering.

### Naive Repeated Scanning

If the engine scans the entire employee
table for every salary-qualified employee:

Possible Time Complexity:

O(N * M)

Worst case:

O(N^2)

However, this should not be treated as
the guaranteed complexity of NOT IN
or NOT EXISTS.

### LEFT JOIN Approach

With indexed manager lookups, a possible
strategy has similar lookup complexity.

The join may also be optimized using
other supported algorithms.

Because employee_id is unique, every
employee has at most one manager match.

### Important Clarification

Actual database performance depends on:

- Index availability.
- Salary selectivity.
- Subquery materialization.
- Anti-join transformations.
- Join algorithms.
- Sorting requirements.
- Available memory.
- Database optimizer decisions.

The original query should not automatically
be classified as O(N^2) merely because
it contains a subquery.

## Performance Considerations

### 1. Existing Primary-Key Index

```sql
primary key (employee_id)
```

This supports efficient checks for
whether a manager record exists.

No additional identical index is required.

### 2. Index on Salary

A production database could consider:

```sql
create index idx_employees_salary
on Employees(salary);
```

This may help retrieve employees
earning less than 30000.

Its usefulness depends on how selective
the salary condition is.

If most employees qualify, a table scan
may be more efficient.

### 3. Composite Index

A potential covering index is:

```sql
create index idx_salary_manager_employee
on Employees(salary, manager_id, employee_id);
```

It contains the columns used by
the outer query.

For InnoDB, secondary indexes already
include primary-key columns, so a
narrower index on salary and manager_id
may provide the necessary coverage.

Additional indexes should be evaluated
against storage and write-maintenance costs.

### 4. Index on manager_id

```sql
create index idx_employees_manager
on Employees(manager_id);
```

This may help queries that search for
all subordinates of a particular manager.

For the original absence check, the
employee_id primary key is the important
manager-lookup index.

An index on manager_id does not automatically
improve every anti-join query.

### 5. Avoid Redundant DISTINCT

```sql
select distinct employee_id
from Employees;
```

DISTINCT is unnecessary because
employee_id is already unique.

Membership testing is also unaffected
by duplicate inner values.

### 6. Inspect the Execution Plan

```sql
explain
select employee_id
from Employees
where salary < 30000
and manager_id not in (
    select employee_id
    from Employees
)
order by employee_id;
```

EXPLAIN can help identify:

- Table scans.
- Index-range scans.
- Primary-key lookups.
- Subquery materialization.
- Join order.
- Estimated rows examined.
- Sorting operations.

Modern MySQL versions can transform
eligible subqueries into semijoin
or antijoin strategies.

Whether a transformation applies depends
on the query, including its NULL semantics.

EXPLAIN ANALYZE can provide actual
execution statistics where supported.

No additional schema modifications
are required for LeetCode.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Salary 29999 and manager missing | Included |
| Salary 30000 and manager missing | Excluded |
| Salary 30001 and manager missing | Excluded |
| Salary below 30000 and manager exists | Excluded |
| Salary below 30000 and manager_id NULL | Excluded |
| Multiple employees share a departed manager | Include all qualifying employees |
| Every manager still exists | Empty result |
| All employees have NULL manager_id | Empty result |
| Every non-NULL manager ID is missing | Include salary-qualified employees |
| Only one employee exists with no manager | Empty result |
| Employee IDs are non-consecutive | Process normally |
| Employee names are duplicated | Process normally |
| Employee's immediate manager exists but higher manager left | Excluded |
| Empty Employees table | Empty result |
| Salary is NULL, if permitted | Excluded |

## Connection With DSA and Competitive Programming

The problem can be modeled as a set-membership
and filtering problem.

First, store all existing employee IDs
in an unordered_set.

Then examine every employee and check
whether their manager ID exists in the set.

### C++ Equivalent

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Employee {
    int employeeId;
    string name;
    optional<int> managerId;
    int salary;
};

vector<int> employeesWithMissingManagers(
    const vector<Employee>& employees
) {
    unordered_set<int> existingIds;

    // Store every existing employee ID
    for (const auto& employee : employees) {
        existingIds.insert(employee.employeeId);
    }

    vector<int> result;

    for (const auto& employee : employees) {

        // Apply the salary restriction
        if (employee.salary >= 30000) {
            continue;
        }

        // Ignore employees without managers
        if (!employee.managerId.has_value()) {
            continue;
        }

        int managerId = employee.managerId.value();

        // Check whether the manager is absent
        if (existingIds.count(managerId) == 0) {
            result.push_back(employee.employeeId);
        }
    }

    // Match the required SQL ordering
    sort(result.begin(), result.end());

    return result;
}
```

This implementation requires C++17 or later.

It assumes employee salaries are available
and employee IDs are unique.

### Dry Run

Existing IDs:

{1, 2, 3, 4, 5, 6, 7, 8, 10}

Employee 1:

Salary = 25000
Manager = 10
Manager exists.
Exclude.

Employee 2:

Salary = 28000
Manager = 15
Manager does not exist.
Include.

Employee 3:

Salary = 22000
Manager = NULL
Exclude.

Employee 5:

Salary = 18000
Manager = 15
Manager does not exist.
Include.

Employee 7:

Salary = 24000
Manager = 5
Manager exists.
Exclude.

Employee 8:

Salary = 29000
Manager = 99
Manager does not exist.
Include.

Result:

[2, 5, 8]

### Complexity

Set construction: Expected O(N)

Employee processing: Expected O(N)

Result sorting: O(R log R)

Total Expected Time:

O(N + R log R)

Auxiliary Space:

O(N), excluding the result.

Hash operations are assumed to have
efficient expected-time behavior.

## Alternative DSA Approach: Sorted IDs and Binary Search

Instead of using an unordered_set,
store all employee IDs in a sorted vector.

For each manager ID, use binary_search()
to check whether it exists.

### Complexity

Sorting IDs: O(N log N)

Membership checks: O(N log N)

Sorting output: O(R log R)

Overall Time: O(N log N)

The hash-set approach is generally
more direct for in-memory membership tests.

The binary-search approach illustrates
ordered lookup, conceptually related
to database B-tree index searches.

## SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| SELECT employee_id | Build employee ID collection |
| IN | Set membership |
| NOT IN | Absence from a set |
| WHERE | Conditional filtering |
| AND | Logical AND |
| NULL manager_id | Empty optional |
| NOT EXISTS | No matching element found |
| Primary key | Unique identifier |
| ORDER BY | std::sort() |
| Anti-join | Set-based absence filtering |

The underlying algorithm is membership
testing followed by filtering and sorting.

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

Anti-joins.

We need employees whose manager relationship
does not match an existing employee record.

### 2. Why did you use NOT IN?

The subquery returns all existing employee IDs.

NOT IN checks whether the employee's
manager_id is absent from those IDs.

### 3. Is the original subquery correlated?

No.

It does not reference any column
from the outer query.

### 4. What is a correlated subquery?

A subquery that references values
from its enclosing query.

For example:

```sql
where not exists (
    select 1
    from Employees m
    where m.employee_id = e.manager_id
)
```

### 5. Does NOT IN always execute the subquery once?

Not necessarily.

The subquery is logically independent,
but the actual execution strategy
depends on the optimizer.

### 6. Why is NOT IN safe in this problem?

The subquery selects employee_id,
which is a non-nullable primary key.

No NULL values can contaminate
the membership set.

### 7. What happens if the NOT IN subquery contains NULL?

If a candidate value does not match
any known value, the presence of NULL
can cause the result to become UNKNOWN.

WHERE then excludes the candidate.

### 8. Why does the original query exclude NULL manager IDs?

For the nonempty subquery:

NULL NOT IN (existing IDs)

evaluates to UNKNOWN.

WHERE retains only TRUE.

### 9. Is manager_id IS NOT NULL necessary?

Not in the original NOT IN formulation
under this schema.

It is useful for explicitly expressing
the business requirement.

### 10. Why is the NULL check necessary with NOT EXISTS?

A NULL manager ID cannot match an
employee ID using ordinary equality.

The subquery returns no records.

NOT EXISTS becomes TRUE.

Without the explicit NULL check,
employees who never had managers
would incorrectly qualify.

### 11. Why do we check salary < 30000?

The problem specifies a strict upper
salary boundary.

A salary of exactly 30000 is invalid.

### 12. Why should the inner subquery not filter salary?

A manager's existence does not depend
on their salary.

A highly paid manager is still
an existing employee.

### 13. Can the problem be solved without a subquery?

Yes.

Use a LEFT JOIN with appropriate
NULL checks.

```sql
select e.employee_id
from Employees e
left join Employees m
on e.manager_id = m.employee_id
where e.salary < 30000
and e.manager_id is not null
and m.employee_id is null
order by e.employee_id;
```

### 14. Why not use INNER JOIN?

INNER JOIN retains matching manager records.

We need employees without matching
manager records.

### 15. Why use m.employee_id IS NULL after LEFT JOIN?

employee_id is a non-nullable key.

A NULL value in the joined manager key
indicates that no manager record matched.

### 16. What is the difference between IN and EXISTS?

IN tests membership in a collection of values.

EXISTS tests whether the subquery
returns at least one row.

Their NULL semantics can differ.

### 17. Why use SELECT 1 inside EXISTS?

EXISTS checks whether a row exists.

The selected value is irrelevant
to the existence condition.

SELECT 1 communicates that intention.

### 18. Is NOT EXISTS always faster than NOT IN?

No.

Both may be optimized efficiently.

Performance depends on the schema,
indexes, data and execution plan.

### 19. What is an anti-join?

An operation returning records from
one relation that have no matching
record in another relation.

### 20. What is a semi-join?

An operation returning records from
one relation that have at least one
matching record in another relation,
without multiplying the outer records
by the number of matches.

### 21. Does the original query require DISTINCT?

No.

Each employee_id is unique.

NOT IN also does not multiply
outer records.

### 22. What happens if many employees report
to the same departed manager?

Each employee is evaluated independently.

Every employee satisfying the salary
condition qualifies.

### 23. Does the query check indirect managers?

No.

It checks only the immediate manager_id.

Recursive traversal would be needed
for multi-level hierarchy analysis.

### 24. How would you find all employees
whose managers are still present?

```sql
select employee_id
from Employees
where manager_id in (
    select employee_id
    from Employees
);
```

This is a membership-based semi-join.

### 25. How would you find employees
who have no manager?

```sql
select employee_id
from Employees
where manager_id is null;
```

These employees have no assigned manager.

That is different from having a
missing referenced manager.

### 26. How would you find all orphaned
manager references regardless of salary?

```sql
select employee_id, manager_id
from Employees
where manager_id is not null
and manager_id not in (
    select employee_id
    from Employees
);
```

Remove the salary restriction.

### 27. How would you identify the IDs of
departed managers rather than their employees?

```sql
select distinct manager_id
from Employees
where manager_id is not null
and manager_id not in (
    select employee_id
    from Employees
);
```

DISTINCT is necessary here because
multiple employees may reference
the same departed manager.

This identifies missing manager IDs that
are still referenced, not every manager
who has ever left the company.

### 28. How would you count affected employees
for each departed manager?

```sql
select manager_id,
       count(*) as affected_employees
from Employees
where manager_id is not null
and manager_id not in (
    select employee_id
    from Employees
)
group by manager_id;
```

For the dry-run example:

| manager_id | affected_employees |
|------------|--------------------|
| 15         | 2                  |
| 20         | 1                  |
| 30         | 1                  |
| 99         | 1                  |

Add salary < 30000 if only the
original qualifying employees
should be counted.

### 29. How would you find employees who have
no direct reports?

```sql
select m.employee_id
from Employees m
where not exists (
    select 1
    from Employees e
    where e.manager_id = m.employee_id
);
```

This reverses the direction of
the relationship.

It identifies employees who do not
manage anyone.

### 30. How would you display every employee
along with their manager's name?

```sql
select e.employee_id,
       e.name as employee_name,
       m.name as manager_name
from Employees e
left join Employees m
on e.manager_id = m.employee_id;
```

LEFT JOIN preserves employees without
matching manager records.

### 31. How would you classify every employee's
manager relationship?

```sql
select e.employee_id,
       case
           when e.manager_id is null
               then 'No Manager'
           when m.employee_id is null
               then 'Missing Manager'
           else 'Active Manager'
       end as manager_status
from Employees e
left join Employees m
on e.manager_id = m.employee_id;
```

The order of CASE conditions matters.

Check the original NULL manager ID first.

### 32. What is referential integrity?

Referential integrity ensures that
a reference to another record remains
consistent with the referenced relation.

A foreign key commonly enforces this property.

### 33. Can manager_id be an enforced foreign key here?

Not with ordinary enforcement while
retaining a non-NULL reference to a
physically deleted manager in the same table.

The original problem permits dangling
manager references.

An enforced self-referencing foreign key
would need different deletion behavior
or a different schema design.

### 34. What is an orphan record?

A record containing a reference to
another record that no longer exists.

In this problem, a non-NULL manager_id
without a matching employee_id is
an orphaned reference.

### 35. What is the difference between
NULL and an orphaned reference?

NULL means no referenced value
has been assigned.

An orphaned reference contains a value,
but the referenced record is absent.

These represent different business states.

### 36. Can ON DELETE CASCADE solve this problem?

It would change the deletion behavior.

If a self-referencing foreign key used
ON DELETE CASCADE, deleting a manager
could also delete referencing subordinates.

That is generally inappropriate for
employee-management systems.

The problem assumes subordinates remain.

### 37. What would ON DELETE SET NULL do?

Deleting a manager would change the
referencing manager_id values to NULL.

This prevents dangling references.

However, it also removes the distinction
between employees who never had managers
and employees whose managers left,
unless history is preserved separately.

### 38. What would ON DELETE RESTRICT do?

It would prevent deleting a manager
while other employee records still
reference that manager.

The organization would need to reassign
or otherwise handle the direct reports first.

### 39. What index is important for the manager lookup?

The existing employee_id primary-key index.

It supports efficient searches for
referenced manager records.

### 40. How would you optimize this query
for millions of employees?

Possible strategies include:

- Efficient primary-key manager lookups.
- Salary-based indexes when sufficiently selective.
- Comparing NOT IN and NOT EXISTS execution plans.
- Avoiding unnecessary grouping and DISTINCT.
- Maintaining explicit employee-status information.
- Preserving historical manager assignments.

Actual performance must be measured
using representative data.

## Production System Design: Employee Offboarding

This section is a hypothetical production
extension, not part of the original
LeetCode solution.

## Approach 1: Hard Deletion

The original problem describes a system
where departed employee records are removed.

Example:

```sql
delete from Employees
where employee_id = 15;
```

Employees referencing manager 15 retain
their previous manager_id.

Advantages:

- Simple removal of the employee record.

Disadvantages:

- Creates dangling references.
- Loses manager metadata.
- Complicates historical reporting.
- Prevents ordinary foreign-key enforcement
  of the same retained relationship.

A missing record could also result from
incorrect data rather than actual offboarding
in a production environment.

Therefore, absence alone should not always
be interpreted as employee departure.

## Approach 2: Soft Deletion and Employee Status

A production system could retain departed
employee records and mark them inactive.

```sql
create table Employees (
    employee_id bigint primary key,
    name varchar(100) not null,
    manager_id bigint,
    salary decimal(12,2) not null,
    employment_status varchar(20) not null,
    left_at datetime null,

    foreign key (manager_id)
        references Employees(employee_id),

    check (
        employment_status in ('ACTIVE', 'LEFT')
    )
);
```

When a manager leaves:

```sql
update Employees
set employment_status = 'LEFT',
    left_at = current_timestamp()
where employee_id = 15;
```

The manager record remains available.

The relationship remains referentially valid.

### Modified Query

```sql
select e.employee_id
from Employees e
join Employees m
on e.manager_id = m.employee_id
where e.salary < 30000
and e.employment_status = 'ACTIVE'
and m.employment_status = 'LEFT'
order by e.employee_id;
```

Advantages:

- Preserves historical manager information.
- Supports employee offboarding reports.
- Maintains referential integrity.
- Distinguishes actual departure from invalid references.

Disadvantages:

- Requires consistent status filtering.
- Retains additional data.
- Requires an appropriate retention and privacy policy.

## Approach 3: Historical Manager Assignments

A more advanced HR system could store
manager assignments separately.

```sql
create table EmployeeManagerHistory (
    assignment_id bigint primary key,
    employee_id bigint not null,
    manager_id bigint not null,
    valid_from datetime not null,
    valid_to datetime null,

    foreign key (employee_id)
        references Employees(employee_id),

    foreign key (manager_id)
        references Employees(employee_id),

    check (
        valid_to is null
        or valid_to > valid_from
    )
);
```

Example history:

| employee_id | manager_id | valid_from | valid_to |
|-------------|------------|------------|----------|
| 101 | 15 | 2025-01-01 | 2026-04-01 |
| 101 | 25 | 2026-04-01 | NULL |

This records who managed an employee
during each effective period.

The system can answer:

- Who is the current manager?
- Who was the manager on a historical date?
- Which employees were affected by offboarding?
- When was each employee reassigned?

Additional constraints or transactional
validation are required to prevent
overlapping manager assignments.

This relates to the point-in-time queries
studied in Product Price at a Given Date.

## Important DBMS Concept: Referential Actions

| Action | Behavior When Referenced Manager Is Deleted |
|--------|----------------------------------------------|
| RESTRICT | Prevent deletion while references exist |
| NO ACTION | Reject invalid references according to constraint semantics |
| CASCADE | Delete referencing subordinate records |
| SET NULL | Set referencing manager IDs to NULL |

In MySQL InnoDB, NO ACTION is effectively
equivalent to RESTRICT.

The appropriate action depends on
the relationship's business meaning.

For employee hierarchies, deleting an
employee should generally not imply
deleting all of their subordinates.

## Relationship With Previous Problems

### 1731. The Number of Employees Which Report
to Each Employee

Both problems use employee-manager relationships.

Problem 1731 uses an INNER SELF JOIN
to find existing manager-subordinate pairs.

The current problem uses an anti-join
to identify missing manager relationships.

### 570. Managers With at Least 5 Direct Reports

Used employee-manager matching and aggregation.

The current problem investigates the
opposite situation: an absent manager.

### 1581. Customer Who Visited but Did Not
Make Any Transactions

Both problems use absence-based filtering.

Customers without transactions can be
identified using LEFT JOIN or NOT EXISTS.

The current problem identifies employees
without matching manager records.

### 1045. Customers Who Bought All Products

The double NOT EXISTS alternative
uses relational division.

The current problem uses a simpler
absence-based membership condition.

### 1164. Product Price at a Given Date

Used NOT IN to identify products
without eligible price changes.

Both problems select a non-nullable
primary-key component in the membership
subquery, avoiding inner-NULL contamination.

### 1789. Primary Department for Each Employee

Demonstrated how subqueries can encode
business conditions involving multiple records.

The current problem uses a subquery
to verify whether a referenced entity exists.

## Key Takeaways

- A subquery is a query nested inside another query.
- Non-correlated subqueries are logically independent.
- Correlated subqueries reference outer query values.
- IN checks membership.
- NOT IN checks absence from a collection.
- EXISTS checks whether a matching row exists.
- NOT EXISTS checks whether no matching row exists.
- Anti-joins identify unmatched relationships.
- Semi-joins identify existing relationships.
- NOT IN requires careful NULL handling.
- Primary keys cannot contain NULL values.
- SQL supports TRUE, FALSE and UNKNOWN.
- WHERE retains only TRUE results.
- Outer NULL and inner NULL are different situations.
- NOT EXISTS may include NULL outer references.
- LEFT JOIN preserves unmatched records.
- Check a non-nullable right-side key to detect absence.
- NULL references differ from orphaned references.
- Referential integrity protects relationships.
- Foreign-key deletion actions affect related records.
- Soft deletion can preserve historical information.
- The salary filter must apply to the employee,
  not the employee's manager.
- DISTINCT is unnecessary when selecting a unique key.
- Subqueries do not automatically imply quadratic time.
- Database optimizers can transform membership queries.
- SQL anti-joins relate to hash-set membership in DSA.
- Historical manager assignments can support temporal queries.

## References

- [LeetCode Problem](https://leetcode.com/problems/employees-whose-manager-left-the-company/)
- [MySQL Comparison Functions and Operators](https://dev.mysql.com/doc/refman/8.0/en/comparison-operators.html)
- [MySQL Working with NULL Values](https://dev.mysql.com/doc/refman/8.0/en/working-with-null.html)
