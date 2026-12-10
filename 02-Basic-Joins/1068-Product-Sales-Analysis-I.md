# 1068. Product Sales Analysis I

## Problem Link

[LeetCode - Product Sales Analysis I](https://leetcode.com/problems/product-sales-analysis-i/)

**Difficulty:** Easy

**SQL Concepts:** INNER JOIN, ON Clause, Table Aliases, Primary Keys, Foreign Keys, Composite Keys

## Problem Understanding

We are given two tables:

### Sales

| Column     | Data Type |
|------------|-----------|
| sale_id    | int       |
| product_id | int       |
| year       | int       |
| quantity   | int       |
| price      | int       |

- (sale_id, year) is the composite primary key.
- product_id is a foreign key referencing Product.
- Each row represents a product sale in a particular year.
- price represents the price per unit.

### Product

| Column       | Data Type |
|--------------|-----------|
| product_id   | int       |
| product_name | varchar   |

- product_id is the primary key.
- Each row contains information about a product.

We need to retrieve the product name, year and price
for every sales record.

The result can be returned in any order.

## Intuition

The Sales table contains the year and price of each sale,
but it does not contain the product name.

The Product table contains product names, but does not
contain sales information.

Both tables share the product_id column.

Therefore, we can use an INNER JOIN to combine the
two tables based on their product_id.

Once the tables are joined, we can retrieve the
three required columns.

## Observations

- product_name belongs to the Product table.
- year and price belong to the Sales table.
- product_id is common to both tables.
- product_id establishes the relationship between
  the two tables.
- JOIN without specifying a join type is equivalent
  to INNER JOIN in MySQL.
- Multiple sales records can belong to the same product.
- Products without sales should not appear in the result.
- The price is already provided per unit.
- Multiplying price by quantity is unnecessary.
- DISTINCT is unnecessary because every sales record
  must be represented in the output.
- No WHERE, GROUP BY or ORDER BY clause is required.

## Approach

1. Access the Sales table and assign the alias s.
2. Access the Product table and assign the alias p.
3. Perform an INNER JOIN between both tables.
4. Match records using p.product_id = s.product_id.
5. Retrieve product_name from the Product table.
6. Retrieve year and price from the Sales table.
7. Return the resulting records.

## Dry Run

### Example Input: Sales

| sale_id | product_id | year | quantity | price |
|---------|------------|------|----------|-------|
| 1       | 100        | 2022 | 10       | 5000  |
| 2       | 100        | 2023 | 12       | 5500  |
| 3       | 200        | 2023 | 15       | 9000  |

### Example Input: Product

| product_id | product_name |
|------------|--------------|
| 100        | Laptop       |
| 200        | Smartphone   |
| 300        | Tablet       |

### Step 1: Match Product IDs

Joining condition:

p.product_id = s.product_id

| sale_id | s.product_id | p.product_id | Product Name |
|---------|--------------|--------------|--------------|
| 1       | 100          | 100          | Laptop       |
| 2       | 100          | 100          | Laptop       |
| 3       | 200          | 200          | Smartphone   |

Product 100 matches two sales records.

Product 200 matches one sales record.

Product 300 has no corresponding sales records,
so it does not appear in the joined result.

### Step 2: Intermediate Joined Table

| sale_id | product_id | product_name | year | quantity | price |
|---------|------------|--------------|------|----------|-------|
| 1       | 100        | Laptop       | 2022 | 10       | 5000  |
| 2       | 100        | Laptop       | 2023 | 12       | 5500  |
| 3       | 200        | Smartphone   | 2023 | 15       | 9000  |

### Step 3: Select Required Columns

Retrieve only product_name, year and price.

### Final Output

| product_name | year | price |
|--------------|------|-------|
| Laptop       | 2022 | 5000  |
| Laptop       | 2023 | 5500  |
| Smartphone   | 2023 | 9000  |

## SQL Solution

```sql
-- Retrieve product name, year and price
select product_name , s.year  , s.price
from sales s

-- Combine sales records with product information
join product p

-- Match records using their product IDs
on p.product_id =s.product_id
```

## Important Concept 1: INNER JOIN

INNER JOIN retrieves records from two tables
that satisfy the specified joining condition.

Records without matching counterparts are excluded.

### General Syntax

```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

In MySQL, JOIN and INNER JOIN are equivalent.

Therefore:

```sql
join product p
```

is equivalent to:

```sql
inner join product p
```

## Important Concept 2: INNER JOIN vs LEFT JOIN

| Feature | INNER JOIN | LEFT JOIN |
|---------|------------|-----------|
| Matching records | Included | Included |
| Unmatched left rows | Excluded | Included |
| Unmatched right rows | Excluded | Excluded |
| NULL padding for missing matches | No | Yes |

In the previous problem, Replace Employee ID With
The Unique Identifier, LEFT JOIN was necessary
because every employee had to be included.

In this problem, the foreign key relationship ensures
that valid sales records reference existing products.

Therefore, INNER JOIN is appropriate.

A LEFT JOIN starting from Sales would also produce
the same result when every sales record has a
matching product.

## Important Concept 3: Primary Key and Foreign Key

### Primary Key

A primary key uniquely identifies a record in a table.

In the Product table:

```sql
PRIMARY KEY (product_id)
```

Each product has a unique product_id.

### Composite Primary Key

A composite primary key contains multiple columns.

In the Sales table:

```sql
PRIMARY KEY (sale_id, year)
```

The combination of sale_id and year must be unique.

Neither column is necessarily unique independently.

### Foreign Key

A foreign key establishes a relationship between tables
and helps maintain referential integrity.

The relationship in this problem can be represented as:

```sql
FOREIGN KEY (product_id)
REFERENCES Product(product_id)
```

The product_id column in Sales references
the product_id column in Product.

This relationship allows sales records to be associated
with their corresponding products.

## Important Concept 4: One-to-Many Relationship

The relationship between Product and Sales
is one-to-many.

```text
Product (1) -------- (N) Sales
```

- One product can have multiple sales records.
- Each sales record references one product.
- Multiple sales records can contain the same product_id.
- Each product_id is unique in the Product table.

For example:

```text
Product 100: Laptop
    |
    |-- Sale 1: Year 2022
    |-- Sale 2: Year 2023
    |-- Sale 3: Year 2024
```

When the tables are joined, the product name appears
once for every matching sales record.

This is expected behavior, not unwanted duplication.

## Important Concept 5: Table Aliases

Table aliases assign temporary names to tables
within a query.

```sql
from sales s
join product p
```

Here:

- s represents Sales.
- p represents Product.

Instead of writing:

```sql
Product.product_id = Sales.product_id
```

We can write:

```sql
p.product_id = s.product_id
```

Aliases make queries shorter and easier to read.

They also help avoid ambiguous column references.

For example, both tables contain product_id.

The following condition would be ambiguous:

```sql
on product_id = product_id
```

Using aliases clearly identifies the corresponding
column from each table.

## Important Concept 6: Database Normalization

The Sales table stores product_id instead of
repeating product_name in every sales record.

Product information is maintained separately
in the Product table.

This design helps:

- Reduce redundant data.
- Maintain consistent product information.
- Prevent update anomalies.
- Improve data integrity.
- Separate product information from sales information.

For example, if a product name changes, it only needs
to be updated in the Product table rather than in
every associated sales record.

JOIN operations allow information from normalized
tables to be combined when needed.

## Alternative Approach 1: Explicit INNER JOIN

```sql
select p.product_name, s.year, s.price
from sales s
inner join product p
on s.product_id = p.product_id;
```

This is logically equivalent to the original solution.

The explicit INNER JOIN syntax and qualified
p.product_name column improve readability.

There is no inherent performance improvement.

## Alternative Approach 2: USING Clause

Since both tables contain a column named product_id,
we can use the USING clause.

```sql
select p.product_name, s.year, s.price
from sales s
join product p
using (product_id);
```

USING simplifies an equality-based join when the
joining columns have the same name in both tables.

However, ON is more flexible because it can join
columns with different names and support more
complex conditions.

## Alternative Approach 3: Correlated Subquery

```sql
select
    (
        select p.product_name
        from product p
        where p.product_id = s.product_id
    ) as product_name,
    s.year,
    s.price
from sales s;
```

For every sales record, the subquery retrieves
the corresponding product name.

Because product_id is the primary key of Product,
the subquery returns at most one matching row.

This approach produces the same result when
all sales records reference existing products.

The original JOIN approach is preferred because
it directly expresses the relationship between
the two tables.

Actual performance depends on whether the database
optimizer can transform or optimize the subquery.

## Common Incorrect Approach 1: Missing Join Condition

```sql
select p.product_name, s.year, s.price
from sales s
cross join product p;
```

This produces a Cartesian product.

Every sales record is combined with every product,
regardless of whether their product IDs match.

If Sales contains N records and Product contains
M records, the Cartesian product contains N * M rows.

This produces incorrect results.

## Common Incorrect Approach 2: Unnecessary DISTINCT

```sql
select distinct p.product_name, s.year, s.price
from sales s
join product p
on s.product_id = p.product_id;
```

Different sales records may have identical
product names, years and prices.

DISTINCT would incorrectly combine such records
into a single output row.

The problem requires every sales record to be
represented, so DISTINCT should not be used.

## Common Incorrect Approach 3: Calculating Total Price

```sql
select p.product_name, s.year,
       s.price * s.quantity as price
from sales s
join product p
on s.product_id = p.product_id;
```

This calculates the total monetary value of a sale.

However, the problem requires the price per unit,
which is already stored in the price column.

Therefore, multiplication is unnecessary.

## Logical Query Execution Order

1. FROM: Access the Sales table.
2. JOIN and ON: Match sales records with products.
3. SELECT: Retrieve product_name, year and price.

The database optimizer may use a different physical
execution strategy while preserving the same result.

## Complexity Analysis

Let:

- N = Number of rows in Sales.
- M = Number of rows in Product.
- R = Number of output rows.

Since product_id is unique in Product, each sales
record can match at most one product.

With valid foreign key references, R = N.

### Nested Loop Join Without Indexes

For every sales record, scan the Product table
to find a matching product.

- Time Complexity: O(N * M + R)
- Auxiliary Space Complexity: O(1), excluding output
  storage and database execution buffers.

### Indexed Nested Loop Join

Use the primary key index on Product.product_id
to locate matching products.

Assuming a B-tree index:

- Time Complexity: O(N log M + R)
- Auxiliary space depends on the execution strategy.

### Hash Join

Build a hash table containing product information
and probe it using the product_id of each sales record.

- Expected Time Complexity: O(N + M + R)
- Auxiliary Space Complexity: O(M)

Actual query performance depends on the database
version, indexes, memory, statistics and execution plan.

## Performance Considerations

Product.product_id is a primary key and is indexed
in MySQL.

This index can support efficient product lookups
during the join operation.

An index on Sales.product_id may also be useful
for other join orders and queries that filter
sales by product.

However, because this query retrieves every sale,
the optimizer may prefer scanning the Sales table
rather than performing unnecessary index lookups.

The EXPLAIN statement can be used to inspect
the execution plan.

```sql
explain
select p.product_name, s.year, s.price
from sales s
join product p
on s.product_id = p.product_id;
```

## Edge Cases

- A product has multiple sales records:
  its name appears for every corresponding sale.

- A product has no sales records:
  it does not appear in the result.

- Sales table is empty:
  the result is empty.

- Different products have the same name:
  joining is performed using product_id, not the name.

- Multiple sales have identical output values:
  all corresponding rows must be retained.

- A sale has a quantity greater than one:
  the unit price is still returned without multiplication.

- A sales record has no matching product:
  INNER JOIN excludes it. Such an unmatched non-NULL
  reference would violate an enforced foreign key.

## Key Takeaways

- INNER JOIN retrieves matching records from two tables.
- JOIN is equivalent to INNER JOIN in MySQL.
- ON defines the joining condition.
- Table aliases prevent ambiguous column references.
- Primary keys uniquely identify records.
- Composite keys consist of multiple columns.
- Foreign keys establish relationships between tables.
- One-to-many relationships can produce repeated values
  in joined results.
- Repeated output values are not necessarily incorrect.
- DISTINCT should only be used when duplicates
  actually need to be eliminated.
- Normalization reduces unnecessary data redundancy.
- USING can simplify joins on identically named columns.
- Primary key indexes can improve join performance.
- EXPLAIN helps analyze database execution plans.
