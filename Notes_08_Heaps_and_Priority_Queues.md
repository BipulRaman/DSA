# Topic 8: Heaps & Priority Queues — Detailed Notes

---

## 1. Core Concept

A **heap** is a complete binary tree satisfying the heap property:
- **Min-heap:** Parent ≤ children → root is the minimum
- **Max-heap:** Parent ≥ children → root is the maximum

### Array Representation
A heap is stored as an array (0-indexed):
- Parent of `i`: `(i - 1) / 2`
- Left child of `i`: `2 * i + 1`
- Right child of `i`: `2 * i + 2`

### Complexity
| Operation | Time |
|-----------|------|
| Insert (Enqueue) | O(log n) |
| Extract Min/Max (Dequeue) | O(log n) |
| Peek | O(1) |
| Build heap from array | O(n) |
| Search | O(n) |

---

## 2. C# Priority Queue

.NET 6+ provides `PriorityQueue<TElement, TPriority>`:

```csharp
// Min-heap by default (smallest priority dequeued first)
var minHeap = new PriorityQueue<string, int>();
minHeap.Enqueue("task1", 3);
minHeap.Enqueue("task2", 1);
minHeap.Enqueue("task3", 2);

string top = minHeap.Dequeue();   // "task2" (priority 1)
minHeap.Peek();                    // peek without removing
int count = minHeap.Count;

// Max-heap: use Comparer<int>.Create((a, b) => b.CompareTo(a))
var maxHeap = new PriorityQueue<string, int>(Comparer<int>.Create((a, b) => b - a));

// Or negate priorities for max-heap with default comparer
maxHeap.Enqueue("task1", -3); // treat -priority as the key
```

**Important:** C# `PriorityQueue` does NOT support `DecreaseKey` or removal of arbitrary elements. For those, use workarounds (lazy deletion or `SortedSet`).

### Workaround: SortedSet as a Heap
```csharp
// SortedSet supports removal and custom ordering
// Need a unique key to avoid duplicate issues
var set = new SortedSet<(int priority, int id)>();
set.Add((5, 0));
set.Add((2, 1));
var min = set.Min; // (2, 1)
set.Remove(set.Min); // extract min
```

---

## 3. Patterns

### Pattern 1: Top-K Elements

**Approach:** Use a min-heap of size K. Process all elements; the heap retains the K largest.

```csharp
// Kth Largest Element (LC 215)
public int FindKthLargest(int[] nums, int k) {
    var minHeap = new PriorityQueue<int, int>(); // min-heap

    foreach (int num in nums) {
        minHeap.Enqueue(num, num);
        if (minHeap.Count > k)
            minHeap.Dequeue(); // remove smallest
    }
    return minHeap.Peek(); // kth largest = smallest in heap of size k
}
```
**Time:** O(n log k), **Space:** O(k)

**Alternative — Quickselect:** O(n) average, O(n²) worst. Use for better average perf.

```csharp
// Quickselect for Kth Largest
public int FindKthLargest(int[] nums, int k) {
    int target = nums.Length - k; // kth largest = (n-k)th smallest in sorted
    return QuickSelect(nums, 0, nums.Length - 1, target);
}

private int QuickSelect(int[] nums, int lo, int hi, int target) {
    int pivot = nums[hi];
    int i = lo;
    for (int j = lo; j < hi; j++) {
        if (nums[j] <= pivot) {
            (nums[i], nums[j]) = (nums[j], nums[i]);
            i++;
        }
    }
    (nums[i], nums[hi]) = (nums[hi], nums[i]);

    if (i == target) return nums[i];
    else if (i < target) return QuickSelect(nums, i + 1, hi, target);
    else return QuickSelect(nums, lo, i - 1, target);
}
```

### Pattern 2: Two Heaps (Median)

**Find Median from Data Stream (LC 295):**

Maintain two heaps:
- **Max-heap** for the lower half
- **Min-heap** for the upper half

```csharp
public class MedianFinder {
    // Max-heap for lower half (negate values for max behavior)
    private PriorityQueue<int, int> _lo = new(Comparer<int>.Create((a, b) => b - a));
    // Min-heap for upper half
    private PriorityQueue<int, int> _hi = new();

    public void AddNum(int num) {
        _lo.Enqueue(num, num); // add to lower half

        // Balance: ensure lo's max ≤ hi's min
        int loMax = _lo.Dequeue();
        _hi.Enqueue(loMax, loMax);

        // Keep sizes balanced (lo can be 1 larger)
        if (_hi.Count > _lo.Count) {
            int hiMin = _hi.Dequeue();
            _lo.Enqueue(hiMin, hiMin);
        }
    }

    public double FindMedian() {
        if (_lo.Count > _hi.Count)
            return _lo.Peek();
        return (_lo.Peek() + _hi.Peek()) / 2.0;
    }
}
```

**Invariant:** `_lo.Count` is either equal to or one more than `_hi.Count`. Median is `_lo.Peek()` (odd total) or average of both peeks (even total).

### Pattern 3: Merge K Sorted Streams

