# Software Engineering Interview Guide

[← Roles](./README.md) · [← README](../README.md)

> General SWE roles at FAANG and top tech companies. Covers coding, OOP, and foundational CS.

---

## Interview rounds

| Round | Weight | Prep resource |
|-------|--------|---------------|
| Coding (DSA) | 40% | [Master List](../coding/MASTER-LIST.md) |
| System Design (L4+) | 25% | [System Design](../system-design/README.md) |
| Behavioral | 20% | [Behavioral](../behavioral/README.md) |
| OOP / LLD | 15% | [Low Level Design](./low-level-design.md) |

---

## Core topics

| Topic | Must know | Questions |
|-------|-----------|-----------|
| Arrays & Hashing | Two sum, subarray sum, anagrams | 15+ |
| Two Pointers | 3Sum, container water, trapping rain | 12+ |
| Sliding Window | Longest substring, min window | 10+ |
| Stack & Queue | Valid parens, monotonic stack | 10+ |
| Linked Lists | Reverse, cycle, merge, k-group | 12+ |
| Trees | DFS, BFS, BST, LCA | 20+ |
| Graphs | Islands, topo sort, shortest path | 15+ |
| Heap | Top K, median stream, merge K lists | 10+ |
| Binary Search | Rotated array, search space | 12+ |
| Backtracking | Permutations, subsets, N-queens | 10+ |
| Dynamic Programming | Coin change, LIS, edit distance | 15+ |
| Design | LRU cache, Twitter, file system | 10+ |

---

## Coding question list (80 essentials)

