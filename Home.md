# GraphBuilder Wiki Home

Welcome to the GraphBuilder wiki! The current build is version 0.1.6 (in other words, still very much incomplete).

The main purpose of GraphBuilder is to act as an educational tool, for both teaching/demonstration and learning about [graphs](https://en.wikipedia.org/wiki/Graph_(abstract_data_type)). It will likely never have a completion date as there are always more algorithms and features that can be implemented.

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
  * [Cycle detection](https://en.wikipedia.org/wiki/Cycle_(graph_theory)#Cycle_detection) (acyclicity check) in directed, undirected, or mixed graphs.
  * [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) for computing single-source shortest paths in graphs with non-negative weights.
  * [Bellman-Ford algorithm](https://en.wikipedia.org/wiki/Bellman%E2%80%93Ford_algorithm) for computing single-source shortest paths in graphs possibly with negative weights. Negative cycles can be tolerated if they are unreachable from the starting node or cannot reach the destination node.
  * [Breadth-first search](https://en.wikipedia.org/wiki/Breadth-first_search) (BFS) and [Depth-first search](https://en.wikipedia.org/wiki/Depth-first_search) (DFS) for searching through graphs.
  * [Kruskal's Algorithm](https://en.wikipedia.org/wiki/Kruskal%27s_algorithm) for computing the minimum spanning tree.