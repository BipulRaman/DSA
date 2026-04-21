# Topic 9: Graphs — Detailed Notes

---

## 1. Graph Fundamentals

### Representation

**Adjacency List (most common in interviews):**
```csharp
// Unweighted
var graph = new Dictionary<int, List<int>>();
// or
var graph = new List<int>[n]; // index = node

// Weighted
var graph = new Dictionary<int, List<(int neighbor, int weight)>>();
```

**Adjacency Matrix:**
```csharp
int[,] graph = new int[n, n]; // graph[i][j] = weight or 0/1
```

| Representation | Space | Edge Lookup | Iterate Neighbors |
|----------------|-------|-------------|-------------------|
| Adjacency List | O(V + E) | O(degree) | O(degree) |
| Adjacency Matrix | O(V²) | O(1) | O(V) |

**Use adjacency list** for interviews unless the graph is dense.

### Graph Types
| Type | Description |
|------|-------------|
| Directed vs Undirected | Edges have direction, or don't |
| Weighted vs Unweighted | Edges have costs, or all edges = 1 |
| DAG | Directed Acyclic Graph — supports topo sort |
| Connected vs Disconnected | Can reach all nodes from any node, or not |

---

## 2. BFS (Breadth-First Search)

Explores level by level. Guarantees shortest path in **unweighted** graphs.

### Template
```csharp
public int Bfs(Dictionary<int, List<int>> graph, int start, int target) {
    var queue = new Queue<int>();
    var visited = new HashSet<int>();
    queue.Enqueue(start);
    visited.Add(start);
    int level = 0;

    while (queue.Count > 0) {
        int size = queue.Count;
        for (int i = 0; i < size; i++) {
            int node = queue.Dequeue();
            if (node == target) return level;

            foreach (int neighbor in graph[node]) {
                if (!visited.Contains(neighbor)) {
                    visited.Add(neighbor);
                    queue.Enqueue(neighbor);
                }
            }
        }
        level++;
    }
    return -1; // unreachable
}
```

### Multi-Source BFS
Start BFS from multiple sources simultaneously. All sources enqueued initially.

```csharp
// Rotting Oranges (LC 994)
public int OrangesRotting(int[][] grid) {
    int m = grid.Length, n = grid[0].Length;
    var queue = new Queue<(int r, int c)>();
    int fresh = 0;

    // Enqueue all rotten oranges (multiple sources)
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == 2) queue.Enqueue((i, j));
            else if (grid[i][j] == 1) fresh++;
        }

    if (fresh == 0) return 0;
    int[][] dirs = { new[]{0,1}, new[]{0,-1}, new[]{1,0}, new[]{-1,0} };
    int minutes = 0;

    while (queue.Count > 0) {
        int size = queue.Count;
        for (int i = 0; i < size; i++) {
            var (r, c) = queue.Dequeue();
            foreach (var d in dirs) {
                int nr = r + d[0], nc = c + d[1];
                if (nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] == 1) {
                    grid[nr][nc] = 2;
                    fresh--;
                    queue.Enqueue((nr, nc));
                }
            }
        }
        minutes++;
    }
    return fresh == 0 ? minutes - 1 : -1;
}
```

---

## 3. DFS (Depth-First Search)

Explores as deep as possible before backtracking.

### Template (Recursive — Grid)
```csharp
// Number of Islands (LC 200)
public int NumIslands(char[][] grid) {
    int count = 0;
    for (int i = 0; i < grid.Length; i++)
        for (int j = 0; j < grid[0].Length; j++)
            if (grid[i][j] == '1') {
                Dfs(grid, i, j);
                count++;
            }
    return count;
}

private void Dfs(char[][] grid, int r, int c) {
    if (r < 0 || r >= grid.Length || c < 0 || c >= grid[0].Length || grid[r][c] != '1')
        return;
    grid[r][c] = '0'; // mark visited
    Dfs(grid, r + 1, c);
    Dfs(grid, r - 1, c);
    Dfs(grid, r, c + 1);
    Dfs(grid, r, c - 1);
}
```