| # | Problem | Difficulty | Pattern |
|---|---------|------------|---------|
| 1 | [Two Sum](https://leetcode.com/problems/two-sum/) | Easy | Hash Map |
| 2 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | Easy | Stack |
| 3 | [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | Easy | Linked List |
| 4 | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | Easy | Kadane |
| 5 | [Valid Anagram](https://leetcode.com/problems/valid-anagram/) | Easy | Hash Map |
| 6 | [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | Easy | Tree DFS |
| 7 | [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) | Easy | Tree DFS |
| 8 | [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | Easy | DP |
| 9 | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Medium | Sliding Window |
| 10 | [3Sum](https://leetcode.com/problems/3sum/) | Medium | Two Pointers |
| 11 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | Medium | Two Pointers |
| 12 | [Group Anagrams](https://leetcode.com/problems/group-anagrams/) | Medium | Hash Map |
| 13 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | Medium | Prefix Sum |
| 14 | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | Medium | Kadane |
| 15 | [Merge Intervals](https://leetcode.com/problems/merge-intervals/) | Medium | Intervals |
| 16 | [Spiral Matrix](https://leetcode.com/problems/spiral-matrix/) | Medium | Simulation |
| 17 | [Word Search](https://leetcode.com/problems/word-search/) | Medium | Backtracking |
| 18 | [Number of Islands](https://leetcode.com/problems/number-of-islands/) | Medium | DFS/BFS |
| 19 | [Course Schedule](https://leetcode.com/problems/course-schedule/) | Medium | Topo Sort |
| 20 | [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | Medium | BFS |
| 21 | [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) | Medium | Tree |
| 22 | [Construct Binary Tree from Preorder and Inorder](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | Medium | Tree Build |
| 23 | [House Robber](https://leetcode.com/problems/house-rober/) | Medium | DP |
| 24 | [Coin Change](https://leetcode.com/problems/coin-change/) | Medium | DP |
| 25 | [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) | Medium | DP |
| 26 | [Word Break](https://leetcode.com/problems/word-break/) | Medium | DP |
| 27 | [Permutations](https://leetcode.com/problems/permutations/) | Medium | Backtracking |
| 28 | [Subsets](https://leetcode.com/problems/subsets/) | Medium | Backtracking |
| 29 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | Medium | Heap |
| 30 | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) | Hard | Two Heaps |
| 31 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | Hard | Heap |
| 32 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) | Hard | Two Pointers |
| 33 | [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) | Hard | Sliding Window |
| 34 | [LRU Cache](https://leetcode.com/problems/lru-cache/) | Medium | Design |
| 35 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) | Hard | Design |
| 36 | [Word Ladder](https://leetcode.com/problems/word-ladder/) | Hard | BFS |
| 37 | [Alien Dictionary](https://leetcode.com/problems/alien-dictionary/) | Hard | Topo Sort |
| 38 | [Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) | Hard | Binary Search |
| 39 | [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) | Medium | Prefix Sum |
| 40 | [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) | Medium | Hash Set |
| 41 | [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | Medium | Monotonic Stack |
| 42 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Medium | Binary Search |
| 43 | [Add Two Numbers](https://leetcode.com/problems/add-two-numbers/) | Medium | Linked List |
| 44 | [Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer/) | Medium | Linked List |
| 45 | [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | Easy | Linked List |
| 46 | [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | Hard | Tree DFS |
| 47 | [Lowest Common Ancestor of Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | Medium | Tree |
| 48 | [Implement Trie](https://leetcode.com/problems/implement-trie-prefix-tree/) | Medium | Trie |
| 49 | [Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/) | Medium | Heap |
| 50 | [Task Scheduler](https://leetcode.com/problems/task-scheduler/) | Medium | Greedy |
| 51 | [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) | Medium | Binary Search |
| 52 | [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | Medium | BFS |
| 53 | [Accounts Merge](https://leetcode.com/problems/accounts-merge/) | Medium | Union Find |
| 54 | [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) | Medium | Sliding Window |
| 55 | [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) | Hard | Monotonic Stack |
| 56 | [Decode String](https://leetcode.com/problems/decode-string/) | Medium | Stack |
| 57 | [Sort Colors](https://leetcode.com/problems/sort-colors/) | Medium | Dutch Flag |
| 58 | [Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/) | Medium | DP |
| 59 | [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) | Medium | DP |
| 60 | [Edit Distance](https://leetcode.com/problems/edit-distance/) | Medium | DP |
| 61 | [Jump Game](https://leetcode.com/problems/jump-game/) | Medium | Greedy |
| 62 | [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/) | Medium | Design |
| 63 | [Min Stack](https://leetcode.com/problems/min-stack/) | Medium | Design |
| 64 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Medium | Quick Select |
| 65 | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) | Hard | Deque |
| 66 | [First Missing Positive](https://leetcode.com/problems/first-missing-positive/) | Hard | Array |
| 67 | [Basic Calculator II](https://leetcode.com/problems/basic-calculator-ii/) | Medium | Stack |
| 68 | [Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) | Medium | Backtracking |
| 69 | [Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) | Medium | Backtracking |
| 70 | [Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/) | Hard | Linked List |
| 71 | [Design Hit Counter](https://leetcode.com/problems/design-hit-counter/) | Medium | Design |
| 72 | [Design Underground System](https://leetcode.com/problems/design-underground-system/) | Medium | Design |
| 73 | [Maximum Frequency Stack](https://leetcode.com/problems/maximum-frequency-stack/) | Hard | Design |
| 74 | [Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/) | Medium | BFS |
| 75 | [Employee Free Time](https://leetcode.com/problems/employee-free-time/) | Hard | Intervals |
| 76 | [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) | Medium | Heap |
| 77 | [Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix/) | Medium | BFS |
| 78 | [Redundant Connection](https://leetcode.com/problems/redundant-connection/) | Medium | Union Find |
| 79 | [Add and Search Word](https://leetcode.com/problems/add-and-search-word-data-structure-design/) | Medium | Trie |
| 80 | [Palindrome Pairs](https://leetcode.com/problems/palindrome-pairs/) | Hard | Trie |

→ [Full 250+ Master List](../coding/MASTER-LIST.md)

---

## CS fundamentals (verbal)

| Topic | Key questions |
|-------|---------------|
| OOP | Encapsulation, inheritance, polymorphism, abstraction — with examples |
| SOLID | Explain each principle with a code scenario |
| Data structures | When to use array vs linked list vs hash map vs tree |
| Complexity | Big-O for common operations; amortized analysis |
| Concurrency | Mutex vs semaphore; race conditions; deadlocks |
| Networking | TCP vs UDP; HTTP/HTTPS; REST vs GraphQL |
| OS | Processes vs threads; virtual memory; scheduling |

---

## Best resources

| Resource | Link |
|----------|------|
| Master List | [coding/MASTER-LIST.md](../coding/MASTER-LIST.md) |
| LeetCode patterns | [ashishps1/awesome-leetcode-resources](https://github.com/ashishps1/awesome-leetcode-resources) |
| Tech Interview Handbook | [yangshun/tech-interview-handbook](https://github.com/yangshun/tech-interview-handbook) |
| Company playbooks | [companies/](../companies/README.md) |
