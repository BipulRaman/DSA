# Topic 6: Trees (Binary Trees & BSTs) — Detailed Notes

---

## 1. Core Concepts

### Binary Tree Node
```csharp
public class TreeNode {
    public int val;
    public TreeNode left;
    public TreeNode right;
    public TreeNode(int val = 0, TreeNode left = null, TreeNode right = null) {
        this.val = val;
        this.left = left;
        this.right = right;
    }
}
```

### Tree Properties
| Property | Definition |
|----------|-----------|
| **Height** | Longest path from node to a leaf (leaf height = 0) |
| **Depth** | Distance from root to the node (root depth = 0) |
| **Balanced** | Height difference of left/right subtrees ≤ 1 at every node |
| **Complete** | All levels filled except possibly last (filled left to right) |
| **Full** | Every node has 0 or 2 children |
| **Perfect** | All internal nodes have 2 children, all leaves at same depth |

### BST Property
For every node: `left subtree values < node.val < right subtree values`.

In-order traversal of BST → **sorted sequence**.

---

## 2. Traversals

### DFS Traversals (Recursive)
```csharp
// Preorder: Root → Left → Right (used for serialization, copying tree)
public void Preorder(TreeNode root, List<int> result) {
    if (root == null) return;
    result.Add(root.val);
    Preorder(root.left, result);
    Preorder(root.right, result);
}

// Inorder: Left → Root → Right (BST → sorted order)
public void Inorder(TreeNode root, List<int> result) {
    if (root == null) return;
    Inorder(root.left, result);
    result.Add(root.val);
    Inorder(root.right, result);
}

// Postorder: Left → Right → Root (used for deletion, calculating sizes)
public void Postorder(TreeNode root, List<int> result) {
    if (root == null) return;
    Postorder(root.left, result);
    Postorder(root.right, result);
    result.Add(root.val);
}
```

### Iterative Inorder (commonly asked)
```csharp
public IList<int> InorderIterative(TreeNode root) {
    var result = new List<int>();
    var stack = new Stack<TreeNode>();
    var curr = root;

    while (curr != null || stack.Count > 0) {
        while (curr != null) {
            stack.Push(curr);
            curr = curr.left; // go left as far as possible
        }
        curr = stack.Pop();
        result.Add(curr.val);
        curr = curr.right; // move to right subtree
    }
    return result;
}
```

### BFS / Level-Order Traversal (LC 102)
```csharp
public IList<IList<int>> LevelOrder(TreeNode root) {
    var result = new List<IList<int>>();
    if (root == null) return result;

    var queue = new Queue<TreeNode>();
    queue.Enqueue(root);

    while (queue.Count > 0) {
        int levelSize = queue.Count;
        var level = new List<int>();

        for (int i = 0; i < levelSize; i++) {
            var node = queue.Dequeue();
            level.Add(node.val);
            if (node.left != null) queue.Enqueue(node.left);
            if (node.right != null) queue.Enqueue(node.right);
        }
        result.Add(level);
    }
    return result;
}
```

**Key:** Capture `queue.Count` at the start of each level to know how many nodes belong to the current level.

---

## 3. Recursive Thinking Patterns

### Pattern 1: Height / Depth Calculations

Most tree problems boil down to: **compute something for left subtree, compute for right subtree, combine at root.**

```csharp
// Diameter of Binary Tree (LC 543)
private int _diameter = 0;

public int DiameterOfBinaryTree(TreeNode root) {
    Height(root);
    return _diameter;
}

private int Height(TreeNode node) {
    if (node == null) return 0;
    int leftH = Height(node.left);
    int rightH = Height(node.right);
    _diameter = Math.Max(_diameter, leftH + rightH); // path through this node
    return 1 + Math.Max(leftH, rightH);
}
```

### Pattern 2: Path Sum Problems

```csharp
// Binary Tree Maximum Path Sum (LC 124)
private int _maxSum = int.MinValue;

public int MaxPathSum(TreeNode root) {
    MaxGain(root);
    return _maxSum;
}

private int MaxGain(TreeNode node) {
    if (node == null) return 0;
    int leftGain = Math.Max(0, MaxGain(node.left));   // ignore negative paths
    int rightGain = Math.Max(0, MaxGain(node.right));

    // Path through this node (potentially a new max)
    _maxSum = Math.Max(_maxSum, node.val + leftGain + rightGain);

    // Return max gain if continuing upward (can only go one direction)
    return node.val + Math.Max(leftGain, rightGain);
}
```

