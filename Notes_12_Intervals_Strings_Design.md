# Topic 12: Intervals, Strings & Design — Detailed Notes

---

# Part A: Intervals

## 1. Core Concept

An **interval** is a pair `[start, end]`. Common operations: merge, insert, find overlaps, calculate gaps.

**Two intervals `[a, b]` and `[c, d]` overlap if and only if:** `a <= d && c <= b` (or equivalently, `max(a,c) <= min(b,d)`).

---

## 2. Key Patterns

### Merge Intervals (LC 56)
```csharp
public int[][] Merge(int[][] intervals) {
    Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0])); // sort by start
    var merged = new List<int[]>();

    foreach (var interval in intervals) {
        if (merged.Count > 0 && merged[^1][1] >= interval[0]) {
            // Overlapping — extend the end
            merged[^1][1] = Math.Max(merged[^1][1], interval[1]);
        } else {
            merged.Add(new int[] { interval[0], interval[1] });
        }
    }
    return merged.ToArray();
}
```

### Insert Interval (LC 57)
```csharp
public int[][] Insert(int[][] intervals, int[] newInterval) {
    var result = new List<int[]>();
    int i = 0, n = intervals.Length;

    // Add all intervals ending before newInterval starts
    while (i < n && intervals[i][1] < newInterval[0])
        result.Add(intervals[i++]);

    // Merge overlapping intervals
    while (i < n && intervals[i][0] <= newInterval[1]) {
        newInterval[0] = Math.Min(newInterval[0], intervals[i][0]);
        newInterval[1] = Math.Max(newInterval[1], intervals[i][1]);
        i++;
    }
    result.Add(newInterval);

    // Add remaining
    while (i < n)
        result.Add(intervals[i++]);

    return result.ToArray();
}
```

### Interval List Intersections (LC 986)
```csharp
public int[][] IntervalIntersection(int[][] firstList, int[][] secondList) {
    var result = new List<int[]>();
    int i = 0, j = 0;

    while (i < firstList.Length && j < secondList.Length) {
        int lo = Math.Max(firstList[i][0], secondList[j][0]);
        int hi = Math.Min(firstList[i][1], secondList[j][1]);

        if (lo <= hi)
            result.Add(new int[] { lo, hi });

        // Advance the interval that ends first
        if (firstList[i][1] < secondList[j][1]) i++;
        else j++;
    }
    return result.ToArray();
}
```

### Sweep Line Pattern — My Calendar III (LC 732)
```csharp
public class MyCalendarThree {
    private SortedDictionary<int, int> _timeline = new();

    public int Book(int start, int end) {
        _timeline[start] = _timeline.GetValueOrDefault(start) + 1;
        _timeline[end] = _timeline.GetValueOrDefault(end) - 1;

        int active = 0, maxK = 0;
        foreach (var count in _timeline.Values) {
            active += count;
            maxK = Math.Max(maxK, active);
        }
        return maxK;
    }
}
```

**Sweep Line Idea:** Mark `+1` at start, `-1` at end. Scan left-to-right accumulating active count. Maximum active = answer.

---

# Part B: String Patterns & Pattern Matching

## 3. Core Techniques

### Palindrome Check
```csharp
public bool IsPalindrome(string s, int left, int right) {
    while (left < right) {
        if (s[left] != s[right]) return false;
        left++; right--;
    }
    return true;
}
```

### Expand Around Center (Longest Palindromic Substring — LC 5)
```csharp
public string LongestPalindrome(string s) {
    int start = 0, maxLen = 0;

    for (int i = 0; i < s.Length; i++) {
        // Odd length palindromes
        Expand(s, i, i, ref start, ref maxLen);
        // Even length palindromes
        Expand(s, i, i + 1, ref start, ref maxLen);
    }
    return s.Substring(start, maxLen);
}

private void Expand(string s, int left, int right, ref int start, ref int maxLen) {
    while (left >= 0 && right < s.Length && s[left] == s[right]) {
        if (right - left + 1 > maxLen) {
            start = left;
            maxLen = right - left + 1;
        }
        left--; right++;
    }
}
```

