# 584. Find Customer Referee

## Problem Link

[LeetCode - Find Customer Referee](https://leetcode.com/problems/find-customer-referee/)

**Difficulty:** Easy

**SQL Concepts:** SELECT, WHERE, OR, IS NULL, Comparison Operators, Three-Valued Logic

## Problem Understanding

Given a Customer table containing id, name and referee_id,
retrieve the names of customers who:

- Were referred by a customer whose ID is not 2.
- Were not referred by any customer.

Customers referred by the customer with ID 2 must be excluded.

## Intuition

We need to include customers whose referee_id is not 2.

However, some customers have a NULL referee_id, indicating
that they were not referred by anyone.

In SQL, comparing NULL with any value using operators such
as = or != returns UNKNOWN.

Therefore, we must explicitly handle NULL values using
the IS NULL condition.

Since satisfying either condition is sufficient, we use
the OR operator.

## Observations

- referee_id = 2 indicates a customer who must be excluded.
- referee_id != 2 selects customers referred by someone else.
- referee_id IS NULL selects customers without a referee.
- OR ensures that either condition can be satisfied.
- NULL cannot be checked using = NULL or != NULL.
- Only the name column is required in the output.
- The result can be returned in any order.

## Approach

1. Retrieve the name column using SELECT.
2. Access the Customer table using FROM.
3. Filter customers whose referee_id is not 2.
4. Use OR to include customers whose referee_id is NULL.
5. Return the names of all matching customers.

## Dry Run

### Input: Customer

| id | name | referee_id |
|----|------|------------|
| 1  | Will | NULL       |
| 2  | Jane | NULL       |
| 3  | Alex | 2          |
| 4  | Bill | NULL       |
| 5  | Zack | 1          |
| 6  | Mark | 2          |

### Condition Evaluation

| name | referee_id != 2 | referee_id IS NULL | OR Result |
|------|-----------------|--------------------|-----------|
| Will | UNKNOWN         | TRUE               | TRUE      |
| Jane | UNKNOWN         | TRUE               | TRUE      |
| Alex | FALSE           | FALSE              | FALSE     |
| Bill | UNKNOWN         | TRUE               | TRUE      |
| Zack | TRUE            | FALSE              | TRUE      |
| Mark | FALSE           | FALSE              | FALSE     |

The WHERE clause retains only rows for which the final
condition evaluates to TRUE.

Will, Jane, Bill and Zack satisfy the conditions.

### Output

| name |
|------|
| Will |
| Jane |
| Bill |
| Zack |

## SQL Solution

```sql
-- Retrieve the names of customers
SELECT name
FROM Customer

-- Include customers referred by someone other than customer 2
WHERE referee_id != 2

-- Also include customers who were not referred by anyone
   OR referee_id IS NULL;
```

## Important Concept: NULL and Three-Valued Logic

Unlike traditional Boolean logic, SQL uses three-valued
logic:

- TRUE
- FALSE
- UNKNOWN

Any ordinary comparison involving NULL evaluates to UNKNOWN.

| Expression | Result |
|------------|---------|
| 1 != 2     | TRUE    |
| 2 != 2     | FALSE   |
| NULL != 2  | UNKNOWN |
| NULL = 2   | UNKNOWN |
| NULL = NULL | UNKNOWN |
| NULL IS NULL | TRUE   |

The WHERE clause excludes rows whose condition evaluates
to either FALSE or UNKNOWN.

### Why OR Works

| Expression | Result |
|------------|---------|
| TRUE OR FALSE | TRUE |
| FALSE OR FALSE | FALSE |
| UNKNOWN OR TRUE | TRUE |
| UNKNOWN OR FALSE | UNKNOWN |

For customers with a NULL referee_id:

- referee_id != 2 evaluates to UNKNOWN.
- referee_id IS NULL evaluates to TRUE.
- UNKNOWN OR TRUE evaluates to TRUE.

Therefore, these customers are included in the result.

## Common Incorrect Approach

```sql
SELECT name
FROM Customer
WHERE referee_id != 2;
```

This query incorrectly excludes customers with a NULL
referee_id because NULL != 2 evaluates to UNKNOWN.

## Alternative Approach

Using the COALESCE function:

```sql
SELECT name
FROM Customer
WHERE COALESCE(referee_id, 0) != 2;
```

COALESCE returns the first non-NULL argument.

If referee_id is NULL, it is replaced with 0 for the
purpose of evaluating the condition.

Since 0 is not equal to 2, customers without a referee
are included.

The original approach is preferred because it explicitly
handles NULL values and clearly expresses the requirement.

Applying a function to a filtered column may also make
it harder for the database to use a conventional index
efficiently.

## Logical Query Execution Order

1. FROM: Access the Customer table.
2. WHERE: Filter customers using both conditions.
3. SELECT: Retrieve the name column.

## Complexity Analysis

Let N be the number of rows in the Customer table.

- Time Complexity: O(N), assuming a full table scan.
- Auxiliary Space Complexity: O(1), excluding output storage.

Actual performance depends on indexing, data distribution
and the database execution plan.

## Edge Cases

- All customers have referee_id = 2: empty result.
- All customers have NULL referee_id: return all names.
- No customer has referee_id = 2: return all names.
- Multiple customers have the same name: retain duplicates.
- An empty Customer table: empty result.

## Key Takeaways

- NULL represents a missing or unknown value.
- NULL is different from zero and an empty string.
- Ordinary comparisons with NULL return UNKNOWN.
- IS NULL and IS NOT NULL are used to check NULL values.
- OR requires at least one condition to evaluate to TRUE
  for the WHERE clause to retain the row.
- != and <> both represent inequality in MySQL.
- <> is the standard SQL inequality operator.
- COALESCE returns the first non-NULL argument.
- SQL uses three-valued logic.
