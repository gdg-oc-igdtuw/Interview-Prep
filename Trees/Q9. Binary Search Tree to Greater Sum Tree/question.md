## Binary Search Tree to Greater Sum Tree

**Difficulty:** Medium  
**Tags:** binary-search-tree, bst, dfs, tree-traversal

**Problem Reference:**

- Platform: LeetCode
- Link: https://leetcode.com/problems/binary-search-tree-to-greater-sum-tree/description/

**Concept to Read:**

- Binary Search Tree properties
- Reverse Inorder Traversal
- Depth First Search (DFS)
- Recursion
- Tree modification

**Issue Description:**

Given the root of a Binary Search Tree (BST), convert it into a Greater Tree.

In the Greater Tree, every node's value is replaced by its original value plus the sum of all original node values greater than it in the BST.

A Binary Search Tree satisfies the following properties:

- The left subtree contains only nodes with values smaller than the current node.
- The right subtree contains only nodes with values greater than the current node.
- Both left and right subtrees must also satisfy the BST properties.

Return the root of the modified Greater Tree.

**Acceptance Criteria:**

- Correctly updates every node's value.
- Adds the sum of all original values greater than the current node.
- Preserves the original tree structure.
- Handles single-node and empty trees.
- Produces the correct Greater Tree.

**Bonus:**

- Solve using reverse inorder traversal.
- Achieve an O(n) time complexity solution.
