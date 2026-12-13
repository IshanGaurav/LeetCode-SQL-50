# 1517. Find Users With Valid E-Mails

## Problem Link

[LeetCode - Find Users With Valid E-Mails](https://leetcode.com/problems/find-users-with-valid-e-mails/)

**Difficulty:** Easy

**SQL Concepts:** REGEXP, REGEXP_LIKE(), Regular Expressions, Character Classes, Quantifiers, Anchors, Case Sensitivity, Collation, String Validation, Pattern Matching, Escaping, NULL Handling, Data Integrity, Finite State Machines, Query Optimization

## Problem Understanding

### Users

| Column  | Data Type |
|---------|-----------|
| user_id | int       |
| name    | varchar   |
| mail    | varchar   |

- user_id is the primary key.
- Each record represents a user.
- Some users have invalid email addresses.

An eligible email must satisfy the following rules:

1. Begin with an English alphabetic character.
2. Allow letters, digits, underscores, periods and hyphens in the remaining prefix.
3. End with the exact lowercase domain @leetcode.com.

Return all attributes of qualifying users.

The result may be returned in any order.

## Intuition

A valid email can be divided into three components:

First character + Remaining prefix + Domain

Consider:

Ishan_123@leetcode.com

First character:

I

Remaining prefix:

shan_123

Domain:

@leetcode.com

Instead of writing separate conditions for every character, we can describe the entire required structure using a regular expression.

The pattern is:

```regex
^[a-zA-Z][a-zA-Z0-9_.-]*@leetcode[.]com$
```

The first character has stricter requirements than the remaining prefix characters.

Therefore, we use two separate character classes.

## Regular Expression Breakdown

| Expression | Meaning |
|------------|---------|
| ^ | Beginning of the string |
| [a-zA-Z] | Exactly one English letter |
| [a-zA-Z0-9_.-] | Any one permitted prefix character |
| * | Zero or more repetitions |
| @leetcode | Literal domain prefix |
| [.] | Literal period |
| com | Literal domain ending |
| $ | End-of-string anchor |

Case-sensitive matching is enabled separately using the c flag.

### Step 1: Beginning of the String

```regex
^
```

Ensures matching begins at the start of the email.

Without this anchor, the regex could ignore prohibited characters appearing before a valid substring.

### Step 2: Mandatory First Letter

```regex
[a-zA-Z]
```

Matches exactly one lowercase or uppercase English letter.

Valid:

A, B, Z, a, b, z

Invalid:

1, _, ., -

### Step 3: Remaining Prefix Characters

```regex
[a-zA-Z0-9_.-]*
```

Matches zero or more permitted characters.

The asterisk is important because a one-letter email prefix is valid.

For example:

a@leetcode.com

### Step 4: Exact Domain

```regex
@leetcode[.]com
```

The period is placed inside a character class to make it literal.

An ordinary regex dot would match an arbitrary character.

### Step 5: Ending Anchor

```regex
$
```

Prevents ordinary additional characters from appearing after the required domain.

For example:

ishan@leetcode.com.in

must be rejected.

## Observations

- The first character must be a letter.
- The remaining prefix is optional.
- Digits cannot appear as the first character.
- Digits are valid after the first character.
- Uppercase letters are allowed in the prefix.
- The domain must remain lowercase.
- Underscores, periods and hyphens are permitted after the first letter.
- Other special characters are prohibited.
- Both beginning and ending anchors are important.
- A dot has special meaning outside a regex character class.
- A hyphen at the end of a character class is treated literally.
- REGEXP can be case-insensitive under the active MySQL collation.
- REGEXP_LIKE() supports explicit case-sensitive matching.
- No JOIN is required.
- No GROUP BY is required.
- No aggregate function is required.
- No ORDER BY is required.
- SELECT * is appropriate because every column is requested.

## Original SQL Solution

```sql
# Write your MySQL query statement below
select * from Users
where mail REGEXP '^[a-zA-Z][a-zA-Z0-9_.-]*@leetcode[.]com$'
```

### Original Submission Result

Wrong Answer.

27 out of 29 test cases passed.

The regular expression structure was correct, but the query did not explicitly enforce case sensitivity.

## Failed Test Case

### Input

| user_id | name    | mail |
|---------|---------|------|
| 1       | Winston | winston@leetcode.COM |

### Original Output

| user_id | name    | mail |
|---------|---------|------|
| 1       | Winston | winston@leetcode.COM |

### Expected Output

An empty result set.

### Why Did the Query Fail?

MySQL REGEXP matching can be case-insensitive depending on the applicable collation.

Consequently, the lowercase pattern:

```regex
@leetcode[.]com
```

could also match:

@leetcode.COM

@LEETCODE.com

@LEETCODE.COM

This violates the exact-domain requirement.

The problem was not the regex structure.

The problem was the matching configuration.

## Final Corrected SQL Solution

```sql
# Write your MySQL query statement below

SELECT *
FROM Users

-- Validate the complete email structure
WHERE REGEXP_LIKE(
    mail,

    -- First letter, permitted prefix and exact domain
    '^[a-zA-Z][a-zA-Z0-9_.-]*@leetcode[.]com$',

    -- Enforce case-sensitive matching
    'c'
);
```

### What Changed?

The original regular expression remains unchanged.

REGEXP was replaced with REGEXP_LIKE().

The third argument, c, enables case-sensitive matching.

Uppercase prefix characters remain valid because both lowercase and uppercase ranges are explicitly included.

## Approach

1. Access the Users table.
2. Evaluate the regular expression against mail.
3. Require an English letter at the beginning.
4. Validate every remaining prefix character.
5. Match the exact lowercase domain.
6. Enforce case-sensitive matching.
7. Return all qualifying user records.

## Dry Run

### Custom Example: Users

| user_id | name  | mail |
|---------|-------|------|
| 1 | Ishan | Ishan_123@leetcode.com |
| 2 | Amit | amit@leetcode.com |
| 3 | Rahul | 1rahul@leetcode.com |
| 4 | Priya | priya.singh@leetcode.com |
| 5 | Neha | neha#123@leetcode.com |
| 6 | Karan | karan@gmail.com |
| 7 | Riya | riya@leetcode.COM |
| 8 | Arjun | .arjun@leetcode.com |
| 9 | Raj | r@leetcode.com |
| 10 | Sneha | sneha@leetcodeXcom |
| 11 | Meera | meera@leetcode.com.in |
| 12 | Dev | dev-@leetcode.com |

### Step 1: Validate the Starting Character

Pattern:

```regex
^[a-zA-Z]
```

Users 3 and 8 fail because their email addresses start with a digit and a period respectively.

### Step 2: Validate Remaining Prefix Characters

Pattern:

```regex
[a-zA-Z0-9_.-]*
```

User 5 fails because the hash symbol is prohibited.

User 9 qualifies even though the prefix contains only one character.

### Step 3: Validate the Domain

Pattern:

```regex
@leetcode[.]com$
```

Case-sensitive matching is enabled.

Users 6, 7, 10 and 11 fail because of invalid domain structures.

### Complete Evaluation

| user_id | First Letter | Prefix | Domain | Include? |
|---------|--------------|--------|--------|----------|
| 1 | Valid | Valid | Valid | Yes |
| 2 | Valid | Valid | Valid | Yes |
| 3 | Invalid | Invalid | Valid | No |
| 4 | Valid | Valid | Valid | Yes |
| 5 | Valid | Invalid | Valid | No |
| 6 | Valid | Valid | Invalid | No |
| 7 | Valid | Valid | Invalid | No |
| 8 | Invalid | Invalid | Valid | No |
| 9 | Valid | Valid | Valid | Yes |
| 10 | Valid | Valid | Invalid | No |
| 11 | Valid | Valid | Invalid | No |
| 12 | Valid | Valid | Valid | Yes |

### Final Output

| user_id | name | mail |
|---------|------|------|
| 1 | Ishan | Ishan_123@leetcode.com |
| 2 | Amit | amit@leetcode.com |
| 4 | Priya | priya.singh@leetcode.com |
| 9 | Raj | r@leetcode.com |
| 12 | Dev | dev-@leetcode.com |

## Important Concept 1: Regular Expressions

Regular expressions describe patterns that strings must match.

They support:

- Literal characters.
- Character classes.
- Repetition.
- Anchors.
- Alternation.
- Optional characters.
- Grouping.

Examples:

```sql
SELECT REGEXP_LIKE('12345', '^[0-9]+$');
-- 1

SELECT REGEXP_LIKE('123A5', '^[0-9]+$');
-- 0
```

Regular expressions are useful for structured validation tasks that ordinary LIKE patterns cannot express conveniently.

## Important Concept 2: REGEXP vs REGEXP_LIKE()

REGEXP is an operator:

```sql
SELECT *
FROM Users
WHERE mail REGEXP 'pattern';
```

REGEXP_LIKE() is a function:

```sql
REGEXP_LIKE(expression, pattern, match_type)
```

Example:

```sql
SELECT REGEXP_LIKE('ABC', '^abc$', 'c');
-- 0

SELECT REGEXP_LIKE('ABC', '^abc$', 'i');
-- 1
```

The explicit match-type argument is useful when validation rules must not depend on the database's default collation.

## Important Concept 3: Match-Type Flags

| Flag | Meaning |
|------|---------|
| c | Case-sensitive matching |
| i | Case-insensitive matching |
| m | Multiline mode |
| n | Allows dot to match line terminators |
| u | Unix-only line endings |

This problem requires c.

Using i would incorrectly permit uppercase versions of the required domain.

## Important Concept 4: Character Classes

Character classes match one character belonging to a specified set.

```regex
[abc]
```

Matches one of a, b or c.

```regex
[a-z]
```

Matches a lowercase English letter under case-sensitive matching.

```regex
[A-Z]
```

Matches an uppercase English letter.

```regex
[0-9]
```

Matches an ASCII digit.

```regex
[^0-9]
```

Matches a character outside the specified digit range.

The caret has a different meaning when placed at the beginning of a character class.

## Important Concept 5: Quantifiers

| Quantifier | Meaning |
|------------|---------|
| * | Zero or more |
| + | One or more |
| ? | Zero or one |
| {n} | Exactly n |
| {n,} | At least n |
| {n,m} | Between n and m |

In this problem:

```regex
[a-zA-Z][a-zA-Z0-9_.-]*
```

requires one first letter followed by zero or more permitted characters.

Using + instead of * would require at least two prefix characters.

That would incorrectly reject:

a@leetcode.com

## Important Concept 6: Anchors

The beginning anchor:

```regex
^
```

The ending anchor:

```regex
$
```

Without anchors, a regex search can match only a portion of the complete string.

For structured validation, this is usually undesirable.

### Advanced End-of-String Caveat

Some regex engines, including ICU, allow $ to match before a final line terminator.

If arbitrary input containing trailing newline characters must be rejected, use the strict end-of-input anchor \z.

In a normal MySQL SQL string literal, the backslash must be escaped:

```sql
SELECT *
FROM Users
WHERE REGEXP_LIKE(
    mail,
    '^[a-zA-Z][a-zA-Z0-9_.-]*@leetcode[.]com\\z',
    'c'
);
```

This is an additional robustness consideration for unrestricted input.

The submitted solution retains the conventional $ anchor.

## Important Concept 7: Escaping the Dot

Outside a character class, a regex dot is a wildcard.

Incorrect:

```regex
@leetcode.com
```

This could match:

@leetcodeXcom

@leetcode-com

Correct:

```regex
@leetcode[.]com
```

Another regex representation is:

```regex
@leetcode\.com
```

However, normal MySQL SQL string literals require the backslash itself to be escaped:

```sql
'@leetcode\\.com'
```

Using [.] avoids this additional escaping requirement.

## Important Concept 8: Hyphen Inside Character Classes

A hyphen can define a range.

```regex
[a-z]
```

Therefore, its placement matters when we want to match a literal hyphen.

In the original pattern:

```regex
[a-zA-Z0-9_.-]
```

the hyphen appears last, so it is interpreted literally.

It could also be placed first:

```regex
[-a-zA-Z0-9_.]
```

Both represent the same permitted character set.

## Important Concept 9: Case Sensitivity and Collation

A character set determines which characters can be represented and how they are encoded.

A collation determines comparison and ordering rules.

Collations may be:

- Case-sensitive.
- Case-insensitive.
- Accent-sensitive.
- Accent-insensitive.

The original query depended on the active comparison configuration.

The corrected query explicitly controls regex case sensitivity using c.

This makes the domain-validation rule more reliable across MySQL configurations.

## Important Concept 10: NULL Handling

Consider:

```sql
SELECT REGEXP_LIKE(NULL, '^[a-z]+$', 'c');
```

Result:

NULL

SQL WHERE retains only predicates evaluating to TRUE.

Therefore, a NULL email does not qualify.

An empty string also fails because the pattern requires at least one letter followed by the domain.

## Alternative Approach 1: Case-Sensitive Collation

For a compatible utf8mb4 character set:

```sql
SELECT *
FROM Users
WHERE mail COLLATE utf8mb4_0900_as_cs
      REGEXP '^[a-zA-Z][a-zA-Z0-9_.-]*@leetcode[.]com$';
```

The as_cs suffix represents accent-sensitive and case-sensitive comparison.

This approach depends on the available character set and collation.

REGEXP_LIKE() with c is simpler because it does not require selecting a particular compatible collation.

## Alternative Approach 2: Separate Domain and Prefix Validation

```sql
SELECT *
FROM Users
WHERE REGEXP_LIKE(
    LEFT(
        mail,
        GREATEST(CHAR_LENGTH(mail) - 13, 0)
    ),
    '^[a-zA-Z][a-zA-Z0-9_.-]*$',
    'c'
)
AND CAST(RIGHT(mail, 13) AS BINARY)
    = CAST('@leetcode.com' AS BINARY);
```

### Intuition

The domain @leetcode.com contains 13 characters.

Separate the email into:

1. The prefix.
2. The final 13 characters.

Validate the prefix with a regular expression.

Compare the domain using exact binary equality.

This approach demonstrates string extraction combined with validation.

However, it is unnecessarily complicated for the original problem.

## Alternative Approach 3: Inline Regex Flag

MySQL's ICU regex engine supports inline matching flags.

```sql
SELECT *
FROM Users
WHERE mail REGEXP
      '(?-i)^[a-zA-Z][a-zA-Z0-9_.-]*@leetcode[.]com$';
```

The (?-i) expression disables case-insensitive matching within the pattern.

The explicit REGEXP_LIKE() match-type argument is generally easier to read and maintain.

## Comparison of Approaches

| Approach | Advantage | Limitation |
|----------|-----------|------------|
| Original REGEXP | Concise | Depends on case-sensitivity settings |
| REGEXP_LIKE with c | Explicit and readable | Requires compatible MySQL version |
| Case-sensitive collation | Controls comparison configuration | Character-set compatibility |
| Separate validation | Demonstrates independent checks | More complicated |
| Inline regex flag | Keeps REGEXP operator | Less familiar syntax |

The recommended solution is REGEXP_LIKE() with the c flag.

## Common Incorrect Approaches

### 1. Omitting the Beginning Anchor

```regex
[a-zA-Z][a-zA-Z0-9_.-]*@leetcode[.]com$
```

Could accept a valid-looking substring inside an invalid email.

### 2. Omitting the Ending Anchor

```regex
^[a-zA-Z][a-zA-Z0-9_.-]*@leetcode[.]com
```

Could accept:

amit@leetcode.com.in

### 3. Allowing Digits as the First Character

```regex
^[a-zA-Z0-9][a-zA-Z0-9_.-]*@leetcode[.]com$
```

Incorrectly accepts:

1amit@leetcode.com

### 4. Using + Instead of *

```regex
^[a-zA-Z][a-zA-Z0-9_.-]+@leetcode[.]com$
```

Incorrectly rejects a single-letter prefix.

### 5. Using an Unescaped Domain Dot

```regex
^[a-zA-Z][a-zA-Z0-9_.-]*@leetcode.com$
```

Could accept an incorrect character in place of the domain period.

### 6. Using LIKE Alone

```sql
WHERE mail LIKE '%@leetcode.com'
```

Checks the suffix but does not enforce all prefix requirements.

### 7. Ignoring Case Sensitivity

This was the issue in the original submission.

A correct-looking lowercase pattern does not guarantee case-sensitive matching.

### 8. Converting the Email to Lowercase Before Validation

```sql
WHERE REGEXP_LIKE(
    LOWER(mail),
    '^[a-z][a-z0-9_.-]*@leetcode[.]com$'
);
```

This would convert an invalid uppercase domain into a valid lowercase domain before checking it.

Validation must examine the original value.

### 9. Using BINARY Directly Inside REGEXP

Some older MySQL solutions use:

```sql
WHERE mail REGEXP BINARY 'pattern'
```

Modern MySQL versions can reject binary-string arguments to regex functions.

Prefer REGEXP_LIKE() with c rather than relying on this older technique.

## Proof of Correctness

Let an email consist of:

P + D

where P is its prefix and D is its domain.

The first character class requires P to begin with an English letter.

The second character class permits only the allowed characters in the remainder of P.

The asterisk permits any number of those characters, including zero.

The literal domain expression matches @leetcode.com.

The c flag ensures that the domain's letter cases match exactly.

The beginning and ending anchors constrain matching to the intended complete email structure.

Therefore, every ordinary email string satisfying all required rules matches the pattern.

Conversely, any matching email must satisfy the first-character, remaining-prefix and domain requirements.

The stricter \z variant additionally handles the final-line-terminator caveat for unrestricted input.

## Complexity Analysis

Let:

- N = Number of users.
- L = Maximum email length.
- T = Total length of all email strings.

The regex has a fixed structure and a simple repeating character class.

A straightforward matching strategy examines each email using work proportional to its length.

Illustrative time complexity:

O(T)

Using maximum length:

O(N * L)

No explicit join, sorting or grouping operation is required.

Conceptual matching state can remain small for this fixed pattern.

Actual regex-engine memory and runtime depend on the implementation, character encoding and backtracking behavior.

The database may need to scan all user records because the regex permits many possible leading characters.

## Performance Considerations

### 1. Regex Filtering and Indexes

An ordinary B-tree index on mail is not generally sufficient to efficiently evaluate this complete regex.

The permitted first character is a range, and the domain occurs at a variable position.

### 2. Avoid Unnecessary String Transformation

Applying LOWER() or other transformations before validation may change the meaning of the stored value.

### 3. Validate Before Storage

In a production application, validate input before inserting it into the database.

This reduces repeated validation work during read queries.

### 4. Inspect Execution Plans

```sql
EXPLAIN
SELECT *
FROM Users
WHERE REGEXP_LIKE(
    mail,
    '^[a-zA-Z][a-zA-Z0-9_.-]*@leetcode[.]com$',
    'c'
);
```

Inspect table access, estimated rows examined and filtering behavior.

### 5. Regular Expression Resource Limits

MySQL provides regex resource-control settings such as:

- regexp_time_limit
- regexp_stack_limit

These help constrain expensive regex operations.

They are particularly relevant when patterns are supplied dynamically.

The original problem uses a fixed and relatively simple pattern.

## Edge Cases

| Email | Expected Result |
|-------|-----------------|
| a@leetcode.com | Valid |
| A@leetcode.com | Valid |
| Ishan_123@leetcode.com | Valid |
| amit.singh@leetcode.com | Valid |
| amit-kumar@leetcode.com | Valid |
| amit-@leetcode.com | Valid |
| a..b@leetcode.com | Valid under problem rules |
| a.@leetcode.com | Valid under problem rules |
| 1amit@leetcode.com | Invalid |
| _amit@leetcode.com | Invalid |
| .amit@leetcode.com | Invalid |
| -amit@leetcode.com | Invalid |
| amit#123@leetcode.com | Invalid |
| amit+123@leetcode.com | Invalid |
| amit@leetcode.COM | Invalid |
| amit@LEETCODE.com | Invalid |
| amit@leetcodeXcom | Invalid |
| amit@leetcode.com.in | Invalid |
| amit@gmail.com | Invalid |
| @leetcode.com | Invalid |
| amit | Invalid |
| amit@@leetcode.com | Invalid |
| Empty string | Invalid |
| NULL | Excluded |
| Leading or trailing spaces | Invalid |

These rules are specific to LeetCode 1517.

Some addresses rejected here may be legitimate under broader real-world email standards.

## Connection With DSA and Competitive Programming

The same problem can be solved using direct character validation without regular expressions.

The algorithm is:

1. Check the exact domain suffix.
2. Ensure the prefix is nonempty.
3. Validate its first character.
4. Validate every remaining prefix character.

## C++ Approach 1: Manual Validation

```cpp
#include <bits/stdc++.h>
using namespace std;

bool isEnglishLetter(char c) {
    return (c >= 'a' && c <= 'z') ||
           (c >= 'A' && c <= 'Z');
}

bool isAllowedCharacter(char c) {
    return isEnglishLetter(c) ||
           (c >= '0' && c <= '9') ||
           c == '_' ||
           c == '.' ||
           c == '-';
}

bool isValidEmail(const string& mail) {

    const string domain = "@leetcode.com";

    // At least one prefix character is required
    if (mail.size() <= domain.size()) {
        return false;
    }

    size_t prefixLength =
        mail.size() - domain.size();

    // Check the exact lowercase domain
    if (mail.compare(prefixLength,
                     domain.size(),
                     domain) != 0) {
        return false;
    }

    // Validate the first character
    if (!isEnglishLetter(mail[0])) {
        return false;
    }

    // Validate all remaining prefix characters
    for (size_t i = 1; i < prefixLength; i++) {

        if (!isAllowedCharacter(mail[i])) {
            return false;
        }
    }

    return true;
}
```

### Dry Run

Input:

Ishan_123@leetcode.com

Domain comparison:

@leetcode.com == @leetcode.com

First character:

I -> Valid letter

Remaining prefix:

shan_123

Every character is permitted.

Result:

true

For:

winston@leetcode.COM

The exact domain comparison fails.

Result:

false

### Complexity

Time Complexity: O(L)

Auxiliary Space Complexity: O(1)

Here, L is the length of the email.

The domain has a fixed length.

## C++ Approach 2: Regular Expression

```cpp
#include <bits/stdc++.h>
using namespace std;

bool isValidEmail(const string& mail) {

    static const regex pattern(
        R"(^[a-zA-Z][a-zA-Z0-9_.-]*@leetcode[.]com$)"
    );

    return regex_match(mail, pattern);
}
```

regex_match checks the complete input.

By contrast, regex_search checks whether any portion of the input matches the pattern.

C++ regex matching is case-sensitive by default unless configured otherwise.

The static pattern avoids reconstructing the regex object on every call.

## SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| REGEXP_LIKE() | regex_match() with an anchored pattern |
| Character class | Character-range condition |
| * quantifier | Repeated character-validation loop |
| ^ anchor | Start-of-string validation |
| $ anchor | End-of-string validation |
| Case-sensitive matching | Exact string comparison |
| WHERE | Conditional filtering |
| Literal domain comparison | string::compare() |
| NULL email | Optional or missing string representation |

## Connection With Finite State Machines

A regular expression describes a regular language.

This particular validation pattern can be modeled using a finite state machine.

```mermaid
flowchart TD
    A[Start] -->|English letter| B[Valid prefix]
    B -->|Permitted prefix character| B
    B -->|At sign| C[Match lowercase domain]
    C -->|Exact leetcode.com and end of input| D[Accept]
    A -->|Invalid first character| E[Reject]
    B -->|Invalid prefix character| E
    C -->|Incorrect domain| E
```

The domain-matching state is a simplified representation of several character-by-character states.

A complete finite automaton would maintain a separate state for each expected domain character.

This illustrates the relationship between:

- Regular expressions.
- Regular languages.
- Deterministic finite automata.
- Lexical analysis.
- Compiler token validation.

## Interview Follow-up Questions

### 1. Why use regular expressions?

They describe structured character-level validation requirements compactly.

### 2. Why use two character classes?

The first character has stricter rules than the remaining prefix.

### 3. Why use a-zA-Z?

Both lowercase and uppercase English letters are permitted.

### 4. Why use the asterisk quantifier?

The remaining prefix may contain zero characters.

### 5. What is the difference between * and +?

* permits zero or more occurrences.

+ requires at least one occurrence.

### 6. Why is a single-letter prefix valid?

The first letter is mandatory, while the remaining prefix is optional.

### 7. What does the beginning anchor do?

It constrains matching to the beginning of the string.

### 8. What does the ending anchor do?

It constrains matching to an end position.

For strict handling of final line terminators in ICU, use \z.

### 9. Why use [.]?

It matches a literal period rather than an arbitrary character.

### 10. What is the difference between . and [.]?

The first is a regex wildcard.

The second matches a literal period.

### 11. Why place the hyphen at the end of the character class?

It prevents the hyphen from being interpreted as a range operator.

### 12. Why did the original submission fail?

The active MySQL comparison configuration allowed case-insensitive regex matching.

### 13. Which failed input exposed the problem?

winston@leetcode.COM

### 14. How was the issue fixed?

By using REGEXP_LIKE() with the c match-type flag.

### 15. What does the c flag mean?

Case-sensitive matching.

### 16. What does the i flag mean?

Case-insensitive matching.

### 17. Does case-sensitive matching prohibit uppercase prefix letters?

No.

The pattern explicitly permits uppercase letters.

### 18. What is a collation?

A set of rules controlling textual comparison and ordering.

### 19. What is the difference between character set and collation?

A character set defines representation.

A collation defines comparison behavior.

### 20. Why not use LOWER(mail)?

It would transform an invalid uppercase domain before validation.

### 21. Can LIKE solve this problem conveniently?

Not by itself.

LIKE cannot directly express all required character classes and repetitions.

### 22. What happens if the email is NULL?

REGEXP_LIKE() returns NULL, and WHERE excludes the record.

### 23. Is SELECT * acceptable?

Yes.

The required output contains every column of Users.

### 24. Is DISTINCT required?

No.

The user_id primary key identifies each user, and each qualifying input row is returned once.

### 25. Is ORDER BY required?

No.

The result is permitted in any order.

### 26. What is a negated character class?

A character class beginning with ^ that matches characters outside its specified set.

Example:

```regex
[^0-9]
```

### 27. How would you validate exactly six digits?

```regex
^[0-9]{6}$
```

### 28. How would you validate a username containing 3 to 20 permitted characters and starting with a letter?

```regex
^[a-zA-Z][a-zA-Z0-9_]{2,19}$
```

The first letter contributes one character.

The remaining portion contributes between 2 and 19 characters.

### 29. How would you extract the domain of a validated email?

```sql
SELECT user_id,
       SUBSTRING_INDEX(mail, '@', -1) AS domain
FROM Users;
```

Validation should precede extraction when malformed addresses may exist.

### 30. How would you extract the email prefix?

```sql
SELECT user_id,
       SUBSTRING_INDEX(mail, '@', 1) AS prefix
FROM Users;
```

### 31. How would you count valid emails?

```sql
SELECT COUNT(*) AS valid_emails
FROM Users
WHERE REGEXP_LIKE(
    mail,
    '^[a-zA-Z][a-zA-Z0-9_.-]*@leetcode[.]com$',
    'c'
);
```

### 32. How would you retrieve invalid emails?

```sql
SELECT *
FROM Users
WHERE mail IS NULL
   OR NOT REGEXP_LIKE(
       mail,
       '^[a-zA-Z][a-zA-Z0-9_.-]*@leetcode[.]com$',
       'c'
   );
```

The explicit NULL condition includes missing email values in the invalid population.

### 33. How would you classify every email without filtering records?

Use CASE with REGEXP_LIKE() to produce a validation-status column.

### 34. What is the difference between regex_match and regex_search in C++?

regex_match requires the entire input to match.

regex_search looks for a matching portion.

### 35. Can an ordinary database index efficiently solve arbitrary regex searches?

Not generally.

Index usefulness depends on whether the pattern can be transformed into an efficient indexed access condition.

### 36. Does regex validation prove an email account exists?

No.

It validates syntax, not account existence or ownership.

### 37. What is the purpose of email verification?

To establish that a user can receive a verification link or code at the supplied address.

### 38. Is this regex a universal real-world email validator?

No.

It intentionally enforces the narrower rules defined by LeetCode.

### 39. What is a finite automaton?

A computational model containing a finite set of states and transitions that process input symbols.

### 40. How are regular expressions related to finite automata?

Classical regular expressions describe regular languages recognizable by finite automata.

Some modern regex engines also support extensions beyond classical regular expressions.

### 41. What is regex backtracking?

A matching strategy that revisits earlier decisions when a later portion of a pattern fails.

### 42. What is ReDoS?

Regular Expression Denial of Service.

Certain expensive regex patterns can consume excessive computational resources on specially constructed inputs.

### 43. Is every regex vulnerable to catastrophic backtracking?

No.

Risk depends on pattern structure, engine behavior and input.

The fixed pattern used here avoids nested ambiguous repetition.

### 44. How would you implement email validation for millions of users?

Validate new records before storage, use tested validation libraries, preserve validation status when appropriate and perform controlled data-quality audits.

## Advanced Extension: Email Validation Report

```sql
SELECT user_id,
       name,
       mail,

       CASE
           WHEN mail IS NULL THEN 'Missing Email'

           WHEN REGEXP_LIKE(
               mail,
               '^[a-zA-Z][a-zA-Z0-9_.-]*@leetcode[.]com$',
               'c'
           ) THEN 'Valid'

           ELSE 'Invalid'
       END AS validation_status

FROM Users;
```

This returns every user along with a validation status.

It is useful for data-quality reporting rather than filtering.

## Advanced Extension: Count Valid and Invalid Emails

```sql
SELECT COUNT(*) AS total_users,

       COUNT(
           CASE
               WHEN REGEXP_LIKE(
                   mail,
                   '^[a-zA-Z][a-zA-Z0-9_.-]*@leetcode[.]com$',
                   'c'
               )
               THEN 1
           END
       ) AS valid_emails,

       COUNT(
           CASE
               WHEN mail IS NULL
                 OR NOT REGEXP_LIKE(
                     mail,
                     '^[a-zA-Z][a-zA-Z0-9_.-]*@leetcode[.]com$',
                     'c'
                 )
               THEN 1
           END
       ) AS invalid_emails

FROM Users;
```

This combines regular expressions with conditional aggregation.

Missing emails are classified as invalid for this hypothetical report.

## Production System Design: Email Validation and Verification

This section is a hypothetical production extension.

It is not part of the original LeetCode solution.

A user-registration system should distinguish between:

1. Syntax validation.
2. Domain validation.
3. Account-identity rules.
4. Email ownership verification.
5. Database integrity.

### Suggested User Schema

```sql
CREATE TABLE UserAccounts (
    user_id BIGINT PRIMARY KEY,

    email VARCHAR(254) NOT NULL,

    email_verified_at DATETIME NULL,

    created_at DATETIME NOT NULL
        DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_user_email UNIQUE (email)
);
```

The uniqueness rule must match the application's account-identity policy and collation.

Real email domains are generally case-insensitive.

The lowercase-only domain requirement belongs specifically to this coding exercise.

### Registration Workflow

```mermaid
flowchart TD
    A[Registration request] --> B[Validate input syntax]
    B -->|Invalid| C[Reject request]
    B -->|Valid| D[Create unverified account]
    D --> E[Send verification link or code]
    E --> F[User completes verification]
    F --> G[Mark email as verified]
```

### Production Considerations

- Use an appropriate email-validation library.
- Do not assume syntax validation proves ownership.
- Enforce database uniqueness where required.
- Handle verification tokens securely.
- Apply expiration and single-use rules.
- Rate-limit verification requests.
- Prevent account enumeration.
- Avoid unsafe user-controlled regex patterns.
- Use parameterized queries.
- Preserve original data according to the application policy.

## Relationship With Previous Problems

### 1527. Patients With a Condition

Introduced boundary-aware pattern matching.

The current problem extends regex matching to complete structured-string validation.

### 1667. Fix Names in a Table

Introduced uppercase and lowercase transformations.

The current problem distinguishes case transformation from case-sensitive validation.

### 196. Delete Duplicate Emails

Focused on removing repeated email records.

The current problem focuses on determining whether email values satisfy a validation rule.

These are separate aspects of data quality.

### 1484. Group Sold Products By The Date

Discussed how collation affects textual equality and ordering.

The current problem demonstrates how comparison configuration can also influence regex validation.

### 1907. Count Salary Categories

Introduced conditional aggregation.

The email-validation report applies the same technique to valid and invalid records.

## Key Takeaways

- Regular expressions provide structured pattern validation.
- Character classes define permitted characters.
- The first character may require different validation rules.
- Quantifiers control the number of permitted occurrences.
- The asterisk permits an empty remaining prefix.
- Anchors constrain the matching boundaries.
- A literal period must be distinguished from a wildcard.
- Hyphen placement matters inside character classes.
- REGEXP matching can depend on collation.
- REGEXP_LIKE() permits explicit case-sensitive matching.
- The c flag resolves the failed uppercase-domain test case.
- NULL comparisons require careful handling.
- Validation should not silently transform invalid input.
- Modern MySQL regex functions use Unicode-aware ICU matching.
- Classical regex patterns relate to finite automata.
- Regex complexity depends on the engine and pattern.
- Manual character validation provides a linear-scan DSA equivalent.
- Email syntax validation and ownership verification are different.
- LeetCode validation rules are not universal email standards.

## References

- [LeetCode Problem](https://leetcode.com/problems/find-users-with-valid-e-mails/)
- [Original Submission](https://leetcode.com/problems/find-users-with-valid-e-mails/submissions/2216118888/)
- [Corrected Submission](https://leetcode.com/problems/find-users-with-valid-e-mails/submissions/2216120425/)
- [MySQL Regular Expressions](https://dev.mysql.com/doc/refman/8.4/en/regexp.html)
- [MySQL Pattern Matching](https://dev.mysql.com/doc/refman/8.4/en/pattern-matching.html)
- [MySQL Character Sets and Collations](https://dev.mysql.com/doc/refman/8.4/en/charset.html)
