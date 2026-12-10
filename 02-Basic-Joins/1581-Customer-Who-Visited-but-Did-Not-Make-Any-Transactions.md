# 1581. Customer Who Visited but Did Not Make Any Transactions

## Problem Link

[LeetCode - Customer Who Visited but Did Not Make Any Transactions](https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/)

**Difficulty:** Easy

**SQL Concepts:** LEFT JOIN, IS NULL, GROUP BY, COUNT(), Aggregate Functions, Anti Join, NOT EXISTS

## Problem Understanding

We are given two tables:

### Visits

| Column      | Data Type |
|-------------|-----------|
| visit_id    | int       |
| customer_id | int       |

- visit_id uniquely identifies a visit.
- A customer can visit the mall multiple times.

### Transactions

| Column         | Data Type |
|----------------|-----------|
| transaction_id | int       |
| visit_id       | int       |
| amount         | int       |

- transaction_id uniquely identifies a transaction.
- A visit can have multiple transactions.
- Some visits may not have any transactions.

We need to identify customers with transaction-free visits
and count the number of such visits for each customer.

The output must contain:

- customer_id
- count_no_trans

The result can be returned in any order.

## Intuition

The Visits table contains all customer visits, whereas
the Transactions table contains transactions associated
with those visits.

To identify visits without transactions, we need to
retain every visit, even when no matching transaction
exists.

Therefore, we perform a LEFT JOIN between Visits and
Transactions using visit_id.

For visits without matching transactions, the columns
from Transactions will contain NULL.

We can identify these visits using:

t.transaction_id IS NULL

Since a customer may have multiple visits without
transactions, we group the remaining records using
customer_id and count their visit IDs.

## Observations

- visit_id is the common column between both tables.
- A customer can visit multiple times.
- A single visit can have multiple transactions.
- LEFT JOIN retains visits without transactions.
- INNER JOIN would exclude visits without transactions.
- Unmatched right-table columns contain NULL.
- IS NULL identifies visits without matching transactions.
- GROUP BY creates one group per qualifying customer.
- COUNT(v.visit_id) counts transaction-free visits.
- AS count_no_trans assigns the required output alias.
- DISTINCT is unnecessary after unmatched visits
  have been isolated.
- Transaction amounts are irrelevant to the requirement.
- A customer can make purchases during some visits
  and still qualify because of other transaction-free visits.

## Approach

1. Access the Visits table and assign the alias v.
2. Access the Transactions table and assign the alias t.
3. Perform a LEFT JOIN between both tables.
4. Match records using t.visit_id = v.visit_id.
5. Filter unmatched visits using t.transaction_id IS NULL.
6. Group the remaining records by v.customer_id.
7. Count the visit IDs in each group.
8. Rename the count column to count_no_trans.

## Dry Run

### Example Input: Visits

| visit_id | customer_id |
|----------|-------------|
| 1        | 101         |
| 2        | 102         |
| 3        | 101         |
| 4        | 103         |
| 5        | 101         |
| 6        | 104         |
| 7        | 104         |

### Example Input: Transactions

| transaction_id | visit_id | amount |
|----------------|----------|--------|
| 11             | 1        | 500    |
| 12             | 1        | 300    |
| 13             | 2        | 700    |
| 14             | 6        | 200    |

### Step 1: Perform LEFT JOIN

Joining condition:

t.visit_id = v.visit_id

The join retains all visits, including those without
matching transactions.

### Intermediate Joined Table

| v.visit_id | v.customer_id | t.transaction_id | t.visit_id | amount |
|------------|---------------|------------------|------------|--------|
| 1          | 101           | 11               | 1          | 500    |
| 1          | 101           | 12               | 1          | 300    |
| 2          | 102           | 13               | 2          | 700    |
| 3          | 101           | NULL             | NULL       | NULL   |
| 4          | 103           | NULL             | NULL       | NULL   |
| 5          | 101           | NULL             | NULL       | NULL   |
| 6          | 104           | 14               | 6          | 200    |
| 7          | 104           | NULL             | NULL       | NULL   |

Notice that visit 1 appears twice because it has
two matching transactions.

