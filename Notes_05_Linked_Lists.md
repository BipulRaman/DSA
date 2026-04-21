# Topic 5: Linked Lists — Detailed Notes

---

## 1. Core Concept

A linked list is a sequence of nodes where each node contains data and a reference to the next node. Unlike arrays, nodes are **not contiguous** in memory.

### Node Definition
```csharp
public class ListNode {
    public int val;
    public ListNode next;
    public ListNode(int val = 0, ListNode next = null) {
        this.val = val;
        this.next = next;
    }
}
```

### Types
| Type | Structure | Use Case |
|------|-----------|----------|
| **Singly Linked** | `next` only | Most LC problems |
| **Doubly Linked** | `next` + `prev` | LRU Cache, browser history |
| **Circular** | Last node → head | Round-robin scheduling |

### Complexity
| Operation | Array | Linked List |
|-----------|-------|-------------|
| Access by index | O(1) | O(n) |
| Insert at head | O(n) | O(1) |
| Insert at tail | O(1)* | O(n) or O(1) with tail pointer |
| Delete (given node) | O(n) | O(1) if have reference |
| Search | O(n) | O(n) |

---

## 2. The Dummy Head Technique

A **dummy/sentinel node** before the real head simplifies edge cases (empty list, deleting head, etc.).

```csharp
var dummy = new ListNode(0);
dummy.next = head;

// ... operations on the list ...

return dummy.next; // new head
```

**When to use:** Any time the head might change (merge, delete, partition, etc.).

---

## 3. Fundamental Patterns

### Pattern 1: Reverse a Linked List (LC 206)

**Iterative:**
```csharp
public ListNode ReverseList(ListNode head) {
    ListNode prev = null, curr = head;

    while (curr != null) {
        ListNode next = curr.next; // save
        curr.next = prev;          // reverse
        prev = curr;               // advance prev
        curr = next;               // advance curr
    }
    return prev; // new head
}
```

**Recursive:**
```csharp
public ListNode ReverseList(ListNode head) {
    if (head == null || head.next == null)
        return head;

    ListNode newHead = ReverseList(head.next);
    head.next.next = head; // reverse the link
    head.next = null;       // break old link
    return newHead;
}
```

**Visualizing Iterative Reversal:**
```
Step 0:  null ← prev   curr → [1] → [2] → [3] → null
Step 1:  null ← [1] ← prev   curr → [2] → [3] → null
Step 2:  null ← [1] ← [2] ← prev   curr → [3] → null
Step 3:  null ← [1] ← [2] ← [3] ← prev   curr = null
```

### Pattern 2: Fast & Slow Pointers (Floyd's)

**Find middle:**
```csharp
public ListNode FindMiddle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow; // for odd list: exact middle; for even: second middle
}
```

**Detect cycle (LC 141):**
```csharp
public bool HasCycle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) return true;
    }
    return false;
}
```

**Find cycle start (LC 142):**
```csharp
public ListNode DetectCycle(ListNode head) {
    ListNode slow = head, fast = head;

    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;

        if (slow == fast) {
            // Reset one pointer to head, move both at speed 1
            ListNode entry = head;
            while (entry != slow) {
                entry = entry.next;
                slow = slow.next;
            }
            return entry; // cycle start
        }
    }
    return null;
}
```

**Why it works:** Let distance to cycle start = `a`, cycle length = `c`. When they meet, slow has traveled `a + b` and fast `a + b + c`. Since fast = 2 * slow: `a + b + c = 2(a + b)` → `c = a + b` → `a = c - b`. So moving one pointer from head and one from meeting point, both at speed 1, they meet at the cycle start.

### Pattern 3: Merge Two Sorted Lists (LC 21)
```csharp
public ListNode MergeTwoLists(ListNode l1, ListNode l2) {
    var dummy = new ListNode(0);
    ListNode curr = dummy;

    while (l1 != null && l2 != null) {
        if (l1.val <= l2.val) {
            curr.next = l1;
            l1 = l1.next;
        } else {
            curr.next = l2;
            l2 = l2.next;
        }
        curr = curr.next;
    }
    curr.next = l1 ?? l2; // attach remaining
    return dummy.next;
}
```

---

## 4. Key Problems

### Merge K Sorted Lists (LC 23)

**Approach 1: Min-Heap — O(n log k)**
```csharp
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

**Approach 2: Divide & Conquer — O(n log k)**
```csharp
public ListNode MergeKLists(ListNode[] lists) {
    if (lists.Length == 0) return null;
    return MergeRange(lists, 0, lists.Length - 1);
}

