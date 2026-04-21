# Topic 10: Dynamic Programming — Detailed Notes

---

## 1. Core Concept

**Dynamic Programming (DP)** solves problems by breaking them into overlapping subproblems and storing results to avoid recomputation.

### When to Use DP
- **Optimal substructure:** Optimal solution contains optimal solutions to subproblems
- **Overlapping subproblems:** Same subproblems are solved multiple times
- **Signal words:** "minimum cost", "maximum profit", "count number of ways", "is it possible"

### Two Approaches
| Approach | Direction | Implementation |
|----------|-----------|---------------|
| **Top-Down (Memoization)** | Start from main problem, recurse down | Recursive + cache |
| **Bottom-Up (Tabulation)** | Start from base cases, build up | Iterative + DP array |

```csharp
// Top-Down (Memoization)
private Dictionary<int, int> _memo = new();
public int Solve(int n) {
    if (_memo.ContainsKey(n)) return _memo[n];
    // ... compute result ...
    _memo[n] = result;
    return result;
}

// Bottom-Up (Tabulation)
var dp = new int[n + 1];
dp[0] = baseCase;
for (int i = 1; i <= n; i++)
    dp[i] = /* transition using dp[i-1], dp[i-2], etc. */;
```

---

## 2. DP Framework (5 Steps)

For every DP problem, define:

1. **State:** What variables define a subproblem? → `dp[i]`, `dp[i][j]`, etc.
2. **Base case:** What are the trivial answers?
3. **Transition:** How to compute `dp[i]` from smaller subproblems?
4. **Order:** In what order to fill the DP table?
5. **Answer:** Where is the final answer? `dp[n]`? `max(dp[...])`?

---

## 3. 1D Dynamic Programming

### Pattern 1: Linear Sequence DP

**House Robber (LC 198):**
```csharp
// dp[i] = max money robbing houses 0..i
// Transition: dp[i] = max(dp[i-1], dp[i-2] + nums[i])
public int Rob(int[] nums) {
    if (nums.Length == 1) return nums[0];

    int prev2 = 0, prev1 = 0; // space-optimized from dp array
    foreach (int num in nums) {
        int curr = Math.Max(prev1, prev2 + num);
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```

**Space optimization:** When `dp[i]` only depends on `dp[i-1]` and `dp[i-2]`, use two variables instead of an array.

### Pattern 2: Decision at Each Step

**Coin Change (LC 322):**
```csharp
// dp[amount] = min coins to make 'amount'
public int CoinChange(int[] coins, int amount) {
    var dp = new int[amount + 1];
    Array.Fill(dp, amount + 1); // impossible sentinel
    dp[0] = 0;

    for (int i = 1; i <= amount; i++) {
        foreach (int coin in coins) {
            if (coin <= i)
                dp[i] = Math.Min(dp[i], dp[i - coin] + 1);
        }
    }
    return dp[amount] > amount ? -1 : dp[amount];
}
```

### Pattern 3: Longest Increasing Subsequence (LC 300)

**O(n²) DP:**
```csharp
public int LengthOfLIS(int[] nums) {
    var dp = new int[nums.Length];
    Array.Fill(dp, 1);
    int maxLen = 1;

    for (int i = 1; i < nums.Length; i++) {
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i])
                dp[i] = Math.Max(dp[i], dp[j] + 1);
        }
        maxLen = Math.Max(maxLen, dp[i]);
    }
    return maxLen;
}
```

**O(n log n) — Patience Sort:**
```csharp
public int LengthOfLIS(int[] nums) {
    var tails = new List<int>(); // tails[i] = smallest tail of IS of length i+1

    foreach (int num in nums) {
        int pos = BinarySearch(tails, num);
        if (pos == tails.Count)
            tails.Add(num);
        else
            tails[pos] = num;
    }
    return tails.Count;
}

private int BinarySearch(List<int> tails, int target) {
    int lo = 0, hi = tails.Count;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (tails[mid] < target) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}
```

### Pattern 4: Word Break (LC 139)
```csharp
public bool WordBreak(string s, IList<string> wordDict) {
    var wordSet = new HashSet<string>(wordDict);
    var dp = new bool[s.Length + 1]; // dp[i] = can segment s[0..i-1]
    dp[0] = true;

    for (int i = 1; i <= s.Length; i++) {
        for (int j = 0; j < i; j++) {
            if (dp[j] && wordSet.Contains(s.Substring(j, i - j))) {
                dp[i] = true;
                break;
            }
        }
    }
    return dp[s.Length];
}
```

