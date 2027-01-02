## Tree Node

**Difficulty:** Medium  
**Tags:** sql, database, case-when, subqueries

**Problem Reference:**

- Platform: LeetCode
- Link: https://leetcode.com/problems/tree-node/description/

**Concept to Read:**

- CASE WHEN statements
- Subqueries
- NULL handling
- Conditional classification

**Issue Description:**

Given a Tree table containing the ID of each node and its parent ID, classify every node into one of the following three types:

- **Root:** The node has no parent.
- **Leaf:** The node has no children.
- **Inner:** The node is neither a root nor a leaf.

Return the ID and corresponding type of every node.

**Acceptance Criteria:**

- Correctly identifies root nodes
- Correctly identifies leaf nodes
- Correctly identifies inner nodes
- Handles NULL parent IDs correctly
- Classifies every node exactly once

**Bonus:**

- Solve using CASE WHEN, subqueries, and self joins