### Template (Iterative — Graph)
```csharp
public void DfsIterative(Dictionary<int, List<int>> graph, int start) {
    var stack = new Stack<int>();
    var visited = new HashSet<int>();
    stack.Push(start);

    while (stack.Count > 0) {
        int node = stack.Pop();
        if (visited.Contains(node)) continue;
        visited.Add(node);

        foreach (int neighbor in graph[node])
            if (!visited.Contains(neighbor))
                stack.Push(neighbor);
    }
}
```

### DFS Cycle Detection (Directed Graph)
Use three states: WHITE (unvisited), GRAY (in progress), BLACK (done).

```csharp
public bool HasCycle(int n, int[][] edges) {
    var graph = new List<int>[n];
    for (int i = 0; i < n; i++) graph[i] = new List<int>();
    foreach (var e in edges) graph[e[0]].Add(e[1]);

    var state = new int[n]; // 0=white, 1=gray, 2=black

    for (int i = 0; i < n; i++)
        if (state[i] == 0 && DfsCycle(graph, i, state))
            return true;
    return false;
}

private bool DfsCycle(List<int>[] graph, int node, int[] state) {
    state[node] = 1; // gray: being processed

    foreach (int next in graph[node]) {
        if (state[next] == 1) return true; // back edge = cycle
        if (state[next] == 0 && DfsCycle(graph, next, state))
            return true;
    }

    state[node] = 2; // black: done
    return false;
}
```

---

## 4. Topological Sort

Produces a linear ordering of vertices in a DAG such that for every edge `u → v`, `u` comes before `v`.

### Kahn's Algorithm (BFS-based)
```csharp
// Course Schedule II (LC 210)
public int[] FindOrder(int numCourses, int[][] prerequisites) {
    var graph = new List<int>[numCourses];
    var indegree = new int[numCourses];
    for (int i = 0; i < numCourses; i++) graph[i] = new List<int>();

    foreach (var p in prerequisites) {
        graph[p[1]].Add(p[0]); // p[1] → p[0]
        indegree[p[0]]++;
    }

    var queue = new Queue<int>();
    for (int i = 0; i < numCourses; i++)
        if (indegree[i] == 0) queue.Enqueue(i);

    var order = new List<int>();
    while (queue.Count > 0) {
        int node = queue.Dequeue();
        order.Add(node);

        foreach (int next in graph[node]) {
            indegree[next]--;
            if (indegree[next] == 0) queue.Enqueue(next);
        }
    }

    return order.Count == numCourses ? order.ToArray() : Array.Empty<int>();
}
```

### Alien Dictionary (LC 269) — Google Classic
```csharp
public string AlienOrder(string[] words) {
    var graph = new Dictionary<char, HashSet<char>>();
    var indegree = new Dictionary<char, int>();

    // Initialize all characters
    foreach (string w in words)
        foreach (char c in w) {
            if (!graph.ContainsKey(c)) graph[c] = new HashSet<char>();
            if (!indegree.ContainsKey(c)) indegree[c] = 0;
        }

    // Build edges by comparing adjacent words
    for (int i = 0; i < words.Length - 1; i++) {
        string w1 = words[i], w2 = words[i + 1];
        int minLen = Math.Min(w1.Length, w2.Length);

        // Edge case: "abc" before "ab" is invalid
        if (w1.Length > w2.Length && w1.Substring(0, minLen) == w2.Substring(0, minLen))
            return "";

        for (int j = 0; j < minLen; j++) {
            if (w1[j] != w2[j]) {
                if (graph[w1[j]].Add(w2[j])) // new edge
                    indegree[w2[j]]++;
                break; // only first difference matters
            }
        }
    }

    // Kahn's BFS
    var queue = new Queue<char>();
    foreach (var (ch, deg) in indegree)
        if (deg == 0) queue.Enqueue(ch);

    var sb = new System.Text.StringBuilder();
    while (queue.Count > 0) {
        char c = queue.Dequeue();
        sb.Append(c);
        foreach (char next in graph[c]) {
            indegree[next]--;
            if (indegree[next] == 0) queue.Enqueue(next);
        }
    }

    return sb.Length == indegree.Count ? sb.ToString() : ""; // cycle check
}
```

