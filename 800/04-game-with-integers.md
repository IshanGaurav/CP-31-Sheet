# 04. Game with Integers

**Problem Link:** [1899A - Game with Integers](https://codeforces.com/problemset/problem/1899/A)

**Difficulty:** 800  
**Topics:** Mathematics, Number Theory, Game Theory

---

## Intuition

Vanya and Vova take turns changing an integer `n` by either adding or subtracting 1. Vanya moves first. He wins if the number is divisible by 3 immediately after one of his moves. If he has not won after 10 moves, Vova wins. Both players play optimally.

Instead of simulating all ten moves, we can focus on what actually determines Vanya's victory: divisibility by 3.

Every positive integer has one of three possible remainders when divided by 3: `0`, `1`, or `2`.

- If the remainder is `1`, Vanya can subtract 1 to obtain a multiple of 3.
- If the remainder is `2`, Vanya can add 1 to obtain a multiple of 3.
- If the remainder is `0`, neither of Vanya's allowed moves produces a multiple of 3. Vova can then undo Vanya's move, restoring the original multiple of 3 before Vanya's next turn.

This means Vanya can win immediately whenever `n % 3 != 0`. Otherwise, Vova can prevent him from winning throughout the game.

## Observations

1. Vanya must make a move before his winning condition is checked. Starting with a multiple of 3 does not give him an immediate victory.
2. Adding or subtracting 1 from a multiple of 3 produces a non-multiple of 3.
3. Any integer with remainder 1 or 2 is exactly one unit away from a multiple of 3.
4. Vova can always undo Vanya's previous move when Vanya starts his turn with a multiple of 3.
5. Only the remainder matters, not the magnitude of `n` or the full sequence of moves.

| `n % 3` | Vanya's winning move | Winner | Output |
|---|---|---|---|
| 0 | No winning move; Vova can undo either choice | Vova | `Second` |
| 1 | Subtract 1 | Vanya | `First` |
| 2 | Add 1 | Vanya | `First` |

## Approach

1. Read the number of test cases `t`.
2. For each test case, read the integer `n`.
3. Check whether `n % 3 == 0`.
4. If it is true, print `Second` because Vova has a strategy that prevents Vanya from winning.
5. Otherwise, print `First` because Vanya can win on his first move.

## Why This Approach Works

**Case 1: `n % 3 != 0`**

If `n % 3 == 1`, subtracting 1 makes the number divisible by 3. If `n % 3 == 2`, adding 1 makes it divisible by 3. In either case, Vanya wins before Vova gets a turn.

**Case 2: `n % 3 == 0`**

Vanya must add or subtract 1. Neither choice leaves a multiple of 3. Vova can respond with the opposite operation and restore `n`.

Consequently, every Vanya turn starts at the same multiple of 3. Repeating this strategy for five pairs of moves prevents Vanya from winning during all ten moves. Hence Vova wins under optimal play.

These cases cover every possible input, so the condition used in the code is sufficient and correct.

## Dry Run

### Example 1: Number divisible by 3

**Input:** `n = 6`

`6 % 3 = 0`

Suppose Vanya chooses to add 1 on every turn. Vova can counter by subtracting 1.

| Move | Player | Operation | Current integer |
|---|---|---|---|
| Initial | — | — | 6 |
| 1 | Vanya | +1 | 7 |
| 2 | Vova | -1 | 6 |
| 3 | Vanya | +1 | 7 |
| 4 | Vova | -1 | 6 |
| 5 | Vanya | +1 | 7 |
| 6 | Vova | -1 | 6 |
| 7 | Vanya | +1 | 7 |
| 8 | Vova | -1 | 6 |
| 9 | Vanya | +1 | 7 |
| 10 | Vova | -1 | 6 |

If Vanya instead subtracts 1, Vova can add 1 to restore 6. Therefore, Vanya cannot force a win.

In the actual code, the condition `n % 3 == 0` is true, so there is no need to simulate these moves.

**Output:** `Second`

### Example 2: Remainder is 1

**Input:** `n = 7`

`7 % 3 = 1`

Vanya subtracts 1: `7 - 1 = 6`.

Since `6 % 3 == 0`, Vanya wins immediately.

In the actual code, `n % 3 == 0` is false, so the `else` branch executes.

**Output:** `First`

### Example 3: Remainder is 2

**Input:** `n = 8`

`8 % 3 = 2`

Vanya adds 1: `8 + 1 = 9`.

Since `9 % 3 == 0`, Vanya wins immediately.

In the actual code, `n % 3 == 0` is false, so the `else` branch executes.

**Output:** `First`

## Solution (C++)

```cpp
#include <bits/stdc++.h>
using namespace std;

int main()
{
    int t; // Declare an integer t to store the number of test cases
    cin >> t; // Read the number of test cases from standard input
    while (t--) // Loop over each test case
    {
        long long n; // Declare a long long integer n to store the current integer for the test case
        cin >> n; // Read the integer n from standard input
        // Check if n is divisible by 3
        if (n % 3 == 0) // If n is divisible by 3, Vova wins
            cout << "Second" << endl; // Output "Second" indicating Vova wins
        else
            cout << "First" << endl; // Output "First" indicating Vanya wins
    }
    return 0; // Return 0 to indicate successful execution
}

// Time Complexity (TC): O(1) per test case, O(t) for all test cases
// Space Complexity (SC): O(1)
```

## Complexity Analysis

### Time Complexity: O(1) per test case

The code performs one modulo operation, one conditional check and one output operation for each test case. These operations take constant time under the given fixed-width integer constraints.

For `t` test cases, the overall time complexity is **O(t)**.

### Space Complexity: O(1)

The solution uses only a constant number of variables (`t` and `n`) and does not allocate any additional data structures.

Both auxiliary space and total working space are **O(1)**.

## Optimization

The original solution is already optimal in both time and space. There is no need for game simulation, recursion, dynamic programming, or an alternative algorithm.

A ternary operator could shorten the conditional output, and `int` would be sufficient for the given bound (`1 <= n <= 1000`), but neither changes the asymptotic complexity. The original implementation is retained because its explicit conditions and comments clearly communicate the reasoning.

---

[Back to 800 Rated Problems](./README.md)
