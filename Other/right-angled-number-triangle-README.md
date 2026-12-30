# Right Angled Number Triangle

## Quick Details

- **Platform:** GeeksforGeeks
- **Problem URL:** [View Problem](https://www.geeksforgeeks.org/problems/right-angled-number-triangle/1)
- **Difficulty:** Easy
- **Topic:** Other
- **Programming Language:** C++
- **Date Solved:** 2026-12-30

## Problem Overview

Given an integer `n`, print a right-angled triangle pattern of height `n`. Each row `i` (from `1` to `n`) contains sequential integers starting from `1` up to `i`, separated by spaces.

## Examples

### Example 1
**Input:**
```text
n = 5
Output:

1
1 2
1 2 3
1 2 3 4
1 2 3 4 5
Example 2

Input:

n = 3

Output:

1
1 2
1 2 3
Approach Explanation
Use an outer loop running from i = 1 to n to handle the number of rows.
Inside the outer loop, use an inner loop running from j = 1 to i to print the numbers for the current row.
In each iteration of the inner loop, print the current value of j followed by a space.
After the inner loop finishes for a row, print a newline (\n or endl) to move to the next row.
Algorithm / Data Structure Used
Nested for loops (Iterative Pattern Printing)
No auxiliary data structures required
Complexity Analysis
Time Complexity: $O(n^2)$ — The outer loop runs n times, and the inner loop runs 1 + 2 + ... + n = n(n + 1)/2 times in total.
Space Complexity: $O(1)$ — Only loop control variables are used; output is printed directly.
Important Learning Points
Mapping row and column indices accurately with nested loops is the foundation of pattern-printing problems.
Linking the inner loop's upper bound directly to the outer loop's variable (j <= i) naturally creates a triangular shape.

Generated with SYNCLI — Solve. Sync. Organize.
