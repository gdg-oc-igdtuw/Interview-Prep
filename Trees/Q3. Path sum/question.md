## Path Sum

**Difficulty:** Easy  
**Tags:** binary-tree, dfs, recursion, tree-traversal

**Problem Reference:**

- Platform: LeetCode
- Link: https://leetcode.com/problems/path-sum/description/

**Concept to Read:**

- Binary Tree traversal
- Depth First Search (DFS)
- Recursion
- Root-to-leaf path tracking

**Issue Description:**

Given the `root` of a binary tree and an integer `targetSum`, determine whether the tree has a root-to-leaf path such that the sum of all node values along that path equals `targetSum`.

A leaf is a node with no children.

**Acceptance Criteria:**

- Identifies a valid root-to-leaf path whose sum equals the target.
- Considers only complete paths from root to leaf.
- Handles negative and positive node values.
- Returns `true` if such a path exists, otherwise returns `false`.
- Handles an empty tree correctly.

**Bonus:**

- Solve using recursive DFS and iterative DFS.
