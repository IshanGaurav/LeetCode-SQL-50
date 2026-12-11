# 1280. Students and Examinations

## Problem Link

[LeetCode - Students and Examinations](https://leetcode.com/problems/students-and-examinations/)

**Difficulty:** Easy

**SQL Concepts:** CROSS JOIN, LEFT JOIN, COUNT(), GROUP BY, ORDER BY, Cartesian Product, Multiple Join Conditions, NULL Handling, Conditional Aggregation

## Problem Understanding

We are given three tables:

### Students

| Column       | Data Type |
|--------------|-----------|
| student_id   | int       |
| student_name | varchar   |

- student_id is the primary key.
- Contains information about students.

### Subjects

| Column       | Data Type |
|--------------|-----------|
| subject_name | varchar   |

- subject_name is the primary key.
- Contains the subjects offered to students.

### Examinations

| Column       | Data Type |
|--------------|-----------|
| student_id   | int       |
| subject_name | varchar   |

- This table does not have a primary key.
- Duplicate records may exist.
- Every record represents one examination attendance.

We need to calculate the number of examinations
attended by each student for every subject.

Student-subject combinations with no examination
attendance must also appear with a count of zero.

The output must contain:

- student_id
- student_name
- subject_name
- attended_exams

The result must be sorted by student_id and subject_name
in ascending order.

## Intuition

The Examinations table contains only records of
examinations that students have attended.

Therefore, directly querying this table would not
produce records for subjects that students have
never attended.

We first need to generate every possible combination
of students and subjects.

This can be achieved using a CROSS JOIN between
Students and Subjects.

Once all combinations are generated, we perform
a LEFT JOIN with Examinations to retrieve matching
attendance records.

The join must match both student_id and subject_name.

For combinations without examination records,
the right-table columns will contain NULL.

We then group the results by student and subject
and count the non-NULL examination records.

COUNT() ignores NULL values, automatically producing
zero for combinations without examination attendance.

Finally, ORDER BY ensures the required output ordering.

## Observations

- Every student must appear for every subject.
- CROSS JOIN generates all student-subject combinations.
- Examinations may contain duplicate records.
- Duplicate examination records represent separate
  examination attendances and must be counted.
- LEFT JOIN preserves combinations without examinations.
- Both student_id and subject_name must match.
- COUNT(e.subject_name) ignores unmatched NULL values.
- COUNT(*) would incorrectly count unmatched rows.
- COUNT(DISTINCT e.subject_name) would incorrectly
  count repeated examinations only once.
- GROUP BY produces one row per student-subject combination.
- DISTINCT must not be used to remove attendance records.
- ORDER BY is required to guarantee the output ordering.
- GROUP BY does not guarantee sorted results.

## Approach

1. Access Students using the alias s.
2. Access Subjects using the alias sub.
3. Perform a CROSS JOIN to generate all possible
   student-subject combinations.
4. Access Examinations using the alias e.
5. Perform a LEFT JOIN with Examinations.
6. Match records using student_id and subject_name.
7. Group the resulting rows by student_id,
   student_name and subject_name.
8. Count the non-NULL values of e.subject_name.
9. Rename the count column to attended_exams.
10. Sort the output by student_id and subject_name.

## Dry Run

### Example Input: Students

| student_id | student_name |
|------------|--------------|
| 1          | Alice        |
| 2          | Bob          |
| 3          | Charlie      |

### Example Input: Subjects

| subject_name |
|--------------|
| Math         |
| Physics      |
| Programming  |

### Example Input: Examinations

| student_id | subject_name |
|------------|--------------|
| 1          | Math         |
| 1          | Math         |
| 1          | Physics      |
| 1          | Programming  |
| 2          | Math         |
| 2          | Math         |

Charlie has not attended any examinations.

Bob has attended Math examinations but has not
attended Physics or Programming examinations.

Alice has attended every subject, including
two Math examinations.

### Step 1: Perform CROSS JOIN

```sql
from Students s
cross join Subjects sub
```

There are three students and three subjects.

Total combinations = 3 * 3 = 9

### Intermediate Result

| student_id | student_name | subject_name |
|------------|--------------|--------------|
| 1          | Alice        | Math         |
| 1          | Alice        | Physics      |
| 1          | Alice        | Programming  |
| 2          | Bob          | Math         |
| 2          | Bob          | Physics      |
| 2          | Bob          | Programming  |
| 3          | Charlie      | Math         |
| 3          | Charlie      | Physics      |
| 3          | Charlie      | Programming  |

Every student is paired with every subject.

At this stage, we have not yet counted examinations.

### Step 2: Perform LEFT JOIN

Join the generated combinations with Examinations.

Joining conditions:

s.student_id = e.student_id

AND

e.subject_name = sub.subject_name

Both conditions must be satisfied.

### Intermediate Joined Table

| s.student_id | student_name | sub.subject_name | e.subject_name |
|--------------|--------------|------------------|----------------|
| 1            | Alice        | Math             | Math           |
| 1            | Alice        | Math             | Math           |
| 1            | Alice        | Physics          | Physics        |
| 1            | Alice        | Programming      | Programming    |
| 2            | Bob          | Math             | Math           |
| 2            | Bob          | Math             | Math           |
| 2            | Bob          | Physics          | NULL           |
| 2            | Bob          | Programming      | NULL           |
| 3            | Charlie      | Math             | NULL           |
| 3            | Charlie      | Physics          | NULL           |
| 3            | Charlie      | Programming      | NULL           |

Notice that:

- Alice's Math combination appears twice.
- Bob's Math combination appears twice.
- Combinations without examinations contain NULL.
- Charlie is retained despite having no examinations.

### Step 3: Apply GROUP BY

```sql
group by s.student_id, s.student_name, sub.subject_name
```

Each group represents one student-subject combination.

For example:

Alice + Math:

- Math
- Math

Bob + Physics:

- NULL

Charlie + Programming:

- NULL

### Step 4: Apply COUNT()

```sql
count(e.subject_name)
```

COUNT(column) counts only non-NULL values.

| Student | Subject     | Values       | COUNT |
|---------|-------------|--------------|-------|
| Alice   | Math        | Math, Math   | 2     |
| Alice   | Physics     | Physics      | 1     |
| Alice   | Programming | Programming  | 1     |
| Bob     | Math        | Math, Math   | 2     |
| Bob     | Physics     | NULL         | 0     |
| Bob     | Programming | NULL         | 0     |
| Charlie | Math        | NULL         | 0     |
| Charlie | Physics     | NULL         | 0     |
| Charlie | Programming | NULL         | 0     |

### Step 5: Apply ORDER BY

Sort by student_id and then subject_name.

### Final Output

| student_id | student_name | subject_name | attended_exams |
|------------|--------------|--------------|----------------|
| 1          | Alice        | Math         | 2              |
| 1          | Alice        | Physics      | 1              |
| 1          | Alice        | Programming  | 1              |
| 2          | Bob          | Math         | 2              |
| 2          | Bob          | Physics      | 0              |
| 2          | Bob          | Programming  | 0              |
| 3          | Charlie      | Math         | 0              |
| 3          | Charlie      | Physics      | 0              |
| 3          | Charlie      | Programming  | 0              |

## Original SQL Solution

```sql
# Write your MySQL query statement below
select s.student_id , s.student_name , sub.subject_name ,
count(e.subject_name ) as attended_exams
from Students s
cross join Subjects  sub
left join Examinations  e
on s.student_id  =e.student_id
and e.subject_name  = sub.subject_name
group by s.student_id , s.student_name , sub.subject_name
order by s.student_id , s.student_name
```

The original query correctly generates and counts
all student-subject combinations.

However, the final ORDER BY clause uses student_name
instead of subject_name.

This does not guarantee the required subject ordering.

## Corrected SQL Solution

```sql
-- Retrieve student details, subjects and examination counts
select s.student_id , s.student_name , sub.subject_name ,
count(e.subject_name ) as attended_exams
from Students s

-- Generate every possible student-subject combination
cross join Subjects  sub

-- Preserve combinations without examination records
left join Examinations  e

-- Match examinations using both student and subject
on s.student_id  =e.student_id
and e.subject_name  = sub.subject_name

-- Calculate examination attendance for each combination
group by s.student_id , s.student_name , sub.subject_name

-- Sort students by ID and subjects alphabetically
order by s.student_id , sub.subject_name
```

## Important Concept 1: CROSS JOIN

CROSS JOIN returns the Cartesian product of two tables.

Every row of the first table is combined with
every row of the second table.

### General Syntax

```sql
SELECT columns
FROM TableA
CROSS JOIN TableB;
```

If TableA contains N rows and TableB contains M rows:

Number of resulting rows = N * M

### Example

TableA:

| id |
|----|
| 1  |
| 2  |

TableB:

| subject |
|---------|
| Math    |
| Physics |
| English |

CROSS JOIN result:

| id | subject |
|----|---------|
| 1  | Math    |
| 1  | Physics |
| 1  | English |
| 2  | Math    |
| 2  | Physics |
| 2  | English |

Total combinations:

2 * 3 = 6

### Why CROSS JOIN Is Necessary

The requirement is not simply to count existing
examination records.

We must generate combinations even when no
examination record exists.

CROSS JOIN creates the complete set of combinations
before examination attendance is calculated.

### Common Applications

- Generating all student-subject combinations.
- Generating every product-store combination.
- Creating monthly reports for every employee.
- Generating all possible test cases.
- Creating complete reporting grids.
- Combining dates with products for sales reports.

## Important Concept 2: Cartesian Product

A Cartesian product combines every element of one
set with every element of another set.

For example:

A = {1, 2}

B = {Math, Physics}

A x B = {
    (1, Math),
    (1, Physics),
    (2, Math),
    (2, Physics)
}

Number of combinations:

|A x B| = |A| * |B|

Unlike an accidental Cartesian product caused by
a missing join condition, the Cartesian product
in this problem is intentional.

## Important Concept 3: CROSS JOIN vs INNER JOIN vs LEFT JOIN

| Feature | CROSS JOIN | INNER JOIN | LEFT JOIN |
|---------|------------|------------|-----------|
| All possible combinations | Yes | No | No |
| Matching condition required | No | Normally yes | Yes, normally |
| Unmatched left rows retained | Not applicable | No | Yes |
| NULL padding for missing matches | No | No | Yes |

In this problem:

CROSS JOIN generates the complete reporting grid.

LEFT JOIN attaches examination attendance while
preserving combinations without matching records.

Both joins serve different purposes.

## Important Concept 4: Joining on Multiple Columns

The joining condition contains two comparisons:

```sql
on s.student_id = e.student_id
and e.subject_name = sub.subject_name
```

The examination must belong to:

- The correct student.
- The correct subject.

Joining only by student_id would associate every
examination attended by a student with every subject.

Joining only by subject_name would associate the
examinations of different students with one another.

Both conditions are essential.

## Important Concept 5: COUNT(*) vs COUNT(column)

| Expression | Description |
|------------|-------------|
| COUNT(*) | Counts all rows |
| COUNT(column) | Counts non-NULL values |
| COUNT(DISTINCT column) | Counts unique non-NULL values |
| COUNT(1) | Counts all rows |

### Why COUNT(*) Is Incorrect

Consider Bob's Physics combination:

| student_id | subject_name | e.subject_name |
|------------|--------------|----------------|
| 2          | Physics      | NULL           |

LEFT JOIN preserves one row even though Bob has
never attended a Physics examination.

COUNT(*) returns 1 because it counts the row.

COUNT(e.subject_name) returns 0 because the
right-table value is NULL.

Therefore, COUNT(e.subject_name) is correct.

### Why COUNT(s.student_id) Is Incorrect

The student_id from Students is always present
for every generated combination.

Consequently:

```sql
count(s.student_id)
```

would return 1 for unmatched combinations.

We must count a column from the Examinations table
that is non-NULL whenever a match exists.

### Can We Use COUNT(e.student_id)?

Yes.

```sql
count(e.student_id)
```

also produces the correct result.

Both e.student_id and e.subject_name are non-NULL
for successfully matched examination records.

### Why COUNT(DISTINCT e.subject_name) Is Incorrect

Consider three Math examination records:

Math, Math, Math

COUNT(e.subject_name) = 3

COUNT(DISTINCT e.subject_name) = 1

The requirement is to count every examination
attendance, including repeated attendance records.

Therefore, DISTINCT must not be used.

## Important Concept 6: GROUP BY

GROUP BY combines rows sharing the same values
in the specified grouping columns.

```sql
group by s.student_id, s.student_name, sub.subject_name
```

This produces one group per student-subject combination.

For example:

Student 1 + Math

Student 1 + Physics

Student 2 + Math

Each group has a separate examination count.

### Why Group by Student ID?

Different students can have the same name.

Grouping only by student_name could incorrectly
combine examination records belonging to different
students.

student_id uniquely identifies each student.

### Why Group by Subject Name?

A student may attend several different subjects.

Grouping only by student_id would calculate their
overall examination attendance instead of separate
counts for each subject.

### Is Grouping by student_name Necessary?

Since student_id is the primary key of Students,
student_name is functionally dependent on student_id.

This means that a particular student_id determines
exactly one student_name.

Modern MySQL can recognize this dependency and
may allow grouping by only:

```sql
group by s.student_id, sub.subject_name
```

However, explicitly including all selected
non-aggregated columns is clear and avoids relying
on database-specific functional dependency detection.

## Important Concept 7: GROUP BY vs ORDER BY

| Feature | GROUP BY | ORDER BY |
|---------|----------|----------|
| Purpose | Creates groups | Sorts output |
| Used with aggregate functions | Commonly | Not necessarily |
| Reduces rows into groups | Yes | No |
| Guarantees sorted output | No | Yes |
| Logical execution | Before SELECT | After SELECT |

GROUP BY does not replace ORDER BY.

The database may use sorting, hashing or another
strategy to implement grouping.

The output ordering is not guaranteed unless
ORDER BY is explicitly specified.

## Important Concept 8: Correct Sorting Order

The original query uses:

```sql
order by s.student_id, s.student_name
```

This sorts students by their IDs and then names.

However, each student_id already determines
a single student_name.

Consequently, all subjects belonging to the same
student have identical sorting keys.

Their relative order is unspecified.

The correct clause is:

```sql
order by s.student_id, sub.subject_name
```

This sorts:

1. Students by their IDs.
2. Subjects alphabetically within each student.

For the same student, the subjects will therefore
appear in the required order.

Even if the original query passes some test cases,
explicit subject ordering is necessary for
guaranteed correctness.

## Important Concept 9: Primary Keys and Duplicate Records

Students has the primary key:

```sql
PRIMARY KEY (student_id)
```

Subjects has the primary key:

```sql
PRIMARY KEY (subject_name)
```

Examinations does not have a primary key.

This allows multiple records with the same
student_id and subject_name.

For example:

| student_id | subject_name |
|------------|--------------|
| 1          | Math         |
| 1          | Math         |
| 1          | Math         |

These records represent three examination attendances.

They are not unwanted duplicates for this problem.

Adding a composite primary key on:

(student_id, subject_name)

would prevent repeated examinations from being
recorded.

In a production database, a separate examination_id
or attendance_id could uniquely identify each event
while still allowing repeated examinations.

## Important Concept 10: Reporting Missing Data

This problem demonstrates a common reporting pattern:

1. Generate all expected combinations.
2. LEFT JOIN the observed data.
3. Aggregate matching records.
4. Represent missing observations using zero or NULL,
   depending on the requirement.

This technique is useful in:

- Attendance reports.
- Inventory dashboards.
- Sales reports.
- Employee performance reports.
- Financial analytics.
- Product availability reports.

For example, a sales dashboard may need to show
every product for every month, including months
when no sales occurred.

CROSS JOIN and LEFT JOIN can generate such reports.

## Alternative Approach 1: COUNT(e.student_id)

```sql
select s.student_id,
       s.student_name,
       sub.subject_name,
       count(e.student_id) as attended_exams
from Students s
cross join Subjects sub
left join Examinations e
on s.student_id = e.student_id
and sub.subject_name = e.subject_name
group by s.student_id,
         s.student_name,
         sub.subject_name
order by s.student_id, sub.subject_name;
```

This is equivalent to the corrected solution.

Instead of counting e.subject_name, we count
e.student_id.

Both expressions ignore the NULL values generated
for unmatched combinations.

There is no inherent performance advantage between
the two counting expressions.

## Alternative Approach 2: Pre-Aggregation Using a CTE

Instead of joining individual examination records,
we can calculate the attendance counts first.

```sql
with exam_counts as (
    select student_id,
           subject_name,
           count(*) as attended_exams
    from Examinations
    group by student_id, subject_name
)
select s.student_id,
       s.student_name,
       sub.subject_name,
       coalesce(e.attended_exams, 0) as attended_exams
from Students s
cross join Subjects sub
left join exam_counts e
on s.student_id = e.student_id
and sub.subject_name = e.subject_name
order by s.student_id, sub.subject_name;
```

### How It Works

Step 1: Aggregate Examinations.

Using the dry-run example:

| student_id | subject_name | attended_exams |
|------------|--------------|----------------|
| 1          | Math         | 2              |
| 1          | Physics      | 1              |
| 1          | Programming  | 1              |
| 2          | Math         | 2              |

Step 2: Generate all student-subject combinations.

Step 3: LEFT JOIN the pre-aggregated results.

Step 4: Convert missing counts from NULL to zero.

```sql
coalesce(e.attended_exams, 0)
```

### Advantages

- Repeated examination records are aggregated early.
- The final join matches at most one aggregated
  record per student-subject combination.
- Reduces the size of the intermediate joined result
  when students attend the same examinations many times.
- No GROUP BY is needed in the outer query.
- Separates attendance calculation from report generation.

This approach may perform better when the Examinations
table contains many repeated student-subject combinations.

Actual performance depends on indexing, aggregation,
CTE materialization and the execution plan.

## Alternative Approach 3: Correlated Subquery

```sql
select s.student_id,
       s.student_name,
       sub.subject_name,
       (
           select count(*)
           from Examinations e
           where e.student_id = s.student_id
           and e.subject_name = sub.subject_name
       ) as attended_exams
from Students s
cross join Subjects sub
order by s.student_id, sub.subject_name;
```

### How It Works

1. Generate every student-subject combination.
2. For each combination, execute a logical
   examination-counting subquery.
3. Return the number of matching records.
4. Sort the final result.

COUNT(*) inside the subquery returns zero when
there are no matching examination records.

Unlike COUNT(*) following a LEFT JOIN, it counts
only actual records from Examinations.

The performance of this approach depends on
whether the database can optimize the correlated
subquery and use appropriate indexes.

## Alternative Approach 4: Conditional Aggregation

```sql
select s.student_id,
       s.student_name,
       sub.subject_name,
       sum(
           case
               when e.student_id is not null then 1
               else 0
           end
       ) as attended_exams
from Students s
cross join Subjects sub
left join Examinations e
on s.student_id = e.student_id
and sub.subject_name = e.subject_name
group by s.student_id,
         s.student_name,
         sub.subject_name
order by s.student_id, sub.subject_name;
```

For every matched examination record, CASE returns 1.

For an unmatched record, CASE returns 0.

SUM() calculates the total number of matching
examination records.

### Example

Alice + Math:

CASE results: 1, 1

SUM = 2

Bob + Physics:

CASE result: 0

SUM = 0

This is equivalent to COUNT(e.student_id)
under the problem's constraints.

COUNT() is simpler, but conditional aggregation
is useful when more complex counting conditions
are required.

## Comparison of Approaches

| Approach | Handles Zero Attendance | Main Advantage |
|----------|-------------------------|----------------|
| CROSS JOIN + LEFT JOIN + COUNT | Yes | Simple and intuitive |
| COUNT(e.student_id) | Yes | Equivalent counting expression |
| CTE + Pre-Aggregation | Yes | Smaller intermediate joined result |
| Correlated Subquery | Yes | Direct count for each combination |
| SUM + CASE | Yes | Flexible conditional counting |

The corrected original solution is an excellent
approach for this problem.

Pre-aggregation is worth considering when
examination records contain many repeated
student-subject combinations.

No approach is universally faster.

## Common Incorrect Approach 1: Using INNER JOIN

```sql
select s.student_id,
       s.student_name,
       sub.subject_name,
       count(e.subject_name) as attended_exams
from Students s
cross join Subjects sub
inner join Examinations e
on s.student_id = e.student_id
and sub.subject_name = e.subject_name
group by s.student_id,
         s.student_name,
         sub.subject_name;
```

INNER JOIN removes combinations that have
no matching examination records.

Students with zero attendance in certain subjects
will not appear for those subjects.

This violates the problem requirement.

## Common Incorrect Approach 2: Missing CROSS JOIN

```sql
select s.student_id,
       s.student_name,
       e.subject_name,
       count(e.subject_name) as attended_exams
from Students s
left join Examinations e
on s.student_id = e.student_id
group by s.student_id,
         s.student_name,
         e.subject_name;
```

This query includes students with no examinations,
but does not generate all missing subject combinations.

For example, Bob would appear for Math but would
not automatically appear for Physics and Programming.

CROSS JOIN with Subjects is necessary to generate
the complete reporting grid.

## Common Incorrect Approach 3: Using COUNT(*)

```sql
count(*) as attended_exams
```

LEFT JOIN creates one NULL-padded row for
an unmatched combination.

COUNT(*) counts that row.

Consequently, combinations with zero attendance
would incorrectly receive a count of 1.

Use COUNT(e.subject_name) instead.

## Common Incorrect Approach 4: Joining Only by Student ID

```sql
on s.student_id = e.student_id
```

This associates all examinations attended by
a student with every subject generated by CROSS JOIN.

For example, if Alice attends four examinations
across three subjects, every subject combination
may incorrectly receive a count of four.

The join must also match subject_name.

## Common Incorrect Approach 5: Joining Only by Subject Name

```sql
on sub.subject_name = e.subject_name
```

This associates examinations belonging to
different students.

For example, every student could receive the total
number of Math examinations attended by all students.

The student_id condition is essential.

## Common Incorrect Approach 6: Using DISTINCT

```sql
count(distinct e.subject_name)
```

Repeated examination records must be counted.

DISTINCT eliminates those repeated values and
produces incorrect attendance counts.

## Common Incorrect Approach 7: Filtering NULL After LEFT JOIN

```sql
where e.subject_name is not null
```

This removes student-subject combinations
with no examination attendance.

The LEFT JOIN is effectively reduced to matching
combinations for this condition.

Zero-attendance combinations must be preserved.

## Common Incorrect Approach 8: Incorrect GROUP BY

```sql
group by s.student_id
```

This calculates a count across all subjects
for each student.

The problem requires one count per subject
for every student.

The grouping must distinguish student-subject
combinations.

## Common Incorrect Approach 9: Incorrect ORDER BY

```sql
order by s.student_id, s.student_name
```

This does not guarantee the ordering of subjects
within each student's result.

The correct sorting clause is:

```sql
order by s.student_id, sub.subject_name
```

## Logical Query Execution Order

Although the query starts with SELECT, its logical
processing order is:

1. FROM: Access Students.
2. CROSS JOIN: Generate all student-subject combinations.
3. LEFT JOIN and ON: Attach matching examination records.
4. LEFT JOIN preservation: Retain unmatched combinations.
5. GROUP BY: Group rows by student and subject.
6. COUNT(): Calculate the examination attendance.
7. SELECT: Retrieve the required columns.
8. ORDER BY: Sort the final output.

The physical execution order may differ because
the database optimizer can rearrange operations
while preserving the same result.

## Complexity Analysis

Let:

- N = Number of students.
- M = Number of subjects.
- E = Number of examination records.
- K = Number of distinct attended student-subject pairs.
- R = Number of intermediate LEFT JOIN rows.

### CROSS JOIN

Every student is combined with every subject.

Number of combinations:

N * M

The final output contains exactly N * M rows.

Therefore, any correct solution must produce
at least N * M output rows.

### Intermediate LEFT JOIN Size

Every examination record matches its corresponding
student-subject combination under the given constraints.

Every combination without examinations contributes
one NULL-padded row.

Therefore:

R = E + (N * M - K)

Since K cannot exceed N * M:

R <= E + N * M

This explains why repeated examination records
can increase the intermediate joined result.

### Nested Loop Join Without Indexes

For every student-subject combination, scan
the Examinations table for matches.

- Join Time Complexity: O(N * M * E + R)

Additional aggregation and sorting costs depend
on the execution strategy.

### Indexed Nested Loop Join

With a B-tree index on:

(student_id, subject_name)

the database may efficiently retrieve matching
examination records.

- Join Time Complexity:
  O(N * M * log(E + 1) + R)

### Hash Join and Hash Aggregation

Assuming efficient hash-based matching and grouping:

- Join and Aggregation:
  O(E + N * M) expected

- Final comparison-based sorting:
  O(N * M * log(N * M))

- Overall expected time:
  O(E + N * M * log(N * M))

- Auxiliary Space:
  Depends on the size of the hash structures,
  aggregation groups and sorting buffers.

Sorting may be avoided when the execution plan
already produces the required ordering.

### Pre-Aggregation Approach

First aggregate E examination records into K groups.

Then join those groups with N * M combinations.

Under efficient hash aggregation and hash joining:

- Pre-aggregation: O(E) expected
- Join: O(K + N * M) expected
- Final sorting: O(N * M * log(N * M))

The pre-aggregated join produces exactly N * M rows.

This can reduce intermediate row multiplication
when E is significantly larger than K.

Actual complexity depends on indexes, available
memory, sorting, join algorithms and execution plans.

## Performance Considerations

### 1. Composite Index

A suitable index on Examinations may be:

```sql
CREATE INDEX idx_exam_student_subject
ON Examinations(student_id, subject_name);
```

This index can support efficient lookups using
both joining conditions.

The index must not be UNIQUE because repeated
student-subject examination records are valid.

### 2. Pre-Aggregation

Aggregating examination records before joining
can reduce the size of intermediate results.

This is particularly useful when students attend
many examinations for the same subject.

### 3. Avoid Unnecessary DISTINCT

DISTINCT would add unnecessary processing and
could change the required attendance counts.

### 4. Understand CROSS JOIN Growth

If there are:

- 10,000 students
- 100 subjects

The required output contains:

10,000 * 100 = 1,000,000 rows

Even if the Examinations table is empty, those
one million combinations must still be represented
when the complete report is required.

This is an inherent output-size cost rather
than an inefficiency that indexing can eliminate.

### 5. EXPLAIN

The execution plan can be inspected using:

```sql
explain
select s.student_id,
       s.student_name,
       sub.subject_name,
       count(e.subject_name) as attended_exams
from Students s
cross join Subjects sub
left join Examinations e
on s.student_id = e.student_id
and sub.subject_name = e.subject_name
group by s.student_id,
         s.student_name,
         sub.subject_name
order by s.student_id, sub.subject_name;
```

EXPLAIN helps identify:

- Join order
- Index utilization
- Table scans
- Estimated intermediate row counts
- Temporary tables
- Aggregation strategies
- Sorting operations

Additional indexes are not necessary for
submitting the LeetCode solution itself.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Student attends no examinations | Return every subject with zero |
| Student attends one subject | Other subjects receive zero |
| Student attends every subject | Return actual counts |
| Student attends the same exam repeatedly | Count every attendance |
| Examinations table is empty | All combinations receive zero |
| Students table is empty | Empty result |
| Subjects table is empty | Empty result |
| Multiple students have the same name | Keep students separate using IDs |
| Subjects appear in unsorted order | Sort using ORDER BY |
| Student IDs are non-consecutive | Process normally |
| Student-subject combination has no match | COUNT returns zero |

## Interview Follow-up Questions

### 1. Why did you use CROSS JOIN?

We need every possible combination of students
and subjects, including combinations where
no examination was attended.

CROSS JOIN generates this complete set.

### 2. Why is LEFT JOIN required after CROSS JOIN?

LEFT JOIN attaches matching examination records
while preserving student-subject combinations
that do not have any examination attendance.

INNER JOIN would remove those combinations.

### 3. What happens if we use COUNT(*)?

Combinations without examination records still
produce one NULL-padded row after LEFT JOIN.

COUNT(*) would count that row and incorrectly
return 1 instead of 0.

### 4. Why does COUNT(e.subject_name) return zero?

COUNT(column) ignores NULL values.

For an unmatched combination, e.subject_name
is NULL, so the count is zero.

### 5. Can we use COUNT(e.student_id) instead?

Yes.

Every successfully matched examination has
a non-NULL student_id.

Unmatched records have NULL on the right side
of the LEFT JOIN.

Therefore, both counting expressions are equivalent.

### 6. Why do we join on two columns?

An examination must match both the student
and the subject.

Matching only one column would associate unrelated
examination records with the generated combinations.

### 7. Why does Examinations not have a primary key?

The problem permits repeated student-subject
records representing multiple examination attendances.

A composite primary key on those two columns
would prevent such repeated records.

A production schema could introduce a separate
unique examination or attendance identifier.

### 8. Why should DISTINCT not be used?

Repeated examination records represent actual
attendance events.

Removing them would reduce the counts incorrectly.

### 9. Can GROUP BY guarantee sorted results?

No.

GROUP BY creates groups.

The database may use hashing, sorting or another
aggregation strategy.

Only ORDER BY guarantees the specified output ordering.

### 10. What is wrong with ordering by student_name?

Within a student_id, student_name remains constant.

Therefore, it does not determine the ordering
of subjects.

The required second sorting column is subject_name.

### 11. How many rows will CROSS JOIN generate?

If there are N students and M subjects:

N * M rows

For example, 100 students and 5 subjects
produce 500 combinations.

### 12. How many rows will the final result contain?

Exactly N * M rows because each student-subject
combination becomes one group.

The number of examination records affects the
counts, not the number of final combinations.

### 13. How can we optimize the query for a large
Examinations table?

Aggregate Examinations by student_id and subject_name
before joining with the generated combinations.

A composite index on the joining columns may also
improve matching performance.

### 14. Can this problem be solved without LEFT JOIN?

Yes.

A correlated subquery using COUNT(*) can calculate
the attendance count for each generated combination.

### 15. What is the difference between COUNT(*)
inside a correlated subquery and after LEFT JOIN?

Inside the correlated subquery, COUNT(*) counts
only matching examination records.

After LEFT JOIN, COUNT(*) also counts the NULL-padded
row generated for an unmatched combination.

Therefore, COUNT(*) behaves differently in
these two query structures.

### 16. How would you find student-subject combinations
with zero examination attendance?

```sql
select s.student_id,
       s.student_name,
       sub.subject_name
from Students s
cross join Subjects sub
left join Examinations e
on s.student_id = e.student_id
and sub.subject_name = e.subject_name
where e.student_id is null;
```

This applies the anti-join pattern to the
generated student-subject combinations.

### 17. How would you find combinations where students
attended at least three examinations?

```sql
select s.student_id,
       s.student_name,
       sub.subject_name,
       count(e.subject_name) as attended_exams
from Students s
cross join Subjects sub
left join Examinations e
on s.student_id = e.student_id
and sub.subject_name = e.subject_name
group by s.student_id,
         s.student_name,
         sub.subject_name
having count(e.subject_name) >= 3
order by s.student_id, sub.subject_name;
```

HAVING is used because the condition depends
on an aggregate result.

### 18. What is the difference between WHERE and HAVING?

WHERE filters individual rows before aggregation.

HAVING filters groups after aggregation.

Filtering examination counts requires HAVING
unless aggregation is performed in a subquery or CTE.

### 19. Why use COALESCE() in the pre-aggregation approach?

If no aggregated examination record matches,
LEFT JOIN returns NULL for attended_exams.

COALESCE(attended_exams, 0) converts that missing
count into the required numeric value of zero.

In the original approach, COUNT(column) already
returns zero for unmatched combinations.

### 20. Is CROSS JOIN always inefficient?

No.

CROSS JOIN can be expensive because the number
of combinations grows multiplicatively.

However, when the requirement genuinely needs
every possible combination, it is appropriate.

In this problem, the required output itself
contains N * M rows.

## Key Takeaways

- CROSS JOIN generates the Cartesian product.
- A Cartesian product of N and M rows contains N * M rows.
- CROSS JOIN is useful for generating complete reporting grids.
- LEFT JOIN preserves combinations without matching records.
- Multiple join conditions ensure accurate relationships.
- COUNT(*) counts every row, including NULL-padded rows.
- COUNT(column) ignores NULL values.
- COUNT(DISTINCT column) counts unique non-NULL values.
- Duplicate records are not always unwanted.
- GROUP BY calculates aggregates separately for each group.
- GROUP BY does not guarantee output ordering.
- ORDER BY explicitly sorts the result.
- Student IDs should be used to distinguish students.
- Functional dependencies can affect GROUP BY requirements.
- Pre-aggregation can reduce intermediate result sizes.
- CTEs can separate aggregation from report generation.
- COALESCE() replaces missing aggregate values.
- Correlated subqueries can provide alternative solutions.
- Conditional aggregation enables flexible counting logic.
- Composite indexes can improve multi-column lookups.
- WHERE filters rows before aggregation.
- HAVING filters groups after aggregation.
- SQL optimization depends on the physical execution plan.
- Always consider the minimum required output size when
  analyzing query complexity.