```csharp
// Merge K Sorted Lists (LC 23) — see also Linked Lists notes
public ListNode MergeKLists(ListNode[] lists) {
    var pq = new PriorityQueue<ListNode, int>();
    foreach (var list in lists)
        if (list != null) pq.Enqueue(list, list.val);

    var dummy = new ListNode(0);
    var curr = dummy;
    while (pq.Count > 0) {
        var node = pq.Dequeue();
        curr.next = node;
        curr = curr.next;
        if (node.next != null)
            pq.Enqueue(node.next, node.next.val);
    }
    return dummy.next;
}
```

### Pattern 4: Greedy Scheduling

**Task Scheduler (LC 621):**
```csharp
public int LeastInterval(char[] tasks, int n) {
    var freq = new int[26];
    foreach (char t in tasks) freq[t - 'A']++;

    var maxHeap = new PriorityQueue<int, int>(Comparer<int>.Create((a, b) => b - a));
    foreach (int f in freq)
        if (f > 0) maxHeap.Enqueue(f, f);

    var cooldown = new Queue<(int count, int availableAt)>();
    int time = 0;

    while (maxHeap.Count > 0 || cooldown.Count > 0) {
        time++;

        if (maxHeap.Count > 0) {
            int cnt = maxHeap.Dequeue() - 1;
            if (cnt > 0)
                cooldown.Enqueue((cnt, time + n));
        }

        if (cooldown.Count > 0 && cooldown.Peek().availableAt == time) {
            var (cnt, _) = cooldown.Dequeue();
            maxHeap.Enqueue(cnt, cnt);
        }
    }
    return time;
}
```

### Pattern 5: Reorganize / Greedy Placement

**Reorganize String (LC 767):**
```csharp
public string ReorganizeString(string s) {
    var freq = new int[26];
    foreach (char c in s) freq[c - 'a']++;

    var maxHeap = new PriorityQueue<(char ch, int count), int>(
        Comparer<int>.Create((a, b) => b - a));

    for (int i = 0; i < 26; i++)
        if (freq[i] > 0)
            maxHeap.Enqueue(((char)('a' + i), freq[i]), freq[i]);

    var result = new System.Text.StringBuilder();
    (char ch, int count) prev = ('\0', 0);

    while (maxHeap.Count > 0) {
        var (ch, count) = maxHeap.Dequeue();
        result.Append(ch);

        // Re-enqueue previous character (was held back one turn)
        if (prev.count > 0)
            maxHeap.Enqueue(prev, prev.count);

        prev = (ch, count - 1);
    }

    return result.Length == s.Length ? result.ToString() : "";
}
```

---

## 4. Advanced: Smallest Range Covering K Lists (LC 632)

```csharp
public int[] SmallestRange(IList<IList<int>> nums) {
    // Min-heap: (value, listIndex, elementIndex)
    var pq = new PriorityQueue<(int val, int list, int idx), int>();
    int curMax = int.MinValue;

    // Initialize with first element of each list
    for (int i = 0; i < nums.Count; i++) {
        pq.Enqueue((nums[i][0], i, 0), nums[i][0]);
        curMax = Math.Max(curMax, nums[i][0]);
    }

    int bestLeft = 0, bestRight = int.MaxValue;

    while (pq.Count == nums.Count) { // must cover all lists
        var (val, list, idx) = pq.Dequeue();

        // Current range: [val, curMax]
        if (curMax - val < bestRight - bestLeft) {
            bestLeft = val;
            bestRight = curMax;
        }

        // Advance the list that had the min
        if (idx + 1 < nums[list].Count) {
            int next = nums[list][idx + 1];
            pq.Enqueue((next, list, idx + 1), next);
            curMax = Math.Max(curMax, next);
        }
        // else: this list is exhausted, loop ends (pq.Count < nums.Count)
    }
    return new int[] { bestLeft, bestRight };
}
```

---

## 5. Heap vs SortedSet vs PriorityQueue

| Feature | `PriorityQueue<T,P>` | `SortedSet<T>` |
|---------|----------------------|----------------|
| Min/Max peek | O(1) | O(log n) via `.Min/.Max` |
| Insert | O(log n) | O(log n) |
| Remove min/max | O(log n) | O(log n) |
| Remove arbitrary | Not supported | O(log n) ✓ |
| Decrease key | Not supported | Remove + re-add |
| Duplicates | Allowed | Not allowed (need unique key) |

---

## 6. Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Needing max-heap in C# | Use `Comparer<int>.Create((a, b) => b - a)` or negate priorities |
| `PriorityQueue` doesn't support `Remove(item)` | Use lazy deletion (mark as removed, skip on dequeue) |
| Tie-breaking in priority | Add a secondary key (e.g., sequence number, alphabetical order) |
| Heap size exceeding K in top-K | Always check `Count > k` after enqueue |
| Forgetting C# PriorityQueue is min-heap | Default: smallest priority comes out first |

---

## 7. Key Takeaways

1. **Top-K** → min-heap of size K (keeps K largest elements).
2. **Median** → two heaps: max-heap (lower) + min-heap (upper).
3. **Merge K sorted** → min-heap of K pointers, always extract smallest.
4. **Greedy scheduling** → max-heap by frequency, process most frequent first.
5. **C# specifics:** `PriorityQueue<TElement, TPriority>` (.NET 6+). Use `SortedSet` when you need arbitrary removal.
6. **Quickselect** is O(n) average for kth element — mention as an alternative to heap.
