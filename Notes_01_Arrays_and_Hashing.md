# Topic 1: Arrays & Hashing — Detailed Notes

---

## 1. Core Concepts

### Arrays
An array is a contiguous block of memory storing elements of the same type, accessed by index in **O(1)** time.

**Key Properties:**
- Random access: `arr[i]` in O(1)
- Insertion/deletion at end: O(1) amortized (dynamic arrays)
- Insertion/deletion at arbitrary position: O(n) due to shifting
- Cache-friendly due to contiguous memory layout

### Hash Maps (Dictionaries)
A hash map stores key-value pairs, supporting average O(1) insert, lookup, and delete.

**How Hashing Works:**
```
key → hash_function(key) → index in internal array (bucket)
```

**Collision Resolution:**
1. **Chaining** — each bucket holds a linked list of entries
2. **Open Addressing** — probe for next available slot (linear, quadratic, double hashing)

**Hash Map Complexity:**
| Operation | Average | Worst (all collisions) |
|-----------|---------|----------------------|
| Insert    | O(1)    | O(n)                 |
| Lookup    | O(1)    | O(n)                 |
| Delete    | O(1)    | O(n)                 |

**Load Factor:** `λ = n / capacity`. When λ exceeds threshold (~0.75), the map rehashes (resize + reinsert all keys) → O(n) one-time cost.

### Hash Sets
A hash set is a hash map where you only care about keys (no values). Used for:
- Membership testing: "Is X in the set?" → O(1)
- Deduplication

---

## 2. Fundamental Patterns

### Pattern 1: Frequency Counting

Count occurrences of each element using a hash map.

```csharp
public int[] TopKFrequent(int[] nums, int k) {
    var count = new Dictionary<int, int>();
    foreach (int num in nums)
        count[num] = count.GetValueOrDefault(num) + 1;

    // Bucket sort: index = frequency, value = list of elements
    var buckets = new List<int>[nums.Length + 1];
    for (int i = 0; i < buckets.Length; i++)
        buckets[i] = new List<int>();

    foreach (var (num, freq) in count)
        buckets[freq].Add(num);

    var result = new List<int>();
    for (int i = buckets.Length - 1; i >= 0; i--) {
        foreach (int num in buckets[i]) {
            result.Add(num);
            if (result.Count == k) return result.ToArray();
        }
    }
    return result.ToArray();
}
```

**When to use:** "most frequent", "count of", "appears more than", "majority element".

---

### Pattern 2: Prefix Sum

Precompute cumulative sums to answer range-sum queries in O(1).

```
Array:      [a, b, c, d, e]
Prefix Sum: [0, a, a+b, a+b+c, a+b+c+d, a+b+c+d+e]

Sum(i..j) = prefix[j+1] - prefix[i]
```

```csharp
public long[] BuildPrefixSum(int[] nums) {
    var prefix = new long[nums.Length + 1];
    for (int i = 0; i < nums.Length; i++)
        prefix[i + 1] = prefix[i] + nums[i];
    return prefix;
}

// Range sum query [l, r] inclusive:
// answer = prefix[r + 1] - prefix[l]
```

**Key Insight for "Subarray Sum = K" (LC 560):**

If `prefix[j] - prefix[i] = k`, then subarray `nums[i..j-1]` has sum `k`.

Store prefix sums in a hash map to find complements in O(1):

```csharp
public int SubarraySum(int[] nums, int k) {
    int count = 0;
    long prefix = 0;
    var seen = new Dictionary<long, int> { { 0, 1 } }; // prefix_sum → count

    foreach (int num in nums) {
        prefix += num;
        // How many earlier prefix sums equal (prefix - k)?
        if (seen.ContainsKey(prefix - k))
            count += seen[prefix - k];
        seen[prefix] = seen.GetValueOrDefault(prefix) + 1;
    }
    return count;
}
```

**Variations:**
- **Contiguous Array (LC 525):** Replace 0 → -1, then find subarray with sum = 0
- **Subarray divisible by K:** Store `prefix % k` in map

---

### Pattern 3: Two-Sum Pattern (Complement Lookup)

Use a hash map to check if the complement of the current element exists.

```csharp
public int[] TwoSum(int[] nums, int target) {
    var seen = new Dictionary<int, int>(); // value → index
    for (int i = 0; i < nums.Length; i++) {
        int complement = target - nums[i];
        if (seen.ContainsKey(complement))
            return new int[] { seen[complement], i };
        seen[nums[i]] = i;
    }
    return Array.Empty<int>(); // no solution
}
```

**Generalization:**
- **3Sum:** Sort + fix one element + two-pointer on rest → O(n²)
- **4Sum II:** Split into 2 groups, compute all pair-sums for each, lookup complements → O(n²)

---

### Pattern 4: Index as Hash Key (Cyclic Sort / In-place Hashing)

When values are in range [1, n] or [0, n], use the array itself as a hash map.