---

## 4. Key String Problems

### Text Justification (LC 68) — Google Favorite
```csharp
public IList<string> FullJustify(string[] words, int maxWidth) {
    var result = new List<string>();
    int i = 0;

    while (i < words.Length) {
        // Determine how many words fit in this line
        int lineLen = words[i].Length;
        int j = i + 1;
        while (j < words.Length && lineLen + 1 + words[j].Length <= maxWidth) {
            lineLen += 1 + words[j].Length;
            j++;
        }

        int numWords = j - i;
        int totalSpaces = maxWidth - (lineLen - (numWords - 1)); // total chars without any spaces

        // Recalculate: sum of word lengths
        int wordChars = 0;
        for (int k = i; k < j; k++) wordChars += words[k].Length;
        totalSpaces = maxWidth - wordChars;

        var sb = new System.Text.StringBuilder();

        if (j == words.Length || numWords == 1) {
            // Last line or single word: left-justify
            for (int k = i; k < j; k++) {
                if (k > i) sb.Append(' ');
                sb.Append(words[k]);
            }
            while (sb.Length < maxWidth) sb.Append(' ');
        } else {
            // Middle lines: distribute spaces evenly
            int gaps = numWords - 1;
            int spacePerGap = totalSpaces / gaps;
            int extraSpaces = totalSpaces % gaps;

            for (int k = i; k < j; k++) {
                if (k > i) {
                    int spaces = spacePerGap + (k - i <= extraSpaces ? 1 : 0);
                    sb.Append(new string(' ', spaces));
                }
                sb.Append(words[k]);
            }
        }

        result.Add(sb.ToString());
        i = j;
    }
    return result;
}
```

### Minimum Remove to Make Valid Parentheses (LC 1249)
```csharp
public string MinRemoveToMakeValid(string s) {
    var toRemove = new HashSet<int>();
    var stack = new Stack<int>(); // indices of unmatched '('

    for (int i = 0; i < s.Length; i++) {
        if (s[i] == '(') {
            stack.Push(i);
        } else if (s[i] == ')') {
            if (stack.Count > 0) stack.Pop();
            else toRemove.Add(i); // unmatched ')'
        }
    }
    while (stack.Count > 0) toRemove.Add(stack.Pop()); // unmatched '('

    var sb = new System.Text.StringBuilder();
    for (int i = 0; i < s.Length; i++)
        if (!toRemove.Contains(i)) sb.Append(s[i]);
    return sb.ToString();
}
```

### Find All Anagrams (LC 438)
```csharp
public IList<int> FindAnagrams(string s, string p) {
    var result = new List<int>();
    if (s.Length < p.Length) return result;

    var pCount = new int[26];
    var sCount = new int[26];
    foreach (char c in p) pCount[c - 'a']++;

    for (int i = 0; i < s.Length; i++) {
        sCount[s[i] - 'a']++;
        if (i >= p.Length) sCount[s[i - p.Length] - 'a']--;

        if (pCount.SequenceEqual(sCount))
            result.Add(i - p.Length + 1);
    }
    return result;
}
```

### KMP Algorithm (Pattern Matching)
```csharp
// Build failure function (partial match table)
public int[] BuildKMPTable(string pattern) {
    var table = new int[pattern.Length];
    int len = 0, i = 1;

    while (i < pattern.Length) {
        if (pattern[i] == pattern[len]) {
            len++;
            table[i] = len;
            i++;
        } else {
            if (len > 0) len = table[len - 1];
            else { table[i] = 0; i++; }
        }
    }
    return table;
}

public int KMPSearch(string text, string pattern) {
    var table = BuildKMPTable(pattern);
    int i = 0, j = 0;

    while (i < text.Length) {
        if (text[i] == pattern[j]) {
            i++; j++;
            if (j == pattern.Length) return i - j; // match found
        } else {
            if (j > 0) j = table[j - 1];
            else i++;
        }
    }
    return -1; // no match
}
```
**Time:** O(n + m), **Space:** O(m) — where n = text length, m = pattern length.

