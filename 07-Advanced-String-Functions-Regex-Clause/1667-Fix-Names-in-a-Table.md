# 1667. Fix Names in a Table

## Problem Link

[LeetCode - Fix Names in a Table](https://leetcode.com/problems/fix-names-in-a-table/)

**Difficulty:** Easy

**SQL Concepts:** String Manipulation, CONCAT(), UPPER(), LOWER(), LEFT(), RIGHT(), LENGTH(), CHAR_LENGTH(), SUBSTRING(), SUBSTR(), MID(), String Indexing, Data Cleaning, Data Standardization, Character Encoding, Unicode, Collation, ORDER BY, UPDATE

## Problem Understanding

We are given the following table:

### Users

| Column  | Data Type |
|---------|-----------|
| user_id | int       |
| name    | varchar   |

- user_id uniquely identifies each user.
- The name contains uppercase and lowercase letters.

We need to format every name such that:

- Its first character is uppercase.
- All subsequent characters are lowercase.

Return user_id and the formatted name.

The result must be ordered by user_id in ascending order.

## Intuition

Consider the name:

aMiT

The first character is:

a

The remaining characters are:

MiT

Convert the first character to uppercase:

A

Convert the remaining characters to lowercase:

mit

Combine both transformed strings:

A + mit = Amit

Therefore, the problem can be divided into three operations:

1. Extract and capitalize the first character.
2. Extract and lowercase the remaining characters.
3. Concatenate both results.

### Extracting the First Character

```sql
left(name, 1)
```

LEFT() extracts the specified number of characters
from the beginning of a string.

Convert the extracted character to uppercase:

```sql
upper(left(name, 1))
```

### Extracting the Remaining Characters

First calculate the length of the name:

```sql
length(name)
```

For a single-byte string containing N characters,
the remaining portion contains N - 1 characters.

```sql
right(name, length(name) - 1)
```

Convert those characters to lowercase:

```sql
lower(right(name, length(name) - 1))
```

### Combining Both Parts

```sql
concat(
    upper(left(name, 1)),
    lower(right(name, length(name) - 1))
)
```

This produces the required formatted name.

## Observations

- Every name can be processed independently.
- Only the first character must be uppercase.
- Every subsequent character must be lowercase.
- The original character order must remain unchanged.
- The user_id must remain unchanged.
- LEFT(name, 1) retrieves the first character.
- RIGHT(name, LENGTH(name) - 1) retrieves the remaining
  characters for single-byte alphabetic strings.
- UPPER() converts characters to uppercase.
- LOWER() converts characters to lowercase.
- CONCAT() combines multiple string expressions.
- SUBSTRING(name, 2) provides a simpler way to retrieve
  everything after the first character.
- MySQL string positions start from 1.
- LENGTH() measures bytes.
- CHAR_LENGTH() measures characters.
- LENGTH() and CHAR_LENGTH() can differ for Unicode strings.
- No JOIN is required.
- No GROUP BY is required.
- No subquery is required.
- No aggregate function is required.
- ORDER BY user_id ensures the required ordering.
- SELECT transforms the result without modifying stored data.

## Approach

1. Access the Users table.
2. Retrieve user_id.
3. Extract the first character of name using LEFT().
4. Convert the first character using UPPER().
5. Calculate the length of the name using LENGTH().
6. Extract the remaining characters using RIGHT().
7. Convert the remaining characters using LOWER().
8. Combine both transformed strings using CONCAT().
9. Assign the resulting expression the alias name.
10. Sort the records by user_id.

## Dry Run

### Custom Example: Users

| user_id | name  |
|---------|-------|
| 4       | nEHA  |
| 2       | RAHUL |
| 5       | x     |
| 1       | aMiT  |
| 3       | priya |
| 6       | Karan |

This example covers:

- Mixed-case names.
- Completely uppercase names.
- Completely lowercase names.
- Single-character names.
- Already formatted names.
- Unordered user IDs.

### Step 1: Extract the First Character

```sql
left(name, 1)
```

| user_id | name  | First Character |
|---------|-------|-----------------|
| 4       | nEHA  | n               |
| 2       | RAHUL | R               |
| 5       | x     | x               |
| 1       | aMiT  | a               |
| 3       | priya | p               |
| 6       | Karan | K               |

### Step 2: Convert the First Character to Uppercase

```sql
upper(left(name, 1))
```

| user_id | First Character | Uppercase |
|---------|-----------------|-----------|
| 4       | n               | N         |
| 2       | R               | R         |
| 5       | x               | X         |
| 1       | a               | A         |
| 3       | p               | P         |
| 6       | K               | K         |

### Step 3: Calculate the String Length

```sql
length(name)
```

All characters in this example occupy one byte.

| name  | LENGTH(name) | LENGTH(name) - 1 |
|-------|--------------|------------------|
| nEHA  | 4            | 3                |
| RAHUL | 5            | 4                |
| x     | 1            | 0                |
| aMiT  | 4            | 3                |
| priya | 5            | 4                |
| Karan | 5            | 4                |

### Step 4: Extract the Remaining Characters

```sql
right(name, length(name) - 1)
```

| name  | Remaining Characters |
|-------|----------------------|
| nEHA  | EHA                  |
| RAHUL | AHUL                 |
| x     | Empty string         |
| aMiT  | MiT                  |
| priya | riya                 |
| Karan | aran                 |

For the single-character name x:

LENGTH(name) - 1 = 0

RIGHT(name, 0) returns an empty string.

Therefore, the single-character name is handled correctly.

### Step 5: Convert Remaining Characters to Lowercase

```sql
lower(right(name, length(name) - 1))
```

| Original | Lowercase |
|----------|-----------|
| EHA      | eha       |
| AHUL     | ahul      |
| Empty    | Empty     |
| MiT      | mit       |
| riya     | riya      |
| aran     | aran      |

### Step 6: Apply CONCAT()

| user_id | First Part | Second Part | Formatted Name |
|---------|------------|-------------|----------------|
| 4       | N          | eha         | Neha           |
| 2       | R          | ahul        | Rahul          |
| 5       | X          | Empty       | X              |
| 1       | A          | mit         | Amit           |
| 3       | P          | riya        | Priya          |
| 6       | K          | aran        | Karan          |

### Step 7: Apply ORDER BY

```sql
order by user_id
```

### Final Output

| user_id | name  |
|---------|-------|
| 1       | Amit  |
| 2       | Rahul |
| 3       | Priya |
| 4       | Neha  |
| 5       | X     |
| 6       | Karan |

## Original SQL Solution

```sql
# Write your MySQL query statement below

select user_id,

-- Capitalize the first character and lowercase the rest
concat(
    upper(left(name,1)),
    lower(right(name, length(name)-1))
) as name

from users

-- Sort by user ID
order by user_id
```

The original SQL logic has been preserved.

The approach is correct for ordinary English alphabetic names.

The official table name is Users. Using exact
table-name capitalization is preferable on
case-sensitive MySQL installations.

For multibyte strings, CHAR_LENGTH() or SUBSTRING()
is preferable to LENGTH() for character extraction.

## Recommended SQL Solution

```sql
SELECT user_id,

       CONCAT(
           UPPER(LEFT(name, 1)),
           LOWER(SUBSTRING(name, 2))
       ) AS name

FROM Users
ORDER BY user_id;
```

### Improvements

- Removes unnecessary length calculation.
- Directly retrieves everything after the first character.
- Uses character-based string extraction.
- Avoids mixing byte lengths with character counts.
- Preserves the original transformation algorithm.
- Handles single-character names naturally.

## Important Concept 1: LEFT()

LEFT() retrieves a specified number of characters
from the beginning of a string.

### Syntax

```sql
left(string, number_of_characters)
```

### Examples

```sql
select left('Hello', 1);
-- H

select left('Hello', 3);
-- Hel

select left('Hello', 0);
-- Empty string
```

The original problem uses LEFT(name, 1)
to isolate the first character.

## Important Concept 2: RIGHT()

RIGHT() retrieves a specified number of characters
from the end of a string.

### Syntax

```sql
right(string, number_of_characters)
```

### Examples

```sql
select right('Hello', 1);
-- o

select right('Hello', 3);
-- llo

select right('Hello', 4);
-- ello
```

For a single-byte string of length N:

RIGHT(string, N - 1)

returns every character except the first.

## Important Concept 3: LENGTH()

LENGTH() returns the number of bytes
used to represent a string.

```sql
select length('Amit');
-- 4

select length('Hello');
-- 5
```

For ordinary ASCII text, every character occupies
one byte.

Therefore, byte length and character count are equal.

However, this equivalence does not hold for
every character encoding.

## Important Concept 4: CHAR_LENGTH()

CHAR_LENGTH() returns the number of characters
rather than the number of bytes.

```sql
select char_length('Amit');
-- 4
```

CHARACTER_LENGTH() is a synonym for CHAR_LENGTH().

### LENGTH() vs CHAR_LENGTH()

Assuming UTF-8 encoding:

| String | LENGTH() | CHAR_LENGTH() |
|--------|----------|---------------|
| Amit   | 4        | 4             |
| Hello  | 5        | 5             |
| Éric   | 5        | 4             |
| Café   | 5        | 4             |
| 你好   | 6        | 2             |

The distinction matters because LEFT() and RIGHT()
operate on characters for ordinary nonbinary strings.

### Potential Issue in the Original Approach

Consider:

ÉRIC

Under UTF-8:

LENGTH(name) = 5

CHAR_LENGTH(name) = 4

The original expression:

```sql
right(name, length(name) - 1)
```

becomes:

```sql
right('ÉRIC', 4)
```

This retrieves the entire string.

Assuming the appropriate Unicode case mapping,
the resulting formatted name becomes:

Ééric

instead of:

Éric

A character-based alternative avoids the issue:

```sql
right(name, char_length(name) - 1)
```

Or simply:

```sql
substring(name, 2)
```

This is a useful portability and internationalization
consideration.

## Important Concept 5: SUBSTRING()

SUBSTRING() extracts a portion of a string.

### Syntax

```sql
substring(string, start_position)
```

or:

```sql
substring(string, start_position, length)
```

MySQL string positions start from 1.

### Examples

```sql
select substring('Hello', 2);
-- ello

select substring('Hello', 2, 3);
-- ell

select substring('Hello', 1, 1);
-- H

select substring('Hello', -2);
-- lo
```

A negative starting position counts backward
from the end of the string.

The recommended solution uses:

```sql
substring(name, 2)
```

This returns everything starting at the second character.

There is no need to determine the total length first.

## Important Concept 6: SUBSTR() and MID()

In MySQL, SUBSTR() and MID() can be used
as synonyms for SUBSTRING().

```sql
select substr('Hello', 2);
-- ello

select mid('Hello', 2);
-- ello
```

SUBSTRING() is generally a readable choice
for expressing character extraction.

## Important Concept 7: UPPER()

UPPER() converts letters to uppercase according
to the applicable character-set mapping.

```sql
select upper('amit');
-- AMIT

select upper('aMiT');
-- AMIT
```

UCASE() is a MySQL synonym for UPPER().

In the original problem, UPPER() must be applied
only to the first character.

Applying UPPER() to the entire name would produce
an incorrectly formatted result.

## Important Concept 8: LOWER()

LOWER() converts letters to lowercase according
to the applicable character-set mapping.

```sql
select lower('RAHUL');
-- rahul

select lower('RaHuL');
-- rahul
```

LCASE() is a MySQL synonym for LOWER().

LOWER() is applied to every character following
the first character.

## Important Concept 9: CONCAT()

CONCAT() joins multiple string expressions.

### Syntax

```sql
concat(string1, string2, ...)
```

### Examples

```sql
select concat('A', 'mit');
-- Amit

select concat('Hello', ' ', 'World');
-- Hello World

select concat('X', '');
-- X
```

Unlike arithmetic addition, concatenation combines
string values without numerically adding them.

In MySQL, CONCAT() returns NULL if any argument is NULL.

```sql
select concat('Hello', null);
-- NULL
```

An empty string is not the same as NULL.

## Important Concept 10: CONCAT() vs CONCAT_WS()

CONCAT_WS() concatenates strings using a separator.

```sql
select concat_ws(' ', 'Amit', 'Kumar');
-- Amit Kumar
```

CONCAT_WS() skips NULL arguments after the separator.

```sql
select concat_ws('-', 'A', null, 'B');
-- A-B
```

The original problem does not require a separator.

Ordinary CONCAT() is sufficient.

## Important Concept 11: SELECT Transformation vs UPDATE

The original query uses SELECT.

It returns formatted names without changing
the values stored in Users.

Original stored value:

aMiT

Query output:

Amit

The stored value remains aMiT.

To permanently modify the table, use UPDATE.

```sql
update Users
set name = concat(
    upper(left(name, 1)),
    lower(substring(name, 2))
);
```

This is a hypothetical data-cleaning operation,
not the required LeetCode solution.

Before running such an UPDATE in production:

- Preview the affected records.
- Verify that the transformation is appropriate.
- Restrict the affected population when necessary.
- Use a transaction where supported.
- Preserve original values if required.
- Consider any uniqueness constraints.

## Alternative Approach 1: SUBSTRING() for Both Parts

```sql
select user_id,
       concat(
           upper(substring(name, 1, 1)),
           lower(substring(name, 2))
       ) as name
from Users
order by user_id;
```

This uses SUBSTRING() for both extraction operations.

The first expression retrieves exactly one character.

The second expression retrieves the remaining characters.

## Alternative Approach 2: RIGHT() With CHAR_LENGTH()

```sql
select user_id,
       concat(
           upper(left(name, 1)),
           lower(
               right(name, char_length(name) - 1)
           )
       ) as name
from Users
order by user_id;
```

This is the closest character-based alternative
to the original query.

It preserves the LEFT() and RIGHT() approach while
using the correct character count for multibyte text.

## Alternative Approach 3: SUBSTR()

```sql
select user_id,
       concat(
           upper(substr(name, 1, 1)),
           lower(substr(name, 2))
       ) as name
from Users
order by user_id;
```

SUBSTR() provides the same functionality
as SUBSTRING() in MySQL.

## Alternative Approach 4: INSERT() String Function

```sql
select user_id,
       insert(
           lower(name),
           1,
           1,
           upper(left(name, 1))
       ) as name
from Users
order by user_id;
```

### Intuition

First lowercase the entire string.

For example:

aMiT -> amit

Then replace its first character with the
uppercase version of the original first character.

amit -> Amit

The string INSERT() function is different from
the INSERT INTO statement.

Its general syntax is:

```sql
insert(string, position, length, replacement)
```

This replaces a portion of a string without
inserting a database record.

For the original English alphabetic inputs,
this approach produces the required result.

The CONCAT() and SUBSTRING() solution is
generally easier to understand.

## Alternative Approach 5: CTE

```sql
with name_parts as (
    select user_id,
           upper(left(name, 1)) as first_character,
           lower(substring(name, 2)) as remaining_name
    from Users
)
select user_id,
       concat(
           first_character,
           remaining_name
       ) as name
from name_parts
order by user_id;
```

The CTE separates extraction and transformation
from concatenation.

Although useful for demonstrating intermediate stages,
a CTE is unnecessary for this simple problem.

## Comparison of Approaches

| Approach | Main Advantage | Limitation |
|----------|----------------|------------|
| Original LEFT + RIGHT + LENGTH | Demonstrates multiple string functions | Mixes byte length with character extraction |
| LEFT + SUBSTRING | Simple and character-based | None material for this problem |
| SUBSTRING only | Consistent extraction function | Slightly more verbose first-part expression |
| RIGHT + CHAR_LENGTH | Preserves original algorithm | Explicit length calculation |
| INSERT() | Demonstrates string replacement | Less familiar syntax |
| CTE | Separates logical stages | Unnecessary query structure |

The recommended approach is LEFT() with SUBSTRING().

## Common Incorrect Approaches

### 1. Converting the Entire Name to Uppercase

```sql
select upper(name)
from Users;
```

For aMiT, this produces AMIT.

Only the first character should be uppercase.

### 2. Converting the Entire Name to Lowercase

```sql
select lower(name)
from Users;
```

For aMiT, this produces amit.

The first character must be uppercase.

### 3. Capitalizing the First Character Without Fixing the Rest

```sql
concat(upper(left(name, 1)), substring(name, 2))
```

For aMiT, this produces AMiT.

The remaining characters must also be converted.

### 4. Extracting the Entire Name With RIGHT()

```sql
concat(
    upper(left(name, 1)),
    lower(right(name, length(name)))
)
```

For aMiT, this produces Aamit.

The first character is included twice.

### 5. Starting SUBSTRING() at Position 1

```sql
concat(
    upper(left(name, 1)),
    lower(substring(name, 1))
)
```

This also duplicates the first character.

The remaining string must start at position 2.

### 6. Assuming SQL Strings Are Zero-Indexed

MySQL string positions begin at 1.

This differs from ordinary C++ string indexing.

### 7. Using the Addition Operator

```sql
upper(left(name, 1)) + lower(substring(name, 2))
```

In MySQL, + performs numeric addition rather
than ordinary string concatenation.

Use CONCAT().

### 8. Omitting the Output Alias

The formatted expression should use:

```sql
as name
```

Otherwise, the output column may have an
expression-derived name.

### 9. Omitting ORDER BY

The required output is ordered by user_id.

The primary key alone does not guarantee
result-set ordering.

### 10. Sorting by Name

```sql
order by name
```

This sorts the formatted names alphabetically.

The required ordering is by user_id instead.

### 11. Using UPDATE Instead of SELECT

UPDATE permanently modifies the underlying records.

The LeetCode problem requires a transformed result set.

### 12. Assuming LENGTH() Always Counts Characters

For multibyte strings, LENGTH() counts bytes.

Use CHAR_LENGTH() when the number of characters
is required.

## Logical Query Execution Order

The original query conceptually performs:

1. FROM: Access Users.
2. SELECT: Retrieve user_id and evaluate the string expression.
3. LEFT(): Extract the first character.
4. UPPER(): Capitalize the first character.
5. LENGTH() and RIGHT(): Extract the remaining characters.
6. LOWER(): Lowercase the remaining characters.
7. CONCAT(): Combine the transformed parts.
8. Alias assignment: Name the expression name.
9. ORDER BY: Sort the output by user_id.

The database may evaluate independent expressions
in a different physical order.

## Mathematical Proof of Correctness

Let a nonempty input string be:

S = c1 c2 c3 ... cn

Where each ci represents a character.

The required output is:

T = UPPER(c1) + LOWER(c2 c3 ... cn)

Here, + denotes conceptual string concatenation.

### First Part

LEFT(S, 1) retrieves c1.

UPPER(LEFT(S, 1)) produces the uppercase
version of the first character.

### Second Part

For single-byte alphabetic input:

LENGTH(S) = n

RIGHT(S, n - 1) retrieves:

c2 c3 ... cn

LOWER() converts the remaining characters
to lowercase.

The recommended SUBSTRING(S, 2) expression
retrieves the same suffix directly.

### Concatenation

CONCAT() joins the uppercase first character
with the lowercase suffix.

Therefore:

- The first character is uppercase.
- All remaining characters are lowercase.
- Character order is preserved for the intended
  alphabetic input.

The query performs this transformation independently
for every user.

ORDER BY user_id provides the required ordering.

Hence, the solution satisfies the intended requirement.

## Complexity Analysis

Let:

- N = Number of users.
- L_i = Length of the ith user's name.
- T = Total number of characters across all names.
- L = Maximum name length.

### String Transformation

For each name:

- Extract the first character.
- Retrieve the remaining characters.
- Convert the remaining characters to lowercase.
- Construct the resulting string.

The processing cost is proportional to
the name's length.

Total transformation time:

O(T)

Using the maximum name length:

O(N * L)

The original LENGTH() calculation may be cheap
depending on how the database represents strings.

Removing it simplifies the expression but does
not change the asymptotic transformation complexity.

### Sorting

If a separate comparison-based sort is necessary:

O(N log N)

Since user_id is the primary key, the database
may obtain the required ordering through indexed access.

### Overall Complexity

With a separate sort:

O(T + N log N)

With an appropriate ordered scan:

Approximately O(N + T)

These are illustrative execution models.

Actual behavior depends on the database optimizer.

### Space Complexity

Temporary string storage per processed name:

O(L)

Complete output storage:

O(N + T)

Database sorting or intermediate materialization
may require additional memory.

## Performance Considerations

### 1. Primary-Key Ordering

The existing primary key is:

```sql
primary key (user_id)
```

This index may support retrieving records in
the required user_id order.

An additional identical index is unnecessary.

### 2. Avoid Unnecessary String Operations

Prefer:

```sql
lower(substring(name, 2))
```

over:

```sql
lower(right(name, length(name) - 1))
```

when the suffix is simply everything after
the first character.

### 3. Functions in SELECT vs WHERE

Applying a function in SELECT transforms
the displayed value.

Applying a function to an indexed column
inside WHERE may affect index utilization.

For example:

```sql
where lower(name) = 'amit'
```

may be less suitable for ordinary index access
than a direct equality predicate, depending on
collation and available indexes.

The original query applies its string functions
only to the selected output.

### 4. Avoid Unnecessary GROUP BY and DISTINCT

Every input record must produce one output record.

Additional deduplication or grouping
is not required.

### 5. Inspect the Execution Plan

```sql
explain
select user_id,
       concat(
           upper(left(name, 1)),
           lower(substring(name, 2))
       ) as name
from Users
order by user_id;
```

EXPLAIN can help determine whether the primary-key
ordering is used or an additional sort is required.

No additional schema modifications are needed
for LeetCode.

## Edge Cases

| Input | Expected Output |
|-------|-----------------|
| aMiT | Amit |
| RAHUL | Rahul |
| priya | Priya |
| Karan | Karan |
| x | X |
| A | A |
| aBcDeF | Abcdef |
| Empty string, if permitted | Empty string with SUBSTRING approach |
| NULL, if permitted | NULL with ordinary CONCAT |
| Multibyte name | Prefer character-based extraction |
| Multiple users share a name | Preserve every user record |
| Unordered user IDs | Sort by user_id |
| Empty Users table | Empty result |

Names containing punctuation, spaces or multiple words
require additional business decisions in real applications.

They are not part of the intended alphabetic-name problem.

## Connection With DSA and Competitive Programming

This is a basic string-manipulation problem.

The same algorithm can be implemented by:

1. Converting the first character to uppercase.
2. Iterating through all subsequent characters.
3. Converting them to lowercase.

## C++ Equivalent

```cpp
#include <bits/stdc++.h>
using namespace std;

string fixName(string name) {

    // Handle an empty string safely
    if (name.empty()) {
        return name;
    }

    // Capitalize the first character
    name[0] = static_cast<char>(
        toupper(static_cast<unsigned char>(name[0]))
    );

    // Lowercase every remaining character
    for (size_t i = 1; i < name.size(); i++) {

        name[i] = static_cast<char>(
            tolower(static_cast<unsigned char>(name[i]))
        );
    }

    return name;
}
```

This implementation assumes ordinary single-byte
English alphabetic input.

It is not a Unicode-aware case-conversion algorithm.

### Why Cast to unsigned char?

The standard C++ character-conversion functions
require an argument representable as unsigned char
or the special EOF value.

Passing a negative signed char directly can produce
undefined behavior.

Casting to unsigned char avoids that issue.

### Dry Run

Input:

aMiT

| Index | Original | Operation | Result |
|-------|----------|-----------|--------|
| 0     | a        | toupper() | A      |
| 1     | M        | tolower() | m      |
| 2     | i        | tolower() | i      |
| 3     | T        | tolower() | t      |

Final string:

Amit

### Complexity

For a string of length L:

Time Complexity: O(L)

Auxiliary working space: O(1)

The function receives the string by value,
so creating its input copy may require O(L) storage.

## SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| LEFT(name, 1) | name[0] |
| RIGHT(name, n - 1) | name.substr(1) |
| SUBSTRING(name, 2) | name.substr(1) |
| LENGTH(name) | name.size() in bytes |
| UPPER() | toupper() for individual characters |
| LOWER() | tolower() for individual characters |
| CONCAT() | String concatenation using + |
| ORDER BY user_id | std::sort() by user ID |
| Empty string | name.empty() |

SQL uses one-based character positions.

C++ std::string uses zero-based byte positions.

This distinction matters especially for UTF-8 strings.

## Important DBMS Concept: Character Sets

A character set defines the characters that can
be represented and their encoding.

Examples include:

- ASCII
- Latin-1
- Unicode encodings
- UTF-8

MySQL's utf8mb4 character set supports the
full range of Unicode code points.

A Unicode character may require multiple bytes
when stored using UTF-8.

This explains why LENGTH() and CHAR_LENGTH()
can return different values.

## Important DBMS Concept: Collation

A collation defines how character strings
are compared and ordered.

It can affect:

- Case-sensitive comparisons.
- Case-insensitive comparisons.
- Accent-sensitive comparisons.
- Accent-insensitive comparisons.
- Alphabetical ordering.
- Equality conditions.
- Unique index behavior.

Character encoding determines representation.

Collation determines comparison and ordering semantics.

These are related but distinct concepts.

## Important Concept: Idempotency

A transformation is idempotent if applying
it multiple times produces the same result
as applying it once.

For the intended alphabetic-name transformation:

f(aMiT) = Amit

f(Amit) = Amit

Therefore:

f(f(name)) = f(name)

Repeated formatting does not continue changing
an already formatted English alphabetic name.

Idempotent transformations are useful in:

- Data-cleaning pipelines.
- ETL jobs.
- Database migrations.
- Import workflows.
- Data normalization.

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

String extraction, case conversion and concatenation.

### 2. Why did you use LEFT(name, 1)?

It retrieves the first character of the name.

### 3. Why subtract one from LENGTH(name)?

The remaining suffix contains every character
except the first for single-byte input.

### 4. What does RIGHT(name, 0) return?

An empty string.

This handles single-character names.

### 5. Can SUBSTRING() replace RIGHT()?

Yes.

```sql
substring(name, 2)
```

directly retrieves everything after the first character.

### 6. What is the difference between LENGTH() and CHAR_LENGTH()?

LENGTH() counts bytes.

CHAR_LENGTH() counts characters.

### 7. When are LENGTH() and CHAR_LENGTH() equal?

When every character in the string occupies
exactly one byte.

ASCII text is a common example.

### 8. Which function is preferable for Unicode character counting?

CHAR_LENGTH().

For retrieving a suffix, SUBSTRING() may eliminate
the need to count characters entirely.

### 9. What is the difference between LEFT() and RIGHT()?

LEFT() extracts characters from the beginning.

RIGHT() extracts characters from the end.

### 10. Is SQL string indexing zero-based?

No.

MySQL SUBSTRING() uses one-based positions.

### 11. What does SUBSTRING(name, 2) return for a single-character name?

An empty string.

### 12. What happens if a negative SUBSTRING position is supplied?

MySQL counts the starting position backward
from the end of the string.

### 13. Are SUBSTR() and SUBSTRING() different in MySQL?

SUBSTR() is a synonym for SUBSTRING().

### 14. What does UPPER() do?

Converts characters to uppercase using the
applicable character-set mapping.

### 15. What does LOWER() do?

Converts characters to lowercase.

### 16. What is CONCAT()?

A function that combines multiple string expressions.

### 17. What happens if CONCAT() receives NULL?

In MySQL, the result is NULL.

### 18. Is an empty string equivalent to NULL?

No.

An empty string contains zero characters.

NULL represents a missing or unknown value.

### 19. What is the difference between CONCAT() and CONCAT_WS()?

CONCAT() joins its arguments directly.

CONCAT_WS() inserts a specified separator
and skips NULL arguments after the separator.

### 20. Does the original query modify the database?

No.

It returns transformed values through SELECT.

### 21. How would you permanently format the stored names?

Use an UPDATE statement after validating
the affected records.

### 22. Why is GROUP BY unnecessary?

The transformation operates independently on each row.

No group-level aggregation is required.

### 23. Why is DISTINCT unnecessary?

user_id uniquely identifies every user.

Different users may legitimately share the same name.

### 24. Why is ORDER BY required despite user_id being a primary key?

SQL does not guarantee output ordering
without ORDER BY.

### 25. How would you retrieve names containing more than five characters?

```sql
select user_id, name
from Users
where char_length(name) > 5;
```

### 26. How would you retrieve the first three characters?

```sql
select left(name, 3)
from Users;
```

### 27. How would you retrieve the last three characters?

```sql
select right(name, 3)
from Users;
```

### 28. How would you reverse every name?

```sql
select user_id,
       reverse(name) as reversed_name
from Users;
```

### 29. How would you remove leading and trailing spaces?

```sql
select user_id,
       trim(name) as cleaned_name
from Users;
```

LTRIM() removes leading spaces.

RTRIM() removes trailing spaces.

### 30. How would you replace every occurrence of a character?

```sql
select replace(name, 'a', 'o')
from Users;
```

REPLACE() performs substring replacement.

### 31. How would you find the position of a substring?

```sql
select locate('mit', 'Amit');
-- 2
```

LOCATE() returns the first matching position,
or zero when no match exists.

### 32. How would you find duplicate names ignoring letter case?

```sql
select lower(name) as normalized_name,
       count(*) as frequency
from Users
group by lower(name)
having count(*) > 1;
```

The exact equivalence rules also depend on
the applicable collation.

### 33. How would you extract the first word from a full name?

Assuming words are separated by spaces:

```sql
select substring_index(trim(name), ' ', 1)
from Users;
```

This is a simplistic parsing approach and
does not represent every naming convention.

### 34. How would you handle NULL names without returning NULL?

If the business requirement defines missing
names as empty strings:

```sql
select user_id,
       concat(
           upper(left(coalesce(name, ''), 1)),
           lower(substring(coalesce(name, ''), 2))
       ) as name
from Users;
```

Do not replace missing values without a
defined business rule.

### 35. Is the formatting operation idempotent?

Yes, for the intended English alphabetic inputs.

Applying it to an already formatted name
preserves that formatting.

### 36. Can MySQL use INITCAP() to solve this problem?

MySQL does not provide a standard built-in INITCAP()
function like some other database systems.

Moreover, INITCAP-style functions often capitalize
every word rather than only the first character
of the complete string.

### 37. Is name capitalization the same as data normalization in DBMS?

Not in the relational-normalization sense.

Formatting names is data standardization.

Relational normalization concerns dependency
structures, redundancy and update anomalies.

### 38. Should real applications automatically lowercase every character after the first?

Not necessarily.

Real names may contain intentional capitalization,
multiple words, punctuation and language-specific rules.

The original problem defines a simplified formatting
requirement that is not universally appropriate.

### 39. What is the complexity of formatting all names?

The transformation requires work proportional
to the total amount of string data.

A separate sort may add O(N log N) processing.

### 40. How would you optimize name searches in a production database?

Possible techniques include:

- Choosing an appropriate collation.
- Maintaining a dedicated normalized search field.
- Indexing the normalized search field.
- Using functional indexes where appropriate.
- Preserving original display names.
- Measuring performance using execution plans.

## Advanced Extension: String Cleaning Pipeline

Suppose a modified problem allows names containing
unwanted leading and trailing spaces.

We can first trim the string and then format it.

```sql
with cleaned_users as (
    select user_id,
           trim(name) as cleaned_name
    from Users
)
select user_id,
       concat(
           upper(left(cleaned_name, 1)),
           lower(substring(cleaned_name, 2))
       ) as name
from cleaned_users
order by user_id;
```

Example:

Input:

'  aMiT  '

After TRIM():

'aMiT'

After formatting:

'Amit'

This is an extension rather than a requirement
of the original problem.

## Advanced Extension: Preview Changed Records

Suppose a data-cleaning team wants to inspect
only records that would change.

```sql
with formatted_users as (
    select user_id,
           name as original_name,
           concat(
               upper(left(name, 1)),
               lower(substring(name, 2))
           ) as formatted_name
    from Users
)
select user_id,
       original_name,
       formatted_name
from formatted_users
where cast(original_name as binary)
   <> cast(formatted_name as binary);
```

Binary comparison is used here to detect
actual byte-level differences.

Under a case-insensitive collation, a regular
comparison might consider aMiT and Amit equal.

This example assumes non-NULL names for detecting
changes between existing and formatted values.

The query allows validation before a permanent UPDATE.

## Production Application: User Profile Data Cleaning

This section is hypothetical and is not part
of the original LeetCode solution.

A production application may receive user names
from:

- Registration forms.
- Imported spreadsheets.
- External APIs.
- Legacy databases.
- Third-party identity systems.

Inconsistent capitalization may affect:

- User-interface appearance.
- Search behavior.
- Duplicate detection.
- Report consistency.

However, a person's name is not simply an
arbitrary string requiring forced capitalization.

Consider:

| Original Name | Simplified LeetCode Transformation |
|---------------|------------------------------------|
| McDonald | Mcdonald |
| O'Connor | O'connor |
| Mary Jane | Mary jane |
| van Gogh | Van gogh |

The simplified transformation can destroy
intentional formatting.

### Recommended Production Design

Preserve the user's original preferred display name.

If case-insensitive searching is required, maintain
a separate normalized representation.

For example:

```sql
create table UserProfiles (
    user_id bigint primary key,

    display_name varchar(200) not null,

    search_name varchar(200)
        generated always as (
            lower(trim(display_name))
        ) stored,

    index idx_search_name (search_name)
);
```

Here:

- display_name preserves the user-provided spelling.
- search_name supports simplified search matching.
- The index may improve normalized name lookups.

The actual normalization strategy should account
for language, character encoding, collation and
the application's matching requirements.

Different users may have identical names,
so the normalized search field should not
automatically be declared unique.

## Relationship With Previous Problems

### 610. Triangle Judgement

Used conditional expressions to transform
input data into a derived output column.

The current problem performs transformation
using string functions.

### 626. Exchange Seats

Used arithmetic expressions to transform
seat IDs without modifying stored records.

The current problem transforms textual values
without changing the underlying table.

### 1341. Movie Rating

Used lexicographical ordering of names and titles.

The current problem introduces character case
conversion and its relationship with collation.

### 585. Investments in 2016

Used ROUND() to standardize numerical output.

The current problem standardizes textual output.

Both apply scalar functions to generate
the required result format.

### 185. Department Top Three Salaries

Used group-aware window transformations.

The current problem demonstrates row-level
transformations without grouping or window functions.

## Key Takeaways

- LEFT() extracts characters from the beginning.
- RIGHT() extracts characters from the end.
- SUBSTRING() extracts a specified string portion.
- MySQL string positions begin at one.
- SUBSTRING(name, 2) retrieves the suffix directly.
- LENGTH() measures bytes.
- CHAR_LENGTH() measures characters.
- Byte length and character count may differ.
- UPPER() converts characters to uppercase.
- LOWER() converts characters to lowercase.
- CONCAT() combines string expressions.
- CONCAT() returns NULL if an argument is NULL.
- Empty strings are different from NULL.
- CONCAT_WS() supports separator-based concatenation.
- SELECT transformations do not modify stored data.
- UPDATE permanently changes stored records.
- Character sets determine representation.
- Collations determine comparison and ordering.
- Binary comparisons can detect case-only differences.
- String transformations can be idempotent.
- Data standardization differs from relational normalization.
- Primary-key ordering may reduce sorting overhead.
- SQL string functions have direct DSA equivalents.
- Production systems should preserve intentional
  capitalization in people's names.
- Normalized search fields can be maintained separately
  from original display values.

## References

- [LeetCode Problem](https://leetcode.com/problems/fix-names-in-a-table/)
- [MySQL String Functions](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html)
- [MySQL Character Sets and Collations](https://dev.mysql.com/doc/refman/8.4/en/charset.html)
