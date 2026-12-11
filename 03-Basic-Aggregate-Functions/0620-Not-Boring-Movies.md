# 620. Not Boring Movies

## Problem Link

[LeetCode - Not Boring Movies](https://leetcode.com/problems/not-boring-movies/)

**Difficulty:** Easy

**SQL Concepts:** SELECT, WHERE, Modulo Operator (%), MOD(), AND, Comparison Operators, ORDER BY, DESC

## Problem Understanding

We are given the following table:

### Cinema

| Column      | Data Type |
|-------------|-----------|
| id          | int       |
| movie       | varchar   |
| description | varchar   |
| rating      | float     |

- id is the primary key.
- Each row represents a movie and its associated details.
- rating ranges from 0 to 10.

We need to retrieve all movie details for movies that
satisfy both of the following conditions:

- The movie ID is an odd number.
- The movie description is not 'boring'.

The result must be sorted by rating in descending order.

## Intuition

The problem requires filtering movies based on two
independent conditions.

To identify odd-numbered IDs, we can use the modulo
operator (%).

An even number produces a remainder of zero when
divided by two, whereas an odd number produces
a non-zero remainder.

Therefore:

id % 2 != 0

identifies movies having odd-numbered IDs.

Next, we need to exclude movies whose description
is 'boring'.

We can achieve this using the inequality operator:

description != 'boring'

Since both conditions must be satisfied, we combine
them using the AND operator.

Finally, ORDER BY rating DESC sorts the qualifying
movies from highest to lowest rating.

## Observations

- The modulo operator returns the remainder of division.
- Even-numbered IDs produce a remainder of zero.
- Odd-numbered IDs produce a non-zero remainder.
- The inequality operator != excludes specific values.
- Both filtering conditions must be satisfied.
- AND is required instead of OR.
- All columns from Cinema are required.
- SELECT * is appropriate for this particular problem.
- DESC sorts ratings from highest to lowest.
- DISTINCT is unnecessary because id is the primary key.
- No JOIN, GROUP BY or aggregate function is required.
- A movie's rating does not determine whether it qualifies.
- Movies with equal ratings have no required secondary
  sorting order.

## Approach

1. Access the Cinema table using FROM.
2. Retrieve all columns using SELECT *.
3. Identify odd-numbered movie IDs using id % 2 != 0.
4. Exclude movies with description equal to 'boring'.
5. Combine both conditions using AND.
6. Sort the qualifying movies by rating in descending order.
7. Return the final result.

## Dry Run

### Example Input: Cinema

| id | movie       | description | rating |
|----|-------------|-------------|--------|
| 1  | Adventure   | exciting    | 8.90   |
| 2  | Space       | fiction     | 9.50   |
| 3  | Journey     | boring      | 6.20   |
| 4  | Kingdom     | fantasy     | 8.60   |
| 5  | Mystery     | interesting | 9.10   |
| 7  | Mountains   | adventure   | 7.80   |

### Step 1: Evaluate the Modulo Condition

Condition:

id % 2 != 0

| id | id % 2 | Odd ID |
|----|--------|--------|
| 1  | 1      | TRUE   |
| 2  | 0      | FALSE  |
| 3  | 1      | TRUE   |
| 4  | 0      | FALSE  |
| 5  | 1      | TRUE   |
| 7  | 1      | TRUE   |

Movies with IDs 1, 3, 5 and 7 satisfy this condition.

### Step 2: Evaluate the Description Condition

Condition:

description != 'boring'

| id | description | Not Boring |
|----|-------------|------------|
| 1  | exciting    | TRUE       |
| 2  | fiction     | TRUE       |
| 3  | boring      | FALSE      |
| 4  | fantasy     | TRUE       |
| 5  | interesting | TRUE       |
| 7  | adventure   | TRUE       |

Movie 3 is excluded because its description is 'boring'.

### Step 3: Combine Both Conditions

| id | Odd ID | Not Boring | AND Result |
|----|--------|------------|------------|
| 1  | TRUE   | TRUE       | TRUE       |
| 2  | FALSE  | TRUE       | FALSE      |
| 3  | TRUE   | FALSE      | FALSE      |
| 4  | FALSE  | TRUE       | FALSE      |
| 5  | TRUE   | TRUE       | TRUE       |
| 7  | TRUE   | TRUE       | TRUE       |

Only movies 1, 5 and 7 satisfy both conditions.

### Intermediate Result

| id | movie     | description | rating |
|----|-----------|-------------|--------|
| 1  | Adventure | exciting    | 8.90   |
| 5  | Mystery   | interesting | 9.10   |
| 7  | Mountains | adventure   | 7.80   |

### Step 4: Apply ORDER BY

Sort the remaining records using rating DESC.

9.10 > 8.90 > 7.80

### Final Output

| id | movie     | description | rating |
|----|-----------|-------------|--------|
| 5  | Mystery   | interesting | 9.10   |
| 1  | Adventure | exciting    | 8.90   |
| 7  | Mountains | adventure   | 7.80   |

## SQL Solution

```sql
-- Retrieve all movie details
select * from cinema

-- Select movies having odd-numbered IDs
where id % 2 !=0

-- Exclude movies described as boring
and description != 'boring'

-- Sort qualifying movies by decreasing rating
order by rating desc
```

## Important Concept 1: Modulo Operator (%)

The modulo operator returns the remainder obtained
after dividing one number by another.

### Syntax

```sql
number % divisor
```

### Examples

| Expression | Result |
|------------|--------|
| 10 % 2     | 0      |
| 11 % 2     | 1      |
| 15 % 4     | 3      |
| 20 % 5     | 0      |
| 17 % 3     | 2      |

### Identifying Even Numbers

```sql
where id % 2 = 0
```

An even integer is divisible by two without
leaving a remainder.

### Identifying Odd Numbers

```sql
where id % 2 != 0
```

An odd integer is not divisible by two without
leaving a remainder.

### Applications

- Identifying odd and even records.
- Alternating rows.
- Grouping values into buckets.
- Implementing circular operations.
- Partitioning integer identifiers.

## Important Concept 2: MOD() Function

MySQL also provides the MOD() function.

### Syntax

```sql
MOD(number, divisor)
```

### Examples

```sql
SELECT MOD(10, 2);
-- Output: 0

SELECT MOD(11, 2);
-- Output: 1

SELECT MOD(17, 3);
-- Output: 2
```

The following expressions are equivalent in MySQL:

```sql
id % 2
```

```sql
MOD(id, 2)
```

MySQL also supports:

```sql
id MOD 2
```

The MOD() function provides another readable way
to calculate the remainder.

## Important Concept 3: Odd Numbers and Negative Integers

For positive integers, these conditions are equivalent:

```sql
id % 2 = 1
```

```sql
id % 2 != 0
```

However, MySQL can return a negative remainder
when the dividend is negative.

| Expression | Result |
|------------|--------|
| 5 % 2      | 1      |
| 4 % 2      | 0      |
| -5 % 2     | -1     |
| -4 % 2     | 0      |

The expression:

```sql
id % 2 = 1
```

would not identify negative odd integers in MySQL.

Your original expression:

```sql
id % 2 != 0
```

correctly identifies both positive and negative
odd integers.

It is therefore a more general odd-number check.

## Important Concept 4: Inequality Operators

SQL supports operators for comparing values.

| Operator | Meaning |
|----------|---------|
| =        | Equal to |
| !=       | Not equal to |
| <>       | Not equal to |
| >        | Greater than |
| <        | Less than |
| >=       | Greater than or equal to |
| <=       | Less than or equal to |

In MySQL, both != and <> represent inequality.

Therefore:

```sql
description != 'boring'
```

is equivalent to:

```sql
description <> 'boring'
```

The <> operator is the standard SQL inequality operator.

Both are valid in MySQL.

## Important Concept 5: AND Operator

AND evaluates to TRUE only when both conditions
evaluate to TRUE.

### Truth Table for Non-NULL Conditions

| Condition A | Condition B | AND Result |
|-------------|-------------|------------|
| TRUE        | TRUE        | TRUE       |
| TRUE        | FALSE       | FALSE      |
| FALSE       | TRUE        | FALSE      |
| FALSE       | FALSE       | FALSE      |

In this problem:

Condition A:

```sql
id % 2 != 0
```

Condition B:

```sql
description != 'boring'
```

A movie qualifies only when both conditions are true.

Using OR would incorrectly include:

- Even-numbered movies that are not boring.
- Odd-numbered movies that are boring.

## Important Concept 6: ORDER BY

ORDER BY sorts the final query result according
to one or more columns or expressions.

### Ascending Order

```sql
order by rating asc
```

Sorts ratings from lowest to highest.

### Descending Order

```sql
order by rating desc
```

Sorts ratings from highest to lowest.

ASC is the default sorting direction.

Therefore:

```sql
order by rating
```

is equivalent to:

```sql
order by rating asc
```

Since the problem requires the highest-rated
qualifying movies first, DESC must be specified.

### Sorting by Multiple Columns

For example:

```sql
order by rating desc, id asc
```

This sorts movies by:

1. Rating in descending order.
2. ID in ascending order when ratings are equal.

The additional ID sorting is optional for this
problem because no tie-breaking rule is specified.

## Important Concept 7: SELECT * vs Explicit Columns

The expression:

```sql
select *
from cinema
```

retrieves every column from the Cinema table.

In this problem, all four columns are required.

Therefore, SELECT * is valid and appropriate.

An equivalent explicit-column query is:

```sql
select id, movie, description, rating
from cinema
```

In production applications, explicit columns are
often preferred because they:

- Clearly document the required data.
- Avoid retrieving unnecessary columns.
- Prevent unexpected output changes when new
  columns are added to the table.
- May reduce network and processing overhead when
  fewer columns are needed.

For this fixed problem schema, both expressions
retrieve the same information.

## Important Concept 8: Exact String Comparison

The following expression:

```sql
description != 'boring'
```

compares the description with the specified string
according to the column's collation.

It does not check whether the description contains
the word 'boring' as a substring.

For example:

| Description | Qualifies under typical collation |
|-------------|-----------------------------------|
| boring      | No                                |
| interesting | Yes                               |
| very boring | Yes                               |
| not boring  | Yes                               |
| exciting    | Yes                               |

The problem requires excluding descriptions equal
to 'boring', not every description containing
that word.

### Case Sensitivity

Whether 'Boring' and 'boring' are treated as equal
depends on the database column's collation.

Many MySQL collations are case-insensitive.

With a case-insensitive collation, 'Boring' and
'boring' may compare as equal.

With a case-sensitive collation, they may compare
as different strings.

No explicit case transformation is required for
the original LeetCode solution.

## Important Concept 9: NULL Handling

An ordinary comparison involving NULL returns UNKNOWN.

For example:

```sql
NULL != 'boring'
```

returns UNKNOWN rather than TRUE.

The WHERE clause retains only rows whose final
condition evaluates to TRUE.

Therefore, a movie with a NULL description is
excluded by the original query.

If a different business requirement explicitly
considered missing descriptions acceptable,
the query could be modified as follows:

```sql
select *
from cinema
where id % 2 != 0
and (
    description != 'boring'
    or description is null
)
order by rating desc;
```

However, this changes the filtering behavior and
is not necessary for the stated problem.

## Alternative Approach 1: Using MOD()

```sql
select *
from cinema
where mod(id, 2) != 0
and description != 'boring'
order by rating desc;
```

The MOD() function replaces the modulo operator.

Both approaches implement the same odd-number
condition in MySQL.

There is no inherent performance advantage
between the two equivalent expressions.

## Alternative Approach 2: Standard Inequality and Explicit Columns

```sql
select id, movie, description, rating
from Cinema
where mod(id, 2) <> 0
and description <> 'boring'
order by rating desc;
```

This version:

- Explicitly specifies the output columns.
- Uses the MOD() function.
- Uses the standard SQL inequality operator <>.

It improves schema clarity and avoids relying on
the != operator.

The availability of MOD() still depends on the
database system.

## Alternative Approach 3: Bitwise AND

An integer's least significant binary bit determines
whether it is odd or even.

- Even integers have a least significant bit of 0.
- Odd integers have a least significant bit of 1.

Therefore, MySQL's bitwise AND operator can be used
as another odd-number check.

```sql
select *
from cinema
where (id & 1) = 1
and description != 'boring'
order by rating desc;
```

### Example

| ID | Binary Representation | ID & 1 |
|----|-----------------------|--------|
| 4  | 100                   | 0      |
| 5  | 101                   | 1      |
| 6  | 110                   | 0      |
| 7  | 111                   | 1      |

The bitwise AND operation with 1 isolates
the least significant bit.

However, the modulo approach is generally more
readable for SQL filtering.

Bitwise syntax and behavior can vary across
database systems.

There is no guaranteed performance improvement
from replacing modulo with a bitwise operation.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| id % 2 != 0 | Simple, concise and general |
| MOD(id, 2) != 0 | Explicit remainder calculation |
| MOD(id, 2) <> 0 | Standard inequality syntax |
| (id & 1) = 1 | Alternative integer parity check |

The original modulo-based solution is appropriate
for this problem.

## Common Incorrect Approach 1: Using OR Instead of AND

```sql
select *
from cinema
where id % 2 != 0
or description != 'boring'
order by rating desc;
```

This includes movies satisfying either condition.

For example:

- An even-numbered movie with an interesting description.
- An odd-numbered movie with a boring description.

Both violate the problem requirements.

The correct logical operator is AND.

## Common Incorrect Approach 2: Selecting Even IDs

```sql
where id % 2 = 0
```

This identifies even-numbered IDs.

The problem requires odd-numbered IDs.

The correct condition is:

```sql
where id % 2 != 0
```

## Common Incorrect Approach 3: Using Division Instead of Modulo

```sql
where id / 2 != 0
```

Division returns a quotient rather than a remainder.

It does not determine whether an integer is odd.

The modulo operator must be used.

## Common Incorrect Approach 4: Missing DESC

```sql
order by rating
```

The default sorting direction is ASC.

This sorts the movies from lowest to highest rating.

The problem requires descending order.

```sql
order by rating desc
```

## Common Incorrect Approach 5: Sorting by ID

```sql
order by id desc
```

This sorts movies according to their identifiers.

Movie IDs do not determine their ratings.

The sorting column must be rating.

## Common Incorrect Approach 6: Using NOT LIKE With Wildcards

```sql
where id % 2 != 0
and description not like '%boring%'
```

This excludes every description containing
the substring 'boring'.

For example:

- 'boring'
- 'very boring'
- 'not boring'

The problem only requires excluding descriptions
equal to 'boring'.

Using wildcards changes the filtering requirement.

## Common Incorrect Approach 7: Unnecessary GROUP BY

```sql
select *
from cinema
where id % 2 != 0
and description != 'boring'
group by rating
order by rating desc;
```

Different movies may have identical ratings.

Grouping by rating could incorrectly combine
different movies or cause a GROUP BY validation
error under strict SQL modes.

The problem does not require aggregation.

Every qualifying movie must remain an individual row.

## Common Incorrect Approach 8: Unnecessary DISTINCT

```sql
select distinct *
from cinema
where id % 2 != 0
and description != 'boring'
order by rating desc;
```

Since id is a primary key and all columns
are selected, every result row is already unique.

DISTINCT is unnecessary and may introduce
additional processing.

## Logical Query Execution Order

Although the query starts with SELECT, its logical
processing order is:

1. FROM: Access the Cinema table.
2. WHERE: Evaluate the odd-ID and description conditions.
3. SELECT: Retrieve all columns from qualifying rows.
4. ORDER BY: Sort the final result by rating.

The database optimizer may choose a different
physical execution strategy while preserving
the logical result.

## Complexity Analysis

Let:

- N = Total number of movies.
- K = Number of movies satisfying both conditions.

### Filtering

Assuming a full table scan, each movie is examined.

Modulo and numeric comparison require constant
work per row for fixed-width integer values.

Description comparison also has bounded cost
for bounded-length strings.

Filtering Time Complexity:

O(N)

### Sorting

After filtering, K movies remain.

Assuming comparison-based sorting:

O(K log K)

### Overall Time Complexity

O(N + K log K)

In the worst case, every movie qualifies:

K = N

Worst-case Time Complexity:

O(N log N)

### Auxiliary Space Complexity

Sorting may require additional memory or temporary
storage.

An in-memory sorting strategy may use O(K) space,
depending on the algorithm and database engine.

Filtering can generally be performed with constant
additional work per row.

These complexity estimates exclude output storage
and database-specific execution buffers.

Actual performance depends on indexes, available
memory, sorting strategy and the execution plan.

## Performance Considerations

### 1. Primary Key Index

The id column is a primary key.

However, the condition:

```sql
id % 2 != 0
```

does not generally describe one contiguous range
of primary key values.

Consequently, an ordinary B-tree index on id
may not support an efficient direct range lookup
for all odd-numbered IDs.

The optimizer may choose a full table scan.

### 2. Index on Rating

An index on rating may help the database retrieve
records in the required sorting order.

For example:

```sql
CREATE INDEX idx_cinema_rating
ON Cinema(rating);
```

Depending on the execution plan, the database may
scan the index in descending order and evaluate
the filtering conditions.

This can potentially avoid a separate sorting step.

However, retrieving all columns and applying other
filters may make a full table scan followed by
sorting more efficient.

An index does not guarantee better performance.

### 3. Generated Column for Odd IDs

If a large production database frequently filters
records based on ID parity, a generated column
could store whether an ID is odd.

```sql
ALTER TABLE Cinema
ADD COLUMN is_odd TINYINT
GENERATED ALWAYS AS (MOD(id, 2) <> 0) STORED;
```

A composite index could then be considered:

```sql
CREATE INDEX idx_cinema_odd_rating
ON Cinema(is_odd, rating);
```

The query could use:

```sql
select *
from Cinema
where is_odd = 1
and description != 'boring'
order by rating desc;
```

This may support indexed filtering and ordered retrieval.

However:

- A parity column has low cardinality.
- Index maintenance introduces additional write overhead.
- The generated column requires additional storage.
- Actual benefits depend on the workload and data.

Such schema modifications are unnecessary for LeetCode.

### 4. EXPLAIN

The execution plan can be inspected using:

```sql
explain
select *
from cinema
where id % 2 != 0
and description != 'boring'
order by rating desc;
```

EXPLAIN can help identify:

- Table scans.
- Index utilization.
- Estimated rows examined.
- Filtering strategies.
- Additional sorting operations.

In MySQL, the term "Using filesort" indicates that
an additional sorting operation is required.

It does not necessarily mean that sorting occurs
on disk.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Odd ID and non-boring description | Include |
| Odd ID and boring description | Exclude |
| Even ID and non-boring description | Exclude |
| Even ID and boring description | Exclude |
| Negative odd ID | Include if description qualifies |
| ID is zero | Exclude because zero is even |
| Every movie qualifies | Return all movies sorted |
| No movie qualifies | Empty result |
| Cinema table is empty | Empty result |
| Multiple movies have equal ratings | Include all qualifying movies |
| Rating is zero | Include if both conditions qualify |
| Rating is 10 | Include if both conditions qualify |
| Description is NULL | Exclude under original SQL logic |
| Description contains 'boring' but is not equal to it | Include if ID is odd |

## Interview Follow-up Questions

### 1. Why did you use the modulo operator?

The modulo operator calculates the remainder
after division.

An integer is odd when dividing it by two produces
a non-zero remainder.

Therefore, id % 2 != 0 identifies odd IDs.

### 2. What is the difference between MOD() and %?

Both calculate the remainder in MySQL.

For example:

```sql
MOD(7, 2)
```

and:

```sql
7 % 2
```

both return 1.

### 3. Can we use id % 2 = 1 instead?

Yes, when IDs are positive integers.

However, id % 2 != 0 is more general because
it also identifies negative odd integers.

### 4. Why did you use AND instead of OR?

Both conditions must be satisfied.

AND ensures that a movie has an odd ID and
a non-boring description.

OR would allow movies satisfying only one condition.

### 5. What is the difference between != and <>?

Both represent inequality in MySQL.

The <> operator is the standard SQL inequality operator.

### 6. Why is SELECT * appropriate here?

The problem requires every column in the Cinema table.

Therefore, SELECT * retrieves exactly the required data
under the given schema.

### 7. Is SELECT * recommended in production?

Not always.

Explicitly selecting the required columns is generally
preferred for maintainability and predictable output.

It can also avoid retrieving unnecessary data.

### 8. What is the default sorting order of ORDER BY?

Ascending order (ASC).

DESC must be explicitly specified when descending
order is required.

### 9. What happens if two movies have the same rating?

Both qualifying movies are included.

Their relative ordering is unspecified unless an
additional sorting column is provided.

For deterministic sorting:

```sql
order by rating desc, id asc
```

### 10. Why is GROUP BY unnecessary?

The problem does not require aggregation.

We only need to filter individual movie records
and sort the qualifying results.

### 11. Why is DISTINCT unnecessary?

The id column is the primary key.

Since all columns are selected, every returned
row is already unique.

### 12. Can we use NOT LIKE instead of !=?

A pattern without wildcards may produce equivalent
results for these values, subject to string comparison
and collation behavior.

However, != more directly expresses the requirement
of inequality.

Using NOT LIKE with wildcards would change
the filtering requirement.

### 13. What happens if description is NULL?

The expression:

```sql
description != 'boring'
```

evaluates to UNKNOWN.

WHERE does not retain rows whose condition
evaluates to UNKNOWN.

Therefore, the movie is excluded.

### 14. Does an index on id automatically optimize
the modulo condition?

No.

An ordinary B-tree index does not generally provide
a direct range lookup for odd-numbered values.

The optimizer may still choose a table or index scan.

### 15. Can we solve this problem without modulo?

Yes.

A bitwise AND operation can identify odd integers.

```sql
where (id & 1) = 1
```

However, modulo is usually easier to understand.

### 16. How would you retrieve only the top three
highest-rated qualifying movies?

```sql
select *
from cinema
where id % 2 != 0
and description != 'boring'
order by rating desc, id asc
limit 3;
```

LIMIT restricts the number of returned records.

The secondary ID ordering provides deterministic
selection when ratings are equal.

### 17. How would you calculate the average rating
of all qualifying movies?

```sql
select round(avg(rating), 2) as average_rating
from cinema
where id % 2 != 0
and description != 'boring';
```

AVG() calculates the average rating after filtering.

ROUND() rounds the result to two decimal places.

If no qualifying movies exist, AVG() returns NULL.

### 18. How would you count qualifying movies?

```sql
select count(*) as movie_count
from cinema
where id % 2 != 0
and description != 'boring';
```

COUNT(*) returns the number of rows satisfying
both conditions.

### 19. How would you find the highest-rated qualifying
movies, including all movies tied for first place?

```sql
select *
from cinema
where id % 2 != 0
and description != 'boring'
and rating = (
    select max(rating)
    from cinema
    where id % 2 != 0
    and description != 'boring'
);
```

Unlike LIMIT 1, this returns every qualifying
movie sharing the maximum rating.

### 20. How would you sort qualifying movies first
by description and then by rating?

```sql
select *
from cinema
where id % 2 != 0
and description != 'boring'
order by description asc, rating desc;
```

ORDER BY supports multiple sorting columns
with independent sorting directions.

## Key Takeaways

- The modulo operator returns the remainder of division.
- MOD() and % are equivalent in MySQL.
- A non-zero remainder after division by two identifies
  odd integers.
- The condition id % 2 != 0 also handles negative odd IDs.
- Bitwise AND provides another integer parity check.
- != and <> represent inequality.
- AND requires both conditions to be TRUE.
- OR requires at least one condition to be TRUE.
- WHERE filters individual records.
- ORDER BY sorts the final result.
- ASC is the default sorting direction.
- DESC sorts values in descending order.
- Multiple sorting columns can provide deterministic
  tie-breaking.
- SELECT * retrieves all columns.
- Explicit column selection is often preferable
  in production applications.
- Equality comparisons and substring matching are
  different operations.
- String comparisons can depend on collation.
- Ordinary comparisons involving NULL return UNKNOWN.
- DISTINCT is unnecessary when selected rows are
  already unique.
- GROUP BY is unnecessary when aggregation is not required.
- Modulo expressions may affect ordinary index utilization.
- Indexes can sometimes avoid additional sorting.
- EXPLAIN helps evaluate database execution strategies.
- SQL performance depends on the physical execution plan.
