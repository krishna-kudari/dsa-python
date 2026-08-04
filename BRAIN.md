The user wants a comprehensive, atomic DSA pattern catalogue - the mental model of how a Codeforces master thinks. This is a really deep, philosophical question about how to build DSA intuition from first principles rather than memorizing problems.
Let me think about this carefully. A Codeforces master doesn't memorize 300 problems. They have:

A small set of atomic primitives (maybe 15-20 core ideas)
A way to recognize which primitive applies
A way to combine primitives for harder problems

The atomic primitives of DSA thinking:
Observation Layer (what properties does the data have?)

Sorted? → binary search, two pointers
Monotonic? → stack/deque
Graph? → BFS/DFS/Union-Find
Optimal substructure? → DP
Greedy choice property? → Greedy

Transformation Layer (how do I reframe the problem?)

"Find pair" → complement search
"Minimize max / maximize min" → binary search on answer
"Count subarrays" → prefix sums
"Group equivalent" → canonical form + hashmap
"Connectivity" → union-find
"Shortest path" → BFS (unweighted) / Dijkstra (weighted)

Invariant Layer (what do I maintain to solve this?) - I'm thinking about what structural properties need to stay true throughout the algorithm, like maintaining a sorted window for sliding window problems or keeping a valid heap structure.
Now I want to build an interactive widget that ties all these pieces together. I'll organize it around observable problem characteristics first, then map those to atomic primitives, show how they combine, and finally present a decision tree for navigating between approaches. The foundation starts with what I can directly observe about the input - whether it's sorted, whether I need to optimize something, whether I'm counting or grouping - and from there I can systematically narrow down which technique applies. I'm thinking about how to structure this as a learning tool—organizing it by problem signals that map to each technique, then showing how they combine for harder problems. From a competitive programming perspective, the real skill is recognizing patterns: what the problem is asking, what the constraints allow, what properties the input has, and what insight unlocks the solution.
I'll build an interactive widget with tabs for different views—one for the core primitives, another for recognizing problem signals, a complexity guide tied to input size, and a section on how techniques chain together. The key is making it scannable and practical, so I'm designing the data structure first to organize each primitive with its signal words, the core insight, a code skeleton, and examples of problems that use it.
Now I'm listing out the 15 atomic primitives and their recognition patterns. Complement Search uses a HashMap when you need to find pairs satisfying a condition—the flip is asking "have I seen this before?" instead of searching forward. Two Pointers works on sorted arrays when you're minimizing or maximizing distance between elements. Sliding Window handles longest/shortest subarray problems by maintaining an invariant and expanding or contracting based on violations. Binary Search applies whenever the input is sorted or the answer space is monotonic—the flip is reframing as a yes/no question. I'm continuing through the rest of the primitives... Prefix Sum/Product**
Signal: "range sum/product queries", "subarray sum = k"
Flip: prefix[j] - prefix[i] = range sum

Monotonic Stack
Signal: "next greater/smaller", "largest rectangle", "span"
Flip: "for each element, what's its boundary?"
BFS / Level Order
Signal: "shortest path", "minimum steps", "spreading"
Flip: process by distance from source, not by depth
DFS / Backtracking
Signal: "all combinations", "path exists", "explore"
Flip: make choice, recurse, undo choice
Union-Find
Signal: "connected", "same group", "transitivity"
Flip: connectivity → same group
Top K / Heap
Signal: "kth largest/smallest", "k most frequent", "median"
Flip: maintain k-size heap of opposite type
Post-order DFS (Trees)
Signal: "path in tree", "diameter", "LCA"
Flip: return one thing up, update global with both
Dynamic Programming
Signal: "count ways", "optimal value", "can we achieve"
Flip: define state → find recurrence → base case
Greedy
Signal: "minimum cost", "maximum coverage", "scheduling"
Flip: local optimal choice → prove it's globally optimal
Graph Traversal
Signal: "connected components", "cycle detection", "topological order"
Flip: model the problem as a graph and traverse accordingly
Canonical Form
Signal: "group equivalent", "count distinct types"
Flip: find invariant that all equivalent items share

I'm also noting the meta-patterns about complexity budgeting and problem types, then planning to build an interactive widget that brings all these primitives together as expandable cards with filtering capabilities.
Building the interactive widget...


Now let me build the ultimate DSA pattern catalogue. This should be a comprehensive, interactive widget that works like a true reference for a competitive programmer.
The structure I want:
Section 1: The Master Framework (4 steps every CF master uses)

