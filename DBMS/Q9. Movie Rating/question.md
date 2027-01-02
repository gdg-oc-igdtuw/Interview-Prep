## Movie Rating

**Difficulty:** Medium  
**Tags:** sql, database, joins, aggregation, union

**Problem Reference:**

- Platform: LeetCode
- Link: https://leetcode.com/problems/movie-rating/description/

**Concept to Read:**

- INNER JOIN
- GROUP BY and aggregate functions
- AVG() and COUNT()
- ORDER BY with multiple conditions
- UNION ALL

**Issue Description:**

Given Movies, Users, and MovieRating tables, find the following two results:

1. The name of the user who has rated the greatest number of movies. In case of a tie, return the lexicographically smaller user name.
2. The name of the movie with the highest average rating in February 2020. In case of a tie, return the lexicographically smaller movie name.

Return both results in a single column named `results`.

**Acceptance Criteria:**

- Identifies the user who has submitted the maximum number of ratings
- Handles ties using lexicographical ordering
- Calculates the average rating of movies only for February 2020
- Identifies the movie with the highest average rating
- Combines both results into a single output

**Bonus:**

- Solve using CTEs, subqueries, and UNION ALL