---

## 5. Shortest Path Algorithms

### Dijkstra's Algorithm
For **non-negative weighted** graphs. Time: O((V + E) log V) with priority queue.

```csharp
// Network Delay Time (LC 743)
public int NetworkDelayTime(int[][] times, int n, int k) {
    var graph = new Dictionary<int, List<(int to, int w)>>();
    for (int i = 1; i <= n; i++) graph[i] = new List<(int, int)>();
    foreach (var t in times) graph[t[0]].Add((t[1], t[2]));

    var dist = new int[n + 1];
    Array.Fill(dist, int.MaxValue);
    dist[k] = 0;

    var pq = new PriorityQueue<int, int>(); // (node, distance)
    pq.Enqueue(k, 0);

    while (pq.Count > 0) {
        pq.TryDequeue(out int node, out int d);
        if (d > dist[node]) continue; // stale entry

        foreach (var (next, w) in graph[node]) {
            int newDist = d + w;
            if (newDist < dist[next]) {
                dist[next] = newDist;
                pq.Enqueue(next, newDist);
            }
        }
    }

    int maxDist = 0;
    for (int i = 1; i <= n; i++) {
        if (dist[i] == int.MaxValue) return -1;
        maxDist = Math.Max(maxDist, dist[i]);
    }
    return maxDist;
}
```

### Dijkstra on Grid

```csharp
// Swim in Rising Water (LC 778)
public int SwimInWater(int[][] grid) {
    int n = grid.Length;
    var dist = new int[n, n];
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            dist[i, j] = int.MaxValue;

    dist[0, 0] = grid[0][0];
    var pq = new PriorityQueue<(int r, int c), int>();
    pq.Enqueue((0, 0), grid[0][0]);
    int[][] dirs = { new[]{0,1}, new[]{0,-1}, new[]{1,0}, new[]{-1,0} };

    while (pq.Count > 0) {
        var (r, c) = pq.Dequeue();

        if (r == n - 1 && c == n - 1) return dist[r, c];

        foreach (var d in dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < n && nc >= 0 && nc < n) {
                int newDist = Math.Max(dist[r, c], grid[nr][nc]);
                if (newDist < dist[nr, nc]) {
                    dist[nr, nc] = newDist;
                    pq.Enqueue((nr, nc), newDist);
                }
            }
        }
    }
    return dist[n - 1, n - 1];
}
```

### BFS with Constraints (Bellman-Ford Variant)

```csharp
// Cheapest Flights Within K Stops (LC 787)
public int FindCheapestPrice(int n, int[][] flights, int src, int dst, int k) {
    var prices = new int[n];
    Array.Fill(prices, int.MaxValue);
    prices[src] = 0;

    for (int i = 0; i <= k; i++) { // k+1 rounds = at most k stops
        var temp = (int[])prices.Clone();
        foreach (var f in flights) {
            int from = f[0], to = f[1], cost = f[2];
            if (prices[from] != int.MaxValue)
                temp[to] = Math.Min(temp[to], prices[from] + cost);
        }
        prices = temp;
    }
    return prices[dst] == int.MaxValue ? -1 : prices[dst];
}
```

---

## 6. Union-Find (Disjoint Set Union)

### Implementation
```csharp
public class UnionFind {
    private int[] _parent;
    private int[] _rank;
    public int Components { get; private set; }

    public UnionFind(int n) {
        _parent = new int[n];
        _rank = new int[n];
        Components = n;
        for (int i = 0; i < n; i++) _parent[i] = i;
    }

    public int Find(int x) {
        if (_parent[x] != x)
            _parent[x] = Find(_parent[x]); // path compression
        return _parent[x];
    }

    public bool Union(int x, int y) {
        int px = Find(x), py = Find(y);
        if (px == py) return false; // already connected

        // Union by rank
        if (_rank[px] < _rank[py]) (px, py) = (py, px);
        _parent[py] = px;
        if (_rank[px] == _rank[py]) _rank[px]++;
        Components--;
        return true;
    }

    public bool Connected(int x, int y) => Find(x) == Find(y);
}
```

