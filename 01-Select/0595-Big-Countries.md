# 595. Big Countries

## Problem Link

[LeetCode - Big Countries](https://leetcode.com/problems/big-countries/)

**Difficulty:** Easy

**SQL Concepts:** SELECT, WHERE, OR, Comparison Operators, Conditional Filtering

## Problem Understanding

Given a World table containing information about different
countries, retrieve the name, population and area of all
big countries.

A country is considered big if:

- Its area is at least 3,000,000 square kilometers.
- OR its population is at least 25,000,000.

A country needs to satisfy at least one of these conditions.

## Intuition

We need to filter countries based on two independent
conditions involving area and population.

Since satisfying either condition is sufficient, we can
use the OR operator inside the WHERE clause.

The SELECT clause retrieves only the three columns
required in the output.

## Observations

- area >= 3000000 checks the minimum area requirement.
- population >= 25000000 checks the minimum population requirement.
- OR includes countries satisfying either or both conditions.
- AND would incorrectly require both conditions to be satisfied.
- The >= operator includes countries exactly at the threshold.
- Only name, population and area are required in the output.
- No JOIN, GROUP BY or subquery is required.
- The result can be returned in any order.

## Approach

1. Select name, population and area.
2. Retrieve records from the World table.
3. Check whether the area is at least 3,000,000.
4. Use OR to check whether the population is at least
   25,000,000.
5. Return all countries satisfying either condition.

## Dry Run

### Example Input: World

| name        | population | area    |
|-------------|------------|---------|
| Afghanistan | 25500100   | 652230  |
| Albania     | 2831741    | 28748   |
| Algeria     | 37100000   | 2381741 |
| Andorra     | 78115      | 468     |
| Angola      | 20609294   | 1246700 |
| Australia   | 24000000   | 7692024 |

### Condition Evaluation

| Country | Area >= 3000000 | Population >= 25000000 | OR Result |
|---------|-----------------|------------------------|-----------|
| Afghanistan | FALSE | TRUE | TRUE |
| Albania | FALSE | FALSE | FALSE |
| Algeria | FALSE | TRUE | TRUE |
| Andorra | FALSE | FALSE | FALSE |
| Angola | FALSE | FALSE | FALSE |
| Australia | TRUE | FALSE | TRUE |

Afghanistan and Algeria satisfy the population condition.

Australia satisfies the area condition.

All three countries are included in the result.

### Output

| name        | population | area    |
|-------------|------------|---------|
| Afghanistan | 25500100   | 652230  |
| Algeria     | 37100000   | 2381741 |
| Australia   | 24000000   | 7692024 |

## SQL Solution

```sql
-- Retrieve the required country information
select name, population, area
from world

-- Include countries satisfying either size requirement
where area >= 3000000 or
population >= 25000000
```

## Important Concept: OR Operator

The OR operator evaluates to TRUE when at least one
operand is TRUE.

### Truth Table (Non-NULL Conditions)

| Condition 1 | Condition 2 | OR Result |
|-------------|-------------|-----------|
| TRUE        | TRUE        | TRUE      |
| TRUE        | FALSE       | TRUE      |
| FALSE       | TRUE        | TRUE      |
| FALSE       | FALSE       | FALSE     |

A country satisfying both conditions is returned only
once because WHERE filters existing rows rather than
combining separate result sets.

## Common Incorrect Approach

```sql
select name, population, area
from world
where area >= 3000000 and
population >= 25000000
```

Using AND would require a country to satisfy both
conditions simultaneously, which is not what the
problem asks.

## Logical Query Execution Order

1. FROM: Access the World table.
2. WHERE: Filter countries based on area or population.
3. SELECT: Retrieve the required columns.

## Complexity Analysis

Let N be the number of rows in the World table.

- Time Complexity: O(N), assuming a full table scan.
- Auxiliary Space Complexity: O(1), excluding output storage.

Actual query performance depends on indexing, data
distribution and the database execution plan.

## Edge Cases

- Area is exactly 3000000: included.
- Population is exactly 25000000: included.
- Only the area condition is satisfied: included.
- Only the population condition is satisfied: included.
- Both conditions are satisfied: included once.
- Neither condition is satisfied: excluded.
- No country satisfies the conditions: empty result.
- Empty World table: empty result.

## Key Takeaways

- WHERE filters rows based on specified conditions.
- OR is used when satisfying any condition is sufficient.
- AND is used when all conditions must be satisfied.
- >= includes the boundary value.
- > excludes the boundary value.
- SELECT should retrieve only the required columns.
- Multiple conditions can be combined using logical operators.