---

# Part C: Design Problems

## 5. Core Design Patterns

### LRU Cache (LC 146) — see Linked Lists notes

### Insert Delete GetRandom O(1) (LC 380)
```csharp
public class RandomizedSet {
    private List<int> _list = new();
    private Dictionary<int, int> _valToIndex = new();
    private Random _rand = new();

    public bool Insert(int val) {
        if (_valToIndex.ContainsKey(val)) return false;
        _valToIndex[val] = _list.Count;
        _list.Add(val);
        return true;
    }

    public bool Remove(int val) {
        if (!_valToIndex.ContainsKey(val)) return false;
        int idx = _valToIndex[val];
        int lastVal = _list[^1];

        // Swap with last element
        _list[idx] = lastVal;
        _valToIndex[lastVal] = idx;

        _list.RemoveAt(_list.Count - 1);
        _valToIndex.Remove(val);
        return true;
    }

    public int GetRandom() {
        return _list[_rand.Next(_list.Count)];
    }
}
```
**Key Insight:** `List` gives O(1) random access. `Dictionary` gives O(1) lookup. Swap-with-last gives O(1) removal.

### Time-Based Key-Value Store (LC 981)
```csharp
public class TimeMap {
    private Dictionary<string, List<(int timestamp, string value)>> _store = new();

    public void Set(string key, string value, int timestamp) {
        if (!_store.ContainsKey(key))
            _store[key] = new List<(int, string)>();
        _store[key].Add((timestamp, value));
    }

    public string Get(string key, int timestamp) {
        if (!_store.ContainsKey(key)) return "";
        var list = _store[key];

        // Binary search for largest timestamp <= given timestamp
        int lo = 0, hi = list.Count - 1;
        string result = "";

        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (list[mid].timestamp <= timestamp) {
                result = list[mid].value;
                lo = mid + 1;
            } else {
                hi = mid - 1;
            }
        }
        return result;
    }
}
```

### Snapshot Array (LC 1146)
```csharp
public class SnapshotArray {
    private List<(int snapId, int val)>[] _data;
    private int _snapId = 0;

    public SnapshotArray(int length) {
        _data = new List<(int, int)>[length];
        for (int i = 0; i < length; i++) {
            _data[i] = new List<(int, int)> { (0, 0) };
        }
    }

    public void Set(int index, int val) {
        var list = _data[index];
        if (list[^1].snapId == _snapId)
            list[^1] = (_snapId, val);
        else
            list.Add((_snapId, val));
    }

    public int Snap() => _snapId++;

    public int Get(int index, int snap_id) {
        var list = _data[index];
        // Binary search for last entry with snapId <= snap_id
        int lo = 0, hi = list.Count - 1;
        while (lo < hi) {
            int mid = lo + (hi - lo + 1) / 2;
            if (list[mid].snapId <= snap_id) lo = mid;
            else hi = mid - 1;
        }
        return list[lo].val;
    }
}
```

