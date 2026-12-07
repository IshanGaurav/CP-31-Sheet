# 03. Cover in Water

**Problem Link:** [1900A - Cover in Water](https://codeforces.com/problemset/problem/1900/A)

**Difficulty:** 800

---

## Intuition

We are given a row of `n` cells represented by a string `s`, where `.` denotes an empty cell and `#` denotes a blocked cell.

We can directly place water in an empty cell (action 1) or move water from a filled cell to another empty cell (action 2). Only the number of action 1 operations needs to be minimized. An empty cell also fills automatically if both its immediate neighbors contain water.

The first thought is to place water in every empty cell. This requires as many action 1 operations as there are dots in the string. But can the automatic filling rule help us reduce that number?

Consider three consecutive empty cells:

```text
. . .
```

If we place water in the first and third cells, the middle cell automatically fills:

```text
W . W   ->   W W W
```

Here, `W` represents a cell containing water.

Now we can move water from the middle cell to any other empty cell using action 2. The middle cell becomes empty temporarily, but because both its neighbors still contain water, it fills again automatically.

This process can be repeated until every empty cell in the row is filled, even if some cells are separated by blocked cells. Therefore, only two action 1 operations are needed whenever the string contains `...`.

If no such sequence exists, automatic filling is impossible: any empty cell that could have two filled neighbors would have had to belong to three consecutive non-blocked cells in the original string. Moving water alone does not increase the total number of filled cells. Consequently, each empty cell requires one direct placement.

## Observations

- Blocked cells cannot contain water and cannot participate in automatic filling.
- Action 2 is not counted in the answer and can transfer water to any other empty cell, not just an adjacent one.
- Three consecutive empty cells allow us to create a reusable source of water in the middle cell.
- At least two direct placements are necessary when `...` exists: with only one filled cell, automatic filling cannot begin, and moving water cannot increase the number of filled cells.
- If `...` does not exist, no automatic filling can ever occur.
- If there are no empty cells, the answer is `0`.
- Once three consecutive empty cells are found, the total number of empty cells is irrelevant to the answer.

Therefore:

| Condition | Minimum number of action 1 operations |
|---|---:|
| The string contains `...` | 2 |
| Otherwise | Total number of `.` characters |

## Approach 1: Single Traversal (Original Solution)

1. Read `n` and the string `s`.
2. Initialize `continuous_three_empty_cells` to `false` and `total_count_of_empty_cells` to `0`.
3. Traverse the string from left to right.
4. At each index `i`, check whether `s[i]`, `s[i + 1]` and `s[i + 2]` are all dots, ensuring the indices are within bounds.
5. If three consecutive empty cells are found, set the flag to `true` and break out of the loop because the answer must be `2`.
6. Otherwise, increment the counter whenever the current cell is empty.
7. After the loop, print `2` if the flag is true; otherwise, print the total count of empty cells.

**Why the bounds checks work:** C++ evaluates the operands of `&&` from left to right and stops as soon as one is false. Thus, `i + 1 < n` is checked before accessing `s[i + 1]`, and `i + 2 < n` before accessing `s[i + 2]`.

**Why breaking early is safe:** The counter may be incomplete when the flag becomes true, but it is not used in that case. If the flag remains false, every cell has been visited and the counter is complete.

## Dry Run

### Example 1: Three consecutive empty cells exist

```text
n = 8
s = ..#...#.
```

Initial state:

```text
continuous_three_empty_cells = false
total_count_of_empty_cells = 0
```

| Index `i` (0-based) | `s[i]` | Three consecutive dots found? | Empty cell count | Action |
|---:|:---:|:---:|---:|---|
| 0 | `.` | No | 1 | Increment count |
| 1 | `.` | No | 2 | Increment count |
| 2 | `#` | No | 2 | Skip blocked cell |
| 3 | `.` | Yes | 2 | Set flag and break |

Since `continuous_three_empty_cells` is true, the program prints `2`. The counter happens to equal 2 in this example, but it is not the reason for the answer.

To understand how the two placements suffice, consider the following sequence (cell numbers in this table are 1-based):

| Operation | State |
|---|---|
| Initial row | `..#...#.` |
| Action 1: place water in cell 4 | `..#W..#.` |
| Action 1: place water in cell 6; cell 5 fills automatically | `..#WWW#.` |
| Action 2: move water from cell 5 to cell 1; cell 5 refills | `W.#WWW#.` |
| Action 2: move water from cell 5 to cell 2; cell 5 refills | `WW#WWW#.` |
| Action 2: move water from cell 5 to cell 8; cell 5 refills | `WW#WWW#W` |

All empty cells are now filled using just two direct placements.

**Output:** `2`

### Example 2: No three consecutive empty cells

```text
n = 6
s = ..#..#
```

| Index `i` | `s[i]` | Three consecutive dots found? | Empty cell count |
|---:|:---:|:---:|---:|
| 0 | `.` | No | 1 |
| 1 | `.` | No | 2 |
| 2 | `#` | No | 2 |
| 3 | `.` | No | 3 |
| 4 | `.` | No | 4 |
| 5 | `#` | No | 4 |

The flag remains false. Every empty cell needs a direct placement.

**Output:** `4`

### Example 3: All cells are blocked

```text
n = 4
s = ####
```

The flag remains false and the counter remains `0`.

**Output:** `0`

## Solution 1 (C++)

```cpp
#include <bits/stdc++.h>
using namespace std;

int main()
{
    int t;
    cin >> t; // Read the number of test cases
    while (t--)
    {
        int n;
        cin >> n; // Read the number of cells in the current test case
        string s;
        cin >> s; // Read the string representing the row of cells
        
        // Initialize a flag to check for three continuous empty cells
        bool continuous_three_empty_cells = false;
        // Initialize a counter for the total number of empty cells
        int total_count_of_empty_cells = 0;

        // Iterate through the cells
        for (int i = 0; i < n; i++) // Loop through each cell
        {
            // Check if there are three continuous empty cells
            if (s[i] == '.' && i + 1 < n && s[i + 1] == '.' && i + 2 < n && s[i + 2] == '.')
            {
                continuous_three_empty_cells = true; // Set the flag to true if found
                break; // No need to check further if we found three continuous empty cells
            }
            // Count the number of empty cells
            if (s[i] == '.')
                total_count_of_empty_cells++;
        }

        // If there are three continuous empty cells, only 2 actions of type 1 are needed
        if (continuous_three_empty_cells)
            cout << 2 << endl;
        else
            // Otherwise, the number of actions of type 1 needed is equal to the number of empty cells
            cout << total_count_of_empty_cells << endl;
    }
    return 0;
}

// Time Complexity (TC): O(n) per test case
// Auxiliary Space Complexity (SC): O(1)
// Space including the input string: O(n)
```

## Complexity Analysis

### Time Complexity: O(n)

- Reading the string takes O(n) time.
- The loop visits at most `n` cells, performing a constant number of checks at each index.
- The loop can terminate early when three consecutive dots are found, but the worst-case time complexity is O(n) per test case.

For multiple test cases, the total time complexity is O(n₁ + n₂ + ... + nₜ).

### Auxiliary Space Complexity: O(1)

The algorithm uses only a fixed number of variables apart from the input string. No additional array or other data structure proportional to `n` is required.

Including the input string, the space complexity is O(n).

---

## Approach 2: Simplified Solution Using Standard Library Functions

### Intuition Behind the Simplification

The original solution already uses an asymptotically optimal single traversal and constant auxiliary space. However, we can express its two main checks directly using standard library functions:

- `s.find("...")` searches for the first occurrence of three consecutive dots. If none exists, it returns `string::npos`.
- `count(s.begin(), s.end(), '.')` counts the total number of empty cells.

By checking for the substring first, we only count the dots when no triple exists. This eliminates the explicit flag, counter and boundary checks from the source code. It is a readability improvement, not an asymptotic optimization; in fact, it may traverse the string twice when no triple exists.

### Approach

1. Read the number of cells and the input string.
2. Search for `...` using `find()`.
3. If the substring exists, print `2`.
4. Otherwise, use `count()` to count the dots and print the result.

### Dry Run

| Input string | Result of `s.find("...")` | Dot count if needed | Output |
|---|---|---:|---:|
| `..#...#.` | 3 (0-based index) | Not evaluated | 2 |
| `..#..#` | `string::npos` | 4 | 4 |
| `#.#` | `string::npos` | 1 | 1 |
| `####` | `string::npos` | 0 | 0 |

## Solution 2 (C++)

```cpp
#include <bits/stdc++.h>
using namespace std;

int main()
{
    int t;
    cin >> t; // Read the number of test cases
    while (t--)
    {
        int n;
        cin >> n; // Read the number of cells in the current test case
        string s;
        cin >> s; // Read the string representing the row of cells

        // Search for three consecutive empty cells in the string
        // string::npos indicates that the substring was not found
        if (s.find("...") != string::npos)
            cout << 2 << endl; // Only 2 actions of type 1 are needed if the substring exists
        else
            // Count all empty cells if automatic filling is not possible
            cout << count(s.begin(), s.end(), '.') << endl;
    }
    return 0;
}

// Time Complexity (TC): O(n) per test case
// Auxiliary Space Complexity (SC): O(1)
// Space including the input string: O(n)
```

## Complexity Analysis of the Simplified Solution

- **Time Complexity:** O(n). Searching for a fixed-length substring of three characters takes O(n) time in the worst case, and counting the dots takes O(n) time if required.
- **Auxiliary Space Complexity:** O(1), since no additional data structure proportional to `n` is needed. Including the input string, the space used is O(n).

## Complexity Comparison

| Parameter | Original Solution | Simplified Solution |
|---|---|---|
| Method | Manual traversal with a flag and counter | `find()` and `count()` |
| Time complexity | O(n) | O(n) |
| Auxiliary space complexity | O(1) | O(1) |
| Space including input | O(n) | O(n) |
| Passes over string after input | At most one | Up to two |
| Boundary checks | Explicit | Handled by the library |

The original solution is already efficient and does not require further complexity optimization. The standard library version provides a shorter way to implement the same logic, while the original version may avoid an extra traversal.

---

[Back to 800 Rated Problems](./README.md)
