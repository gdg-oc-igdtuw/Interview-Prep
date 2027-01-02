## Serialize and Deserialize Binary Tree

**Difficulty:** Hard  
**Tags:** binary-tree, serialization, deserialization, bfs, dfs

**Problem Reference:**

- Platform: LeetCode
- Link: https://leetcode.com/problems/serialize-and-deserialize-binary-tree/description/

**Concept to Read:**

- Binary Tree traversal
- Breadth First Search (BFS)
- Depth First Search (DFS)
- Serialization and deserialization
- Queue and string manipulation

**Issue Description:**

Design an algorithm to serialize and deserialize a binary tree.

Serialization is the process of converting a data structure or object into a sequence of bits or a string so that it can be stored or transmitted and reconstructed later.

Implement two functions:

1. `serialize(root)`: Converts a binary tree into a string.
2. `deserialize(data)`: Reconstructs the original binary tree from the serialized string.

There is no restriction on how the serialization and deserialization algorithms should work. The only requirement is that the original binary tree structure must be preserved.

**Acceptance Criteria:**

- Correctly serializes a binary tree into a string.
- Correctly reconstructs the original tree from the serialized string.
- Preserves node values and tree structure.
- Handles empty trees.
- Handles trees with missing left or right children.
- Ensures that deserializing a serialized tree produces the original tree.

**Bonus:**

- Solve using both BFS (level-order traversal) and DFS (preorder traversal).
- Compare the approaches in terms of time and space complexity.
