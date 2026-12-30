# solid rectangle

## Quick Details

- **Platform:** GeeksforGeeks
- **Problem URL:** [View Problem](https://www.geeksforgeeks.org/problems/solid-rectangle/1)
- **Difficulty:** Unknown
- **Topic:** Other
- **Programming Language:** C++
- **Date Solved:** 2026-12-30

## Problem Overview

Given an integer `n` (or dimensions `rows` and `cols`), print a solid rectangular pattern of asterisks (`*`) where every row contains the same number of stars separated by spaces. For a square/solid rectangle of size `n`, each of the `n` rows prints `n` stars.

## Examples

```text
Example 1
Input:
n = 4
Output:
* * * *
* * * *
* * * *
* * * *

Example 2
Input:
n = 3
Output:
* * *
* * *
* * *
```

## Approach Explanation

1. Use an outer loop running from `i = 1` to `n` to iterate through each row.
2. Inside the outer loop, use an inner loop running from `j = 1` to `n` (or the column count `cols`) to print the stars for the current row.
3. In each iteration of the inner loop, print `* ` (an asterisk followed by a space).
4. After the inner loop finishes for a row, print a newline (`\n` or `endl`) to move to the next row.

## Algorithm / Data Structure Used

- Nested `for` loops (Iterative Pattern Printing)
- No auxiliary data structures required

## Complexity Analysis

- **Time Complexity:** $O(n^2)$ - Both the outer and inner loops run `n` times (or $O(\text{rows} \times \text{cols})$ for general dimensions).
- **Space Complexity:** $O(1)$ - Only loop control variables are used; output is printed directly.

## Important Learning Points

- Using fixed bounds on both the outer and inner loops produces a uniform grid/rectangular pattern.
- Separating the row logic (outer loop + newline) from the column logic (inner loop + printing) makes pattern problems easier to generalize.

---
_Generated with SYNCLI — Solve. Sync. Organize._
