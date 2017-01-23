# GraphBuilder Wiki Home

Welcome to the GraphBuilder wiki! The current build is version 0.1.7 (in other words, still very much incomplete). Most of the work so far has been put on the UI, but I am now taking a break from that to write algorithms and improve the structure of the code.

The main purpose of GraphBuilder is to act as an educational tool, for both teaching/demonstration and learning.

Implemented features:
* General features:
 * Create nodes, which appear as a circle on the panel. Circle radius, fill color, and border color are flexible.
 * Create edges, which appear as a line on the panel. Directed edges have an arrow tip. Self-edges (edges whose endpoints are the same node) are represented as a circular loop. Weight and color of the line are flexible.
 * Select, copy, cut, paste, delete, and duplicate multiple graph components at once.
 * Show a grid with configurable cell size and snap to grid.
 * Supports several graph constraints (simple graph vs. multigraph, undirected graph vs. directed graph vs. mixed graph, etc.).
* Algorithms:
 * Check if a particular graph contains a cycle.
 * Compute the shortest path between two nodes.