**Key Insight:** A path going through a node uses both left and right. But when returning to parent, you can only pick one branch.

### Pattern 3: Is Valid / Validate with Range

```csharp
// Validate BST (LC 98)
public bool IsValidBST(TreeNode root) {
    return Validate(root, long.MinValue, long.MaxValue);
}

private bool Validate(TreeNode node, long min, long max) {
    if (node == null) return true;
    if (node.val <= min || node.val >= max) return false;
    return Validate(node.left, min, node.val) &&
           Validate(node.right, node.val, max);
}
```

---

## 4. Key Problems

### Lowest Common Ancestor (LC 236) — Google Classic
```csharp
public TreeNode LowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;

    TreeNode left = LowestCommonAncestor(root.left, p, q);
    TreeNode right = LowestCommonAncestor(root.right, p, q);

    if (left != null && right != null) return root; // p and q are on different sides
    return left ?? right;
}
```
**How it works:** If both left and right return non-null, current node is the LCA. Otherwise, the LCA is in whichever side returned non-null.

### Serialize & Deserialize Binary Tree (LC 297) — Google Favorite
```csharp
public class Codec {
    public string serialize(TreeNode root) {
        var sb = new System.Text.StringBuilder();
        SerializeHelper(root, sb);
        return sb.ToString();
    }

    private void SerializeHelper(TreeNode node, System.Text.StringBuilder sb) {
        if (node == null) {
            sb.Append("null,");
            return;
        }
        sb.Append(node.val).Append(',');
        SerializeHelper(node.left, sb);
        SerializeHelper(node.right, sb);
    }

    public TreeNode deserialize(string data) {
        var queue = new Queue<string>(data.Split(','));
        return DeserializeHelper(queue);
    }

    private TreeNode DeserializeHelper(Queue<string> queue) {
        string val = queue.Dequeue();
        if (val == "null") return null;

        var node = new TreeNode(int.Parse(val));
        node.left = DeserializeHelper(queue);
        node.right = DeserializeHelper(queue);
        return node;
    }
}
```

### Construct Tree from Preorder & Inorder (LC 105)
```csharp
private Dictionary<int, int> _inorderIndex;
private int _preIdx = 0;

public TreeNode BuildTree(int[] preorder, int[] inorder) {
    _inorderIndex = new Dictionary<int, int>();
    for (int i = 0; i < inorder.Length; i++)
        _inorderIndex[inorder[i]] = i;

    return Build(preorder, 0, inorder.Length - 1);
}

private TreeNode Build(int[] preorder, int inLeft, int inRight) {
    if (inLeft > inRight) return null;

    int rootVal = preorder[_preIdx++];
    var root = new TreeNode(rootVal);

    int inIdx = _inorderIndex[rootVal]; // root's position in inorder
    root.left = Build(preorder, inLeft, inIdx - 1);
    root.right = Build(preorder, inIdx + 1, inRight);
    return root;
}
```

### Kth Smallest in BST (LC 230) — Iterative Inorder
```csharp
public int KthSmallest(TreeNode root, int k) {
    var stack = new Stack<TreeNode>();
    var curr = root;

    while (curr != null || stack.Count > 0) {
        while (curr != null) {
            stack.Push(curr);
            curr = curr.left;
        }
        curr = stack.Pop();
        k--;
        if (k == 0) return curr.val;
        curr = curr.right;
    }
    return -1; // unreachable if k is valid
}
```

### Count Complete Tree Nodes (LC 222) — O(log²n)
```csharp
public int CountNodes(TreeNode root) {
    if (root == null) return 0;

    int leftDepth = GetDepth(root.left);
    int rightDepth = GetDepth(root.right);

    if (leftDepth == rightDepth) {
        // Left subtree is perfect → count = 2^leftDepth - 1 + 1 (root) + right count
        return (1 << leftDepth) + CountNodes(root.right);
    } else {
        // Right subtree is perfect (one level shorter) → count = 2^rightDepth + left count
        return (1 << rightDepth) + CountNodes(root.left);
    }
}

private int GetDepth(TreeNode node) {
    int d = 0;
    while (node != null) { d++; node = node.left; }
    return d;
}
```