**First Missing Positive (LC 41):**
```csharp
public int FirstMissingPositive(int[] nums) {
    int n = nums.Length;
    // Place each number at its "correct" index: nums[i] should be i+1
    for (int i = 0; i < n; i++) {
        while (nums[i] >= 1 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
            // Swap nums[i] to its correct position
            int correct = nums[i] - 1;
            (nums[i], nums[correct]) = (nums[correct], nums[i]);
        }
    }
    // First position where nums[i] != i+1 is the answer
    for (int i = 0; i < n; i++) {
        if (nums[i] != i + 1) return i + 1;
    }
    return n + 1;
}
```

---

### Pattern 5: Grouping by Key

Group elements by a derived key (sorted string, character count, etc.).

```csharp
public IList<IList<string>> GroupAnagrams(string[] strs) {
    var groups = new Dictionary<string, IList<string>>();
    foreach (string s in strs) {
        char[] chars = s.ToCharArray();
        Array.Sort(chars);
        string key = new string(chars); // sorted string as key
        if (!groups.ContainsKey(key))
            groups[key] = new List<string>();
        groups[key].Add(s);
    }
    return groups.Values.ToList<IList<string>>();
}
```

**Alternative key (avoids O(k log k) sort):**
```csharp
// Use character frequency as key — O(k) per word
var count = new int[26];
foreach (char c in s)
    count[c - 'a']++;
string key = string.Join(',', count); // e.g. "1,0,0,...,0"
```

---

## 3. Prefix Sum — Advanced

### 2D Prefix Sum

For a matrix, precompute a 2D prefix sum to answer sub-rectangle sum queries in O(1).

```
P[i][j] = sum of all elements in matrix[0..i-1][0..j-1]

P[i][j] = P[i-1][j] + P[i][j-1] - P[i-1][j-1] + matrix[i-1][j-1]

Sum of sub-rectangle (r1,c1) to (r2,c2):
= P[r2+1][c2+1] - P[r1][c2+1] - P[r2+1][c1] + P[r1][c1]
```

```csharp
public long[,] Build2DPrefix(int[][] matrix) {
    int m = matrix.Length, n = matrix[0].Length;
    var P = new long[m + 1, n + 1];
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++)
            P[i, j] = P[i - 1, j] + P[i, j - 1] - P[i - 1, j - 1] + matrix[i - 1][j - 1];
    return P;
}

// Query sub-rectangle (r1,c1) to (r2,c2):
// sum = P[r2+1, c2+1] - P[r1, c2+1] - P[r2+1, c1] + P[r1, c1]
```

### Difference Array

Used to efficiently apply range updates. If you need to add `val` to all elements in `[l, r]`:

```csharp
// Apply range update [l, r] with value val:
diff[l] += val;
if (r + 1 < diff.Length) diff[r + 1] -= val;

// Reconstruct final array via prefix sum:
for (int i = 1; i < diff.Length; i++)
    diff[i] += diff[i - 1];
```

---

## 4. Common Pitfalls

| Pitfall | Cause | Fix |
|---------|-------|-----|
| `KeyNotFoundException` | Accessing missing key with `dict[key]` | Use `ContainsKey()` or `TryGetValue()` or `GetValueOrDefault()` |
| Off-by-one in prefix sums | Forgetting `prefix[0] = 0` | Always allocate `new long[n + 1]` |
| Unhashable custom keys | Arrays/lists can't be dictionary keys | Use `string.Join(',', array)` or sorted string |
| Missing edge case: empty array | Not checking `nums.Length == 0` | Guard at start |
| `int` overflow in prefix sums | Sum exceeds 2³¹ - 1 | Use `long` for prefix arrays and accumulators |
| Modifying collection during iteration | Adding/removing from `Dictionary` in `foreach` | Iterate over `.Keys.ToList()` or use a separate list |

---

## 5. Complexity Cheat Sheet

| Operation | Array | Hash Map | Sorted Array |
|-----------|-------|----------|-------------|
| Access by index | O(1) | N/A | O(1) |
| Search | O(n) | O(1) avg | O(log n) |
| Insert | O(n)* | O(1) avg | O(n) |
| Delete | O(n) | O(1) avg | O(n) |
| Min/Max | O(n) | O(n) | O(1) |

*Append is O(1) amortized for dynamic arrays.

---

## 6. Key Takeaways for Interviews

1. **Always ask:** "Can I use extra space?" — a `Dictionary<,>` often converts O(n²) → O(n).
2. **Prefix sum + `Dictionary<long, int>`** is the go-to for any "subarray with property X" problem.
3. **When values are bounded [0..n]**, consider using the array itself as a hash (in-place marking).
4. **Frequency counting** is the first step in most "top K" or "majority" problems.
5. **Sorted strings** (`new string(s.ToCharArray().OrderBy(c => c).ToArray())`) or **`string.Join` of counts** make great dictionary keys for grouping.
6. **C# specifics:** Prefer `Dictionary<TKey, TValue>` over `Hashtable`. Use `HashSet<T>` for membership. Use `GetValueOrDefault()` (.NET 5+) for cleaner code.
