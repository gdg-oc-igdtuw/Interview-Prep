## Product Price at a Given Date

**Difficulty:** Medium  
**Tags:** sql, database, aggregation, joins, date-handling

**Problem Reference:**

- Platform: LeetCode
- Link: https://leetcode.com/problems/product-price-at-a-given-date/description/

**Concept to Read:**

- GROUP BY and MAX()
- Common Table Expressions (CTEs)
- LEFT JOIN
- Date filtering
- COALESCE()

**Issue Description:**

Given a Products table containing product IDs, new prices, and the dates on which prices changed, find the price of every product on `2019-08-16`.

Initially, all products have a price of 10. If a product has no price change on or before the given date, its price should remain 10.

**Acceptance Criteria:**

- Finds the latest price change on or before the given date
- Returns the correct price for every product
- Assigns the initial price of 10 to products without any eligible price change
- Includes products whose first price change occurs after the target date

**Bonus:**

- Solve using CTEs, subqueries, and joins
