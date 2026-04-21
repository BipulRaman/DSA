# Topic 4: Stacks & Monotonic Stacks — Detailed Notes

---

## 1. Stack — Core Concept

A **stack** is a LIFO (Last In, First Out) data structure supporting:

| Operation | Time | C# |
|-----------|------|----|
| Push | O(1) | `stack.Push(x)` |
| Pop | O(1) | `stack.Pop()` |
| Peek | O(1) | `stack.Peek()` |
| IsEmpty | O(1) | `stack.Count == 0` |

**C# Implementation:** `Stack<T>` (use `LinkedList<T>` or `List<T>` if you need deque behavior).

---

## 2. Classic Stack Patterns

### Pattern 1: Matching / Balancing

```csharp
// Valid Parentheses (LC 20)
public bool IsValid(string s) {
    var stack = new Stack<char>();
    var map = new Dictionary<char, char> {
        { ')', '(' }, { ']', '[' }, { '}', '{' }
    };

    foreach (char c in s) {
        if (map.ContainsKey(c)) {
            // Closing bracket: check if top matches
            if (stack.Count == 0 || stack.Pop() != map[c])
                return false;
        } else {
            stack.Push(c); // Opening bracket
        }
    }
    return stack.Count == 0;
}
```

### Pattern 2: Expression Evaluation

**Basic Calculator II (LC 227)** — handles `+`, `-`, `*`, `/`:
```csharp
public int Calculate(string s) {
    var stack = new Stack<int>();
    int num = 0;
    char op = '+'; // previous operator

    for (int i = 0; i < s.Length; i++) {
        char c = s[i];
        if (char.IsDigit(c))
            num = num * 10 + (c - '0');

        if ((!char.IsDigit(c) && c != ' ') || i == s.Length - 1) {
            switch (op) {
                case '+': stack.Push(num); break;
                case '-': stack.Push(-num); break;
                case '*': stack.Push(stack.Pop() * num); break;
                case '/': stack.Push(stack.Pop() / num); break;
            }
            op = c;
            num = 0;
        }
    }

    int result = 0;
    foreach (int val in stack) result += val;
    return result;
}
```

**Key Idea:** Push numbers for `+/-`. For `*//`, immediately compute with top of stack. Sum all at end.

### Pattern 3: Min Stack (LC 155)
```csharp
public class MinStack {
    private Stack<int> _stack = new();
    private Stack<int> _minStack = new();

    public void Push(int val) {
        _stack.Push(val);
        int min = _minStack.Count == 0 ? val : Math.Min(val, _minStack.Peek());
        _minStack.Push(min);
    }

    public void Pop() { _stack.Pop(); _minStack.Pop(); }
    public int Top() => _stack.Peek();
    public int GetMin() => _minStack.Peek();
}
```
**Space optimization:** Only push to `_minStack` when `val <= current min`. Pop from `_minStack` only when `_stack.Pop() == _minStack.Peek()`.

---

## 3. Monotonic Stack — Core Concept

A **monotonic stack** maintains elements in strictly increasing or decreasing order. When a new element violates the order, pop elements until the invariant is restored.

### When to Use
- **Next Greater Element** / **Next Smaller Element**
- **Previous Greater Element** / **Previous Smaller Element**
- Problems involving "for each element, find the nearest element that is larger/smaller"
- Histogram-based problems

### Four Variants

| Problem | Stack Order | When to Pop |
|---------|------------|-------------|
| Next Greater Element | Decreasing | `nums[i] > stack.Peek()` |
| Next Smaller Element | Increasing | `nums[i] < stack.Peek()` |
| Previous Greater Element | Decreasing | `nums[i] >= stack.Peek()` |
| Previous Smaller Element | Increasing | `nums[i] <= stack.Peek()` |

---

## 4. Monotonic Stack Templates

### Next Greater Element (Right)
```csharp
// For each element, find the next element to its right that is larger
public int[] NextGreaterElement(int[] nums) {
    int n = nums.Length;
    var result = new int[n];
    Array.Fill(result, -1);
    var stack = new Stack<int>(); // stores indices

    for (int i = 0; i < n; i++) {
        // Pop all elements smaller than nums[i] — nums[i] is their "next greater"
        while (stack.Count > 0 && nums[stack.Peek()] < nums[i]) {
            result[stack.Pop()] = nums[i];
        }
        stack.Push(i);
    }
    return result;
}
```

### Previous Smaller Element (Left)
```csharp
// For each element, find the nearest element to its left that is smaller
public int[] PrevSmallerElement(int[] nums) {
    int n = nums.Length;
    var result = new int[n];
    Array.Fill(result, -1);
    var stack = new Stack<int>(); // stores indices

    for (int i = 0; i < n; i++) {
        // Pop elements >= nums[i] — they can't be "previous smaller" for anyone
        while (stack.Count > 0 && nums[stack.Peek()] >= nums[i])
            stack.Pop();

        if (stack.Count > 0)
            result[i] = nums[stack.Peek()];

        stack.Push(i);
    }
    return result;
}
```

---

## 5. Key Problems

