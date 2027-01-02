## Managers with at Least 5 Direct Reports

**Difficulty:** Medium  
**Tags:** sql, database, aggregation, group-by

**Problem Reference:**

- Platform: LeetCode
- Link: https://leetcode.com/problems/managers-with-at-least-5-direct-reports/description/

**Concept to Read:**

- GROUP BY
- HAVING clause
- COUNT() aggregate function
- Self joins

**Issue Description:**

Find the names of managers who have at least five direct reports in the Employee table.

Each employee has an ID, name, department, and manager ID. Employees with a NULL manager ID do not report to anyone.

**Acceptance Criteria:**

- Correctly identifies managers with at least five direct reports
- Counts only direct reports
- Excludes employees who do not have a manager
- Returns the manager's name

**Bonus:**

- Solve using GROUP BY with HAVING and self joins
