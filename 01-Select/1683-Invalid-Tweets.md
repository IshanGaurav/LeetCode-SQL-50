# 1683. Invalid Tweets

## Problem Link

[LeetCode - Invalid Tweets](https://leetcode.com/problems/invalid-tweets/)

**Difficulty:** Easy

**SQL Concepts:** SELECT, WHERE, LENGTH(), CHAR_LENGTH(), String Functions, Conditional Filtering

## Problem Understanding

Given a Tweets table containing tweet_id and content,
retrieve the IDs of all invalid tweets.

A tweet is considered invalid when its content contains
more than 15 characters.

Only the tweet_id column is required in the output.

## Intuition

We need to determine the length of each tweet's content
and compare it with the maximum allowed length.

Instead of manually counting characters, we can use
the built-in MySQL LENGTH() function.

The WHERE clause filters tweets whose content length
is strictly greater than 15.

## Observations

- LENGTH(content) calculates the length in bytes.
- The problem restricts content to alphanumeric
  characters, spaces and exclamation marks.
- For the permitted ASCII characters, byte length
  and character length are equal.
- A tweet containing exactly 15 characters is valid.
- A tweet containing more than 15 characters is invalid.
- Spaces and punctuation also contribute to the length.
- Only tweet_id is required in the output.
- Since tweet_id is a primary key, DISTINCT is unnecessary.
- The result can be returned in any order.
- No JOIN, GROUP BY or subquery is required.

## Approach

1. Retrieve tweet_id using SELECT.
2. Access the Tweets table using FROM.
3. Calculate the length of content using LENGTH().
4. Use WHERE to filter tweets whose length exceeds 15.
5. Return the IDs of all invalid tweets.

## Dry Run

### Example Input: Tweets

| tweet_id | content                           |
|----------|-----------------------------------|
| 1        | Let us Code                       |
| 2        | More than fifteen chars are here! |

### Step 1: Calculate Content Length

| tweet_id | LENGTH(content) |
|----------|-----------------|
| 1        | 11              |
| 2        | 33              |

### Step 2: Evaluate the WHERE Condition

| tweet_id | Length | Length > 15 | Status  |
|----------|--------|-------------|---------|
| 1        | 11     | FALSE       | Valid   |
| 2        | 33     | TRUE        | Invalid |

Only tweet 2 satisfies the condition.

### Final Output

| tweet_id |
|----------|
| 2        |

## SQL Solution

```sql
-- Retrieve the IDs of tweets
select tweet_id
from tweets

-- Filter tweets whose content exceeds 15 characters
where length(content) > 15
```

## Important Concept 1: LENGTH()

The MySQL LENGTH() function returns the number of bytes
used by a string.

### Syntax

```sql
LENGTH(string)
```

### Examples

```sql
SELECT LENGTH('Hello');
-- Output: 5

SELECT LENGTH('Hello World');
-- Output: 11

SELECT LENGTH('');
-- Output: 0

SELECT LENGTH(NULL);
-- Output: NULL
```

Spaces and punctuation are included when calculating
the length.

## Important Concept 2: LENGTH() vs CHAR_LENGTH()

MySQL provides multiple functions for calculating
string length.

| Function | Description |
|----------|-------------|
| LENGTH() | Returns the number of bytes |
| CHAR_LENGTH() | Returns the number of characters |
| CHARACTER_LENGTH() | Synonym for CHAR_LENGTH() |
| OCTET_LENGTH() | Synonym for LENGTH() |

For ASCII strings, LENGTH() and CHAR_LENGTH()
generally return the same result.

However, when working with multibyte characters,
their results may differ.

### Example: ASCII Characters

```sql
SELECT LENGTH('Hello');
-- Output: 5

SELECT CHAR_LENGTH('Hello');
-- Output: 5
```

### Example: Multibyte Characters

Assuming UTF-8 encoding:

```sql
SELECT LENGTH('café');
-- Output: 5

SELECT CHAR_LENGTH('café');
-- Output: 4
```

The character é occupies two bytes in UTF-8,
but represents one character.

Therefore, CHAR_LENGTH() is generally more appropriate
when a requirement specifically concerns the number
of characters rather than storage size.

## Alternative Approach

Using CHAR_LENGTH():

```sql
select tweet_id
from tweets
where char_length(content) > 15;
```

Both approaches produce the correct result under
the constraints of this problem.

CHAR_LENGTH() more directly expresses the requirement
of counting characters and handles multibyte text.

## Common Incorrect Approach

```sql
select tweet_id
from tweets
where length(content) >= 15;
```

This query incorrectly includes tweets containing
exactly 15 characters.

The problem requires the length to be strictly
greater than 15.

Therefore, > must be used instead of >=.

## Logical Query Execution Order

1. FROM: Access the Tweets table.
2. WHERE: Evaluate LENGTH(content) > 15.
3. SELECT: Retrieve tweet_id from the matching rows.

The database optimizer may choose a different physical
execution strategy while preserving the same result.

## Complexity Analysis

Let:

- N = Total number of tweets.
- L = Maximum content length.
- S = Total length of all tweet contents.

Assuming a full table scan:

- Row processing: O(N)
- If length calculation requires scanning each string:
  O(S), or O(N * L) as an upper bound.
- If byte length is available from stored string metadata:
  O(N) row processing may be sufficient.

Auxiliary Space Complexity: O(1), excluding output
storage and database execution buffers.

Actual performance depends on string representation,
indexing, storage engine and the query execution plan.

## Performance Considerations

Applying LENGTH() to a column inside WHERE generally
prevents an ordinary index on that column from being
used directly for an efficient range lookup.

For a large database where filtering by tweet length
is a frequent operation, possible optimizations include:

- A generated column storing the content length.
- An index on the generated column.
- A functional index, where supported.

Such optimizations are unnecessary for this problem.

## Edge Cases

| Content Length | Expected Result |
|----------------|-----------------|
| 0              | Excluded        |
| 1              | Excluded        |
| 14             | Excluded        |
| 15             | Excluded        |
| 16             | Included        |
| 100            | Included        |
| NULL           | Excluded        |

Additional cases:

- All tweets are valid: empty result.
- All tweets are invalid: return all tweet IDs.
- Empty Tweets table: empty result.
- Content containing spaces: spaces contribute to length.
- Content containing punctuation: punctuation contributes
  to length.

## Key Takeaways

- LENGTH() returns the byte length of a string in MySQL.
- CHAR_LENGTH() returns the number of characters.
- CHARACTER_LENGTH() is a synonym for CHAR_LENGTH().
- OCTET_LENGTH() is a synonym for LENGTH().
- SQL functions can be used inside the WHERE clause.
- > excludes the boundary value.
- >= includes the boundary value.
- LENGTH(NULL) returns NULL.
- WHERE retains only rows whose condition is TRUE.
- Applying functions to indexed columns may affect
  index utilization.
- Always distinguish character length from byte length
  when working with Unicode strings.
