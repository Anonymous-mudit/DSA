# factorial

## Quick Details

- **Platform:** GeeksforGeeks
- **Problem URL:** [View Problem](https://www.geeksforgeeks.org/problems/factorial5739/1)
- **Difficulty:** Easy
- **Topic:** Other
- **Programming Language:** C++
- **Date Solved:** 2026-12-31

## Problem Overview

Given a non-negative integer `n`, calculate and return its factorial (`n!`), which is the product of all positive integers from `1` up to `n`. By definition, `0!` and `1!` are both equal to `1`.

## Examples

```text
Example 1
Input:
n = 5
Output:
120

Example 2
Input:
n = 4
Output:
24
```

## Approach Explanation

1. Initialize a result variable `ans` to `1` to store the running product.
2. Run a `for` loop starting from `i = 1` (or `i = 2`) up to `n`.
3. In each iteration, multiply `ans` by `i` (`ans *= i`).
4. After the loop completes, return `ans` (if `n` is `0` or `1`, the loop naturally leaves `ans` as `1`).

## Algorithm / Data Structure Used

- Iterative multiplication using a `for` loop
- No auxiliary data structures required

## Complexity Analysis

- **Time Complexity:** $O(n)$ - The loop runs from `1` to `n` once to compute the product.
- **Space Complexity:** $O(1)$ - Only constant extra space is used for the accumulator and loop variables.

## Important Learning Points

- Initializing the product accumulator to `1` cleanly handles the base cases `n = 0` and `n = 1` without extra conditional branches.
- Factorials grow very quickly, so choosing an appropriate integer type (such as `long long` for larger inputs within 64-bit bounds) helps prevent overflow.

---
_Generated with SYNCLI — Solve. Sync. Organize._
