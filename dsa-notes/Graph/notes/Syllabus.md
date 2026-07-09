# Chapter 5: Graph

---

# 5.1 Graph Fundamentals

## What is a Graph?
- What is a Graph?

## Terminology
- Vertex (Node)
- Edge
- Adjacent Vertices
- Incident Edge
- Degree
- In-degree
- Out-degree
- Self Loop
- Parallel Edge
- Path
- Simple Path
- Cycle
- Connected Graph
- Disconnected Graph
- Component
- Strongly Connected Component

## Types of Graphs
- Undirected Graph
- Directed Graph (Digraph)
- Weighted Graph
- Unweighted Graph
- Simple Graph
- Multigraph
- Complete Graph
- Null Graph
- Cyclic Graph
- Acyclic Graph
- Bipartite Graph
- Complete Bipartite Graph
- Dense Graph
- Sparse Graph

## Graph Properties

## Graph Applications

## Time Complexity Overview

---

# 5.2 Graph Representation

- Adjacency Matrix
- Adjacency List
- Edge List
- Incidence Matrix
- Comparison of Graph Representations
- Memory Analysis
- Time Complexity
- Advantages & Disadvantages

---

# 5.3 Graph Traversal

## Breadth First Search (BFS)
- Queue Based Implementation
- Recursive BFS (Optional)

## Depth First Search (DFS)
- Recursive DFS
- Iterative DFS using Stack

## Complexity

## Applications

---

# 5.4 Cycle Detection

## Undirected Graph
- BFS
- DFS
- Union Find (Disjoint Set)

## Directed Graph
- DFS using Recursion Stack
- Kahn's Algorithm

---

# 5.5 Topological Sorting

- Need for Topological Sorting
- Directed Acyclic Graph (DAG)
- DFS Method
- Kahn's Algorithm (BFS)
- Applications
- Complexity

---

# 5.6 Minimum Spanning Tree (MST)

- What is MST?
- Properties
- Prim's Algorithm
- Kruskal's Algorithm
- Union Find
- Comparison
- Applications

---

# 5.7 Shortest Path Algorithms

## Single Source Shortest Path
- Dijkstra Algorithm
- Bellman Ford Algorithm

## All Pairs Shortest Path
- Floyd Warshall Algorithm
- Johnson Algorithm (Overview)

## Comparison

## Negative Weight Cycle

---

# 5.8 Disjoint Set (Union Find)

- Need
- Parent Array
- Find Operation
- Union Operation
- Union by Rank
- Union by Size
- Path Compression
- Complexity
- Applications

---

# 5.9 Strongly Connected Components (SCC)

- Kosaraju Algorithm
- Tarjan Algorithm
- Bridges
- Articulation Points

---

# 5.10 Graph Coloring

- Vertex Coloring
- Edge Coloring
- Chromatic Number
- Greedy Coloring
- Applications

---

# 5.11 Bipartite Graph

- Definition
- Properties
- BFS Coloring
- DFS Coloring
- Checking Bipartite Graph
- Applications

---

# 5.12 Network Flow

- Flow Network
- Residual Graph
- Ford Fulkerson Algorithm
- Edmonds Karp Algorithm
- Maximum Flow (Max Flow)
- Minimum Cut (Min Cut)

---

# 5.13 Euler & Hamiltonian Graphs

## Euler Graph
- Euler Path
- Euler Circuit
- Conditions
- Fleury Algorithm
- Hierholzer Algorithm

## Hamiltonian Graph
- Hamiltonian Path
- Hamiltonian Cycle
- Necessary Conditions

## Difference between Euler and Hamiltonian Graphs

---

# 5.14 Graph Algorithms

- Transitive Closure
- Warshall Algorithm
- Floyd Warshall Algorithm
- A* Algorithm (Overview)
- IDDFS (Iterative Deepening DFS)
- Bidirectional Search

---

# 5.15 Advanced Graph Algorithms

- Tarjan Algorithm
- Kosaraju Algorithm
- Bridges
- Articulation Points
- Strongly Connected Components (SCC)
- K-Core
- Graph Compression

---

# 5.16 Specialized Graphs

- Directed Acyclic Graph (DAG)
- Tournament Graph
- Planar Graph
- Hypergraph
- Tree as a Graph
- Complete Graph
- Wheel Graph
- Star Graph
- Petersen Graph

---

# 5.17 Graph Problems (Most Asked)

- Number of Connected Components
- Detect Cycle
- Clone Graph
- Flood Fill
- Number of Islands
- Rotten Oranges
- Course Schedule
- Alien Dictionary
- Word Ladder
- Snake and Ladder
- Knight Tour
- Rat in a Maze
- Shortest Path in Binary Matrix
- Surrounded Regions
- Critical Connections
- Reconstruct Itinerary
- Accounts Merge
- Network Delay Time

---

# 5.18 Graph Complexity Comparison

| Algorithm | Time Complexity |
|-----------|-----------------|
| BFS | **O(V + E)** |
| DFS | **O(V + E)** |
| Dijkstra (Priority Queue) | **O((V + E) log V)** |
| Bellman Ford | **O(VE)** |
| Floyd Warshall | **O(V³)** |
| Prim | **O(E log V)** |
| Kruskal | **O(E log E)** |
| Union Find | **O(α(n))** |
| Topological Sort | **O(V + E)** |
| Kahn's Algorithm | **O(V + E)** |
| Kosaraju | **O(V + E)** |
| Tarjan | **O(V + E)** |
| Bridge Detection | **O(V + E)** |
| Articulation Point | **O(V + E)** |

---

# 5.19 Previous Year GATE / PSU Questions

- Graph Theory MCQs
- BFS & DFS Questions
- Minimum Spanning Tree (MST) Questions
- Dijkstra Algorithm Questions
- Topological Sorting Questions
- Strongly Connected Components (SCC)
- Union Find
- Euler vs Hamiltonian
- Time Complexity Questions
- Numerical Questions

---

# 5.20 Formula Sheet

Include all important formulas such as:

- Complete Graph Edges
- Degree Sum Formula
- Handshaking Lemma
- Maximum Edges
- Minimum Edges
- Bipartite Graph Formula
- Complete Bipartite Graph Formula
- BFS Complexity
- DFS Complexity
- MST Complexity
- Shortest Path Complexity
- Union Find Complexity
- SCC Complexity

---

# 5.21 Cheat Sheet

A **2–3 page** quick revision similar to the Tree chapter, containing:

- Important Definitions
- Graph Formulas
- Traversal Orders
- Algorithm Comparisons
- Time Complexities
- Memory Tricks
- GATE/PSU One-liners

---

# 5.22 GATE / PSU / UGC NET Problem Set

Include:

- **100–150 Conceptual MCQs**
- **30–40 Numerical Questions**
- **20+ Time Complexity Questions**
- Previous-Year Style Questions
- Frequently Asked Interview Questions
- Formula-Based Problems
- Graph Construction and Traversal Questions
- Minimum Spanning Tree (MST) Problems
- Shortest Path Problems
- Topological Sorting Problems
- Strongly Connected Components (SCC) Problems