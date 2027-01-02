
# 1. Longest Subarray With Given Sum

**Difficulty:** Medium  
**Topics:** Arrays, Prefix Sum, Hashing

## Problem Statement

You are given an array of N integers and an integer K.

Your task is to find the length of the longest contiguous subarray whose sum is exactly equal to K.

If no such subarray exists, return 0.

## Input Format

- First line contains two integers N and K.
- Second line contains N space-separated integers representing the array.

## Output Format

Print a single integer representing the length of the longest subarray whose sum is equal to K.

## Constraints

- 1 <= N <= 10^5
- -10^9 <= arr[i] <= 10^9
- -10^14 <= K <= 10^14

## Sample Input 1

```text
8 5
1 2 3 1 1 1 1 2
```

## Sample Output 1

```text
4
```

## Explanation

The subarray `[1, 1, 1, 2]` has a sum of 5 and length 4.

No longer contiguous subarray with sum equal to 5 exists.

## Sample Input 2

```text
5 3
-1 2 3 -2 2
```

## Sample Output 2

```text
3
```

## Explanation

The subarray `[2, 3, -2]` has a sum of 3 and length 3.

## Sample Input 3

```text
4 10
1 2 3 4
```

## Sample Output 3

```text
0
```

## Expected Approach

Try solving the problem using:

1. Brute Force – Generate all possible subarrays and calculate their sums.
2. Optimized Approach – Use Prefix Sum and HashMap to store the earliest occurrence of each prefix sum.

**Target Time Complexity:** O(N)

**Target Space Complexity:** O(N)

## Edge Cases to Consider

- Array containing only negative numbers.
- Entire array has sum equal to K.
- Multiple subarrays have the same sum but different lengths.
- No valid subarray exists.
- Array contains zeroes.
- K = 0.

## Bonus Challenge

Modify your solution to return the starting and ending indices of the longest valid subarray along with its length.

## Submission Guidelines

- Submit an optimized solution.
- Explain your approach.
- Include time and space complexity.
- Test your solution against the given examples and edge cases.

