## Consecutive Numbers

**Difficulty:** Medium  
**Tags:** sql, database, self-join, consecutive-rows

**Problem Reference:**

- Platform: LeetCode
- Link: https://leetcode.com/problems/consecutive-numbers/description/

**Concept to Read:**

- Self joins
- Multiple table aliases
- Consecutive row identification

**Issue Description:**

Find all numbers that appear at least three times consecutively in the Logs table.

The `id` column is the primary key and is an auto-increment column starting from 1.

**Acceptance Criteria:**

- Identifies numbers appearing at least three times consecutively
- Checks consecutive records using their IDs
- Returns each qualifying number only once
- Handles multiple occurrences of the same consecutive sequence

**Bonus:**

- Solve using self joins and window functions
