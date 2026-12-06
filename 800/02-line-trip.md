# 02. Line Trip

**Problem Link:** [1901A - Line Trip](https://codeforces.com/problemset/problem/1901/A)

**Difficulty:** 800

**Topics:** Greedy, Arrays, Mathematics

---

## Intuition

We need to travel from point `0` to point `x` and return to point `0`, while determining the minimum fuel tank capacity required to complete the journey. The car starts with a full tank, consumes one litre of fuel per unit of distance, and refuels completely at each gas station.

Instead of calculating the total distance of the journey, we should focus on the maximum distance that the car must travel **without refuelling**. If the tank can cover that distance, it can cover every shorter segment as well.

We can treat the starting point, all the gas stations, and the destination as points on a number line. This allows us to calculate distances between consecutive points using a single loop.

However, the destination `x` is different from the gas stations. Since we cannot refuel there, the car must travel from the last gas station to `x` and then back to the same gas station using a single tank of fuel.

Therefore, the distance between the last gas station and the destination must be counted twice. The maximum among all these required distances is the minimum possible tank capacity.

## Observations

- The gas station positions are already given in strictly increasing order, so no sorting is required.
- The car starts with a full tank, so the distance from `0` to the first gas station must be considered.
- At every gas station, the tank is refilled completely. Therefore, we only need to consider individual gaps between consecutive gas stations rather than their sum.
- There is no gas station at `x`, so the final gap must be doubled to account for the outward and return journeys.
- On the return journey, all other gaps are traversed again, but the car can refuel at each station. These gaps do not need to be doubled.
- A tank smaller than the maximum required distance cannot complete the corresponding segment. A tank equal to that maximum can complete every segment. Hence, it is the minimum valid capacity.

If the station positions are `a1, a2, ..., an`, then:

$$
\text{Answer} = \max\left(a_1,\ a_2-a_1,\ \ldots,\ a_n-a_{n-1},\ 2(x-a_n)\right)
$$

---

## Approach 1: Store All Points in a Vector (Original Solution)

1. Read the number of gas stations `n` and the destination `x`.
2. Create a vector `points_arr` and insert `0` as the starting point.
3. Read all gas station positions and append them to the vector.
4. Append `x` as the destination, and update `n` to the size of the vector.
5. Initialise `max_distance_between_points` to `INT_MIN`.
6. Traverse the vector from index `1` to `n - 1`:
   - For every ordinary segment, calculate `points_arr[i] - points_arr[i - 1]`.
   - For the final segment, calculate `2 * (points_arr[i] - points_arr[i - 1])`.
   - Update `max_distance_between_points` with the maximum of its current value and the calculated distance.
7. Print `max_distance_between_points` as the minimum required tank capacity.

## Dry Run

### Example 1: The Final Round Trip Determines the Capacity

**Input:**

```text
1
3 10
2 5 7
```

Initially:

```text
n = 3, x = 10
Gas stations = [2, 5, 7]
points_arr = [0, 2, 5, 7, 10]
n = 5 (after including the starting point and destination)
max_distance_between_points = INT_MIN
```

The route can be represented as:

```text
Start       Station     Station    Station      Destination
  0 ----2------ 2 ----3---- 5 ----2--- 7 ----3------ 10
                                       <----3-------
```

| Iteration (`i`) | Points | Required Distance | Maximum Distance |
|---|---|---:|---:|
| 1 | 0 → 2 | 2 - 0 = 2 | 2 |
| 2 | 2 → 5 | 5 - 2 = 3 | 3 |
| 3 | 5 → 7 | 7 - 5 = 2 | 3 |
| 4 | 7 → 10 → 7 | 2 × (10 - 7) = 6 | 6 |

The largest ordinary gap is `3`, but the car needs `6` litres to reach the destination from the last station and return without refuelling.

With a capacity of `6` litres, the car reaches point `10` with `3` litres remaining and returns to point `7` with `0` litres remaining, where it can refuel again.

**Output:**

```text
6
```

### Example 2: An Ordinary Gap Determines the Capacity

**Input:**

```text
1
3 12
1 8 11
```

```text
points_arr = [0, 1, 8, 11, 12]
```

| Segment | Required Distance |
|---|---:|
| 0 → 1 | 1 |
| 1 → 8 | 7 |
| 8 → 11 | 3 |
| 11 → 12 → 11 | 2 |

Here, the largest gap is between gas stations at `1` and `8`, rather than the final round trip.

**Output:**

```text
7
```

## Solution (C++)

```cpp
#include <bits/stdc++.h>
using namespace std;

int main()
{
    int t; // Number of test cases
    cin >> t;
    while (t--)
    {
        long long n, x; // n: number of gas stations, x: destination point
        cin >> n >> x;
        vector<long long> points_arr; // Array to store points including start, gas stations, and destination
        points_arr.push_back(0); // Start point
        for (int i = 0; i < n; i++) // Loop through each gas station
        {
            long long point;
            cin >> point; // Read each gas station point
            points_arr.push_back(point); // Add gas station point to the array
        }
        points_arr.push_back(x); // Add destination point
        n = points_arr.size(); // Update n to include start, gas stations, and destination

        long long max_distance_between_points = INT_MIN; // Variable to store the maximum distance between consecutive points
        for (int i = 1; i < n; i++) // Loop through each point
        {
            if (i == n - 1) // If it's the last point (destination)
                max_distance_between_points =
                max(max_distance_between_points, 2 * (points_arr[i] - points_arr[i - 1])); // Consider the round trip distance
            else
                max_distance_between_points =
                max(max_distance_between_points, points_arr[i] - points_arr[i - 1]); // Consider the one-way distance
        }
        cout << max_distance_between_points << endl; // Output the minimum tank capacity needed
    }
    return 0;
}

// Time Complexity (TC): O(n) per test case
// Space Complexity (SC): O(n)
```

## Complexity Analysis

Here, `n` denotes the original number of gas stations.

### Time Complexity: O(n)

- Reading and inserting `n` gas stations takes amortized O(n) time in total.
- The vector contains `n + 2` points.
- Traversing the vector to calculate its `n + 1` consecutive gaps takes O(n) time.

Therefore, O(n) + O(n) = **O(n)** per test case.

### Space Complexity: O(n)

The vector `points_arr` stores `n + 2` points, including the starting point and destination. All other variables require constant space.

Therefore, the space complexity is **O(n)**.

---

## Approach 2: Space Optimization (Without Using a Vector)

### Intuition Behind the Optimization

In the original approach, we store all the points in a vector and then traverse it to calculate the maximum distance.

However, observe that for calculating any gap, we only need two values: the current point and the previous point. Once the gap has been calculated, the earlier points are no longer needed.

Since the stations are already given in increasing order, we can calculate each gap while reading the input itself. We only need to maintain:

- `previous_point`: the previous gas station position, initially `0`.
- `point`: the current gas station position.
- `max_distance_between_points`: the maximum required distance encountered so far.

After reading the last gas station, `previous_point` stores its position. We can directly calculate the final round-trip distance as `2 * (x - previous_point)` and update the maximum.

This eliminates the vector and the separate traversal while keeping the same underlying logic.

### Approach

1. Initialise `previous_point` and `max_distance_between_points` to `0`.
2. Read each gas station position into `point`.
3. Calculate the distance `point - previous_point` and update `max_distance_between_points`.
4. Update `previous_point` to the current station position.
5. After all stations have been processed, calculate the final round-trip distance `2 * (x - previous_point)` and update the maximum once more.
6. Print the minimum required tank capacity.

### Dry Run

Using the same input as Example 1:

```text
1
3 10
2 5 7
```

Initially, `previous_point = 0` and `max_distance_between_points = 0`.

| Current Station | Previous Point (Before Update) | Gap | Maximum Distance | Previous Point (After Update) |
|---:|---:|---:|---:|---:|
| 2 | 0 | 2 | 2 | 2 |
| 5 | 2 | 3 | 3 | 5 |
| 7 | 5 | 2 | 3 | 7 |

After the loop:

```text
previous_point = 7
Final round-trip distance = 2 * (10 - 7) = 6
max_distance_between_points = max(3, 6) = 6
```

**Output:**

```text
6
```

### Optimized Solution (C++)

```cpp
#include <bits/stdc++.h>
using namespace std;

int main()
{
    int t; // Number of test cases
    cin >> t;
    while (t--)
    {
        long long n, x; // n: number of gas stations, x: destination point
        cin >> n >> x;

        long long previous_point = 0; // Store the previous point, initially the starting point
        long long max_distance_between_points = 0; // Store the maximum required distance without refuelling

        for (int i = 0; i < n; i++) // Loop through each gas station
        {
            long long point;
            cin >> point; // Read the current gas station point

            max_distance_between_points =
                max(max_distance_between_points, point - previous_point); // Update the maximum one-way distance

            previous_point = point; // Update the previous point for the next gas station
        }

        max_distance_between_points =
            max(max_distance_between_points, 2 * (x - previous_point)); // Consider the round trip from the last gas station to the destination and back

        cout << max_distance_between_points << endl; // Output the minimum tank capacity needed
    }
    return 0;
}

// Time Complexity (TC): O(n) per test case
// Space Complexity (SC): O(1)
```

### Complexity Analysis

**Time Complexity: O(n)**

All `n` stations are processed once, with constant work per station. Calculating the final round-trip distance takes O(1) time. The overall time complexity remains O(n), which is asymptotically optimal because the input stations must be read.

**Space Complexity: O(1)**

Only a fixed number of variables is used, regardless of the number of gas stations. No additional vector is required.

---

## Complexity Comparison

| Parameter | Original Solution | Optimized Solution |
|---|---|---|
| Approach | Store all points and calculate gaps | Calculate gaps while reading input |
| Time Complexity | O(n) | O(n) |
| Space Complexity | O(n) | O(1) |
| Additional Vector | Required | Not required |
| Separate Traversal After Input | Required | Not required |

Both approaches use the same greedy observation: the tank capacity must equal the largest distance that needs to be travelled without refuelling. The optimized approach improves space usage without changing the asymptotic time complexity.

---

[Back to 800 Rated Problems](./README.md)
