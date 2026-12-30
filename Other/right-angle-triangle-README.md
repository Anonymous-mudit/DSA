# right angle triangle

## Quick Details

- **Platform:** GeeksforGeeks
- **Problem URL:** [View Problem](https://www.geeksforgeeks.org/problems/right-angle-triangle-1605685807/1)
- **Difficulty:** Easy
- **Topic:** Other
- **Programming Language:** C++
- **Date Solved:** 2026-12-30

## Problem Overview

Given an integer `n`, print a right-angled triangle pattern of height `n` using asterisks (`*`). Each row `i` (from `1` to `n`) contains `i` stars separated by spaces.

## Examples

```text
Example 1
Input:
n = 4
Output:
*
* *
* * *
* * * *

Example 2
Input:
n = 3
Output:
*
* *
* * *
```

## Approach Explanation

1. Use an outer loop running from `i = 1` to `n` to handle the number of rows.
2. Inside the outer loop, use an inner loop running from `j = 1` to `i` to print the stars for the current row.
3. In each iteration of the inner loop, print an asterisk followed by a space.
4. After the inner loop finishes for a row, print a newline (`\n` or `endl`) to move to the next row.

## Algorithm / Data Structure Used

- Nested `for` loops (Iterative Pattern Printing)
- No auxiliary data structures required

## Complexity Analysis

- **Time Complexity:** $O(n^2)$ — The outer loop runs `n` times, and the inner loop runs `1 + 2 + ... + n = n(n + 1)/2` times in total.
- **Space Complexity:** $O(1)$ — Only loop control variables are used; output is printed directly.

## Important Learning Points

- Controlling the inner loop's upper bound with the outer loop variable (`j <= i`) naturally forms a right-angled triangle pattern.
- Keeping track of spacing and newline placement ensures the output format matches exact judge requirements.

---
_Generated with SYNCLI — Solve. Sync. Organize._