### Daily Temperatures (LC 739)
```csharp
public int[] DailyTemperatures(int[] temperatures) {
    int n = temperatures.Length;
    var result = new int[n];
    var stack = new Stack<int>(); // monotonic decreasing stack of indices

    for (int i = 0; i < n; i++) {
        while (stack.Count > 0 && temperatures[stack.Peek()] < temperatures[i]) {
            int prev = stack.Pop();
            result[prev] = i - prev; // days until warmer
        }
        stack.Push(i);
    }
    return result;
}
```

### Largest Rectangle in Histogram (LC 84) — Google Classic
```csharp
public int LargestRectangleArea(int[] heights) {
    int n = heights.Length;
    var stack = new Stack<int>(); // monotonic increasing stack of indices
    int maxArea = 0;

    for (int i = 0; i <= n; i++) {
        int currentHeight = (i == n) ? 0 : heights[i]; // sentinel at end

        while (stack.Count > 0 && heights[stack.Peek()] > currentHeight) {
            int height = heights[stack.Pop()];
            // Width: from (stack top + 1) to (i - 1)
            int width = stack.Count == 0 ? i : i - stack.Peek() - 1;
            maxArea = Math.Max(maxArea, height * width);
        }
        stack.Push(i);
    }
    return maxArea;
}
```

**How it works:**
1. Maintain indices of bars in increasing height order.
2. When a shorter bar appears, pop taller bars and calculate their rectangle area.
3. Width = distance from current index to new stack top (the previous smaller bar).
4. The sentinel `height = 0` at the end forces all remaining bars to be processed.

### Maximal Rectangle (LC 85)
**Idea:** Treat each row as the base of a histogram. Build heights row by row, then apply LC 84.

```csharp
public int MaximalRectangle(char[][] matrix) {
    if (matrix.Length == 0) return 0;
    int cols = matrix[0].Length;
    var heights = new int[cols];
    int maxArea = 0;

    foreach (var row in matrix) {
        // Build histogram heights
        for (int j = 0; j < cols; j++)
            heights[j] = row[j] == '1' ? heights[j] + 1 : 0;

        maxArea = Math.Max(maxArea, LargestRectangleArea(heights));
    }
    return maxArea;
}
```

### Remove K Digits (LC 402)
```csharp
public string RemoveKdigits(string num, int k) {
    var stack = new Stack<char>();

    foreach (char c in num) {
        // Remove larger digits from top to make number smaller
        while (k > 0 && stack.Count > 0 && stack.Peek() > c) {
            stack.Pop();
            k--;
        }
        stack.Push(c);
    }

    // If k > 0, remove from the end (stack has ascending order)
    while (k > 0) { stack.Pop(); k--; }

    // Build result, skip leading zeros
    var result = new char[stack.Count];
    for (int i = result.Length - 1; i >= 0; i--)
        result[i] = stack.Pop();

    string s = new string(result).TrimStart('0');
    return s.Length == 0 ? "0" : s;
}
```

### Asteroid Collision (LC 735)
```csharp
public int[] AsteroidCollision(int[] asteroids) {
    var stack = new Stack<int>();

    foreach (int ast in asteroids) {
        bool alive = true;

        // Collision: ast < 0 (going left) and stack top > 0 (going right)
        while (alive && ast < 0 && stack.Count > 0 && stack.Peek() > 0) {
            if (stack.Peek() < -ast) {
                stack.Pop(); // top asteroid destroyed
            } else if (stack.Peek() == -ast) {
                stack.Pop(); // both destroyed
                alive = false;
            } else {
                alive = false; // incoming asteroid destroyed
            }
        }
        if (alive) stack.Push(ast);
    }

    var result = new int[stack.Count];
    for (int i = result.Length - 1; i >= 0; i--)
        result[i] = stack.Pop();
    return result;
}
```

---

## 6. Monotonic Stack + Circular Array

For circular problems, iterate `2 * n` elements using `i % n`:

```csharp
// Next Greater Element II (LC 503) — circular array
public int[] NextGreaterElements(int[] nums) {
    int n = nums.Length;
    var result = new int[n];
    Array.Fill(result, -1);
    var stack = new Stack<int>();

    for (int i = 0; i < 2 * n; i++) {
        while (stack.Count > 0 && nums[stack.Peek()] < nums[i % n])
            result[stack.Pop()] = nums[i % n];

        if (i < n) stack.Push(i);
    }
    return result;
}
```

---

## 7. Stack vs Queue vs Deque in C#

| Need | C# Type | Notes |
|------|---------|-------|
| LIFO | `Stack<T>` | Standard stack |
| FIFO | `Queue<T>` | Standard queue |
| Double-ended | `LinkedList<T>` | Use as deque: `AddFirst/AddLast/RemoveFirst/RemoveLast` |
| Monotonic deque | `LinkedList<int>` | For sliding window max/min |

---

## 8. Key Takeaways

1. **Monotonic stack** solves "next/previous greater/smaller" in O(n) — each element is pushed and popped at most once.
2. **Histogram problem (LC 84)** is the foundation for many hard problems (maximal rectangle, trapping rain water with stacks).
3. **Sentinel values** (pushing 0 at the end) simplify boundary handling.
4. **Expression evaluation**: use the "previous operator" pattern — store sign and compute upon encountering the next operator.
5. **Stack stores indices, not values** in most monotonic stack problems — you need indices for width/distance calculations.
6. For **circular arrays**, iterate `2n` with `i % n`.
