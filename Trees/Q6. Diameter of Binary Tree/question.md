## Diameter of Binary Tree

**Difficulty:** Easy  
**Tags:** binary-tree, dfs, recursion, tree-dp

**Problem Reference:**

- Platform: LeetCode
- Link: https://leetcode.com/problems/diameter-of-binary-tree/description/

**Concept to Read:**

- Binary Tree traversal
- Depth First Search (DFS)
- Tree height and depth
- Recursion
- Tree Dynamic Programming

**Issue Description:**

Given the root of a binary tree, find the length of its diameter.

The diameter of a binary tree is the length of the longest path between any two nodes in the tree. This path may or may not pass through the root.

The length of a path is represented by the number of edges between the two nodes.

**Acceptance Criteria:**

- Finds the longest path between any two nodes.
- Considers paths that may or may not pass through the root.
- Calculates the diameter in terms of edges, not nodes.
- Handles single-node and empty trees.
- Returns the correct diameter for balanced and unbalanced trees.

**Bonus:**

- Solve using a brute-force approach and an optimized DFS approach.
- Achieve an O(n) time complexity solution.
