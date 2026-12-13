# 1321. Restaurant Growth

## Problem Link

[LeetCode - Restaurant Growth](https://leetcode.com/problems/restaurant-growth/)

**Difficulty:** Medium

**SQL Concepts:** Correlated Subqueries, Scalar Subqueries, Non-Correlated Subqueries, SUM(), AVG(), MIN(), GROUP BY, ROUND(), DATE_ADD(), DATE_SUB(), BETWEEN, Date Arithmetic, Sliding Window, Rolling Average, Moving Sum, Window Functions, ROW_NUMBER(), Window Frames, ROWS vs RANGE, CTEs, SELF JOIN, Prefix Sum, Time-Series Analysis, Sargability, Query Optimization

## Problem Understanding

We are given the following table:

### Customer

| Column      | Data Type |
|-------------|-----------|
| customer_id | int       |
| name        | varchar   |
| visited_on  | date      |
| amount      | int       |

- (customer_id, visited_on) is the composite primary key.
- Each record stores the amount paid by a customer on a particular date.
- Multiple customers may visit on the same day.
- Every date within the recorded period has at least one customer.

We need to calculate the rolling seven-day revenue for each eligible date.

The seven-day window includes:

- The current date.
- The preceding six calendar days.

The required output contains:

- visited_on
- amount
- average_amount

The amount column represents the total revenue within the seven-day window.

The average_amount column represents the total revenue divided by seven, rounded to two decimal places.

Exclude dates that do not have a complete seven-day window.

Return the result ordered by visited_on in ascending order.

## Intuition

Suppose a restaurant earns the following daily revenue:

| Day | Revenue |
|-----|---------|
| 1   | 100     |
| 2   | 200     |
| 3   | 150     |
| 4   | 250     |
| 5   | 300     |
| 6   | 100     |
| 7   | 300     |
| 8   | 400     |
| 9   | 350     |

The first complete seven-day window ends on Day 7.

Total revenue:

100 + 200 + 150 + 250 + 300 + 100 + 300

= 1400

Average daily revenue:

1400 / 7 = 200.00

For Day 8, the window moves forward by one day.

Remove Day 1 and include Day 8.

New total:

1400 - 100 + 400 = 1700

Average:

1700 / 7 = 242.86

For Day 9:

1700 - 200 + 350 = 1850

Average:

1850 / 7 = 264.29

This is a sliding-window problem.

### Implementing the Sliding Window Using SQL

For each current date, retrieve every transaction satisfying:

```sql
visited_on between
    date_sub(c.visited_on, interval 6 day)
    and c.visited_on
```

The start and end dates are both inclusive.

For January 7:

Start date = January 1

End date = January 7

SUM(amount) calculates the total revenue within that period.

Dividing the sum by seven calculates average daily revenue.

### Excluding Incomplete Windows

Suppose the earliest recorded date is January 1.

The first valid window ends on January 7.

We can calculate this date dynamically:

```sql
select date_add(min(visited_on), interval 6 day)
from Customer;
```

Any earlier date must be excluded.

### Handling Multiple Customers Per Day

Since multiple customers may visit on the same date, the outer query can contain repeated dates.

GROUP BY visited_on ensures that the final result contains only one row per date.

The correlated subquery still accesses all customer transactions within the required period.

## Observations

- This is a time-based sliding-window problem.
- The window contains seven calendar days, not seven customers.
- The current day is included.
- The preceding six days are included.
- BETWEEN includes both endpoints.
- Subtracting seven days would incorrectly create an eight-day inclusive window.
- The first valid output date is MIN(visited_on) + 6 days.
- Multiple customer records can exist on the same date.
- SUM(amount) includes all transactions within the window.
- AVG(amount) over individual customer records is not the required daily average.
- The correct denominator is seven.
- GROUP BY visited_on removes repeated outer dates.
- The original solution uses two correlated scalar subqueries.
- The minimum-date subquery is non-correlated.
- Both rolling SUM calculations in the original query are logically identical.
- A CTE or derived table can eliminate the duplicated calculation.
- Daily pre-aggregation is necessary before using a seven-row window.
- Consecutive dates are guaranteed in the original problem.
- ROWS BETWEEN 6 PRECEDING AND CURRENT ROW is therefore valid after daily aggregation.
- Window functions must process the earlier dates before incomplete windows are filtered.
- ROUND() should be applied after calculating the average.
- ORDER BY visited_on is required.

## Approach

1. Access Customer using alias c.
2. Calculate the earliest recorded visit date.
3. Add six days to determine the first eligible output date.
4. Filter the outer records to eligible dates.
5. For every eligible date, use a correlated subquery to identify transactions from the current date and preceding six days.
6. Calculate SUM(amount) for that period.
7. Divide the same seven-day sum by seven.
8. Round the average to two decimal places.
9. Group the outer result by visited_on.
10. Sort the final records by visited_on.

## Dry Run

### Custom Example: Customer

| customer_id | name  | visited_on | amount |
|-------------|-------|------------|--------|
| 1           | Amit  | 2019-01-01 | 100    |
| 2           | Rahul | 2019-01-02 | 200    |
| 3           | Priya | 2019-01-03 | 150    |
| 4           | Neha  | 2019-01-04 | 250    |
| 5           | Karan | 2019-01-05 | 300    |
| 6           | Riya  | 2019-01-06 | 100    |
| 1           | Amit  | 2019-01-07 | 120    |
| 3           | Priya | 2019-01-07 | 180    |
| 7           | Arjun | 2019-01-08 | 400    |
| 8           | Raj   | 2019-01-09 | 350    |

There are ten customer records across nine dates.

January 7 contains two customer transactions.

### Step 1: Calculate the Earliest Date

```sql
select min(visited_on)
from Customer;
```

Result:

2019-01-01

### Step 2: Calculate the First Eligible Date

```sql
select date_add(min(visited_on), interval 6 day)
from Customer;
```

Result:

2019-01-07

The first complete seven-day window ends on January 7.

### Step 3: Filter Outer Records

```sql
where visited_on >= '2019-01-07'
```

Intermediate outer records:

| customer_id | visited_on | amount |
|-------------|------------|--------|
| 1           | 2019-01-07 | 120    |
| 3           | 2019-01-07 | 180    |
| 7           | 2019-01-08 | 400    |
| 8           | 2019-01-09 | 350    |

Notice that January 7 appears twice.

Grouping by visited_on eventually produces one result for that date.

The earlier transactions remain available to the inner subqueries.

### Step 4: Calculate Daily Revenue

The original query does not explicitly construct this table, but it helps visualize the calculation.

| visited_on | Daily Revenue |
|------------|---------------|
| 2019-01-01 | 100           |
| 2019-01-02 | 200           |
| 2019-01-03 | 150           |
| 2019-01-04 | 250           |
| 2019-01-05 | 300           |
| 2019-01-06 | 100           |
| 2019-01-07 | 300           |
| 2019-01-08 | 400           |
| 2019-01-09 | 350           |

January 7 daily revenue:

120 + 180 = 300

### Step 5: Evaluate January 7

Current date:

2019-01-07

Start date:

DATE_SUB('2019-01-07', INTERVAL 6 DAY)

= 2019-01-01

Matching transactions:

| Date | Amount |
|------|--------|
| Jan 1 | 100 |
| Jan 2 | 200 |
| Jan 3 | 150 |
| Jan 4 | 250 |
| Jan 5 | 300 |
| Jan 6 | 100 |
| Jan 7 | 120 |
| Jan 7 | 180 |

Seven-day amount:

100 + 200 + 150 + 250 + 300 + 100 + 120 + 180

= 1400

Average daily revenue:

ROUND(1400 / 7, 2)

= 200.00

There are eight customer records but only seven days.

Dividing by eight would calculate average spending per customer record, which is a different metric.

### Step 6: Evaluate January 8

Window:

January 2 through January 8

Seven-day amount:

200 + 150 + 250 + 300 + 100 + 300 + 400

= 1700

Average:

ROUND(1700 / 7, 2)

= 242.86

### Step 7: Evaluate January 9

Window:

January 3 through January 9

Seven-day amount:

150 + 250 + 300 + 100 + 300 + 400 + 350

= 1850

Average:

ROUND(1850 / 7, 2)

= 264.29

### Step 8: GROUP BY and ORDER BY

GROUP BY visited_on ensures one result per date.

ORDER BY visited_on returns the results chronologically.

### Final Output

| visited_on | amount | average_amount |
|------------|--------|----------------|
| 2019-01-07 | 1400   | 200.00         |
| 2019-01-08 | 1700   | 242.86         |
| 2019-01-09 | 1850   | 264.29         |

## Original SQL Solution

```sql
# Write your MySQL query statement below

select visited_on,

-- Calculate the total revenue over seven calendar days
(
    select sum(amount)
    from customer
    where visited_on between
        date_sub(c.visited_on, interval 6 day)
        and c.visited_on
) as amount,

-- Calculate the average daily revenue
round((
    select sum(amount)/7
    from customer
    where visited_on between
        date_sub(c.visited_on, interval 6 day)
        and c.visited_on
),2) as average_amount

from customer c

-- Exclude dates without a complete seven-day window
where visited_on >= (
    select date_add(min(visited_on), interval 6 day)
    from customer
)

-- Return one record per date
group by visited_on

-- Return results chronologically
order by visited_on
```

The original SQL logic has been preserved.

The solution correctly handles multiple customers visiting on the same day.

The main optimization opportunity is that the same rolling sum is expressed twice.

The official table name is Customer. Exact table-name capitalization is preferable on case-sensitive MySQL installations.

## Improved Version Preserving Correlated Subqueries

```sql
with rolling_revenue as (
    select c.visited_on,

           (
               select sum(c2.amount)
               from Customer c2
               where c2.visited_on between
                   date_sub(c.visited_on, interval 6 day)
                   and c.visited_on
           ) as amount

    from Customer c

    where c.visited_on >= (
        select date_add(min(visited_on), interval 6 day)
        from Customer
    )

    group by c.visited_on
)
select visited_on,
       amount,
       round(amount / 7, 2) as average_amount
from rolling_revenue
order by visited_on;
```

### Improvements

- Expresses the rolling sum only once.
- Calculates the average from the resulting sum.
- Uses explicit table aliases.
- Separates revenue calculation from result formatting.
- Preserves the original calendar-date semantics.

The optimizer determines whether the calculated result is physically materialized or reused.

## Optimized SQL Solution: Window Functions

```sql
with daily_revenue as (

    -- Aggregate all customer payments for each day
    select visited_on,
           sum(amount) as daily_amount
    from Customer
    group by visited_on
),
rolling_revenue as (

    select visited_on,

           -- Calculate the seven-day rolling sum
           sum(daily_amount) over (
               order by visited_on
               rows between 6 preceding
               and current row
           ) as amount,

           -- Identify the position of each date
           row_number() over (
               order by visited_on
           ) as rn

    from daily_revenue
)

-- Retain only complete seven-day windows
select visited_on,
       amount,
       round(amount / 7, 2) as average_amount
from rolling_revenue
where rn >= 7
order by visited_on;
```

This is the recommended window-function solution.

It calculates revenue at the daily level first and then processes consecutive daily records.

The original problem guarantees that calendar dates are continuous.

Therefore, seven consecutive daily rows represent seven consecutive calendar days.

## Important Concept 1: Correlated Subqueries

A correlated subquery references a column from its enclosing query.

The original solution contains:

```sql
select sum(amount)
from Customer
where visited_on between
    date_sub(c.visited_on, interval 6 day)
    and c.visited_on
```

The alias c belongs to the outer query.

Therefore, the inner date range depends on the current outer date.

For January 7, the subquery uses January 1 through January 7.

For January 8, it uses January 2 through January 8.

For January 9, it uses January 3 through January 9.

The subquery returns a different sum for different outer dates.

It is also a scalar subquery because the ungrouped SUM() produces one aggregate value.

Conceptually, a correlated subquery can be evaluated for each outer record or group.

The database optimizer may use more efficient execution strategies.

## Important Concept 2: Non-Correlated Subqueries

The original solution also contains:

```sql
select date_add(min(visited_on), interval 6 day)
from Customer
```

This query does not reference an outer column.

Its result is independent of the current outer date.

It is therefore a non-correlated scalar subquery.

### Comparison

| Feature | Correlated | Non-Correlated |
|---------|------------|----------------|
| References outer query | Yes | No |
| Result can depend on outer row | Yes | No |
| Example | Rolling revenue | First eligible date |
| Can be evaluated independently | Not directly | Yes |

The original solution demonstrates both subquery types.

## Important Concept 3: DATE_SUB()

DATE_SUB() subtracts a specified interval from a date.

```sql
select date_sub('2019-01-07', interval 6 day);
```

Result:

2019-01-01

General syntax:

```sql
date_sub(date_expression, interval value unit)
```

Common interval units include:

- DAY
- WEEK
- MONTH
- YEAR
- HOUR
- MINUTE

Date arithmetic correctly handles transitions between months and years.

For example:

```sql
select date_sub('2020-03-03', interval 6 day);
```

Result:

2020-02-26

This includes the leap-year date of February 29 within the seven-day window.

## Important Concept 4: DATE_ADD()

DATE_ADD() adds an interval to a date.

```sql
select date_add('2019-01-01', interval 6 day);
```

Result:

2019-01-07

The original solution combines DATE_ADD() with MIN().

```sql
date_add(min(visited_on), interval 6 day)
```

This dynamically calculates the first date for which a complete seven-day window is available.

It avoids hardcoding the first eligible date.

## Important Concept 5: Inclusive BETWEEN

The original date condition:

```sql
visited_on between
    date_sub(c.visited_on, interval 6 day)
    and c.visited_on
```

is equivalent to:

```sql
visited_on >= date_sub(c.visited_on, interval 6 day)
and visited_on <= c.visited_on
```

Both endpoints are included.

For January 7:

January 1, 2, 3, 4, 5, 6, 7

There are exactly seven calendar dates.

Subtracting seven days instead of six would include eight dates.

This is a common off-by-one error.

## Important Concept 6: Sliding Window

A sliding window processes a continuous interval of fixed or variable size.

For a fixed window size of seven:

Window 1: Days 1 through 7

Window 2: Days 2 through 8

Window 3: Days 3 through 9

When the window moves forward:

- Remove the oldest day's contribution.
- Add the new day's contribution.

Let D(i) represent daily revenue on day i.

Let S(i) represent the seven-day sum ending on day i.

Then:

S(i) = D(i-6) + ... + D(i)

The next window can be calculated as:

S(i+1) = S(i) - D(i-6) + D(i+1)

This avoids recomputing every element in each window.

The mathematical technique is closely related to fixed-size sliding windows in DSA.

## Important Concept 7: Moving Average vs Cumulative Average

A moving average uses a limited window of recent records.

A cumulative average uses every record from the beginning through the current position.

| Day | Revenue | Three-Day Moving Avg | Cumulative Avg |
|-----|---------|----------------------|----------------|
| 1   | 100     | Incomplete           | 100.00         |
| 2   | 200     | Incomplete           | 150.00         |
| 3   | 300     | 200.00               | 200.00         |
| 4   | 400     | 300.00               | 250.00         |
| 5   | 500     | 400.00               | 300.00         |

The moving average removes old observations as the window advances.

The cumulative average never removes earlier observations.

The original problem requires a moving average.

## Important Concept 8: Daily Revenue vs Customer Spending

Suppose a three-day interval contains:

| Date | Customer | Amount |
|------|----------|--------|
| Jan 1 | A       | 100    |
| Jan 1 | B       | 200    |
| Jan 2 | C       | 150    |
| Jan 3 | D       | 150    |

Total revenue:

600

Average spending per customer record:

600 / 4 = 150

Average daily revenue:

600 / 3 = 200

These metrics are different.

Using AVG(amount) directly on the Customer table calculates average spending per customer record.

The required metric is average daily revenue.

Therefore:

```sql
sum(amount) / 7
```

is correct for the original seven-day requirement.

Alternatively, aggregate revenue by day first and then calculate AVG(daily_amount) over seven daily records.

## Important Concept 9: Daily Pre-Aggregation

Before using row-based window functions, calculate one record per date.

```sql
select visited_on,
       sum(amount) as daily_amount
from Customer
group by visited_on;
```

This changes the granularity of the data.

Original granularity:

One customer-date record.

New granularity:

One date record.

### Why Is This Necessary?

Suppose January 7 contains five customer records.

A seven-row window over raw Customer data might include only a few different calendar dates.

Therefore:

```sql
sum(amount) over (
    order by visited_on
    rows between 6 preceding and current row
)
```

would not necessarily calculate seven days of revenue when applied directly to Customer.

Daily pre-aggregation resolves the problem.

## Important Concept 10: Window Functions

Window functions calculate values across related records without collapsing the records into one aggregate row.

Ordinary aggregation:

```sql
select sum(amount)
from Customer;
```

Returns one total.

Window aggregation:

```sql
select visited_on,
       daily_amount,
       sum(daily_amount) over (
           order by visited_on
           rows between 6 preceding
           and current row
       ) as rolling_amount
from daily_revenue;
```

Preserves every daily record and attaches a rolling total.

The OVER() clause defines the relevant ordering and frame.

## Important Concept 11: Window Frames

The recommended solution uses:

```sql
rows between 6 preceding and current row
```

This includes:

- Up to six preceding rows.
- The current row.

For the first row, only one row exists in the frame.

For the second row, two rows exist.

The first complete frame appears at row seven.

This explains why ROW_NUMBER() or a window COUNT() can be used to exclude incomplete frames.

## Important Concept 12: ROWS vs RANGE

ROWS defines the frame using record positions.

RANGE defines it using the ordering value and the specified value interval.

### ROWS

```sql
sum(daily_amount) over (
    order by visited_on
    rows between 6 preceding and current row
)
```

Includes seven daily records when available.

### RANGE

```sql
sum(daily_amount) over (
    order by visited_on
    range between interval 6 day preceding
    and current row
)
```

Includes records within six calendar days before the current date, plus the current date.

### Missing-Date Example

| Date | Daily Revenue |
|------|---------------|
| Jan 1 | 100 |
| Jan 2 | 200 |
| Jan 4 | 150 |
| Jan 5 | 250 |
| Jan 7 | 300 |
| Jan 8 | 400 |
| Jan 9 | 350 |

A seven-row window ending January 9 includes January 1 through January 9.

A seven-calendar-day window ending January 9 covers January 3 through January 9.

The results differ because some dates are missing.

Under the original problem's continuous-date guarantee, both approaches are equivalent after daily aggregation.

## Important Concept 13: Filtering Window Results

Window functions are evaluated after WHERE filtering at the same query level.

The following approach is incorrect:

```sql
select visited_on,
       sum(daily_amount) over (
           order by visited_on
           rows between 6 preceding
           and current row
       ) as amount
from daily_revenue
where visited_on >= '2019-01-07';
```

It removes January 1 through January 6 before the rolling sum is calculated.

Consequently, the January 7 window cannot access those earlier dates.

Correct sequence:

1. Calculate daily revenue.
2. Calculate rolling totals over all dates.
3. Filter incomplete windows in an outer query.

The original correlated-subquery solution does not have this particular problem because its inner queries independently access Customer.

## Important Concept 14: ROW_NUMBER()

ROW_NUMBER() assigns sequential positions according to an ordering.

```sql
row_number() over (
    order by visited_on
)
```

After daily aggregation:

| visited_on | rn |
|------------|----|
| Jan 1      | 1  |
| Jan 2      | 2  |
| Jan 3      | 3  |
| Jan 4      | 4  |
| Jan 5      | 5  |
| Jan 6      | 6  |
| Jan 7      | 7  |
| Jan 8      | 8  |
| Jan 9      | 9  |

Filtering:

```sql
where rn >= 7
```

retains dates with a complete seven-row frame.

Because dates are continuous in this problem, every retained frame also represents seven calendar days.

## Important Concept 15: ROUND()

ROUND() rounds a numerical value to a specified number of decimal places.

```sql
select round(1700 / 7, 2);
```

Result:

242.86

The original problem requires two decimal places.

The rolling total should be calculated before division and rounding.

Avoid rounding intermediate values unnecessarily because accumulated rounding errors may affect the final result.

## Alternative Approach 1: AVG() OVER()

```sql
with daily_revenue as (
    select visited_on,
           sum(amount) as daily_amount
    from Customer
    group by visited_on
),
rolling_revenue as (
    select visited_on,

           sum(daily_amount) over w as amount,

           avg(daily_amount) over w as average_amount,

           count(*) over w as days_in_window

    from daily_revenue

    window w as (
        order by visited_on
        rows between 6 preceding and current row
    )
)
select visited_on,
       amount,
       round(average_amount, 2) as average_amount
from rolling_revenue
where days_in_window = 7
order by visited_on;
```

### Explanation

The named window w allows the same window definition to be reused.

SUM() calculates the rolling revenue.

AVG() calculates the moving average of daily revenue.

COUNT(*) verifies that the window contains seven daily records.

### Advantages

- Clearly expresses the moving-average requirement.
- Avoids repeating window specifications.
- Explicitly checks complete windows.
- Demonstrates named windows.

This requires MySQL 8.0 or later.

## Alternative Approach 2: Date-Based RANGE Window

```sql
with daily_revenue as (
    select visited_on,
           sum(amount) as daily_amount
    from Customer
    group by visited_on
),
rolling_revenue as (
    select visited_on,

           sum(daily_amount) over (
               order by visited_on
               range between interval 6 day preceding
               and current row
           ) as amount,

           min(visited_on) over () as first_date

    from daily_revenue
)
select visited_on,
       amount,
       round(amount / 7, 2) as average_amount
from rolling_revenue
where visited_on >= date_add(first_date, interval 6 day)
order by visited_on;
```

This formulation explicitly defines the window using calendar dates.

If dates are missing, the sum still covers the intended calendar interval.

Dividing by seven implicitly treats missing days as zero revenue, provided missing dates truly represent days without revenue.

However, this query only outputs existing dates. A calendar table is needed if missing dates must also appear in the report.

## Alternative Approach 3: SELF JOIN After Daily Aggregation

```sql
with daily_revenue as (
    select visited_on,
           sum(amount) as daily_amount
    from Customer
    group by visited_on
)
select d1.visited_on,

       sum(d2.daily_amount) as amount,

       round(sum(d2.daily_amount) / 7, 2)
           as average_amount

from daily_revenue d1
join daily_revenue d2
on d2.visited_on between
    date_sub(d1.visited_on, interval 6 day)
    and d1.visited_on

group by d1.visited_on

having count(*) = 7

order by d1.visited_on;
```

### Intuition

For every current date d1, join all dates d2 within the seven-day interval.

GROUP BY creates one result per current date.

SUM(d2.daily_amount) calculates total revenue.

HAVING COUNT(*) = 7 ensures the frame has seven daily records.

This is a non-equi SELF JOIN.

### Relationship to Problem 1204

Last Person to Fit in the Bus used:

```sql
q1.turn >= q2.turn
```

to calculate a cumulative sum.

The current problem uses both lower and upper bounds to calculate a moving sum.

A running total includes the complete prefix.

A moving total includes only a limited interval.

## Alternative Approach 4: Derived Date List With Correlated SUM

```sql
select visited_on,
       amount,
       round(amount / 7, 2) as average_amount
from (
    select d.visited_on,

           (
               select sum(c.amount)
               from Customer c
               where c.visited_on between
                   date_sub(d.visited_on, interval 6 day)
                   and d.visited_on
           ) as amount

    from (
        select distinct visited_on
        from Customer
    ) d

    where d.visited_on >= (
        select date_add(min(visited_on), interval 6 day)
        from Customer
    )
) as rolling_revenue
order by visited_on;
```

The distinct date list defines one outer record per day before calculating revenue.

This makes the intended output granularity explicit.

Unlike the CTE-based approaches, this formulation is compatible with MySQL 5.7.

Actual subquery evaluation and reuse depend on the execution plan.

## Alternative Approach 5: Prefix Sum and LAG()

```sql
with daily_revenue as (
    select visited_on,
           sum(amount) as daily_amount
    from Customer
    group by visited_on
),
prefix_revenue as (
    select visited_on,

           sum(daily_amount) over (
               order by visited_on
               rows unbounded preceding
           ) as prefix_sum,

           row_number() over (
               order by visited_on
           ) as rn

    from daily_revenue
),
rolling_revenue as (
    select visited_on,

           prefix_sum - lag(prefix_sum, 7, 0) over (
               order by visited_on
           ) as amount,

           rn

    from prefix_revenue
)
select visited_on,
       amount,
       round(amount / 7, 2) as average_amount
from rolling_revenue
where rn >= 7
order by visited_on;
```

### Intuition

Let P(i) represent cumulative revenue through day i.

Then:

Seven-day sum ending at day i = P(i) - P(i-7)

For the first complete window:

P(7) - P(0)

P(0) is defined as zero.

LAG(prefix_sum, 7, 0) retrieves the cumulative sum seven rows earlier, or zero when that row does not exist.

### Dry Run

| Day | Daily Revenue | Prefix Sum | Seven-Day Sum |
|-----|---------------|------------|---------------|
| 1   | 100           | 100        | Incomplete    |
| 2   | 200           | 300        | Incomplete    |
| 3   | 150           | 450        | Incomplete    |
| 4   | 250           | 700        | Incomplete    |
| 5   | 300           | 1000       | Incomplete    |
| 6   | 100           | 1100       | Incomplete    |
| 7   | 300           | 1400       | 1400 - 0      |
| 8   | 400           | 1800       | 1800 - 100    |
| 9   | 350           | 2150       | 2150 - 300    |

Final rolling sums:

1400, 1700, 1850

This approach demonstrates the connection between window functions and prefix sums.

The direct rolling-window SUM() is simpler for the original requirement.

## Advanced Extension: Missing Calendar Dates

The original problem guarantees at least one customer every day.

Real-world systems may contain dates without transactions.

Suppose a missing date represents zero revenue.

We can generate a continuous date series using a recursive CTE.

```sql
with recursive calendar as (
    select min(visited_on) as visited_on
    from Customer
    having min(visited_on) is not null

    union all

    select date_add(c.visited_on, interval 1 day)
    from calendar c
    where c.visited_on < (
        select max(visited_on)
        from Customer
    )
),
daily_revenue as (
    select visited_on,
           sum(amount) as daily_amount
    from Customer
    group by visited_on
),
complete_daily_revenue as (
    select c.visited_on,
           coalesce(d.daily_amount, 0) as daily_amount
    from calendar c
    left join daily_revenue d
    on c.visited_on = d.visited_on
),
rolling_revenue as (
    select visited_on,

           sum(daily_amount) over (
               order by visited_on
               rows between 6 preceding and current row
           ) as amount,

           row_number() over (
               order by visited_on
           ) as rn

    from complete_daily_revenue
)
select visited_on,
       amount,
       round(amount / 7, 2) as average_amount
from rolling_revenue
where rn >= 7
order by visited_on;
```

### How It Works

1. Generate every date between the earliest and latest recorded dates.
2. Aggregate transactions by date.
3. LEFT JOIN the generated dates with daily revenue.
4. Assign zero to missing revenue records.
5. Calculate rolling seven-day statistics.

### Important Production Considerations

- Recursive CTEs are subject to recursion-depth limits.
- A permanent calendar dimension is generally preferable for long reporting periods.
- Missing data should be interpreted as zero only when justified by business rules.
- A missing date could also indicate incomplete ingestion or a system outage.

This extension is not required for the original LeetCode problem.

## Comparison of Approaches

| Approach | Main Advantage | Limitation |
|----------|----------------|------------|
| Original correlated subqueries | Direct calendar-date calculation | Repeats rolling sum expression |
| Correlated SUM with CTE | Separates calculation and formatting | Repeated date-range access may remain |
| ROWS window function | Direct rolling aggregation | Requires daily rows without gaps |
| AVG() and named window | Explicit moving-average calculation | Requires window-function support |
| RANGE window | Calendar-based frame | Missing output dates require a calendar |
| Daily SELF JOIN | Demonstrates range aggregation | Join processing may be expensive |
| Prefix sum and LAG() | Reusable cumulative-sum technique | More query stages |
| Calendar dimension | Handles missing dates | Additional data or date generation |

## Common Incorrect Approaches

### 1. Using Seven Preceding Days

```sql
date_sub(c.visited_on, interval 7 day)
```

Combined with an inclusive current date, this creates an eight-day interval.

Subtract six days.

### 2. Using AVG(amount) Directly

```sql
select avg(amount)
from Customer;
```

This calculates the average amount per customer-date record, not the average daily revenue.

### 3. Using ROWS Directly on Raw Transactions

```sql
sum(amount) over (
    order by visited_on
    rows between 6 preceding and current row
)
```

Multiple transactions may belong to the same date.

Seven rows do not necessarily represent seven days.

Aggregate by date first.

### 4. Forgetting Incomplete Windows

The first six dates do not have seven days of history.

They must be excluded from the required result.

### 5. Filtering Before Window Calculation

Removing the first six dates before applying the window prevents those dates from contributing to the first complete window.

Filter after the window calculation.

### 6. Omitting GROUP BY or DISTINCT in the Original Approach

Multiple customers can visit on the same date.

Without deduplicating outer dates, the same rolling result may appear repeatedly.

### 7. Using the Total Number of Customers as the Denominator

```sql
sum(amount) / count(*)
```

On raw transactions, this measures average customer spending.

The required denominator is seven calendar days.

### 8. Using a Cumulative SUM Instead of a Rolling SUM

```sql
sum(daily_amount) over (
    order by visited_on
    rows unbounded preceding
)
```

This includes all previous days rather than only the last seven.

### 9. Using a Future-Looking Window

```sql
rows between current row and 6 following
```

This calculates revenue from the current date through the next six dates.

The requirement is backward-looking.

### 10. Partitioning by visited_on

```sql
sum(daily_amount) over (
    partition by visited_on
    order by visited_on
)
```

After daily aggregation, every date becomes a separate partition containing one row.

The calculation cannot access earlier dates.

### 11. Hardcoding the First Eligible Date

The input may begin on any date.

Always calculate the boundary dynamically using MIN(visited_on).

### 12. Confusing Revenue Growth With Percentage Growth

Despite the problem's title, it does not request a percentage growth rate.

It requests a seven-day rolling revenue sum and average daily revenue.

## Logical Query Execution Order

### Original Correlated-Subquery Approach

1. FROM: Access Customer using alias c.
2. WHERE: Retain eligible outer dates.
3. GROUP BY: Produce one group per visited_on.
4. SELECT: Evaluate the correlated rolling-sum expressions.
5. ROUND: Round the average calculation.
6. ORDER BY: Sort the results chronologically.

The minimum-date subquery is logically independent.

The rolling-sum subqueries depend on the current outer date.

The outer WHERE does not remove earlier transactions from the separate inner Customer references.

### Window-Function Approach

First CTE:

1. Access Customer.
2. Group by visited_on.
3. Calculate daily revenue.

Second CTE:

1. Access daily revenue.
2. Order dates.
3. Calculate rolling sums and row numbers.

Final query:

1. Filter complete windows.
2. Calculate rounded averages.
3. Sort the output.

The actual physical execution plan may differ.

## Mathematical Proof of Correctness

Let t represent a current calendar date.

Let D(t) represent the sum of all customer payments on date t.

The required rolling revenue is:

S(t) = D(t-6) + D(t-5) + ... + D(t)

The original correlated subquery retrieves exactly the Customer records whose dates belong to the inclusive interval:

[t-6, t]

Every payment on every date in that interval contributes once.

No payment outside the interval contributes.

Therefore, SUM(amount) calculates S(t).

Since the window contains seven calendar days:

Average(t) = S(t) / 7

ROUND() produces the required rounded result.

Let t0 be the earliest recorded date.

The first complete window ends at:

t0 + 6 days

The outer WHERE condition excludes precisely the dates preceding this boundary.

GROUP BY visited_on produces one output per eligible date.

ORDER BY returns those dates chronologically.

Hence, the original query satisfies the requirements.

For the optimized approach, daily pre-aggregation produces one row containing D(t) for every date.

Because dates are continuous, the current row and six preceding daily rows correspond exactly to [t-6, t].

Therefore, the window SUM calculates the same S(t).

ROW_NUMBER() >= 7 removes incomplete windows.

Both approaches are correct.

## Complexity Analysis

Let:

- N = Number of customer transaction records.
- D = Number of distinct visit dates.
- K = Window size, which equals seven in this problem.

### Original Correlated Subqueries

Under a naive execution strategy, each distinct eligible date may require scanning all N transaction records.

Possible processing cost:

O(D * N)

Because D can be proportional to N, the worst case can be quadratic.

The repeated SUM expressions may increase the constant factor.

However, this does not mean that MySQL necessarily performs two complete table scans for every outer date.

Subquery execution depends on the optimizer.

### Indexed Date-Range Approach

With an appropriate index on visited_on, the engine may locate each required date range directly.

For D distinct outer dates, an illustrative bound for indexed range retrieval is:

O(D log N + K * N)

A transaction can belong to at most K distinct daily windows when the rolling sum is evaluated once per distinct date.

For fixed K = 7:

O(D log N + N)

Additional grouping, sorting and execution overhead must be considered.

### Window-Function Approach

Daily aggregation:

Expected O(N) with efficient hash-based aggregation.

Sorting daily records:

O(D log D)

Rolling calculations:

Can be performed in O(D) using incremental fixed-window aggregation.

Possible overall cost:

O(N + D log D)

Additional sorting or materialization of raw records could increase the actual cost.

### Auxiliary Space

Daily aggregate storage:

O(D)

A streaming rolling-sum implementation needs only a running sum and up to K daily values.

For fixed K:

O(1) algorithmic window state.

Database engines may require additional sorting, buffering and intermediate storage.

### Daily SELF JOIN

Each eligible date matches at most seven daily records.

The logical number of matched rows is O(K * D).

For fixed K, this is linear in D.

However, an inefficient join strategy might examine O(D²) candidate pairs.

Actual execution depends on available indexes and optimizer decisions.

### Important Clarification

SQL complexity is not determined solely by the number of subqueries or joins.

It depends on:

- Index availability.
- Data distribution.
- Query transformations.
- Join algorithms.
- Sorting requirements.
- Aggregation strategies.
- Available memory.

The window-function approach generally avoids repeated historical-range calculations.

## Performance Considerations

### 1. Existing Composite Primary Key

```sql
primary key (customer_id, visited_on)
```

This key uniquely identifies each customer-date record.

However, visited_on is the second column.

The primary-key index is naturally aligned with customer-specific lookups.

It is generally less directly aligned with date-only range queries across all customers.

### 2. Index on visited_on

A possible production index is:

```sql
create index idx_customer_visited_on
on Customer(visited_on);
```

This may help:

- Retrieve transactions within a date range.
- Group transactions by date.
- Perform chronological access.
- Retrieve the earliest visit date.

Its actual benefit depends on the workload.

### 3. Covering Index

```sql
create index idx_customer_date_amount
on Customer(visited_on, amount);
```

This index contains the date and amount required by the rolling revenue subquery.

It may support index-only access under an appropriate execution plan.

Additional indexes increase storage and write-maintenance costs.

### 4. Sargability

The original query uses:

```sql
c2.visited_on between
    date_sub(c.visited_on, interval 6 day)
    and c.visited_on
```

The inner indexed date column is not wrapped in a function.

This can allow range-based index access.

Compare it with:

```sql
datediff(c.visited_on, c2.visited_on)
between 0 and 6
```

Although logically equivalent for DATE values, applying DATEDIFF() to the searched column may make ordinary index-range access harder.

### 5. Aggregate Before Window Processing

Suppose a restaurant has:

10,000,000 transaction records

1,000 distinct dates

Daily aggregation reduces the logical input for the rolling calculation from ten million transaction records to one thousand daily records.

The initial aggregation must still process the underlying data unless a maintained summary is available.

### 6. Avoid Duplicate Calculations

The original solution contains identical rolling SUM expressions.

A CTE or derived table expresses the calculation once and reuses the resulting amount.

Physical execution reuse should be verified rather than assumed.

### 7. Use EXPLAIN

```sql
explain
select d.visited_on,

       (
           select sum(c.amount)
           from Customer c
           where c.visited_on between
               date_sub(d.visited_on, interval 6 day)
               and d.visited_on
       ) as rolling_amount

from (
    select distinct visited_on
    from Customer
) d;
```

EXPLAIN can help inspect:

- Table scans.
- Index-range scans.
- Dependent subqueries.
- Estimated records examined.
- Temporary tables.
- Materialization.
- Sorting operations.

EXPLAIN ANALYZE, where supported, provides actual execution statistics.

No schema modifications are required for LeetCode.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Exactly seven dates | Return one result |
| Fewer than seven dates, if permitted | Empty result |
| Eight consecutive dates | Return two results |
| Multiple customers on one date | Include every payment |
| Same customer visits on different dates | Include each visit |
| Several customers pay identical amounts | Count every valid record |
| Revenue is zero on a day | Include zero in the daily total |
| Window crosses month boundary | Date arithmetic handles it |
| Window crosses year boundary | Date arithmetic handles it |
| Window includes February 29 | Include leap-day revenue |
| Input records are unordered | Date grouping and ordering handle it |
| Missing calendar dates | Outside original guarantee |
| Future date relative to current window | Exclude |
| Empty table, if permitted | Empty result |

For production systems containing nullable payment amounts, define whether NULL represents an unknown payment, zero revenue or invalid data.

## Connection With DSA and Competitive Programming

The underlying algorithm is a fixed-size sliding window.

### C++ Approach 1: Sliding Window

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<pair<long long, double>> restaurantGrowth(
    const vector<long long>& dailyRevenue
) {
    const int k = 7;

    vector<pair<long long, double>> result;

    long long windowSum = 0;

    for (size_t i = 0; i < dailyRevenue.size(); i++) {

        // Add the current day's revenue
        windowSum += dailyRevenue[i];

        // Remove the oldest day when the window exceeds seven days
        if (i >= k) {
            windowSum -= dailyRevenue[i - k];
        }

        // Record complete windows
        if (i + 1 >= k) {

            double average = windowSum / 7.0;

            average = round(average * 100.0) / 100.0;

            result.push_back({
                windowSum,
                average
            });
        }
    }

    return result;
}
```

### Assumptions

- Input contains already aggregated daily revenue.
- Dates are consecutive.
- Input is ordered chronologically.
- Revenue sums fit within long long.
- Floating-point rounding is acceptable for the illustrative implementation.

For production monetary calculations, fixed-point or decimal arithmetic may be preferable.

### Dry Run

| Day | Added | Removed | Window Sum | Output? |
|-----|-------|---------|------------|---------|
| 1   | 100   | -       | 100        | No      |
| 2   | 200   | -       | 300        | No      |
| 3   | 150   | -       | 450        | No      |
| 4   | 250   | -       | 700        | No      |
| 5   | 300   | -       | 1000       | No      |
| 6   | 100   | -       | 1100       | No      |
| 7   | 300   | -       | 1400       | Yes     |
| 8   | 400   | 100     | 1700       | Yes     |
| 9   | 350   | 200     | 1850       | Yes     |

### Complexity

Time Complexity: O(D)

Auxiliary Space Complexity: O(1)

Output Space: O(D)

This assumes random access to the already ordered daily revenue array.

For streaming data, a queue containing the last K daily totals can be used.

## C++ Approach 2: Prefix Sum

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<long long> rollingRevenue(
    const vector<long long>& dailyRevenue
) {
    int n = dailyRevenue.size();

    vector<long long> prefix(n + 1, 0);

    for (int i = 0; i < n; i++) {
        prefix[i + 1] = prefix[i] + dailyRevenue[i];
    }

    vector<long long> result;

    for (int i = 7; i <= n; i++) {

        // Revenue over the last seven days
        long long amount = prefix[i] - prefix[i - 7];

        result.push_back(amount);
    }

    return result;
}
```

Time Complexity: O(D)

Auxiliary Space Complexity: O(D)

Prefix sums are especially useful when multiple arbitrary date-range queries must be answered.

After constructing the prefix array, any interval sum can be retrieved in O(1).

## SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| GROUP BY visited_on | Aggregate values by date |
| DATE_SUB() | Calculate window start |
| BETWEEN | Interval membership |
| Correlated SUM | Recalculate window sum |
| SUM() OVER() | Sliding-window accumulator |
| ROWS 6 PRECEDING | Previous six elements |
| ROW_NUMBER() | Sequential position |
| LAG(prefix_sum, 7) | Earlier prefix value |
| ROUND() | Numerical rounding |
| ORDER BY visited_on | Chronological sorting |

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

A fixed-size, seven-day sliding window.

The query calculates rolling revenue and moving average daily revenue.

### 2. Why subtract six days instead of seven?

The current date is included.

Six preceding dates plus the current date produce seven days.

### 3. Why is BETWEEN appropriate?

BETWEEN includes both the lower and upper boundaries.

Both the earliest and latest dates of the window must contribute.

### 4. Why use SUM(amount) / 7 instead of AVG(amount)?

There may be multiple customer records per day.

AVG(amount) would calculate average spending per customer record.

Dividing the rolling revenue by seven calculates average daily revenue.

### 5. What type of subquery is used for SUM(amount)?

A correlated scalar subquery.

Its date range depends on c.visited_on from the outer query.

### 6. What type of subquery calculates the first eligible date?

A non-correlated scalar subquery.

It independently calculates the minimum visit date plus six days.

### 7. Why is GROUP BY visited_on required?

Multiple customer records can share the same date.

The output requires one row per eligible date.

### 8. Can DISTINCT replace GROUP BY in the original formulation?

Yes, because the calculated output values depend only on visited_on.

A derived table containing distinct dates is another clear formulation.

### 9. Why does the outer WHERE not affect the inner historical transactions?

The inner subqueries independently reference Customer.

The outer date filter determines which dates receive output rows.

It does not remove earlier transactions from the underlying table.

### 10. How can the original query be optimized?

Calculate daily revenue first.

Use SUM() OVER() to calculate the seven-day rolling total.

Alternatively, calculate the correlated SUM once in a derived result and reuse it for the average.

### 11. Why is daily pre-aggregation required before a ROWS window?

ROWS counts record positions.

Several raw transaction rows may belong to the same day.

Daily aggregation ensures one row represents one calendar date.

### 12. What is a window function?

A function that calculates a value across related rows while preserving the input rows.

### 13. What is a window frame?

The subset of rows or ordering values within a window partition used for a particular calculation.

### 14. What does ROWS BETWEEN 6 PRECEDING AND CURRENT ROW mean?

Include the current record and up to six earlier records.

After daily aggregation with continuous dates, this represents seven calendar days.

### 15. What is the difference between ROWS and RANGE?

ROWS uses record positions.

RANGE uses ordering values and value-based boundaries.

For date-based RANGE frames, the interval can be defined in calendar days.

### 16. Why do ROWS and RANGE agree in the original problem?

Because daily aggregation creates exactly one row for each date, and the dates are continuous.

### 17. How would you handle missing calendar dates?

Use a calendar table or generate a date series.

LEFT JOIN daily revenue to the calendar and replace missing revenue with zero only if that interpretation is appropriate.

### 18. Can we use AVG() OVER()?

Yes, after aggregating revenue by day.

```sql
avg(daily_amount) over (
    order by visited_on
    rows between 6 preceding and current row
)
```

Retain only complete seven-day windows.

### 19. Why use ROW_NUMBER()?

It identifies the chronological position of each daily record.

Rows numbered seven or higher have complete windows under the original constraints.

### 20. Can COUNT() OVER() replace ROW_NUMBER()?

Yes.

```sql
count(*) over (
    order by visited_on
    rows between 6 preceding and current row
)
```

Filter records whose frame count equals seven.

### 21. Why must incomplete windows be filtered afterward?

Earlier dates must remain available when calculating rolling totals for later dates.

Filtering them before window evaluation changes the sums.

### 22. What is the difference between a rolling sum and cumulative sum?

A rolling sum includes a limited recent interval.

A cumulative sum includes every preceding record from the beginning.

### 23. How would you calculate a 30-day moving average?

For consecutive daily records:

```sql
avg(daily_amount) over (
    order by visited_on
    rows between 29 preceding and current row
)
```

Filter incomplete 30-day windows.

### 24. How would you calculate a seven-day forward-looking average?

Use:

```sql
avg(daily_amount) over (
    order by visited_on
    rows between current row and 6 following
)
```

Exclude incomplete windows at the end when required.

### 25. How would you calculate daily revenue growth percentage?

Assuming daily_revenue is a table or preceding CTE:

```sql
with previous_revenue as (
    select visited_on,
           daily_amount,
           lag(daily_amount) over (
               order by visited_on
           ) as previous_amount
    from daily_revenue
)
select visited_on,
       daily_amount,
       round(
           (daily_amount - previous_amount) * 100.0
           / nullif(previous_amount, 0),
           2
       ) as growth_percentage
from previous_revenue;
```

NULLIF prevents division by zero.

The first date has no preceding revenue value.

### 26. How would you find the highest seven-day revenue period?

Assuming rolling_revenue contains only complete windows:

```sql
select visited_on,
       amount
from rolling_revenue
order by amount desc, visited_on asc
limit 1;
```

The date is the ending date of the winning interval.

### 27. How would you return all windows tied for the highest revenue?

```sql
select visited_on, amount
from rolling_revenue
where amount = (
    select max(amount)
    from rolling_revenue
);
```

This preserves all maximum-value ties.

### 28. How would you compare current seven-day revenue with the previous seven-day period?

Use LAG(amount, 7) over an ordered rolling-revenue result.

The seven-position offset compares adjacent non-overlapping seven-day intervals when dates are consecutive.

### 29. How would you calculate a moving average independently for every restaurant?

Assume daily_revenue also contains restaurant_id.

```sql
select restaurant_id,
       visited_on,
       avg(daily_amount) over (
           partition by restaurant_id
           order by visited_on
           rows between 6 preceding and current row
       ) as average_amount
from daily_revenue;
```

Each restaurant has an independent window.

Incomplete windows and missing dates must be handled independently per restaurant.

### 30. How would you calculate weekly revenue rather than rolling revenue?

Weekly aggregation groups records into calendar-week buckets.

A rolling seven-day window overlaps with the preceding window.

Calendar-week aggregation generally produces non-overlapping groups.

The exact definition of a week must be established.

### 31. What index may improve the original query?

An index on visited_on.

A covering index on (visited_on, amount) may further support the required range aggregation.

### 32. Why is the existing composite primary key not necessarily sufficient?

It begins with customer_id.

Date-only queries do not directly constrain that leading column.

This relates to the leftmost-prefix principle.

### 33. Does a correlated subquery always execute once per outer row?

No.

The optimizer may transform, cache or otherwise optimize its evaluation.

### 34. Why can a window function be faster?

It can calculate rolling values over ordered daily summaries without repeatedly accessing all historical transactions for each date.

### 35. What is a prefix sum?

A cumulative sum from the beginning of a sequence through a particular position.

A range sum can be obtained by subtracting two prefix sums.

### 36. What is the difference between prefix sum and sliding window?

Prefix sums support arbitrary range-sum queries after preprocessing.

A sliding window efficiently processes consecutive intervals of a fixed size.

### 37. Can negative revenue values affect the sliding-window algorithm?

The sum calculation remains correct.

Negative amounts may represent refunds or adjustments.

Unlike the bus-capacity problem, this sliding-window calculation does not depend on positive values or monotonicity.

### 38. Why should ROUND() be applied at the end?

Rounding intermediate values can introduce avoidable precision errors.

Calculate the complete aggregate and then round the final average.

### 39. Is this problem actually calculating restaurant growth percentage?

No.

It calculates rolling revenue and moving average revenue.

These metrics may help analyze trends, but they are not themselves percentage growth rates.

### 40. How would you optimize a restaurant analytics dashboard for millions of transactions?

Possible techniques include:

- Maintain daily revenue summaries.
- Index transaction dates.
- Calculate rolling metrics from daily aggregates.
- Cache frequently requested reports.
- Handle late-arriving transactions.
- Maintain consistent historical corrections.
- Use incremental aggregation.
- Reconcile summaries with authoritative transaction data.

## Production System Design: Restaurant Analytics

This section is a hypothetical production extension, not part of the original LeetCode solution.

Suppose a restaurant chain wants a dashboard containing:

- Daily revenue.
- Seven-day moving average.
- Thirty-day moving average.
- Revenue growth percentage.
- Restaurant-specific statistics.
- Historical revenue trends.
- Refund-adjusted revenue.

Repeatedly scanning all transaction records for every dashboard request may become expensive.

## Approach 1: Transaction Table

```sql
create table RestaurantTransaction (
    transaction_id bigint primary key,
    restaurant_id bigint not null,
    customer_id bigint,
    amount decimal(12,2) not null,
    transaction_time datetime(6) not null,

    index idx_restaurant_time (
        restaurant_id,
        transaction_time
    )
);
```

Unlike the simplified LeetCode schema, a production restaurant may have multiple transactions from the same customer on the same date.

An independent transaction ID provides more flexible identity.

## Approach 2: Daily Revenue Summary

```sql
create table DailyRestaurantRevenue (
    restaurant_id bigint not null,
    revenue_date date not null,
    total_revenue decimal(18,2) not null,
    transaction_count bigint not null,

    primary key (
        restaurant_id,
        revenue_date
    )
);
```

This table stores one aggregate record per restaurant per day.

Instead of repeatedly scanning millions of transactions, rolling queries operate on daily summaries.

## Approach 3: Rolling Revenue Dashboard

```sql
with rolling_metrics as (
    select restaurant_id,
           revenue_date,

           sum(total_revenue) over (
               partition by restaurant_id
               order by revenue_date
               rows between 6 preceding
               and current row
           ) as seven_day_revenue,

           avg(total_revenue) over (
               partition by restaurant_id
               order by revenue_date
               rows between 6 preceding
               and current row
           ) as seven_day_average,

           count(*) over (
               partition by restaurant_id
               order by revenue_date
               rows between 6 preceding
               and current row
           ) as days_in_window

    from DailyRestaurantRevenue
)
select restaurant_id,
       revenue_date,
       seven_day_revenue,
       round(seven_day_average, 2) as seven_day_average
from rolling_metrics
where days_in_window = 7
order by restaurant_id, revenue_date;
```

This assumes daily summary records are continuous within each restaurant.

Otherwise, generate or maintain zero-revenue daily records when appropriate.

## Approach 4: Incremental Aggregation

Suppose a new transaction of 150 is recorded.

The system should:

1. Persist the authoritative transaction.
2. Identify its restaurant and business date.
3. Increment the corresponding daily revenue by 150.
4. Increment its transaction count by one.
5. Update or invalidate affected derived reports.

For a synchronous implementation, the transaction and summary changes should remain consistent through an appropriate database transaction.

Retries must not increment the summary twice.

## Approach 5: Late-Arriving Transactions

Suppose a transaction belonging to January 3 is recorded late.

That transaction changes seven-day rolling sums ending on:

January 3 through January 9

It does not affect later seven-day windows.

A historical correction therefore has a bounded effect on fixed-size rolling metrics.

A reporting system must identify and refresh the affected interval.

## Approach 6: Refund Handling

A revenue system should explicitly define whether reported revenue is:

- Gross sales.
- Net sales after refunds.
- Revenue recognized on the purchase date.
- Revenue adjusted on the refund date.

Refund events may contribute negative values.

The rolling-sum algorithm supports negative values, but the underlying business definition determines how those events should be assigned to dates.

## Approach 7: Streaming Architecture

A high-volume implementation could use:

```mermaid
flowchart TD
    A[Restaurant POS System] --> B[Transaction API]
    B --> C[(Transaction Database)]
    C --> D[Outbox or Change Data Capture]
    D --> E[Event Queue]
    E --> F[Daily Revenue Aggregator]
    F --> G[(Daily Revenue Summary)]
    G --> H[Analytics API]
    H --> I[Dashboard]
```

### Responsibilities

Transaction API:

Validate and persist transactions.

Transaction database:

Maintain authoritative payment records.

Event queue:

Deliver committed transaction changes for aggregation.

Daily revenue aggregator:

Maintain revenue summaries by restaurant and date.

Analytics API:

Calculate or retrieve rolling metrics.

Dashboard:

Display revenue trends and moving averages.

### Important Distributed-System Considerations

- Idempotent event processing.
- Duplicate-event handling.
- Out-of-order events.
- Late-arriving transactions.
- Transactional outbox or CDC.
- Consistent business time zones.
- Event-time vs processing-time semantics.
- Summary reconciliation.
- Cache invalidation.
- Monitoring and alerting.

An asynchronous summary may be temporarily behind the authoritative transaction database.

## Advanced Concept: Event Time vs Processing Time

Event time represents when a transaction occurred.

Processing time represents when a system processes that transaction.

Example:

Transaction occurred:

January 5 at 11:30 PM

Transaction processed:

January 6 at 12:05 AM

For event-time revenue reporting, the transaction belongs to January 5.

Using processing time could incorrectly assign it to January 6.

Production time-series systems must define the relevant time semantics.

The original problem uses visited_on as its business date.

## Advanced Concept: Calendar Days vs Business Days

A seven-calendar-day window includes every calendar date.

A seven-business-day window may exclude weekends or holidays.

These are different reporting definitions.

Business-day windows generally require a calendar dimension containing information such as:

- Calendar date.
- Day of week.
- Holiday status.
- Business-day flag.
- Fiscal period.
- Business-day sequence number.

The original problem uses calendar days.

## Advanced Concept: Simple Moving Average

The original problem calculates a simple moving average (SMA).

For a window of K values:

SMA = Sum of K values / K

Every day has equal weight.

Other smoothing techniques include:

### Weighted Moving Average

Different days receive different weights.

```text
WMA = SUM(weight_i * value_i) / SUM(weight_i)
```

Recent values can receive greater weights.

### Exponential Moving Average

An exponential moving average updates using:

```text
EMA(t) = alpha * D(t) + (1 - alpha) * EMA(t-1)
```

Where alpha is a smoothing parameter between zero and one, and the initial EMA must be defined.

Unlike a fixed-window SMA, an EMA retains exponentially decreasing influence from earlier observations.

These methods are useful for trend analysis, but neither is required by LeetCode 1321.

## Relationship With Previous Problems

### 1204. Last Person to Fit in the Bus

Introduced cumulative sums and ordered window functions.

That problem calculates a prefix sum.

The current problem calculates a fixed-size rolling sum.

### 180. Consecutive Numbers

Introduced LAG(), LEAD() and neighboring-record analysis.

The current problem uses related window mechanisms for time-series aggregation.

### 1193. Monthly Transactions I

Used time-based grouping and revenue aggregation.

The current problem first aggregates revenue by day and then computes an overlapping time interval.

### 1141. User Activity for the Past 30 Days I

Used inclusive date-range filtering.

The current problem dynamically defines an inclusive seven-day interval for every output date.

### 1164. Product Price at a Given Date

Introduced historical point-in-time queries.

The current problem calculates statistics over historical intervals rather than selecting one historical record.

### 1341. Movie Rating

Used date filtering before aggregation.

The current problem reinforces the importance of applying temporal filters at the correct query level.

### 1907. Count Salary Categories

Introduced complete-domain reporting and zero-count handling.

The missing-date extension uses a similar technique: generate a complete calendar and LEFT JOIN recorded facts.

## Key Takeaways

- Sliding windows analyze limited intervals of ordered data.
- The current day plus six preceding days gives seven days.
- DATE_SUB() calculates the window start.
- DATE_ADD() calculates the first eligible output date.
- BETWEEN includes both endpoints.
- Correlated subqueries reference outer query values.
- Non-correlated subqueries are logically independent.
- Multiple customer records can belong to the same date.
- Average customer spending differs from average daily revenue.
- Daily aggregation must precede row-based daily windows.
- SUM(amount) / 7 calculates average daily revenue.
- SUM() OVER() supports rolling aggregation.
- AVG() OVER() supports moving averages.
- ROWS defines positional window frames.
- RANGE defines value-based window frames.
- Missing dates can make ROWS and RANGE behave differently.
- ROW_NUMBER() identifies complete windows under continuous-date constraints.
- COUNT() OVER() can verify window cardinality.
- Window calculations must precede filtering of incomplete windows.
- Named windows allow reusable frame definitions.
- Prefix sums provide another technique for interval sums.
- Direct date-range predicates may support indexed access.
- The leftmost-prefix principle affects composite index usage.
- Correlated subqueries do not necessarily imply quadratic execution.
- Daily summary tables can improve reporting performance.
- Incremental aggregation requires consistency and idempotency.
- Historical corrections affect a bounded set of rolling windows.
- Calendar tables support missing-date and business-day reporting.
- Event time differs from processing time.
- Moving averages smooth short-term fluctuations but do not directly measure percentage growth.

## References

- [LeetCode Problem](https://leetcode.com/problems/restaurant-growth/)
- [MySQL Date and Time Functions](https://dev.mysql.com/doc/refman/8.4/en/date-and-time-functions.html)
- [MySQL Window Function Frames](https://dev.mysql.com/doc/refman/8.4/en/window-functions-frames.html)
- [MySQL Aggregate Functions](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html)
