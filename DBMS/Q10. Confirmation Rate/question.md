## Confirmation Rate

**Difficulty:** Medium  
**Tags:** sql, database, joins, aggregation, conditional-aggregation

**Problem Reference:**

- Platform: LeetCode
- Link: https://leetcode.com/problems/confirmation-rate/description/

**Concept to Read:**

- LEFT JOIN
- AVG() and COUNT()
- Conditional aggregation
- ROUND()
- NULL handling using COALESCE()

**Issue Description:**

Given Signups and Confirmations tables, calculate the confirmation rate of every user.

The confirmation rate is the number of confirmed messages divided by the total number of confirmation requests.

If a user has not requested any confirmation messages, their confirmation rate should be 0.

Round the confirmation rate to two decimal places.

**Acceptance Criteria:**

- Calculates the ratio of confirmed messages to total confirmation requests
- Includes all users from the Signups table
- Returns 0 for users without any confirmation requests
- Rounds the confirmation rate to two decimal places

**Bonus:**

- Solve using LEFT JOIN, conditional aggregation, and subqueries
