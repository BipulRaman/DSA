# Topic 3: Binary Search — Detailed Notes

---

## 1. Core Concept

Binary search eliminates half the search space each step, achieving **O(log n)** time on sorted/monotonic data.

**Precondition:** The search space must have a **monotonic property** — there's a boundary where a condition flips from false to true (or vice versa).

---

## 2. Templates

### Template 1: Find Exact Value
```csharp
public int BinarySearch(int[] nums, int target) {
    int left = 0, right = nums.Length - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2; // avoid overflow vs (left+right)/2

        if (nums[mid] == target)
            return mid;
        else if (nums[mid] < target)
            left = mid + 1;
        else
            right = mid - 1;
    }
    return -1; // not found
}
```

### Template 2: Find Left Boundary (First True)
"Find the **first** position where condition is true."

```csharp
// Returns the smallest index where condition(mid) is true
// If no such index, returns right + 1 (out of bounds)
int left = lo, right = hi;
while (left < right) {
    int mid = left + (right - left) / 2;
    if (Condition(mid))
        right = mid;      // mid could be the answer, search left
    else
        left = mid + 1;   // mid is not valid, discard it
}
return left; // left == right == first true position
```

### Template 3: Find Right Boundary (Last True)
"Find the **last** position where condition is true."

```csharp
int left = lo, right = hi;
while (left < right) {
    int mid = left + (right - left + 1) / 2; // round UP to avoid infinite loop
    if (Condition(mid))
        left = mid;        // mid could be the answer, search right
    else
        right = mid - 1;   // mid is not valid, discard it
}
return left; // left == right == last true position
```

**Critical:** When `left = mid`, use `mid = left + (right - left + 1) / 2` (ceiling) to prevent infinite loops.

---

## 3. C# Built-in Binary Search

```csharp
// Array.BinarySearch — returns index if found, otherwise ~insertionPoint
int idx = Array.BinarySearch(sortedArray, target);
if (idx < 0) {
    int insertPos = ~idx; // bitwise complement = insertion point
}

// List<T>.BinarySearch — same behavior
int idx = sortedList.BinarySearch(target);

// SortedSet / SortedDictionary — no direct BS, but can use GetViewBetween()
```

**Note:** `Array.BinarySearch` does NOT guarantee which duplicate is returned. For leftmost/rightmost, implement manually.

---

## 4. Classical Problems

### Search in Rotated Sorted Array (LC 33)
```csharp
public int Search(int[] nums, int target) {
    int left = 0, right = nums.Length - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;

        // Determine which half is sorted
        if (nums[left] <= nums[mid]) {
            // Left half is sorted
            if (nums[left] <= target && target < nums[mid])
                right = mid - 1;
            else
                left = mid + 1;
        } else {
            // Right half is sorted
            if (nums[mid] < target && target <= nums[right])
                left = mid + 1;
            else
                right = mid - 1;
        }
    }
    return -1;
}
```
**Key Insight:** At least one half is always sorted. Check if target falls in the sorted half.

### Find Minimum in Rotated Sorted Array (LC 153)
```csharp
public int FindMin(int[] nums) {
    int left = 0, right = nums.Length - 1;

    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] > nums[right])
            left = mid + 1;  // min is in right half
        else
            right = mid;     // mid could be the min
    }
    return nums[left];
}
```

### Find Peak Element (LC 162)
```csharp
public int FindPeakElement(int[] nums) {
    int left = 0, right = nums.Length - 1;

    while (left < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] > nums[mid + 1])
            right = mid;     // peak is at mid or to its left
        else
            left = mid + 1;  // peak is to the right
    }
    return left;
}
```
**Why it works:** If `nums[mid] < nums[mid+1]`, there must be a peak to the right (the sequence is increasing, and the boundary is -∞).

### Median of Two Sorted Arrays (LC 4) — Google Favorite
```csharp
public double FindMedianSortedArrays(int[] nums1, int[] nums2) {
    // Always binary search on the smaller array
    if (nums1.Length > nums2.Length)
        return FindMedianSortedArrays(nums2, nums1);

    int m = nums1.Length, n = nums2.Length;
    int left = 0, right = m;

    while (left <= right) {
        int i = left + (right - left) / 2;   // partition in nums1
        int j = (m + n + 1) / 2 - i;          // partition in nums2

        int maxLeft1 = (i == 0) ? int.MinValue : nums1[i - 1];
        int minRight1 = (i == m) ? int.MaxValue : nums1[i];
        int maxLeft2 = (j == 0) ? int.MinValue : nums2[j - 1];
        int minRight2 = (j == n) ? int.MaxValue : nums2[j];

        if (maxLeft1 <= minRight2 && maxLeft2 <= minRight1) {
            // Found correct partition
            if ((m + n) % 2 == 1)
                return Math.Max(maxLeft1, maxLeft2);
            else
                return (Math.Max(maxLeft1, maxLeft2) + Math.Min(minRight1, minRight2)) / 2.0;
        } else if (maxLeft1 > minRight2) {
            right = i - 1;
        } else {
            left = i + 1;
        }
    }
    throw new ArgumentException("Input arrays are not sorted");
}
```
**Time:** O(log(min(m, n)))

