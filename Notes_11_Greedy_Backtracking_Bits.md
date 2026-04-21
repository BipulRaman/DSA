# Topic 11: Greedy, Backtracking & Bit Manipulation — Detailed Notes

---

# Part A: Greedy Algorithms

## 1. Core Concept

A **greedy algorithm** makes the locally optimal choice at each step, hoping to find the global optimum. Greedy works when:
- **Greedy choice property:** A locally optimal choice leads to a globally optimal solution.
- **Optimal substructure:** The problem has optimal sub-solutions.

**How to prove greedy works:** Exchange argument — show that swapping any optimal solution's choice with the greedy choice doesn't worsen the result.

---

## 2. Key Patterns

### Pattern 1: Interval Scheduling

**Non-overlapping Intervals (LC 435) — Sort by end time:**
```csharp
public int EraseOverlapIntervals(int[][] intervals) {
    Array.Sort(intervals, (a, b) => a[1].CompareTo(b[1])); // sort by end
    int count = 0;
    int prevEnd = int.MinValue;

    foreach (var interval in intervals) {
        if (interval[0] >= prevEnd) {
            prevEnd = interval[1]; // keep this interval
        } else {
            count++; // remove this one (overlaps)
        }
    }
    return count;
}
```

**Why sort by end?** Finishing earliest leaves the most room for subsequent intervals.

**Meeting Rooms II (LC 253) — Min rooms needed:**
```csharp
public int MinMeetingRooms(int[][] intervals) {
    var starts = intervals.Select(i => i[0]).OrderBy(x => x).ToArray();
    var ends = intervals.Select(i => i[1]).OrderBy(x => x).ToArray();

    int rooms = 0, maxRooms = 0, e = 0;
    for (int s = 0; s < starts.Length; s++) {
        if (starts[s] < ends[e]) {
            rooms++;
        } else {
            e++;
        }
        maxRooms = Math.Max(maxRooms, rooms);
    }
    return maxRooms;
}
```

### Pattern 2: Jump Game Greedy

**Jump Game (LC 55):**
```csharp
public bool CanJump(int[] nums) {
    int maxReach = 0;
    for (int i = 0; i < nums.Length; i++) {
        if (i > maxReach) return false; // can't reach this position
        maxReach = Math.Max(maxReach, i + nums[i]);
    }
    return true;
}
```

**Jump Game II (LC 45) — Minimum jumps:**
```csharp
public int Jump(int[] nums) {
    int jumps = 0, curEnd = 0, farthest = 0;

    for (int i = 0; i < nums.Length - 1; i++) {
        farthest = Math.Max(farthest, i + nums[i]);
        if (i == curEnd) {
            jumps++;
            curEnd = farthest;
        }
    }
    return jumps;
}
```

### Pattern 3: Partition Labels (LC 763)
```csharp
public IList<int> PartitionLabels(string s) {
    var lastIndex = new int[26];
    for (int i = 0; i < s.Length; i++)
        lastIndex[s[i] - 'a'] = i;

    var result = new List<int>();
    int start = 0, end = 0;

    for (int i = 0; i < s.Length; i++) {
        end = Math.Max(end, lastIndex[s[i] - 'a']);
        if (i == end) {
            result.Add(end - start + 1);
            start = end + 1;
        }
    }
    return result;
}
```

### Pattern 4: Gas Station (LC 134)
```csharp
public int CanCompleteCircuit(int[] gas, int[] cost) {
    int totalGas = 0, currentGas = 0, startStation = 0;

    for (int i = 0; i < gas.Length; i++) {
        totalGas += gas[i] - cost[i];
        currentGas += gas[i] - cost[i];

        if (currentGas < 0) {
            startStation = i + 1; // reset: can't start from any station before i+1
            currentGas = 0;
        }
    }
    return totalGas >= 0 ? startStation : -1;
}
```

