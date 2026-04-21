# Topic 2: Two Pointers & Sliding Window — Detailed Notes

---

## 1. Two Pointers — Core Concept

Two pointers is a technique where two index variables traverse a data structure (usually an array or string) to find pairs, subarrays, or partitions that satisfy a condition.

### Types of Two Pointers

| Type | Setup | Movement | Use Case |
|------|-------|----------|----------|
| **Opposite ends** | `left = 0, right = n-1` | Move inward | Sorted array pair search, palindrome check |
| **Same direction** | `slow = 0, fast = 0` | Fast moves ahead | Remove duplicates, linked list cycle |
| **Anchored** | Fix one, move others | Loop + two-pointer | 3Sum, multi-sum |

---

## 2. Opposite-End Two Pointers

### Template
```csharp
int left = 0, right = nums.Length - 1;
while (left < right) {
    if (/* condition met */)
        return result;
    else if (/* need bigger sum */)
        left++;
    else
        right--;
}
```

### Container With Most Water (LC 11)
```csharp
public int MaxArea(int[] height) {
    int left = 0, right = height.Length - 1;
    int maxWater = 0;

    while (left < right) {
        int w = right - left;
        int h = Math.Min(height[left], height[right]);
        maxWater = Math.Max(maxWater, w * h);

        // Move the shorter side inward (greedy: keep the taller side)
        if (height[left] < height[right]) left++;
        else right--;
    }
    return maxWater;
}
```
**Why it works:** Moving the taller pointer can only decrease width without guaranteeing more height. Moving the shorter pointer has a chance of finding a taller wall.

### 3Sum (LC 15)
```csharp
public IList<IList<int>> ThreeSum(int[] nums) {
    Array.Sort(nums);
    var result = new List<IList<int>>();

    for (int i = 0; i < nums.Length - 2; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) continue; // skip duplicates

        int left = i + 1, right = nums.Length - 1;
        int target = -nums[i];

        while (left < right) {
            int sum = nums[left] + nums[right];
            if (sum == target) {
                result.Add(new List<int> { nums[i], nums[left], nums[right] });
                while (left < right && nums[left] == nums[left + 1]) left++;   // skip dups
                while (left < right && nums[right] == nums[right - 1]) right--; // skip dups
                left++; right--;
            } else if (sum < target) left++;
            else right--;
        }
    }
    return result;
}
```

### Trapping Rain Water (LC 42) — Two Pointer Approach
```csharp
public int Trap(int[] height) {
    int left = 0, right = height.Length - 1;
    int leftMax = 0, rightMax = 0;
    int water = 0;

    while (left < right) {
        if (height[left] < height[right]) {
            leftMax = Math.Max(leftMax, height[left]);
            water += leftMax - height[left]; // water above bar at left
            left++;
        } else {
            rightMax = Math.Max(rightMax, height[right]);
            water += rightMax - height[right];
            right--;
        }
    }
    return water;
}
```
**Key Insight:** Water above position `i` = `min(leftMax, rightMax) - height[i]`. By always processing the smaller side, we know the other side has a wall at least as tall, so the bottleneck is determined.

---

## 3. Sliding Window — Core Concept

A sliding window maintains a contiguous subarray/substring by expanding and shrinking a window defined by `[left, right]`.

### When to Use
- "Find longest/shortest subarray/substring with condition X"
- "Find number of subarrays satisfying X"
- Contiguous elements with a constraint

### Two Types

| Type | Window Size | Template |
|------|-------------|----------|
| **Fixed size** | Known `k` | Expand to `k`, then slide |
| **Variable size** | Find optimal | Expand `right`, shrink `left` when invalid |

---

## 4. Variable-Size Sliding Window

### Template (Shrinkable Window)
```csharp
// Find LONGEST window where condition holds
int left = 0;
int result = 0;
// state variables (e.g., dictionary, counter)

for (int right = 0; right < s.Length; right++) {
    // EXPAND: add s[right] to window state

    while (/* window is INVALID */) {
        // SHRINK: remove s[left] from window state
        left++;
    }

    // UPDATE: window [left..right] is valid
    result = Math.Max(result, right - left + 1);
}
```

### Template (Find SHORTEST)
```csharp
int left = 0;
int result = int.MaxValue;

for (int right = 0; right < nums.Length; right++) {
    // EXPAND: add nums[right] to window state

    while (/* window is VALID */) {
        result = Math.Min(result, right - left + 1);
        // SHRINK: remove nums[left] from window state
        left++;
    }
}
```

**Critical Difference:**
- **Longest:** Shrink while invalid → update after shrink
- **Shortest:** Shrink while valid → update before shrink

---

### Longest Substring Without Repeating Characters (LC 3)
```csharp
public int LengthOfLongestSubstring(string s) {
    var charIndex = new Dictionary<char, int>(); // char → last seen index
    int left = 0, maxLen = 0;

    for (int right = 0; right < s.Length; right++) {
        if (charIndex.ContainsKey(s[right]) && charIndex[s[right]] >= left) {
            // Duplicate found inside window — jump left past the previous occurrence
            left = charIndex[s[right]] + 1;
        }
        charIndex[s[right]] = right;
        maxLen = Math.Max(maxLen, right - left + 1);
    }
    return maxLen;
}
```

