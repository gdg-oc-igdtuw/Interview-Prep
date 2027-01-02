## Merge Two Binary Trees

**Difficulty:** Easy  
**Tags:** binary-tree, dfs, recursion, tree-traversal

**Problem Reference:**

- Platform: LeetCode
- Link: https://leetcode.com/problems/merge-two-binary-trees/description/

**Concept to Read:**

- Binary Tree traversal
- Recursive DFS
- Tree construction
- Handling NULL nodes

**Issue Description:**

Given the roots of two binary trees, `root1` and `root2`, merge the two trees into a new binary tree.

The merging process follows these rules:

- If two nodes overlap, their values are added to form the value of the new node.
- If only one node exists at a particular position, that non-null node is used in the merged tree.
- The merging process must start from the root nodes of both trees.

Return the root of the merged binary tree.

**Acceptance Criteria:**

- Adds values when nodes from both trees overlap.
- Preserves non-null nodes when only one tree has a node at a position.
- Correctly merges left and right subtrees.
- Handles cases where one or both trees are empty.
- Returns the correctly merged binary tree.

**Bonus:**

- Solve using recursive DFS and iterative BFS.
- Explore both in-place merging and creating a new tree.
