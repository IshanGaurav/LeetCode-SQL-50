# 1045. Customers Who Bought All Products

## Problem Link

[LeetCode - Customers Who Bought All Products](https://leetcode.com/problems/customers-who-bought-all-products/)

**Difficulty:** Medium

**SQL Concepts:** GROUP BY, HAVING, COUNT(), COUNT(DISTINCT), Scalar Subqueries, Relational Division, Set Theory, Primary Keys, Foreign Keys, Referential Integrity, EXISTS, NOT EXISTS, Double NOT EXISTS, CROSS JOIN, Anti-Joins, CTEs

## Problem Understanding

We are given two tables:

### Customer

| Column      | Data Type |
|-------------|-----------|
| customer_id | int       |
| product_key | int       |

- Duplicate records are permitted.
- customer_id cannot be NULL.
- product_key references the Product table.
- A customer may purchase multiple products.
- A customer may purchase the same product multiple times.

### Product

| Column      | Data Type |
|-------------|-----------|
| product_key | int       |

- product_key is the primary key.
- Each product is represented by a unique identifier.

We need to identify customers who have purchased
every product represented in the Product table.

The output must contain:

- customer_id

The result can be returned in any order.

## Intuition

Suppose a store sells three products:

Product 10
Product 20
Product 30

A customer qualifies only if they have purchased
all three products.

Purchasing product 10 three times is not equivalent
to purchasing three different products.

Therefore, we cannot simply count the total
number of purchases made by each customer.

Instead, we must count distinct product keys.

The number of required products can be calculated
using:

```sql
select count(product_key)
from Product;
```

Next, we calculate the number of unique products
purchased by every customer:

```sql
select customer_id,
       count(distinct product_key)
from Customer
group by customer_id;
```

Since every non-NULL purchased product references
a valid product, a customer who purchases as many
distinct products as the total number of available
products must have purchased every available product.

We can therefore compare the two counts using HAVING.

This is an example of relational division.

## Observations

- A customer may purchase multiple products.
- The same product can be purchased multiple times.
- Duplicate purchase records must not inflate
  the number of products purchased.
- COUNT(product_key) counts non-NULL purchase records.
- COUNT(DISTINCT product_key) counts unique products.
- Product.product_key is unique and non-NULL.
- COUNT(product_key) is sufficient in the Product table.
- DISTINCT is necessary in the Customer table.
- GROUP BY customer_id creates one group per customer.
- HAVING filters customers using their distinct count.
- The subquery returns one numerical value.
- The total number of products is calculated dynamically.
- Every non-NULL purchased product references Product.
- This foreign key relationship makes equality of
  the two counts sufficient to establish full coverage.
- Customers must purchase every product, not merely
  make a certain number of purchases.
- Customers who purchase only some products are excluded.
- No JOIN is necessary in the original solution.
- No ORDER BY clause is required.
- The output contains only customer IDs.

## Approach

1. Access the Customer table.
2. Group purchases according to customer_id.
3. Calculate the number of distinct products
   purchased by every customer.
4. Use a scalar subquery to calculate the total
   number of products in the Product table.
5. Compare the two counts using HAVING.
6. Retain customers whose distinct purchased-product
   count equals the total product count.
7. Return their customer IDs.

## Dry Run

### Example Input: Product

| product_key |
|-------------|
| 10          |
| 20          |
| 30          |

There are three available products.

Every qualifying customer must purchase products
10, 20 and 30 at least once.

### Example Input: Customer

| customer_id | product_key |
|-------------|-------------|
| 101         | 10          |
| 101         | 20          |
| 101         | 30          |
| 101         | 10          |
| 102         | 10          |
| 102         | 10          |
| 102         | 20          |
| 103         | 10          |
| 103         | 20          |
| 103         | 30          |
| 104         | 30          |
| 104         | 30          |
| 104         | 30          |
| 105         | 20          |
| 105         | 30          |

There are 15 purchase records belonging
to five distinct customers.

### Step 1: Execute the Scalar Subquery

```sql
select count(product_key)
from Product;
```

The Product table contains:

10, 20, 30

Total Products = 3

The HAVING condition is therefore logically
equivalent to:

```sql
having count(distinct product_key) = 3
```

The actual query calculates this value dynamically.

### Step 2: Apply GROUP BY

```sql
group by customer_id
```

Create one group per customer.

| customer_id | Purchased Products |
|-------------|--------------------|
| 101         | 10, 20, 30, 10     |
| 102         | 10, 10, 20         |
| 103         | 10, 20, 30         |
| 104         | 30, 30, 30         |
| 105         | 20, 30             |

### Step 3: Identify Distinct Products

Remove repeated product keys independently
within each customer group.

| customer_id | Original Products | Distinct Products |
|-------------|-------------------|-------------------|
| 101         | 10, 20, 30, 10    | 10, 20, 30        |
| 102         | 10, 10, 20        | 10, 20            |
| 103         | 10, 20, 30        | 10, 20, 30        |
| 104         | 30, 30, 30        | 30                |
| 105         | 20, 30            | 20, 30            |

Notice that customer 101 purchased product 10 twice.

However, product 10 contributes only once
to the distinct product count.

### Step 4: Calculate COUNT(DISTINCT)

| customer_id | Total Purchases | Distinct Products |
|-------------|-----------------|-------------------|
| 101         | 4               | 3                 |
| 102         | 3               | 2                 |
| 103         | 3               | 3                 |
| 104         | 3               | 1                 |
| 105         | 2               | 2                 |

Customer 101 has four purchase records
but only three distinct products.

Customer 104 has three purchase records
but purchased only one distinct product.

This demonstrates why ordinary COUNT()
would be incorrect.

### Step 5: Apply HAVING

```sql
having count(distinct product_key) =
       (select count(product_key) from Product)
```

Evaluate the condition for every customer.

| customer_id | Distinct Products | Required Products | Qualifies? |
|-------------|-------------------|-------------------|------------|
| 101         | 3                 | 3                 | Yes        |
| 102         | 2                 | 3                 | No         |
| 103         | 3                 | 3                 | Yes        |
| 104         | 1                 | 3                 | No         |
| 105         | 2                 | 3                 | No         |

### Final Output

| customer_id |
|-------------|
| 101         |
| 103         |

Customers 101 and 103 have purchased every
available product.

The remaining customers have purchased
only a subset of the available products.

## SQL Solution

```sql
# Write your MySQL query statement below

-- Retrieve the customer IDs
select customer_id

from customer

-- Group purchase records for each customer
group by customer_id

-- Retain customers who purchased every available product
having count(distinct product_key ) = (

    -- Calculate the total number of available products
    select count(product_key)
    from product

)
```

The original SQL logic has been preserved.

The official table names are Customer and Product.
Using their exact capitalization is preferable
on case-sensitive MySQL installations.

## Important Concept 1: Relational Division

Relational division is a relational algebra operation
used to identify entities associated with every
element of a required set.

The general question is:

Which entities satisfy ALL required conditions?

In this problem:

- Entity: Customer
- Required set: All products
- Relationship: Purchased product

We need to find customers whose purchased-product
set contains the entire required product set.

### Relational Algebra Representation

Let:

R(customer_id, product_key) represent purchases.

S(product_key) represent required products.

Relational division:

R ÷ S

returns customer IDs associated with every product
in S.

MySQL does not provide a dedicated relational
division operator.

Instead, the operation can be implemented using:

- GROUP BY and HAVING.
- COUNT(DISTINCT).
- Double NOT EXISTS.
- Anti-joins.
- Set-difference operations.

### Real-World Applications

- Students who completed all mandatory courses.
- Employees possessing every required skill.
- Candidates satisfying every job qualification.
- Customers purchasing every available product.
- Users completing all onboarding steps.
- Accounts having all required permissions.
- Applications passing every mandatory test.
- Suppliers providing all required components.

Relational division is a frequently used pattern
for SQL interview questions containing words
such as "all", "every" or "each required".

## Important Concept 2: Set Theory

Let P represent the set of all products.

For the dry-run example:

P = {10, 20, 30}

Let C(c) represent the set of distinct products
purchased by customer c.

Customer 101:

C(101) = {10, 20, 30}

Customer 102:

C(102) = {10, 20}

Customer 103:

C(103) = {10, 20, 30}

Customer 104:

C(104) = {30}

Customer 105:

C(105) = {20, 30}

A customer qualifies if:

P is a subset of C(c).

Because every non-NULL purchased product references
a valid product, C(c) is also a subset of P.

Consequently, qualifying customers satisfy:

C(c) = P

This set equality can be verified by comparing
the sizes of the two sets under the given
foreign key constraint.

## Important Concept 3: Cardinality

Cardinality refers to the number of elements
in a set.

For example:

P = {10, 20, 30}

|P| = 3

Customer 101:

C(101) = {10, 20, 30}

|C(101)| = 3

Customer 102:

C(102) = {10, 20}

|C(102)| = 2

The original query checks:

|C(c)| = |P|

COUNT(DISTINCT product_key) calculates
the cardinality of the purchased-product set.

COUNT(product_key) calculates the cardinality
of the required product set.

This comparison is valid because the purchased
product set cannot contain unrelated non-NULL
product keys under the given schema.

## Important Concept 4: Why Equal Counts Alone
Are Not Always Sufficient

Consider a hypothetical dataset without
foreign key enforcement.

Required Products:

P = {10, 20, 30}

Purchased Products:

C(101) = {10, 20, 99}

Both sets have three elements.

However, customer 101 never purchased product 30.

The original count comparison would incorrectly
qualify this customer.

This demonstrates that equal set cardinalities
do not automatically imply equal sets.

The original query works because the foreign key
ensures that every non-NULL purchased product
belongs to the Product table.

Without that guarantee, we must first restrict
purchases to valid products or explicitly check
for missing required products.

## Important Concept 5: Foreign Keys

A foreign key connects records in one table
with referenced records in another table.

An illustrative schema is:

```sql
create table Product (
    product_key int primary key
);

create table Customer (
    customer_id int not null,
    product_key int,

    foreign key (product_key)
        references Product(product_key)
);
```

The foreign key prevents a non-NULL purchase
from referencing a product that does not exist.

For example, if Product contains:

10, 20, 30

A purchase referencing product 99 would violate
the foreign key constraint.

### Referential Integrity

Referential integrity ensures that relationships
between tables remain valid.

It helps prevent:

- Purchases referencing nonexistent products.
- Orders referencing nonexistent customers.
- Enrollments referencing nonexistent courses.
- Transactions referencing nonexistent accounts.

The foreign key is not merely a schema detail
in this problem.

It is an essential part of the correctness
argument for the original count-based approach.

### Foreign Keys and NULL

A foreign key does not automatically impose
a NOT NULL constraint.

If product_key is nullable, a NULL value
may be permitted.

COUNT(DISTINCT product_key) ignores NULL.

Therefore, NULL does not contribute to the
number of purchased products.

## Important Concept 6: COUNT(DISTINCT)

Consider the purchases:

10, 10, 20, 30

```sql
count(product_key)
```

Result: 4

```sql
count(distinct product_key)
```

Result: 3

The first expression measures the number
of non-NULL purchase records.

The second measures the number of different
products purchased.

The problem requires product coverage,
not purchase volume.

Consequently, DISTINCT is necessary.

### Why DISTINCT Is Not Required in Product

Product.product_key is the primary key.

Every product key is unique and non-NULL.

Therefore:

```sql
count(product_key)
```

```sql
count(*)
```

```sql
count(distinct product_key)
```

produce the same result for the Product table.

The original solution correctly uses DISTINCT
only where it is necessary.

## Important Concept 7: Scalar Subqueries

A scalar subquery returns a single value.

The original query contains:

```sql
(select count(product_key) from Product)
```

Since COUNT() is an ungrouped aggregate function,
this subquery returns exactly one row and one column.

For the example, its value is 3.

It can therefore be used directly in a comparison:

```sql
having count(distinct product_key) = (
    select count(product_key)
    from Product
)
```

### Correlated vs Non-Correlated Subqueries

The subquery does not reference customer_id
or any other value from the outer query.

Therefore, it is a non-correlated subquery.

The required product count is independent
of the current customer group.

The database may evaluate the count once
and reuse its result.

The actual execution strategy is determined
by the optimizer.

## Important Concept 8: HAVING

HAVING filters aggregate groups.

The original condition compares the distinct
product count for a customer with the total
product count.

```sql
having count(distinct product_key) = (
    select count(product_key)
    from Product
)
```

Using WHERE directly would be invalid because
the customer-level count has not yet been
calculated at that stage.

The logical order is:

1. Access purchase records.
2. Group by customer.
3. Calculate distinct product counts.
4. Filter customers using HAVING.

## Important Concept 9: Universal Quantification

Relational division expresses a universal
condition.

For customer c:

For every product p in Product,
customer c must have purchased p.

In mathematical logic:

For all p in P, Purchased(c, p) is true.

SQL does not provide a general-purpose
FOR ALL predicate.

However, we can rewrite the statement as:

There does not exist a required product
that the customer has not purchased.

This leads directly to the double NOT EXISTS
solution.

## Important Concept 10: EXISTS

EXISTS checks whether a subquery returns
at least one row.

Example:

```sql
select exists (
    select 1
    from Customer
    where customer_id = 101
    and product_key = 20
);
```

If customer 101 purchased product 20,
the expression evaluates to TRUE.

Otherwise, it evaluates to FALSE.

The selected value inside EXISTS is unimportant.

SELECT 1 is commonly used because EXISTS
only checks whether matching rows exist.

Duplicate matching records do not change
the Boolean result.

## Important Concept 11: Double NOT EXISTS

This is an important alternative implementation
of relational division.

```sql
select distinct c.customer_id
from Customer c
where not exists (
    select 1
    from Product p
    where not exists (
        select 1
        from Customer c2
        where c2.customer_id = c.customer_id
        and c2.product_key = p.product_key
    )
);
```

### Inner NOT EXISTS

```sql
not exists (
    select 1
    from Customer c2
    where c2.customer_id = c.customer_id
    and c2.product_key = p.product_key
)
```

Checks whether the current customer
has failed to purchase a particular product.

### Outer NOT EXISTS

```sql
not exists (
    select 1
    from Product p
    where ...
)
```

Checks whether any required product
is missing from the customer's purchases.

Combining them means:

There must not exist a product that
the customer has not purchased.

### Dry Run

| Customer | Product 10 | Product 20 | Product 30 | Missing Product? |
|----------|------------|------------|------------|------------------|
| 101      | Yes        | Yes        | Yes        | No               |
| 102      | Yes        | Yes        | No         | Yes              |
| 103      | Yes        | Yes        | Yes        | No               |
| 104      | No         | No         | Yes        | Yes              |
| 105      | No         | Yes        | Yes        | Yes              |

The outer NOT EXISTS succeeds for
customers 101 and 103.

### Advantages

- Directly expresses the universal condition.
- Does not depend on equal set sizes.
- Handles repeated purchases naturally.
- Ignores unrelated purchased products.
- Handles NULL purchase keys appropriately.
- Can use indexed existence lookups.

The original COUNT(DISTINCT) approach is
shorter under the given schema.

However, double NOT EXISTS is a more general
relational division technique.

## Important Concept 12: Set Difference

Instead of comparing counts, we can reason
about the products that a customer is missing.

Let:

P = All required products.

C(c) = Products purchased by customer c.

Missing Products = P - C(c)

For customer 102:

P = {10, 20, 30}

C(102) = {10, 20}

P - C(102) = {30}

The missing-product set is not empty.

Therefore, customer 102 does not qualify.

For customer 101:

P - C(101) = Empty Set

Therefore, customer 101 qualifies.

Double NOT EXISTS checks whether this
set difference is empty.

## Important Concept 13: Vacuous Truth

Suppose the Product table contains no products.

The statement:

"The customer has purchased every required product"

is logically true because there are no
required products that are missing.

This is known as vacuous truth.

For every customer represented in Customer,
if the foreign key is respected and the required
product set is empty, any remaining purchase keys
must be NULL.

The distinct non-NULL product count is zero.

The total required product count is also zero.

Therefore, the original count comparison
qualifies those represented customers.

If Customer is also empty, there are no
customer IDs to return.

To include registered customers with no purchase
records, a separate customer master table
would be required.

## Mathematical Proof of Correctness

Let P be the set of all product keys
in the Product table.

Let C(c) be the set of distinct non-NULL
product keys purchased by customer c.

Because product_key in Customer references
the Product table:

C(c) is a subset of P.

The original query calculates:

COUNT(DISTINCT product_key) = |C(c)|

The scalar subquery calculates:

COUNT(product_key) = |P|

### Case 1: The Customer Purchased All Products

If customer c purchased every required product:

C(c) = P

Therefore:

|C(c)| = |P|

The HAVING condition evaluates to TRUE.

The customer is returned.

### Case 2: The Customer Did Not Purchase All Products

If at least one required product is missing:

C(c) is a proper subset of P.

Since these are finite sets:

|C(c)| < |P|

The HAVING condition evaluates to FALSE.

The customer is excluded.

### Conclusion

The query returns a customer if and only if
the customer purchased every required product.

Repeated purchases do not affect the result
because COUNT(DISTINCT) counts every product
at most once.

Hence, the original query is correct under
the stated foreign key constraint.

## Alternative Approach 1: COUNT(*) in the Subquery

```sql
select customer_id
from Customer
group by customer_id
having count(distinct product_key) = (
    select count(*)
    from Product
);
```

Product.product_key is non-NULL because it
is the primary key.

COUNT(*) is therefore equivalent to
COUNT(product_key) in the Product table.

Both versions are correct.

## Alternative Approach 2: Common Table Expression

```sql
with customer_counts as (
    select customer_id,
           count(distinct product_key) as purchased_count
    from Customer
    group by customer_id
),
product_count as (
    select count(*) as required_count
    from Product
)
select c.customer_id
from customer_counts c
cross join product_count p
where c.purchased_count = p.required_count;
```

### How It Works

The first CTE calculates the distinct
purchased-product count for every customer.

The second CTE calculates the total number
of required products.

Since product_count contains exactly one row,
the CROSS JOIN attaches that count to
each customer summary.

### Intermediate Result

| customer_id | purchased_count | required_count |
|-------------|-----------------|----------------|
| 101         | 3               | 3              |
| 102         | 2               | 3              |
| 103         | 3               | 3              |
| 104         | 1               | 3              |
| 105         | 2               | 3              |

The WHERE condition retains customers
whose counts are equal.

This demonstrates how aggregate results
can be filtered using WHERE after a
separate aggregation stage.

The original query is more concise.

## Alternative Approach 3: DISTINCT With Nested Aggregation

```sql
select customer_id
from (
    select distinct customer_id, product_key
    from Customer
) as unique_purchases
group by customer_id
having count(product_key) = (
    select count(*)
    from Product
);
```

First, remove repeated customer-product pairs.

Then count the remaining non-NULL product keys
for every customer.

This separates deduplication and aggregation.

COUNT(product_key) is used rather than COUNT(*)
so that a hypothetical NULL product key
does not increase the purchased-product count.

## Alternative Approach 4: Double NOT EXISTS

```sql
select distinct c.customer_id
from Customer c
where not exists (
    select 1
    from Product p
    where not exists (
        select 1
        from Customer c2
        where c2.customer_id = c.customer_id
        and c2.product_key = p.product_key
    )
);
```

This approach explicitly checks whether
any required product is missing.

It is especially valuable in interviews
because it demonstrates universal quantification
without relying on count equality.

## Alternative Approach 5: LEFT JOIN With Valid Products

```sql
select c.customer_id
from Customer c
left join Product p
on c.product_key = p.product_key
group by c.customer_id
having count(distinct p.product_key) = (
    select count(*)
    from Product
);
```

The LEFT JOIN matches purchases with
valid products.

Only matching product keys are counted.

Unmatched purchase keys become NULL,
which COUNT(DISTINCT) ignores.

This approach remains correct even in a
hypothetical dataset containing unrelated
product keys.

It also preserves customer groups if the
Product table is empty.

Under the original foreign key constraint,
this JOIN is unnecessary.

## Alternative Approach 6: CROSS JOIN and Anti-Join

```sql
with all_customers as (
    select distinct customer_id
    from Customer
),
missing_products as (
    select c.customer_id, p.product_key
    from all_customers c
    cross join Product p
    left join Customer purchased
    on purchased.customer_id = c.customer_id
    and purchased.product_key = p.product_key
    where purchased.customer_id is null
)
select c.customer_id
from all_customers c
where not exists (
    select 1
    from missing_products m
    where m.customer_id = c.customer_id
);
```

### How It Works

1. Identify all represented customers.
2. Generate every required customer-product pair.
3. LEFT JOIN with actual purchases.
4. Identify pairs without matching purchases.
5. Exclude customers having any missing product.

### Missing Products

Using the dry-run example:

| customer_id | Missing Product |
|-------------|-----------------|
| 102         | 30              |
| 104         | 10              |
| 104         | 20              |
| 105         | 10              |

Customers 101 and 103 have no missing products.

They are returned by the final query.

### Limitation

The CROSS JOIN generates a logical grid
of customers and products.

If there are C customers and P products,
the grid contains C × P combinations.

This may become expensive for large datasets.

The original count-based approach avoids
explicitly generating the complete grid.

## Alternative Approach 7: Correlated Subquery

```sql
select distinct c.customer_id
from Customer c
where (
    select count(distinct c2.product_key)
    from Customer c2
    where c2.customer_id = c.customer_id
) = (
    select count(*)
    from Product
);
```

For every candidate customer, the correlated
subquery calculates their distinct product count.

The total product count is calculated separately.

This is logically equivalent to the original
approach under the given foreign key constraint.

However, repeated customer-level calculations
may be expensive without suitable indexes
or optimizer transformations.

## Comparison of Approaches

| Approach | Handles Duplicate Purchases | Requires Valid Product Keys |
|----------|-----------------------------|-----------------------------|
| COUNT(DISTINCT) + HAVING | Yes | Yes |
| CTE + Count Comparison | Yes | Yes |
| DISTINCT + Nested Aggregation | Yes | Yes |
| Double NOT EXISTS | Yes | No |
| LEFT JOIN + COUNT(DISTINCT) | Yes | No |
| CROSS JOIN + Anti-Join | Yes | No |
| Correlated Count Subquery | Yes | Yes |

The original solution is concise and
appropriate for the stated schema.

Double NOT EXISTS is particularly important
when the required condition is expressed
as "every element of a set".

Actual performance depends on the execution plan.

## Common Incorrect Approach 1: Missing DISTINCT

```sql
select customer_id
from Customer
group by customer_id
having count(product_key) = (
    select count(*)
    from Product
);
```

This counts purchase records rather than
different products.

Using the dry-run example:

Customer 102 purchased:

10, 10, 20

COUNT(product_key) = 3

However, product 30 is missing.

The customer would incorrectly qualify.

Customer 101 purchased:

10, 20, 30, 10

COUNT(product_key) = 4

Although every product was purchased,
the customer would incorrectly be excluded.

Correct:

```sql
count(distinct product_key)
```

## Common Incorrect Approach 2: Using WHERE

```sql
select customer_id
from Customer
where count(distinct product_key) = (
    select count(*)
    from Product
)
group by customer_id;
```

WHERE cannot directly filter aggregate
calculations at the same query level.

The condition belongs in HAVING.

## Common Incorrect Approach 3: Grouping by product_key

```sql
select product_key
from Customer
group by product_key;
```

This creates product-level groups.

The problem requires customer-level groups.

Correct:

```sql
group by customer_id
```

## Common Incorrect Approach 4: Grouping by Both Columns

```sql
select customer_id
from Customer
group by customer_id, product_key
having count(distinct product_key) = (
    select count(*)
    from Product
);
```

Each group represents one customer-product pair.

Every non-NULL product group contains
only one distinct product.

The query cannot calculate the total
product coverage per customer.

## Common Incorrect Approach 5: Using SELECT DISTINCT Alone

```sql
select distinct customer_id
from Customer;
```

This returns every customer represented
in the purchase table.

It does not check whether all products
have been purchased.

## Common Incorrect Approach 6: Using IN Alone

```sql
select distinct customer_id
from Customer
where product_key in (
    select product_key
    from Product
);
```

This finds customers who purchased at
least one valid product.

The original requirement is to purchase
every valid product.

This illustrates the difference between
existential and universal conditions.

## Common Incorrect Approach 7: Counting Purchased Products Globally

```sql
having count(distinct product_key) = (
    select count(distinct product_key)
    from Customer
)
```

This compares each customer's purchases with
products purchased by at least one customer.

However, the Product table may contain
products that nobody has purchased yet.

For example:

Product = {10, 20, 30}

Products appearing in Customer = {10, 20}

A customer buying products 10 and 20
would incorrectly qualify.

The denominator must come from Product.

## Common Incorrect Approach 8: Hardcoding Product Count

```sql
having count(distinct product_key) = 3
```

This works only when exactly three products exist.

The number of available products may change.

The scalar subquery calculates the requirement
dynamically from the Product table.

## Common Incorrect Approach 9: Comparing SUM(product_key)

```sql
having sum(distinct product_key) = (
    select sum(product_key)
    from Product
)
```

Product keys are identifiers, not quantities.

Equal sums do not generally imply equal sets.

For example:

{10, 40} and {20, 30}

both sum to 50.

Furthermore, sums may be affected by zero,
negative identifiers or numeric overflow.

Count-based set coverage or explicit
existence checks are appropriate.

## Common Incorrect Approach 10: Using NOT IN With Nullable Data

Consider:

```sql
where p.product_key not in (
    select product_key
    from Customer
    where customer_id = 101
)
```

If the subquery contains NULL,
NOT IN may evaluate to UNKNOWN for
otherwise missing products.

This can produce unexpected results.

NOT EXISTS is generally safer for
checking the absence of matching records.

## Common Incorrect Approach 11: Joining Without Deduplication

```sql
select c.customer_id
from Customer c
join Product p
on c.product_key = p.product_key
group by c.customer_id
having count(p.product_key) = (
    select count(*)
    from Product
);
```

The JOIN validates product keys but does
not eliminate repeated purchases.

A customer may still purchase the same
product multiple times.

COUNT(DISTINCT p.product_key) is required.

## Logical Query Execution Order

### Scalar Subquery

1. FROM: Access Product.
2. Aggregate evaluation: Calculate COUNT(product_key).
3. SELECT: Return the total product count.

### Outer Query

1. FROM: Access Customer.
2. GROUP BY: Group records by customer_id.
3. Aggregate evaluation: Calculate distinct product
   counts for each customer.
4. HAVING: Compare each customer's count with
   the required product count.
5. SELECT: Return qualifying customer IDs.

The subquery is logically independent
of the customer groups.

The physical execution order may differ
because the optimizer can transform
or reorder operations.

## Complexity Analysis

Let:

- N = Total number of purchase records.
- C = Number of distinct customers.
- P = Number of available products.
- U = Number of distinct non-NULL customer-product
  combinations.

### Step 1: Count Required Products

Under a full scan of the Product table:

Time Complexity: O(P)

### Step 2: Group and Deduplicate Purchases

One possible algorithm maintains a hash map
from customer IDs to sets of product keys.

For the dry-run example:

```text
101 -> {10, 20, 30}
102 -> {10, 20}
103 -> {10, 20, 30}
104 -> {30}
105 -> {20, 30}
```

For each purchase:

1. Locate the corresponding customer group.
2. Insert the product key into the customer's set.
3. Ignore repeated product keys.

Assuming efficient hash operations:

Expected Time Complexity: O(N)

Auxiliary Space Complexity: O(C + U)

### Step 3: Apply HAVING

Compare each customer's distinct product count
with the required product count.

Time Complexity: O(C)

### Overall Expected Time Complexity

O(P + N + C)

Since C <= N:

O(P + N)

### Auxiliary Space Complexity

O(C + U)

If every represented customer has at least one
non-NULL purchased product, C <= U, and the
storage can also be expressed as O(U).

### Sort-Based Aggregation

If purchase records must first be sorted by:

(customer_id, product_key)

the sorting complexity may be:

O(N log N)

The subsequent aggregation can be performed
using a sequential scan.

Possible overall complexity:

O(P + N log N)

### Double NOT EXISTS

For each customer, the database may check
whether every required product has been purchased.

In a naive implementation without indexes,
each existence check could scan Customer.

A possible worst-case bound is:

O(N × C × P)

when operating on distinct candidate customers.

With an appropriate composite index, each
existence check may instead require an indexed
lookup.

A possible indexed bound is:

O(N + C × P × log(N + 1))

The search may terminate early when a missing
product is found.

Optimizer transformations can substantially
change the actual execution strategy.

### CROSS JOIN Approach

The logical required-pair grid contains:

C × P combinations.

Processing this grid may require at least
O(C × P) work if fully enumerated.

Additional work may be needed for joining
and processing matching purchases.

### Important Clarification

These are possible algorithmic execution
strategies rather than guaranteed MySQL
execution plans.

Actual performance depends on:

- Available indexes.
- Number of customers.
- Number of products.
- Purchase repetition.
- Data distribution.
- Available memory.
- Database optimizer decisions.

## Performance Considerations

### 1. Composite Index on Customer

A suitable production index could be:

```sql
create index idx_customer_product
on Customer(customer_id, product_key);
```

This index matches the original query:

- customer_id is used for grouping.
- product_key is used for distinct counting.

It may help with ordered aggregation
and duplicate elimination.

It also supports customer-product existence
checks used in double NOT EXISTS.

### 2. Covering Index

The index:

(customer_id, product_key)

contains every column required by the
original Customer query.

It can therefore act as a covering index.

Under a suitable execution plan, the
database may avoid additional table-row
lookups.

### 3. Existing Product Primary Key

Product already has:

```sql
primary key (product_key)
```

Creating another identical index
would be redundant.

The primary key already guarantees
unique, non-NULL product identifiers.

### 4. Avoid Redundant DISTINCT

DISTINCT is necessary when counting
Customer.product_key.

It is unnecessary when counting
Product.product_key.

Database constraints should determine
whether deduplication is required.

### 5. Avoid Redundant JOINs

The original foreign key ensures that
non-NULL purchased product keys reference
valid products.

Joining Customer with Product solely
to validate product keys is unnecessary
under that constraint.

The original query avoids this extra operation.

### 6. COUNT(*) Is Not Necessarily Constant Time

Although Product contains a primary key,
the database may still need to examine
index entries to calculate an exact count.

For example, InnoDB does not generally
maintain one universally visible exact
row count for all transactions.

Therefore, COUNT(*) should not automatically
be assumed to execute in O(1).

### 7. NOT EXISTS Can Terminate Early

The existence-based solution can exclude
a customer as soon as a missing required
product is established.

This may be beneficial when many customers
have purchased only a small portion of
the product catalog.

However, customers with complete coverage
may require more existence checks.

The optimizer and data distribution
determine the actual benefit.

### 8. Inspect the Execution Plan

```sql
explain
select customer_id
from Customer
group by customer_id
having count(distinct product_key) = (
    select count(*)
    from Product
);
```

EXPLAIN can help identify:

- Table scans.
- Index scans.
- Subquery evaluation.
- Grouping strategies.
- Temporary tables.
- Estimated rows examined.

EXPLAIN ANALYZE, where supported,
can provide actual execution statistics.

Additional indexes are not required for
the original LeetCode submission.

## Edge Cases

| Scenario | Expected Behavior |
|----------|-------------------|
| Customer purchased every product once | Included |
| Customer purchased every product multiple times | Included |
| Customer purchased only one product repeatedly | Excluded unless only one product is required |
| Customer purchased all except one product | Excluded |
| Every customer purchased every product | Return every represented customer |
| No customer purchased every product | Empty result |
| Product table contains one product | Customers buying that product qualify |
| Customer contains duplicate records | DISTINCT prevents overcounting |
| Product IDs are non-consecutive | Process normally |
| Customer IDs are non-consecutive | Process normally |
| Purchase records are unordered | Grouping still works |
| Customer table is empty | Empty result |
| Product table is empty | Every represented customer qualifies under valid data |
| A purchase key is NULL, if permitted | Ignored by COUNT(DISTINCT) |
| Customer has no purchase records | Cannot be discovered from Customer alone |
| Purchase references an invalid product | Prohibited by the stated foreign key |

## Connection With DSA and Competitive Programming

The same problem can be represented using
hash maps and hash sets in C++.

### C++ Equivalent

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<int> customersWhoBoughtAllProducts(
    const vector<int>& products,
    const vector<pair<int, int>>& purchases
) {
    // Store all required products
    unordered_set<int> required(
        products.begin(),
        products.end()
    );

    // Map each customer to their purchased product set
    unordered_map<int, unordered_set<int>> purchased;

    for (const auto& [customerId, productKey] : purchases) {
        // Ensure the customer is represented
        auto& customerProducts = purchased[customerId];

        // Count only products belonging to the required set
        if (required.count(productKey)) {
            customerProducts.insert(productKey);
        }
    }

    vector<int> result;

    // Compare distinct purchased and required product counts
    for (const auto& [customerId, productSet] : purchased) {
        if (productSet.size() == required.size()) {
            result.push_back(customerId);
        }
    }

    return result;
}
```

This example requires C++17 or later.

The explicit required-set check makes the
implementation defensive against invalid product keys.

The original SQL query does not need that
check because of the foreign key constraint.

### Complexity

Let N be the number of purchases, P the
number of required products, C the number
of customers and U the number of distinct
valid customer-product combinations.

Expected Time Complexity:

O(N + P + C)

Auxiliary Space Complexity:

O(P + C + U)

Hash operations are assumed to be efficient.

### SQL vs C++ Mapping

| SQL Concept | C++ Equivalent |
|-------------|----------------|
| GROUP BY customer_id | unordered_map keyed by customer ID |
| DISTINCT product_key | unordered_set of product IDs |
| COUNT(DISTINCT product_key) | productSet.size() |
| Scalar product count | required.size() |
| HAVING | Conditional filtering |
| Foreign key validation | Membership check in required set |
| Relational division | Required-set coverage |

Both solutions rely on grouping, deduplication
and checking whether every required element
is represented.

## Interview Follow-up Questions

### 1. What is the main concept in this problem?

Relational division.

It identifies entities associated with
every element of a required set.

### 2. Why did you use COUNT(DISTINCT product_key)?

A customer may purchase the same product
multiple times.

DISTINCT ensures that repeated purchases
do not inflate product coverage.

### 3. Why is DISTINCT unnecessary in Product?

product_key is the primary key.

Every product key is already unique
and non-NULL.

### 4. Can COUNT(*) replace COUNT(product_key)
in the scalar subquery?

Yes.

Every Product row contains a non-NULL
primary key.

### 5. Why did you use GROUP BY customer_id?

Product coverage must be calculated
independently for every customer.

### 6. Why is HAVING used instead of WHERE?

The filtering condition depends on an
aggregate calculation.

HAVING filters customer groups after aggregation.

### 7. What type of subquery is used?

A non-correlated scalar subquery.

It returns one numerical value and does
not reference the outer query.

### 8. Why is comparing the two counts sufficient?

Every non-NULL purchased product references
a valid Product record.

The purchased-product set is therefore
a subset of the required product set.

Equal cardinalities imply equality for
these finite sets under that subset condition.

### 9. Would equal counts be sufficient without
the foreign key constraint?

Not necessarily.

A customer could purchase an unrelated product
instead of one of the required products.

The counts could match while coverage is incomplete.

### 10. How would you solve the problem without
relying on the foreign key?

Use double NOT EXISTS or join purchases
with Product before counting valid distinct keys.

### 11. What is a foreign key?

A database constraint requiring non-NULL
referencing values to match an appropriate
key in the referenced table.

### 12. What is referential integrity?

It ensures that relationships between tables
reference valid records.

### 13. What is the difference between a primary key
and a foreign key?

A primary key uniquely identifies a record.

A foreign key references a key in another
or the same table.

Foreign key values can generally repeat.

### 14. Does a foreign key automatically prohibit NULL?

No.

A separate NOT NULL constraint is needed
when NULL references must be prohibited.

### 15. What happens if product_key is NULL?

COUNT(DISTINCT product_key) ignores NULL.

It does not contribute to purchased-product coverage.

### 16. What does EXISTS return?

TRUE if its subquery returns at least one row.

FALSE otherwise.

### 17. Why is SELECT 1 commonly used in EXISTS?

The selected expression is irrelevant.

EXISTS only checks whether matching records exist.

### 18. What is double NOT EXISTS?

A pattern that checks whether there is no
required element for which a matching
relationship is absent.

It is commonly used to implement relational division.

### 19. How does double NOT EXISTS handle duplicates?

Duplicate matching purchases do not change
whether a matching record exists.

Therefore, duplicates do not inflate coverage.

### 20. What is the difference between IN and EXISTS?

IN tests membership in a set of values.

EXISTS tests whether a subquery returns
at least one matching record.

Both may be optimized into similar execution
strategies depending on the query.

### 21. Why can NOT IN be problematic with NULL?

SQL uses three-valued logic.

A NULL in the subquery result may cause
NOT IN to evaluate to UNKNOWN.

NOT EXISTS avoids this particular issue
when using appropriate matching conditions.

### 22. What is universal quantification?

It is a condition requiring a statement
to be true for every element of a set.

In this problem, every required product
must have a corresponding purchase.

### 23. What is vacuous truth?

A universal condition over an empty set
is considered true.

If there are no required products,
no required product can be missing.

### 24. How would you find customers who have
not purchased every product?

```sql
select customer_id
from Customer
group by customer_id
having count(distinct product_key) < (
    select count(*)
    from Product
);
```

This returns represented customers with
incomplete product coverage.

It relies on the original foreign key constraint.

### 25. How would you calculate the number of
products purchased by each customer?

```sql
select customer_id,
       count(distinct product_key) as products_purchased
from Customer
group by customer_id;
```

Remove the HAVING condition and return the count.

### 26. How would you calculate the number of
missing products for every customer?

```sql
select customer_id,
       (
           select count(*)
           from Product
       ) - count(distinct product_key) as missing_products
from Customer
group by customer_id;
```

The difference represents the number of
required products not yet purchased.

The calculation assumes that purchased product
keys reference valid products.

### 27. How would you retrieve the actual
missing products for every customer?

```sql
with all_customers as (
    select distinct customer_id
    from Customer
)
select c.customer_id,
       p.product_key
from all_customers c
cross join Product p
where not exists (
    select 1
    from Customer purchased
    where purchased.customer_id = c.customer_id
    and purchased.product_key = p.product_key
);
```

The CROSS JOIN generates every required pair.

NOT EXISTS identifies missing purchases.

### 28. How would you calculate product
coverage percentage for every customer?

```sql
select customer_id,
       round(
           count(distinct product_key) * 100.0 /
           nullif(
               (select count(*) from Product),
               0
           ),
           2
       ) as coverage_percentage
from Customer
group by customer_id;
```

NULLIF prevents division by zero.

For an empty catalog, this version returns NULL
because the percentage is undefined.

A production system may define a different
empty-catalog convention.

### Dry-Run Coverage

| customer_id | Coverage |
|-------------|----------|
| 101         | 100.00%  |
| 102         | 66.67%   |
| 103         | 100.00%  |
| 104         | 33.33%   |
| 105         | 66.67%   |

### 29. How would you find customers who bought
at least 80% of the products?

```sql
select customer_id
from Customer
group by customer_id
having count(distinct product_key) * 100 >=
       80 * (select count(*) from Product);
```

Cross multiplication avoids rounding
before comparing the coverage threshold.

For a nonempty catalog, this is equivalent
to checking coverage of at least 80%.

For an empty catalog, this expression
qualifies all represented customers.

### 30. How would you find customers who bought
products 10, 20 and 30 specifically?

```sql
select customer_id
from Customer
where product_key in (10, 20, 30)
group by customer_id
having count(distinct product_key) = 3;
```

WHERE restricts purchases to the required set.

HAVING checks complete coverage.

Customers may also have purchased unrelated
products outside the required subset.

### 31. How would you find customers who bought
exactly one distinct product?

```sql
select customer_id
from Customer
group by customer_id
having count(distinct product_key) = 1;
```

Repeated purchases of the same product
do not change the distinct count.

### 32. How would you find products purchased
by every represented customer?

```sql
select product_key
from Customer
where product_key is not null
group by product_key
having count(distinct customer_id) = (
    select count(distinct customer_id)
    from Customer
);
```

The relational division direction is reversed.

The required set now consists of customers
rather than products.

This version reports product keys represented
in Customer. To include unpurchased products
when there are no customers, use Product as
the candidate table with double NOT EXISTS.

### 33. How would you find products nobody purchased?

```sql
select p.product_key
from Product p
where not exists (
    select 1
    from Customer c
    where c.product_key = p.product_key
);
```

This is an anti-join pattern.

### 34. How would you find the number of customers
purchasing every product?

```sql
select count(*) as qualified_customers
from (
    select customer_id
    from Customer
    group by customer_id
    having count(distinct product_key) = (
        select count(*)
        from Product
    )
) as qualified;
```

The inner query identifies qualifying customers.

The outer COUNT(*) counts their number.

### 35. How would you find the percentage of
customers who purchased every product?

```sql
with customer_counts as (
    select customer_id,
           count(distinct product_key) as purchased_count
    from Customer
)
select round(
           avg(
               case
                   when purchased_count = (
                       select count(*) from Product
                   )
                   then 100
                   else 0
               end
           ),
           2
       ) as qualified_percentage
from (
    select customer_id,
           count(distinct product_key) as purchased_count
    from Customer
    group by customer_id
) as counts;
```

The final calculation uses one record per
customer, so AVG() of binary percentage
indicators produces the required percentage.

The customer_counts CTE is unnecessary
in the formulation above.

A cleaner version is:

```sql
with customer_counts as (
    select customer_id,
           count(distinct product_key) as purchased_count
    from Customer
    group by customer_id
)
select round(
           avg(
               case
                   when purchased_count = (
                       select count(*) from Product
                   )
                   then 100
                   else 0
               end
           ),
           2
       ) as qualified_percentage
from customer_counts;
```

Using the dry-run example:

2 / 5 × 100 = 40.00%

### 36. How would you rank customers by
their product coverage?

```sql
with customer_counts as (
    select customer_id,
           count(distinct product_key) as purchased_count
    from Customer
    group by customer_id
)
select customer_id,
       purchased_count,
       dense_rank() over (
           order by purchased_count desc
       ) as coverage_rank
from customer_counts
order by coverage_rank, customer_id;
```

Because every customer shares the same
required product count, ranking by the
distinct purchased count ranks their coverage.

### 37. How would you include customers
who never purchased anything?

Assume an additional table exists:

Customers(customer_id, customer_name)

```sql
select c.customer_id
from Customers c
left join Customer purchased
on c.customer_id = purchased.customer_id
group by c.customer_id
having count(distinct purchased.product_key) = (
    select count(*)
    from Product
);
```

LEFT JOIN preserves registered customers
without matching purchases.

If the catalog is nonempty, they do not qualify.

If the catalog is empty, they qualify
under vacuous truth.

### 38. How would you identify students who
completed every mandatory course?

Assume:

Completion(student_id, course_id)

RequiredCourse(course_id)

```sql
select c.student_id
from Completion c
join RequiredCourse r
on c.course_id = r.course_id
group by c.student_id
having count(distinct r.course_id) = (
    select count(*)
    from RequiredCourse
);
```

The JOIN restricts completed courses
to the required set.

This version assumes the required set is nonempty.
If empty-set coverage must include every student,
use a Student master table and double NOT EXISTS.

### 39. How would you identify candidates
having every skill required by a job?

Assume:

Candidate(candidate_id)
CandidateSkill(candidate_id, skill_id)
JobRequirement(job_id, skill_id)

```sql
select c.candidate_id
from Candidate c
where not exists (
    select 1
    from JobRequirement r
    where r.job_id = 100
    and not exists (
        select 1
        from CandidateSkill s
        where s.candidate_id = c.candidate_id
        and s.skill_id = r.skill_id
    )
);
```

Double NOT EXISTS checks whether any
required skill is missing.

Extra skills do not disqualify a candidate.

### 40. What index would you recommend?

A composite index on:

(customer_id, product_key)

It may support grouped aggregation,
distinct counting and existence checks.

### 41. Is double NOT EXISTS always faster
than COUNT(DISTINCT)?

No.

Performance depends on product catalog size,
customer purchase histories, indexing,
data distribution and execution strategy.

The count-based solution may benefit
from efficient grouped processing.

The existence-based solution may terminate
early when a missing product is found.

### 42. How would you optimize this problem
for millions of customers and products?

Possible approaches include:

- Composite covering indexes.
- Maintaining distinct customer-product summaries.
- Tracking customer-level product coverage.
- Avoiding unnecessary Cartesian products.
- Incremental aggregation.
- Efficient catalog-count maintenance.
- Execution-plan analysis.

The production design must also handle
catalog changes, duplicate purchases,
refunds and concurrent updates.

## Production System Design: Product Coverage at Scale

This section describes a hypothetical
production extension rather than a
LeetCode requirement.

### Problem

Suppose an e-commerce platform stores
millions of customers and billions of
purchase records.

Repeatedly deduplicating the entire purchase
history for every coverage report may
be expensive.

### Approach 1: Deduplicated Customer-Product Table

```sql
create table CustomerProductCoverage (
    customer_id bigint not null,
    product_key bigint not null,
    primary key (customer_id, product_key)
);
```

Each customer-product pair appears
at most once.

The reporting query becomes:

```sql
select customer_id
from CustomerProductCoverage
group by customer_id
having count(*) = (
    select count(*)
    from Product
);
```

DISTINCT is unnecessary because the
composite primary key guarantees
unique customer-product pairs.

This assumes the coverage table is synchronized
with the relevant Product catalog.

### Approach 2: Precomputed Coverage Counts

A customer summary table could maintain:

```sql
create table CustomerCoverageSummary (
    customer_id bigint primary key,
    distinct_products_purchased bigint not null
);
```

A new purchase should increase the stored count
only when the customer-product relationship
is recorded for the first time.

Repeated purchases must not inflate the count.

### Approach 3: Catalog Changes

Suppose a customer has purchased all three
existing products.

A fourth product is added.

The customer is no longer considered to have
complete coverage of the current catalog.

Therefore, the coverage condition must reflect
the current required product set.

If products are removed or discontinued,
coverage counts may also need adjustment.

Comparing a historical purchase count against
a current catalog count without reconciling
their underlying sets can produce incorrect results.

### Approach 4: Event-Driven Aggregation

The system could process events such as:

```text
PurchaseCompleted
ProductAdded
ProductRemoved
PurchaseRefunded
```

An event consumer could update coverage summaries.

Important considerations include:

- Idempotent event processing.
- Duplicate event delivery.
- Concurrent purchases.
- Late-arriving events.
- Product catalog versioning.
- Transaction consistency.
- Periodic reconciliation.

Whether refunds remove product coverage depends
on the business definition of "purchased".

The original problem contains no refund
or catalog-version requirements.

## Relationship With Previous Problems

### 2356. Number of Unique Subjects Taught
by Each Teacher

Used:

```sql
count(distinct subject_id)
```

The current problem uses:

```sql
count(distinct product_key)
```

Both count unique entities within groups.

The current problem adds a comparison
against a complete required set.

### 596. Classes With at Least 5 Students

Used:

```sql
having count(student) >= 5
```

The current problem uses a dynamic threshold:

```sql
having count(distinct product_key) = (
    select count(*) from Product
)
```

Both demonstrate filtering aggregate groups.

### 1633. Percentage of Users Attended a Contest

Used a participant count divided by the
total user population.

The current problem compares a customer's
distinct product count with the total
product population.

Both require a correctly defined
reference population.

### 1141. User Activity for the Past 30 Days I

Used distinct counting to prevent
repeated activities from inflating DAU.

The current problem prevents repeated
purchases from inflating product coverage.

### 1280. Students and Examinations

Used CROSS JOIN to generate required
student-subject combinations.

The CROSS JOIN alternative in this problem
generates required customer-product combinations
and identifies missing purchases.

### 1070. Product Sales Analysis III

Used a subquery inside a tuple IN condition.

The current problem uses a scalar subquery
inside HAVING.

Both demonstrate combining aggregation
with additional filtering.

### 0619. Biggest Single Number

Used GROUP BY, COUNT(), HAVING and
a second aggregation stage.

The current problem also uses grouped
aggregation and a separate aggregate subquery.

However, repeated purchases are deduplicated
rather than excluded entirely.

## Key Takeaways

- Relational division finds entities satisfying
  every element of a required set.
- Questions containing "all" or "every" often
  involve relational division.
- COUNT(DISTINCT) counts unique non-NULL values.
- Repeated purchases must not inflate coverage.
- GROUP BY creates independent customer groups.
- HAVING filters aggregate results.
- Scalar subqueries provide single values.
- Non-correlated subqueries do not depend
  on outer-query values.
- Primary keys guarantee uniqueness and non-NULL values.
- Foreign keys enforce valid references.
- Foreign keys do not automatically prohibit NULL.
- Equal set cardinalities alone do not prove set equality.
- Count-based relational division is correct when
  the counted set is a subset of the required set.
- EXISTS checks whether matching records exist.
- NOT EXISTS checks whether matching records are absent.
- Double NOT EXISTS expresses universal quantification.
- Set difference identifies missing required elements.
- Vacuous truth applies to an empty required set.
- NOT IN requires careful NULL handling.
- CROSS JOIN can generate a complete required-pair grid.
- Anti-joins can identify missing relationships.
- Composite indexes may support distinct aggregation
  and indexed existence checks.
- Deduplicated summary tables can improve repeated reporting.
- Catalog changes can invalidate precomputed coverage.
- SQL performance depends on the actual execution plan.
