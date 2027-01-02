## Linked List in Binary Tree

**Difficulty:** Medium  
**Tags:** linked-list, binary-tree, dfs, recursion

**Problem Reference:**

- Platform: LeetCode
- Link: https://leetcode.com/problems/linked-list-in-binary-tree/description/

**Concept to Read:**

- Linked List traversal
- Binary Tree traversal
- Depth First Search (DFS)
- Recursion
- Pattern matching in trees

**Issue Description:**

Given the head of a linked list and the root of a binary tree, determine whether all elements of the linked list correspond to some downward path in the binary tree.

A downward path:

- Can start at any node in the binary tree.
- Must move from a parent node to one of its children.
- Must follow a continuous path without skipping any nodes.

Return `true` if the linked list exists as a downward path in the binary tree; otherwise, return `false`.

**Acceptance Criteria:**

- Checks whether the linked list sequence exists in the binary tree.
- Allows the matching path to start at any tree node.
- Ensures that the path moves only downwards.
- Maintains the order of linked list elements.
- Handles empty linked lists and binary trees correctly.

**Bonus:**

- Solve using recursive DFS.
- Explore approaches that separate starting-node search from path matching.
