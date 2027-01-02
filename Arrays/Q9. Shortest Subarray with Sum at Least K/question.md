# Issue 9: Shortest Subarray with Sum at Least K

**Difficulty:** Hard  
**Tags:** arrays, prefix-sum, sliding-window, monotonic-queue  

## Problem Reference
**Title:** Shortest Subarray with Sum at Least K  
**Platform:** LeetCode  
**Link:** https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/

## Concept to Read
https://www.geeksforgeeks.org/dsa/introduction-to-monotonic-queues/

## Issue Description
Given an integer array nums (which may contain negative numbers) and an integer k, find the length of the shortest non-empty contiguous subarray with a sum of at least k, or return -1 if no such subarray exists.
Because negative elements break standard sliding windows, a prefix sum array combined with a monotonic increasing deque solves this efficiently.

## Acceptance Criteria
- O(n) time complexity using prefix sums and monotonic deque  
- Handles negative numbers and zero values properly  
- Returns -1 when no valid subarray exists  