Unmatched visits appear once, with NULL values
for the right table's columns.

### Step 2: Apply WHERE Condition

Filter records using:

t.transaction_id IS NULL

| visit_id | customer_id | transaction_id |
|----------|-------------|----------------|
| 3        | 101         | NULL           |
| 4        | 103         | NULL           |
| 5        | 101         | NULL           |
| 7        | 104         | NULL           |

All visits involving transactions have been removed.

### Step 3: Apply GROUP BY

Group the remaining records by customer_id.

Customer 101:

- Visit 3
- Visit 5

Customer 103:

- Visit 4

Customer 104:

- Visit 7

Customer 102 is excluded because none of their visits
were transaction-free.

### Step 4: Apply COUNT()

| customer_id | Visit IDs | COUNT(v.visit_id) |
|-------------|-----------|-------------------|
| 101         | 3, 5      | 2                 |
| 103         | 4         | 1                 |
| 104         | 7         | 1                 |

### Final Output

| customer_id | count_no_trans |
|-------------|----------------|
| 101         | 2              |
| 103         | 1              |
| 104         | 1              |

## SQL Solution

```sql
-- Retrieve customer IDs and count transaction-free visits
select v.customer_id , count(v.visit_id ) as count_no_trans
from visits v

-- Retain all visits, including those without transactions
left join transactions t

-- Match visits with their corresponding transactions
on t.visit_id =v.visit_id

-- Retain only visits without matching transactions
where t.transaction_id  is null

-- Calculate the count separately for each customer
group by v.customer_id
```

## Important Concept 1: Anti Join

An Anti Join retrieves records from one table that
do not have matching records in another table.

SQL does not generally provide an ANTI JOIN keyword
for writing this operation directly in MySQL.

Instead, it can be implemented using:

- LEFT JOIN with IS NULL
- NOT EXISTS
- NOT IN, with appropriate NULL handling

### General Syntax

```sql
SELECT a.*
FROM TableA a
LEFT JOIN TableB b
ON a.id = b.id
WHERE b.id IS NULL;
```

The result contains records from TableA that have
no matching ID in TableB.

The tested right-table column should reliably be
non-NULL whenever a matching record exists.

### Applications of Anti Join

- Customers who never placed an order.
- Employees without assigned projects.
- Products that have never been sold.
- Students who have not registered for examinations.
- Users who have never made a payment.
- Visits without transactions.

This pattern is commonly tested in SQL interviews.

## Important Concept 2: GROUP BY

GROUP BY combines rows having the same values
in the specified grouping columns.

It is commonly used with aggregate functions such as:

- COUNT()
- SUM()
- AVG()
- MIN()
- MAX()

In this problem:

```sql
group by v.customer_id
```

All transaction-free visits belonging to the same
customer are placed into one group.

COUNT() then calculates the number of visits
within each group.

## Important Concept 3: COUNT(*) vs COUNT(column)

SQL provides different ways to count records.

| Expression | Description |
|------------|-------------|
| COUNT(*) | Counts all rows |
| COUNT(column) | Counts non-NULL column values |
| COUNT(DISTINCT column) | Counts unique non-NULL values |
| COUNT(1) | Counts all rows |

Consider the following table:

| id | amount |
|----|--------|
| 1  | 100    |
| 2  | NULL   |
| 3  | 200    |
| 4  | 100    |

The results are:

```sql
SELECT COUNT(*) FROM Example;
-- Output: 4

SELECT COUNT(amount) FROM Example;
-- Output: 3

SELECT COUNT(DISTINCT amount) FROM Example;
-- Output: 2

SELECT COUNT(1) FROM Example;
-- Output: 4
```

### Why COUNT(v.visit_id) Works

After filtering transaction-free visits, each remaining
row represents one visit.

Since visit_id identifies the visit and is non-NULL
for these records, COUNT(v.visit_id) counts them correctly.

### Why COUNT(t.transaction_id) Would Be Incorrect

```sql
count(t.transaction_id)
```

After applying:

```sql
where t.transaction_id is null
```

Every remaining transaction_id is NULL.