### Pattern 5: Candy (LC 135) — Two-pass Greedy
```csharp
public int Candy(int[] ratings) {
    int n = ratings.Length;
    var candies = new int[n];
    Array.Fill(candies, 1);

    // Left pass: if right neighbor has higher rating, give more than left
    for (int i = 1; i < n; i++)
        if (ratings[i] > ratings[i - 1])
            candies[i] = candies[i - 1] + 1;

    // Right pass: if left neighbor has higher rating, ensure more than right
    for (int i = n - 2; i >= 0; i--)
        if (ratings[i] > ratings[i + 1])
            candies[i] = Math.Max(candies[i], candies[i + 1] + 1);

    return candies.Sum();
}
```

---

# Part B: Backtracking

## 3. Core Concept

**Backtracking** is a systematic way to explore all potential solutions by building candidates incrementally and abandoning a candidate ("backtracking") as soon as it's determined that it cannot lead to a valid solution.

### Template
```csharp
void Backtrack(/* state, choices, result */) {
    if (/* goal reached */) {
        result.Add(/* current solution */);
        return;
    }

    foreach (var choice in choices) {
        if (/* invalid choice */) continue; // pruning

        // Make choice
        state.Add(choice);

        // Recurse
        Backtrack(state, choices, result);

        // Undo choice (backtrack)
        state.RemoveAt(state.Count - 1);
    }
}
```

---

## 4. Key Problems

### Subsets (LC 78) — Include / Exclude
```csharp
public IList<IList<int>> Subsets(int[] nums) {
    var result = new List<IList<int>>();
    Backtrack(nums, 0, new List<int>(), result);
    return result;
}

private void Backtrack(int[] nums, int start, List<int> current, List<IList<int>> result) {
    result.Add(new List<int>(current)); // add copy of current subset

    for (int i = start; i < nums.Length; i++) {
        current.Add(nums[i]);
        Backtrack(nums, i + 1, current, result);
        current.RemoveAt(current.Count - 1);
    }
}
```

### Permutations (LC 46)
```csharp
public IList<IList<int>> Permute(int[] nums) {
    var result = new List<IList<int>>();
    Backtrack(nums, new List<int>(), new bool[nums.Length], result);
    return result;
}

private void Backtrack(int[] nums, List<int> current, bool[] used, List<IList<int>> result) {
    if (current.Count == nums.Length) {
        result.Add(new List<int>(current));
        return;
    }

    for (int i = 0; i < nums.Length; i++) {
        if (used[i]) continue;
        used[i] = true;
        current.Add(nums[i]);
        Backtrack(nums, current, used, result);
        current.RemoveAt(current.Count - 1);
        used[i] = false;
    }
}
```

### Combination Sum (LC 39) — Reuse allowed
```csharp
public IList<IList<int>> CombinationSum(int[] candidates, int target) {
    var result = new List<IList<int>>();
    Array.Sort(candidates);
    Backtrack(candidates, target, 0, new List<int>(), result);
    return result;
}

private void Backtrack(int[] candidates, int remaining, int start,
                       List<int> current, List<IList<int>> result) {
    if (remaining == 0) { result.Add(new List<int>(current)); return; }

    for (int i = start; i < candidates.Length; i++) {
        if (candidates[i] > remaining) break; // pruning (sorted)
        current.Add(candidates[i]);
        Backtrack(candidates, remaining - candidates[i], i, current, result);
        current.RemoveAt(current.Count - 1);
    }
}
```

