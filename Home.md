# GraphBuilder Wiki Home

Welcome to the GraphBuilder wiki! The current build is version 0.1.6 (in other words, still very much incomplete). Most of the work so far has been put on the UI, but I am now taking a break from that to write algorithms and improve the structure of the code.

The main purpose of GraphBuilder is to act as an educational tool, for both teaching/demonstration and learning.

Implemented features:
* User interface:
  * Consists of a menu bar, tool bar, tool options bar (for tool-specific settings), and an editor panel.
* General features:
  * Create nodes, which appear as a circle on the panel. Circle radius, fill color, and border color are flexible.
  * Create edges, which appear as a line on the panel. Directed edges have an arrow tip. Self-edges (edges whose endpoints are the same node) are represented as a circular loop. Weight and color of the lines are flexible.
  * Select, select all, copy, cut, paste, delete, and duplicate one or more graph components.
  * Show a grid with configurable cell size and snap to grid.
  * Supports several graph constraints (simple graph vs. multigraph, undirected graph vs. directed graph vs. mixed graph, weighted vs. unweighted, etc.).
* Algorithms:
  * Acyclicity checks to check if a (directed, undirected, or mixed) graph contains a cycle. The same algorithm can find an arbitrary cycle in the graph if one exists.
  * Dijkstra's algorithm for computing single-source shortest paths in graphs with non-negative weights.
  * Bellman-Ford algorithm for computing single-source shortest paths in graphs possibly with negative weights. Negative cycles can be tolerated if they are unreachable from the starting node or cannot reach the destination node.
  * Breadth-first search (BFS) and Depth-first search (DFS) for searching through graphs.
  * Kruskal's algorithm for computing the minimum spanning tree.