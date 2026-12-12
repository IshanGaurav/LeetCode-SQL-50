# 1141. User Activity for the Past 30 Days I

## Problem Link

[LeetCode - User Activity for the Past 30 Days I](https://leetcode.com/problems/user-activity-for-the-past-30-days-i/)

**Difficulty:** Easy

**SQL Concepts:** COUNT(), DISTINCT, COUNT(DISTINCT), GROUP BY, WHERE, BETWEEN, DATE_SUB(), DATE_ADD(), DATEDIFF(), Date-Range Filtering, Daily Active Users (DAU), Duplicate Handling, Date Boundaries

## Problem Understanding

We are given the following table:

### Activity

| Column        | Data Type |
|---------------|-----------|
| user_id       | int       |
| session_id    | int       |
| activity_date | date      |
| activity_type | enum      |

- Duplicate records may exist.
- Each session is associated with one user.
- A user may perform multiple activities on the same day.
- A user is considered active if they perform at least
  one valid activity during a day.

The activity_type column contains:

- open_session
- end_session
- scroll_down
- send_message

We need to calculate the number of unique active users
for each day within the 30-day period ending on
July 27, 2019, inclusive.

The required date range is:

2019-06-28 to 2019-07-27

The output must contain:

- day
- active_users

Days without any active users do not need to be returned.

The result can be returned in any order.

## Intuition

The Activity table contains individual user activities.

A single user may perform multiple activities during
the same day.

For example, a user may:

- Open a session.
- Scroll through the website.
- Send a message.
- End the session.

Although these operations produce multiple activity
records, the user must be counted only once for that day.

Therefore, COUNT(DISTINCT user_id) is required instead
of COUNT(*) or COUNT(user_id).

However, we must first restrict the records to the
required 30-day period.

Since the ending date is included, we subtract
29 days from July 27, 2019.

DATE_SUB('2019-07-27', INTERVAL 29 DAY)

This gives June 28, 2019.

The BETWEEN operator includes both boundaries.

After filtering the records, GROUP BY activity_date
creates a separate group for every active day.

COUNT(DISTINCT user_id) then calculates the number
of unique active users within each group.

This produces the required Daily Active Users metric.

## Observations

- A user may perform multiple activities on one day.
- A user may participate in multiple sessions on one day.
- Duplicate activity records are allowed.
- Every user must be counted at most once per day.
- COUNT(*) counts activity records, not unique users.
- COUNT(DISTINCT user_id) counts unique active users.
- The same user can contribute to multiple different days.
- Every valid activity type qualifies as user activity.
- Filtering by activity_type is unnecessary.
- The ending date is fixed at July 27, 2019.
- The required period includes both boundary dates.
- Subtracting 29 days produces a 30-day inclusive period.
- Subtracting 30 days with inclusive BETWEEN would
  incorrectly produce a 31-day period.
- WHERE filters records before aggregation.
- GROUP BY day produces one group per active date.
- MySQL allows SELECT aliases inside GROUP BY.
- Days without activity records do not produce groups.
- No JOIN, subquery or ORDER BY clause is required.
- session_id is unnecessary for counting active users.

## Approach

1. Access the Activity table.
2. Retrieve activity_date and rename it to day.
3. Calculate the beginning of the 30-day period using:

   DATE_SUB('2019-07-27', INTERVAL 29 DAY)

4. Filter activity records using BETWEEN.
5. Retain only records from June 28 through July 27.
6. Group the filtered records according to activity_date.
7. Count distinct user IDs within each group.
8. Assign the alias active_users to the calculated count.
9. Return the daily activity summary.

## Dry Run

### Example Input: Activity

| user_id | session_id | activity_date | activity_type |
|---------|------------|---------------|---------------|
| 1       | 101        | 2019-06-27    | open_session  |
| 1       | 102        | 2019-06-28    | open_session  |
| 1       | 102        | 2019-06-28    | scroll_down   |
| 2       | 103        | 2019-06-28    | send_message  |
| 1       | 104        | 2019-07-01    | open_session  |
| 1       | 105        | 2019-07-01    | send_message  |
| 3       | 106        | 2019-07-01    | end_session   |
| 3       | 106        | 2019-07-01    | end_session   |
| 2       | 107        | 2019-07-27    | scroll_down   |
| 3       | 108        | 2019-07-27    | send_message  |
| 4       | 109        | 2019-07-27    | open_session  |
| 5       | 110        | 2019-07-28    | open_session  |

This example covers:

- Activities outside the required date range.
- Activities on both boundary dates.
- Multiple activities by the same user.
- Multiple sessions belonging to the same user.
- Duplicate activity records.
- Different users active on the same day.
- The same user active on different days.

### Step 1: Calculate the Starting Date

Expression:

```sql
select date_sub('2019-07-27', interval 29 day);
```

Result:

2019-06-28

Therefore:

Start Date = 2019-06-28

End Date = 2019-07-27

Total Days = 30

### Step 2: Apply WHERE and BETWEEN

```sql
where activity_date between
date_sub('2019-07-27', interval 29 day)
and '2019-07-27'
```

Evaluate the activity dates:

| activity_date | Within Range? |
|---------------|---------------|
| 2019-06-27    | No            |
| 2019-06-28    | Yes           |
| 2019-07-01    | Yes           |
| 2019-07-27    | Yes           |
| 2019-07-28    | No            |

June 27 and July 28 are excluded.

June 28 and July 27 are included because
BETWEEN includes both boundary dates.

### Intermediate Filtered Table

| user_id | session_id | activity_date | activity_type |
|---------|------------|---------------|---------------|
| 1       | 102        | 2019-06-28    | open_session  |
| 1       | 102        | 2019-06-28    | scroll_down   |
| 2       | 103        | 2019-06-28    | send_message  |
| 1       | 104        | 2019-07-01    | open_session  |
| 1       | 105        | 2019-07-01    | send_message  |
| 3       | 106        | 2019-07-01    | end_session   |
| 3       | 106        | 2019-07-01    | end_session   |
| 2       | 107        | 2019-07-27    | scroll_down   |
| 3       | 108        | 2019-07-27    | send_message  |
| 4       | 109        | 2019-07-27    | open_session  |

Ten activity records remain.

### Step 3: Apply GROUP BY

```sql
group by day
```

The filtered records are grouped by activity_date.

| day        | User IDs   | Total Activity Records |
|------------|------------|------------------------|
| 2019-06-28 | 1, 1, 2    | 3                      |
| 2019-07-01 | 1, 1, 3, 3 | 4                      |
| 2019-07-27 | 2, 3, 4    | 3                      |

### Step 4: Apply DISTINCT

Remove repeated user IDs within each day.

| day        | Original User IDs | Distinct User IDs |
|------------|-------------------|-------------------|
| 2019-06-28 | 1, 1, 2           | 1, 2              |
| 2019-07-01 | 1, 1, 3, 3        | 1, 3              |
| 2019-07-27 | 2, 3, 4           | 2, 3, 4           |

Notice that user 1 is counted independently
on June 28 and July 1.

DISTINCT operates within each date group,
not across the entire reporting period.

### Step 5: Apply COUNT()

June 28:

Unique Users = {1, 2}

Active Users = 2

July 1:

Unique Users = {1, 3}

Active Users = 2

July 27:

Unique Users = {2, 3, 4}

Active Users = 3

### Final Output

| day        | active_users |
|------------|--------------|
| 2019-06-28 | 2            |
| 2019-07-01 | 2            |
| 2019-07-27 | 3            |

Other dates within the 30-day period have
no activity records in this example.

They are not included in the result.

### Comparison With Ordinary COUNT()

| day        | COUNT(*) | COUNT(DISTINCT user_id) |
|------------|----------|-------------------------|
| 2019-06-28 | 3        | 2                       |
| 2019-07-01 | 4        | 2                       |
| 2019-07-27 | 3        | 3                       |

COUNT(*) measures activity volume.

COUNT(DISTINCT user_id) measures daily active users.

These are different analytical metrics.

## SQL Solution

```sql
# Write your MySQL query statement below

select

-- Retrieve the date of user activity
activity_date  as day,

-- Count each active user only once per day
count(distinct user_id ) as active_users

from activity

where

-- Restrict records to the inclusive 30-day period
activity_date between date_sub('2019-07-27' , interval 29 day) and '2019-07-27'

-- Generate a separate active-user count for every day
group by day
```

The original SQL logic has been preserved.

## Important Concept 1: DATE_SUB()

DATE_SUB() subtracts a specified time interval
from a date or datetime value.

### Syntax

```sql
DATE_SUB(date, INTERVAL value unit)
```

### Subtracting Days

```sql
select date_sub('2019-07-27', interval 29 day);
-- Output: 2019-06-28
```

### Subtracting Months

```sql
select date_sub('2025-07-15', interval 2 month);
-- Output: 2025-05-15
```

### Subtracting Years

```sql
select date_sub('2025-07-15', interval 1 year);
-- Output: 2024-07-15
```

### Subtracting Weeks

```sql
select date_sub('2025-07-15', interval 1 week);
-- Output: 2025-07-08
```

### Common Interval Units

| Unit   | Purpose |
|--------|---------|
| SECOND | Subtract seconds |
| MINUTE | Subtract minutes |
| HOUR   | Subtract hours |
| DAY    | Subtract days |
| WEEK   | Subtract weeks |
| MONTH  | Subtract calendar months |
| YEAR   | Subtract calendar years |

DATE_SUB() handles calendar boundaries automatically.

It is useful for constructing dynamic reporting periods.

## Important Concept 2: Inclusive Date Boundaries

This is one of the most important observations
in the problem.

The required reporting period contains 30 days,
including July 27.

For an inclusive interval:

Number of Days = End Date - Start Date + 1

Therefore:

30 = End Date - Start Date + 1

End Date - Start Date = 29

Hence, we subtract 29 days.

```sql
date_sub('2019-07-27', interval 29 day)
```

Result:

2019-06-28

### Manual Verification

June 28 through June 30:

3 days

July 1 through July 27:

27 days

Total:

3 + 27 = 30 days

### Incorrect Version

```sql
where activity_date between
date_sub('2019-07-27', interval 30 day)
and '2019-07-27'
```

This starts from June 27.

June 27 through June 30:

4 days

July 1 through July 27:

27 days

Total:

4 + 27 = 31 days

This is an off-by-one error.

### General Rule

For the last N calendar days including the end date:

```sql
date_sub(end_date, interval (N - 1) day)
```

Here, N is a placeholder for the required number
of days.

Alternatively, use a strict lower boundary
with an interval of N days.

## Important Concept 3: BETWEEN Operator

BETWEEN checks whether a value lies within
an inclusive range.

### Syntax

```sql
expression between lower_bound and upper_bound
```

It is logically equivalent to:

```sql
expression >= lower_bound
and expression <= upper_bound
```

### Numeric Example

```sql
select 10 between 5 and 10;
-- Output: 1
```

### Date Example

```sql
select '2019-06-28'
between '2019-06-28' and '2019-07-27';
-- Output: 1
```

### Application

The original query uses:

```sql
activity_date between
date_sub('2019-07-27', interval 29 day)
and '2019-07-27'
```

Both the starting date and ending date qualify.

### Boundary Evaluation

| Date       | Result |
|------------|--------|
| 2019-06-27 | FALSE  |
| 2019-06-28 | TRUE   |
| 2019-07-15 | TRUE   |
| 2019-07-27 | TRUE   |
| 2019-07-28 | FALSE  |

## Important Concept 4: DATE_SUB() vs DATE_ADD()

DATE_SUB() subtracts a time interval.

DATE_ADD() adds a time interval.

```sql
select date_sub('2019-07-27', interval 29 day);
-- Output: 2019-06-28
```

```sql
select date_add('2019-06-28', interval 29 day);
-- Output: 2019-07-27
```

### Comparison

| Function | Purpose |
|----------|---------|
| DATE_SUB() | Calculate an earlier date |
| DATE_ADD() | Calculate a later date |
| DATEDIFF() | Calculate the difference between dates |

DATE_SUB() is appropriate because the reporting
period is defined relative to an ending date.

## Important Concept 5: DATEDIFF()

DATEDIFF() calculates the difference in calendar
days between two date expressions.

### Syntax

```sql
DATEDIFF(date1, date2)
```

The result represents:

date1 - date2

### Examples

```sql
select datediff('2019-07-27', '2019-06-28');
-- Output: 29
```

```sql
select datediff('2019-07-27', '2019-07-27');
-- Output: 0
```

```sql
select datediff('2019-07-27', '2019-07-28');
-- Output: -1
```

The required date range can also be expressed as:

```sql
where datediff('2019-07-27', activity_date)
between 0 and 29
```

Both the minimum and maximum differences
must be specified.

Using only:

```sql
datediff('2019-07-27', activity_date) <= 29
```

would incorrectly include future dates.

For example, July 28 produces -1,
which is less than 29.

## Important Concept 6: COUNT(DISTINCT user_id)

COUNT(DISTINCT user_id) counts unique non-NULL
user identifiers within a group.

Consider:

| user_id | activity_type |
|---------|---------------|
| 1       | open_session  |
| 1       | scroll_down   |
| 1       | send_message  |
| 2       | open_session  |

There are four activity records but only two users.

```sql
count(*)
-- Result: 4
```

```sql
count(user_id)
-- Result: 4
```

```sql
count(distinct user_id)
-- Result: 2
```

The third expression satisfies the requirement.

### Comparison

| Expression | Counts |
|------------|--------|
| COUNT(*) | Every activity record |
| COUNT(user_id) | Non-NULL user IDs |
| COUNT(DISTINCT user_id) | Unique non-NULL users |
| COUNT(DISTINCT session_id) | Unique non-NULL sessions |

Always identify the entity that the problem
requires us to count.

In this problem, the entity is a user.

## Important Concept 7: Daily Active Users (DAU)

DAU stands for Daily Active Users.

It measures the number of unique users who
perform a qualifying activity on a particular day.

### Formula

DAU = Number of Distinct Active Users on a Day

Suppose a website receives:

- User 1: 20 activities
- User 2: 5 activities
- User 3: 1 activity

Total Activities:

20 + 5 + 1 = 26

Daily Active Users:

3

DAU measures the size of the active user population,
not the total number of interactions.

### Real-World Applications

- Social media analytics.
- Mobile application engagement.
- Gaming platforms.
- E-commerce websites.
- SaaS dashboards.
- Streaming services.
- Online learning platforms.

The definition of an active user depends on
the product's business requirements.

For this problem, every listed activity type
qualifies.

In another application, active users might be
defined using purchases, messages, logins or
other meaningful actions.

## Important Concept 8: DAU vs WAU vs MAU

### Daily Active Users (DAU)

Unique users active on a particular day.

```sql
select activity_date,
       count(distinct user_id) as dau
from Activity
group by activity_date;
```

### Weekly Active Users (WAU)

Unique users active during a specified week.

An example using calendar weeks beginning on Monday:

```sql
select date_sub(
           activity_date,
           interval weekday(activity_date) day
       ) as week_start,
       count(distinct user_id) as wau
from Activity
group by week_start;
```

This calculates calendar-week activity.

A rolling seven-day WAU metric would require
a different reporting window.

### Monthly Active Users (MAU)

Unique users active during a specified month.

```sql
select date_format(activity_date, '%Y-%m') as month,
       count(distinct user_id) as mau
from Activity
group by month;
```

This calculates calendar-month activity.

A rolling 30-day MAU metric counts unique users
within a moving 30-day reporting window.

### Comparison

| Metric | Granularity | Meaning |
|--------|-------------|---------|
| DAU | Daily | Unique active users per day |
| WAU | Weekly | Unique active users per week |
| MAU | Monthly | Unique active users per month |

The original problem requests DAU for dates
within one fixed 30-day period.

It does not request a single rolling MAU value.

## Important Concept 9: Distinct Counts Are Not Additive

Suppose we have:

| day        | Active User IDs |
|------------|-----------------|
| 2019-07-01 | 1, 2, 3         |
| 2019-07-02 | 1, 2, 4         |

Day 1 DAU = 3

Day 2 DAU = 3

Sum of DAU = 6

However, the unique users across both days are:

1, 2, 3, 4

Total Unique Users = 4

Therefore:

SUM(Daily Active Users)

is not generally equivalent to:

COUNT(DISTINCT user_id across the entire period)

This occurs because the same user may contribute
to multiple daily counts.

The sum of daily active users represents the
number of active user-day combinations.

This distinction is important in analytical
reporting and dashboard development.

## Important Concept 10: DAU/MAU Ratio

The DAU/MAU ratio is commonly used as a measure
of user engagement or product stickiness.

Formula:

DAU/MAU = Daily Active Users / Monthly Active Users

For example:

DAU = 2,000

MAU = 10,000

Ratio:

2000 / 10000 = 0.20

Percentage:

20%

The ratio measures the share of the monthly
active population that is active on a given day.

Another common reporting convention uses
average daily active users divided by MAU.

The exact definition should be stated
when presenting this metric.

DAU/MAU is not the same as Day-1 retention,
which tracks whether users return after
their initial activity.

## Important Concept 11: WHERE Before GROUP BY

The WHERE clause filters individual activity
records before grouping.

In the original query:

```sql
where activity_date between
date_sub('2019-07-27', interval 29 day)
and '2019-07-27'
```

Only qualifying records are passed to GROUP BY.

This is appropriate because the filtering condition
depends on individual activity dates.

### WHERE vs HAVING

| Feature | WHERE | HAVING |
|---------|-------|--------|
| Filters | Individual rows | Aggregate groups |
| Logical stage | Before grouping | After grouping |
| Used for date filtering | Yes | Usually unnecessary |
| Used for aggregate thresholds | No, at same query level | Yes |

For example, to return days with at least
100 active users:

```sql
select activity_date as day,
       count(distinct user_id) as active_users
from Activity
where activity_date between '2019-06-28'
                        and '2019-07-27'
group by activity_date
having count(distinct user_id) >= 100;
```

WHERE applies the reporting period.

HAVING applies the active-user threshold.

## Important Concept 12: GROUP BY Using an Alias

The original solution creates the alias:

```sql
activity_date as day
```

It then uses:

```sql
group by day
```

MySQL supports SELECT aliases in GROUP BY.

An equivalent version is:

```sql
group by activity_date
```

Both generate one aggregate group per date.

Alias support can differ across database systems.

Using the original column name may improve
portability.

## Important Concept 13: Sessions vs Users

A session represents a period of user interaction.

A user may participate in multiple sessions
during the same day.

Consider:

| user_id | session_id | activity_date |
|---------|------------|---------------|
| 1       | 101        | 2019-07-01    |
| 1       | 102        | 2019-07-01    |
| 1       | 103        | 2019-07-01    |
| 2       | 104        | 2019-07-01    |

Unique Sessions = 4

Unique Users = 2

Therefore:

```sql
count(distinct session_id)
```

does not calculate Daily Active Users.

The correct identifier is user_id.

Similarly, counting activity_type would
measure activity categories rather than users.

## Important Concept 14: Duplicate Activity Records

The Activity table permits duplicate records.

For example:

| user_id | session_id | activity_date | activity_type |
|---------|------------|---------------|---------------|
| 1       | 101        | 2019-07-01    | send_message  |
| 1       | 101        | 2019-07-01    | send_message  |
| 1       | 101        | 2019-07-01    | scroll_down   |

There are three records.

However, all records belong to user 1
on the same date.

Therefore:

COUNT(DISTINCT user_id) = 1

The original query automatically handles
repeated activity records without requiring
a separate deduplication stage.

## Important Concept 15: Date vs DateTime Filtering

The original activity_date column has
the DATE data type.

Therefore, the inclusive upper boundary:

```sql
activity_date <= '2019-07-27'
```

correctly includes every activity date
equal to July 27.

However, suppose a production table stores
activity_timestamp as DATETIME.

An upper boundary of:

```sql
activity_timestamp <= '2019-07-27'
```

would generally represent July 27 at midnight.

It could exclude activities occurring later
during July 27.

### Preferred DateTime Range

```sql
where activity_timestamp >= '2019-06-28'
and activity_timestamp < '2019-07-28'
```

This is a half-open interval.

It includes the lower boundary and excludes
the upper boundary.

It captures all timestamps occurring through
the end of July 27, including fractional seconds.

### Comparison

| Interval Type | Representation |
|---------------|----------------|
| Closed | start <= value <= end |
| Half-open | start <= value < next_boundary |
| Open | start < value < end |

Half-open intervals are particularly useful
for timestamp-based reporting.

They also prevent overlap when adjacent
reporting periods are combined.

## Important Concept 16: Fixed vs Dynamic Reporting Dates

The problem specifies a fixed reporting date.

```sql
'2019-07-27'
```

Therefore, the query must use that exact date.

In a production dashboard, the reporting period
might instead depend on the current date.

```sql
where activity_date between
date_sub(curdate(), interval 29 day)
and curdate()
```

CURDATE() returns the current date according
to the database session's time zone.

This creates a moving 30-day period.

However, it must not replace the fixed date
in the original LeetCode solution.

Doing so would make the output depend on
the date of query execution.

## Important Concept 17: Missing Dates and Zero Active Users

GROUP BY only creates groups represented
in the input records.

Suppose the filtered table contains activities
on July 1 and July 3, but none on July 2.

The result might be:

| day        | active_users |
|------------|--------------|
| 2019-07-01 | 5            |
| 2019-07-03 | 3            |

July 2 does not appear.

This is correct for the original problem.

However, a production time-series dashboard
might require every calendar date, including
days with zero active users.

To support that requirement, we could generate
a calendar table and LEFT JOIN the activity
records with it.

This is related to the complete reporting grid
technique used in Students and Examinations.

## Alternative Approach 1: Explicit Date Comparisons

```sql
select activity_date as day,
       count(distinct user_id) as active_users
from Activity
where activity_date >=
      date_sub('2019-07-27', interval 29 day)
and activity_date <= '2019-07-27'
group by activity_date;
```

This replaces BETWEEN with two inclusive
comparison operators.

Both formulations are logically equivalent.

The original BETWEEN expression is concise
and directly represents an inclusive range.

## Alternative Approach 2: Strict Lower Boundary

```sql
select activity_date as day,
       count(distinct user_id) as active_users
from Activity
where activity_date >
      date_sub('2019-07-27', interval 30 day)
and activity_date <= '2019-07-27'
group by activity_date;
```

DATE_SUB() now returns June 27.

However, the lower boundary uses the strict
greater-than operator.

June 27 is excluded.

The first included date is June 28.

For the DATE column in this problem:

date >= end_date - 29 days

is equivalent to:

date > end_date - 30 days

Both produce the same 30-day period.

## Alternative Approach 3: DATEDIFF()

```sql
select activity_date as day,
       count(distinct user_id) as active_users
from Activity
where datediff('2019-07-27', activity_date)
      between 0 and 29
group by activity_date;
```

The date difference determines how many days
before the ending date an activity occurred.

Only differences from 0 through 29 qualify.

This approach is logically correct.

However, DATEDIFF() applies a function directly
to the activity_date column.

An ordinary date index may be less useful
for direct range lookup with this expression.

The original DATE_SUB() approach is generally
more suitable for index-friendly range filtering.

Actual performance depends on the execution plan.

## Alternative Approach 4: Hardcoded Date Range

```sql
select activity_date as day,
       count(distinct user_id) as active_users
from Activity
where activity_date between '2019-06-28'
                        and '2019-07-27'
group by activity_date;
```

The reporting dates are known in advance.

Therefore, the beginning date can be calculated
manually and written directly.

This produces the same result.

However, the original DATE_SUB() approach
makes the 30-day interval explicit and is
easier to adapt to different ending dates.

## Alternative Approach 5: DISTINCT With Derived Table

```sql
select activity_date as day,
       count(user_id) as active_users
from (
    select distinct activity_date, user_id
    from Activity
    where activity_date between
          date_sub('2019-07-27', interval 29 day)
          and '2019-07-27'
) as daily_users
group by activity_date;
```

### How It Works

1. Filter activities to the reporting period.
2. Remove repeated date-user combinations.
3. Count the remaining non-NULL user IDs per day.

### Intermediate Result

Using the dry-run example:

| activity_date | user_id |
|---------------|---------|
| 2019-06-28    | 1       |
| 2019-06-28    | 2       |
| 2019-07-01    | 1       |
| 2019-07-01    | 3       |
| 2019-07-27    | 2       |
| 2019-07-27    | 3       |
| 2019-07-27    | 4       |

The outer query counts users independently
for every date.

The original COUNT(DISTINCT) approach
achieves the same result more directly.

## Alternative Approach 6: Common Table Expression

```sql
with filtered_activity as (
    select activity_date,
           user_id
    from Activity
    where activity_date between
          date_sub('2019-07-27', interval 29 day)
          and '2019-07-27'
)
select activity_date as day,
       count(distinct user_id) as active_users
from filtered_activity
group by activity_date;
```

The CTE separates date filtering from
daily aggregation.

This can improve readability when a reporting
query includes several additional calculations.

A CTE is not inherently faster than the
original direct query.

MySQL 8.0 and later supports CTEs.

## Alternative Approach 7: ROW_NUMBER()

```sql
with ranked_activity as (
    select activity_date,
           user_id,
           row_number() over (
               partition by activity_date, user_id
               order by session_id, activity_type
           ) as rn
    from Activity
    where activity_date between
          date_sub('2019-07-27', interval 29 day)
          and '2019-07-27'
)
select activity_date as day,
       count(user_id) as active_users
from ranked_activity
where rn = 1
group by activity_date;
```

### How It Works

ROW_NUMBER() assigns sequential values within
every date-user combination.

Keeping rn = 1 ensures that each user
is represented at most once per date.

The remaining user IDs are counted.

If identical activity rows tie in the ordering,
the particular selected row is immaterial
because only the date and user ID are counted.

This approach demonstrates window-based
deduplication.

However, it introduces unnecessary complexity
for this problem.

COUNT(DISTINCT user_id) is preferable.

## Comparison of Approaches

| Approach | Main Advantage |
|----------|----------------|
| DATE_SUB() + BETWEEN | Original concise solution |
| Explicit comparisons | Clear boundary conditions |
| Strict lower boundary | Allows subtraction of 30 days |
| DATEDIFF() | Expresses relative day differences |
| Hardcoded dates | Simple fixed-period filtering |
| DISTINCT + Derived Table | Separates deduplication and aggregation |
| CTE | Separates logical processing stages |
| ROW_NUMBER() | Demonstrates window-based deduplication |

The original query is the most direct
solution for this problem.

No additional JOIN, CTE or window function
is necessary.

## Common Incorrect Approach 1: Subtracting 30 Days

```sql
where activity_date between
date_sub('2019-07-27', interval 30 day)
and '2019-07-27'
```

BETWEEN includes both boundaries.

Therefore, the resulting date range contains
31 days rather than 30.

Correct:

```sql
date_sub('2019-07-27', interval 29 day)
```

## Common Incorrect Approach 2: Missing DISTINCT

```sql
select activity_date as day,
       count(user_id) as active_users
from Activity
group by activity_date;
```

This counts non-NULL user IDs across all
activity records.

A user performing multiple activities on
the same day would be counted multiple times.

The required metric is unique users.

Correct:

```sql
count(distinct user_id)
```

## Common Incorrect Approach 3: Counting Sessions

```sql
count(distinct session_id)
```

A user may participate in multiple sessions
during a single day.

Counting sessions measures unique sessions,
not unique active users.

## Common Incorrect Approach 4: Missing the Upper Boundary

```sql
where activity_date >=
      date_sub('2019-07-27', interval 29 day)
```

This includes activities after July 27.

Both boundaries are necessary because
the reporting period has a fixed ending date.

## Common Incorrect Approach 5: Incorrect DATEDIFF() Filter

```sql
where datediff('2019-07-27', activity_date) <= 29
```

Future activity dates produce negative
DATEDIFF() values.

These negative values also satisfy the condition.

Correct:

```sql
where datediff('2019-07-27', activity_date)
      between 0 and 29
```

## Common Incorrect Approach 6: Reversed DATEDIFF() Arguments

```sql
where datediff(activity_date, '2019-07-27')
      between 0 and 29
```

This selects the ending date and subsequent
dates rather than the preceding 30-day period.

The order of DATEDIFF() arguments matters.

## Common Incorrect Approach 7: Grouping by User ID

```sql
group by user_id
```

This creates one group per user.

The problem requires one group per day.

Correct:

```sql
group by activity_date
```

## Common Incorrect Approach 8: Grouping by Both Date and User

```sql
group by activity_date, user_id
```

This creates separate groups for each
date-user combination.

COUNT(DISTINCT user_id) would generally return
1 for every non-NULL user group.

An additional aggregation would be required
to produce the daily active-user count.

## Common Incorrect Approach 9: Filtering Only Login Events

```sql
where activity_type = 'open_session'
```

A user may be active through other
activity types.

For example, a user sending a message
or ending an existing session is active
according to the problem definition.

Filtering only open_session records would
exclude qualifying users.

## Common Incorrect Approach 10: Using CURDATE()

```sql
where activity_date between
date_sub(curdate(), interval 29 day)
and curdate()
```

This creates a moving reporting period.

The original problem requires the fixed
ending date July 27, 2019.

Using CURDATE() would answer a different question.

## Common Incorrect Approach 11: Applying DISTINCT Outside COUNT()

```sql
select distinct activity_date,
       count(user_id) as active_users
from Activity
group by activity_date;
```

The outer DISTINCT operates on aggregated
result rows.

It does not remove repeated user IDs
before COUNT() is evaluated.

The distinct operation must occur inside
the aggregate or in a preceding query stage.

## Common Incorrect Approach 12: Grouping by Day of Month

```sql
group by day(activity_date)
```

DAY() extracts the day number from 1 to 31.

For example:

June 28 -> 28

July 28 -> 28

Grouping by only the day number can combine
different dates when the reporting interval
contains repeated day-of-month values.

Use the complete activity_date to preserve
the full calendar identity of each day.

## Logical Query Execution Order

Although the query begins with SELECT,
its logical processing order is:

1. FROM:
   Access the Activity table.

2. WHERE:
   Restrict records to the required date range.

3. GROUP BY:
   Group the filtered records according
   to activity_date.

4. Aggregate evaluation:
   Identify distinct non-NULL user IDs
   within every group.

5. COUNT():
   Calculate the number of unique users.

6. SELECT:
   Return the date and active-user count.

7. Alias assignment:
   Expose the output columns as day
   and active_users.

The alias used in GROUP BY is resolved
according to MySQL's alias-handling rules.

The physical execution order may differ
because of database optimizer decisions.

## Complexity Analysis

Let:

- N = Total number of activity records.
- K = Number of records within the required date range.
- D = Number of distinct dates in the filtered records.
- U = Number of distinct date-user combinations.

Since the reporting period contains 30 days:

D <= 30

Also:

U <= K <= N

### Date Filtering Without an Index

A full table scan may examine every record
to evaluate the date condition.

Time Complexity:

O(N)

### Hash-Based Grouping and Deduplication

One possible algorithm maintains a hash map
from dates to sets of user IDs.

For example:

2019-06-28 -> {1, 2}

2019-07-01 -> {1, 3}

2019-07-27 -> {2, 3, 4}

For each qualifying record:

1. Locate its date group.
2. Insert its user ID into the corresponding set.
3. Ignore repeated user IDs within that date.

Assuming efficient hash operations:

Expected Aggregation Time:

O(K)

Auxiliary Space Complexity:

O(D + U)

Since there are at most 30 date groups,
the distinct-user storage is generally
the dominant component.

### Overall Expected Time Complexity

Under a full scan and efficient hash aggregation:

O(N + K)

Since K <= N:

O(N)

### Sort-Based Aggregation

The database may sort qualifying records by:

(activity_date, user_id)

Repeated date-user combinations then become
adjacent and can be counted sequentially.

Sorting Complexity:

O(K log K)

Overall Time Complexity:

O(N + K log K)

Additional storage depends on the sorting
algorithm and available memory.

### Indexed Range Filtering

Suppose an appropriate B-tree index exists:

(activity_date, user_id)

The database may locate the first qualifying
date and scan the relevant index range.

Under a suitable execution strategy:

Range Lookup:

O(log N)

Range Scan:

O(K)

Grouping and Deduplication:

Potentially O(K) with ordered processing.

Possible Overall Time Complexity:

O(log N + K)

These estimates describe possible algorithmic
execution strategies.

They are not guaranteed MySQL execution plans.

Actual performance depends on indexes,
data distribution, database statistics,
available memory and optimizer decisions.

## Performance Considerations

### 1. Index on activity_date

A production index could be:

```sql
create index idx_activity_date
on Activity(activity_date);
```

This may help retrieve activity records
within the required 30-day range without
scanning the entire historical table.

The benefit depends on how selective
the reporting interval is.

### 2. Composite Covering Index

A potentially more suitable index is:

```sql
create index idx_activity_date_user
on Activity(activity_date, user_id);
```

This index matches the query requirements:

- activity_date is used for range filtering.
- activity_date is used for grouping.
- user_id is used for distinct counting.

The index contains all columns required
by the original query.

Depending on the execution plan, the database
may calculate the result from the index
without additional table-row lookups.

### 3. Composite Index Column Order

Compare:

```sql
(activity_date, user_id)
```

with:

```sql
(user_id, activity_date)
```

The first index organizes records primarily
according to activity_date.

This is more directly aligned with the
required date-range filter.

The second index organizes records primarily
according to user_id.

It may be useful for queries retrieving
the activity history of a particular user.

Index column order affects which access
patterns can be supported efficiently.

This relates to the leftmost prefix principle.

### 4. SARGability

A SARGable predicate is one that can potentially
use an index efficiently for searching.

The original date filter is:

```sql
where activity_date between
date_sub('2019-07-27', interval 29 day)
and '2019-07-27'
```

DATE_SUB() is applied to a constant date,
not the indexed activity_date column.

The database may evaluate the constant
boundary and perform an index range scan.

Compare this with:

```sql
where datediff('2019-07-27', activity_date)
      between 0 and 29
```

DATEDIFF() is applied directly to the column.

This may prevent a straightforward range
lookup using an ordinary date index.

The DATE_SUB() formulation is therefore
generally preferable for index-friendly filtering.

Actual index utilization must be verified
using the execution plan.

### 5. Avoid Unnecessary Columns

The query requires only:

- activity_date
- user_id

session_id and activity_type are unnecessary
because every listed activity qualifies.

Avoiding unrelated columns can reduce
intermediate processing and allow the
query to use a covering index.

### 6. Maintain Daily User Summaries

A large application may generate millions
of activity events per day.

Repeatedly counting distinct users from
the complete event table can become expensive.

A production system could maintain a
deduplicated daily activity table.

```sql
create table DailyUserActivity (
    activity_date date not null,
    user_id int not null,
    primary key (activity_date, user_id)
);
```

Every user can appear at most once per day.

The reporting query then becomes:

```sql
select activity_date as day,
       count(*) as active_users
from DailyUserActivity
where activity_date between
      date_sub('2019-07-27', interval 29 day)
      and '2019-07-27'
group by activity_date;
```

COUNT(DISTINCT) is unnecessary because
the composite primary key already guarantees
one row per user per day.

Such a table can be maintained through:

- Scheduled batch processing.
- Incremental event processing.
- ETL pipelines.
- Streaming aggregation.
- Idempotent inserts or upserts.

The design must handle late-arriving events,
duplicates, corrected records and data consistency.

This is a production extension, not a requirement
of the original LeetCode problem.

### 7. Approximate Distinct Counting

For extremely large analytical workloads,
some systems use probabilistic algorithms
such as HyperLogLog.

These algorithms estimate the number
of distinct elements using compact memory.

Potential advantages include:

- Lower memory consumption.
- Efficient distributed aggregation.
- Ability to merge distinct-count summaries.

However, the result is approximate.

LeetCode requires an exact answer,
so approximate counting is inappropriate here.

HyperLogLog is also not a built-in standard
aggregate in every database system.

### 8. Inspect the Execution Plan

```sql
explain
select activity_date as day,
       count(distinct user_id) as active_users
from Activity
where activity_date between
      date_sub('2019-07-27', interval 29 day)
      and '2019-07-27'
group by activity_date;
```

EXPLAIN can help identify:

- Table scans.
- Index range scans.
- Selected indexes.
- Estimated rows examined.
- Temporary tables.
- Sorting operations.
- Grouping strategies.

EXPLAIN ANALYZE, where supported, can provide
actual execution statistics.

Additional indexes are unnecessary for
submitting the original solution.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Activity on June 27 | Excluded |
| Activity on June 28 | Included |
| Activity on July 27 | Included |
| Activity on July 28 | Excluded |
| User performs one activity | Count once |
| User performs 100 activities on one day | Count once |
| User uses multiple sessions on one day | Count once |
| Duplicate activity records | Count the user once |
| User is active on multiple dates | Count independently on each date |
| Different users are active on the same date | Count each unique user |
| Only send_message activity exists | User qualifies |
| Only end_session activity exists | User qualifies |
| No activities on a particular date | Date is omitted |
| No activities within the entire period | Empty result |
| Activity table is empty | Empty result |
| Activity records are unordered | Grouping still works |
| user_id is NULL, if present | Ignored by COUNT(DISTINCT) |

## Interview Follow-up Questions

### 1. Why did you subtract 29 days instead of 30?

The reporting period includes both the starting
date and the ending date.

BETWEEN is inclusive.

Subtracting 29 days produces exactly 30
calendar dates when both endpoints are included.

### 2. Can you subtract 30 days and still obtain
the correct answer?

Yes, if the lower boundary is exclusive.

```sql
where activity_date >
      date_sub('2019-07-27', interval 30 day)
and activity_date <= '2019-07-27'
```

June 27 is calculated but excluded.

The first included date is June 28.

### 3. What is the difference between DATE_SUB()
and DATEDIFF()?

DATE_SUB() calculates an earlier date
by subtracting an interval.

DATEDIFF() calculates the number of
calendar days separating two dates.

### 4. Is BETWEEN inclusive?

Yes.

```sql
value between a and b
```

is equivalent to:

```sql
value >= a and value <= b
```

### 5. Why is COUNT(DISTINCT user_id) required?

A user can perform multiple activities
on the same date.

The problem requires counting the user
once per day, regardless of activity volume.

### 6. Why not count distinct session IDs?

A user may participate in multiple sessions
during a single day.

Sessions and users are different entities.

The problem specifically measures active users.

### 7. Does COUNT(DISTINCT) count NULL values?

No.

For values:

1, 1, 2, NULL, NULL

COUNT(DISTINCT) returns 2.

### 8. Does DISTINCT operate across the entire table?

Not in the original grouped aggregate.

COUNT(DISTINCT user_id) is evaluated
independently within each date group.

The same user can contribute once to
multiple different days.

### 9. Why is activity_type unnecessary?

All activity types defined by the problem
qualify as valid activity.

No additional activity-type filtering
is required.

### 10. What is Daily Active Users?

DAU is the number of unique users who
perform a qualifying activity on a particular day.

It measures the active user population
rather than the number of individual interactions.

### 11. What is the difference between DAU and MAU?

DAU counts unique active users within a day.

MAU counts unique active users within a
defined monthly reporting period.

The MAU calculation must deduplicate users
across the entire monthly period.

### 12. Is the sum of daily active users equal
to monthly active users?

Not necessarily.

A user may be active on multiple days.

Summing DAU counts that user once for
every active day.

MAU counts the user only once across
the monthly period.

### 13. What is the difference between DAU
and Day-1 retention?

DAU measures the number of users active
on a particular date.

Day-1 retention measures the proportion
of users returning on the day after
their first activity.

DAU is an activity-volume metric at
the user level.

Retention measures continued engagement
relative to an initial event.

### 14. Why does the query omit dates
with zero active users?

GROUP BY creates groups only for dates
represented in the input records.

The problem does not require dates
with zero active users to be returned.

### 15. How would you include every date,
even if there are no active users?

Use a calendar table or a recursive CTE
to generate all required dates.

Then LEFT JOIN the activity records
with the generated calendar.

```sql
with recursive calendar as (
    select date('2019-06-28') as day

    union all

    select date_add(day, interval 1 day)
    from calendar
    where day < '2019-07-27'
)
select c.day,
       count(distinct a.user_id) as active_users
from calendar c
left join Activity a
on c.day = a.activity_date
group by c.day
order by c.day;
```

The calendar contains all 30 dates.

For dates without matching activities,
a.user_id becomes NULL.

COUNT(DISTINCT) ignores NULL values
and returns zero.

This is a hypothetical reporting extension.

### 16. How would you calculate total unique
users during the entire 30-day period?

```sql
select count(distinct user_id) as total_active_users
from Activity
where activity_date between
      date_sub('2019-07-27', interval 29 day)
      and '2019-07-27';
```

Removing GROUP BY produces a single
distinct-user count for the entire period.

### 17. How would you find the day with
the highest number of active users?

```sql
select activity_date as day,
       count(distinct user_id) as active_users
from Activity
where activity_date between
      date_sub('2019-07-27', interval 29 day)
      and '2019-07-27'
group by activity_date
order by active_users desc, day asc
limit 1;
```

The results are sorted by the active-user count.

The date provides deterministic tie-breaking.

### 18. How would you return all dates tied
for the highest active-user count?

```sql
with daily_activity as (
    select activity_date as day,
           count(distinct user_id) as active_users
    from Activity
    where activity_date between '2019-06-28'
                            and '2019-07-27'
    group by activity_date
)
select day, active_users
from daily_activity
where active_users = (
    select max(active_users)
    from daily_activity
);
```

Unlike LIMIT 1, this preserves all ties.

### 19. How would you find dates with
at least 100 active users?

```sql
select activity_date as day,
       count(distinct user_id) as active_users
from Activity
where activity_date between '2019-06-28'
                        and '2019-07-27'
group by activity_date
having count(distinct user_id) >= 100;
```

HAVING filters groups after aggregation.

### 20. How would you calculate the average DAU
across days having at least one non-NULL active user?

```sql
with daily_activity as (
    select activity_date as day,
           count(distinct user_id) as active_users
    from Activity
    where activity_date between '2019-06-28'
                            and '2019-07-27'
    group by activity_date
    having count(distinct user_id) > 0
)
select round(avg(active_users), 2) as average_dau
from daily_activity;
```

This calculates the average across dates
represented by active-user groups.

Dates without active users are excluded.

### 21. How would you calculate average DAU
across all 30 calendar days?

```sql
with daily_activity as (
    select activity_date,
           count(distinct user_id) as active_users
    from Activity
    where activity_date between '2019-06-28'
                            and '2019-07-27'
    group by activity_date
)
select round(
           coalesce(sum(active_users), 0) / 30.0,
           2
       ) as average_dau
from daily_activity;
```

The denominator is fixed at 30.

Dates without active users effectively
contribute zero to the numerator.

Using the dry-run example:

Total active user-day combinations:

2 + 2 + 3 = 7

Average DAU across all 30 days:

7 / 30 = 0.23

Average across the three active days:

7 / 3 = 2.33

These represent different metrics.

### 22. How would you retrieve the number of active
users and the number of sessions for each day?

```sql
select activity_date as day,
       count(distinct user_id) as active_users,
       count(distinct session_id) as active_sessions
from Activity
where activity_date between '2019-06-28'
                        and '2019-07-27'
group by activity_date;
```

Both metrics are calculated within
the same daily group.

A session appearing on multiple days contributes
once to each relevant daily session count.

### 23. How would you count users who sent
at least one message each day?

```sql
select activity_date as day,
       count(distinct user_id) as messaging_users
from Activity
where activity_type = 'send_message'
and activity_date between '2019-06-28'
                      and '2019-07-27'
group by activity_date;
```

Unlike the original problem, this modified
requirement defines a qualifying activity
as sending a message.

The additional WHERE condition is appropriate.

### 24. How would you return daily active users
and daily messaging users together?

```sql
select activity_date as day,
       count(distinct user_id) as active_users,
       count(
           distinct case
               when activity_type = 'send_message'
               then user_id
           end
       ) as messaging_users
from Activity
where activity_date between '2019-06-28'
                        and '2019-07-27'
group by activity_date;
```

Conditional distinct counting calculates
the messaging-user population without
removing other users from the DAU calculation.

### 25. How would you calculate the number of
active days for each user?

```sql
select user_id,
       count(distinct activity_date) as active_days
from Activity
where activity_date between '2019-06-28'
                        and '2019-07-27'
group by user_id;
```

This reverses the grouping and counting
columns.

The metric now represents active days
per user instead of active users per day.

### 26. How would you find users active on
all 30 days?

```sql
select user_id
from Activity
where activity_date between '2019-06-28'
                        and '2019-07-27'
group by user_id
having count(distinct activity_date) = 30;
```

Every qualifying user must have activity
on all 30 distinct dates.

This is an example of satisfying every
element of a required set.

It relates to the relational division
pattern introduced in Customers Who
Bought All Products.

### 27. How would you calculate a running total
of daily active-user counts?

```sql
with daily_activity as (
    select activity_date as day,
           count(distinct user_id) as active_users
    from Activity
    where activity_date between '2019-06-28'
                            and '2019-07-27'
    group by activity_date
)
select day,
       active_users,
       sum(active_users) over (
           order by day
           rows between unbounded preceding
                    and current row
       ) as cumulative_user_days
from daily_activity
order by day;
```

This calculates cumulative active user-day
combinations.

It does not calculate cumulative unique users.

The same user can contribute on multiple days.

### 28. How would you calculate cumulative
unique users across the reporting period?

First identify each user's earliest activity
within the reporting period.

Then count newly observed users by date
and calculate a running sum.

```sql
with first_activity as (
    select user_id,
           min(activity_date) as first_day
    from Activity
    where activity_date between '2019-06-28'
                            and '2019-07-27'
    and user_id is not null
    group by user_id
),
daily_new_users as (
    select first_day as day,
           count(*) as new_users
    from first_activity
    group by first_day
)
select day,
       new_users,
       sum(new_users) over (
           order by day
           rows between unbounded preceding
                    and current row
       ) as cumulative_unique_users
from daily_new_users
order by day;
```

Each user contributes exactly once.

Here, new_users means users first observed
within the reporting window.

It does not necessarily mean newly acquired
or newly registered users.

Dates without newly observed users are omitted
by this example. A calendar table can be added
if every date must appear.

### 29. How would you calculate rolling
seven-day active users?

```sql
with recursive calendar as (
    select date('2019-06-28') as day

    union all

    select date_add(day, interval 1 day)
    from calendar
    where day < '2019-07-27'
)
select c.day,
       count(distinct a.user_id) as rolling_wau
from calendar c
left join Activity a
on a.activity_date between
   date_sub(c.day, interval 6 day)
   and c.day
group by c.day
order by c.day;
```

For each reporting date, count unique users
during the preceding seven calendar days,
including that reporting date.

Subtract six days because both boundaries
are inclusive.

This calculation can use activity records
from before June 28 for the initial
seven-day reporting windows.

Rolling WAU must deduplicate users across
each entire seven-day interval.

It cannot be calculated correctly by
simply adding seven daily DAU values.

### 30. What index would you recommend
for the original query?

A composite index on:

(activity_date, user_id)

may support date-range filtering,
daily grouping and distinct-user counting.

It also contains every column required
by the original query.

### 31. Why is DATE_SUB() preferable to DATEDIFF()
from an indexing perspective?

The original query applies DATE_SUB()
to a constant reporting date.

The indexed activity_date column remains
unmodified in the range comparison.

DATEDIFF() applies a function directly
to the date column.

This may prevent a straightforward
index range lookup.

### 32. How would you handle time zones
in a production DAU system?

First define which time zone determines
the reporting day.

For example:

- UTC for global reporting.
- A business-specific time zone.
- The user's local time zone.

If timestamps are stored in UTC,
the reporting system may need to convert
them into the chosen reporting time zone.

Activities near midnight can belong to
different dates depending on the time zone.

Daylight-saving transitions can also affect
timestamp-based reporting boundaries.

The original problem stores DATE values,
so this additional handling is unnecessary.

### 33. How would you optimize DAU reporting
for billions of activity records?

Possible approaches include:

- Date-range partitioning where appropriate.
- Composite covering indexes.
- Daily user-level deduplication.
- Precomputed daily activity summaries.
- Incremental aggregation pipelines.
- Distributed analytical databases.
- Caching frequently requested reports.
- Approximate distinct-count algorithms
  when approximation is acceptable.

The correct strategy depends on workload,
reporting latency, data volume, storage
costs and exactness requirements.

## Relationship With Previous Problems

### 2356. Number of Unique Subjects Taught
by Each Teacher

Used:

```sql
count(distinct subject_id)
```

to count unique subjects independently
for every teacher.

The current problem uses:

```sql
count(distinct user_id)
```

to count unique users independently
for every activity date.

Both demonstrate distinct counting
within aggregate groups.

### 550. Game Play Analysis IV

Introduced Day-1 retention.

The current problem introduces Daily
Active Users.

Both are important product analytics
metrics but measure different behavior.

Game Play Analysis IV compares subsequent
activity with each player's first login.

The current problem counts the active
user population on each reporting date.

### 1193. Monthly Transactions I

Used:

```sql
group by month, country
```

to calculate monthly transaction metrics.

The current problem uses daily grouping.

Both demonstrate the importance of
selecting the correct reporting granularity.

### 1174. Immediate Food Delivery II

Used first-occurrence analysis and
customer-level aggregation.

The cumulative unique-user extension
in this problem uses a similar MIN()
technique to identify each user's
first observed activity.

### 197. Rising Temperature

Introduced DATEDIFF() for comparing
calendar dates.

The current problem introduces DATE_SUB()
and inclusive date-range filtering.

Both rely on actual calendar arithmetic
rather than manually subtracting day numbers.

### 1251. Average Selling Price

Used BETWEEN to match purchase dates
with applicable price intervals.

The current problem uses BETWEEN to
restrict activities to a reporting period.

Both require careful treatment of
inclusive date boundaries.

### 1280. Students and Examinations

Used a complete reporting grid with
CROSS JOIN and LEFT JOIN.

The calendar-based extension of this
problem similarly uses LEFT JOIN to
include dates having zero activity.

### 1633. Percentage of Users Attended a Contest

Demonstrated unique-user counting
within contest groups.

DISTINCT was redundant there because
the composite primary key guaranteed
one registration per user-contest pair.

In the current problem, DISTINCT is
necessary because duplicate activity
records and repeated users are permitted.

## Key Takeaways

- DATE_SUB() subtracts a specified time interval.
- DATE_ADD() adds a specified time interval.
- DATEDIFF() calculates calendar-day differences.
- BETWEEN includes both boundary values.
- An inclusive N-day period requires subtracting
  N - 1 days from its ending date.
- Off-by-one errors are common in date filtering.
- Both lower and upper date boundaries matter.
- WHERE filters records before aggregation.
- HAVING filters aggregate groups.
- COUNT(*) counts every row.
- COUNT(column) ignores NULL values.
- COUNT(DISTINCT column) counts unique non-NULL values.
- Multiple activities do not represent multiple users.
- Multiple sessions may belong to the same user.
- DISTINCT operates independently within each group.
- GROUP BY activity_date produces daily reporting.
- DAU measures unique active users per day.
- WAU measures unique active users per week.
- MAU measures unique active users per month.
- Calendar-based and rolling reporting periods differ.
- Distinct-user counts are generally not additive.
- DAU and retention are different analytical metrics.
- The DAU/MAU ratio can measure product engagement.
- GROUP BY does not generate missing calendar dates.
- A calendar table and LEFT JOIN can include zero values.
- DATE and DATETIME require different boundary considerations.
- Half-open intervals are useful for timestamp filtering.
- Production activity reporting must consider time zones.
- Fixed reporting dates must not be replaced with CURDATE().
- Functions applied to indexed columns may affect index usage.
- SARGable date predicates can support range scans.
- Composite covering indexes may reduce table lookups.
- Index column order affects access strategies.
- Pre-aggregated user-day tables can improve frequent reporting.
- Approximate distinct counting trades exactness for efficiency.
- SQL performance depends on the physical execution plan.
