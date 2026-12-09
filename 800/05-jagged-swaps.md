# 05. Jagged Swaps

**Problem Link:** [1896A - Jagged Swaps](https://codeforces.com/problemset/problem/1896/A)

**Difficulty:** 800  
**Topics:** Permutations, Sorting, Greedy, Invariants

---

## Intuition

We are given a permutation of the integers from `1` to `n`. Our goal is to determine whether it can be sorted using the allowed swaps, rather than actually sorting it.

Using 1-based indexing, we may choose an interior position `i` (`2 <= i <= n - 1`) where `a[i - 1] < a[i]` and `a[i] > a[i + 1]`, and exchange the elements at positions `i` and `i + 1`.

The first question to ask is: **Can every element change its position?**

Since the smallest allowed value of `i` is 2, the first element can never participate in a swap. Its value remains unchanged throughout the process. A sorted permutation must start with `1`, so if the first element is not `1`, sorting is impossible.

But is having `1` at the beginning sufficient? Suppose the array starts with `1` and is not yet sorted. Find its first adjacent pair that is in decreasing order. The element on the left of this pair must have a smaller element immediately before it, because every pair before this first decrease is increasing. Therefore, this element is a local maximum, and swapping it with its right neighbour is allowed.

Each such swap removes one inversion (a pair of elements in the wrong relative order). Since the number of inversions is finite, repeating the process eventually sorts the array.

Thus, we do not need to simulate any swaps. We only need to check whether `a[0] == 1` in C++ (0-based indexing).

## Observations

- A sorted permutation is `[1, 2, ..., n]`.
- The operation swaps an interior local maximum with its smaller right neighbour.
- The first element cannot change, regardless of how many operations we perform.
- If the first element is not `1`, the permutation cannot be sorted.
- If the first element is `1`, every unsorted state has at least one legal swap that reduces the inversion count.
- An already sorted permutation requires zero operations.
- The remaining elements do not affect the final YES/NO decision, although they must still be read from the input.

## Approach 1 - Original Solution (Using an Array)

1. Read the number of test cases `t`.
2. For each test case, read the size of the permutation `n`.
3. Read all `n` elements into the array `a`.
4. Check the first element of the array:
   - If `a[0] == 1`, print `YES`.
   - Otherwise, print `NO`.
5. Repeat for all test cases.

## Why Does This Work? (Proof of Correctness)

**Necessity:** The first position is never involved in an allowed swap. If its value is not `1`, it cannot become `1`, so the permutation cannot reach sorted order.

**Sufficiency:** Assume the first element is `1`. If the permutation is unsorted, let `i` be the position of the left element in its first adjacent decreasing pair (1-based indexing). Because `1` is the smallest value, this pair cannot start at position 1. Hence `2 <= i <= n - 1`. By the choice of the first decreasing pair and the distinctness of the permutation, `a[i - 1] < a[i] > a[i + 1]`. The swap is therefore legal. It removes exactly one inversion because it exchanges adjacent elements that are out of order. It also leaves the first element unchanged. Repeating this argument reduces the non-negative inversion count until it reaches zero, at which point the permutation is sorted.

Consequently, the permutation is sortable exactly when its first element is `1`.

## Dry Run

### Example 1 - Sorting is possible

**Input:**

```text
1
4
1 4 3 2
```

After reading the input:

```text
n = 4
a = [1, 4, 3, 2]
a[0] = 1
```

The condition `a[0] == 1` is true. The program prints `YES` immediately after reading the permutation.

To understand why this decision is correct, the following is one possible sequence of legal swaps. The indices in this table are 1-based.

| Step | Selected index | Condition | Array after the swap |
|---|---|---|---|
| Initial | - | - | [1, 4, 3, 2] |
| 1 | 2 | 1 < 4 > 3 | [1, 3, 4, 2] |
| 2 | 3 | 3 < 4 > 2 | [1, 3, 2, 4] |
| 3 | 2 | 1 < 3 > 2 | [1, 2, 3, 4] |

The array is now sorted. These swaps illustrate the proof; the actual code does not perform them.

**Output:**

```text
YES
```

### Example 2 - Sorting is impossible

**Input:**

```text
1
4
2 4 1 3
```

```text
n = 4
a = [2, 4, 1, 3]
a[0] = 2
```

The condition `a[0] == 1` is false. No allowed swap can replace the first element with `1`. Even if other elements change positions, the permutation cannot become `[1, 2, 3, 4]`.

**Output:**

```text
NO
```

### Example 3 - Already sorted permutation

**Input:**

```text
1
3
1 2 3
```

The first element is `1`. The permutation is already sorted, so no operations are necessary.

**Output:**

```text
YES
```

## Original Solution (C++)

```cpp
#include <bits/stdc++.h>
using namespace std;

int main()
{
    int t; // Declare a variable to store the number of test cases
    cin >> t; // Read the number of test cases
    while (t--) // Loop through each test case
    {
        long long n; // Declare a variable to store the size of the permutation
        cin >> n; // Read the size of the permutation
        long long a[n]; // Declare an array to store the permutation elements
        for (int i = 0; i < n; i++) // Loop to read the permutation elements
            cin >> a[i]; // Read each element of the permutation
        // input

        if (a[0] == 1) // Check if the first element of the permutation is 1
            cout << "YES" << endl; // If true, print "YES"
        else
            cout << "NO" << endl; // Otherwise, print "NO"
    }
    return 0; // Return 0 to indicate successful execution
}

// Time Complexity (TC): O(n) per test case
// Space Complexity (SC): O(n)
```

### Complexity Analysis

- **Time Complexity: O(n)** per test case. Reading all `n` elements takes O(n) time, while checking the first element takes O(1) time.
- **Space Complexity: O(n)** for the array storing the entire permutation. Apart from this stored input, the algorithm uses O(1) extra space.
- For all test cases, the total time is O(n1 + n2 + ... + nt), where each `ni` is the size of that test case.

The original complexity comments used `O(n) = O(10)`. Although the problem constrains `n` to at most 10, this is an input bound rather than an exact operation count. We express the growth in terms of `n`.

**C++ portability note:** `long long a[n]` is a variable-length array (VLA). It is accepted by GNU C++ as an extension but is not part of standard C++. A `vector<long long> a(n)` would be a portable replacement. The original code is retained as submitted; the optimized version below avoids the array entirely.

---

## Approach 2 - Optimized Solution (Constant Space)

### Intuition Behind the Optimization

In the original solution, we store the entire permutation, but the decision depends only on its first element. Storing the remaining `n - 1` elements is unnecessary.

We can read the first element into a separate variable and read each remaining element into a temporary variable that is reused throughout the loop. We cannot skip reading the remaining elements: doing so would leave unread input that would be incorrectly interpreted as the next test case.

This reduces the space required to store the permutation from O(n) to O(1), while preserving the original decision logic.

### Optimized Approach

1. Read `n`, the size of the permutation.
2. Read the first element into `first_element`.
3. Read the remaining `n - 1` elements into a reusable variable `element`.
4. Print `YES` if `first_element == 1`; otherwise print `NO`.
5. Continue to the next test case.

### Dry Run of Optimized Solution

**Input:**

```text
2
4
1 4 3 2
3
2 1 3
```

| Test case | First element retained | Remaining elements read and discarded | Result |
|---|---|---|---|
| 1 | 1 | 4, 3, 2 | YES |
| 2 | 2 | 1, 3 | NO |

All input is consumed correctly, and only a constant number of variables is used.

**Output:**

```text
YES
NO
```

### Optimized Solution (C++)

```cpp
#include <bits/stdc++.h>
using namespace std;

int main()
{
    int t; // Declare a variable to store the number of test cases
    cin >> t; // Read the number of test cases
    while (t--) // Loop through each test case
    {
        long long n; // Declare a variable to store the size of the permutation
        cin >> n; // Read the size of the permutation

        long long first_element; // Declare a variable to store the first element of the permutation
        cin >> first_element; // Read the first element, which determines the answer

        long long element; // Declare a temporary variable to read the remaining elements
        for (int i = 1; i < n; i++) // Loop through the remaining n - 1 elements
            cin >> element; // Read each remaining element without storing the entire permutation

        if (first_element == 1) // Check if the first element of the permutation is 1
            cout << "YES" << endl; // If true, print "YES"
        else
            cout << "NO" << endl; // Otherwise, print "NO"
    }
    return 0; // Return 0 to indicate successful execution
}

// Time Complexity (TC): O(n) per test case
// Space Complexity (SC): O(1)
```

### Complexity Analysis

- **Time Complexity: O(n)** per test case. All `n` input elements must still be read. The decision itself takes O(1) time.
- **Space Complexity: O(1)**. Only a fixed number of variables are used, regardless of the size of the permutation.

## Complexity Comparison

| Parameter | Original Solution | Optimized Solution |
|---|---|---|
| Decision logic | `a[0] == 1` | `first_element == 1` |
| Time Complexity | O(n) | O(n) |
| Space used to store input | O(n) | O(1) |
| Extra space apart from stored input | O(1) | O(1) |
| Stores entire permutation | Yes | No |
| Uses a variable-length array | Yes | No |

The optimized solution improves memory usage, not the asymptotic running time. Reading all input values makes O(n) time optimal for this input format.

## Key Takeaway

Before simulating an operation, look for an invariant: a property that cannot change under any allowed operation. Here the first element is invariant. Proving that this necessary condition is also sufficient turns a potentially complicated sorting simulation into a single comparison.

---

[Back to 800 Rated Problems](./README.md)