COUNT(column) ignores NULL values.

Therefore, COUNT(t.transaction_id) would return zero
for every qualifying customer.

### Can We Use COUNT(*)?

Yes.

```sql
count(*) as count_no_trans
```

Each remaining row represents one transaction-free visit.

Therefore, COUNT(*) and COUNT(v.visit_id) produce
the same result under the problem's identifier assumptions.

## Important Concept 4: WHERE vs HAVING

WHERE filters individual rows before grouping.

HAVING filters groups after aggregation.

| Feature | WHERE | HAVING |
|---------|-------|--------|
| Filters | Individual rows | Groups |
| Logical execution | Before GROUP BY | After GROUP BY |
| Aggregate conditions | Not directly supported | Supported |
| Purpose in this problem | Identify unmatched visits | Optional group filtering |

The original query uses WHERE because we first need
to remove visits that have transactions.

For example, if the requirement were to find customers
with at least two transaction-free visits, we could use:

```sql
select v.customer_id,
       count(v.visit_id) as count_no_trans
from visits v
left join transactions t
on t.visit_id = v.visit_id
where t.transaction_id is null
group by v.customer_id
having count(v.visit_id) >= 2;
```

HAVING filters the aggregated result.

The original problem does not require this additional
condition.

## Important Concept 5: One-to-Many Relationship

A single visit can have multiple transactions.

```text
Visits (1) -------- (N) Transactions
```

For example:

```text
Visit 1
    |
    |-- Transaction 11
    |-- Transaction 12
    |-- Transaction 13
```

Joining these tables produces three matching rows
for Visit 1.

However, all three rows are removed by the
IS NULL condition.

For a visit with no transactions, LEFT JOIN produces
exactly one unmatched row.

Consequently, each transaction-free visit is counted
exactly once.

## Alternative Approach 1: COUNT(*)

```sql
select v.customer_id,
       count(*) as count_no_trans
from visits v
left join transactions t
on t.visit_id = v.visit_id
where t.transaction_id is null
group by v.customer_id;
```

This is equivalent to the original query for the
given problem.

COUNT(*) directly counts the remaining visit records.

Neither version is inherently faster in every database
execution plan.

## Alternative Approach 2: NOT EXISTS

```sql
select v.customer_id,
       count(*) as count_no_trans
from visits v
where not exists (
    select 1
    from transactions t
    where t.visit_id = v.visit_id
)
group by v.customer_id;
```

### How It Works

1. Access each visit.
2. Check whether any transaction exists for that visit.
3. NOT EXISTS evaluates to TRUE when no matching
   transaction is found.
4. Group the qualifying visits by customer_id.
5. Count the number of visits per customer.

### Advantages

- Directly expresses the absence of matching records.
- Does not logically require a multiplied joined result.
- Multiple transactions do not affect correctness.
- Handles NULL values safely in the existence check.
- May be optimized into an efficient anti-join operation.

NOT EXISTS is another strong solution for this problem.

The choice between NOT EXISTS and LEFT JOIN depends on
readability, indexing and the execution plan.

## Alternative Approach 3: NOT IN

```sql
select customer_id,
       count(*) as count_no_trans
from visits
where visit_id not in (
    select visit_id
    from transactions
    where visit_id is not null
)
group by customer_id;
```

This approach excludes visit IDs that appear
in the Transactions table.

### Important NULL Problem

Consider:

```sql
WHERE visit_id NOT IN (1, 2, NULL)
```

For visit_id = 3, SQL effectively evaluates:

```sql
3 != 1 AND 3 != 2 AND 3 != NULL
```

The result becomes:

TRUE AND TRUE AND UNKNOWN

Final result: UNKNOWN

The WHERE clause rejects UNKNOWN.

Therefore, an unexpected NULL inside a NOT IN subquery
can cause otherwise qualifying rows to be excluded.

Filtering NULL values inside the subquery avoids this
issue when the outer visit_id is non-NULL.

NOT EXISTS is generally a safer expression of the
anti-join requirement when nullable values are possible.

## Comparison of Approaches

