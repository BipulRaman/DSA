# Topic 7: Tries (Prefix Trees) — Detailed Notes

---

## 1. Core Concept

A **Trie** (prefix tree) is a tree-like data structure for storing strings, where each node represents a character and paths from root to marked nodes form words.

```
          root
        /  |  \
       a   b   c
      / \      |
     p   n     a
     |   |     |
     p   d     t
     |
     l
     |
     e
Words: "apple", "and", "cat"
```

### Properties
- Each node has up to 26 children (for lowercase English)
- Shared prefixes share the same path → space efficient for common prefixes
- **Not** a binary tree — each node can have multiple children

### Complexity
| Operation | Time | Notes |
|-----------|------|-------|
| Insert | O(L) | L = word length |
| Search | O(L) | Exact match |
| StartsWith | O(P) | P = prefix length |
| Space | O(N × L × 26) | Worst case (no shared prefixes) |

---

## 2. Implementation

### Basic Trie (LC 208)
```csharp
public class TrieNode {
    public TrieNode[] Children = new TrieNode[26];
    public bool IsEnd = false;
}

public class Trie {
    private readonly TrieNode _root = new TrieNode();

    public void Insert(string word) {
        TrieNode node = _root;
        foreach (char c in word) {
            int idx = c - 'a';
            if (node.Children[idx] == null)
                node.Children[idx] = new TrieNode();
            node = node.Children[idx];
        }
        node.IsEnd = true;
    }

    public bool Search(string word) {
        TrieNode node = FindNode(word);
        return node != null && node.IsEnd;
    }

    public bool StartsWith(string prefix) {
        return FindNode(prefix) != null;
    }

    private TrieNode FindNode(string s) {
        TrieNode node = _root;
        foreach (char c in s) {
            int idx = c - 'a';
            if (node.Children[idx] == null) return null;
            node = node.Children[idx];
        }
        return node;
    }
}
```

### Dictionary-Based Trie (Flexible Character Set)
```csharp
public class TrieNode {
    public Dictionary<char, TrieNode> Children = new();
    public bool IsEnd = false;
}

// Insert:
foreach (char c in word) {
    if (!node.Children.ContainsKey(c))
        node.Children[c] = new TrieNode();
    node = node.Children[c];
}
node.IsEnd = true;
```

**When to use which:**
- **Array-based (26 children):** Lowercase English only, faster access, more memory
- **Dictionary-based:** Mixed character sets, unicode, sparse children

---

## 3. Key Problems

### Design Add and Search Words (LC 211) — Trie + DFS
Supports `.` wildcard matching any single character.

```csharp
public class WordDictionary {
    private readonly TrieNode _root = new TrieNode();

    public void AddWord(string word) {
        TrieNode node = _root;
        foreach (char c in word) {
            int idx = c - 'a';
            if (node.Children[idx] == null)
                node.Children[idx] = new TrieNode();
            node = node.Children[idx];
        }
        node.IsEnd = true;
    }

    public bool Search(string word) {
        return Dfs(_root, word, 0);
    }

    private bool Dfs(TrieNode node, string word, int index) {
        if (index == word.Length) return node.IsEnd;

        char c = word[index];
        if (c == '.') {
            // Try all 26 possible children
            for (int i = 0; i < 26; i++) {
                if (node.Children[i] != null && Dfs(node.Children[i], word, index + 1))
                    return true;
            }
            return false;
        } else {
            int idx = c - 'a';
            if (node.Children[idx] == null) return false;
            return Dfs(node.Children[idx], word, index + 1);
        }
    }
}
```

### Word Search II (LC 212) — Trie + Grid Backtracking
Find all words from a dictionary that can be formed on a grid.

