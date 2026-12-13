# 1527. Patients With a Condition

## Problem Link

[LeetCode - Patients With a Condition](https://leetcode.com/problems/patients-with-a-condition/)

**Difficulty:** Easy

**SQL Concepts:** LIKE, NOT LIKE, Wildcards, Pattern Matching, Prefix Matching, Substring Matching, OR, REGEXP, REGEXP_LIKE(), Regular Expressions, Anchors, Word Boundaries, LOCATE(), INSTR(), CONCAT(), NULL Handling, Three-Valued Logic, Collation, Case Sensitivity, Sargability, Database Normalization, Many-to-Many Relationships, Query Optimization

## Problem Understanding

We are given the following table:

### Patients

| Column       | Data Type |
|--------------|-----------|
| patient_id   | int       |
| patient_name | varchar   |
| conditions   | varchar   |

- patient_id is the primary key.
- Each record represents a patient.
- The conditions column stores space-separated medical condition codes.
- A patient may have no condition codes or multiple condition codes.

For this problem, Type I Diabetes is represented by any condition code beginning with the prefix DIAB1.

We need to retrieve:

- patient_id
- patient_name
- conditions

Only patients having at least one qualifying condition code should appear in the result.

The result may be returned in any order.

## Intuition

The important observation is that DIAB1 must appear at the beginning of a condition code, not simply anywhere inside the conditions string.

Consider the following examples:

| conditions | Qualifies? |
|------------|------------|
| DIAB100 | Yes |
| DIAB100 MYOP | Yes |
| ACNE DIAB100 | Yes |
| COUGH DIAB123 FEVER | Yes |
| ACDIAB100 | No |
| ACNE ACDIAB100 | No |
| DIAB201 | No |

A qualifying condition can appear in two possible positions.

### Case 1: At the Beginning of the String

Example:

DIAB100 MYOP

The complete conditions string starts with DIAB1.

We can identify this using:

```sql
conditions like 'DIAB1%'
```

The percentage wildcard matches zero or more subsequent characters.

Therefore, this condition matches:

- DIAB1
- DIAB100
- DIAB123
- DIAB100 MYOP

### Case 2: After Another Condition

Example:

ACNE DIAB100

The qualifying code does not appear at the beginning of the complete string.

However, it appears immediately after a space.

Since condition codes are separated by spaces, we can identify this case using:

```sql
conditions like '% DIAB1%'
```

The first percentage wildcard matches everything preceding the space.

The literal space identifies the beginning of another condition code.

The second percentage wildcard matches everything following DIAB1.

### Combining Both Cases

A patient qualifies if either case is satisfied.

Therefore, use OR:

```sql
where conditions like 'DIAB1%'
or conditions like '% DIAB1%'
```

This correctly identifies qualifying codes appearing at the beginning, middle or end of the conditions string.

## Observations

- DIAB1 is a prefix, not necessarily a complete condition code.
- Condition codes are separated by spaces.
- A qualifying code can appear anywhere within the condition list.
- The first condition code has no preceding separator.
- Subsequent condition codes have a preceding space.
- Two LIKE patterns cover both possible positions.
- OR is required because either pattern is sufficient.
- LIKE '%DIAB1%' is too broad.
- LIKE 'DIAB1%' alone misses qualifying codes appearing later.
- LIKE '% DIAB1%' alone misses qualifying codes at the beginning.
- The space inside the second pattern is significant.
- The percentage wildcard matches zero or more characters.
- A qualifying code does not need to contain additional characters after DIAB1.
- Multiple qualifying codes in the same row do not produce duplicate result rows.
- Empty condition strings do not match either pattern.
- SELECT * is valid because all table columns are requested.
- No JOIN is required.
- No GROUP BY is required.
- No aggregate function is required.
- No subquery is required.
- No ORDER BY is required.
- REGEXP provides another way to express the same condition.
- Case sensitivity depends on the applicable MySQL collation.

## Approach

1. Access the Patients table.
2. Check whether conditions begins with DIAB1.
3. Check whether conditions contains a space followed by DIAB1.
4. Combine both predicates using OR.
5. Return every patient satisfying at least one predicate.
6. Preserve all original patient attributes.

## Dry Run

### Custom Example: Patients

| patient_id | patient_name | conditions |
|------------|--------------|------------|
| 1 | Amit | COUGH FEVER |
| 2 | Rahul | DIAB100 MYOP |
| 3 | Priya | ACNE DIAB123 |
| 4 | Neha | ACDIAB100 |
| 5 | Karan | ACNE ACDIAB123 |
| 6 | Riya | DIAB201 |
| 7 | Arjun | COUGH DIAB1 FEVER |
| 8 | Sneha | |
| 9 | Raj | DIAB1 |
| 10 | Anjali | DIAB100 DIAB123 |

This example covers:

- Qualifying codes at different positions.
- Incorrect substring matches.
- Empty condition strings.
- Multiple qualifying codes.
- Exact DIAB1 codes.

### Step 1: Evaluate the First Pattern

```sql
conditions like 'DIAB1%'
```

| patient_id | conditions | Matches? |
|------------|------------|----------|
| 1 | COUGH FEVER | No |
| 2 | DIAB100 MYOP | Yes |
| 3 | ACNE DIAB123 | No |
| 4 | ACDIAB100 | No |
| 5 | ACNE ACDIAB123 | No |
| 6 | DIAB201 | No |
| 7 | COUGH DIAB1 FEVER | No |
| 8 | Empty | No |
| 9 | DIAB1 | Yes |
| 10 | DIAB100 DIAB123 | Yes |

Matching patient IDs:

2, 9, 10

### Step 2: Evaluate the Second Pattern

```sql
conditions like '% DIAB1%'
```

| patient_id | conditions | Matches? |
|------------|------------|----------|
| 1 | COUGH FEVER | No |
| 2 | DIAB100 MYOP | No |
| 3 | ACNE DIAB123 | Yes |
| 4 | ACDIAB100 | No |
| 5 | ACNE ACDIAB123 | No |
| 6 | DIAB201 | No |
| 7 | COUGH DIAB1 FEVER | Yes |
| 8 | Empty | No |
| 9 | DIAB1 | No |
| 10 | DIAB100 DIAB123 | Yes |

Matching patient IDs:

3, 7, 10

### Step 3: Combine Both Conditions Using OR

| patient_id | First Pattern | Second Pattern | Include? |
|------------|---------------|----------------|----------|
| 1 | False | False | No |
| 2 | True | False | Yes |
| 3 | False | True | Yes |
| 4 | False | False | No |
| 5 | False | False | No |
| 6 | False | False | No |
| 7 | False | True | Yes |
| 8 | False | False | No |
| 9 | True | False | Yes |
| 10 | True | True | Yes |

Notice that patient 10 satisfies both conditions.

However, the row appears only once because OR is a logical predicate, not a set-combination operation.

### Final Output

| patient_id | patient_name | conditions |
|------------|--------------|------------|
| 2 | Rahul | DIAB100 MYOP |
| 3 | Priya | ACNE DIAB123 |
| 7 | Arjun | COUGH DIAB1 FEVER |
| 9 | Raj | DIAB1 |
| 10 | Anjali | DIAB100 DIAB123 |

## Original SQL Solution

```sql
# Write your MySQL query statement below

-- Retrieve all patient attributes
select *
from patients

-- Match a qualifying code at the beginning
where conditions like 'DIAB1%'

-- Match a qualifying code after a space
or conditions like '% DIAB1%'
```

The original SQL logic has been preserved.

No logical correction is required.

The official table name is Patients.

Using its exact capitalization is preferable on case-sensitive MySQL installations.

## Formatted SQL Solution

```sql
SELECT patient_id,
       patient_name,
       conditions
FROM Patients
WHERE conditions LIKE 'DIAB1%'
   OR conditions LIKE '% DIAB1%';
```

The explicit column list improves clarity and prevents unintended columns from appearing if the table schema changes.

For the original problem schema, SELECT * produces the same result.

## Important Concept 1: LIKE Operator

LIKE performs pattern matching on string values.

General syntax:

```sql
SELECT column_name
FROM TableName
WHERE column_name LIKE pattern;
```

Unlike ordinary equality comparison, LIKE supports wildcard characters.

Example:

```sql
SELECT 'DIAB100' LIKE 'DIAB1%';
```

Result:

1 (TRUE)

The string begins with the required prefix.

## Important Concept 2: Percentage Wildcard

The percentage wildcard matches zero or more characters.

### Prefix Matching

```sql
name LIKE 'A%'
```

Matches:

- Amit
- Anjali
- Arjun
- A

### Suffix Matching

```sql
name LIKE '%a'
```

Matches:

- Priya
- Neha
- Riya

### Substring Matching

```sql
name LIKE '%mit%'
```

Matches strings containing mit anywhere.

### Empty Wildcard Match

```sql
SELECT 'DIAB1' LIKE 'DIAB1%';
```

Result:

1

The percentage wildcard is allowed to match zero characters.

This explains why the original solution also handles the exact code DIAB1.

## Important Concept 3: Underscore Wildcard

The underscore wildcard matches exactly one character.

Example:

```sql
SELECT 'AB' LIKE 'A_';
-- 1

SELECT 'ABC' LIKE 'A_';
-- 0
```

Compare:

```sql
LIKE 'DIAB1%'
```

Matches DIAB1 followed by any number of characters.

```sql
LIKE 'DIAB1_'
```

Matches DIAB1 followed by exactly one character.

### Comparison

| Pattern | Meaning |
|---------|---------|
| A% | Begins with A |
| %A | Ends with A |
| %A% | Contains A |
| A_ | A followed by exactly one character |
| _A | Exactly one character followed by A |
| A__ | A followed by exactly two characters |

The original problem requires the percentage wildcard because the suffix can have variable length.

## Important Concept 4: Escaping Wildcards

Sometimes a percentage sign or underscore is part of the actual stored string.

In such cases, they must be escaped.

MySQL supports an explicit ESCAPE character.

```sql
SELECT 'discount_20' LIKE 'discount!_%' ESCAPE '!';
```

The escaped underscore represents a literal underscore.

Another example:

```sql
SELECT '100%' LIKE '100!%' ESCAPE '!';
```

The escaped percentage sign represents a literal percentage sign.

This is useful when user-provided search terms contain wildcard characters.

The original DIAB1 prefix contains no wildcard characters requiring escaping.

## Important Concept 5: Prefix vs Substring Matching

Consider:

ACDIAB100

The expression:

```sql
conditions LIKE '%DIAB1%'
```

returns TRUE.

However, the actual condition code begins with AC, not DIAB1.

The match occurs inside a condition code.

That is not sufficient for this problem.

The correct search must respect the beginning of a code.

```sql
conditions LIKE 'DIAB1%'
OR conditions LIKE '% DIAB1%'
```

Both predicates require DIAB1 to start a condition token.

## Important Concept 6: Token Boundaries

A token is an individual unit extracted from a larger string.

For example:

```text
ACNE DIAB100 COUGH
```

Contains three condition tokens:

- ACNE
- DIAB100
- COUGH

Because spaces are the specified delimiters, a token begins either:

1. At the beginning of the string.
2. Immediately after a space.

The original query explicitly handles both boundaries.

### Why Not Require a Trailing Space?

The required condition is a prefix.

DIAB1 can be followed by other characters belonging to the same code.

For example:

DIAB100

Therefore, the query must not require DIAB1 to be followed immediately by a space or the end of the string.

That would change prefix matching into exact-token matching.

## Important Concept 7: OR Operator

OR evaluates to TRUE if at least one predicate is TRUE.

| Condition 1 | Condition 2 | OR Result |
|-------------|-------------|-----------|
| TRUE | TRUE | TRUE |
| TRUE | FALSE | TRUE |
| FALSE | TRUE | TRUE |
| FALSE | FALSE | FALSE |

The first pattern identifies codes at the beginning.

The second pattern identifies codes appearing after a space.

Either position is acceptable.

Using AND would incorrectly require both patterns to match the same row.

## Important Concept 8: OR vs UNION

The original query uses one SELECT statement with an OR predicate.

An alternative might use:

```sql
SELECT *
FROM Patients
WHERE conditions LIKE 'DIAB1%'

UNION ALL

SELECT *
FROM Patients
WHERE conditions LIKE '% DIAB1%';
```

However, a patient with:

DIAB100 DIAB123

satisfies both branches.

UNION ALL would return that patient twice.

Using OR evaluates both conditions for each row without multiplying output rows.

UNION could remove duplicates and produce the intended result under the original primary-key schema, but it introduces unnecessary query branches and duplicate elimination.

The original OR solution is simpler.

## Important Concept 9: Logical Operator Precedence

AND has higher precedence than OR in MySQL.

Suppose a hypothetical Patients table also contains an active column.

The following query is potentially incorrect:

```sql
WHERE active = 1
AND conditions LIKE 'DIAB1%'
OR conditions LIKE '% DIAB1%'
```

It is interpreted as:

```sql
WHERE (
    active = 1
    AND conditions LIKE 'DIAB1%'
)
OR conditions LIKE '% DIAB1%'
```

The second pattern could select inactive patients.

The correct formulation is:

```sql
WHERE active = 1
AND (
    conditions LIKE 'DIAB1%'
    OR conditions LIKE '% DIAB1%'
)
```

Parentheses make the intended business-rule grouping explicit.

## Important Concept 10: NULL and Three-Valued Logic

SQL predicates can produce:

- TRUE
- FALSE
- UNKNOWN

Consider:

```sql
SELECT NULL LIKE 'DIAB1%';
```

Result:

NULL, representing UNKNOWN.

If conditions is NULL, both original LIKE predicates evaluate to UNKNOWN.

UNKNOWN OR UNKNOWN remains UNKNOWN.

WHERE retains only rows for which its predicate is TRUE.

Therefore, a patient with NULL conditions is excluded.

An empty string is different from NULL.

An empty string exists but contains zero characters.

Both patterns evaluate to FALSE for an empty string.

## Important Concept 11: Case Sensitivity and Collation

MySQL string comparison behavior depends on the applicable collation.

For a case-insensitive collation:

```sql
'diab100' LIKE 'DIAB1%'
```

may return TRUE.

For an appropriate case-sensitive collation, it returns FALSE.

If a modified requirement demands exact uppercase prefix matching, MySQL 8.0 supports:

```sql
REGEXP_LIKE(
    conditions,
    '(^| )DIAB1',
    'c'
)
```

The c match-type option requests case-sensitive matching.

Alternatively, use a case-sensitive collation compatible with the column's character set.

The original solution follows the comparison semantics of the LeetCode database.

## Alternative Approach 1: REGEXP

```sql
SELECT *
FROM Patients
WHERE conditions REGEXP '(^| )DIAB1';
```

### Regex Breakdown

| Component | Meaning |
|-----------|---------|
| ^ | Beginning of the string |
| Pipe symbol | Alternation, meaning OR |
| Literal space | Space separating condition codes |
| Parentheses | Group the alternative boundaries |
| DIAB1 | Required literal prefix |

The expression means:

Match DIAB1 if it is preceded by either the beginning of the string or a literal space.

Unlike LIKE, REGEXP performs regular-expression searching.

Therefore, an additional wildcard at the end is unnecessary.

The regex may match only the DIAB1 portion of a longer code.

### Examples

| Input | Matches? |
|-------|----------|
| DIAB100 | Yes |
| ACNE DIAB100 | Yes |
| COUGH DIAB1 FEVER | Yes |
| ACDIAB100 | No |
| ACNE ACDIAB100 | No |

This is a concise alternative to the original two LIKE conditions.

## Alternative Approach 2: REGEXP_LIKE()

```sql
SELECT patient_id,
       patient_name,
       conditions
FROM Patients
WHERE REGEXP_LIKE(
    conditions,
    '(^| )DIAB1'
);
```

REGEXP_LIKE() provides a function-based interface for regular-expression matching.

Modern MySQL versions support optional match-type parameters.

For example:

```sql
REGEXP_LIKE(conditions, '(^| )DIAB1', 'c')
```

Requests case-sensitive matching.

```sql
REGEXP_LIKE(conditions, '(^| )DIAB1', 'i')
```

Requests case-insensitive matching.

These options are useful when the comparison requirement must be explicit.

## Alternative Approach 3: CONCAT() and LIKE

```sql
SELECT *
FROM Patients
WHERE CONCAT(' ', conditions) LIKE '% DIAB1%';
```

### Intuition

The first token is special because it does not normally have a preceding space.

Instead of checking two different cases, add a space before the entire string.

Example:

Original:

DIAB100 MYOP

After CONCAT():

 DIAB100 MYOP

Now every condition token, including the first, has a preceding space.

Only one LIKE pattern is required.

### Dry Run

| Original Conditions | After Adding Space | Matches? |
|---------------------|--------------------|----------|
| DIAB100 MYOP | Space + DIAB100 MYOP | Yes |
| ACNE DIAB100 | Space + ACNE DIAB100 | Yes |
| ACDIAB100 | Space + ACDIAB100 | No |
| DIAB201 | Space + DIAB201 | No |

This technique is sometimes called delimiter padding.

It simplifies boundary-related string searches.

## Alternative Approach 4: LOCATE()

```sql
SELECT *
FROM Patients
WHERE LOCATE(
    ' DIAB1',
    CONCAT(' ', conditions)
) > 0;
```

LOCATE() searches for a substring and returns its first matching position.

If the substring is absent, it returns zero.

By prepending a space, the query can search for the same boundary-aware substring throughout the condition list.

### Example

```sql
SELECT LOCATE(
    ' DIAB1',
    ' ACNE DIAB100'
);
```

Result:

6

The matching substring begins at position 6.

For:

```sql
SELECT LOCATE(
    ' DIAB1',
    ' ACDIAB100'
);
```

Result:

0

The required boundary-aware substring does not exist.

## Alternative Approach 5: INSTR()

```sql
SELECT *
FROM Patients
WHERE INSTR(
    CONCAT(' ', conditions),
    ' DIAB1'
) > 0;
```

INSTR() performs substring-position searching.

It is similar to the two-argument version of LOCATE(), but the argument order differs.

```sql
LOCATE(substring, string)
```

```sql
INSTR(string, substring)
```

Both can solve this problem when the leading delimiter is handled correctly.

## Alternative Approach 6: UNION

```sql
SELECT patient_id,
       patient_name,
       conditions
FROM Patients
WHERE conditions LIKE 'DIAB1%'

UNION

SELECT patient_id,
       patient_name,
       conditions
FROM Patients
WHERE conditions LIKE '% DIAB1%';
```

The first branch retrieves patients whose first code matches.

The second retrieves patients with a matching later code.

UNION eliminates duplicate complete rows.

Because patient_id is included and uniquely identifies patients, this produces the intended result.

However, the original OR expression is preferable for simplicity.

Do not use UNION ALL without preventing overlap between the branches.

## Comparison of Approaches

| Approach | Main Advantage | Limitation |
|----------|----------------|------------|
| Original two LIKE predicates | Simple and correct | Two patterns |
| REGEXP | Concise boundary matching | Regex-specific syntax |
| REGEXP_LIKE() | Explicit matching options | Requires compatible MySQL version |
| CONCAT + LIKE | Single LIKE pattern | Additional string construction |
| LOCATE() | Direct substring-position search | Requires delimiter padding |
| INSTR() | Simple substring search | Requires delimiter padding |
| UNION | Separates both cases | Duplicate-elimination overhead |

The original solution is recommended for this problem.

REGEXP is particularly useful when learning more complex string validation.

## Regular Expression Fundamentals

Regular expressions describe string patterns using literal characters and special operators.

### Common Regex Symbols

| Symbol | Meaning |
|--------|---------|
| ^ | Beginning of string |
| $ | End of string |
| . | Any single character, subject to match mode |
| * | Zero or more repetitions |
| + | One or more repetitions |
| ? | Zero or one occurrence |
| [ABC] | One character from A, B or C |
| [0-9] | One digit in the specified range |
| [A-Z] | One character in the specified range |
| Parentheses | Group expressions |
| Pipe symbol | Alternation |
| {n} | Exactly n repetitions |
| {n,m} | Between n and m repetitions |

### Example 1: Starts With A

```sql
name REGEXP '^A'
```

### Example 2: Ends With Z

```sql
name REGEXP 'Z$'
```

### Example 3: Exactly Three Digits

```sql
value REGEXP '^[0-9]{3}$'
```

Matches:

123

456

Does not match:

12

1234

A12

### Example 4: One or More Digits

```sql
value REGEXP '^[0-9]+$'
```

### Example 5: Alternative Prefixes

```sql
conditions REGEXP '(^| )(DIAB1|DIAB2)'
```

This hypothetical extension matches condition tokens beginning with either specified prefix.

## Important Concept: LIKE vs REGEXP

| Feature | LIKE | REGEXP |
|---------|------|--------|
| Zero or more arbitrary characters | % | .* |
| Single arbitrary character | _ | . |
| Beginning of string | Pattern without leading % | ^ |
| End of string | Pattern without trailing % | $ |
| Character classes | Not directly supported | Supported |
| Quantifiers | Not directly supported | Supported |
| Alternation | Multiple predicates | Pipe operator |
| Complex validation | Limited | More expressive |

Do not mix the wildcard syntax of LIKE with regex syntax.

For example:

```sql
conditions REGEXP 'DIAB1%'
```

does not generally treat the percentage symbol as a wildcard.

Similarly:

```sql
conditions LIKE '^DIAB1'
```

does not interpret the caret as a beginning-of-string anchor.

## Common Incorrect Approaches

### 1. Matching DIAB1 Anywhere

```sql
WHERE conditions LIKE '%DIAB1%'
```

Incorrectly matches:

ACDIAB100

The required prefix appears inside another code.

### 2. Checking Only the Beginning

```sql
WHERE conditions LIKE 'DIAB1%'
```

Misses:

ACNE DIAB100

The required condition appears later.

### 3. Checking Only After a Space

```sql
WHERE conditions LIKE '% DIAB1%'
```

Misses:

DIAB100 MYOP

The first condition has no preceding space.

### 4. Using AND Instead of OR

```sql
WHERE conditions LIKE 'DIAB1%'
AND conditions LIKE '% DIAB1%'
```

This requires a matching first token and a matching later token.

A patient needs only one qualifying condition code.

### 5. Using Equality Comparison

```sql
WHERE conditions = 'DIAB1'
```

Misses longer qualifying codes and patients having multiple conditions.

### 6. Requiring an Exact Token

```sql
WHERE conditions REGEXP '(^| )DIAB1( |$)'
```

This matches the exact token DIAB1.

It misses valid longer codes such as DIAB100.

The original requirement is prefix matching.

### 7. Using an Unanchored Regular Expression

```sql
WHERE conditions REGEXP 'DIAB1'
```

This can match DIAB1 inside another token.

The beginning-of-token boundary is required.

### 8. Using UNION ALL Without Handling Overlap

A patient with multiple qualifying conditions could satisfy both query branches and appear twice.

Use OR, UNION or explicitly disjoint branches.

### 9. Using FIND_IN_SET() Directly

FIND_IN_SET() is designed for comma-separated values.

The problem stores space-separated condition codes.

Additionally, exact membership would not directly satisfy the variable-length prefix requirement.

### 10. Assuming Case Sensitivity Is Universal

LIKE and regex comparison behavior can depend on collation and match-type configuration.

Specify case-sensitive matching explicitly when required.

## Logical Query Execution Order

The original query conceptually performs:

1. FROM: Access Patients.
2. WHERE: Evaluate the first LIKE predicate.
3. WHERE: Evaluate the second LIKE predicate.
4. Combine the predicate results using OR.
5. Retain rows satisfying at least one predicate.
6. SELECT: Return all patient columns.

The database optimizer may choose a different physical evaluation order.

SQL does not guarantee that logical operands are physically evaluated from left to right in every execution plan.

## Proof of Correctness

Let the condition list contain space-separated tokens:

C1, C2, ..., Cn

A patient qualifies if at least one token begins with DIAB1.

### Case 1: The Qualifying Token Is C1

The first token begins at the beginning of the conditions string.

Therefore:

```sql
conditions LIKE 'DIAB1%'
```

is TRUE.

The patient is included.

### Case 2: The Qualifying Token Is Ci for i > 1

Every non-first token is preceded by a space.

Therefore:

```sql
conditions LIKE '% DIAB1%'
```

is TRUE.

The patient is included.

### Converse

If the first LIKE predicate is TRUE, the first token begins with DIAB1.

If the second LIKE predicate is TRUE, DIAB1 occurs immediately after a token separator.

Therefore, at least one condition token begins with DIAB1.

Neither predicate accepts DIAB1 appearing only inside another token.

Since OR combines the two exhaustive valid positions, the query includes exactly the required patients under the intended comparison semantics.

Hence, the original solution is correct.

## Complexity Analysis

Let:

- N = Number of patients.
- L = Maximum length of a conditions string.
- T = Total length of all condition strings.

### Original Approach

The first LIKE predicate checks whether a string begins with a fixed-length prefix.

For this fixed prefix, the direct prefix check can be performed using constant-length character comparisons.

The second predicate searches for a space followed by DIAB1.

In a simple linear substring-search model, it may examine the complete string.

Possible per-row processing:

O(L)

Across all patient records:

O(T)

Using maximum string length:

O(N * L)

These are algorithmic estimates for straightforward fixed-pattern matching.

Actual database implementation details may vary.

### Space Complexity

The original predicates do not require explicit grouping or large intermediate data structures.

Conceptual auxiliary working space for a direct scan:

O(1)

The database may use additional internal memory for character conversion and pattern evaluation.

Output storage depends on the number and size of matching patient records.

### CONCAT-Based Approach

The CONCAT() alternative constructs an additional string.

This can require O(L) temporary storage per processed row.

### Regex Approach

For this simple fixed regex, matching can generally be performed with work proportional to the input length.

Complex regular expressions may have significantly different execution costs.

## Performance Considerations

### 1. Prefix Matching and Indexes

A predicate such as:

```sql
WHERE conditions LIKE 'DIAB1%'
```

may benefit from a suitable B-tree index because the pattern has a known leading prefix.

Example:

```sql
CREATE INDEX idx_conditions
ON Patients(conditions);
```

Actual index usage depends on column type, index definition, collation, selectivity and optimizer decisions.

### 2. Leading Wildcard Limitation

The predicate:

```sql
WHERE conditions LIKE '% DIAB1%'
```

begins with a wildcard.

An ordinary B-tree index generally cannot locate all matching strings through a selective prefix-range lookup.

The required substring may occur anywhere inside the stored value.

The database may need to scan many or all candidate records.

### 3. OR and Index Access

Although the first pattern may be index-friendly, the second pattern may require broad scanning.

Combining both with OR does not guarantee efficient indexed access for the complete query.

Inspect the actual execution plan.

### 4. Functions on Search Columns

The CONCAT-based solution applies a function to the conditions column.

This generally makes ordinary index-range access on that column less direct.

It simplifies the expression but is not necessarily faster.

### 5. Regex vs LIKE Performance

REGEXP is more expressive.

However, expressiveness does not automatically imply better performance.

For simple fixed patterns, LIKE may require less processing overhead.

Compare actual query plans and execution times when performance matters.

### 6. Use EXPLAIN

```sql
EXPLAIN
SELECT patient_id,
       patient_name,
       conditions
FROM Patients
WHERE conditions LIKE 'DIAB1%'
   OR conditions LIKE '% DIAB1%';
```

EXPLAIN can help inspect:

- Table access method.
- Possible indexes.
- Chosen indexes.
- Estimated rows examined.
- Filtering estimates.

EXPLAIN ANALYZE, where supported, provides actual execution statistics.

No additional indexes or schema modifications are necessary for LeetCode.

## Edge Cases

| Input | Expected Behavior |
|-------|-------------------|
| DIAB1 | Include |
| DIAB100 | Include |
| DIAB12345 | Include |
| DIAB100 COUGH | Include |
| COUGH DIAB100 | Include |
| ACNE DIAB100 FEVER | Include |
| DIAB100 DIAB123 | Include once |
| ACDIAB100 | Exclude |
| COUGH ACDIAB100 | Exclude |
| DIAB201 | Exclude |
| DIAB | Exclude |
| Empty string | Exclude |
| NULL, if permitted | Exclude |
| Multiple spaces before DIAB1 | Include |
| Tab-separated conditions | Outside original delimiter assumption |
| Lowercase diab100 | Depends on comparison case sensitivity |
| Empty Patients table | Empty result |

## Connection With DSA and Competitive Programming

The same problem can be solved by splitting a string into tokens and checking whether any token begins with a particular prefix.

This is related to:

- String tokenization.
- Prefix matching.
- Linear string scanning.
- Delimiter detection.
- Substring searching.
- Pattern matching.

## C++ Approach 1: String Tokenization

```cpp
#include <bits/stdc++.h>
using namespace std;

bool hasTypeOneDiabetes(
    const string& conditions
) {
    stringstream ss(conditions);
    string code;

    // Extract individual condition codes
    while (ss >> code) {

        // Check whether the code starts with DIAB1
        if (code.compare(0, 5, "DIAB1") == 0) {
            return true;
        }
    }

    return false;
}
```

### Explanation

stringstream extracts whitespace-separated tokens.

compare(0, 5, "DIAB1") checks the first five characters of the current token.

If a matching code is found, the function immediately returns true.

Otherwise, it continues processing the remaining tokens.

This implementation treats whitespace as a delimiter, which is slightly more general than the original literal-space requirement.

It also uses case-sensitive string comparison.

### Dry Run

Input:

ACNE DIAB100 COUGH

First token:

ACNE

Does not begin with DIAB1.

Second token:

DIAB100

Its first five characters are DIAB1.

Return true.

The third token does not need to be examined.

### Complexity

Time Complexity: O(L)

Auxiliary Space Complexity: O(L)

stringstream may store a copy of the input, and token extraction can allocate temporary strings.

## C++ Approach 2: Direct Boundary-Aware Scan

```cpp
#include <bits/stdc++.h>
using namespace std;

bool hasMatchingCondition(
    const string& conditions
) {
    const string prefix = "DIAB1";

    for (size_t i = 0; i < conditions.size(); i++) {

        // A code starts at index zero or after a space
        bool tokenStart =
            i == 0 || conditions[i - 1] == ' ';

        if (tokenStart &&
            conditions.compare(
                i,
                prefix.size(),
                prefix
            ) == 0) {

            return true;
        }
    }

    return false;
}
```

This approach directly reproduces the original token-boundary logic.

It does not need to split the entire string into separate tokens.

### Complexity

For a fixed prefix of length five:

Time Complexity: O(L)

Auxiliary Space Complexity: O(1)

For a generalized prefix of length K, a straightforward implementation can require O(L * K) comparisons in the worst case.

More advanced string-search algorithms may be appropriate for longer patterns.

## C++ Approach 3: Prefix and Substring Search

```cpp
bool hasMatchingCondition(
    const string& conditions
) {
    return conditions.compare(
               0, 5, "DIAB1"
           ) == 0

        || conditions.find(
               " DIAB1"
           ) != string::npos;
}
```

This most closely resembles the original SQL solution.

The first expression checks the beginning.

The second searches for the prefix immediately after a space.

## SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| LIKE 'DIAB1%' | Prefix comparison |
| LIKE '% DIAB1%' | find(" DIAB1") |
| OR | Logical OR operator |
| CONCAT() | String concatenation |
| LOCATE() | find() |
| REGEXP | std::regex_search() |
| WHERE | Conditional filtering |
| Empty string | empty() |
| Condition delimiter | Token separator |

C++ string comparisons are case-sensitive by default.

MySQL string comparisons may be case-insensitive depending on collation.

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

Boundary-aware prefix matching within a space-separated string.

### 2. Why not use LIKE '%DIAB1%'?

It incorrectly matches DIAB1 occurring inside another condition code.

### 3. Why are two LIKE conditions required?

A qualifying code can appear at the beginning of the string or after a space.

### 4. What does the percentage wildcard represent?

Zero or more arbitrary characters.

### 5. What does the underscore wildcard represent?

Exactly one arbitrary character.

### 6. Does LIKE 'DIAB1%' match the exact string DIAB1?

Yes.

The percentage wildcard can match zero characters.

### 7. Why is the space important in the second pattern?

It identifies the beginning of a subsequent condition token.

### 8. Why use OR instead of AND?

Either matching position is sufficient.

### 9. Can OR produce duplicate patient records?

No.

OR filters each input row using a logical predicate.

### 10. Could UNION ALL produce duplicate records?

Yes.

A patient may satisfy both query branches.

### 11. Can UNION solve the problem correctly?

Yes, because it removes duplicate complete result rows.

However, OR is simpler.

### 12. What is the difference between LIKE and REGEXP?

LIKE provides basic wildcard-based matching.

REGEXP supports more expressive regular-expression patterns.

### 13. What does the caret mean in a regular expression?

It anchors matching to the beginning of the string, subject to regex match mode.

### 14. What does the dollar sign mean in a regular expression?

It anchors matching to the end of the string, subject to regex semantics and match mode.

### 15. What does the pipe symbol mean?

Alternation.

It allows either of the grouped alternatives to match.

### 16. Explain the regex '(^| )DIAB1'.

It matches DIAB1 preceded by either the beginning of the string or a literal space.

### 17. Why is a trailing regex wildcard unnecessary?

REGEXP searches for matching portions of strings.

It does not require the entire string to match unless the pattern imposes that requirement.

### 18. Why is a trailing boundary after DIAB1 incorrect?

Longer condition codes beginning with DIAB1 must qualify.

Requiring a trailing boundary would restrict matching to the exact token DIAB1.

### 19. Can the problem be solved with only one LIKE predicate?

Yes.

```sql
WHERE CONCAT(' ', conditions)
      LIKE '% DIAB1%'
```

Prepending a space handles the first token in the same way as subsequent tokens.

### 20. What does LOCATE() return?

The position of the first matching substring, or zero if none exists.

### 21. What is the difference between LOCATE() and INSTR()?

Their argument order differs.

LOCATE() also supports an optional starting position.

### 22. What happens if conditions is NULL?

The LIKE comparison returns UNKNOWN.

WHERE excludes the record.

### 23. What happens if conditions is empty?

Neither LIKE pattern matches.

The patient is excluded.

### 24. Is LIKE case-sensitive?

It depends on the applicable MySQL collation and expression types.

### 25. How would you enforce case-sensitive regex matching?

```sql
REGEXP_LIKE(
    conditions,
    '(^| )DIAB1',
    'c'
)
```

### 26. How would you match condition codes beginning with DIAB2?

Replace DIAB1 with DIAB2 in both LIKE patterns.

### 27. How would you match either DIAB1 or DIAB2 prefixes?

```sql
SELECT *
FROM Patients
WHERE conditions REGEXP '(^| )(DIAB1|DIAB2)';
```

### 28. How would you match only the exact token DIAB1?

```sql
SELECT *
FROM Patients
WHERE conditions REGEXP '(^| )DIAB1( |$)';
```

This is a modified requirement, not the original prefix-matching problem.

### 29. How would you find patients without any matching condition?

```sql
SELECT *
FROM Patients
WHERE conditions NOT LIKE 'DIAB1%'
  AND conditions NOT LIKE '% DIAB1%';
```

This excludes NULL conditions.

If NULL should be interpreted as no recorded conditions, handle it explicitly using COALESCE() or IS NULL.

### 30. Why is AND used in the negated version?

According to De Morgan's law:

NOT (A OR B) = NOT A AND NOT B

Neither matching condition may be TRUE.

### 31. How would you count qualifying patients?

```sql
SELECT COUNT(*) AS patient_count
FROM Patients
WHERE conditions LIKE 'DIAB1%'
   OR conditions LIKE '% DIAB1%';
```

### 32. How would you count qualifying and nonqualifying patients together?

```sql
SELECT
    COUNT(*) AS total_patients,

    COUNT(
        CASE
            WHEN conditions LIKE 'DIAB1%'
              OR conditions LIKE '% DIAB1%'
            THEN 1
        END
    ) AS matching_patients,

    COUNT(
        CASE
            WHEN conditions NOT LIKE 'DIAB1%'
             AND conditions NOT LIKE '% DIAB1%'
            THEN 1
        END
    ) AS nonmatching_patients,

    COUNT(
        CASE
            WHEN conditions IS NULL THEN 1
        END
    ) AS unknown_patients

FROM Patients;
```

This preserves the distinction between known nonmatching values and unknown condition lists.

### 33. Why is SELECT * acceptable in this problem?

The required output includes all three columns of the given Patients table.

### 34. Why might an explicit column list be preferable in production?

It controls the output schema and prevents unintended columns from being returned after schema changes.

### 35. Can LIKE 'DIAB1%' use an index?

Potentially, because the search begins with a known prefix.

### 36. Why is LIKE '% DIAB1%' harder to optimize?

The leading wildcard prevents a straightforward B-tree prefix-range search.

### 37. Is REGEXP always faster than LIKE?

No.

Actual performance depends on pattern complexity, data size, database implementation and execution plans.

### 38. What is wrong with storing multiple conditions in one string?

Individual relationships become harder to validate, index, update and query.

A separate relationship table is generally more suitable.

### 39. How would you normalize this database?

Create separate tables for patients, condition codes and patient-condition relationships.

### 40. How would you optimize this query for millions of patients?

Store condition codes as individual indexed records rather than searching space-separated lists.

Use appropriate indexes and existence-based joins to identify qualifying patients efficiently.

## Advanced Extension: Multiple Whitespace Separators

The original problem specifies literal spaces.

Suppose a modified dataset uses tabs, newlines or other whitespace characters as delimiters.

A more general regex is:

```sql
SELECT *
FROM Patients
WHERE conditions REGEXP
      '(^|[[:space:]])DIAB1';
```

The POSIX whitespace character class matches whitespace characters supported by the regex engine.

This extension is unnecessary for the original problem, but demonstrates how pattern requirements influence the solution.

## Advanced Extension: Dynamic Prefix Search

Suppose the application accepts a user-supplied condition prefix.

A parameterized query can use:

```sql
SELECT patient_id,
       patient_name,
       conditions
FROM Patients
WHERE conditions LIKE CONCAT(?, '%')
   OR conditions LIKE CONCAT('% ', ?, '%');
```

Both placeholders receive the requested prefix.

Prepared statements help prevent SQL injection.

However, parameterization alone does not prevent user-supplied percentage or underscore characters from acting as LIKE wildcards.

If the prefix must be interpreted literally, escape wildcard characters before constructing the pattern and use an explicit ESCAPE clause.

The same principle applies to regex metacharacters when constructing regular expressions from external input.

## Important DBMS Concept: Database Normalization

The original schema stores multiple condition codes inside one string.

Example:

```text
patient_id: 1
conditions: ACNE DIAB100 COUGH
```

Although convenient for a simplified coding exercise, this representation makes individual conditions difficult to manage.

Potential problems include:

- Difficult membership queries.
- Leading-wildcard searches.
- Inconsistent delimiters.
- Duplicate codes within a string.
- Difficult individual condition updates.
- Limited referential-integrity enforcement.
- Complicated condition-level indexing.
- Difficult aggregation by individual condition.

The better relational representation is to store one patient-condition relationship per record.

This is related to the principle of representing individual logical values atomically rather than storing an embedded collection in a text field.

## Production System Design: Patient Condition Management

This section is a hypothetical database-design extension, not part of the original LeetCode solution.

The DIAB1 prefix is the classification rule defined by this coding exercise. It should not be treated as a universal real-world medical coding or diagnostic rule.

A production healthcare system should use an authoritative clinical coding system and appropriately validated classification mappings.

### Table 1: Patients

```sql
CREATE TABLE Patients (
    patient_id BIGINT PRIMARY KEY,
    patient_name VARCHAR(200) NOT NULL
);
```

### Table 2: MedicalConditions

```sql
CREATE TABLE MedicalConditions (
    condition_code VARCHAR(50) PRIMARY KEY,
    condition_name VARCHAR(200) NOT NULL
);
```

### Table 3: PatientConditions

```sql
CREATE TABLE PatientConditions (
    patient_id BIGINT NOT NULL,
    condition_code VARCHAR(50) NOT NULL,

    PRIMARY KEY (
        patient_id,
        condition_code
    ),

    FOREIGN KEY (patient_id)
        REFERENCES Patients(patient_id),

    FOREIGN KEY (condition_code)
        REFERENCES MedicalConditions(condition_code),

    INDEX idx_condition_patient (
        condition_code,
        patient_id
    )
);
```

This schema models the current association between patients and condition codes.

A real clinical system may require additional attributes for diagnosis dates, verification status, historical records and clinical encounters.

### Entity Relationship Diagram

```mermaid
erDiagram
    Patients ||--o{ PatientConditions : has
    MedicalConditions ||--o{ PatientConditions : identifies

    Patients {
        bigint patient_id PK
        varchar patient_name
    }

    MedicalConditions {
        varchar condition_code PK
        varchar condition_name
    }

    PatientConditions {
        bigint patient_id PK
        varchar condition_code PK
    }
```

Patients and MedicalConditions have a many-to-many relationship.

PatientConditions acts as the junction table.

### Example Data

Patients:

| patient_id | patient_name |
|------------|--------------|
| 1 | Amit |
| 2 | Rahul |
| 3 | Priya |

PatientConditions:

| patient_id | condition_code |
|------------|----------------|
| 1 | ACNE |
| 1 | DIAB100 |
| 1 | COUGH |
| 2 | DIAB201 |
| 3 | DIAB123 |
| 3 | MYOP |

Each condition is now represented independently.

## Query Using the Normalized Schema

```sql
SELECT p.patient_id,
       p.patient_name
FROM Patients p
WHERE EXISTS (
    SELECT 1
    FROM PatientConditions pc
    WHERE pc.patient_id = p.patient_id
      AND pc.condition_code LIKE 'DIAB1%'
);
```

### Why EXISTS Is Appropriate

A patient may have multiple qualifying codes.

EXISTS checks whether at least one qualifying relationship exists.

It does not multiply patient records by the number of matching conditions.

The query now performs direct prefix matching on individual condition codes.

No leading-wildcard search is necessary.

### Output

| patient_id | patient_name |
|------------|--------------|
| 1 | Amit |
| 3 | Priya |

## Reconstructing a Condition List

If a report needs a condition string similar to the original schema, use GROUP_CONCAT().

```sql
SELECT p.patient_id,
       p.patient_name,

       GROUP_CONCAT(
           pc.condition_code
           ORDER BY pc.condition_code
           SEPARATOR ' '
       ) AS conditions

FROM Patients p
JOIN PatientConditions pc
    ON p.patient_id = pc.patient_id

WHERE EXISTS (
    SELECT 1
    FROM PatientConditions qualifying
    WHERE qualifying.patient_id = p.patient_id
      AND qualifying.condition_code LIKE 'DIAB1%'
)

GROUP BY p.patient_id, p.patient_name;
```

The EXISTS predicate determines patient eligibility.

The outer JOIN retrieves all conditions belonging to eligible patients.

GROUP_CONCAT() reconstructs a space-separated list.

It does not necessarily preserve the original token order, which is not stored in this normalized schema.

MySQL's group_concat_max_len setting can also limit the resulting string length.

## Important Concept: Filtering Before Aggregation

Consider the following query:

```sql
SELECT patient_id,
       GROUP_CONCAT(condition_code SEPARATOR ' ')
FROM PatientConditions
WHERE condition_code LIKE 'DIAB1%'
GROUP BY patient_id;
```

This returns only the qualifying condition codes.

It excludes other conditions belonging to the same patient.

The original problem requires the complete conditions string.

Therefore, eligibility filtering and condition-list reconstruction must be treated as separate operations.

This is the same principle encountered in earlier SQL 50 problems: filtering at the wrong query stage can change the population being aggregated.

## Normalized vs Denormalized Representation

| Feature | Space-Separated String | Relationship Table |
|---------|------------------------|--------------------|
| Simple storage | Yes | Additional records |
| Individual condition lookup | More difficult | Direct |
| Prefix index access | Limited for later tokens | More suitable |
| Referential integrity | Difficult | Foreign keys |
| Duplicate prevention | Difficult | Composite primary key |
| Individual updates | String modification | Row operations |
| Condition-level statistics | More complicated | GROUP BY |
| Relationship modeling | Embedded collection | Explicit relationship |

A normalized representation is generally preferable when condition-level access and integrity are important.

Denormalized strings may still be useful as derived display or export values.

## Production Security and Privacy Considerations

Patient condition information is sensitive.

A real healthcare application should enforce:

- Authentication.
- Role-based access control.
- Least-privilege database access.
- Patient-level authorization.
- Encryption in transit and at rest.
- Appropriate access auditing.
- Data minimization.
- Secure handling of clinical classification data.

A patient-search query must only operate within an appropriately authorized workflow.

Pattern matching alone is not sufficient for medical diagnosis or patient classification in a production healthcare system.

## Relationship With Previous Problems

### 1667. Fix Names in a Table

Introduced string extraction, case conversion and concatenation.

The current problem extends string processing to pattern-based filtering.

### 1978. Employees Whose Manager Left the Company

Introduced membership testing and NOT EXISTS.

The normalized patient-condition solution uses EXISTS to determine whether a qualifying relationship is present.

### 602. Friend Requests II

Demonstrated that relationships between entities can be modeled through separate relational records.

Patient-condition associations are another example of relationship modeling.

### 585. Investments in 2016

Used independent predicates that must be evaluated over the correct population.

The current problem also requires careful combination of logical conditions.

### 1341. Movie Rating

Introduced collation-sensitive textual ordering.

The current problem demonstrates how collation can also influence string matching.

### 1045. Customers Who Bought All Products

Used a relationship table connecting customers and products.

The normalized Patients and MedicalConditions schema follows a similar many-to-many structure.

## Key Takeaways

- LIKE supports basic string-pattern matching.
- The percentage wildcard matches zero or more characters.
- The underscore wildcard matches exactly one character.
- Prefix matching differs from unrestricted substring matching.
- Condition tokens must be matched at their boundaries.
- A qualifying token starts at the beginning or after a space.
- OR combines alternative valid matching positions.
- OR does not multiply result rows.
- UNION ALL can duplicate records when branches overlap.
- REGEXP supports anchors, alternation and character classes.
- REGEXP_LIKE() supports explicit match-type options.
- Delimiter padding can simplify boundary-aware searches.
- LOCATE() and INSTR() return substring positions.
- NULL comparisons produce UNKNOWN.
- Case sensitivity depends on comparison configuration.
- LIKE and REGEXP use different pattern syntax.
- Leading wildcards generally limit ordinary B-tree index-range access.
- SQL parameters prevent injection but do not automatically escape pattern wildcards.
- Space-separated collections can complicate relational querying.
- Separate relationship tables improve integrity and individual-value access.
- EXISTS can filter entities without duplicating them.
- GROUP_CONCAT() can reconstruct derived display strings.
- Eligibility filtering must be separated from full-list reconstruction.
- Real clinical applications require validated coding systems and strong privacy controls.

## References

- [LeetCode Problem](https://leetcode.com/problems/patients-with-a-condition/)
- [MySQL String Comparison Functions](https://dev.mysql.com/doc/refman/8.4/en/string-comparison-functions.html)
- [MySQL Regular Expressions](https://dev.mysql.com/doc/refman/8.4/en/regexp.html)
- [MySQL String Functions](https://dev.mysql.com/doc/refman/8.4/en/string-functions.html)
- [MySQL Character Sets and Collations](https://dev.mysql.com/doc/refman/8.4/en/charset.html)