### Vertical Order Traversal (LC 987)
```csharp
public IList<IList<int>> VerticalTraversal(TreeNode root) {
    // (col, row, val) tuples
    var nodes = new List<(int col, int row, int val)>();
    Dfs(root, 0, 0, nodes);

    nodes.Sort((a, b) => {
        if (a.col != b.col) return a.col.CompareTo(b.col);
        if (a.row != b.row) return a.row.CompareTo(b.row);
        return a.val.CompareTo(b.val);
    });

    var result = new List<IList<int>>();
    int prevCol = int.MinValue;

    foreach (var (col, row, val) in nodes) {
        if (col != prevCol) {
            result.Add(new List<int>());
            prevCol = col;
        }
        result[^1].Add(val);
    }
    return result;
}

private void Dfs(TreeNode node, int col, int row, List<(int, int, int)> nodes) {
    if (node == null) return;
    nodes.Add((col, row, node.val));
    Dfs(node.left, col - 1, row + 1, nodes);
    Dfs(node.right, col + 1, row + 1, nodes);
}
```

---

## 5. BST-Specific Operations

### Insert into BST
```csharp
public TreeNode InsertIntoBST(TreeNode root, int val) {
    if (root == null) return new TreeNode(val);
    if (val < root.val)
        root.left = InsertIntoBST(root.left, val);
    else
        root.right = InsertIntoBST(root.right, val);
    return root;
}
```

### Delete from BST
```csharp
public TreeNode DeleteNode(TreeNode root, int key) {
    if (root == null) return null;

    if (key < root.val)
        root.left = DeleteNode(root.left, key);
    else if (key > root.val)
        root.right = DeleteNode(root.right, key);
    else {
        // Found node to delete
        if (root.left == null) return root.right;
        if (root.right == null) return root.left;

        // Two children: replace with inorder successor (smallest in right subtree)
        TreeNode successor = root.right;
        while (successor.left != null) successor = successor.left;
        root.val = successor.val;
        root.right = DeleteNode(root.right, successor.val);
    }
    return root;
}
```

### Inorder Successor in BST
```csharp
public TreeNode InorderSuccessor(TreeNode root, TreeNode p) {
    TreeNode successor = null;
    while (root != null) {
        if (p.val < root.val) {
            successor = root; // root could be successor
            root = root.left;
        } else {
            root = root.right;
        }
    }
    return successor;
}
```

---

## 6. Morris Traversal (O(1) Space Inorder)

Traverses a binary tree without stack or recursion using threaded links.

```csharp
public IList<int> MorrisInorder(TreeNode root) {
    var result = new List<int>();
    TreeNode curr = root;

    while (curr != null) {
        if (curr.left == null) {
            result.Add(curr.val);
            curr = curr.right;
        } else {
            // Find inorder predecessor
            TreeNode pred = curr.left;
            while (pred.right != null && pred.right != curr)
                pred = pred.right;

            if (pred.right == null) {
                pred.right = curr; // create thread
                curr = curr.left;
            } else {
                pred.right = null; // remove thread
                result.Add(curr.val);
                curr = curr.right;
            }
        }
    }
    return result;
}
```
**Time:** O(n), **Space:** O(1) — useful when asked for constant-space traversal.

---

## 7. Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Forgetting base case `if (root == null)` | Always handle null first |
| Confusing height vs depth | Height = bottom-up (leaf=0). Depth = top-down (root=0) |
| BST validation using only parent | Must pass min/max range down, not just compare with parent |
| Modifying tree structure unintentionally | Return new node references when building trees |
| Using global variable without resetting | Reset `_maxSum`, `_diameter` etc. at the start of the public method |

---

## 8. Key Takeaways

1. **Most tree problems** use post-order logic: solve for children, combine at root.
2. **LCA** is a fundamental subroutine — understand the "left/right both non-null" insight.
3. **BST inorder = sorted** — use this for kth smallest, validation, and successor/predecessor.
4. **Serialization** (LC 297): preorder with null markers is the simplest approach.
5. **Level-order BFS** captures `queue.Count` at the start of each level.
6. **Morris traversal** for O(1) space — know it exists even if rarely asked to implement.
7. For **Google interviews**, LCA, Serialize/Deserialize, and Maximum Path Sum are top picks.