| Approach | Handles Multiple Transactions | NULL Considerations | Recommendation |
|----------|-------------------------------|---------------------|----------------|
| LEFT JOIN + IS NULL | Yes | Check a non-NULL match indicator | Excellent |
| NOT EXISTS | Yes | Naturally handles unmatched rows | Excellent |
| NOT IN | Yes | Must handle nullable subquery values | Use carefully |

## Common Incorrect Approach 1: INNER JOIN

```sql
select v.customer_id,
       count(v.visit_id) as count_no_trans
from visits v
inner join transactions t
on t.visit_id = v.visit_id
where t.transaction_id is null
group by v.customer_id;
```

INNER JOIN removes visits without matching transactions.

As a result, the visits required by the problem
are eliminated during the join itself.

The query returns no qualifying rows when transaction
identifiers are non-NULL.

## Common Incorrect Approach 2: Counting Transaction IDs

```sql
select v.customer_id,
       count(t.transaction_id) as count_no_trans
from visits v
left join transactions t
on t.visit_id = v.visit_id
where t.transaction_id is null
group by v.customer_id;
```

COUNT(t.transaction_id) ignores NULL values.

Since the WHERE clause retains only rows with
NULL transaction IDs, every resulting count is zero.

## Common Incorrect Approach 3: Joining by Customer ID

The Transactions table identifies the visit during
which a transaction occurred.

Transactions must therefore be matched using visit_id.

The requirement is to identify individual visits
without transactions, not customers who have never
made a transaction.

A customer who made purchases during one visit may
still qualify because another visit had no transactions.

## Common Incorrect Approach 4: Filtering by Amount

```sql
where t.amount is null
```

A NULL amount does not necessarily indicate the
absence of a transaction.

A matching transaction could exist with an unknown
or missing amount.

Similarly:

```sql
where t.amount = 0
```

would identify zero-amount transactions, not visits
without transaction records.

Checking the transaction identifier or the matched
visit identifier correctly expresses the absence
of a matching transaction.

## Common Incorrect Approach 5: Incorrect Filter Placement

```sql
select v.customer_id,
       count(v.visit_id) as count_no_trans
from visits v
left join transactions t
on t.visit_id = v.visit_id
and t.transaction_id is null
group by v.customer_id;
```

Placing t.transaction_id IS NULL inside the ON clause
prevents normal non-NULL transaction records from
matching.

As a result, every visit is treated as unmatched
when transaction identifiers are non-NULL.

This incorrectly counts visits that had transactions.

The original query correctly places the IS NULL
condition inside WHERE, after the join.

## Logical Query Execution Order

1. FROM: Access the Visits table.
2. JOIN and ON: Match visits with transactions.
3. LEFT JOIN preservation: Retain unmatched visits.
4. WHERE: Remove visits with matching transactions.
5. GROUP BY: Group the remaining visits by customer.
6. COUNT(): Calculate the number of visits in each group.
7. SELECT: Return customer_id and count_no_trans.

The database optimizer may implement these operations
differently while preserving the same logical result.

## Complexity Analysis

Let:

- N = Number of rows in Visits.
- M = Number of rows in Transactions.
- K = Number of transaction-free visits.
- G = Number of qualifying customer groups.
- J = Number of intermediate joined rows.

### Nested Loop Join Without Indexes

For each visit, scan Transactions for matching records.

- Join Time Complexity: O(N * M + J)
- Hash-based grouping: O(K) expected
- Grouping Space Complexity: O(G)

This approach can be expensive for large tables.

### Indexed Nested Loop Join

With a B-tree index on Transactions.visit_id:

- Join Time Complexity: O(N log M + J)
- Hash-based grouping: O(K) expected
- Additional space depends on the execution strategy.

An optimized anti-join may stop searching after
finding the first matching transaction.

This can avoid processing every matching transaction.

### Hash Anti Join

The database can build a hash structure of visit IDs
having transactions and check each visit against it.

Assuming efficient hash-based lookup and aggregation:

- Expected Time Complexity: O(N + M)
- Auxiliary Space Complexity: O(M + G) upper bound

Actual performance depends on indexes, join algorithms,
memory, data distribution and the database execution plan.

