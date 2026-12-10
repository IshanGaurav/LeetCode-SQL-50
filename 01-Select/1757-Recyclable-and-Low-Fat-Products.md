# 1757. Recyclable and Low Fat Products

## Problem Link

[LeetCode - Recyclable and Low Fat Products](https://leetcode.com/problems/recyclable-and-low-fat-products/)

**Difficulty:** Easy

**SQL Concepts:** SELECT, WHERE, AND, Filtering

## Problem Understanding

Given a Products table containing product_id, low_fats,
and recyclable, retrieve the IDs of products that are
both low fat and recyclable.

## Intuition

We only need to retrieve products that satisfy two
conditions simultaneously:

- The product must be low fat.
- The product must be recyclable.

The WHERE clause filters the records, while the AND
operator ensures that both conditions are satisfied.

## Observations

- low_fats = 'Y' indicates a low-fat product.
- recyclable = 'Y' indicates a recyclable product.
- Both conditions must be true for a product to be selected.
- Only product_id is required in the output.
- Since product_id is the primary key, DISTINCT is unnecessary.
- The result can be returned in any order.

## Approach

1. Retrieve product_id using the SELECT clause.
2. Access the Products table using FROM.
3. Filter products where low_fats = 'Y'.
4. Use AND to additionally check recyclable = 'Y'.
5. Return the IDs of all matching products.

## Dry Run

### Input: Products

| product_id | low_fats | recyclable |
|------------|----------|------------|
| 0          | Y        | N          |
| 1          | Y        | Y          |
| 2          | N        | Y          |
| 3          | Y        | Y          |
| 4          | N        | N          |

### Condition Evaluation

| product_id | low_fats = 'Y' | recyclable = 'Y' | AND Result |
|------------|----------------|------------------|------------|
| 0          | TRUE           | FALSE            | FALSE      |
| 1          | TRUE           | TRUE             | TRUE       |
| 2          | FALSE          | TRUE             | FALSE      |
| 3          | TRUE           | TRUE             | TRUE       |
| 4          | FALSE          | FALSE            | FALSE      |

Only products 1 and 3 satisfy both conditions.

### Output

| product_id |
|------------|
| 1          |
| 3          |

## SQL Solution

```sql
-- Select the IDs of products
SELECT product_id
FROM Products

-- Ensure that the product is both low fat and recyclable
WHERE low_fats = 'Y'
  AND recyclable = 'Y';
```

## Logical Query Execution Order

1. FROM: Access the Products table.
2. WHERE: Filter rows satisfying both conditions.
3. SELECT: Retrieve product_id from the filtered rows.

## Complexity Analysis

Let N be the number of rows in the Products table.

- Time Complexity: O(N), assuming a full table scan.
- Auxiliary Space Complexity: O(1), excluding output storage.

Actual query performance depends on indexing and the
database execution plan.

## Edge Cases

- No product satisfies both conditions: empty result.
- All products satisfy both conditions: return all product IDs.
- A product satisfies only one condition: exclude it.
- An empty Products table: empty result.

## Key Takeaways

- WHERE is used to filter individual rows.
- AND requires all specified conditions to be true.
- OR would incorrectly include products satisfying only
  one of the two conditions.
- SELECT retrieves only the required columns.
- DISTINCT is unnecessary when selecting a primary key
  from a single table without joins.
