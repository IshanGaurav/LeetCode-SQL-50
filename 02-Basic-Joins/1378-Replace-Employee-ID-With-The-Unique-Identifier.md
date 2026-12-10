# 1378. Replace Employee ID With The Unique Identifier

## Problem Link

[LeetCode - Replace Employee ID With The Unique Identifier](https://leetcode.com/problems/replace-employee-id-with-the-unique-identifier/)

**Difficulty:** Easy

**SQL Concepts:** LEFT JOIN, INNER JOIN, ON clause, table aliases, primary keys, composite keys, NULL handling

## Problem Understanding

The Employees table contains `id` (primary key) and `name`. The EmployeeUNI table contains `id` and `unique_id`, with `(id, unique_id)` as its composite primary key.

Return each employee's unique ID and name. If an employee has no matching unique ID, return NULL for that employee's unique_id. The result can be returned in any order.

## Intuition

Employee names and unique IDs are stored in separate tables, connected by the employee ID. We must retain every employee even if the mapping is missing. Therefore, use a LEFT JOIN with Employees as the left table rather than an INNER JOIN, which would discard unmatched employees.

## Observations

- `e.id = eu.id` is the matching condition.
- Employees without a mapping must appear with NULL in the right-hand columns.
- Table aliases `e` and `eu` distinguish columns and shorten the query.
- Only `eu.unique_id` and `e.name` are required.
- No WHERE, GROUP BY or ORDER BY clause is needed.

## Approach

1. Read Employees using the alias `e`.
2. LEFT JOIN EmployeeUNI using the alias `eu`.
3. Match the two tables on employee ID.
4. Preserve unmatched Employees rows, filling the right-table columns with NULL.
5. Select the unique ID and employee name.

## Dry Run

### Example Input: Employees

| id | name |
|---:|---|
| 1 | Alice |
| 2 | Bob |
| 3 | Charlie |
| 4 | David |
| 5 | Emily |

### Example Input: EmployeeUNI

| id | unique_id |
|---:|---:|
| 2 | 101 |
| 3 | 102 |
| 5 | 103 |

### Step 1: LEFT JOIN on employee ID

| e.id | e.name | eu.id | eu.unique_id |
|---:|---|---:|---:|
| 1 | Alice | NULL | NULL |
| 2 | Bob | 2 | 101 |
| 3 | Charlie | 3 | 102 |
| 4 | David | NULL | NULL |
| 5 | Emily | 5 | 103 |

Alice and David have no matching mapping, but LEFT JOIN retains their rows.

### Step 2: Select the required columns

| unique_id | name |
|---:|---|
| NULL | Alice |
| 101 | Bob |
| 102 | Charlie |
| NULL | David |
| 103 | Emily |

## Original SQL Query

```sql
# Write your MySQL query statement below
select  eu.unique_id , e.name
from Employees e
left join EmployeeUNI  eu
on e.id=eu.id
```

## SQL Solution With Comments

```sql
-- Retrieve the unique ID and employee name
select  eu.unique_id , e.name
from Employees e

-- Preserve every employee, including unmatched rows
left join EmployeeUNI  eu

-- Match records using employee ID
on e.id=eu.id
```

## Important Concepts

### 1. LEFT JOIN

LEFT JOIN returns matching records and preserves all unmatched rows from the left table. Unmatched right-hand columns are filled with NULL. LEFT JOIN and LEFT OUTER JOIN are equivalent.

### 2. INNER JOIN vs LEFT JOIN

| Feature | INNER JOIN | LEFT JOIN |
|---|---|---|
| Matching rows | Included | Included |
| Unmatched left rows | Excluded | Included |
| Unmatched right rows | Excluded | Excluded |
| Suitable for this problem | No | Yes |

An INNER JOIN would incorrectly exclude Alice and David:

```sql
select eu.unique_id, e.name
from Employees e
inner join EmployeeUNI eu
on e.id = eu.id;
```

### 3. Table Aliases and ON Clause

The aliases `e` and `eu` refer to Employees and EmployeeUNI within the query. They do not rename the underlying tables. The ON clause specifies which rows match: `e.id = eu.id`.

### 4. Primary Key vs Composite Primary Key

Employees has a primary key on `id`. EmployeeUNI has a composite primary key on `(id, unique_id)`. The combination must be unique; neither column is necessarily unique individually. If multiple mapping rows match an employee, the join returns one result per match.

### 5. ON vs WHERE in Outer Joins

ON determines which rows match. WHERE logically filters the result after the join. For example:

```sql
select eu.unique_id, e.name
from Employees e
left join EmployeeUNI eu
on e.id = eu.id
where eu.unique_id is not null;
```

This incorrectly removes employees without a mapping. The WHERE predicate rejects the NULL-extended rows.

## Alternative Approach: RIGHT JOIN

```sql
select eu.unique_id, e.name
from EmployeeUNI eu
right join Employees e
on e.id = eu.id;
```

Reversing the tables and using RIGHT JOIN preserves all Employees rows as well. The original LEFT JOIN is easier to read because Employees is the main table. Neither form is inherently faster when the optimizer produces equivalent plans.

## Logical Query Execution Order

1. FROM: identify the input tables.
2. JOIN and ON: match rows using employee ID.
3. Outer-join preservation: retain unmatched Employees rows with NULL right-hand columns.
4. SELECT: project unique_id and name.

The physical execution plan may differ from this logical description.

## Complexity Analysis

Let N be the number of Employees rows, M the number of EmployeeUNI rows, and R the number of result rows.

| Join strategy | Time complexity | Auxiliary space (simplified) |
|---|---|---|
| Nested loop without an index | O(N * M + N + R) | O(1) |
| Indexed nested loop (B-tree) | O(N * log(M + 1) + N + R) | Depends on plan |
| Hash join building on EmployeeUNI | Expected O(N + M + R) | O(M) |

These are simplified algorithmic estimates, excluding output storage and database execution buffers. Actual performance depends on indexes, available memory, data distribution, database version and execution plan.

## Performance Considerations

The composite primary key `(id, unique_id)` begins with `id`. A B-tree index on this key can support lookups by `id` through the leftmost-prefix principle. The optimizer determines whether an indexed join or another strategy is appropriate.

## Edge Cases

- Every employee has a mapping: return all matching names and unique IDs.
- No employee has a mapping: return every name with NULL unique_id.
- EmployeeUNI is empty: return all employee names with NULL unique_id.
- Employees is empty: return an empty result.
- Duplicate employee names: preserve the matching records for each employee.
- An EmployeeUNI row has no matching employee: exclude it.
- Multiple mappings for one employee: return one row per matching mapping.

## Key Takeaways

- LEFT JOIN preserves unmatched left-table rows.
- INNER JOIN returns only matching rows.
- RIGHT JOIN preserves unmatched right-table rows.
- Missing right-side matches produce NULL values.
- Table aliases improve readability and avoid ambiguous column references.
- Composite primary keys enforce uniqueness across a combination of columns.
- ON and WHERE have different effects in outer joins.
- Indexes may improve join performance, but actual performance depends on the execution plan.