## Performance Considerations

An index on Transactions.visit_id can improve lookup
performance for the join or NOT EXISTS condition.

```sql
CREATE INDEX idx_transactions_visit_id
ON Transactions(visit_id);
```

An index on Visits.customer_id may also be useful
for certain grouping operations and customer-based queries.

However, because this query examines all visits,
a full scan of Visits may still be necessary.

The database optimizer chooses the execution strategy
based on available indexes and table statistics.

We can inspect the execution plan using EXPLAIN:

```sql
explain
select v.customer_id,
       count(v.visit_id) as count_no_trans
from visits v
left join transactions t
on t.visit_id = v.visit_id
where t.transaction_id is null
group by v.customer_id;
```

Creating additional indexes is unnecessary for
the LeetCode solution itself.

## Edge Cases

- Every visit has a transaction:
  the result is empty.

- No visit has a transaction:
  count all visits for each customer.

- Transactions table is empty:
  all visits are counted.

- Visits table is empty:
  the result is empty.

- One visit has multiple transactions:
  the visit is excluded completely.

- A customer has multiple transaction-free visits:
  all such visits contribute to their count.

- A customer has both transactional and
  transaction-free visits:
  count only the transaction-free visits.

- A transaction has an amount of zero:
  the visit is still considered to have a transaction.

- Multiple customers have the same number of
  transaction-free visits:
  return each customer separately.

## Interview Follow-up Questions

### 1. Why did you use LEFT JOIN instead of INNER JOIN?

LEFT JOIN preserves visits that do not have matching
transactions. INNER JOIN would remove them.

### 2. Why do you check transaction_id IS NULL?

For unmatched visits, LEFT JOIN fills right-table
columns with NULL. Checking the transaction identifier
identifies those unmatched visits.

### 3. Why is GROUP BY required?

A customer can have multiple transaction-free visits.
GROUP BY allows us to calculate a separate count
for each customer.

### 4. Can COUNT(*) replace COUNT(v.visit_id)?

Yes. Each filtered row represents one transaction-free
visit, and the visit identifier is non-NULL.

### 5. Why is DISTINCT unnecessary?

Each unmatched visit produces exactly one joined row.
After removing matched visits, no multiplication from
multiple transactions remains.

### 6. Can the problem be solved without JOIN?

Yes. A correlated NOT EXISTS subquery can identify
visits without matching transactions.

### 7. Is NOT EXISTS always faster than LEFT JOIN?

No. Modern database optimizers can generate equivalent
execution plans for both approaches.

### 8. What is the difference between NOT IN and NOT EXISTS?

NOT IN can produce unexpected UNKNOWN results when
the subquery contains NULL.

NOT EXISTS checks whether matching rows exist and
does not have the same NULL-related issue.

### 9. Why not group by visit_id?

Each visit would form a separate group, whereas the
problem requires an aggregated count per customer.

### 10. What if we wanted customers who have never made
any transactions during any of their visits?

That is a different requirement.

We would need to exclude customers who have at least
one matching transaction across all their visits.

One possible solution is:

```sql
select v.customer_id
from visits v
left join transactions t
on v.visit_id = t.visit_id
group by v.customer_id
having count(t.transaction_id) = 0;
```

Unlike the original problem, this excludes customers
who have made a transaction during even one visit.

## Key Takeaways

- LEFT JOIN preserves unmatched left-table rows.
- LEFT JOIN with IS NULL implements an anti-join pattern.
- NOT EXISTS is another effective anti-join approach.
- NOT IN requires careful NULL handling.
- GROUP BY aggregates records into groups.
- COUNT(*) counts all rows.
- COUNT(column) ignores NULL values.
- WHERE filters rows before aggregation.
- HAVING filters groups after aggregation.
- One-to-many joins can multiply matching rows.
- Filtering unmatched rows eliminates this multiplication
  for transaction-free visits.
- ON and WHERE behave differently in outer joins.
- Join-column indexes can improve lookup performance.
- Query optimization depends on the execution plan.
- Always distinguish between customers without any
  transactions and individual visits without transactions.
