# 602. Friend Requests II: Who Has the Most Friends

## Problem Link

[LeetCode - Friend Requests II: Who Has the Most Friends](https://leetcode.com/problems/friend-requests-ii-who-has-the-most-friends/)

**Difficulty:** Medium

**SQL Concepts:** UNION ALL, UNION, GROUP BY, COUNT(), ORDER BY, LIMIT, Derived Tables, CTEs, MAX(), SELF JOIN, LEFT JOIN, COALESCE(), DENSE_RANK(), RANK(), Composite Primary Keys, Undirected Graphs, Vertex Degree, Degree Centrality, Social Network Analysis, Query Optimization

## Problem Understanding

We are given the following table:

### RequestAccepted

| Column       | Data Type |
|--------------|-----------|
| requester_id | int       |
| accepter_id  | int       |
| accept_date  | date      |

- (requester_id, accepter_id) is the composite primary key.
- requester_id identifies the person who initiated a request.
- accepter_id identifies the person who accepted it.
- accept_date represents when the friendship was established.

We need to identify the person with the largest
number of friends and return their friend count.

The required output columns are:

- id
- num

The original problem guarantees a unique winner.

The follow-up asks us to return every person tied
for the maximum friend count.

## Intuition

The most important observation is that friendship
is a bidirectional relationship.

If person 1 sends a friend request to person 2
and person 2 accepts it:

- Person 1 becomes a friend of person 2.
- Person 2 becomes a friend of person 1.

Although the request has a direction, the resulting
friendship is undirected.

Consider:

| requester_id | accepter_id |
|--------------|-------------|
| 1            | 2           |
| 1            | 3           |
| 2            | 3           |
| 3            | 4           |

Person 3 appears:

- Once in requester_id.
- Twice in accepter_id.

Therefore, person 3 has three friends.

Counting only requester_id would miss friendships
where the person accepted the request.

Counting only accepter_id would miss friendships
where the person initiated the request.

We must combine both columns into one collection.

### Step 1: Extract Requester IDs

```sql
select requester_id as id
from RequestAccepted;
```

### Step 2: Extract Accepter IDs

```sql
select accepter_id as id
from RequestAccepted;
```

### Step 3: Combine Both Collections

```sql
select requester_id as id
from RequestAccepted

union all

select accepter_id as id
from RequestAccepted;
```

Every accepted friendship now contributes
two person-ID occurrences.

One occurrence belongs to each endpoint.

### Step 4: Count Occurrences

```sql
group by id
```

For each person:

```sql
count(id)
```

The count represents the number of friendships
involving that person.

### Step 5: Select the Maximum

```sql
order by num desc
limit 1
```

This retrieves the person with the highest count.

## Observations

- Friendship is bidirectional.
- Request direction does not affect the friend count.
- A person may appear in either source column.
- Every accepted friendship contributes one count
  to each of its two endpoints.
- UNION ALL preserves repeated person IDs.
- Repeated IDs represent separate friendship contributions.
- UNION would incorrectly remove those contributions.
- The derived table contains 2N rows for N input records.
- GROUP BY id creates one aggregate group per person.
- COUNT(id) calculates the number of endpoint occurrences.
- COUNT(*) is equivalent because the IDs cannot be NULL.
- COUNT(DISTINCT id) would return one within each group.
- The acceptance date is irrelevant to the original query.
- No JOIN is required.
- The original problem guarantees a unique maximum.
- LIMIT 1 is therefore sufficient.
- DENSE_RANK() or MAX() can handle tied winners.
- The solution assumes each actual friendship is
  represented by one accepted-request record.
- A composite primary key prevents duplicate ordered
  pairs but does not independently prevent reversed pairs.
- Users with no friendships cannot be discovered from
  RequestAccepted alone.
- A separate Users table is needed to include such users.

## Approach

1. Retrieve requester_id from RequestAccepted.
2. Rename requester_id to id.
3. Retrieve accepter_id from RequestAccepted.
4. Rename accepter_id to id.
5. Combine the two result sets using UNION ALL.
6. Treat the combined result as a derived table.
7. Group records by id.
8. Count the number of occurrences of every id.
9. Assign the count the alias num.
10. Sort num in descending order.
11. Return the first record using LIMIT 1.

## Dry Run

### Custom Example: RequestAccepted

| requester_id | accepter_id | accept_date |
|--------------|-------------|-------------|
| 1            | 2           | 2020-01-01  |
| 1            | 3           | 2020-01-02  |
| 2            | 3           | 2020-01-03  |
| 3            | 4           | 2020-01-04  |
| 4            | 5           | 2020-01-05  |
| 3            | 5           | 2020-01-06  |

There are six accepted friendships involving
five distinct people.

### Step 1: Extract Requester IDs

```sql
select requester_id as id
from RequestAccepted;
```

| id |
|----|
| 1  |
| 1  |
| 2  |
| 3  |
| 4  |
| 3  |

### Step 2: Extract Accepter IDs

```sql
select accepter_id as id
from RequestAccepted;
```

| id |
|----|
| 2  |
| 3  |
| 3  |
| 4  |
| 5  |
| 5  |

### Step 3: Apply UNION ALL

| id |
|----|
| 1  |
| 1  |
| 2  |
| 3  |
| 4  |
| 3  |
| 2  |
| 3  |
| 3  |
| 4  |
| 5  |
| 5  |

There are 12 endpoint occurrences.

6 friendships * 2 endpoints = 12

The displayed order is illustrative.
UNION ALL does not guarantee final row ordering.

### Step 4: Apply GROUP BY id

| id | Occurrences  |
|----|--------------|
| 1  | 1, 1         |
| 2  | 2, 2         |
| 3  | 3, 3, 3, 3   |
| 4  | 4, 4         |
| 5  | 5, 5         |

### Step 5: Calculate COUNT(id)

| id | num |
|----|-----|
| 1  | 2   |
| 2  | 2   |
| 3  | 4   |
| 4  | 2   |
| 5  | 2   |

Person 3 has the following friends:

1, 2, 4 and 5.

Total friends = 4

### Step 6: Apply ORDER BY num DESC

| id | num |
|----|-----|
| 3  | 4   |
| 1  | 2   |
| 2  | 2   |
| 4  | 2   |
| 5  | 2   |

The ordering among people with equal counts
is unspecified in the original query.

### Step 7: Apply LIMIT 1

### Final Output

| id | num |
|----|-----|
| 3  | 4   |

Person 3 has the largest number of friends.

## Original SQL Solution

```sql
# Write your MySQL query statement below

-- Count the friendship contributions for each person
select id , count(id) as num from

(
    -- Include friendships initiated by each person
    select requester_id as id
    from RequestAccepted

    union all

    -- Include friendships accepted by each person
    select accepter_id as id
    from RequestAccepted

) temp

-- Create one group for each person
group by id

-- Prioritize the largest friend count
order by num desc

-- Retrieve the unique winner
limit 1
```

The original SQL logic has been preserved.

No logical correction is required under the
intended friendship model of the problem.

## Formatted SQL Solution

```sql
select id,
       count(*) as num
from (
    select requester_id as id
    from RequestAccepted

    union all

    select accepter_id as id
    from RequestAccepted
) as temp
group by id
order by num desc
limit 1;
```

COUNT(*) is sufficient because requester_id
and accepter_id are non-NULL primary-key components.

## Important Concept 1: UNION ALL vs UNION

UNION combines result sets and removes duplicate rows.

UNION ALL combines result sets while preserving
all row occurrences.

Consider the combined endpoint sequence:

1, 1, 2, 3, 4, 3, 2, 3, 3, 4, 5, 5

Using UNION ALL preserves all 12 occurrences.

Using UNION produces only:

1, 2, 3, 4, 5

After grouping the UNION result:

| id | num |
|----|-----|
| 1  | 1   |
| 2  | 1   |
| 3  | 1   |
| 4  | 1   |
| 5  | 1   |

Every person incorrectly receives a count of one.

The repeated IDs are not unwanted duplicates.

They represent separate friendship contributions.

### Set Semantics vs Bag Semantics

A set contains unique elements.

A bag, also called a multiset, permits repeated elements.

UNION applies duplicate elimination.

UNION ALL preserves bag semantics.

SQL frequently operates on multisets because repeated
records can carry meaningful information.

This problem is an excellent demonstration.

## Important Concept 2: UNION Compatibility

Both SELECT statements return one integer column.

The participating queries must return:

- The same number of columns.
- Compatible corresponding data types.

Column names do not need to be identical.

The combined output column name is obtained
from the first SELECT statement.

Therefore, the following also works:

```sql
select requester_id as id
from RequestAccepted

union all

select accepter_id
from RequestAccepted;
```

The result column is still named id.

## Important Concept 3: Derived Tables

A derived table is a subquery used in the FROM clause.

```sql
select *
from (
    select requester_id as id
    from RequestAccepted
    union all
    select accepter_id
    from RequestAccepted
) as temp;
```

The original query treats the UNION ALL result
as an intermediate relation.

The alias temp identifies that relation.

MySQL requires an alias for a derived table.

A derived table is not necessarily a physically
created temporary table.

The optimizer decides whether to materialize
or otherwise process the intermediate result.

## Important Concept 4: COUNT(*) vs COUNT(column)

COUNT(*) counts every result row.

COUNT(column) counts rows where the expression
is not NULL.

The composite primary key is:

```sql
primary key (requester_id, accepter_id)
```

Neither component can contain NULL.

Consequently:

```sql
count(*)
```

and:

```sql
count(id)
```

produce identical results in the original query.

However:

```sql
count(distinct id)
```

would return one for every nonempty id group.

The required metric is the number of occurrences,
not the number of distinct grouping keys.

## Important Concept 5: Composite Primary Keys

The composite primary key guarantees uniqueness
of the ordered pair:

(requester_id, accepter_id)

Valid combinations include:

(1, 2)
(1, 3)
(2, 3)

A repeated (1, 2) record is prohibited.

However, the primary key alone permits:

(1, 2)
(2, 1)

These are different ordered pairs.

In an undirected friendship model, they represent
the same logical friendship.

This distinction becomes important in production
systems that may store requests in both directions.

The original solution is correct for the intended
model where each accepted friendship is stored once.

A defensive alternative for reversed duplicates
is included later.

## Important Concept 6: ORDER BY and LIMIT

The grouped result contains one row per person.

```sql
order by num desc
```

places the largest friend count first.

```sql
limit 1
```

retrieves that person.

The original problem guarantees a unique winner.

If multiple people could tie for first place,
LIMIT 1 would return only one of them.

To select one deterministic winner under a
modified requirement, use:

```sql
order by num desc, id asc
limit 1;
```

To preserve all tied winners, use MAX()
or a ranking window function.

## Important Concept 7: Graph Theory

A social network can be represented as a graph.

G = (V, E)

Where:

- V represents vertices or users.
- E represents edges or friendships.

A friendship connects two vertices.

Since friendship is mutual, it is represented
as an undirected edge.

### Graph Representation

```mermaid
graph LR
    A((1)) --- B((2))
    A --- C((3))
    B --- C
    C --- D((4))
    D --- E((5))
    C --- E
```

### Adjacency List

```text
1 -> 2, 3
2 -> 1, 3
3 -> 1, 2, 4, 5
4 -> 3, 5
5 -> 3, 4
```

The degree of a vertex is the number of
edges incident to that vertex.

| Vertex | Degree |
|--------|--------|
| 1      | 2      |
| 2      | 2      |
| 3      | 4      |
| 4      | 2      |
| 5      | 2      |

The SQL query calculates the degree of every
represented vertex and selects the maximum.

No BFS or DFS is necessary because the problem
does not require graph traversal.

## Important Concept 8: Directed vs Undirected Graphs

### Directed Graph

An edge has a direction.

A -> B

A directed graph has:

- In-degree: Incoming edges.
- Out-degree: Outgoing edges.

### Undirected Graph

An edge represents a mutual connection.

A -- B

Both endpoints receive one degree contribution.

The original request process has a direction,
but the resulting accepted friendship is mutual.

If each record is initially viewed as a directed edge:

Friend Count = In-degree + Out-degree

This is correct when every friendship is
represented by exactly one edge record.

### Friendship vs Following

A following relationship on a social platform
does not necessarily imply a reverse relationship.

For follower counts, count incoming edges.

For friendship counts, count both endpoints.

## Important Concept 9: Handshaking Lemma

In an undirected graph:

Sum of degrees = 2 * Number of edges

For the custom dry run:

Number of edges = 6

Sum of degrees:

2 + 2 + 4 + 2 + 2 = 12

Therefore:

12 = 2 * 6

Every edge contributes exactly one degree
to each endpoint.

This explains why UNION ALL produces
twice as many rows as the original table.

It also provides a useful validation invariant
for the degree calculation.

However, satisfying this invariant does not prove
that duplicate friendship records are absent.

## Alternative Approach 1: Common Table Expression

```sql
with friendship_endpoints as (
    select requester_id as id
    from RequestAccepted

    union all

    select accepter_id as id
    from RequestAccepted
)
select id,
       count(*) as num
from friendship_endpoints
group by id
order by num desc
limit 1;
```

The CTE gives a descriptive name to the
intermediate endpoint collection.

The logic is identical to the original solution.

CTEs improve readability when intermediate
results require further processing or reuse.

MySQL 8.0 or later is required.

## Alternative Approach 2: Aggregate Before UNION ALL

```sql
select id,
       sum(friend_count) as num
from (
    select requester_id as id,
           count(*) as friend_count
    from RequestAccepted
    group by requester_id

    union all

    select accepter_id as id,
           count(*) as friend_count
    from RequestAccepted
    group by accepter_id
) as counts
group by id
order by num desc
limit 1;
```

### Intuition

Instead of generating every endpoint occurrence,
calculate requester and accepter counts separately.

Requester counts:

| id | friend_count |
|----|--------------|
| 1  | 2            |
| 2  | 1            |
| 3  | 2            |
| 4  | 1            |

Accepter counts:

| id | friend_count |
|----|--------------|
| 2  | 1            |
| 3  | 2            |
| 4  | 1            |
| 5  | 2            |

Combine and sum these partial counts.

| id | Requester Count | Accepter Count | Total |
|----|-----------------|----------------|-------|
| 1  | 2               | 0              | 2     |
| 2  | 1               | 1              | 2     |
| 3  | 2               | 2              | 4     |
| 4  | 1               | 1              | 2     |
| 5  | 0               | 2              | 2     |

This may reduce the intermediate UNION ALL
result from 2E records to at most 2V records.

E is the number of friendship records.

V is the number of represented users.

The approach performs additional grouping stages,
so it is not universally faster.

## Alternative Approach 3: Correlated Subquery

```sql
select p.id,
       (
           select count(*)
           from RequestAccepted r
           where r.requester_id = p.id
              or r.accepter_id = p.id
       ) as num
from (
    select requester_id as id
    from RequestAccepted

    union

    select accepter_id as id
    from RequestAccepted
) as p
order by num desc
limit 1;
```

Here, UNION is intentionally used.

Its purpose is to generate a unique list
of users before counting their friendships.

The correlated subquery independently counts
all friendship records involving each person.

This assumes ordinary friendships between
two different users.

The OR predicate may complicate index access,
and repeated counting may be expensive.

The original UNION ALL approach is simpler
for calculating degrees directly.

## Alternative Approach 4: LEFT JOIN

```sql
with people as (
    select requester_id as id
    from RequestAccepted

    union

    select accepter_id as id
    from RequestAccepted
)
select p.id,
       count(r.requester_id) as num
from people p
left join RequestAccepted r
on p.id = r.requester_id
or p.id = r.accepter_id
group by p.id
order by num desc
limit 1;
```

Each person is matched with every accepted
friendship involving that person.

COUNT(r.requester_id) counts actual matched records.

INNER JOIN would also suffice here because
the people list is constructed from existing edges.

LEFT JOIN becomes useful when the people
list comes from a separate Users table
that includes people without friends.

## Official Follow-up: Return All People With the Most Friends

The original problem guarantees a unique winner.

However, a real social network may contain
multiple people having the same maximum degree.

Consider the following friend counts:

| id | num |
|----|-----|
| 1  | 3   |
| 2  | 5   |
| 3  | 5   |
| 4  | 2   |

Both person 2 and person 3 must be returned.

LIMIT 1 cannot satisfy this modified requirement.

## Follow-up Solution 1: MAX() Subquery

```sql
with friendship_endpoints as (
    select requester_id as id
    from RequestAccepted

    union all

    select accepter_id as id
    from RequestAccepted
),
friend_counts as (
    select id,
           count(*) as num
    from friendship_endpoints
    group by id
)
select id, num
from friend_counts
where num = (
    select max(num)
    from friend_counts
);
```

First calculate every person's friend count.

Then calculate the maximum count.

Return all people matching that maximum.

## Follow-up Solution 2: DENSE_RANK()

```sql
with friendship_endpoints as (
    select requester_id as id
    from RequestAccepted

    union all

    select accepter_id as id
    from RequestAccepted
),
friend_counts as (
    select id,
           count(*) as num
    from friendship_endpoints
    group by id
),
ranked_people as (
    select id,
           num,
           dense_rank() over (
               order by num desc
           ) as ranking
    from friend_counts
)
select id, num
from ranked_people
where ranking = 1;
```

DENSE_RANK() assigns the same rank to
people having equal friend counts.

| id | num | ranking |
|----|-----|---------|
| 2  | 5   | 1       |
| 3  | 5   | 1       |
| 1  | 3   | 2       |
| 4  | 2   | 3       |

Filtering ranking = 1 preserves both winners.

Do not include id in the ranking expression
when equal friend counts should share a rank.

## Important Concept 10: ROW_NUMBER vs RANK vs DENSE_RANK

Consider the following friend counts:

| id | num | ROW_NUMBER | RANK | DENSE_RANK |
|----|-----|------------|------|------------|
| 2  | 5   | 1          | 1    | 1          |
| 3  | 5   | 2          | 1    | 1          |
| 1  | 3   | 3          | 3    | 2          |
| 4  | 2   | 4          | 4    | 3          |

ROW_NUMBER() assigns distinct sequential positions.
A secondary id ordering can make those positions deterministic.

RANK() assigns equal ranks to tied values
but leaves gaps after ties.

DENSE_RANK() assigns equal ranks without gaps.

Both RANK() = 1 and DENSE_RANK() = 1
return every first-place tie.

This distinction becomes particularly important
in Department Top Three Salaries.

## Advanced Extension 1: Handling Reversed Friendships

Suppose a production system contains:

| requester_id | accepter_id |
|--------------|-------------|
| 1            | 2           |
| 2            | 1           |
| 1            | 3           |

The original query counts two separate
friendship contributions between users 1 and 2.

If friendship is meant to be unique per
unordered pair, this would inflate the result.

Normalize each edge using:

```sql
least(requester_id, accepter_id)
greatest(requester_id, accepter_id)
```

### Defensive Solution

```sql
with unique_friendships as (
    select distinct
           least(requester_id, accepter_id) as user1,
           greatest(requester_id, accepter_id) as user2
    from RequestAccepted

    -- Exclude self-friendships
    where requester_id <> accepter_id
),
endpoints as (
    select user1 as id
    from unique_friendships

    union all

    select user2 as id
    from unique_friendships
)
select id,
       count(*) as num
from endpoints
group by id
order by num desc, id asc
limit 1;
```

### Normalized Result

| user1 | user2 |
|-------|-------|
| 1     | 2     |
| 1     | 3     |

Friend counts:

| id | num |
|----|-----|
| 1  | 2   |
| 2  | 1   |
| 3  | 1   |

This is a defensive production extension,
not a correction needed for the intended
LeetCode friendship model.

## Advanced Extension 2: Count Distinct Neighbors

Another approach is to construct both
directions of each friendship explicitly.

```sql
with friendships as (
    select requester_id as id,
           accepter_id as friend_id
    from RequestAccepted

    union

    select accepter_id as id,
           requester_id as friend_id
    from RequestAccepted
)
select id,
       count(*) as num
from friendships
where id <> friend_id
group by id
order by num desc, id asc
limit 1;
```

Here, UNION eliminates duplicate complete
(id, friend_id) pairs.

Unlike UNION on id alone, it does not destroy
information about different neighbors.

Alternatively, use UNION ALL followed by:

```sql
count(distinct friend_id)
```

Both formulations can calculate unique friends
even when the source contains reversed duplicates.

## Advanced Extension 3: Include Users With Zero Friends

Assume an additional table:

Users(user_id, name)

```sql
with endpoints as (
    select requester_id as id
    from RequestAccepted

    union all

    select accepter_id as id
    from RequestAccepted
),
friend_counts as (
    select id,
           count(*) as num
    from endpoints
    group by id
)
select u.user_id as id,
       u.name,
       coalesce(f.num, 0) as num
from Users u
left join friend_counts f
on u.user_id = f.id
order by num desc, id asc;
```

LEFT JOIN preserves every registered user.

COALESCE() assigns zero when no friendship
count exists for a user.

RequestAccepted alone cannot reveal users
who have never established a friendship.

This is the same zero-count reporting pattern
used in previous SQL 50 problems.

## Advanced Extension 4: Mutual Friends

Suppose we want to find the common friends
of person 1 and person 2.

First, create a bidirectional adjacency relation.

```sql
with friendships as (
    select requester_id as id,
           accepter_id as friend_id
    from RequestAccepted

    union

    select accepter_id as id,
           requester_id as friend_id
    from RequestAccepted
)
select f1.friend_id as mutual_friend
from friendships f1
join friendships f2
on f1.friend_id = f2.friend_id
where f1.id = 1
and f2.id = 2;
```

Using the custom graph:

Person 1's friends:

2, 3

Person 2's friends:

1, 3

Intersection:

3

Person 3 is their mutual friend.

This approach can be extended to social-network
recommendations based on shared connections.

## Advanced Extension 5: Friend Recommendations

Recommend friends-of-friends who are not
already connected to the current user.

```sql
with friendships as (
    select requester_id as id,
           accepter_id as friend_id
    from RequestAccepted

    union

    select accepter_id as id,
           requester_id as friend_id
    from RequestAccepted
)
select f1.id,
       f2.friend_id as suggested_friend,
       count(*) as mutual_friends
from friendships f1
join friendships f2
on f1.friend_id = f2.id

-- Do not recommend the user to themselves
where f1.id <> f2.friend_id

-- Exclude existing friendships
and not exists (
    select 1
    from friendships existing
    where existing.id = f1.id
    and existing.friend_id = f2.friend_id
)

group by f1.id, f2.friend_id
order by f1.id,
         mutual_friends desc,
         suggested_friend;
```

For person 1:

Existing friends:

2, 3

Through person 3, person 1 can reach:

4, 5

Neither is already a friend of person 1.

They can therefore be recommended.

This is a basic two-hop recommendation algorithm.

It is a hypothetical extension, not part of
the original LeetCode requirement.

## Common Incorrect Approaches

### 1. Using UNION Instead of UNION ALL

```sql
select requester_id as id
from RequestAccepted
union
select accepter_id
from RequestAccepted;
```

This eliminates repeated person IDs.

The subsequent friend counts become incorrect.

### 2. Counting Only Requesters

```sql
select requester_id,
       count(*)
from RequestAccepted
group by requester_id;
```

This ignores friendships accepted by each user.

It calculates only one directional contribution.

### 3. Counting Only Accepters

This ignores friendships initiated by each user.

Both endpoints must be included.

### 4. Using COUNT(DISTINCT id)

Inside a group containing one id,
COUNT(DISTINCT id) returns one.

It does not count the number of friends.

### 5. Grouping by Both Source Columns

```sql
group by requester_id, accepter_id
```

This creates groups at the individual
friendship-record level.

The required granularity is one row per person.

### 6. Using MAX(id)

The largest numerical user ID does not
necessarily belong to the person with
the most friends.

The ranking metric is COUNT(), not id.

### 7. Using ORDER BY num ASC

This prioritizes the smallest friend count.

The requirement is the largest count.

### 8. Omitting LIMIT 1

This returns every person's friend count.

The original problem requires one winner.

### 9. Using LIMIT 1 for the Tied-Winners Follow-up

LIMIT 1 discards other people sharing
the maximum count.

Use MAX() or DENSE_RANK() instead.

### 10. Joining Requesters and Accepters Directly

Joining raw records on requester_id = accepter_id
can multiply matches.

For example, if one person initiates three
friendships and accepts four:

A join may produce:

3 * 4 = 12 matching pairs

The correct degree is:

3 + 4 = 7

The two directional counts must be added,
not multiplied.

### 11. Assuming Every Social Relationship Is Undirected

Friendships are mutual.

Following relationships may be directed.

The correct counting logic depends on
the meaning of the relationship.

## Logical Query Execution Order

### Derived Table

1. Access RequestAccepted.
2. Retrieve requester IDs.
3. Access RequestAccepted again logically.
4. Retrieve accepter IDs.
5. Combine both collections using UNION ALL.

### Outer Query

1. FROM: Access the combined endpoint relation.
2. GROUP BY: Group records by id.
3. Aggregate evaluation: Calculate COUNT(id).
4. SELECT: Return id and num.
5. ORDER BY: Sort by num descending.
6. LIMIT: Return one winning person.

The physical execution strategy is determined
by the database optimizer.

The query does not necessarily materialize
every intermediate record simultaneously.

## Mathematical Proof of Correctness

Let G = (V, E) represent the friendship graph.

Assume every friendship is represented by
one edge between two different users.

For an arbitrary person v, define:

R(v) = Number of friendships initiated by v.

A(v) = Number of friendships accepted by v.

Since every friendship involving v appears
in exactly one of these two categories:

Degree(v) = R(v) + A(v)

### Step 1: Correctness of UNION ALL

Each accepted friendship (u, v) contributes:

- One occurrence of u from requester_id.
- One occurrence of v from accepter_id.

UNION ALL preserves both occurrences.

### Step 2: Correctness of Grouping

Grouping by id collects every occurrence
belonging to the same person.

For a particular person v, the number
of occurrences equals:

R(v) + A(v)

### Step 3: Correctness of COUNT()

COUNT(id) calculates the number of
occurrences in that person's group.

Therefore:

COUNT(id) = Degree(v)

### Step 4: Correctness of Maximum Selection

ORDER BY num DESC places the person
with the largest degree first.

The original problem guarantees that
this person is unique.

LIMIT 1 retrieves exactly that person.

Hence, the original solution is correct.

## Complexity Analysis

Let:

E = Number of accepted friendship records.

V = Number of distinct represented users.

### Step 1: Endpoint Extraction

The two SELECT branches retrieve E records each.

Total endpoint occurrences:

2E

Time Complexity: O(E)

### Step 2: GROUP BY and COUNT()

An efficient hash-based aggregation can maintain:

person_id -> friend_count

Each endpoint occurrence updates one counter.

Expected Time Complexity: O(E)

Group Storage: O(V)

A sort-based aggregation strategy may instead
require O(E log E) processing.

### Step 3: Find the Maximum

If all grouped records are sorted:

Time Complexity: O(V log V)

Because LIMIT 1 is used, an optimizer
may use a more efficient top-result
selection strategy.

Finding the maximum directly requires O(V) work.

### Possible Overall Complexity

With hash-based grouping and full sorting
of the aggregated results:

O(E + V log V)

With hash-based grouping and direct
maximum selection:

Expected O(E + V)

Since represented users satisfy V <= 2E,
this is expected O(E) under that model.

### Space Complexity

Friend-count storage:

O(V)

If the combined endpoint relation is
fully materialized:

O(E) additional intermediate storage may be needed.

The database does not necessarily materialize
all intermediate records at once.

### Aggregate Before UNION ALL

Separate requester and accepter aggregation
can reduce the combined intermediate result
to at most 2V records.

This may be beneficial when E is much larger
than V, although the source rows still need
to be processed.

### Important Clarification

SQL performance depends on:

- Available indexes.
- Aggregation algorithms.
- Intermediate materialization.
- Sorting.
- Memory availability.
- Data distribution.
- Optimizer decisions.

The above complexities describe possible
execution models rather than guaranteed
MySQL execution plans.

## Performance Considerations

### 1. Existing Composite Primary Key

```sql
primary key (requester_id, accepter_id)
```

This key supports:

- Requester-specific friendship lookups.
- Complete requester-accepter pair lookups.
- Enforcement of unique ordered pairs.

### 2. Leftmost Prefix Principle

The existing primary key begins with requester_id.

It is naturally aligned with:

```sql
where requester_id = 3
```

It is less directly aligned with accepter-only
lookups because accepter_id is the second column.

### 3. Index on accepter_id

A production system may benefit from:

```sql
create index idx_accepter
on RequestAccepted(accepter_id);
```

This may support accepter-specific queries
and accepter-level aggregation.

In InnoDB, secondary indexes also contain
the primary-key columns.

### 4. Avoid Unnecessary Deduplication

UNION ALL avoids global duplicate elimination.

In the original problem, this is necessary
for correctness as well as potentially
reducing processing overhead.

### 5. Aggregate Before Combining

For large networks, separately aggregated
requester and accepter counts may produce
smaller intermediate relations.

Measure the performance against the
original endpoint-extraction approach.

### 6. Use EXPLAIN

```sql
explain
select id,
       count(*) as num
from (
    select requester_id as id
    from RequestAccepted

    union all

    select accepter_id
    from RequestAccepted
) as endpoints
group by id
order by num desc
limit 1;
```

EXPLAIN can help inspect:

- Index access.
- Table or index scans.
- Estimated rows.
- Derived-table processing.
- Temporary tables.
- Grouping and sorting.

EXPLAIN ANALYZE can provide actual execution
statistics on supported MySQL versions.

No additional indexes or schema changes
are necessary for LeetCode.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Person appears only as requester | Count initiated friendships |
| Person appears only as accepter | Count accepted friendships |
| Person appears in both columns | Add both contributions |
| Several people have equal nonmaximum counts | No effect on winner |
| Several people tie for maximum | Use follow-up solution |
| One accepted friendship | Both endpoints tie |
| Star-shaped graph | Central vertex wins |
| Fully connected graph | Every vertex has the same degree |
| Disconnected graph | Compare degrees across components |
| Non-consecutive user IDs | Process normally |
| Different acceptance dates | No effect on original count |
| NULL endpoint | Prohibited by primary key |
| Duplicate ordered pair | Prohibited by primary key |
| Reversed pair duplicate | Normalize or deduplicate defensively |
| Self-friendship | Exclude if invalid under business rules |
| User has zero friends | Requires a separate user list |
| Empty friendship table | Empty result |

Inputs with tied maximum counts are outside
the original unique-winner guarantee but
are covered by the official follow-up.

## Connection With DSA and Competitive Programming

The original problem is equivalent to finding
the vertex with the maximum degree in an
undirected graph.

A complete adjacency list is not required
because we only need degree counts.

## C++ Approach 1: Hash Map

```cpp
#include <bits/stdc++.h>
using namespace std;

pair<int, int> mostFriends(
    const vector<pair<int, int>>& friendships
) {
    unordered_map<int, int> degree;

    // Every friendship contributes to both users
    for (const auto& [u, v] : friendships) {
        degree[u]++;
        degree[v]++;
    }

    int bestId = -1;
    int maxDegree = 0;

    // Find the person with maximum degree
    for (const auto& [id, count] : degree) {
        if (count > maxDegree) {
            maxDegree = count;
            bestId = id;
        }
    }

    return {bestId, maxDegree};
}
```

This assumes a unique winner and a nonempty
friendship collection for the original problem.

An empty input returns the sentinel {-1, 0}.

### Dry Run

Edges:

(1, 2)
(1, 3)
(2, 3)
(3, 4)
(4, 5)
(3, 5)

| Edge Processed | Degree 1 | Degree 2 | Degree 3 | Degree 4 | Degree 5 |
|----------------|----------|----------|----------|----------|----------|
| (1, 2)         | 1        | 1        | 0        | 0        | 0        |
| (1, 3)         | 2        | 1        | 1        | 0        | 0        |
| (2, 3)         | 2        | 2        | 2        | 0        | 0        |
| (3, 4)         | 2        | 2        | 3        | 1        | 0        |
| (4, 5)         | 2        | 2        | 3        | 2        | 1        |
| (3, 5)         | 2        | 2        | 4        | 2        | 2        |

Maximum degree = 4

Winning vertex = 3

### Complexity

Expected Time Complexity: O(E + V)

Auxiliary Space Complexity: O(V)

Hash-map operations are assumed to have
efficient expected-time behavior.

## C++ Approach 2: Return All Maximum-Degree Vertices

```cpp
vector<pair<int, int>> allMostConnected(
    const vector<pair<int, int>>& friendships
) {
    unordered_map<int, int> degree;

    int maxDegree = 0;

    for (const auto& [u, v] : friendships) {
        maxDegree = max(maxDegree, ++degree[u]);
        maxDegree = max(maxDegree, ++degree[v]);
    }

    vector<pair<int, int>> result;

    for (const auto& [id, count] : degree) {
        if (count == maxDegree) {
            result.push_back({id, count});
        }
    }

    // Optional deterministic output ordering
    sort(result.begin(), result.end());

    return result;
}
```

This preserves every maximum-degree vertex.

Expected Time Complexity:

O(E + V + T log T)

Where T is the number of tied winners.

Sorting can be omitted if output ordering
is unrestricted.

## C++ Approach 3: Adjacency List

```cpp
unordered_map<int, vector<int>> graph;

for (const auto& [u, v] : friendships) {
    graph[u].push_back(v);
    graph[v].push_back(u);
}
```

The degree of a person is:

```cpp
graph[id].size()
```

An adjacency list is useful when we also
need to retrieve friends, perform BFS or DFS,
or calculate mutual friendships.

Space Complexity: O(V + E)

For degree counting alone, the hash-map
counter approach requires less storage.

If duplicate logical friendships are possible,
use sets of distinct neighbors or normalize
the edges before counting.

## SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| UNION ALL | Process both edge endpoints |
| Derived table | Intermediate endpoint collection |
| GROUP BY id | unordered_map keyed by user ID |
| COUNT(*) | Counter increment |
| ORDER BY num DESC | Descending degree comparator |
| LIMIT 1 | Keep maximum-degree vertex |
| DISTINCT | unordered_set or set |
| MAX(num) | Maximum degree |
| DENSE_RANK() = 1 | Collect every maximum |
| Bidirectional adjacency relation | Undirected adjacency list |
| SELF JOIN | Compare or traverse related neighbors |

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

Converting a bidirectional relationship into
endpoint occurrences and counting the degree
of every represented person.

### 2. Why use UNION ALL?

Repeated person IDs represent separate
friendships and must be preserved.

### 3. Why is UNION incorrect in the original query?

It removes repeated IDs before counting.

Each represented person would receive a
count of one.

### 4. Can UNION ever be useful in this problem?

Yes.

It can generate a unique person list
or deduplicate complete (id, friend_id) pairs.

It must not deduplicate endpoint IDs
when their frequency is the required metric.

### 5. Why count both requester_id and accepter_id?

Friendship is mutual.

A person gains a friend whether they
initiate or accept the request.

### 6. What is a derived table?

A subquery used as a relation inside FROM.

The combined endpoint collection is the
derived table in the original solution.

### 7. Does a derived table require an alias?

Yes, in MySQL.

The alias temp satisfies that requirement.

### 8. Is COUNT(*) equivalent to COUNT(id)?

Yes.

The combined IDs are non-NULL primary-key components.

### 9. Why is COUNT(DISTINCT id) incorrect?

Every group already represents one unique ID.

It would count one rather than the number
of friendship contributions.

### 10. What is an undirected graph?

A graph whose edges represent connections
without directional orientation.

### 11. What is vertex degree?

The number of edges incident to a vertex
in an undirected graph.

### 12. What does the original query calculate?

The maximum-degree vertex.

### 13. What is the handshaking lemma?

The sum of vertex degrees equals twice
the number of edges in an undirected graph.

### 14. Why does the UNION ALL result contain 2E rows?

Each friendship contributes one record
for each of its two endpoints.

### 15. Is BFS or DFS required?

No.

Degree counting requires only processing
the edge endpoints.

Traversal is unnecessary.

### 16. How would you return all tied winners?

Calculate every degree, then use:

WHERE num = (SELECT MAX(num) ...)

or DENSE_RANK() = 1.

### 17. Why is ROW_NUMBER() = 1 insufficient for ties?

ROW_NUMBER() assigns a unique position
to every record.

Only one winner would be selected.

### 18. Can RANK() replace DENSE_RANK() in the follow-up?

Yes.

Both assign rank one to every
maximum-degree user.

### 19. Why should id not be included in the DENSE_RANK ordering?

Including id would distinguish people with
equal degrees and prevent them from
sharing the same rank.

### 20. How would you find the second-highest distinct friend count?

Apply:

```sql
dense_rank() over (order by num desc)
```

Then filter ranking = 2.

This differs from selecting the second
person in a complete ordering.

### 21. How would you find the top three people?

For exactly three records:

```sql
order by num desc, id asc
limit 3;
```

For the top three distinct friend-count
levels, use DENSE_RANK() <= 3.

### 22. How would you find people with at least ten friends?

Calculate the endpoint counts and use:

```sql
group by id
having count(*) >= 10;
```

### 23. How would you find the total number of friendships?

Under the one-record-per-friendship assumption:

```sql
select count(*) as total_friendships
from RequestAccepted;
```

Do not count the combined endpoints
without dividing by two.

### 24. How would you find the number of represented users?

```sql
select count(*) as total_users
from (
    select requester_id as id
    from RequestAccepted
    union
    select accepter_id
    from RequestAccepted
) as people;
```

UNION is correct because the objective
is counting unique people.

### 25. How would you calculate average friend count?

```sql
with endpoints as (
    select requester_id as id
    from RequestAccepted
    union all
    select accepter_id
    from RequestAccepted
),
degrees as (
    select id, count(*) as num
    from endpoints
    group by id
)
select avg(num) as average_friend_count
from degrees;
```

This calculates the average among
represented users, excluding isolated users.

For the complete registered population,
include Users with zero friends.

### 26. How would you validate the total degree?

The sum of all calculated friend counts
should equal twice the number of edge records.

Additional validation is necessary to detect
duplicate logical friendships.

### 27. Does the composite primary key prevent reversed pairs?

No.

(1, 2) and (2, 1) are different ordered pairs.

Use canonical unordered pairs or
distinct-neighbor counting when necessary.

### 28. What happens if a self-friendship exists?

The original UNION ALL approach counts
two endpoint occurrences for that user.

In graph theory, a self-loop contributes
two to undirected degree.

In an ordinary social network, a person
should not be considered their own friend.

Such records should be prevented or excluded.

### 29. How would you find friends of a specific person?

```sql
select accepter_id as friend_id
from RequestAccepted
where requester_id = 3

union

select requester_id as friend_id
from RequestAccepted
where accepter_id = 3;
```

UNION ensures a unique list of neighbors.

### 30. How would you find mutual friends?

Construct a bidirectional adjacency relation
and join the two users' neighbor collections.

Common neighbor IDs are mutual friends.

### 31. How would you recommend new friends?

Find two-hop neighbors.

Exclude the current user and existing friends.

Rank remaining candidates by mutual
friend counts or other relevant signals.

### 32. How would you count friendships accepted during 2020?

Apply the same date restriction to
both UNION ALL branches:

```sql
where accept_date >= '2020-01-01'
and accept_date < '2021-01-01'
```

This measures friendships established
during the specified period.

It does not necessarily measure active
friendships at the end of that period.

### 33. How would you calculate newly established friendships per month?

```sql
select extract(year_month from accept_date)
           as accepted_month,
       count(*) as friendships
from RequestAccepted
group by accepted_month
order by accepted_month;
```

Each accepted friendship contributes
one record to its acceptance month.

### 34. How would you calculate the running total of newly accepted friendships?

Aggregate acceptance records by date first.

Then use:

```sql
sum(daily_friendships) over (
    order by accept_date
    rows unbounded preceding
)
```

Without removal records, this measures
historical accepted friendships rather
than necessarily active friendships.

### 35. Can an index eliminate the need to process all friendships?

Not generally for an exact global degree
calculation over unsummarized data.

An index may improve access or grouping.

Precomputed degree summaries can avoid
repeatedly processing all edge records.

### 36. Why is the original solution more suitable than an OR-based correlated subquery?

It expresses the required aggregation directly.

It does not explicitly recalculate
each person's degree through repeated
relationship searches.

Actual performance depends on the plan.

### 37. Can a disconnected graph have a global maximum-degree vertex?

Yes.

Degree depends on incident edges,
not on whether every vertex belongs
to one connected component.

### 38. Does the person with the highest degree always have the highest influence?

No.

Degree is only one measure of connectivity.

Betweenness centrality, closeness centrality
and PageRank measure different properties.

### 39. How would you handle users with no friends?

Start from a complete Users table.

LEFT JOIN the calculated degree counts.

Replace missing counts with zero.

### 40. How would you optimize this for millions of users and billions of friendships?

Possible strategies include:

- Maintain canonical friendship records.
- Index both friendship endpoints.
- Maintain precomputed friend counts.
- Incrementally update degree counters.
- Cache frequently requested friend counts.
- Use efficient adjacency representations.
- Partition data according to access patterns.
- Reconcile derived counts with source data.
- Handle concurrent friendship updates safely.

The best design depends on consistency,
latency, storage and query requirements.

## Advanced Graph Concept: Degree Centrality

Degree centrality measures a vertex's direct
connectivity within a graph.

For a simple undirected graph with V > 1:

Degree Centrality(v) = Degree(v) / (V - 1)

Using the custom example:

Total vertices = 5

Degree of person 3 = 4

Degree Centrality = 4 / (5 - 1)

= 1.0

Person 3 is connected to every other person.

The original problem calculates raw degree,
not normalized degree centrality.

Both produce the same ranking when compared
over the same fixed user population.

### Comparison With Other Centrality Measures

| Metric | Meaning |
|--------|---------|
| Degree centrality | Number of direct connections |
| Closeness centrality | Proximity to other vertices through paths |
| Betweenness centrality | Participation in shortest paths |
| PageRank | Importance based on connected vertices |

A highly connected person is not necessarily
the most important vertex according to
every graph metric.

## Production System Design: Social Network Friendships

This section is a hypothetical production
extension and is not part of the original
LeetCode implementation.

A production social platform must support:

- Sending friend requests.
- Accepting or rejecting requests.
- Preventing duplicate friendships.
- Removing friendships.
- Retrieving friend lists.
- Maintaining friend counts.
- Mutual-friend analysis.
- Friend recommendations.

## Approach 1: Separate Requests From Friendships

### Friend Requests

```sql
create table FriendRequests (
    request_id bigint primary key,
    requester_id bigint not null,
    accepter_id bigint not null,
    status varchar(20) not null,
    created_at datetime(6) not null,

    check (requester_id <> accepter_id),

    check (
        status in (
            'PENDING',
            'ACCEPTED',
            'REJECTED',
            'CANCELLED'
        )
    )
);
```

This represents the lifecycle of a request.

The application must additionally enforce
appropriate pending-request uniqueness rules.

### Accepted Friendships

```sql
create table Friendships (
    user_low bigint not null,
    user_high bigint not null,
    accepted_at datetime(6) not null,

    primary key (user_low, user_high),

    check (user_low < user_high),

    index idx_user_high (user_high)
);
```

The example assumes user IDs refer to valid
users in an authoritative Users table.

Foreign keys may be added according to the
production data-retention and deletion policy.

### Canonical Pair Representation

When users 5 and 2 become friends, store:

user_low = LEAST(5, 2) = 2

user_high = GREATEST(5, 2) = 5

The friendship is always represented as:

(2, 5)

regardless of who initiated the request.

The primary key prevents duplicate
canonical friendship records.

The CHECK constraint prevents self-friendships
and reversed pair representations.

## Approach 2: Bidirectional Adjacency Storage

An alternative is to store each friendship
in both directions.

```text
(1, 2)
(2, 1)
```

Example schema:

```sql
create table FriendAdjacency (
    user_id bigint not null,
    friend_id bigint not null,

    primary key (user_id, friend_id),

    check (user_id <> friend_id)
);
```

### Retrieve Friends

```sql
select friend_id
from FriendAdjacency
where user_id = 3;
```

### Retrieve Friend Count

```sql
select count(*)
from FriendAdjacency
where user_id = 3;
```

Advantages:

- Direct friend-list lookup.
- Simple degree calculation.
- Convenient mutual-friend queries.

Disadvantages:

- Two records per friendship.
- Additional write and storage costs.
- Both directions must remain consistent.

A unique primary key alone does not enforce
that every stored adjacency has a reverse row.

The application must maintain that invariant.

## Approach 3: Precomputed Friend Counts

```sql
create table UserFriendStats (
    user_id bigint primary key,
    friend_count bigint not null default 0,

    check (friend_count >= 0)
);
```

Initialize one statistics record per registered user.

When a friendship is created:

- Increment the first user's count.
- Increment the second user's count.

When a friendship is removed:

- Decrement both counts.

### Retrieve the Most Connected User

```sql
select user_id as id,
       friend_count as num
from UserFriendStats
order by friend_count desc, user_id asc
limit 1;
```

This avoids recomputing every degree
for each leaderboard request.

An appropriate index can support
efficient leaderboard access.

## Approach 4: Transactions and Concurrency

Creating a friendship should be atomic.

An illustrative transaction workflow:

1. Validate both users.
2. Validate that the request is still pending.
3. Normalize the user pair.
4. Insert the canonical friendship record.
5. Increment both friend counters.
6. Mark the request as accepted.
7. Commit the transaction.

If the canonical friendship already exists,
do not increment the friend counters again.

If an operation fails, roll back.

### Race Condition

Suppose two concurrent requests attempt
to create the same friendship.

Without an appropriate uniqueness constraint,
both could insert an edge and increment
the counters.

A canonical composite primary key prevents
duplicate friendship insertion.

Transactional counter updates ensure the
statistics remain consistent with the edge.

## Approach 5: Idempotency

A retried accept-friend-request operation
must not create the friendship twice.

The system can use:

- Unique request identifiers.
- Canonical friendship keys.
- Transactional status checks.
- Idempotency keys.

The degree counters should increase only
when a new friendship is actually established.

## Approach 6: Distributed Social Graph Architecture

```mermaid
flowchart TD
    A[Client Application] --> B[Friendship API]
    B --> C[(Friendship Database)]
    C --> D[Outbox or CDC]
    D --> E[Event Queue]
    E --> F[Friend Count Aggregator]
    F --> G[(User Statistics)]
    G --> H[Leaderboard API]
    C --> I[Graph Query Service]
    I --> J[Recommendation Service]
    H --> K[Cache]
```

### Friendship API

Handles request lifecycle, authorization
and friendship creation or deletion.

### Friendship Database

Stores authoritative relationship records.

### Event Queue

Delivers committed relationship changes
to downstream services.

### Friend Count Aggregator

Maintains derived degree statistics.

### Graph Query Service

Retrieves neighbors and mutual friends.

### Recommendation Service

Generates potential new connections.

### Cache

Stores frequently requested derived results.

Important distributed-system concerns:

- Duplicate events.
- Event ordering.
- Idempotent consumers.
- Transactional outbox or CDC.
- Cache invalidation.
- Counter reconciliation.
- Eventual consistency.
- High-degree users and hot partitions.

An asynchronous statistics service may
temporarily lag behind the source database.

## Relational Database vs Graph Database

| Feature | Relational Database | Graph Database |
|---------|---------------------|----------------|
| Representation | Tables and relationship records | Vertices and edges |
| Direct friend counts | GROUP BY and COUNT() | Degree or relationship count |
| Mutual friends | Joins and intersections | Neighbor traversal |
| Multi-hop relationships | Recursive CTEs or repeated joins | Graph traversal |
| Integrity enforcement | Keys and constraints | Database-specific constraints |

A relational database is entirely sufficient
for the original degree-counting problem.

Graph databases can be useful when complex
relationship traversal is central to the workload.

They are not automatically faster for
every social-network query.

## Advanced Data Engineering Concept: Incremental Aggregation

The original query recalculates friend counts
from the complete edge collection.

An incremental system updates only affected users.

When friendship (3, 5) is created:

degree[3] += 1

degree[5] += 1

When it is removed:

degree[3] -= 1

degree[5] -= 1

Each individual relationship change requires
a constant number of counter updates.

However, the implementation must handle
concurrency, duplicates and failure recovery.

Precomputed statistics should periodically
be reconciled against authoritative data.

## Relationship With Previous Problems

### 1731. The Number of Employees Which Report
to Each Employee

Both problems calculate relationship counts.

Employee reporting is a directed hierarchical
relationship.

Friendship is a mutual undirected relationship.

### 570. Managers With at Least 5 Direct Reports

Used GROUP BY and COUNT() to calculate
the number of direct reports.

The current problem counts both endpoints
of accepted friendship records.

### 1789. Primary Department for Each Employee

Introduced UNION and UNION ALL for combining
independent result sets.

The current problem requires UNION ALL
to preserve meaningful multiplicity.

### 1164. Product Price at a Given Date

Used UNION to eliminate duplicate default-price rows.

The current problem demonstrates the opposite:
duplicates must be preserved before aggregation.

### 1907. Count Salary Categories

Introduced counting and zero-count reporting.

The zero-friend extension uses a complete
Users table and LEFT JOIN.

### 1978. Employees Whose Manager Left the Company

Used NOT EXISTS and anti-joins.

These techniques can exclude existing friends
from a recommendation result.

### 1341. Movie Rating

Used grouped aggregation followed by ranking.

The current problem uses the same
ORDER BY DESC and LIMIT 1 pattern.

Both problems also demonstrate why the
choice between UNION and UNION ALL matters.

### 1321. Restaurant Growth

Introduced temporal aggregation and
rolling-window analysis.

These concepts can be extended to
friendship-growth reporting over time.

## Key Takeaways

- Friendships are bidirectional relationships.
- Count both requester and accepter contributions.
- UNION ALL preserves meaningful repeated values.
- UNION removes duplicate complete rows.
- A derived table represents an intermediate relation.
- GROUP BY creates one aggregate group per person.
- COUNT(*) and COUNT(id) are equivalent for non-NULL IDs.
- COUNT(DISTINCT id) is incorrect within an id group.
- Every friendship contributes two endpoint occurrences.
- ORDER BY DESC and LIMIT 1 select a unique maximum.
- MAX() and DENSE_RANK() can preserve all tied winners.
- Friendship counting corresponds to undirected vertex degree.
- The sum of degrees equals twice the edge count.
- BFS and DFS are unnecessary for direct degree calculation.
- Composite primary keys enforce ordered-pair uniqueness.
- Reversed pairs may require canonical normalization.
- LEAST() and GREATEST() can normalize undirected edges.
- Distinct-neighbor counting prevents duplicate friend counts.
- Mutual friends are intersections of adjacency lists.
- Friends-of-friends can support recommendations.
- Users with zero friends require a complete user population.
- Pre-aggregation may reduce intermediate result sizes.
- Composite index column order matters.
- SQL execution complexity depends on the actual plan.
- Precomputed counters can improve repeated read performance.
- Friendship creation and counter updates require consistency.
- Idempotency prevents duplicate friendship processing.
- Degree centrality differs from other graph importance metrics.
- Relational and graph databases have different workload strengths.

## References

- [LeetCode Problem](https://leetcode.com/problems/friend-requests-ii-who-has-the-most-friends/)
- [MySQL Aggregate Functions](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html)
- [MySQL UNION Clause](https://dev.mysql.com/doc/refman/8.4/en/union.html)
- [MySQL Window Functions](https://dev.mysql.com/doc/refman/8.4/en/window-functions.html)
- [MySQL Derived Tables](https://dev.mysql.com/doc/refman/8.4/en/derived-tables.html)
