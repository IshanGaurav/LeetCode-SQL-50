# 2356. Number of Unique Subjects Taught by Each Teacher

## Problem Link

[LeetCode - Number of Unique Subjects Taught by Each Teacher](https://leetcode.com/problems/number-of-unique-subjects-taught-by-each-teacher/)

**Difficulty:** Easy

**SQL Concepts:** GROUP BY, COUNT(), DISTINCT, COUNT(DISTINCT), Composite Primary Keys, Duplicate Handling, Aggregate Functions, HAVING, Derived Tables, CTEs

## Problem Understanding

We are given the following table:

### Teacher

| Column     | Data Type |
|------------|-----------|
| teacher_id | int       |
| subject_id | int       |
| dept_id    | int       |

- (subject_id, dept_id) is the composite primary key.
- Each record represents a teaching assignment.
- A teacher can teach multiple subjects.
- A teacher can teach the same subject in multiple
  departments.
- Different teachers may teach the same subject
  in different departments.

We need to calculate how many distinct subjects
are taught by each teacher.

The output must contain:

- teacher_id
- cnt

The result can be returned in any order.

## Intuition

The Teacher table contains individual teaching
assignments across different departments.

However, the problem asks for the number of
unique subjects taught by each teacher, regardless
of the department in which they are taught.

Suppose a teacher teaches Mathematics in three
different departments.

The table would contain three separate records.

However, Mathematics must contribute only once
to the final subject count.

Using COUNT(subject_id) would count all three
records and produce an incorrect result.

Therefore, we need COUNT(DISTINCT subject_id).

Since the subject count must be calculated
independently for every teacher, we use GROUP BY
teacher_id.

Combining GROUP BY with COUNT(DISTINCT) produces
the required result directly.

## Observations

- A teacher may appear in multiple records.
- A teacher can teach multiple distinct subjects.
- The same teacher may teach the same subject
  in multiple departments.
- Every teaching assignment does not necessarily
  represent a unique subject.
- COUNT(*) counts all teaching assignments.
- COUNT(subject_id) counts non-NULL subject IDs.
- COUNT(DISTINCT subject_id) counts unique subjects.
- GROUP BY teacher_id creates one group per teacher.
- dept_id is irrelevant to the final calculation.
- The composite primary key does not guarantee
  uniqueness of (teacher_id, subject_id).
- DISTINCT is essential in the original approach.
- No JOIN or subquery is required.
- No WHERE or HAVING clause is required.
- No ORDER BY clause is necessary.
- The output contains one row per teacher
  represented in the Teacher table.

## Approach

1. Access the Teacher table.
2. Group records using teacher_id.
3. Identify the distinct subject IDs within
   each teacher's group.
4. Count those unique subject IDs using
   COUNT(DISTINCT subject_id).
5. Assign the alias cnt to the calculated count.
6. Return teacher_id and cnt.

## Dry Run

### Example Input: Teacher

| teacher_id | subject_id | dept_id |
|------------|------------|---------|
| 101        | 1          | 10      |
| 101        | 1          | 20      |
| 101        | 2          | 10      |
| 101        | 2          | 30      |
| 101        | 3          | 10      |
| 102        | 4          | 20      |
| 102        | 4          | 30      |
| 102        | 5          | 20      |
| 103        | 6          | 10      |
| 103        | 6          | 20      |
| 103        | 6          | 30      |
| 104        | 7          | 10      |

There are 12 teaching assignments belonging
to four teachers.

### Step 1: Apply GROUP BY

```sql
group by teacher_id
```

Create a separate group for each teacher.

Teacher 101:

Subject IDs: 1, 1, 2, 2, 3

Teacher 102:

Subject IDs: 4, 4, 5

Teacher 103:

Subject IDs: 6, 6, 6

Teacher 104:

Subject IDs: 7

### Intermediate Groups

| teacher_id | Subject IDs   | Total Assignments |
|------------|---------------|-------------------|
| 101        | 1, 1, 2, 2, 3 | 5                 |
| 102        | 4, 4, 5       | 3                 |
| 103        | 6, 6, 6       | 3                 |
| 104        | 7             | 1                 |

### Step 2: Identify DISTINCT Subjects

Within each teacher's group, repeated subject
IDs are considered only once.

| teacher_id | Original Subjects | Distinct Subjects |
|------------|-------------------|-------------------|
| 101        | 1, 1, 2, 2, 3     | 1, 2, 3           |
| 102        | 4, 4, 5           | 4, 5              |
| 103        | 6, 6, 6           | 6                 |
| 104        | 7                 | 7                 |

Notice that DISTINCT operates independently
within each teacher's group.

### Step 3: Apply COUNT()

Teacher 101:

Unique subjects = {1, 2, 3}

Count = 3

Teacher 102:

Unique subjects = {4, 5}

Count = 2

Teacher 103:

Unique subjects = {6}

Count = 1

Teacher 104:

Unique subjects = {7}

Count = 1

### Final Output

| teacher_id | cnt |
|------------|-----|
| 101        | 3   |
| 102        | 2   |
| 103        | 1   |
| 104        | 1   |

### Comparison With Ordinary COUNT()

| teacher_id | COUNT(subject_id) | COUNT(DISTINCT subject_id) |
|------------|-------------------|----------------------------|
| 101        | 5                 | 3                          |
| 102        | 3                 | 2                          |
| 103        | 3                 | 1                          |
| 104        | 1                 | 1                          |

Ordinary COUNT() counts teaching assignments.

COUNT(DISTINCT subject_id) counts unique subjects.

The second calculation satisfies the requirement.

## SQL Solution

```sql
# Write your MySQL query statement below

-- Retrieve the teacher ID
select teacher_id ,

-- Count unique subjects taught by each teacher
count(distinct subject_id ) as cnt

from teacher

-- Calculate the count independently for each teacher
group by teacher_id
```

The original SQL logic has been preserved.

## Important Concept 1: COUNT()

COUNT() is an aggregate function used to count
records or non-NULL values.

### Syntax

```sql
COUNT(expression)
```

Different forms of COUNT() provide different
results.

| Expression | Description |
|------------|-------------|
| COUNT(*) | Counts all rows |
| COUNT(1) | Counts all rows |
| COUNT(column) | Counts non-NULL values |
| COUNT(DISTINCT column) | Counts unique non-NULL values |

### Example

Consider the following values:

| subject_id |
|------------|
| 1          |
| 1          |
| 2          |
| 3          |
| NULL       |

COUNT(*) = 5

COUNT(subject_id) = 4

COUNT(DISTINCT subject_id) = 3

The distinct non-NULL subject IDs are:

1, 2, 3

Therefore, their count is 3.

The NULL example is illustrative. In the original
problem, subject_id belongs to the primary key
and cannot be NULL.

## Important Concept 2: DISTINCT

DISTINCT removes repeated values or repeated
selected row combinations from a query result.

### Single-Column DISTINCT

```sql
select distinct subject_id
from Teacher;
```

This retrieves every unique subject ID
represented in the Teacher table.

For subject IDs:

1, 1, 2, 2, 3

The result is:

1, 2, 3

### Multiple-Column DISTINCT

```sql
select distinct teacher_id, subject_id
from Teacher;
```

This retrieves unique combinations of teacher
and subject.

Consider:

| teacher_id | subject_id |
|------------|------------|
| 101        | 1          |
| 101        | 1          |
| 101        | 2          |
| 102        | 1          |

After applying DISTINCT:

| teacher_id | subject_id |
|------------|------------|
| 101        | 1          |
| 101        | 2          |
| 102        | 1          |

Subject 1 appears twice in the final result
because it belongs to two different teachers.

DISTINCT operates on the entire combination
of selected columns.

## Important Concept 3: COUNT(DISTINCT)

COUNT(DISTINCT column) calculates the number
of unique non-NULL values within its input.

### Syntax

```sql
count(distinct column_name)
```

### Application in This Problem

```sql
count(distinct subject_id)
```

Suppose a teacher teaches:

- Mathematics in Department A.
- Mathematics in Department B.
- Physics in Department A.
- Chemistry in Department C.

There are four teaching assignments.

However, there are only three unique subjects.

COUNT(DISTINCT subject_id) returns 3.

### Real-World Applications

- Number of unique customers per store.
- Number of unique products purchased by a customer.
- Number of unique visitors per day.
- Number of distinct courses completed by a student.
- Number of unique devices used by a user.
- Number of distinct programming languages
  known by an employee.
- Number of unique users attending an event.

This is a frequently used analytical SQL pattern.

## Important Concept 4: GROUP BY

GROUP BY divides records into groups according
to one or more column values.

In this problem:

```sql
group by teacher_id
```

creates one group for every teacher.

COUNT(DISTINCT subject_id) is then evaluated
independently within each group.

### Without GROUP BY

```sql
select count(distinct subject_id)
from Teacher;
```

This calculates the total number of unique
subjects across all teachers.

Using the dry-run example, the result would be 7.

However, the problem requires separate counts
for teachers 101, 102, 103 and 104.

Therefore, GROUP BY is necessary.

### Group-Level DISTINCT

An important observation is that:

```sql
count(distinct subject_id)
```

does not remove a subject globally when it
is used with GROUP BY teacher_id.

The same subject can contribute once to
multiple different teachers' counts.

For example:

| teacher_id | subject_id | dept_id |
|------------|------------|---------|
| 101        | 1          | 10      |
| 101        | 1          | 20      |
| 102        | 1          | 30      |

Result:

| teacher_id | cnt |
|------------|-----|
| 101        | 1   |
| 102        | 1   |

Both teachers receive a count of one.

The DISTINCT operation is scoped to each group.

## Important Concept 5: Composite Primary Key

The Teacher table has the following
composite primary key:

```sql
PRIMARY KEY (subject_id, dept_id)
```

A composite primary key consists of multiple
columns whose combined values must be unique.

Neither column needs to be unique independently.

### Valid Records

| teacher_id | subject_id | dept_id |
|------------|------------|---------|
| 101        | 1          | 10      |
| 101        | 1          | 20      |
| 102        | 2          | 10      |

All three records have different combinations
of subject_id and dept_id.

Therefore, all are valid.

### Invalid Record

Suppose the following record already exists:

| teacher_id | subject_id | dept_id |
|------------|------------|---------|
| 101        | 1          | 10      |

Inserting:

| teacher_id | subject_id | dept_id |
|------------|------------|---------|
| 102        | 1          | 10      |

would violate the primary key constraint.

Even though teacher_id is different, the
primary key combination remains (1, 10).

This means that each subject-department pair
can appear at most once.

### Why DISTINCT Is Still Required

The primary key prevents duplicate combinations
of subject_id and dept_id.

It does not prevent repeated combinations of
teacher_id and subject_id.

For example:

| teacher_id | subject_id | dept_id |
|------------|------------|---------|
| 101        | 1          | 10      |
| 101        | 1          | 20      |

These records are both valid.

However, subject 1 must be counted only once
for teacher 101.

Therefore, COUNT(DISTINCT subject_id) is necessary.

## Important Concept 6: Physical Duplicates vs Logical Duplicates

Physical duplicate rows contain identical
values across all their columns.

Logical duplicates contain repeated values
relative to a particular analytical requirement.

Consider:

| teacher_id | subject_id | dept_id |
|------------|------------|---------|
| 101        | 1          | 10      |
| 101        | 1          | 20      |

These are not physically duplicate rows because
their department IDs differ.

However, when calculating unique subjects taught
by teacher 101, both records represent the
same subject.

They are repeated values at the teacher-subject
level of analysis.

This demonstrates that duplicate handling depends
on the required granularity of a query.

A table can satisfy all its primary key constraints
and still require DISTINCT for analytical purposes.

## Important Concept 7: Data Granularity

Data granularity describes what one row represents
at a particular stage of a query.

### Original Table Granularity

Each row represents one subject-department
teaching assignment.

### Required Granularity

The final result must represent one teacher.

### Intermediate Distinct Granularity

Each unique combination of teacher_id and
subject_id represents one subject taught
by a particular teacher.

The transformation can be understood as:

Teaching Assignments
        |
        v
Unique Teacher-Subject Combinations
        |
        v
Subject Count Per Teacher

Correctly identifying the required granularity
helps determine which columns must be grouped
and which values must be counted distinctly.

This principle was also important in
Game Play Analysis IV, where the denominator
represented unique players rather than
activity records.

## Important Concept 8: Why dept_id Is Unnecessary

The problem does not ask how many departments
a teacher teaches in.

It asks how many distinct subjects they teach.

Consider:

| teacher_id | subject_id | dept_id |
|------------|------------|---------|
| 101        | 1          | 10      |
| 101        | 1          | 20      |
| 101        | 2          | 10      |

Possible calculations:

Total teaching assignments = 3

Unique subjects = 2

Unique departments = 2

These are three different metrics, even though
two happen to have the same value in this example.

Using dept_id in the grouping would produce
department-level results rather than the required
teacher-level subject count.

## Important Concept 9: COUNT(DISTINCT) vs SELECT DISTINCT

These operations serve related but different
purposes.

### SELECT DISTINCT

```sql
select distinct teacher_id, subject_id
from Teacher;
```

Returns the unique teacher-subject combinations.

### COUNT(DISTINCT)

```sql
select teacher_id,
       count(distinct subject_id) as cnt
from Teacher
group by teacher_id;
```

Returns the number of unique subjects
for each teacher.

### Comparison

| Feature | SELECT DISTINCT | COUNT(DISTINCT) |
|---------|-----------------|-----------------|
| Removes repeated values/combinations | Yes | Yes, within the aggregate |
| Returns individual unique values | Yes | No |
| Returns a numerical count | No | Yes |
| Can be combined with GROUP BY | Yes | Yes |
| Directly solves this problem | No | Yes |

SELECT DISTINCT can be used as an intermediate
step, followed by COUNT() in an outer query.

## Important Concept 10: WHERE vs HAVING

WHERE filters individual records before aggregation.

HAVING filters groups after aggregation.

### WHERE Example

```sql
select teacher_id,
       count(distinct subject_id) as cnt
from Teacher
where dept_id = 10
group by teacher_id;
```

This counts unique subjects taught by each teacher
within department 10.

### HAVING Example

```sql
select teacher_id,
       count(distinct subject_id) as cnt
from Teacher
group by teacher_id
having count(distinct subject_id) >= 3;
```

This retrieves teachers who teach at least
three unique subjects.

The original problem does not require
either of these additional filters.

However, understanding this distinction is
important for the upcoming Sorting and
Grouping problems.

## Important Concept 11: COUNT(DISTINCT) With Multiple Columns

MySQL supports counting distinct combinations
of multiple expressions.

```sql
count(distinct subject_id, dept_id)
```

This counts unique combinations of subject
and department.

For example:

| subject_id | dept_id |
|------------|---------|
| 1          | 10      |
| 1          | 20      |
| 2          | 10      |

COUNT(DISTINCT subject_id) = 2

COUNT(DISTINCT dept_id) = 2

COUNT(DISTINCT subject_id, dept_id) = 3

The third expression counts subject-department
combinations rather than unique subjects.

Because (subject_id, dept_id) is the primary key
in the original table, this expression would
count every teaching assignment within each group.

It would not solve the original problem.

Multi-column COUNT(DISTINCT) syntax varies
across database systems.

## Alternative Approach 1: DISTINCT With a Derived Table

```sql
select teacher_id,
       count(*) as cnt
from (
    select distinct teacher_id, subject_id
    from Teacher
) as unique_subjects
group by teacher_id;
```

### How It Works

First, remove repeated teacher-subject
combinations using SELECT DISTINCT.

Then, count the remaining rows belonging
to each teacher.

### Intermediate Result

Using the dry-run example:

| teacher_id | subject_id |
|------------|------------|
| 101        | 1          |
| 101        | 2          |
| 101        | 3          |
| 102        | 4          |
| 102        | 5          |
| 103        | 6          |
| 104        | 7          |

Now each row represents one unique subject
taught by one teacher.

Applying COUNT(*) produces:

| teacher_id | cnt |
|------------|-----|
| 101        | 3   |
| 102        | 2   |
| 103        | 1   |
| 104        | 1   |

This produces the same result as the original
COUNT(DISTINCT) approach.

### Advantages

- Explicitly separates deduplication and counting.
- Makes intermediate records easier to inspect.
- Can be extended for more complex transformations.

However, the original query is more concise.

## Alternative Approach 2: Common Table Expression

```sql
with unique_subjects as (
    select distinct teacher_id,
           subject_id
    from Teacher
)
select teacher_id,
       count(*) as cnt
from unique_subjects
group by teacher_id;
```

### Explanation

The CTE creates a logical dataset containing
unique teacher-subject combinations.

The outer query counts those combinations
for each teacher.

This is logically equivalent to the derived
table approach.

A CTE can improve readability when intermediate
results are referenced in more complex queries.

MySQL 8.0 and later supports CTEs.

A CTE is not inherently faster than a
derived table or COUNT(DISTINCT).

## Alternative Approach 3: Nested GROUP BY

```sql
select teacher_id,
       count(*) as cnt
from (
    select teacher_id,
           subject_id
    from Teacher
    group by teacher_id, subject_id
) as unique_subjects
group by teacher_id;
```

### How It Works

The inner GROUP BY creates one record per
teacher-subject combination.

The outer GROUP BY counts the number of
unique subject combinations for each teacher.

This demonstrates aggregation at two
different levels.

Inner grouping:

Teacher + Subject

Outer grouping:

Teacher

When no aggregate functions are used in the
inner query, grouping by both selected columns
produces the same logical combinations as
SELECT DISTINCT.

## Alternative Approach 4: Correlated Subquery

```sql
select t.teacher_id,
       (
           select count(distinct t2.subject_id)
           from Teacher t2
           where t2.teacher_id = t.teacher_id
       ) as cnt
from (
    select distinct teacher_id
    from Teacher
) t;
```

### How It Works

1. Retrieve every unique teacher ID.
2. For each teacher, calculate the number
   of distinct subjects in a correlated subquery.
3. Return the teacher ID and subject count.

The inner query references teacher_id
from the outer query.

Therefore, it is a correlated subquery.

This approach is valid but introduces
unnecessary complexity for the original problem.

Without suitable indexes or optimizer
transformations, repeated subquery execution
may be expensive.

## Alternative Approach 5: ROW_NUMBER() and Conditional Aggregation

```sql
with ranked_subjects as (
    select teacher_id,
           subject_id,
           row_number() over (
               partition by teacher_id, subject_id
               order by dept_id
           ) as rn
    from Teacher
)
select teacher_id,
       sum(if(rn = 1, 1, 0)) as cnt
from ranked_subjects
group by teacher_id;
```

### How It Works

ROW_NUMBER() assigns sequential numbers to
teaching assignments within every distinct
teacher-subject combination.

### Example

| teacher_id | subject_id | dept_id | rn |
|------------|------------|---------|----|
| 101        | 1          | 10      | 1  |
| 101        | 1          | 20      | 2  |
| 101        | 2          | 10      | 1  |
| 101        | 2          | 30      | 2  |
| 101        | 3          | 10      | 1  |

Only records having rn = 1 contribute
to the final count.

For teacher 101:

1 + 0 + 1 + 0 + 1 = 3

This demonstrates how window functions can
be used to identify repeated combinations.

However, it is unnecessarily complicated
for this particular problem.

COUNT(DISTINCT) directly expresses the
requirement and is preferable.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| COUNT(DISTINCT) | Concise and directly expresses the requirement |
| DISTINCT + Derived Table | Separates deduplication and counting |
| CTE | Readable intermediate transformation |
| Nested GROUP BY | Demonstrates multiple aggregation levels |
| Correlated Subquery | Explicit per-teacher calculation |
| ROW_NUMBER() | Useful for advanced deduplication patterns |

The original solution is the most direct
and readable approach for this problem.

No logical optimization is required.

Actual performance depends on indexes,
data distribution and the execution plan.

## Common Incorrect Approach 1: Using COUNT(*)

```sql
select teacher_id,
       count(*) as cnt
from Teacher
group by teacher_id;
```

This counts teaching assignments rather than
unique subjects.

For teacher 101:

Assignments: 1, 1, 2, 2, 3

COUNT(*) = 5

Correct count = 3

DISTINCT is required.

## Common Incorrect Approach 2: Using COUNT(subject_id)

```sql
select teacher_id,
       count(subject_id) as cnt
from Teacher
group by teacher_id;
```

COUNT(subject_id) ignores NULL values but
does not remove repeated subject IDs.

For the given primary key constraint,
subject_id cannot be NULL.

Consequently, COUNT(subject_id) is equivalent
to COUNT(*) here.

Both count all teaching assignments.

## Common Incorrect Approach 3: Applying DISTINCT Outside COUNT()

```sql
select distinct teacher_id,
       count(subject_id) as cnt
from Teacher
group by teacher_id;
```

The outer DISTINCT removes duplicate
result rows after aggregation.

It does not remove repeated subject IDs
before COUNT() is calculated.

GROUP BY already produces one row per teacher.

Therefore, DISTINCT outside COUNT() does not
resolve the overcounting problem.

Correct:

```sql
count(distinct subject_id)
```

## Common Incorrect Approach 4: Grouping by Teacher and Department

```sql
select teacher_id,
       count(distinct subject_id) as cnt
from Teacher
group by teacher_id, dept_id;
```

This creates a separate group for every
teacher-department combination.

The result may contain multiple rows
for the same teacher.

The requirement is one overall subject
count per teacher.

Correct:

```sql
group by teacher_id
```

## Common Incorrect Approach 5: Grouping by Teacher and Subject

```sql
select teacher_id,
       count(distinct subject_id) as cnt
from Teacher
group by teacher_id, subject_id;
```

Every group now represents one teacher-subject
combination.

Since each group contains exactly one distinct
subject, cnt will be 1 for every group.

The result does not calculate the total number
of unique subjects per teacher.

Grouping by both columns is useful only
as an intermediate deduplication stage,
followed by another aggregation.

## Common Incorrect Approach 6: Grouping by Subject

```sql
select subject_id,
       count(distinct teacher_id) as cnt
from Teacher
group by subject_id;
```

This calculates how many distinct teachers
teach each subject.

It reverses the relationship.

The problem requires the number of distinct
subjects taught by each teacher.

Although the query is useful for a different
analytical requirement, it does not solve
the original problem.

## Common Incorrect Approach 7: Counting Departments

```sql
select teacher_id,
       count(distinct dept_id) as cnt
from Teacher
group by teacher_id;
```

This counts the number of departments in which
each teacher teaches.

Different subjects may be taught within
the same department.

The required distinct column is subject_id.

## Common Incorrect Approach 8: Counting Distinct Teachers

```sql
select teacher_id,
       count(distinct teacher_id) as cnt
from Teacher
group by teacher_id;
```

Every group already represents a particular teacher.

Therefore, for non-NULL teacher IDs,
COUNT(DISTINCT teacher_id) returns 1
for every group.

It does not calculate the required subject count.

## Common Incorrect Approach 9: Using SUM(DISTINCT subject_id)

```sql
sum(distinct subject_id)
```

Subject IDs are identifiers, not quantities.

For subject IDs:

1, 2, 3

SUM(DISTINCT subject_id) = 6

COUNT(DISTINCT subject_id) = 3

Adding the identifiers does not determine
how many subjects exist.

## Common Incorrect Approach 10: Missing GROUP BY

```sql
select teacher_id,
       count(distinct subject_id) as cnt
from Teacher;
```

This attempts to calculate one global distinct
subject count while also selecting teacher_id.

It does not produce a separate count for
every teacher.

MySQL may also reject the query when
ONLY_FULL_GROUP_BY is enabled.

The teacher_id must be included in GROUP BY.

## Common Incorrect Approach 11: Deduplicating the Entire Row

```sql
select teacher_id,
       count(*) as cnt
from (
    select distinct teacher_id,
           subject_id,
           dept_id
    from Teacher
) t
group by teacher_id;
```

The inner DISTINCT retains records having
different department IDs.

For example:

| teacher_id | subject_id | dept_id |
|------------|------------|---------|
| 101        | 1          | 10      |
| 101        | 1          | 20      |

Both rows remain distinct.

Consequently, subject 1 is still counted twice.

The deduplication must occur at the
teacher-subject level, not the complete-row level.

## Logical Query Execution Order

Although the query begins with SELECT,
its logical processing can be understood as:

1. FROM:
   Access the Teacher table.

2. GROUP BY:
   Create one group for each teacher_id.

3. Aggregate evaluation:
   Identify distinct subject_id values
   within each teacher's group.

4. COUNT():
   Count those unique non-NULL subject IDs.

5. SELECT:
   Return teacher_id and the calculated count.

The DISTINCT operation inside COUNT() is part
of aggregate evaluation.

It is not a separate outer SELECT DISTINCT stage.

The physical execution order may differ
depending on the database optimizer.

## Complexity Analysis

Let:

- N = Total number of teaching assignments.
- T = Number of distinct teachers.
- U = Number of unique teacher-subject combinations.

The final output contains T records.

Since each unique teacher-subject combination
must originate from at least one input record:

U <= N

### Hash-Based Grouping and Deduplication

One possible algorithm maintains a hash map
from teacher IDs to sets of unique subject IDs.

For example:

Teacher 101 -> {1, 2, 3}

Teacher 102 -> {4, 5}

Teacher 103 -> {6}

Teacher 104 -> {7}

Each teaching assignment is processed once.

For every row:

1. Locate the teacher's group.
2. Insert subject_id into its distinct-value set.
3. Ignore the insertion if the subject already exists.

Assuming efficient hash operations:

Expected Time Complexity:

O(N)

Auxiliary Space Complexity:

O(T + U)

Since T <= U for nonempty teaching groups,
the auxiliary space can also be expressed as:

O(U)

In the worst case, every assignment represents
a distinct teacher-subject combination.

Then:

U = N

Worst-case auxiliary storage:

O(N)

These are estimates for a possible hash-based
algorithm, not a guaranteed MySQL execution plan.

### Sort-Based Deduplication

The database may sort records by:

(teacher_id, subject_id)

Repeated combinations then become adjacent.

A sequential pass can count unique subject
values for each teacher.

Sorting:

O(N log N)

Sequential Aggregation:

O(N)

Overall Time Complexity:

O(N log N)

Auxiliary space depends on the sorting
algorithm and available memory.

### Index-Ordered Processing

A suitable index on:

(teacher_id, subject_id)

may provide records in an order useful
for grouping and deduplication.

Under an efficient ordered scan, the
processing cost may approach O(N),
with reduced grouping and sorting work.

Certain optimizer strategies may also
skip repeated index-key combinations.

Actual performance depends on database
version, indexes, statistics, memory,
data distribution and execution plan.

## Performance Considerations

### 1. Existing Composite Primary Key

The original primary key is:

```sql
PRIMARY KEY (subject_id, dept_id)
```

This ensures uniqueness of subject-department
combinations.

However, teacher_id is not the leading column
of this index.

Therefore, the existing primary key does not
directly organize records according to the
required teacher-subject grouping.

### 2. Composite Index for Grouping

A suitable production index could be:

```sql
create index idx_teacher_subject
on Teacher(teacher_id, subject_id);
```

This follows the structure of the query.

teacher_id is used for grouping.

subject_id is used for distinct-value counting.

The index may help the database process
related teacher-subject combinations together.

It is not necessary for solving the
LeetCode problem.

### 3. Covering Index

The same index:

```sql
(teacher_id, subject_id)
```

contains all columns required by the query.

Therefore, it can act as a covering index.

Depending on the execution plan, MySQL may
calculate the result without retrieving
additional table-row information.

However, indexes introduce:

- Additional storage.
- Insert overhead.
- Update overhead.
- Delete overhead.
- Index maintenance costs.

Indexes should be selected according to
the actual workload.

### 4. Composite Index Column Order

Compare:

```sql
(teacher_id, subject_id)
```

with:

```sql
(subject_id, teacher_id)
```

Both contain the required columns.

However, the first index organizes records
primarily according to teacher_id.

This more directly matches GROUP BY teacher_id.

The second index organizes records primarily
according to subject_id.

The order of index columns affects which
filtering, grouping and ordering operations
can efficiently use the index.

This is related to the leftmost prefix principle.

### 5. DISTINCT Is Not Always Unnecessary

In some previous problems, DISTINCT was redundant
because primary key constraints already guaranteed
uniqueness at the required grouping level.

For example:

1633. Percentage of Users Attended a Contest

The composite primary key was:

(contest_id, user_id)

After grouping by contest_id, each user_id
was already unique within its group.

However, the primary key in this problem is:

(subject_id, dept_id)

It does not guarantee uniqueness of subject_id
within each teacher's group.

Therefore, DISTINCT cannot be removed.

### 6. Avoid Unnecessary Subqueries and Window Functions

The entire requirement can be satisfied using
one GROUP BY and one aggregate expression.

Additional derived tables, CTEs or window
functions are not required.

While these alternatives are useful for
learning and complex extensions, the original
query is easier to maintain.

### 7. Do Not Assume DISTINCT Is Always Expensive

DISTINCT can require duplicate-elimination
work using sorting, hashing or index-based
strategies.

However, its actual cost depends on:

- Number of records.
- Number of unique values.
- Existing indexes.
- Available memory.
- Optimizer decisions.

Removing DISTINCT is not a valid optimization
when it changes the required result.

Correctness must come before performance.

### 8. Inspect the Execution Plan

```sql
explain
select teacher_id,
       count(distinct subject_id) as cnt
from Teacher
group by teacher_id;
```

EXPLAIN can help identify:

- Table scans.
- Index scans.
- Estimated rows examined.
- Temporary table usage.
- Sorting operations.
- Access strategies.

Where supported, EXPLAIN ANALYZE can provide
actual execution statistics.

Performance should be evaluated using
representative data rather than assuming
a particular execution strategy.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Teacher teaches one subject in one department | Count is 1 |
| Teacher teaches one subject in many departments | Count is 1 |
| Teacher teaches many different subjects | Count every unique subject |
| All assignments have different subjects | Count equals total assignments for that teacher |
| Teacher has repeated subjects | Count each subject once |
| Different teachers teach the same subject | Count independently for each teacher |
| Multiple teachers have identical subject counts | Return every teacher separately |
| All teachers teach only one subject | Each represented teacher has count 1 |
| Teacher IDs are non-consecutive | Process normally |
| Subject IDs are non-consecutive | Process normally |
| Teacher table is empty | Empty result |
| Teacher has no teaching assignment | Cannot appear using the provided table alone |

NULL subject IDs and duplicate subject-department
primary key combinations are not permitted
under the given schema.

Reporting teachers who teach zero subjects
would require a separate teacher master table.

## Interview Follow-up Questions

### 1. Why did you use COUNT(DISTINCT subject_id)?

A teacher may teach the same subject in multiple
departments.

COUNT(DISTINCT subject_id) ensures that each
subject contributes only once to the teacher's count.

### 2. What is the difference between COUNT(*) and
COUNT(subject_id)?

COUNT(*) counts every row.

COUNT(subject_id) counts only non-NULL subject IDs.

They produce the same result here because subject_id
is part of the primary key and cannot be NULL.

### 3. What is the difference between COUNT(subject_id)
and COUNT(DISTINCT subject_id)?

COUNT(subject_id) counts repeated non-NULL values.

COUNT(DISTINCT subject_id) counts unique
non-NULL values.

For 1, 1, 2:

COUNT(subject_id) = 3

COUNT(DISTINCT subject_id) = 2

### 4. Why is DISTINCT necessary even though the
table has a primary key?

The primary key guarantees uniqueness of:

(subject_id, dept_id)

It does not guarantee uniqueness of:

(teacher_id, subject_id)

A teacher can teach the same subject in
different departments.

### 5. What is a composite primary key?

A primary key containing multiple columns.

The combined values must uniquely identify
each row.

For this problem:

```sql
PRIMARY KEY (subject_id, dept_id)
```

### 6. Can two teachers teach the same subject
in the same department?

Not under the given primary key constraint.

The combination of subject_id and dept_id
can appear at most once.

### 7. Can two teachers teach the same subject
in different departments?

Yes.

Their subject-department combinations are different.

Each teacher receives credit for that subject
in their own count.

### 8. Why did you group by teacher_id?

The problem requires a separate subject
count for every teacher.

GROUP BY teacher_id creates the required groups.

### 9. Why not group by subject_id?

Grouping by subject_id would calculate
subject-level statistics instead of
teacher-level statistics.

### 10. What happens if you group by teacher_id
and subject_id?

Each group represents one teacher-subject
combination.

COUNT(DISTINCT subject_id) would return 1
for each group.

A second aggregation would be needed
to obtain the total count per teacher.

### 11. Does DISTINCT operate globally in this query?

No.

COUNT(DISTINCT subject_id) operates separately
within each teacher's group.

The same subject can be counted once for
multiple teachers.

### 12. Does COUNT(DISTINCT) count NULL values?

No.

COUNT(DISTINCT expression) counts unique
non-NULL values.

For:

1, 1, 2, NULL, NULL

The count is 2.

### 13. Can we solve this problem without
COUNT(DISTINCT)?

Yes.

First retrieve unique teacher-subject
combinations using SELECT DISTINCT.

Then use COUNT(*) in an outer query.

```sql
select teacher_id,
       count(*) as cnt
from (
    select distinct teacher_id, subject_id
    from Teacher
) t
group by teacher_id;
```

### 14. What is the difference between DISTINCT
and GROUP BY?

DISTINCT removes repeated selected combinations.

GROUP BY creates groups that can be used
for aggregation.

When the same columns are selected and grouped
without aggregates, GROUP BY can produce the
same logical set of unique combinations
as SELECT DISTINCT.

### 15. Does GROUP BY automatically sort the result?

No.

GROUP BY does not guarantee output order.

ORDER BY must be used when a particular
sorting order is required.

### 16. How would you sort teachers according to
their unique subject count?

```sql
select teacher_id,
       count(distinct subject_id) as cnt
from Teacher
group by teacher_id
order by cnt desc, teacher_id asc;
```

Teachers with more subjects appear first.

teacher_id resolves ties.

### 17. How would you find teachers who teach
at least three unique subjects?

```sql
select teacher_id,
       count(distinct subject_id) as cnt
from Teacher
group by teacher_id
having count(distinct subject_id) >= 3;
```

HAVING filters groups after aggregation.

### 18. Why can't WHERE directly filter an
aggregate count?

WHERE is logically evaluated before
GROUP BY and aggregate calculations.

HAVING filters aggregated groups.

An outer query can also filter an aggregate
value calculated inside a subquery or CTE.

### 19. How would you count the number of unique
departments in which each teacher teaches?

```sql
select teacher_id,
       count(distinct dept_id) as department_count
from Teacher
group by teacher_id;
```

Replace subject_id with dept_id in the
distinct aggregate.

### 20. How would you calculate total assignments,
unique subjects and unique departments together?

```sql
select teacher_id,
       count(*) as total_assignments,
       count(distinct subject_id) as unique_subjects,
       count(distinct dept_id) as unique_departments
from Teacher
group by teacher_id;
```

This demonstrates multiple aggregate expressions
operating independently over the same group.

### 21. How would you identify teachers who teach
the same subject in multiple departments?

```sql
select teacher_id,
       subject_id,
       count(distinct dept_id) as department_count
from Teacher
group by teacher_id, subject_id
having count(distinct dept_id) > 1;
```

The grouping granularity changes to
teacher-subject combinations.

HAVING identifies combinations belonging
to multiple departments.

### 22. How would you find teachers who teach only
one unique subject?

```sql
select teacher_id
from Teacher
group by teacher_id
having count(distinct subject_id) = 1;
```

A teacher can satisfy this condition even
when teaching the subject in many departments.

### 23. How would you find the teacher with the
highest number of unique subjects?

```sql
select teacher_id,
       count(distinct subject_id) as cnt
from Teacher
group by teacher_id
order by cnt desc, teacher_id asc
limit 1;
```

ORDER BY sorts teachers according to
their subject count.

LIMIT returns only the first record.

The secondary sorting column resolves ties.

### 24. How would you return all teachers tied for
the highest unique subject count?

```sql
with teacher_counts as (
    select teacher_id,
           count(distinct subject_id) as cnt
    from Teacher
    group by teacher_id
)
select teacher_id, cnt
from teacher_counts
where cnt = (
    select max(cnt)
    from teacher_counts
);
```

The CTE calculates subject counts.

The scalar subquery finds the maximum count.

The outer WHERE condition returns every teacher
having that maximum count.

Unlike LIMIT 1, this preserves all ties.

### 25. How would you rank teachers based on their
unique subject counts?

```sql
with teacher_counts as (
    select teacher_id,
           count(distinct subject_id) as cnt
    from Teacher
    group by teacher_id
)
select teacher_id,
       cnt,
       dense_rank() over (
           order by cnt desc
       ) as teacher_rank
from teacher_counts;
```

DENSE_RANK() assigns the same rank to
teachers having identical counts.

It does not leave gaps between subsequent ranks.

### 26. How would you find the number of teachers
teaching each subject?

```sql
select subject_id,
       count(distinct teacher_id) as teacher_count
from Teacher
group by subject_id;
```

The grouping and distinct-counting columns
are reversed.

This answers a different analytical question.

### 27. How would you calculate the number of
subjects taught within each department?

```sql
select dept_id,
       count(distinct subject_id) as subject_count
from Teacher
group by dept_id;
```

Because the composite primary key contains
(subject_id, dept_id), subject_id is already
unique within each department.

Therefore, COUNT(*) would also be sufficient
for this modified requirement.

### 28. How would you calculate the total number of
unique subjects across the entire university?

```sql
select count(distinct subject_id) as total_subjects
from Teacher;
```

GROUP BY is unnecessary because the
requirement is one global count.

### 29. Is the sum of individual teachers' unique
subject counts equal to the total number
of unique subjects?

Not necessarily.

Suppose:

Teacher A teaches subjects 1 and 2.

Teacher B teaches subjects 2 and 3.

Individual counts:

Teacher A = 2

Teacher B = 2

Sum = 4

University-wide distinct subjects:

1, 2, 3

Global distinct count = 3

The difference occurs because subject 2
is taught by multiple teachers.

Distinct counts are generally not additive
across overlapping groups.

### 30. How would you include teachers who teach
zero subjects?

Assume an additional table exists:

Teachers(teacher_id, teacher_name)

```sql
select t.teacher_id,
       count(distinct a.subject_id) as cnt
from Teachers t
left join Teacher a
on t.teacher_id = a.teacher_id
group by t.teacher_id;
```

LEFT JOIN preserves teachers without
teaching assignments.

Their subject_id values become NULL.

COUNT(DISTINCT a.subject_id) ignores those
NULL values and returns zero.

This is a hypothetical schema extension.

### 31. What index would you recommend for
this query?

A composite index on:

```sql
(teacher_id, subject_id)
```

may support grouping and distinct-value
counting while also covering the query.

The actual benefit must be evaluated
using the execution plan and workload.

### 32. What is a covering index?

A covering index contains all columns
required by a particular query.

The database may retrieve the necessary
information directly from the index
without additional table-row lookups.

For this problem, the query only requires:

- teacher_id
- subject_id

Therefore, an index containing both
can cover the query.

### 33. How would you optimize this problem
for millions of teaching assignments?

Possible approaches include:

- Evaluating a composite index on
  (teacher_id, subject_id).
- Avoiding unnecessary columns.
- Using efficient grouping and deduplication.
- Inspecting EXPLAIN or EXPLAIN ANALYZE.
- Maintaining distinct teacher-subject
  summaries when frequent reporting
  justifies additional storage.

The appropriate strategy depends on
data distribution, query frequency,
write volume and consistency requirements.

## Relationship With Previous Problems

### 1633. Percentage of Users Attended a Contest

Used:

```sql
count(distinct user_id)
```

DISTINCT was unnecessary because:

(contest_id, user_id)

was the composite primary key.

After grouping by contest_id, user_id
was already unique within every group.

In the current problem, DISTINCT is necessary
because the primary key is based on subject
and department rather than teacher and subject.

This illustrates why primary key constraints
must be examined before removing DISTINCT.

### 550. Game Play Analysis IV

Used:

```sql
count(distinct player_id)
```

The Activity table contained multiple records
per player.

DISTINCT was necessary to count players
rather than activity records.

Similarly, the current problem counts subjects
rather than teaching assignments.

Both problems demonstrate the importance
of identifying the correct analytical entity.

### 1280. Students and Examinations

Used COUNT() to calculate the number
of attended examinations.

Repeated examinations were meaningful
and needed to be counted individually.

In the current problem, repeated subject
IDs within a teacher's group must
contribute only once.

This demonstrates that duplicate handling
depends on the business requirement.

### 1075. Project Employees I

The Project table had the composite primary key:

(project_id, employee_id)

Each employee was already represented
at most once within a project.

DISTINCT was unnecessary for calculating
the average employee experience.

The current problem has a different uniqueness
constraint, making DISTINCT essential.

### 1174. Immediate Food Delivery II

Used GROUP BY customer_id to reduce
multiple orders into customer-level records.

Similarly, the current problem uses
GROUP BY teacher_id to create teacher-level
aggregate results.

Both problems require understanding the
difference between input-row granularity
and output-row granularity.

## Key Takeaways

- COUNT(*) counts all rows.
- COUNT(column) counts non-NULL values.
- COUNT(DISTINCT column) counts unique
  non-NULL values.
- DISTINCT can operate on one column
  or multiple selected column combinations.
- SELECT DISTINCT and COUNT(DISTINCT)
  serve different purposes.
- GROUP BY creates independent aggregate groups.
- COUNT(DISTINCT) operates within each group.
- A composite primary key guarantees uniqueness
  of the complete key combination.
- Individual primary key components may repeat.
- Primary key uniqueness does not eliminate
  every form of logical duplication.
- Data granularity determines what should
  be counted.
- Teaching assignments and unique subjects
  are different analytical entities.
- DISTINCT is essential when repeated values
  must contribute only once.
- DISTINCT must not be removed solely
  for performance reasons.
- WHERE filters rows before aggregation.
- HAVING filters groups after aggregation.
- Derived tables and CTEs can separate
  deduplication from counting.
- Nested GROUP BY supports multiple
  aggregation levels.
- ROW_NUMBER() can support advanced
  deduplication requirements.
- Distinct counts across overlapping groups
  are generally not additive.
- LEFT JOIN can preserve entities without
  matching records.
- COUNT(DISTINCT) ignores NULL-padded rows
  produced by an outer join.
- GROUP BY does not guarantee result ordering.
- Composite indexes may support grouping
  and duplicate elimination.
- Index column order affects access strategies.
- Covering indexes can reduce additional
  table-row lookups.
- SQL performance depends on the physical
  execution plan.