### N-Queens (LC 51)
```csharp
public IList<IList<string>> SolveNQueens(int n) {
    var result = new List<IList<string>>();
    var board = new char[n][];
    for (int i = 0; i < n; i++) {
        board[i] = new char[n];
        Array.Fill(board[i], '.');
    }
    var cols = new HashSet<int>();
    var diag1 = new HashSet<int>(); // row - col
    var diag2 = new HashSet<int>(); // row + col

    Solve(board, 0, cols, diag1, diag2, result);
    return result;
}

private void Solve(char[][] board, int row, HashSet<int> cols,
                   HashSet<int> diag1, HashSet<int> diag2, List<IList<string>> result) {
    if (row == board.Length) {
        result.Add(board.Select(r => new string(r)).ToList());
        return;
    }

    for (int col = 0; col < board.Length; col++) {
        if (cols.Contains(col) || diag1.Contains(row - col) || diag2.Contains(row + col))
            continue;

        board[row][col] = 'Q';
        cols.Add(col); diag1.Add(row - col); diag2.Add(row + col);

        Solve(board, row + 1, cols, diag1, diag2, result);

        board[row][col] = '.';
        cols.Remove(col); diag1.Remove(row - col); diag2.Remove(row + col);
    }
}
```

### Expression Add Operators (LC 282) — Google Classic
```csharp
public IList<string> AddOperators(string num, int target) {
    var result = new List<string>();
    Dfs(num, target, 0, 0, 0, "", result);
    return result;
}

private void Dfs(string num, int target, int index, long eval, long prevOperand,
                 string expr, List<string> result) {
    if (index == num.Length) {
        if (eval == target) result.Add(expr);
        return;
    }

    for (int i = index; i < num.Length; i++) {
        if (i > index && num[index] == '0') break; // no leading zeros

        string part = num.Substring(index, i - index + 1);
        long operand = long.Parse(part);

        if (index == 0) {
            Dfs(num, target, i + 1, operand, operand, part, result);
        } else {
            Dfs(num, target, i + 1, eval + operand, operand,
                expr + "+" + part, result);
            Dfs(num, target, i + 1, eval - operand, -operand,
                expr + "-" + part, result);
            // Multiplication: undo prevOperand, apply prev * current
            Dfs(num, target, i + 1, eval - prevOperand + prevOperand * operand,
                prevOperand * operand, expr + "*" + part, result);
        }
    }
}
```

### Generate Parentheses (LC 22)
```csharp
public IList<string> GenerateParenthesis(int n) {
    var result = new List<string>();
    Generate(n, 0, 0, new char[2 * n], 0, result);
    return result;
}

private void Generate(int n, int open, int close, char[] current, int index,
                      List<string> result) {
    if (index == 2 * n) {
        result.Add(new string(current));
        return;
    }

    if (open < n) {
        current[index] = '(';
        Generate(n, open + 1, close, current, index + 1, result);
    }
    if (close < open) {
        current[index] = ')';
        Generate(n, open, close + 1, current, index + 1, result);
    }
}
```

---

## 5. Backtracking vs DP

| Aspect | Backtracking | DP |
|--------|-------------|-----|
| Goal | Find all solutions / one valid solution | Find optimal value or count |
| Subproblems | Distinct (no overlap) | Overlapping |
| Pruning | Cut branches early | Memoize to avoid recomputation |
| Examples | N-Queens, Sudoku, Permutations | Coin Change, LCS, Knapsack |

---

# Part C: Bit Manipulation

## 6. Core Bitwise Operations

| Operation | C# | Effect |
|-----------|-----|--------|
| AND | `a & b` | Both bits 1 → 1 |
| OR | `a \| b` | Either bit 1 → 1 |
| XOR | `a ^ b` | Bits differ → 1 |
| NOT | `~a` | Flip all bits |
| Left Shift | `a << k` | Multiply by 2^k |
| Right Shift | `a >> k` | Divide by 2^k |

### Essential Tricks

```csharp
// Check if i-th bit is set
bool isSet = (n & (1 << i)) != 0;

// Set i-th bit
n |= (1 << i);

// Clear i-th bit
n &= ~(1 << i);

// Toggle i-th bit
n ^= (1 << i);

// Check if power of 2
bool isPow2 = n > 0 && (n & (n - 1)) == 0;

// Get lowest set bit
int lowestBit = n & (-n);

// Clear lowest set bit (Brian Kernighan)
n = n & (n - 1);

// Count set bits
int count = 0;
while (n > 0) { n &= (n - 1); count++; }

// Swap without temp
a ^= b; b ^= a; a ^= b;
```

