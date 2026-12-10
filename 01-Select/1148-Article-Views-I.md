# 1148. Article Views I

## Problem Link

[LeetCode - Article Views I](https://leetcode.com/problems/article-views-i/)

**Difficulty:** Easy

**SQL Concepts:** SELECT, WHERE, DISTINCT, ORDER BY, Column Aliases

## Problem Understanding

Given a Views table containing article_id, author_id,
viewer_id and view_date, find the authors who have viewed
at least one article written by themselves.

The result must:

- Contain unique author IDs.
- Rename the author_id column to id.
- Be sorted in ascending order by id.

## Intuition

Every record in the Views table represents an article
being viewed by a person.

If the author_id and viewer_id are equal, it means that
the author has viewed their own article.

However, an author may have viewed their own articles
multiple times. The table may also contain duplicate rows.

Therefore, we use DISTINCT to return each qualifying
author only once.

Finally, we use AS to rename the output column and
ORDER BY to sort the result in ascending order.

## Observations

- author_id = viewer_id indicates a self-view.
- author_id != viewer_id indicates that someone else
  viewed the article.
- The Views table does not have a primary key.
- Duplicate records may exist in the table.
- An author may view multiple articles written by themselves.
- DISTINCT eliminates repeated author IDs.
- AS id renames the output column.
- ORDER BY sorts in ascending order by default.
- No JOIN, GROUP BY or subquery is required.

## Approach

1. Access the Views table.
2. Filter records where author_id equals viewer_id.
3. Retrieve the author_id of each matching record.
4. Use DISTINCT to remove duplicate author IDs.
5. Rename author_id to id using AS.
6. Sort the result by author_id in ascending order.

## Dry Run

### Example Input: Views

| article_id | author_id | viewer_id | view_date  |
|------------|-----------|-----------|------------|
| 1          | 3         | 5         | 2019-08-01 |
| 1          | 3         | 6         | 2019-08-02 |
| 2          | 7         | 7         | 2019-08-01 |
| 2          | 7         | 6         | 2019-08-02 |
| 4          | 7         | 1         | 2019-07-22 |
| 3          | 4         | 4         | 2019-07-21 |
| 3          | 4         | 4         | 2019-07-21 |

### Step 1: Apply the WHERE condition

Filter records where author_id = viewer_id.

| article_id | author_id | viewer_id | Condition |
|------------|-----------|-----------|-----------|
| 1          | 3         | 5         | FALSE     |
| 1          | 3         | 6         | FALSE     |
| 2          | 7         | 7         | TRUE      |
| 2          | 7         | 6         | FALSE     |
| 4          | 7         | 1         | FALSE     |
| 3          | 4         | 4         | TRUE      |
| 3          | 4         | 4         | TRUE      |

### Step 2: Select author_id

| author_id |
|-----------|
| 7         |
| 4         |
| 4         |

Author 4 appears twice because of duplicate records.

### Step 3: Apply DISTINCT and column alias

Remove duplicate author IDs and rename the column to id.

| id |
|----|
| 7  |
| 4  |

### Step 4: Apply ORDER BY

Sort the author IDs in ascending order.

### Final Output

| id |
|----|
| 4  |
| 7  |

## SQL Solution

```sql
-- Retrieve unique author IDs and rename the column to id
select distinct author_id as id
from views

-- Include authors who viewed their own articles
where
author_id= viewer_id

-- Sort the author IDs in ascending order
order by author_id
```

## Important Concept 1: DISTINCT

DISTINCT removes duplicate combinations of values
from the selected columns.

For example:

```sql
select author_id
from views
where author_id = viewer_id;
```

This may return:

| author_id |
|-----------|
| 7         |
| 4         |
| 4         |

Using DISTINCT ensures that every qualifying author ID
appears only once.

When multiple columns are selected, DISTINCT operates
on their combined values rather than on each column
independently.

## Important Concept 2: Column Aliases

The AS keyword assigns a temporary name to an output column.

```sql
select author_id as id
from views;
```

Here, author_id appears as id in the result.

An alias does not modify the original database schema
or permanently rename the column.

## Important Concept 3: ORDER BY

ORDER BY sorts the final result.

Ascending order:

```sql
order by author_id asc;
```

Descending order:

```sql
order by author_id desc;
```

ASC is the default sorting direction.

Therefore:

```sql
order by author_id;
```

is equivalent to:

```sql
order by author_id asc;
```

Without ORDER BY, the order of the returned rows is
not guaranteed.

## Common Incorrect Approach

```sql
select author_id as id
from views
where author_id = viewer_id
order by author_id;
```

This query does not use DISTINCT.

As a result, an author who viewed their own articles
multiple times may appear multiple times in the output.

## Alternative Approach: GROUP BY

```sql
select author_id as id
from views
where author_id = viewer_id
group by author_id
order by author_id;
```

GROUP BY creates one group for each qualifying author_id,
which also eliminates repeated author IDs in this query.

However, the original DISTINCT approach is preferred
because the problem only requires unique values and
does not involve any aggregation.

Neither approach is universally faster. Performance
depends on the database execution plan and indexes.

## Logical Query Execution Order

Although the query is written starting with SELECT,
its logical processing order is:

1. FROM: Access the Views table.
2. WHERE: Filter records where author_id = viewer_id.
3. SELECT: Retrieve author_id and assign the alias id.
4. DISTINCT: Remove duplicate author IDs.
5. ORDER BY: Sort the final result.

The database optimizer may choose a different physical
execution strategy while preserving the same result.

## Complexity Analysis

Let:

- N = Total number of rows in the Views table.
- K = Number of rows satisfying the WHERE condition.
- U = Number of unique qualifying author IDs.

Assuming a full table scan, hash-based duplicate
elimination and comparison-based sorting:

- Filtering: O(N)
- Duplicate elimination: O(K) expected
- Sorting: O(U log U)

Overall Time Complexity: O(N + U log U)

Auxiliary Space Complexity: O(U), assuming hash-based
duplicate elimination and in-memory sorting.

In the worst case, where all rows qualify and all author
IDs are unique, the time complexity becomes O(N log N).

Actual performance depends on indexing, available memory,
the duplicate elimination strategy and the execution plan.

## Edge Cases

- No author views their own article: empty result.
- Every author views their own article: return all
  qualifying unique author IDs.
- An author views the same article multiple times:
  return their ID only once.
- An author views multiple articles written by themselves:
  return their ID only once.
- Duplicate records exist: DISTINCT removes repeated IDs.
- Author IDs appear in unsorted order: ORDER BY sorts them.
- Empty Views table: empty result.

## Key Takeaways

- WHERE can compare two columns within the same row.
- DISTINCT removes duplicate result values.
- AS assigns a temporary alias to a column.
- ORDER BY sorts the result.
- ASC is the default sorting direction.
- GROUP BY can also produce unique grouped values.
- DISTINCT is preferable for simple duplicate elimination.
- SQL logical execution order differs from its written order.
- Row ordering is not guaranteed without ORDER BY.
