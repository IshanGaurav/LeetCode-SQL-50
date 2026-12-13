# 196. Delete Duplicate Emails

## Problem Link

[LeetCode - Delete Duplicate Emails](https://leetcode.com/problems/delete-duplicate-emails/)

**Difficulty:** Easy

**SQL Concepts:** DELETE, SELF JOIN, INNER JOIN, Implicit Joins, Explicit Joins, Non-Equi Joins, DML, MIN(), GROUP BY, HAVING, DISTINCT, Derived Tables, CTEs, ROW_NUMBER(), Duplicate Detection, Duplicate Removal, Primary Keys, Unique Constraints, Transactions, ACID, ROLLBACK, Referential Integrity, Indexing, Idempotency

## Problem Understanding

We are given the following table:

### Person

| Column | Data Type |
|--------|-----------|
| id     | int       |
| email  | varchar   |

- id uniquely identifies each record.
- Multiple records may contain the same email.
- Email addresses contain no uppercase letters.

Remove repeated email records while retaining the record
with the minimum ID for each email address.

The actual Person table must be modified.

Returning unique records through SELECT is insufficient.

The order of the remaining records does not matter.

## Intuition

Consider the following records:

| id | email |
|----|-------|
| 1 | amit@example.com |
| 3 | amit@example.com |
| 5 | amit@example.com |

All three records contain the same email address.

The record with id = 1 must be preserved because it
has the smallest ID.

The records with id = 3 and id = 5 must be deleted.

For every record, ask:

Does another record exist with the same email
and a smaller ID?

If the answer is yes, the current record is a duplicate
that must be removed.

If the answer is no, the current record is the
minimum-ID record for that email and must be retained.

A SELF JOIN allows us to compare records belonging
to the same table.

## Observations

- The duplicate-detection attribute is email.
- The primary key id uniquely identifies each record.
- Duplicate emails can occur multiple times.
- Records with different emails must not affect each other.
- Only the smallest ID for each email must survive.
- IDs do not need to be consecutive.
- The input does not need to be sorted.
- A record qualifies for deletion if another record
  has the same email and a strictly smaller ID.
- The minimum-ID record cannot satisfy this condition.
- SELF JOIN compares records within the same table.
- Table aliases distinguish the two logical roles.
- DELETE p1 specifies which matching records are removed.
- p2 is used only for identifying duplicates.
- Multiple join matches do not cause the same physical
  record to be deleted multiple times.
- DISTINCT is unnecessary in the DELETE statement.
- GROUP BY is unnecessary in the original solution.
- A SELECT statement alone cannot satisfy the requirement.
- The query is idempotent once duplicates are removed.
- A UNIQUE constraint can prevent future duplicates.

## Approach

1. Access Person using two aliases: p1 and p2.
2. Match records having identical email addresses.
3. Compare their IDs.
4. Retain join matches where p1.id > p2.id.
5. Delete only the matching p1 records.
6. Preserve the minimum-ID record for every email.

## Dry Run

### Custom Example: Person

| id | email |
|----|-------|
| 1 | amit@example.com |
| 2 | rahul@example.com |
| 3 | amit@example.com |
| 4 | priya@example.com |
| 5 | amit@example.com |
| 6 | rahul@example.com |

There are six records but only three unique emails.

### Step 1: Create Two Logical Table References

```sql
FROM Person p1, Person p2
```

Both aliases reference the same underlying table.

They do not create two physical copies of the table.

Conceptually, the query considers combinations of
records from the two table references.

### Step 2: Match Equal Emails

```sql
WHERE p1.email = p2.email
```

For amit@example.com, the matching combinations are:

| p1.id | p2.id |
|-------|-------|
| 1 | 1 |
| 1 | 3 |
| 1 | 5 |
| 3 | 1 |
| 3 | 3 |
| 3 | 5 |
| 5 | 1 |
| 5 | 3 |
| 5 | 5 |

These combinations include self-matches and
matches in both directions.

### Step 3: Compare IDs

```sql
AND p1.id > p2.id
```

Only combinations where p1 has the larger ID remain.

| p1.id | p2.id | Delete p1? |
|-------|-------|------------|
| 3 | 1 | Yes |
| 5 | 1 | Yes |
| 5 | 3 | Yes |
| 6 | 2 | Yes |

Notice that id = 5 matches two smaller records.

It is still deleted only once.

### Step 4: Identify Deletion Targets

The distinct IDs to delete are:

3, 5, 6

The remaining IDs are:

1, 2, 4

### Step 5: Execute DELETE

```sql
DELETE p1
```

Only records associated with the matching p1
references are deleted.

The p2 alias is not independently targeted for deletion.

### Final Person Table

| id | email |
|----|-------|
| 1 | amit@example.com |
| 2 | rahul@example.com |
| 4 | priya@example.com |

Every email appears exactly once, and the
smallest ID for each email is preserved.

## Original SQL Solution

```sql
# Write your MySQL query statement below

-- Delete duplicate records represented by p1
delete p1

-- Compare records within the same table
from person p1, person p2

-- Match records containing the same email
where p1.email = p2.email

-- Delete only records having a larger ID
and p1.id > p2.id
```

The original SQL logic has been preserved.

No logical correction is required.

The official table name is Person. Exact capitalization
is preferable on case-sensitive MySQL installations.

## Recommended SQL Solution

```sql
DELETE p1
FROM Person p1

INNER JOIN Person p2
    ON p1.email = p2.email
    AND p1.id > p2.id;
```

This formulation uses explicit INNER JOIN syntax.

It separates the table references from their join
conditions and expresses the same deletion rule.

## Important Concept 1: SELF JOIN

A SELF JOIN joins a table with itself.

For example:

```sql
SELECT p1.id, p2.id, p1.email
FROM Person p1
JOIN Person p2
    ON p1.email = p2.email;
```

Both p1 and p2 refer to Person but perform
different logical roles.

In this problem:

- p1 represents a possible deletion candidate.
- p2 represents a matching record with a smaller ID.

SELF JOIN is not a separate SQL keyword.

It is a technique implemented using ordinary joins
and different aliases for the same table.

Other applications include:

- Employee-manager relationships.
- Comparing records within a department.
- Detecting duplicate values.
- Finding consecutive records.
- Comparing historical transactions.

## Important Concept 2: Implicit vs Explicit Joins

### Implicit Join

```sql
SELECT p1.id, p2.id
FROM Person p1, Person p2
WHERE p1.email = p2.email;
```

The relationship is expressed in WHERE.

### Explicit Join

```sql
SELECT p1.id, p2.id
FROM Person p1
INNER JOIN Person p2
    ON p1.email = p2.email;
```

The relationship is expressed in ON.

Both formulations produce equivalent inner-join
results in this example.

Explicit JOIN syntax is generally preferable
because it makes join relationships easier to inspect.

It also reduces the risk of accidentally omitting
a join condition in a complex query.

Neither formulation is inherently faster simply
because of its syntax.

## Important Concept 3: Non-Equi Join

An equi join uses equality comparisons.

```sql
p1.email = p2.email
```

A non-equi join uses inequalities or other
non-equality comparisons.

```sql
p1.id > p2.id
```

The original query combines an equality condition
with an inequality condition.

Equality identifies the duplicate group.

The inequality determines which records must
be removed from that group.

## Important Concept 4: Multi-Table DELETE

Ordinary single-table DELETE:

```sql
DELETE FROM Person
WHERE id = 3;
```

MySQL also supports joined deletion syntax:

```sql
DELETE p1
FROM Person p1
JOIN Person p2
    ON p1.email = p2.email
    AND p1.id > p2.id;
```

The alias following DELETE specifies the target.

Only p1 is targeted.

If a physical record appears in both logical roles,
it can still be deleted when it qualifies as p1.

For example, id = 3 acts as:

- p1 when matched with id = 1.
- p2 when matched with id = 5.

It is deleted because it qualifies as p1.

The important distinction is that p2 matches alone
do not independently identify deletion targets.

## Important Concept 5: Why Use a Strict Inequality?

The condition:

```sql
p1.id > p2.id
```

ensures that the larger-ID record is deleted.

### Using Less Than

```sql
p1.id < p2.id
```

Deletes records having smaller IDs.

The largest ID survives instead of the smallest.

### Using Greater Than or Equal To

```sql
p1.id >= p2.id
```

Every record can match itself.

Consequently, every record could become a
deletion target.

### Using Not Equal To

```sql
p1.id <> p2.id
```

Every member of a duplicate group can match
another member.

The entire duplicate group could be deleted.

The strict greater-than condition is essential
for preserving exactly the correct record.

## Important Concept 6: Why SELECT DISTINCT Is Insufficient

```sql
SELECT DISTINCT email
FROM Person;
```

This returns unique email values but does not
modify the stored records.

Additionally:

```sql
SELECT DISTINCT id, email
FROM Person;
```

does not remove repeated emails because every
id-email combination is unique due to the primary key.

The original problem requires physical deletion
of unwanted records rather than result-level
duplicate elimination.

## Important Concept 7: Duplicate Detection With GROUP BY

To identify duplicated email addresses:

```sql
SELECT email,
       COUNT(*) AS frequency
FROM Person
GROUP BY email
HAVING COUNT(*) > 1;
```

Using the dry-run example:

| email | frequency |
|-------|-----------|
| amit@example.com | 3 |
| rahul@example.com | 2 |

This is useful for auditing the data.

However, it does not delete any records.

## Important Concept 8: MIN() and Record Preservation

We can identify the records that must survive using:

```sql
SELECT email,
       MIN(id) AS keep_id
FROM Person
GROUP BY email;
```

Intermediate result:

| email | keep_id |
|-------|---------|
| amit@example.com | 1 |
| rahul@example.com | 2 |
| priya@example.com | 4 |

The SELF JOIN approach does not explicitly
calculate MIN(id).

Instead, it deletes every record that has
a smaller matching record.

Both techniques express the same mathematical rule.

## Alternative Approach 1: GROUP BY and MIN() With JOIN

```sql
DELETE p
FROM Person p
JOIN (
    SELECT email,
           MIN(id) AS keep_id
    FROM Person
    GROUP BY email
) AS keepers
    ON p.email = keepers.email
WHERE p.id > keepers.keep_id;
```

### Intuition

1. Identify the smallest ID for every email.
2. Join each original record with its minimum ID.
3. Delete records whose IDs are greater.

Unlike the original pairwise self join, each
record matches one grouped minimum-ID record.

This may reduce intermediate join cardinality
when individual duplicate groups are large.

## Alternative Approach 2: NOT IN With Derived Table

```sql
DELETE FROM Person
WHERE id NOT IN (
    SELECT keep_id
    FROM (
        SELECT MIN(id) AS keep_id
        FROM Person
        GROUP BY email
    ) AS keepers
);
```

The inner derived table contains all IDs
that must be preserved.

The DELETE statement removes every other ID.

MIN(id) returns a non-NULL value for each
nonempty group because id is a primary key.

Therefore, the usual NULL-related problems
of NOT IN do not arise from these keeper IDs.

This grouped derived table also avoids the
direct target-table subquery restriction in MySQL.

## Important MySQL Concept: Error 1093

The following direct formulation may be rejected:

```sql
DELETE FROM Person
WHERE id NOT IN (
    SELECT MIN(id)
    FROM Person
    GROUP BY email
);
```

MySQL restricts selecting directly from a table
that is also being modified by certain statements.

The resulting error is commonly identified as:

ERROR 1093

The restriction can be avoided by using:

- A joined DELETE, as in the original solution.
- A derived table that is materialized rather
  than merged into the modifying query.
- An appropriate temporary table.

An arbitrary extra nested SELECT does not
universally solve this restriction if the optimizer
can merge the derived table.

GROUP BY and aggregate functions in the keeper
derived table prevent that type of merging.

## Alternative Approach 3: ROW_NUMBER()

```sql
DELETE p
FROM Person p
JOIN (
    SELECT id,
           ROW_NUMBER() OVER (
               PARTITION BY email
               ORDER BY id ASC
           ) AS rn
    FROM Person
) AS ranked
    ON p.id = ranked.id
WHERE ranked.rn > 1;
```

### Intuition

Partition records by email.

Order each partition by ID in ascending order.

Assign a sequential row number to each record.

### Intermediate Result

| id | email | rn |
|----|-------|----|
| 1 | amit@example.com | 1 |
| 3 | amit@example.com | 2 |
| 5 | amit@example.com | 3 |
| 2 | rahul@example.com | 1 |
| 6 | rahul@example.com | 2 |
| 4 | priya@example.com | 1 |

The record with rn = 1 is the minimum-ID record.

Delete all records having rn > 1.

This requires MySQL 8.0 or later.

## Important Concept 9: ROW_NUMBER vs DENSE_RANK

In Department Top Three Salaries, DENSE_RANK()
was necessary to preserve tied salary levels.

In this problem, ROW_NUMBER() naturally assigns
one surviving record per email.

Because id is unique, ranking by id would also
produce identical rankings using RANK() and
DENSE_RANK().

However, ROW_NUMBER() communicates the intended
requirement more directly:

Keep exactly one record per email group.

For a generalized deduplication problem using
a nonunique ordering attribute, additional
tie-breaking columns may be necessary.

## Alternative Approach 4: CTE and ROW_NUMBER()

```sql
WITH ranked AS (
    SELECT id,
           ROW_NUMBER() OVER (
               PARTITION BY email
               ORDER BY id
           ) AS rn
    FROM Person
)
DELETE p
FROM Person p
JOIN ranked r
    ON p.id = r.id
WHERE r.rn > 1;
```

The CTE separates duplicate classification
from the deletion operation.

This is useful when deduplication rules
become more complicated.

For example, retain the most recently updated
record or the record with the most complete
profile information.

The original problem requires the smallest ID,
so the ordering must remain ascending by id.

## Comparison of Approaches

| Approach | Main Advantage | Limitation |
|----------|----------------|------------|
| Original implicit self join | Concise | Potentially many matching pairs |
| Explicit joined DELETE | Readable and direct | Pairwise join processing |
| GROUP BY + MIN() | One keeper per email | Requires aggregation |
| NOT IN + derived table | Explicit survivor list | Target-table restriction requires care |
| ROW_NUMBER() | Flexible deduplication rules | Requires window functions |
| CTE + ROW_NUMBER() | Clear separation of stages | MySQL 8.0+ |

The original self-join solution is excellent
for this problem.

The MIN() and ROW_NUMBER() approaches are
particularly useful for interview preparation.

## Common Incorrect Approaches

### 1. Deleting Smaller IDs

```sql
DELETE p1
FROM Person p1
JOIN Person p2
    ON p1.email = p2.email
    AND p1.id < p2.id;
```

Keeps the largest ID rather than the smallest.

### 2. Using >= Instead of >

Allows each record to match itself.

This could delete every record.

### 3. Omitting the Email Comparison

```sql
WHERE p1.id > p2.id
```

Compares unrelated email records.

It could leave only the globally smallest ID.

### 4. Deleting From Both Aliases

```sql
DELETE p1, p2
FROM Person p1
JOIN Person p2
    ON p1.email = p2.email
    AND p1.id > p2.id;
```

Both matched sides are targeted.

This can remove the records that should survive.

### 5. Deleting Every Duplicated Email Group

Deleting all rows whose email appears more
than once would remove the complete group.

Exactly one member must survive.

### 6. Keeping MAX(id)

The problem specifies MIN(id).

Keeping the largest ID violates the requirement.

### 7. Using SELECT DISTINCT

Changes only the query output.

The underlying duplicate records remain.

### 8. Using ROW_NUMBER() Without ORDER BY id

The chosen surviving record would not
necessarily have the smallest ID.

### 9. Filtering ROW_NUMBER() at the Same Query Level

Window-function results cannot be referenced
directly in the WHERE clause of the same
query block in MySQL.

Use a CTE or derived table.

### 10. Ignoring MySQL's Target-Table Restriction

Direct subqueries referencing the modification
target can produce Error 1093.

Use a supported joined deletion or materialized
derived-table formulation.

## Mathematical Proof of Correctness

Consider all records sharing an email value e.

Let their distinct IDs be:

i1 < i2 < i3 < ... < ik

### Minimum-ID Record

For the record with id = i1, no record having
the same email has a smaller ID.

Therefore, the condition:

p1.id > p2.id

cannot be satisfied when p1.id = i1.

The minimum-ID record survives.

### Every Other Record

For any record with id = ij, where j > 1:

ij > i1

The minimum-ID record has the same email.

Therefore, there exists a p2 record satisfying:

p1.email = p2.email

and:

p1.id > p2.id

Consequently, every nonminimum record
qualifies for deletion.

### Conclusion

For every email group:

- The minimum-ID record survives.
- Every other record is deleted.

Because the email equality condition prevents
comparisons across different email groups,
the same reasoning applies independently
to every email address.

Hence, the original query is correct.

## Complexity Analysis

Let:

- N = Total number of Person records.
- U = Number of distinct email groups.
- k_i = Number of records in email group i.

The sum of all group sizes equals N.

### Original SELF JOIN

For a duplicate group containing k records,
the number of matching pairs satisfying:

p1.id > p2.id

is:

k * (k - 1) / 2

For example, with three duplicate records:

3 * 2 / 2 = 3 matching pairs

Only two physical records need to be deleted.

Across all groups, the number of qualifying
pairs is:

SUM(k_i * (k_i - 1) / 2)

In the worst case, all N records contain
the same email.

The number of qualifying pairs is then:

N * (N - 1) / 2

This is O(N²).

Actual execution may avoid some unnecessary work
through index access and optimizer strategies.

### GROUP BY and MIN() Approach

With efficient hash-based aggregation,
computing minimum IDs can require expected O(N)
processing.

Joining back to the keeper records can also
be efficient with suitable indexes or join methods.

Sort-based grouping may introduce O(N log N) work.

### ROW_NUMBER() Approach

Ordering records by email and id may require:

O(N log N)

Once ordered, assigning row numbers requires:

O(N)

A compatible index may reduce some ordering costs.

### Space Complexity

Grouped minimum-ID storage:

O(U)

Window sorting or intermediate materialization:

Potentially O(N)

A self join can have a large logical matching
result, but the database need not materialize
all matching pairs simultaneously.

### Deletion Costs

The number of physical rows removed is:

N - U

Additional costs include:

- Updating secondary indexes.
- Acquiring locks.
- Maintaining undo and redo information.
- Checking foreign-key constraints.
- Executing triggers.
- Replication and transaction-log overhead.

These complexity estimates describe possible
execution strategies, not guaranteed MySQL plans.

## Performance Considerations

### 1. Composite Index

A possible supporting index is:

```sql
CREATE INDEX idx_person_email_id
ON Person(email, id);
```

This aligns with both parts of the join condition:

- Equality on email.
- Range comparison on id.

It may also support grouping and ordered
processing of duplicate email records.

In InnoDB, secondary indexes already contain
primary-key information. An email-only index
may therefore provide similar useful access
when id is the primary key.

Inspect existing indexes before adding new ones.

### 2. Leftmost Prefix Principle

An index beginning with email is naturally
aligned with email-based duplicate detection.

The primary-key index on id alone does not
directly organize records by email.

### 3. Use EXPLAIN

```sql
EXPLAIN
SELECT DISTINCT p1.id
FROM Person p1
JOIN Person p2
    ON p1.email = p2.email
    AND p1.id > p2.id;
```

This helps inspect candidate-selection performance.

Check:

- Join access methods.
- Available and selected indexes.
- Estimated records examined.
- Filtering conditions.
- Intermediate processing.

The SELECT is a diagnostic equivalent for
identifying deletion targets, not the actual
LeetCode submission.

### 4. Large Duplicate Groups

For groups containing many repeated records,
a pairwise self join can generate considerably
more matches than necessary.

Aggregating to one minimum ID per email or
using ROW_NUMBER() may reduce this overhead.

Measure the actual execution plans.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| All emails unique | Delete nothing |
| One record | Preserve the record |
| Email appears twice | Delete larger ID |
| Email appears many times | Preserve minimum ID only |
| All records have same email | Preserve one record |
| Multiple duplicate groups | Process independently |
| IDs contain gaps | No problem |
| Records are unordered | No problem |
| Empty table | Delete nothing |
| Repeated execution | No further deletions |
| Different letter cases | Outside original uppercase constraint |
| NULL emails in a modified schema | Requires defined NULL handling |

The original equality comparison does not
match two NULL email values.

If a modified requirement treats NULL emails
as duplicate values, MySQL's NULL-safe equality
operator can be used:

```sql
p1.email <=> p2.email
```

Whether unknown email values should be treated
as duplicates is a business decision.

## Important Concept: Idempotency

An operation is idempotent if repeating it
does not produce additional changes after
the initial successful application.

Before deletion:

| id | email |
|----|-------|
| 1 | amit@example.com |
| 3 | amit@example.com |
| 5 | amit@example.com |

After first execution:

| id | email |
|----|-------|
| 1 | amit@example.com |

After second execution:

| id | email |
|----|-------|
| 1 | amit@example.com |

No smaller-ID matching record exists.

Therefore, executing the same deletion again
does not remove additional records, assuming
the table has not otherwise changed.

This property is valuable in migration scripts
and retryable data-cleaning operations.

## Important DBMS Concept: DELETE vs TRUNCATE vs DROP

| Feature | DELETE | TRUNCATE | DROP |
|---------|--------|----------|------|
| Removes selected rows | Yes | No | No |
| Supports WHERE | Yes | No | No |
| Removes all rows | Optional | Yes | Yes |
| Preserves table definition | Yes | Yes | No |
| SQL classification | DML | DDL in MySQL | DDL |
| Ordinary transaction rollback in MySQL | Possible with InnoDB before commit | No | No |
| Fires DELETE triggers | Yes | No | No |
| Resets AUTO_INCREMENT counter | Generally no | Yes | Not applicable |

DELETE is the correct operation because
only unwanted duplicate records must be removed.

TRUNCATE and DROP would remove required data.

MySQL TRUNCATE TABLE and DROP TABLE normally
cause implicit commits.

## Important DBMS Concept: Transactions and ACID

A transaction groups database operations
into a logical unit of work.

### Atomicity

The transaction succeeds completely or
its changes are rolled back.

### Consistency

The database must preserve declared constraints
and applicable integrity rules.

### Isolation

Concurrent transactions interact according
to the configured isolation level.

### Durability

Successfully committed changes survive
supported recovery scenarios.

For transactional tables such as InnoDB,
DELETE operations can be rolled back before
the transaction commits.

## Safe Production Deletion Workflow

This workflow is a production extension,
not required for LeetCode.

### Step 1: Preview Deletion Targets

```sql
SELECT DISTINCT p1.id,
                p1.email
FROM Person p1
JOIN Person p2
    ON p1.email = p2.email
    AND p1.id > p2.id
ORDER BY p1.id;
```

DISTINCT is useful in the preview because
one record can match multiple smaller records.

### Step 2: Start a Transaction

```sql
START TRANSACTION;
```

### Step 3: Execute the Deletion

```sql
DELETE p1
FROM Person p1
JOIN Person p2
    ON p1.email = p2.email
    AND p1.id > p2.id;
```

### Step 4: Inspect Affected Rows

```sql
SELECT ROW_COUNT() AS deleted_records;
```

Execute this immediately after DELETE
to inspect its affected-row count.

### Step 5: Verify Remaining Records

```sql
SELECT email,
       COUNT(*) AS frequency
FROM Person
GROUP BY email
HAVING COUNT(*) > 1;
```

For the original non-NULL email model,
the verification query should return no rows.

### Step 6: Commit or Roll Back

If the result is correct:

```sql
COMMIT;
```

If the result is incorrect:

```sql
ROLLBACK;
```

These are alternative decisions, not commands
to execute sequentially.

A production cleanup also requires an appropriate
backup, concurrency controls and an assessment
of related records before deletion.

A preview query alone does not guarantee that
concurrent changes cannot alter deletion targets.

## Important Concept: Autocommit

MySQL commonly uses autocommit mode by default.

A standalone successful DELETE may therefore
be committed immediately.

An ordinary ROLLBACK cannot undo a transaction
that has already committed.

START TRANSACTION allows explicit control
over when the changes become committed.

Transaction behavior also depends on the
table's storage engine.

## Important Concept: Primary Key vs UNIQUE Constraint

The existing primary key is:

```sql
PRIMARY KEY (id)
```

This prevents duplicate IDs.

However, it does not prevent duplicate emails.

To prevent future duplicate non-NULL emails,
a production system might add:

```sql
ALTER TABLE Person
ADD CONSTRAINT uq_person_email UNIQUE (email);
```

Existing duplicates must first be resolved.

The constraint uses the column's comparison
and collation semantics.

MySQL UNIQUE indexes generally permit
multiple NULL values.

If email is mandatory, an appropriate NOT NULL
constraint should also be enforced.

This schema change is not part of LeetCode 196.

## Important Concept: Database Integrity

Deleting duplicate user records can be more
complicated in production than in this problem.

Suppose other tables reference Person.id:

- Orders.
- Payments.
- User profiles.
- Bookings.
- Audit records.

If a deleted duplicate owns related records,
the database may:

- Reject the deletion due to foreign keys.
- Delete related records through cascading actions.
- Set related references to NULL, if configured.

A deduplication process may need to merge
the related records into the surviving entity
before deleting duplicates.

The smallest ID is a rule defined by this problem.

It is not automatically the best survivor-selection
rule for real customer accounts.

## Connection With DSA and Competitive Programming

This problem is equivalent to finding the
minimum ID for every distinct email.

It can be solved using a hash map.

## C++ Approach 1: Hash Map

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Person {
    int id;
    string email;
};

vector<Person> removeDuplicates(
    const vector<Person>& people
) {
    unordered_map<string, int> minId;

    // Determine the smallest ID for each email
    for (const auto& p : people) {

        auto it = minId.find(p.email);

        if (it == minId.end()) {
            minId[p.email] = p.id;
        } else {
            it->second = min(it->second, p.id);
        }
    }

    vector<Person> result;

    // Retain only the minimum-ID record
    for (const auto& p : people) {

        if (p.id == minId[p.email]) {
            result.push_back(p);
        }
    }

    return result;
}
```

### Dry Run

| Record Processed | Minimum-ID Map |
|------------------|----------------|
| (1, amit) | amit: 1 |
| (2, rahul) | amit: 1, rahul: 2 |
| (3, amit) | amit: 1, rahul: 2 |
| (4, priya) | amit: 1, rahul: 2, priya: 4 |
| (5, amit) | No change |
| (6, rahul) | No change |

The second pass retains IDs:

1, 2, 4

### Complexity

Expected time complexity: O(N)

Auxiliary space: O(U)

These estimates treat email hashing and comparison
as bounded-cost operations.

For arbitrarily long emails, their character
processing and storage costs must also be considered.

The C++ function returns a cleaned collection.
Unlike SQL DELETE, it does not itself modify
the original collection.

## C++ Approach 2: Sorting

```cpp
vector<Person> removeDuplicatesBySorting(
    vector<Person> people
) {
    // Sort by email, then by ID
    sort(
        people.begin(),
        people.end(),
        [](const Person& a, const Person& b) {
            if (a.email != b.email) {
                return a.email < b.email;
            }

            return a.id < b.id;
        }
    );

    // Keep the first record of each email group
    people.erase(
        unique(
            people.begin(),
            people.end(),
            [](const Person& a, const Person& b) {
                return a.email == b.email;
            }
        ),
        people.end()
    );

    return people;
}
```

Sorting places records with identical emails
next to each other.

The secondary ID ordering places the smallest
ID first within each group.

std::unique() compacts adjacent duplicates,
and erase() removes the unwanted suffix.

Time complexity: O(N log N) comparisons.

String comparison costs depend on email lengths.

This implementation receives the input vector
by value and may require O(N) record storage
for the copied collection.

## SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| GROUP BY email | Hash map keyed by email |
| MIN(id) | Minimum-value update |
| SELF JOIN | Pairwise comparison |
| WHERE p1.id > p2.id | Conditional comparison |
| ROW_NUMBER() | Sequential position in sorted group |
| DELETE | Remove elements from a collection |
| UNIQUE constraint | Uniqueness invariant |
| DISTINCT | Set-based deduplication |
| Composite index | Ordered lookup by multiple attributes |

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

Duplicate removal using a SELF JOIN while
preserving the minimum-ID record per group.

### 2. Why is a SELF JOIN required in your approach?

We need to compare records belonging
to the same Person table.

### 3. Why use two aliases?

They distinguish the deletion candidate
from the comparison record.

### 4. Why compare email addresses?

The email column defines duplicate groups.

### 5. Why use p1.id > p2.id?

It identifies records having another
matching record with a smaller ID.

### 6. Why is the minimum ID always preserved?

There is no smaller ID in its email group.

### 7. What happens if you use p1.id < p2.id?

The largest ID survives instead.

### 8. What happens if you use >=?

Records match themselves, potentially
causing every record to be deleted.

### 9. What happens if you use <>?

Every member of a duplicate group may
become a deletion target.

### 10. What does DELETE p1 mean?

Only matching records associated with
the p1 target alias are deleted.

### 11. Is a physical record deleted multiple times if it has multiple join matches?

No.

A qualifying physical row is deleted once.

### 12. Does the SELF JOIN create two copies of the database table?

No.

The aliases represent separate logical
references to the same table.

### 13. What is an implicit join?

A join expressed using comma-separated
table references and filtering predicates.

### 14. Why prefer explicit JOIN syntax?

It makes relationship conditions easier
to distinguish and maintain.

### 15. Is an implicit join necessarily slower?

No.

Equivalent queries can produce equivalent
execution plans.

### 16. Can SELECT DISTINCT solve this problem?

No.

It does not modify the underlying table.

### 17. How would you detect duplicate emails without deleting them?

```sql
SELECT email, COUNT(*) AS frequency
FROM Person
GROUP BY email
HAVING COUNT(*) > 1;
```

### 18. How would you identify the surviving IDs?

```sql
SELECT email, MIN(id) AS keep_id
FROM Person
GROUP BY email;
```

### 19. How would you preview the IDs to delete?

```sql
SELECT DISTINCT p1.id
FROM Person p1
JOIN Person p2
    ON p1.email = p2.email
    AND p1.id > p2.id;
```

### 20. Can the problem be solved using window functions?

Yes.

Use ROW_NUMBER() partitioned by email,
ordered by ascending id.

Delete rows whose row number exceeds one.

### 21. Why does ROW_NUMBER() work here but not directly in Department Top Three Salaries?

This problem must preserve exactly one
record per duplicate group.

Department Top Three Salaries must preserve
all employees belonging to qualifying distinct
salary levels.

### 22. Can RANK() or DENSE_RANK() also work here?

Yes, when ordering by the unique ID.

There are no tied IDs within a partition.

### 23. What is MySQL Error 1093?

A restriction involving certain statements
that directly select from their modification
target in a subquery.

A supported joined DELETE or materialized
derived table can avoid the restriction.

### 24. What happens when all emails are unique?

No deletion targets exist.

The table remains unchanged.

### 25. What happens when all emails are identical?

Only the globally smallest ID survives.

### 26. Do IDs need to be consecutive?

No.

Only their relative ordering matters.

### 27. Is this operation idempotent?

Yes, when no new records are introduced
between executions.

Once duplicates are removed, another execution
makes no additional changes.

### 28. How many records are deleted?

For N records and U distinct non-NULL emails:

Deleted records = N - U

### 29. How would you keep the largest ID instead?

Reverse the inequality:

```sql
DELETE p1
FROM Person p1
JOIN Person p2
    ON p1.email = p2.email
    AND p1.id < p2.id;
```

### 30. How would you keep the two smallest IDs for each email?

Use ROW_NUMBER() ordered by id within
each email group.

Delete records with rn > 2.

### 31. How would you deduplicate by multiple columns?

Match all columns defining the duplicate group.

For example, with a hypothetical name column:

```sql
ON p1.email = p2.email
AND p1.name = p2.name
AND p1.id > p2.id
```

### 32. How would you count duplicate records beyond the first occurrence?

```sql
SELECT COUNT(*) - COUNT(DISTINCT email)
       AS redundant_records
FROM Person;
```

This assumes non-NULL emails.

### 33. What is the difference between a primary key and a unique constraint?

A primary key identifies table records
and does not permit NULL values.

A table has one primary-key constraint,
which may contain multiple columns.

Additional UNIQUE constraints enforce
uniqueness over other attributes.

NULL behavior depends on the database.

### 34. How can you prevent duplicate emails permanently?

Clean existing duplicate records and enforce
an appropriate UNIQUE constraint on email.

### 35. Can DELETE be rolled back?

Yes, for transactional tables such as InnoDB,
provided the transaction has not committed.

### 36. What is autocommit?

A mode in which individual successful
statements normally commit automatically
unless an explicit transaction is active.

### 37. What is the difference between DELETE and TRUNCATE?

DELETE supports selective row removal.

TRUNCATE removes all table rows and has
different transaction semantics in MySQL.

### 38. What is the difference between TRUNCATE and DROP?

TRUNCATE retains the table definition.

DROP removes the table itself.

### 39. What happens if the deleted record is referenced by a foreign key?

The result depends on the configured
referential action, such as RESTRICT,
CASCADE or SET NULL.

### 40. What index may improve duplicate detection?

An index beginning with email, potentially
including id.

Measure the actual execution plan.

### 41. Why can large duplicate groups make a self join expensive?

A group of k records can produce
k * (k - 1) / 2 qualifying pairs.

The number of comparisons can be much larger
than the number of records to delete.

### 42. How would you safely remove duplicates from millions of production records?

- Establish the correct duplicate definition.
- Identify which records should survive.
- Inspect foreign-key references.
- Back up the affected data.
- Generate and verify deletion candidates.
- Use indexed, bounded cleanup operations.
- Control concurrent writes.
- Verify the cleaned data.
- Enforce uniqueness to prevent recurrence.

### 43. Does a smaller ID always mean an older account?

No.

IDs may be imported, manually assigned
or generated by distributed systems.

Use a trustworthy creation timestamp if
the real requirement concerns chronological age.

### 44. Why should duplicate prevention be implemented at the database level?

An application-level existence check can
be vulnerable to concurrent insertions.

A database uniqueness constraint provides
an authoritative integrity guarantee.

## Advanced Extension: Keep the Most Recent Record

Assume a modified Person table contains updated_at.

```sql
WITH ranked AS (
    SELECT id,
           ROW_NUMBER() OVER (
               PARTITION BY email
               ORDER BY updated_at DESC, id ASC
           ) AS rn
    FROM Person
)
DELETE p
FROM Person p
JOIN ranked r
    ON p.id = r.id
WHERE r.rn > 1;
```

This preserves the most recently updated record.

The ID acts as a deterministic tie-breaker
when update timestamps are identical.

The ranking rule differs from the original
LeetCode requirement.

## Advanced Extension: Duplicate Auditing

To classify every record before deletion:

```sql
WITH classified AS (
    SELECT id,
           email,
           MIN(id) OVER (
               PARTITION BY email
           ) AS keep_id,
           COUNT(*) OVER (
               PARTITION BY email
           ) AS frequency
    FROM Person
)
SELECT id,
       email,
       keep_id,
       frequency,
       CASE
           WHEN id = keep_id THEN 'KEEP'
           ELSE 'DELETE'
       END AS cleanup_action
FROM classified
ORDER BY email, id;
```

This produces an auditable view of the proposed
cleanup without modifying the database.

## Production System Design: User Account Deduplication

This section is a hypothetical production
extension, not part of LeetCode 196.

A real user-management system should prevent
unintentional duplicate accounts while preserving
valid account information.

### Suggested Schema

```sql
CREATE TABLE Users (
    user_id BIGINT PRIMARY KEY,
    email VARCHAR(254) NOT NULL,

    created_at DATETIME NOT NULL,

    CONSTRAINT uq_users_email UNIQUE (email)
);
```

The email uniqueness rule must match the
application's intended account identity model.

Applications should not automatically merge
accounts simply because two stored email
values appear similar.

Ownership, verification, provider-specific
behavior and related records must be considered.

## Production Workflow: Safe Account Merging

```mermaid
flowchart TD
    A[Detect possible duplicates] --> B[Verify account identity]
    B --> C[Select surviving account]
    C --> D[Inspect related records]
    D --> E[Resolve merge conflicts]
    E --> F[Transfer eligible references]
    F --> G[Remove redundant records]
    G --> H[Verify database integrity]
    H --> I[Enforce uniqueness]
```

When accounts have associated payments,
orders or other records, deleting duplicates
without merging references can cause data loss.

An account-merge process may require
transactional updates, audit records,
authorization and manual verification.

## Advanced System Design Concept: Race Conditions

Consider two concurrent registration requests
using the same email.

Request A checks whether the email exists.

Request B performs the same check.

Both find no matching account.

Both attempt to insert a new record.

Without an appropriate uniqueness constraint,
both insertions may succeed.

With a UNIQUE constraint, the database
prevents both conflicting inserts from
successfully creating separate records.

The application must appropriately handle
the resulting uniqueness conflict.

## Advanced System Design Concept: Batch Deletion

Deleting millions of records in one transaction
can create operational problems:

- Long-running locks.
- Large undo logs.
- Replication lag.
- Increased database load.
- Expensive rollback.
- Foreign-key and trigger overhead.

A production cleanup may process verified
candidate IDs in bounded batches.

Important considerations include:

- Deterministic candidate selection.
- Transaction boundaries.
- Concurrency control.
- Progress tracking.
- Failure recovery.
- Idempotent retry behavior.

MySQL's multi-table DELETE syntax does not
support directly adding ORDER BY and LIMIT
in the same way as a single-table DELETE.

A batch workflow can instead identify a bounded
set of candidate primary keys and delete that set.

## Relationship With Previous Problems

### 180. Consecutive Numbers

Used SELF JOIN to compare related records
within the same table.

The current problem uses SELF JOIN to
identify redundant records.

### 1731. The Number of Employees Which Report
to Each Employee

Used two aliases to represent employees
and their managers.

The current problem uses two aliases to
represent duplicate candidates and smaller IDs.

### 585. Investments in 2016

Used GROUP BY and HAVING COUNT(*) > 1
to detect repeated investment values.

The same duplicate-detection pattern
can identify repeated email addresses.

### 185. Department Top Three Salaries

Introduced ranking functions and tie handling.

The current problem uses ROW_NUMBER()
to preserve one record per duplicate group.

### 1667. Fix Names in a Table

Used SELECT to standardize string output.

The current problem performs permanent
data modification through DELETE.

### 1527. Patients With a Condition

Discussed string comparison and collation.

Email duplicate detection also depends
on the applicable comparison semantics.

## Key Takeaways

- SELF JOIN compares records within one table.
- Aliases distinguish logical table references.
- Email equality identifies duplicate groups.
- A strict greater-than comparison preserves
  the minimum-ID record.
- DELETE p1 specifies the deletion target.
- Multiple join matches do not delete a row
  multiple times.
- SELECT DISTINCT does not modify stored data.
- GROUP BY and HAVING identify duplicate values.
- MIN(id) identifies the survivor of each group.
- ROW_NUMBER() supports flexible deduplication.
- MySQL target-table restrictions require care.
- Pairwise joins can generate quadratic matches.
- Composite indexes may improve lookup performance.
- DELETE is a DML operation.
- TRUNCATE and DROP have different semantics.
- Transactions enable controlled deletion.
- Committed changes cannot be undone by an
  ordinary ROLLBACK.
- Preview destructive operations before execution.
- Foreign-key relationships must be considered.
- UNIQUE constraints help prevent future duplicates.
- Deduplication should preserve business integrity.
- Concurrent insertions require authoritative
  database constraints.
- Idempotent cleanup operations support safe retries.

## References

- [LeetCode Problem](https://leetcode.com/problems/delete-duplicate-emails/)
- [MySQL DELETE Statement](https://dev.mysql.com/doc/refman/8.4/en/delete.html)
- [MySQL Subquery Restrictions](https://dev.mysql.com/doc/refman/8.4/en/subquery-restrictions.html)
- [MySQL Window Functions](https://dev.mysql.com/doc/refman/8.4/en/window-functions.html)
- [MySQL Transaction Statements](https://dev.mysql.com/doc/refman/8.4/en/commit.html)
