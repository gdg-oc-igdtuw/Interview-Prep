## Delete Node in a BST

**Difficulty:** Medium  
**Tags:** binary-search-tree, bst, recursion, tree-manipulation

**Problem Reference:**

- Platform: LeetCode
- Link: https://leetcode.com/problems/delete-node-in-a-bst/description/

**Concept to Read:**

- Binary Search Tree properties
- BST search operations
- Recursive tree traversal
- Node deletion in BST
- Inorder successor and predecessor

**Issue Description:**

Given the root node reference of a Binary Search Tree (BST) and an integer `key`, delete the node with the given key from the BST.

Return the root node reference of the modified BST. The root may change after deletion.

The deletion process involves two stages:

1. Search for the node containing the given key.
2. If the node is found, delete it while maintaining the BST properties.

**Acceptance Criteria:**

- Correctly searches for the node with the given key.
- Handles deletion of a leaf node.
- Handles deletion of a node with one child.
- Handles deletion of a node with two children.
- Maintains the BST properties after deletion.
- Returns the updated root of the BST.
- Handles cases where the key does not exist.

**Bonus:**

- Solve using recursive and iterative approaches.
- Explore deletion using both inorder successor and inorder predecessor.
