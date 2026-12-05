# 01. Halloumi Boxes

**Problem Link:** [1903A — Halloumi Boxes](https://codeforces.com/problemset/problem/1903/A)  
**Difficulty:** 800

---

## Intuition

We need to determine whether an array can be sorted in non-decreasing order by reversing contiguous subarrays of length at most `k` any number of times.

Instead of performing the reversals, we can focus on the minimum subarray length needed to change the order of the elements.

- If `k = 1`, reversing a single element does not change the array. Hence, sorting is possible only if the array is already sorted.
- If `k >= 2`, we can reverse any two adjacent elements, which is equivalent to swapping them.

Since any array can be sorted using repeated adjacent swaps (the same principle used in Bubble Sort), sorting is always possible when `k >= 2`.

## Observations

- An already sorted array requires no reversals.
- When `k = 1`, the original arrangement cannot be changed.
- When `k > 1`, adjacent swaps are allowed, so any array can be sorted.
- We only need to determine whether sorting is possible, not perform the actual sorting operations.

Thus, the answer is `YES` if:

```text
Array is already sorted OR k > 1
```

## Approach 1 — Sorting and Comparing (Original Solution)

1. Read the array `a` and the value of `k`.
2. Create a copy of the array named `copy_a`.
3. Sort `copy_a` in non-decreasing order.
4. Compare `copy_a` with `a` to determine whether the original array is already sorted.
5. Print `YES` if both arrays are equal or `k > 1`. Otherwise, print `NO`.

### Dry Run

Consider:

```text
n = 4, k = 2
a = [3, 1, 4, 2]
```

After sorting the copied array:

```text
a      = [3, 1, 4, 2]
copy_a = [1, 2, 3, 4]

copy_a == a  → false
k > 1        → true

Output: YES
```

To understand why sorting is possible, consider the following reversals of length 2:

| Operation | Array |
| --- | --- |
| Initial array | `[3, 1, 4, 2]` |
| Reverse `[3, 1]` | `[1, 3, 4, 2]` |
| Reverse `[4, 2]` | `[1, 3, 2, 4]` |
| Reverse `[3, 2]` | `[1, 2, 3, 4]` |

The array is now sorted using only adjacent swaps. Our code does not need to perform these operations.

### Code (C++)

```cpp
#include <bits/stdc++.h>
using namespace std;

int main()
{
    int t; // Variable to store the number of test cases
    cin >> t; // Read the number of test cases
    while (t--)
    {
        long long n, k; // Variables to store the number of boxes and the maximum length of subarray that can be reversed
        cin >> n >> k; // Read the values of n and k
        vector<long long> a(n); // Vector to store the numbers on the boxes
        for (int i = 0; i < n; i++) // Loop to read the numbers on the boxes
            cin >> a[i]; // Read each number into the vector
        // Inputs are read

        vector<long long> copy_a = a; // Create a copy of the original array
        sort(copy_a.begin(), copy_a.end()); // Sort the copied array in non-decreasing order

        // Check if the original array is already sorted or if k > 1
        if (copy_a == a || k > 1)
            cout << "YES" << endl; // If true, print "YES"
        else
            cout << "NO" << endl; // Otherwise, print "NO"
    }
    return 0; // End of the program
}

// Time Complexity (TC): O(n log n) per test case
// Auxiliary Space Complexity (SC): O(n)
```

### Complexity Analysis

- **Time Complexity:** `O(n log n)` per test case. Creating and comparing the vectors takes `O(n)` time, while sorting takes `O(n log n)` time.
- **Auxiliary Space Complexity:** `O(n)` for the additional vector `copy_a`.

## Approach 2 — Using `is_sorted()` (Optimized Solution)

### Intuition Behind the Optimization

In the original solution, we create and sort a copy only to check whether the original array is already sorted. However, we do not actually need the sorted array.

An array is sorted in non-decreasing order if every adjacent pair satisfies:

```text
a[i] <= a[i + 1]
```

The C++ STL function `is_sorted()` checks this directly in linear time without creating another vector.

Furthermore, if `k > 1`, we already know that the array can be sorted. By checking `k > 1` first, C++ short-circuit evaluation avoids calling `is_sorted()` in that case.

### Approach

1. Read the array and the value of `k`.
2. If `k > 1`, print `YES` without checking whether the array is sorted.
3. Otherwise, use `is_sorted(a.begin(), a.end())` to check whether the array is already sorted.
4. Print `YES` if it is sorted; otherwise, print `NO`.

### Dry Run

Consider the following three cases:

| Array | k | `k > 1` | `is_sorted()` | Output |
| --- | --- | --- | --- | --- |
| `[3, 1, 4, 2]` | 2 | True | Not evaluated | `YES` |
| `[3, 1, 2]` | 1 | False | False | `NO` |
| `[1, 2, 3, 4]` | 1 | False | True | `YES` |

In the second case, `is_sorted()` detects that `3 > 1`, so the array is not sorted. Since `k = 1`, its arrangement cannot be changed.

In the third case, every adjacent pair is in non-decreasing order, so no reversal is required.

### Code (C++)

```cpp
#include <bits/stdc++.h>
using namespace std;

int main()
{
    int t; // Variable to store the number of test cases
    cin >> t; // Read the number of test cases
    while (t--)
    {
        long long n, k; // Variables to store the number of boxes and the maximum length of subarray that can be reversed
        cin >> n >> k; // Read the values of n and k
        vector<long long> a(n); // Vector to store the numbers on the boxes
        for (int i = 0; i < n; i++) // Loop to read the numbers on the boxes
            cin >> a[i]; // Read each number into the vector
        // Inputs are read

        // If k > 1, adjacent swaps can sort any array
        // Otherwise, is_sorted() checks whether the original array is in non-decreasing order
        // Short-circuit evaluation skips is_sorted() when k > 1 is true
        if (k > 1 || is_sorted(a.begin(), a.end()))
            cout << "YES" << endl; // If either condition is true, print "YES"
        else
            cout << "NO" << endl; // Otherwise, print "NO"
    }
    return 0; // End of the program
}

// Time Complexity (TC): O(n) per test case
// Auxiliary Space Complexity (SC): O(1), excluding the input vector
```

### Complexity Analysis

- **Time Complexity:** `O(n)` per test case. Reading the array takes `O(n)` time, and `is_sorted()` takes at most `O(n)` time. The sortedness check is skipped when `k > 1`.
- **Auxiliary Space Complexity:** `O(1)` because no additional array is required. The input vector itself occupies `O(n)` space.

## Complexity Comparison

| Approach | Time Complexity | Auxiliary Space Complexity |
| --- | --- | --- |
| Sorting and comparing | `O(n log n)` | `O(n)` |
| Using `is_sorted()` | `O(n)` | `O(1)` |

The optimized approach preserves the original logic while eliminating unnecessary sorting and copying.

---

[Back to 800 Rated Problems](./README.md)