OBSERVE → FLIP → APPLY → COMBINE

Section 2: Complexity Budget (n size → algorithm)

n ≤ 10: brute force, recursion
n ≤ 20: bitmask DP
n ≤ 100: O(n³)
n ≤ 1000: O(n²)
n ≤ 10⁵: O(n log n)
n ≤ 10⁶: O(n)
n ≤ 10⁸: O(log n) or O(1)

Section 3: The 15 Atomic Primitives (filterable by category)
Each primitive has:

Name + category tag
Signal words (what in the problem hints at this)
The key flip/insight
Code skeleton (short)
Combines with...

Section 4: Problem Type → Primitive Map

Find → HashMap/BS/TwoPointer
Count → PrefixSum/DP/SlidingWindow
Optimize → Greedy/DP/BinarySearchOnAnswer
Check → BFS/DFS/UnionFind
Construct → Backtracking/Greedy

Now I'm building out the HTML with filterable primitives by category. I'm starting with the core 15 primitives, each showing the signal words that indicate when to use it, the key insight that transforms the approach, a code skeleton showing the pattern, and what other techniques it combines well with. The first few examples are Complement Search for finding pairs that sum to a target, and Two Pointers for working with sorted arrays to minimize or maximize values.
Writing primitive definitions... too small → left++, too big → right--) with the skeleton of L=0, R=n-1 and a while loop checking L<R, which combines well with sorting and sliding window approaches.
Sliding window works best on arrays or strings when I need to find the longest or shortest subarray with some property, maintaining an invariant while expanding the right pointer freely and shrinking the left when violated. For binary search on sorted input or answer spaces, I'm looking for positions or optimizing min/max values by checking feasibility at each midpoint. Prefix sums let me quickly compute range queries and count subarrays with specific sums by storing prefix values in a map, while monotonic stacks help identify next greater/smaller elements and solve problems like largest rectangle or stock span by tracking boundaries for each element.
BFS spreads level-by-level from one or multiple sources to find shortest paths in unweighted graphs, adding all starting points upfront and processing by distance rather than depth. DFS and backtracking explore all possible combinations, permutations, and paths exhaustively, building solutions incrementally and undoing choices to count or enumerate all valid outcomes.
Union-Find tracks connectivity by maintaining parent pointers with path compression, allowing fast detection of whether nodes belong to the same group and efficient merging of components—useful for cycle detection and building minimum spanning trees. For top-K problems on arrays or streams, heaps maintain the k largest or smallest elements efficiently.
Post-order tree traversal computes values bottom-up by processing both subtrees first, then combining their results to update a global answer or return a value to the parent. Dynamic programming solves optimization and counting problems by breaking them into overlapping subproblems and storing results to avoid recomputation.
Greedy algorithms work when making the locally optimal choice at each step leads to a globally optimal solution—the key is proving that no future decision gets worse because of an earlier choice. Canonical forms like sorting or hashing group equivalent elements together, which is useful for identifying anagrams, isomorphic structures, or counting distinct types.
For graph problems, the approach depends on what I'm solving: weighted shortest paths call for Dijkstra with a min-heap, dependency ordering needs topological sort via BFS or DFS, and cycle detection uses DFS with color states for directed graphs or Union-Find for undirected ones. I'm also noticing how these techniques combine—sorting pairs naturally with two pointers for problems like Three Sum, and sorting with greedy for interval scheduling.
Now I'm seeing the deeper pattern: HashMap with prefix sums solves subarray sum problems, BFS with a min-heap becomes Dijkstra, backtracking combined with memoization becomes dynamic programming, monotonic stacks track indices for rectangle problems, two heaps maintain a running median, and BFS level-by-level with queue size gives level-order traversal. The real framework is observing what the input looks like, understanding what the constraint size tells me about feasible algorithms, reframing the question if needed, then matching it to the right primitive or combination.
I'm expanding this into a complete reference by mapping problem types directly to their algorithmic primitives—maximum/minimum problems point toward DP or greedy approaches, combinations and subsets need backtracking, shortest paths split between BFS for unweighted and Dijkstra for weighted graphs, connectivity questions use Union-Find or DFS/BFS, top-k problems use heaps, next greater elements use monotonic stacks, intervals get sorted then solved with greedy or two pointers, and tree paths use post-order DFS. Now I'm building an interactive widget that layers the 4-step framework at the top, shows a complexity budget reference, then lets users filter through 15 primitive cards by category to find the right tool for their problem.
Building the interactive widget...