### LFU Cache (LC 460)
```csharp
public class LFUCache {
    private int _capacity, _minFreq;
    private Dictionary<int, (int val, int freq)> _keyMap = new();
    private Dictionary<int, LinkedList<int>> _freqMap = new();

    public LFUCache(int capacity) { _capacity = capacity; }

    public int Get(int key) {
        if (!_keyMap.ContainsKey(key)) return -1;
        var (val, freq) = _keyMap[key];
        UpdateFreq(key, freq);
        return val;
    }

    public void Put(int key, int value) {
        if (_capacity == 0) return;

        if (_keyMap.ContainsKey(key)) {
            var (_, freq) = _keyMap[key];
            _keyMap[key] = (value, freq);
            UpdateFreq(key, freq);
            return;
        }

        if (_keyMap.Count >= _capacity) {
            // Evict LFU (least frequently used, LRU among ties)
            var minList = _freqMap[_minFreq];
            int evictKey = minList.First.Value;
            minList.RemoveFirst();
            if (minList.Count == 0) _freqMap.Remove(_minFreq);
            _keyMap.Remove(evictKey);
        }

        _keyMap[key] = (value, 1);
        if (!_freqMap.ContainsKey(1))
            _freqMap[1] = new LinkedList<int>();
        _freqMap[1].AddLast(key);
        _minFreq = 1;
    }

    private void UpdateFreq(int key, int freq) {
        _freqMap[freq].Remove(key);
        if (_freqMap[freq].Count == 0) {
            _freqMap.Remove(freq);
            if (_minFreq == freq) _minFreq++;
        }

        int newFreq = freq + 1;
        _keyMap[key] = (_keyMap[key].val, newFreq);
        if (!_freqMap.ContainsKey(newFreq))
            _freqMap[newFreq] = new LinkedList<int>();
        _freqMap[newFreq].AddLast(key);
    }
}
```

### Design Hit Counter (LC 362)
```csharp
public class HitCounter {
    private Queue<int> _hits = new();

    public void Hit(int timestamp) {
        _hits.Enqueue(timestamp);
    }

    public int GetHits(int timestamp) {
        // Remove hits older than 300 seconds
        while (_hits.Count > 0 && _hits.Peek() <= timestamp - 300)
            _hits.Dequeue();
        return _hits.Count;
    }
}
```

For high-throughput (many hits at same timestamp), use circular array:
```csharp
public class HitCounter {
    private int[] _times = new int[300];
    private int[] _counts = new int[300];

    public void Hit(int timestamp) {
        int bucket = timestamp % 300;
        if (_times[bucket] != timestamp) {
            _times[bucket] = timestamp;
            _counts[bucket] = 1;
        } else {
            _counts[bucket]++;
        }
    }

    public int GetHits(int timestamp) {
        int total = 0;
        for (int i = 0; i < 300; i++)
            if (timestamp - _times[i] < 300)
                total += _counts[i];
        return total;
    }
}
```

---

## 6. Design Problem Framework

For interview design questions:

1. **Clarify requirements:** What operations? What time complexity?
2. **Choose data structures:** Match operations to DS capabilities.
3. **Handle edge cases:** Empty, full, duplicate keys.
4. **Analyze complexity:** State time/space for each operation.

| Common Combos | Operations Supported |
|---------------|---------------------|
| `List` + `Dictionary` | O(1) insert, delete, random access |
| `LinkedList` + `Dictionary` | O(1) insert, delete, ordered access (LRU) |
| `Dictionary<freq, LinkedList>` + `Dictionary<key, val>` | O(1) LFU operations |
| `List` + Binary Search | O(log n) time-based queries |
| `SortedDictionary` | O(log n) ordered operations, sweep line |

---

## 7. Key Takeaways

**Intervals:**
1. **Merge:** sort by start, extend end. **Schedule:** sort by end, pick first ending.
2. **Sweep line** (`+1` at start, `-1` at end) solves "max overlapping" problems.
3. **Two-pointer** on two sorted interval lists for intersections.

**Strings:**
4. **Palindromes:** expand from center gives O(n²). KMP/Manacher for O(n).
5. **Text Justification** (LC 68): Google loves this — careful with spacing math and edge cases.
6. **Anagram detection:** fixed-size sliding window with frequency arrays.

**Design:**
7. **LRU = Dict + LinkedList.** **LFU = Dict + frequency-bucketed LinkedLists.**
8. **O(1) Insert/Delete/GetRandom** = `List` + `Dictionary` + swap-with-last deletion.
9. **Snapshot/Time queries** = append-only list + binary search on version/timestamp.
