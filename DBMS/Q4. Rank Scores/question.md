## Rank Scores

**Difficulty:** Medium  
**Tags:** sql, database, ranking, window-functions

**Problem Reference:**

- Platform: LeetCode
- Link: https://leetcode.com/problems/rank-scores/description/

**Concept to Read:**

- Window functions
- RANK() and DENSE_RANK()
- ORDER BY

**Issue Description:**

Find the rank of each score in the Scores table.

The scores should be ranked from highest to lowest. If two scores are equal, they should receive the same rank. After a tie, the next ranking number should be the next consecutive integer, without any gaps.

**Acceptance Criteria:**

- Ranks scores in descending order
- Assigns the same rank to equal scores
- Does not leave gaps between consecutive ranks
- Returns results ordered by score in descending order

**Bonus:**

- Understand the difference between ROW_NUMBER(), RANK(), and DENSE_RANK()
