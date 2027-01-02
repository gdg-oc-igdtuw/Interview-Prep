# Issue 7: Longest Substring Without Repeating Characters

**Difficulty:** Medium  
**Tags:** strings, sliding-window, hashing  

## Problem Reference
**Title:** Longest Substring Without Repeating Characters  
**Platform:** LeetCode  
**Link:** https://leetcode.com/problems/longest-substring-without-repeating-characters/

## Concept to Read
https://www.geeksforgeeks.org/window-sliding-technique/

## Issue Description
Given a string, find the length of the longest contiguous substring without repeating characters.
This problem combines the variable-size sliding window technique with a hash set or last-seen index map.

## Acceptance Criteria
- O(n) time complexity  
- Accurate window shrinking on duplicate characters  
- Handles empty strings and all-unique or all-identical character inputs  
