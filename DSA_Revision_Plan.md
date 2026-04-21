# DSA Revision Plan

> **Target Role:** Senior Software Engineer (L5/E5/IC3 equivalent) at top tech companies  
> **Interview Format:** Typically 4–6 rounds — 2–3 Coding, 1–2 System Design, 1 Behavioral/Leadership  
> **Timeline:** 8–12 weeks recommended

---

## Table of Contents

1. [Interview Structure Overview](#interview-structure-overview)
2. [Coding — Topic-Wise Plan & LeetCode Problems](#coding--topic-wise-plan--leetcode-problems)
   - [Arrays & Hashing](#1-arrays--hashing)
   - [Two Pointers & Sliding Window](#2-two-pointers--sliding-window)
   - [Binary Search](#3-binary-search)
   - [Stacks & Monotonic Stacks](#4-stacks--monotonic-stacks)
   - [Linked Lists](#5-linked-lists)
   - [Trees (Binary Trees & BSTs)](#6-trees-binary-trees--bsts)
   - [Tries](#7-tries)
   - [Heaps / Priority Queues](#8-heaps--priority-queues)
   - [Graphs — BFS / DFS](#9-graphs--bfs--dfs)
   - [Graphs — Topological Sort](#10-graphs--topological-sort)
   - [Graphs — Shortest Path](#11-graphs--shortest-path)
   - [Graphs — Union Find](#12-graphs--union-find)
   - [Dynamic Programming — 1D](#13-dynamic-programming--1d)
   - [Dynamic Programming — 2D / Knapsack](#14-dynamic-programming--2d--knapsack)
   - [Dynamic Programming — Intervals & Advanced](#15-dynamic-programming--intervals--advanced)
   - [Greedy Algorithms](#16-greedy-algorithms)
   - [Backtracking & Recursion](#17-backtracking--recursion)
   - [Bit Manipulation](#18-bit-manipulation)
   - [Math & Geometry](#19-math--geometry)
   - [Intervals](#20-intervals)
   - [Strings & Pattern Matching](#21-strings--pattern-matching)
   - [Design / OOP Problems](#22-design--oop-problems)
3. [System Design](#system-design)
4. [Behavioral & Leadership](#behavioral--leadership)
5. [Week-by-Week Study Schedule](#week-by-week-study-schedule)
6. [Tips for Senior SWE Candidates](#tips-for-senior-swe-candidates)

---

## Interview Structure Overview

| Round | Focus | Duration | What's Evaluated |
|-------|-------|----------|-----------------|
| Coding 1 | DSA problem-solving | 45–60 min | Code quality, correctness, edge cases, complexity analysis |
| Coding 2 | DSA problem-solving | 45–60 min | Optimization, follow-ups, communication |
| System Design | Large-scale system | 45–60 min | Architecture, scalability, trade-offs, depth |
| Behavioral | Leadership & collaboration | 30–45 min | Leadership, conflict resolution, impact |
| Additional | Coding or Design (varies) | 45–60 min | Depends on company and interviewer |

**Senior Bar:** You are expected to solve **medium problems optimally** and make **strong progress on hard problems**. Clean, bug-free code with thorough edge-case handling. In system design, drive the discussion independently and go deep on 1–2 components.

---

## Coding — Topic-Wise Plan & LeetCode Problems

### 1. Arrays & Hashing

**Key Concepts:** Hash maps, frequency counting, prefix sums, index mapping, subarrays.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Two Sum | Easy | [LC 1](https://leetcode.com/problems/two-sum/) | Warm-up, hash map |
| 2 | Group Anagrams | Medium | [LC 49](https://leetcode.com/problems/group-anagrams/) | Sorted key or char count key |
| 3 | Top K Frequent Elements | Medium | [LC 347](https://leetcode.com/problems/top-k-frequent-elements/) | Bucket sort / heap |
| 4 | Product of Array Except Self | Medium | [LC 238](https://leetcode.com/problems/product-of-array-except-self/) | Prefix & suffix products |
| 5 | Longest Consecutive Sequence | Medium | [LC 128](https://leetcode.com/problems/longest-consecutive-sequence/) | Hash set, O(n) |
| 6 | Subarray Sum Equals K | Medium | [LC 560](https://leetcode.com/problems/subarray-sum-equals-k/) | Prefix sum + hash map |
| 7 | First Missing Positive | Hard | [LC 41](https://leetcode.com/problems/first-missing-positive/) | Cyclic sort / index marking |
| 8 | Contiguous Array | Medium | [LC 525](https://leetcode.com/problems/contiguous-array/) | Prefix sum with hash map |
| 9 | 4Sum II | Medium | [LC 454](https://leetcode.com/problems/4sum-ii/) | Two-pair hash map |
| 10 | Encode and Decode Strings | Medium | [LC 271](https://leetcode.com/problems/encode-and-decode-strings/) | Length-prefix encoding |

---

### 2. Two Pointers & Sliding Window

**Key Concepts:** Sorted array tricks, shrink/expand window, variable-length window, fixed-length window.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | 3Sum | Medium | [LC 15](https://leetcode.com/problems/3sum/) | Sort + two pointers, skip duplicates |
| 2 | Container With Most Water | Medium | [LC 11](https://leetcode.com/problems/container-with-most-water/) | Greedy two pointers |
| 3 | Trapping Rain Water | Hard | [LC 42](https://leetcode.com/problems/trapping-rain-water/) | Two-pointer or stack |
| 4 | Longest Substring Without Repeating Characters | Medium | [LC 3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Sliding window + set |
| 5 | Minimum Window Substring | Hard | [LC 76](https://leetcode.com/problems/minimum-window-substring/) | Classic sliding window |
| 6 | Sliding Window Maximum | Hard | [LC 239](https://leetcode.com/problems/sliding-window-maximum/) | Monotonic deque |
| 7 | Longest Repeating Character Replacement | Medium | [LC 424](https://leetcode.com/problems/longest-repeating-character-replacement/) | Window + max frequency |
| 8 | Minimum Size Subarray Sum | Medium | [LC 209](https://leetcode.com/problems/minimum-size-subarray-sum/) | Shrinkable window |
| 9 | Subarrays with K Different Integers | Hard | [LC 992](https://leetcode.com/problems/subarrays-with-k-different-integers/) | atMost(K) - atMost(K-1) |
| 10 | Fruit Into Baskets | Medium | [LC 904](https://leetcode.com/problems/fruit-into-baskets/) | Sliding window variant |

---

### 3. Binary Search

**Key Concepts:** Search space reduction, boundary finding, search on answer, rotated arrays.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Binary Search | Easy | [LC 704](https://leetcode.com/problems/binary-search/) | Template practice |
| 2 | Search in Rotated Sorted Array | Medium | [LC 33](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Identify sorted half |
| 3 | Find Minimum in Rotated Sorted Array | Medium | [LC 153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Binary search on rotation |
| 4 | Koko Eating Bananas | Medium | [LC 875](https://leetcode.com/problems/koko-eating-bananas/) | Binary search on answer |
| 5 | Median of Two Sorted Arrays | Hard | [LC 4](https://leetcode.com/problems/median-of-two-sorted-arrays/) | **Google favorite** — partition-based |
| 6 | Find Peak Element | Medium | [LC 162](https://leetcode.com/problems/find-peak-element/) | Gradient-based BS |
| 7 | Search a 2D Matrix II | Medium | [LC 240](https://leetcode.com/problems/search-a-2d-matrix-ii/) | Staircase search |
| 8 | Split Array Largest Sum | Hard | [LC 410](https://leetcode.com/problems/split-array-largest-sum/) | BS on answer + greedy check |
| 9 | Capacity To Ship Packages | Medium | [LC 1011](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) | BS on answer |
| 10 | Aggressive Cows (SPOJ) / Magnetic Force Between Two Balls | Medium | [LC 1552](https://leetcode.com/problems/magnetic-force-between-two-balls/) | BS on answer |

---

### 4. Stacks & Monotonic Stacks

**Key Concepts:** LIFO processing, next greater/smaller element, expression evaluation, monotonic invariants.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Valid Parentheses | Easy | [LC 20](https://leetcode.com/problems/valid-parentheses/) | Classic stack |
| 2 | Daily Temperatures | Medium | [LC 739](https://leetcode.com/problems/daily-temperatures/) | Monotonic decreasing stack |
| 3 | Largest Rectangle in Histogram | Hard | [LC 84](https://leetcode.com/problems/largest-rectangle-in-histogram/) | **Google classic** — monotonic stack |
| 4 | Maximal Rectangle | Hard | [LC 85](https://leetcode.com/problems/maximal-rectangle/) | Build on histogram |
| 5 | Basic Calculator II | Medium | [LC 227](https://leetcode.com/problems/basic-calculator-ii/) | Operator precedence |
| 6 | Basic Calculator | Hard | [LC 224](https://leetcode.com/problems/basic-calculator/) | Recursive or stack-based |
| 7 | Min Stack | Medium | [LC 155](https://leetcode.com/problems/min-stack/) | Auxiliary stack |
| 8 | Asteroid Collision | Medium | [LC 735](https://leetcode.com/problems/asteroid-collision/) | Stack simulation |
| 9 | Remove K Digits | Medium | [LC 402](https://leetcode.com/problems/remove-k-digits/) | Monotonic stack + greedy |
| 10 | Online Stock Span | Medium | [LC 901](https://leetcode.com/problems/online-stock-span/) | Monotonic stack |

---

### 5. Linked Lists

**Key Concepts:** Fast/slow pointers, reversal, merge, dummy head technique.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Reverse Linked List | Easy | [LC 206](https://leetcode.com/problems/reverse-linked-list/) | Iterative & recursive |
| 2 | Linked List Cycle II | Medium | [LC 142](https://leetcode.com/problems/linked-list-cycle-ii/) | Floyd's algorithm |
| 3 | Merge K Sorted Lists | Hard | [LC 23](https://leetcode.com/problems/merge-k-sorted-lists/) | Heap or divide & conquer |
| 4 | LRU Cache | Medium | [LC 146](https://leetcode.com/problems/lru-cache/) | **Google favorite** — doubly LL + hash map |
| 5 | Copy List with Random Pointer | Medium | [LC 138](https://leetcode.com/problems/copy-list-with-random-pointer/) | Hash map or interleaving |
| 6 | Reverse Nodes in K-Group | Hard | [LC 25](https://leetcode.com/problems/reverse-nodes-in-k-group/) | In-place reversal |
| 7 | Add Two Numbers II | Medium | [LC 445](https://leetcode.com/problems/add-two-numbers-ii/) | Stack or reverse |
| 8 | Flatten a Multilevel Doubly Linked List | Medium | [LC 430](https://leetcode.com/problems/flatten-a-multilevel-doubly-linked-list/) | DFS/stack |

---

### 6. Trees (Binary Trees & BSTs)

**Key Concepts:** Traversals (in/pre/post/level), recursion, BST properties, LCA, serialization.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Binary Tree Level Order Traversal | Medium | [LC 102](https://leetcode.com/problems/binary-tree-level-order-traversal/) | BFS template |
| 2 | Lowest Common Ancestor of a Binary Tree | Medium | [LC 236](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | **Google classic** |
| 3 | Binary Tree Maximum Path Sum | Hard | [LC 124](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | Post-order, global max |
| 4 | Serialize and Deserialize Binary Tree | Hard | [LC 297](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) | **Google favorite** |
| 5 | Validate Binary Search Tree | Medium | [LC 98](https://leetcode.com/problems/validate-binary-search-tree/) | In-order or range check |
| 6 | Kth Smallest Element in a BST | Medium | [LC 230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | In-order traversal |
| 7 | Construct Binary Tree from Preorder and Inorder | Medium | [LC 105](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | Divide & conquer |
| 8 | Diameter of Binary Tree | Easy | [LC 543](https://leetcode.com/problems/diameter-of-binary-tree/) | Post-order height |
| 9 | Count Complete Tree Nodes | Medium | [LC 222](https://leetcode.com/problems/count-complete-tree-nodes/) | O(log²n) trick |
| 10 | Binary Tree Right Side View | Medium | [LC 199](https://leetcode.com/problems/binary-tree-right-side-view/) | BFS last node per level |
| 11 | Vertical Order Traversal | Hard | [LC 987](https://leetcode.com/problems/vertical-order-traversal-of-a-binary-tree/) | BFS + column tracking |
| 12 | Flatten Binary Tree to Linked List | Medium | [LC 114](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/) | Morris-like or stack |

---

### 7. Tries

**Key Concepts:** Prefix trees, character-by-character insertion/search, wildcard matching.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Implement Trie (Prefix Tree) | Medium | [LC 208](https://leetcode.com/problems/implement-trie-prefix-tree/) | Core template |
| 2 | Design Add and Search Words | Medium | [LC 211](https://leetcode.com/problems/design-add-and-search-words-data-structure/) | Trie + DFS for '.' |
| 3 | Word Search II | Hard | [LC 212](https://leetcode.com/problems/word-search-ii/) | Trie + backtracking on grid |
| 4 | Search Suggestions System | Medium | [LC 1268](https://leetcode.com/problems/search-suggestions-system/) | Trie + DFS |
| 5 | Palindrome Pairs | Hard | [LC 336](https://leetcode.com/problems/palindrome-pairs/) | Trie for reverse words |

---

### 8. Heaps / Priority Queues

**Key Concepts:** Top-K patterns, merge K streams, scheduling, median tracking.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Find Median from Data Stream | Hard | [LC 295](https://leetcode.com/problems/find-median-from-data-stream/) | Two heaps |
| 2 | Merge K Sorted Lists | Hard | [LC 23](https://leetcode.com/problems/merge-k-sorted-lists/) | Min-heap of K pointers |
| 3 | Task Scheduler | Medium | [LC 621](https://leetcode.com/problems/task-scheduler/) | Max-heap + cooldown |
| 4 | Kth Largest Element in an Array | Medium | [LC 215](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Quickselect or heap |
| 5 | Reorganize String | Medium | [LC 767](https://leetcode.com/problems/reorganize-string/) | Max-heap greedy |
| 6 | Top K Frequent Words | Medium | [LC 692](https://leetcode.com/problems/top-k-frequent-words/) | Heap + custom comparator |
| 7 | Smallest Range Covering Elements from K Lists | Hard | [LC 632](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/) | Min-heap + sliding window |
| 8 | IPO | Hard | [LC 502](https://leetcode.com/problems/ipo/) | Two heaps greedy |

---

### 9. Graphs — BFS / DFS

**Key Concepts:** Grid traversal, connected components, cycle detection, flood fill, multi-source BFS.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Number of Islands | Medium | [LC 200](https://leetcode.com/problems/number-of-islands/) | DFS/BFS flood fill |
| 2 | Clone Graph | Medium | [LC 133](https://leetcode.com/problems/clone-graph/) | BFS + hash map |
| 3 | Word Ladder | Hard | [LC 127](https://leetcode.com/problems/word-ladder/) | BFS level-by-level |
| 4 | Surrounded Regions | Medium | [LC 130](https://leetcode.com/problems/surrounded-regions/) | Border DFS |
| 5 | Pacific Atlantic Water Flow | Medium | [LC 417](https://leetcode.com/problems/pacific-atlantic-water-flow/) | Two-source reverse DFS |
| 6 | Rotting Oranges | Medium | [LC 994](https://leetcode.com/problems/rotting-oranges/) | Multi-source BFS |
| 7 | Shortest Path in Binary Matrix | Medium | [LC 1091](https://leetcode.com/problems/shortest-path-in-binary-matrix/) | BFS 8-directional |
| 8 | Walls and Gates | Medium | [LC 286](https://leetcode.com/problems/walls-and-gates/) | Multi-source BFS |
| 9 | Graph Valid Tree | Medium | [LC 261](https://leetcode.com/problems/graph-valid-tree/) | DFS cycle detection |
| 10 | Bus Routes | Hard | [LC 815](https://leetcode.com/problems/bus-routes/) | BFS on routes graph |

---

### 10. Graphs — Topological Sort

**Key Concepts:** DAG ordering, Kahn's BFS, DFS-based topo sort, dependency resolution.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Course Schedule | Medium | [LC 207](https://leetcode.com/problems/course-schedule/) | Cycle detection via topo sort |
| 2 | Course Schedule II | Medium | [LC 210](https://leetcode.com/problems/course-schedule-ii/) | Return topo order |
| 3 | Alien Dictionary | Hard | [LC 269](https://leetcode.com/problems/alien-dictionary/) | **Google classic** — build graph from words |
| 4 | Minimum Height Trees | Medium | [LC 310](https://leetcode.com/problems/minimum-height-trees/) | Leaf trimming |
| 5 | Sequence Reconstruction | Medium | [LC 444](https://leetcode.com/problems/sequence-reconstruction/) | Unique topo order |
| 6 | Parallel Courses | Medium | [LC 1136](https://leetcode.com/problems/parallel-courses/) | Longest path in DAG |

---

### 11. Graphs — Shortest Path

**Key Concepts:** Dijkstra, Bellman-Ford, BFS 0-1, A*, shortest path with constraints.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Network Delay Time | Medium | [LC 743](https://leetcode.com/problems/network-delay-time/) | Dijkstra template |
| 2 | Cheapest Flights Within K Stops | Medium | [LC 787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) | BFS/Bellman-Ford with constraint |
| 3 | Path with Maximum Probability | Medium | [LC 1514](https://leetcode.com/problems/path-with-maximum-probability/) | Modified Dijkstra |
| 4 | Swim in Rising Water | Hard | [LC 778](https://leetcode.com/problems/swim-in-rising-water/) | Dijkstra on grid |
| 5 | Shortest Path with Alternating Colors | Medium | [LC 1129](https://leetcode.com/problems/shortest-path-with-alternating-colors/) | BFS with state |
| 6 | Path With Minimum Effort | Medium | [LC 1631](https://leetcode.com/problems/path-with-minimum-effort/) | BS + BFS or Dijkstra |

---

### 12. Graphs — Union Find

**Key Concepts:** Disjoint Set Union, path compression, union by rank, connected components.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Number of Connected Components | Medium | [LC 323](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) | Basic UF |
| 2 | Redundant Connection | Medium | [LC 684](https://leetcode.com/problems/redundant-connection/) | Cycle detection via UF |
| 3 | Accounts Merge | Medium | [LC 721](https://leetcode.com/problems/accounts-merge/) | **Google favorite** — UF + email mapping |
| 4 | Number of Islands II | Hard | [LC 305](https://leetcode.com/problems/number-of-islands-ii/) | Dynamic UF |
| 5 | Smallest String With Swaps | Medium | [LC 1202](https://leetcode.com/problems/smallest-string-with-swaps/) | UF + sort components |
| 6 | Most Stones Removed | Medium | [LC 947](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/) | UF on rows/cols |

---

### 13. Dynamic Programming — 1D

**Key Concepts:** Subproblem definition, state transitions, memoization vs tabulation.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Climbing Stairs | Easy | [LC 70](https://leetcode.com/problems/climbing-stairs/) | Base case |
| 2 | House Robber | Medium | [LC 198](https://leetcode.com/problems/house-robber/) | skip/take pattern |
| 3 | Longest Increasing Subsequence | Medium | [LC 300](https://leetcode.com/problems/longest-increasing-subsequence/) | O(n log n) patience sort |
| 4 | Word Break | Medium | [LC 139](https://leetcode.com/problems/word-break/) | DP + trie/set |
| 5 | Decode Ways | Medium | [LC 91](https://leetcode.com/problems/decode-ways/) | String DP |
| 6 | Coin Change | Medium | [LC 322](https://leetcode.com/problems/coin-change/) | Unbounded knapsack variant |
| 7 | Maximum Product Subarray | Medium | [LC 152](https://leetcode.com/problems/maximum-product-subarray/) | Track min & max |
| 8 | Partition Equal Subset Sum | Medium | [LC 416](https://leetcode.com/problems/partition-equal-subset-sum/) | 0/1 Knapsack |
| 9 | Perfect Squares | Medium | [LC 279](https://leetcode.com/problems/perfect-squares/) | BFS or DP |
| 10 | Jump Game II | Medium | [LC 45](https://leetcode.com/problems/jump-game-ii/) | Greedy / DP |

---

### 14. Dynamic Programming — 2D / Knapsack

**Key Concepts:** Grid DP, string DP (LCS/edit distance), knapsack variants.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Unique Paths | Medium | [LC 62](https://leetcode.com/problems/unique-paths/) | Grid DP foundation |
| 2 | Longest Common Subsequence | Medium | [LC 1143](https://leetcode.com/problems/longest-common-subsequence/) | Classic 2D DP |
| 3 | Edit Distance | Medium | [LC 72](https://leetcode.com/problems/edit-distance/) | **Google favorite** |
| 4 | Coin Change 2 | Medium | [LC 518](https://leetcode.com/problems/coin-change-ii/) | Unbounded knapsack |
| 5 | Target Sum | Medium | [LC 494](https://leetcode.com/problems/target-sum/) | Subset sum variant |
| 6 | Interleaving String | Medium | [LC 97](https://leetcode.com/problems/interleaving-string/) | 2D DP on two strings |
| 7 | Maximal Square | Medium | [LC 221](https://leetcode.com/problems/maximal-square/) | Grid DP |
| 8 | Distinct Subsequences | Hard | [LC 115](https://leetcode.com/problems/distinct-subsequences/) | String DP |
| 9 | Best Time to Buy and Sell Stock with Cooldown | Medium | [LC 309](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) | State machine DP |
| 10 | Regular Expression Matching | Hard | [LC 10](https://leetcode.com/problems/regular-expression-matching/) | **Google favorite** |

---

### 15. Dynamic Programming — Intervals & Advanced

**Key Concepts:** Interval DP, bitmask DP, digit DP, DP on trees.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Burst Balloons | Hard | [LC 312](https://leetcode.com/problems/burst-balloons/) | Interval DP |
| 2 | Minimum Cost to Merge Stones | Hard | [LC 1000](https://leetcode.com/problems/minimum-cost-to-merge-stones/) | Interval DP |
| 3 | Palindrome Partitioning II | Hard | [LC 132](https://leetcode.com/problems/palindrome-partitioning-ii/) | DP + precomputed palindromes |
| 4 | Strange Printer | Hard | [LC 664](https://leetcode.com/problems/strange-printer/) | Interval DP |
| 5 | Concatenated Words | Hard | [LC 472](https://leetcode.com/problems/concatenated-words/) | Word Break extended |
| 6 | Longest Valid Parentheses | Hard | [LC 32](https://leetcode.com/problems/longest-valid-parentheses/) | Stack or DP |
| 7 | Frog Jump | Hard | [LC 403](https://leetcode.com/problems/frog-jump/) | DP + hash map |
| 8 | Cherry Pickup | Hard | [LC 741](https://leetcode.com/problems/cherry-pickup/) | 3D DP (two paths) |

---

### 16. Greedy Algorithms

**Key Concepts:** Local optimal → global optimal, sorting-based greedy, exchange arguments.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Jump Game | Medium | [LC 55](https://leetcode.com/problems/jump-game/) | Max reach |
| 2 | Gas Station | Medium | [LC 134](https://leetcode.com/problems/gas-station/) | Circular greedy |
| 3 | Candy | Hard | [LC 135](https://leetcode.com/problems/candy/) | Two-pass greedy |
| 4 | Meeting Rooms II | Medium | [LC 253](https://leetcode.com/problems/meeting-rooms-ii/) | Sweep line / heap |
| 5 | Non-overlapping Intervals | Medium | [LC 435](https://leetcode.com/problems/non-overlapping-intervals/) | Sort by end time |
| 6 | Minimum Number of Arrows to Burst Balloons | Medium | [LC 452](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) | Interval greedy |
| 7 | Queue Reconstruction by Height | Medium | [LC 406](https://leetcode.com/problems/queue-reconstruction-by-height/) | Sort + insert |
| 8 | Partition Labels | Medium | [LC 763](https://leetcode.com/problems/partition-labels/) | Last occurrence |

---

### 17. Backtracking & Recursion

**Key Concepts:** Exhaustive search, pruning, constraint propagation, permutations/combinations.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Subsets | Medium | [LC 78](https://leetcode.com/problems/subsets/) | Include/exclude pattern |
| 2 | Permutations | Medium | [LC 46](https://leetcode.com/problems/permutations/) | Swap-based or visited[] |
| 3 | Combination Sum | Medium | [LC 39](https://leetcode.com/problems/combination-sum/) | Unbounded with pruning |
| 4 | N-Queens | Hard | [LC 51](https://leetcode.com/problems/n-queens/) | Classic backtracking |
| 5 | Palindrome Partitioning | Medium | [LC 131](https://leetcode.com/problems/palindrome-partitioning/) | Partition + check |
| 6 | Word Search | Medium | [LC 79](https://leetcode.com/problems/word-search/) | Grid backtracking |
| 7 | Letter Combinations of a Phone Number | Medium | [LC 17](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) | **Google asked** |
| 8 | Generate Parentheses | Medium | [LC 22](https://leetcode.com/problems/generate-parentheses/) | Catalan number |
| 9 | Sudoku Solver | Hard | [LC 37](https://leetcode.com/problems/sudoku-solver/) | Constraint backtracking |
| 10 | Expression Add Operators | Hard | [LC 282](https://leetcode.com/problems/expression-add-operators/) | **Google classic** |

---

### 18. Bit Manipulation

**Key Concepts:** XOR tricks, bit masking, single/double number, power of 2.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Single Number | Easy | [LC 136](https://leetcode.com/problems/single-number/) | XOR all |
| 2 | Number of 1 Bits | Easy | [LC 191](https://leetcode.com/problems/number-of-1-bits/) | Brian Kernighan |
| 3 | Counting Bits | Easy | [LC 338](https://leetcode.com/problems/counting-bits/) | DP + bit |
| 4 | Reverse Bits | Easy | [LC 190](https://leetcode.com/problems/reverse-bits/) | Bit-by-bit |
| 5 | Missing Number | Easy | [LC 268](https://leetcode.com/problems/missing-number/) | XOR or sum |
| 6 | Bitwise AND of Numbers Range | Medium | [LC 201](https://leetcode.com/problems/bitwise-and-of-numbers-range/) | Common prefix |
| 7 | Total Hamming Distance | Medium | [LC 477](https://leetcode.com/problems/total-hamming-distance/) | Column-wise counting |

---

### 19. Math & Geometry

**Key Concepts:** Modular arithmetic, GCD, primes, matrix rotation, random sampling.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Rotate Image | Medium | [LC 48](https://leetcode.com/problems/rotate-image/) | Transpose + reverse |
| 2 | Spiral Matrix | Medium | [LC 54](https://leetcode.com/problems/spiral-matrix/) | Layer-by-layer simulation |
| 3 | Pow(x, n) | Medium | [LC 50](https://leetcode.com/problems/powx-n/) | Fast exponentiation |
| 4 | Random Pick with Weight | Medium | [LC 528](https://leetcode.com/problems/random-pick-with-weight/) | Prefix sum + binary search |
| 5 | Count Primes | Medium | [LC 204](https://leetcode.com/problems/count-primes/) | Sieve of Eratosthenes |
| 6 | Multiply Strings | Medium | [LC 43](https://leetcode.com/problems/multiply-strings/) | Grade-school multiplication |
| 7 | Robot Bounded In Circle | Medium | [LC 1041](https://leetcode.com/problems/robot-bounded-in-circle/) | Direction simulation |

---

### 20. Intervals

**Key Concepts:** Sweep line, merge, insert, overlapping detection.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Merge Intervals | Medium | [LC 56](https://leetcode.com/problems/merge-intervals/) | Sort + merge |
| 2 | Insert Interval | Medium | [LC 57](https://leetcode.com/problems/insert-interval/) | Find overlap range |
| 3 | Meeting Rooms II | Medium | [LC 253](https://leetcode.com/problems/meeting-rooms-ii/) | Min-heap or sweep line |
| 4 | Interval List Intersections | Medium | [LC 986](https://leetcode.com/problems/interval-list-intersections/) | Two pointers |
| 5 | Employee Free Time | Hard | [LC 759](https://leetcode.com/problems/employee-free-time/) | Merge all + find gaps |
| 6 | My Calendar I / II / III | Medium-Hard | [LC 729](https://leetcode.com/problems/my-calendar-i/) / [731](https://leetcode.com/problems/my-calendar-ii/) / [732](https://leetcode.com/problems/my-calendar-iii/) | Sweep line / balanced BST |

---

### 21. Strings & Pattern Matching

**Key Concepts:** KMP, Rabin-Karp, Z-algorithm, string manipulation.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | Longest Palindromic Substring | Medium | [LC 5](https://leetcode.com/problems/longest-palindromic-substring/) | Expand around center / Manacher |
| 2 | Longest Palindromic Subsequence | Medium | [LC 516](https://leetcode.com/problems/longest-palindromic-subsequence/) | 2D DP |
| 3 | Text Justification | Hard | [LC 68](https://leetcode.com/problems/text-justification/) | **Google favorite** — simulation |
| 4 | Minimum Remove to Make Valid Parentheses | Medium | [LC 1249](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses/) | Stack + string build |
| 5 | Find All Anagrams in a String | Medium | [LC 438](https://leetcode.com/problems/find-all-anagrams-in-a-string/) | Sliding window |
| 6 | String to Integer (atoi) | Medium | [LC 8](https://leetcode.com/problems/string-to-integer-atoi/) | Edge cases |
| 7 | Shortest Palindrome | Hard | [LC 214](https://leetcode.com/problems/shortest-palindrome/) | KMP trick |
| 8 | Count and Say | Medium | [LC 38](https://leetcode.com/problems/count-and-say/) | Simulation |

---

### 22. Design / OOP Problems

**Key Concepts:** Data structure design, iterator patterns, caching, concurrent access.

| # | Problem | Difficulty | Link | Notes |
|---|---------|-----------|------|-------|
| 1 | LRU Cache | Medium | [LC 146](https://leetcode.com/problems/lru-cache/) | **Google top pick** |
| 2 | LFU Cache | Hard | [LC 460](https://leetcode.com/problems/lfu-cache/) | Frequency buckets |
| 3 | Design HashMap | Easy | [LC 706](https://leetcode.com/problems/design-hashmap/) | Chaining / open addressing |
| 4 | Design Twitter | Medium | [LC 355](https://leetcode.com/problems/design-twitter/) | OOP + heap merge |
| 5 | Insert Delete GetRandom O(1) | Medium | [LC 380](https://leetcode.com/problems/insert-delete-getrandom-o1/) | Array + hash map |
| 6 | Snapshot Array | Medium | [LC 1146](https://leetcode.com/problems/snapshot-array/) | Binary search on versions |
| 7 | Design Hit Counter | Medium | [LC 362](https://leetcode.com/problems/design-hit-counter/) | Queue or circular array |
| 8 | Time Based Key-Value Store | Medium | [LC 981](https://leetcode.com/problems/time-based-key-value-store/) | Hash map + binary search |
| 9 | Design File System | Medium | [LC 1166](https://leetcode.com/problems/design-file-system/) | Trie-based |

---

## System Design

> For Senior SWE, you must **drive the discussion**, ask clarifying questions, define scope, and go deep on 1–2 components.

### Topics to Master

| Topic | Key Concepts |
|-------|-------------|
| **Fundamentals** | Load balancing, caching (Redis/Memcached), CDN, DNS, reverse proxy |
| **Databases** | SQL vs NoSQL, sharding, replication, partitioning, CAP theorem, indexing |
| **Messaging** | Message queues (Kafka, Pub/Sub), event-driven architecture, exactly-once delivery |
| **Storage** | Object storage (GCS/S3), file systems, blob storage, data lakes |
| **Networking** | HTTP/2, gRPC, WebSockets, TCP/UDP, TLS |
| **Consistency** | Strong vs eventual, consensus (Paxos/Raft), distributed transactions |
| **Scaling** | Horizontal vs vertical, auto-scaling, microservices, service mesh |
| **Monitoring** | Logging, metrics, tracing, alerting, SLOs/SLIs/SLAs |
| **Company-Specific** | Google: Bigtable, Spanner, MapReduce, GFS • AWS: DynamoDB, SQS, Lambda • Meta: TAO, Memcache |

### Practice Problems

| # | Problem | Focus Areas |
|---|---------|-------------|
| 1 | **Design Google Search** | Crawling, indexing (inverted index), ranking, caching, query processing |
| 2 | **Design YouTube** | Video upload/processing, CDN, recommendation, streaming protocols (HLS/DASH) |
| 3 | **Design Google Maps** | Tile serving, routing (Dijkstra/A*), geospatial indexing, ETA prediction |
| 4 | **Design Google Drive** | File sync, conflict resolution, chunking, deduplication, sharing/permissions |
| 5 | **Design Gmail** | Email delivery (SMTP), search, spam filtering, storage, push notifications |
| 6 | **Design Google Docs** | Real-time collaboration (OT/CRDT), conflict resolution, versioning |
| 7 | **Design a URL Shortener** | Hash generation, base62, read-heavy optimization, analytics |
| 8 | **Design a Rate Limiter** | Token bucket, sliding window, distributed rate limiting |
| 9 | **Design a Chat System (WhatsApp)** | WebSockets, message delivery, presence, E2E encryption, group chat |
| 10 | **Design a Notification System** | Push/email/SMS, priority, throttling, templating, delivery tracking |
| 11 | **Design a Web Crawler** | Politeness, URL frontier, dedup (bloom filter), robots.txt, distributed crawling |
| 12 | **Design a News Feed (Twitter/Facebook)** | Fan-out on write vs read, ranking, caching, real-time updates |
| 13 | **Design a Key-Value Store** | Consistent hashing, replication, conflict resolution, gossip protocol |
| 14 | **Design a Distributed Task Scheduler** | Job queues, priority, retries, idempotency, dead letter queues |
| 15 | **Design a Metrics/Monitoring System** | Time-series DB, aggregation, dashboards, alerting |

### System Design Framework (45-min structure)

```
[0–5 min]  Clarify requirements (functional + non-functional)
[5–10 min] Back-of-envelope estimation (QPS, storage, bandwidth)
[10–25 min] High-level design (draw components, data flow)
[25–40 min] Deep dive (1–2 components: schema, API, algorithms)
[40–45 min] Bottlenecks, trade-offs, monitoring, future improvements
```

### Recommended Resources

- *Designing Data-Intensive Applications* — Martin Kleppmann
- *System Design Interview Vol 1 & 2* — Alex Xu
- Google engineering blog: https://research.google/pubs/
- Meta engineering blog: https://engineering.fb.com/
- Papers: MapReduce, GFS, Bigtable, Spanner, Dynamo, Raft, TAO

---

## Behavioral & Leadership

> Senior SWE = **influence without authority**, technical leadership, mentoring, navigating ambiguity.

### What Top Companies Evaluate

| Attribute | Description |
|-----------|-------------|
| **Leadership** | Influence without authority, mentoring, driving technical decisions |
| **Collaboration** | Working across teams, resolving disagreements constructively |
| **Navigating Ambiguity** | Breaking down vague problems, setting direction |
| **Impact & Ownership** | Bias to action, delivering results, user-focused thinking |
| **Humility & Growth** | Admitting mistakes, learning from others, sharing credit |

### STAR Stories to Prepare (8–10 stories)

Prepare stories covering these themes:

| # | Theme | Example Prompt |
|---|-------|---------------|
| 1 | **Technical Leadership** | Tell me about a time you led a complex technical project |
| 2 | **Conflict Resolution** | Describe a disagreement with a teammate. How did you resolve it? |
| 3 | **Ambiguity** | Tell me about a time you had to make a decision with incomplete information |
| 4 | **Mentoring** | How have you helped engineers grow? |
| 5 | **Failure & Learning** | Tell me about a time you failed. What did you learn? |
| 6 | **Pushing Back** | When did you disagree with your manager? How did you handle it? |
| 7 | **Cross-team Collaboration** | Describe a project that required working across multiple teams |
| 8 | **User Impact** | Tell me about a time you prioritized the user over a deadline |
| 9 | **Going Above and Beyond** | When did you go beyond your role to improve something? |
| 10 | **Improving Processes** | How have you improved engineering processes or culture? |

### STAR Format

```
Situation : Context and background (1–2 sentences)
Task      : Your specific responsibility (1 sentence)
Action    : What YOU did (3–5 detailed sentences, use "I" not "we")
Result    : Measurable outcome + what you learned (1–2 sentences)
```

---

## Week-by-Week Study Schedule

### Phase 1: Foundations (Weeks 1–3)

| Week | Focus | Daily Target |
|------|-------|-------------|
| **Week 1** | Arrays, Hashing, Two Pointers, Sliding Window | 3–4 problems/day |
| **Week 2** | Binary Search, Stacks, Linked Lists, Trees | 3–4 problems/day |
| **Week 3** | Heaps, Tries, Basic Graphs (BFS/DFS) | 3–4 problems/day |

### Phase 2: Advanced DSA (Weeks 4–6)

| Week | Focus | Daily Target |
|------|-------|-------------|
| **Week 4** | Graphs (Topo Sort, Shortest Path, Union Find) | 3 problems/day |
| **Week 5** | Dynamic Programming (1D, 2D, Knapsack) | 3 problems/day |
| **Week 6** | Advanced DP, Greedy, Backtracking | 3 problems/day |

### Phase 3: System Design (Weeks 7–9)

| Week | Focus | Daily Target |
|------|-------|-------------|
| **Week 7** | Fundamentals (caching, DB, load balancing) + 2 designs | 1 design + 2 LC/day |
| **Week 8** | Google-specific systems + 3 designs | 1 design + 2 LC/day |
| **Week 9** | Complex designs (Google Docs, Maps) + practice | 1 design + 2 LC/day |

### Phase 4: Interview Simulation (Weeks 10–12)

| Week | Focus | Daily Target |
|------|-------|-------------|
| **Week 10** | Mock coding interviews, G&L story prep | 2 mocks/week |
| **Week 11** | Mock system design, refine stories | 2 mocks/week |
| **Week 12** | Full mock interviews, review weak areas | 1 full mock/day |

---

## Tips for Senior SWE Candidates

### Coding Rounds
- **Clarify first.** Ask about input constraints, edge cases, expected output format.
- **Talk through your approach** before coding. State time/space complexity upfront.
- **Write clean, modular code.** Use descriptive variable names. Extract helper functions.
- **Test with examples** — walk through your code with the given example, then edge cases.
- **Optimize proactively.** If you give O(n²), immediately discuss how to reach O(n log n) or O(n).
- **Handle follow-ups.** Google loves follow-up questions — be ready to adapt your solution.

### System Design Rounds
- **Drive the conversation.** Don't wait for prompts — lead like a senior engineer.
- **Quantify everything.** Estimate QPS, storage, bandwidth before designing.
- **Make trade-offs explicit.** "I chose X over Y because..."
- **Go deep.** Pick 1–2 components and show depth (schema design, algorithm choice, failure modes).
- **Mention monitoring and SLOs** — this signals senior-level thinking.

### Behavioral Round
- **Use "I" not "we."** Own your contributions clearly.
- **Show impact.** Quantify outcomes wherever possible (reduced latency by 40%, mentored 3 engineers).
- **Be genuine.** Top companies value humility and self-awareness.
- **Prepare 8–10 STAR stories** that can flex across different behavioral questions.

### General
- Practice on a plain text editor or Google Doc (no autocomplete, no syntax highlighting).
- Do weekly mock interviews with peers or platforms (Pramp, interviewing.io, Neetcode).
- Review each company’s official interview prep resources before your loop.
- If you use Python — master `collections`, `heapq`, `bisect`, `itertools`, `defaultdict`.
- If you use Java — master `PriorityQueue`, `TreeMap`, `HashMap`, `Deque`.
- If you use C++ — master `priority_queue`, `map`, `unordered_map`, `set`, `deque`.

---

> **Total problems in this guide: ~180+ curated LeetCode problems**  
> **Focus on quality over quantity — understand patterns, don't just memorize solutions.**

Good luck with your preparation! 🚀