---

## 5. Binary Search on Answer

Instead of searching in the array, binary search on the **answer space** and validate each candidate.

### Pattern
```csharp
int left = minPossibleAnswer, right = maxPossibleAnswer;
while (left < right) {
    int mid = left + (right - left) / 2;
    if (IsFeasible(mid))
        right = mid;      // try smaller answer
    else
        left = mid + 1;   // need bigger answer
}
return left;
```

### Koko Eating Bananas (LC 875)
```csharp
public int MinEatingSpeed(int[] piles, int h) {
    int left = 1, right = piles.Max();

    while (left < right) {
        int mid = left + (right - left) / 2;
        if (CanFinish(piles, mid, h))
            right = mid;
        else
            left = mid + 1;
    }
    return left;
}

private bool CanFinish(int[] piles, int speed, int h) {
    long hours = 0;
    foreach (int pile in piles)
        hours += (pile + speed - 1) / speed; // ceiling division
    return hours <= h;
}
```

### Split Array Largest Sum (LC 410)
```csharp
public int SplitArray(int[] nums, int k) {
    int left = nums.Max();           // min possible = max single element
    long right = nums.Sum();         // max possible = sum of all

    while (left < right) {
        int mid = (int)(left + (right - left) / 2);
        if (CanSplit(nums, k, mid))
            right = mid;
        else
            left = mid + 1;
    }
    return left;
}

private bool CanSplit(int[] nums, int k, int maxSum) {
    int splits = 1;
    long currentSum = 0;
    foreach (int num in nums) {
        if (currentSum + num > maxSum) {
            splits++;
            currentSum = num;
            if (splits > k) return false;
        } else {
            currentSum += num;
        }
    }
    return true;
}
```

---

## 6. Binary Search on 2D Matrix

### Search a 2D Matrix II (LC 240) — Staircase Search
```csharp
public bool SearchMatrix(int[][] matrix, int target) {
    int row = 0, col = matrix[0].Length - 1; // start top-right

    while (row < matrix.Length && col >= 0) {
        if (matrix[row][col] == target)
            return true;
        else if (matrix[row][col] > target)
            col--;                            // eliminate column
        else
            row++;                            // eliminate row
    }
    return false;
}
```
**Time:** O(m + n) — not binary search per se, but exploits sorted rows and columns.

---

## 7. Common Pitfalls

| Pitfall | Cause | Fix |
|---------|-------|-----|
| Integer overflow in `(left + right) / 2` | Large `left` and `right` | Use `left + (right - left) / 2` |
| Infinite loop | `left = mid` with floor division | Use ceiling: `left + (right - left + 1) / 2` |
| Off-by-one | Wrong `<=` vs `<` in while condition | `left <= right` for exact search; `left < right` for boundary search |
| Wrong sorted half in rotated array | Not handling `nums[left] == nums[mid]` | Use `<=` for left-sorted check |
| Ceiling division wrong | `pile / speed` truncates | Use `(pile + speed - 1) / speed` |

---

## 8. Decision Guide

```
Is the data sorted or has a monotonic property?
├── YES
│   ├── Looking for exact value? → Template 1 (left <= right)
│   ├── Looking for first/left boundary? → Template 2 (right = mid)
│   ├── Looking for last/right boundary? → Template 3 (left = mid, ceiling)
│   └── Rotated array? → Identify sorted half, then narrow
├── Searching for optimal value?
│   └── Binary search on answer + feasibility check
└── 2D matrix with sorted rows/cols?
    └── Staircase search from top-right
```

---

## 9. Key Takeaways

1. **`mid = left + (right - left) / 2`** — always use this to prevent overflow.
2. **Binary search on answer** is the most powerful pattern — recognize "minimize the maximum" or "maximize the minimum" phrasing.
3. **The feasibility function** is usually greedy — O(n) scan to check if a candidate answer works.
4. **For boundary search**, the while condition is `left < right` (converges to one element).
5. **Rotated arrays** still have one sorted half — use that to decide which side to search.
6. **Know `Array.BinarySearch`** but be aware it doesn't find leftmost/rightmost duplicates.
