## Binary Tree Cameras

**Difficulty:** Hard  
**Tags:** binary-tree, greedy, dfs, recursion, tree-dp

**Problem Reference:**

- Platform: LeetCode
- Link: https://leetcode.com/problems/binary-tree-cameras/description/

**Concept to Read:**

- Binary Tree traversal
- Greedy algorithms
- Depth First Search (DFS)
- Tree Dynamic Programming
- Recursive state management

**Issue Description:**

Given the root of a binary tree, determine the minimum number of cameras required to monitor all nodes of the tree.

A camera installed at any node can monitor:

- The node itself.
- Its immediate parent.
- Its immediate left and right children.

Return the minimum number of cameras needed to monitor every node in the tree.

**Acceptance Criteria:**

- Ensures that every node is monitored by at least one camera.
- Minimizes the total number of cameras installed.
- Considers coverage of parent, current node, and immediate children.
- Handles single-node and unbalanced binary trees.
- Returns the minimum possible number of cameras.

**Bonus:**

- Explore greedy DFS and tree DP approaches.
- Understand how to represent node states during traversal.
