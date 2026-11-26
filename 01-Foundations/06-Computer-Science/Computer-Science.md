# Computer Science

*Last updated: 27 November 2026 · Simple explanations, editable processes and detailed topic notes.*

**Contents**

- [01 · Start here](#cs-start)
- [02 · Follow one complete process](#cs-worked-process)
- [03 · Computer Science Fundamentals](#cs-computer-science-fundamentals)
- [04 · Choose a data structure by operations](#practice-choose-a-data-structure-by-operations)
- [05 · Data Structures](#data-structures)
    - [5.1 · Arrays and Lists](#arrays-and-lists)
    - [5.2 · Stacks and Queues](#stacks-and-queues)
    - [5.3 · Linked Lists](#linked-lists)
    - [5.4 · Trees](#trees)
        - [5.4.1 · Binary Trees](#binary-trees)
        - [5.4.2 · Binary Search Trees](#binary-search-trees)
        - [5.4.3 · Heaps](#heaps)
        - [5.4.4 · Tries](#tries)
    - [5.5 · Graphs](#graphs)
        - [5.5.1 · Graph Representations](#graph-representations)
        - [5.5.2 · Graph Traversal](#graph-traversal)
        - [5.5.3 · Graph Algorithms](#graph-algorithms)
    - [5.6 · Hash Tables](#hash-tables)
- [06 · Algorithms](#algorithms)
    - [6.1 · Searching](#searching)
    - [6.2 · Sorting](#sorting)
    - [6.3 · Recursion](#recursion)
    - [6.4 · Dynamic Programming](#dynamic-programming)
    - [6.5 · Greedy Algorithms](#greedy-algorithms)
    - [6.6 · Divide and Conquer](#divide-and-conquer)
    - [6.7 · Backtracking](#backtracking)
- [07 · Complexity Analysis](#complexity-analysis)
    - [7.1 · Time Complexity](#time-complexity)
    - [7.2 · Space Complexity](#space-complexity)
    - [7.3 · Big O Notation](#big-o-notation)
- [08 · Design a rolling deduplication service](#practical-case)

<a id="cs-start"></a>
## 01 · Start here

**Computer science studies how information is represented and how algorithms process it.** Choose a structure by the operations and limits, not only by its name.

| Structure | Useful operation | Main check |
|---|---|---|
| Array/list | Indexed access and iteration | Insertion, resize and memory layout |
| Stack | Last in, first out | Parsing and undo/DFS state |
| Queue/deque | First in, first out | Scheduling and BFS |
| Hash table | Expected fast key lookup | Hashability, collisions and worst-case behavior |
| Heap | Repeatedly access/remove an extreme | Not a fully sorted collection |
| Tree | Hierarchy and ordered searches | Balance and traversal choice |
| Trie | Prefix lookup | Alphabet/branching and memory |
| Graph | Relationships among entities | Direction, weights, cycles and representation |

Big O describes growth as input size increases; it does not directly give runtime seconds. State whether the bound is average, amortized or worst case, and count auxiliary memory as well as work.

![Theoretical complexity growth differs from measured runtime](../../images/curriculum/01-Foundations/06-Computer-Science/002-cs-complexity-growth.png)

A Python dictionary typically provides expected constant-time lookup under usual assumptions, not a universal worst-case guarantee. An adjacency list is efficient for sparse graphs; a matrix makes some edge checks simple but uses space quadratic in node count.


<a id="cs-worked-process"></a>
## 02 · Follow one complete process

**Breadth-First Search (BFS)** explores one edge-distance layer at a time using a queue. It finds shortest edge-count paths in an unweighted graph.

![A queue visits the root, its children, then their children](../../images/curriculum/01-Foundations/06-Computer-Science/001-cs-tree-bfs.png)

```python
from collections import deque

graph = {8: [3, 10], 3: [1, 6], 10: [], 1: [], 6: []}
queue, seen, order = deque([8]), {8}, []
while queue:
    node = queue.popleft()
    order.append(node)
    for neighbor in graph[node]:
        if neighbor not in seen:
            seen.add(neighbor)
            queue.append(neighbor)
assert order == [8, 3, 10, 1, 6]
```

| Stage | Queue after adding unseen neighbors | Visited output |
|---|---|---|
| Start | [8] | [] |
| Process 8 | [3,10] | [8] |
| Process 3 | [10,1,6] | [8,3] |
| Finish | [] | [8,3,10,1,6] |

Mark a node seen when adding it so repeated edges do not flood the queue. With adjacency lists, BFS uses O(V + E) time and O(V) extra state for V vertices and E edges.

A rolling deduplication service similarly needs a key lookup plus an expiry policy. Keeping every seen event forever is not bounded-memory streaming. Define the duplicate window and what happens after expiry.


<a id="cs-computer-science-fundamentals"></a>
## 03 · Computer Science Fundamentals




<a id="practice-choose-a-data-structure-by-operations"></a>
## 04 · Choose a data structure by operations

A stack is a pile of plates, a queue is a ticket line, and a map is a labeled set of drawers.


**Identify operations** → **Pick a representation** → **Test limits**

To find repeat listing IDs in arrival order, scan once and store seen IDs in a hash set. This trades memory for expected linear time. A nested comparison is quadratic.


| Situation | What to try |
| --- | --- |
| Frequent exact lookup | Hash map or set when order is secondary. |
| Visit nearest graph layers | Queue with a visited set. |
| Repeated overlapping subproblems | Dynamic programming with explicit state. |


<a id="data-structures"></a>
## 05 · Data Structures

Choose a structure by the operation that dominates. An array gives indexed access, a hash table gives key lookup, and a heap gives repeated access to the next best item. Benchmark at an input scale and access pattern close to production.


<a id="arrays-and-lists"></a>
### 5.1 · Arrays and Lists

![Contiguous slots make index lookup constant time and improve locality. A dynamic array grows capacity occasionally, so append is amortized constant time, while inserting in the middle usually shifts later elements. In Python, a list stores references; NumPy arrays store homogeneous values in a typed buffer.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/004-arrays-and-lists.png)

Contiguous slots make index lookup constant time and improve locality. A dynamic array grows capacity occasionally, so append is amortized constant time, while inserting in the middle usually shifts later elements. In Python, a list stores references; NumPy arrays store homogeneous values in a typed buffer.


<a id="stacks-and-queues"></a>
### 5.2 · Stacks and Queues

![A stack is last-in, first-out and suits parentheses matching or DFS. A queue is first-in, first-out and suits a task backlog or BFS. Python's deque supports both operations without shifting every remaining element.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/005-stacks-and-queues.png)

A stack is last-in, first-out and suits parentheses matching or DFS. A queue is first-in, first-out and suits a task backlog or BFS. Python's deque supports both operations without shifting every remaining element.


<a id="linked-lists"></a>
### 5.3 · Linked Lists

![A node stores a value and a link to its successor. Insertion next to a known node is constant time, but finding the position can take a scan. Use when node-level splicing matters and measure memory overhead rather than expecting it to outperform arrays by default.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/006-linked-lists.png)

A node stores a value and a link to its successor. Insertion next to a known node is constant time, but finding the position can take a scan. Use when node-level splicing matters and measure memory overhead rather than expecting it to outperform arrays by default.


<a id="trees"></a>
### 5.4 · Trees

A rooted tree records a hierarchy where each non-root node has one parent. Traverse pre-order to copy the structure, post-order to compute aggregates from children, or level order to inspect depth. Decision trees store tests in nodes, while search trees store ordered keys.


<a id="binary-trees"></a>
#### 5.4.1 · Binary Trees

![Each node has at most two children. A balanced structure has logarithmic height, whereas a chain has linear height. Check which tree property the application needs before treating a binary tree as a fast lookup structure.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/008-binary-trees.png)

Each node has at most two children. A balanced structure has logarithmic height, whereas a chain has linear height. Check which tree property the application needs before treating a binary tree as a fast lookup structure.


<a id="binary-search-trees"></a>
#### 5.4.2 · Binary Search Trees

![Keys in a node's left subtree compare below the node and keys in its right subtree compare above it, under a declared duplicate-key policy. Search takes time proportional to height. A balanced BST supports ordered range queries, while inserting sorted keys into an unbalanced one can create a chain.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/009-binary-search-trees.png)

Keys in a node's left subtree compare below the node and keys in its right subtree compare above it, under a declared duplicate-key policy. Search takes time proportional to height. A balanced BST supports ordered range queries, while inserting sorted keys into an unbalanced one can create a chain.


<a id="heaps"></a>
#### 5.4.3 · Heaps

![A min-heap keeps the smallest element at its root, with logarithmic insertion and removal and constant-time minimum lookup. Use a size-k heap when scanning a stream for top-k results. Iterating over the heap's backing array does not produce sorted order.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/010-heaps.png)

A min-heap keeps the smallest element at its root, with logarithmic insertion and removal and constant-time minimum lookup. Use a size-k heap when scanning a stream for top-k results. Iterating over the heap's backing array does not produce sorted order.


<a id="tries"></a>
#### 5.4.4 · Tries

![A trie follows one edge per character or token, so querying a prefix depends on prefix length. Use it for prefix search or lexical constraints. Sparse branches can make a naive node representation memory-heavy.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/011-tries.png)

A trie follows one edge per character or token, so querying a prefix depends on prefix length. Use it for prefix search or lexical constraints. Sparse branches can make a naive node representation memory-heavy.


<a id="graphs"></a>
### 5.5 · Graphs

A graph represents objects and their connections. Declare whether edges are directed, weighted, or allowed to repeat. For example, a follow relation is directed and transport edges may carry distance. Those choices affect which traversal or path method is valid.


<a id="graph-representations"></a>
#### 5.5.1 · Graph Representations

![Use adjacency lists for sparse graphs and scanning neighbours. An adjacency matrix gives direct edge checks but uses quadratic memory. A simple edge list suits batch algorithms that process all edges, but neighbour lookup may need preprocessing.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/013-graph-representations.png)

Use adjacency lists for sparse graphs and scanning neighbours. An adjacency matrix gives direct edge checks but uses quadratic memory. A simple edge list suits batch algorithms that process all edges, but neighbour lookup may need preprocessing.


<a id="graph-traversal"></a>
#### 5.5.2 · Graph Traversal

![BFS visits by distance in number of edges and finds shortest paths in unweighted graphs. DFS explores one branch at a time and helps detect cycles or compute ordering. Mark visited nodes when needed so a cycle cannot cause infinite traversal.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/014-graph-traversal.png)

BFS visits by distance in number of edges and finds shortest paths in unweighted graphs. DFS explores one branch at a time and helps detect cycles or compute ordering. Mark visited nodes when needed so a cycle cannot cause infinite traversal.


<a id="graph-algorithms"></a>
#### 5.5.3 · Graph Algorithms

| Need | Starting algorithm | Condition |
|---|---|---|
| Reachability / components | BFS or DFS | Handle direction and visited state |
| Fewest edges | BFS | Unweighted/equal edge cost |
| Lowest path cost | Dijkstra | Nonnegative edge weights |
| Negative edges | Suitable Bellman–Ford-style method | Detect reachable negative cycles |
| Dependency order | Topological sort | Directed acyclic graph; report cycles |
| Minimum spanning tree | Kruskal / Prim | Weighted undirected connectivity assumptions |

DFS explores deeply before backtracking. Recursion needs a base case and progress; an explicit stack avoids uncontrolled call depth.

![Hop distance. BFS · Unweighted or equal-weight edges Weighted shortest path. Dijkstra · Nonnegative edge weights Schedule dependencies. Topological sort · Directed acyclic graph Connect all vertices at low total cost. Minimum spanning tree · Undirected weighted graph](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/015-graph-algorithms.png)

| Problem | Start with | Condition |
| --- | --- | --- |
| Hop distance | BFS | Unweighted or equal-weight edges |
| Weighted shortest path | Dijkstra | Nonnegative edge weights |
| Schedule dependencies | Topological sort | Directed acyclic graph |
| Connect all vertices at low total cost | Minimum spanning tree | Undirected weighted graph |


<a id="hash-tables"></a>
### 5.6 · Hash Tables

![Hash tables map a hashable key to a slot or bucket and resolve collisions. Lookup is typically constant time on average. Use for membership and counting. Large keys, poor hash distributions, and memory overhead can reduce the expected advantage.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/016-hash-tables.png)

Hash tables map a hashable key to a slot or bucket and resolve collisions. Lookup is typically constant time on average. Use for membership and counting. Large keys, poor hash distributions, and memory overhead can reduce the expected advantage.


<a id="algorithms"></a>
## 06 · Algorithms

State the input size, expected output, and conditions first. A fast algorithm under the wrong assumptions silently gives wrong answers. Start with a small hand-worked example and measure the bottleneck before optimizing.


<a id="searching"></a>
### 6.1 · Searching

![A linear scan works on unsorted data. Binary search halves the range when the comparison predicate is monotonic, giving logarithmic comparisons. For one lookup in unsorted data, sorting merely to run binary search may cost more than scanning once.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/018-searching.png)

A linear scan works on unsorted data. Binary search halves the range when the comparison predicate is monotonic, giving logarithmic comparisons. For one lookup in unsorted data, sorting merely to run binary search may cost more than scanning once.

**Worked process — Binary search halves a sorted search interval**

![Binary search halves a sorted search interval. Sorted array=(2,4,6,8,10,12,14,16); search for 14. Start indices (0,7): mid 3 gives 8. Move low to 4. Mid of (4,7) is 5, giving 12. Move low to 6; mid 6 gives 14. Three comparisons locate index 6. The remaining candidate counts went 8→4→2→1.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/030-searching-worked-calculation.png)

Sorted array=[2,4,6,8,10,12,14,16]; search for 14.

Keep inclusive low and high indices, inspect the middle, and discard the half that cannot contain the target under the sorted-order assumption.

Start indices [0,7]: mid 3 gives 8. Move low to 4. Mid of [4,7] is 5, giving 12. Move low to 6; mid 6 gives 14.

Three comparisons locate index 6. The remaining candidate counts went 8→4→2→1.

**When this helps.** Use when sorted access and random indexing are available; compare preprocessing cost when queries are infrequent.

**Check before applying.** An unsorted input invalidates the discard step. Decide whether duplicates require the first, last, or any matching index.


<a id="sorting"></a>
### 6.2 · Sorting

![A stable sort preserves relative order among equal keys, useful for deterministic reports. Comparison sorts typically scale as n log n. Counting or radix methods can do better under suitable fixed key-domain assumptions, at a memory or implementation cost.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/019-sorting.png)

A stable sort preserves relative order among equal keys, useful for deterministic reports. Comparison sorts typically scale as n log n. Counting or radix methods can do better under suitable fixed key-domain assumptions, at a memory or implementation cost.


<a id="recursion"></a>
### 6.3 · Recursion

![Define a base case and ensure calls move toward it. Recursion expresses tree and recursive decomposition tasks naturally, but deeply nested inputs can exceed the call stack. Use an explicit stack when worst-case depth is large.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/020-recursion.png)

Define a base case and ensure calls move toward it. Recursion expresses tree and recursive decomposition tasks naturally, but deeply nested inputs can exceed the call stack. Use an explicit stack when worst-case depth is large.


<a id="dynamic-programming"></a>
### 6.4 · Dynamic Programming

**Dynamic programming reuses solutions to overlapping subproblems.** Define the state, transition, base case and answer before writing loops. Memoization stores recursive results; tabulation fills a table in dependency order. Greedy methods commit to a local choice and need a correctness argument. For coin values 1,3,4 and amount 6, greedy 4+1+1 uses three coins; 3+3 uses two. Divide-and-conquer splits subproblems; backtracking explores choices and undoes them.

![Use dynamic programming when subproblems overlap and a solution can be assembled from smaller solved states. Memoization evaluates reached states only, while tabulation fills states in dependency order. Write the state and recurrence before optimizing storage.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/021-dynamic-programming.png)

Use dynamic programming when subproblems overlap and a solution can be assembled from smaller solved states. Memoization evaluates reached states only, while tabulation fills states in dependency order. Write the state and recurrence before optimizing storage.


<a id="greedy-algorithms"></a>
### 6.5 · Greedy Algorithms

![Greedy methods commit to the best current choice. Earliest finishing time solves interval scheduling for maximum count of non-overlapping intervals. It does not directly solve weighted interval scheduling, where a later activity can be worth more. Look for an exchange or invariant proof before trusting a local rule.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/022-greedy-algorithms.png)

Greedy methods commit to the best current choice. Earliest finishing time solves interval scheduling for maximum count of non-overlapping intervals. It does not directly solve weighted interval scheduling, where a later activity can be worth more. Look for an exchange or invariant proof before trusting a local rule.


<a id="divide-and-conquer"></a>
### 6.6 · Divide and Conquer

![Split into smaller largely independent tasks, solve each, then combine. Merge sort sorts two halves and merges them in linear time. Unbalanced splits can change the complexity, so analyze both the combine step and partition sizes.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/023-divide-and-conquer.png)

Split into smaller largely independent tasks, solve each, then combine. Merge sort sorts two halves and merges them in linear time. Unbalanced splits can change the complexity, so analyze both the combine step and partition sizes.


<a id="backtracking"></a>
### 6.7 · Backtracking

![Explore candidates depth-first, abandon a branch when it cannot satisfy the constraints, and undo the partial choice. A Sudoku solver prunes conflicting partial boards. Even with pruning, worst-case search can remain exponential.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/024-backtracking.png)

Explore candidates depth-first, abandon a branch when it cannot satisfy the constraints, and undo the partial choice. A Sudoku solver prunes conflicting partial boards. Even with pruning, worst-case search can remain exponential.


<a id="complexity-analysis"></a>
## 07 · Complexity Analysis

Define the input dimensions and which operations dominate. A graph traversal depends on vertices and edges, while a matrix multiply depends on row, shared, and column sizes. Report the case that matters and use measurements to see constants and memory effects.


<a id="time-complexity"></a>
### 7.1 · Time Complexity

![Count operations as size grows. An exhaustive pair scan on n rows needs n(n−1)/2 comparisons, which is quadratic. Taking only unique unordered pairs removes duplicated work but does not change the growth rate.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/026-time-complexity.png)

Count operations as size grows. An exhaustive pair scan on n rows needs n(n−1)/2 comparisons, which is quadratic. Taking only unique unordered pairs removes duplicated work but does not change the growth rate.


<a id="space-complexity"></a>
### 7.2 · Space Complexity

![Count live auxiliary storage, including recursion frames and intermediate results. An operation may use quadratic memory because it materializes all pairs even if its input takes only linear space. A streaming reduction can keep memory small when earlier values need not be revisited.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/027-space-complexity.png)

Count live auxiliary storage, including recursion frames and intermediate results. An operation may use quadratic memory because it materializes all pairs even if its input takes only linear space. A streaming reduction can keep memory small when earlier values need not be revisited.


<a id="big-o-notation"></a>
### 7.3 · Big O Notation

![Big O is an asymptotic upper bound. Big Theta gives a tight growth rate and Big Omega a lower bound. Qualify what is bounded, such as average hash lookup or worst-case scan. A larger asymptotic bound can still be faster on small inputs when constants differ.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/028-big-o-notation.png)

Big O is an asymptotic upper bound. Big Theta gives a tight growth rate and Big Omega a lower bound. Qualify what is bounded, such as average hash lookup or worst-case scan. A larger asymptotic bound can still be faster on small inputs when constants differ.


<a id="practical-case"></a>
## 08 · Design a rolling deduplication service

![Situation. A stream delivers 10,000 events per second and sometimes repeats a message. A scan over the last n IDs costs O(n) for each event. A hash set gives expected constant-time membership while a FIFO queue gives ordered expiration. Reason through it. At 10,000 unique IDs per second, a five-minute exact window can retain 3 million IDs. Measure heap use with representative IDs. Partitioning by a hash of ID lets all copies reach the same shard, but a single hot key still needs a capacity test. Verify. An event is applied twice if the process crashes after applying it and before acknowledging it. Make the downstream write idempotent with a stable event key. Test a restart, memory at steady state, and duplicates that arrive outside the stated window.](../../images/curriculum/01-Foundations/01-Computer-Science-Fundamentals/029-practical-case.png)

A stream delivers 10,000 events per second and sometimes repeats a message. A scan over the last n IDs costs O(n) for each event. A hash set gives expected constant-time membership while a FIFO queue gives ordered expiration.

At 10,000 unique IDs per second, a five-minute exact window can retain 3 million IDs. Measure heap use with representative IDs. Partitioning by a hash of ID lets all copies reach the same shard, but a single hot key still needs a capacity test.

An event is applied twice if the process crashes after applying it and before acknowledging it. Make the downstream write idempotent with a stable event key. Test a restart, memory at steady state, and duplicates that arrive outside the stated window.
