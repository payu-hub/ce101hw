# CE101 - LeetCode 121: Best Time to Buy and Sell Stock

## Problem Overview
Given an integer array `prices` where `prices[i]` is the price of a given stock on the `i`-th day, the objective is to maximize profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock. If no profit can be achieved, the function returns `0`.

## GCC Compilation & Execution Commands
Compile and run using GCC in C99 mode:

```bash
# Starter O(n^2) version
gcc -std=c99 -Wall -Wextra original.c -o original
./original

# Time-optimized O(n) version
gcc -std=c99 -Wall -Wextra optimized_time.c -o optimized_time
./optimized_time

# Space-optimized O(1) auxiliary space version
gcc -std=c99 -Wall -Wextra optimized_space.c -o optimized_space
./optimized_space
```

## Test Cases
- **Test 1:** `{7, 1, 5, 3, 6, 4}` -> Expected Output: `5` (Buy at 1, sell at 6)
- **Test 2:** `{7, 6, 4, 3, 1}` -> Expected Output: `0` (Prices strictly decrease)
- **Test 3 (Edge Case):** `{5}` -> Expected Output: `0` (Single day, cannot sell)
- **Test 4 (Edge Case):** `{2, 9}` -> Expected Output: `7` (Buy at 2, sell at 9)

## Repository File Inventory
- `original.c`: Starter $O(n^2)$ time, $O(n)$ auxiliary space C99 baseline program.
- `optimized_time.c`: Single-pass $O(n)$ time-optimized solution tracking the running minimum price.
- `optimized_space.c`: $O(1)$ auxiliary space solution eliminating the variable-length array (identical logic to `optimized_time.c`).
- `README.md`: Repository documentation, compilation instructions, and file overview.
- `report.pdf`: Complete written analysis answering Questions 1–5, trace tables, complexity comparisons, and AI-use disclosure.
- `screenshots/`: Terminal execution screenshots (`test_original.png` and `extra_tests.png`).
