
# 2. Minimum Railway Platforms Required

**Difficulty:** Medium  
**Topics:** Arrays, Sorting, Greedy, Two Pointers

## Problem Statement

A railway station has multiple trains arriving and departing throughout the day.

A platform is required for every train at the station. If a train arrives before another train has departed, both trains need separate platforms.

You are given two arrays:

- `arrival[]` – Arrival times of N trains.
- `departure[]` – Departure times of N trains.

Your task is to find the minimum number of platforms required so that no train has to wait.

**Note:** If a train arrives at the exact time another train departs, a separate platform is required.

## Input Format

- First line contains an integer N, representing the number of trains.
- Second line contains N space-separated arrival times.
- Third line contains N space-separated departure times.

Times are provided in 24-hour HHMM format.

## Output Format

Print a single integer representing the minimum number of platforms required.

## Constraints

- 1 <= N <= 10^5
- 0000 <= arrival[i], departure[i] <= 2359
- arrival[i] <= departure[i]
- All times are valid 24-hour times.
- Trains are given in arbitrary order.

## Sample Input 1

```text
6
900 940 950 1100 1500 1800
910 1200 1120 1130 1900 2000
```

## Sample Output 1

```text
3
```

## Explanation

At certain intervals, three trains are present at the station simultaneously.

Therefore, the minimum number of platforms required is 3.

## Sample Input 2

```text
3
1000 1010 1020
1030 1040 1050
```

## Sample Output 2

```text
1
```

## Explanation

Each train departs before the next train arrives.

Therefore, only one platform is required.

## Sample Input 3

```text
4
900 900 900 900
1000 1000 1000 1000
```

## Sample Output 3

```text
4
```

## Expected Approach

Try solving the problem using:

1. Brute Force – Check overlapping time intervals for every train.
2. Optimized Approach – Sort arrival and departure arrays separately and use two pointers to track the number of occupied platforms.

**Target Time Complexity:** O(N log N)

**Target Space Complexity:** O(1) auxiliary space, excluding sorting implementation requirements.

## Edge Cases to Consider

- All trains arrive and depart at different times.
- All trains arrive simultaneously.
- A train arrives exactly when another departs.
- Only one train is present.
- Arrival and departure arrays are not sorted.
- Multiple trains have identical arrival or departure times.

## Bonus Challenge

Instead of returning only the minimum number of platforms, also determine the maximum number of trains present at the station simultaneously and the time interval during which this occurs.

## Submission Guidelines

- Submit an optimized solution.
- Explain your approach.
- Include time and space complexity.
- Test your solution against the given examples and edge cases.

