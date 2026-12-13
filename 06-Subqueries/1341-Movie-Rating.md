# 1341. Movie Rating

## Problem Link

[LeetCode - Movie Rating](https://leetcode.com/problems/movie-rating/)

**Difficulty:** Medium

**SQL Concepts:** INNER JOIN, LEFT JOIN, GROUP BY, COUNT(), AVG(), ORDER BY, LIMIT, UNION ALL, UNION, EXTRACT(), DATE_FORMAT(), Date Filtering, Lexicographical Ordering, Tie-Breaking, Functional Dependency, Composite Primary Keys, CTEs, ROW_NUMBER(), RANK(), DENSE_RANK(), Sargability, Top-N Queries, Query Optimization

## Problem Understanding

We are given three tables.

### Movies

| Column   | Data Type |
|----------|-----------|
| movie_id | int       |
| title    | varchar   |

- movie_id is the primary key.
- Every movie has a unique title.

### Users

| Column  | Data Type |
|---------|-----------|
| user_id | int       |
| name    | varchar   |

- user_id is the primary key.
- Every user has a unique name.

### MovieRating

| Column     | Data Type |
|------------|-----------|
| movie_id   | int       |
| user_id    | int       |
| rating     | int       |
| created_at | date      |

- (movie_id, user_id) is the composite primary key.
- Each record represents a user's rating of a movie.
- created_at represents the review date.

We need to calculate two independent results:

1. The most active reviewer, measured by the number
   of movies rated across the entire rating history.

2. The movie with the greatest mean rating among
   reviews submitted during February 2020.

When metrics are tied, choose the alphabetically
smaller user name or movie title.

Return both results in a single column named results,
with the winning user followed by the winning movie,
as illustrated in the problem's output.

## Intuition

The problem contains two separate business requirements.

Instead of trying to calculate both results using
one complex grouping operation, solve each requirement
independently and combine the results.

### Requirement 1: Most Active User

Every rating record contains a user_id.

Therefore, grouping MovieRating by user_id allows
us to determine how many movies each user has rated.

However, the required output is the user's name,
which is stored in the Users table.

We need to join:

Users.user_id = MovieRating.user_id

Then calculate the number of ratings for every user.

```sql
count(mr.user_id)
```

Sort the users according to:

1. Number of rated movies in descending order.
2. User name in ascending order.

```sql
order by count(mr.user_id) desc, u.name asc
```

The first sorting expression prioritizes the user
with the greatest number of ratings.

The second sorting expression resolves ties.

LIMIT 1 retrieves the winning user.

### Requirement 2: Highest Rated Movie

Every rating record contains:

- movie_id
- rating
- created_at

The movie title is stored in Movies.

Therefore, join Movies with MovieRating.

Before calculating the average rating, retain
only ratings created during February 2020.

The original solution uses:

```sql
extract(year_month from created_at) = 202002
```

After filtering, group by movie_id.

Calculate:

```sql
avg(mr.rating)
```

Sort by:

1. Average rating in descending order.
2. Movie title in ascending order.

LIMIT 1 retrieves the winning movie.

### Combining Both Results

Both queries return a single textual column.

Therefore, UNION ALL can combine them.

UNION ALL is necessary to preserve both results
even if a user name happens to equal a movie title.

The results represent different business entities,
even when their displayed text is identical.

## Observations

- The problem consists of two independent queries.
- Users and Movies represent different entities.
- MovieRating connects users with movies.
- The first query considers ratings across all dates.
- The second query considers only February 2020.
- The date restriction must not affect the first query.
- The composite primary key prevents repeated ratings
  by the same user for the same movie.
- Counting rating records is sufficient to determine
  how many distinct movies a user has rated.
- COUNT(mr.user_id) ignores unmatched LEFT JOIN rows.
- COUNT(*) would count unmatched LEFT JOIN rows.
- AVG() calculates the arithmetic mean of ratings.
- The highest total rating is not necessarily
  associated with the highest average rating.
- Movie ratings must be filtered before aggregation.
- February 2020 contains 29 days.
- EXTRACT(YEAR_MONTH ...) includes both year and month.
- Filtering only MONTH(created_at) is insufficient.
- Secondary alphabetical ordering resolves ties.
- LIMIT 1 must apply separately to each query.
- Parentheses isolate branch-specific ORDER BY and LIMIT.
- UNION ALL preserves identical result values.
- UNION could incorrectly remove one required result.
- GROUP BY on the primary key is valid in MySQL
  when functional dependency is recognized.
- Including descriptive columns in GROUP BY
  improves portability across SQL implementations.

## Approach

### First Query

1. Access Users using alias u.
2. Join MovieRating using alias mr.
3. Match records using user_id.
4. Group records independently for every user.
5. Count the user's rating records.
6. Sort rating counts in descending order.
7. Resolve ties using user name in ascending order.
8. Retrieve one winning user using LIMIT 1.

### Second Query

1. Access Movies using alias m.
2. Join MovieRating using movie_id.
3. Filter ratings to February 2020.
4. Group ratings independently for every movie.
5. Calculate the average rating.
6. Sort averages in descending order.
7. Resolve ties using movie title in ascending order.
8. Retrieve one winning movie using LIMIT 1.

### Final Step

Combine the two results using UNION ALL.

## Database Relationships

```mermaid
erDiagram
    Users ||--o{ MovieRating : submits
    Movies ||--o{ MovieRating : receives

    Users {
        int user_id PK
        varchar name
    }

    Movies {
        int movie_id PK
        varchar title
    }

    MovieRating {
        int movie_id PK
        int user_id PK
        int rating
        date created_at
    }
```

The diagram represents the logical relationships.

Users and Movies have a many-to-many relationship.

MovieRating acts as the associative table.

It also stores attributes describing the relationship:

- rating
- created_at

The problem declares the composite primary key.
The diagram does not imply that physical foreign-key
constraints were explicitly declared.

## Dry Run

### Custom Example: Users

| user_id | name |
|---------|------|
| 1       | Ava  |
| 2       | Ben  |
| 3       | Cara |
| 4       | Dev  |

### Movies

| movie_id | title  |
|----------|--------|
| 101      | Ava    |
| 102      | Beacon |
| 103      | Comet  |

### MovieRating

| movie_id | user_id | rating | created_at |
|----------|---------|--------|------------|
| 101      | 1       | 5      | 2020-02-29 |
| 102      | 1       | 4      | 2020-01-15 |
| 103      | 1       | 3      | 2020-02-10 |
| 101      | 2       | 3      | 2020-02-12 |
| 102      | 2       | 4      | 2020-02-15 |
| 103      | 2       | 5      | 2020-03-01 |
| 102      | 3       | 4      | 2020-02-20 |

This example covers:

- Tied user rating counts.
- Tied movie averages.
- Ratings outside the target month.
- February 29 in a leap year.
- A user with no ratings.
- Identical winning user and movie names.

## Dry Run: Part 1 - Most Active User

### Step 1: Perform LEFT JOIN

```sql
from Users u
left join MovieRating mr
on u.user_id = mr.user_id
```

Intermediate result:

| user_id | name | movie_id | mr.user_id |
|---------|------|----------|------------|
| 1       | Ava  | 101      | 1          |
| 1       | Ava  | 102      | 1          |
| 1       | Ava  | 103      | 1          |
| 2       | Ben  | 101      | 2          |
| 2       | Ben  | 102      | 2          |
| 2       | Ben  | 103      | 2          |
| 3       | Cara | 102      | 3          |
| 4       | Dev  | NULL     | NULL       |

Dev is preserved by LEFT JOIN despite
having no rating records.

### Step 2: Apply GROUP BY

```sql
group by u.user_id
```

The records are grouped by user identity.

### Step 3: Calculate Rating Counts

```sql
count(mr.user_id)
```

| user_id | name | rating_count |
|---------|------|--------------|
| 1       | Ava  | 3            |
| 2       | Ben  | 3            |
| 3       | Cara | 1            |
| 4       | Dev  | 0            |

COUNT(mr.user_id) ignores NULL.

Therefore, Dev correctly receives a count of zero.

Notice that Ava's January rating and Ben's March
rating are included in the calculation.

The first requirement does not restrict dates.

### Step 4: Apply Multi-Column Sorting

```sql
order by count(mr.user_id) desc, u.name asc
```

| Position | name | rating_count |
|----------|------|--------------|
| 1        | Ava  | 3            |
| 2        | Ben  | 3            |
| 3        | Cara | 1            |
| 4        | Dev  | 0            |

Ava and Ben both rated three movies.

Ava comes first alphabetically.

### Step 5: Apply LIMIT 1

First query output:

| results |
|---------|
| Ava     |

## Dry Run: Part 2 - Highest Rated Movie

### Step 1: Join Movies and MovieRating

```sql
from Movies m
left join MovieRating mr
on m.movie_id = mr.movie_id
```

This attaches each movie's title to its ratings.

### Step 2: Filter February 2020

```sql
where extract(year_month from created_at) = 202002
```

| movie_id | title  | rating | created_at |
|----------|--------|--------|------------|
| 101      | Ava    | 5      | 2020-02-29 |
| 103      | Comet  | 3      | 2020-02-10 |
| 101      | Ava    | 3      | 2020-02-12 |
| 102      | Beacon | 4      | 2020-02-15 |
| 102      | Beacon | 4      | 2020-02-20 |

The January and March records are excluded.

### Step 3: Group by Movie

```sql
group by m.movie_id
```

| movie_id | title  | Eligible Ratings |
|----------|--------|------------------|
| 101      | Ava    | 5, 3             |
| 102      | Beacon | 4, 4             |
| 103      | Comet  | 3                |

### Step 4: Calculate Average Ratings

Ava:

(5 + 3) / 2 = 4.0

Beacon:

(4 + 4) / 2 = 4.0

Comet:

3 / 1 = 3.0

| title  | average_rating |
|--------|----------------|
| Ava    | 4.0            |
| Beacon | 4.0            |
| Comet  | 3.0            |

### Step 5: Apply Tie-Breaking

```sql
order by avg(mr.rating) desc, m.title asc
```

Ava and Beacon both have an average rating of 4.0.

Ava comes first alphabetically.

### Step 6: Apply LIMIT 1

Second query output:

| results |
|---------|
| Ava     |

## Dry Run: Part 3 - UNION ALL

The first query returns the winning user:

Ava

The second query returns the winning movie:

Ava

### Correct Final Output

| results |
|---------|
| Ava     |
| Ava     |

Both rows must be preserved.

Using UNION instead would produce:

| results |
|---------|
| Ava     |

This would incorrectly remove one result.

## Original SQL Solution

```sql
# Write your MySQL query statement below

-- Find the user who rated the most movies
(select u.name as results

from users u
left join MovieRating mr

-- Match users with their ratings
on u.user_id= mr.user_id

-- Create one group for each user
group by u.user_id

-- Prioritize rating count, then alphabetical name
order by count(mr.user_id) desc , u.name

-- Retrieve the winning user
limit 1)

union all

-- Find the highest-rated movie in February 2020
(select m.title as results

from movies m
left join MovieRating mr

-- Match movies with their ratings
on m.movie_id= mr.movie_id

-- Consider only February 2020 ratings
where extract(year_month from created_at) = 202002

-- Create one group for each movie
group by m.movie_id

-- Prioritize average rating, then alphabetical title
order by avg(mr.rating) desc ,m.title

-- Retrieve the winning movie
limit 1)
```

The original SQL logic has been preserved.

The official table names are Users and Movies.

Using exact capitalization is preferable
on case-sensitive MySQL installations.

## Improved SQL Solution

```sql
(
    select u.name as results
    from Users u
    left join MovieRating mr
    on u.user_id = mr.user_id

    group by u.user_id, u.name

    order by count(mr.user_id) desc,
             u.name asc
    limit 1
)

union all

(
    select m.title as results
    from Movies m
    inner join MovieRating mr
    on m.movie_id = mr.movie_id

    where mr.created_at >= '2020-02-01'
    and mr.created_at < '2020-03-01'

    group by m.movie_id, m.title

    order by avg(mr.rating) desc,
             m.title asc
    limit 1
);
```

### Improvements

- Uses explicit ascending tie-breaking.
- Uses exact table-name capitalization.
- Includes descriptive columns in GROUP BY.
- Uses a half-open date range.
- Replaces the second LEFT JOIN with INNER JOIN.
- Retains LEFT JOIN in the user query to preserve
  users with zero ratings.
- Preserves UNION ALL.

If at least one rating exists and all ratings
reference valid users, INNER JOIN is also sufficient
for the first query because a zero-rating user
cannot win against a user with a positive count.

## Important Concept 1: Many-to-Many Relationships

A user can rate multiple movies.

A movie can receive ratings from multiple users.

This produces a many-to-many relationship.

Relational databases commonly represent such
relationships using a junction or associative table.

Here, MovieRating connects Users and Movies.

Unlike a simple junction table, it also contains
attributes of the relationship.

For example:

```text
User 1 rates Movie 101 with rating 5.
```

The rating belongs to the relationship between
the user and the movie.

It does not belong exclusively to either entity.

This pattern also appears in:

- Students and courses.
- Customers and products.
- Users and roles.
- Employees and projects.
- Posts and tags.

## Important Concept 2: Composite Primary Key

MovieRating has the composite primary key:

```sql
primary key (movie_id, user_id)
```

The complete combination must be unique.

Valid records:

| movie_id | user_id |
|----------|---------|
| 101      | 1       |
| 101      | 2       |
| 102      | 1       |

The following duplicate combination is prohibited:

| movie_id | user_id |
|----------|---------|
| 101      | 1       |
| 101      | 1       |

This guarantees that a user cannot have multiple
rating rows for the same movie.

Therefore:

```sql
count(movie_id)
```

and:

```sql
count(distinct movie_id)
```

produce the same count within each user's
group of actual rating records.

If the schema allowed multiple review versions,
COUNT(DISTINCT movie_id) might become necessary.

## Important Concept 3: INNER JOIN vs LEFT JOIN

INNER JOIN retains matching records only.

LEFT JOIN preserves every left-side record,
including those without matching records.

### INNER JOIN

```sql
select u.name, mr.movie_id
from Users u
inner join MovieRating mr
on u.user_id = mr.user_id;
```

Users without ratings do not appear.

### LEFT JOIN

```sql
select u.name, mr.movie_id
from Users u
left join MovieRating mr
on u.user_id = mr.user_id;
```

Users without ratings appear with NULL values
for the rating columns.

For the most active user requirement,
LEFT JOIN is valid and preserves all users.

When positive rating counts exist, users with
zero ratings cannot become the winner.

Consequently, INNER JOIN is usually sufficient
under that additional assumption.

## Important Concept 4: COUNT(*) vs COUNT(column)

Consider a user with no ratings.

After LEFT JOIN:

| user_id | name | mr.movie_id | mr.user_id |
|---------|------|-------------|------------|
| 4       | Dev  | NULL        | NULL       |

Using:

```sql
count(*)
```

returns 1 because one joined row exists.

Using:

```sql
count(mr.user_id)
```

returns 0 because the rating-side value is NULL.

Using:

```sql
count(u.user_id)
```

would also return 1 because the preserved
user-side key is non-NULL.

Therefore, the original query correctly uses:

```sql
count(mr.user_id)
```

When counting matching records after LEFT JOIN,
count a non-nullable column from the matched relation.

This is the same principle used in:

- Students and Examinations.
- Customer Who Visited but Did Not Make Any Transactions.
- Count Salary Categories.

## Important Concept 5: LEFT JOIN With a WHERE Filter

The original movie query contains:

```sql
from Movies m
left join MovieRating mr
on m.movie_id = mr.movie_id
where extract(year_month from created_at) = 202002
```

For a movie with no matching rating:

mr.created_at = NULL

Therefore:

EXTRACT(YEAR_MONTH FROM NULL) = NULL

The comparison evaluates to UNKNOWN.

WHERE excludes the record.

Consequently, the WHERE condition removes
the NULL-padded rows produced by LEFT JOIN.

For this requirement, the query behaves
like an INNER JOIN.

### Difference Between ON and WHERE

Consider:

```sql
select m.title, avg(mr.rating) as average_rating
from Movies m
left join MovieRating mr
on m.movie_id = mr.movie_id
and mr.created_at >= '2020-02-01'
and mr.created_at < '2020-03-01'
group by m.movie_id, m.title;
```

Here, the date condition is inside ON.

Movies without February ratings remain
in the output with NULL averages.

Moving the date condition into WHERE
removes those unmatched movies.

The appropriate placement depends on
whether unmatched movies should remain.

For the original highest-rated movie query,
only movies with eligible ratings are needed.

## Important Concept 6: Arithmetic Mean

AVG() calculates:

Sum of non-NULL values / Number of non-NULL values

Consider:

| Movie | Ratings   |
|-------|-----------|
| A     | 5, 5      |
| B     | 4, 4, 4   |

Movie A:

SUM = 10

AVG = 5

Movie B:

SUM = 12

AVG = 4

Movie B has the greater total rating.

Movie A has the greater average rating.

The problem requires Movie A.

Therefore, SUM(rating) cannot replace AVG(rating).

## Important Concept 7: AVG() and NULL

Consider the following ratings:

5, 3, NULL

AVG(rating) calculates:

(5 + 3) / 2 = 4

It does not calculate:

(5 + 3 + 0) / 3

AVG() ignores NULL values.

If every rating is NULL, or no rating rows
are available to an ungrouped aggregate,
AVG() returns NULL.

In production, the treatment of missing ratings
must match the business requirement.

## Important Concept 8: Lexicographical Ordering

Lexicographical ordering compares textual values
according to the applicable collation.

For simple names:

```text
Ava
Ben
Cara
Dev
```

Ascending lexical order places Ava first.

The original solution uses:

```sql
order by count(mr.user_id) desc, u.name
```

ASC is the default ordering direction.

Therefore, this is equivalent to:

```sql
order by count(mr.user_id) desc, u.name asc
```

The first expression is the primary ranking criterion.

The second expression is the tie-breaking criterion.

### Example

| User  | Rating Count |
|-------|--------------|
| Zoya  | 7            |
| Amit  | 5            |
| Rahul | 7            |

After sorting:

| User  | Rating Count |
|-------|--------------|
| Rahul | 7            |
| Zoya  | 7            |
| Amit  | 5            |

Amit does not win despite being alphabetically first.

Alphabetical ordering applies only when the
primary rating counts are equal.

## Important Concept 9: Database Collation

A collation defines how textual values
are compared and sorted.

Different collations may handle:

- Uppercase and lowercase letters.
- Accented characters.
- Language-specific ordering.
- Character equivalence.

For example, the relationship between:

Apple and apple

depends on the database collation.

The original problem uses the database's
applicable ordering semantics.

In production, explicit collation requirements
may be necessary for consistent multilingual sorting.

## Important Concept 10: Functional Dependency

The Users table has:

```sql
primary key (user_id)
```

Therefore:

user_id -> name

A user_id determines exactly one user name.

Similarly:

movie_id -> title

This explains why the original query can select:

```sql
u.name
```

while grouping by:

```sql
u.user_id
```

MySQL can recognize functional dependency
based on primary keys when applying
ONLY_FULL_GROUP_BY rules.

The original grouping is therefore different
from grouping by a column that is merely
unique in the current data but lacks a
recognized uniqueness constraint.

For broader SQL compatibility, write:

```sql
group by u.user_id, u.name
```

and:

```sql
group by m.movie_id, m.title
```

## Important Concept 11: EXTRACT()

EXTRACT() retrieves a specified component
from a date or datetime value.

Examples:

```sql
select extract(year from '2020-02-15');
-- 2020

select extract(month from '2020-02-15');
-- 2

select extract(day from '2020-02-15');
-- 15

select extract(year_month from '2020-02-15');
-- 202002
```

The original query uses YEAR_MONTH
to identify both the year and month.

This correctly excludes February ratings
from years other than 2020.

## Important Concept 12: Date Filtering Alternatives

### Method 1: EXTRACT()

```sql
where extract(year_month from created_at) = 202002
```

Correct and readable in MySQL.

### Method 2: YEAR() and MONTH()

```sql
where year(created_at) = 2020
and month(created_at) = 2
```

Correct, but applies functions to the date column.

### Method 3: DATE_FORMAT()

```sql
where date_format(created_at, '%Y-%m') = '2020-02'
```

Converts the date to a formatted string.

Correct in MySQL.

### Method 4: BETWEEN

```sql
where created_at between '2020-02-01'
and '2020-02-29'
```

Correct when created_at has type DATE.

For DATETIME or TIMESTAMP columns, this may
exclude records occurring later on February 29
because the upper date literal represents midnight.

### Method 5: Half-Open Date Range

```sql
where created_at >= '2020-02-01'
and created_at < '2020-03-01'
```

This includes the beginning of February
and excludes the beginning of March.

It also works with ordinary datetime values
throughout the final day of the month.

This is generally the most reusable formulation.

## Important Concept 13: Leap Years

2020 was a leap year.

Therefore, February 2020 had 29 days.

The following condition would be incorrect:

```sql
where created_at between '2020-02-01'
and '2020-02-28'
```

It excludes February 29.

The half-open interval:

```sql
created_at >= '2020-02-01'
and created_at < '2020-03-01'
```

does not require manually determining
the final day of the month.

## Important Concept 14: Sargability

Sargability refers to a predicate's suitability
for efficient index-based searching.

Compare:

```sql
where extract(year_month from created_at) = 202002
```

with:

```sql
where created_at >= '2020-02-01'
and created_at < '2020-03-01'
```

The first applies a function to every
candidate date.

The second defines a direct range over
the original column.

With a suitable B-tree index on created_at,
the range predicate may allow MySQL to
locate the eligible interval directly.

An ordinary index on created_at does not
necessarily support the function-based
predicate equally efficiently.

Functional indexes or indexed generated columns
may support such expressions in suitable schemas.

Performance must be verified using execution plans.

## Important Concept 15: UNION vs UNION ALL

UNION combines results and eliminates duplicates.

UNION ALL combines results without eliminating
duplicate complete rows.

Example:

```sql
select 'Ava' as results
union
select 'Ava';
```

Output:

| results |
|---------|
| Ava     |

Using UNION ALL:

```sql
select 'Ava' as results
union all
select 'Ava';
```

Output:

| results |
|---------|
| Ava     |
| Ava     |

Both rows represent independent requirements.

The values can be identical even when
their business meanings are different.

Therefore, UNION ALL is required.

## Important Concept 16: UNION Compatibility

Queries participating in UNION or UNION ALL
must return the same number of columns.

Corresponding columns must have compatible
data types.

First branch:

```sql
select u.name as results
```

Second branch:

```sql
select m.title as results
```

Both return one textual column.

The output column name is determined
by the first SELECT branch.

The second branch does not necessarily
need to repeat the alias results.

## Important Concept 17: Branch-Specific ORDER BY and LIMIT

The original solution encloses both branches
inside parentheses.

```sql
(
    select ...
    order by ...
    limit 1
)
union all
(
    select ...
    order by ...
    limit 1
);
```

Each ORDER BY and LIMIT applies to
its respective query branch.

Without the appropriate query structure,
ORDER BY and LIMIT could apply to the
combined result or produce a syntax error.

We need one winning user and one winning movie.

A single LIMIT 1 applied after UNION ALL
would incorrectly reduce the output to one row.

## Important Concept 18: Final Result Ordering

The conventional LeetCode solution places
the user query first and the movie query second.

However, UNION ALL does not provide a general
SQL guarantee of final row ordering.

For production queries requiring deterministic
ordering, introduce an explicit ordering column.

For example:

1 = User result

2 = Movie result

Then apply an outer ORDER BY.

A complete version is included below.

## Alternative Approach 1: Aggregate Before Joining

```sql
(
    select u.name as results
    from (
        select user_id,
               count(*) as rating_count
        from MovieRating
        group by user_id
    ) r
    join Users u
    on r.user_id = u.user_id

    order by r.rating_count desc,
             u.name asc
    limit 1
)

union all

(
    select m.title as results
    from (
        select movie_id,
               avg(rating) as average_rating
        from MovieRating
        where created_at >= '2020-02-01'
        and created_at < '2020-03-01'
        group by movie_id
    ) r
    join Movies m
    on r.movie_id = m.movie_id

    order by r.average_rating desc,
             m.title asc
    limit 1
);
```

### Intuition

MovieRating may contain many records
for each user and movie.

Instead of joining every individual rating
with its descriptive entity first,
aggregate ratings into smaller summaries.

Then retrieve user names and movie titles.

### Advantages

- Separates aggregation from descriptive data.
- May reduce intermediate join cardinality.
- Demonstrates multi-stage aggregation.
- Avoids grouping descriptive text columns.

The user branch assumes at least one valid rating
exists, because it excludes users with zero ratings.

Actual performance depends on the optimizer.

## Alternative Approach 2: Common Table Expressions

```sql
with user_counts as (
    select u.user_id,
           u.name,
           count(mr.user_id) as rating_count
    from Users u
    left join MovieRating mr
    on u.user_id = mr.user_id
    group by u.user_id, u.name
),
movie_averages as (
    select m.movie_id,
           m.title,
           avg(mr.rating) as average_rating
    from Movies m
    join MovieRating mr
    on m.movie_id = mr.movie_id
    where mr.created_at >= '2020-02-01'
    and mr.created_at < '2020-03-01'
    group by m.movie_id, m.title
)
(
    select name as results
    from user_counts
    order by rating_count desc, name asc
    limit 1
)
union all
(
    select title as results
    from movie_averages
    order by average_rating desc, title asc
    limit 1
);
```

This separates the calculation into named stages.

The CTEs calculate:

- Rating counts per user.
- Average February ratings per movie.

The final queries select one winner from each.

CTEs improve readability when aggregation results
are complex or need to be reused.

## Alternative Approach 3: ROW_NUMBER()

```sql
with user_counts as (
    select u.user_id,
           u.name,
           count(mr.user_id) as rating_count
    from Users u
    left join MovieRating mr
    on u.user_id = mr.user_id
    group by u.user_id, u.name
),
movie_averages as (
    select m.movie_id,
           m.title,
           avg(mr.rating) as average_rating
    from Movies m
    join MovieRating mr
    on m.movie_id = mr.movie_id
    where mr.created_at >= '2020-02-01'
    and mr.created_at < '2020-03-01'
    group by m.movie_id, m.title
),
ranked_users as (
    select name,
           row_number() over (
               order by rating_count desc, name asc
           ) as rn
    from user_counts
),
ranked_movies as (
    select title,
           row_number() over (
               order by average_rating desc, title asc
           ) as rn
    from movie_averages
)
select name as results
from ranked_users
where rn = 1

union all

select title as results
from ranked_movies
where rn = 1;
```

### Explanation

ROW_NUMBER() assigns a sequential position
according to the complete ranking criteria.

The record with rn = 1 is the winner.

This approach generalizes easily to Top-N queries.

For example:

```sql
where rn <= 3
```

returns the top three ranked records.

For the original requirement, ORDER BY
and LIMIT 1 are simpler.

## Alternative Approach 4: MAX() and MIN()

This approach separates the primary ranking
criterion from alphabetical tie-breaking.

```sql
with user_counts as (
    select u.user_id,
           u.name,
           count(mr.user_id) as rating_count
    from Users u
    left join MovieRating mr
    on u.user_id = mr.user_id
    group by u.user_id, u.name
),
movie_averages as (
    select m.movie_id,
           m.title,
           avg(mr.rating) as average_rating
    from Movies m
    join MovieRating mr
    on m.movie_id = mr.movie_id
    where mr.created_at >= '2020-02-01'
    and mr.created_at < '2020-03-01'
    group by m.movie_id, m.title
)
select min(name) as results
from user_counts
where rating_count = (
    select max(rating_count)
    from user_counts
)

union all

select min(title) as results
from movie_averages
where average_rating = (
    select max(average_rating)
    from movie_averages
);
```

### Intuition

First, find the maximum aggregate metric.

Then retain only records matching that maximum.

Finally, MIN(name) or MIN(title) selects
the lexicographically smallest tied candidate.

This demonstrates nested aggregation.

If no candidates exist, the ungrouped MIN()
returns NULL rather than an empty result set.

Therefore, this alternative assumes valid
candidates exist for both requirements.

## Alternative Approach 5: Explicit Final Result Ordering

```sql
with top_user as (
    select u.name as results
    from Users u
    left join MovieRating mr
    on u.user_id = mr.user_id
    group by u.user_id, u.name
    order by count(mr.user_id) desc, u.name asc
    limit 1
),
top_movie as (
    select m.title as results
    from Movies m
    join MovieRating mr
    on m.movie_id = mr.movie_id
    where mr.created_at >= '2020-02-01'
    and mr.created_at < '2020-03-01'
    group by m.movie_id, m.title
    order by avg(mr.rating) desc, m.title asc
    limit 1
),
combined as (
    select results, 1 as result_order
    from top_user

    union all

    select results, 2 as result_order
    from top_movie
)
select results
from combined
order by result_order;
```

The final ORDER BY guarantees that
the user result precedes the movie result.

The ordering column is not included
in the final output.

This is a useful production-oriented
formulation when row order is part of
the output contract.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| Original solution | Concise and logically correct |
| Improved date range | Better opportunity for index-range access |
| Aggregate before joining | Potentially smaller intermediate results |
| CTEs | Readable multi-stage processing |
| ROW_NUMBER() | Generalizes to Top-N ranking |
| MAX() and MIN() | Separates ranking and tie-breaking |
| Explicit result ordering | Guarantees final row order |

The original ORDER BY and LIMIT approach
is particularly suitable for retrieving
one winner from each category.

Window functions are useful when the
requirement expands to multiple ranked results.

## Common Incorrect Approaches

### 1. Using UNION Instead of UNION ALL

```sql
select ...
union
select ...;
```

Identical user names and movie titles
could collapse into one result.

### 2. Omitting Alphabetical Tie-Breaking

```sql
order by count(*) desc
limit 1
```

If two users have the same count,
the selected user may not satisfy
the alphabetical requirement.

### 3. Reversing the Sorting Priorities

```sql
order by u.name asc, count(*) desc
```

This prioritizes alphabetical order
before the number of rated movies.

The primary metric must appear first.

### 4. Filtering Both Queries by February

The most active reviewer must be determined
from the complete rating history.

Only the movie average is restricted
to February 2020.

### 5. Filtering Only the Month

```sql
where month(created_at) = 2
```

This includes February ratings
from every year.

### 6. Excluding February 29

```sql
where created_at <= '2020-02-28'
```

This misses the leap-day records.

### 7. Using SUM(rating) Instead of AVG(rating)

This rewards movies with more accumulated
rating points rather than higher mean ratings.

### 8. Using COUNT(rating) for the Movie Winner

This identifies the movie with the most
non-NULL ratings, not the highest average.

### 9. Using COUNT(*) After LEFT JOIN

Users without ratings incorrectly
receive a count of one.

Count a rating-side non-NULL key instead.

### 10. Calculating the Global Average

```sql
select avg(rating)
from MovieRating;
```

This calculates one average across all movies.

The problem requires an independent
average for each movie.

### 11. Using MAX(rating)

The movie containing the highest individual
rating may not have the highest mean rating.

### 12. Selecting the Movie Before Filtering Dates

Ranking movies across all dates and then
filtering the winning movie's ratings
changes the required calculation.

Date filtering must occur before AVG().

### 13. Rounding Before Ranking

```sql
order by round(avg(rating), 1) desc
```

Rounding can introduce artificial ties.

For example:

4.24 and 4.21

Both become 4.2 when rounded to one decimal place.

The original averages are different.

Rank using the unrounded aggregate.

### 14. Using One Final LIMIT 1

Applying one LIMIT after UNION ALL
returns only one of the two required results.

### 15. Assuming Different Entity Types Have Unique Text

User names are unique within Users.

Movie titles are unique within Movies.

That does not guarantee uniqueness across
both tables.

## Logical Query Execution Order

### First Branch

1. FROM Users.
2. JOIN MovieRating.
3. GROUP BY user identity.
4. Calculate COUNT(mr.user_id).
5. SELECT the user name.
6. ORDER BY rating count and name.
7. LIMIT 1.

### Second Branch

1. FROM Movies.
2. JOIN MovieRating.
3. WHERE filters February 2020 records.
4. GROUP BY movie identity.
5. Calculate AVG(rating).
6. SELECT the movie title.
7. ORDER BY average rating and title.
8. LIMIT 1.

### Final Operation

UNION ALL combines both selected results.

The actual physical execution strategy
is determined by the database optimizer.

## Mathematical Proof of Correctness

Let U be the set of users.

Let M be the set of movies.

Let R be the set of rating records.

### Part 1: User Rating Counts

For each user u, define:

C(u) = Number of rating records belonging to u.

Because (movie_id, user_id) is unique,
each rating record corresponds to a
different movie for that user.

The first query groups records by user_id.

COUNT(mr.user_id) therefore calculates C(u).

Sorting by C(u) in descending order
places the greatest count first.

For users having equal counts,
ascending name ordering selects the
lexicographically smallest name.

LIMIT 1 retrieves exactly the required user,
provided the user population is nonempty.

### Part 2: Movie Rating Averages

For each movie m, define R_F(m)
as its ratings submitted during February 2020.

For a movie with eligible non-NULL ratings:

A(m) = Sum of eligible ratings /
       Number of eligible non-NULL ratings

The date filter ensures that only the
required review period contributes.

GROUP BY movie_id calculates A(m)
independently for each movie.

Sorting by A(m) descending prioritizes
the movie with the greatest mean rating.

Ascending title ordering resolves ties.

LIMIT 1 retrieves the required movie,
assuming an eligible candidate exists.

### Part 3: Combining Results

The two queries solve independent requirements.

UNION ALL preserves both rows, even
when their textual values are identical.

Therefore, the original query returns
the correct winning entities.

## Complexity Analysis

Let:

- U = Number of users.
- M = Number of movies.
- R = Total number of rating records.
- F = Number of February 2020 rating records.
- G = Number of movies having eligible ratings.

We have:

F <= R

G <= M

### User Query

With efficient join access and aggregation,
the relevant users and rating records may
be processed in approximately O(U + R) work.

Grouping maintains one count per user.

A full sort of user-level results may require:

O(U log U)

However, because LIMIT 1 is used,
the optimizer may use a more efficient
top-result selection strategy.

### Movie Query

Without a suitable date index, identifying
February ratings may require scanning
all R rating records.

With efficient hash grouping:

Aggregation processing: Expected O(F)

A full sort of grouped movie averages:

O(G log G)

With indexed date-range access, retrieving
the eligible rating records may be cheaper
when February represents a selective interval.

### UNION ALL

The two branches return at most one row each.

Combining the results requires constant work.

### Possible Overall Complexity

Under efficient full-scan joins, hash aggregation
and full sorting of grouped results:

O(U + M + R + U log U + G log G)

This is an illustrative execution model.

It is not a guaranteed MySQL complexity bound.

### Auxiliary Space

Possible group-level aggregation storage:

O(U + G)

Database sorting, joins and materialization
may require additional space.

### Important Clarification

Actual SQL performance depends on:

- Join algorithms.
- Existing indexes.
- Data distribution.
- Date selectivity.
- Aggregation strategy.
- Top-N sorting optimization.
- Database memory.
- Optimizer decisions.

## Performance Considerations

### 1. Existing Primary-Key Indexes

Users:

```sql
primary key (user_id)
```

Movies:

```sql
primary key (movie_id)
```

MovieRating:

```sql
primary key (movie_id, user_id)
```

The first two keys support efficient
entity lookups.

The composite MovieRating key enforces
rating uniqueness.

### 2. Index on user_id

The MovieRating primary key begins
with movie_id rather than user_id.

For workloads frequently calculating
user-level rating statistics, consider:

```sql
create index idx_rating_user
on MovieRating(user_id);
```

This may support grouping and lookup
operations based on user_id.

A suitable index may already exist if
the production schema declares a foreign key.

Inspect existing indexes before adding one.

### 3. Index on created_at

```sql
create index idx_rating_date
on MovieRating(created_at);
```

This may help retrieve reviews within
a specific date range.

Its effectiveness depends on how
selective the requested period is.

### 4. Composite Index for Monthly Movie Reports

```sql
create index idx_rating_date_movie
on MovieRating(created_at, movie_id, rating);
```

This index may support:

- Date-range filtering.
- Access to movie identifiers.
- Access to rating values without
  reading unrelated table columns.

However, because created_at is the leading
range-filtered column, this index does not
automatically eliminate grouping or sorting
by movie_id.

Index design must match the actual workload.

### 5. Leftmost Prefix Principle

The index:

(movie_id, user_id)

is naturally aligned with movie_id lookups
and complete movie-user pair lookups.

It is generally less directly aligned
with user_id-only lookups.

The order of columns in a composite
index matters.

### 6. Aggregate Before Joining

If millions of rating records reduce
to thousands of user-level summaries,
pre-aggregation can reduce the number
of subsequent descriptive joins.

However, the optimizer may already
perform equivalent transformations.

Measure rather than assume improvements.

### 7. Avoid Unnecessary DISTINCT

The composite primary key guarantees
one rating per user-movie combination.

COUNT(DISTINCT movie_id) is unnecessary
for the original user count.

It could introduce additional
deduplication work.

### 8. Use EXPLAIN

```sql
explain
select m.title,
       avg(mr.rating) as average_rating
from Movies m
join MovieRating mr
on m.movie_id = mr.movie_id
where mr.created_at >= '2020-02-01'
and mr.created_at < '2020-03-01'
group by m.movie_id, m.title
order by average_rating desc, m.title asc
limit 1;
```

EXPLAIN helps inspect:

- Join order.
- Index usage.
- Access methods.
- Estimated rows examined.
- Temporary tables.
- Sorting operations.

EXPLAIN ANALYZE, where supported,
provides actual execution statistics.

No additional indexes are required
for the original LeetCode submission.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Multiple users have equal counts | Choose smallest name |
| Multiple movies have equal averages | Choose smallest title |
| Winning user and movie have identical text | Preserve both rows |
| Rating created on February 1 | Include |
| Rating created on February 29 | Include |
| Rating created on March 1 | Exclude from movie average |
| Rating created in February 2019 | Exclude from movie average |
| User has no ratings | Count zero with LEFT JOIN |
| Movie has no February ratings | Exclude from movie ranking |
| Movie has one eligible rating | Its average equals that rating |
| Movies have different rating counts | Compare averages, not totals |
| All eligible movies have equal averages | Choose smallest title |
| All users have equal counts | Choose smallest name |
| Input records are unordered | GROUP BY and ORDER BY handle them |
| Duplicate user-movie rating | Prohibited by composite primary key |
| Entire rating history is empty | LEFT JOIN user branch retains users |
| No eligible movie ratings exist | Movie branch returns no winner |

The problem is intended to identify both winners.

In a production reporting system, missing winners
would require an explicitly defined output policy.

## Connection With DSA and Competitive Programming

The same problem can be solved using hash maps,
aggregation and comparator-based selection.

### C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

struct User {
    int id;
    string name;
};

struct Movie {
    int id;
    string title;
};

struct Rating {
    int movieId;
    int userId;
    int rating;
    string createdAt;
};

vector<string> movieRating(
    const vector<User>& users,
    const vector<Movie>& movies,
    const vector<Rating>& ratings
) {
    // User ID -> number of rated movies
    unordered_map<int, long long> userCounts;

    // Movie ID -> {rating sum, rating count}
    unordered_map<int, pair<long long, long long>>
        movieStats;

    for (const auto& r : ratings) {

        // First requirement uses every rating
        userCounts[r.userId]++;

        // Second requirement uses only February 2020
        if (r.createdAt >= "2020-02-01" &&
            r.createdAt < "2020-03-01") {

            movieStats[r.movieId].first += r.rating;
            movieStats[r.movieId].second++;
        }
    }

    string bestUser;
    long long bestCount = -1;

    for (const auto& u : users) {

        long long count = userCounts[u.id];

        if (count > bestCount ||
            (count == bestCount &&
             u.name < bestUser)) {

            bestCount = count;
            bestUser = u.name;
        }
    }

    string bestMovie;

    long long bestSum = 0;
    long long bestRatingCount = 0;

    for (const auto& m : movies) {

        auto it = movieStats.find(m.id);

        // Ignore movies without eligible ratings
        if (it == movieStats.end()) {
            continue;
        }

        long long sum = it->second.first;
        long long count = it->second.second;

        // Compare average ratings by cross multiplication
        __int128 left =
            (__int128)sum * bestRatingCount;

        __int128 right =
            (__int128)bestSum * count;

        if (bestRatingCount == 0 ||
            left > right ||
            (left == right && m.title < bestMovie)) {

            bestSum = sum;
            bestRatingCount = count;
            bestMovie = m.title;
        }
    }

    vector<string> result;

    if (!users.empty()) {
        result.push_back(bestUser);
    }

    if (bestRatingCount > 0) {
        result.push_back(bestMovie);
    }

    return result;
}
```

### Important Assumptions

- Rating values are non-NULL integers.
- Each user-movie pair occurs at most once.
- Dates use valid YYYY-MM-DD formatting.
- C++ string ordering is appropriate for the
  example names and titles.
- __int128 is a compiler extension supported
  by GCC and Clang.

### Why Use Cross Multiplication?

Suppose two movies have average ratings:

Movie A = S1 / C1

Movie B = S2 / C2

Where both counts are positive.

Instead of comparing floating-point averages,
compare:

S1 * C2

with:

S2 * C1

Example:

Movie A:

Sum = 8

Count = 2

Average = 4

Movie B:

Sum = 12

Count = 3

Average = 4

Cross multiplication:

8 * 3 = 24

12 * 2 = 24

The averages are equal.

Therefore, alphabetical tie-breaking applies.

This avoids floating-point comparison issues.

A sufficiently wide integer type is required
to prevent multiplication overflow.

### Complexity

Process rating records: Expected O(R)

Find winning user: Expected O(U)

Find winning movie: Expected O(M)

Overall expected time:

O(R + U + M)

Auxiliary space:

O(U + M)

These estimates assume efficient hash operations
and bounded string-processing costs.

Unlike the SQL formulation, this implementation
selects the best candidate directly without
sorting every aggregate result.

## SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| GROUP BY user_id | Hash map keyed by user ID |
| GROUP BY movie_id | Hash map keyed by movie ID |
| COUNT() | Counter increment |
| SUM(rating) | Accumulated rating sum |
| AVG(rating) | Sum divided by count |
| WHERE date range | Conditional filtering |
| ORDER BY DESC | Primary metric comparison |
| ORDER BY name ASC | Lexicographical comparison |
| LIMIT 1 | Retain best candidate |
| UNION ALL | Append both results to vector |
| Composite key | Unique user-movie pair |

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

Independent aggregation requirements,
multi-column ranking and tie-breaking.

### 2. Why are two queries necessary?

The user and movie winners are calculated
using different entities, metrics and date filters.

They can be solved independently and combined.

### 3. Why did you use UNION ALL?

The winning user's name could be identical
to the winning movie's title.

Both results must be preserved.

### 4. Why is COUNT(DISTINCT movie_id) unnecessary?

The composite primary key guarantees that
a user has at most one rating record
for each movie.

### 5. What is the relationship between Users and Movies?

Many-to-many.

MovieRating is the associative relation.

### 6. Why is COUNT(mr.user_id) used instead of COUNT(*)?

With LEFT JOIN, an unmatched user still
produces one joined row.

COUNT(*) would count that row.

COUNT(mr.user_id) ignores the NULL value.

### 7. Is LEFT JOIN necessary in the first query?

Not when a valid positive rating count exists.

A user with zero ratings cannot win.

LEFT JOIN is more general because it
also preserves users when no ratings exist.

### 8. Why does the second LEFT JOIN behave like INNER JOIN?

The WHERE condition on created_at
removes unmatched NULL-padded rows.

### 9. What happens if the date filter is moved into ON?

LEFT JOIN preserves movies without
ratings during the specified period.

Their average becomes NULL.

### 10. Why does the first query not filter February?

It measures user activity over
the complete rating history.

Only the movie-average requirement
is restricted to February 2020.

### 11. Why use AVG() instead of SUM()?

The number of ratings differs across movies.

The problem compares mean ratings,
not accumulated rating points.

### 12. What happens when AVG() encounters NULL?

NULL values are ignored.

If no non-NULL values exist,
AVG() returns NULL.

### 13. Why is the sorting direction DESC for rating counts?

The largest count must appear first.

### 14. Why is the sorting direction ASC for names?

It selects the lexicographically
smallest name when counts are tied.

### 15. How does multi-column ORDER BY work?

SQL sorts using the first expression.

When first-expression values are equal,
it compares the second expression.

### 16. Why use LIMIT 1 in each branch?

Each independent requirement needs
exactly one winning candidate.

### 17. Why are the UNION branches enclosed in parentheses?

They isolate each branch's local
ORDER BY and LIMIT operations.

### 18. Can UNION ALL guarantee final output order?

Not as a general SQL guarantee.

Use an outer ORDER BY with an explicit
result-order column when necessary.

### 19. Why is EXTRACT(YEAR_MONTH ...) correct?

It checks the year and month together,
excluding February ratings from other years.

### 20. Why prefer a half-open date range?

It works without manually specifying
the last day of the month.

It is also suitable for datetime values
and potential index-range access.

### 21. How many days did February 2020 contain?

29 days because 2020 was a leap year.

### 22. What is sargability?

The suitability of a search predicate
for efficient indexed access.

A direct date-range predicate is often
more suitable than applying functions
to the indexed date column.

### 23. Is the original GROUP BY valid?

Yes, in MySQL when functional dependency
on the grouped primary key is recognized.

Including the descriptive column explicitly
makes the grouping intention more portable.

### 24. What is a functional dependency?

A relationship where one attribute
or attribute set determines another.

For example:

user_id -> name

### 25. Can we solve this using ROW_NUMBER()?

Yes.

Calculate the group-level statistics first.

Then rank them using:

```sql
row_number() over (
    order by rating_count desc, name asc
)
```

Finally, retain rn = 1.

### 26. What is the difference between ROW_NUMBER(),
RANK() and DENSE_RANK()?

ROW_NUMBER assigns a different sequential
position to every record.

RANK gives equal ranks to tied records
and leaves gaps after ties.

DENSE_RANK gives equal ranks to tied
records without leaving gaps.

### 27. How would you return every user tied
for the greatest rating count?

```sql
with user_counts as (
    select u.user_id,
           u.name,
           count(mr.user_id) as rating_count
    from Users u
    left join MovieRating mr
    on u.user_id = mr.user_id
    group by u.user_id, u.name
),
ranked as (
    select name,
           rating_count,
           dense_rank() over (
               order by rating_count desc
           ) as ranking
    from user_counts
)
select name, rating_count
from ranked
where ranking = 1
order by name;
```

Do not include name inside the window's
ranking expression when metric ties
must receive the same rank.

### 28. How would you find the top three movies
by February average rating?

```sql
select m.title,
       avg(mr.rating) as average_rating
from Movies m
join MovieRating mr
on m.movie_id = mr.movie_id
where mr.created_at >= '2020-02-01'
and mr.created_at < '2020-03-01'
group by m.movie_id, m.title
order by average_rating desc, m.title asc
limit 3;
```

This retrieves exactly three movies
when at least three eligible movies exist.

### 29. How would you find the three highest
distinct average-rating levels?

Use DENSE_RANK() ordered by the average
rating alone.

Retain all records with rank <= 3.

This may return more than three movies
when ratings are tied.

### 30. How would you find the second most
active user?

```sql
select u.name,
       count(mr.user_id) as rating_count
from Users u
left join MovieRating mr
on u.user_id = mr.user_id
group by u.user_id, u.name
order by rating_count desc, u.name asc
limit 1 offset 1;
```

This selects the second user in the
complete deterministic ordering.

For the second distinct count, use
DENSE_RANK() on rating_count instead.

### 31. How would you find users who have
never rated any movie?

```sql
select u.user_id, u.name
from Users u
where not exists (
    select 1
    from MovieRating mr
    where mr.user_id = u.user_id
);
```

This is an anti-join pattern.

### 32. How would you find movies with no
ratings in February 2020?

```sql
select m.movie_id, m.title
from Movies m
where not exists (
    select 1
    from MovieRating mr
    where mr.movie_id = m.movie_id
    and mr.created_at >= '2020-02-01'
    and mr.created_at < '2020-03-01'
);
```

The date condition belongs inside
the existence check.

### 33. How would you find movies having
at least 10 ratings?

```sql
select m.movie_id,
       m.title,
       count(*) as rating_count
from Movies m
join MovieRating mr
on m.movie_id = mr.movie_id
group by m.movie_id, m.title
having count(*) >= 10;
```

HAVING filters the calculated group count.

### 34. How would you find the highest-rated
movie with at least 10 February reviews?

```sql
select m.title,
       avg(mr.rating) as average_rating
from Movies m
join MovieRating mr
on m.movie_id = mr.movie_id
where mr.created_at >= '2020-02-01'
and mr.created_at < '2020-03-01'
group by m.movie_id, m.title
having count(mr.rating) >= 10
order by average_rating desc, m.title asc
limit 1;
```

The minimum-review condition prevents
movies with very few ratings from
qualifying under the modified requirement.

### 35. How would you calculate monthly
average ratings for every movie?

```sql
select m.movie_id,
       m.title,
       extract(year_month from mr.created_at)
           as rating_month,
       avg(mr.rating) as average_rating,
       count(mr.rating) as rating_count
from Movies m
join MovieRating mr
on m.movie_id = mr.movie_id
group by m.movie_id,
         m.title,
         extract(year_month from mr.created_at)
order by rating_month, m.title;
```

This creates one group for each
movie-month combination.

### 36. How would you find the highest-rated
movie independently for every month?

```sql
with monthly_ratings as (
    select m.movie_id,
           m.title,
           extract(year_month from mr.created_at)
               as rating_month,
           avg(mr.rating) as average_rating
    from Movies m
    join MovieRating mr
    on m.movie_id = mr.movie_id
    group by m.movie_id,
             m.title,
             extract(year_month from mr.created_at)
),
ranked as (
    select *,
           row_number() over (
               partition by rating_month
               order by average_rating desc, title asc
           ) as rn
    from monthly_ratings
)
select rating_month, title, average_rating
from ranked
where rn = 1
order by rating_month;
```

PARTITION BY creates independent
movie rankings for every month.

### 37. How would you find users whose average
rating exceeds the overall average?

```sql
select u.name,
       avg(mr.rating) as user_average
from Users u
join MovieRating mr
on u.user_id = mr.user_id
group by u.user_id, u.name
having avg(mr.rating) > (
    select avg(rating)
    from MovieRating
);
```

The scalar subquery calculates the
global average rating.

### 38. How would you calculate the percentage
of positive ratings for each movie?

Assume ratings of at least 4 are positive.

```sql
select movie_id,
       round(
           avg(
               case
                   when rating >= 4 then 100
                   when rating is not null then 0
               end
           ),
           2
       ) as positive_percentage
from MovieRating
group by movie_id;
```

This combines conditional expressions
with aggregation.

NULL ratings are excluded from the denominator.

### 39. Why should averages not be rounded before ranking?

Rounding can create ties between
originally different averages.

Use the original average for comparison.

Round only for display when required.

### 40. How would you optimize this for
millions of ratings?

Possible techniques include:

- Index user_id for user-level statistics.
- Index created_at for date-range access.
- Aggregate ratings before joining descriptions.
- Maintain per-user rating counts.
- Maintain per-movie rating sums and counts.
- Maintain monthly summary tables.
- Cache frequently requested leaderboards.
- Analyze execution plans.
- Avoid unnecessary sorting and deduplication.

The appropriate design depends on
query volume, update frequency,
consistency and latency requirements.

## Advanced Concept: Top-N Queries

The original problem is a Top-1 query.

Common SQL Top-N patterns include:

```sql
order by metric desc
limit N
```

For exactly N records in a deterministic order,
use ORDER BY with suitable tie-breakers.

For Top-N per group:

```sql
row_number() over (
    partition by group_id
    order by metric desc
)
```

For the top N distinct metric levels:

```sql
dense_rank() over (
    partition by group_id
    order by metric desc
)
```

This distinction is particularly important
for Department Top Three Salaries,
which appears later in SQL 50.

## Advanced Concept: Weighted Average

Suppose Movie A receives:

| Month | Rating Count | Average |
|-------|--------------|---------|
| Jan   | 2            | 5       |
| Feb   | 10           | 3       |

The average of monthly averages is:

(5 + 3) / 2 = 4

However, the correct combined average is:

(2 * 5 + 10 * 3) / (2 + 10)

= 40 / 12

= 3.3333

Averages cannot generally be combined
by simply averaging the averages.

The number of observations must be considered.

This is why production aggregate tables
often store both SUM and COUNT.

## Production System Design: Movie Rating Platform

This section is a hypothetical production
extension, not part of the LeetCode implementation.

Suppose a movie-rating application must support:

- User reviews.
- Rating updates.
- Movie leaderboards.
- Monthly rating statistics.
- Reviewer activity statistics.
- Historical reporting.
- Concurrent rating submissions.

## Approach 1: Normalized Rating Schema

```sql
create table Users (
    user_id bigint primary key,
    name varchar(100) not null
);

create table Movies (
    movie_id bigint primary key,
    title varchar(255) not null
);

create table MovieRating (
    movie_id bigint not null,
    user_id bigint not null,
    rating tinyint not null,
    created_at datetime(6) not null,
    updated_at datetime(6) null,

    primary key (movie_id, user_id),

    foreign key (movie_id)
        references Movies(movie_id),

    foreign key (user_id)
        references Users(user_id),

    check (rating between 1 and 5)
);
```

Unlike the simplified LeetCode schema,
a production system may allow different
users or movies to share displayed names.

Stable IDs remain the authoritative identifiers.

The rating-scale constraint is an illustrative
production business rule.

## Approach 2: Precomputed Movie Rating Statistics

Repeatedly scanning millions of reviews
to calculate current movie averages
can be expensive.

Maintain a summary table:

```sql
create table MovieRatingSummary (
    movie_id bigint primary key,
    rating_sum bigint not null default 0,
    rating_count bigint not null default 0,

    foreign key (movie_id)
        references Movies(movie_id),

    check (rating_count >= 0)
);
```

Calculate the average using:

```sql
select movie_id,
       rating_sum / nullif(rating_count, 0)
           as average_rating
from MovieRatingSummary;
```

This avoids storing a rounded average
as the authoritative aggregate.

## Approach 3: Incremental Rating Updates

Suppose a movie currently has:

Rating Sum = 40

Rating Count = 10

Average = 4

A user submits a new rating of 5.

Updated Sum = 45

Updated Count = 11

Updated Average = 45 / 11

Approximately 4.0909.

### Existing Rating Update

Suppose a user changes their rating
from 3 to 5.

Updated Sum = Old Sum - 3 + 5

Rating Count remains unchanged.

If the old sum was 40:

Updated Sum = 42

Updated Count = 10

Updated Average = 4.2

It would be incorrect to increment
the rating count for a rating edit.

### Rating Deletion

If a rating of 4 is removed:

Updated Sum = Old Sum - 4

Updated Count = Old Count - 1

The system must maintain consistency
between the source ratings and summary.

## Approach 4: Monthly Rating Statistics

```sql
create table MonthlyMovieRatingSummary (
    movie_id bigint not null,
    rating_month date not null,
    rating_sum bigint not null default 0,
    rating_count bigint not null default 0,

    primary key (movie_id, rating_month),

    foreign key (movie_id)
        references Movies(movie_id),

    check (rating_count >= 0)
);
```

rating_month can represent the first
day of the relevant month.

For example:

2020-02-01

This permits efficient monthly leaderboards.

```sql
select m.title,
       s.rating_sum / nullif(s.rating_count, 0)
           as average_rating
from MonthlyMovieRatingSummary s
join Movies m
on s.movie_id = m.movie_id
where s.rating_month = '2020-02-01'
and s.rating_count > 0
order by average_rating desc, m.title asc
limit 1;
```

A production system must define whether
a rating edit changes its original month's
statistics or belongs to a new event month.

## Approach 5: Transactions and Concurrency

When a rating is submitted:

1. Validate the user and movie.
2. Check whether a previous rating exists.
3. Insert or update the rating record.
4. Calculate the change in rating sum and count.
5. Update the movie summary.
6. Update the relevant monthly summary.
7. Commit the transaction.

Concurrent operations must not overwrite
each other's aggregate changes.

Use appropriate database transactions,
locking or atomic update operations.

Retries must not increment counters twice.

Idempotency and the composite primary key
help prevent duplicate processing.

## Approach 6: Caching Leaderboards

A frequently requested Top-N movie list
could be cached.

Possible cache key:

```text
leaderboard:movies:2020-02:top10
```

The cached value contains the ranked movies.

Advantages:

- Reduced database query load.
- Faster repeated reads.
- Predictable response time.

Challenges:

- Cache invalidation.
- Rating updates.
- Stale rankings.
- Consistency between cache and database.

The authoritative rating data should remain
in the database.

The cache is a derived representation.

## Advanced System Design Concept: Average Rating Bias

A movie with one review of 5 stars
could rank above a movie with thousands
of reviews averaging 4.9 stars.

That is correct under the original
LeetCode requirement.

However, a production recommendation platform
might account for confidence and sample size.

One possible approach is a Bayesian-style
weighted rating:

Weighted Rating =

(v / (v + m)) * R
+
(m / (v + m)) * C

Where:

- v = Number of ratings received by the movie.
- R = Movie's average rating.
- m = Chosen prior strength.
- C = Overall prior mean rating.

This shrinks small-sample averages
toward the prior mean.

For large rating counts, the movie's own
average receives more weight.

This is a proposed ranking method,
not part of the original SQL requirement.

## Relationship With Previous Problems

### 1731. The Number of Employees Which Report
to Each Employee

Used COUNT(), AVG() and functional dependency.

The current problem applies these concepts
to two independent entity populations.

### 570. Managers With at Least 5 Direct Reports

Used grouped counts.

The current problem ranks grouped counts
to retrieve one winning user.

### 1193. Monthly Transactions I

Used monthly date grouping.

The current problem filters one specific
year-month before calculating an average.

### 1251. Average Selling Price

Introduced weighted-average calculations.

The current problem uses ordinary arithmetic
mean because each rating contributes
one observation.

### 1789. Primary Department for Each Employee

Used UNION to combine separate business rules.

The current problem specifically requires
UNION ALL to preserve potentially identical
result values.

### 1164. Product Price at a Given Date

Used temporal filtering before aggregation.

The current problem also filters dates
before calculating the required aggregate.

### 1204. Last Person to Fit in the Bus

Used ORDER BY DESC and LIMIT 1 to select
the last eligible boarding position.

The current problem uses the same selection
pattern with additional alphabetical tie-breaking.

### 1907. Count Salary Categories

Used multiple aggregate queries combined
with UNION or UNION ALL.

The current problem combines independent
ranking results rather than fixed categories.

### 1978. Employees Whose Manager Left the Company

Introduced NOT EXISTS and anti-joins.

Those techniques can identify unrated movies
and users who have never submitted reviews.

## Key Takeaways

- Separate independent business requirements.
- Many-to-many relationships use associative tables.
- Composite primary keys enforce pair uniqueness.
- COUNT(column) ignores NULL values.
- COUNT(*) counts all result rows.
- LEFT JOIN can preserve zero-count entities.
- WHERE filters can remove unmatched LEFT JOIN rows.
- AVG() calculates arithmetic mean.
- Total rating and average rating are different metrics.
- Apply temporal filters before aggregation.
- EXTRACT(YEAR_MONTH ...) checks year and month together.
- Half-open date ranges handle month boundaries cleanly.
- February 2020 included February 29.
- Secondary ORDER BY expressions resolve ties.
- Lexicographical ordering depends on collation.
- Functional dependency affects valid GROUP BY queries.
- Branch-specific ORDER BY and LIMIT require clear scope.
- UNION ALL preserves duplicate result values.
- UNION may incorrectly collapse independent results.
- Final output ordering requires an explicit ORDER BY
  when a deterministic order is essential.
- ROW_NUMBER supports exact Top-N selection.
- DENSE_RANK supports tied metric levels.
- Do not round averages before ranking.
- Direct date-range predicates may improve index access.
- Composite index column order matters.
- Store SUM and COUNT for reusable average statistics.
- Combining averages generally requires weighting.
- Production rating updates require consistency.
- Ranking systems may need minimum sample sizes
  or confidence-aware scoring.

## References

- [LeetCode Problem](https://leetcode.com/problems/movie-rating/)
- [MySQL Aggregate Functions](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html)
- [MySQL GROUP BY Handling](https://dev.mysql.com/doc/refman/8.4/en/group-by-handling.html)
- [MySQL Date and Time Functions](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html)
