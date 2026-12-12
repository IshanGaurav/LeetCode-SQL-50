# 596. Classes With at Least 5 Students

## Problem Link

[LeetCode - Classes With at Least 5 Students](https://leetcode.com/problems/classes-with-at-least-5-students/)

**Difficulty:** Easy

**SQL Concepts:** GROUP BY, COUNT(), HAVING, WHERE vs HAVING, Aggregate Filtering, Composite Primary Keys, Logical Query Execution Order, Subqueries, CTEs, Window Functions

## Problem Understanding

We are given the following table:

### Courses

| Column  | Data Type |
|---------|-----------|
| student | varchar   |
| class   | varchar   |

- (student, class) is the composite primary key.
- Each record represents a student's enrollment
  in a particular class.
- A student may enroll in multiple classes.
- A class may contain multiple students.
- A student cannot appear twice in the same class.

We need to identify all classes containing
at least five students.

The output must contain:

- class

The result can be returned in any order.

## Intuition

The Courses table contains individual student
enrollment records.

To determine whether a class contains at least
five students, we first need to calculate the
number of students enrolled in each class.

Since the same class may appear in multiple
records, we use GROUP BY class.

After grouping the records, COUNT(student)
calculates the number of students in each group.

However, we do not need to return every class.

Only classes whose student count is greater
than or equal to five should appear.

Since this filtering condition depends on
an aggregate function, we must use HAVING
instead of WHERE.

The combination of GROUP BY, COUNT() and HAVING
directly satisfies the requirement.

## Observations

- Multiple students may enroll in the same class.
- A student may enroll in multiple classes.
- Each class requires an independent student count.
- GROUP BY class creates one group per class.
- COUNT(student) calculates the number of students.
- student is part of the composite primary key.
- Therefore, student cannot contain NULL values.
- COUNT(*) and COUNT(student) are equivalent here.
- COUNT(DISTINCT student) is unnecessary because
  a student cannot appear twice in the same class.
- HAVING filters groups after aggregation.
- WHERE cannot directly filter aggregate results
  at the same query level.
- The condition must be >= 5, not > 5.
- Classes containing exactly five students qualify.
- The student count is needed for filtering but
  does not need to appear in the final output.
- No JOIN, subquery or window function is required.
- No ORDER BY clause is necessary.

## Approach

1. Access the Courses table.
2. Group the records according to class.
3. Calculate the number of students in each group
   using COUNT(student).
4. Apply the HAVING condition:

   COUNT(student) >= 5

5. Remove classes containing fewer than five students.
6. Return only the class column.

## Dry Run

### Example Input: Courses

| student | class   |
|---------|---------|
| A       | Math    |
| B       | Math    |
| C       | Math    |
| D       | Math    |
| E       | Math    |
| F       | Math    |
| A       | English |
| B       | English |
| G       | English |
| H       | English |
| I       | English |
| A       | Physics |
| C       | Physics |
| D       | Physics |
| J       | Physics |
| K       | Biology |

There are 16 enrollment records across four classes.

Notice that student A is enrolled in multiple
classes. This is valid because the composite
primary key is (student, class).

### Step 1: Apply GROUP BY

```sql
group by class
```

The records are divided into four groups.

| class   | Students           |
|---------|--------------------|
| Math    | A, B, C, D, E, F   |
| English | A, B, G, H, I      |
| Physics | A, C, D, J         |
| Biology | K                  |

Each group represents one class.

### Step 2: Apply COUNT(student)

```sql
count(student)
```

Calculate the number of students in every group.

Math:

COUNT(student) = 6

English:

COUNT(student) = 5

Physics:

COUNT(student) = 4

Biology:

COUNT(student) = 1

### Intermediate Result

| class   | student_count |
|---------|---------------|
| Math    | 6             |
| English | 5             |
| Physics | 4             |
| Biology | 1             |

### Step 3: Apply HAVING

```sql
having count(student) >=5
```

Evaluate the condition for every class.

| class   | Student Count | Condition | Qualifies? |
|---------|---------------|-----------|------------|
| Math    | 6             | 6 >= 5    | Yes        |
| English | 5             | 5 >= 5    | Yes        |
| Physics | 4             | 4 >= 5    | No         |
| Biology | 1             | 1 >= 5    | No         |

Math and English satisfy the condition.

Physics and Biology are removed.

Notice that English qualifies despite having
exactly five students.

### Step 4: Select the Required Column

The problem requires only the class name.

The student count is used internally for filtering
but is not included in the final result.

### Final Output

| class   |
|---------|
| Math    |
| English |

The output order may vary because ORDER BY
is not required.

## SQL Solution

```sql
# Write your MySQL query statement below

-- Retrieve the class name
select class

from courses

-- Group students according to their classes
group by class

-- Retain classes containing at least five students
having count(student) >=5
```

The original SQL logic has been preserved.

## Important Concept 1: GROUP BY

GROUP BY divides records into groups based
on one or more columns.

### Syntax

```sql
SELECT column_name,
       aggregate_function(column_name)
FROM table_name
GROUP BY column_name;
```

In this problem:

```sql
group by class
```

creates a separate group for each class.

Aggregate functions are evaluated independently
within each group.

### Example

```sql
select class,
       count(student) as student_count
from Courses
group by class;
```

Output:

| class   | student_count |
|---------|---------------|
| Math    | 6             |
| English | 5             |
| Physics | 4             |
| Biology | 1             |

Without GROUP BY, COUNT(student) would
calculate the total number of enrollment
records across the entire table.

## Important Concept 2: HAVING Clause

HAVING is used to filter groups after
aggregate calculations have been performed.

### Syntax

```sql
SELECT column_name,
       aggregate_function(column_name)
FROM table_name
GROUP BY column_name
HAVING aggregate_condition;
```

Examples:

```sql
having count(*) >= 5
```

Retains groups containing at least five records.

```sql
having sum(amount) > 10000
```

Retains groups whose total amount exceeds 10,000.

```sql
having avg(salary) >= 50000
```

Retains groups whose average salary is at least 50,000.

```sql
having max(price) > 1000
```

Retains groups containing a maximum price above 1,000.

### Application in This Problem

```sql
having count(student) >=5
```

The database first calculates the number
of students belonging to each class.

HAVING then determines whether the entire
class group should be retained.

## Important Concept 3: WHERE vs HAVING

This is the most important interview
concept introduced by this problem.

| Feature | WHERE | HAVING |
|---------|-------|--------|
| Filters | Individual rows | Groups |
| Logical stage | Before grouping | After grouping |
| Direct aggregate conditions | No | Yes |
| Common purpose | Row-level filtering | Aggregate filtering |
| Requires GROUP BY | No | No |
| Example | salary > 50000 | AVG(salary) > 50000 |

### WHERE Example

```sql
select *
from Courses
where class = 'Math';
```

This filters individual enrollment records
belonging to the Math class.

### HAVING Example

```sql
select class
from Courses
group by class
having count(student) >= 5;
```

This filters complete class groups based
on their student counts.

### Why WHERE Cannot Replace HAVING

The following query is invalid:

```sql
select class
from Courses
where count(student) >= 5
group by class;
```

WHERE is logically evaluated before grouping
and aggregation.

At that stage, the class-level student
count has not yet been calculated.

MySQL can produce an "Invalid use of group function"
error for this query.

The aggregate condition belongs in HAVING.

## Important Concept 4: Using WHERE and HAVING Together

WHERE and HAVING can appear in the same query.

Suppose we want to find classes other than Biology
that contain at least five students.

```sql
select class,
       count(student) as student_count
from Courses
where class <> 'Biology'
group by class
having count(student) >= 5;
```

Processing:

1. WHERE removes Biology enrollment records.
2. GROUP BY creates the remaining class groups.
3. COUNT() calculates their student counts.
4. HAVING removes groups containing fewer
   than five students.

WHERE and HAVING serve different purposes.

They are not interchangeable.

## Important Concept 5: COUNT(*) vs COUNT(column)

COUNT() can be used in several forms.

| Expression | Description |
|------------|-------------|
| COUNT(*) | Counts every row |
| COUNT(1) | Counts every row |
| COUNT(column) | Counts non-NULL column values |
| COUNT(DISTINCT column) | Counts unique non-NULL values |

### Illustrative Example

Consider the following values in a nullable column:

A, B, B, NULL, C

COUNT(*) = 5

COUNT(student) = 4

COUNT(DISTINCT student) = 3

### Application in This Problem

student is part of the primary key.

Therefore, it cannot be NULL.

The combination of student and class is
also guaranteed to be unique.

Consequently, after grouping by class:

```sql
count(student)
```

is equivalent to:

```sql
count(*)
```

and:

```sql
count(distinct student)
```

All three count the number of students
enrolled in each class.

The original COUNT(student) expression
is completely appropriate.

## Important Concept 6: Composite Primary Key

The Courses table has the composite primary key:

```sql
PRIMARY KEY (student, class)
```

This means the combination of student
and class must be unique.

### Valid Records

| student | class   |
|---------|---------|
| A       | Math    |
| A       | English |
| B       | Math    |

Student A can appear in multiple classes.

Math can contain multiple students.

However, every student-class combination
must be unique.

### Invalid Duplicate

If the following record already exists:

| student | class |
|---------|-------|
| A       | Math  |

Inserting the same combination again would
violate the primary key constraint.

### Why This Matters

The primary key guarantees that each student
appears at most once within each class group.

Therefore, COUNT(student) cannot overcount
students because of duplicate enrollments
under the given schema.

## Important Concept 7: When DISTINCT Is Necessary

In this problem:

```sql
count(distinct student)
```

is correct but redundant.

However, suppose a different enrollment table
allowed multiple records for the same
student-class combination.

Example:

| student | class | enrollment_id |
|---------|-------|---------------|
| A       | Math  | 1             |
| A       | Math  | 2             |
| B       | Math  | 3             |
| C       | Math  | 4             |
| D       | Math  | 5             |

COUNT(student) = 5

COUNT(DISTINCT student) = 4

The class actually contains four unique students.

In that hypothetical schema, the correct
condition would be:

```sql
having count(distinct student) >= 5
```

This example demonstrates why database constraints
must be examined before deciding whether
DISTINCT is necessary.

## Important Concept 8: At Least vs More Than

Natural-language conditions must be translated
carefully into SQL operators.

| Requirement | SQL Condition |
|-------------|---------------|
| At least five | >= 5 |
| More than five | > 5 |
| At most five | <= 5 |
| Fewer than five | < 5 |
| Exactly five | = 5 |
| Not equal to five | <> 5 |

The problem requires at least five students.

Therefore:

```sql
having count(student) >=5
```

is correct.

Using:

```sql
having count(student) > 5
```

would incorrectly exclude classes containing
exactly five students.

## Important Concept 9: Aggregate Functions in HAVING Without SELECT

An aggregate function does not need to appear
in SELECT to be used in HAVING.

The original query selects only:

```sql
select class
```

However, it still filters groups using:

```sql
having count(student) >=5
```

This is valid because COUNT(student) is
evaluated as part of the grouped query.

The following query is also valid:

```sql
select class,
       count(student) as student_count
from Courses
group by class
having count(student) >= 5;
```

However, it returns an extra column that
the original problem does not request.

Always distinguish between columns needed
for calculation and columns needed in
the final output.

## Important Concept 10: SELECT Aliases in HAVING

MySQL allows SELECT aliases to be referenced
inside HAVING.

Example:

```sql
select class,
       count(student) as student_count
from Courses
group by class
having student_count >= 5;
```

This produces the same qualifying classes,
along with their counts.

Alias support varies across database systems.

Using the aggregate expression directly:

```sql
having count(student) >= 5
```

is more portable.

The original solution also avoids returning
the unnecessary student_count column.

## Important Concept 11: HAVING Without GROUP BY

HAVING does not always require an explicit
GROUP BY clause.

When an aggregate query has no GROUP BY,
the input is treated as a single aggregate group.

Example:

```sql
select count(*) as total_enrollments
from Courses
having count(*) >= 5;
```

This returns the global enrollment count
only if the entire table contains at least
five records.

However, it does not calculate separate
counts for individual classes.

GROUP BY class is necessary for the
original requirement.

## Important Concept 12: Data Granularity

Data granularity describes what one row
represents at each query stage.

### Original Table

One row represents one student-class enrollment.

### After GROUP BY

One row represents one class.

### After HAVING

One row represents one qualifying class
containing at least five students.

The logical transformation is:

```text
Student Enrollment Records
           |
           v
     GROUP BY class
           |
           v
     COUNT(student)
           |
           v
 HAVING COUNT(student) >= 5
           |
           v
    Qualifying Classes
```

The query changes from enrollment-level
information to class-level information.

## Alternative Approach 1: COUNT(*)

```sql
select class
from Courses
group by class
having count(*) >= 5;
```

### Explanation

COUNT(*) counts every enrollment record
within a class group.

The composite primary key guarantees that
each student appears at most once per class.

Therefore, counting records is equivalent
to counting students.

This is a concise and equally correct solution.

## Alternative Approach 2: COUNT(DISTINCT student)

```sql
select class
from Courses
group by class
having count(distinct student) >= 5;
```

### Explanation

This explicitly counts unique students
within every class.

It would also handle duplicate enrollments
if the schema permitted them.

However, DISTINCT is redundant under
the original primary key constraint.

The original query is sufficient.

## Alternative Approach 3: Derived Table

```sql
select class
from (
    select class,
           count(student) as student_count
    from Courses
    group by class
) as class_counts
where student_count >= 5;
```

### How It Works

The inner query calculates the student
count of each class.

Intermediate result:

| class   | student_count |
|---------|---------------|
| Math    | 6             |
| English | 5             |
| Physics | 4             |
| Biology | 1             |

The outer query filters those records
using WHERE.

### Why WHERE Is Valid Here

At the outer query level, student_count
is already a column in the derived table.

It is not an aggregate function being
evaluated at that same level.

Therefore:

```sql
where student_count >= 5
```

is valid.

This demonstrates how aggregate results
can be filtered using WHERE after a
separate aggregation stage.

## Alternative Approach 4: Common Table Expression

```sql
with class_counts as (
    select class,
           count(student) as student_count
    from Courses
    group by class
)
select class
from class_counts
where student_count >= 5;
```

### Explanation

The CTE calculates the enrollment count
for every class.

The outer query selects classes whose
count is at least five.

This separates aggregation and filtering
into two logical stages.

CTEs can improve readability in larger
analytical queries.

However, a CTE is unnecessary for this
simple problem and is not inherently faster.

## Alternative Approach 5: Window Function

```sql
with class_details as (
    select class,
           student,
           count(*) over (
               partition by class
           ) as student_count
    from Courses
)
select distinct class
from class_details
where student_count >= 5;
```

### How It Works

COUNT(*) OVER(PARTITION BY class) calculates
the student count for each class while
preserving individual enrollment records.

For English:

| class   | student | student_count |
|---------|---------|---------------|
| English | A       | 5             |
| English | B       | 5             |
| English | G       | 5             |
| English | H       | 5             |
| English | I       | 5             |

The outer WHERE condition retains all
five records.

DISTINCT then reduces them to one class name.

### Why DISTINCT Is Required Here

Unlike GROUP BY, the window function
preserves all original records.

Without DISTINCT, English would appear
five times in the final output.

The original GROUP BY approach already
returns one row per class.

This alternative requires MySQL 8.0
or later.

## Alternative Approach 6: Correlated Subquery

```sql
select distinct c.class
from Courses c
where (
    select count(*)
    from Courses c2
    where c2.class = c.class
) >= 5;
```

### How It Works

For each candidate class, the inner query
counts its enrollment records.

The inner query references c.class from
the outer query.

Therefore, it is a correlated subquery.

Classes containing at least five records
are retained.

DISTINCT removes repeated class names
from the outer result.

This approach is logically valid but
introduces unnecessary complexity.

Without appropriate indexes or optimizer
transformations, repeated subquery
evaluation may be expensive.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| COUNT(student) + HAVING | Original direct solution |
| COUNT(*) + HAVING | Concise row counting |
| COUNT(DISTINCT student) | Defensive duplicate handling |
| Derived Table | Separates aggregation and filtering |
| CTE | Readable intermediate results |
| Window Function | Preserves enrollment-level records |
| Correlated Subquery | Explicit per-class calculation |

The original GROUP BY and HAVING solution
is the most direct and appropriate approach.

No additional logical optimization is required.

Actual performance depends on the execution plan.

## Common Incorrect Approach 1: Using WHERE With COUNT()

```sql
select class
from Courses
where count(student) >= 5
group by class;
```

WHERE cannot directly evaluate this
aggregate condition at the same query level.

Correct:

```sql
having count(student) >= 5
```

## Common Incorrect Approach 2: Using > Instead of >=

```sql
having count(student) > 5
```

This excludes classes containing exactly
five students.

The original requirement includes them.

Correct:

```sql
having count(student) >= 5
```

## Common Incorrect Approach 3: Missing GROUP BY

```sql
select class
from Courses
having count(student) >= 5;
```

This does not calculate separate student
counts for individual classes.

It may also be rejected because class
is neither grouped nor aggregated.

GROUP BY class is necessary.

## Common Incorrect Approach 4: Grouping by Student

```sql
select student
from Courses
group by student
having count(class) >= 5;
```

This finds students enrolled in at least
five classes.

It reverses the required relationship.

The problem asks for classes containing
at least five students.

## Common Incorrect Approach 5: Grouping by Student and Class

```sql
select class
from Courses
group by student, class
having count(student) >= 5;
```

The composite primary key guarantees
uniqueness of every student-class pair.

Therefore, each group contains exactly
one record.

No group can satisfy the condition.

Group only by class.

## Common Incorrect Approach 6: Counting Distinct Classes

```sql
select class
from Courses
group by class
having count(distinct class) >= 5;
```

Each class group contains only one
distinct class value.

Therefore, COUNT(DISTINCT class) returns
1 for every group.

The required entity to count is student.

## Common Incorrect Approach 7: Using LIMIT

```sql
select class
from Courses
group by class
limit 5;
```

LIMIT restricts the number of output rows.

It does not check how many students
are enrolled in each class.

HAVING filters according to the aggregate
student count.

## Common Incorrect Approach 8: Returning Only the Largest Class

```sql
select class
from Courses
group by class
order by count(student) desc
limit 1;
```

This returns one class containing the
largest number of students.

The problem requires every class satisfying
the minimum enrollment threshold.

Multiple classes may qualify.

## Common Incorrect Approach 9: Adding an Unnecessary Output Column

```sql
select class,
       count(student) as student_count
from Courses
group by class
having count(student) >= 5;
```

The filtering logic is correct.

However, the requested output contains
only the class column.

Returning student_count changes the
required output schema.

The count can remain exclusively in HAVING.

## Common Incorrect Approach 10: Filtering a Window Function Directly

```sql
select class,
       count(*) over (
           partition by class
       ) as student_count
from Courses
where student_count >= 5;
```

The WHERE clause cannot reference a window
function result at the same query level
in MySQL.

Use a derived table or CTE first.

The original HAVING approach is simpler.

## Logical Query Execution Order

The written SQL order differs from its
logical processing order.

A simplified logical order is:

1. FROM / JOIN
2. WHERE
3. GROUP BY
4. Aggregate evaluation
5. HAVING
6. SELECT
7. DISTINCT
8. ORDER BY
9. LIMIT

### Execution of the Original Query

#### Step 1: FROM

Access the Courses table.

#### Step 2: GROUP BY

Group enrollment records according to class.

#### Step 3: Aggregate Evaluation

Calculate COUNT(student) for every class.

#### Step 4: HAVING

Remove class groups containing fewer
than five students.

#### Step 5: SELECT

Return the names of qualifying classes.

This explains why COUNT() can be evaluated
in HAVING but cannot be directly used
in WHERE at the same query level.

The actual physical execution order may
differ because of optimizer transformations.

## Mathematical Proof of Correctness

Let S(c) represent the set of students
enrolled in class c.

The composite primary key ensures that
each student appears at most once
within a class.

Therefore, after grouping by class:

COUNT(student) = |S(c)|

Here, |S(c)| represents the number of
students enrolled in class c.

The HAVING condition retains class c
if and only if:

|S(c)| >= 5

Thus:

- Every returned class contains at least
  five students.
- Every class containing at least five
  students is returned.
- Every class containing fewer than five
  students is excluded.

Since GROUP BY creates one group per class,
each qualifying class appears exactly once.

Hence, the original query is correct.

## Complexity Analysis

Let:

- N = Total number of enrollment records.
- C = Number of distinct classes.
- K = Number of qualifying classes.

The final output contains K rows.

Since every qualifying class is represented
in the Courses table:

K <= C <= N

### Step 1: Table Scan

Without a suitable index or other optimization,
the database may examine every enrollment.

Time Complexity: O(N)

### Step 2: Grouping and Counting

One possible hash-based algorithm maintains
a mapping from class names to student counts.

Example:

```text
Math    -> 6
English -> 5
Physics -> 4
Biology -> 1
```

For every enrollment record:

1. Locate the corresponding class.
2. Increment its count.

Assuming efficient hash operations:

Expected Time Complexity: O(N)

Auxiliary Space Complexity: O(C)

### Step 3: HAVING

Each class group is checked against
the minimum enrollment requirement.

Time Complexity: O(C)

### Overall Expected Complexity

Under efficient in-memory hash aggregation:

Time Complexity:

O(N + C) = O(N)

Auxiliary Space Complexity:

O(C)

Output Storage:

O(K)

These estimates exclude database-specific
buffers and temporary storage.

### Sort-Based Aggregation

If records must first be sorted by class:

Sorting: O(N log N)

Counting: O(N)

Filtering: O(C)

Overall Time Complexity:

O(N log N)

### Index-Ordered Aggregation

An appropriate index beginning with class
may allow the database to process enrollment
records in class order.

A sequential grouping strategy could
potentially perform the aggregation in
O(N) processing time.

Actual execution depends on:

- Available indexes.
- Data distribution.
- Number of classes.
- String comparison costs.
- Available memory.
- Database optimizer decisions.

These are possible algorithmic strategies,
not guaranteed MySQL execution plans.

## Performance Considerations

### 1. Existing Composite Primary Key

The existing primary key is:

```sql
PRIMARY KEY (student, class)
```

This ensures unique enrollment records.

However, student is the leading column.

Therefore, the index does not directly
organize records primarily by class.

### 2. Index on Class

A possible production index is:

```sql
create index idx_courses_class
on Courses(class);
```

This may help the database process records
according to their classes.

It may reduce grouping or sorting work
under a suitable execution plan.

However, the report covers the entire table.

An index does not automatically guarantee
a faster result.

### 3. Composite Covering Index

Another possible index is:

```sql
create index idx_courses_class_student
on Courses(class, student);
```

This contains both columns required by
the original query.

It may support grouping and counting
without additional table-row lookups.

For InnoDB specifically, secondary indexes
also contain the primary-key columns,
so an index on class alone may already
cover this query.

Avoid creating redundant indexes without
examining the existing schema and workload.

### 4. Leftmost Prefix Principle

Compare:

```sql
(student, class)
```

with:

```sql
(class, student)
```

The first ordering supports access patterns
beginning with student.

The second ordering is more directly
aligned with class-level grouping.

Index column order matters because B-tree
indexes organize records according to
their leading columns.

### 5. Avoid Unnecessary DISTINCT

Because enrollment pairs are unique:

```sql
count(distinct student)
```

is redundant within class groups.

COUNT(student) or COUNT(*) expresses
the required calculation without requesting
additional duplicate elimination.

The actual performance difference depends
on optimizer behavior.

### 6. Avoid Unnecessary Subqueries

The original solution uses a single
grouped aggregation.

No additional derived table, join or
window function is needed.

Simpler SQL is generally easier to
maintain and reason about.

It is not automatically faster in
every database execution plan.

### 7. WHERE Before Aggregation

If a modified requirement includes
row-level filters, apply them using WHERE
when appropriate.

For example:

```sql
select class
from Courses
where class <> 'Biology'
group by class
having count(*) >= 5;
```

Filtering records before aggregation may
reduce the amount of data being processed.

Aggregate conditions must still be
evaluated after grouping.

### 8. Inspect the Execution Plan

```sql
explain
select class
from Courses
group by class
having count(student) >= 5;
```

EXPLAIN can help identify:

- Table scans.
- Index scans.
- Selected indexes.
- Estimated rows examined.
- Grouping strategies.
- Temporary tables.
- Additional sorting operations.

EXPLAIN ANALYZE, where supported, can
provide actual execution statistics.

Additional indexes are unnecessary for
the original LeetCode submission.

### 9. Pre-Aggregated Enrollment Counts

For a production university system with
frequently accessed enrollment reports,
a summary table could maintain class counts.

Illustrative schema:

```sql
create table ClassEnrollmentSummary (
    class varchar(100) primary key,
    student_count bigint not null
);
```

The reporting query becomes:

```sql
select class
from ClassEnrollmentSummary
where student_count >= 5;
```

WHERE is appropriate here because student_count
is a stored column rather than an aggregate
being calculated at query time.

Such a design introduces additional
requirements:

- Synchronization with enrollment records.
- Handling enrollment and withdrawal events.
- Concurrent updates.
- Transaction consistency.
- Periodic reconciliation.

This is a hypothetical production optimization,
not part of the LeetCode problem.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Class contains exactly five students | Included |
| Class contains six students | Included |
| Class contains four students | Excluded |
| Class contains one student | Excluded |
| Every class has at least five students | Return all classes |
| No class has five students | Empty result |
| Only one qualifying class exists | Return that class |
| Multiple classes qualify | Return every qualifying class |
| Student belongs to multiple classes | Count independently in each class |
| Two classes have identical counts | Evaluate both independently |
| Enrollment records are unordered | GROUP BY still works |
| Courses table is empty | Empty result |
| Class has zero students | Not represented in Courses alone |

Duplicate student-class combinations and NULL
primary-key values are prohibited by the
original schema.

Reporting classes with zero enrollments would
require an additional class master table.

## Interview Follow-up Questions

### 1. Why did you use GROUP BY?

The student count must be calculated
independently for every class.

GROUP BY class creates a separate group
for each class.

### 2. Why did you use HAVING?

The filtering condition depends on the
number of students in each class.

Since this number is calculated using
an aggregate function, HAVING is required.

### 3. What is the difference between WHERE and HAVING?

WHERE filters individual rows before aggregation.

HAVING filters groups after aggregation.

### 4. Can we use COUNT() directly inside WHERE?

Not as an ordinary aggregate of the same
query level.

However, WHERE can compare against an
aggregate calculated inside a separate
subquery or CTE.

### 5. Why did you use >= 5 instead of > 5?

The requirement includes classes containing
exactly five students.

The greater-than-or-equal operator
correctly includes them.

### 6. Is COUNT(*) equivalent to COUNT(student)?

Yes, for the given schema.

student is part of the primary key
and cannot be NULL.

### 7. Is COUNT(DISTINCT student) necessary?

No.

The composite primary key ensures that
a student appears at most once per class.

After grouping by class, student values
are already unique.

### 8. When would COUNT(DISTINCT student) be necessary?

If multiple enrollment records for the
same student-class combination were allowed.

It would prevent repeated enrollment
records from inflating the student count.

### 9. What is the primary key of the Courses table?

```sql
PRIMARY KEY (student, class)
```

The combination uniquely identifies
each enrollment record.

### 10. Can a student enroll in multiple classes?

Yes.

student alone is not unique.

The student-class combination must
be unique.

### 11. Can a student enroll twice in the same class?

Not under the given primary key constraint.

The duplicate student-class combination
would violate the primary key.

### 12. Does COUNT(student) need to appear in SELECT?

No.

An aggregate expression can be used
in HAVING without being returned
in the final output.

### 13. Does HAVING always require GROUP BY?

No.

An aggregate query without GROUP BY
can treat the entire input as one group
and filter it using HAVING.

### 14. Can WHERE and HAVING be used together?

Yes.

WHERE filters source records.

HAVING filters the groups formed
from those remaining records.

### 15. Does GROUP BY guarantee sorted output?

No.

ORDER BY is necessary when a specific
output order is required.

### 16. Can HAVING reference SELECT aliases?

MySQL supports this.

Example:

```sql
select class,
       count(*) as student_count
from Courses
group by class
having student_count >= 5;
```

Alias support may differ across database systems.

### 17. How would you find classes containing
exactly five students?

```sql
select class
from Courses
group by class
having count(student) = 5;
```

### 18. How would you find classes containing
fewer than five students?

```sql
select class
from Courses
group by class
having count(student) < 5;
```

This only returns classes represented
in the Courses table.

Classes with zero students cannot
be discovered from this table alone.

### 19. How would you find classes containing
between five and ten students?

```sql
select class
from Courses
group by class
having count(student) between 5 and 10;
```

BETWEEN includes both boundaries.

### 20. How would you return class names along
with their student counts?

```sql
select class,
       count(student) as student_count
from Courses
group by class
having count(student) >= 5;
```

This is a modified output requirement.

The original problem only requests class.

### 21. How would you sort classes by enrollment count?

```sql
select class,
       count(student) as student_count
from Courses
group by class
order by student_count desc, class asc;
```

Larger classes appear first.

Class name resolves ties.

### 22. How would you find the largest class?

```sql
select class,
       count(*) as student_count
from Courses
group by class
order by student_count desc, class asc
limit 1;
```

This returns one class with the
maximum student count.

The secondary ordering provides
deterministic tie-breaking.

### 23. How would you find all classes tied
for the largest enrollment?

```sql
with class_counts as (
    select class,
           count(*) as student_count
    from Courses
    group by class
)
select class, student_count
from class_counts
where student_count = (
    select max(student_count)
    from class_counts
);
```

Unlike LIMIT 1, this preserves
every maximum-count tie.

### 24. How would you find the second-largest
distinct enrollment count?

```sql
with class_counts as (
    select class,
           count(*) as student_count
    from Courses
    group by class
),
ranked_classes as (
    select class,
           student_count,
           dense_rank() over (
               order by student_count desc
           ) as class_rank
    from class_counts
)
select class, student_count
from ranked_classes
where class_rank = 2;
```

DENSE_RANK() identifies the second
distinct count while preserving ties.

This relates to the ranking functions
covered in Product Sales Analysis III.

### 25. How would you find students enrolled
in at least three different classes?

```sql
select student
from Courses
group by student
having count(class) >= 3;
```

The grouping and counting columns
are reversed.

Since (student, class) is unique,
COUNT(DISTINCT class) is unnecessary.

### 26. How would you find students enrolled
in only one class?

```sql
select student
from Courses
group by student
having count(*) = 1;
```

Each enrollment corresponds to one
unique student-class combination.

### 27. How would you calculate the total number
of distinct students?

```sql
select count(distinct student) as total_students
from Courses;
```

DISTINCT is necessary here because
students may appear in multiple classes.

Unlike the original class-level query,
this calculation operates across
the entire table.

### 28. How would you calculate the total number
of qualifying classes?

```sql
select count(*) as qualifying_classes
from (
    select class
    from Courses
    group by class
    having count(student) >= 5
) as qualified;
```

The inner query identifies the
qualifying classes.

The outer query counts those classes.

For the dry-run example:

qualifying_classes = 2

### 29. How would you calculate the average
number of students per class?

```sql
select round(avg(student_count), 2)
       as average_class_size
from (
    select class,
           count(student) as student_count
    from Courses
    group by class
) as class_counts;
```

Using the dry-run example:

Class sizes = 6, 5, 4, 1

Average Class Size:

(6 + 5 + 4 + 1) / 4

= 16 / 4

= 4.00

The inner query calculates class-level counts.

The outer query calculates their average.

### 30. How would you find classes containing
more students than the average class size?

```sql
with class_counts as (
    select class,
           count(*) as student_count
    from Courses
    group by class
)
select class, student_count
from class_counts
where student_count > (
    select avg(student_count)
    from class_counts
);
```

Using the dry-run example:

Average class size = 4

Math: 6 > 4

English: 5 > 4

Physics: 4 > 4 is false

Biology: 1 > 4 is false

Math and English qualify.

### 31. How would you calculate the percentage
of classes containing at least five students?

```sql
with class_counts as (
    select class,
           count(*) as student_count
    from Courses
    group by class
)
select round(
           avg(if(student_count >= 5, 100, 0)),
           2
       ) as qualifying_percentage
from class_counts;
```

For the dry-run example:

Qualifying Classes = 2

Total Classes = 4

Percentage:

2 / 4 * 100 = 50.00

AVG() is valid because the CTE contains
one record per class.

### 32. How would you include classes having
zero students?

Assume an additional class master table:

Classes(class)

```sql
select c.class,
       count(e.student) as student_count
from Classes c
left join Courses e
on c.class = e.class
group by c.class;
```

LEFT JOIN preserves classes that have
no enrollment records.

COUNT(e.student) ignores NULL values
and returns zero for unmatched classes.

COUNT(*) would incorrectly count the
NULL-padded row as one.

This relates to the LEFT JOIN counting
technique used in Students and Examinations.

### 33. How would you find classes having
no students at all?

Using the same hypothetical Classes table:

```sql
select c.class
from Classes c
left join Courses e
on c.class = e.class
group by c.class
having count(e.student) = 0;
```

Another solution is:

```sql
select c.class
from Classes c
where not exists (
    select 1
    from Courses e
    where e.class = c.class
);
```

Both identify classes without
matching enrollment records.

### 34. How would you find students enrolled
in both Math and English?

```sql
select student
from Courses
where class in ('Math', 'English')
group by student
having count(distinct class) = 2;
```

WHERE restricts the relevant classes.

GROUP BY creates one group per student.

HAVING ensures that both required
classes are represented.

This is a simple example of the
relational division pattern.

### 35. What index would you recommend?

An index beginning with class may
support class-level grouping.

Possible choices include:

```sql
(class)
```

or:

```sql
(class, student)
```

The best choice depends on the storage
engine, existing indexes and workload.

### 36. How would you optimize this query
for millions of enrollments?

Possible approaches include:

- Evaluating an appropriate class-based index.
- Avoiding redundant DISTINCT operations.
- Avoiding unnecessary joins and subqueries.
- Inspecting EXPLAIN or EXPLAIN ANALYZE.
- Maintaining pre-aggregated enrollment counts
  when frequent reporting justifies them.

Performance improvements should be
verified with representative data.

## Real-World Applications of HAVING

### E-Commerce: Customers With At Least Five Orders

```sql
select customer_id
from Orders
group by customer_id
having count(*) >= 5;
```

### Banking: Accounts With High Transaction Volume

```sql
select account_id
from Transactions
group by account_id
having sum(amount) > 100000;
```

### Human Resources: Departments With High Average Salary

```sql
select department_id
from Employees
group by department_id
having avg(salary) > 50000;
```

### Product Analytics: Highly Active Users

```sql
select user_id
from Activity
group by user_id
having count(distinct activity_date) >= 10;
```

### Expense-Sharing Application: Frequently Used Groups

Assume an Expenses table contains group_id
and expense_id.

```sql
select group_id
from Expenses
group by group_id
having count(expense_id) >= 10;
```

This hypothetical query identifies groups
containing at least ten recorded expenses.

The general pattern remains the same:

Group records, calculate an aggregate,
and filter the resulting groups.

## Relationship With Previous Problems

### 570. Managers With at Least 5 Direct Reports

Used:

```sql
having count(e2.managerid) >=5
```

Both problems apply aggregate filtering
using HAVING.

The difference is that the managers problem
requires a self-join to identify reporting
relationships.

The current problem requires only one table.

### 2356. Number of Unique Subjects Taught by Each Teacher

Used:

```sql
count(distinct subject_id)
```

DISTINCT was required because a teacher
could teach the same subject in multiple
departments.

In the current problem, the composite
primary key guarantees unique students
within each class group.

DISTINCT is therefore unnecessary.

### 1141. User Activity for the Past 30 Days I

Used WHERE to filter activity records
according to a date range before grouping.

The current problem uses HAVING to filter
groups based on their aggregate counts.

Together, these problems demonstrate
the difference between row-level filtering
and group-level filtering.

### 1633. Percentage of Users Attended a Contest

Used a composite primary key:

(contest_id, user_id)

Each user was unique within a contest.

Similarly, each student is unique
within a class in the current problem.

Both illustrate when COUNT(DISTINCT)
is redundant.

### 1280. Students and Examinations

Used COUNT() after a LEFT JOIN to count
matching examination records.

That problem required careful handling
of NULL-padded rows and repeated examinations.

The current problem has no outer joins
and guarantees unique enrollment pairs.

### 1070. Product Sales Analysis III

Used GROUP BY and MIN() to calculate
each product's first selling year.

The aggregate result was then used
to filter the original sales records.

The current problem performs filtering
directly on the grouped result using HAVING.

### 550. Game Play Analysis IV

Used:

```sql
count(distinct player_id)
```

to count unique players across
multiple activity records.

The current problem does not need DISTINCT
because its composite primary key already
ensures uniqueness at the class-student level.

Both problems demonstrate the importance
of identifying the correct counting entity.

## Key Takeaways

- GROUP BY creates independent aggregate groups.
- COUNT(*) counts every row.
- COUNT(column) counts non-NULL values.
- COUNT(DISTINCT column) counts unique
  non-NULL values.
- Composite primary keys guarantee uniqueness
  of complete key combinations.
- COUNT(*) and COUNT(student) are equivalent
  under the given schema.
- DISTINCT is unnecessary when uniqueness is
  already guaranteed within each group.
- WHERE filters individual records before grouping.
- HAVING filters groups after aggregation.
- WHERE and HAVING can be used together.
- Ordinary aggregate conditions cannot be used
  directly in WHERE at the same query level.
- A derived table or CTE allows previously
  calculated aggregate values to be filtered
  using WHERE.
- HAVING can operate without an explicit GROUP BY
  in a global aggregate query.
- An aggregate function does not need to appear
  in SELECT to be used in HAVING.
- MySQL allows SELECT aliases inside HAVING.
- At least five means greater than or equal to five.
- LIMIT restricts output rows rather than
  filtering aggregate groups.
- GROUP BY does not guarantee output sorting.
- Window functions preserve original records.
- GROUP BY collapses records into aggregate groups.
- Nested aggregation can calculate statistics
  across previously calculated group summaries.
- LEFT JOIN and COUNT(column) can include
  entities having zero matching records.
- DENSE_RANK() preserves ties when ranking
  distinct aggregate values.
- Composite index column order affects
  available access strategies.
- SQL performance depends on the actual
  physical execution plan.