### Pattern 5: Maximum Product Subarray (LC 152)
```csharp
// Track both max and min (negative * negative = positive)
public int MaxProduct(int[] nums) {
    int maxProd = nums[0], minProd = nums[0], result = nums[0];

    for (int i = 1; i < nums.Length; i++) {
        if (nums[i] < 0) (maxProd, minProd) = (minProd, maxProd); // swap

        maxProd = Math.Max(nums[i], maxProd * nums[i]);
        minProd = Math.Min(nums[i], minProd * nums[i]);
        result = Math.Max(result, maxProd);
    }
    return result;
}
```

### Pattern 6: 0/1 Knapsack

**Partition Equal Subset Sum (LC 416):**
```csharp
public bool CanPartition(int[] nums) {
    int sum = nums.Sum();
    if (sum % 2 != 0) return false;
    int target = sum / 2;

    var dp = new bool[target + 1]; // dp[j] = can we make sum j?
    dp[0] = true;

    foreach (int num in nums) {
        // Iterate right to left to avoid using same element twice
        for (int j = target; j >= num; j--) {
            dp[j] = dp[j] || dp[j - num];
        }
    }
    return dp[target];
}
```

**Critical:** Iterate `j` from right to left for 0/1 knapsack (each item used once).  
Iterate `j` from left to right for unbounded knapsack (each item used unlimited times).

---

## 4. 2D Dynamic Programming

### Pattern 7: Grid DP

**Unique Paths (LC 62):**
```csharp
public int UniquePaths(int m, int n) {
    var dp = new int[n]; // space-optimized: only need previous row
    Array.Fill(dp, 1);

    for (int i = 1; i < m; i++)
        for (int j = 1; j < n; j++)
            dp[j] += dp[j - 1]; // dp[j] (from above) + dp[j-1] (from left)

    return dp[n - 1];
}
```

### Pattern 8: Two-String DP

**Longest Common Subsequence (LC 1143):**
```csharp
public int LongestCommonSubsequence(string text1, string text2) {
    int m = text1.Length, n = text2.Length;
    var dp = new int[m + 1, n + 1];

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1[i - 1] == text2[j - 1])
                dp[i, j] = dp[i - 1, j - 1] + 1;
            else
                dp[i, j] = Math.Max(dp[i - 1, j], dp[i, j - 1]);
        }
    }
    return dp[m, n];
}
```

**Edit Distance (LC 72) — Google Favorite:**
```csharp
public int MinDistance(string word1, string word2) {
    int m = word1.Length, n = word2.Length;
    var dp = new int[m + 1, n + 1];

    // Base cases
    for (int i = 0; i <= m; i++) dp[i, 0] = i; // delete all
    for (int j = 0; j <= n; j++) dp[0, j] = j; // insert all

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1[i - 1] == word2[j - 1])
                dp[i, j] = dp[i - 1, j - 1]; // no operation needed
            else
                dp[i, j] = 1 + Math.Min(
                    dp[i - 1, j - 1], // replace
                    Math.Min(dp[i - 1, j], dp[i, j - 1]) // delete, insert
                );
        }
    }
    return dp[m, n];
}
```

### Pattern 9: Maximal Square (LC 221)
```csharp
public int MaximalSquare(char[][] matrix) {
    int m = matrix.Length, n = matrix[0].Length;
    var dp = new int[m + 1, n + 1]; // dp[i][j] = side of largest square ending at (i-1,j-1)
    int maxSide = 0;

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (matrix[i - 1][j - 1] == '1') {
                dp[i, j] = Math.Min(dp[i - 1, j - 1],
                            Math.Min(dp[i - 1, j], dp[i, j - 1])) + 1;
                maxSide = Math.Max(maxSide, dp[i, j]);
            }
        }
    }
    return maxSide * maxSide;
}
```

### Pattern 10: Regular Expression Matching (LC 10) — Google Favorite
```csharp
public bool IsMatch(string s, string p) {
    int m = s.Length, n = p.Length;
    var dp = new bool[m + 1, n + 1];
    dp[0, 0] = true;

    // Handle patterns like "a*b*c*" matching empty string
    for (int j = 2; j <= n; j++)
        if (p[j - 1] == '*')
            dp[0, j] = dp[0, j - 2];

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (p[j - 1] == '*') {
                // '*' matches zero occurrences: dp[i, j-2]
                dp[i, j] = dp[i, j - 2];
                // '*' matches one+ occurrences (if char matches):
                if (p[j - 2] == '.' || p[j - 2] == s[i - 1])
                    dp[i, j] = dp[i, j] || dp[i - 1, j];
            } else if (p[j - 1] == '.' || p[j - 1] == s[i - 1]) {
                dp[i, j] = dp[i - 1, j - 1];
            }
        }
    }
    return dp[m, n];
}
```

---

## 5. State Machine DP

**Best Time to Buy and Sell Stock with Cooldown (LC 309):**

