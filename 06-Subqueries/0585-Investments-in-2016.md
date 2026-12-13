# 585. Investments in 2016

## Problem Link

[LeetCode - Investments in 2016](https://leetcode.com/problems/investments-in-2016/)

**Difficulty:** Medium

**SQL Concepts:** Subqueries, IN, Tuple Comparison, Row Constructors, GROUP BY, HAVING, COUNT(), SUM(), ROUND(), Conditional Filtering, Composite Attributes, Duplicate Detection, Correlated Subqueries, EXISTS, NOT EXISTS, Semi-Joins, Anti-Joins, CTEs, Window Functions, PARTITION BY, Floating-Point Precision, Composite Indexes, Query Optimization

## Problem Understanding

We are given the following table:

### Insurance

| Column   | Data Type |
|----------|-----------|
| pid      | int       |
| tiv_2015 | float     |
| tiv_2016 | float     |
| lat      | float     |
| lon      | float     |

- pid uniquely identifies a policy.
- tiv_2015 represents its 2015 investment value.
- tiv_2016 represents its 2016 investment value.
- lat and lon together identify the policyholder's city.
- Neither coordinate is NULL.

We need to calculate the sum of tiv_2016 for policies satisfying both conditions:

1. Their 2015 investment value occurs in multiple policies.
2. Their geographical coordinate pair occurs exactly once.

Round the final sum to two decimal places.

The required output column is tiv_2016.

## Intuition

The problem contains two independent conditions.

The first condition requires finding duplicate investment values.

The second condition requires finding unique geographical locations.

Instead of combining these requirements into one complicated grouping operation, solve them independently.

### Condition 1: Shared Investment Values

Consider the following investment values:

100, 100, 200, 200, 300

After grouping:

| tiv_2015 | Frequency |
|----------|-----------|
| 100      | 2         |
| 200      | 2         |
| 300      | 1         |

Only investment values appearing more than once qualify.

```sql
select tiv_2015
from Insurance
group by tiv_2015
having count(*) > 1;
```

Result:

100, 200

Every policy having one of these investment values satisfies the first condition.

### Condition 2: Unique Geographical Locations

A geographical location is represented by two coordinates:

(lat, lon)

Neither coordinate independently identifies the complete location.

Consider:

| lat | lon |
|-----|-----|
| 10  | 20  |
| 10  | 30  |
| 10  | 30  |
| 40  | 20  |

Although latitude 10 appears multiple times, location (10, 20) appears only once.

Similarly, although longitude 20 appears multiple times, location (40, 20) appears only once.

Therefore, group by both coordinates:

```sql
select lat, lon
from Insurance
group by lat, lon
having count(*) = 1;
```

Result:

(10, 20), (40, 20)

### Combining Both Conditions

A policy qualifies only if:

- Its tiv_2015 belongs to the shared investment values.
- Its complete location belongs to the unique location pairs.

Use AND to combine both membership conditions.

Finally, calculate:

```sql
round(sum(tiv_2016), 2)
```

## Observations

- Every policy is uniquely identified by pid.
- Multiple policies may have the same tiv_2015.
- Multiple policies may have the same geographical location.
- The investment condition requires a frequency greater than one.
- The location condition requires a frequency equal to one.
- Location uniqueness depends on both lat and lon.
- Identical latitude alone does not imply identical location.
- Identical longitude alone does not imply identical location.
- Both conditions must hold simultaneously.
- AND is required instead of OR.
- The two frequency calculations must consider the entire original table.
- Filtering one condition before calculating the other can change the result.
- The first subquery returns a single-column collection.
- The second subquery returns a two-column collection.
- Both subqueries are non-correlated.
- Tuple comparison allows multi-column membership testing.
- GROUP BY creates groups based on the specified attributes.
- HAVING filters groups based on their frequencies.
- COUNT(*) counts policy records.
- COUNT(DISTINCT pid) is unnecessary because pid is unique.
- SUM() calculates the total investment value, not the number of policies.
- ROUND() must be applied to the final sum.
- Window functions can calculate frequencies without collapsing policy records.
- No ORDER BY is required because the final result is one aggregate row.

## Approach

1. Access the Insurance table.
2. Group all policies by tiv_2015.
3. Identify investment values occurring more than once.
4. Group all policies by lat and lon together.
5. Identify geographical coordinate pairs occurring exactly once.
6. Filter the original policies using both subquery results.
7. Sum tiv_2016 for the qualifying policies.
8. Round the final sum to two decimal places.
9. Return the result using the alias tiv_2016.

## Dry Run

### Custom Example: Insurance

| pid | tiv_2015 | tiv_2016 | lat | lon |
|-----|----------|----------|-----|-----|
| 1   | 100      | 12.25    | 10  | 20  |
| 2   | 100      | 20.00    | 10  | 30  |
| 3   | 200      | 30.00    | 10  | 30  |
| 4   | 200      | 32.75    | 40  | 20  |
| 5   | 300      | 99.00    | 50  | 60  |

This example covers:

- Duplicate investment values.
- Duplicate geographical locations.
- Unique investment values.
- Shared individual coordinates.
- Policies that satisfy only one condition.

### Step 1: Group by tiv_2015

```sql
select tiv_2015, count(*) as frequency
from Insurance
group by tiv_2015;
```

Intermediate result:

| tiv_2015 | frequency |
|----------|-----------|
| 100      | 2         |
| 200      | 2         |
| 300      | 1         |

### Step 2: Apply HAVING COUNT(*) > 1

```sql
select tiv_2015
from Insurance
group by tiv_2015
having count(*) > 1;
```

Result:

| tiv_2015 |
|----------|
| 100      |
| 200      |

The first condition is satisfied by policies:

1, 2, 3 and 4.

Policy 5 is excluded because its investment value is unique.

### Step 3: Group by lat and lon

```sql
select lat, lon, count(*) as frequency
from Insurance
group by lat, lon;
```

Intermediate result:

| lat | lon | frequency |
|-----|-----|-----------|
| 10  | 20  | 1         |
| 10  | 30  | 2         |
| 40  | 20  | 1         |
| 50  | 60  | 1         |

Location (10, 30) is shared by policies 2 and 3.

All other complete coordinate pairs are unique.

### Step 4: Apply HAVING COUNT(*) = 1

```sql
select lat, lon
from Insurance
group by lat, lon
having count(*) = 1;
```

Result:

| lat | lon |
|-----|-----|
| 10  | 20  |
| 40  | 20  |
| 50  | 60  |

The second condition is satisfied by policies:

1, 4 and 5.

### Step 5: Apply Both Conditions

```sql
where tiv_2015 in (...)
and (lat, lon) in (...)
```

| pid | Investment Shared? | Location Unique? | Include? |
|-----|--------------------|------------------|----------|
| 1   | Yes                | Yes              | Yes      |
| 2   | Yes                | No               | No       |
| 3   | Yes                | No               | No       |
| 4   | Yes                | Yes              | Yes      |
| 5   | No                 | Yes              | No       |

Only policies 1 and 4 qualify.

### Step 6: Calculate SUM(tiv_2016)

| pid | tiv_2016 |
|-----|----------|
| 1   | 12.25    |
| 4   | 32.75    |

Total:

12.25 + 32.75 = 45.00

### Step 7: Apply ROUND()

```sql
round(sum(tiv_2016), 2)
```

### Final Output

| tiv_2016 |
|----------|
| 45.00    |

## Original SQL Solution

```sql
# Write your MySQL query statement below

-- Calculate the final investment sum
select round(sum(tiv_2016),2) as tiv_2016
from insurance

-- Identify investment values shared by multiple policies
where tiv_2015 in (
    select tiv_2015
    from insurance
    group by tiv_2015
    having count(*) >1
)

-- Identify complete geographical locations occurring once
and (lat, lon) in (
    select lat, lon
    from insurance
    group by lat, lon
    having count(*) =1
)
```

The original SQL logic has been preserved.

No logical correction is required.

The official table name is Insurance. Using its exact capitalization is preferable on case-sensitive MySQL installations.

## Important Concept 1: Single-Column Subquery

The first subquery returns one column containing multiple possible values.

```sql
select tiv_2015
from Insurance
group by tiv_2015
having count(*) > 1;
```

It produces a collection of qualifying investment values.

The outer IN condition checks whether the current policy's investment belongs to that collection.

Example:

```sql
100 in (100, 200)
```

Result: TRUE

```sql
300 in (100, 200)
```

Result: FALSE

The query is non-correlated because the inner query does not reference the current outer policy.

## Important Concept 2: Multi-Column Subqueries

The second subquery returns two columns.

```sql
select lat, lon
from Insurance
group by lat, lon
having count(*) = 1;
```

The outer comparison must also contain two values:

```sql
(lat, lon) in (...)
```

The number of values in the outer tuple must match the number of columns returned by the subquery.

Corresponding positions must represent compatible attributes.

## Important Concept 3: Tuple Comparison

A tuple represents an ordered collection of values.

For example:

(10, 20)

SQL can compare complete tuples.

```sql
select (10, 20) = (10, 20);
```

Result: 1

```sql
select (10, 20) = (10, 30);
```

Result: 0

For non-NULL coordinate values:

```sql
(lat, lon) = (10, 20)
```

is logically equivalent to:

```sql
lat = 10 and lon = 20
```

The values are compared position by position.

### Tuple Membership

```sql
select (10, 20) in (
    (10, 20),
    (40, 20),
    (50, 60)
);
```

Result: 1

Tuple comparison is particularly useful for:

- Composite keys.
- Multi-column relationships.
- Geographical coordinates.
- Product and date combinations.
- Customer and transaction pairs.
- Multi-attribute membership conditions.

## Important Concept 4: Why Independent IN Conditions Fail

Consider these valid coordinate pairs:

(10, 20)

(30, 40)

Now consider the candidate location:

(10, 40)

If we independently test latitude and longitude:

```sql
lat in (10, 30)
and lon in (20, 40)
```

Both conditions are TRUE.

However, (10, 40) is not one of the original valid pairs.

Independent membership checks lose the relationship between attributes.

The correct comparison is:

```sql
(lat, lon) in (
    (10, 20),
    (30, 40)
)
```

Result: FALSE

This is why the original tuple comparison is important.

## Important Concept 5: Multi-Column GROUP BY

Grouping by one column:

```sql
group by lat
```

collects all records having the same latitude.

Grouping by two columns:

```sql
group by lat, lon
```

collects records having the same complete coordinate pair.

Consider:

| lat | lon |
|-----|-----|
| 10  | 20  |
| 10  | 30  |
| 10  | 40  |

Grouping by latitude produces one group containing three records.

Grouping by latitude and longitude produces three groups containing one record each.

The grouping granularity must match the business definition of the entity being analyzed.

## Important Concept 6: Duplicate Detection

To identify values appearing more than once:

```sql
select column_name
from TableName
group by column_name
having count(*) > 1;
```

This pattern is useful for:

- Duplicate email addresses.
- Repeated transaction references.
- Shared investment values.
- Duplicate product identifiers.
- Repeated data attributes.

To identify values appearing exactly once:

```sql
select column_name
from TableName
group by column_name
having count(*) = 1;
```

The current problem combines both patterns.

## Important Concept 7: WHERE vs HAVING

WHERE filters individual records before grouping.

HAVING filters groups after aggregate calculations.

The condition:

```sql
count(*) > 1
```

requires grouping information.

Therefore, it belongs inside HAVING.

The outer query uses WHERE because it filters individual policies according to the already calculated group-level results.

## Important Concept 8: Independent Aggregation Populations

Both frequency calculations must use the complete Insurance table.

Consider:

| pid | tiv_2015 | lat | lon |
|-----|----------|-----|-----|
| 1   | 100      | 10  | 20  |
| 2   | 100      | 30  | 40  |
| 3   | 200      | 30  | 40  |

Policy 1 qualifies.

Policy 2 shares its investment value with policy 1 but has a duplicate location.

Policy 3 has a unique investment value and a duplicate location.

Suppose we remove policies 2 and 3 first because their locations are not unique.

Only policy 1 remains.

If we now calculate investment frequencies over the filtered table, tiv_2015 = 100 appears once.

Policy 1 would incorrectly be excluded.

Similarly, filtering unique investments before evaluating geographical frequencies could make shared locations appear unique.

Both group-level conditions must be calculated from the original population.

This is a fundamental rule in analytical SQL.

## Important Concept 9: Set Intersection

Define:

A = Policies with shared 2015 investment values.

B = Policies with unique geographical locations.

The required policies belong to:

A intersect B

In the custom dry run:

A = {1, 2, 3, 4}

B = {1, 4, 5}

Intersection:

A intersect B = {1, 4}

SQL implements this using:

```sql
where condition_1
and condition_2
```

Using OR would calculate the union of the two qualifying populations rather than their intersection.

## Important Concept 10: COUNT(*) vs COUNT(DISTINCT)

COUNT(*) counts every record in a group.

COUNT(DISTINCT column) counts the distinct non-NULL values of that column.

Inside a group defined by tiv_2015:

```sql
count(distinct tiv_2015)
```

returns one for every group having a non-NULL investment value.

It does not detect how many policies share that value.

The correct expression is:

```sql
count(*)
```

COUNT(DISTINCT pid) would also give the correct policy frequency because pid is unique, but the DISTINCT operation is unnecessary.

## Important Concept 11: ROUND() After SUM()

The original query uses:

```sql
round(sum(tiv_2016), 2)
```

This first calculates the complete sum and then rounds it.

Compare the following decimal values:

10.004, 10.004

Rounding each value first:

10.00 + 10.00 = 20.00

Summing before rounding:

10.004 + 10.004 = 20.008

Rounded result:

20.01

Rounding individual records before aggregation can change the final result.

Follow the requested calculation order.

## Alternative Approach 1: Window Functions

```sql
with policy_details as (
    select pid,
           tiv_2015,
           tiv_2016,
           lat,
           lon,

           -- Count policies sharing the investment value
           count(*) over (
               partition by tiv_2015
           ) as investment_count,

           -- Count policies sharing the complete location
           count(*) over (
               partition by lat, lon
           ) as location_count

    from Insurance
)
select round(sum(tiv_2016), 2) as tiv_2016
from policy_details
where investment_count > 1
and location_count = 1
and tiv_2015 is not null;
```

The explicit non-NULL investment check preserves the original IN semantics if nullable investment values are permitted.

### Intermediate Result

| pid | tiv_2015 | tiv_2016 | Investment Count | Location Count |
|-----|----------|----------|------------------|----------------|
| 1   | 100      | 12.25    | 2                | 1              |
| 2   | 100      | 20.00    | 2                | 2              |
| 3   | 200      | 30.00    | 2                | 2              |
| 4   | 200      | 32.75    | 2                | 1              |
| 5   | 300      | 99.00    | 1                | 1              |

After filtering:

| pid | tiv_2016 |
|-----|----------|
| 1   | 12.25    |
| 4   | 32.75    |

Final result:

45.00

### Advantages

- Preserves individual policy records.
- Calculates both frequencies explicitly.
- Makes intermediate statistics easy to inspect.
- Avoids separate membership subqueries.

However, different window partitions may require separate sorting or buffering operations.

Window functions are not automatically faster than the original solution.

## Important Concept 12: GROUP BY vs PARTITION BY

### GROUP BY

```sql
select tiv_2015, count(*)
from Insurance
group by tiv_2015;
```

Produces one row per distinct investment value.

### PARTITION BY

```sql
select pid,
       tiv_2015,
       count(*) over (
           partition by tiv_2015
       ) as frequency
from Insurance;
```

Preserves individual policy rows and attaches the corresponding group frequency.

| Feature | GROUP BY | Window PARTITION BY |
|---------|----------|---------------------|
| Preserves individual rows | No | Yes |
| Produces group summaries | Yes | Yes |
| Can retain pid directly | Not without suitable grouping | Yes |
| Uses OVER() | No | Yes |
| Suitable for final aggregation | Yes | Requires appropriate outer query |

The original problem can be solved using either model.

## Alternative Approach 2: CTEs and INNER JOIN

```sql
with shared_investments as (
    select tiv_2015
    from Insurance
    group by tiv_2015
    having count(*) > 1
),
unique_locations as (
    select lat, lon
    from Insurance
    group by lat, lon
    having count(*) = 1
)
select round(sum(i.tiv_2016), 2) as tiv_2016
from Insurance i

join shared_investments s
on i.tiv_2015 = s.tiv_2015

join unique_locations l
on i.lat = l.lat
and i.lon = l.lon;
```

### Intuition

Create two intermediate relations containing the qualifying investment values and qualifying locations.

Join the original Insurance table with both relations.

Only policies matching both conditions survive.

### Why Does This Not Duplicate Policies?

The first CTE produces at most one record for each tiv_2015.

The second CTE produces at most one record for each coordinate pair.

Therefore, a policy has at most one match in each relation.

Without this uniqueness guarantee, joins could multiply records and incorrectly inflate SUM(tiv_2016).

## Alternative Approach 3: EXISTS and NOT EXISTS

```sql
select round(sum(i.tiv_2016), 2) as tiv_2016
from Insurance i

-- At least one other policy shares the investment value
where exists (
    select 1
    from Insurance j
    where j.tiv_2015 = i.tiv_2015
    and j.pid <> i.pid
)

-- No other policy shares the geographical location
and not exists (
    select 1
    from Insurance k
    where k.lat = i.lat
    and k.lon = i.lon
    and k.pid <> i.pid
);
```

### Intuition

The problem can also be expressed using existential conditions.

The first condition asks:

Does another policy have the same investment?

The second condition asks:

Does no other policy have the same location?

EXISTS implements the first condition.

NOT EXISTS implements the second condition.

### Why Is pid <> i.pid Necessary?

Without this condition, every policy would match itself.

The first EXISTS would always find a matching policy for a non-NULL investment.

The second NOT EXISTS would always fail because each policy shares its own location.

Excluding the current policy is essential.

### Advantages

- Directly expresses the business rules.
- Does not require GROUP BY.
- Demonstrates correlated subqueries.
- May benefit from indexed existence checks.

## Alternative Approach 4: Correlated COUNT()

```sql
select round(sum(i.tiv_2016), 2) as tiv_2016
from Insurance i
where (
    select count(*)
    from Insurance j
    where j.tiv_2015 = i.tiv_2015
) > 1

and (
    select count(*)
    from Insurance k
    where k.lat = i.lat
    and k.lon = i.lon
) = 1;
```

For each policy, count:

1. Every policy with the same investment value.
2. Every policy with the same location.

The current policy is intentionally included in both counts.

Therefore, the first count must exceed one and the second count must equal one.

This approach is logically correct but may repeat frequency calculations for policies sharing the same attributes.

The original grouped subqueries calculate those frequencies at the group level instead.

## Alternative Approach 5: IN and NOT IN

```sql
select round(sum(tiv_2016), 2) as tiv_2016
from Insurance
where tiv_2015 in (
    select tiv_2015
    from Insurance
    group by tiv_2015
    having count(*) > 1
)

and (lat, lon) not in (
    select lat, lon
    from Insurance
    group by lat, lon
    having count(*) > 1
);
```

Instead of retrieving locations that appear exactly once, exclude locations appearing multiple times.

Because every outer location exists in the original table and both coordinates are guaranteed non-NULL, the two formulations are equivalent.

In a general nullable schema, NOT IN requires additional care because NULL values can produce UNKNOWN comparison results.

## Comparison of Approaches

| Approach | Main Advantage | Limitation |
|----------|----------------|------------|
| Original IN subqueries | Concise and correct | Multiple logical table references |
| Window functions | Preserves policy-level detail | Multiple window partitions |
| CTEs and joins | Explicit intermediate relations | Additional join operations |
| EXISTS and NOT EXISTS | Direct business-rule expression | Depends on lookup optimization |
| Correlated COUNT | Straightforward frequency checks | May repeat calculations |
| IN and NOT IN | Excludes duplicate locations | General NULL-related caveats |

The original solution is already a strong approach.

Window functions and EXISTS are especially useful alternatives for interviews.

## Common Incorrect Approaches

### 1. Grouping by Latitude Alone

```sql
group by lat
having count(*) = 1
```

Policies with identical latitude but different longitude would incorrectly be treated as sharing a location.

### 2. Grouping by Longitude Alone

```sql
group by lon
having count(*) = 1
```

This has the same problem.

Use the complete coordinate pair.

### 3. Checking Coordinates Independently

```sql
where lat in (...)
and lon in (...)
```

This may construct invalid combinations from separately qualifying coordinates.

Use tuple comparison.

### 4. Using OR Instead of AND

```sql
where tiv_2015 in (...)
or (lat, lon) in (...)
```

This includes policies satisfying only one condition.

Both conditions are mandatory.

### 5. Using HAVING COUNT(*) = 2

The investment value can appear two, three or more times.

Use:

```sql
having count(*) > 1
```

### 6. Grouping by All Attributes Together

```sql
group by tiv_2015, lat, lon
```

This calculates the frequency of the complete three-attribute combination.

It does not independently calculate investment frequency and location frequency.

### 7. Using DISTINCT Before Counting

```sql
select distinct tiv_2015
from Insurance;
```

DISTINCT removes the frequency information needed to identify shared investment values.

### 8. Filtering Before Calculating Frequencies

Calculating investment frequencies only among policies with unique locations changes the reference population.

Both frequencies must be derived from the original table.

### 9. Using SUM(DISTINCT tiv_2016)

Different qualifying policies may have the same 2016 investment amount.

SUM(DISTINCT tiv_2016) would count that amount only once.

Every qualifying policy must contribute independently.

### 10. Forgetting to Exclude the Current Policy

In an EXISTS or NOT EXISTS approach, the current policy must not count as another policy.

Use:

```sql
j.pid <> i.pid
```

### 11. Concatenating Coordinates Without Safe Encoding

```sql
concat(lat, lon)
```

For example:

(1, 23) becomes "123".

(12, 3) also becomes "123".

These are different locations but produce identical strings.

Tuple comparison or multi-column grouping is safer.

### 12. Rounding Before Aggregation

```sql
sum(round(tiv_2016, 2))
```

This can produce a different result from rounding the final sum.

### 13. Summing tiv_2015 Instead of tiv_2016

The 2015 investment is used for qualification.

The 2016 investment is used for the final aggregation.

Do not confuse the filtering attribute with the measured attribute.

## Logical Query Execution Order

### First Subquery

1. FROM: Access Insurance.
2. GROUP BY: Group by tiv_2015.
3. COUNT(): Calculate investment frequencies.
4. HAVING: Retain frequencies greater than one.
5. SELECT: Return qualifying investment values.

### Second Subquery

1. FROM: Access Insurance.
2. GROUP BY: Group by lat and lon.
3. COUNT(): Calculate location frequencies.
4. HAVING: Retain frequencies equal to one.
5. SELECT: Return qualifying coordinate pairs.

### Outer Query

1. FROM: Access Insurance.
2. WHERE: Apply both membership conditions.
3. SUM(): Aggregate qualifying 2016 investments.
4. ROUND(): Round the final sum.
5. SELECT: Return the result.

This describes the logical calculation.

The actual physical execution plan may use different operation ordering, materialization or join transformations.

## Mathematical Proof of Correctness

Let P be the complete set of policies.

For every investment value x, define:

F(x) = Number of policies having tiv_2015 = x.

For every coordinate pair (a, b), define:

G(a, b) = Number of policies having location (a, b).

A policy p qualifies if:

F(p.tiv_2015) > 1

and:

G(p.lat, p.lon) = 1

### Step 1: Correctness of the Investment Subquery

Grouping by tiv_2015 produces one group for each investment value.

COUNT(*) calculates F(x).

HAVING COUNT(*) > 1 retains exactly the investment values shared by multiple policies.

Therefore, the first IN condition is true precisely for policies satisfying the investment requirement.

### Step 2: Correctness of the Location Subquery

Grouping by lat and lon creates one group per complete location.

COUNT(*) calculates G(a, b).

HAVING COUNT(*) = 1 retains exactly the locations appearing once.

Tuple membership ensures the outer policy matches an entire coordinate pair.

Therefore, the second condition is true precisely for policies satisfying the location requirement.

### Step 3: Correctness of AND

The outer WHERE condition retains only policies satisfying both independent predicates.

Thus, it returns exactly the required policy population.

### Step 4: Correctness of Aggregation

SUM(tiv_2016) adds the investment values of the qualifying policies.

ROUND(..., 2) produces the required numerical precision.

Therefore, the original solution satisfies the problem requirements.

## Complexity Analysis

Let:

- N = Number of insurance policies.
- I = Number of distinct investment values.
- L = Number of distinct location pairs.

We have:

I <= N

L <= N

### Original Approach

Under an efficient hash-based aggregation strategy:

First subquery:

O(N) expected grouping work.

Second subquery:

O(N) expected grouping work.

Outer filtering:

O(N) expected membership-checking work when qualifying values are stored in efficient lookup structures.

Final aggregation:

O(N) in the worst case.

Possible overall expected processing:

O(N)

Auxiliary group storage:

O(I + L)

Worst-case group storage:

O(N)

However, SQL engines may use sorting, indexed lookups or materialized intermediate results instead of hash aggregation.

Sort-based grouping can introduce O(N log N) processing.

### Window-Function Approach

The query calculates two independent partitions:

- PARTITION BY tiv_2015
- PARTITION BY lat, lon

If both require sorting, possible processing cost is:

O(N log N)

The frequency calculations themselves can be performed using efficient grouped processing.

Additional buffering or materialization may be required.

### Correlated Subquery Approach

Under a naive execution strategy, each policy may cause repeated scans of all policies.

Possible worst-case processing:

O(N²)

Suitable indexes and optimizer transformations can substantially reduce this cost.

### Important Clarification

These complexity estimates describe possible execution models.

Actual SQL performance depends on:

- Index availability.
- Grouping algorithms.
- Data distribution.
- Number of distinct values.
- Subquery materialization.
- Semi-join and anti-join transformations.
- Sorting and memory requirements.
- Database optimizer decisions.

Do not automatically classify a query containing subqueries as quadratic.

## Performance Considerations

### 1. Index on Investment Value

```sql
create index idx_insurance_tiv2015
on Insurance(tiv_2015);
```

This may support:

- Investment-value grouping.
- Equality-based investment lookups.
- Correlated EXISTS checks.

### 2. Composite Location Index

```sql
create index idx_insurance_location
on Insurance(lat, lon);
```

This may support:

- Multi-column location grouping.
- Complete coordinate lookups.
- NOT EXISTS checks for duplicate locations.

### 3. Composite vs Separate Indexes

Separate indexes on lat and lon do not necessarily provide the same access characteristics as an index on the complete pair.

A composite index on:

(lat, lon)

is naturally aligned with queries using both coordinates together.

### 4. Leftmost Prefix Principle

The composite index:

(lat, lon)

can generally support latitude-based lookups and complete location lookups.

It is less directly aligned with longitude-only lookups.

### 5. Avoid String-Based Location Identifiers

Using CONCAT() to construct a location key can introduce:

- Unnecessary string conversion.
- Ambiguous encodings.
- Formatting inconsistencies.
- Reduced opportunities for ordinary index access.

Use native multi-column comparisons.

### 6. Avoid Unnecessary DISTINCT

Both grouped subqueries already produce one row per grouping key.

Additional DISTINCT operations are unnecessary.

### 7. Inspect the Execution Plan

```sql
explain
select round(sum(tiv_2016), 2) as tiv_2016
from Insurance
where tiv_2015 in (
    select tiv_2015
    from Insurance
    group by tiv_2015
    having count(*) > 1
)
and (lat, lon) in (
    select lat, lon
    from Insurance
    group by lat, lon
    having count(*) = 1
);
```

EXPLAIN can help inspect:

- Table scans.
- Index access.
- Grouping operations.
- Materialized subqueries.
- Estimated row counts.
- Temporary tables.
- Filtering strategies.

EXPLAIN ANALYZE, where supported, provides actual execution statistics.

No additional schema changes are required for the LeetCode solution.

## Important DBMS Concept: Floating-Point Precision

The original schema uses FLOAT for investment values and coordinates.

FLOAT stores approximate numerical values.

Certain decimal fractions cannot be represented exactly in binary floating-point format.

For example, calculations involving 0.1 and 0.2 may not produce an exact binary representation of 0.3.

This becomes important in production when performing:

- Equality comparisons.
- Grouping.
- Financial aggregation.
- Coordinate deduplication.
- Hash-based lookup.

The LeetCode solution should use the provided schema and comparison rules.

However, a production financial database would generally prefer an appropriate DECIMAL type for monetary values.

Example:

```sql
tiv_2016 decimal(18, 2)
```

For geographical locations, the appropriate data representation depends on whether the system requires:

- Exact stored-coordinate matching.
- Standardized city identity.
- Geographic distance calculations.
- Spatial indexing.
- Coordinate normalization.

These are different business requirements.

## Important Concept: DECIMAL vs FLOAT

| Feature | DECIMAL | FLOAT |
|---------|---------|-------|
| Representation | Exact fixed-point decimal | Approximate floating point |
| Monetary calculations | Generally preferable | Precision caveats |
| Equality comparison | Exact stored decimal values | Approximate representation |
| Typical applications | Prices, balances, payments | Scientific measurements |
| Precision | Explicitly defined | Limited significant precision |

For monetary values, DECIMAL helps avoid unexpected approximation errors.

For geographic coordinates, fixed precision can support exact normalized-coordinate comparisons.

Neither representation independently determines whether two nearby points belong to the same city.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Investment appears twice and location is unique | Include |
| Investment appears three or more times and location is unique | Include |
| Investment is unique and location is unique | Exclude |
| Investment is shared and location is duplicated | Exclude |
| Both conditions fail | Exclude |
| Same latitude but different longitude | Treat as different locations |
| Same longitude but different latitude | Treat as different locations |
| Identical coordinate pairs | Exclude every policy at that location |
| Qualifying policies have identical tiv_2016 | Sum every policy |
| Every investment value is unique | No qualifying policies |
| Every geographical location is duplicated | No qualifying policies |
| All policies satisfy both conditions | Sum all tiv_2016 values |
| NULL coordinates | Prohibited by original problem |
| No qualifying rows | SUM() returns NULL |
| Empty input | SUM() returns NULL |

If a modified requirement demands zero when no policies qualify, use:

```sql
coalesce(round(sum(tiv_2016), 2), 0)
```

The original problem does not explicitly require replacing an empty aggregate with zero.

## Connection With DSA and Competitive Programming

The underlying algorithm uses frequency maps.

We need two independent maps:

1. Investment value -> Frequency.
2. Coordinate pair -> Frequency.

After building both maps, examine every policy.

Include its 2016 investment only when:

InvestmentFrequency > 1

and:

LocationFrequency = 1

This is closely related to:

- Hash maps.
- Frequency counting.
- Composite keys.
- Pairs.
- Multi-condition filtering.
- Set intersection.

## C++ Equivalent

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Policy {
    int pid;
    long long investment2015;
    long long investment2016;
    long long lat;
    long long lon;
};

long long qualifyingInvestments(
    const vector<Policy>& policies
) {
    // Count occurrences of each investment value
    unordered_map<long long, int> investmentFrequency;

    // Count occurrences of complete coordinate pairs
    map<pair<long long, long long>, int> locationFrequency;

    for (const auto& p : policies) {

        investmentFrequency[p.investment2015]++;

        locationFrequency[{p.lat, p.lon}]++;
    }

    long long total = 0;

    for (const auto& p : policies) {

        bool sharedInvestment =
            investmentFrequency[p.investment2015] > 1;

        bool uniqueLocation =
            locationFrequency[{p.lat, p.lon}] == 1;

        if (sharedInvestment && uniqueLocation) {
            total += p.investment2016;
        }
    }

    return total;
}
```

### Representation Assumptions

This illustrative C++ implementation assumes that monetary values have already been converted to integer minor units, such as cents.

Coordinates are also assumed to be normalized into a suitable fixed-point integer representation.

The function returns the total in monetary minor units.

For example:

4500 cents = 45.00

This avoids using approximate floating-point values as map keys.

It is a conceptual DSA implementation, not an exact reproduction of the LeetCode FLOAT storage model.

### Complexity

Investment hash-map operations:

Expected O(N)

Ordered location-map operations:

O(N log N)

Total Time Complexity:

O(N log N)

Auxiliary Space Complexity:

O(N)

Using a suitable hash function for coordinate pairs could reduce the expected processing complexity to O(N).

## SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| GROUP BY tiv_2015 | Investment frequency map |
| GROUP BY lat, lon | Map keyed by coordinate pair |
| COUNT(*) | Counter increment |
| HAVING COUNT(*) > 1 | Frequency greater than one |
| HAVING COUNT(*) = 1 | Frequency equal to one |
| IN | Membership test |
| Tuple comparison | Pair comparison |
| AND | Logical intersection |
| SUM(tiv_2016) | Running accumulator |
| ROUND() | Numerical rounding |
| Primary key | Unique policy identifier |

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

Independent frequency aggregation followed by multi-condition filtering.

### 2. Why do we need two separate subqueries?

Investment frequency and geographical frequency depend on different grouping keys.

Combining them into one grouping changes the meaning of the counts.

### 3. Why use GROUP BY tiv_2015?

To calculate how many policies share each investment value.

### 4. Why use HAVING COUNT(*) > 1?

The investment value must appear in at least two policies.

### 5. Why group by both lat and lon?

A geographical location is represented by the complete coordinate pair.

### 6. Why use HAVING COUNT(*) = 1?

Only locations appearing exactly once qualify.

### 7. What is tuple comparison?

Comparing multiple ordered attribute values as one collection.

For example:

```sql
(lat, lon) = (10, 20)
```

### 8. Can we use two separate IN conditions for latitude and longitude?

Not generally.

Separate membership checks can match combinations that never appeared together.

### 9. Are the original subqueries correlated?

No.

Neither inner query references the current outer policy.

### 10. Why use AND instead of OR?

Every qualifying policy must satisfy both conditions.

AND implements the intersection of the two qualifying populations.

### 11. Why use COUNT(*) instead of COUNT(DISTINCT tiv_2015)?

Within each investment group, there is only one distinct non-NULL investment value.

COUNT(*) measures the number of policies in that group.

### 12. Can we use COUNT(pid)?

Yes.

pid is a non-NULL primary key, so COUNT(pid) and COUNT(*) produce the same group frequencies.

### 13. Is DISTINCT required in the outer query?

No.

Each policy is already uniquely identified.

The IN predicates do not multiply outer rows.

### 14. Why not use SUM(DISTINCT tiv_2016)?

Different qualifying policies may have identical investment amounts.

Every qualifying policy must contribute.

### 15. Why use ROUND() after SUM()?

Rounding individual values first can change the final aggregate.

### 16. Can we solve this without GROUP BY?

Yes.

Use correlated EXISTS and NOT EXISTS or window functions.

### 17. Why exclude the current policy inside EXISTS?

The first requirement concerns another policy with the same investment value.

Matching the policy to itself does not satisfy that requirement.

### 18. Why exclude the current policy inside NOT EXISTS?

Every policy shares its own location.

The second requirement concerns whether any other policy shares that location.

### 19. What is a semi-join?

An operation that returns outer records having at least one matching inner record without multiplying the outer records by the number of matches.

The IN conditions express membership-based semi-join behavior.

### 20. What is an anti-join?

An operation that returns outer records without a matching inner record.

The NOT EXISTS alternative uses anti-join logic to identify unique locations.

### 21. How can window functions solve the problem?

Calculate:

```sql
count(*) over (partition by tiv_2015)
```

and:

```sql
count(*) over (partition by lat, lon)
```

Then filter the calculated frequencies in an outer query.

### 22. Why not filter directly using a window function in WHERE?

MySQL evaluates WHERE before window-function results are available.

Use a CTE or derived table.

### 23. Does PARTITION BY collapse rows?

No.

Window functions preserve the input records while attaching calculated values.

GROUP BY generally reduces rows into aggregate groups.

### 24. Can GROUP BY and PARTITION BY produce different output cardinalities?

Yes.

GROUP BY returns one row per group.

A window function returns one calculated value per input row.

### 25. Can we filter unique locations first and then calculate shared investments?

Not if the investment requirement must consider every original policy.

Filtering first can change investment frequencies and produce incorrect results.

### 26. What is a composite attribute?

An attribute or business identifier represented by multiple component values.

A geographical location can be modeled using latitude and longitude together.

The pair does not become a primary key merely because it is a composite attribute.

### 27. Why is CONCAT(lat, lon) risky?

Different pairs can produce the same string when boundaries are ambiguous.

Native tuple comparison preserves the individual components.

### 28. What happens when no policies qualify?

The ungrouped SUM() returns NULL.

Use COALESCE() only if the required output policy specifies zero.

### 29. What is the difference between FLOAT and DECIMAL?

FLOAT is approximate.

DECIMAL stores exact fixed-point decimal values.

DECIMAL is generally preferable for monetary calculations requiring exact decimal precision.

### 30. Which indexes may help the query?

An index on tiv_2015 and a composite index on (lat, lon).

Their actual usefulness depends on execution plans and data distribution.

### 31. How would you find all duplicate geographical locations?

```sql
select lat,
       lon,
       count(*) as policy_count
from Insurance
group by lat, lon
having count(*) > 1;
```

### 32. How would you find every unique investment value?

```sql
select tiv_2015
from Insurance
group by tiv_2015
having count(*) = 1;
```

### 33. How would you return qualifying policy IDs instead of the total?

```sql
select pid, tiv_2016
from Insurance
where tiv_2015 in (
    select tiv_2015
    from Insurance
    group by tiv_2015
    having count(*) > 1
)
and (lat, lon) in (
    select lat, lon
    from Insurance
    group by lat, lon
    having count(*) = 1
);
```

### 34. How would you count qualifying policies?

Replace the final SUM() with COUNT(*) while retaining both filtering conditions.

### 35. How would you calculate the average qualifying investment?

Replace SUM(tiv_2016) with AVG(tiv_2016).

Keep the same eligibility conditions.

### 36. How would you find investments shared by at least five policies?

```sql
select tiv_2015
from Insurance
group by tiv_2015
having count(*) >= 5;
```

### 37. How would you identify policies with shared investments and shared locations?

Change the location condition to:

```sql
having count(*) > 1
```

Both conditions would then detect duplicate attributes.

### 38. Can tuple comparison be used with a composite primary key?

Yes.

For example:

```sql
where (product_id, change_date) in (
    select product_id, max(change_date)
    from Products
    group by product_id
)
```

This pattern was used in Product Price at a Given Date.

### 39. Is the window-function approach always faster?

No.

Different partitions can require sorting or buffering.

Grouped subqueries may be more efficient under suitable indexes and execution plans.

### 40. How would you optimize this for millions of insurance policies?

Possible strategies include:

- Maintain suitable investment and location indexes.
- Use normalized location identifiers.
- Compare grouped subqueries with window functions.
- Use precomputed investment and location frequencies for repeated reports.
- Aggregate monetary amounts using appropriate DECIMAL types.
- Reconcile derived statistics with authoritative policy records.
- Inspect actual execution plans.

## Advanced Extension: Display Every Policy's Eligibility

A reporting system may require an explanation of why each policy qualifies or fails.

```sql
with policy_details as (
    select *,
           count(*) over (
               partition by tiv_2015
           ) as investment_count,
           count(*) over (
               partition by lat, lon
           ) as location_count
    from Insurance
)
select pid,
       tiv_2015,
       tiv_2016,
       investment_count,
       location_count,
       case
           when tiv_2015 is null
               then 'Unknown Investment'

           when investment_count = 1
                and location_count > 1
               then 'Both Conditions Failed'

           when investment_count = 1
               then 'Unique Investment'

           when location_count > 1
               then 'Shared Location'

           else 'Eligible'
       end as eligibility_status
from policy_details
order by pid;
```

### Example Output

| pid | Investment Count | Location Count | Status |
|-----|------------------|----------------|--------|
| 1   | 2                | 1              | Eligible |
| 2   | 2                | 2              | Shared Location |
| 3   | 2                | 2              | Shared Location |
| 4   | 2                | 1              | Eligible |
| 5   | 1                | 1              | Unique Investment |

This is useful for debugging, auditing and explainable business-rule evaluation.

## Advanced Extension: Investment and Location Statistics

Suppose we need the number of policies satisfying each individual condition and both conditions together.

```sql
with policy_details as (
    select tiv_2015,
           tiv_2016,
           count(*) over (
               partition by tiv_2015
           ) as investment_count,
           count(*) over (
               partition by lat, lon
           ) as location_count
    from Insurance
)
select
    count(*) as total_policies,

    count(
        case
            when tiv_2015 is not null
                 and investment_count > 1
            then 1
        end
    ) as shared_investment_policies,

    count(
        case when location_count = 1 then 1 end
    ) as unique_location_policies,

    count(
        case
            when tiv_2015 is not null
                 and investment_count > 1
                 and location_count = 1
            then 1
        end
    ) as qualifying_policies,

    round(
        sum(
            case
                when tiv_2015 is not null
                     and investment_count > 1
                     and location_count = 1
                then tiv_2016
            end
        ),
        2
    ) as total_qualifying_investment

from policy_details;
```

This combines window functions with conditional aggregation.

It relates directly to the techniques used in Count Salary Categories.

## Production System Design: Insurance Policy Analytics

This section is a hypothetical production extension.

It is not part of the original LeetCode implementation.

### Requirements

An insurance analytics system may need to:

- Store policy information.
- Track investments across multiple years.
- Associate policies with standardized locations.
- Detect duplicate attributes.
- Generate portfolio statistics.
- Identify geographic concentration.
- Maintain historical investment records.
- Support reproducible analytical reports.

## Approach 1: Normalize Investment History

Instead of adding a separate column for every year:

tiv_2015

tiv_2016

tiv_2017

Store annual investment values in a separate relation.

```sql
create table PolicyInvestment (
    policy_id bigint not null,
    investment_year smallint not null,
    investment_value decimal(18, 2) not null,

    primary key (
        policy_id,
        investment_year
    )
);
```

Example:

| policy_id | investment_year | investment_value |
|-----------|-----------------|------------------|
| 1         | 2015            | 100.00           |
| 1         | 2016            | 12.25            |
| 2         | 2015            | 100.00           |
| 2         | 2016            | 20.00            |

This representation supports additional years without modifying the table structure.

A production schema would also declare appropriate foreign keys and business constraints.

## Approach 2: Normalize Geographical Locations

Instead of repeatedly storing the same city coordinates in policy records, maintain a location relation.

```sql
create table Location (
    location_id bigint primary key,
    city_name varchar(100) not null,
    latitude decimal(10, 7),
    longitude decimal(10, 7)
);
```

```sql
create table Policy (
    policy_id bigint primary key,
    location_id bigint not null,

    foreign key (location_id)
        references Location(location_id)
);
```

The policy references a standardized location identifier.

The location ID can represent the business definition of a city.

This avoids relying exclusively on approximate numerical coordinate equality for city identification.

In a production system, location identity may additionally depend on administrative boundaries, country, region or authoritative geocoding data.

## Approach 3: Entity Relationships

```mermaid
erDiagram
    Location ||--o{ Policy : contains
    Policy ||--o{ PolicyInvestment : records

    Location {
        bigint location_id PK
        varchar city_name
        decimal latitude
        decimal longitude
    }

    Policy {
        bigint policy_id PK
        bigint location_id FK
    }

    PolicyInvestment {
        bigint policy_id PK
        smallint investment_year PK
        decimal investment_value
    }
```

The investment history has a one-to-many relationship with Policy.

Location has a one-to-many relationship with Policy.

The composite investment key ensures one annual investment record per policy and year.

## Approach 4: Query Using the Normalized Schema

```sql
with shared_2015_values as (
    select investment_value
    from PolicyInvestment
    where investment_year = 2015
    group by investment_value
    having count(*) > 1
),
unique_locations as (
    select location_id
    from Policy
    group by location_id
    having count(*) = 1
)
select round(sum(i2016.investment_value), 2) as tiv_2016
from Policy p

join PolicyInvestment i2015
on p.policy_id = i2015.policy_id
and i2015.investment_year = 2015

join PolicyInvestment i2016
on p.policy_id = i2016.policy_id
and i2016.investment_year = 2016

join shared_2015_values s
on i2015.investment_value = s.investment_value

join unique_locations l
on p.location_id = l.location_id;
```

This assumes Policy represents the intended reporting population and that standardized location identity replaces coordinate-pair identity.

The production query preserves the original two-condition structure while supporting a more flexible schema.

## Approach 5: Precomputed Frequency Tables

For frequently requested analytical reports, maintain frequency summaries.

Example investment summary:

```sql
create table InvestmentFrequency (
    investment_year smallint not null,
    investment_value decimal(18, 2) not null,
    policy_count bigint not null,

    primary key (
        investment_year,
        investment_value
    ),

    check (policy_count >= 0)
);
```

Example location summary:

```sql
create table LocationPolicyFrequency (
    location_id bigint primary key,
    policy_count bigint not null,

    check (policy_count >= 0)
);
```

These summaries avoid recalculating every group frequency for every report.

However, they introduce consistency and maintenance requirements.

When a policy's location or investment changes, both its previous and new group counts may need to be updated.

## Approach 6: Incremental Aggregation

Suppose a policy changes its investment value from 100 to 200.

The reporting system must:

1. Decrement the frequency associated with 100.
2. Increment the frequency associated with 200.
3. Update the authoritative investment record.
4. Recalculate or invalidate affected analytical results.

A subtle issue is that eligibility can change for other policies sharing either investment value.

For example:

Before the update:

Investment 100 has two policies.

After the update:

Investment 100 has one policy.

The remaining policy may lose its eligibility even though its own investment record has not changed.

Similarly, when a second policy moves into a previously unique location, the original policy at that location also loses eligibility.

Incremental aggregate systems must account for these group-level dependencies.

## Approach 7: Transactions and Consistency

If frequency tables are maintained synchronously, changes to policy data and frequency summaries should occur atomically.

Relevant considerations:

- Concurrent updates.
- Row-level locking.
- Idempotency.
- Consistent locking order.
- Rollback on failure.
- Prevention of negative counters.
- Periodic reconciliation.

If summaries are maintained asynchronously, reports may temporarily differ from the authoritative policy records.

The system must define its required consistency guarantees.

## Advanced Geographic Concept: Exact Match vs Spatial Proximity

The original problem defines location equality using exact coordinate-pair equality.

A real geographical system might instead require:

- Policies within a given distance.
- Policies inside the same administrative boundary.
- Policies within the same risk zone.
- Policies assigned to the same standardized city.

These are different spatial-query problems.

For distance-based comparisons, geographic functions or spatial databases may be appropriate.

For standardized city identity, a location dimension may be sufficient.

Do not replace the original equality condition with distance-based matching unless the business requirement changes.

## Relationship With Previous Problems

### 182. Duplicate Emails

Uses GROUP BY and HAVING COUNT(*) > 1 to detect duplicate values.

The investment-frequency condition follows the same pattern.

### 619. Biggest Single Number

Uses GROUP BY and HAVING COUNT(*) = 1 to identify unique values.

The geographical condition extends this technique to multiple attributes.

### 1045. Customers Who Bought All Products

Uses grouped aggregate conditions to filter qualifying entities.

The current problem applies multiple independent group-level conditions.

### 1164. Product Price at a Given Date

Uses tuple comparison involving product_id and change_date.

The current problem uses tuple comparison involving lat and lon.

### 1907. Count Salary Categories

Uses conditional aggregation for independent business conditions.

The reporting extension combines conditional aggregation with window frequencies.

### 1978. Employees Whose Manager Left the Company

Introduced IN, NOT IN, EXISTS and NOT EXISTS.

These patterns provide alternative solutions to the current problem.

### 1341. Movie Rating

Uses multiple independent aggregations.

The current problem combines independent aggregate results through filtering rather than UNION ALL.

### 1321. Restaurant Growth

Demonstrated that calculations must occur at the correct query level and granularity.

The current problem reinforces the importance of calculating frequencies before filtering policies.

### 602. Friend Requests II

Uses frequency counting to measure relationships.

The current problem uses two frequency maps over different attributes.

## Key Takeaways

- GROUP BY identifies groups of matching attribute values.
- HAVING filters aggregate groups.
- COUNT(*) > 1 detects repeated values.
- COUNT(*) = 1 identifies unique values.
- Tuple comparison preserves multi-column relationships.
- Independent coordinate checks can create incorrect combinations.
- Composite grouping must match the business definition.
- Both conditions must be evaluated using the original policy population.
- AND represents the intersection of qualifying conditions.
- IN performs membership testing.
- EXISTS checks whether a matching record exists.
- NOT EXISTS checks whether no matching record exists.
- The current record must be excluded when checking for other policies.
- Window functions preserve individual records.
- PARTITION BY calculates independent group-level statistics.
- Filtering window results requires an outer query.
- SUM(DISTINCT) can incorrectly discard valid monetary contributions.
- ROUND() should be applied after aggregation.
- FLOAT is approximate.
- DECIMAL is generally preferable for exact monetary arithmetic.
- Composite indexes can support multi-column comparisons.
- Frequency maps provide an equivalent DSA formulation.
- SQL performance depends on actual execution strategies.
- Normalized schemas support historical investment reporting.
- Incremental frequency changes may affect other records' eligibility.
- Exact coordinate matching differs from spatial proximity.
- Production frequency summaries require consistency and reconciliation.

## References

- [LeetCode Problem](https://leetcode.com/problems/investments-in-2016/)
- [MySQL Aggregate Functions](https://dev.mysql.com/doc/refman/8.4/en/aggregate-functions.html)
- [MySQL Comparison Functions and Operators](https://dev.mysql.com/doc/refman/8.4/en/comparison-operators.html)
- [MySQL Window Functions](https://dev.mysql.com/doc/refman/8.4/en/window-functions.html)
- [MySQL Fixed-Point Types](https://dev.mysql.com/doc/refman/8.4/en/fixed-point-types.html)