### Minimum Window Substring (LC 76)
```csharp
public string MinWindow(string s, string t) {
    if (s.Length < t.Length) return "";

    var need = new Dictionary<char, int>();
    foreach (char c in t)
        need[c] = need.GetValueOrDefault(c) + 1;

    var window = new Dictionary<char, int>();
    int have = 0, required = need.Count; // distinct chars satisfied
    int left = 0, minLen = int.MaxValue, minStart = 0;

    for (int right = 0; right < s.Length; right++) {
        char c = s[right];
        window[c] = window.GetValueOrDefault(c) + 1;

        // Check if this char is now fully satisfied
        if (need.ContainsKey(c) && window[c] == need[c])
            have++;

        // Shrink while valid
        while (have == required) {
            if (right - left + 1 < minLen) {
                minLen = right - left + 1;
                minStart = left;
            }
            char leftChar = s[left];
            window[leftChar]--;
            if (need.ContainsKey(leftChar) && window[leftChar] < need[leftChar])
                have--;
            left++;
        }
    }
    return minLen == int.MaxValue ? "" : s.Substring(minStart, minLen);
}
```

### Longest Repeating Character Replacement (LC 424)
```csharp
public int CharacterReplacement(string s, int k) {
    var count = new int[26];
    int left = 0, maxFreq = 0, maxLen = 0;

    for (int right = 0; right < s.Length; right++) {
        count[s[right] - 'A']++;
        maxFreq = Math.Max(maxFreq, count[s[right] - 'A']);

        // Window length - maxFreq = chars that need replacing
        // If replacements needed > k, shrink
        while ((right - left + 1) - maxFreq > k) {
            count[s[left] - 'A']--;
            left++;
        }
        maxLen = Math.Max(maxLen, right - left + 1);
    }
    return maxLen;
}
```
**Key Insight:** We don't need to update `maxFreq` when shrinking. A smaller `maxFreq` can never produce a longer window.

---

## 5. Fixed-Size Sliding Window

### Template
```csharp
// Compute something for every window of size k
for (int i = 0; i < nums.Length; i++) {
    // Add nums[i] to window

    if (i >= k) {
        // Remove nums[i - k] from window (element that just slid out)
    }

    if (i >= k - 1) {
        // Window is fully formed — record result
    }
}
```

### Sliding Window Maximum (LC 239)
```csharp
public int[] MaxSlidingWindow(int[] nums, int k) {
    var result = new int[nums.Length - k + 1];
    var deque = new LinkedList<int>(); // stores indices, front = max

    for (int i = 0; i < nums.Length; i++) {
        // Remove indices outside window
        while (deque.Count > 0 && deque.First.Value <= i - k)
            deque.RemoveFirst();

        // Remove smaller elements from back (they'll never be max)
        while (deque.Count > 0 && nums[deque.Last.Value] <= nums[i])
            deque.RemoveLast();

        deque.AddLast(i);

        if (i >= k - 1)
            result[i - k + 1] = nums[deque.First.Value];
    }
    return result;
}
```
This uses a **monotonic decreasing deque** — the front always holds the index of the current window maximum.

---

## 6. Advanced Pattern: "Exactly K" via "At Most K"

**Problem:** Count subarrays with **exactly K** distinct elements.

**Trick:** `exactly(K) = atMost(K) - atMost(K - 1)`

```csharp
// Subarrays with K Different Integers (LC 992)
public int SubarraysWithKDistinct(int[] nums, int k) {
    return AtMost(nums, k) - AtMost(nums, k - 1);
}

private int AtMost(int[] nums, int k) {
    var count = new Dictionary<int, int>();
    int left = 0, result = 0;

    for (int right = 0; right < nums.Length; right++) {
        count[nums[right]] = count.GetValueOrDefault(nums[right]) + 1;

        while (count.Count > k) {
            count[nums[left]]--;
            if (count[nums[left]] == 0)
                count.Remove(nums[left]);
            left++;
        }
        // All subarrays ending at right with ≤ k distinct = right - left + 1
        result += right - left + 1;
    }
    return result;
}
```

---

## 7. Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Shrinking condition wrong (longest vs shortest) | Longest: shrink while **invalid**. Shortest: shrink while **valid** |
| Forgetting to update state when shrinking `left` | Always mirror expand/shrink operations |
| Off-by-one with fixed window | Window is formed at `i >= k - 1`, not `i >= k` |
| Not handling empty string / array | Guard `if (s.Length == 0) return 0;` |
| Using `Dictionary.Remove` incorrectly | Only remove when count drops to 0 |
| Duplicate skipping in 3Sum | Skip `nums[i] == nums[i-1]` for outer loop, inner skips after a match |

---

## 8. Complexity Summary

| Problem | Time | Space |
|---------|------|-------|
| Two Sum (sorted) | O(n) | O(1) |
| 3Sum | O(n²) | O(1) extra |
| Trapping Rain Water | O(n) | O(1) |
| Longest Substring (no repeats) | O(n) | O(min(n, charset)) |
| Minimum Window Substring | O(n + m) | O(m) |
| Sliding Window Maximum | O(n) | O(k) |
| Subarrays with K Distinct | O(n) | O(n) |

---

## 9. Key Takeaways

1. **Sorted array + pair search** → opposite-end two pointers.
2. **"Longest subarray/substring with constraint"** → variable-size sliding window (shrink while invalid).
3. **"Shortest subarray with constraint"** → variable-size sliding window (shrink while valid).
4. **"Exactly K"** = `atMost(K) - atMost(K - 1)` — powerful decomposition.
5. **Monotonic deque** = the key data structure for sliding window min/max.
6. **`maxFreq` optimization** (LC 424): you don't need to recalculate max frequency when shrinking — it can only grow for a longer answer.
