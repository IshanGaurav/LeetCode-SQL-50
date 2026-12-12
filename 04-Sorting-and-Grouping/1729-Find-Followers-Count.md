# 1729. Find Followers Count

## Problem Link

[LeetCode - Find Followers Count](https://leetcode.com/problems/find-followers-count/)

**Difficulty:** Easy

**SQL Concepts:** GROUP BY, COUNT(), ORDER BY, ASC, DESC, DISTINCT, Composite Primary Keys, Directional Relationships, Self Joins, Social Network Analytics, Graph Representation, Aggregate Functions

## Problem Understanding

We are given the following table:

### Followers

| Column      | Data Type |
|-------------|-----------|
| user_id     | int       |
| follower_id | int       |

- (user_id, follower_id) is the composite primary key.
- Each record represents a follower relationship.
- follower_id represents the person following user_id.
- A user may have multiple followers.
- A person may follow multiple users.

For every user represented in the user_id column,
we need to calculate their total number of followers.

The output must contain:

- user_id
- followers_count

The result must be sorted by user_id in ascending order.

## Intuition

The Followers table stores individual relationships
between users.

Whenever someone follows a user, a corresponding
record exists in the Followers table.

For example, the record:

user_id = 10
follower_id = 20

means that user 20 follows user 10.

If multiple people follow user 10, multiple records
will contain user_id = 10.

Therefore, we can group records according to user_id
and count the follower IDs within each group.

GROUP BY user_id creates a separate group for every
user who has at least one recorded follower.

COUNT(follower_id) calculates the number of followers
belonging to that user.

Finally, ORDER BY user_id sorts the results in the
required ascending order.

Since the composite primary key prevents repeated
user-follower combinations, DISTINCT is unnecessary.

## Observations

- Every row represents one follower relationship.
- A user may appear multiple times in user_id.
- A follower may follow multiple different users.
- Follower relationships are directional.
- If A follows B, it does not necessarily mean
  that B follows A.
- GROUP BY user_id creates one group per followed user.
- COUNT(follower_id) counts the followers in each group.
- follower_id is part of the composite primary key.
- Therefore, follower_id cannot be NULL.
- COUNT(*) and COUNT(follower_id) are equivalent.
- COUNT(DISTINCT follower_id) is also equivalent
  because each user-follower pair is unique.
- DISTINCT is unnecessary for this problem.
- GROUP BY follower_id would calculate following counts.
- GROUP BY does not guarantee sorted output.
- ORDER BY user_id is necessary.
- ASC is the default sorting direction.
- No JOIN, subquery or window function is required.
- Users appearing only in follower_id do not produce
  separate groups in the original query.
- Reporting all registered users, including users with
  zero followers, would require a different population
  definition or an additional Users table.

## Approach

1. Access the Followers table.
2. Retrieve the user_id column.
3. Group all records according to user_id.
4. Count the follower_id values within each group.
5. Assign the alias followers_count to the count.
6. Sort the resulting records by user_id.
7. Return the user IDs and their follower counts.

## Dry Run

### Example Input: Followers

| user_id | follower_id |
|---------|-------------|
| 3       | 1           |
| 1       | 2           |
| 2       | 1           |
| 1       | 3           |
| 3       | 2           |
| 1       | 4           |
| 4       | 1           |
| 3       | 5           |
| 3       | 4           |

There are nine follower relationships.

The records are intentionally unordered to
demonstrate the importance of ORDER BY.

### Step 1: Understand the Relationships

The records represent the following relationships:

User 1 is followed by:

- User 2
- User 3
- User 4

User 2 is followed by:

- User 1

User 3 is followed by:

- User 1
- User 2
- User 5
- User 4

User 4 is followed by:

- User 1

User 5 follows user 3 but has no recorded followers.

### Step 2: Apply GROUP BY

```sql
group by user_id
```

Create a separate group for every user_id.

| user_id | Follower IDs |
|---------|--------------|
| 3       | 1, 2, 5, 4   |
| 1       | 2, 3, 4      |
| 2       | 1            |
| 4       | 1            |

The order shown is illustrative.

GROUP BY does not guarantee a particular
ordering of these groups.

### Step 3: Apply COUNT(follower_id)

```sql
count(follower_id) as followers_count
```

User 1:

COUNT(2, 3, 4) = 3

User 2:

COUNT(1) = 1

User 3:

COUNT(1, 2, 5, 4) = 4

User 4:

COUNT(1) = 1

### Intermediate Result

| user_id | followers_count |
|---------|-----------------|
| 3       | 4               |
| 1       | 3               |
| 2       | 1               |
| 4       | 1               |

The correct follower counts have been calculated.

However, the required output must be sorted
according to user_id.

### Step 4: Apply ORDER BY

```sql
order by user_id
```

Since ASC is the default sorting direction,
the records are arranged by ascending user ID.

### Final Output

| user_id | followers_count |
|---------|-----------------|
| 1       | 3               |
| 2       | 1               |
| 3       | 4               |
| 4       | 1               |

Notice that user 5 does not appear in the result.

Although user 5 follows another person,
there is no record containing user_id = 5.

The original query reports users represented
in the user_id column.

## SQL Solution

```sql
# Write your MySQL query statement below

-- Retrieve each user and count their followers
select user_id, count(follower_id) as followers_count

from
Followers

-- Calculate the follower count independently for each user
group by user_id

-- Sort users in ascending order of user ID
order by user_id
```

The original SQL logic has been preserved.

## Important Concept 1: Directional Relationships

A follower relationship is directional.

Consider the following record:

| user_id | follower_id |
|---------|-------------|
| 10      | 20          |

This means:

User 20 follows User 10.

It does not mean that user 10 follows user 20.

For both users to follow each other, two separate
records must exist.

| user_id | follower_id |
|---------|-------------|
| 10      | 20          |
| 20      | 10          |

This represents a mutual following relationship.

Understanding the direction of a relationship
is essential before selecting grouping and
counting columns.

## Important Concept 2: Followers vs Following

These are two different metrics.

### Followers

The number of people who follow a particular user.

```sql
select user_id,
       count(follower_id) as followers_count
from Followers
group by user_id;
```

### Following

The number of people a particular user follows.

```sql
select follower_id as user_id,
       count(user_id) as following_count
from Followers
group by follower_id;
```

### Comparison

Using the dry-run example:

| User | Followers | Following |
|------|-----------|-----------|
| 1    | 3         | 3         |
| 2    | 1         | 2         |
| 3    | 4         | 1         |
| 4    | 1         | 2         |
| 5    | 0         | 1         |

The table above conceptually includes every user
appearing in either relationship column.

The original query only calculates followers
for users appearing in user_id.

Followers and following counts are not
necessarily equal for an individual user.

## Important Concept 3: Graph Representation

A social network can be represented using a
directed graph.

- Vertex: A user.
- Directed edge: A follower relationship.

For example:

```text
User 2 ------> User 1
User 3 ------> User 1
User 4 ------> User 1
```

The arrow points from the follower
toward the followed user.

User 1 has three incoming edges.

Therefore, user 1 has three followers.

### In-Degree

The number of incoming edges associated with
a vertex.

In a social network:

In-Degree = Followers Count

### Out-Degree

The number of outgoing edges associated with
a vertex.

In a social network:

Out-Degree = Following Count

The original SQL query calculates the
in-degree of every user having incoming edges.

This connects SQL aggregation with graph theory
and data structures.

## Important Concept 4: GROUP BY

GROUP BY divides records into groups based
on specified column values.

```sql
group by user_id
```

This creates a separate group for each user.

Consider:

| user_id | follower_id |
|---------|-------------|
| 1       | 2           |
| 1       | 3           |
| 1       | 4           |
| 2       | 3           |

After grouping:

User 1:

Followers = {2, 3, 4}

User 2:

Followers = {3}

COUNT() is evaluated independently
within each group.

### Without GROUP BY

```sql
select count(follower_id)
from Followers;
```

This calculates the total number of follower
relationships across the entire table.

It does not calculate individual follower counts.

## Important Concept 5: COUNT()

COUNT() is an aggregate function used
to count records or non-NULL values.

| Expression | Meaning |
|------------|---------|
| COUNT(*) | Counts every row |
| COUNT(1) | Counts every row |
| COUNT(column) | Counts non-NULL column values |
| COUNT(DISTINCT column) | Counts unique non-NULL values |

### Illustrative Example

Consider these values:

1, 2, 2, 3, NULL

COUNT(*) = 5

COUNT(follower_id) = 4

COUNT(DISTINCT follower_id) = 3

However, the original Followers table prevents
NULL follower IDs and duplicate user-follower
combinations through its primary key.

Therefore, all three forms produce equivalent
counts within each user group.

## Important Concept 6: Composite Primary Key

The Followers table contains:

```sql
PRIMARY KEY (user_id, follower_id)
```

A composite primary key guarantees uniqueness
of the entire combination.

### Valid Records

| user_id | follower_id |
|---------|-------------|
| 1       | 2           |
| 1       | 3           |
| 4       | 2           |
| 2       | 1           |

Every user-follower combination is unique.

The same follower can follow multiple users.

A user can also follow someone who follows them.

### Invalid Duplicate

If the following record already exists:

(1, 2)

Inserting another:

(1, 2)

would violate the primary key constraint.

Therefore, user 2 cannot be counted twice
as a follower of user 1 under this schema.

## Important Concept 7: Why DISTINCT Is Unnecessary

Consider:

```sql
count(distinct follower_id)
```

This counts unique follower IDs.

However, after grouping by user_id,
every follower_id is already unique
within its group.

For example:

| user_id | follower_id |
|---------|-------------|
| 1       | 2           |
| 1       | 3           |
| 1       | 4           |

COUNT(follower_id) = 3

COUNT(DISTINCT follower_id) = 3

DISTINCT does not change the result.

### When Would DISTINCT Become Necessary?

Suppose a hypothetical system stored
multiple follow events for the same pair.

| user_id | follower_id | event_id |
|---------|-------------|----------|
| 1       | 2           | 101      |
| 1       | 2           | 102      |
| 1       | 3           | 103      |

COUNT(follower_id) = 3

COUNT(DISTINCT follower_id) = 2

If all records represented currently valid
relationships, DISTINCT would prevent overcounting.

However, in a real follow-unfollow event history,
we would also need to determine the current
state of each relationship.

Simply counting distinct historical followers
would not necessarily produce the current count.

## Important Concept 8: ORDER BY

ORDER BY sorts the final result.

### Syntax

```sql
order by column_name asc
```

or:

```sql
order by column_name desc
```

ASC means ascending order.

DESC means descending order.

In the original query:

```sql
order by user_id
```

is equivalent to:

```sql
order by user_id asc
```

### Example

Unsorted user IDs:

3, 1, 4, 2

Ascending order:

1, 2, 3, 4

Descending order:

4, 3, 2, 1

The problem requires ascending user ID order,
not descending follower count order.

## Important Concept 9: GROUP BY vs ORDER BY

| Feature | GROUP BY | ORDER BY |
|---------|----------|----------|
| Purpose | Groups related records | Sorts result records |
| Used with aggregates | Commonly | Can be |
| Collapses records | Yes, generally | No |
| Guarantees output order | No | Yes, by specified keys |
| Original query column | user_id | user_id |

Although both clauses use user_id,
they perform different operations.

GROUP BY calculates one result per user.

ORDER BY ensures the result appears
in the required sequence.

Never assume GROUP BY automatically sorts
the final result.

## Important Concept 10: Multi-Column Sorting

Suppose the modified requirement is to rank
users by their number of followers.

```sql
select user_id,
       count(*) as followers_count
from Followers
group by user_id
order by followers_count desc, user_id asc;
```

The first sorting column determines
the primary ordering.

The second column resolves ties.

Using the dry-run example:

| user_id | followers_count |
|---------|-----------------|
| 3       | 4               |
| 1       | 3               |
| 2       | 1               |
| 4       | 1               |

Users 2 and 4 both have one follower.

Ascending user_id resolves their tie.

This is a different sorting requirement
from the original problem.

## Important Concept 11: Data Granularity

Data granularity describes what one row
represents at a particular query stage.

### Original Table

One row represents one follower relationship.

### After GROUP BY

One row represents one followed user.

### Final Result

One row represents a followed user and
their total follower count.

```text
Individual Follower Relationships
                |
                v
        GROUP BY user_id
                |
                v
       COUNT(follower_id)
                |
                v
        ORDER BY user_id
                |
                v
       User-Level Summary
```

Understanding data granularity prevents
counting relationships when the requirement
is to count unique users.

## Important Concept 12: Self-Referencing Relationships

In a production social network, both
user_id and follower_id would typically
reference a Users table.

An illustrative schema is:

```sql
create table Users (
    user_id int primary key,
    username varchar(100) not null
);

create table Followers (
    user_id int not null,
    follower_id int not null,

    primary key (user_id, follower_id),

    foreign key (user_id)
        references Users(user_id),

    foreign key (follower_id)
        references Users(user_id)
);
```

Both foreign keys reference the same
user entity.

This represents a many-to-many relationship
between users.

One user can have many followers.

One user can follow many other users.

The Followers table acts as a relationship
or junction table.

This schema is a production extension,
not an additional requirement of the
original LeetCode problem.

## Important Concept 13: Primary Key vs Foreign Key

### Primary Key

Uniquely identifies a record.

In Followers:

```sql
primary key (user_id, follower_id)
```

### Foreign Key

Maintains referential integrity by ensuring
that a referenced user exists.

For example:

```sql
foreign key (follower_id)
references Users(user_id)
```

### Comparison

| Feature | Primary Key | Foreign Key |
|---------|-------------|-------------|
| Ensures uniqueness | Yes | Not necessarily |
| Can contain repeated values | No, as a complete key | Yes |
| Identifies a record | Yes | References a record |
| Can be composite | Yes | Yes |

A column may participate in both a
primary key and a foreign key.

## Important Concept 14: Users With Zero Followers

GROUP BY can only create groups represented
in the source records.

Suppose the registered users are:

1, 2, 3, 4, 5

But Followers contains:

| user_id | follower_id |
|---------|-------------|
| 1       | 2           |
| 1       | 3           |
| 2       | 1           |

The original query returns:

| user_id | followers_count |
|---------|-----------------|
| 1       | 2               |
| 2       | 1               |

Users 3, 4 and 5 do not appear.

To include every registered user, we would
need the Users master table.

```sql
select u.user_id,
       count(f.follower_id) as followers_count
from Users u
left join Followers f
on u.user_id = f.user_id
group by u.user_id
order by u.user_id;
```

### Extended Output

| user_id | followers_count |
|---------|-----------------|
| 1       | 2               |
| 2       | 1               |
| 3       | 0               |
| 4       | 0               |
| 5       | 0               |

LEFT JOIN preserves users who have
no matching follower relationships.

COUNT(f.follower_id) ignores NULL-padded
records and returns zero.

Using COUNT(*) would incorrectly count
an unmatched LEFT JOIN record as one.

This is similar to the counting technique
used in Students and Examinations.

## Important Concept 15: Total Followers vs Total Relationships

Every relationship contributes:

- One incoming edge to the followed user.
- One outgoing edge to the follower.

Therefore, across the complete network:

Sum of Followers Counts
=
Sum of Following Counts
=
Total Number of Relationships

Using the dry-run example:

Total Followers:

3 + 1 + 4 + 1 + 0 = 9

Total Following:

3 + 2 + 1 + 2 + 1 = 9

Total Relationships = 9

This is a useful mathematical property
of directed graphs.

However, these totals do not represent
the number of unique users in the network.

## Alternative Approach 1: COUNT(*)

```sql
select user_id,
       count(*) as followers_count
from Followers
group by user_id
order by user_id;
```

Since each record represents one unique
follower relationship, counting rows is sufficient.

This is equivalent to the original solution.

## Alternative Approach 2: COUNT(DISTINCT)

```sql
select user_id,
       count(distinct follower_id) as followers_count
from Followers
group by user_id
order by user_id;
```

This explicitly counts unique followers.

It is correct but redundant under the
composite primary key constraint.

## Alternative Approach 3: Common Table Expression

```sql
with follower_counts as (
    select user_id,
           count(follower_id) as followers_count
    from Followers
    group by user_id
)
select user_id, followers_count
from follower_counts
order by user_id;
```

The CTE separates aggregation from sorting.

This can be useful when additional processing
is required after calculating follower counts.

However, it is unnecessary for the original
problem.

## Alternative Approach 4: Window Function

```sql
select distinct user_id,
       count(follower_id) over (
           partition by user_id
       ) as followers_count
from Followers
order by user_id;
```

### How It Works

The window function calculates follower counts
without collapsing the original records.

Consider:

| user_id | follower_id | followers_count |
|---------|-------------|-----------------|
| 1       | 2           | 3               |
| 1       | 3           | 3               |
| 1       | 4           | 3               |

All three records are preserved.

SELECT DISTINCT then reduces them to:

| user_id | followers_count |
|---------|-----------------|
| 1       | 3               |

DISTINCT is necessary in this alternative
because the window function does not
collapse individual records.

The original GROUP BY solution is simpler.

## Alternative Approach 5: Correlated Subquery

```sql
select u.user_id,
       (
           select count(*)
           from Followers f
           where f.user_id = u.user_id
       ) as followers_count
from (
    select distinct user_id
    from Followers
) u
order by u.user_id;
```

The outer derived table retrieves
unique user IDs.

For each user, the correlated subquery
calculates the number of follower records.

This is logically valid but more complex
than a direct grouped aggregation.

Actual execution depends on indexes and
optimizer transformations.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| COUNT(follower_id) | Original direct solution |
| COUNT(*) | Concise row counting |
| COUNT(DISTINCT) | Defensive duplicate handling |
| CTE | Separates processing stages |
| Window Function | Preserves individual records |
| Correlated Subquery | Explicit per-user calculation |

The original approach is appropriate
and does not require logical optimization.

## Common Incorrect Approach 1: Grouping by follower_id

```sql
select follower_id,
       count(user_id) as followers_count
from Followers
group by follower_id;
```

This calculates how many users each
person follows.

It calculates following counts rather
than follower counts.

Correct grouping:

```sql
group by user_id
```

## Common Incorrect Approach 2: Missing GROUP BY

```sql
select user_id,
       count(follower_id)
from Followers;
```

This does not calculate an independent
count for each user.

It may also be rejected when MySQL's
ONLY_FULL_GROUP_BY mode is enabled.

## Common Incorrect Approach 3: Grouping by Both Columns

```sql
select user_id,
       count(follower_id) as followers_count
from Followers
group by user_id, follower_id;
```

Every group represents one unique
follower relationship.

Since the composite primary key guarantees
uniqueness, every group has exactly one row.

The resulting counts would all be 1.

## Common Incorrect Approach 4: Counting Distinct user_id

```sql
select user_id,
       count(distinct user_id) as followers_count
from Followers
group by user_id;
```

Every group already represents one user.

Therefore, COUNT(DISTINCT user_id)
returns 1 for every group.

The required counting entity is follower_id.

## Common Incorrect Approach 5: Using SUM(follower_id)

```sql
select user_id,
       sum(follower_id) as followers_count
from Followers
group by user_id;
```

Follower IDs are identifiers rather
than quantities.

For follower IDs 2, 3 and 4:

SUM(follower_id) = 9

COUNT(follower_id) = 3

The correct follower count is 3.

## Common Incorrect Approach 6: Missing ORDER BY

```sql
select user_id,
       count(follower_id) as followers_count
from Followers
group by user_id;
```

The calculated counts are correct.

However, the query does not guarantee
the required ascending user ID order.

GROUP BY is not a substitute for ORDER BY.

## Common Incorrect Approach 7: Sorting by Follower Count

```sql
order by followers_count desc
```

This ranks users by popularity.

The original problem requires sorting
by user_id instead.

Correct:

```sql
order by user_id
```

## Common Incorrect Approach 8: Using HAVING Unnecessarily

```sql
having count(follower_id) > 1
```

This removes users who have exactly
one follower.

The original problem does not specify
a minimum follower threshold.

Therefore, HAVING is unnecessary.

## Common Incorrect Approach 9: Confusing COUNT and DISTINCT

```sql
select distinct user_id, follower_id
from Followers;
```

This returns individual relationships.

It does not calculate the total
follower count for each user.

The composite primary key already
guarantees uniqueness of these pairs.

## Common Incorrect Approach 10: Counting LEFT JOIN Rows

Suppose we extend the problem to include
registered users with zero followers.

```sql
select u.user_id,
       count(*) as followers_count
from Users u
left join Followers f
on u.user_id = f.user_id
group by u.user_id;
```

For a user with no followers,
LEFT JOIN produces one NULL-padded row.

COUNT(*) counts that row as 1.

This incorrectly reports one follower.

Correct:

```sql
count(f.follower_id)
```

## Logical Query Execution Order

The written order is:

1. SELECT
2. FROM
3. GROUP BY
4. ORDER BY

The simplified logical processing order is:

1. FROM
2. GROUP BY
3. Aggregate evaluation
4. SELECT
5. ORDER BY

### Step 1: FROM

Access the Followers table.

### Step 2: GROUP BY

Group relationships according to user_id.

### Step 3: Aggregate Evaluation

Calculate COUNT(follower_id) for each group.

### Step 4: SELECT

Return user_id and followers_count.

### Step 5: ORDER BY

Sort results in ascending user ID order.

The physical execution strategy may differ
because of indexes and optimizer decisions.

## Mathematical Proof of Correctness

Let F(u) represent the set of followers
of user u.

For every follower v belonging to F(u),
the Followers table contains a relationship:

(u, v)

The composite primary key ensures that
each such relationship appears at most once.

After grouping by user_id, all records
belonging to a particular user form
one aggregate group.

Therefore:

COUNT(follower_id) = |F(u)|

where |F(u)| represents the number of
followers of user u.

Every represented user receives exactly
one aggregate result.

ORDER BY user_id arranges those results
in the required ascending order.

Hence, the original query is correct
for every valid input.

## Complexity Analysis

Let:

- N = Total number of follower relationships.
- U = Number of distinct user IDs in user_id.

The final result contains U records.

### Step 1: Scan the Followers Table

Assuming a full scan:

Time Complexity: O(N)

### Step 2: Grouping and Counting

One possible algorithm maintains a hash map
from user IDs to follower counts.

For example:

```text
1 -> 3
2 -> 1
3 -> 4
4 -> 1
```

For every relationship:

1. Locate the corresponding user.
2. Increment the user's follower count.

Assuming efficient hash operations:

Expected Time Complexity: O(N)

Auxiliary Space Complexity: O(U)

### Step 3: Sorting

Sort the U aggregated user records.

Comparison-based Sorting Complexity:

O(U log U)

### Overall Expected Time Complexity

Under hash-based aggregation followed
by comparison-based sorting:

O(N + U log U)

### Auxiliary Space Complexity

O(U)

This excludes output storage and
database-specific execution buffers.

### Index-Ordered Aggregation

The existing composite primary key is:

(user_id, follower_id)

Since user_id is the leading column,
the database may process records in
ascending user ID order.

Under a suitable ordered grouping strategy,
the separate output sorting step may
be unnecessary.

A possible overall processing cost is:

O(N)

Actual execution depends on indexes,
aggregation strategies, optimizer choices,
available memory and storage engine behavior.

These are possible algorithmic strategies,
not guaranteed MySQL execution plans.

## Performance Considerations

### 1. Existing Composite Primary Key

```sql
primary key (user_id, follower_id)
```

This index is directly aligned with:

```sql
group by user_id
order by user_id
```

Records are organized by user_id first,
followed by follower_id.

Depending on the execution plan, this
may support efficient grouping and ordering.

### 2. Leftmost Prefix Principle

An index on:

(user_id, follower_id)

can support access patterns beginning
with user_id.

However, it is generally less suitable
for queries filtering only by follower_id.

For example:

```sql
select *
from Followers
where follower_id = 10;
```

A separate reverse-direction index may
be beneficial for such queries.

### 3. Reverse-Direction Index

A production social network may frequently
retrieve the accounts followed by a person.

```sql
create index idx_follower_user
on Followers(follower_id, user_id);
```

This index may support:

- Following-list retrieval.
- Following-count calculations.
- Reverse-direction relationship searches.

The existing primary key supports access
patterns beginning with the followed user.

The reverse index supports access patterns
beginning with the follower.

Both directions are important in social
network applications.

### 4. Avoid Redundant Indexes

Since the primary key already begins
with user_id, creating another index
on the exact same column combination
would be redundant.

An additional user_id-only index should
also not be created without evidence
that the workload benefits from it.

Indexes introduce storage and
write-maintenance overhead.

### 5. Avoid Unnecessary DISTINCT

The primary key guarantees unique
follower relationships.

COUNT(DISTINCT follower_id) introduces
a logically unnecessary deduplication
requirement.

The optimizer may recognize this,
but a performance improvement from
removing DISTINCT is not guaranteed.

### 6. Inspect the Execution Plan

```sql
explain
select user_id,
       count(follower_id) as followers_count
from Followers
group by user_id
order by user_id;
```

EXPLAIN can help identify:

- Table scans.
- Index scans.
- Estimated records examined.
- Grouping strategies.
- Temporary table usage.
- Additional sorting operations.

Where supported, EXPLAIN ANALYZE provides
actual execution statistics.

## Production System Design: Follower Counts at Scale

The following discussion is a hypothetical
extension for system design interviews.

It is not required to solve the LeetCode problem.

### Problem

Imagine a social media platform with
millions of users and billions of
follower relationships.

Repeatedly counting relationships whenever
a profile is opened can become expensive.

### Approach 1: Calculate Counts On Demand

```sql
select count(*)
from Followers
where user_id = 100;
```

Advantages:

- Calculates the count from source records.
- No separate counter synchronization required.
- Simple implementation.

Disadvantages:

- Repeated counting can become expensive.
- Popular profiles may receive frequent reads.
- Large follower lists increase counting work.

### Approach 2: Maintain Precomputed Counters

A Users table could contain:

```sql
create table Users (
    user_id bigint primary key,
    username varchar(100),
    followers_count bigint not null default 0,
    following_count bigint not null default 0
);
```

When a valid new follow relationship
is inserted:

- Increment the followed user's follower count.
- Increment the follower's following count.

When a relationship is removed:

- Decrement the corresponding counters.

The counters must only be changed when
the relationship is actually inserted
or deleted.

Otherwise, duplicate follow requests
could inflate the stored counts.

### Approach 3: Transactions

A follow operation could use a database
transaction:

```sql
start transaction;

insert into Followers(user_id, follower_id)
values (10, 20);

update Users
set followers_count = followers_count + 1
where user_id = 10;

update Users
set following_count = following_count + 1
where user_id = 20;

commit;
```

This example assumes the insert succeeds.

If the relationship already exists or any
operation fails, the application must roll
back the transaction rather than proceed
with counter updates.

Transactions help maintain atomicity
between the relationship and its counters.

### Approach 4: Redis Caching

Frequently accessed follower counts
could be cached using keys such as:

```text
user:10:followers_count
user:10:following_count
```

Advantages:

- Low-latency reads.
- Reduced database workload.
- Useful for frequently visited profiles.

Challenges:

- Cache invalidation.
- Stale values.
- Consistency between cache and database.
- Recovery after cache failures.

### Approach 5: Event-Driven Counter Updates

A large distributed system could publish
events when users follow or unfollow others.

Example events:

```text
UserFollowed
UserUnfollowed
```

A background consumer processes events
and updates follower-count summaries.

The system must consider:

- Duplicate event delivery.
- Idempotency.
- Event ordering.
- Failed event processing.
- Eventual consistency.
- Reconciliation with source relationships.

These are important distributed system
design considerations.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| User has one follower | Count is 1 |
| User has many followers | Count every relationship |
| Multiple users have equal follower counts | Return each separately |
| Same person follows multiple users | Count independently for each user |
| Two users follow each other | Both relationships contribute |
| User IDs are non-consecutive | Process normally |
| Records are unordered | ORDER BY sorts the output |
| Every represented user has one follower | Every count is 1 |
| User appears only in follower_id | No group for that user |
| Followers table is empty | Empty result |
| Duplicate relationship | Prevented by the primary key |
| NULL follower_id | Prevented by the primary key |

A self-follow relationship is not explicitly
prohibited by the stated composite key alone.

The original query would count such a row
if it existed.

A production system may enforce an additional
business rule preventing users from following
themselves.

## Interview Follow-up Questions

### 1. Why did you use GROUP BY user_id?

Each user's follower count must be calculated
independently.

GROUP BY creates one group per followed user.

### 2. What does each record represent?

One directional follower relationship.

The follower_id identifies the person
following user_id.

### 3. What happens if we group by follower_id?

We calculate the number of accounts each
person follows rather than their followers.

### 4. Why use COUNT(follower_id)?

Every follower relationship contributes
one non-NULL follower ID.

Counting these values gives the total
number of followers.

### 5. Can COUNT(*) replace COUNT(follower_id)?

Yes.

follower_id is part of the primary key
and cannot be NULL.

### 6. Is COUNT(DISTINCT follower_id) necessary?

No.

The composite primary key prevents duplicate
user-follower relationships.

### 7. What is the primary key?

```sql
primary key (user_id, follower_id)
```

The combination uniquely identifies
a follower relationship.

### 8. Is user_id individually unique?

No.

A user can have multiple followers.

### 9. Is follower_id individually unique?

No.

A person can follow multiple users.

### 10. Does following someone imply that
they follow you back?

No.

The relationship is directional.

Mutual following requires two separate records.

### 11. Why is ORDER BY required?

The problem specifies ascending user ID order.

GROUP BY does not guarantee output ordering.

### 12. Is ASC mandatory?

No.

ASC is the default sorting direction.

### 13. What is the difference between
GROUP BY and ORDER BY?

GROUP BY creates aggregate groups.

ORDER BY sorts the result records.

### 14. Can ORDER BY reference a SELECT alias?

Yes.

For example:

```sql
order by followers_count desc
```

However, that would produce a different
ordering from the original requirement.

### 15. Can this problem be solved using
window functions?

Yes.

COUNT() OVER(PARTITION BY user_id)
calculates the count while preserving rows.

SELECT DISTINCT can then produce
one record per user.

### 16. What is the relationship between
this problem and graph theory?

A user represents a vertex.

A follow relationship represents
a directed edge.

Follower count represents in-degree.

Following count represents out-degree.

### 17. What type of database relationship
does the Followers table represent?

A many-to-many relationship between users.

The Followers table acts as a junction table.

### 18. How would you find users having
at least 100 followers?

```sql
select user_id,
       count(*) as followers_count
from Followers
group by user_id
having count(*) >= 100
order by user_id;
```

HAVING filters the aggregated user groups.

### 19. How would you find users having
exactly one follower?

```sql
select user_id
from Followers
group by user_id
having count(*) = 1;
```

### 20. How would you find the user with
the highest follower count?

```sql
select user_id,
       count(*) as followers_count
from Followers
group by user_id
order by followers_count desc, user_id asc
limit 1;
```

The secondary sorting column resolves ties.

### 21. How would you find all users tied
for the highest follower count?

```sql
with follower_counts as (
    select user_id,
           count(*) as followers_count
    from Followers
    group by user_id
)
select user_id, followers_count
from follower_counts
where followers_count = (
    select max(followers_count)
    from follower_counts
)
order by user_id;
```

Unlike LIMIT 1, this preserves all ties.

### 22. How would you rank users by popularity?

```sql
with follower_counts as (
    select user_id,
           count(*) as followers_count
    from Followers
    group by user_id
)
select user_id,
       followers_count,
       dense_rank() over (
           order by followers_count desc
       ) as popularity_rank
from follower_counts
order by popularity_rank, user_id;
```

DENSE_RANK() assigns equal ranks to
users with identical follower counts.

### 23. How would you find the top three
distinct follower-count ranks?

```sql
with follower_counts as (
    select user_id,
           count(*) as followers_count
    from Followers
    group by user_id
),
ranked_users as (
    select *,
           dense_rank() over (
               order by followers_count desc
           ) as popularity_rank
    from follower_counts
)
select user_id, followers_count
from ranked_users
where popularity_rank <= 3
order by popularity_rank, user_id;
```

This preserves ties within the top
three distinct popularity levels.

The result may contain more than three users.

### 24. How would you calculate each person's
following count?

```sql
select follower_id as user_id,
       count(user_id) as following_count
from Followers
group by follower_id
order by user_id;
```

Reverse the grouping and counting columns.

### 25. How would you count the total number
of follower relationships?

```sql
select count(*) as total_relationships
from Followers;
```

No GROUP BY is required.

### 26. How would you identify every user
represented anywhere in the Followers table?

```sql
select user_id
from Followers

union

select follower_id
from Followers;
```

UNION removes duplicate user IDs.

This includes users appearing in either
direction of the relationship.

It does not include completely isolated
registered users absent from both columns.

### 27. How would you calculate follower and
following counts together?

```sql
with all_users as (
    select user_id
    from Followers

    union

    select follower_id
    from Followers
),
follower_counts as (
    select user_id,
           count(*) as followers_count
    from Followers
    group by user_id
),
following_counts as (
    select follower_id as user_id,
           count(*) as following_count
    from Followers
    group by follower_id
)
select u.user_id,
       coalesce(f.followers_count, 0)
           as followers_count,
       coalesce(g.following_count, 0)
           as following_count
from all_users u
left join follower_counts f
on u.user_id = f.user_id
left join following_counts g
on u.user_id = g.user_id
order by u.user_id;
```

Both counts are calculated independently
before joining them.

This prevents relationship multiplication
that could occur when raw follower and
following records are joined directly.

### 28. How would you include all registered
users with zero followers?

Assume a separate Users table exists.

```sql
select u.user_id,
       count(f.follower_id) as followers_count
from Users u
left join Followers f
on u.user_id = f.user_id
group by u.user_id
order by u.user_id;
```

LEFT JOIN preserves users without followers.

### 29. How would you find users with no followers?

```sql
select u.user_id
from Users u
where not exists (
    select 1
    from Followers f
    where f.user_id = u.user_id
);
```

This is an anti-join pattern.

The hypothetical Users table defines
the complete registered population.

### 30. How would you find users who follow
each other?

```sql
select f1.user_id,
       f1.follower_id
from Followers f1
join Followers f2
on f1.user_id = f2.follower_id
and f1.follower_id = f2.user_id
where f1.user_id < f1.follower_id;
```

The self join checks whether the reverse
relationship also exists.

The inequality avoids returning both
(A, B) and (B, A).

### 31. How would you find the common followers
of users 1 and 3?

```sql
select follower_id
from Followers
where user_id in (1, 3)
group by follower_id
having count(distinct user_id) = 2;
```

The query identifies followers associated
with both target users.

Using the dry-run example:

User 1 followers = {2, 3, 4}

User 3 followers = {1, 2, 4, 5}

Common followers = {2, 4}

### 32. How would you find the number
of common followers between two users?

```sql
select count(*) as common_followers
from Followers f1
join Followers f2
on f1.follower_id = f2.follower_id
where f1.user_id = 1
and f2.user_id = 3;
```

The join matches identical follower IDs
belonging to both users.

### 33. How would you recommend new accounts
for a user to follow?

One basic recommendation technique
is following-of-following.

```sql
select f2.user_id as suggested_user,
       count(distinct f1.user_id)
           as mutual_connections
from Followers f1
join Followers f2
on f1.user_id = f2.follower_id
where f1.follower_id = 1
and f2.user_id <> 1
and not exists (
    select 1
    from Followers existing
    where existing.follower_id = 1
    and existing.user_id = f2.user_id
)
group by f2.user_id
order by mutual_connections desc,
         suggested_user asc;
```

The query:

1. Retrieves accounts followed by user 1.
2. Finds accounts followed by those accounts.
3. Excludes user 1.
4. Excludes accounts already followed by user 1.
5. Ranks suggestions by intermediate connections.

This is a hypothetical graph-based recommendation
extension, not part of the original problem.

### 34. How would you calculate the average
follower count?

```sql
with follower_counts as (
    select user_id,
           count(*) as followers_count
    from Followers
    group by user_id
)
select round(avg(followers_count), 2)
       as average_followers
from follower_counts;
```

Using the dry-run example:

(3 + 1 + 4 + 1) / 4 = 2.25

This calculates the average across users
having at least one follower.

To include zero-follower users, the
population must be expanded first.

### 35. How would you find users whose follower
count exceeds the average?

```sql
with follower_counts as (
    select user_id,
           count(*) as followers_count
    from Followers
    group by user_id
)
select user_id, followers_count
from follower_counts
where followers_count > (
    select avg(followers_count)
    from follower_counts
)
order by user_id;
```

The scalar subquery calculates the
average follower count.

The outer query filters users exceeding it.

### 36. How would you prevent a user
from following themselves?

A production database can enforce:

```sql
check (user_id <> follower_id)
```

This requires a database version that
enforces CHECK constraints.

The application should also validate
the operation before insertion.

### 37. What index would you use for
the original query?

The existing primary key:

(user_id, follower_id)

is already aligned with the grouping
and sorting requirements.

### 38. What index would support queries
about the accounts a user follows?

```sql
create index idx_follower_user
on Followers(follower_id, user_id);
```

The leading follower_id column supports
reverse-direction lookups.

### 39. How would you prevent duplicate
follow requests?

Use a composite primary key:

(user_id, follower_id)

The application can implement an idempotent
follow operation.

Repeated requests should leave the
relationship present only once.

Stored counters should only be incremented
when a new relationship is actually created.

### 40. Why might a production system
store follower counts separately?

Frequently calculating counts from
billions of relationships may be expensive.

Precomputed counters allow fast reads.

However, they introduce consistency and
synchronization requirements.

### 41. What happens if two users
simultaneously follow the same person?

Both unique follower relationships
should be inserted successfully.

Atomic counter increments, such as:

```sql
set followers_count = followers_count + 1
```

help prevent lost updates.

The relationships and counter updates
must also be coordinated transactionally
or through a reliable event-processing design.

### 42. How would you optimize follower
counts for billions of relationships?

Possible approaches include:

- Appropriate composite indexes.
- Precomputed follower counters.
- Redis caching.
- Database partitioning or sharding.
- Event-driven aggregation.
- Idempotent follow and unfollow operations.
- Periodic counter reconciliation.
- Monitoring high-contention users.

The best design depends on workload,
read-write ratios, consistency requirements
and latency expectations.

## Relationship With Previous Problems

### 596. Classes With at Least 5 Students

Used:

```sql
group by class
having count(student) >= 5
```

Both problems calculate counts within groups.

The classes problem additionally filters
aggregated groups using HAVING.

The followers problem returns every
represented user group without a threshold.

### 2356. Number of Unique Subjects Taught
by Each Teacher

Used:

```sql
count(distinct subject_id)
```

DISTINCT was required because a teacher
could teach the same subject in different
departments.

In the followers problem, the composite
primary key already ensures that each
follower is unique within a user group.

### 1633. Percentage of Users Attended a Contest

Used a composite primary key:

(contest_id, user_id)

After grouping by contest_id, each user
was already unique within the group.

The same principle applies here:

(user_id, follower_id)

After grouping by user_id, follower_id
is already unique within each group.

### 1141. User Activity for the Past 30 Days I

Used COUNT(DISTINCT user_id) to prevent
multiple activities from inflating
daily active-user counts.

The followers problem counts relationships
that are already unique.

Both demonstrate why the schema determines
whether DISTINCT is required.

### 1280. Students and Examinations

Used LEFT JOIN and COUNT(column)
to include combinations having no
matching examination records.

The zero-follower extension uses
the same pattern to preserve users
without follower relationships.

### 570. Managers With at Least 5 Direct Reports

Used a self-referencing relationship
between employees and managers.

The followers problem also involves
relationships between entities of
the same type.

However, follower relationships are
many-to-many and need not form a hierarchy.

### 1070. Product Sales Analysis III

Used RANK() and DENSE_RANK()
to preserve earliest-year ties.

The popularity-ranking extension
uses DENSE_RANK() to preserve ties
between users with equal follower counts.

## Key Takeaways

- Every follower record represents a directional
  relationship.
- Followers and following counts are different.
- GROUP BY user_id calculates follower-level
  summaries for followed users.
- GROUP BY follower_id calculates following counts.
- COUNT(*) counts every row.
- COUNT(column) counts non-NULL values.
- COUNT(DISTINCT column) counts unique non-NULL values.
- Composite primary keys prevent duplicate
  relationship combinations.
- DISTINCT is unnecessary when uniqueness
  is already guaranteed within each group.
- ORDER BY is required when a specific output
  order is requested.
- ASC is the default sorting direction.
- GROUP BY does not guarantee sorting.
- HAVING filters aggregate groups.
- A follower relationship can be represented
  as a directed graph edge.
- Follower count corresponds to in-degree.
- Following count corresponds to out-degree.
- Self joins can identify mutual relationships.
- Junction tables represent many-to-many relationships.
- Foreign keys can enforce referential integrity.
- LEFT JOIN can include users with zero followers.
- COUNT(column) ignores NULL-padded joined records.
- Aggregating before joining can prevent
  inflated relationship counts.
- UNION can combine user IDs from both
  directions of a relationship.
- Composite index column order determines
  available access strategies.
- Reverse-direction indexes can support
  following-list lookups.
- Precomputed counters can improve read performance.
- Transactions help maintain relationship-counter
  consistency.
- Idempotency prevents duplicate follow requests
  from inflating counts.
- Distributed counters introduce additional
  consistency and reconciliation requirements.
- SQL performance depends on the actual
  physical execution plan.