```csharp
public class Solution {
    public IList<string> FindWords(char[][] board, string[] words) {
        // Build trie from word list
        var root = new TrieNode();
        foreach (string word in words) {
            var node = root;
            foreach (char c in word) {
                int idx = c - 'a';
                if (node.Children[idx] == null)
                    node.Children[idx] = new TrieNode();
                node = node.Children[idx];
            }
            node.Word = word; // store full word at end node
        }

        var result = new List<string>();
        int m = board.Length, n = board[0].Length;

        for (int i = 0; i < m; i++)
            for (int j = 0; j < n; j++)
                Dfs(board, i, j, root, result);

        return result;
    }

    private void Dfs(char[][] board, int r, int c, TrieNode node, List<string> result) {
        if (r < 0 || r >= board.Length || c < 0 || c >= board[0].Length)
            return;

        char ch = board[r][c];
        if (ch == '#' || node.Children[ch - 'a'] == null) return;

        node = node.Children[ch - 'a'];

        if (node.Word != null) {
            result.Add(node.Word);
            node.Word = null; // avoid duplicates
        }

        board[r][c] = '#'; // mark visited
        Dfs(board, r + 1, c, node, result);
        Dfs(board, r - 1, c, node, result);
        Dfs(board, r, c + 1, node, result);
        Dfs(board, r, c - 1, node, result);
        board[r][c] = ch; // restore
    }
}

// Modified TrieNode with Word field
public class TrieNode {
    public TrieNode[] Children = new TrieNode[26];
    public string Word = null; // non-null if a word ends here
}
```

**Optimization:** Store the full word at the end node instead of tracking the path. Remove found words from trie to prune.

### Search Suggestions System (LC 1268)
```csharp
public IList<IList<string>> SuggestedProducts(string[] products, string searchWord) {
    Array.Sort(products); // sort lexicographically first
    var root = new TrieNodeExt();

    // Build trie, storing up to 3 suggestions at each node
    foreach (string product in products) {
        var node = root;
        foreach (char c in product) {
            int idx = c - 'a';
            if (node.Children[idx] == null)
                node.Children[idx] = new TrieNodeExt();
            node = node.Children[idx];
            if (node.Suggestions.Count < 3)
                node.Suggestions.Add(product);
        }
    }

    // Query
    var result = new List<IList<string>>();
    var curr = root;
    foreach (char c in searchWord) {
        if (curr != null)
            curr = curr.Children[c - 'a'];
        result.Add(curr != null ? curr.Suggestions : new List<string>());
    }
    return result;
}

public class TrieNodeExt {
    public TrieNodeExt[] Children = new TrieNodeExt[26];
    public List<string> Suggestions = new();
}
```

---

## 4. Trie Variations

### Counting Trie
Store a count at each node to support frequency queries.

```csharp
public class TrieNode {
    public TrieNode[] Children = new TrieNode[26];
    public int PrefixCount = 0; // words passing through this node
    public int WordCount = 0;   // words ending at this node
}
```

### Bitwise Trie (XOR problems)
Used for maximum XOR queries — insert numbers bit by bit (MSB first).

```csharp
// Maximum XOR of Two Numbers (LC 421)
public class BitTrie {
    private int[] children = new int[2]; // 0-child, 1-child
    // Use arrays of nodes for efficiency
}
```

---

## 5. When to Use a Trie vs Other Structures

| Approach | Use When |
|----------|----------|
| **Trie** | Multiple prefix queries, autocomplete, word dictionary with wildcards |
| **HashSet** | Only need exact word lookup, no prefix queries |
| **Sorted Array + BS** | Prefix search with `Array.BinarySearch` + range check |
| **Trie + Backtracking** | Word search on grid (LC 212) — trie prunes impossible paths early |

---

## 6. Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Confusing `Search` and `StartsWith` | `Search` requires `IsEnd == true`; `StartsWith` only requires the path exists |
| Not handling duplicate words in Word Search II | Set `node.Word = null` after adding to result |
| Memory overhead with sparse tries | Use Dictionary-based children for large/sparse character sets |
| Off-by-one in wildcard DFS | Check `index == word.Length` as base case |

---

## 7. Key Takeaways

1. **Trie = prefix-sharing tree.** O(L) insert/search where L = word length.
2. **Word Search II** (LC 212) is the canonical hard trie problem — trie + grid backtracking + pruning.
3. **Wildcard `.`** support requires DFS branching at each wildcard position.
4. **Store data at nodes** (suggestions, counts, full words) to avoid recomputation.
5. **Trie prunes search space** — if a prefix doesn't exist, skip all words with that prefix.
6. In interviews, mention the **space trade-off**: tries use more memory than hash sets but enable prefix operations.
