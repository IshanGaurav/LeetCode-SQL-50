# 1484. Group Sold Products By The Date

## Problem Link

[LeetCode - Group Sold Products By The Date](https://leetcode.com/problems/group-sold-products-by-the-date/)

**Difficulty:** Easy

**SQL Concepts:** GROUP_CONCAT(), String Aggregation, COUNT(DISTINCT), GROUP BY, DISTINCT, ORDER BY, SEPARATOR, Aggregate Functions, Lexicographical Ordering, Derived Tables, Common Table Expressions (CTEs), Correlated Subqueries, NULL Handling, Collation, Composite Indexes, Query Optimization

## Problem Understanding

We are given the following table:

### Activities

| Column    | Data Type |
|-----------|-----------|
| sell_date | date      |
| product   | varchar   |

- The table has no primary key.
- Duplicate records may exist.
- Each record represents a product sold on a particular date.

For every selling date, we need to calculate:

1. The number of distinct products sold.
2. The names of all distinct products sold.
3. Product names must be sorted lexicographically.
4. Product names must be separated by commas.

The required output columns are:

- sell_date
- num_sold
- products

The final result must be ordered by sell_date.

## Intuition

Consider the products sold on a particular date:

Pen, Notebook, Pen, Eraser, Notebook

There are five sales records, but only three distinct products:

Pen, Notebook, Eraser

Therefore:

Number of distinct products = 3

After sorting lexicographically:

Eraser, Notebook, Pen

After concatenating the names:

Eraser,Notebook,Pen

The problem requires two independent aggregate operations over the same group.

### Counting Distinct Products

```sql
COUNT(DISTINCT product)
```

This counts unique product names within each date group.

### Concatenating Distinct Products

```sql
GROUP_CONCAT(
    DISTINCT product
    ORDER BY product
    SEPARATOR ','
)
```

This performs three operations:

1. Removes duplicate product names.
2. Sorts the remaining product names.
3. Combines them into a comma-separated string.

### Grouping by Date

```sql
GROUP BY sell_date
```

This ensures that the calculations are performed independently for every selling date.

## Observations

- The table may contain duplicate records.
- The number of sales records is not necessarily equal to the number of distinct products sold.
- COUNT(*) includes duplicate sales records.
- COUNT(DISTINCT product) counts unique non-NULL product names.
- GROUP_CONCAT() performs string aggregation.
- DISTINCT inside GROUP_CONCAT() prevents repeated product names.
- ORDER BY inside GROUP_CONCAT() controls the order of names inside the generated string.
- The default GROUP_CONCAT() separator is a comma.
- GROUP BY sell_date creates one group per selling date.
- The same product may appear on multiple dates.
- Duplicate removal must occur independently for every date.
- The outer ORDER BY controls the order of result rows.
- The inner ORDER BY controls the order of concatenated values.
- GROUP BY does not guarantee result ordering.
- No JOIN is required.
- No subquery is required in the original solution.
- No window function is required.
- COUNT(DISTINCT) and GROUP_CONCAT() ignore NULL product values.
- String equality and ordering depend on the applicable collation.
- GROUP_CONCAT() has a configurable output-length limit.

## Approach

1. Access the Activities table.
2. Group records according to sell_date.
3. Count distinct product names within each group.
4. Remove duplicate names for string aggregation.
5. Sort the unique product names lexicographically.
6. Concatenate them using commas.
7. Return one record per selling date.
8. Sort the final results by sell_date.

## Dry Run

### Example Input: Activities

| sell_date  | product  |
|------------|----------|
| 2020-06-01 | Pen      |
| 2020-06-02 | Mouse    |
| 2020-06-01 | Notebook |
| 2020-06-01 | Pen      |
| 2020-06-03 | Keyboard |
| 2020-06-02 | Mouse    |
| 2020-06-01 | Eraser   |
| 2020-06-02 | Pen      |
| 2020-06-01 | Notebook |

There are nine sales records across three different dates.

### Step 1: Apply GROUP BY sell_date

```sql
GROUP BY sell_date
```

The following logical groups are created:

| sell_date  | Products in Group |
|------------|-------------------|
| 2020-06-01 | Pen, Notebook, Pen, Eraser, Notebook |
| 2020-06-02 | Mouse, Mouse, Pen |
| 2020-06-03 | Keyboard |

### Step 2: Calculate COUNT(DISTINCT product)

```sql
COUNT(DISTINCT product) AS num_sold
```

For June 1:

Pen, Notebook, Eraser

Distinct count = 3

For June 2:

Mouse, Pen

Distinct count = 2

For June 3:

Keyboard

Distinct count = 1

Intermediate result:

| sell_date  | num_sold |
|------------|----------|
| 2020-06-01 | 3        |
| 2020-06-02 | 2        |
| 2020-06-03 | 1        |

### Step 3: Remove Duplicate Product Names

For June 1:

Original group:

Pen, Notebook, Pen, Eraser, Notebook

After DISTINCT:

Pen, Notebook, Eraser

DISTINCT alone does not guarantee the displayed ordering.

### Step 4: Sort Product Names

```sql
ORDER BY product
```

June 1:

Eraser, Notebook, Pen

June 2:

Mouse, Pen

June 3:

Keyboard

### Step 5: Concatenate Product Names

```sql
SEPARATOR ','
```

June 1:

Eraser,Notebook,Pen

June 2:

Mouse,Pen

June 3:

Keyboard

No additional comma appears before the first product or after the last product.

### Step 6: Sort the Final Result

```sql
ORDER BY sell_date
```

This sorts the daily summaries chronologically.

### Final Output

| sell_date  | num_sold | products |
|------------|----------|----------|
| 2020-06-01 | 3        | Eraser,Notebook,Pen |
| 2020-06-02 | 2        | Mouse,Pen |
| 2020-06-03 | 1        | Keyboard |

Notice that Pen appears on both June 1 and June 2.

It is counted independently for each date.

## Original SQL Solution

```sql
# Write your MySQL query statement below
select sell_date, count(distinct product) as num_sold,
GROUP_CONCAT(distinct product order by product separator ',') as products
from Activities
group by sell_date
order by sell_date
```

The original solution is logically correct.

No correction is required.

## SQL Solution With Comments

```sql
# Write your MySQL query statement below

select sell_date,

       -- Count distinct products sold on each date
       count(distinct product) as num_sold,

       -- Remove duplicates, sort product names
       -- and concatenate them using commas
       GROUP_CONCAT(
           distinct product
           order by product
           separator ','
       ) as products

from Activities

-- Generate one summary for every selling date
group by sell_date

-- Sort the final result chronologically
order by sell_date;
```

## Recommended SQL Solution

```sql
SELECT sell_date,
       COUNT(DISTINCT product) AS num_sold,
       GROUP_CONCAT(
           DISTINCT product
           ORDER BY product ASC
       ) AS products
FROM Activities
GROUP BY sell_date
ORDER BY sell_date ASC;
```

The explicit SEPARATOR clause can be omitted because MySQL uses a comma by default.

Similarly, ASC is optional because ascending order is the default.

Both formulations produce equivalent results.

## Important Concept 1: String Aggregation

Aggregate functions combine multiple input records into summarized values.

Common aggregate functions include:

- SUM()
- COUNT()
- AVG()
- MIN()
- MAX()

GROUP_CONCAT() performs string aggregation.

Consider:

| product |
|---------|
| Pen |
| Notebook |
| Eraser |

Numerical aggregation:

```sql
SELECT COUNT(product)
FROM Activities;
```

Result:

3

String aggregation:

```sql
SELECT GROUP_CONCAT(product ORDER BY product)
FROM Activities;
```

Result:

Eraser,Notebook,Pen

Instead of returning one record per product, string aggregation combines the product names into one string.

## Important Concept 2: GROUP_CONCAT()

General MySQL syntax:

```sql
GROUP_CONCAT(
    [DISTINCT] expression
    [ORDER BY expression ASC | DESC]
    [SEPARATOR string]
)
```

The optional components control:

- Duplicate elimination.
- Ordering.
- Delimiter selection.

### Basic Example

Suppose the input contains:

Pen, Eraser, Pen

```sql
SELECT GROUP_CONCAT(product)
FROM Activities;
```

Possible result:

Pen,Eraser,Pen

Duplicates are preserved.

The concatenation order is unspecified without ORDER BY.

### With DISTINCT

```sql
SELECT GROUP_CONCAT(DISTINCT product)
FROM Activities;
```

Possible result:

Pen,Eraser

Duplicate product names are removed.

### With DISTINCT and ORDER BY

```sql
SELECT GROUP_CONCAT(
    DISTINCT product
    ORDER BY product
)
FROM Activities;
```

Result:

Eraser,Pen

### With a Custom Separator

```sql
SELECT GROUP_CONCAT(
    DISTINCT product
    ORDER BY product
    SEPARATOR ' | '
)
FROM Activities;
```

Result:

Eraser | Pen

### With Descending Order

```sql
SELECT GROUP_CONCAT(
    DISTINCT product
    ORDER BY product DESC
)
FROM Activities;
```

Result:

Pen,Eraser

### Without a Separator

```sql
SELECT GROUP_CONCAT(
    DISTINCT product
    ORDER BY product
    SEPARATOR ''
)
FROM Activities;
```

Result:

EraserPen

## Important Concept 3: COUNT(*) vs COUNT(product) vs COUNT(DISTINCT product)

Consider:

| product |
|---------|
| Pen |
| Pen |
| Notebook |
| NULL |

### COUNT(*)

```sql
COUNT(*)
```

Result: 4

Counts every record, including records containing NULL.

### COUNT(product)

```sql
COUNT(product)
```

Result: 3

Counts records containing non-NULL product names.

### COUNT(DISTINCT product)

```sql
COUNT(DISTINCT product)
```

Result: 2

Counts distinct non-NULL product names.

### Comparison

| Expression | Counts |
|------------|--------|
| COUNT(*) | All records |
| COUNT(product) | Non-NULL product values |
| COUNT(DISTINCT product) | Unique non-NULL product values |

The original problem requires COUNT(DISTINCT product).

## Important Concept 4: Scope of DISTINCT

DISTINCT can operate at different query levels.

### SELECT DISTINCT

```sql
SELECT DISTINCT sell_date, product
FROM Activities;
```

Removes duplicate complete date-product combinations.

### COUNT(DISTINCT)

```sql
COUNT(DISTINCT product)
```

Removes duplicate product values for the count calculation.

### GROUP_CONCAT(DISTINCT)

```sql
GROUP_CONCAT(DISTINCT product)
```

Removes duplicate values for string aggregation.

These aggregate expressions operate independently.

Using DISTINCT inside COUNT() does not automatically remove duplicates from GROUP_CONCAT().

Consider:

```sql
SELECT sell_date,
       COUNT(DISTINCT product) AS num_sold,
       GROUP_CONCAT(product) AS products
FROM Activities
GROUP BY sell_date;
```

For:

Pen, Pen, Notebook

A possible result is:

| num_sold | products |
|----------|----------|
| 2 | Pen,Pen,Notebook |

The count is correct, but the string still contains duplicate names.

Both aggregates require DISTINCT unless the input has already been deduplicated.

## Important Concept 5: Lexicographical Ordering

Lexicographical ordering compares strings according to their character comparison rules.

For ordinary English product names:

Keyboard, Mouse, Eraser, Pen

Ascending order:

Eraser, Keyboard, Mouse, Pen

In MySQL, the applicable collation influences string comparison and sorting.

Numeric-looking strings are not necessarily sorted numerically.

For example:

Product1, Product2, Product10

Typical lexicographical ordering:

Product1, Product10, Product2

Natural numerical ordering would instead be:

Product1, Product2, Product10

The original problem requires lexicographical ordering.

## Important Concept 6: Two Independent ORDER BY Clauses

The original query contains:

```sql
GROUP_CONCAT(
    DISTINCT product
    ORDER BY product
)
```

and:

```sql
ORDER BY sell_date
```

The first ORDER BY controls the order of product names inside each aggregated string.

The second ORDER BY controls the order of final result records.

For example:

| sell_date  | products |
|------------|----------|
| 2020-06-02 | Eraser,Pen |
| 2020-06-01 | Keyboard,Mouse |

The product names are sorted correctly within each row, but the dates are not.

The outer ORDER BY fixes the date ordering.

Neither ordering operation replaces the other.

## Important Concept 7: GROUP BY and Data Granularity

The original table has sales-record granularity.

After:

```sql
GROUP BY sell_date
```

the output has daily granularity.

Multiple activity records are summarized into one record per date.

If we instead use:

```sql
GROUP BY sell_date, product
```

the output has date-product granularity.

This would produce one group for every date-product combination.

The required result contains one record per date.

Selecting the appropriate grouping key is fundamental to aggregation.

## Important Concept 8: NULL Handling

Consider the following product values for a date:

Pen, Notebook, NULL

Then:

```sql
COUNT(DISTINCT product)
```

returns 2.

```sql
GROUP_CONCAT(
    DISTINCT product
    ORDER BY product
)
```

returns:

Notebook,Pen

NULL values are ignored.

If every product in a date group is NULL:

COUNT(DISTINCT product) = 0

GROUP_CONCAT(product) = NULL

For a modified requirement demanding an empty string instead:

```sql
COALESCE(
    GROUP_CONCAT(DISTINCT product ORDER BY product),
    ''
)
```

This should only be used when the required missing-value behavior specifies an empty string.

## Important Concept 9: CONCAT() vs GROUP_CONCAT()

CONCAT() combines multiple expressions within one record.

```sql
SELECT CONCAT('Pen', '-', 'Notebook');
```

Result:

Pen-Notebook

GROUP_CONCAT() combines values across multiple records.

```sql
SELECT GROUP_CONCAT(product SEPARATOR '-')
FROM Activities;
```

Possible result:

Pen-Notebook-Eraser

### Comparison

| Feature | CONCAT() | GROUP_CONCAT() |
|---------|----------|----------------|
| Function type | Scalar | Aggregate |
| Combines expressions within a row | Yes | Can aggregate expressions |
| Combines multiple records | No | Yes |
| Commonly used with GROUP BY | No | Yes |
| NULL handling | Any NULL argument produces NULL | NULL input values are ignored |

## Important Concept 10: GROUP_CONCAT() vs CONCAT_WS()

CONCAT_WS() combines expressions using a specified separator.

```sql
SELECT CONCAT_WS(', ', 'Pen', 'Notebook', 'Eraser');
```

Result:

Pen, Notebook, Eraser

CONCAT_WS() does not aggregate separate records.

GROUP_CONCAT() is required when the product names come from multiple rows.

## Alternative Approach 1: Deduplicate Before Aggregation

```sql
SELECT sell_date,
       COUNT(product) AS num_sold,
       GROUP_CONCAT(
           product
           ORDER BY product
       ) AS products
FROM (
    SELECT DISTINCT sell_date, product
    FROM Activities
) AS unique_products
GROUP BY sell_date
ORDER BY sell_date;
```

### Intuition

Instead of removing duplicates independently inside both aggregate expressions, remove duplicate date-product combinations first.

### Intermediate Result

| sell_date  | product |
|------------|---------|
| 2020-06-01 | Pen |
| 2020-06-01 | Notebook |
| 2020-06-01 | Eraser |
| 2020-06-02 | Mouse |
| 2020-06-02 | Pen |
| 2020-06-03 | Keyboard |

Nine original records become six distinct records.

Since duplicates have already been removed:

- COUNT(product) is sufficient.
- GROUP_CONCAT(product) does not require DISTINCT.

COUNT(product) preserves the original NULL-handling behavior if nullable product names are permitted.

This approach may be useful when the deduplicated result feeds multiple calculations.

It is not guaranteed to outperform the original query.

## Alternative Approach 2: Common Table Expression

```sql
WITH unique_products AS (
    SELECT DISTINCT sell_date, product
    FROM Activities
)
SELECT sell_date,
       COUNT(product) AS num_sold,
       GROUP_CONCAT(
           product
           ORDER BY product
           SEPARATOR ','
       ) AS products
FROM unique_products
GROUP BY sell_date
ORDER BY sell_date;
```

The CTE separates the solution into two stages:

1. Deduplicate date-product combinations.
2. Perform daily aggregation.

This can improve readability when intermediate results are reused.

CTEs require MySQL 8.0 or later.

## Alternative Approach 3: Multi-Level GROUP BY

```sql
SELECT sell_date,
       COUNT(product) AS num_sold,
       GROUP_CONCAT(
           product
           ORDER BY product
       ) AS products
FROM (
    SELECT sell_date, product
    FROM Activities
    GROUP BY sell_date, product
) AS unique_products
GROUP BY sell_date
ORDER BY sell_date;
```

The inner GROUP BY creates one record per distinct date-product combination.

The outer GROUP BY creates one record per selling date.

The inner grouping is logically equivalent to SELECT DISTINCT over the same columns.

This demonstrates aggregation at multiple granularities.

## Alternative Approach 4: Correlated Subqueries

```sql
SELECT d.sell_date,

       (
           SELECT COUNT(DISTINCT a.product)
           FROM Activities a
           WHERE a.sell_date <=> d.sell_date
       ) AS num_sold,

       (
           SELECT GROUP_CONCAT(
               DISTINCT a.product
               ORDER BY a.product
           )
           FROM Activities a
           WHERE a.sell_date <=> d.sell_date
       ) AS products

FROM (
    SELECT DISTINCT sell_date
    FROM Activities
) AS d

ORDER BY d.sell_date;
```

Each date independently calculates its product count and product list.

The NULL-safe equality operator (<=>) also supports a NULL-date group if such values are permitted.

This approach may require repeated date-specific lookups.

The original GROUP BY formulation is simpler.

## Comparison of Approaches

| Approach | Main Advantage | Limitation |
|----------|----------------|------------|
| Original GROUP_CONCAT with DISTINCT | Concise and direct | Separate distinct aggregate calculations |
| Derived table | Shared deduplicated input | Additional query stage |
| CTE | Separates deduplication and aggregation | Requires MySQL 8.0+ |
| Multi-level GROUP BY | Demonstrates aggregation granularity | Additional grouping stage |
| Correlated subqueries | Independent calculations per date | Potentially repeated lookups |

The original solution is recommended for this problem.

## Common Incorrect Approaches

### 1. Using COUNT(*)

```sql
SELECT sell_date,
       COUNT(*) AS num_sold
FROM Activities
GROUP BY sell_date;
```

This counts sales records instead of distinct products.

For:

Pen, Pen, Notebook

COUNT(*) returns 3.

The correct distinct count is 2.

### 2. Forgetting DISTINCT Inside GROUP_CONCAT()

```sql
GROUP_CONCAT(product ORDER BY product)
```

Repeated product names remain in the generated string.

### 3. Forgetting ORDER BY Inside GROUP_CONCAT()

```sql
GROUP_CONCAT(DISTINCT product)
```

Duplicate product names are removed, but lexicographical ordering is not guaranteed.

### 4. Using the Wrong Separator

```sql
GROUP_CONCAT(product SEPARATOR ', ')
```

Produces:

Eraser, Pen

The required format is:

Eraser,Pen

Additional spaces are not required.

### 5. Grouping by Product Instead of Date

```sql
GROUP BY product
```

Produces product-level summaries instead of daily summaries.

### 6. Grouping by Date and Product in the Final Query

```sql
GROUP BY sell_date, product
```

Produces separate records for individual date-product combinations.

The required result contains one record per date.

### 7. Applying DISTINCT Globally to Product Names

```sql
SELECT DISTINCT product
FROM Activities;
```

This loses information about the dates on which products were sold.

The same product must be counted independently for different dates.

### 8. Omitting the Final ORDER BY

GROUP BY does not guarantee chronological result ordering.

Use ORDER BY sell_date explicitly.

### 9. Using CONCAT() Instead of GROUP_CONCAT()

CONCAT() combines expressions within a row.

It does not aggregate values across multiple records.

### 10. Assuming num_sold Represents Total Units Sold

COUNT(DISTINCT product) measures the number of different products sold.

It does not measure total sales quantity.

The simplified schema does not contain a quantity column.

### 11. Sorting a Subquery Instead of the Aggregate

Ordering records in an inner query does not universally guarantee the order in which an outer aggregate consumes them.

Specify ORDER BY directly inside GROUP_CONCAT().

## Logical Query Execution Order

The original query conceptually performs:

1. FROM: Access Activities.
2. GROUP BY: Create one group per sell_date.
3. COUNT(DISTINCT): Count unique non-NULL products.
4. GROUP_CONCAT(DISTINCT): Deduplicate product names.
5. Internal ORDER BY: Order product names.
6. SEPARATOR: Join names into one string.
7. SELECT: Return calculated daily summaries.
8. Outer ORDER BY: Sort result records by sell_date.

The database optimizer may use a different physical execution strategy.

## Mathematical Proof of Correctness

Let A(d) represent the collection of activity records belonging to date d.

Let P(d) represent the set of distinct non-NULL product names appearing in A(d).

The required count is:

num_sold(d) = |P(d)|

The required product list is:

products(d) = Join(Sort(P(d)), ',')

### Step 1: Correctness of GROUP BY

GROUP BY sell_date places all records sharing the same date into one group.

Every selling date is processed independently.

### Step 2: Correctness of COUNT(DISTINCT)

COUNT(DISTINCT product) counts every distinct non-NULL product name in P(d) exactly once.

Therefore, it calculates the required num_sold value.

### Step 3: Correctness of GROUP_CONCAT(DISTINCT)

DISTINCT ensures that each product name contributes only once to the generated string.

ORDER BY product arranges these names lexicographically according to the applicable collation.

SEPARATOR ',' combines the ordered product names using the required delimiter.

Therefore, the aggregate calculates products(d).

### Step 4: Correctness of Final Ordering

ORDER BY sell_date sorts the daily summaries chronologically.

### Conclusion

The original query returns the correct distinct product count and ordered product list for every selling date, provided the concatenated output fits within MySQL's configured length limit.

Hence, the original solution is correct for the intended problem.

## Complexity Analysis

Let:

- N = Total number of activity records.
- D = Number of distinct selling dates.
- U = Total number of distinct non-NULL date-product combinations.
- k_i = Number of records belonging to date i.
- u_i = Number of distinct non-NULL products belonging to date i.
- B = Total size of generated product strings.

### Grouping

An efficient hash-based grouping strategy may require expected O(N) processing.

Sort-based grouping may require O(N log N) comparisons.

### Duplicate Removal

An efficient set-based deduplication strategy may require expected O(N) operations.

Sort-based deduplication may introduce additional comparison work.

### Product Ordering

For each date, distinct product names must be ordered.

Possible sorting cost:

SUM(u_i * log(u_i))

Across all dates, this is bounded by O(U log U) comparisons.

### String Construction

Building the concatenated strings requires work proportional to the output size.

Time Complexity: O(B)

### Final Date Ordering

Sorting D daily result records may require:

O(D log D)

### Illustrative Overall Complexity

Under an efficient hash-based grouping and deduplication strategy:

O(N + U log U + D log D + B)

This assumes bounded-cost hashing and key comparisons.

For variable-length strings, character-processing costs must also be considered.

### Auxiliary Space Complexity

Storing distinct date-product combinations may require O(U) entries.

Daily grouping information may require O(D) entries.

Additional storage may be required for string values, aggregate buffers and temporary tables.

### Important Clarification

These are illustrative execution strategies, not guaranteed MySQL execution plans.

Actual performance depends on:

- Available indexes.
- Optimizer decisions.
- Data distribution.
- Duplicate frequency.
- String lengths.
- Grouping algorithms.
- Sorting algorithms.
- Available memory.
- Intermediate materialization.

## Performance Considerations

### 1. Composite Index

A possible supporting index is:

```sql
CREATE INDEX idx_activities_date_product
ON Activities(sell_date, product);
```

This aligns with:

- Grouping by sell_date.
- Retrieving product names within each date.
- Deduplicating date-product combinations.

Because the query only references sell_date and product, this index may also support covering-index access.

However, it does not guarantee that every internal sorting or aggregation operation can be avoided.

### 2. Leftmost Prefix Principle

The composite index begins with sell_date.

It is naturally aligned with date-based queries.

For example:

```sql
WHERE sell_date = '2020-06-01'
```

It is less directly aligned with product-only searches across all dates.

Index-column order should match actual access patterns.

### 3. Deduplicate Early

Suppose the table contains:

1,000,000 sales records

10,000 distinct date-product combinations

Deduplicating first may substantially reduce the number of records entering subsequent aggregation stages.

However, the initial deduplication also has a processing cost.

The best approach should be determined using actual execution plans.

### 4. Filter Dates Before Aggregation

For a modified report covering a particular month:

```sql
SELECT sell_date,
       COUNT(DISTINCT product) AS num_sold,
       GROUP_CONCAT(
           DISTINCT product
           ORDER BY product
       ) AS products
FROM Activities
WHERE sell_date >= '2020-06-01'
  AND sell_date < '2020-07-01'
GROUP BY sell_date
ORDER BY sell_date;
```

The date filter reduces the number of records requiring aggregation.

An appropriate date index may support range access.

The original problem does not require this restriction.

### 5. Use EXPLAIN

```sql
EXPLAIN
SELECT sell_date,
       COUNT(DISTINCT product) AS num_sold,
       GROUP_CONCAT(
           DISTINCT product
           ORDER BY product
       ) AS products
FROM Activities
GROUP BY sell_date
ORDER BY sell_date;
```

Inspect:

- Table access methods.
- Index usage.
- Estimated records examined.
- Temporary tables.
- Sorting.
- Grouping operations.

EXPLAIN ANALYZE can provide actual execution statistics on supported MySQL versions.

No schema changes are required for LeetCode.

## Important MySQL Concept: group_concat_max_len

GROUP_CONCAT() has a configurable output-length limit controlled by:

group_concat_max_len

The default value in MySQL 8.4 is 1024 bytes.

If the generated string exceeds the configured limit, the result may be truncated.

### Check the Current Limit

```sql
SELECT @@session.group_concat_max_len;
```

### Configure a Larger Session Limit

```sql
SET SESSION group_concat_max_len = 100000;
```

This is an illustrative production configuration.

The appropriate value depends on the expected output size and available resources.

The effective maximum is also constrained by max_allowed_packet.

### Why This Matters

Suppose a selling date contains hundreds of different products.

COUNT(DISTINCT product) may correctly return 500.

However, GROUP_CONCAT() could return only a truncated portion of the complete product list.

This could create inconsistent reporting results.

Applications should monitor output sizes and avoid unnecessarily large concatenated strings.

## Important DBMS Concept: Collation

Collation influences textual equality and ordering.

Depending on the configured collation:

Pen

and:

pen

may be treated as equal or distinct.

This affects:

- COUNT(DISTINCT product).
- GROUP_CONCAT(DISTINCT product).
- ORDER BY product.
- GROUP BY product.

A production system requiring exact case-sensitive identity should use an appropriate comparison policy.

Product IDs are generally more reliable identity attributes than descriptive product names.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| One product sold on one date | Count 1 and return its name |
| Same product sold repeatedly | Count and list it once |
| All products on a date are different | Include every product |
| Unordered product names | Sort inside GROUP_CONCAT() |
| Unordered selling dates | Sort final result by date |
| Same product on multiple dates | Count independently for each date |
| Only one selling date | Return one result |
| Empty Activities table | Return no records |
| NULL product mixed with valid names | Ignore NULL product |
| All products on a date are NULL | Count 0 and products NULL |
| Product names differ only by case | Depends on collation |
| Product names contain commas | Output may become ambiguous |
| Extremely large product list | Possible GROUP_CONCAT truncation |

The NULL, comma-containing and collation-sensitive examples represent additional robustness considerations for modified or production datasets.

## Connection With DSA and Competitive Programming

This problem is equivalent to:

1. Grouping values using a map.
2. Removing duplicates using a set.
3. Sorting unique values.
4. Joining strings using a delimiter.

An ordered map can maintain chronological date ordering.

An ordered set can maintain unique product names in sorted order.

## C++ Approach 1: Ordered Map and Set

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Activity {
    string sellDate;
    string product;
};

struct DailySummary {
    string sellDate;
    int numSold;
    string products;
};

vector<DailySummary> groupSoldProducts(
    const vector<Activity>& activities
) {
    // Map maintains sorted selling dates.
    // Set maintains unique and sorted product names.
    map<string, set<string>> dailyProducts;

    // Group products by date and remove duplicates.
    for (const auto& activity : activities) {
        dailyProducts[activity.sellDate]
            .insert(activity.product);
    }

    vector<DailySummary> result;

    // Generate one summary per selling date.
    for (const auto& [date, products] : dailyProducts) {

        string concatenatedProducts;
        bool first = true;

        for (const auto& product : products) {

            // Add a separator between product names.
            if (!first) {
                concatenatedProducts += ",";
            }

            concatenatedProducts += product;
            first = false;
        }

        result.push_back({
            date,
            static_cast<int>(products.size()),
            concatenatedProducts
        });
    }

    return result;
}
```

### Assumptions

- Dates use fixed-width ISO format: YYYY-MM-DD.
- Product values are ordinary C++ strings.
- NULL product values are not represented.
- String comparison uses ordinary C++ lexicographical ordering.
- SQL collation-specific equality is not reproduced.

### Dry Run

Input:

```text
2020-06-01 -> Pen
2020-06-01 -> Notebook
2020-06-01 -> Pen
2020-06-01 -> Eraser
2020-06-02 -> Mouse
```

Map after processing:

```text
2020-06-01 -> {Eraser, Notebook, Pen}
2020-06-02 -> {Mouse}
```

The sets automatically remove duplicate product names.

The map maintains chronological date ordering.

Final result:

```text
2020-06-01, 3, Eraser,Notebook,Pen
2020-06-02, 1, Mouse
```

### Complexity

Let Umax represent the maximum number of distinct products on a single date.

Map and set insertion:

O(N * (log(D + 1) + log(Umax + 1)))

Output construction:

O(U + B)

Auxiliary storage:

O(D + U) entries, excluding the lengths of stored strings.

String comparison costs must also be considered.

## C++ Approach 2: Hash Map and Sorting

```cpp
vector<DailySummary> groupSoldProductsHash(
    const vector<Activity>& activities
) {
    unordered_map<string, unordered_set<string>> groups;

    // Group products and remove duplicates.
    for (const auto& activity : activities) {
        groups[activity.sellDate].insert(activity.product);
    }

    vector<DailySummary> result;

    for (const auto& [date, uniqueProducts] : groups) {

        // Convert unique products into a sortable collection.
        vector<string> products(
            uniqueProducts.begin(),
            uniqueProducts.end()
        );

        // Sort product names lexicographically.
        sort(products.begin(), products.end());

        string combined;

        for (size_t i = 0; i < products.size(); i++) {
            if (i > 0) {
                combined += ",";
            }

            combined += products[i];
        }

        result.push_back({
            date,
            static_cast<int>(products.size()),
            combined
        });
    }

    // Sort the daily summaries chronologically.
    sort(
        result.begin(),
        result.end(),
        [](const DailySummary& a, const DailySummary& b) {
            return a.sellDate < b.sellDate;
        }
    );

    return result;
}
```

### Complexity

Hash-based grouping and deduplication:

Expected O(N)

Product sorting:

O(U log U) comparisons as an upper bound.

Date sorting:

O(D log D)

String construction:

O(B)

Illustrative overall time complexity:

O(N + U log U + D log D + B)

This assumes bounded-cost string hashing and comparisons.

Auxiliary space:

O(D + U) entries, excluding string storage and output.

## SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| GROUP BY sell_date | Map keyed by date |
| DISTINCT product | Set of product names |
| COUNT(DISTINCT product) | set.size() |
| ORDER BY product | Ordered set or sort() |
| GROUP_CONCAT() | String concatenation loop |
| SEPARATOR ',' | Insert commas between names |
| ORDER BY sell_date | Ordered map or result sorting |
| Derived table | Intermediate collection |
| Date-product identity | Pair of values |

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

String aggregation combined with distinct counting and date-based grouping.

### 2. Why use GROUP BY sell_date?

The required result contains one summary for each selling date.

### 3. Why use COUNT(DISTINCT product)?

Multiple sales records may contain the same product name.

Only different products must be counted.

### 4. Why is COUNT(*) incorrect?

It counts sales records, including repeated product occurrences.

### 5. What is GROUP_CONCAT()?

A MySQL aggregate function that combines values from multiple records into a single string.

### 6. Why use DISTINCT inside GROUP_CONCAT()?

To prevent repeated product names from appearing in the generated list.

### 7. Does COUNT(DISTINCT product) remove duplicates from other aggregate functions?

No.

Every aggregate expression has its own calculation semantics.

### 8. Why is ORDER BY inside GROUP_CONCAT() necessary?

The product names must appear lexicographically sorted within each date's list.

### 9. Why is the final ORDER BY necessary?

It sorts the result records according to their selling dates.

### 10. Does GROUP BY automatically sort results?

No.

Output ordering is not guaranteed without ORDER BY.

### 11. What is the default GROUP_CONCAT() separator?

A comma.

### 12. Can GROUP_CONCAT() use an empty separator?

Yes.

```sql
GROUP_CONCAT(product SEPARATOR '')
```

### 13. How would you use a semicolon separator?

```sql
GROUP_CONCAT(
    DISTINCT product
    ORDER BY product
    SEPARATOR ';'
)
```

### 14. How would you sort product names in descending order?

```sql
GROUP_CONCAT(
    DISTINCT product
    ORDER BY product DESC
)
```

### 15. What is the difference between CONCAT() and GROUP_CONCAT()?

CONCAT() combines expressions within one row.

GROUP_CONCAT() aggregates values across multiple rows.

### 16. Does GROUP_CONCAT() include NULL values?

No.

NULL input values are ignored.

### 17. What happens if every product in a group is NULL?

COUNT(DISTINCT product) returns zero.

GROUP_CONCAT(product) returns NULL.

### 18. Does the original query include dates with no sales?

No.

Only dates appearing in Activities form groups.

A calendar table and LEFT JOIN can include dates with no sales.

### 19. Can we remove DISTINCT from both aggregate expressions?

Yes, provided duplicate date-product combinations are removed before aggregation.

### 20. Why must deduplication include both sell_date and product?

The same product may legitimately appear on different dates.

Deduplicating only by product loses date information.

### 21. Can a CTE solve this problem?

Yes.

Use a CTE to produce distinct date-product combinations, then aggregate them by date.

### 22. What is the difference between GROUP BY and DISTINCT?

DISTINCT removes duplicate selected records.

GROUP BY creates groups for aggregation.

They may produce equivalent distinct combinations in appropriate queries.

### 23. What is lexicographical ordering?

Ordering strings according to their character comparison rules.

### 24. Can MySQL collation affect distinct product counts?

Yes.

Case-insensitive or accent-insensitive collations may treat differently written names as equivalent.

### 25. What is group_concat_max_len?

A MySQL system variable limiting the output length of GROUP_CONCAT().

### 26. What happens when GROUP_CONCAT() exceeds its configured limit?

The generated result may be truncated.

### 27. How would you inspect the configured limit?

```sql
SELECT @@session.group_concat_max_len;
```

### 28. How would you count sales records and distinct products simultaneously?

```sql
SELECT sell_date,
       COUNT(*) AS sales_records,
       COUNT(DISTINCT product) AS unique_products
FROM Activities
GROUP BY sell_date
ORDER BY sell_date;
```

These calculations answer different business questions.

### 29. How would you find products appearing multiple times on the same date?

```sql
SELECT sell_date,
       product,
       COUNT(*) AS frequency
FROM Activities
GROUP BY sell_date, product
HAVING COUNT(*) > 1;
```

### 30. How would you find the date with the greatest product variety?

```sql
SELECT sell_date,
       COUNT(DISTINCT product) AS num_sold
FROM Activities
GROUP BY sell_date
ORDER BY num_sold DESC, sell_date ASC
LIMIT 1;
```

The secondary ordering selects the earliest date when counts tie.

### 31. How would you return all dates tied for maximum product variety?

```sql
WITH daily_counts AS (
    SELECT sell_date,
           COUNT(DISTINCT product) AS num_sold
    FROM Activities
    GROUP BY sell_date
)
SELECT sell_date, num_sold
FROM daily_counts
WHERE num_sold = (
    SELECT MAX(num_sold)
    FROM daily_counts
);
```

### 32. How would you find the number of dates on which every product was sold?

```sql
SELECT product,
       COUNT(DISTINCT sell_date) AS days_sold
FROM Activities
GROUP BY product
ORDER BY days_sold DESC;
```

This reverses the grouping dimension.

### 33. How would you concatenate all selling dates for each product?

```sql
SELECT product,
       GROUP_CONCAT(
           DISTINCT sell_date
           ORDER BY sell_date
       ) AS selling_dates
FROM Activities
GROUP BY product;
```

### 34. How would you generate monthly product lists?

```sql
SELECT EXTRACT(YEAR_MONTH FROM sell_date) AS sale_month,
       COUNT(DISTINCT product) AS num_sold,
       GROUP_CONCAT(
           DISTINCT product
           ORDER BY product
       ) AS products
FROM Activities
GROUP BY sale_month
ORDER BY sale_month;
```

This changes the aggregation granularity from daily to monthly.

### 35. Which index may improve this query?

A composite index on (sell_date, product).

Its actual usefulness depends on the execution plan.

### 36. Is GROUP_CONCAT() portable across all databases?

Not universally.

Different database systems provide their own string-aggregation functions and syntax.

### 37. How would you represent the products as a JSON array?

Deduplicate date-product combinations before aggregating them with JSON_ARRAYAGG().

Array ordering must be handled according to the database's supported semantics.

### 38. Why can comma-separated output be problematic?

Product names may themselves contain commas.

Without proper encoding, parsing the string can become ambiguous.

### 39. Why might a production database group by product_id instead of product name?

Product names can change or be shared by different products.

A stable product ID provides a more reliable identity.

### 40. How would you optimize this report for millions of sales records?

Possible techniques include:

- Appropriate composite indexes.
- Date-range filtering.
- Precomputed daily product summaries.
- Deduplication before repeated aggregation.
- Stable product identifiers.
- Avoiding excessively large concatenated strings.
- Inspecting actual execution plans.

## Important Concept: SQL Dialect Differences

Different databases provide different string-aggregation functions.

### MySQL

```sql
SELECT sell_date,
       COUNT(DISTINCT product) AS num_sold,
       GROUP_CONCAT(
           DISTINCT product
           ORDER BY product
           SEPARATOR ','
       ) AS products
FROM Activities
GROUP BY sell_date
ORDER BY sell_date;
```

### PostgreSQL

```sql
SELECT sell_date,
       COUNT(DISTINCT product) AS num_sold,
       STRING_AGG(
           DISTINCT product,
           ',' ORDER BY product
       ) AS products
FROM Activities
GROUP BY sell_date
ORDER BY sell_date;
```

### SQL Server

```sql
WITH unique_products AS (
    SELECT DISTINCT sell_date, product
    FROM Activities
)
SELECT sell_date,
       COUNT(product) AS num_sold,
       STRING_AGG(
           CAST(product AS VARCHAR(MAX)),
           ','
       ) WITHIN GROUP (
           ORDER BY product
       ) AS products
FROM unique_products
GROUP BY sell_date
ORDER BY sell_date;
```

The SQL Server formulation deduplicates before STRING_AGG().

The corresponding database versions must support the functions and ordering syntax used.

### Comparison

| Database | String Aggregation Function |
|----------|-----------------------------|
| MySQL | GROUP_CONCAT() |
| PostgreSQL | STRING_AGG() |
| SQL Server | STRING_AGG() |
| Oracle | LISTAGG() |
| SQLite | GROUP_CONCAT() |

Syntax, ordering, DISTINCT support and output-length behavior differ between database systems and versions.

The original LeetCode solution uses MySQL.

## Advanced Extension: JSON Aggregation

Comma-separated strings are convenient for display.

Structured API responses may benefit from JSON arrays.

```sql
WITH unique_products AS (
    SELECT DISTINCT sell_date, product
    FROM Activities
    WHERE product IS NOT NULL
)
SELECT sell_date,
       COUNT(*) AS num_sold,
       JSON_ARRAYAGG(product) AS products
FROM unique_products
GROUP BY sell_date
ORDER BY sell_date;
```

Possible output:

```json
{
    "sell_date": "2020-06-01",
    "num_sold": 3,
    "products": ["Pen", "Notebook", "Eraser"]
}
```

MySQL's ordinary JSON_ARRAYAGG() does not guarantee the order of array elements.

Therefore, this is an alternative API representation, not an exact replacement for the original sorted-string requirement.

It also omits date groups containing only NULL product values.

### Advantages of JSON Arrays

- Product names remain separate values.
- Names containing commas can be represented safely.
- Consumers do not need to split strings manually.
- Additional product attributes can be represented as JSON objects.

## Advanced Extension: Include Dates With No Sales

Assume a separate Calendar table:

Calendar(calendar_date)

```sql
SELECT c.calendar_date AS sell_date,
       COUNT(DISTINCT a.product) AS num_sold,
       COALESCE(
           GROUP_CONCAT(
               DISTINCT a.product
               ORDER BY a.product
           ),
           ''
       ) AS products
FROM Calendar c
LEFT JOIN Activities a
    ON c.calendar_date = a.sell_date
GROUP BY c.calendar_date
ORDER BY c.calendar_date;
```

LEFT JOIN preserves dates with no corresponding activity records.

COUNT(DISTINCT a.product) returns zero for these dates.

COALESCE converts the missing product list into an empty string.

### Example Output

| sell_date  | num_sold | products |
|------------|----------|----------|
| 2020-06-01 | 3 | Eraser,Notebook,Pen |
| 2020-06-02 | 0 | |
| 2020-06-03 | 1 | Keyboard |

This is a complete-calendar reporting pattern.

The original problem does not require missing dates.

## Advanced Extension: Return Product Frequencies

Suppose the requirement changes to include the number of times each product appears on each date.

```sql
WITH product_counts AS (
    SELECT sell_date,
           product,
           COUNT(*) AS frequency
    FROM Activities
    WHERE product IS NOT NULL
    GROUP BY sell_date, product
)
SELECT sell_date,
       COUNT(*) AS num_sold,
       GROUP_CONCAT(
           CONCAT(product, ':', frequency)
           ORDER BY product
           SEPARATOR ','
       ) AS products
FROM product_counts
GROUP BY sell_date
ORDER BY sell_date;
```

Example input:

Pen, Pen, Notebook, Eraser, Notebook

Output:

Eraser:1,Notebook:2,Pen:2

This combines two levels of aggregation:

1. Date-product frequency calculation.
2. Daily string aggregation.

It counts activity occurrences rather than necessarily measuring physical units sold.

A production sales table may contain an explicit quantity column.

## Advanced Extension: Rank Dates by Product Variety

```sql
WITH daily_counts AS (
    SELECT sell_date,
           COUNT(DISTINCT product) AS num_sold
    FROM Activities
    GROUP BY sell_date
)
SELECT sell_date,
       num_sold,
       DENSE_RANK() OVER (
           ORDER BY num_sold DESC
       ) AS variety_rank
FROM daily_counts
ORDER BY variety_rank, sell_date;
```

DENSE_RANK() assigns consecutive ranks to distinct daily product counts.

Dates having equal product diversity receive the same rank.

This combines daily aggregation with the ranking techniques introduced in Department Top Three Salaries.

## Production System Design: Daily Sales Analytics

This section is a hypothetical production extension.

It is not part of the original LeetCode solution.

A sales analytics application may need to calculate:

- Number of unique products sold.
- Total quantity sold.
- Revenue.
- Most frequently purchased products.
- Daily and monthly sales.
- Product-category statistics.
- Historical sales trends.

The original Activities schema is intentionally simplified.

A production schema typically separates product information from individual sales records.

### Products Table

```sql
CREATE TABLE Products (
    product_id BIGINT PRIMARY KEY,
    product_name VARCHAR(200) NOT NULL
);
```

### Sales Table

```sql
CREATE TABLE Sales (
    sale_id BIGINT PRIMARY KEY,
    sell_date DATE NOT NULL,
    product_id BIGINT NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(12,2) NOT NULL,

    FOREIGN KEY (product_id)
        REFERENCES Products(product_id),

    CHECK (quantity > 0),
    CHECK (unit_price >= 0),

    INDEX idx_sales_date_product (
        sell_date,
        product_id
    )
);
```

Every sale has a stable identity.

Multiple sales of the same product on the same date can exist legitimately.

## Entity Relationship Diagram

```mermaid
erDiagram
    Products ||--o{ Sales : appears_in

    Products {
        bigint product_id PK
        varchar product_name
    }

    Sales {
        bigint sale_id PK
        date sell_date
        bigint product_id FK
        int quantity
        decimal unit_price
    }
```

One product may appear in multiple sales records.

## Daily Sales Summary Query

```sql
SELECT sell_date,
       COUNT(DISTINCT product_id) AS unique_products,
       SUM(quantity) AS units_sold,
       SUM(quantity * unit_price) AS gross_sales_value
FROM Sales
GROUP BY sell_date
ORDER BY sell_date;
```

### Important Business Distinction

Suppose a customer purchases:

- 5 pens.
- 2 notebooks.
- 1 keyboard.

Then:

Unique products = 3

Units sold = 8

The original LeetCode problem measures product variety, not total units.

Gross sales value may also differ from recognized revenue after discounts, refunds, taxes and other accounting adjustments.

## Production Extension: Precomputed Daily Summaries

For frequently requested reports, a system can maintain one summary record per date-product combination.

```sql
CREATE TABLE DailyProductSales (
    sell_date DATE NOT NULL,
    product_id BIGINT NOT NULL,
    units_sold BIGINT NOT NULL,
    gross_sales_value DECIMAL(18,2) NOT NULL,

    PRIMARY KEY (
        sell_date,
        product_id
    ),

    FOREIGN KEY (product_id)
        REFERENCES Products(product_id)
);
```

This representation reduces repeated aggregation over raw sales records.

Because each date-product combination is unique, daily product diversity may be calculated using COUNT(*), provided the summary includes only products meeting the business definition of products sold.

Refunds, cancelled orders and zero-net-quantity records require explicit reporting rules.

### Query Using the Summary Table

```sql
SELECT d.sell_date,
       COUNT(*) AS unique_products,
       SUM(d.units_sold) AS total_units,
       GROUP_CONCAT(
           p.product_name
           ORDER BY p.product_name
       ) AS product_names
FROM DailyProductSales d
JOIN Products p
    ON d.product_id = p.product_id
GROUP BY d.sell_date
ORDER BY d.sell_date;
```

Distinct product identity is determined by product_id.

If different product IDs share the same name, the resulting name list may contain repeated text.

This is a different identity policy from the original LeetCode problem, which identifies products by name.

## Hypothetical Analytics Architecture

```mermaid
flowchart TD
    A[Sales Application] --> B[Sales API]
    B --> C[(Sales Database)]
    C --> D[Aggregation Worker]
    D --> E[(Daily Product Sales)]
    E --> F[Analytics API]
    F --> G[Reporting Dashboard]
```

### Responsibilities

#### Sales Application

Allows customers or employees to create sales transactions.

#### Sales API

Validates and stores individual sales records.

#### Sales Database

Maintains authoritative transactional information.

#### Aggregation Worker

Calculates or incrementally maintains daily product summaries.

#### Analytics API

Returns aggregated product counts, quantities and sales values.

#### Reporting Dashboard

Displays summarized analytics.

## Important System Design Consideration 1: Duplicate Events

The original problem permits duplicate activity rows.

For distinct-product counting, repeated names on the same date do not change the result.

However, in a production event-driven system, duplicate event delivery may incorrectly increase total quantities or gross sales values.

For example:

Event 1:

Sale ID 101, product Pen, quantity 5

Retry of Event 1:

Sale ID 101, product Pen, quantity 5

If both events are processed as independent sales:

Total quantity = 10

This is incorrect because only one sale occurred.

A production system should use stable event identifiers and idempotent processing.

Do not deduplicate events merely because their descriptive values match.

Separate legitimate sales can contain identical dates, products and quantities.

## Important System Design Consideration 2: Idempotent Aggregation

An aggregation worker should not increment the same summary repeatedly when a previously processed event is retried.

Possible mechanisms include:

- Unique event identifiers.
- Processed-event tables.
- Transactional updates.
- Database uniqueness constraints.
- Idempotency keys.
- Periodic reconciliation with authoritative records.

The raw sales data remains the source of truth.

## Important System Design Consideration 3: Pre-Aggregation Trade-offs

### Advantages

- Faster repeated reporting.
- Smaller analytical datasets.
- Reduced raw-table scanning.
- Efficient dashboard queries.

### Disadvantages

- Additional storage.
- Summary-maintenance complexity.
- Potentially stale results.
- Historical correction handling.
- Reconciliation requirements.
- Concurrency and consistency concerns.

A system should choose between real-time aggregation and precomputed summaries according to data volume, reporting frequency and consistency requirements.

## Important System Design Consideration 4: Business Time Zones

The original sell_date column is a DATE.

A production system may store full timestamps in UTC.

A sale occurring near midnight may belong to different calendar dates in different time zones.

Daily sales reports should define their business time zone explicitly.

For accurate reporting:

1. Identify the business time zone.
2. Calculate the corresponding local day boundaries.
3. Convert those boundaries into the timestamp storage time zone.
4. Apply a half-open timestamp range.

This prevents sales from being assigned to the wrong reporting date.

## Relationship With Previous Problems

### 1907. Count Salary Categories

Used aggregate functions to calculate category-level counts.

The current problem combines numerical aggregation with string aggregation.

### 585. Investments in 2016

Used independent aggregate calculations over different grouping attributes.

The current problem uses two aggregate calculations over the same date group.

### 602. Friend Requests II

Demonstrated why duplicate occurrences sometimes need to be preserved using UNION ALL.

The current problem demonstrates when repeated values must be eliminated.

### 196. Delete Duplicate Emails

Removed duplicates permanently from a database table.

The current problem eliminates duplicates only within aggregate calculations.

The underlying Activities table remains unchanged.

### 1667. Fix Names in a Table

Introduced CONCAT() for scalar string transformation.

The current problem introduces GROUP_CONCAT() for aggregation across multiple records.

### 1527. Patients With a Condition

Discussed pattern matching within strings containing multiple logical values.

The current problem intentionally creates a delimited string for reporting purposes.

### 1321. Restaurant Growth

Used daily aggregation before calculating rolling statistics.

The current problem also transforms activity-level data into daily summaries.

### 176. Second Highest Salary

Introduced distinct-value handling and aggregate NULL behavior.

Both concepts remain relevant when counting and concatenating distinct products.

### 185. Department Top Three Salaries

Introduced ranking distinct values using DENSE_RANK().

The advanced daily-ranking extension uses the same ranking technique.

## Key Takeaways

- GROUP BY determines output granularity.
- COUNT(*) counts records.
- COUNT(product) counts non-NULL values.
- COUNT(DISTINCT product) counts unique non-NULL products.
- GROUP_CONCAT() aggregates textual values across records.
- CONCAT() is scalar, whereas GROUP_CONCAT() is aggregate.
- DISTINCT operates independently within aggregate expressions.
- Deduplicating input first can simplify subsequent aggregation.
- GROUP_CONCAT() supports internal ordering.
- GROUP_CONCAT() supports configurable separators.
- The default separator is a comma.
- Internal aggregate ordering differs from final result ordering.
- GROUP BY does not guarantee result ordering.
- String equality and ordering depend on collation.
- GROUP_CONCAT() ignores NULL values.
- All-NULL input groups return NULL for GROUP_CONCAT().
- GROUP_CONCAT() output may be truncated by its configured length limit.
- String-aggregation syntax differs across databases.
- JSON arrays may be preferable for structured API responses.
- Composite indexes may support efficient grouping and retrieval.
- Unique product counts and total sales quantities represent different metrics.
- Stable product IDs are preferable to names for production identity.
- A map of ordered sets provides a natural DSA equivalent.
- Hash-based grouping followed by sorting provides another efficient DSA approach.
- Daily summary tables may improve repeated analytical queries.
- Idempotent processing prevents duplicate-event aggregation errors.
- Business time-zone definitions affect daily reporting accuracy.
- SQL performance depends on the actual physical execution plan.

## References

- [LeetCode Problem](https://leetcode.com/problems/group-sold-products-by-the-date/)
- [MySQL Aggregate Functions](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html)
- [MySQL String Functions](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html)
- [MySQL Character Sets and Collations](https://dev.mysql.com/doc/refman/8.4/en/charset.html)
- [MySQL Multiple-Column Indexes](https://dev.mysql.com/doc/refman/8.4/en/multiple-column-indexes.html)
- [MySQL EXPLAIN Statement](https://dev.mysql.com/doc/refman/8.4/en/explain.html)