**Complexity:** Nearly O(1) amortized per `Find`/`Union` with path compression + union by rank (inverse Ackermann).

### Accounts Merge (LC 721) — Google Favorite
```csharp
public IList<IList<string>> AccountsMerge(IList<IList<string>> accounts) {
    var emailToId = new Dictionary<string, int>();
    var emailToName = new Dictionary<string, string>();
    int id = 0;

    // Assign an ID to each unique email
    foreach (var account in accounts) {
        string name = account[0];
        for (int i = 1; i < account.Count; i++) {
            if (!emailToId.ContainsKey(account[i]))
                emailToId[account[i]] = id++;
            emailToName[account[i]] = name;
        }
    }

    var uf = new UnionFind(id);

    // Union all emails within the same account
    foreach (var account in accounts) {
        int firstId = emailToId[account[1]];
        for (int i = 2; i < account.Count; i++)
            uf.Union(firstId, emailToId[account[i]]);
    }

    // Group emails by root
    var groups = new Dictionary<int, List<string>>();
    foreach (var (email, eid) in emailToId) {
        int root = uf.Find(eid);
        if (!groups.ContainsKey(root))
            groups[root] = new List<string>();
        groups[root].Add(email);
    }

    // Build result
    var result = new List<IList<string>>();
    foreach (var (root, emails) in groups) {
        emails.Sort(StringComparer.Ordinal);
        emails.Insert(0, emailToName[emails[0]]);
        result.Add(emails);
    }
    return result;
}
```

### Redundant Connection (LC 684)
```csharp
public int[] FindRedundantConnection(int[][] edges) {
    var uf = new UnionFind(edges.Length + 1);
    foreach (var e in edges) {
        if (!uf.Union(e[0], e[1]))
            return e; // this edge creates a cycle
    }
    return Array.Empty<int>();
}
```

---

## 7. BFS vs DFS Decision Guide

| Scenario | Use |
|----------|-----|
| Shortest path (unweighted) | BFS |
| Shortest path (weighted, non-negative) | Dijkstra |
| Shortest path (negative weights) | Bellman-Ford |
| Connected components | BFS or DFS |
| Cycle detection (directed) | DFS with 3 colors |
| Cycle detection (undirected) | Union-Find or DFS with parent |
| Topological ordering | Kahn's BFS or DFS postorder reverse |
| Dynamic connectivity | Union-Find |
| Level-by-level processing | BFS |
| Path finding / exhaustive search | DFS + backtracking |

---

## 8. Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Forgetting to mark visited BEFORE enqueuing (BFS) | Add to `visited` when enqueuing, not when dequeuing |
| Stack overflow with DFS on large grids | Use iterative DFS with explicit stack |
| Directed vs undirected cycle detection | Directed needs 3 states; undirected needs parent tracking |
| Not handling disconnected components | Loop over all nodes, not just node 0 |
| Union-Find without path compression | Always implement path compression for amortized O(1) |
| Dijkstra with negative edges | Use Bellman-Ford instead |

---

## 9. Key Takeaways

1. **BFS** = shortest path in unweighted graphs. **Dijkstra** = shortest path in non-negative weighted graphs.
2. **Topological sort** works only on DAGs. Detects cycles if not all nodes are processed.
3. **Union-Find** is the best choice for dynamic "are these connected?" queries.
4. **Multi-source BFS** — enqueue all sources initially (rotting oranges, walls & gates).
5. **Alien Dictionary** is the quintessential Google topo sort problem.
6. **Accounts Merge** is the quintessential Google Union-Find problem.
7. Graph problems on grids: treat each cell as a node, 4 neighbors as edges.