private ListNode MergeRange(ListNode[] lists, int lo, int hi) {
    if (lo == hi) return lists[lo];
    int mid = lo + (hi - lo) / 2;
    var left = MergeRange(lists, lo, mid);
    var right = MergeRange(lists, mid + 1, hi);
    return MergeTwoLists(left, right);
}
```

### LRU Cache (LC 146) — Google Favorite

**Data structures:** `Dictionary<int, LinkedListNode<(int key, int val)>>` + `LinkedList<(int key, int val)>`.

```csharp
public class LRUCache {
    private readonly int _capacity;
    private readonly Dictionary<int, LinkedListNode<(int key, int val)>> _map;
    private readonly LinkedList<(int key, int val)> _list; // front = most recent

    public LRUCache(int capacity) {
        _capacity = capacity;
        _map = new Dictionary<int, LinkedListNode<(int, int)>>(capacity);
        _list = new LinkedList<(int, int)>();
    }

    public int Get(int key) {
        if (!_map.ContainsKey(key)) return -1;
        var node = _map[key];
        _list.Remove(node);
        _list.AddFirst(node);
        return node.Value.val;
    }

    public void Put(int key, int value) {
        if (_map.ContainsKey(key)) {
            var node = _map[key];
            _list.Remove(node);
            node.Value = (key, value);
            _list.AddFirst(node);
        } else {
            if (_map.Count == _capacity) {
                // Evict LRU (last in list)
                var lru = _list.Last;
                _map.Remove(lru.Value.key);
                _list.RemoveLast();
            }
            var newNode = new LinkedListNode<(int, int)>((key, value));
            _list.AddFirst(newNode);
            _map[key] = newNode;
        }
    }
}
```

**Time:** O(1) for both `Get` and `Put`.

### Reverse Nodes in K-Group (LC 25)
```csharp
public ListNode ReverseKGroup(ListNode head, int k) {
    // Check if there are k nodes remaining
    ListNode check = head;
    for (int i = 0; i < k; i++) {
        if (check == null) return head; // fewer than k nodes, don't reverse
        check = check.next;
    }

    // Reverse k nodes
    ListNode prev = null, curr = head;
    for (int i = 0; i < k; i++) {
        ListNode next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }

    // head is now the tail of the reversed group
    // curr is the head of the next group
    head.next = ReverseKGroup(curr, k);
    return prev; // new head of this group
}
```

### Copy List with Random Pointer (LC 138)
```csharp
public Node CopyRandomList(Node head) {
    if (head == null) return null;
    var map = new Dictionary<Node, Node>(); // original → copy

    // Pass 1: create all copied nodes
    Node curr = head;
    while (curr != null) {
        map[curr] = new Node(curr.val);
        curr = curr.next;
    }

    // Pass 2: wire up next and random pointers
    curr = head;
    while (curr != null) {
        map[curr].next = curr.next != null ? map[curr.next] : null;
        map[curr].random = curr.random != null ? map[curr.random] : null;
        curr = curr.next;
    }
    return map[head];
}
```

---

## 5. Useful Techniques

### Remove Nth Node from End (LC 19)
Use two pointers with `n` gap:
```csharp
public ListNode RemoveNthFromEnd(ListNode head, int n) {
    var dummy = new ListNode(0, head);
    ListNode fast = dummy, slow = dummy;

    for (int i = 0; i <= n; i++) fast = fast.next; // advance fast by n+1

    while (fast != null) {
        fast = fast.next;
        slow = slow.next;
    }
    slow.next = slow.next.next; // skip the nth node
    return dummy.next;
}
```

### Reorder List (LC 143): 1→n→2→n-1→...
Three steps: find middle → reverse second half → interleave.
```csharp
public void ReorderList(ListNode head) {
    // Step 1: Find middle
    ListNode slow = head, fast = head;
    while (fast.next != null && fast.next.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }

    // Step 2: Reverse second half
    ListNode second = ReverseList(slow.next);
    slow.next = null; // cut first half

    // Step 3: Interleave
    ListNode first = head;
    while (second != null) {
        ListNode tmp1 = first.next, tmp2 = second.next;
        first.next = second;
        second.next = tmp1;
        first = tmp1;
        second = tmp2;
    }
}
```

---

## 6. Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Losing reference to head | Use a dummy node |
| NullReferenceException on `node.next.next` | Check `node.next != null` first |
| Not updating `prev` pointer | Trace through with 3 nodes on paper |
| Cycle in result from bad pointer wiring | Always set `tail.next = null` when splitting |
| Modifying node values instead of pointers | LeetCode usually expects pointer manipulation |

---

## 7. Key Takeaways

1. **Dummy head** eliminates head-change edge cases — use it by default.
2. **Fast/slow pointers** solve three problems: find middle, detect cycle, find cycle entry.
3. **Reverse a linked list** is a subroutine in many problems (K-group, reorder, palindrome check).
4. **LRU Cache = `Dictionary` + `LinkedList`** — O(1) for everything. Google asks this frequently.
5. **Merge K lists**: prefer `PriorityQueue<ListNode, int>` in C# (.NET 6+).
6. Always trace through your pointer operations with a 3-node example on paper.
