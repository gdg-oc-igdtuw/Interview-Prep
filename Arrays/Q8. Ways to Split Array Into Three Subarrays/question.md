# Issue 8: Ways to Split Array Into Three Subarrays

**Difficulty:** Medium  
**Tags:** arrays, prefix-sum, binary-search, greedy  

## Problem Reference
**Title:** Ways to Split Array Into Three Subarrays  
**Platform:** LeetCode  
**Link:** https://leetcode.com/problems/ways-to-split-array-into-three-subarrays/

## Concept to Read
- Prefix Sum Technique  
- Binary Search  
- Greedy Strategy  
Reference: https://www.geeksforgeeks.org/prefix-sum-array-implementation-applications-competitive-programming/

## Issue Description
Given an array of non-negative integers, find the number of ways to split it into three non-empty contiguous subarrays (left, mid, right) such that sum(left) <= sum(mid) <= sum(right).
Using prefix sums with binary search or two pointers efficiently counts valid split boundaries.

## Acceptance Criteria
- O(n log n) or O(n) time complexity  
- Accurate prefix sum and valid split range bounds  
- Modulo 10^9 + 7 arithmetic handling  