States at each day: `hold`, `sold`, `rest`

```csharp
public int MaxProfit(int[] prices) {
    int hold = int.MinValue; // holding a stock
    int sold = 0;             // just sold
    int rest = 0;             // cooldown / doing nothing

    foreach (int price in prices) {
        int prevSold = sold;
        sold = hold + price;                 // sell today
        hold = Math.Max(hold, rest - price); // buy today or keep holding
        rest = Math.Max(rest, prevSold);     // cooldown
    }
    return Math.Max(sold, rest);
}
```

---

## 6. Interval DP

Problems where subproblems are defined by contiguous ranges `[i, j]`.

**Burst Balloons (LC 312):**
```csharp
public int MaxCoins(int[] nums) {
    int n = nums.Length;
    var extended = new int[n + 2]; // add 1 at boundaries
    extended[0] = extended[n + 1] = 1;
    for (int i = 0; i < n; i++) extended[i + 1] = nums[i];

    var dp = new int[n + 2, n + 2]; // dp[i][j] = max coins bursting all in (i, j)

    // len = length of range
    for (int len = 1; len <= n; len++) {
        for (int i = 1; i <= n - len + 1; i++) {
            int j = i + len - 1;
            for (int k = i; k <= j; k++) {
                // k is the LAST balloon to burst in range [i, j]
                int coins = extended[i - 1] * extended[k] * extended[j + 1]
                          + dp[i, k - 1] + dp[k + 1, j];
                dp[i, j] = Math.Max(dp[i, j], coins);
            }
        }
    }
    return dp[1, n];
}
```

**Key Insight:** Think about which element to process **last** (not first) — this preserves the independence of subproblems.

---

## 7. Longest Valid Parentheses (LC 32)
```csharp
public int LongestValidParentheses(string s) {
    var dp = new int[s.Length]; // dp[i] = length of longest valid ending at i
    int max = 0;

    for (int i = 1; i < s.Length; i++) {
        if (s[i] == ')') {
            if (s[i - 1] == '(') {
                dp[i] = (i >= 2 ? dp[i - 2] : 0) + 2;
            } else if (dp[i - 1] > 0) {
                int matchIdx = i - dp[i - 1] - 1;
                if (matchIdx >= 0 && s[matchIdx] == '(') {
                    dp[i] = dp[i - 1] + 2 + (matchIdx >= 1 ? dp[matchIdx - 1] : 0);
                }
            }
            max = Math.Max(max, dp[i]);
        }
    }
    return max;
}
```

---

## 8. Common DP Patterns Cheat Sheet

| Pattern | Examples | State |
|---------|----------|-------|
| **Linear** | House Robber, Climbing Stairs | `dp[i]` |
| **Knapsack 0/1** | Partition Equal Subset, Target Sum | `dp[j]` (iterate R→L) |
| **Unbounded Knapsack** | Coin Change, Coin Change 2 | `dp[j]` (iterate L→R) |
| **LCS / Edit Distance** | LCS, Edit Distance, Interleaving | `dp[i][j]` two strings |
| **LIS** | LIS, Russian Doll Envelopes | `dp[i]` or `tails[]` |
| **Grid** | Unique Paths, Min Path Sum | `dp[i][j]` or `dp[j]` |
| **State Machine** | Stock problems, House Robber | Multiple state variables |
| **Interval** | Burst Balloons, Merge Stones | `dp[i][j]` range |
| **Bitmask** | TSP, Hamiltonian Path | `dp[mask][i]` |

---

## 9. Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Wrong iteration direction in knapsack | 0/1: right-to-left. Unbounded: left-to-right |
| Off-by-one in string DP | `dp` has size `m+1 × n+1`; `dp[0][*]` = empty string base case |
| Forgetting base cases | Always explicitly set `dp[0]`, `dp[0][0]`, etc. |
| Not considering negative numbers | Track both min and max (LC 152 product) |
| Integer overflow | Use `long` for dp values when answer could be large |
| State space too large | Try space optimization (rolling array) or reducing dimensions |

---

## 10. Key Takeaways

1. **Define the state first.** The state definition determines everything else.
2. **0/1 knapsack vs unbounded:** The only difference is iteration direction of the capacity loop.
3. **String DP** always uses `dp[i][j]` where `i` and `j` index into the two strings (1-indexed, with 0 = empty).
4. **Interval DP:** Think about what to process **last**. Iterate by range length.
5. **Space optimization:** If `dp[i]` only depends on `dp[i-1]`, compress to 1D. If `dp[i][j]` only depends on current and previous row, use 1D array.
6. **Top-down is easier to write** for complex states. Bottom-up is faster (no recursion overhead).
7. **Edit Distance and Regex Matching** are Google favorites — practice until automatic.