---

## 7. Key Bit Problems

### Single Number (LC 136)
```csharp
// XOR all numbers: duplicates cancel out (a ^ a = 0)
public int SingleNumber(int[] nums) {
    int result = 0;
    foreach (int num in nums) result ^= num;
    return result;
}
```

### Missing Number (LC 268)
```csharp
// XOR all indices [0..n] with all nums → missing number remains
public int MissingNumber(int[] nums) {
    int xor = nums.Length;
    for (int i = 0; i < nums.Length; i++)
        xor ^= i ^ nums[i];
    return xor;
}
```

### Counting Bits (LC 338)
```csharp
public int[] CountBits(int n) {
    var result = new int[n + 1];
    for (int i = 1; i <= n; i++)
        result[i] = result[i >> 1] + (i & 1);
    // i >> 1 has same bits as i except last; (i & 1) checks last bit
    return result;
}
```

### Bitwise AND of Range (LC 201)
```csharp
// Find common prefix of left and right in binary
public int RangeBitwiseAnd(int left, int right) {
    int shift = 0;
    while (left != right) {
        left >>= 1;
        right >>= 1;
        shift++;
    }
    return left << shift;
}
```

---

## 8. Math & Geometry (Quick Reference)

### Pow(x, n) — Fast Exponentiation (LC 50)
```csharp
public double MyPow(double x, int n) {
    long power = Math.Abs((long)n);
    double result = 1.0;

    while (power > 0) {
        if ((power & 1) == 1) result *= x;
        x *= x;
        power >>= 1;
    }
    return n < 0 ? 1.0 / result : result;
}
```

### Rotate Image 90° Clockwise (LC 48)
```csharp
// Transpose + Reverse each row
public void Rotate(int[][] matrix) {
    int n = matrix.Length;
    // Transpose
    for (int i = 0; i < n; i++)
        for (int j = i + 1; j < n; j++)
            (matrix[i][j], matrix[j][i]) = (matrix[j][i], matrix[i][j]);
    // Reverse each row
    for (int i = 0; i < n; i++)
        Array.Reverse(matrix[i]);
}
```

### Random Pick with Weight (LC 528)
```csharp
public class Solution {
    private int[] _prefix;
    private Random _rand = new();

    public Solution(int[] w) {
        _prefix = new int[w.Length];
        _prefix[0] = w[0];
        for (int i = 1; i < w.Length; i++)
            _prefix[i] = _prefix[i - 1] + w[i];
    }

    public int PickIndex() {
        int target = _rand.Next(1, _prefix[^1] + 1); // [1, totalWeight]
        // Binary search for first prefix >= target
        int lo = 0, hi = _prefix.Length - 1;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (_prefix[mid] < target) lo = mid + 1;
            else hi = mid;
        }
        return lo;
    }
}
```

---

## 9. Key Takeaways

**Greedy:**
1. Sort by end time for interval scheduling. Sort by start time for merging.
2. "Minimum rooms" = max overlapping at any point → sweep line or two-pointer on sorted starts/ends.
3. If greedy doesn't feel right, try DP. If you can **prove exchange argument**, greedy is safe.

**Backtracking:**
4. Always make a **copy** of the current state when adding to results (`new List<int>(current)`).
5. **Pruning** is critical for performance — sort + break early, or skip duplicates.
6. For **duplicate elements**, sort first, then skip `if (i > start && nums[i] == nums[i-1])`.

**Bit Manipulation:**
7. **XOR** cancels duplicates: `a ^ a = 0`, `a ^ 0 = a`.
8. **Brian Kernighan's trick** (`n & (n-1)`) clears the lowest set bit — use for counting bits.
9. Know the power-of-2 check: `n > 0 && (n & (n-1)) == 0`.
